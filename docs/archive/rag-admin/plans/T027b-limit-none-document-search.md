# Plan - T027b — Support de limit=None dans search_documents

## Objectif

Faire évoluer `search_documents` pour accepter `limit=None`, signifiant "pas de troncature".
Supprimer la nécessité du hack `limit=99999` prévu dans T027.

Diff minimal : deux lignes modifiées dans `search.py`, trois tests ajoutés dans `test_search.py`.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `doc-platform/packages/core/document_search/search.py` | **Modifier** — signature + slicing + docstring |
| `doc-platform/packages/core/document_search/tests/test_search.py` | **Modifier** — ajouter 3 tests |

Tous les autres fichiers (`document_reader/`, `__init__.py`, `models.py`, `rag_api.py`) sont **hors périmètre**.

---

## Étapes

### Étape 1 — Modifier la signature de `search_documents` dans `search.py`

**Ligne actuelle :**
```
limit: int = 50,
```

**Nouvelle signature :**
```
limit: int | None = 50,
```

Comportement inchangé pour tout appelant qui passe un `int`.
Comportement par défaut (`limit=50`) strictement identique.

---

### Étape 2 — Modifier la logique de slicing dans `search.py`

**Ligne actuelle :**
```python
ids_limited = ids_total[:limit]
```

**Nouvelle logique :**
```python
ids_limited = ids_total if limit is None else ids_total[:limit]
```

Invariants conservés :
- `ids_limited` est toujours une `list` (jamais `None`, jamais un `set`)
- `candidate_count = len(ids_total)` — calculé sur la totalité, avant application de `limit`
- `ids_total` est trié (`sorted(candidate_ids)`) — inchangé
- `strategy_used`, `fallback_reason`, `filters`, `query` — inchangés

---

### Étape 3 — Mettre à jour la docstring de `search_documents` dans `search.py`

Ligne actuelle dans la docstring :

```
document_ids    — liste triée de document_id (tronquée à limit)
```

À remplacer par :

```
document_ids    — liste triée de document_id (tronquée à limit, ou complète si limit=None)
```

Et la section `Invariants` :

```
- document_ids est toujours une liste (jamais None, jamais un set)
- candidate_count >= len(document_ids)
- si limit=None : candidate_count == len(document_ids)
```

---

### Étape 4 — Ajouter 3 tests dans `test_search.py`

Ajouter une nouvelle section `# Tests — limit=None` à la fin du fichier de tests,
après la section existante `# Tests — limit et candidate_count`.

**Test 1 : `test_limit_none_db_none`**
- Appel : `search_documents("quelque chose", None, limit=None)`
- Assertions :
  - `document_ids == []`
  - `candidate_count == 0`
  - pas d'exception
  - `isinstance(document_ids, list)` ✓

**Test 2 : `test_limit_none_returns_all_candidates`**
- Setup : base avec au moins 2 candidats (réutiliser `make_search_db()`)
- Requête LIKE large garantissant ≥ 2 résultats (ex. `"rapport"` → plusieurs candidats)
- Appel : `search_documents("rapport", db_path, limit=None)`
- Assertions :
  - `len(document_ids) == candidate_count`
  - `candidate_count >= 1`
  - `isinstance(document_ids, list)` ✓
  - `document_ids == sorted(document_ids)` ✓ (tri conservé)

**Test 3 : `test_limit_none_vs_large_limit`**
- Setup : même base
- Appel 1 : `search_documents("rapport", db_path, limit=None)`
- Appel 2 : `search_documents("rapport", db_path, limit=99999)`
- Assertion : `result_none["document_ids"] == result_large["document_ids"]`
  (équivalence fonctionnelle entre `limit=None` et une valeur arbitrairement grande)

---

### Étape 5 — Vérifications finales

Depuis `doc-platform/` :

```bash
# Tests document_search (≥11 tests après ajout des 3 nouveaux)
python -m pytest packages/core/document_search/tests/ -v

# Tests document_reader (31 tests, non modifiés — vérification non-régression)
python -m pytest packages/core/document_reader/tests/ -v
```

Depuis `rag-admin/` :

```bash
# Tests rag-admin (33 tests, aucun fichier touché — vérification non-régression)
python -m pytest tests/test_sqlite_reader.py tests/test_build_doc_key.py -v
```

---

## Impact sur T027

Une fois ce plan exécuté, le plan T027 devra utiliser `limit=None` au lieu de `limit=99999`
dans l'appel à `search_documents`. La ligne concernée dans T027-plan.md :

```
search_result = search_documents(user_query, SQLITE_DB_PATH, limit=99999)
```

deviendra :

```
search_result = search_documents(user_query, SQLITE_DB_PATH, limit=None)
```

Cette mise à jour de T027 est hors périmètre du présent plan.

---

## Contraintes

- `document_reader/`, `__init__.py` de `document_search`, `models.py` : hors périmètre
- `rag_api.py`, `sqlite_reader.py` : hors périmètre
- Logique de cascade structured / like / none : inchangée
- Format de retour (6 clés) : inchangé
- Comportement `limit=int` : strictement identique

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| `ids_total[:None]` serait équivalent à `ids_total` en Python — mais moins lisible | — | Utiliser `if limit is None` explicitement (plus clair) |
| `candidate_count >= len(document_ids)` devient `==` pour `limit=None` — rupture d'invariant documenté | Nul | L'invariant `>=` reste vrai ; ajouter `==` comme cas particulier dans la docstring |
| Impact sur un futur appelant qui passerait `limit=0` | Nul | `limit=0` → `ids_limited = []` (comportement inchangé du slicing Python) |

---

## Hors scope

- Modification de `document_reader`
- Modification de `rag_api.py`
- Nouveau paramètre autre que `limit`
- Changement du comportement de la cascade
- Refactor de `search.py`
- Typage `Optional[int]` (non requis, `int | None` suffit en Python 3.10+)

---

## Critères d'acceptation

- `search_documents(q, db, limit=None)` retourne tous les candidats sans troncature
- `len(document_ids) == candidate_count` quand `limit=None`
- `search_documents(q, db, limit=50)` : comportement strictement identique à avant
- `search_documents(q, db)` (défaut) : comportement strictement identique à avant
- `document_ids` est toujours une `list` (jamais `None`, `set`)
- Tests `document_search` : ≥ 11/11 ✓
- Tests `document_reader` : 31/31 ✓ (non modifiés)
- Tests `rag-admin` : 33/33 ✓ (non modifiés)
