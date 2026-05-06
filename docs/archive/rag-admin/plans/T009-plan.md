# Plan T009 — Suppression de l'indexation locale legacy dans rag-admin

## Objectif

Retirer de rag-admin tous les composants permettant une indexation locale de fichiers hors pipeline life-rag :

- supprimer les 4 chunks `local_file` encore présents dans Chroma (pollution introduite en T008)
- supprimer `index_docs.py`, `index_state.json`, `rag-admin/data/`
- mettre à jour la documentation active pour refléter l'état post-suppression

**Résultat attendu :** life-rag est l'unique point d'entrée d'indexation. Aucun mécanisme résiduel ne permet d'injecter des données hors périmètre dans Chroma.

---

## Investigation préalable — résultats

Effectuée avant la rédaction de ce plan :

| Composant | Dépendances actives | Conclusion |
|---|---|---|
| `index_docs.py` | Aucun import dans `rag_api.py`, `ask_rag.py`, ni dans les tests | Suppression sûre |
| `rag-admin/data/` | Référencé uniquement par `DATA_DIR = Path("data")` dans `index_docs.py` | Suppression sûre après index_docs.py |
| `index_state.json` | Produit et consommé exclusivement par `index_docs.py` | Suppression sûre |
| Chunks `local_file` (Chroma) | 4 chunks présents — IDs string: `{path.name}-{i}-{hash[:8]}` | À purger avant toute autre action |
| `tests/test_build_doc_key.py` | Ne référence pas `index_docs.py` | Aucune modification nécessaire |
| CI/CD, Makefile, Dockerfile | Aucun trouvé dans le dépôt | Aucune dépendance infra |

---

## Fichiers à créer / modifier / supprimer

| Fichier | Action | Raison |
|---|---|---|
| `index_docs.py` | **Supprimer** | Script d'indexation legacy hors périmètre |
| `index_state.json` | **Supprimer** | État exclusivement géré par `index_docs.py` |
| `data/F905NC74724.pdf` | **Supprimer** | Document legacy indexé hors pipeline |
| `data/INV_2026_001582.pdf` | **Supprimer** | Document legacy indexé hors pipeline |
| `data/` | **Supprimer** (répertoire vide après suppression des fichiers) | Répertoire de données locales legacy |
| `docs/runbook.md` | **Modifier** — retirer la section `index_docs.py` | Ne doit plus documenter un script supprimé |
| `docs/architecture-current.md` | **Modifier** — retirer les entrées `index_docs.py`, `data/`, `index_state.json` | Refléter l'état réel post-suppression |
| `docs/architecture-target.md` | **Modifier** — fermer la question ouverte sur `index_docs.py` | Question résolue par ce ticket |
| `docs/chroma-contract-conformance.md` | **Modifier** — mettre à jour la section chunks `index_docs.py` et les compteurs | Refléter l'état de la collection post-purge |

**Non modifiés (archives historiques) :**
`plans/T001-plan.md` à `plans/T008-plan.md`, `docs/shared-contract-life-rag-rag-admin.md`, `docs/aggregation-strategy-analysis.md`, `docs/metadata-consumption-inventory.md` — ces documents décrivent l'état passé et ne doivent pas être rétro-modifiés.

---

## Étapes

### Phase 1 — Purge Chroma (données legacy)

**Étape 1 — Identifier les IDs ChromaDB exacts des chunks `local_file`**

Via le client ChromaDB (en lecture seule d'abord) :

```python
import chromadb
from pathlib import Path

client = chromadb.PersistentClient(path=str(Path.home() / "rag-admin" / "chroma_db"))
col = client.get_collection("documents")
result = col.get(where={"source_type": "local_file"}, include=["metadatas"])
print("IDs à supprimer :", result["ids"])
print("Métadonnées :", result["metadatas"])
```

Vérifier avant suppression :
- Le nombre d'IDs retournés est **4** (ni plus, ni moins)
- Les `file_name` correspondent à `F905NC74724.pdf` et `INV_2026_001582.pdf` uniquement
- Aucun ID inattendu n'apparaît

**Ne pas passer à l'étape 2 si le nombre ou les valeurs sont inattendus.**

*Dépendances : aucune*

---

**Étape 2 — Supprimer les 4 chunks `local_file` de Chroma**

```python
col.delete(ids=result["ids"])
```

Vérifier immédiatement après :

```python
remaining = col.get(where={"source_type": "local_file"}, include=["metadatas"])
assert len(remaining["ids"]) == 0, f"Chunks restants : {remaining['ids']}"
print(f"Collection après purge : {col.count()} chunks")
```

Résultat attendu : `col.count()` = **46 776** (uniquement `gmail_attachment`).

*Dépendances : étape 1 validée*

---

### Phase 2 — Suppression des fichiers (code et données)

**Étape 3 — Supprimer `index_docs.py`**

Supprimer le fichier `index_docs.py` à la racine de rag-admin.

Point de vérification : s'assurer qu'aucune référence active n'existe en dehors de la documentation (déjà confirmé en investigation préalable — aucun import dans les autres `.py`).

*Dépendances : étape 2 (Chroma purgé avant suppression du script)*

---

**Étape 4 — Supprimer `index_state.json`**

Supprimer le fichier `index_state.json` à la racine de rag-admin.

Ce fichier est l'état de hachage géré par `index_docs.py`. Il n'est pas lu par `rag_api.py` (confirmé en T001/T003).

*Dépendances : étape 3*

---

**Étape 5 — Supprimer `data/` et son contenu**

Supprimer les deux fichiers présents :
- `data/F905NC74724.pdf`
- `data/INV_2026_001582.pdf`

Puis supprimer le répertoire `data/` (vide après suppression des fichiers).

Point de vérification avant suppression : confirmer que le répertoire `data/` ne contient **rien d'autre** que ces deux PDFs.

```bash
ls ~/rag-admin/data/
```

Résultat attendu : uniquement `F905NC74724.pdf` et `INV_2026_001582.pdf`.

**Ne pas supprimer le répertoire si d'autres fichiers sont présents — les signaler avant d'agir.**

*Dépendances : étape 3*

---

### Phase 3 — Mise à jour de la documentation

Les quatre fichiers ci-dessous forment la documentation **opérationnelle active**. Ils décrivent l'état réel du système et doivent refléter la suppression.

**Étape 6 — Mettre à jour `docs/runbook.md`**

Supprimer ou archiver la section `index_docs.py — Indexation locale` (section autour de la ligne 202).

La section peut être remplacée par une note courte du type :
> `index_docs.py` a été supprimé en T009. Life-rag est l'unique pipeline d'indexation.

*Dépendances : étapes 3–5 terminées*

---

**Étape 7 — Mettre à jour `docs/architecture-current.md`**

Retirer ou mettre à jour les trois entrées suivantes dans le tableau des composants :
- `index_docs.py` → supprimer la ligne
- `index_state.json` → supprimer la ligne
- `data/` → supprimer la ligne

Mettre à jour également la section "Zones floues et incohérences" (autour de la ligne 184) qui signale `index_docs.py` comme point à clarifier — la question est maintenant résolue.

*Dépendances : étapes 3–5 terminées*

---

**Étape 8 — Mettre à jour `docs/architecture-target.md`**

Fermer la question ouverte (section "Choix ouverts") :

> *"Que faire de `index_docs.py` dans rag-admin ?"*

Remplacer par une décision actée :

> `index_docs.py` supprimé en T009. Life-rag est l'unique indexeur. Décision: aucun mécanisme d'indexation locale dans rag-admin.

Mettre également à jour le tableau des composants cibles si `index_docs.py` y apparaît comme composant "à déplacer ou supprimer".

*Dépendances : étapes 3–5 terminées*

---

**Étape 9 — Mettre à jour `docs/chroma-contract-conformance.md`**

Mettre à jour les sections suivantes pour refléter l'état post-T009 :

- **Section 1 (Populations)** : les chunks fallback niveau 8 sont 0 (ils ont été supprimés en T008/T009). Mettre à jour les compteurs si nécessaire.
- **Section 6 (Cas problématiques)** : le "Cas 1 — Chunks sans champ de regroupement fiable" décrit les chunks `index_docs.py` — indiquer que ces chunks ont été supprimés.
- **Ajouter une note de mise à jour** en tête du document indiquant la date de la dernière mise à jour (T009) et le volume actuel (46 776 chunks, source unique : `gmail_attachment`).

*Dépendances : étape 2 (Chroma purgé)*

---

### Phase 4 — Vérification finale

**Étape 10 — Vérifier l'intégrité du système**

Contrôles à effectuer :

```bash
# 1. index_docs.py n'existe plus
ls ~/rag-admin/index_docs.py 2>/dev/null && echo "ERREUR : fichier toujours présent" || echo "OK : supprimé"

# 2. data/ n'existe plus
ls ~/rag-admin/data/ 2>/dev/null && echo "ERREUR : répertoire toujours présent" || echo "OK : supprimé"

# 3. index_state.json n'existe plus
ls ~/rag-admin/index_state.json 2>/dev/null && echo "ERREUR : fichier toujours présent" || echo "OK : supprimé"
```

```python
# 4. Aucun chunk local_file en Chroma
import chromadb
from pathlib import Path
client = chromadb.PersistentClient(path=str(Path.home() / "rag-admin" / "chroma_db"))
col = client.get_collection("documents")
r = col.get(where={"source_type": "local_file"}, include=["metadatas"])
assert len(r["ids"]) == 0
print(f"OK : 0 chunk local_file. Total : {col.count()} chunks.")
```

```bash
# 5. rag_api.py démarre sans erreur (smoke test)
cd ~/rag-admin && source .venv/bin/activate && python -c "import rag_api" && echo "OK : import rag_api réussi"
```

*Dépendances : toutes les étapes précédentes*

---

## Contraintes

- Ne supprimer aucun fichier avant d'avoir validé l'étape 1 (comptage des chunks Chroma)
- Ne pas modifier `rag_api.py`, `ask_rag.py`, `tests/test_build_doc_key.py`
- Ne pas modifier le pipeline life-rag
- Ne pas modifier les fichiers de plans archivés (`plans/T001-plan.md` à `plans/T008-plan.md`)
- La documentation analytique (`docs/shared-contract-life-rag-rag-admin.md`, `docs/aggregation-strategy-analysis.md`, `docs/metadata-consumption-inventory.md`) n'est pas modifiée — elle décrit l'état historique

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| Chunks `local_file` supplémentaires non détectés (beyond les 4 connus) | Faible | Faible — toujours detectable | Vérification explicite à l'étape 1 avant suppression |
| `data/` contient d'autres fichiers non identifiés | Très faible | Modéré — suppression non-intentionnelle | `ls data/` obligatoire avant suppression (étape 5) |
| `rag_api.py` importe silencieusement `index_docs` | Très faible (investigation confirme l'absence) | Élevé — import error au démarrage | Smoke test import à l'étape 10 |
| Documentation partiellement mise à jour → confusion future | Modéré | Faible | Les 4 fichiers actifs sont tous traités en étapes 6–9 |

---

## Hors scope

- Modification de `rag_api.py`, `ask_rag.py` ou de toute logique de l'API
- Modification du pipeline life-rag
- Rétro-modification des documents de plans archivés
- Mise à jour de `docs/shared-contract-life-rag-rag-admin.md`, `docs/aggregation-strategy-analysis.md`, `docs/metadata-consumption-inventory.md` (docs analytiques historiques)
- Simplification de `build_doc_key()` (ticket futur — prérequis non encore tous remplis)
- Archivage git ou historique de suppression

---

## Critères d'acceptation

- [ ] `col.get(where={"source_type": "local_file"})` retourne 0 résultat
- [ ] `col.count()` = 46 776 (uniquement `gmail_attachment`)
- [ ] `index_docs.py` absent du système de fichiers
- [ ] `index_state.json` absent du système de fichiers
- [ ] `data/` absent du système de fichiers
- [ ] `docs/runbook.md` ne décrit plus `index_docs.py` comme script utilisable
- [ ] `docs/architecture-current.md` ne liste plus `index_docs.py`, `data/`, `index_state.json`
- [ ] `docs/architecture-target.md` clôt la question ouverte sur `index_docs.py`
- [ ] `python -c "import rag_api"` s'exécute sans erreur
- [ ] Aucun autre composant actif n'a été touché
