# Plan - T027

## Objectif

Remplacer le bloc cascade SQLite inline de `rag_api.py` (lignes 952–973) par un appel à
`search_documents(query, db_path, limit=...)` de `doc-platform/packages/core/document_search`.

Supprimer la duplication de cascade sans toucher au comportement fonctionnel ni au debug_payload T024.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `rag_api.py` | **Modifier** — seul fichier touché |

Tous les autres fichiers (`sqlite_reader.py`, `document_search/`, `document_reader/`) sont **hors périmètre**.

---

## Localisation de la cascade existante

Le bloc à remplacer se trouve dans `chat_completions` (endpoint `POST /v1/chat/completions`),
chemin `# Listing`, **lignes 952–973** :

```
952   filters = extract_query_filters(user_query)
953   candidate_ids = None
954   if filters:
955       candidate_ids = fetch_candidates_structured(filters, SQLITE_DB_PATH)
...
972       _candidate_source = "like"
973
```

Le bloc qui suit (lignes 974–1001 : intersection Chroma + constitution de `debug_payload["prefilter"]`)
**reste inchangé**.

---

## Étapes

### Étape 1 — Ajouter `import sys` aux imports standards

`sys` n'est pas encore importé en haut de `rag_api.py` (seulement `os`).
L'ajouter dans le bloc imports standard (lignes 1–11), par ordre alphabétique.

---

### Étape 2 — Modifier le bloc import `sqlite_reader`

**Retirer** du bloc import `sqlite_reader` (lignes 18–34) les trois fonctions désormais
consommées exclusivement via `search_documents` :

```python
# À supprimer des deux branches try/except :
extract_query_filters,
fetch_candidates_structured,
fetch_candidate_document_ids,
```

`enrich_docs_from_sqlite`, `fetch_document`, `fetch_sources` restent importés
(utilisés par `enrich_docs_from_sqlite` plus bas).

---

### Étape 3 — Ajouter l'import de `search_documents`

Immédiatement **après** le bloc import `sqlite_reader` (ligne ~35), ajouter :

```python
try:
    from packages.core.document_search import search_documents
except ModuleNotFoundError:
    _ds_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "doc-platform")
    if _ds_path not in sys.path:
        sys.path.insert(0, _ds_path)
    from packages.core.document_search import search_documents
```

Le try/except est nécessaire car l'import direct peut échouer si `sqlite_reader` a été
trouvé dans la première branche (sans que `doc-platform` soit ajouté au path).

---

### Étape 4 — Remplacer les lignes 952–973 (la cascade inline)

Remplacer entièrement le bloc lignes 952–973 par :

```python
# T027 : cascade déléguée à document_search
search_result = search_documents(user_query, SQLITE_DB_PATH, limit=99999)

filters = search_result["filters"]
_raw_ids = search_result["document_ids"]
candidate_ids = set(_raw_ids) if _raw_ids else None
_candidate_source = (
    search_result["strategy_used"]
    if search_result["strategy_used"] != "none"
    else None
)
_fallback_reason = search_result["fallback_reason"]

_ccount = search_result["candidate_count"]
_strategy_str = search_result["strategy_used"]
_structured_count = (
    _ccount if _strategy_str == "structured"
    else 0 if search_result["fallback_reason"] == "structured_empty"
    else None
)
_like_count = _ccount if _strategy_str == "like" else None
```

**Pourquoi `limit=99999`** : `search_documents` tronque `document_ids` à `limit`.
L'intersection avec Chroma (lignes 974–991) doit opérer sur la totalité des candidats SQLite.
Aucun candidat ne doit être exclu avant ce recoupement.

**Invariant conservé** : `candidate_ids` est `None` (falsy) quand `strategy_used == "none"`,
ce qui préserve le comportement du `if candidate_ids:` de l'intersection (ligne 975).

---

### Étape 5 — Conserver le bloc intersection + debug_payload intact

Les lignes 974–1001 **ne sont pas modifiées** :
- `_strategy_used = "none"` (ligne 974)
- `if candidate_ids:` + intersection Chroma (lignes 975–990)
- `_aggregated_after` + `debug_payload["prefilter"]` (lignes 992–1001)

Ces lignes consomment `candidate_ids`, `_candidate_source`, `_fallback_reason`,
`_structured_count`, `_like_count` — tous correctement alimentés par l'étape 4.

---

### Étape 6 — Vérifier et exécuter les tests

Depuis `rag-admin/` :

```bash
# 1. Smoke test import (sans Chroma actif)
python -c "
import sys, os
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath('rag_api.py')), '..', 'doc-platform'))
from packages.core.document_search import search_documents
print('import OK')
"

# 2. Tests rag-admin existants (33 tests, 0 régression attendue)
python -m pytest tests/test_sqlite_reader.py tests/test_build_doc_key.py -v
```

Depuis `doc-platform/` :

```bash
# 3. Tests document_search (≥8 tests, non modifiés)
python -m pytest packages/core/document_search/tests/ -v

# 4. Tests document_reader (31 tests, non modifiés)
python -m pytest packages/core/document_reader/tests/ -v
```

---

## Mapping complet des variables (référence pour le Coder)

| Variable `rag_api.py` | Source après T027 |
|---|---|
| `filters` | `search_result["filters"]` |
| `candidate_ids` | `set(search_result["document_ids"])` si non vide, sinon `None` |
| `_candidate_source` | `search_result["strategy_used"]` si `!= "none"`, sinon `None` |
| `_fallback_reason` | `search_result["fallback_reason"]` |
| `_structured_count` | `candidate_count` si `strategy=="structured"` / `0` si `fallback_reason=="structured_empty"` / `None` sinon |
| `_like_count` | `candidate_count` si `strategy=="like"` / `None` sinon |
| `_strategy_used` | Inchangé — initialisé à `"none"` (ligne 974), mis à jour dans l'intersection (ligne 983) |
| `_aggregated_before` | Inchangé — calculé avant sur `all_docs` (ligne 945) |

---

## Contraintes

- `rag_api.py` est le seul fichier modifié
- `document_search/`, `document_reader/`, `sqlite_reader.py`, Chroma, mode rag : hors périmètre
- `debug_payload["prefilter"]` : structure et clés identiques
- Diff minimal — aucun refactor global, aucun renommage

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| `ModuleNotFoundError` sur `packages.core.document_search` si path non ajouté | Faible | Try/except dédié à l'étape 3 |
| Troncature prématurée de `candidate_ids` avant intersection Chroma | Réel si `limit` par défaut | `limit=99999` (étape 4) |
| `_like_count != None` vs `0` dans debug_payload quand `strategy_used="none"` et LIKE vide | Mineur, debug uniquement | Déviation acceptée — non fonctionnelle |
| Collision de noms `_sys` / `_os` avec le bloc import existant | Faible | Utiliser `_ds_path` sans `import sys as _sys` (étape 3) |

---

## Hors scope

- Modification de `document_search/search.py` ou `document_reader/`
- Modification de `sqlite_reader.py`
- Modification du mode `rag` ou de la logique Chroma
- Modification du schéma SQLite
- API REST, webapp
- Refactor global de `rag_api.py`
- Ajout de tests dédiés à la cascade listing (aucun test existant — non-régression prouvée par équivalence de mapping)

---

## Critères d'acceptation

- `rag_api.py` importe et appelle `search_documents` dans le chemin listing
- Les fonctions `extract_query_filters`, `fetch_candidates_structured`, `fetch_candidate_document_ids`
  ne sont plus importées dans `rag_api.py`
- `debug_payload["prefilter"]` contient les mêmes clés qu'avant (structure identique)
- `limit=99999` (ou équivalent) dans l'appel `search_documents`
- `tests/test_sqlite_reader.py` : 33/33 ✓
- `tests/test_build_doc_key.py` : tous ✓
- `packages/core/document_search/tests/` : ≥8/8 ✓ (inchangés)
- `packages/core/document_reader/tests/` : 31/31 ✓ (inchangés)
