# Architecture cible — `doc-platform`

## Vue cible

Plateforme documentaire modulaire organisée en monorepo. Les services backend encapsulent la logique métier et exposent des API claires. Les apps consomment ces services. Les packages mutualisent les éléments partagés.

Pour la structure détaillée des zones, voir [docs/monorepo-structure.md](monorepo-structure.md).

## Composants

- `services/rag-admin`
  - rôle : backend RAG — indexation des documents, administration, exposition d'une API
  - dépendances : `packages/db` (futur), base vectorielle (Chroma)
  - statut : existant dans ai-dev-team, migration différée

- `services/life-rag`
  - rôle : moteur RAG — recherche sémantique, génération de réponses augmentées
  - dépendances : `packages/db` (futur), modèle de langage
  - statut : existant dans ai-dev-team, migration différée

- `services/ingestion`
  - rôle : ingestion multi-sources — PDF, web, NAS, images
  - dépendances : `services/rag-admin` (indexation), `packages/core`
  - statut : futur

- `services/classifier`
  - rôle : classement automatique de documents sur NAS
  - dépendances : `services/ingestion`, `packages/core`
  - statut : futur

- `apps/admin-assistant`
  - rôle : interface IA orientée admin — interaction en langage naturel avec la plateforme
  - dépendances : `services/rag-admin`, `services/life-rag`
  - statut : existant dans ai-dev-team, migration différée

- `apps/webapp`
  - rôle : webapp documentaire grand public — consultation, recherche
  - dépendances : `services/life-rag`
  - statut : futur

- `packages/core`
  - rôle : types partagés, contrats d'interface, utilitaires communs
  - dépendances : aucune
  - statut : futur

- `packages/db`
  - rôle : couche d'accès unifiée à SQLite et Chroma
  - dépendances : `packages/core`
  - statut : futur

## Flux principaux

- **Ingestion** : source externe → `services/ingestion` → `services/rag-admin` (indexation) → base vectorielle
- **Interrogation** : requête utilisateur → `apps/webapp` ou `apps/admin-assistant` → `services/life-rag` → réponse augmentée
- **Administration** : opérateur → `apps/admin-assistant` → `services/rag-admin` → gestion des documents

## Zones sensibles

- `services/rag-admin` et `services/life-rag` : composants existants — ne pas casser leurs interfaces actuelles lors de la migration
- La base vectorielle (Chroma) est un point de couplage fort entre `rag-admin` et `life-rag` — à découpler via `packages/db` lors de la migration
- Aucune dépendance circulaire entre services n'est autorisée
