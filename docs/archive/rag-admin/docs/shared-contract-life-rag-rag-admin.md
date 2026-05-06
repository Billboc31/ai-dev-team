# Contrat partagé life-rag ↔ rag-admin

Document de référence définissant l'interface formelle entre life-rag (producteur) et rag-admin (consommateur) via les métadonnées des chunks stockés dans Chroma.

Ce document décrit ce que **rag-admin suppose** pouvoir lire dans Chroma. Il ne prescrit pas l'implémentation interne de life-rag. Toute information non vérifiable dans le code source est marquée **[hypothèse]**. Tout choix non encore tranché est marqué **[à décider]**.

Cohérent avec :
- T003 — `docs/metadata-consumption-inventory.md`
- T004 — `docs/architecture-target.md`
- T005 — `docs/aggregation-strategy-analysis.md`

---

## 1. Périmètre du contrat

### Point d'échange unique

**Chroma est le seul mécanisme de communication entre life-rag et rag-admin.** Il n'existe pas d'API HTTP, d'événements, de files de messages ni de fichiers partagés entre les deux projets. Le contrat porte exclusivement sur les **métadonnées des chunks** telles qu'elles sont stockées dans Chroma au moment où rag-admin les lit.

```
life-rag  ──(écrit)──▶  Chroma  ◀──(lit)──  rag-admin
```

### Unité d'échange : le chunk

Un document source est découpé en N chunks par life-rag. Chaque chunk est une entrée indépendante dans Chroma avec :
- un identifiant Chroma (`chunk.id`)
- un contenu textuel (`chunk.text`)
- un vecteur d'embedding
- des **métadonnées** (dict clé-valeur) — objet de ce contrat

rag-admin reconstitue l'identité du document source à partir des métadonnées de ses chunks via `build_doc_key()`. Il ne connaît pas la structure interne de life-rag.

### Séparation des responsabilités

| Rôle | Projet | Responsabilité |
|---|---|---|
| Producteur | life-rag | Indexer les documents, produire les métadonnées conformément à ce contrat |
| Consommateur | rag-admin | Lire Chroma, effectuer le retrieval, construire les réponses |

rag-admin ne produit jamais de données dans Chroma. Il ne corrige pas les métadonnées des chunks existants.

### Hors périmètre de ce contrat

- API HTTP de rag-admin
- WebUI et clients consommateurs
- Logique LLM et construction des prompts
- Pipeline interne de life-rag (extraction, chunking, embedding) — hors production des métadonnées
- Format et dimension des vecteurs d'embedding

---

## 2. Contrat minimal (champs obligatoires)

Ces quatre champs sont obligatoires. Leur absence ou non-conformité entraîne un comportement dégradé non acceptable dans rag-admin.

---

### `document_id`

| Propriété | Valeur |
|---|---|
| **Type** | `string` |
| **Contrainte** | Non vide, stable, unique par document, cohérent entre tous les chunks du même document |
| **Rôle dans rag-admin** | Clé primaire dans `build_doc_key()` — priorité 1 sur 8 niveaux de fallback |

**Détail du rôle** : `build_doc_key()` retourne `document_id` dès qu'il est présent et non vide. Tous les chunks partageant le même `document_id` sont regroupés dans le même `AggregatedDocument`. C'est le seul mécanisme de regroupement fiable.

**Contrainte de stabilité** : un document non modifié doit produire le même `document_id` à chaque indexation. Un changement de `document_id` entre deux indexations fragmente silencieusement le document en deux entrées distinctes dans les résultats listing.

**Contrainte d'unicité** : deux documents sources distincts doivent avoir des `document_id` distincts. Une collision fusionne les chunks de deux documents non liés dans le même `AggregatedDocument`.

**Contrainte de cohérence** : tous les chunks d'un même document doivent partager exactement le même `document_id`. Un chunk avec un `document_id` différent des autres est traité comme un document séparé.

**Conséquence si absent** : `build_doc_key()` descend sur `source_id` (niveau 2), puis `gmail_message_id` (3), `attachment_sha256` (4), `file_path` (5), `file_name` (6), `subject` (7), puis sur un fallback textuel instable (8). En pratique avec les chunks locaux actuels, le fallback textuel est systématiquement atteint — aucun regroupement documentaire ne se produit.

---

### `source_type`

| Propriété | Valeur |
|---|---|
| **Type** | `string` |
| **Contrainte** | Non vide. La valeur `"unknown"` est techniquement tolérée mais considérée dégradée. |
| **Rôle dans rag-admin** | Catégorisation du chunk dans `RetrievedChunk.source_type`. Propagé dans tous les résultats debug. |

**Détail du rôle** : `source_type` est lu par `semantic_search()` et `lexical_fallback_search()` lors de l'hydratation de chaque `RetrievedChunk`. Il est visible dans les réponses des endpoints `/debug/retrieve` et dans le payload debug de `/v1/chat/completions`.

**Conséquence si absent** : valeur `"unknown"` imposée par défaut. Tous les chunks locaux actuels ont `source_type="unknown"`. Pas d'impact fonctionnel immédiat sur le retrieval, mais perte d'information de catégorisation.

---

### `file_name`

| Propriété | Valeur |
|---|---|
| **Type** | `string` |
| **Contrainte** | Non vide. Nom du fichier source uniquement — pas le chemin complet. Cohérent entre tous les chunks du même document. Le champ doit s'appeler `file_name` (et non `source` ou autre). |
| **Rôle dans rag-admin** | Clé secondaire dans `build_doc_key()` (priorité 6), clé de déduplication de secours dans `dedupe_chunks()`, contenu des citations `[S] file=` et `[D] file=` |

**Détail du rôle** :
- Dans `build_doc_key()` : utilisé si `document_id`, `source_id`, `gmail_message_id`, `attachment_sha256` et `file_path` sont tous absents
- Dans `dedupe_chunks()` : si `chunk.id` est vide ou `"None"`, la clé composite de déduplication est `<file_name>|<chunk_index>|<text[:120]>`
- Dans les citations : affiché dans `[S1] file=facture.pdf` dans les réponses RAG

**Incohérence actuelle** : `index_docs.py` stocke le chemin du fichier dans un champ nommé `source`, pas `file_name`. Ce champ `source` est **silencieusement ignoré** par rag-admin. Les chunks produits par `index_docs.py` ont `file_name=None` dans rag-admin (documenté en T003 §5.1).

**Conséquence si absent** : descente sur `subject` (niveau 7) puis fallback textuel (niveau 8). Citations sans nom de fichier.

---

### `chunk_index`

| Propriété | Valeur |
|---|---|
| **Type** | `integer` ≥ 0 |
| **Contrainte** | Séquentiel à partir de 0 au sein d'un document. Cohérent entre indexations. |
| **Rôle dans rag-admin** | Ordre du chunk dans le document source, clé de déduplication de secours dans `dedupe_chunks()`, affiché dans les citations `[S] chunk=` |

**Conséquence si absent** : la clé composite de déduplication dans `dedupe_chunks()` est dégradée — repose davantage sur le contenu textuel.

---

## 3. Contraintes globales

Ces contraintes s'appliquent au contrat dans son ensemble, indépendamment des champs individuels.

### Stabilité du `document_id`

Un `document_id` assigné à un document ne doit pas changer tant que le document source n'est pas modifié. Si le document est re-traité sans modification de contenu, il doit produire le même `document_id`.

**Pourquoi** : rag-admin calcule `build_doc_key()` à chaque requête depuis les métadonnées en temps réel. Il ne maintient aucun index local de correspondance document → clé. Un `document_id` instable fragmente silencieusement le même document en plusieurs entrées dans les résultats listing entre deux indexations.

### Unicité au niveau document

Deux documents sources distincts doivent produire des `document_id` distincts. La garantie d'unicité est entièrement de la responsabilité de life-rag.

**Pourquoi** : `aggregate_by_document()` fusionne sans condition tous les chunks portant la même clé. rag-admin n'a aucun moyen de détecter une collision.

### Cohérence interne au document

Tous les chunks produits depuis le même document source doivent partager exactement les mêmes valeurs pour `document_id`, `source_type` et `file_name`.

**Pourquoi** : `aggregate_by_document()` propage les métadonnées manquantes entre chunks du même groupe (si un chunk n'a pas de `file_name` mais qu'un autre du groupe en a un, il est propagé). Des valeurs incohérentes entre chunks produiraient un `AggregatedDocument` avec des attributs d'affichage mélangés.

### Reproductibilité

Pour un même document source non modifié, une ré-indexation doit produire les mêmes valeurs de `document_id`, `source_type`, `file_name` et `chunk_index`.

**Pourquoi** : rag-admin ne maintient aucun état entre requêtes. Si les métadonnées changent entre deux indexations, le comportement de rag-admin change silencieusement — sans erreur, sans log spécifique.

---

## 4. Contrat étendu (champs recommandés)

Ces champs ne sont pas obligatoires. Leur absence ne déclenche pas de dysfonctionnement mais dégrade la qualité des citations et des réponses.

---

### `subject`

**Contexte** : chunks d'origine email.

**Bénéfice dans rag-admin** :
- Clé de regroupement tertiaire dans `build_doc_key()` (priorité 7) — permet de regrouper les chunks d'un même email si `document_id` et `file_name` sont absents
- Affiché dans les citations `[S1] subject=Facture Bouygues` et `[D1] subject=...`

**Impact si absent** : pour les emails sans `document_id` ni `file_name`, descente directe au fallback textuel (niveau 8). Aucun regroupement possible entre chunks du même email. Citations email sans objet.

---

### `sender` ou `from`

**Contexte** : chunks d'origine email.

**Bénéfice dans rag-admin** : affiché dans les citations `[S1] from=...` et `[D1] from=...`. N'intervient pas dans le regroupement documentaire.

**Impact si absent** : citations email sans expéditeur. Dégradation de la qualité de réponse uniquement.

**Ambiguïté connue** : rag-admin tente les deux noms dans l'ordre — `(meta or {}).get("from") or (meta or {}).get("sender")`. Le nom effectivement produit par life-rag n'est pas documenté dans rag-admin. **[à décider : choisir un nom canonique unique et standardiser dans les deux projets]**

---

### `date`

**Contexte** : tous types de documents datés (emails, factures, relevés).

**Bénéfice dans rag-admin** : affiché dans les citations `[S1] date=...` et `[D1] date=...`. N'intervient pas dans le regroupement documentaire.

**Impact si absent** : citations sans date. Dégradation de la qualité de réponse uniquement.

---

### `file_path`

**Contexte** : documents fichiers avec chemin absolu connu.

**Bénéfice dans rag-admin** :
- Clé de regroupement dans `build_doc_key()` à la priorité 5 — avant `file_name` (priorité 6)
- Plus discriminant que `file_name` seul : le chemin absolu est généralement unique même si deux fichiers portent le même nom
- Disponible dans les réponses des endpoints debug

**Impact si absent** : descente sur `file_name` (priorité 6). Impact faible si `file_name` est présent. Impact significatif si deux fichiers distincts portent le même nom (collision R1 documentée en T005).

---

## 5. Tolérance legacy

rag-admin tolère aujourd'hui des chunks non conformes au contrat minimal via trois mécanismes de fallback dans `build_doc_key()`. Ces mécanismes existent pour assurer la continuité de service avec les données existantes. Ils sont maintenus intentionnellement mais reconnus comme dégradés.

---

### Fallback sur `file_name` (niveau 6)

**Activé quand** : `document_id`, `source_id`, `gmail_message_id`, `attachment_sha256` et `file_path` sont tous absents ou de valeur falsy (vide, `None`, `0`, `False`).

**Pourquoi il existe** : avant l'introduction formelle de `document_id` dans le contrat, `file_name` était l'identifiant naturel des documents fichiers. Des chunks produits avant ce contrat en dépendent encore.

**Cas où ça fonctionne correctement** : corpus de documents avec des noms de fichiers uniques.

**Cas où ça casse** :
- Deux fichiers distincts portant le même nom dans des répertoires différents (ex. plusieurs `facture.pdf` de prestataires différents) → fusionnés dans le même `AggregatedDocument` (T005 R1)
- Résultat : documents non liés mélangés, informations incorrectes en mode listing

---

### Fallback sur `subject` (niveau 7)

**Activé quand** : tous les champs des niveaux 1 à 6 sont absents ou falsy.

**Pourquoi il existe** : pour les emails indexés sans `document_id` ni `file_name`, `subject` est l'identifiant le plus naturel.

**Cas où ça fonctionne correctement** : emails avec des objets suffisamment spécifiques et uniques.

**Cas où ça casse** :
- Deux emails distincts avec le même objet (ex. `"Votre facture du mois"`, `"Récapitulatif mensuel"`) → fusionnés dans le même `AggregatedDocument` (T005 R2)
- Résultat : emails non liés mélangés, contenu incohérent dans les réponses

---

### Fallback textuel (niveau 8)

**Activé quand** : les 7 champs de la chaîne (`document_id` à `subject`) sont tous absents ou falsy.

**Clé produite** : `fallback::<file_name ou ''>>::<subject ou ''>>::<chunk.text[:80]>`

**Pourquoi il existe** : garantit un comportement non-crashant pour des chunks totalement non conformes. Sans ce fallback, rag-admin lèverait une exception ou produirait des clés vides.

**Cas où ça casse** :

1. **Fragmentation** (T005 R5) : un document découpé en N chunks produit N clés différentes (une par chunk, basée sur leur texte respectif). Aucun regroupement ne se produit — le document apparaît comme N documents séparés en mode listing. Probabilité : **100% pour les chunks produits par `index_docs.py`** dans l'état actuel.

2. **Instabilité** (T005 R3) : si le texte d'un chunk varie légèrement lors d'une ré-indexation (encodage PDF différent, normalisation des espaces), la clé change → le même document produit deux entrées distinctes selon la version indexée.

3. **Collision** : deux documents courts avec un début de texte similaire peuvent obtenir la même clé → fusion non souhaitée.

---

## 6. Interdictions futures

Ces pratiques doivent cesser à terme. Chacune est conditionnelle à une précondition explicite — elles ne sont pas des actions immédiates.

| Pratique à interdire | Justification | Précondition pour supprimer le support |
|---|---|---|
| **Chunks sans `document_id`** | Provoque un fallback instable (niveaux 6–8). Aucun regroupement documentaire fiable. | Réindexation complète ou migration des métadonnées dans Chroma |
| **`file_name` comme clé primaire effective** (niveau 6 atteint en production) | Non unique — collisions réelles dans un corpus de documents personnels | Tous les chunks actifs doivent avoir un `document_id` valide |
| **Fallback textuel actif en production** (niveau 8 atteint) | Instable, non unique, 1 chunk = 1 document. Résultats listing incorrects. | Tous les chunks doivent avoir au minimum `document_id` ou `file_name` |
| **Champ `source` au lieu de `file_name`** | Ignoré silencieusement par rag-admin — information de chemin entièrement perdue | `index_docs.py` retiré du périmètre de rag-admin ou mis à jour pour produire `file_name` |
| **Ambiguïté `from` vs `sender`** | rag-admin tente les deux noms sans garantie d'ordre côté producteur. Comportement non déterministe si les deux sont présents. | Choix d'un nom canonique unique, standardisé dans life-rag et rag-admin **[à décider]** |
| **Niveaux 2–4 sans producteur documenté** (`source_id`, `gmail_message_id`, `attachment_sha256`) | Présents dans la logique de `build_doc_key()` mais aucun producteur connu localement — code potentiellement mort **[hypothèse]** | Clarifier l'origine avec life-rag, ou supprimer ces niveaux dans un ticket dédié |

---

## 7. Compatibilité et migration

### Situation actuelle

Deux populations de chunks coexistent dans la collection Chroma `documents` :

| Population | Producteur | `document_id` | `file_name` | Regroupement dans rag-admin |
|---|---|---|---|---|
| Chunks conformes | life-rag (contrat complet) | Présent | Présent | Nominal — via `document_id` |
| Chunks non conformes | `index_docs.py` | Absent | Absent (`source` ignoré) | Dégradé — fallback textuel, 1 chunk = 1 document |

Ces deux populations sont traitées par la même logique dans rag-admin. Il n'existe aucune distinction visible, aucun log spécifique, aucune alerte pour les chunks dégradés.

### Comportement actuel de rag-admin face au legacy

rag-admin applique silencieusement la chaîne de fallback sans signaler la non-conformité. Un chunk dégradé :
- est retrieval correctement (le retrieval ne dépend pas des métadonnées)
- contribue aux résultats de requête (son texte est pertinent)
- mais est présenté comme un document séparé en mode listing
- et produit des citations sans nom de fichier ni expéditeur

Il n'existe aucun moyen pour rag-admin de distinguer un chunk dégradé d'un chunk conforme à la lecture.

### Stratégie implicite de transition

Aucune stratégie de migration n'est actuellement décidée. Trois options sont envisageables — le choix est hors périmètre de ce document **[à décider dans un ticket dédié]** :

**Option A — Tolérance permanente** : maintenir les mécanismes de fallback indéfiniment. Les chunks produits par `index_docs.py` continuent à fonctionner de façon dégradée. Aucune action sur Chroma.

**Option B — Ré-indexation via life-rag** : re-produire les métadonnées conformes pour les documents actuellement indexés par `index_docs.py`, en passant par le pipeline life-rag. Aucune modification de rag-admin.

**Option C — Migration directe des métadonnées** : enrichir les métadonnées des chunks existants directement dans Chroma (ajout de `document_id`, renommage `source` → `file_name`), sans ré-indexer les documents. Approche chirurgicale mais risquée sans test préalable sur une copie.

Quelle que soit l'option choisie, la suppression des mécanismes de fallback dans `build_doc_key()` ne peut intervenir qu'après validation que **tous les chunks actifs dans Chroma** sont conformes au contrat minimal.
