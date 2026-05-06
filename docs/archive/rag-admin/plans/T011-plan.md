# Plan T011 — Gestion explicite des chunks invalides sans `document_id`

## Objectif

Rendre explicite et traçable le comportement de `build_doc_key()` lorsqu'un chunk ne contient pas de `document_id`, en ajoutant un `logger.warning` sur le chemin Level 2 (fallback `file_name`) — actuellement silencieux — et en couvrant ce comportement par des tests.

**Résultat attendu :** tout chunk atteignant un chemin non nominal dans `build_doc_key()` émet un WARNING observable en production, avec les informations nécessaires au diagnostic. Aucun comportement silencieux ne subsiste sur les chemins invalides.

---

## Investigation préalable — résultats

Analyse du code post-T010 (`rag_api.py`, lignes 547–563) :

| Niveau | Condition | Comportement actuel | Cible T011 |
|---|---|---|---|
| 1 | `document_id` présent et non vide | Retourné — silencieux | Inchangé (cas nominal) |
| 2 | `document_id` absent, `file_name` présent | Retourné — **silencieux** ← GAP | WARNING loggé |
| 3 | Ni `document_id` ni `file_name` | Retourné avec WARNING déjà présent | Inchangé |

**Gap identifié :** le Level 2 traverse `build_doc_key()` sans aucune trace. Un chunk invalide (sans `document_id`) mais avec `file_name` est regroupé silencieusement avec d'autres chunks partageant le même `file_name`. Ce comportement n'est ni loggé ni testable tel quel.

**État des tests actuels :** `tests/test_build_doc_key.py` couvre les valeurs de retour mais ne vérifie pas l'émission des warnings. La copie locale de `build_doc_key()` dans ce fichier ne contient pas de logger (comportement silencieux intentionnel pour les tests de valeur).

**Contrainte technique :** le fichier de test évite d'importer `rag_api` pour rester autonome (pas de dépendance ChromaDB/Ollama). Le logger devra être ajouté à la copie locale de `build_doc_key()` dans le fichier de test pour pouvoir être intercepté via `unittest.mock`.

**Impact en production actuel :** 0 chunk en Level 2 ou Level 3 (100 % ont `document_id` — confirmé T009/T010). Le risque est théorique mais doit être géré pour protéger l'architecture.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `rag_api.py` | **Modifier** — ajouter `logger.warning` sur le chemin Level 2 uniquement | Rendre explicite le chemin `file_name` fallback |
| `tests/test_build_doc_key.py` | **Modifier** — ajouter logger à la copie locale + 2 nouveaux tests | Couvrir l'émission des warnings sur les chemins non nominaux |
| `docs/architecture-current.md` | **Modifier** — mettre à jour le tableau Level 2 et le tableau "Comportements de fallback" | Refléter le nouveau comportement explicite |

**Non modifiés :**
- `aggregate_by_document()` — logique inchangée, la traçabilité est portée par `build_doc_key()`
- `build_chunk_citation()`, `build_doc_citation()` — non impactées
- Pipeline life-rag — hors périmètre
- Contrat T006 — hors périmètre

---

## Étapes

### Phase 1 — Précondition (lecture, pas d'exécution)

**Étape 1 — Confirmer l'état exact du Level 2**

Relire `build_doc_key()` dans `rag_api.py` (lignes 547–563) et confirmer :
- le Level 2 (`file_name`) ne contient aucun appel à `logger`
- le Level 3 contient bien un `logger.warning` (déjà en place depuis T010)
- aucun autre log n'est émis dans `aggregate_by_document()` pour les chunks sans `document_id`

*Dépendances : aucune*

---

### Phase 2 — Modification de `build_doc_key()` dans `rag_api.py`

**Étape 2 — Ajouter `logger.warning` sur le chemin Level 2**

Dans `build_doc_key()`, après la résolution réussie via `file_name`, ajouter un `logger.warning` **avant** le `return`.

Le warning doit contenir :
- le `chunk.id` (identifiant du chunk en base)
- le `file_name` utilisé comme clé de substitution
- un message clair indiquant que `document_id` est absent

**Format attendu du warning :**
```
build_doc_key: chunk sans document_id, regroupé par file_name
  | chunk_id=<id>
  | file_name=<nom_utilisé>
```

**Contraintes :**
- Ne pas modifier la valeur retournée
- Ne pas modifier la signature
- Ne pas toucher au Level 1 (cas nominal) ni au Level 3 (déjà loggé)
- Le `logger.warning` doit être identique en forme à celui du Level 3

*Dépendances : étape 1*

---

### Phase 3 — Mise à jour des tests

**Étape 3 — Mettre à jour `tests/test_build_doc_key.py`**

**3a — Ajouter un logger à la copie locale de `build_doc_key()`**

La copie locale de `build_doc_key()` dans le fichier de test doit être mise à jour pour inclure :
- un import `import logging`
- une instance `logger = logging.getLogger(__name__)` en en-tête du module de test
- les appels `logger.warning(...)` identiques à ceux ajoutés dans `rag_api.py`

Cette copie doit rester strictement identique à `rag_api.build_doc_key()` en termes de logique et de logs. Mettre à jour le docstring d'en-tête du fichier pour mentionner T011.

**3b — Ajouter 2 nouveaux tests couvrant l'émission des warnings**

| Nouveau test | Ce qu'il protège |
|---|---|
| `test_file_name_fallback_emits_warning` | `document_id` absent, `file_name` présent → WARNING émis avec chunk_id et file_name |
| `test_final_fallback_emits_warning` | ni `document_id` ni `file_name` → WARNING émis (vérifie que le Level 3 émet toujours) |

Ces tests doivent utiliser `unittest.mock.patch` pour intercepter les appels à `logger.warning` :

```python
# Squelette indicatif
from unittest.mock import patch

def test_file_name_fallback_emits_warning():
    chunk = RetrievedChunk(id="c12", ..., metadata={"file_name": "doc.pdf"})
    with patch.object(logger, "warning") as mock_warn:
        result = build_doc_key(chunk)
        assert result == "doc.pdf"
        assert mock_warn.called
```

**Tests existants non modifiés :** les 11 tests existants couvrent les valeurs de retour et ne doivent pas être touchés.

*Dépendances : étape 2*

---

### Phase 4 — Documentation

**Étape 4 — Mettre à jour `docs/architecture-current.md`**

**4a — Tableau "Ordre de priorité dans `build_doc_key()`" :**

Remplacer la ligne Level 2 :

| Avant (T010) | Après (T011) |
|---|---|
| `Fallback défensif si document_id absent` | `Fallback défensif si document_id absent — loggé en WARNING` |

**4b — Tableau "Comportements de fallback" :**

Ajouter la ligne manquante pour Level 2 :

| Situation | Comportement cible T011 |
|---|---|
| Chunk sans `document_id`, avec `file_name` | `build_doc_key()` retourne `file_name` et émet un WARNING avec `chunk_id` et `file_name` |

*Dépendances : étape 2*

---

### Phase 5 — Vérification finale

**Étape 5 — Exécuter les tests unitaires**

```bash
cd ~/rag-admin && source .venv/bin/activate && python tests/test_build_doc_key.py
```

Résultat attendu : 13 tests passent (11 existants + 2 nouveaux).

*Dépendances : étapes 2 et 3*

---

**Étape 6 — Vérifier l'import de `rag_api`**

```bash
cd ~/rag-admin && source .venv/bin/activate && python -c "import rag_api" && echo "OK"
```

*Dépendances : étape 2*

---

## Contraintes

- Ne modifier **que** `build_doc_key()` dans `rag_api.py` — aucune autre fonction ne doit être touchée
- Ne pas modifier la valeur retournée par `build_doc_key()` à aucun niveau
- Ne pas modifier la signature de `build_doc_key()`
- Ne pas modifier `aggregate_by_document()`
- Le format du WARNING Level 2 doit être cohérent avec le WARNING Level 3 existant (préfixe commun `build_doc_key:`)
- Les 11 tests existants doivent continuer à passer sans modification
- Ne pas réintroduire de champs legacy (`source_id`, `gmail_message_id`, etc.)

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| WARNING Level 2 déclenché en production sur des chunks actuellement valides | Très faible | Nul pour le comportement — log uniquement | Confirmé : 0 chunk sans `document_id` en collection (T009/T010) |
| Copie locale dans le fichier de test désynchronisée avec `rag_api.py` après T011 | Faible | Tests non représentatifs | Vérification manuelle des deux corps de fonction à la fin de l'étape 3 |
| `unittest.mock.patch` cible le mauvais objet logger | Faible | Test toujours PASS à tort | Utiliser `patch.object(logger, "warning")` sur l'instance locale, pas un chemin global |

---

## Hors scope

- Modification de `aggregate_by_document()` — la traçabilité est suffisante via `build_doc_key()`
- Comptage ou exposition des chunks invalides via un endpoint API
- Filtrage ou exclusion des chunks sans `document_id` des résultats (contraire à `global-context.md`)
- Refactoring de `rag_api.py` au-delà de `build_doc_key()`
- Toute modification du pipeline life-rag ou du contrat T006

---

## Critères d'acceptation

- [ ] `build_doc_key()` émet un `logger.warning` sur le chemin Level 2 (`file_name` fallback)
- [ ] Le WARNING Level 2 contient `chunk_id` et `file_name` utilisé comme clé
- [ ] Le WARNING Level 3 existant est conservé inchangé
- [ ] La valeur retournée par `build_doc_key()` est identique à pré-T011 sur tous les chemins
- [ ] `tests/test_build_doc_key.py` : 13+ tests passent (11 conservés + 2 ajoutés)
- [ ] `test_file_name_fallback_emits_warning` : vérifie explicitement l'émission du WARNING
- [ ] `test_final_fallback_emits_warning` : vérifie que le Level 3 émet toujours son WARNING
- [ ] `docs/architecture-current.md` : Level 2 indique "loggé en WARNING"
- [ ] `import rag_api` réussit sans erreur
