# T023 — Ajouter des filtres structurés simples dans le préfiltrage SQLite

## Contexte

Le système dispose maintenant de :

- T018 : enrichissement des résultats RAG avec SQLite
- T019 : alimentation réelle de SQLite par l’ingestion
- T020 : configuration de runs de dev rapides
- T021 : préfiltrage SQLite simple avant enrichissement RAG
- T022 : isolation dev/prod du state, Chroma et SQLite

Le préfiltrage T021 repose aujourd’hui sur une recherche `LIKE` simple sur :

- documents.title
- documents.file_name
- sources.subject
- sources.sender

C’est utile, mais encore peu structuré.

Certaines requêtes utilisateur contiennent des informations déterministes simples qui peuvent être extraites en Python avant le RAG, par exemple :

- année : `2024`
- type documentaire : `facture`, `quittance`, `relevé`, `contrat`
- émetteur probable : `bouygues`, `caisse d'épargne`, `jenji`, etc.

---

## Objectif

Ajouter une première couche de filtres structurés simples dans le préfiltrage SQLite, sans remplacer le mécanisme T021.

Le but est de mieux exploiter SQLite avant le LLM, tout en gardant un fallback complet si les filtres sont absents, trop faibles ou ne donnent aucun résultat exploitable.

---

## Périmètre

### Inclus

- extraction Python simple de filtres depuis la requête utilisateur
- détection d’année simple (`2023`, `2024`, etc.)
- détection de types documentaires simples :
  - facture
  - quittance
  - relevé
  - contrat
- détection simple d’émetteurs connus à partir de mots-clés
- application de ces filtres dans la recherche SQLite existante
- fallback vers le comportement T021 si aucun résultat utile n’est trouvé
- tests unitaires ciblés

### Exclus

- parsing NLP avancé
- LLM pour parser la requête
- filtres de dates complexes
- plages relatives du type “le mois dernier”
- scoring avancé
- FTS5
- refonte du pipeline RAG
- endpoint API dédié
- webapp

---

## Travail attendu

Ajouter dans `rag-admin` une logique simple qui transforme une requête comme :

```text
liste mes factures bouygues 2024