# Plan - T028

## Objectif

Ajouter un endpoint `POST /documents/search` dans `rag_api.py` qui expose `search_documents`
directement, sans LLM, sans Chroma, sans modification du comportement existant.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `rag_api.py` | **Modifier** — ajouter modèle Pydantic + endpoint |
| `tests/test_documents_search_endpoint.py` | **Créer** — tests API du nouvel endpoint |

`document_search/`, `document_reader/`, `sqlite_reader.py`, `/v1/chat/completions` : hors périmètre.

---

## Étapes

### Étape 1 — Ajouter le modèle Pydantic `DocumentSearchRequest`

Dans la section `# Models` de `rag_api.py` (après `ChatCompletionRequest`, ligne ~115),
ajouter :

```python
class DocumentSearchRequest(BaseModel):
    query: str
    limit: Optional[int] = 50
```

**Pourquoi `Optional[int]`** : cohérent avec le style existant du fichier (`Optional[float]`,
`Optional[int]`). Permet `"limit": null` en JSON pour obtenir `limit=None`, ce qui active le
comportement "pas de troncature" de `search_documents`.

**`query: str` sans `Optional`** : FastAPI retourne automatiquement 422 si le champ est absent.
Ce comportement couvre partiellement le critère "query manquant". La validation explicite
(query vide) est gérée dans le handler.

---

### Étape 2 — Ajouter la section `# Documents` et l'endpoint

Ajouter **entre** `debug_retrieve` et `# Startup validation` un nouveau bloc :

```
# ============================================================
# Documents
# ============================================================
```

Suivi de l'endpoint `POST /documents/search` :

**Logique du handler :**

1. Extraire et normaliser `query` (`.strip()`)
2. Si `query` vide après strip → `raise HTTPException(status_code=400, detail="Missing query")`
3. Appeler `search_documents(query, SQLITE_DB_PATH, limit=req.limit)`
4. Retourner le dict résultat tel quel (6 champs)

**Format de réponse** — retour direct du dict de `search_documents` :
```json
{
  "query": "...",
  "filters": {...},
  "strategy_used": "structured" | "like" | "none",
  "document_ids": [...],
  "candidate_count": 12,
  "fallback_reason": null | "structured_empty"
}
```

**Import** : `search_documents` est déjà importé dans `rag_api.py` depuis T027.
Aucun nouvel import nécessaire.

**`SQLITE_DB_PATH`** : variable module déjà définie (ligne 66). Utilisée telle quelle.
Si `None`, `search_documents` retourne normalement `strategy_used="none"`, `document_ids=[]`.

**Type de retour** : `Dict[str, Any]` — cohérent avec le reste des endpoints.

---

### Étape 3 — Gestion du `limit`

Le ticket expose trois cas :

| Valeur JSON `limit` | Interprétation | Appel |
|---|---|---|
| Absent (non fourni) | `Optional[int] = 50` → `50` | `limit=50` |
| `50` (explicite) | Entier | `limit=50` |
| `null` | Python `None` | `limit=None` → pas de troncature |
| Entier positif quelconque | Transmis tel quel | `limit=N` |

Aucune validation supplémentaire de `limit` n'est requise à ce stade (pas de pagination
avancée).

---

### Étape 4 — Créer `tests/test_documents_search_endpoint.py`

#### Contrainte de testabilité

`rag_api.py` initialise Chroma au niveau module (lignes 96–97). Pour tester l'endpoint
sans Chroma actif, deux patches sont nécessaires au setup :

```python
from unittest.mock import MagicMock, patch

with patch("chromadb.PersistentClient") as mock_chroma:
    mock_chroma.return_value.get_collection.return_value = MagicMock()
    import rag_api
    from fastapi.testclient import TestClient
    client = TestClient(rag_api.app)
```

En pratique, utiliser un `@pytest.fixture(scope="module")` pour effectuer ce patch une fois
par suite de tests.

`SQLITE_DB_PATH` peut rester `None` (état par défaut sans variable d'env) — `search_documents`
gère ce cas proprement (retourne `strategy_used="none"`, `document_ids=[]`). Aucune base
SQLite réelle n'est nécessaire pour les tests de l'endpoint.

#### Tests à créer (minimum 5)

| # | Nom | Cas | Assertion |
|---|---|---|---|
| 1 | `test_query_manquant` | Body `{}` sans `query` | HTTP 422 (Pydantic) |
| 2 | `test_query_vide` | `{"query": ""}` | HTTP 400 `Missing query` |
| 3 | `test_query_vide_espaces` | `{"query": "   "}` | HTTP 400 `Missing query` |
| 4 | `test_reponse_six_champs` | Query valide, `SQLITE_DB_PATH=None` | HTTP 200, les 6 champs présents |
| 5 | `test_document_ids_toujours_liste` | Query valide, `SQLITE_DB_PATH=None` | `document_ids` est une liste |
| 6 | `test_limit_defaut` | Body sans `limit` | `candidate_count == 0`, pas d'erreur |
| 7 | `test_limit_null` | `{"query": "...", "limit": null}` | HTTP 200 sans erreur |

---

### Étape 5 — Vérifications finales

```bash
# Nouveau test endpoint (≥7 tests)
python -m pytest tests/test_documents_search_endpoint.py -v

# Non-régression rag-admin
python -m pytest tests/test_sqlite_reader.py tests/test_build_doc_key.py -v

# Non-régression document_search
cd ../doc-platform && python -m pytest packages/core/document_search/tests/ -v
```

---

## Contraintes

- `search_documents` déjà importé — aucun nouvel import
- `SQLITE_DB_PATH` déjà disponible — aucune nouvelle variable
- Aucun appel Chroma, LLM, RAG dans l'endpoint
- Aucune modification de `/v1/chat/completions` ni du reste de `rag_api.py`
- Diff minimal : une `BaseModel` + un endpoint + un fichier de tests

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| Import de `rag_api` en test échoue à cause du Chroma module-level | Réel | Patch `chromadb.PersistentClient` avant import (étape 4) |
| `limit=null` JSON interprété comme `limit=None` Python — appel `search_documents(limit=None)` retourne tous les ids | Voulu | Comportement documenté, T027b l'a prévu |
| `query: str` dans la BaseModel accepte une string vide `""` sans erreur Pydantic | Normal | Validation explicite `.strip()` + HTTPException dans le handler |
| Conflit de noms de variables avec le reste du module | Nul | `DocumentSearchRequest` est un nom non-utilisé |

---

## Hors scope

- Webapp
- Authentification
- Pagination avancée (offset, curseurs)
- Ranking sémantique ou scoring
- Chroma, LLM, ingestion
- Modification de `document_search`, `document_reader`, `sqlite_reader.py`
- Nouveau schéma SQLite
- Refactor de `rag_api.py`

---

## Critères d'acceptation

- `POST /documents/search` existe et répond
- Appelle `search_documents(query, SQLITE_DB_PATH, limit=req.limit)`
- Retourne exactement les 6 champs de `search_documents`
- `query` absent → 422 ; `query` vide → 400
- `limit` optionnel, défaut 50, `null` accepté
- `document_ids` toujours une liste dans la réponse
- Aucun contenu documentaire (texte de chunk, métadonnée Chroma) dans la réponse
- `/v1/chat/completions` : comportement inchangé
- Tests `test_documents_search_endpoint.py` : ≥7/7 ✓
- Tests `test_sqlite_reader.py` + `test_build_doc_key.py` : 46/46 ✓
- Tests `document_search` : 15/15 ✓
