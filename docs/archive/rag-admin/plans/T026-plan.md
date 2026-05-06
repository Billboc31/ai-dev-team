# Plan - T026

## Objectif

Créer le module `doc-platform/packages/core/document_search/` qui expose une fonction `search_documents(query, db_path, limit=50)` orchestrant la cascade de filtrage SQLite (structuré → LIKE → none) et retournant un résultat structuré exploitable par rag-admin, une future API REST ou une webapp.

Le module réutilise exclusivement les fonctions de `document_reader` — aucune nouvelle logique SQL, aucun LLM, aucun Chroma.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `doc-platform/packages/core/document_search/__init__.py` | Créer — expose `search_documents` |
| `doc-platform/packages/core/document_search/search.py` | Créer — logique d'orchestration |
| `doc-platform/packages/core/document_search/models.py` | Créer — vide (extension future) |
| `doc-platform/packages/core/document_search/tests/__init__.py` | Créer — vide |
| `doc-platform/packages/core/document_search/tests/test_search.py` | Créer — tests unitaires |
| `doc-platform/packages/core/__init__.py` | Modifier — ajouter mention de `document_search` dans la docstring |

`rag_api.py`, `sqlite_reader.py` et tous les fichiers de `document_reader` ne sont **pas** à modifier.

---

## Étapes

### Étape 1 — Analyser la cascade existante dans `rag_api.py`

Lire le bloc listing de `rag_api.py` (lignes 951–1001) pour comprendre exactement la logique à reproduire dans `search_documents` :

- `extract_query_filters` → filtres structurés
- Si filtres non vides → `fetch_candidates_structured`
  - Si résultat vide (`set()`) → `fallback_reason = "structured_empty"` + relance LIKE
  - Si résultat non vide → `strategy_used = "structured"`
- Si `candidate_ids is None` → `fetch_candidate_document_ids`
  - Si résultat non vide → `strategy_used = "like"`
- Si toujours rien → `strategy_used = "none"`

**Différence clé avec `rag_api.py` :** `search_documents` s'arrête aux `document_ids` SQLite bruts — il n'y a ni intersection Chroma ni recoupement à faire. Le champ `"no_chroma_overlap"` n'existe pas dans ce contexte.

---

### Étape 2 — Créer `search.py`

Implémenter la fonction publique :

```
search_documents(query: str, db_path: str | None, limit: int = 50) -> dict
```

**Algorithme :**

```
filters ← extract_query_filters(query)
candidate_ids ← None
_source ← None
fallback_reason ← None

si filters non vides :
    candidate_ids ← fetch_candidates_structured(filters, db_path)
    si candidate_ids == set() :          # structured disponible mais vide
        fallback_reason ← "structured_empty"
        candidate_ids ← None             # déclenche LIKE
    sinon si candidate_ids non vide :
        _source ← "structured"

si candidate_ids is None :
    candidate_ids ← fetch_candidate_document_ids(query, db_path)
    si candidate_ids non vide :
        _source ← "like"

strategy_used ← _source ou "none"
ids_total ← sorted(candidate_ids) si candidate_ids else []
ids_limited ← ids_total[:limit]

retourner {
    "query":           query,
    "filters":         filters,
    "strategy_used":   strategy_used,
    "document_ids":    ids_limited,
    "candidate_count": len(ids_total),   # total avant troncature
    "fallback_reason": fallback_reason,
}
```

**Points importants :**
- `candidate_count` = total trouvé **avant** application de `limit` (plus informatif pour le consommateur)
- `document_ids` = liste triée, tronquée à `limit` (ordre déterministe)
- `filters` = dict (possiblement vide `{}`)
- `fallback_reason = None` quand la stratégie a abouti sans fallback, ou quand db_path est None (état normal sans SQLite)
- Aucune exception ne doit remonter : les fonctions de `document_reader` catchent déjà les erreurs SQLite

**Logger :** `logging.getLogger("core.document_search.search")`

**Imports dans `search.py` :**
```python
from packages.core.document_reader import (
    extract_query_filters,
    fetch_candidate_document_ids,
    fetch_candidates_structured,
)
```

---

### Étape 3 — Créer `models.py`

Fichier vide avec docstring de réservation (extension future : dataclasses, TypedDict `SearchResult`).

---

### Étape 4 — Créer `__init__.py` du package `document_search`

Exposer uniquement `search_documents` :

```python
from .search import search_documents

__all__ = ["search_documents"]
```

---

### Étape 5 — Créer `tests/test_search.py`

Créer une base SQLite temporaire identique au pattern utilisé dans `document_reader/tests/`. Pas de mock — base réelle en mémoire ou `/tmp`.

**Tests à implémenter (au minimum 8) :**

| # | Cas | Assertion |
|---|---|---|
| 1 | `db_path=None` | `strategy_used="none"`, `document_ids=[]`, `candidate_count=0`, `fallback_reason=None` |
| 2 | `db_path=None` | Les 6 champs sont tous présents dans le dict |
| 3 | Filtres structurés, résultat non vide | `strategy_used="structured"`, `document_ids` non vide, `fallback_reason=None` |
| 4 | Filtres structurés, aucun résultat → fallback LIKE avec résultat | `strategy_used="like"`, `fallback_reason="structured_empty"` |
| 5 | Aucun filtre structuré, LIKE avec résultat | `strategy_used="like"`, `filters=={}`, `fallback_reason=None` |
| 6 | Aucun filtre, LIKE sans résultat | `strategy_used="none"`, `document_ids==[]` |
| 7 | `limit=2` avec 3 candidats | `len(document_ids)==2`, `candidate_count==3` |
| 8 | Résultat trié déterministe | `document_ids == sorted(document_ids)` |

**Structure de la base de test :** réutiliser un schéma minimal DDL cohérent avec les tests existants de `document_reader` (tables `documents` + `sources`, sans foreign key dans le DDL de test pour simplicité).

---

### Étape 6 — Mettre à jour `packages/core/__init__.py`

Ajouter `document_search` dans la docstring du package :

```python
"""
packages/core — Modules génériques réutilisables de la plateforme documentaire.

Sous-packages :
    document_reader — lecture SQLite des documents, sources et filtres.
    document_search — moteur de recherche documentaire structuré.
"""
```

---

### Étape 7 — Vérifications finales

Dans l'ordre :

1. `python -c "import rag_api; print('OK')"` depuis `rag-admin/` — confirme que rag-admin n'est pas cassé
2. `python -m pytest tests/test_sqlite_reader.py -v` depuis `rag-admin/` — 33 tests, 0 régression
3. `python -m pytest packages/core/document_reader/tests/ -v` depuis `doc-platform/` — 31 tests, 0 régression
4. `python -m pytest packages/core/document_search/tests/ -v` depuis `doc-platform/` — ≥ 8 tests passent

---

## Contraintes

- Aucun appel LLM, aucun Chroma, aucun changement SQL
- `rag_api.py` non modifié
- `sqlite_reader.py` non modifié
- `document_reader/` non modifié
- Dépendances : `document_reader` uniquement — pas de nouvelle lib externe
- Résultat JSON-sérialisable nativement (`dict[str, str | list | int | None]`)
- `document_ids` toujours une liste (jamais `None`, jamais un `set`)
- Code sans abstraction prématurée — une seule fonction publique

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| Résolution du chemin `packages.core.document_reader` dans `search.py` | Faible — même package `core` | Import relatif `from ..document_reader import ...` (intra-package) |
| Divergence de comportement avec `rag_api.py` sur la cascade | Modérée | Tester les mêmes cas nominaux ; documenter la différence (pas de recoupement Chroma) |
| `candidate_count` vs `len(document_ids)` : ambiguïté si `limit` tronque | Faible | Spécifier explicitement dans la docstring : `candidate_count` = total avant `limit` |

---

## Hors scope

- Modification de `rag_api.py` pour utiliser `search_documents`
- Ranking sémantique ou scoring
- Embeddings
- API REST ou webapp
- Modification du schéma SQLite
- Refactor de `document_reader`

---

## Critères d'acceptation

- `doc-platform/packages/core/document_search/` existe avec `search.py`, `models.py`, `__init__.py`, `tests/`
- `search_documents(query, db_path)` retourne un dict avec les 6 champs du ticket
- `strategy_used` vaut `"structured"` uniquement si `fetch_candidates_structured` a retourné un set non vide
- `strategy_used` vaut `"like"` uniquement si `fetch_candidate_document_ids` a retourné un set non vide
- `strategy_used` vaut `"none"` dans tous les autres cas
- `fallback_reason == "structured_empty"` quand les filtres structurés ont retourné `set()` vide
- `limit` respecté sur `document_ids`, `candidate_count` reflète le total avant troncature
- `rag_api.py` importable, tests rag-admin 33/33, tests document_reader 31/31
- ≥ 8 tests unitaires dans `test_search.py`, tous passants
