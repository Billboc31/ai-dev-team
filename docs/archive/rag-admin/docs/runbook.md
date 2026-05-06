# Runbook - rag-admin

Guide minimal pour lancer, vérifier et déboguer rag-admin.

---

## Prérequis

### Python et packages

Il n'existe pas de `requirements.txt` dans le projet. Les packages nécessaires sont inférés depuis les imports des fichiers Python.

Installer manuellement avant de lancer l'API :

```bash
pip install fastapi uvicorn chromadb requests pydantic
```

Scripts utilitaires uniquement (`ask_rag.py`) :

```bash
pip install ollama
```

### Ollama

Le serveur Ollama doit être actif localement avec les deux modèles suivants disponibles :

```bash
ollama pull qwen3:8b
ollama pull mxbai-embed-large
> Le suffixe `:latest` est implicite pour `ollama pull`. C'est pourquoi la configuration peut afficher `mxbai-embed-large:latest` alors que la commande de pull utilise `mxbai-embed-large`.
```

Vérifier que le serveur répond :

```bash
curl http://127.0.0.1:11434/api/tags
```

> **Important** : l'API refuse de démarrer si l'un des deux modèles est absent. La validation est effectuée automatiquement au startup.

### ChromaDB

La base vectorielle persistante peut être vide au lancement, mais aucun résultat de retrieval ne sera alors retourné. Le dossier `chroma_db/` doit être présent à la racine du projet et contenir la collection `documents`.

Si le dossier est absent ou vide, l'API démarre mais ne retourne aucun résultat de retrieval.

---

## Lancer l'API

Depuis la racine du projet (`~/rag-admin/`) :

```bash
uvicorn rag_api:app --host 0.0.0.0 --port 8000
```

> Le port 8000 est une convention — aucune valeur n'est imposée dans le code. Adapter si nécessaire.

Démarrage réussi : les logs affichent la validation des modèles Ollama et la mention `Ollama model validation OK`.

---

## Variables d'environnement

Toutes les variables ont des valeurs par défaut fonctionnelles. Aucune n'est obligatoire pour un lancement local standard.

| Variable | Défaut | Rôle |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | URL de l'instance Ollama |
| `OLLAMA_CHAT_MODEL` | `qwen3:8b` | Modèle LLM pour les réponses |
| `OLLAMA_EMBED_MODEL` | `mxbai-embed-large:latest` | Modèle d'embedding pour le retrieval |
| `PUBLIC_API_MODEL_NAME` | `qwen-rag-api` | Nom de modèle exposé à la WebUI |
| `CHROMA_PATH` | `~/rag-admin/chroma_db` | Chemin vers la base vectorielle |
| `CHROMA_COLLECTION` | `documents` | Nom de la collection Chroma |
| `MIN_RAG_SCORE` | `0.30` | Seuil de score sémantique minimum en mode RAG |
| `LOG_LEVEL` | `INFO` | Niveau de log (`DEBUG`, `INFO`, `WARNING`) |
| `REQUEST_TIMEOUT` | `120` | Timeout (secondes) des appels HTTP Ollama |

Exemple de surcharge :

```bash
OLLAMA_BASE_URL=http://192.168.1.10:11434 LOG_LEVEL=DEBUG uvicorn rag_api:app --host 0.0.0.0 --port 8000
```

---

## Vérifications minimales

À effectuer dans l'ordre après démarrage.

### 1. Health check

```bash
curl http://localhost:8000/health
```

Réponse attendue :

```json
{
  "status": "ok",
  "public_model_name": "qwen-rag-api",
  "ollama_chat_model": "qwen3:8b",
  "ollama_embed_model": "mxbai-embed-large:latest",
  "chroma_path": "/Users/.../chroma_db",
  "collection": "documents"
}
```

### 2. Vérification des modèles Ollama

```bash
curl http://localhost:8000/debug/models
```

Vérifie que les modèles configurés apparaissent bien dans `available_ollama_models`.

### 3. Test du retrieval sans LLM

```bash
curl -X POST http://localhost:8000/debug/retrieve \
  -H "Content-Type: application/json" \
  -d '{"query": "quittance"}'
```

Réponse attendue : JSON contenant `chunk_hits` et `aggregated_docs_displayed`.

Ce endpoint exécute le retrieval complet (sémantique + lexical + agrégation) sans appeler le LLM. Idéal pour vérifier que Chroma répond et que les chunks sont correctement remontés.

### 4. Requête complète (mode LLM pur)

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-rag-api",
    "messages": [{"role": "user", "content": "Bonjour, tu fonctionnes ?"}]
  }'
```

La question ne contient pas de marqueurs personnels → mode LLM pur activé (pas de retrieval Chroma). Réponse attendue : JSON OpenAI-like avec une réponse en français.

### 5. Requête complète (mode RAG)

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-rag-api",
    "messages": [{"role": "user", "content": "Montre mes factures"}]
  }'
```

La question contient un marqueur personnel (`mes`, `factures`) → retrieval Chroma activé. Réponse attendue : JSON avec réponse et sources citées `[S1]`, `[S2]`, etc.

---

## Endpoints de debug

| Endpoint | Méthode | Usage |
|---|---|---|
| `/health` | GET | Statut de l'API et configuration active |
| `/debug/models` | GET | Modèles Ollama configurés et disponibles |
| `/debug/retrieve` | POST | Retrieval complet sans appel LLM — inspecter les chunks et documents remontés |

Le endpoint `/debug/retrieve` accepte un paramètre `mode` optionnel :

```bash
curl -X POST http://localhost:8000/debug/retrieve \
  -H "Content-Type: application/json" \
  -d '{"query": "liste mes quittances", "mode": "listing"}'
```

---

## Tests unitaires

Ne dépendent d'aucune dépendance externe (ni Ollama, ni Chroma, ni FastAPI). Peuvent être exécutés à froid.

```bash
python -m pytest tests/
```

Un seul fichier de test : `tests/test_build_doc_key.py` — couvre la logique de `build_doc_key()`.

---

## Scripts utilitaires

Ces scripts sont présents dans le projet mais ne font pas partie du flux de production de l'API.

### `ask_rag.py` — CLI de test RAG basique

```bash
python ask_rag.py "ta question"
```

Effectue une recherche sémantique simple dans Chroma et appelle Ollama directement. Utilise un contrat de métadonnées différent de l'API (`source` au lieu de `file_name`). Statut indéterminé (outil de développement ou obsolète).

> **T009** — `index_docs.py` et le dossier `data/` ont été supprimés. Life-rag est l'unique pipeline d'indexation.

---

## Problèmes fréquents

### L'API refuse de démarrer

**Symptôme** : exception au lancement, message `Missing Ollama model(s)`.

**Cause** : un des deux modèles Ollama (`qwen3:8b` ou `mxbai-embed-large:latest`) n'est pas disponible sur l'instance locale.

**Solution** :
```bash
ollama list
ollama pull qwen3:8b
ollama pull mxbai-embed-large
```

---

### Le retrieval ne remonte aucun résultat

**Symptôme** : `/debug/retrieve` retourne `chunk_hits: []`.

**Causes possibles** :
- `chroma_db/` vide ou absent → la collection `documents` n'existe pas ou est vide
- `CHROMA_PATH` ou `CHROMA_COLLECTION` mal configurés → vérifier via `/health`

---

### Le mode RAG répond "aucun document pertinent"

**Symptôme** : la réponse contient "Je n'ai pas trouvé de document pertinent".

**Cause** : le score sémantique de tous les chunks remontés est inférieur à `MIN_RAG_SCORE` (0.30 par défaut).

**Diagnostic** : utiliser `/debug/retrieve` pour inspecter les scores réels. Si les scores sont tous bas, le problème vient soit de la qualité des embeddings, soit de l'absence de documents pertinents dans Chroma.

---

### Ollama est sur une autre machine ou un autre port

Surcharger `OLLAMA_BASE_URL` :

```bash
OLLAMA_BASE_URL=http://192.168.1.10:11434 uvicorn rag_api:app --host 0.0.0.0 --port 8000
```
