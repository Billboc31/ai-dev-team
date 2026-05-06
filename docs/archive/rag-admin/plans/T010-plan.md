# Plan T010 — Simplification du regroupement documentaire dans rag-admin

## Objectif

Simplifier `build_doc_key()` en retirant les niveaux de fallback devenus inactifs depuis la mise en conformité T008/T009, afin de rendre la logique de regroupement documentaire déterministe, lisible et alignée sur la collection réelle.

**Résultat attendu :** `build_doc_key()` repose sur `document_id` comme clé de référence, avec un unique fallback justifié (`file_name`), sans chaîne de 8 niveaux dont 6 ne sont jamais atteints.

---

## Investigation préalable — résultats

Effectuée avant la rédaction de ce plan (données issues du Tester T009) :

| Niveau | Champ | Couverture réelle | Décision |
|---|---|---|---|
| 1 | `document_id` | **100 %** — SHA256 sur tous les chunks | **Conserver — clé principale** |
| 2 | `source_id` | **0 %** — jamais produit | **Supprimer** |
| 3 | `gmail_message_id` | **0 %** — jamais produit (mauvais nom : `message_id`) | **Supprimer** |
| 4 | `attachment_sha256` | **0 %** — jamais produit (mauvais nom : `sha256`) | **Supprimer** |
| 5 | `file_path` | **0 %** — jamais produit | **Supprimer** |
| 6 | `file_name` | **100 %** — présent sur tous les chunks | **Conserver — fallback défensif justifié** |
| 7 | `subject` | **jamais atteint** | **Supprimer** |
| 8 | Fallback textuel | **0 chunk** — plus aucun cas réel | **Supprimer ou simplifier** |

**Justification du niveau 6 conservé :** `global-context.md` stipule que les chunks sans `document_id` doivent encore être tolérés via fallback. Bien qu'il n'en existe aucun en production aujourd'hui, conserver `file_name` comme unique fallback explicite répond à cette exigence sans conserver de dette technique.

**Justification de la suppression des niveaux 2–5, 7 :** aucun producteur ne génère ces champs (documenté en T005, T006, T007). Les conserver est du code mort qui obscurcit la logique.

**Impact périmètre :** `build_doc_key()` est appelée exclusivement dans `aggregate_by_document()`. Les fonctions `dedupe_chunks()`, `build_chunk_citation()`, `build_doc_citation()` ne sont pas impactées.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `rag_api.py` | **Modifier** — réécrire `build_doc_key()` uniquement | Supprimer les niveaux 2–5 et 7, simplifier le niveau 8 |
| `tests/test_build_doc_key.py` | **Modifier** — mettre à jour 2 tests, ajouter 3 tests | Couvrir le nouveau comportement de `build_doc_key()` |
| `docs/architecture-current.md` | **Modifier** — section "Ordre de priorité dans `build_doc_key()`" | Refléter la chaîne simplifiée |
| `docs/architecture-target.md` | **Modifier** — section "Zones sensibles / `build_doc_key()`" | Clore la remarque sur les niveaux non producteurs |

**Non modifiés :**
- `aggregate_by_document()` — logique inchangée, appelle `build_doc_key()` qui retourne la même interface
- `dedupe_chunks()`, `build_chunk_citation()`, `build_doc_citation()` — non impactées
- Pipeline life-rag — hors périmètre
- Contrat documentaire T006 — hors périmètre

---

## Étapes

### Phase 1 — Préconditions (vérification obligatoire avant toute modification)

**Étape 1 — Confirmer que 100 % des chunks ont `document_id`**

Exécuter une vérification directe sur la collection Chroma avant de toucher au code :

```python
import chromadb, sqlite3
from pathlib import Path

db = Path.home() / "rag-admin" / "chroma_db" / "chroma.sqlite3"
conn = sqlite3.connect(str(db))
cur = conn.cursor()
cur.execute("""
    SELECT COUNT(*) FROM embeddings e
    WHERE NOT EXISTS (
        SELECT 1 FROM embedding_metadata em
        WHERE em.id = e.id AND em.key = 'document_id' AND em.string_value != ''
    )
""")
n = cur.fetchone()[0]
print(f"Chunks sans document_id : {n} (attendu : 0)")
conn.close()
```

**Condition bloquante :** si `n > 0`, le retrait des niveaux de fallback est prématuré. Arrêter et analyser.

*Dépendances : aucune*

---

**Étape 2 — Confirmer que 0 clé `fallback::` n'est produite en collection réelle**

Exécuter `build_doc_key()` sur un échantillon représentatif (200+ chunks) :

```python
# Utiliser la logique existante sur un échantillon réel
# Aucune clé ne doit commencer par "fallback::"
```

Ce test a déjà été effectué par le Tester T009 (T5.1 PASS). Le Coder doit confirmer avant de modifier le code.

*Dépendances : étape 1*

---

### Phase 2 — Modification de `build_doc_key()` dans `rag_api.py`

**Étape 3 — Réécrire `build_doc_key()` (lignes 547–564)**

La nouvelle logique doit :
1. Tenter `document_id` depuis `meta` en priorité absolue
2. Si absent ou vide : tenter `file_name` depuis `meta` puis depuis l'attribut `chunk.file_name`
3. Sinon : retourner une clé fallback minimale (utilisable uniquement en cas de chunk non conforme)

**Contraintes de la réécriture :**
- Retirer les niveaux 2 (`source_id`), 3 (`gmail_message_id`), 4 (`attachment_sha256`), 5 (`file_path`), 7 (`subject`) sans les remplacer
- Supprimer la boucle `for field in [...]` — les deux niveaux conservés s'écrivent explicitement
- Supprimer l'appel `getattr(chunk, field, None)` pour `document_id` : `RetrievedChunk` n'a pas d'attribut `document_id` — c'est du code mort
- Conserver `getattr` uniquement pour `file_name` (qui est un attribut réel de `RetrievedChunk`)
- Le niveau 8 final doit rester une chaîne traçable (préfixe identifiable) et utiliser un identifiant stable si possible (`chunk.id` plutôt que la combinaison file_name+subject+text)
- Ajouter un log `logger.warning` sur le chemin fallback final pour signaler un chunk non conforme en production

**Signature et comportement attendus :**
```
build_doc_key(chunk) -> str
  Cas nominal (100 % de la collection) : retourne meta["document_id"]
  Cas défensif      (chunk sans doc_id) : retourne meta["file_name"] ou chunk.file_name
  Cas dégradé       (aucun identifiant) : retourne une clé fallback loggée
```

**Ne pas modifier :** la signature, le nom de la fonction, ni aucune autre fonction dans `rag_api.py`.

*Dépendances : étapes 1 et 2 validées*

---

### Phase 3 — Mise à jour des tests

**Étape 4 — Mettre à jour `tests/test_build_doc_key.py`**

**Tests à conserver sans modification (comportement inchangé) :**
- `test_document_id_used_first`
- `test_document_id_takes_priority_over_file_name`
- `test_empty_document_id_falls_through_to_file_name`
- `test_none_document_id_falls_through_to_file_name`
- `test_no_metadata_uses_chunk_attribute`
- `test_empty_metadata_dict_uses_chunk_attributes`

**Tests à remplacer :**

| Test existant | Raison de la modification | Nouveau comportement à tester |
|---|---|---|
| `test_subject_used_when_no_file_name` | Le `subject` ne fait plus partie de la chaîne | Sans `document_id` ni `file_name`, la clé doit être le fallback final (pas le `subject`) |
| `test_text_prefix_fallback_when_nothing_else` | Le format du fallback peut changer | Vérifier que la clé fallback est traçable et distincte d'une clé normale (préfixe identifiable) |

**Tests à ajouter :**

| Nouveau test | Ce qu'il protège |
|---|---|
| `test_source_id_ignored` | `source_id` présent dans meta → ignoré, clé basée sur `file_name` |
| `test_gmail_message_id_ignored` | `gmail_message_id` présent dans meta → ignoré, clé basée sur `file_name` |
| `test_subject_ignored_when_no_file_name` | `subject` présent mais ni `document_id` ni `file_name` → fallback final, pas `subject` |

*Dépendances : étape 3*

---

### Phase 4 — Mise à jour de la documentation

**Étape 5 — Mettre à jour `docs/architecture-current.md`**

Section "Ordre de priorité dans `build_doc_key()`" (tableau des niveaux) :

Remplacer le tableau à 8 niveaux par le tableau à 3 niveaux post-T010 :

| Niveau | Champ | Source | Comportement |
|---|---|---|---|
| 1 | `document_id` | `meta["document_id"]` | Retourné si non vide |
| 2 | `file_name` | `meta["file_name"]` ou `chunk.file_name` | Fallback défensif si document_id absent |
| 3 | Fallback final | `chunk.id` + préfixe texte | Chunk non conforme — loggé en WARNING |

*Dépendances : étape 3*

---

**Étape 6 — Mettre à jour `docs/architecture-target.md`**

Section "Zones sensibles / `build_doc_key()`" :

- Retirer la remarque sur les champs `source_id`, `gmail_message_id`, `attachment_sha256` comme "niveaux de fallback dont le producteur est inconnu"
- Ajouter une note indiquant que T010 a simplifié la chaîne et que les niveaux sans producteur ont été supprimés

*Dépendances : étape 3*

---

### Phase 5 — Vérification finale

**Étape 7 — Exécuter les tests unitaires**

```bash
cd ~/rag-admin && source .venv/bin/activate && python tests/test_build_doc_key.py
```

Résultat attendu : tous les tests passent (les 6 conservés + les 2 modifiés + les 3 nouveaux = 11 tests minimum).

*Dépendances : étapes 3 et 4*

---

**Étape 8 — Vérifier le comportement sur données réelles**

Exécuter l'échantillonnage sur 200 chunks réels et confirmer :
- 0 clé `fallback::` produite
- 100 % des clés = SHA256 (niveau 1 toujours atteint)
- Regroupement multi-chunks identique à l'état pré-T010

```python
# Script jetable (non versionné)
# Même logique que le test T5 du Tester T009
# Utiliser la nouvelle implémentation de build_doc_key() importée depuis rag_api
```

*Dépendances : étape 3*

---

**Étape 9 — Vérifier l'import de `rag_api`**

```bash
cd ~/rag-admin && source .venv/bin/activate && python -c "import rag_api" && echo "OK"
```

*Dépendances : étape 3*

---

## Contraintes

- Ne modifier **que** `build_doc_key()` dans `rag_api.py` — aucune autre fonction ne doit être touchée
- Ne pas modifier la signature de `build_doc_key()` ni de `aggregate_by_document()`
- Ne pas modifier le pipeline life-rag
- Ne pas modifier le contrat T006
- Le fallback final doit rester loggé (log WARNING) pour détecter tout chunk non conforme futur
- Si l'étape 1 révèle des chunks sans `document_id`, le plan doit être suspendu et analysé avant de continuer
- Les 6 tests existants encore valides doivent continuer à passer sans modification

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| Chunks sans `document_id` présents en collection (non détectés lors des tests précédents) | Très faible | Élevé — regroupement cassé | Étape 1 bloquante obligatoire avant toute modification |
| `aggregate_by_document()` dépend d'un comportement implicite de `build_doc_key()` | Très faible | Modéré | La signature de retour est identique (str), le comportement pour les 100 % de cas normaux est inchangé |
| Test existant cassé par la modification du fallback textuel | Faible | Faible — détecté immédiatement | Étape 7 obligatoire |
| Documentation `global-context.md` en contradiction avec la suppression du fallback `subject` | Nul | — | `global-context.md` mentionne la tolérance via fallback en général (non spécifique à `subject`) — le niveau `file_name` conservé satisfait cette exigence |

---

## Hors scope

- Modification de `aggregate_by_document()`, `dedupe_chunks()`, `build_chunk_citation()`, `build_doc_citation()`
- Ajout d'un attribut `document_id` à `RetrievedChunk` (amélioration hors périmètre)
- Modification de `global-context.md` (document structurant — ticket dédié si nécessaire)
- Refactoring de `rag_api.py` au-delà de `build_doc_key()`
- Toute modification du pipeline life-rag

---

## Critères d'acceptation

- [ ] `build_doc_key()` ne contient plus les niveaux `source_id`, `gmail_message_id`, `attachment_sha256`, `file_path`, `subject`
- [ ] La boucle `for field in [...]` est remplacée par une logique explicite à 2 niveaux + fallback final
- [ ] Un log WARNING est émis sur le chemin fallback final
- [ ] `tests/test_build_doc_key.py` : 11+ tests passent (6 conservés + 2 modifiés + 3 ajoutés)
- [ ] 0 clé `fallback::` produite sur un échantillon de 200 chunks réels
- [ ] `import rag_api` réussit sans erreur
- [ ] `docs/architecture-current.md` reflète le tableau à 3 niveaux
- [ ] `docs/architecture-target.md` clôt la remarque sur les niveaux sans producteur
