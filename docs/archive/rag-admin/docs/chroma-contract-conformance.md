# Conformité Chroma au contrat documentaire

> **Mise à jour T009 — 17 avril 2026**
> Les 4 chunks `local_file` produits par `index_docs.py` ont été supprimés de la collection.
> `index_docs.py` et `data/` ont été supprimés du dépôt.
> La collection contient désormais **46 776 chunks** issus exclusivement du pipeline life-rag (`source_type: gmail_attachment`).
>
> Ce document décrit l'état de la collection au moment de l'analyse T007 (23 290 chunks, pre-T008).
> Les sections 1 et 6 ont été partiellement mises à jour pour refléter les suppressions T009.
> Une mise à jour complète de ce document est à prévoir dans un ticket dédié.

## Date d'analyse

17 avril 2026 (T007) — lecture seule, Chroma non modifié.

## Périmètre

| Paramètre | Valeur |
|---|---|
| Chemin Chroma | `~/rag-admin/chroma_db` |
| Collection | `documents` |
| Total chunks analysés (T007) | **23 290** |
| Total chunks post-T009 | **46 776** (`gmail_attachment` uniquement) |
| Méthode | `collection.get(include=["metadatas"])` — intégralité de la collection |

---

## 1. Populations identifiées

Chaque chunk est classé selon le premier niveau de `build_doc_key()` qu'il atteint.
Les niveaux 1–5 permettent un regroupement fiable ; les niveaux 6–7 un regroupement fragile ; le niveau 8 aucun regroupement.

| Population | Niveau `build_doc_key` | Champ clé | Chunks | % |
|---|---|---|---|---|
| **Conforme** | 1 — `document_id` | `document_id` | **0** | **0,0 %** |
| Niveau 2 | `source_id` | `source_id` | 0 | 0,0 % |
| Niveau 3 | `gmail_message_id` | `gmail_message_id` | 0 | 0,0 % |
| Niveau 4 | `attachment_sha256` | `attachment_sha256` | 0 | 0,0 % |
| Niveau 5 | `file_path` | `file_path` | 0 | 0,0 % |
| **Legacy niveau 6** | `file_name` | `file_name` | **23 281** | **99,96 %** |
| Legacy niveau 7 | `subject` | `subject` | 0 | 0,0 % |
| **Fallback textuel niveau 8** | aucun champ valide | préfixe texte | **9** | **0,04 %** |

**Conclusion (T007) : 100 % des chunks sont en mode legacy. Aucun chunk ne satisfait le contrat minimal T006.**

> **T009** : les 9 chunks de niveau 8 (produits par `index_docs.py`) ont été supprimés. Les 4 chunks `local_file` du niveau 8 introduits par T008 ont aussi été purgés. Le niveau 8 est désormais à **0 chunk** dans la collection active.

---

## 2. Conformité au contrat minimal

Les quatre champs obligatoires selon T006 §2.

| Champ | Présent non vide | Présent vide | Absent | % couverture | Statut |
|---|---|---|---|---|---|
| `document_id` | 0 | 0 | 23 290 | **0,0 %** | ❌ Non conforme |
| `source_type` | 0 | 0 | 23 290 | **0,0 %** | ❌ Non conforme |
| `file_name` | 23 281 | 0 | 9 | **99,96 %*** | ⚠️ Présent mais format non standard |
| `chunk_index` | 23 290 | 0 | 0 | **100,0 %** | ✅ Conforme — type `int` vérifié |

*\* Les 9 chunks sans `file_name` proviennent de `index_docs.py` (chemin fichier local).*

### Détail `file_name`

Le champ `file_name` est présent mais au format **`{gmail_message_id}__{original_filename}`**, non le nom de fichier seul.
Ce format confère une unicité de facto par document gmail, mais il n'est pas prévu par le contrat T006.

Exemples de valeurs observées :

```
145fafcd6c1b88a8__CONVENTION_COLLECTIVE_METALLURG.PDF   (3 479 chunks)
16858851b59c0a8c__001-DG AUTO.pdf                       (429 chunks)
1730e7f0fe401e5f__CONTRAT_assurance_RP.pdf              (396 chunks)
```

### Absence de `document_id`

Champ complètement absent de la collection. Le contrat T006 §2 l'exige non vide et stable.
La clé de regroupement repose entièrement sur `file_name` (niveau 6).

### Absence de `source_type`

Champ complètement absent. Dans `rag_api.py` ligne 424, la valeur par défaut appliquée à la construction du `RetrievedChunk` est `"unknown"`.
Tout chunk retourné par rag-admin aura donc `source_type = "unknown"`.

---

## 3. Conformité au contrat étendu

Les champs recommandés selon T006 §4.

| Champ | Présent non vide | Présent vide | Absent | % couverture | Remarque |
|---|---|---|---|---|---|
| `subject` | 23 070 | 211 | 9 | **99,1 %** | ✅ Très bonne couverture |
| `from` | 23 271 | 0 | 19 | **99,9 %** | ✅ Très bonne couverture |
| `sender` | 0 | 0 | 23 290 | **0,0 %** | ℹ️ Absent — mais `from` est mappé vers `sender` dans rag-admin |
| `date` | 23 271 | 0 | 19 | **99,9 %** | ✅ Très bonne couverture |
| `file_path` | 0 | 0 | 23 290 | **0,0 %** | ❌ Absent — contrat étendu non satisfait |

**Note sur `sender` :** `rag_api.py` ligne 428 mappe `sender = meta.get("from") or meta.get("sender")`.
La couverture réelle de l'expéditeur est donc **99,9 %** même si le champ `sender` est inexistant.

**Note sur `subject` vide :** 211 chunks ont `subject = ""`. Pour ces chunks, `build_doc_key()` traite la valeur comme absente (opérateur `or`). Ils seraient en fallback textuel si `file_name` était aussi absent — ce qui n'est pas le cas ici.

---

## 4. Champs hors contrat observés

Champs présents dans Chroma mais non définis dans T006.

| Champ | Présent non vide | % | Valeurs distinctes observées |
|---|---|---|---|
| `source` | 23 290 | **100,0 %** | `"gmail_attachment"` (23 281), chemins locaux (`data/*.pdf`, `data/*.txt`) (9) |
| `message_id` | 23 281 | **100,0 %** | Identifiant Gmail hexadécimal (ex. `"145fafcd6c1b88a8"`) |
| `sha256` | 23 281 | **100,0 %** | Hash SHA-256 du fichier d'origine |
| `original_filename` | 23 281 | **100,0 %** | Nom de fichier sans préfixe (ex. `"CONVENTION_COLLECTIVE_METALLURG.PDF"`) |
| `thread_id` | 23 281 | **100,0 %** | Identifiant de thread Gmail |
| `mime_type` | 23 281 | **100,0 %** | `"application/pdf"` (86,6 %), `"application/octet-stream"` (12,4 %), autres |
| `to` | présent dans les échantillons | — | Destinataires Gmail |
| `gmail_message_id` | 0 | **0,0 %** | Champ attendu au niveau 3 de `build_doc_key()` — **jamais produit** |
| `attachment_sha256` | 0 | **0,0 %** | Champ attendu au niveau 4 de `build_doc_key()` — **jamais produit** |

### Incohérence critique : `message_id` vs `gmail_message_id`

`build_doc_key()` (niveau 3) cherche `meta.get("gmail_message_id")`.
La collection contient `message_id` (valeur identique sémantiquement), mais sous un nom différent.
Résultat : le niveau 3 de `build_doc_key()` **n'est jamais atteint**, alors que la donnée est disponible.

### Incohérence critique : `sha256` vs `attachment_sha256`

`build_doc_key()` (niveau 4) cherche `meta.get("attachment_sha256")`.
La collection contient `sha256` (hash du fichier d'origine), mais sous un nom différent.
Résultat : le niveau 4 de `build_doc_key()` **n'est jamais atteint**, alors que la donnée est disponible.

---

## 5. Exemples concrets de métadonnées

### Chunk conforme au format life-rag (population dominante — niveau 6)

```json
{
  "id": "15ef07e6ad1b2735__Scan.pdf-0-87850991ef",
  "meta": {
    "file_name": "15ef07e6ad1b2735__Scan.pdf",
    "original_filename": "Scan.pdf",
    "subject": "ouverture compte",
    "from": "\"BARRERE Laetitia (BPOC)\" <Laetitia.BARRERE@occitane.banquepopulaire.fr>",
    "to": "Pierre Bocquet <bocquet.pierre@gmail.com>",
    "date": "Fri, 6 Oct 2017 07:02:46 +0000",
    "message_id": "15ef07e6ad1b2735",
    "thread_id": "15ef07e6ad1b2735",
    "sha256": "48dcf3db3d5c566c9319589edbb4e64a45fe8dd01edc97fd82238d3155761b86",
    "mime_type": "application/pdf",
    "source": "gmail_attachment",
    "chunk_index": 0
  }
}
```

Champs absents par rapport au contrat T006 : `document_id`, `source_type`, `file_path`.

### Chunk indexé par `index_docs.py` (fallback textuel — niveau 8)

```json
{
  "id": "INV_2026_001582.pdf-0",
  "meta": {
    "chunk_index": 0,
    "source": "data/INV_2026_001582.pdf"
  }
}
```

Seuls deux champs présents. `build_doc_key()` atteint le niveau 8 (fallback textuel).
Ce chunk produit une clé du type `fallback::::::préfixe_texte...`.

---

## 6. Cas problématiques observés

### Cas 1 — Chunks sans aucun champ de regroupement fiable ~~(9 chunks)~~ — **supprimés en T009**

> **T009** : Ces chunks ont été supprimés de la collection. `index_docs.py` et `data/` ont été retirés du dépôt. Le Cas 1 n'existe plus dans la collection active.

| Champ | Valeur (état T007) |
|---|---|
| `document_id` | absent |
| `file_name` | absent |
| `subject` | absent |
| `source` | chemin local (`data/*.pdf`, `data/*.txt`) |
| `chunk_index` | 0 |

Ces 9 chunks provenaient de `index_docs.py`, non de life-rag. Ils atteignaient le niveau 8 de `build_doc_key()`.

Fichiers concernés (T007) :
- `data/INV_2026_001582.pdf` (2 chunks)
- `data/F905NC74724.pdf` (6 chunks)
- `data/test.txt` (1 chunk)

### Cas 2 — `source_type` absent pour 100 % des chunks

Aucun chunk ne porte le champ `source_type`. Pourtant, le champ `source` est présent à 100 % :
- `"gmail_attachment"` pour 23 281 chunks
- Chemin fichier local pour 9 chunks

Le champ `source` n'est pas lu par rag-admin (`source_type` attendu). Résultat : `chunk.source_type = "unknown"` pour l'intégralité de la collection.

### Cas 3 — `subject` ambigu comme clé de regroupement

Le `subject` n'est pas utilisé ici comme clé de regroupement (niveau 6 atteint via `file_name`), mais 757 valeurs de `subject` sont partagées entre plusieurs documents différents.

Exemple : `"suite"` apparaît comme sujet pour 1 673 chunks correspondant à **plusieurs emails distincts**.
Si `file_name` devenait absent et `subject` prenait le relais (niveau 7), ces documents seraient fusionnés à tort.

| Subject partagé | Chunks concernés |
|---|---|
| `"suite"` | 1 673 |
| `"Votre proposition de contrat auto"` | 273 |
| `"Documentation GOLF"` | 236 |
| `"Suivi d'Étude Mutuelle..."` | 230 |

### Cas 4 — `subject` vide (211 chunks)

211 chunks ont `subject = ""`. `build_doc_key()` traite `""` comme une absence (opérateur `or`).
Ces chunks seraient promus au niveau 7 fallback si `file_name` était absent.

---

## 7. Impact sur `build_doc_key()`

Distribution réelle des niveaux atteints lors d'un appel à `build_doc_key()` :

| Niveau | Champ | Chunks | % | Qualité du regroupement |
|---|---|---|---|---|
| 1 | `document_id` | 0 | 0,0 % | — Jamais atteint |
| 2 | `source_id` | 0 | 0,0 % | — Jamais atteint |
| 3 | `gmail_message_id` | 0 | 0,0 % | — Jamais atteint (donnée disponible sous `message_id`) |
| 4 | `attachment_sha256` | 0 | 0,0 % | — Jamais atteint (donnée disponible sous `sha256`) |
| 5 | `file_path` | 0 | 0,0 % | — Jamais atteint |
| **6** | **`file_name`** | **23 281** | **99,96 %** | Regroupement fonctionnel grâce au format `{message_id}__` |
| 7 | `subject` | 0 | 0,0 % | — Non atteint |
| **8** | **fallback textuel** | **9** | **0,04 %** | Aucun regroupement — fragmentation totale |

### Comportement effectif au niveau 6

Le format `{gmail_message_id}__{original_filename}` rend `file_name` **quasi-unique par document** :
même `original_filename` dans deux emails différents produira deux `file_name` différents grâce au préfixe.

Exemple de regroupement correct :
```
Clé : "1445e3ea287d03e9__billet-TFC-PSG-27-140.pdf"
→ 6 chunks regroupés en 1 document AggregatedDocument
```

Ce comportement est fonctionnel mais repose sur une convention implicite de nommage, non sur `document_id`.

### Niveaux 3 et 4 jamais exploités

`build_doc_key()` cherche `gmail_message_id` (niveau 3) et `attachment_sha256` (niveau 4).
Ces deux valeurs **existent** dans les métadonnées, mais sous les noms `message_id` et `sha256`.
Le code ne peut pas les résoudre : ils sont invisibles depuis `build_doc_key()`.

---

## 8. Impact sur le mode listing

Le mode listing agrège les chunks en `AggregatedDocument` via `aggregate_by_document()`.

### Qualité de l'agrégation

- **23 281 chunks** (niveau 6) : regroupement fonctionnel basé sur `file_name`
- **9 chunks** (niveau 8) : chaque chunk produit un document distinct → **fragmentation**

Concrètement, pour `data/F905NC74724.pdf` (6 chunks, niveau 8) :
le mode listing retourne 6 entrées distinctes au lieu de 1 document.

### Qualité des attributs affichés

Champs propagés dans `AggregatedDocument` pour les 23 281 chunks gmail :

| Attribut | Source | Couverture | Impact si absent |
|---|---|---|---|
| `file_name` | `meta["file_name"]` | 100 % | Jamais absent pour ces chunks |
| `file_path` | `meta["file_path"]` | **0 %** | Attribut toujours `None` |
| `subject` | `meta["subject"]` | 99,1 % | Absent pour 211 chunks (vide) |
| `sender` | `meta["from"]` ou `meta["sender"]` | 99,9 % | Couvert via `from` |
| `date` | `meta["date"]` | 99,9 % | Très bonne couverture |
| `source_type` | `meta.get("source_type", "unknown")` | **0 %** → `"unknown"` | Toujours `"unknown"` |

---

## 9. Impact sur les citations LLM

Les citations produites par rag-admin reflètent les métadonnées disponibles au moment de la réponse.

Deux fonctions existent dans `rag_api.py` :
- `build_chunk_citation()` (ligne 620) — produit un préfixe `[S{n}]` utilisé dans le mode RAG
- `build_doc_citation()` (ligne 635) — produit un préfixe `[D{n}]` utilisé dans le mode listing

Dans les deux cas, **les champs absents sont omis silencieusement** — ils ne sont pas remplacés par un placeholder. L'ordre des champs est fixe : `subject`, `file`, `from`, `date` (puis `chunk` pour les chunks, `chunks` pour les docs).

### Citation nominale — chunk avec toutes les métadonnées (mode RAG)

Un chunk avec `file_name`, `subject`, `from`, `date` tous renseignés :

```
[S1] | subject=ouverture compte | file=15ef07e6ad1b2735__Scan.pdf | from="BARRERE Laetitia (BPOC)" <Laetitia.BARRERE@occitane.banquepopulaire.fr> | date=Fri, 6 Oct 2017 07:02:46 +0000 | chunk=0
```

### Citation dégradée — chunk de `index_docs.py` (niveau 8, mode RAG)

Un chunk sans `file_name`, `subject`, `from`, `date` (seul `chunk_index` est présent) :

```
[S1] | chunk=0
```

Les champs absents sont omis — aucun identifiant lisible. L'utilisateur ne peut pas identifier la source de l'information.

### Citation dégradée — mode listing (document `index_docs.py`)

```
[D1] | chunks=1
```

### Citation avec `source_type = "unknown"`

L'ensemble de la collection retourne `source_type = "unknown"` pour tout chunk. `source_type` n'est pas inclus dans les fonctions de citation (`build_chunk_citation` / `build_doc_citation`), mais il est exposé dans les réponses JSON des endpoints `/v1/chat/completions` et de debug. Si rag-admin l'utilise pour du filtrage ou de la catégorisation, la valeur `"unknown"` n'est pas exploitable.

---

## 10. Synthèse des écarts au contrat T006

| Écart | Chunks concernés | Gravité | Type |
|---|---|---|---|
| `document_id` absent | 23 290 (100 %) | **Critique** | Champ obligatoire T006 §2 |
| `source_type` absent | 23 290 (100 %) | **Critique** | Champ obligatoire T006 §2 |
| `file_path` absent | 23 290 (100 %) | Modéré | Champ recommandé T006 §4 |
| `gmail_message_id` non produit | 23 290 (100 %) | Modéré | Niveau 3 de `build_doc_key()` inaccessible |
| `attachment_sha256` non produit | 23 290 (100 %) | Modéré | Niveau 4 de `build_doc_key()` inaccessible |
| Chunks sans `file_name` | 9 (0,04 %) | Faible | Fragmentation totale pour `index_docs.py` |
| `subject` vide | 211 (0,9 %) | Faible | Dégradation des citations et du mode listing |

---

## 11. Prérequis avant simplification de `build_doc_key()`

Le plan T006 §7 envisage de simplifier la chaîne de fallback une fois la migration effectuée.
Voici ce qui doit être vrai dans Chroma avant tout refactor de `build_doc_key()` :

| Prérequis | État actuel | Condition |
|---|---|---|
| `document_id` présent pour 100 % des chunks | ❌ 0 % | Re-indexation complète nécessaire |
| `source_type` présent pour 100 % des chunks | ❌ 0 % | Re-indexation complète nécessaire |
| Chunks legacy `index_docs.py` migrés ou supprimés | ⚠️ 9 chunks | Optionnel si tolérance maintenue |
| Niveaux 6–8 inutilisés (vérifiable) | ❌ Niveau 6 = 99,96 % | Dépend des deux points précédents |

**Aucun prérequis n'est satisfait à ce jour.** La simplification de `build_doc_key()` n'est pas possible tant que la collection n'a pas été ré-indexée avec les nouveaux champs obligatoires.
