# Architecture actuelle - rag-admin

## Vue actuelle

rag-admin est une API de consultation RAG personnelle. Elle lit les données indexées dans ChromaDB, regroupe les chunks en documents exploitables, construit un contexte et appelle un LLM local (Ollama/Qwen) pour formuler les réponses.

Le projet est en production et expose une API compatible OpenAI (`/v1/chat/completions`) consommée par une WebUI.

---

## Structure des fichiers

| Fichier / Dossier | Rôle |
|---|---|
| `rag_api.py` | API principale FastAPI (v3.1.0). Point d'entrée unique en production. Contient tout : routing, retrieval, agrégation, prompts, appels Ollama. |
| `ask_rag.py` | Script CLI de test RAG basique. Contrat de métadonnées différent de l'API (lit `source` au lieu de `file_name`). Statut ambigu : outil dev ou obsolète. |
| `chroma_db/` | Base vectorielle persistante (ChromaDB PersistentClient). Collection par défaut : `documents`. |
| `tests/` | Tests unitaires. Contient un seul fichier : `test_build_doc_key.py`. |
| `docs/` | Documentation du projet et du workflow IA. |
| `tickets/` | Tickets de travail organisés par état (`TODO/`, `IN_PROGRESS/`, `REVIEW/`, `DONE/`). |
| `plans/` | Plans d'implémentation associés aux tickets. |

---

## Endpoints FastAPI

Tous définis dans `rag_api.py`.

| Endpoint | Méthode | Rôle |
|---|---|---|
| `/v1/chat/completions` | POST | Point d'entrée principal. Reçoit une liste de messages au format OpenAI. Route vers le mode LLM pur, RAG ou listing selon la requête. |
| `/health` | GET | Retourne le statut de l'API et la configuration active (modèles, chemins Chroma). |
| `/debug/models` | GET | Retourne les modèles Ollama configurés et ceux disponibles sur l'instance locale. |
| `/debug/retrieve` | POST | Exécute le retrieval complet (sémantique + lexical + agrégation) sans appel LLM. Utile pour inspecter les résultats bruts. |

---

## Fonctions majeures

### Routing

| Fonction | Signature | Rôle |
|---|---|---|
| `should_use_rag` | `(query, history) -> bool` | Détecte si la requête est personnelle via une liste de marqueurs lexicaux (`mes`, `mon`, `quittance`, `facture`, etc.). Retourne `False` pour les questions générales → mode LLM pur. |
| `detect_query_mode` | `(query) -> str` | Retourne `"listing"` si la requête combine un marqueur exhaustif (`toutes`, `liste`, `combien`) et un marqueur documentaire (`factures`, `mails`, etc.). Sinon retourne `"rag"`. |
| `build_query_variants` | `(query, mode) -> List[str]` | Génère jusqu'à 8 variantes lexicales de la requête (expansions thématiques + nettoyage des tokens de listing). Alimentent les passes de recherche sémantique. |

### Retrieval

| Fonction | Signature | Rôle |
|---|---|---|
| `semantic_search` | `(query, top_k) -> List[RetrievedChunk]` | Embed la requête via Ollama, interroge Chroma, convertit les distances en scores (`1 / (1 + dist)`). |
| `lexical_fallback_search` | `(query, top_k) -> List[RetrievedChunk]` | Extrait les termes de la requête (≥ 3 chars), interroge Chroma via `where_document.$contains` pour chaque terme. Score fixe à 0.20. |
| `dedupe_chunks` | `(chunks, top_k) -> List[RetrievedChunk]` | Déduplique par `chunk.id`. Si l'id est vide ou `"None"`, construit une clé composite `file_name|chunk_index|prefix_120`. Garde le meilleur score par clé. |
| `retrieve_chunks` | `(query, mode) -> (List[RetrievedChunk], dict)` | Orchestre : variantes → sémantique sur chaque variante → fallback lexical → déduplication. Retourne les chunks finaux et un dict de debug. |

### Agrégation

| Fonction | Signature | Rôle |
|---|---|---|
| `build_doc_key` | `(chunk) -> str` | Calcule la clé d'identité d'un document. Voir section **Hypothèses sur les métadonnées**. |
| `aggregate_by_document` | `(chunks) -> List[AggregatedDocument]` | Regroupe les chunks par `doc_key`, accumule les snippets, propage les métadonnées manquantes depuis les chunks suivants, trie par `best_score` décroissant. |

### Construction du contexte LLM

| Fonction | Rôle |
|---|---|
| `build_rag_context` | Construit le contexte texte pour le mode RAG : un bloc par chunk avec citation `[S1]`, tronqué à `MAX_CONTEXT_CHARS_RAG` (16 000 chars). |
| `build_listing_context` | Construit le contexte texte pour le mode listing : un bloc par document agrégé avec citation `[D1]`, tronqué à `MAX_CONTEXT_CHARS_LISTING` (12 000 chars). |
| `build_rag_system_prompt` | System prompt RAG : interdit l'invention, impose les citations `[S1]`, impose la prudence si résultats partiels. |
| `build_rag_user_prompt` | User prompt RAG : historique + question + sources. |
| `build_listing_system_prompt` | System prompt listing : impose de respecter `search_scope`, interdit d'affirmer exhaustivité si `partial`. |
| `build_listing_user_prompt` | User prompt listing : historique + question + `search_scope` + `found_count` + `displayed_count` + documents agrégés. |

### Ollama

| Fonction | Rôle |
|---|---|
| `ollama_embed` | Appel `POST /api/embed`. Retourne une liste d'embeddings. |
| `call_ollama_chat` | Appel `POST /api/chat` (non-streaming). Retourne le contenu textuel de la réponse. |
| `validate_ollama_models` | Vérifie que `OLLAMA_CHAT_MODEL` et `OLLAMA_EMBED_MODEL` sont présents dans `ollama list`. Appelée au startup — bloque le démarrage si un modèle est absent. |
| `resolve_chat_model` | Résout les alias de modèles (ex. `qwen-rag-api` → `qwen3:8b`). Fallback silencieux vers le modèle par défaut si alias inconnu. |

---

## Flux principaux

### Mode LLM pur
```
POST /v1/chat/completions
  → should_use_rag() = False
  → call_ollama_chat(system=général, user=question)
  → réponse OpenAI-like
```

### Mode RAG
```
POST /v1/chat/completions
  → should_use_rag() = True, detect_query_mode() = "rag"
  → retrieve_chunks() : variantes → sémantique → lexical → dédup
  → si best_score < 0.30 : réponse "aucun document pertinent"
  → sinon : build_rag_context() → call_ollama_chat() → réponse + sources
```

### Mode listing
```
POST /v1/chat/completions
  → should_use_rag() = True, detect_query_mode() = "listing"
  → retrieve_chunks() : variantes → sémantique (TOP_K=40) → lexical → dédup
  → aggregate_by_document() → tri par score
  → build_listing_context() → call_ollama_chat() → réponse + documents
```

---

## Hypothèses sur les métadonnées

### Champs lus par `semantic_search()` depuis les métadonnées Chroma

| Champ Chroma | Mappé vers | Remarque |
|---|---|---|
| `source_type` | `RetrievedChunk.source_type` | Défaut `"unknown"` si absent |
| `file_name` | `RetrievedChunk.file_name` | |
| `file_path` | `RetrievedChunk.file_path` | |
| `subject` | `RetrievedChunk.subject` | |
| `from` ou `sender` | `RetrievedChunk.sender` | Les deux champs sont tentés |
| `date` | `RetrievedChunk.date` | |
| `chunk_index` | `RetrievedChunk.chunk_index` | |

### Ordre de priorité dans `build_doc_key()` (post-T011)

`build_doc_key()` résout la clé documentaire en 3 niveaux explicites :

| Niveau | Champ | Source | Comportement |
|---|---|---|---|
| 1 | `document_id` | `meta["document_id"]` | Retourné si non vide — cas nominal (100 % de la collection) |
| 2 | `file_name` | `meta["file_name"]` ou `chunk.file_name` | Fallback défensif si `document_id` absent — loggé en WARNING |
| 3 | Fallback final | `chunk.id` + préfixe texte (80 chars) | Chunk non conforme — loggé en WARNING |

Les niveaux `source_id`, `gmail_message_id`, `attachment_sha256`, `file_path`, `subject` ont été supprimés en T010 : aucun producteur ne les génère et ils constituaient du code mort.

### Contrat lu par `ask_rag.py` (script CLI)

`ask_rag.py` lit uniquement `source` et `chunk_index` — contrat différent de `rag_api.py`. Ces deux scripts ne partagent pas la même hypothèse sur les métadonnées Chroma.

---

## Comportements de fallback

| Situation | Comportement |
|---|---|
| Chunk sans `document_id`, avec `file_name` | `build_doc_key()` retourne `file_name` et émet un WARNING avec `chunk_id` et `file_name` |
| Chunk sans `document_id` et sans `file_name` | `build_doc_key()` retourne une clé `fallback::<chunk.id>::<préfixe_texte>` et émet un WARNING |
| `chunk.id` vide ou égal à `"None"` dans `dedupe_chunks()` | Clé composite `file_name\|chunk_index\|prefix_120` utilisée à la place |
| Score sémantique < `MIN_RAG_SCORE` (0.30) en mode `rag` | Réponse directe "aucun document pertinent" renvoyée sans appel LLM |
| Embedding sémantique échoué pour une variante | Exception catchée silencieusement, les autres variantes continuent |
| Fallback lexical activé | Score fixe 0.20 attribué à tous les chunks lexicaux (inférieur au seuil RAG, mais contribue au listing) |
| Modèle demandé inconnu dans `resolve_chat_model()` | Warning loggé, fallback silencieux vers `OLLAMA_CHAT_MODEL` |

---

## Zones sensibles

### Invariants à ne pas casser

- Le contrat `RetrievedChunk` / `AggregatedDocument` est la colonne vertébrale du pipeline : toute modification casse le retrieval et le listing.
- `build_doc_key()` est le point de regroupement documentaire. Une modification de sa logique change les résultats du listing.
- L'endpoint `/v1/chat/completions` est consommé par la WebUI avec le modèle public `qwen-rag-api` — ne pas casser l'alias.
- `validate_ollama_models()` bloque le démarrage — tout renommage de modèle doit être répercuté dans la configuration.

### Zones ambiguës (à clarifier dans de futurs tickets)

- **`ask_rag.py`** : script CLI avec un contrat de métadonnées différent de l'API. Ne fait pas partie du flux de production. Statut indéterminé (outil dev actif ? obsolète ?).
- **`search_scope` toujours `"partial"`** : dans le mode listing, `search_scope` est codé en dur à `"partial"`. La valeur `"exhaustive"` est mentionnée dans les prompts mais jamais atteinte. Limitation connue ou intentionnelle non documentée.
- **Démarrage bloquant si Ollama absent** : `validate_ollama_models()` lève une exception au startup si un modèle est manquant. Comportement fragile en environnement de développement sans Ollama actif.
