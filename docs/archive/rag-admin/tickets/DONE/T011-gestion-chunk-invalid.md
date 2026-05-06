# T011 — Gestion explicite des chunks invalides sans `document_id`

## Contexte

Suite aux tickets précédents :

- T008 a mis les métadonnées en conformité avec le contrat T006
- T009 a supprimé l’indexation locale legacy dans rag-admin
- T010 a simplifié le regroupement documentaire autour de `document_id`

Dans l’architecture cible, `document_id` est désormais la clé de regroupement documentaire de référence.

Cependant, même si ce champ est maintenant attendu sur tous les chunks du pipeline officiel, il reste utile de définir explicitement le comportement du système si un chunk invalide ou non conforme apparaît malgré tout dans Chroma.

Sans règle claire, ce cas peut produire :
- une erreur peu lisible
- un comportement implicite
- une régression silencieuse dans le regroupement ou les citations

---

## Objectif

Définir et implémenter un comportement explicite, lisible et sûr pour les chunks dépourvus de `document_id`, afin de :

- éviter les comportements silencieux ou ambigus
- rendre les erreurs plus faciles à diagnostiquer
- protéger rag-admin contre des données non conformes
- conserver une architecture déterministe

---

## Périmètre

Inclus :

- comportement de `build_doc_key()` en cas de chunk invalide
- impact sur l’agrégation documentaire
- impact éventuel sur le listing et les citations
- gestion explicite des cas non conformes

Exclus :

- pipeline life-rag
- réindexation Chroma
- ajout de nouvelles sources documentaires
- refonte générale de la gestion d’erreurs

---

## Travail attendu

- définir le comportement attendu lorsqu’un chunk ne contient pas de `document_id`
- rendre ce comportement explicite dans le code
- s’assurer que ce cas est traité de manière lisible et traçable
- vérifier que les sorties fonctionnelles restent cohérentes
- éviter toute réintroduction de fallback legacy implicite

---

## Contraintes

- ne pas réintroduire les anciens fallback de regroupement
- ne pas modifier le pipeline life-rag
- ne pas élargir le scope à une refonte générale
- privilégier un comportement simple, explicite et maintenable
- éviter les erreurs silencieuses

---

## Critères de validation

- le comportement en absence de `document_id` est explicite
- aucun fallback legacy implicite n’est réintroduit
- l’agrégation reste cohérente pour les données conformes
- les cas invalides sont lisibles et traçables
- la logique reste simple et maintenable