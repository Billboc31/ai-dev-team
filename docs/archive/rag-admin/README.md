# Archive historique — rag-admin

Ce dossier contient la documentation de `rag-admin` telle qu'elle existait
**avant la migration dans le monorepo** (T031–T034, avril 2026).

---

## Statut

**Archive historique.** Les documents ci-dessous ne sont pas nécessairement à jour.
Ils reflètent l'état du projet au moment de la migration.

Ne pas modifier ces fichiers. Ne pas les fusionner avec la documentation active sans
arbitrage explicite.

---

## Où trouver la documentation active

| Sujet | Emplacement |
|---|---|
| Service actif | `services/rag-admin/` |
| README du service | `services/rag-admin/README.md` |
| Documentation active | `docs/` |
| Plan de migration | `docs/migration/rag-admin-migration-plan.md` |
| Nouveaux tickets | `tickets/` |
| Futures évolutions | Via les tickets du monorepo |

---

## Contenu de cette archive

| Dossier | Fichiers | Contenu |
|---|---|---|
| `docs/` | 34 | Architecture (current/target), runbook, handoff, roadmap, contrats, analyse stratégique, métadonnées, méthodologie AI historique |
| `plans/` | 22 | Plans T001–T029 (rag-admin pré-monorepo) |
| `tickets/DONE/` | 18 | Tickets T001–T028 complétés |
| `tickets/TODO/` | 1 | T029 (voir note ci-dessous) |

---

## Note sur `tickets/TODO/T029`

`T029-ajouter-endpoint-detail-document.md` était dans la file TODO au moment
de la migration. L'endpoint `/documents/{document_id}` a depuis été implémenté
et est actif dans `services/rag-admin/rag_api.py`. Ce ticket est archivé dans
son état d'origine sans modification de statut.

---

## Note sur `docs/ai/`

`docs/ai/` contient la méthodologie AI (rôles, compétences, templates) propre
au projet rag-admin pré-monorepo. La version active et évoluée de cette
méthodologie se trouve dans `docs/ai/` à la racine du monorepo.
