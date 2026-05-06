# Plan T003 - Inventorier les métadonnées lues par rag-admin

## Objectif

Produire `docs/metadata-consumption-inventory.md` : un inventaire précis et analytique de tous les champs de métadonnées lus, utilisés ou supposés par rag-admin, avec la distinction entre champs obligatoires, optionnels et de fallback, et une comparaison avec ce que les producteurs connus fournissent réellement.

---

## Fichiers à toucher

| Fichier | Action |
|---|---|
| `docs/metadata-consumption-inventory.md` | Créer (fichier inexistant) |

Aucun autre fichier ne doit être modifié.

---

## Étapes

### 1. Cartographier les points de lecture dans `rag_api.py`

Le Coder doit identifier **où** chaque champ de métadonnées est lu. Il existe 5 points de lecture distincts à documenter :

| Fonction | Nature de la lecture |
|---|---|
| `semantic_search()` | Lit les métadonnées Chroma pour hydrater `RetrievedChunk` |
| `lexical_fallback_search()` | Même lecture que `semantic_search()` pour les chunks retournés par le fallback lexical |
| `build_doc_key()` | Lit `chunk.metadata` (dict brut) ET les attributs directs du chunk pour calculer la clé documentaire |
| `aggregate_by_document()` | Propage les métadonnées manquantes entre chunks du même document |
| `format_chunk_sources_for_debug()` / `format_docs_for_debug()` | Lit les métadonnées pour les réponses des endpoints `/debug/*` |

---

### 2. Établir la table des champs lus

Pour chaque champ lu dans le code, documenter :

| Champ Chroma | Lu dans | Type d'usage | Obligatoire ? | Valeur par défaut si absent |
|---|---|---|---|---|
| `source_type` | `semantic_search`, `lexical_fallback_search` | Catégorisation du chunk | Non | `"unknown"` |
| `file_name` | `semantic_search`, `lexical_fallback_search`, `build_doc_key` | Identification document, affichage, clé de regroupement | Non (mais critique pour l'agrégation) | `None` |
| `file_path` | `semantic_search`, `lexical_fallback_search`, `build_doc_key` | Identification document, clé de regroupement | Non | `None` |
| `subject` | `semantic_search`, `lexical_fallback_search`, `build_doc_key` | Identification email, clé de regroupement | Non | `None` |
| `from` ou `sender` | `semantic_search`, `lexical_fallback_search` | Affichage expéditeur (deux noms tentés) | Non | `None` |
| `date` | `semantic_search`, `lexical_fallback_search` | Affichage date document | Non | `None` |
| `chunk_index` | `semantic_search`, `lexical_fallback_search` | Ordre du chunk dans le document | Non | `None` |
| `document_id` | `build_doc_key`, `format_*_debug` | **Clé primaire de regroupement** — priorité maximale | Non (mais attendu du contrat life-rag) | Descend sur `source_id` |
| `source_id` | `build_doc_key` | Clé secondaire de regroupement | Non | Descend sur `gmail_message_id` |
| `gmail_message_id` | `build_doc_key` | Clé de regroupement emails | Non | Descend sur `attachment_sha256` |
| `attachment_sha256` | `build_doc_key` | Clé de regroupement pièces jointes | Non | Descend sur `file_path` |

---

### 3. Distinguer les trois catégories de champs

**À documenter explicitement dans trois sections séparées :**

#### Champs structurants (déterminants pour le comportement)

Champs dont l'absence change le résultat fonctionnel — pas seulement l'affichage.

- `document_id` — absence → `build_doc_key()` descend la chaîne de fallback, risque de regroupement incorrect
- `file_name` — absence et absence de `file_path` et `subject` → `build_doc_key()` tombe sur la clé textuelle (instable)
- `source_type` — absence → valeur `"unknown"` propagée dans tous les résultats

#### Champs d'affichage (optionnels, pas d'impact sur la logique)

Champs utilisés uniquement pour les citations et le debug — leur absence n'affecte pas le retrieval ni l'agrégation.

- `subject`, `sender` / `from`, `date`, `chunk_index`, `file_path`

#### Champs de fallback dans `build_doc_key()`

Ordre de priorité documenté tel quel dans le code, sans interprétation :

1. `document_id`
2. `source_id`
3. `gmail_message_id`
4. `attachment_sha256`
5. `file_path` (via metadata puis via `getattr`)
6. `file_name` (via metadata puis via `getattr`)
7. `subject` (via metadata puis via `getattr`)
8. Fallback textuel : `fallback::<file_name>::<subject>::<80 premiers chars>`

---

### 4. Documenter le double mécanisme de lecture de `build_doc_key()`

Point technique à expliciter : `build_doc_key()` fait **deux tentatives** pour chaque champ des niveaux 5, 6 et 7 :

1. `meta.get(field)` — lit dans le dict `chunk.metadata` (venant de Chroma)
2. `getattr(chunk, field, None)` — lit l'attribut direct du dataclass `RetrievedChunk`

Ce double mécanisme signifie que si `semantic_search()` a correctement hydraté le `RetrievedChunk`, le champ est accessible même si la metadata brute est incomplète. À documenter comme comportement implicite important.

---

### 5. Établir la comparaison producteurs / consommateur

Documenter sans modifier les producteurs. Trois cas à couvrir :

#### Cas 1 : Contrat attendu depuis life-rag (source `global-context.md`)

Les nouveaux chunks produits par life-rag doivent fournir au minimum :
- `document_id`, `source_type`, `file_name`, `chunk_index`

#### Cas 2 : Contrat réellement produit par `index_docs.py` (chunks locaux)

`index_docs.py` produit uniquement : `source` (chemin fichier), `chunk_index`.

Écarts avec ce qu'attend rag-admin :
- `source` ≠ `file_name` / `file_path` (noms différents → champ ignoré par `semantic_search()`)
- `document_id` absent → `build_doc_key()` tombe immédiatement en fallback textuel
- `source_type` absent → valeur `"unknown"` dans tous les chunks locaux
- `file_name`, `file_path`, `subject`, `sender`, `date` absents → citations vides en mode RAG

#### Cas 3 : Champs supposés dans `build_doc_key()` mais jamais produits localement

- `source_id`, `gmail_message_id`, `attachment_sha256` — présents dans la logique de `build_doc_key()`, absents de tous les producteurs connus. Leur origine (life-rag pipeline complet ?) est non documentée.

#### Cas 4 : Ambiguïté `from` vs `sender`

`semantic_search()` tente les deux champs dans l'ordre : `(meta or {}).get("from") or (meta or {}).get("sender")`. Le champ effectivement produit par life-rag n'est pas connu côté rag-admin.

---

### 6. Signaler les incohérences

À consigner explicitement dans le document final :

1. **`source` vs `file_name`** : `index_docs.py` produit `source`, `rag_api.py` attend `file_name`. Ces chunks locaux n'alimentent jamais correctement les citations.
2. **`document_id` absent des chunks locaux** : tous les chunks produits par `index_docs.py` tombent en fallback textuel dans `build_doc_key()`. Regroupement documentaire non fiable pour ces chunks.
3. **`source_id`, `gmail_message_id`, `attachment_sha256`** : lus dans `build_doc_key()` mais jamais produits par aucun producteur connu dans le projet. Origine indéterminée.
4. **`from` vs `sender`** : deux noms pour le même champ expéditeur. Le producteur réel de ce champ n'est pas identifié côté rag-admin.

---

## Structure cible de `docs/metadata-consumption-inventory.md`

```
# Inventaire des métadonnées consommées par rag-admin

## Introduction
## Points de lecture dans le code
## Table des champs lus
## Champs structurants
## Champs d'affichage
## Chaîne de fallback de build_doc_key()
## Mécanisme de double lecture (metadata dict vs attributs chunk)
## Comparaison producteurs / consommateur
  ### Contrat attendu depuis life-rag
  ### Contrat produit par index_docs.py
  ### Champs supposés mais non produits localement
  ### Ambiguïté from / sender
## Incohérences identifiées
```

---

## Contraintes

- Ne pas modifier `rag_api.py`, `index_docs.py` ni aucun autre fichier de code
- Ne pas créer d'autres fichiers que `docs/metadata-consumption-inventory.md`
- Ticket purement documentaire — aucun refactor, aucune harmonisation
- Rester factuel : ne pas proposer de correction des incohérences

---

## Risques

- La chaîne de fallback de `build_doc_key()` est subtile : le double mécanisme `meta.get()` + `getattr()` doit être décrit précisément pour ne pas induire en erreur
- L'origine de `source_id`, `gmail_message_id`, `attachment_sha256` est inconnue côté rag-admin — à signaler comme hypothèse ouverte, sans inventer

---

## Hors scope

- Harmoniser le contrat de métadonnées
- Modifier `index_docs.py` pour qu'il produise `file_name`
- Analyser ou modifier life-rag
- Créer des tests de contrat
- Tickets T004 et T005

---

## Critères d'acceptation

- `docs/metadata-consumption-inventory.md` existe
- Les 5 points de lecture dans le code sont identifiés
- Les 11 champs lus sont listés avec leur usage et leur comportement si absent
- Les trois catégories (structurants / affichage / fallback) sont documentées séparément
- Le double mécanisme de lecture de `build_doc_key()` est explicité
- La comparaison producteurs / consommateur couvre les 4 cas (life-rag attendu, index_docs.py réel, champs supposés, ambiguïté from/sender)
- Les 4 incohérences sont signalées sans proposition de correction
- Aucun fichier de code n'a été modifié
