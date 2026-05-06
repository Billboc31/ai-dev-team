# Global Context

## Objectif du projet

Construire une plateforme documentaire modulaire permettant l'ingestion, la structuration, l'interrogation et la restitution de documents via un moteur RAG, accessible depuis une webapp et un assistant IA.

## Stack

- Langages : Python (backend, services RAG), TypeScript / JavaScript (apps web, futur)
- Frameworks : FastAPI (API services), LangChain ou équivalent (orchestration RAG)
- Base de données : SQLite (base de vérité structurée), Chroma (base vectorielle)
- Outils principaux : Chroma (recherche sémantique), modèle de langage (LLM via API)

> Note : la stack web frontend (webapp) n'est pas encore définie — à préciser lors du ticket de création de `apps/webapp`.

## Architecture

Le monorepo est organisé en quatre zones :

- `services/` : logique métier, API, moteurs (rag-admin, life-rag, ingestion, classifier)
- `apps/` : interfaces et clients IA sans logique backend propre (admin-assistant, webapp)
- `packages/` : librairies partagées (core, db)
- `infra/` : configuration et scripts de déploiement

Voir [docs/monorepo-structure.md](../monorepo-structure.md) pour l'arborescence complète et les critères de classement.  
Voir [docs/architecture-target.md](../architecture-target.md) pour les composants, flux et zones sensibles.

## Principes

- simplicité : préférer une solution lisible à une solution sophistiquée
- robustesse : gérer les erreurs explicitement, logger les étapes importantes
- lisibilité : noms explicites, fonctions courtes, pas de magie cachée
- séparation des responsabilités : logique métier dans les services, jamais dans les apps

## Règles absolues

- ne pas mettre de logique métier dans les apps ou les couches d'entrée (API)
- préserver la compatibilité des interfaces existantes de `rag-admin` et `life-rag` lors de toute migration
- tester le cœur métier sans dépendre de services externes (LLM, Chroma mockables)
- ne pas engager de migration complète sans ticket dédié validé
- documenter toute décision structurante (architecture, positionnement de composant)

## Workflow IA

- on travaille par tickets (dossier `tickets/`)
- le Planner lit le ticket et produit un plan dans `plans/`
- le Coder exécute strictement le plan
- le Reviewer vérifie conformité, qualité et critères d'acceptation
