# Plan de migration — rag-admin vers le monorepo doc-platform

Document de référence pour la migration de `rag-admin` dans `doc-platform/services/rag-admin/`.
Lisible sans contexte externe. Ne contient aucune modification de code.

Préparé dans le cadre du ticket T030.

---

## 1. État actuel

### Emplacement

`rag-admin` est physiquement situé en dehors du monorepo :

```
~/rag-admin/          ← service en production, hors doc-platform
~/doc-platform/       ← monorepo (packages/core consommé par rag-admin)
```

Le service s'exécute en production depuis `~/rag-admin/`. Il consomme des librairies
situées dans `~/doc-platform/packages/core/` via des manipulations manuelles de `sys.path`.

### Rôle du service

`rag-admin` est le backend RAG personnel. Il expose une API FastAPI compatible OpenAI,
consommée par une WebUI locale. Son rôle est triple :

1. **Retrieval** — interroge ChromaDB (sémantique + lexical) pour trouver des chunks pertinents
2. **Agrégation** — regroupe les chunks par document, enrichit les métadonnées depuis SQLite
3. **Génération** — construit un contexte et appelle un LLM local (Ollama/Qwen) pour formuler la réponse

Il ne gère pas l'indexation (déléguée à `life-rag`).

### Fichiers applicatifs

| Fichier | Rôle | Statut |
|---|---|---|
| `rag_api.py` | API principale FastAPI v3.1.0. Point d'entrée unique. Contient le routing, le retrieval, l'agrégation, les prompts, les appels Ollama. | Actif — production |
| `sqlite_reader.py` | Adaptateur SQLite. Re-exporte 5 fonctions de `packages.core.document_reader`. Ajoute `enrich_docs_from_sqlite()`. | Actif — consommé par `rag_api.py` |
| `ask_rag.py` | Script CLI de test RAG basique. Lit `meta['source']` et `meta['chunk_index']` — contrat différent de l'API. Utilise le package `ollama` non installé dans le venv actuel. | **Obsolète** — à supprimer ou archiver |
| `chroma_db/` | Base vectorielle persistante ChromaDB. Données runtime. | Ne pas migrer dans le monorepo |
| `tests/` | 3 fichiers de tests unitaires. | Actifs — à migrer avec le service |
| `docs/` | Documentation locale (architecture, runbook, contrats, etc.) | À fusionner dans `doc-platform/docs/` |
| `plans/` | Plans T001–T029 | À archiver dans `doc-platform/plans/` |
| `.venv/` | Environnement virtuel Python 3.14 | Ne pas migrer — recréer dans le nouvel emplacement |

### Endpoints exposés

Tous définis dans `rag_api.py`. **Ne pas modifier.**

| Endpoint | Méthode | Rôle |
|---|---|---|
| `/v1/chat/completions` | POST | Point d'entrée principal. Format OpenAI. Route vers mode LLM pur, RAG ou listing selon la requête. Consommé par la WebUI avec le modèle public `qwen-rag-api`. |
| `/health` | GET | Statut de l'API et configuration active (modèles, chemins Chroma). |
| `/debug/models` | GET | Modèles Ollama configurés et disponibles. |
| `/debug/retrieve` | POST | Retrieval complet sans appel LLM. Utile pour inspecter les résultats bruts. |
| `/documents/search` | POST | Délègue à `packages.core.document_search.search_documents`. Retourne 6 champs : `query`, `filters`, `strategy_used`, `document_ids`, `candidate_count`, `fallback_reason`. |
| `/documents/{document_id}` | GET | Retourne `document` + `sources` depuis SQLite via `sqlite_reader`. 404 si introuvable. |

---

## 2. Structure cible

La cible est définie par `docs/monorepo-structure.md` (T013) : `services/rag-admin/` pour tout service
exposant une API ou contenant de la logique métier.

```
doc-platform/
  services/
    rag-admin/
      rag_api.py                   ← migrer (source : ~/rag-admin/rag_api.py)
      sqlite_reader.py             ← migrer (source : ~/rag-admin/sqlite_reader.py)
      tests/
        test_build_doc_key.py      ← migrer
        test_documents_search_endpoint.py  ← migrer
        test_sqlite_reader.py      ← migrer
      README.md                    ← créer en T031
      .env.example                 ← créer en T034
      requirements.txt             ← créer en T034
```

Éléments **exclus** de la migration dans le monorepo :

| Élément | Raison |
|---|---|
| `chroma_db/` | Données runtime — chemin configurable via `CHROMA_PATH` |
| `.venv/` | Recréer dans `services/rag-admin/` avec `requirements.txt` (T034) |
| `ask_rag.py` | Script obsolète — package `ollama` absent du venv, contrat métadonnées dépassé |
| `docs/` | À fusionner manuellement dans `doc-platform/docs/` — hors scope T031 |
| `plans/T001–T029` | À archiver dans `doc-platform/plans/` — hors scope T031 |

---

## 3. Dépendances actuelles

### 3.1 Imports vers `doc-platform/packages/core`

Deux imports critiques depuis le code applicatif, résolus via des blocs try/except fragiles :

#### Dans `rag_api.py` (lignes 26–34)

```python
try:
    from packages.core.document_search import search_documents
except ModuleNotFoundError:
    import sys as _sys
    import os as _os
    _ds_path = _os.path.join(_os.path.dirname(_os.path.abspath(__file__)), "..", "doc-platform")
    if _ds_path not in _sys.path:
        _sys.path.insert(0, _ds_path)
    from packages.core.document_search import search_documents
```

Hypothèse : `rag-admin` est un voisin de `doc-platform` dans `~/`. Si l'emplacement change, le chemin relatif `../doc-platform` est cassé.

#### Dans `sqlite_reader.py` (lignes 20–37)

```python
try:
    from packages.core.document_reader import (
        extract_query_filters, fetch_candidate_document_ids,
        fetch_candidates_structured, fetch_document, fetch_sources,
    )
except ModuleNotFoundError:
    _core_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "doc-platform")
    sys.path.insert(0, _core_path)
    from packages.core.document_reader import (...)
```

Même fragilité. Les 5 fonctions importées sont :
- `extract_query_filters`
- `fetch_candidate_document_ids`
- `fetch_candidates_structured`
- `fetch_document`
- `fetch_sources`

#### Dans `tests/test_sqlite_reader.py` (lignes 21–23)

```python
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), ".."))
sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "..", "doc-platform"))
```

Double insertion manuelle : une pour résoudre `sqlite_reader`, une pour résoudre `packages.core`.
Suppose que `rag-admin` et `doc-platform` sont voisins dans `~/`.

### 3.2 Imports locaux

| Import | Depuis | Dans |
|---|---|---|
| `from sqlite_reader import enrich_docs_from_sqlite, fetch_document, fetch_sources` | `rag_api.py` L18–24 | Import local avec fallback sys.path vers le répertoire du fichier |
| `RetrievedChunk`, `build_doc_key` | `tests/test_build_doc_key.py` | **Redéfinis localement** dans le fichier de test pour éviter d'importer `rag_api.py` (qui dépend de FastAPI, ChromaDB, etc.) |

### 3.3 Dépendances externes (venv Python 3.14)

Listées depuis `~/rag-admin/.venv/` via `pip freeze`. Aucun `requirements.txt` n'existe.

| Package | Version | Rôle |
|---|---|---|
| `fastapi` | 0.135.3 | Framework API |
| `uvicorn` | 0.42.0 | Serveur ASGI |
| `chromadb` | 1.5.5 | Base vectorielle |
| `requests` | 2.33.1 | Appels HTTP vers Ollama |
| `pydantic` | 2.12.5 | Validation schémas Pydantic |
| `pydantic-settings` | 2.13.1 | Gestion des settings |
| `httpx` | 0.28.1 | Client HTTP (dépendance de FastAPI TestClient) |
| `python-dotenv` | 1.2.2 | Variables d'environnement |
| `pytest` | 9.0.3 | Tests |
| `watchfiles` | 1.1.1 | Rechargement auto Uvicorn |

**Note :** le package `ollama` (utilisé par `ask_rag.py`) est **absent** du venv — confirmation que `ask_rag.py` est obsolète.

### 3.4 Variables d'environnement

Toutes lues dans `rag_api.py` via `os.getenv()` ou `os.environ.get()`.

| Variable | Valeur par défaut | Rôle | Risque migration |
|---|---|---|---|
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | URL instance Ollama locale | Aucun |
| `OLLAMA_CHAT_MODEL` | `qwen3:14b` | Modèle LLM | Aucun |
| `OLLAMA_EMBED_MODEL` | `mxbai-embed-large:latest` | Modèle d'embedding | Aucun |
| `PUBLIC_API_MODEL_NAME` | `qwen-rag-api` | Alias public exposé à la WebUI | Aucun |
| `CHROMA_PATH` | `~/rag-admin/chroma_db` | **Chemin absolu vers la base Chroma** | **Élevé** — valeur par défaut ancrée sur l'emplacement actuel |
| `CHROMA_COLLECTION` | `documents` | Nom de la collection Chroma | Aucun |
| `DOC_PLATFORM_DB_PATH` | `None` | Chemin vers la base SQLite (optionnel) | Aucun |
| `TOP_K_RAG_VARIANT` | `12` | Nombre de chunks par variante (mode RAG) | Aucun |
| `TOP_K_RAG_FINAL` | `8` | Chunks retenus après déduplication (mode RAG) | Aucun |
| `TOP_K_LISTING_VARIANT` | `40` | Chunks par variante (mode listing) | Aucun |
| `TOP_K_LISTING_FINAL_DOCS` | `50` | Documents affichés (mode listing) | Aucun |
| `MAX_CONTEXT_CHARS_RAG` | `16000` | Limite contexte LLM (mode RAG) | Aucun |
| `MAX_CONTEXT_CHARS_LISTING` | `12000` | Limite contexte LLM (mode listing) | Aucun |
| `MIN_RAG_SCORE` | `0.30` | Seuil de pertinence minimum (mode RAG) | Aucun |
| `REQUEST_TIMEOUT` | `120` | Timeout des appels HTTP Ollama | Aucun |
| `LOG_LEVEL` | `INFO` | Niveau de journalisation | Aucun |

### 3.5 Chemins sensibles

| Chemin | Localisation | Type | Action requise |
|---|---|---|---|
| `~/rag-admin/chroma_db` | Valeur par défaut de `CHROMA_PATH` | Chemin runtime absolu | Définir `CHROMA_PATH` explicitement dans l'env de production après migration |
| `../doc-platform` | `rag_api.py` L31, `sqlite_reader.py` L29 | Chemin relatif fragile | Supprimer en T032 |
| `../../doc-platform` | `tests/test_sqlite_reader.py` L23 | Chemin relatif fragile | Supprimer en T033 |

---

## 4. Points de friction

### 4.1 sys.path hacks — gravité haute

Trois fichiers manipulent `sys.path` manuellement pour résoudre les imports cross-repo.

| Fichier | Lignes | Insertion | Hypothèse cassante |
|---|---|---|---|
| `rag_api.py` | 18–34 | `../doc-platform` | `rag-admin` doit être un voisin direct de `doc-platform` dans `~/` |
| `sqlite_reader.py` | 20–37 | `../doc-platform` | Même hypothèse |
| `tests/test_sqlite_reader.py` | 21–23 | `..` + `../../doc-platform` | Double hypothèse de voisinage |

**Conséquence :** si `rag-admin` est déplacé dans `services/rag-admin/`, ces chemins relatifs deviennent
`../../..` et pointent hors du monorepo. Les imports cassent immédiatement.

**Solution cible (T032) :** une fois dans le monorepo, `doc-platform/` est la racine — les imports
`packages.core.*` fonctionnent nativement si `pythonpath = ["."]` est déclaré dans `pyproject.toml`
ou si le venv est configuré avec la racine du monorepo comme `PYTHONPATH`.

### 4.2 Chroma initialisé au module-level — gravité haute

```python
# rag_api.py — lignes 96–97
chroma_client = chromadb.PersistentClient(path=CHROMA_PATH)
collection = chroma_client.get_collection(CHROMA_COLLECTION)
```

Ces deux lignes s'exécutent à l'**import** du module. Sans base Chroma présente à `CHROMA_PATH`,
`import rag_api` lève une exception. Les tests ne peuvent importer `rag_api` qu'avec un mock
de `chromadb.PersistentClient` posé **avant** l'import :

```python
# Pattern requis dans les tests (voir test_documents_search_endpoint.py)
with patch("chromadb.PersistentClient", chroma_mock):
    import rag_api as mod
```

**Conséquence :** toute suite de tests qui importe `rag_api` sans mock préalable échoue.
Ce comportement doit être documenté dans le `README.md` du service (T031).

### 4.3 Tests dépendants du contexte d'exécution — gravité haute

| Fichier de test | Dépendance de contexte | Mécanisme |
|---|---|---|
| `test_sqlite_reader.py` | Résolution de `sqlite_reader` + `packages.core.document_reader` | 2 × `sys.path.insert` manuels (L21–23) |
| `test_documents_search_endpoint.py` | Chroma absent → mock obligatoire avant import | `patch("chromadb.PersistentClient", ...)` dans la fixture `client` |
| `test_build_doc_key.py` | Import de `rag_api` évité délibérément | `RetrievedChunk` et `build_doc_key` **redéfinis localement** dans le test |

`test_build_doc_key.py` adopte la stratégie la plus robuste : il redéfinit localement les dataclasses
et fonctions testées pour ne jamais importer `rag_api.py`. À conserver tel quel.

### 4.4 `CHROMA_PATH` ancré sur l'emplacement actuel — gravité moyenne

La valeur par défaut de `CHROMA_PATH` est `~/rag-admin/chroma_db`. Cette valeur est codée en dur
et référence l'emplacement **actuel** du service. Après migration, si la variable n'est pas redéfinie
dans l'environnement, l'API cherchera la base à l'ancien emplacement.

**Action requise en T031 :** documenter dans le `README.md` que `CHROMA_PATH` doit être défini
explicitement dans l'environnement de production.

### 4.5 Absence de fichier de packaging — gravité moyenne

`~/rag-admin/` ne contient ni `requirements.txt` ni `pyproject.toml`. Les dépendances sont
implicites au venv local. Il est impossible de recréer l'environnement de manière reproductible
sans inspecter `pip freeze`.

**Action différée à T034 :** créer `requirements.txt` à partir du `pip freeze` actuel.

### 4.6 `ask_rag.py` — gravité faible, statut : obsolète

`ask_rag.py` utilise :
- le package `ollama` (absent du venv actuel)
- `meta['source']` au lieu de `meta['file_name']` (contrat Chroma dépassé depuis T008)
- `chromadb.PersistentClient(path="./chroma_db")` — chemin relatif au CWD

**Décision recommandée :** ne pas migrer `ask_rag.py`. Le supprimer ou l'archiver hors monorepo.

### 4.7 `@app.on_event("startup")` déprécié — gravité faible

```python
# rag_api.py — ligne 1131
@app.on_event("startup")
def startup_check() -> None: ...
```

`@app.on_event` est déprécié dans FastAPI récent, à remplacer par le pattern `lifespan`.
Non bloquant pour la migration — hors scope T031–T034, à traiter dans un ticket dédié.

---

## 5. Stratégie de migration progressive

L'objectif est de ne jamais casser la production. Chaque étape est autonome, réversible
et non-destructive vis-à-vis des étapes suivantes.

### Vue d'ensemble

```
T030  →  T031  →  T032  →  T033  →  T034  →  T035
 Doc     Copie   Imports   Tests    Pkg      Features
```

### T031 — Copier rag-admin dans services/rag-admin/

**Périmètre :**
- Copier `rag_api.py`, `sqlite_reader.py`, `tests/` dans `doc-platform/services/rag-admin/`
- Créer `services/rag-admin/README.md` (rôle du service, démarrage, variables d'env)
- Vérifier que les tests passent depuis le nouvel emplacement (sys.path hacks adaptés si nécessaire)
- Ne pas supprimer `~/rag-admin/` — le service reste en production à son emplacement actuel

**Critère de sortie :** `pytest services/rag-admin/tests/` passe sans erreur depuis la racine du monorepo.

**Risque principal :** les chemins relatifs dans les sys.path hacks (`../doc-platform`) deviennent
`../../..` depuis `services/rag-admin/`, ils doivent être ajustés pour pointer vers la racine
du monorepo. Ce n'est pas encore le nettoyage définitif (T032), juste une adaptation minimale.

### T032 — Stabiliser les imports

**Périmètre :**
- Supprimer les blocs try/except sys.path dans `rag_api.py` et `sqlite_reader.py`
- Configurer `PYTHONPATH` ou `pyproject.toml [tool.pytest] pythonpath` pour que `packages.core.*`
  soit résolvable nativement depuis la racine du monorepo
- Aucune modification fonctionnelle

**Critère de sortie :** aucun `sys.path.insert` dans le code applicatif. Les imports `packages.core.*`
fonctionnent sans manipulation manuelle.

### T033 — Supprimer les hacks sys.path des tests

**Périmètre :**
- Supprimer les `sys.path.insert` manuels dans `tests/test_sqlite_reader.py`
- Utiliser `conftest.py` ou la configuration `pythonpath` de pytest pour résoudre les chemins
- Aucune modification de la logique des tests

**Critère de sortie :** les tests tournent depuis n'importe quel répertoire sans manipulation de path.

### T034 — Packaging explicite

**Périmètre :**
- Créer `services/rag-admin/requirements.txt` à partir du `pip freeze` du venv actuel
- Créer `services/rag-admin/.env.example` documentant les 16 variables d'environnement
- Documenter dans `README.md` la procédure de démarrage depuis le monorepo

**Critère de sortie :** un développeur peut installer les dépendances et démarrer le service
uniquement à partir du contenu de `services/rag-admin/`.

### T035 — Reprendre les features produit

**Périmètre :** développement normal. Le service est stable dans le monorepo.
`~/rag-admin/` peut alors être archivé ou supprimé.

---

## 6. Critères de réussite de la migration

Ces critères sont vérifiables objectivement à la fin de T034.

| Critère | Vérification |
|---|---|
| `rag-admin` importable depuis `services/rag-admin/` | `python -c "import rag_api"` depuis `services/rag-admin/` sans erreur |
| Tests existants passants sans modifier leur logique | `pytest services/rag-admin/tests/` → 0 erreur, 0 failure |
| Endpoints inchangés | Les 6 endpoints retournent les mêmes réponses qu'avant migration |
| `document_reader` et `document_search` consommés sans hack | Aucun `sys.path.insert` dans `rag_api.py` ni `sqlite_reader.py` |
| `CHROMA_PATH` ne référence plus `~/rag-admin/chroma_db` dans le code source | `grep -r "rag-admin/chroma_db" services/rag-admin/` → 0 résultat |
| Aucun changement fonctionnel | Comportement observable identique (WebUI, endpoints, logs) |
| `README.md` présent | `services/rag-admin/README.md` existe et décrit le démarrage |
| `requirements.txt` présent | `services/rag-admin/requirements.txt` existe et liste les dépendances réelles |

---

## 7. Préparation de T031

T031 peut démarrer immédiatement sur la base de ce document.

### Fichiers à copier (ne pas supprimer les originaux)

| Source | Destination |
|---|---|
| `~/rag-admin/rag_api.py` | `doc-platform/services/rag-admin/rag_api.py` |
| `~/rag-admin/sqlite_reader.py` | `doc-platform/services/rag-admin/sqlite_reader.py` |
| `~/rag-admin/tests/test_build_doc_key.py` | `doc-platform/services/rag-admin/tests/test_build_doc_key.py` |
| `~/rag-admin/tests/test_documents_search_endpoint.py` | `doc-platform/services/rag-admin/tests/test_documents_search_endpoint.py` |
| `~/rag-admin/tests/test_sqlite_reader.py` | `doc-platform/services/rag-admin/tests/test_sqlite_reader.py` |

### Fichiers à créer en T031

| Fichier | Contenu minimal |
|---|---|
| `services/rag-admin/README.md` | Rôle du service, démarrage (`uvicorn rag_api:app`), variables d'env obligatoires |

### Adaptation minimale des sys.path en T031

Les chemins relatifs `../doc-platform` dans `rag_api.py` et `sqlite_reader.py` deviennent
invalides depuis `services/rag-admin/`. L'adaptation minimale pour T031 est de les remplacer
par le chemin depuis la racine du monorepo. Le nettoyage définitif est différé à T032.

### Point de vigilance en T031

`CHROMA_PATH` par défaut est `~/rag-admin/chroma_db`. La base Chroma ne doit **pas** être
déplacée en T031 — configurer `CHROMA_PATH` explicitement dans l'environnement de test
pour pointer vers la base existante.

---

## Annexe — Inventaire des fichiers de tests

### `tests/test_build_doc_key.py`

- Stratégie : redéfinit localement `RetrievedChunk` et `build_doc_key` — aucune dépendance externe
- Dépendances : `logging`, `dataclasses`, `unittest.mock` — stdlib uniquement
- Risque de migration : **nul**

### `tests/test_documents_search_endpoint.py`

- Stratégie : mock de `chromadb.PersistentClient` posé avant import de `rag_api`
- Dépendances : `fastapi.testclient`, `chromadb`, `pytest`, `unittest.mock`
- Risque de migration : **faible** — le mock doit rester posé avant l'import ; sensible à l'ordre d'import

### `tests/test_sqlite_reader.py`

- Stratégie : 2 × `sys.path.insert` pour résoudre `sqlite_reader` et `packages.core.document_reader`
- Dépendances : `sqlite3` stdlib, `packages.core.document_reader` (via sys.path)
- Risque de migration : **élevé** — les deux chemins relatifs cassent dès que l'emplacement change
