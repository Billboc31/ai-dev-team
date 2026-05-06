# Plan T006 — Formaliser le contrat partagé life-rag ↔ rag-admin

## Objectif

Produire `docs/shared-contract-life-rag-rag-admin.md` : le document de référence définissant l'interface formelle entre life-rag (producteur) et rag-admin (consommateur) via les métadonnées des chunks stockés dans Chroma.

Ce document n'est pas une spécification technique de life-rag. Il décrit ce que rag-admin a le droit de supposer et ce que life-rag doit garantir pour que le système fonctionne correctement.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/shared-contract-life-rag-rag-admin.md` | Créer (fichier inexistant) |

Aucun autre fichier ne doit être modifié.

---

## Sources à consulter pour rédiger

| Source | Ce qu'elle apporte |
|---|---|
| `docs/metadata-consumption-inventory.md` (T003) | Liste complète des champs consommés, méthodes d'accès, incohérences |
| `docs/architecture-target.md` (T004) | Séparation life-rag / rag-admin, contrat minimal attendu, champs à statut indéterminé |
| `docs/aggregation-strategy-analysis.md` (T005) | Chaîne de fallback de `build_doc_key()`, risques R1–R6, propriétés de stabilité/unicité/reproductibilité |
| `docs/ai/global-context.md` | Contrat minimal documenté (document_id, source_type, file_name, chunk_index) |

---

## Étapes

### 1. Périmètre du contrat

Définir clairement ce que ce contrat couvre et ce qu'il ne couvre pas.

**À documenter :**

- **Point d'échange unique** : Chroma est le seul mécanisme de communication entre life-rag et rag-admin. Il n'y a pas d'API HTTP, d'événements, ni de fichiers partagés entre les deux projets. Le contrat porte exclusivement sur les métadonnées des chunks stockés dans Chroma.

- **Unité d'échange** : le chunk. Un document source est découpé en N chunks par life-rag. Chaque chunk est une entrée indépendante dans Chroma avec ses propres métadonnées. rag-admin reconstitue le document à partir des chunks via `build_doc_key()`.

- **Rôles** :
  - life-rag = producteur exclusif — seul responsable de la qualité et de la conformité des métadonnées
  - rag-admin = consommateur exclusif — ne produit jamais dans Chroma, ne corrige pas les métadonnées

- **Hors périmètre** : API HTTP, WebUI, logique LLM, pipeline interne life-rag (hors production des métadonnées), format des embeddings.

---

### 2. Contrat minimal (champs obligatoires)

Pour chaque champ, documenter : nom, type attendu, contrainte, rôle précis dans rag-admin, conséquence si absent ou non conforme.

#### `document_id`

- **Type** : string non vide
- **Contraintes** :
  - Stable : un document non modifié conserve le même `document_id` entre deux indexations
  - Unique : deux documents distincts ont des `document_id` différents
  - Cohérent : tous les chunks d'un même document portent le même `document_id`
- **Rôle dans rag-admin** : clé primaire dans `build_doc_key()` (priorité 1) — détermine le regroupement documentaire en mode listing
- **Conséquence si absent** : descente sur la chaîne de fallback jusqu'au niveau 8 → regroupement instable ou absent (voir T005 R5)
- **Conséquence si non stable** : un même document produit des clés différentes selon la version indexée → fragmentation en mode listing

#### `source_type`

- **Type** : string non vide, valeur parmi un ensemble connu (ex. `"pdf"`, `"email"`, `"text"`)
- **Contrainte** : non vide — valeur `"unknown"` interdite à terme
- **Rôle dans rag-admin** : catégorisation du chunk dans `RetrievedChunk.source_type`. Non utilisé dans le routing actuel mais propagé dans tous les résultats debug
- **Conséquence si absent** : valeur `"unknown"` systématique dans toutes les réponses debug

#### `file_name`

- **Type** : string non vide, nom du fichier (pas chemin complet)
- **Contrainte** : cohérent entre tous les chunks du même document
- **Rôle dans rag-admin** :
  - Clé secondaire dans `build_doc_key()` (priorité 6)
  - Clé de déduplication de secours dans `dedupe_chunks()` (si `chunk.id` absent)
  - Contenu des citations `[S] file=...` et `[D] file=...`
- **Conséquence si absent** : descente sur `subject` puis fallback textuel → regroupement dégradé, citations sans nom de fichier
- **Important** : le champ doit s'appeler `file_name` — le champ `source` produit par `index_docs.py` est **ignoré** par rag-admin (incohérence documentée en T003 §5.1)

#### `chunk_index`

- **Type** : entier ≥ 0
- **Contrainte** : séquentiel à partir de 0 au sein d'un document, sans trous
- **Rôle dans rag-admin** :
  - Ordre du chunk dans le document source
  - Clé de déduplication de secours dans `dedupe_chunks()` : `<file_name>|<chunk_index>|<text[:120]>`
  - Affiché dans les citations `[S] chunk=...`
- **Conséquence si absent** : clé composite de déduplication dégradée (repose uniquement sur le texte)

---

### 3. Contraintes globales

Quatre propriétés attendues du contrat dans son ensemble, indépendamment des champs individuels.

#### Stabilité du `document_id`

Un `document_id` assigné à un document ne doit pas changer tant que le document source n'est pas modifié. Si le document est re-traité sans modification, il doit produire le même `document_id`.

**Pourquoi** : rag-admin utilise `document_id` comme clé de regroupement. Un changement de `document_id` entre deux indexations fragmente le document en deux entrées distinctes dans les résultats listing.

#### Unicité au niveau document

Deux documents sources distincts doivent avoir des `document_id` distincts. La garantie d'unicité est la responsabilité de life-rag.

**Pourquoi** : rag-admin fusionne dans le même `AggregatedDocument` tous les chunks portant la même clé. Une collision de `document_id` entre deux documents distincts mélange leurs contenus (voir T005 R1).

#### Cohérence interne au document

Tous les chunks produits depuis le même document source doivent partager exactement le même `document_id`, `source_type` et `file_name`.

**Pourquoi** : `aggregate_by_document()` ne vérifie pas la cohérence des champs entre chunks d'un même groupe. Un chunk avec un `file_name` différent des autres serait accepté sans erreur mais provoquerait un affichage incohérent.

#### Reproductibilité

Pour un même document source non modifié, une ré-indexation doit produire les mêmes valeurs de `document_id`, `source_type`, `file_name` et `chunk_index`.

**Pourquoi** : rag-admin ne stocke pas d'état entre les requêtes. Si les métadonnées changent entre deux indexations, le comportement de rag-admin change silencieusement.

---

### 4. Contrat étendu (champs recommandés)

Ces champs ne sont pas obligatoires mais leur présence améliore significativement la qualité des réponses. Leur absence ne déclenche pas de dysfonctionnement mais dégrade les citations.

Pour chaque champ : utilité concrète dans rag-admin, impact si absent.

#### `subject`

- **Contexte** : chunks d'origine email
- **Rôle dans rag-admin** : clé tertiaire dans `build_doc_key()` (priorité 7), affiché dans les citations `[S] subject=` et `[D] subject=`
- **Impact si absent** : pour les emails, descente directe au fallback textuel si `file_name` et `file_path` sont aussi absents → regroupement emails non fiable

#### `sender` ou `from`

- **Contexte** : chunks d'origine email
- **Rôle dans rag-admin** : affiché dans les citations `[S] from=` et `[D] from=`. N'intervient pas dans le regroupement.
- **Impact si absent** : citations email sans expéditeur — dégradation de la qualité de réponse uniquement
- **Ambiguïté à documenter** : rag-admin tente les deux noms dans l'ordre (`from` puis `sender`). Le contrat doit trancher : un seul nom canonique doit être utilisé par life-rag. **[choix à décider dans ce ticket ou un ticket dédié]**

#### `date`

- **Contexte** : tous types de documents datés
- **Rôle dans rag-admin** : affiché dans les citations `[S] date=` et `[D] date=`. N'intervient pas dans le regroupement.
- **Impact si absent** : citations sans date — dégradation de la qualité de réponse uniquement

#### `file_path`

- **Contexte** : documents fichiers avec chemin absolu connu
- **Rôle dans rag-admin** : clé de regroupement niveau 5 dans `build_doc_key()` (avant `file_name`), disponible dans les réponses debug
- **Impact si absent** : descente sur `file_name` (niveau 6) — impact faible si `file_name` est présent
- **Avantage** : plus discriminant que `file_name` seul (chemin absolu unique vs nom pouvant être partagé)

---

### 5. Tolérance legacy

rag-admin tolère aujourd'hui des chunks non conformes au contrat minimal. Cette section doit documenter explicitement chaque mécanisme de tolérance : dans quels cas il est activé, pourquoi il existe, et ses limites.

#### Fallback sur `file_name` (niveau 6 dans `build_doc_key()`)

- **Activé quand** : `document_id`, `source_id`, `gmail_message_id`, `attachment_sha256` et `file_path` sont tous absents ou falsy
- **Pourquoi il existe** : avant l'introduction de `document_id` dans le contrat, `file_name` était l'identifiant naturel des documents fichiers
- **Limite** : non unique — deux fichiers distincts avec le même nom produisent la même clé (T005 R1)

#### Fallback sur `subject` (niveau 7 dans `build_doc_key()`)

- **Activé quand** : tous les champs des niveaux 1–6 sont absents ou falsy
- **Pourquoi il existe** : pour les emails indexés sans `document_id` ni `file_name`, `subject` est l'identifiant naturel
- **Limite** : non unique — deux emails avec le même objet sont fusionnés (T005 R2)

#### Fallback textuel (niveau 8 dans `build_doc_key()`)

- **Activé quand** : tous les 7 champs de la chaîne sont absents ou falsy
- **Pourquoi il existe** : garantit un comportement non-crashant même pour des chunks totalement non conformes
- **Clé produite** : `fallback::<file_name>::<subject>::<text[:80]>`
- **Limites** :
  - Instable si le texte change entre deux indexations (T005 R3)
  - Non unique si deux documents ont un début de texte similaire
  - 1 chunk = 1 document — aucun regroupement possible (T005 R5)
  - Concerne 100% des chunks produits par `index_docs.py` dans l'état actuel

---

### 6. Interdictions futures

Ce que le contrat doit interdire à terme — une fois les producteurs et les données migrés. Formuler chaque interdiction avec sa justification et sa précondition de suppression.

| Interdiction | Justification | Précondition pour supprimer le support |
|---|---|---|
| Chunks sans `document_id` | Provoque un fallback instable, aucun regroupement fiable | Réindexation complète ou migration des métadonnées existantes |
| `file_name` comme clé primaire (niveau 6 utilisé en production) | Non unique — collisions réelles dans un corpus personnel | Tous les chunks doivent avoir un `document_id` valide |
| Fallback textuel (niveau 8) actif en production | Instable, non unique, 1 chunk = 1 document | Tous les chunks doivent avoir au minimum `file_name` ou `document_id` |
| Champ `source` au lieu de `file_name` | Ignoré silencieusement par rag-admin — information perdue | `index_docs.py` doit être retiré du périmètre de rag-admin ou mis à jour |
| Ambiguïté `from` vs `sender` | Comportement non déterministe si les deux sont présents | Un nom canonique doit être choisi et standardisé dans le contrat |
| Champs `source_id`, `gmail_message_id`, `attachment_sha256` sans producteur documenté | Présents dans la logique mais jamais produits localement — code mort potentiel | Clarifier l'origine ou supprimer ces niveaux de `build_doc_key()` |

---

### 7. Compatibilité et migration

Décrire la coexistence actuelle des anciens et nouveaux chunks, le comportement de rag-admin face au legacy, et les options de migration.

**À documenter :**

#### Situation actuelle

rag-admin gère deux populations de chunks dans Chroma :
- Chunks conformes au contrat (produits par life-rag) : regroupement via `document_id` — comportement nominal
- Chunks non conformes (produits par `index_docs.py`) : `source` ignoré, fallback textuel systématique — 1 chunk = 1 document

Ces deux populations coexistent dans la même collection Chroma sans distinction visible depuis rag-admin.

#### Comportement de rag-admin face au legacy

rag-admin ne peut pas corriger les métadonnées des chunks existants. Il applique silencieusement la chaîne de fallback sans signaler la non-conformité. Il n'y a aucun mécanisme d'alerte ou de log spécifique pour les chunks dégradés.

#### Options de migration (à décrire sans trancher)

Trois stratégies sont envisageables — le choix n'est pas de la responsabilité de ce ticket :

1. **Tolérance permanente** : maintenir le fallback indéfiniment, accepter les comportements dégradés pour les anciens chunks
2. **Ré-indexation partielle** : re-produire les métadonnées des chunks non conformes via life-rag, sans toucher au code de rag-admin
3. **Migration des métadonnées en base** : enrichir directement les métadonnées des chunks existants dans Chroma sans ré-indexer les documents

Chaque option a des implications différentes sur life-rag et sur la stabilité de Chroma. **[décision à prendre dans un ticket dédié]**

---

## Structure cible de `docs/shared-contract-life-rag-rag-admin.md`

```
# Contrat partagé life-rag ↔ rag-admin

## Introduction
## 1. Périmètre du contrat
## 2. Contrat minimal (champs obligatoires)
  ### document_id
  ### source_type
  ### file_name
  ### chunk_index
## 3. Contraintes globales
  ### Stabilité du document_id
  ### Unicité au niveau document
  ### Cohérence interne au document
  ### Reproductibilité
## 4. Contrat étendu (champs recommandés)
  ### subject
  ### sender / from
  ### date
  ### file_path
## 5. Tolérance legacy
  ### Fallback sur file_name
  ### Fallback sur subject
  ### Fallback textuel
## 6. Interdictions futures
## 7. Compatibilité et migration
```

---

## Contraintes

- Ne pas modifier `rag_api.py` ni aucun autre fichier de code
- Ne pas proposer de refactor de `build_doc_key()` ou d'autres fonctions
- Ne pas inventer de champs non observés dans T003
- Rester strictement cohérent avec T003, T004 et T005
- Toute hypothèse doit être signalée explicitement
- Le choix du nom canonique `from` vs `sender` doit être signalé comme **[à décider]** si non tranché

---

## Risques

- Ce document engage implicitement life-rag sur des contraintes que ce projet n'a pas encore formalisées de son côté. Le Coder doit formuler le contrat comme "ce que rag-admin suppose" plutôt que comme "ce que life-rag doit faire" — la différence de formulation est importante pour ne pas dépasser le périmètre de rag-admin.
- La section "Interdictions futures" ne doit pas être confondue avec un plan d'action immédiat. Chaque interdiction est conditionnelle à une précondition (migration, ré-indexation) qui doit être explicitement mentionnée.

---

## Hors scope

- Modifier life-rag
- Implémenter la migration des métadonnées
- Supprimer les mécanismes de fallback dans `build_doc_key()`
- Choisir le nom canonique `from` vs `sender` (sauf si décidé dans ce ticket)
- Tickets T007 et suivants

---

## Critères d'acceptation

- `docs/shared-contract-life-rag-rag-admin.md` existe
- Les 4 champs obligatoires sont documentés avec type, contrainte, rôle et conséquence si absent
- Les 4 contraintes globales sont formalisées
- Les 4 champs recommandés sont documentés avec utilité et impact si absent
- Les 3 mécanismes de tolérance legacy sont décrits avec leurs limites
- Le tableau des interdictions futures est présent avec justification et précondition
- Les 3 options de migration sont décrites sans trancher
- Aucune hypothèse silencieuse — tout ce qui n'est pas vérifiable est marqué **[hypothèse]** ou **[à décider]**
- Aucun fichier de code n'a été modifié
