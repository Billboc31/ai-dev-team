# Plan T007 — Vérifier la conformité réelle des chunks Chroma au contrat partagé

## Objectif

Inspecter l'intégralité des chunks présents dans Chroma, mesurer leur conformité au contrat T006 (`docs/shared-contract-life-rag-rag-admin.md`), identifier les populations legacy et dégradées, et documenter les impacts concrets sur rag-admin dans `docs/chroma-contract-conformance.md`.

Aucun code de production n'est modifié. Chroma n'est pas modifié.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/chroma-contract-conformance.md` | Créer (fichier inexistant) |

Un script d'inspection temporaire peut être exécuté pour collecter les données — il n'est pas conservé comme code de production.

---

## Sources à consulter

| Source | Ce qu'elle apporte |
|---|---|
| `docs/shared-contract-life-rag-rag-admin.md` (T006) | Contrat de référence — champs obligatoires, recommandés, interdictions futures |
| `docs/aggregation-strategy-analysis.md` (T005) | Chaîne de fallback de `build_doc_key()` — pour interpréter les métriques |
| `docs/metadata-consumption-inventory.md` (T003) | Producteurs connus et incohérences documentées |
| `rag_api.py` lignes 547–564 | Code exact de `build_doc_key()` — référence pour classer les chunks |

---

## 1. Périmètre d'analyse

### Base Chroma

- **Chemin** : `~/rag-admin/chroma_db` (valeur par défaut — vérifier `CHROMA_PATH` si surchargé)
- **Client** : `chromadb.PersistentClient(path=CHROMA_PATH)`

### Collection analysée

- **Nom** : `documents` (valeur par défaut — vérifier `CHROMA_COLLECTION` si surcharge)
- La collection `documents` est la seule collection utilisée par rag-admin

### Type de chunks analysés

Tous les chunks présents dans la collection, sans filtrage préalable. L'analyse distinguera a posteriori les populations selon leurs métadonnées.

### Taille de l'échantillon

**Totalité des chunks**. Chroma permet de récupérer toutes les entrées avec `collection.get(include=["metadatas", "ids"])`. Pas d'échantillonnage — les populations legacy sont potentiellement minoritaires et un échantillon risquerait de les sous-représenter.

---

## 2. Stratégie d'inspection

### Méthode de lecture

Utiliser l'API Python de ChromaDB en lecture seule :

```python
import chromadb
from pathlib import Path

client = chromadb.PersistentClient(path=str(Path.home() / "rag-admin" / "chroma_db"))
collection = client.get_collection("documents")

result = collection.get(include=["metadatas", "ids"])
ids = result["ids"]
metas = result["metadatas"]

print(f"Total chunks : {len(ids)}")
```

### Champs à extraire par chunk

Pour chaque chunk, extraire les valeurs de :

```
document_id, source_type, file_name, chunk_index,
subject, from, sender, date, file_path,
source, message_id, gmail_message_id
```

Distinguer :
- **Présent et non vide** : `meta.get("champ")` retourne une valeur truthy
- **Présent mais vide** : `meta.get("champ") == ""`
- **Absent** : `"champ" not in meta`

Cette distinction est importante car `build_doc_key()` traite les valeurs vides comme des absences (opérateur `or`).

### Classification préalable des chunks

Avant de mesurer chaque champ individuellement, classer chaque chunk dans l'une de ces populations :

| Population | Critère |
|---|---|
| **Conforme** | `document_id` présent et non vide |
| **Legacy niveau 6** | Pas de `document_id`, mais `file_name` présent et non vide |
| **Legacy niveau 7** | Pas de `document_id` ni `file_name`, mais `subject` présent et non vide |
| **Legacy niveau 8** | Aucun des champs 1–7 non vide → fallback textuel |

---

## 3. Champs à analyser

Pour chacun des champs ci-dessous, mesurer et documenter :
- Nombre et pourcentage de chunks où le champ est **présent et non vide**
- Nombre et pourcentage où le champ est **présent mais vide** (`""`)
- Nombre et pourcentage où le champ est **absent**
- Valeurs distinctes observées (pour les champs catégoriels : `source_type`, `source`)

### Champs du contrat minimal (obligatoires T006 §2)

| Champ | Ce qu'on cherche |
|---|---|
| `document_id` | Taux de présence non vide — indicateur principal de conformité |
| `source_type` | Taux de présence non vide + valeurs distinctes (ex. `"gmail_attachment"`, `"unknown"`) |
| `file_name` | Taux de présence non vide |
| `chunk_index` | Taux de présence + vérifier que c'est bien un entier |

### Champs du contrat étendu (recommandés T006 §4)

| Champ | Ce qu'on cherche |
|---|---|
| `subject` | Taux de présence non vide — important pour les chunks email |
| `from` | Taux de présence non vide |
| `sender` | Taux de présence non vide — vérifier si certains chunks utilisent `sender` au lieu de `from` |
| `date` | Taux de présence non vide |
| `file_path` | Taux de présence — différencie les nouveaux chunks (post-T007 life-rag) des anciens |

### Champs hors contrat à signaler

| Champ | Ce qu'on cherche |
|---|---|
| `source` | Présence + valeurs — distinguer `"gmail_attachment"` (hardcodé life-rag) vs chemin fichier (`index_docs.py`) |
| `message_id` | Taux de présence — incohérence documentée (≠ `gmail_message_id` attendu par `build_doc_key()`) |
| `gmail_message_id` | Taux de présence — niveau 3 dans `build_doc_key()`, jamais produit localement à ce jour |

---

## 4. Mesures à produire

### Métriques globales

- Nombre total de chunks dans la collection
- Nombre de chunks par population (conforme / legacy 6 / legacy 7 / legacy 8)
- Pourcentage de chunks conformes au contrat minimal

### Métriques par champ (contrat minimal)

| Métrique | Description |
|---|---|
| `% document_id présent non vide` | Taux de conformité principale |
| `% source_type présent non vide` | Taux de conformité secondaire |
| `% source_type = "unknown"` | Proportion dégradée |
| `% file_name présent non vide` | Important pour le fallback niveau 6 |
| `% chunk_index présent` | Doit être proche de 100% |

### Métriques par champ (contrat étendu)

| Métrique | Description |
|---|---|
| `% subject présent non vide` | Pertinent pour chunks email |
| `% from OU sender présent non vide` | Couverture réelle de l'expéditeur |
| `% date présent non vide` | Qualité des citations temporelles |
| `% file_path présent` | Indicateur de migration life-rag |

### Métriques de risque (issues de T005)

| Métrique | Risque associé |
|---|---|
| `% chunks en fallback textuel (niveau 8)` | R5 — fragmentation totale |
| `% chunks avec file_name non unique` | R1 — collisions potentielles |
| `% chunks avec subject non unique` | R2 — collisions email potentielles |
| `nombre de document_id distincts` | Sanity check — doit correspondre au nombre de documents attendus |

---

## 5. Analyse des impacts

Une fois les métriques collectées, les interpréter en trois sous-sections.

### Impact sur `build_doc_key()`

Traduire les métriques en comportement concret de `build_doc_key()` :

- Combien de chunks atteignent le niveau 1 (`document_id`) → regroupement fiable
- Combien atteignent le niveau 6 (`file_name`) → regroupement probable mais exposé aux collisions R1
- Combien atteignent le niveau 7 (`subject`) → regroupement probable mais exposé aux collisions R2
- Combien atteignent le niveau 8 (fallback textuel) → aucun regroupement, 1 chunk = 1 document

Pour chaque niveau atteint hors niveau 1 : donner un exemple concret de chunk concerné si possible (nom de fichier, source_type).

### Impact sur l'agrégation documentaire

Évaluer la qualité du mode listing en fonction des populations identifiées :

- Si N% des chunks sont en fallback textuel → le mode listing retourne N% de "documents" factices (1 chunk chacun)
- Si des collisions sur `file_name` sont probables → nommer les cas à risque (ex. `facture.pdf` présent plusieurs fois avec `file_name` identique)
- Propagation des métadonnées dans `aggregate_by_document()` : si `subject`, `date`, `sender` sont souvent vides → les `AggregatedDocument` auront des attributs d'affichage incomplets

### Impact sur les citations LLM

Évaluer la qualité des citations dans les réponses :

- Si `file_name` absent → citations `[S1]` sans `file=...`
- Si `subject` absent pour les emails → citations sans `subject=...`
- Si `date` absent → citations sans `date=...`
- Si `sender`/`from` absent → citations sans `from=...`

Produire un exemple de citation nominale vs citation dégradée basé sur les données réelles observées.

---

## 6. Structure cible du livrable

### `docs/chroma-contract-conformance.md`

```
# Conformité Chroma au contrat documentaire

## Date d'analyse
## Périmètre (collection, nombre de chunks)

## 1. Populations identifiées
   Tableau : population / nombre / % / description

## 2. Conformité au contrat minimal
   Tableau par champ : présent non vide / présent vide / absent / %

## 3. Conformité au contrat étendu
   Tableau par champ recommandé

## 4. Champs hors contrat observés
   source, message_id, autres champs non standards

## 5. Impact sur build_doc_key()
   Tableau : niveau atteint / nombre de chunks / % / risque

## 6. Impact sur le mode listing
   Description + exemples de cas dégradés si observés

## 7. Impact sur les citations LLM
   Exemple de citation nominale vs dégradée

## 8. Synthèse des écarts
   Tableau : écart / nombre de chunks concernés / priorité de correction

## 9. Prérequis avant refactor rag-admin
   Ce qui doit être vrai dans Chroma avant de simplifier build_doc_key()
```

---

## Contraintes

- Ne pas modifier `rag_api.py`, `index_safe_into_existing_rag.py` ni aucun code de production
- Ne pas modifier les données dans Chroma
- Le script d'inspection est temporaire — il n'est pas commité ni maintenu
- Rester factuel : ne pas proposer de migration ou de correction dans le livrable
- Si une donnée est absente ou ambiguë, le signaler explicitement

---

## Risques

- Si la collection Chroma est volumineuse, `collection.get()` sans `limit` peut être lent ou épuiser la mémoire. Dans ce cas, paginer par lots de 1000 avec `collection.get(limit=1000, offset=N)`.
- Si le champ `chunk_index` est stocké comme string `"0"` au lieu d'entier `0`, le mesurer comme un type distinct — Chroma stocke les métadonnées en JSON, les types peuvent varier selon le producteur.

---

## Hors scope

- Migration des chunks non conformes
- Ré-indexation de documents
- Modification de `build_doc_key()` ou de tout code de production
- Choix de la stratégie de migration (Option A/B/C de T006 §7)
- Tickets T008 et suivants
