# T018 — Lecture SQLite dans rag-admin pour enrichir les résultats RAG

## Contexte

Le système documentaire a évolué comme suit :

- T014 a défini le modèle de données documentaire cible  
- T015 a implémenté la base SQLite dans `doc-platform`  
- T016 a raccordé `life-rag` au monorepo `doc-platform`  
- T017 a branché l’écriture des données d’ingestion dans SQLite  

À ce stade, SQLite contient les entités :

- Document
- Source
- Chunk
- Ingestion

Cependant, `rag-admin` continue de s’appuyer principalement sur Chroma et sur les métadonnées présentes dans les chunks.

Les métadonnées présentes dans Chroma ne sont pas toujours fiables ni complètes.

Il est maintenant nécessaire de permettre à `rag-admin` de lire SQLite afin d’enrichir les réponses RAG avec des métadonnées structurées et fiables, sans casser le fonctionnement actuel.

---

## Objectif

Permettre à `rag-admin` de lire les données documentaires depuis SQLite afin d’enrichir les résultats issus de Chroma avec les informations Document et Source, tout en conservant le pipeline RAG actuel.

---

## Périmètre

### Inclus

- lecture seule SQLite dans `rag-admin`
- accès aux entités Document et Source
- récupération d’un Document via `document_id`
- récupération des Source associées à un document
- enrichissement des résultats RAG avec les métadonnées SQLite
- fallback explicite si SQLite indisponible

### Exclus

- écriture dans SQLite  
- modification du pipeline d’ingestion  
- modification du schéma SQLite  
- suppression des métadonnées présentes dans Chroma  
- refonte du pipeline RAG  
- webapp  
- API documentaire dédiée  
- optimisation avancée  

---

## Travail attendu

- ajouter un accès lecture SQLite simple dans `rag-admin`
- implémenter une récupération des Document par `document_id`
- implémenter une récupération des Source associées
- intégrer cet enrichissement dans le flux de résultats RAG
- prévoir un fallback clair si SQLite est indisponible
- maintenir un code simple, lisible et cohérent avec l’existant

---

## Contraintes

- ne pas casser le pipeline Chroma existant  
- ne pas écrire dans SQLite  
- utiliser uniquement `sqlite3`  
- respecter le modèle défini en T014  
- ne pas introduire de dépendances externes  
- limiter le diff au strict nécessaire  
- ne pas faire de refactor opportuniste  
- privilégier un enrichissement minimal utile  

---

## Critères de validation

- `rag-admin` peut lire un Document via `document_id`
- `rag-admin` peut lire les Source liées à un document
- les résultats RAG sont enrichis avec les métadonnées SQLite
- en cas d’indisponibilité de SQLite, le pipeline RAG continue de fonctionner
- aucune régression majeure n’est introduite
- le code reste lisible, testable et maintenable