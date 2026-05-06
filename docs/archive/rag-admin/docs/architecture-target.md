# Architecture cible - rag-admin

Document de cadrage. Ne prescrit aucun refactor immédiat. Sert de référence pour formuler les tickets futurs.

---

## 1. Vue actuelle — problèmes structurants

Constats issus de T001 (`docs/architecture-current.md`) et T003 (`docs/metadata-consumption-inventory.md`).

### Périmètre

- **T009 — Résolu** : `index_docs.py` et `data/` ont été supprimés. Life-rag est l'unique pipeline d'indexation.
- `ask_rag.py` utilise un contrat de métadonnées différent de l'API (`source` au lieu de `file_name`). Son statut est indéterminé.

### Contrat de métadonnées

- **T009 — Résolu** : les chunks locaux produits par `index_docs.py` (fallback textuel systématique) ont été supprimés de la collection.
- **T010 — Résolu** : les niveaux de fallback sans producteur (`source_id`, `gmail_message_id`, `attachment_sha256`, `file_path`, `subject`) ont été supprimés de `build_doc_key()`. La chaîne est désormais à 3 niveaux : `document_id` → `file_name` → fallback loggé.
- L'ambiguïté `from` vs `sender` (deux noms tentés pour le même champ) n'est pas documentée côté producteur.

### Organisation du code

- `rag_api.py` est un monolithe de 1022 lignes contenant routing, retrieval, agrégation, construction des prompts et appels Ollama sans séparation de couches.
- Le contrat de métadonnées consommé par rag-admin est plus large que le contrat minimal documenté dans `global-context.md` : `subject`, `sender`, `date`, `file_path` sont exploités sans être formalisés.

---

## 2. Vue cible

### Principe fondateur

```
life-rag  →  Chroma  →  rag-admin  →  WebUI / API
(producteur)  (store)   (lecteur)     (consommateur)
```

rag-admin est un **lecteur pur**. Il ne produit jamais de données dans Chroma. Il consomme un contrat documentaire stable défini explicitement.

### Responsabilités

| Composant | Responsabilité | Hors responsabilité |
|---|---|---|
| **life-rag** | Indexer les documents, produire les métadonnées selon le contrat | Rien lié à la consultation ou à l'API |
| **rag-admin** | Lire Chroma, retrieval, agrégation, construction du contexte, appel LLM, exposition API | Indexation, ingestion, scan antivirus, gestion Gmail |
| **Chroma** | Stocker et servir les chunks vectorisés | — |
| **Ollama** | Embedding et génération de texte | — |

### Situation cible des composants ambigus

| Composant | Situation actuelle | Situation cible |
|---|---|---|
| `index_docs.py` | **Supprimé (T009)** | ✅ Hors périmètre — life-rag est l'unique indexeur |
| `ask_rag.py` | Script CLI avec contrat différent, statut ambigu | Soit documenté explicitement comme outil de développement avec contrat clair, soit supprimé |

---

## 3. Contrat documentaire cible

Ce contrat définit ce que rag-admin a le droit de supposer depuis les chunks produits par life-rag.

### Champs obligatoires

Absence = comportement dégradé non acceptable.

| Champ | Rôle dans rag-admin | Conséquence si absent |
|---|---|---|
| `document_id` | Clé primaire de regroupement dans `build_doc_key()` | Clé textuelle instable — regroupement documentaire non fiable |
| `source_type` | Catégorisation du chunk (email, pdf, etc.) | Valeur `"unknown"` propagée partout |
| `file_name` | Clé secondaire de regroupement, contenu des citations | Citations sans nom de fichier, regroupement dégradé |
| `chunk_index` | Ordre du chunk, déduplication | Clé composite dégradée dans `dedupe_chunks()` |

### Champs recommandés

Absence = citations incomplètes, pas de dysfonctionnement.

| Champ | Contexte d'usage |
|---|---|
| `subject` | Emails — clé de regroupement tertiaire et citation `[S] subject=` |
| `sender` ou `from` | Emails — citation expéditeur `[S] from=` |
| `date` | Documents datés — citation `[S] date=` |
| `file_path` | Chemin complet — regroupement et debug |

### Tolérance legacy

rag-admin doit continuer à tolérer des chunks sans `document_id` via la chaîne de fallback de `build_doc_key()`. Cette tolérance garantit la compatibilité avec les anciens chunks. Elle ne doit pas servir de justification pour omettre `document_id` dans les nouveaux chunks produits par life-rag.

### Champs à statut indéterminé

**T010 — Résolu** : `source_id`, `gmail_message_id`, `attachment_sha256` ont été retirés de `build_doc_key()`. Aucun producteur ne les génère — ils n'ont pas vocation à réapparaître dans la chaîne de regroupement.

---

## 4. Composants cibles

Les responsabilités sont décrites comme des couches logiques indépendamment de l'organisation actuelle du code.

### Couche API

**Responsabilité** : exposition des endpoints, validation des requêtes entrantes, formatage des réponses au format OpenAI-like.

**Endpoints stables à conserver** :

| Endpoint | Méthode | Rôle |
|---|---|---|
| `/v1/chat/completions` | POST | Point d'entrée principal |
| `/health` | GET | Statut et configuration |
| `/debug/models` | GET | Modèles Ollama disponibles |
| `/debug/retrieve` | POST | Retrieval sans LLM |

**Invariant** : l'alias `qwen-rag-api` → `qwen3:8b` est consommé par la WebUI — ne pas le supprimer sans migration explicite.

### Couche Routing

**Responsabilité** : décider quel flux activer pour une requête donnée.

- `should_use_rag()` — détecte si la requête est personnelle via des marqueurs lexicaux
- `detect_query_mode()` — distingue le mode `rag` (question précise) du mode `listing` (inventaire)
- `build_query_variants()` — génère les variantes pour élargir le retrieval

**Invariant** : le routing est purement lexical, sans appel LLM ni Chroma. Cette propriété doit être préservée.

### Couche Retrieval

**Responsabilité** : trouver les chunks pertinents dans Chroma.

- Recherche sémantique (vectorielle via Ollama embed)
- Fallback lexical (`$contains` sur les termes)
- Déduplication par clé de chunk

**Invariant** : le score sémantique est le seul critère de ranking. Les métadonnées n'interviennent pas dans le scoring.

**Point de vigilance** : `dedupe_chunks()` utilise `chunk.file_name` et `chunk.chunk_index` en fallback si `chunk.id` est vide. Ce comportement dépend du contrat de métadonnées.

### Couche Agrégation

**Responsabilité** : regrouper les chunks en documents exploitables.

- `build_doc_key()` — calcule la clé d'identité documentaire
- `aggregate_by_document()` — regroupe, propage les métadonnées manquantes, trie par score

**Invariant** : `build_doc_key()` est le point central de l'identité documentaire. Toute modification de sa logique change les résultats du listing. Elle doit rester isolable et testable indépendamment du reste.

**T010** : la chaîne de fallback a été simplifiée. `build_doc_key()` est désormais à 3 niveaux explicites (`document_id` → `file_name` → fallback loggé). Les niveaux sans producteur ont été supprimés.

### Couche Contexte LLM

**Responsabilité** : construire le contexte et les prompts envoyés au LLM depuis les chunks ou documents agrégés.

- Construction du contexte tronqué (`MAX_CONTEXT_CHARS_RAG`, `MAX_CONTEXT_CHARS_LISTING`)
- Système de citations `[S1]`, `[D1]`
- Prompts système imposant la prudence et l'interdiction d'hallucination

**Invariant** : le LLM ne reçoit que ce que rag-admin a retrouvé dans Chroma. Il ne décide pas de la vérité documentaire.

### Couche LLM (Ollama)

**Responsabilité** : embedding des requêtes et génération des réponses.

- `ollama_embed()` — embedding pour le retrieval sémantique
- `call_ollama_chat()` — génération de réponse
- `validate_ollama_models()` — vérification au démarrage

**Point de vigilance** : `validate_ollama_models()` bloque le démarrage si un modèle est absent. Comportement fragile en environnement sans Ollama actif.

---

## 5. Flux principaux

Ces flux sont stables dans la cible. Ils ne doivent pas être modifiés sans ticket dédié.

### Flux LLM pur

```
Requête sans marqueur personnel
  → should_use_rag() = False
  → call_ollama_chat(system=général, user=question)
  → réponse OpenAI-like
```

**Invariant** : ce flux ne consulte jamais Chroma.

---

### Flux RAG

```
Requête avec marqueur personnel, detect_query_mode() = "rag"
  → retrieve_chunks() : variantes → sémantique → lexical → dédup
  → best_score < MIN_RAG_SCORE (0.30)
      → réponse "aucun document pertinent" sans appel LLM
  → best_score ≥ seuil
      → build_rag_context() [max 16 000 chars]
      → call_ollama_chat(system=rag, user=question+contexte)
      → réponse + citations [S1], [S2], ...
```

**Invariant** : le LLM ne reçoit jamais plus de `MAX_CONTEXT_CHARS_RAG` caractères de contexte. La réponse "aucun document pertinent" est renvoyée directement, sans LLM, si le seuil n'est pas atteint.

---

### Flux listing

```
Requête avec marqueur personnel + marqueur exhaustif, detect_query_mode() = "listing"
  → retrieve_chunks() : variantes → sémantique (TOP_K=40) → lexical → dédup
  → aggregate_by_document() : regroupement + tri par score
  → build_listing_context() [max 12 000 chars]
  → call_ollama_chat(system=listing, user=question+documents)
  → réponse + citations [D1], [D2], ... + search_scope
```

**Invariant** : `search_scope` est toujours `"partial"` dans l'état actuel. Le LLM ne doit jamais affirmer l'exhaustivité si `search_scope=partial`. La valeur `"exhaustive"` est prévue dans les prompts mais jamais produite — à trancher (voir section 7).

---

## 6. Zones sensibles

### `build_doc_key()` — point central fragile

`build_doc_key()` est le seul endroit qui détermine si deux chunks appartiennent au même document. **Post-T010**, sa logique est à 3 niveaux explicites :

1. `document_id` — clé de référence (100 % de la collection actuelle)
2. `file_name` — fallback défensif toléré
3. Fallback final loggé en WARNING — chunk non conforme

**Règle** : ne pas modifier `build_doc_key()` sans ticket dédié, analyse d'impact et tests. Les tests unitaires (`tests/test_build_doc_key.py`) couvrent les 3 niveaux et doivent rester au vert.

### Compatibilité avec les anciens chunks

**T009** : les chunks produits par `index_docs.py` (fallback textuel, niveau 8) ont été supprimés de la collection. La contrainte de compatibilité pour ces chunks est levée.

**T010** : la collection est entièrement conforme (`document_id` présent à 100 %). La simplification de `build_doc_key()` a pu être effectuée. Le fallback `file_name` est conservé comme tolérance défensive.

### Contrat de métadonnées étendu

rag-admin exploite des champs (`subject`, `sender`, `date`, `file_path`) qui ne font pas partie du contrat minimal documenté dans `global-context.md`. Ces champs sont attendus implicitement pour un fonctionnement optimal. Le contrat devrait être étendu formellement dans life-rag pour refléter la réalité.

### Démarrage bloquant

`validate_ollama_models()` lève une exception au startup si un modèle est absent. En environnement de développement sans Ollama actif, l'API ne peut pas démarrer du tout. Ce comportement est un point de fragilité opérationnelle connu.

---

## 7. Choix ouverts

Questions non tranchées à résoudre dans des tickets dédiés avant tout refactor.

| Question | Impact | Priorité suggérée |
|---|---|---|
| ~~Que faire de `index_docs.py` dans rag-admin ?~~ | **Résolu — T009** : supprimé | — |
| Que faire de `ask_rag.py` ? | Nettoyage du périmètre | Moyenne |
| ~~`source_id`, `gmail_message_id`, `attachment_sha256` : quel producteur ?~~ | **Résolu — T010** : supprimés de `build_doc_key()` | — |
| `from` vs `sender` : quel nom canonique dans le contrat ? | Fiabilité des citations expéditeur | Moyenne |
| `search_scope=exhaustive` : à implémenter ou à retirer des prompts ? | Cohérence des prompts listing | Basse — cosmétique |
| Étendre le contrat minimal life-rag aux champs recommandés (`subject`, `date`, etc.) ? | Fiabilité du fonctionnement optimal | Haute — à coordonner avec life-rag |
| Découper `rag_api.py` en modules ? | Maintenabilité | Basse — ne change pas le comportement |
