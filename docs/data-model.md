# Modèle de données documentaire — `doc-platform`

Document de référence pour le modèle de données cible de la plateforme. Lisible sans accès au code source.

Ticket : T014 — Définition du modèle de données documentaire cible (SQLite + métadonnées)

---

## 1. Introduction

### Objectif du modèle

Le modèle de données cible vise à fournir une **base de vérité structurée** pour les documents de la plateforme. Il doit permettre de :

- représenter chaque document de manière fiable et dédupliquée
- enrichir et tracer les métadonnées de provenance
- historiser les opérations d'ingestion
- préparer la gestion multi-sources (Gmail, fichiers, NAS, images…)
- servir de fondation au moteur RAG, au tri NAS et à la webapp

### Rôle de SQLite dans la plateforme

SQLite est la **base de vérité structurée** de la plateforme. Elle stocke ce que les documents *sont* (identité, métadonnées, statut) et d'*où* ils viennent (origine, traçabilité).

Elle ne gère pas la recherche sémantique — ce rôle appartient à Chroma (base vectorielle). Les deux bases sont liées par un identifiant commun : `document_id`.

> Aujourd'hui, les données documentaires sont stockées exclusivement dans Chroma sous forme de métadonnées par chunk. SQLite vient introduire une couche structurée et pérenne au-dessus de Chroma.

---

## 2. Entités

### 2.1 `Document`

**Unité documentaire de référence.** Une ligne par document unique, dédupliqué par contenu (SHA256).

| Champ | Type | Description |
|---|---|---|
| `id` | TEXT — PK | Identifiant stable du document = `document_id` actuel = SHA256 du fichier original (ou SHA256 transmis par la source amont). Clé de liaison avec Chroma. |
| `title` | TEXT — **nullable** | Titre lisible : sujet email, nom de fichier, ou titre extrait du contenu. Peut être `null` si aucune valeur n'est dérivable à l'ingestion. |
| `file_name` | TEXT — **nullable** | Nom du fichier tel que stocké localement. `null` pour les sources sans fichier local (ex : source `web`). |
| `primary_source_type` | TEXT | Catégorie de source principale du document : `email`, `file`, `nas`, `web`, `image`. Catégories génériques pour des filtrages rapides sans JOIN — distinct de `Source.source_type` (voir section 5). |
| `status` | TEXT | État du document dans le pipeline : `pending`, `indexed`, `failed`, `quarantined`. |
| `content_hash` | TEXT | SHA256 du contenu enrichi utilisé pour l'indexation. Permet de détecter si le contenu a changé depuis la dernière ingestion. |
| `created_at` | TEXT | Horodatage d'ajout dans la base (format ISO 8601). |
| `indexed_at` | TEXT — nullable | Date de la dernière indexation dans Chroma. `null` si le document n'a jamais été indexé. |
| `extra` | TEXT — nullable | JSON blob pour les champs supplémentaires non modélisés. Absorbe l'extensibilité sans nécessiter de migration de schéma. |

**Invariant de compatibilité :** `Document.id` reprend exactement la valeur de `document_id` utilisée aujourd'hui dans les métadonnées Chroma. Aucune rupture avec l'existant.

---

### 2.2 `Source`

**Détails de l'origine d'un document.** Une ligne par (document, canal de provenance). Un document peut avoir plusieurs sources (ex : même PDF reçu par email *et* présent sur le NAS).

| Champ | Type | Description |
|---|---|---|
| `id` | TEXT — PK | UUID généré à l'ingestion. |
| `document_id` | TEXT — FK → `Document.id` | Lien vers le document dont cette entrée décrit l'origine. |
| `source_type` | TEXT | Canal d'origine spécifique : `gmail`, `filesystem`, `nas`, `web`, `image`. Décrit le canal précis de chaque source individuelle — plus granulaire que `Document.primary_source_type` (voir section 5). |
| `uri` | TEXT | Identifiant principal de provenance. Sa structure dépend de `source_type` : `message_id` pour Gmail, chemin absolu pour filesystem, URL pour web. |
| `fetched_at` | TEXT | Horodatage de récupération depuis la source (format ISO 8601). |
| `subject` | TEXT — nullable | Sujet email ou titre de provenance. Renseigné principalement pour les sources Gmail. |
| `sender` | TEXT — nullable | Expéditeur (correspond au champ `from` actuel dans les métadonnées Chroma). |
| `recipient` | TEXT — nullable | Destinataire (`to` actuel). |
| `thread_id` | TEXT — nullable | Identifiant du fil Gmail (`thread_id` actuel). |
| `mime_type` | TEXT — nullable | Type MIME de la pièce jointe (ex : `application/pdf`). |
| `raw_metadata` | TEXT — nullable | JSON blob contenant l'intégralité des métadonnées brutes transmises par la source. Préserve les informations non modélisées sans perte. |

**Note sur `uri` :** Le champ est intentionnellement générique dans ce modèle minimal. Si un `source_type` nécessite des champs structurés supplémentaires (ex : `label`, `folder`, `bucket`), un ticket ultérieur pourra introduire des colonnes dédiées ou des tables spécialisées par type de source.

---

### 2.3 `Chunk`

**Table de référence des segments textuels d'un document.** Fait le lien entre SQLite et Chroma sans stocker les vecteurs ni dupliquer le texte.

| Champ | Type | Description |
|---|---|---|
| `id` | TEXT — PK | UUID propre SQLite, indépendant de Chroma. |
| `chroma_id` | TEXT — **nullable** | Identifiant du chunk dans Chroma (format actuel : `{file_name}-{index}-{hash[:10]}`). `null` si le chunk n'est pas encore indexé dans Chroma. Clé de liaison vers la collection vectorielle. |
| `document_id` | TEXT — FK → `Document.id` | Lien vers le document parent. |
| `chunk_index` | INTEGER | Position du chunk dans le document (0-based). |
| `content_hash` | TEXT | SHA256 du texte du chunk. Permet de détecter si un chunk a changé et doit être réindexé. |
| `indexed_at` | TEXT — nullable | Date d'indexation dans Chroma. `null` si pas encore indexé. |

**Décision de ce ticket :** Le texte des chunks n'est pas stocké dans SQLite. SQLite conserve uniquement les métadonnées de référence (position, hash, lien Chroma). Le texte reste dans Chroma. Cette décision pourra être réévaluée dans un ticket ultérieur si des besoins webapp, debug ou reranking le justifient.

---

### 2.4 `Ingestion`

**Trace de chaque événement d'ingestion d'un document.** Une ligne par passage (un document peut être ingéré plusieurs fois, notamment lors de mises à jour).

| Champ | Type | Description |
|---|---|---|
| `id` | TEXT — PK | UUID généré au début du traitement. |
| `document_id` | TEXT — FK → `Document.id` | Document traité lors de cet événement. |
| `started_at` | TEXT | Horodatage de début du traitement (format ISO 8601). |
| `finished_at` | TEXT — nullable | Horodatage de fin. `null` si le traitement est encore en cours ou a échoué avant la fin. |
| `result` | TEXT | Résultat de l'ingestion : `indexed` (nouveau), `updated` (remplacé), `skipped` (contenu inchangé), `failed` (erreur). |
| `chunks_produced` | INTEGER | Nombre de chunks générés *lors de cette ingestion*. `0` pour les résultats `skipped` (contenu inchangé, aucun chunk retraité) et `failed`. Ne reflète pas le nombre de chunks existants pour le document. |
| `error_message` | TEXT — nullable | Message d'erreur si `result = failed`. `null` sinon. |

---

## 3. Relations entre entités

```
Document (1) ────────── (N) Source
    │
    ├──────────────────── (N) Chunk
    │
    └──────────────────── (N) Ingestion
```

**Règle :** Toutes les relations passent par `Document`. Il n'y a pas de lien direct entre `Source`, `Chunk` et `Ingestion`.

| Relation | Cardinalité | Description |
|---|---|---|
| `Document` → `Source` | 1 → N | Un document peut avoir plusieurs origines (email + NAS, etc.) |
| `Document` → `Chunk` | 1 → N | Un document est découpé en un ou plusieurs chunks |
| `Document` → `Ingestion` | 1 → N | Un document peut être ingéré plusieurs fois (mises à jour) |

---

## 4. SQLite vs Chroma

### Responsabilités

| Responsabilité | SQLite | Chroma |
|---|---|---|
| Base de vérité documentaire | ✅ | ❌ |
| Métadonnées structurées | ✅ | ❌ (redondantes — suppression différée) |
| Historique d'ingestion | ✅ | ❌ |
| Traçabilité de la provenance | ✅ | ❌ |
| Embeddings vectoriels | ❌ | ✅ |
| Recherche sémantique | ❌ | ✅ |
| Texte des chunks | ❌ (décision révisable) | ✅ |
| Clé de liaison document | `Document.id` | champ `document_id` dans les métadonnées du chunk |
| Clé de liaison chunk | `Chunk.chroma_id` | `id` natif du chunk dans la collection |

### Invariants

- **`document_id`** est la clé commune entre SQLite et Chroma. Toute réponse à une recherche vectorielle Chroma peut être enrichie par une requête sur `Document` via ce champ.
- **`Chunk.chroma_id`** est la clé de liaison entre une ligne SQLite et un chunk Chroma. Elle est nullable : un chunk peut exister en SQLite avant d'avoir été indexé dans Chroma.

### Transition

Pendant la période de migration, Chroma continuera à stocker des métadonnées redondantes (`subject`, `from`, `date`…) pour maintenir la compatibilité avec `rag-admin` et `life-rag`. Le retrait de ces métadonnées est différé à un ticket ultérieur, une fois SQLite opérationnel.

---

## 5. Hypothèses et décisions

### `Document.title` est nullable

Le titre est dérivé de `subject` (email) ou de `file_name` (fichier) quand c'est possible. Il reste `null` si aucune valeur exploitable n'est disponible au moment de l'ingestion. La logique de dérivation sera définie lors du ticket d'implémentation SQLite.

### `Document.primary_source_type` vs `Source.source_type`

Ces deux champs ont des rôles et des niveaux de granularité distincts :

- `Document.primary_source_type` : **catégorie générique** du type de source dominant. Valeurs : `email`, `file`, `nas`, `web`, `image`. Utile pour des filtrages rapides sans JOIN. Mis à jour lors de l'ingestion.
- `Source.source_type` : **canal spécifique** de chaque source individuelle. Valeurs : `gmail`, `filesystem`, `nas`, `web`, `image`. Plus précis — permet de distinguer Gmail d'Outlook à l'avenir, ou S3 d'un filesystem local.

Correspondances actuelles entre les deux niveaux :

| `Source.source_type` (spécifique) | `Document.primary_source_type` (générique) |
|---|---|
| `gmail` | `email` |
| `filesystem` | `file` |
| `nas` | `nas` |
| `web` | `web` |
| `image` | `image` |

Si un document a plusieurs sources de types différents, `primary_source_type` reflète la source principale (déterminée lors de l'ingestion).

### Texte des chunks non stocké dans SQLite (décision révisable)

Dans ce modèle minimal, le texte des chunks reste dans Chroma. SQLite stocke uniquement les métadonnées de référence. Cette décision est délibérément bornée à ce ticket et pourra être réévaluée si des besoins spécifiques (affichage webapp, debug de reranking, recherche full-text SQL) le justifient.

### `Chunk.id` découplé de `Chunk.chroma_id`

Le `Chunk` possède un UUID propre SQLite (`id`), indépendant de l'identifiant Chroma. L'identifiant Chroma est porté par `chroma_id`, champ séparé et nullable. Ce découplage permet :
- de créer une entrée `Chunk` en SQLite avant l'indexation Chroma
- de re-indexer dans Chroma sans modifier la clé SQLite
- de changer le format des IDs Chroma sans migration SQLite

---

## 6. Hors scope — Décisions différées

Les éléments suivants sont explicitement **hors scope de T014** et nécessitent des tickets dédiés :

| Élément différé | Raison |
|---|---|
| Implémentation SQLite (`CREATE TABLE`, migrations) | Ticket T014 est design uniquement |
| Requêtes SQL, index, contraintes | Définis lors de l'implémentation |
| Modification de `rag-admin` ou `life-rag` | Hors périmètre — compatibilité préservée |
| Migration des données existantes de Chroma vers SQLite | Ticket de migration dédié |
| Retrait des métadonnées redondantes de Chroma | Après mise en service de SQLite |
| Création de `packages/db/` | Ticket architecture packages |
| Champs `uri` spécialisés par `source_type` | Raffinement futur si besoin avéré |
| Stockage du texte des chunks dans SQLite | Réévalué selon besoins webapp / reranking |
