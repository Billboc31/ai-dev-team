# Plan T005 - Analyser la stratégie d'agrégation documentaire actuelle

## Objectif

Produire `docs/document-aggregation-strategy.md` : une analyse précise et factuelle de la logique d'agrégation des chunks en documents dans rag-admin, centrée sur `build_doc_key()` mais couvrant l'ensemble du pipeline d'agrégation. Ce document doit permettre de comprendre le comportement réel sans le modifier.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/document-aggregation-strategy.md` | Créer (fichier inexistant) |

Aucun autre fichier ne doit être modifié.

---

## Sources à consulter pour rédiger

| Source | Ce qu'elle apporte |
|---|---|
| `rag_api.py` lignes 547–609 | Code source de `build_doc_key()` et `aggregate_by_document()` |
| `rag_api.py` lignes 483–497 | Code source de `dedupe_chunks()` |
| `tests/test_build_doc_key.py` | Comportements attendus documentés par les tests |
| `docs/metadata-consumption-inventory.md` | Inventaire des champs et des producteurs connus |

---

## Étapes

### 1. Situer l'agrégation dans le pipeline global

Avant d'analyser `build_doc_key()`, établir que l'agrégation se déroule en **deux passes distinctes** et séquentielles, avec des objectifs différents :

| Passe | Fonction | Niveau | Objectif |
|---|---|---|---|
| 1 | `dedupe_chunks()` | Chunk | Éliminer les doublons de **chunks** issus de plusieurs variantes de requête |
| 2 | `aggregate_by_document()` + `build_doc_key()` | Document | Regrouper les chunks en **documents** logiques |

Ces deux passes ne sont pas interchangeables. Un document peut contenir plusieurs chunks distincts après la passe 1. La passe 2 ne fusionne pas des chunks identiques — elle regroupe des chunks différents appartenant au même document source.

---

### 2. Logique actuelle détaillée

#### 2a. `dedupe_chunks()` — déduplication au niveau chunk

Décrire le mécanisme exact :

1. Clé de déduplication = `chunk.id` (identifiant Chroma)
2. Si `chunk.id` est vide ou égal à la chaîne `"None"` → clé composite de secours :
   ```
   <chunk.file_name>|<chunk.chunk_index>|<chunk.text[:120]>
   ```
3. Pour chaque clé, seul le chunk avec le meilleur score est conservé
4. Résultat : liste triée par score décroissant, tronquée à `top_k`

**Point à noter** : la clé composite de secours mélange métadonnées (`file_name`, `chunk_index`) et contenu textuel. Elle est donc dépendante du contrat de métadonnées.

#### 2b. `build_doc_key()` — calcul de la clé documentaire

Décrire le mécanisme exact, en distinguant deux types de champs :

**Champs tentés uniquement via le dict brut (`meta.get(field)`)** :
- `document_id` (priorité 1)
- `source_id` (priorité 2)
- `gmail_message_id` (priorité 3)
- `attachment_sha256` (priorité 4)

**Champs tentés via double mécanisme (`meta.get(field)` puis `getattr(chunk, field, None)`)** :
- `file_path` (priorité 5)
- `file_name` (priorité 6)
- `subject` (priorité 7)

**Comportement du double mécanisme** : pour les priorités 5 à 7, si le dict `chunk.metadata` ne contient pas le champ (ou contient une valeur falsy), `build_doc_key()` tente de lire l'attribut correspondant du dataclass `RetrievedChunk`. Cela signifie que si `semantic_search()` a correctement hydraté le chunk, la valeur peut être disponible même si la metadata brute Chroma est absente ou incomplète.

**Attention** : l'opérateur `or` est utilisé — `meta.get(field) or getattr(chunk, field, None)`. Une valeur falsy dans le dict (chaîne vide `""`, `0`, `False`) est traitée comme une absence et déclenche la tentative suivante.

**Fallback textuel final** (priorité 8) si aucun des 7 champs ne donne de valeur :
```
fallback::<chunk.file_name ou ''>>::<chunk.subject ou ''>>::<chunk.text[:80]>
```

#### 2c. `aggregate_by_document()` — regroupement et propagation

Décrire les trois opérations distinctes réalisées :

1. **Création du groupe** : à la première rencontre d'une clé, créer un `AggregatedDocument` initialisé avec les attributs du premier chunk
2. **Accumulation** : pour chaque chunk suivant de la même clé :
   - Mettre à jour `best_score` (maximum)
   - Incrémenter `chunk_count`
   - Ajouter le chunk à `raw_chunks`
   - Ajouter un snippet tronqué à 260 chars si non dupliqué
3. **Propagation des métadonnées manquantes** : si un champ du document agrégé est `None`, le remplacer avec la valeur du chunk courant s'il est non-nul. Champs concernés : `file_name`, `file_path`, `subject`, `sender`, `date`

**Point important** : l'ordre de traitement des chunks détermine quels attributs sont propagés. Le premier chunk rencontré initialise le document. Les attributs manquants peuvent venir de n'importe quel chunk du groupe. L'ordre n'est pas garanti après la déduplication de la passe 1.

---

### 3. Chemin de résolution d'un document

Décrire les 4 cas nominaux à traiter comme des scénarios illustrés :

#### Cas A — Chunk avec `document_id` (cas nominal life-rag)

```
meta = {"document_id": "abc123", "source_type": "pdf", "file_name": "facture.pdf", ...}
→ build_doc_key() lit meta.get("document_id") = "abc123"
→ clé = "abc123"
→ tous les chunks du même document partagent exactement cette clé
→ regroupement stable et prévisible
```

#### Cas B — Chunk avec `file_name` mais sans `document_id` (chunks partiels)

```
meta = {"file_name": "facture.pdf", "chunk_index": 0}
→ document_id, source_id, gmail_message_id, attachment_sha256 : tous None
→ file_path : None dans meta, None dans chunk → sauté
→ file_name : None dans meta, mais "facture.pdf" dans chunk.file_name via getattr
→ clé = "facture.pdf"
```

**Risque** : deux fichiers différents avec le même nom (`facture.pdf`) dans des répertoires distincts obtiendraient la même clé → fusion de documents non liés.

#### Cas C — Chunk produit par `index_docs.py` (cas dégradé actuel)

```
meta = {"source": "/Users/.../data/facture.pdf", "chunk_index": 0}
→ document_id : None
→ source_id, gmail_message_id, attachment_sha256 : None
→ file_path : None dans meta, None dans chunk → sauté
→ file_name : None dans meta, None dans chunk (source ≠ file_name) → sauté
→ subject : None
→ fallback textuel : "fallback:::::<80 premiers chars du texte>"
```

**Conséquence** : chaque chunk obtient une clé différente si son texte diffère. Aucun regroupement documentaire ne se produit pour ces chunks.

#### Cas D — Chunk email avec `subject` mais sans `document_id` ni `file_name`

```
meta = {"subject": "Facture Bouygues", "from": "bouygues@mail.fr", ...}
→ document_id à attachment_sha256 : None
→ file_path, file_name : None
→ subject : None dans meta, mais "Facture Bouygues" dans chunk.subject via getattr
→ clé = "Facture Bouygues"
```

**Risque** : deux emails avec le même objet sont fusionnés dans le même document agrégé.

---

### 4. Cas dégradés

Documenter les 6 cas de dégradation identifiés dans le code et les données existantes :

| Cas | Déclencheur | Comportement | Impact |
|---|---|---|---|
| D1 | `chunk.id` vide ou `"None"` | `dedupe_chunks()` utilise une clé composite texte+métadonnées | Déduplication approximative si `file_name` et `chunk_index` sont aussi absents |
| D2 | Tous les 7 champs absents ou falsy | Clé textuelle `fallback::...` basée sur les 80 premiers chars | Clé instable si le texte change ; aucun regroupement entre chunks du même document |
| D3 | `document_id` vide `""` | Traité comme absent (opérateur `or`) — descend sur `source_id` | Comportement non intuitif : `""` ≠ `None` mais traité identiquement |
| D4 | Deux documents distincts avec le même `file_name` | Même clé → fusion dans le même `AggregatedDocument` | Documents non liés mélangés — résultats incorrects en mode listing |
| D5 | Deux emails avec le même `subject` | Même clé (`subject`) → fusion | Même problème que D4 pour les emails |
| D6 | Chunks produits par `index_docs.py` | `source` ignoré, `file_name` absent → fallback textuel systématique | Aucun chunk local n'est jamais correctement regroupé |

---

### 5. Propriétés attendues

Définir les trois propriétés que `build_doc_key()` devrait satisfaire, et évaluer si elles sont satisfaites dans l'état actuel :

#### Stabilité

**Définition** : pour un même chunk avec les mêmes métadonnées, la clé produite est toujours identique.

**État actuel** :
- Satisfait pour les niveaux 1 à 7 (champs déterministes)
- **Non satisfait** pour le fallback textuel (niveau 8) si le texte du chunk est tronqué différemment selon le contexte d'extraction

#### Unicité

**Définition** : deux chunks appartenant à des documents distincts produisent des clés distinctes.

**État actuel** :
- Satisfait si `document_id` est présent (niveau 1) — à condition que life-rag garantisse son unicité
- **Partiellement satisfait** aux niveaux 6 et 7 : `file_name` et `subject` ne sont pas uniques globalement
- **Non satisfait** au niveau 8 : deux documents courts avec un texte similaire peuvent obtenir la même clé

#### Reproductibilité

**Définition** : une clé calculée lors d'une exécution est identique lors d'une exécution ultérieure pour le même chunk.

**État actuel** :
- Satisfait pour les niveaux 1 à 7 (les métadonnées Chroma sont persistantes)
- **Conditionnel** pour le niveau 8 : dépend de la stabilité du texte stocké dans Chroma

---

### 6. Risques actuels

Documenter les risques sans proposer de correction :

| Risque | Niveau | Description |
|---|---|---|
| **R1 — Collision sur `file_name`** | Moyen | Deux fichiers distincts avec le même nom (`rapport.pdf`) partagent la même clé → fusion incorrecte en listing |
| **R2 — Collision sur `subject`** | Moyen | Deux emails avec le même objet partagent la même clé → fusion incorrecte |
| **R3 — Clé textuelle instable** | Élevé | Le fallback niveau 8 dépend des 80 premiers caractères du texte. Si le texte est reformaté ou retronqué, la clé change → le même document produit des entrées différentes |
| **R4 — Valeur falsy traitée comme absence** | Faible | `document_id = ""` ou `document_id = 0` est traité comme absent via l'opérateur `or`. Comportement non documenté, potentiellement surprenant |
| **R5 — Propagation dépendante de l'ordre** | Faible | Les métadonnées propagées dans `aggregate_by_document()` dépendent de l'ordre d'arrivée des chunks, non garanti après déduplication |
| **R6 — Chunks locaux non regroupés** | Élevé | 100% des chunks produits par `index_docs.py` tombent en fallback textuel — aucun regroupement documentaire possible |

---

### 7. Interaction avec les tests unitaires existants

Le fichier `tests/test_build_doc_key.py` contient 8 tests couvrant `build_doc_key()`. Le Coder doit les référencer dans le document final pour indiquer quels cas sont déjà couverts par les tests et lesquels ne le sont pas.

Cas couverts par les tests :
- `document_id` présent → utilisé en priorité
- `document_id` présent mais vide → fallback sur `file_name`
- `document_id` absent → fallback sur `file_name`
- Pas de metadata → résolution via attributs du chunk
- `subject` utilisé si pas de `file_name`
- Fallback textuel si aucun identifiant

Cas non couverts par les tests actuels (à signaler dans le document, sans les créer) :
- Collision `file_name` entre deux documents distincts
- Valeur `0` ou `False` comme `document_id` (falsy non-nul)
- Comportement avec `source_id`, `gmail_message_id`, `attachment_sha256`

---

## Structure cible de `docs/document-aggregation-strategy.md`

```
# Stratégie d'agrégation documentaire — rag-admin

## Vue d'ensemble du pipeline d'agrégation
## Passe 1 : déduplication des chunks (dedupe_chunks)
## Passe 2 : agrégation par document (build_doc_key + aggregate_by_document)
  ### Logique de build_doc_key()
  ### Double mécanisme de lecture
  ### Fallback textuel
  ### Propagation des métadonnées dans aggregate_by_document()
## Chemin de résolution d'un document
  ### Cas A — avec document_id
  ### Cas B — avec file_name, sans document_id
  ### Cas C — chunks index_docs.py (cas dégradé actuel)
  ### Cas D — email avec subject
## Cas dégradés
## Propriétés attendues : stabilité, unicité, reproductibilité
## Risques actuels
## Couverture des tests existants
```

---

## Contraintes

- Ne pas modifier `rag_api.py`, `tests/test_build_doc_key.py` ni aucun autre fichier de code
- Ne pas créer d'autres fichiers que `docs/document-aggregation-strategy.md`
- Ticket d'analyse uniquement — aucune recommandation de correction
- Citer le code source exact quand c'est nécessaire pour lever une ambiguïté

---

## Risques

- Le double mécanisme `meta.get(field) or getattr(chunk, field, None)` est subtil : il faut le décrire précisément pour éviter les malentendus sur quand les attributs du chunk sont utilisés vs les métadonnées brutes
- La distinction entre les deux passes d'agrégation (dedupe_chunks vs aggregate_by_document) doit être maintenue clairement — confondre les deux levels fausserait l'analyse

---

## Hors scope

- Proposer un nouveau schéma de `build_doc_key()`
- Ajouter des tests
- Corriger les cas dégradés
- Analyser les performances de l'agrégation
- Tickets T006 et suivants

---

## Critères d'acceptation

- `docs/document-aggregation-strategy.md` existe
- Les deux passes d'agrégation (dedupe_chunks / aggregate_by_document) sont distinguées
- La logique exacte de `build_doc_key()` est décrite avec les 8 niveaux de priorité
- Le double mécanisme `meta.get` + `getattr` est explicité pour les niveaux 5–7
- Les 4 cas de résolution (A, B, C, D) sont illustrés
- Les 6 cas dégradés sont documentés
- Les 3 propriétés (stabilité, unicité, reproductibilité) sont évaluées
- Les 6 risques sont listés
- La couverture des tests existants est référencée
- Aucun fichier de code n'a été modifié
