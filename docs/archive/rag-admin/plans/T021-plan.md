# Plan T021 — Préfiltrage SQLite / Python avant enrichissement RAG

## Objectif

Ajouter dans `rag-admin` une couche de préfiltrage documentaire SQLite, exécutée en mode listing **avant** l'enrichissement RAG, pour réduire le bruit remonté par Chroma.

Le mécanisme :
1. Extraire les mots-clés de la requête utilisateur
2. Interroger SQLite avec des `LIKE` sur `title`, `file_name`, `subject`, `sender`
3. Obtenir un ensemble de `document_id` candidats
4. Filtrer `all_docs` (résultats Chroma agrégés) pour ne conserver que les docs candidats
5. Si SQLite est absent ou ne renvoie rien → pipeline listing inchangé (fallback complet)

**Le pipeline Chroma, le mode rag, et l'enrichissement T018 restent intacts.**

---

## Investigation préalable — à vérifier avant de coder

**Étape 0 — Confirmer la correspondance `document_id` Chroma ↔ `documents.id` SQLite**

```bash
sqlite3 "$DOC_PLATFORM_DB_PATH" \
  "SELECT COUNT(*) FROM documents; SELECT id FROM documents LIMIT 3;"
```

Vérifier que les `id` SQLite sont bien les SHA256 64 hex utilisés comme `doc_key` dans `AggregatedDocument`.

**Condition :** si la base est absente ou vide, le fallback s'applique — le plan reste valide, l'enrichissement sera nul mais sans régression.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `sqlite_reader.py` | **Modifier** — ajouter `fetch_candidate_document_ids()` | Isoler la logique de préfiltrage dans la couche SQLite existante |
| `rag_api.py` | **Modifier** — import + appel dans le chemin listing uniquement | Intégrer le préfiltrage entre agrégation et slicing |
| `tests/test_sqlite_reader.py` | **Modifier** — ajouter les tests de `fetch_candidate_document_ids` | Couvrir les cas nominaux, les cas limites et le fallback |

**Non modifiés :**
- `AggregatedDocument`, `RetrievedChunk` — aucun nouveau champ
- `aggregate_by_document()`, `retrieve_chunks()` — pipeline Chroma inchangé
- Mode rag, endpoints debug, `/health`
- Schéma SQLite — lecture seule

---

## Étapes

### Phase 1 — Investigation

**Étape 0 — Vérifier disponibilité SQLite**

Exécuter le script de vérification ci-dessus. Documenter le résultat dans le résumé d'implémentation.

*Dépendances : aucune*

---

### Phase 2 — Créer `fetch_candidate_document_ids()` dans `sqlite_reader.py`

**Étape 1 — Implémenter la fonction de préfiltrage**

Ajouter dans `sqlite_reader.py` :

```python
def fetch_candidate_document_ids(query: str, db_path: str | None) -> set[str] | None:
    """
    Retourne un ensemble de document_id candidats depuis SQLite,
    basé sur une recherche de mots-clés (LIKE) dans :
        documents.title, documents.file_name, sources.subject, sources.sender

    Sémantique du retour :
        None     → SQLite indisponible ou erreur     → pas de filtrage
        set()    → SQLite disponible, aucun match   → pas de filtrage (fallback)
        {id, …}  → documents candidats identifiés   → filtrage appliqué
    """
```

**Logique d'implémentation :**

1. Si `db_path is None` → retourner `None` immédiatement (pas de log, état nominal)
2. Extraire les termes de la requête :
   - Mots de 3 caractères ou plus (`re.findall(r"[\wÀ-ÿ'-]{3,}", query, re.UNICODE)`)
   - Supprimer les doublons, limiter à 6 termes maximum
3. Si aucun terme extrait → retourner `None` (requête trop courte pour filtrer)
4. Pour chaque terme, exécuter :
   ```sql
   SELECT DISTINCT d.id
   FROM documents d
   LEFT JOIN sources s ON s.document_id = d.id
   WHERE LOWER(d.title)     LIKE ?
      OR LOWER(d.file_name) LIKE ?
      OR LOWER(s.subject)   LIKE ?
      OR LOWER(s.sender)    LIKE ?
   ```
   avec `pattern = f"%{terme.lower()}%"` pour chaque `?`
5. Accumuler les `id` dans un `set[str]`
6. Retourner le `set` (vide si aucun match)
7. `try/except sqlite3.Error` → logger WARNING, retourner `None`

**Règles :**
- `sqlite3` uniquement — aucune dépendance externe
- Connexion ouverte et fermée dans la fonction (pas de connexion persistante)
- `PRAGMA foreign_keys = ON`
- Aucune exception propagée vers l'appelant

*Dépendances : étape 0*

---

### Phase 3 — Intégrer dans `rag_api.py`

**Étape 2 — Ajouter `fetch_candidate_document_ids` à l'import existant**

Modifier la ligne d'import :

```python
try:
    from sqlite_reader import enrich_docs_from_sqlite, fetch_candidate_document_ids
except ModuleNotFoundError:
    ...
    from sqlite_reader import enrich_docs_from_sqlite, fetch_candidate_document_ids
```

*Dépendances : étape 1*

---

**Étape 3 — Insérer le préfiltrage dans le chemin listing**

Dans la branche listing de `rag_api.py`, après `all_docs = aggregate_by_document(retrieved_chunks)` et **avant** `display_docs = all_docs[:TOP_K_LISTING_FINAL_DOCS]`, insérer :

```python
candidate_ids = fetch_candidate_document_ids(user_query, SQLITE_DB_PATH)
if candidate_ids:
    filtered = [d for d in all_docs if d.doc_key in candidate_ids]
    if filtered:
        logger.info(
            "préfiltrage SQLite : %d candidats → %d docs retenus (avant: %d)",
            len(candidate_ids), len(filtered), len(all_docs),
        )
        all_docs = filtered
    else:
        logger.debug(
            "préfiltrage SQLite : %d candidats, aucun recoupement avec Chroma — fallback",
            len(candidate_ids),
        )
# candidate_ids is None ou candidate_ids vide → pas de filtrage, all_docs inchangé
```

**Contraintes :**
- Le filtrage porte sur `all_docs`, pas sur `display_docs` (avant le slicing)
- Si `filtered` est vide après recoupement → ne pas filtrer (fallback silencieux)
- `candidate_ids is None` (SQLite absent ou erreur) → pas de filtrage, comportement T018 inchangé
- `candidate_ids == set()` (aucun match SQL) → pas de filtrage, comportement T018 inchangé
- Mode rag et autres endpoints : inchangés

*Dépendances : étapes 1 et 2*

---

### Phase 4 — Tests

**Étape 4 — Ajouter les tests dans `tests/test_sqlite_reader.py`**

Ajouter les fixtures et les tests suivants (base temporaire dédiée, schéma T014) :

| Test | Ce qu'il protège |
|---|---|
| `test_fetch_candidates_db_path_none` | `db_path=None` → `None` sans exception |
| `test_fetch_candidates_db_absent` | chemin invalide → `None`, log WARNING |
| `test_fetch_candidates_match_title` | terme présent dans `documents.title` → `document_id` retourné |
| `test_fetch_candidates_match_file_name` | terme dans `documents.file_name` → `document_id` retourné |
| `test_fetch_candidates_match_subject` | terme dans `sources.subject` → `document_id` retourné |
| `test_fetch_candidates_match_sender` | terme dans `sources.sender` → `document_id` retourné |
| `test_fetch_candidates_no_match` | aucun match → `set()` vide retourné |
| `test_fetch_candidates_multiple_terms` | 2 termes → union des résultats (2 documents distincts) |
| `test_fetch_candidates_short_query` | termes tous < 3 chars → `None` retourné |
| `test_fetch_candidates_case_insensitive` | terme en majuscule, valeur en minuscule → match |

**Convention :** chaque test crée et supprime sa propre base temporaire.

*Dépendances : étape 1*

---

### Phase 5 — Vérification

**Étape 5 — Exécuter les tests unitaires**

```bash
cd ~/rag-admin && source .venv/bin/activate && python tests/test_sqlite_reader.py
```

Résultat attendu : tous les tests passent (y compris les 10 existants de T018).

*Dépendances : étape 4*

---

**Étape 6 — Smoke test import + démarrage**

```bash
cd ~/rag-admin && source .venv/bin/activate \
  && python -c "import rag_api; print('OK')" 2>&1 | tail -3
```

*Dépendances : étapes 2 et 3*

---

**Étape 7 — Test de non-régression pipeline sans SQLite**

Sans `DOC_PLATFORM_DB_PATH` défini :
- `fetch_candidate_document_ids(query, None)` → `None`
- Le préfiltrage est silencieusement ignoré
- `all_docs` est identique à avant T021
- Aucune exception levée

```python
# Script jetable — non versionné
from sqlite_reader import fetch_candidate_document_ids
assert fetch_candidate_document_ids("rapport annuel 2024", None) is None
print("Non-régression OK")
```

*Dépendances : étapes 2 et 3*

---

## Contraintes

- `sqlite3` uniquement — pas de dépendances externes
- Lecture seule — aucun `INSERT`, `UPDATE`, `DELETE`
- Ne pas modifier le schéma SQLite
- Ne pas modifier `AggregatedDocument` ni `RetrievedChunk`
- Ne pas modifier le pipeline Chroma ni le mode rag
- `SQLITE_DB_PATH = None` → fallback silencieux, pas une erreur
- Aucun match SQL + aucun recoupement Chroma → fallback (pas de liste vide imposée)
- Toutes les exceptions SQLite catchées localement
- Le préfiltrage s'applique uniquement sur le chemin listing

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| Faux négatifs : document existant dans Chroma mais absent de SQLite | Modérée | Modéré — document filtré à tort | Fallback si `filtered` vide après recoupement |
| Termes trop courts → aucun filtrage possible | Faible | Nul — `None` retourné, comportement inchangé | Guard sur longueur des termes (≥ 3 chars) |
| Latence SQLite en mode listing | Faible | Faible — N requêtes, N ≤ 6 termes | Volume maîtrisé, acceptable en N+1 |
| LIKE trop permissif → trop de candidats (filtrage inutile) | Faible | Faible — enrichissement inchangé, bruit non réduit | Acceptable pour T021 |
| `doc_key` Chroma ≠ `documents.id` SQLite (docs sans `document_id`) | Modérée | Faible — recoupement vide → fallback activé | Guard sur `filtered` vide |

---

## Hors scope

- Filtres de date ou d'intervalles
- Recherche plein texte avancée SQLite (FTS5)
- Scoring hybride SQL + Chroma
- Endpoint API dédié à la recherche documentaire
- Refonte du mode rag
- Modification de l'ingestion
- Optimisations (cache, pooling, index SQLite)
- UI ou webapp

---

## Critères d'acceptation

- [ ] `fetch_candidate_document_ids()` exposée dans `sqlite_reader.py` — lecture seule, `sqlite3` uniquement
- [ ] `db_path=None` → retourne `None` sans log ni exception
- [ ] Erreur SQLite → retourne `None` avec WARNING, pipeline protégé
- [ ] Aucun match SQL → retourne `set()` vide, fallback déclenché (pas de filtrage)
- [ ] Match SQL + recoupement Chroma vide → fallback déclenché (pas de filtrage)
- [ ] Match SQL + recoupement Chroma non vide → `all_docs` filtré, log INFO
- [ ] Pipeline listing fonctionnel avec ou sans `DOC_PLATFORM_DB_PATH`
- [ ] Mode rag et endpoints debug inchangés
- [ ] `tests/test_sqlite_reader.py` : 10 tests T021 + 10 tests T018 passent tous
- [ ] `import rag_api` réussit sans erreur
