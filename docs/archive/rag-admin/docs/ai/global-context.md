# Global Context - rag-admin

## Objectif

rag-admin est le composant de consultation du système RAG personnel.

Son rôle est de :
- lire les données indexées dans Chroma
- regrouper les chunks en documents exploitables
- exposer une API de recherche et de question-réponse
- appeler le LLM pour formuler les réponses
- rester consommateur uniquement

## Responsabilités

- lecture Chroma
- retrieval sémantique et fallback lexical
- agrégation par document
- construction du contexte envoyé au LLM
- exposition API (`/v1/chat/completions`, endpoints debug, health)

## Hors responsabilité

- ne pas indexer les documents du pipeline principal
- ne pas produire la vérité documentaire
- ne pas gérer l’ingestion Gmail
- ne pas gérer le scan antivirus
- ne pas être la source de vérité des métadonnées documentaires

## Règle d’architecture

- life-rag = producteur / indexeur
- rag-admin = lecteur / API / orchestration de réponse
- rag-admin ne doit pas dépendre des détails internes du pipeline d’indexation
- rag-admin doit consommer un contrat documentaire stable

## Contrat attendu depuis life-rag

Les nouveaux chunks produits par life-rag doivent fournir au minimum :
- `document_id`
- `source_type`
- `file_name`
- `chunk_index`

Les anciens chunks sans `document_id` doivent encore être tolérés via fallback.

## Stack

- Python
- FastAPI
- ChromaDB
- Ollama
- Qwen
- logique de routing RAG / listing / LLM

## Situation actuelle

Le projet existe déjà et doit d’abord être cartographié avant toute refonte importante.

Il faut documenter :
- les endpoints existants
- les fonctions de retrieval
- les dépendances à Chroma
- les hypothèses sur les métadonnées
- les comportements de fallback

## Principes

- documenter avant de refactorer
- petits tickets
- compatibilité avec les anciens chunks
- pas de refactor massif sans ticket dédié
- le LLM sert à formuler, pas à décider de la vérité
- la logique métier de retrieval doit être testable sans dépendre du LLM

## Règles importantes

- ne pas casser les endpoints existants sans justification
- ne pas supprimer les fallbacks sans analyse
- expliciter les hypothèses
- préserver la compatibilité avec les anciens documents sans `document_id`
- ne pas modifier life-rag depuis rag-admin

## Workflow IA

- Ticket Writer : transforme un besoin en ticket
- Planner : écrit un plan dans plans/
- Coder : implémente strictement le ticket
- Reviewer : vérifie le respect du ticket, du plan et des règles