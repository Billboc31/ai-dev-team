# Analyse de la stratégie d'agrégation documentaire — rag-admin

Document factuel. Aucune modification de code n'est proposée. Toute information non vérifiable dans le code source est marquée **[hypothèse]**.

---

## Vue d'ensemble

L'agrégation des chunks en documents exploitables se déroule en **deux passes séquentielles distinctes**, chacune avec un objectif différent.

```
retrieve_chunks()
  → [Passe 1] dedupe_chunks()         : supprime les chunks dupliqués
  → [Passe 2] aggregate_by_document() : regroupe les chunks par document
              └─ build_doc_key()       : calcule la clé d'identité de chaque document
```

Ces deux passes ne sont pas interchangeables :
- La **passe 1** (chunk level) élimine les redondances issues des variantes de requête — plusieurs requêtes parallèles peuvent ramener le même chunk plusieurs fois.
- La **passe 2** (document level) regroupe des chunks *distincts* appartenant au même document source.

---

## 1. Fonction centrale : `build_doc_key()`

### Rôle

`build_doc_key()` prend un `RetrievedChunk` en entrée et retourne une chaîne de caractères unique représentant l'identité du document auquel appartient ce chunk. Tous les chunks partageant la même clé sont regroupés dans le même `AggregatedDocument`.

### Code source exact

```python
def build_doc_key(chunk: RetrievedChunk) -> str:
    meta = chunk.metadata or {}

    for field in [
        "document_id",
        "source_id",
        "gmail_message_id",
        "attachment_sha256",
        "file_path",
        "file_name",
        "subject",
    ]:
        val = meta.get(field) or getattr(chunk, field, None)
        if val:
            return str(val)

    prefix = (chunk.text or "")[:80]
    return f"fallback::{chunk.file_name or ''}::{chunk.subject or ''}::{prefix}"
```

### Ordre exact des 8 niveaux de priorité

| Priorité | Champ | Lecture depuis metadata | Lecture depuis attribut chunk | Disponible si absent |
|---|---|---|---|---|
| 1 | `document_id` | `meta.get("document_id")` | Non (pas d'attribut) | Descend sur 2 |
| 2 | `source_id` | `meta.get("source_id")` | Non | Descend sur 3 |
| 3 | `gmail_message_id` | `meta.get("gmail_message_id")` | Non | Descend sur 4 |
| 4 | `attachment_sha256` | `meta.get("attachment_sha256")` | Non | Descend sur 5 |
| 5 | `file_path` | `meta.get("file_path")` | `chunk.file_path` via `getattr` | Descend sur 6 |
| 6 | `file_name` | `meta.get("file_name")` | `chunk.file_name` via `getattr` | Descend sur 7 |
| 7 | `subject` | `meta.get("subject")` | `chunk.subject` via `getattr` | Descend sur 8 |
| 8 | Fallback textuel | — | `chunk.text[:80]` | Clé construite |

### Double mécanisme de lecture (niveaux 5–7)

Pour les priorités 5, 6 et 7, `build_doc_key()` tente **deux sources** dans l'ordre :

1. `meta.get(field)` — dict brut Chroma, tel que stocké lors de l'indexation
2. `getattr(chunk, field, None)` — attribut du dataclass `RetrievedChunk`, hydraté par `semantic_search()` ou `lexical_fallback_search()`

La valeur retournée est la première non-falsy trouvée.

**Conséquence** : si `semantic_search()` a hydraté l'attribut `chunk.file_name` depuis les métadonnées Chroma, ce champ est accessible même si `meta.get("file_name")` retourne `None` — ce qui peut arriver si la metadata brute a été modifiée entre l'hydratation et l'appel à `build_doc_key()`. En pratique, les deux sources sont cohérentes car elles viennent du même appel Chroma.

### Comportement de l'opérateur `or`

L'expression `meta.get(field) or getattr(chunk, field, None)` traite toute valeur **falsy** comme une absence. Sont donc traités comme absents :

- Chaîne vide : `""`
- Zéro : `0`
- `None`
- `False`

**Exemple concret** : un chunk avec `metadata={"document_id": ""}` déclenche le même comportement qu'un chunk sans `document_id`. Le champ est présent dans la metadata mais sa valeur vide le fait ignorer.

### Fallback textuel (niveau 8)

Si aucun des 7 champs ne produit de valeur non-falsy, la clé construite est :

```
fallback::<chunk.file_name ou ''>>::<chunk.subject ou ''>>::<chunk.text[:80]>
```

Pour un chunk sans `file_name`, sans `subject`, avec le texte `"Quittance de loyer - mois de janvier..."` :

```
fallback::::Quittance de loyer - mois de janvie
```

---

## 2. Passe 1 : `dedupe_chunks()` — déduplication au niveau chunk

### Rôle

Élimine les chunks en double apparus parce que plusieurs variantes de requête ont ramené les mêmes résultats Chroma.

### Mécanisme

```python
key = chunk.id
if not key or key == "None":
    prefix = (chunk.text or "")[:120]
    key = f"{chunk.file_name}|{chunk.chunk_index}|{prefix}"
```

- Clé nominale : `chunk.id` (identifiant Chroma, stable)
- Clé de secours si `chunk.id` est vide ou `"None"` : `<file_name>|<chunk_index>|<text[:120]>`

Pour chaque clé, seul le chunk avec le **meilleur score** est conservé. Le résultat est trié par score décroissant et tronqué à `top_k`.

**Important** : cette passe opère avant l'agrégation documentaire. Elle garantit qu'un même chunk ne contribue pas deux fois au même document agrégé.

---

## 3. Passe 2 : `aggregate_by_document()` — regroupement par document

### Mécanisme

```python
for chunk in chunks:
    key = build_doc_key(chunk)
    if key not in docs:
        docs[key] = AggregatedDocument(
            doc_key=key,
            best_score=chunk.score,
            file_name=chunk.file_name,
            ...
        )
    doc = docs[key]
    doc.best_score = max(doc.best_score, chunk.score)
    doc.chunk_count += 1
    doc.raw_chunks.append(chunk)
    snippet = normalize_text(chunk.text)[:260]
    if snippet and snippet not in doc.snippets:
        doc.snippets.append(snippet)
    if not doc.file_name and chunk.file_name:
        doc.file_name = chunk.file_name
    ...
```

### Trois opérations distinctes

**Création** : à la première rencontre d'une clé, un `AggregatedDocument` est créé et initialisé avec les attributs du **premier chunk** rencontré.

**Accumulation** : pour chaque chunk suivant portant la même clé :
- `best_score` = maximum des scores
- `chunk_count` incrémenté
- Chunk ajouté à `raw_chunks`
- Snippet (260 chars) ajouté si non dupliqué

**Propagation** : si un champ du document agrégé est `None`, il est rempli avec la valeur du chunk courant si elle est non-nulle. Champs propagés : `file_name`, `file_path`, `subject`, `sender`, `date`.

**Conséquence de la propagation** : les métadonnées d'affichage peuvent venir de n'importe quel chunk du groupe, pas nécessairement du premier. L'ordre d'arrivée des chunks après `dedupe_chunks()` n'est pas garanti et détermine quels attributs sont propagés.

**Résultat final** : liste de `AggregatedDocument` triée par `best_score` décroissant.

---

## 4. Chemin de résolution d'un document

### Cas A — Chunk avec `document_id` (cas nominal, contrat life-rag)

```
chunk.metadata = {
    "document_id": "sha256abc123",
    "source_type": "pdf",
    "file_name": "facture-2026-01.pdf",
    "chunk_index": 0
}

→ meta.get("document_id") = "sha256abc123"  ← non-falsy, retourné immédiatement
→ clé = "sha256abc123"
```

Tous les chunks du même document partagent exactement cette clé. Le regroupement est stable, unique et reproductible à condition que `document_id` soit stable dans life-rag.

---

### Cas B — Chunk avec `file_name`, sans `document_id` (contrat partiel)

```
chunk.metadata = {
    "file_name": "facture-2026-01.pdf",
    "chunk_index": 0
}
chunk.file_name = "facture-2026-01.pdf"  ← hydraté par semantic_search()

→ meta.get("document_id") = None
→ meta.get("source_id")   = None
→ meta.get("gmail_message_id") = None
→ meta.get("attachment_sha256") = None
→ meta.get("file_path") = None, getattr(chunk, "file_path") = None  → sauté
→ meta.get("file_name") = "facture-2026-01.pdf"  ← non-falsy, retourné
→ clé = "facture-2026-01.pdf"
```

Regroupement fonctionnel mais exposé à une collision si deux fichiers distincts portent le même nom (voir section 6).

---

### Cas C — Chunk produit par `index_docs.py` (cas dégradé actuel)

```
chunk.metadata = {
    "source": "/Users/pierre/rag-admin/data/facture-2026-01.pdf",
    "chunk_index": 0
}
chunk.file_name = None   ← jamais hydraté (semantic_search lit "file_name", pas "source")
chunk.file_path = None
chunk.subject   = None

→ meta.get("document_id") = None
→ meta.get("source_id")   = None
→ meta.get("gmail_message_id") = None
→ meta.get("attachment_sha256") = None
→ file_path : None dans meta, None via getattr  → sauté
→ file_name : None dans meta, None via getattr  → sauté
→ subject   : None dans meta, None via getattr  → sauté
→ prefix = chunk.text[:80] = "Quittance de loyer pour le mois de janvier 2026..."
→ clé = "fallback::::Quittance de loyer pour le mois de janvie"
```

Chaque chunk produit une clé distincte basée sur son texte. Aucun regroupement documentaire ne se produit — chaque chunk devient un document séparé.

---

### Cas D — Chunk email avec `subject`, sans `document_id` ni `file_name`

```
chunk.metadata = {
    "subject": "Facture Bouygues Telecom",
    "from": "factures@bouyguestelecom.fr",
    "date": "2026-01-15"
}
chunk.subject = "Facture Bouygues Telecom"

→ document_id à file_name : tous None
→ meta.get("subject") = "Facture Bouygues Telecom"  ← non-falsy, retourné
→ clé = "Facture Bouygues Telecom"
```

Regroupement fonctionnel pour un email, mais exposé à une collision si deux emails distincts ont le même objet (voir section 6).

---

## 5. Propriétés du système

### Stabilité

**Définition** : pour un chunk donné avec des métadonnées données, la clé produite est toujours identique.

| Niveau | Stabilité | Justification |
|---|---|---|
| 1–7 (champs metadata) | **Oui** | Les champs Chroma sont persistants — même input, même output |
| 8 (fallback textuel) | **Conditionnelle** | Dépend de `chunk.text[:80]`. Si le texte est reformaté lors d'une ré-indexation ou si le chunk change légèrement, la clé change |

---

### Unicité

**Définition** : deux chunks appartenant à des documents distincts produisent des clés distinctes.

| Niveau | Unicité | Justification |
|---|---|---|
| 1 (`document_id`) | **Oui**, si life-rag garantit l'unicité | `document_id` est supposé être un identifiant stable et unique par document |
| 2–4 (`source_id`, `gmail_message_id`, `attachment_sha256`) | **Supposée** [hypothèse] | Producteurs inconnus — unicité non vérifiable localement |
| 5 (`file_path`) | **Probable** | Le chemin absolu est généralement unique par fichier sur un système de fichiers |
| 6 (`file_name`) | **Non garantie** | Deux fichiers distincts dans des répertoires différents peuvent avoir le même nom |
| 7 (`subject`) | **Non garantie** | Deux emails différents peuvent avoir le même objet |
| 8 (fallback textuel) | **Non garantie** | Deux documents courts avec un début de texte similaire peuvent obtenir la même clé |

---

### Reproductibilité

**Définition** : une clé calculée à un instant T est identique à celle calculée à T+1 pour le même chunk.

| Niveau | Reproductibilité | Condition |
|---|---|---|
| 1–7 | **Oui** | Les métadonnées Chroma sont persistantes entre les requêtes |
| 8 | **Conditionnelle** | Si le contenu du chunk est modifié lors d'une ré-indexation, la clé change — deux versions du même document produiraient des clés différentes |

---

## 6. Risques identifiés

### R1 — Collision sur `file_name`

**Déclencheur** : deux fichiers distincts portant le même nom (`rapport.pdf`, `facture.pdf`) dans des répertoires différents, sans `document_id`.

**Conséquence** : les chunks des deux fichiers obtiennent la même clé → fusionnés dans le même `AggregatedDocument` → résultats incorrects en mode listing.

**Probabilité** : réelle dans un corpus de documents personnels (plusieurs `facture.pdf` de prestataires différents).

---

### R2 — Collision sur `subject`

**Déclencheur** : deux emails distincts avec le même objet (ex. `"Votre facture du mois"`), sans `document_id`.

**Conséquence** : idem R1 — fusion de deux emails non liés.

**Probabilité** : réelle pour les emails de facturation récurrents.

---

### R3 — Clé textuelle instable (fallback niveau 8)

**Déclencheur** : ré-indexation d'un document dont le texte extrait varie légèrement (encodage PDF différent, OCR, espaces normalisés différemment).

**Conséquence** : le même document produit deux clés différentes selon la version indexée → fragmenté en deux `AggregatedDocument` distincts dans les résultats.

**Probabilité** : faible en régime stable, mais réelle en cas de ré-indexation ou changement d'extracteur PDF.

---

### R4 — Valeur falsy traitée comme absence

**Déclencheur** : un chunk dont `document_id = ""` (chaîne vide), produit par un bug ou une migration incomplète.

**Conséquence** : la chaîne vide est falsy → `build_doc_key()` descend sur `source_id` au lieu de retourner `""` comme clé. Comportement non intuitif — difficile à diagnostiquer.

**Probabilité** : faible, mais non détectable sans inspection manuelle des métadonnées.

---

### R5 — Fragmentation d'un document multi-chunks sans identifiant stable

**Déclencheur** : un document long découpé en plusieurs chunks, sans `document_id`, avec des textes différents dans chaque chunk.

**Conséquence** : chaque chunk tombe en fallback textuel (niveau 8) avec un préfixe différent → chaque chunk devient un document séparé → le document est présenté en N entrées distinctes au lieu d'une seule.

**Probabilité** : 100% pour les chunks produits par `index_docs.py` (voir cas C section 4).

---

### R6 — Propagation dépendante de l'ordre d'arrivée

**Déclencheur** : dans `aggregate_by_document()`, les métadonnées manquantes sont propagées depuis le premier chunk qui les fournit. L'ordre des chunks après `dedupe_chunks()` n'est pas garanti (tri par score, mais ex-æquo possibles).

**Conséquence** : pour un même document, selon quels chunks remontent et dans quel ordre, le `AggregatedDocument` peut avoir des attributs d'affichage différents (`file_name`, `date`, `sender`). Comportement non déterministe en cas d'ex-æquo.

**Probabilité** : faible en pratique mais non nul.

---

## 7. Tableau de synthèse

| Type de chunk | Champs disponibles | Niveau de fallback atteint | Clé produite | Fiabilité du regroupement |
|---|---|---|---|---|
| life-rag (contrat complet) | `document_id`, `source_type`, `file_name`, `chunk_index` | 1 | `document_id` | **Élevée** — stable, unique si life-rag garantit l'unicité |
| Chunks avec `file_name` uniquement | `file_name`, `chunk_index` | 6 | `file_name` | **Moyenne** — collision possible entre fichiers homonymes |
| Emails avec `subject` | `subject`, `from`, `date` | 7 | `subject` | **Moyenne** — collision possible entre emails homonymes |
| Chunks `index_docs.py` | `source` (ignoré), `chunk_index` | 8 | `fallback:::::<text[:80]>` | **Faible** — aucun regroupement, 1 chunk = 1 document |
| Chunks sans aucun identifiant | rien | 8 | `fallback:::::<text[:80]>` | **Faible** — instable, non unique |
| Chunks avec `file_path` | `file_path`, `chunk_index` | 5 | `file_path` | **Bonne** — chemin absolu généralement unique |

---

## 8. Couverture des tests existants

`tests/test_build_doc_key.py` contient 8 tests couvrant les cas suivants de `build_doc_key()` :

| Test | Cas couvert |
|---|---|
| `test_document_id_used_first` | Niveau 1 nominal |
| `test_document_id_takes_priority_over_file_name` | Priorité 1 > 6 |
| `test_empty_document_id_falls_through_to_file_name` | Valeur vide → descente sur niveau 6 |
| `test_none_document_id_falls_through_to_file_name` | Absent → descente sur niveau 6 |
| `test_no_metadata_uses_chunk_attribute` | Résolution via `getattr` (niveau 6) |
| `test_subject_used_when_no_file_name` | Niveau 7 |
| `test_text_prefix_fallback_when_nothing_else` | Niveau 8 |
| `test_empty_metadata_dict_uses_chunk_attributes` | Dict vide → `getattr` |

**Cas non couverts par les tests actuels** (signalés sans proposition d'ajout) :

- Collision entre deux chunks distincts produisant la même clé (R1, R2)
- Valeur `0` ou `False` comme `document_id` (R4 — falsy non-null)
- Comportement avec `source_id`, `gmail_message_id`, `attachment_sha256` (niveaux 2–4)
- Chunks produits par `index_docs.py` (cas C — `source` ignoré)
- `chunk.id = "None"` dans `dedupe_chunks()` (clé composite de secours)
