# Plan T018 — Lecture SQLite dans rag-admin pour enrichir les résultats RAG

## Objectif

Permettre à `rag-admin` de lire les entités `Document` et `Source` depuis la base SQLite de `doc-platform` afin d'enrichir les `AggregatedDocument` issus de l'agrégation Chroma, avec un fallback explicite si SQLite est indisponible.

**Résultat attendu :** après agrégation, les champs manquants ou moins fiables de `AggregatedDocument` (`title`, `sender`, `date`) sont complétés par les données SQLite. Le pipeline RAG existant continue de fonctionner intact si SQLite est absent.

---

## Investigation préalable — résultats

**Schéma SQLite** (`~/doc-platform/packages/db/schema.py`, T014) :

| Table | Colonnes utiles pour T018 |
|---|---|
| `documents` | `id` (= `document_id` Chroma), `title`, `file_name`, `primary_source_type`, `status`, `indexed_at` |
| `sources` | `document_id`, `source_type`, `uri`, `subject`, `sender`, `fetched_at`, `thread_id`, `mime_type` |

**Chemin de la base :** variable d'environnement `DOC_PLATFORM_DB_PATH` (convention établie par `doc-platform/packages/db/connection.py`).

**Point d'intégration dans `rag_api.py` :**

- Mode **listing** (lignes 917–964) : `all_docs = aggregate_by_document(retrieved_chunks)` → la liste de `AggregatedDocument` est le point naturel d'enrichissement SQLite (chaque doc a un `doc_key` = `document_id` pour les chunks conformes).
- Mode **rag** (lignes 876–912) : utilise `retrieved_chunks` directement (pas d'`AggregatedDocument`). **Hors scope T018.**

**Contrainte d'architecture :** `rag-admin` ne doit PAS importer depuis `~/doc-platform/packages/db` (couche écriture, pas pour consommateur). Il utilisera `sqlite3` standard directement.

**Enrichissement proposé :** compléter les champs déjà présents sur `AggregatedDocument` (`subject`, `sender`, `date`) seulement s'ils sont `None` ou vides — priorité Chroma conservée si les données y sont fiables.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `sqlite_reader.py` | **Créer** — couche lecture SQLite autonome | Isoler l'accès SQLite du reste de `rag_api.py` |
| `rag_api.py` | **Modifier** — config `DOC_PLATFORM_DB_PATH` + appel enrichissement après agrégation | Intégrer l'enrichissement dans le chemin listing |
| `tests/test_sqlite_reader.py` | **Créer** — tests unitaires du reader | Couvrir les cas nominaux et le fallback |

**Non modifiés :**
- `AggregatedDocument` et `RetrievedChunk` (dataclasses) — enrichissement en place, pas de nouveau champ
- Pipeline Chroma, `aggregate_by_document()`, citations, mode rag
- `doc-platform` et `life-rag` — hors périmètre
- Schéma SQLite — lecture seule

---

## Étapes

### Phase 1 — Précondition

**Étape 1 — Vérifier l'accès à la base SQLite**

Confirmer avant de coder :
- Que `DOC_PLATFORM_DB_PATH` peut être résolu (valeur courante ou fichier existant)
- Que la base contient les tables `documents` et `sources` avec des lignes
- Que les `document_id` Chroma (SHA256 64 hex) correspondent aux `id` de la table `documents`

```bash
sqlite3 "$DOC_PLATFORM_DB_PATH" "SELECT COUNT(*) FROM documents; SELECT COUNT(*) FROM sources;"
```

**Condition bloquante :** si la base est vide ou inexistante, l'enrichissement s'appliquera à 0 document — le plan reste valide (fallback), mais le résultat ne sera pas observable. Documenter l'état dans le résumé d'implémentation.

*Dépendances : aucune*

---

### Phase 2 — Créer `sqlite_reader.py`

**Étape 2 — Implémenter les deux fonctions de lecture**

Créer `rag_api/sqlite_reader.py` (ou `sqlite_reader.py` à la racine de `rag-admin/`, selon la structure existante).

Le fichier doit exposer :

```python
def fetch_document(document_id: str, db_path: str | None) -> dict | None:
    """
    Retourne les colonnes de la table documents pour ce document_id.
    Retourne None si introuvable ou si SQLite indisponible.
    """

def fetch_sources(document_id: str, db_path: str | None) -> list[dict]:
    """
    Retourne toutes les lignes de la table sources pour ce document_id.
    Retourne [] si introuvable ou si SQLite indisponible.
    """
```

**Règles d'implémentation :**
- Utiliser uniquement `sqlite3` (stdlib) — aucune dépendance externe
- Ouvrir et fermer la connexion dans chaque appel (pas de connexion persistante)
- Activer `PRAGMA foreign_keys = ON` (cohérence avec la convention doc-platform)
- Capturer toutes les exceptions SQLite avec `try/except`, logger un WARNING, retourner `None` / `[]`
- Ne pas lever d'exception vers l'appelant
- Requêtes en lecture seule uniquement (`SELECT`)

*Dépendances : étape 1*

---

### Phase 3 — Créer la fonction d'enrichissement

**Étape 3 — Implémenter `enrich_docs_from_sqlite()`**

Dans `sqlite_reader.py` (ou dans `rag_api.py`, selon la lisibilité), créer :

```python
def enrich_docs_from_sqlite(
    docs: list[AggregatedDocument],
    db_path: str | None,
) -> list[AggregatedDocument]:
    """
    Complète les champs manquants de chaque AggregatedDocument
    depuis SQLite (subject, sender, date). Ne remplace pas les
    valeurs déjà présentes. Retourne docs inchangée si db_path est None.
    """
```

**Logique d'enrichissement :**
1. Si `db_path` est `None` : retourner `docs` immédiatement (fallback silencieux — SQLite non configuré)
2. Pour chaque `doc` dans `docs` :
   a. Appeler `fetch_document(doc.doc_key, db_path)` — `doc.doc_key` = `document_id` pour les chunks conformes
   b. Appeler `fetch_sources(doc.doc_key, db_path)`
   c. Compléter uniquement les champs `None` ou vides : `doc.subject`, `doc.sender`, `doc.date`
   d. Source de priorité : première Source associée (`sources[0]`) si plusieurs
3. Retourner `docs` (modification en place ou nouvelle liste — cohérent avec l'existant)

**Invariant :** les champs déjà renseignés depuis Chroma ne sont jamais écrasés. SQLite complète, ne remplace pas.

*Dépendances : étape 2*

---

### Phase 4 — Intégrer dans `rag_api.py`

**Étape 4 — Config : lire `DOC_PLATFORM_DB_PATH` au démarrage**

En section config de `rag_api.py` (avec les autres constantes), ajouter :

```python
SQLITE_DB_PATH: str | None = os.environ.get("DOC_PLATFORM_DB_PATH") or None
```

Logger l'état au démarrage :
- Si présent : `logger.info("SQLite enrichissement activé : %s", SQLITE_DB_PATH)`
- Si absent : `logger.info("SQLite non configuré (DOC_PLATFORM_DB_PATH absent) — enrichissement désactivé")`

*Dépendances : étape 2*

---

**Étape 5 — Appeler l'enrichissement dans le chemin listing**

Dans `rag_api.py`, dans la branche listing (après `display_docs = all_docs[:TOP_K_LISTING_FINAL_DOCS]`, avant `build_listing_context`), ajouter :

```python
display_docs = enrich_docs_from_sqlite(display_docs, SQLITE_DB_PATH)
```

**Contraintes :**
- N'appeler l'enrichissement que sur `display_docs` (pas sur `all_docs` entier)
- Si `SQLITE_DB_PATH` est `None`, `enrich_docs_from_sqlite` retourne sans rien faire
- Aucune modification du reste du chemin listing (citations, context, LLM)
- Mode rag inchangé

*Dépendances : étapes 3 et 4*

---

### Phase 5 — Tests

**Étape 6 — Créer `tests/test_sqlite_reader.py`**

Tests à couvrir en utilisant une base temporaire (`:memory:` ou fichier `/tmp/`) avec le schéma T014 :

| Test | Ce qu'il protège |
|---|---|
| `test_fetch_document_found` | document_id existant → retourne dict avec les bonnes colonnes |
| `test_fetch_document_not_found` | document_id inconnu → retourne None sans exception |
| `test_fetch_document_db_absent` | `db_path` inexistant → retourne None, log WARNING |
| `test_fetch_document_db_path_none` | `db_path=None` → retourne None sans exception |
| `test_fetch_sources_found` | document_id avec 2 sources → retourne liste de 2 dicts |
| `test_fetch_sources_not_found` | document_id sans source → retourne `[]` |
| `test_enrich_docs_db_none` | `db_path=None` → docs retournés inchangés |
| `test_enrich_docs_fills_missing` | champ `sender` None → rempli depuis SQLite |
| `test_enrich_docs_preserves_existing` | champ `sender` déjà renseigné → non écrasé |

**Convention de test :** chaque test crée sa propre base temporaire (pas de dépendance inter-tests, pas de Chroma, pas d'Ollama).

*Dépendances : étapes 2 et 3*

---

### Phase 6 — Vérification finale

**Étape 7 — Exécuter les tests unitaires**

```bash
cd ~/rag-admin && source .venv/bin/activate && python tests/test_sqlite_reader.py
```

Résultat attendu : tous les tests passent.

*Dépendances : étape 6*

---

**Étape 8 — Smoke test import + démarrage**

```bash
cd ~/rag-admin && source .venv/bin/activate && python -c "import rag_api" && echo "OK"
```

Vérifier dans les logs que le message de config SQLite apparaît (`SQLite non configuré` si `DOC_PLATFORM_DB_PATH` absent).

*Dépendances : étapes 4 et 5*

---

**Étape 9 — Test de non-régression : pipeline Chroma inchangé sans SQLite**

Sans `DOC_PLATFORM_DB_PATH` défini, vérifier sur 60 chunks réels que :
- L'agrégation retourne les mêmes `AggregatedDocument` qu'avant T018
- Aucun champ n'est modifié
- Aucune exception n'est levée

```bash
# Depuis le Tester : script jetable (non versionné)
# Utiliser aggregate_by_document() + enrich_docs_from_sqlite(docs, None)
# → liste identique à l'entrée
```

*Dépendances : étapes 4 et 5*

---

## Contraintes

- `sqlite3` uniquement — pas de dépendances externes, pas d'import depuis `doc-platform/packages/db`
- Lecture seule — aucun `INSERT`, `UPDATE`, `DELETE`
- Ne pas modifier le schéma SQLite
- Ne pas écraser les données Chroma présentes — enrichissement des champs `None` uniquement
- `SQLITE_DB_PATH = None` est un état nominal (SQLite non configuré) — pas une erreur
- Toutes les exceptions SQLite catchées localement, pipeline protégé
- Ne pas modifier `AggregatedDocument` ni `RetrievedChunk` (pas de nouveaux champs)
- L'enrichissement s'applique uniquement sur le chemin listing

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| `DOC_PLATFORM_DB_PATH` absent en production | Modérée | Nul — fallback silencieux | Log INFO au démarrage, comportement documenté |
| `document_id` Chroma ne correspond pas à `documents.id` SQLite (base vide ou désynchronisée) | Modérée | Faible — enrichissement absent, pas de régression | `fetch_document` retourne `None`, `enrich_docs_from_sqlite` skippe |
| Latence SQLite sur grande liste de docs | Faible | Modérée | Enrichissement limité à `display_docs` (≤ `TOP_K_LISTING_FINAL_DOCS`) |
| Exception SQLite inattendue polluant le pipeline listing | Très faible | Élevé | Toutes exceptions catchées dans `sqlite_reader.py`, retour `docs` inchangé |

---

## Hors scope

- Mode rag (chunks uniquement, pas d'AggregatedDocument) — enrichissement non applicable
- Écriture dans SQLite
- Modification du schéma SQLite
- Import de `doc-platform/packages/db` depuis `rag-admin`
- Endpoint API dédié à la consultation SQLite
- Refonte du pipeline Chroma
- Optimisation (cache, pooling de connexions)
- Enrichissement de `RetrievedChunk` (mode rag)

---

## Critères d'acceptation

- [ ] `sqlite_reader.py` expose `fetch_document()`, `fetch_sources()`, `enrich_docs_from_sqlite()` — lecture seule, `sqlite3` uniquement
- [ ] `SQLITE_DB_PATH` lu depuis `DOC_PLATFORM_DB_PATH` au démarrage, loggé
- [ ] Si `SQLITE_DB_PATH` est `None`, le pipeline listing s'exécute sans modification
- [ ] Si `SQLITE_DB_PATH` est défini, les champs `None` de `AggregatedDocument` sont complétés depuis SQLite
- [ ] Les champs déjà renseignés depuis Chroma ne sont jamais écrasés
- [ ] Toute exception SQLite est catchée localement — le pipeline listing ne plante jamais à cause de SQLite
- [ ] `tests/test_sqlite_reader.py` : 9+ tests passent
- [ ] `import rag_api` réussit sans erreur
- [ ] Pipeline Chroma existant inchangé avec ou sans `DOC_PLATFORM_DB_PATH`

## Précisions importantes

### Mapping des champs
- doc.subject ← sources.subject
- doc.sender ← sources.sender
- doc.date ← sources.fetched_at (prioritaire) ou documents.indexed_at

### Sélection des sources
- trier les sources par fetched_at DESC
- utiliser la source la plus récente

### Chemin fichier
- créer : rag_admin/sqlite_reader.py

### Logging
- WARNING en cas d’erreur SQLite
- DEBUG si document non trouvé
- pas de log si db_path None

### Limitation connue
- implémentation en N+1 queries (acceptable car display_docs limité)
- optimisation batch possible en futur ticket