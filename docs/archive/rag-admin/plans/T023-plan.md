# Plan T023 — Filtres structurés simples dans le préfiltrage SQLite

## Objectif

Enrichir le préfiltrage T021 en ajoutant une première couche de filtres structurés extraits de la requête utilisateur (année, type documentaire, émetteur), appliqués dans SQLite avant la recherche LIKE existante.

**Cascade de fallback :**
1. Si des filtres structurés sont détectés → requête SQL structurée (AND sur les filtres actifs)
2. Si résultat vide ou SQLite absent → retour au comportement T021 (LIKE)
3. Si T021 ne trouve rien → pipeline listing Chroma inchangé

**Le pipeline Chroma, le mode rag, T018 et le mécanisme LIKE T021 restent intacts.**

---

## Investigation préalable

**Vérifier les colonnes disponibles pour le filtrage structuré :**

```bash
sqlite3 "$DOC_PLATFORM_DB_PATH" \
  "SELECT title, file_name, primary_source_type FROM documents LIMIT 5;
   SELECT subject, sender, fetched_at FROM sources LIMIT 5;"
```

Confirmer que les colonnes `title`, `file_name` (documents) et `subject`, `sender`, `fetched_at` (sources) contiennent des données exploitables pour le filtrage.

**Condition :** si la base est vide, les tests unitaires restent valides, le fallback T021 s'applique.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `sqlite_reader.py` | **Modifier** — ajouter `extract_query_filters()`, `fetch_candidates_structured()` ; mise à jour docstring | Isoler la logique d'extraction et de requête structurée dans la couche SQLite existante |
| `rag_api.py` | **Modifier** — imports étendus + cascade structuré → LIKE dans le chemin listing | Orchestrer le fallback sans changer l'architecture |
| `tests/test_sqlite_reader.py` | **Modifier** — ajouter les tests des deux nouvelles fonctions ; runner mis à jour | Couvrir extraction, requête structurée, fallback |

**Non modifiés :**
- `fetch_candidate_document_ids()` (T021) — inchangée, utilisée en fallback
- `enrich_docs_from_sqlite()` (T018) — inchangée
- `AggregatedDocument`, `RetrievedChunk`, pipeline Chroma, mode rag
- Schéma SQLite — lecture seule

---

## Étapes

### Phase 1 — `extract_query_filters()` dans `sqlite_reader.py`

**Étape 1 — Implémenter l'extraction de filtres (Python pur, sans SQLite)**

Ajouter dans `sqlite_reader.py` deux constantes de référence :

```python
_DOC_TYPES: frozenset[str] = frozenset({
    "facture", "factures",
    "quittance", "quittances",
    "relevé", "relevés",
    "contrat", "contrats",
})

_KNOWN_EMITTERS: frozenset[str] = frozenset({
    "bouygues",
    "caisse epargne",
    "caisse d'epargne",
    "jenji",
    "edf",
    "orange",
    "sfr",
    "free",
})
```

Puis la fonction :

```python
def extract_query_filters(query: str) -> dict:
    """
    Extrait des filtres structurés simples depuis la requête utilisateur.
    Retourne un dict avec les clés actives parmi : year, doc_type, emitter.
    Retourne {} si aucun filtre détecté.
    Aucun accès SQLite — Python pur.
    """
```

**Logique d'extraction :**

- **year** : `re.search(r"\b(20\d{2})\b", query)` → première occurrence, ex. `"2024"`
- **doc_type** : intersection du query normalisé (lowercased, sans accents) avec `_DOC_TYPES` → premier match, ex. `"facture"`
- **emitter** : pour chaque entrée de `_KNOWN_EMITTERS`, vérifier si elle est contenue dans le query lowercased → premier match, ex. `"bouygues"`

**Normalisation accents :** utiliser `unicodedata.normalize("NFD", text).encode("ascii", "ignore").decode()` pour comparer sans accents (`relevé` = `releve`). Ajouter `import unicodedata`.

**Retour :** dict ne contenant que les clés dont la valeur est non-None, ex. `{"year": "2024", "doc_type": "facture"}`.

*Dépendances : aucune*

---

### Phase 2 — `fetch_candidates_structured()` dans `sqlite_reader.py`

**Étape 2 — Implémenter la requête SQLite structurée**

```python
def fetch_candidates_structured(filters: dict, db_path: str | None) -> set[str] | None:
    """
    Requête SQLite basée sur des filtres structurés (year, doc_type, emitter).
    Chaque filtre actif ajoute une clause AND avec des OR sur les colonnes cibles.

    Retourne :
        None    → db_path absent, filtres vides, ou erreur SQLite
        set()   → SQLite disponible, aucun match (déclenche fallback T021)
        {id,…}  → documents candidats filtrés
    """
```

**Logique de construction de la requête :**

Si `db_path is None` ou `not filters` → retourner `None` immédiatement.

Construire dynamiquement la clause WHERE en accumulant des blocs AND :

| Filtre actif | Colonnes interrogées | Pattern |
|---|---|---|
| `year` | `d.title`, `d.file_name`, `s.subject`, `s.fetched_at` | `LIKE "%{year}%"` |
| `doc_type` | `d.title`, `d.file_name`, `s.subject` | `LIKE "%{doc_type}%"` |
| `emitter` | `d.title`, `d.file_name`, `s.sender`, `s.subject` | `LIKE "%{emitter}%"` |

Chaque bloc est de la forme `(LOWER(col1) LIKE ? OR LOWER(col2) LIKE ? ...)` — les blocs sont joints par `AND`.

La requête complète :

```sql
SELECT DISTINCT d.id
FROM documents d
LEFT JOIN sources s ON s.document_id = d.id
WHERE {clauses AND}
```

**Règles d'implémentation :**
- Une seule connexion SQLite ouverte (`with sqlite3.connect(db_path) as conn`)
- `PRAGMA foreign_keys = ON`
- Tous les paramètres passés via `?` — aucune interpolation de valeur dans la requête
- Les valeurs de filtres sont préalablement lowercasées avant insertion dans `f"%{val}%"`
- `sqlite3.Error` → WARNING loggé → retourner `None`
- Retourner `set[str]` (vide ou non)

*Dépendances : étape 1*

---

### Phase 3 — Intégrer dans `rag_api.py`

**Étape 3 — Étendre l'import**

```python
try:
    from sqlite_reader import (
        enrich_docs_from_sqlite,
        fetch_candidate_document_ids,
        extract_query_filters,
        fetch_candidates_structured,
    )
except ModuleNotFoundError:
    ...
    from sqlite_reader import (
        enrich_docs_from_sqlite,
        fetch_candidate_document_ids,
        extract_query_filters,
        fetch_candidates_structured,
    )
```

*Dépendances : étapes 1 et 2*

---

**Étape 4 — Remplacer l'appel T021 par la cascade structuré → LIKE dans le chemin listing**

Remplacer dans la branche listing :

```python
# avant (T021)
candidate_ids = fetch_candidate_document_ids(user_query, SQLITE_DB_PATH)
```

Par :

```python
# T023 : filtres structurés en priorité, fallback T021 si vide ou absent
filters = extract_query_filters(user_query)
candidate_ids = None

if filters:
    candidate_ids = fetch_candidates_structured(filters, SQLITE_DB_PATH)
    if candidate_ids is not None and not candidate_ids:
        logger.debug(
            "filtres structurés : aucun résultat | filters=%r — fallback T021",
            filters,
        )
        candidate_ids = None

if candidate_ids is None:
    candidate_ids = fetch_candidate_document_ids(user_query, SQLITE_DB_PATH)
```

**Invariants à respecter :**
- La suite du chemin listing (filtrage `all_docs`, `total_found_docs`, enrichissement T018, LLM) est inchangée
- Si `filters = {}` (requête sans marqueur structuré) → T021 LIKE appliqué directement
- Si structured retourne `None` (erreur SQLite) → T021 LIKE appliqué en fallback
- Si structured retourne `set()` (aucun match AND) → T021 LIKE appliqué en fallback
- Si structured retourne `{ids}` → utilisé, T021 non exécuté

*Dépendances : étapes 1, 2 et 3*

---

### Phase 4 — Tests

**Étape 5 — Ajouter les tests dans `tests/test_sqlite_reader.py`**

**Tests `extract_query_filters` (Python pur, pas de base SQLite) :**

| Test | Ce qu'il protège |
|---|---|
| `test_extract_filters_year` | "factures 2024" → `{"year": "2024"}` |
| `test_extract_filters_doc_type` | "relevé bancaire" → `{"doc_type": "relevé"}` |
| `test_extract_filters_emitter` | "facture bouygues" → `{"emitter": "bouygues"}` |
| `test_extract_filters_combined` | "factures bouygues 2024" → `{"year": "2024", "doc_type": "facture", "emitter": "bouygues"}` |
| `test_extract_filters_empty` | "quoi de neuf" → `{}` |
| `test_extract_filters_accent_normalization` | "relevés 2023" → `{"doc_type": "relevé", "year": "2023"}` |

**Tests `fetch_candidates_structured` (base temporaire T014) :**

| Test | Ce qu'il protège |
|---|---|
| `test_fetch_structured_db_none` | `db_path=None` → `None` sans exception |
| `test_fetch_structured_empty_filters` | `filters={}` → `None` sans connexion |
| `test_fetch_structured_year_match` | `{"year": "2024"}` → doc dont le titre contient "2024" retourné |
| `test_fetch_structured_doc_type_match` | `{"doc_type": "facture"}` → doc dont le titre contient "facture" retourné |
| `test_fetch_structured_combined_match` | `{"year": "2024", "doc_type": "facture"}` → doc correspondant aux deux AND |
| `test_fetch_structured_no_match` | filtres actifs mais aucun doc → `set()` vide |
| `test_fetch_structured_combined_no_match` | filtres actifs non satisfaits simultanément → `set()` |

**Convention :** chaque test crée et supprime sa propre base temporaire.

*Dépendances : étapes 1 et 2*

---

### Phase 5 — Vérification

**Étape 6 — Exécuter les tests**

```bash
cd ~/rag-admin && source .venv/bin/activate && python tests/test_sqlite_reader.py
```

Résultat attendu : 20 tests T018+T021 + 13 tests T023 passent.

*Dépendances : étape 5*

---

**Étape 7 — Smoke test import + démarrage**

```bash
cd ~/rag-admin && source .venv/bin/activate \
  && python -c "import rag_api; print('OK')" 2>&1 | tail -3
```

*Dépendances : étapes 3 et 4*

---

**Étape 8 — Test de non-régression pipeline sans SQLite**

Sans `DOC_PLATFORM_DB_PATH` :

```python
from sqlite_reader import extract_query_filters, fetch_candidates_structured, fetch_candidate_document_ids

filters = extract_query_filters("factures bouygues 2024")
assert "year" in filters and "doc_type" in filters

result = fetch_candidates_structured(filters, None)
assert result is None  # db_path=None → None → fallback T021

result2 = fetch_candidate_document_ids("factures bouygues 2024", None)
assert result2 is None  # T021 fallback → None → pipeline listing inchangé
print("Non-régression OK")
```

*Dépendances : étapes 1, 2, 3 et 4*

---

## Contraintes

- `sqlite3`, `re`, `unicodedata` uniquement — pas de dépendances externes
- Lecture seule — aucun `INSERT`, `UPDATE`, `DELETE`
- Ne pas modifier le schéma SQLite
- Ne pas modifier `fetch_candidate_document_ids()` (T021 intact)
- Ne pas modifier `enrich_docs_from_sqlite()` (T018 intact)
- Ne pas modifier le mode rag ni les endpoints debug
- Requêtes paramétrées uniquement — pas d'interpolation de valeurs dans le SQL
- `KNOWN_EMITTERS` et `DOC_TYPES` définis comme constantes de module (extensibles)
- Si `filters = {}` → comportement T021 inchangé
- Toutes les exceptions SQLite catchées localement

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| Filtres AND trop stricts → faux négatifs (doc présent mais non trouvé par structured) | Modérée | Modéré | Fallback T021 LIKE déclenché si `set()` vide |
| `_KNOWN_EMITTERS` incomplet → émetteur non détecté | Modérée | Faible | Fallback T021 LIKE prend le relais ; liste extensible sans changement de logique |
| Normalisation accents incomplète → match manqué | Faible | Faible | Cas documenté, NFD + ASCII suffisant pour le français courant |
| Cascade structuré → T021 → aucun résultat | Faible | Nul | Pipeline listing Chroma inchangé (fallback final déjà en place) |
| Dérive vers logique complexe (plages de dates, scoring) | Faible | Élevé | Hors scope explicitement — filtre `AND` simple uniquement |

---

## Hors scope

- Parsing NLP ou LLM de la requête
- Filtres de dates complexes ou plages relatives
- Détection automatique d'émetteurs non listés
- Scoring ou ranking hybride
- FTS5 ou extension SQLite
- Optimisation (index, cache, pooling)
- Refonte du pipeline RAG
- Endpoint API dédié

---

## Critères d'acceptation

- [ ] `extract_query_filters()` expose les trois filtres `year`, `doc_type`, `emitter` — Python pur, sans SQLite
- [ ] `_DOC_TYPES` et `_KNOWN_EMITTERS` définis comme constantes de module extensibles
- [ ] `fetch_candidates_structured()` construit une requête AND dynamique avec paramètres `?` uniquement
- [ ] `db_path=None` ou `filters={}` → `None` retourné sans connexion tentée
- [ ] `set()` vide retourné si aucun document ne satisfait tous les filtres actifs
- [ ] Cascade dans `rag_api.py` : structuré → LIKE (T021) → aucun filtrage
- [ ] Si `filters = {}` → comportement listing identique à T021
- [ ] Si structured retourne `None` ou `set()` vide → T021 LIKE exécuté en fallback
- [ ] Mode rag, `/debug/retrieve`, `enrich_docs_from_sqlite` inchangés
- [ ] `tests/test_sqlite_reader.py` : 33 tests passent (20 T018+T021 + 13 T023)
- [ ] `import rag_api` réussit sans erreur
