# Structure du monorepo `doc-platform`

Document de référence pour l'organisation du monorepo. Lisible sans contexte externe.

---

## Arborescence cible

```
doc-platform/
├── apps/                   # Applications déployables (UI, interfaces, clients IA)
│   ├── admin-assistant/    # [futur] Assistant IA orienté admin
│   └── webapp/             # [futur] Webapp documentaire grand public
├── services/               # Services backend (logique métier, API, moteurs)
│   ├── rag-admin/          # [futur] Backend / API RAG — indexation, administration
│   ├── life-rag/           # [futur] Moteur RAG + API d'interrogation
│   ├── ingestion/          # [futur] Ingestion multi-sources (PDF, web, NAS…)
│   └── classifier/         # [futur] Classement automatique de documents sur NAS
├── packages/               # Librairies partagées entre apps et services
│   ├── core/               # [futur] Types, contrats, utils communs
│   └── db/                 # [futur] Couche d'accès SQLite / Chroma
├── docs/                   # Documentation projet
│   ├── ai/                 # Contexte, rôles et skills IA
│   ├── monorepo-structure.md  # ce fichier
│   ├── architecture-current.md
│   ├── architecture-target.md
│   ├── handoff.md
│   └── roadmap.md
├── plans/                  # Plans d'implémentation par ticket
├── tickets/                # Backlog (TODO / IN_PROGRESS / REVIEW / DONE)
└── infra/                  # [futur] Scripts de déploiement, config CI
```

---

## Positionnement des composants existants

Ces trois composants ont été développés dans le cadre `ai-dev-team`. Ils ne sont **pas encore migrés** dans cette arborescence — leur place cible est définie ici pour guider les tickets ultérieurs.

| Composant | Zone cible | Justification |
|---|---|---|
| `rag-admin` | `services/rag-admin/` | Agit comme backend et API RAG, pas comme simple interface |
| `life-rag` | `services/life-rag/` | Moteur RAG + API d'interrogation — logique métier pure |
| `admin-assistant` | `apps/admin-assistant/` | Interface IA orientée admin, sans logique backend propre |

La migration effective de chacun est différée à des tickets dédiés.

---

## Critères de classement

Pour décider où placer un nouveau composant :

**→ `apps/`** si le composant est une interface (UI, client IA, webapp) sans logique métier propre, qui consomme un service.

**→ `services/`** si le composant expose une API, contient de la logique métier, gère des données ou orchestre un traitement.

**→ `packages/`** si le composant est une librairie partagée par plusieurs apps ou services (types, utils, accès DB). Ne créer un package que si le besoin de partage est avéré.

**→ `infra/`** si le composant est de la configuration, un script de déploiement ou un pipeline CI/CD, sans logique applicative.

---

## Principes d'évolution

- **Ajouter un nouveau composant** : créer un sous-dossier dans la zone correspondante avec un `README.md` décrivant son rôle.
- **Ne pas créer de zone supplémentaire** sans décision explicite (ticket dédié).
- **Ne pas introduire de dépendance croisée** entre services sans API contractuelle documentée.
- **Ne pas mettre de logique métier dans `apps/`** — la déléguer à un service.
- **Préférer la lisibilité à la sophistication** : un dossier vide avec un README vaut mieux qu'une structure implicite.

---

## Migrations différées

Les éléments suivants sont explicitement hors scope de T013 et nécessitent des tickets dédiés :

- Migration physique de `rag-admin` → `services/rag-admin/`
- Migration physique de `life-rag` → `services/life-rag/`
- Migration physique de `admin-assistant` → `apps/admin-assistant/`
- Configuration de tooling monorepo (Nx, Turborepo, workspaces poetry/npm)
- Harmonisation des builds, tests et déploiements
- Création de `packages/core/` et `packages/db/`
- Mise en place de `infra/`
