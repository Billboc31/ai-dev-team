# T006 — Formaliser le contrat partagé life-rag ↔ rag-admin

## Contexte

Les tickets précédents ont permis de clarifier le fonctionnement actuel du système :

- T003 : inventaire des métadonnées consommées par rag-admin
- T004 : architecture cible de rag-admin
- T005 : analyse détaillée de la stratégie d’agrégation documentaire

Ces analyses montrent que :

- rag-admin consomme un ensemble de champs implicites
- life-rag ne garantit pas encore explicitement ce contrat
- des mécanismes de fallback (file_name, subject, fallback textuel) compensent l’absence de champs critiques
- ces mécanismes entraînent des comportements dégradés (collisions, fragmentation, instabilité)

Il n’existe actuellement **aucun contrat formel partagé** entre life-rag (producteur) et rag-admin (consommateur).

---

## Objectif

Définir un **contrat documentaire explicite et stable** entre life-rag et rag-admin.

Ce contrat doit :

- formaliser les champs obligatoires et leur rôle
- expliciter les contraintes (stabilité, non-nullité, cohérence)
- documenter les champs optionnels et leur impact
- décrire la tolérance legacy actuelle
- définir les pratiques interdites à terme

Ce document servira de référence pour :
- les futurs refactors de life-rag
- les simplifications de rag-admin
- la migration progressive des données existantes

---

## Périmètre

Inclus :
- les métadonnées des chunks stockés dans Chroma
- le comportement attendu côté rag-admin

Exclus :
- API HTTP
- UI / WebUI
- logique LLM
- pipeline interne life-rag (hors production des métadonnées)

---

## Travail attendu

Créer un document : docs/shared-contract-life-rag-rag-admin.md


Le document doit contenir les sections suivantes :

---

### 1. Périmètre du contrat

- Chroma comme point d’échange unique
- définition de l’unité d’échange : chunk
- séparation claire producteur / consommateur

---

### 2. Contrat minimal (obligatoire)

Pour chaque champ :

- nom
- type attendu
- contrainte (non vide, stable, etc.)
- rôle dans rag-admin

Champs à couvrir :

- `document_id`
- `source_type`
- `file_name`
- `chunk_index`

---

### 3. Contraintes globales

Décrire les propriétés attendues :

- stabilité du `document_id`
- unicité au niveau document
- cohérence entre chunks d’un même document
- reproductibilité (même input → même résultat)

---

### 4. Contrat étendu (recommandé)

Champs :

- `subject`
- `sender` / `from`
- `date`
- `file_path`

Pour chacun :

- utilité concrète dans rag-admin
- impact si absent

---

### 5. Tolérance legacy

Décrire explicitement les mécanismes actuels :

- fallback sur `file_name`
- fallback sur `subject`
- fallback textuel

Pour chacun :

- dans quels cas il est utilisé
- pourquoi il existe
- limites et risques associés

---

### 6. Interdictions futures

Lister clairement ce qui ne doit plus exister à terme :

- chunks sans `document_id`
- utilisation de `file_name` comme clé primaire
- dépendance au fallback textuel
- champs ambigus non standardisés (`from` vs `sender`)

---

### 7. Compatibilité et migration

Décrire :

- coexistence des anciens et nouveaux chunks
- comportement actuel de rag-admin face au legacy
- nécessité (ou non) d’une réindexation future
- stratégie implicite de transition

---

## Contraintes

- Ne pas modifier le code
- Ne pas proposer de refactor détaillé
- Ne pas inventer de champs non observés
- Rester strictement cohérent avec T003, T004 et T005
- Signaler toute hypothèse explicitement

---

## Critères de validation

Le ticket est validé si :

- le contrat minimal est clair et non ambigu
- chaque champ obligatoire est justifié
- la tolérance legacy est explicitement décrite
- les interdictions futures sont cohérentes
- le document peut servir de référence pour des tickets futurs
