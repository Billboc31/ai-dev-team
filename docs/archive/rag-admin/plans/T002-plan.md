# Plan T002 - Documenter le runbook de rag-admin

## Objectif

Créer `docs/runbook.md` : un document factuel et minimaliste permettant à quelqu'un de lancer rag-admin, vérifier qu'il fonctionne et comprendre ses dépendances sans lire le code source.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/runbook.md` | Créer (fichier inexistant) |

Aucun autre fichier ne doit être modifié.

---

## Étapes

### 1. Documenter les prérequis

Lister ce qui doit être présent avant de lancer l'API :

- **Python** — version compatible avec `fastapi`, `chromadb`, `pydantic`
- **Packages Python** — à installer manuellement (pas de `requirements.txt` dans le projet) :
  - `fastapi`
  - `uvicorn`
  - `chromadb`
  - `requests`
  - `pydantic`
  - `pypdf` (pour `index_docs.py` uniquement)
  - `ollama` (pour `ask_rag.py` et `index_docs.py` uniquement)
- **Ollama** — serveur local actif avec les deux modèles suivants disponibles :
  - modèle chat : `qwen3:8b`
  - modèle embedding : `mxbai-embed-large:latest`
- **ChromaDB persistant** — le dossier `chroma_db/` doit exister et contenir la collection `documents`

> **Hypothèse à signaler** : il n'existe pas de `requirements.txt`. La liste des packages est inférée depuis les imports des fichiers Python.

---

### 2. Documenter le lancement de l'API

Commande de démarrage (à documenter telle quelle, sans modification) :

```bash
uvicorn rag_api:app --host 0.0.0.0 --port 8000
```

Préciser :
- Le répertoire de travail attendu : racine du projet (`~/rag-admin/`)
- Ce qui se passe au démarrage : `validate_ollama_models()` est appelée — si les modèles Ollama sont absents, l'API refuse de démarrer et lève une exception

---

### 3. Documenter les variables d'environnement

Toutes issues de `rag_api.py`. Toutes ont des valeurs par défaut fonctionnelles.

| Variable | Défaut | Rôle |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | URL de l'instance Ollama locale |
| `OLLAMA_CHAT_MODEL` | `qwen3:8b` | Modèle LLM utilisé pour les réponses |
| `OLLAMA_EMBED_MODEL` | `mxbai-embed-large:latest` | Modèle d'embedding pour le retrieval |
| `PUBLIC_API_MODEL_NAME` | `qwen-rag-api` | Nom exposé à la WebUI dans les réponses |
| `CHROMA_PATH` | `~/rag-admin/chroma_db` | Chemin vers la base vectorielle persistante |
| `CHROMA_COLLECTION` | `documents` | Nom de la collection Chroma utilisée |
| `MIN_RAG_SCORE` | `0.30` | Seuil minimum de score sémantique en mode RAG |
| `LOG_LEVEL` | `INFO` | Niveau de log (`DEBUG`, `INFO`, `WARNING`…) |
| `REQUEST_TIMEOUT` | `120` | Timeout (secondes) des appels HTTP vers Ollama |

Les variables de tuning (`TOP_K_*`, `MAX_CONTEXT_CHARS_*`) existent mais ne sont pas critiques au démarrage. Les documenter en section secondaire dans le runbook.

---

### 4. Documenter les vérifications minimales

Séquence de vérification rapide après démarrage :

**4a. Health check**
```bash
curl http://localhost:8000/health
```
Réponse attendue : JSON avec `"status": "ok"` et les modèles configurés.

**4b. Vérification des modèles Ollama disponibles**
```bash
curl http://localhost:8000/debug/models
```
Réponse attendue : JSON listant `ollama_chat_model`, `ollama_embed_model` et `available_ollama_models`.

**4c. Test du retrieval sans LLM**
```bash
curl -X POST http://localhost:8000/debug/retrieve \
  -H "Content-Type: application/json" \
  -d '{"query": "quittance"}'
```
Réponse attendue : JSON avec `chunk_hits` et `aggregated_docs_displayed`. Permet de vérifier que Chroma répond et que le retrieval fonctionne.

**4d. Requête complète**
```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-rag-api",
    "messages": [{"role": "user", "content": "Bonjour, tu fonctionnes ?"}]
  }'
```
Réponse attendue : JSON OpenAI-like avec une réponse en français (mode LLM pur — la question ne contient pas de marqueurs personnels).

---

### 5. Documenter les scripts utilitaires

Scripts présents dans le projet mais hors du flux de production API :

| Script | Commande | Rôle | Statut |
|---|---|---|---|
| `ask_rag.py` | `python ask_rag.py "ta question"` | CLI de test RAG basique (contrat métadonnées différent de l'API) | Statut ambigu (dev / obsolète) |
| `index_docs.py` | `python index_docs.py` | Indexe les PDFs/textes du dossier `data/` vers Chroma | Hors périmètre de production (life-rag est l'indexeur officiel) |

---

### 6. Documenter les tests unitaires

```bash
python -m pytest tests/
```

Un seul fichier de test : `tests/test_build_doc_key.py`. Ne dépend pas de FastAPI, Chroma ni Ollama — peut être exécuté sans aucune dépendance externe active.

---

## Structure cible de `docs/runbook.md`

```
# Runbook - rag-admin

## Prérequis
## Lancer l'API
## Variables d'environnement
## Vérifications minimales
  ### Health check
  ### Modèles disponibles
  ### Test retrieval
  ### Requête complète
## Scripts utilitaires
## Tests unitaires
```

---

## Contraintes

- Rester strictement factuel — aucune commande inventée
- Ne pas modifier `rag_api.py` ni aucun fichier de code
- Ne pas créer d'autres fichiers que `docs/runbook.md`
- Ne pas proposer d'amélioration (pas de `requirements.txt` à créer, pas de script de démarrage à ajouter)

---

## Risques

- Il n'existe pas de `requirements.txt` → le Coder doit signaler cette hypothèse dans le runbook et indiquer que la liste des packages est inférée depuis les imports
- La commande `uvicorn` n'est pas documentée dans le projet → hypothèse standard Python/FastAPI, à signaler
- Le port 8000 n'est pas configuré dans le code (c'est un argument uvicorn) → à préciser comme convention, pas comme valeur forcée

---

## Hors scope

- Créer un `requirements.txt`
- Créer un script de démarrage ou Makefile
- Automatiser les vérifications
- Documenter le déploiement en production
- Documenter life-rag ou le pipeline d'indexation

---

## Critères d'acceptation

- `docs/runbook.md` existe
- On peut lancer l'API en suivant le runbook sans lire le code source
- Les 4 vérifications minimales (health, models, retrieve, chat) sont documentées avec les commandes exactes
- Les variables d'environnement critiques sont listées avec leurs valeurs par défaut
- Les dépendances externes (Ollama, Chroma) sont explicitées
- Les hypothèses (absence de `requirements.txt`, port 8000 par convention) sont signalées
