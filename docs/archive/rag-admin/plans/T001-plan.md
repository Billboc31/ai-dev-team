# Plan T001 - Cartographier l'existant de rag-admin

## Objectif

Produire `docs/architecture-current.md` en décrivant fidèlement la structure réelle du projet rag-admin tel qu'il existe aujourd'hui : fichiers, points d'entrée, endpoints, fonctions majeures, hypothèses sur les métadonnées et zones ambiguës.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/architecture-current.md` | Remplir (actuellement vide, squelette présent) |

Aucun autre fichier ne doit être modifié.

---

## Étapes

### 1. Décrire la structure des fichiers du projet

Lister et expliquer brièvement le rôle de chaque fichier racine :

- `rag_api.py` — API principale FastAPI (point d'entrée principal, version 3.1.0)
- `ask_rag.py` — Script CLI de test RAG (recherche simple, sans routing)
- `index_docs.py` — Script d'indexation locale de PDFs/textes vers Chroma (hors périmètre de rag-admin en régime normal)
- `index_state.json` — État de hash des fichiers indexés par `index_docs.py`
- `chroma_db/` — Base vectorielle persistante (PersistentClient)
- `data/` — Documents bruts locaux (PDFs)
- `tests/` — Tests unitaires (1 fichier : `test_build_doc_key.py`)
- `docs/` — Documentation du projet et du workflow IA
- `tickets/` — Tickets de travail par état
- `plans/` — Plans d'implémentation

---

### 2. Décrire les endpoints FastAPI

Issus de `rag_api.py` :

| Endpoint | Méthode | Rôle |
|---|---|---|
| `/v1/chat/completions` | POST | Point d'entrée principal. Routing RAG / listing / LLM pur selon la requête |
| `/health` | GET | Statut de l'API et configuration active |
| `/debug/models` | GET | Modèles Ollama disponibles et configurés |
| `/debug/retrieve` | POST | Inspection du retrieval sans appel LLM |

---

### 3. Décrire les fonctions majeures

Regroupées par section dans `rag_api.py` :

**Routing**
- `should_use_rag(query, history)` — Détecte si la requête est personnelle (liste de marqueurs)
- `detect_query_mode(query)` — Détermine le mode `rag` ou `listing`
- `build_query_variants(query, mode)` — Génère des variantes lexicales de la requête

**Retrieval**
- `semantic_search(query, top_k)` — Recherche vectorielle via Chroma + embedding Ollama
- `lexical_fallback_search(query, top_k)` — Recherche textuelle par terme via `where_document.$contains`
- `dedupe_chunks(chunks, top_k)` — Déduplique les chunks par clé, garde le meilleur score
- `retrieve_chunks(query, mode)` — Orchestre variantes + sémantique + lexical + dédup

**Agrégation**
- `build_doc_key(chunk)` — Calcule la clé d'identité d'un document (voir section hypothèses)
- `aggregate_by_document(chunks)` — Regroupe les chunks par document, trie par score

**Construction du contexte LLM**
- `build_rag_context(chunks, max_chars)` — Contexte format chunk pour mode RAG
- `build_listing_context(docs, max_chars)` — Contexte format document pour mode listing
- `build_rag_system_prompt()` / `build_rag_user_prompt(...)` — Prompts mode RAG
- `build_listing_system_prompt()` / `build_listing_user_prompt(...)` — Prompts mode listing

**Ollama**
- `ollama_embed(texts)` — Appel `POST /api/embed`
- `call_ollama_chat(...)` — Appel `POST /api/chat`
- `validate_ollama_models()` — Vérifie la présence des modèles au démarrage
- `resolve_chat_model(requested)` — Résout les alias de modèles

---

### 4. Documenter les hypothèses sur les métadonnées Chroma

`build_doc_key()` tente les champs dans cet ordre de priorité :

1. `document_id`
2. `source_id`
3. `gmail_message_id`
4. `attachment_sha256`
5. `file_path`
6. `file_name`
7. `subject`
8. Fallback textuel : `fallback::<file_name>::<subject>::<prefix_80_chars>`

`semantic_search()` lit également : `source_type`, `file_name`, `file_path`, `subject`, `from` / `sender`, `date`, `chunk_index`.

`ask_rag.py` (script CLI) ne lit que : `source`, `chunk_index` — contrat différent et plus ancien.

`index_docs.py` produit uniquement : `source` (chemin fichier), `chunk_index` — **aucun** `document_id`, `source_type`, `file_name`, etc. Ces chunks sont donc des anciens chunks sans contrat complet.

---

### 5. Documenter les comportements de fallback

- Pas de `document_id` → `build_doc_key()` descend la liste des champs jusqu'au fallback textuel
- Score sémantique < `MIN_RAG_SCORE` (0.30) en mode `rag` → réponse "aucun document pertinent" sans appel LLM
- Sémantique échouée pour une variante → exception catchée, on continue avec les autres variantes
- Fallback lexical → score fixe de 0.20 (inférieur au seuil RAG, mais contribue au listing)
- `chunk.id` vide ou `"None"` dans `dedupe_chunks()` → clé composite `file_name|chunk_index|prefix_120`

---

### 6. Signaler les zones floues

À consigner explicitement dans `docs/architecture-current.md` :

- `index_docs.py` est un script d'indexation locale présent dans rag-admin, ce qui contredit la règle d'architecture ("rag-admin ne doit pas indexer"). Son rôle réel est à clarifier (bootstrap ? outil de test ?).
- `ask_rag.py` utilise un contrat de métadonnées différent (`source` au lieu de `file_name`). Il ne fait pas partie du flux API. Son statut est ambigu (outil dev ? obsolète ?).
- `index_state.json` est géré par `index_docs.py` — son contenu n'est pas exploité par `rag_api.py`.
- Le `search_scope` est toujours `"partial"` dans le mode listing (jamais `"exhaustive"`) — logique volontaire ou limitation non documentée ?
- La validation Ollama au startup (`validate_ollama_models`) bloque le démarrage si les modèles sont absents — comportement à documenter comme zone de fragilité.

---

## Contraintes

- Ne pas modifier `rag_api.py`, `ask_rag.py`, `index_docs.py` ni aucun autre fichier de code
- Ne pas créer de nouveaux fichiers autres que `docs/architecture-current.md`
- Ticket purement documentaire

---

## Risques

- `docs/architecture-current.md` contient déjà un squelette vide → le Coder doit le remplir, pas le recréer de zéro
- La description de `build_doc_key()` doit rester factuelle : ne pas proposer d'amélioration

---

## Hors scope

- Refactoring de `build_doc_key()` ou du retrieval
- Modification du contrat de métadonnées
- Nouvelle feature ou nouvel endpoint
- Analyse de performance
- Tickets T002 à T005

---

## Critères d'acceptation

- `docs/architecture-current.md` est rempli (plus de placeholder)
- Les 4 endpoints sont listés avec leur méthode et leur rôle
- Les fonctions majeures sont décrites par section
- Les hypothèses sur les métadonnées sont explicitées (champs lus, ordre de priorité dans `build_doc_key`)
- Les comportements de fallback sont documentés
- Les zones floues sont signalées explicitement
- Aucun fichier de code n'a été modifié
