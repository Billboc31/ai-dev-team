# Plan T004 - Décrire l'architecture cible de rag-admin

## Objectif

Remplir `docs/architecture-target.md` avec un document de cadrage stable décrivant ce que rag-admin doit devenir : un composant lecteur pur, découplé du pipeline d'indexation, exploitant un contrat documentaire explicite produit par life-rag.

Ce document ne prescrit aucun refactor immédiat. Il sert de référence pour prioriser et formuler les tickets futurs.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/architecture-target.md` | Remplir (squelette vide présent) |

Aucun autre fichier ne doit être modifié.

---

## Sources à consulter pour rédiger

| Source | Ce qu'elle apporte |
|---|---|
| `docs/architecture-current.md` | Vue actuelle : composants, endpoints, fonctions, zones sensibles |
| `docs/metadata-consumption-inventory.md` | Contrat réel consommé vs contrat produit — les écarts à combler |
| `docs/ai/global-context.md` | Règle d'architecture life-rag / rag-admin, contrat minimal attendu |

---

## Étapes

### 1. Vue actuelle (résumé synthétique)

Reprendre les constats de `docs/architecture-current.md` et `docs/metadata-consumption-inventory.md` en les formulant comme des **problèmes** à résoudre, pas comme une liste de faits.

Points à couvrir :

- rag-admin est un monolithe (`rag_api.py`) : routing, retrieval, agrégation, prompts, appels LLM tout dans un seul fichier
- `index_docs.py` est présent dans rag-admin alors qu'il ne devrait pas l'être (contradiction avec la règle "rag-admin ne doit pas indexer")
- `ask_rag.py` utilise un contrat de métadonnées différent et a un statut indéterminé
- Le contrat de métadonnées consommé par rag-admin est plus large que le contrat minimal documenté dans `global-context.md`
- Les chunks produits par `index_docs.py` ont un champ `source` ignoré par `rag_api.py` → fallback textuel systématique dans `build_doc_key()`
- `source_type`, `file_name`, `document_id` absents des chunks locaux → qualité dégradée des citations et de l'agrégation

---

### 2. Vue cible

Décrire l'état voulu en termes de responsabilités, pas de code.

**Principes directeurs à formaliser :**

- rag-admin = lecteur / API / orchestration de réponse — aucune écriture dans Chroma
- life-rag = producteur / indexeur — seul responsable de la qualité des métadonnées
- rag-admin consomme un **contrat documentaire stable** défini explicitement
- rag-admin ne dépend d'aucun détail interne du pipeline d'indexation

**Situation cible par composant ambigu :**

| Composant | Situation actuelle | Situation cible |
|---|---|---|
| `index_docs.py` | Présent dans rag-admin, contradictoire avec les règles | Hors du périmètre de rag-admin — à déplacer ou supprimer après clarification |
| `ask_rag.py` | Statut ambigu, contrat différent | Soit documenté comme outil de développement avec contrat explicite, soit supprimé |
| `rag_api.py` | Monolithe de 1022 lignes | Responsabilités identiques, organisation interne optionnellement clarifiée via tickets dédiés |

---

### 3. Contrat documentaire attendu depuis life-rag

Formaliser le contrat que rag-admin doit pouvoir supposer pour fonctionner correctement.

**Champs obligatoires** (absence = comportement dégradé non acceptable) :

| Champ | Justification |
|---|---|
| `document_id` | Clé primaire stable de regroupement dans `build_doc_key()`. Sans lui, la clé est textuelle et instable. |
| `source_type` | Catégorisation du chunk. Sans lui, tout vaut `"unknown"`. |
| `file_name` | Clé de regroupement secondaire et contenu des citations. |
| `chunk_index` | Ordre du chunk dans le document. Utilisé dans les citations et la déduplication. |

**Champs recommandés** (absence = citations incomplètes, pas de dysfonctionnement) :

| Champ | Contexte d'usage |
|---|---|
| `subject` | Emails — clé de regroupement et citation |
| `sender` ou `from` | Emails — citation expéditeur |
| `date` | Documents datés — citation |
| `file_path` | Chemin complet si disponible — regroupement et debug |

**Champs tolérés en mode legacy** (anciens chunks sans `document_id`) :

rag-admin doit continuer à tolérer des chunks sans `document_id` via la chaîne de fallback de `build_doc_key()`. Cette tolérance est temporaire et ne doit pas servir de justification pour ne pas produire `document_id` dans les nouveaux chunks.

**Champs dont le statut est indéterminé** (à clarifier dans un ticket dédié) :

- `source_id`, `gmail_message_id`, `attachment_sha256` : présents dans `build_doc_key()`, producteur inconnu localement

---

### 4. Composants cibles du système

Décrire les responsabilités de chaque brique, indépendamment de l'organisation actuelle du code.

#### life-rag (producteur — hors périmètre de ce document)

- Indexe les documents dans Chroma
- Produit les métadonnées selon le contrat documentaire
- Est la seule source de vérité sur les documents indexés
- Ne doit pas être modifié par rag-admin

#### rag-admin — couches logiques cibles

Même si tout est dans `rag_api.py` aujourd'hui, décrire les responsabilités comme des couches distinctes :

| Couche | Responsabilité | Fonctions actuelles |
|---|---|---|
| **API** | Exposition des endpoints, validation des requêtes, formatage des réponses OpenAI-like | Endpoints FastAPI, `make_openai_like_response()` |
| **Routing** | Décision RAG / listing / LLM pur | `should_use_rag()`, `detect_query_mode()`, `build_query_variants()` |
| **Retrieval** | Recherche vectorielle + lexicale + déduplication | `semantic_search()`, `lexical_fallback_search()`, `dedupe_chunks()`, `retrieve_chunks()` |
| **Agrégation** | Regroupement par document, propagation des métadonnées | `build_doc_key()`, `aggregate_by_document()` |
| **Contexte LLM** | Construction des prompts et du contexte depuis les chunks/docs | `build_rag_context()`, `build_listing_context()`, prompts |
| **LLM** | Appels Ollama, gestion des modèles | `ollama_embed()`, `call_ollama_chat()`, `validate_ollama_models()` |

#### ChromaDB (infrastructure)

- Base vectorielle persistante
- rag-admin en lecture seule
- Contient la collection `documents`

#### Ollama (infrastructure)

- Serveur LLM local
- Fournit embedding (`mxbai-embed-large`) et génération (`qwen3:8b`)
- rag-admin dépend de sa disponibilité au démarrage

---

### 5. Flux principaux cibles

Les trois flux restent inchangés dans la cible. Les décrire comme contrat stable à ne pas casser.

#### Flux LLM pur

```
Requête sans marqueur personnel
  → Appel LLM direct (pas de Chroma)
  → Réponse formatée OpenAI-like
```

Invariant : ce flux ne doit jamais interroger Chroma.

#### Flux RAG

```
Requête avec marqueur personnel, mode "rag"
  → Retrieval (sémantique + lexical sur variantes)
  → Score < MIN_RAG_SCORE → réponse "aucun document pertinent" sans LLM
  → Score ≥ seuil → construction du contexte chunk → appel LLM → réponse + citations [S]
```

Invariant : le LLM ne doit jamais recevoir plus de `MAX_CONTEXT_CHARS_RAG` caractères.

#### Flux listing

```
Requête avec marqueur personnel + marqueur exhaustif, mode "listing"
  → Retrieval large (TOP_K élevé)
  → Agrégation par document (build_doc_key)
  → Construction du contexte document → appel LLM → réponse + citations [D]
  → search_scope toujours "partial" (sauf évolution explicite)
```

Invariant : le LLM ne doit jamais affirmer l'exhaustivité si `search_scope=partial`.

---

### 6. Zones sensibles à documenter

#### Invariants à préserver dans tout futur refactor

- Le contrat `RetrievedChunk` / `AggregatedDocument` est la colonne vertébrale — toute modification casse le pipeline
- `build_doc_key()` est le point central de regroupement — toute modification change les résultats du listing
- L'alias de modèle `qwen-rag-api` → `qwen3:8b` est consommé par la WebUI
- La validation Ollama au startup est un point de fragilité connu

#### Décisions à prendre explicitement avant tout refactor

| Question ouverte | Impact |
|---|---|
| Que faire de `index_docs.py` dans rag-admin ? | Clarifier avant suppression |
| Que faire de `ask_rag.py` ? | Documenter comme outil dev ou supprimer |
| `source_id`, `gmail_message_id`, `attachment_sha256` : quel producteur ? | Clarifier avec life-rag avant de modifier `build_doc_key()` |
| `from` vs `sender` : quel nom canonique ? | Choisir et documenter dans le contrat |
| `search_scope=exhaustive` : à implémenter ou à supprimer des prompts ? | Décision produit |

---

## Contraintes

- Ne pas modifier `rag_api.py` ni aucun fichier de code
- `docs/architecture-target.md` est le seul fichier à modifier
- Document de cadrage uniquement — aucune prescription de code, aucun refactor
- Rester factuel sur l'existant, ambitieux mais réaliste sur la cible
- Toute décision non tranchée doit être signalée comme "à décider"

---

## Risques

- `docs/architecture-target.md` contient un squelette vide → le Coder doit le remplir intégralement, pas ajouter quelques lignes
- La frontière "cible vs implémentation" doit être tenue : ce document décrit des responsabilités, pas des modules Python à créer

---

## Hors scope

- Découper `rag_api.py` en modules
- Créer un `requirements.txt`
- Migrer les chunks locaux vers le nouveau contrat
- Modifier life-rag
- Tickets T005 et suivants

---

## Critères d'acceptation

- `docs/architecture-target.md` est rempli (plus de placeholder)
- La distinction actuelle / cible est explicite
- Les responsabilités de life-rag et rag-admin sont clairement séparées
- Le contrat documentaire attendu est formalisé (champs obligatoires / recommandés / legacy)
- Les 6 couches logiques de rag-admin sont décrites
- Les 3 flux (LLM pur / RAG / listing) sont décrits avec leurs invariants
- Les questions ouvertes sont listées explicitement
- Aucun fichier de code n'a été modifié
