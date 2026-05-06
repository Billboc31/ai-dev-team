# Plan - T025

## Objectif

Extraire les fonctions génériques de lecture SQLite depuis `rag-admin/sqlite_reader.py` vers un nouveau module `doc-platform/packages/core/document_reader/`, sans modifier aucun comportement fonctionnel.

`rag-admin/sqlite_reader.py` devient un adaptateur mince qui importe depuis `core` et conserve uniquement `enrich_docs_from_sqlite`, qui est spécifique au type `AggregatedDocument` de rag-admin.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `doc-platform/packages/core/__init__.py` | Créer (vide) |
| `doc-platform/packages/core/document_reader/__init__.py` | Créer — expose les symboles publics |
| `doc-platform/packages/core/document_reader/repository.py` | Créer — `fetch_document`, `fetch_sources` |
| `doc-platform/packages/core/document_reader/filters.py` | Créer — constantes, `_normalize`, `extract_query_filters`, `fetch_candidate_document_ids`, `fetch_candidates_structured` |
| `doc-platform/packages/core/document_reader/models.py` | Créer — fichier vide réservé (extension future) |
| `doc-platform/packages/core/document_reader/tests/__init__.py` | Créer (vide) |
| `doc-platform/packages/core/document_reader/tests/test_repository.py` | Créer — tests de `fetch_document` et `fetch_sources` (portés depuis rag-admin) |
| `doc-platform/packages/core/document_reader/tests/test_filters.py` | Créer — tests de `extract_query_filters`, `fetch_candidate_document_ids`, `fetch_candidates_structured` (portés depuis rag-admin) |
| `rag-admin/sqlite_reader.py` | Modifier — supprimer les fonctions migrées, ajouter imports depuis core, conserver `enrich_docs_from_sqlite` |
| `rag-admin/tests/test_sqlite_reader.py` | Modifier — adapter les imports (depuis core pour les fonctions migrées) |

`rag_api.py` n'est **pas** à modifier : il continue d'importer depuis `sqlite_reader`, qui re-exporte depuis core.

---

## Étapes

### Étape 1 — Inventaire des fonctions à migrer vs. à conserver

Classifier les 6 fonctions de `sqlite_reader.py` :

**À déplacer vers `packages/core` (génériques, sans dépendance aux types RAG) :**

| Fonction | Destination |
|---|---|
| `fetch_document(document_id, db_path)` | `repository.py` |
| `fetch_sources(document_id, db_path)` | `repository.py` |
| `extract_query_filters(query)` | `filters.py` |
| `fetch_candidate_document_ids(query, db_path)` | `filters.py` |
| `fetch_candidates_structured(filters, db_path)` | `filters.py` |

**Constantes et helpers à déplacer avec les fonctions :**

| Symbole | Destination |
|---|---|
| `_normalize(text)` | `filters.py` |
| `_DOC_TYPES` | `filters.py` |
| `_KNOWN_EMITTERS` | `filters.py` |
| `_DOC_TYPES_NORM` | `filters.py` |

**À conserver dans `rag-admin/sqlite_reader.py` (spécifique à `AggregatedDocument`) :**

| Fonction | Raison |
|---|---|
| `enrich_docs_from_sqlite(docs, db_path)` | Opère sur le type `AggregatedDocument` propre à rag-admin |

**Hors scope (non encore implémentées dans sqlite_reader.py) :**
- `get_chunks_by_document` — absente de `sqlite_reader.py` → non migrée
- lecture historique `ingestions` — absente de `sqlite_reader.py` → non migrée

---

### Étape 2 — Créer la structure `packages/core/document_reader/` dans doc-platform

Créer les répertoires et fichiers suivants :

```
doc-platform/packages/core/__init__.py          (vide)
doc-platform/packages/core/document_reader/
    __init__.py
    repository.py
    filters.py
    models.py                                   (vide, réservé)
    tests/
        __init__.py                             (vide)
        test_repository.py
        test_filters.py
```

---

### Étape 3 — Créer `repository.py`

Copier depuis `sqlite_reader.py` les fonctions `fetch_document` et `fetch_sources`, en y apportant uniquement les ajustements nécessaires :

- Remplacer `logger = logging.getLogger("rag_api.sqlite_reader")` par `logger = logging.getLogger("core.document_reader.repository")`
- Conserver les signatures, requêtes SQL, gestion d'erreur et comportement de retour à l'identique
- Conserver `from __future__ import annotations`
- Imports : `logging`, `sqlite3` uniquement

---

### Étape 4 — Créer `filters.py`

Copier depuis `sqlite_reader.py` :
- `import re`, `import unicodedata`, `import logging`, `import sqlite3`
- Les 4 constantes / helpers : `_DOC_TYPES`, `_KNOWN_EMITTERS`, `_DOC_TYPES_NORM`, `_normalize`
- Les 3 fonctions : `extract_query_filters`, `fetch_candidate_document_ids`, `fetch_candidates_structured`

Remplacer `logger = logging.getLogger("rag_api.sqlite_reader")` par `logger = logging.getLogger("core.document_reader.filters")`.

Conserver signatures, requêtes SQL et comportement à l'identique.

---

### Étape 5 — Créer `__init__.py` du package `document_reader`

Exposer tous les symboles publics nécessaires à rag-admin :

```python
from .repository import fetch_document, fetch_sources
from .filters import (
    extract_query_filters,
    fetch_candidate_document_ids,
    fetch_candidates_structured,
)

__all__ = [
    "fetch_document",
    "fetch_sources",
    "extract_query_filters",
    "fetch_candidate_document_ids",
    "fetch_candidates_structured",
]
```

---

### Étape 6 — Adapter `rag-admin/sqlite_reader.py`

Transformer `sqlite_reader.py` en adaptateur mince :

1. **Remplacer** les définitions des 5 fonctions migrées par des imports depuis `packages.core.document_reader`, via un mécanisme robuste identique au pattern existant dans `rag_api.py` :

```python
try:
    from packages.core.document_reader import (
        fetch_document,
        fetch_sources,
        extract_query_filters,
        fetch_candidate_document_ids,
        fetch_candidates_structured,
    )
except ModuleNotFoundError:
    import sys as _sys
    import os as _os
    # Chemin vers la racine de doc-platform (sibling de rag-admin)
    _sys.path.insert(0, _os.path.join(_os.path.dirname(_os.path.abspath(__file__)), "..", "doc-platform"))
    from packages.core.document_reader import (
        fetch_document,
        fetch_sources,
        extract_query_filters,
        fetch_candidate_document_ids,
        fetch_candidates_structured,
    )
```

2. **Supprimer** les imports `re`, `unicodedata` et les constantes/helpers (`_DOC_TYPES`, etc.) qui ne sont plus utilisés localement.

3. **Conserver** `enrich_docs_from_sqlite` dans son état actuel — elle appelle `fetch_document` et `fetch_sources`, désormais importées depuis core.

4. **Conserver** la docstring et le logger existants, en les ajustant si nécessaire.

5. **Conserver** `from __future__ import annotations`, `logging`, `sqlite3` si encore utilisés.

---

### Étape 7 — Porter les tests vers `packages/core/document_reader/tests/`

**`test_repository.py` :** Porter depuis `rag-admin/tests/test_sqlite_reader.py` les tests couvrant `fetch_document` et `fetch_sources` (10 tests T018).

- Copier les helpers `make_db_with_data`, `make_empty_db`, `DDL_DOCUMENTS`, `DDL_SOURCES`
- Adapter l'import : `from packages.core.document_reader import fetch_document, fetch_sources`
- Conserver tous les cas de test à l'identique

**`test_filters.py` :** Porter depuis `rag-admin/tests/test_sqlite_reader.py` les tests couvrant `extract_query_filters`, `fetch_candidate_document_ids`, `fetch_candidates_structured` (10 tests T021 + 13 tests T023).

- Adapter l'import : `from packages.core.document_reader import extract_query_filters, fetch_candidate_document_ids, fetch_candidates_structured`
- Conserver tous les cas de test à l'identique

---

### Étape 8 — Adapter `rag-admin/tests/test_sqlite_reader.py`

Mettre à jour les imports du fichier :

```python
# Avant
from sqlite_reader import (
    fetch_document,
    fetch_sources,
    enrich_docs_from_sqlite,
    fetch_candidate_document_ids,
    extract_query_filters,
    fetch_candidates_structured,
)
```

```python
# Après
from sqlite_reader import enrich_docs_from_sqlite
from packages.core.document_reader import (
    fetch_document,
    fetch_sources,
    fetch_candidate_document_ids,
    extract_query_filters,
    fetch_candidates_structured,
)
```

Adapter le mécanisme de résolution `sys.path` en tête de fichier pour inclure le chemin vers `doc-platform`.

---

### Étape 9 — Vérifications finales

Exécuter dans l'ordre :

1. `python -c "import rag_api; print('OK')"` depuis `rag-admin/`
2. `python -m pytest tests/test_sqlite_reader.py -v` depuis `rag-admin/`
3. `python -m pytest packages/core/document_reader/tests/ -v` depuis `doc-platform/`

---

## Contraintes

- Requêtes SQL identiques — aucune modification de la logique SQL
- Signatures de fonctions identiques — aucun changement d'interface
- `rag_api.py` ne doit pas être modifié
- `enrich_docs_from_sqlite` reste dans `rag-admin/sqlite_reader.py`
- Aucune nouvelle dépendance externe (stdlib uniquement : `sqlite3`, `re`, `unicodedata`, `logging`)
- Le mécanisme d'import robuste (try/except + sys.path) est le même que l'existant
- Pas de refactor opportuniste dans les fonctions migrées

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| Résolution du chemin `doc-platform` depuis `rag-admin` cassée selon l'environnement | Modérée | Utiliser `os.path.abspath(__file__)` + `..` pour construire un chemin relatif robuste ; documenter la structure attendue |
| Logger renommé casse un filtre de log existant | Faible | Signaler dans le résumé de changement ; aucun test ne dépend du nom du logger |
| Tests portés vers core échouent à cause d'un DDL divergent (schema.py vs DDL inline dans les tests) | Faible | Les tests core créent leur propre base temporaire inline — indépendant de schema.py |
| Doublon de DDL entre tests core et tests rag-admin | Acceptable | Pas de déduplication dans ce ticket (hors scope) ; signaler comme dette technique |
| `enrich_docs_from_sqlite` casse si `fetch_document`/`fetch_sources` changent d'interface | Faible | Les interfaces sont préservées à l'identique |

---

## Hors scope

- Lire les tables `chunks` ou `ingestions` (non présentes dans `sqlite_reader.py` actuel)
- Modifier le schéma SQLite
- Créer une API REST ou une webapp
- Refactor global de `rag-admin`
- Ajouter un `pyproject.toml` ou un système de packaging formel pour `packages/core`
- Modifier la logique de filtrage ou de retrieval RAG
- Modifier `rag_api.py`

---

## Critères d'acceptation

- `doc-platform/packages/core/document_reader/` existe avec `repository.py`, `filters.py`, `models.py`, `__init__.py`
- Les 5 fonctions génériques ne sont plus définies dans `rag-admin/sqlite_reader.py` (seulement importées depuis core)
- `enrich_docs_from_sqlite` reste définie dans `rag-admin/sqlite_reader.py` et fonctionne correctement
- `rag_api.py` n'est pas modifié et reste importable sans erreur
- `python -m pytest tests/test_sqlite_reader.py` passe depuis `rag-admin/`
- `python -m pytest packages/core/document_reader/tests/` passe depuis `doc-platform/`
- Comportements T018/T021/T023/T024 identiques (logique de filtrage, enrichissement, fallback)
