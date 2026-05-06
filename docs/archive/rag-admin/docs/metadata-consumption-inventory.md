# Inventaire des métadonnées consommées par rag-admin

Document factuel. Toute information non vérifiable dans le code source est marquée **[hypothèse]**.

---

## 1. Sources de lecture des métadonnées

rag-admin lit les métadonnées Chroma à 6 endroits distincts dans `rag_api.py`.

| Fonction | Nature de la lecture |
|---|---|
| `semantic_search()` | Extraction principale : hydrate le dataclass `RetrievedChunk` depuis les métadonnées Chroma retournées par `collection.query()` |
| `lexical_fallback_search()` | Même extraction que `semantic_search()` pour les chunks retournés par `collection.get()` |
| `build_doc_key()` | Lit `chunk.metadata` (dict brut) **et** les attributs directs du dataclass pour calculer la clé de regroupement documentaire |
| `dedupe_chunks()` | Lit `chunk.file_name` et `chunk.chunk_index` (attributs du chunk) pour construire une clé de déduplication de secours |
| `aggregate_by_document()` | Propage les métadonnées manquantes entre chunks du même document agrégé |
| `format_chunk_sources_for_debug()` / `format_docs_for_debug()` | Lit `chunk.metadata.get("document_id")` directement depuis le dict brut pour les réponses des endpoints `/debug/*` |

---

## 2. Liste des champs lus

### 2.1 Champs lus lors de l'hydratation du `RetrievedChunk`

Ces lectures se produisent dans `semantic_search()` et `lexical_fallback_search()`, qui utilisent exactement le même code d'extraction.

| Champ Chroma | Méthode d'accès | Mappé vers | Comportement si absent |
|---|---|---|---|
| `source_type` | `(meta or {}).get("source_type", "unknown")` | `RetrievedChunk.source_type` | Valeur par défaut `"unknown"` |
| `file_name` | `(meta or {}).get("file_name")` | `RetrievedChunk.file_name` | `None` |
| `file_path` | `(meta or {}).get("file_path")` | `RetrievedChunk.file_path` | `None` |
| `subject` | `(meta or {}).get("subject")` | `RetrievedChunk.subject` | `None` |
| `from` | `(meta or {}).get("from")` | `RetrievedChunk.sender` | Tentative sur `sender` |
| `sender` | `(meta or {}).get("sender")` | `RetrievedChunk.sender` | `None` (si `from` aussi absent) |
| `date` | `(meta or {}).get("date")` | `RetrievedChunk.date` | `None` |
| `chunk_index` | `(meta or {}).get("chunk_index")` | `RetrievedChunk.chunk_index` | `None` |

> **Note sur `from` / `sender`** : les deux champs sont tentés dans l'ordre. `from` est un mot réservé Python mais utilisable comme clé de dict. Si ni `from` ni `sender` ne sont présents, `RetrievedChunk.sender` vaut `None`.

### 2.2 Champs lus dans `build_doc_key()`

`build_doc_key()` lit depuis deux sources pour chaque champ : d'abord le dict `chunk.metadata` (données brutes Chroma), puis l'attribut direct du dataclass `RetrievedChunk` via `getattr()`. Le premier non-nul est retourné.

| Champ | Source 1 : `meta.get(field)` | Source 2 : `getattr(chunk, field, None)` | Priorité |
|---|---|---|---|
| `document_id` | Oui | Non (pas d'attribut sur le dataclass) | 1 |
| `source_id` | Oui | Non | 2 |
| `gmail_message_id` | Oui | Non | 3 |
| `attachment_sha256` | Oui | Non | 4 |
| `file_path` | Oui | Oui (`RetrievedChunk.file_path`) | 5 |
| `file_name` | Oui | Oui (`RetrievedChunk.file_name`) | 6 |
| `subject` | Oui | Oui (`RetrievedChunk.subject`) | 7 |

Si aucun des 7 champs ne donne une valeur non-nulle, `build_doc_key()` retourne :
```
fallback::<chunk.file_name ou ''>>::<chunk.subject ou ''>>::<chunk.text[:80]>
```

### 2.3 Champs lus dans `dedupe_chunks()`

Utilisés uniquement lorsque `chunk.id` est vide ou égal à la chaîne `"None"` :

| Champ | Source | Usage |
|---|---|---|
| `chunk.file_name` | Attribut `RetrievedChunk` | Construction d'une clé composite de déduplication |
| `chunk.chunk_index` | Attribut `RetrievedChunk` | Construction d'une clé composite de déduplication |

Clé construite : `<file_name>|<chunk_index>|<text[:120]>`

### 2.4 Champs lus dans `format_chunk_sources_for_debug()` et `format_docs_for_debug()`

Ces fonctions alimentent les endpoints `/debug/retrieve` et la section `chunk_sources` du payload debug de `/v1/chat/completions`.

| Champ | Source | Présent dans la sortie debug |
|---|---|---|
| `document_id` | `(c.metadata or {}).get("document_id")` — dict brut | Oui (pour les chunks et les docs agrégés) |
| `file_name` | `c.file_name` — attribut | Oui |
| `subject` | `c.subject` — attribut | Oui |
| `sender` | `c.sender` — attribut (affiché sous la clé `"from"`) | Oui |
| `date` | `c.date` — attribut | Oui |
| `chunk_index` | `c.chunk_index` — attribut | Oui |
| `score` / `best_score` | Calculé (non issu de Chroma) | Oui |
| `id` | `c.id` — issu des `ids` Chroma | Oui |

> **Note** : `document_id` est le seul champ relu directement depuis `chunk.metadata` (dict brut) dans les fonctions de debug, en parallèle de ce qui a déjà été hydraté dans le dataclass. C'est le seul point de lecture directe du dict brut en dehors de `build_doc_key()`.

### 2.5 Champs propagés dans `aggregate_by_document()`

`aggregate_by_document()` ne lit pas Chroma directement. Elle propage les métadonnées manquantes entre chunks appartenant au même document agrégé.

| Champ | Règle de propagation |
|---|---|
| `file_name` | Si `AggregatedDocument.file_name` est `None` et `chunk.file_name` est non-nul → propagé |
| `file_path` | Même règle |
| `subject` | Même règle |
| `sender` | Même règle |
| `date` | Même règle |

> Conséquence : un `AggregatedDocument` peut obtenir des métadonnées d'affichage depuis n'importe quel chunk du groupe, pas nécessairement le premier.

---

## 3. Classification des champs

### 3.1 Champs structurants

Leur absence modifie le comportement fonctionnel, pas seulement l'affichage.

| Champ | Impact si absent |
|---|---|
| `document_id` | `build_doc_key()` descend la chaîne de fallback. Si aucun autre champ n'est disponible, la clé est textuelle (instable : change si le texte varie légèrement). Regroupement documentaire potentiellement incorrect. |
| `file_name` | Sans `file_name`, `file_path` ou `subject`, `build_doc_key()` tombe sur le fallback textuel. `dedupe_chunks()` produit une clé composite dégradée. Citations vides en mode RAG. |
| `source_type` | Valeur fixe `"unknown"` propagée dans tous les résultats. Pas de différenciation email / PDF / autre. Impact indirect sur le filtrage si implémenté ultérieurement. |

### 3.2 Champs d'affichage

Leur absence n'affecte ni le retrieval, ni l'agrégation, ni le scoring. Seule la qualité des citations dans les réponses est dégradée.

| Champ | Usage d'affichage |
|---|---|
| `subject` | Affiché dans `[S1] subject=...` et `[D1] subject=...` |
| `from` / `sender` | Affiché dans `[S1] from=...` et `[D1] from=...` |
| `date` | Affiché dans `[S1] date=...` et `[D1] date=...` |
| `file_path` | Disponible dans les données debug — non affiché dans les citations LLM |
| `chunk_index` | Affiché dans `[S1] chunk=...` |

### 3.3 Champs de fallback dans `build_doc_key()`

Présents dans la logique de code mais jamais produits par aucun producteur connu dans le projet.

| Champ | Statut |
|---|---|
| `source_id` | Présent en position 2 dans `build_doc_key()`. Producteur inconnu. **[hypothèse : pipeline life-rag complet non déployé localement]** |
| `gmail_message_id` | Présent en position 3. Indique une origine email Gmail. Producteur inconnu. **[hypothèse : pipeline Gmail de life-rag]** |
| `attachment_sha256` | Présent en position 4. Indique des pièces jointes hachées. Producteur inconnu. **[hypothèse : pipeline d'attachements de life-rag]** |

---

## 4. Utilisation réelle par contexte

| Champ | Retrieval | Agrégation / regroupement | Citations LLM | Debug endpoints |
|---|---|---|---|---|
| `document_id` | — | Clé primaire dans `build_doc_key()` | — | Affiché |
| `source_id` | — | Clé secondaire dans `build_doc_key()` | — | — |
| `gmail_message_id` | — | Clé tertiaire dans `build_doc_key()` | — | — |
| `attachment_sha256` | — | Clé quaternaire dans `build_doc_key()` | — | — |
| `file_path` | — | Clé quincenaire + propagation | — | Affiché |
| `file_name` | — | Clé sentenaire + propagation + déduplication fallback | `file=` dans `[S]` et `[D]` | Affiché |
| `subject` | — | Clé finale + propagation | `subject=` dans `[S]` et `[D]` | Affiché |
| `source_type` | — | — | — | — |
| `from` / `sender` | — | Propagation | `from=` dans `[S]` et `[D]` | Affiché |
| `date` | — | Propagation | `date=` dans `[S]` et `[D]` | Affiché |
| `chunk_index` | — | Déduplication fallback | `chunk=` dans `[S]` | Affiché |

> **Scoring** : aucun champ de métadonnées n'intervient dans le calcul du score. Le score est calculé depuis la distance vectorielle Chroma (`1 / (1 + distance)`) ou fixé à `0.20` pour le fallback lexical. Les métadonnées ne modifient pas le ranking.

---

## 5. Incohérences identifiées

### 5.1 `source` produit par `index_docs.py` ≠ `file_name` attendu par `rag_api.py`

`index_docs.py` stocke le chemin du fichier dans un champ nommé `source` :
```python
metadatas=[{"source": str(path), "chunk_index": i}]
```

`rag_api.py` lit `file_name` et `file_path`, jamais `source`. Le champ `source` est donc **silencieusement ignoré** lors de l'hydratation du `RetrievedChunk`. Les chunks produits par `index_docs.py` ont `file_name=None` et `file_path=None` dans rag-admin.

Conséquences :
- Citations LLM sans nom de fichier pour ces chunks
- `build_doc_key()` ne trouve ni `file_name` ni `file_path` → tombe sur le fallback textuel
- Regroupement documentaire instable pour tous les chunks locaux

### 5.2 `document_id` absent des chunks produits par `index_docs.py`

`index_docs.py` ne produit aucun `document_id`. Tous les chunks locaux tombent immédiatement en position 5 de la chaîne de fallback de `build_doc_key()`, puis en fallback textuel faute de `file_path` et `file_name` valides (voir 5.1).

### 5.3 `source_type` absent des chunks produits par `index_docs.py`

`index_docs.py` ne produit pas de `source_type`. Tous les chunks locaux ont `source_type="unknown"` dans rag-admin. Pas d'impact fonctionnel immédiat, mais la valeur `"unknown"` se propage dans toutes les réponses debug.

### 5.4 `source_id`, `gmail_message_id`, `attachment_sha256` : champs sans producteur connu

Ces trois champs sont présents dans la logique de `build_doc_key()` mais aucun producteur connu dans ce dépôt ne les génère. Leur présence suppose l'existence d'un pipeline life-rag complet non déployé localement. **[hypothèse]**

### 5.5 Ambiguïté `from` vs `sender`

`semantic_search()` tente `from` en premier, puis `sender` en fallback :
```python
sender=(meta or {}).get("from") or (meta or {}).get("sender"),
```

Le nom effectivement utilisé par le producteur réel (life-rag) n'est pas documenté côté rag-admin. Si le producteur utilise `sender` et que `from` contient une valeur parasite, `from` serait utilisé à tort. **[hypothèse : ce cas ne s'est pas produit en pratique]**

### 5.6 Contrat minimal attendu de life-rag vs champs réellement exploités

Le `global-context.md` définit le contrat minimal attendu depuis life-rag : `document_id`, `source_type`, `file_name`, `chunk_index`.

rag-admin exploite en réalité davantage de champs : `subject`, `sender`/`from`, `date`, `file_path`, `source_id`, `gmail_message_id`, `attachment_sha256`. Ces champs supplémentaires ne font pas partie du contrat minimal documenté mais sont attendus implicitement pour un fonctionnement optimal (citations complètes, regroupement fiable).

---

## Résumé

| Champ | Produit par `index_docs.py` | Dans le contrat life-rag | Exploité par `rag_api.py` |
|---|---|---|---|
| `source` | Oui | Non | **Non** — ignoré |
| `chunk_index` | Oui | Oui | Oui |
| `document_id` | **Non** | Oui | Oui (clé primaire) |
| `source_type` | **Non** | Oui | Oui |
| `file_name` | **Non** | Oui | Oui |
| `file_path` | Non | Non | Oui |
| `subject` | Non | Non | Oui |
| `from` / `sender` | Non | Non | Oui |
| `date` | Non | Non | Oui |
| `source_id` | Non | Non | Oui (fallback) |
| `gmail_message_id` | Non | Non | Oui (fallback) |
| `attachment_sha256` | Non | Non | Oui (fallback) |
