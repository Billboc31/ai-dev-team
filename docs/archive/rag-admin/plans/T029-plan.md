# Plan - T029

## Objectif

Ajouter l'endpoint `GET /documents/{document_id}` dans `rag_api.py` qui retourne le détail
d'un document (table `documents` + table `sources`) via `document_reader`, sans LLM, sans Chroma.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `rag_api.py` | **Modifier** — import + endpoint dans la section existante `# Documents` |
| `tests/test_documents_search_endpoint.py` | **Modifier** — ajouter les tests du nouvel endpoint |

`document_search/`, `document_reader/`, `sqlite_reader.py`, `/v1/chat/completions`, `/documents/search` :
hors périmètre.

---

## Étapes

### Étape 1 — Étendre l'import `sqlite_reader` dans `rag_api.py`

`fetch_document` et `fetch_sources` sont déjà re-exportés par `sqlite_reader.py` (présents
dans son `__all__`). Ils ne sont pas encore importés dans `rag_api.py`.

Modifier le bloc import `sqlite_reader` (lignes 18–24) pour ajouter les deux fonctions dans
les deux branches try/except :

```
from sqlite_reader import enrich_docs_from_sqlite, fetch_document, fetch_sources
```

Aucun nouveau fichier, aucune nouvelle dépendance.

---

### Étape 2 — Ajouter l'endpoint dans la section `# Documents`

L'endpoint s'ajoute **après** `documents_search` (ligne 1114), toujours dans la section
`# Documents` existante, avant `# Startup validation`.

**Route** : `GET /documents/{document_id}`

**Path parameter** : `document_id: str` — FastAPI l'injecte automatiquement.

**Logique du handler :**

1. Appeler `fetch_document(document_id, SQLITE_DB_PATH)`
2. Si résultat `None` → `raise HTTPException(status_code=404, detail="Document not found")`
3. Appeler `fetch_sources(document_id, SQLITE_DB_PATH)`
4. Retourner `{"document": <dict>, "sources": <list>}`

**Champs retournés par `fetch_document`** (colonnes SQLite) :
`id`, `title`, `file_name`, `primary_source_type`, `status`, `indexed_at`

**Champs retournés par `fetch_sources`** (colonnes SQLite) :
`document_id`, `source_type`, `uri`, `subject`, `sender`, `fetched_at`, `thread_id`, `mime_type`

Ces champs correspondent exactement au format attendu par le ticket.

**Pas de nouveau modèle Pydantic** : le path parameter est un `str` brut, le retour est un
`Dict[str, Any]` — cohérent avec les autres endpoints.

**Sécurité** : `fetch_document` ne retourne pas de chemin NAS (pas de colonne `file_path`
dans la table `documents`). `fetch_sources` retourne `uri` (chemin IMAP, pas NAS).
Aucune donnée supplémentaire à masquer à ce stade.

---

### Étape 3 — Ajouter les tests dans `test_documents_search_endpoint.py`

Les tests du nouvel endpoint s'ajoutent dans le fichier de tests existant T028.
La fixture `client` (scope="module") est partagée : aucun nouveau fichier.

#### Stratégie de test

`SQLITE_DB_PATH=None` en test → `fetch_document(id, None)` retourne `None` → 404 automatique.
Pour tester le cas 200, patcher `rag_api.fetch_document` et `rag_api.fetch_sources` avec des
valeurs canned (`unittest.mock.patch`).

#### Tests à créer (minimum 5)

| # | Nom | Cas | Assertion |
|---|---|---|---|
| 1 | `test_document_not_found` | `GET /documents/id_inconnu` (SQLITE_DB_PATH=None) | HTTP 404 |
| 2 | `test_document_found_structure` | `fetch_document` retourne un dict mocké | HTTP 200, clés `document` et `sources` présentes |
| 3 | `test_document_champs` | dict mocké avec les 6 colonnes | Champs attendus dans `response["document"]` |
| 4 | `test_sources_est_liste` | `fetch_sources` retourne une liste mockée | `sources` est une liste |
| 5 | `test_sources_vides` | `fetch_sources` retourne `[]` | HTTP 200, `sources == []` |

**Pattern de mock recommandé pour les tests 2–5 :**
```python
with patch("rag_api.fetch_document", return_value={...}), \
     patch("rag_api.fetch_sources", return_value=[...]):
    resp = client.get("/documents/doc_abc")
```

---

### Étape 4 — Vérifications finales

```bash
# Nouveau test endpoint (≥5 tests nouveaux)
python -m pytest tests/test_documents_search_endpoint.py -v

# Non-régression rag-admin existants
python -m pytest tests/test_sqlite_reader.py tests/test_build_doc_key.py -v

# Non-régression document_search
cd ../doc-platform && python -m pytest packages/core/document_search/tests/ -v
```

---

## Contraintes

- `fetch_document` et `fetch_sources` déjà disponibles via `sqlite_reader` — import uniquement
- `SQLITE_DB_PATH` module-level déjà défini — aucune nouvelle variable
- Pas d'appel Chroma, LLM, cascade SQLite
- Aucune modification de `/v1/chat/completions`, `/documents/search`
- Diff minimal : ajout dans deux imports + un endpoint + tests

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| `fetch_document` retourne `None` quand `SQLITE_DB_PATH=None` — 404 systématique en test sans mock | Attendu | Mocker `rag_api.fetch_document` pour le cas 200 (étape 3) |
| `document_id` avec caractères spéciaux dans l'URL (slashes, espaces) | Faible | FastAPI gère l'URL encoding par défaut ; pas de SQL injection possible (paramètre SQLite `?`) |
| `uri` dans `sources` peut contenir un chemin IMAP ou local | Faible | Le ticket autorise ce qui est déjà stocké en SQLite ; pas de chemin NAS à ce stade |
| Conflit de nom `fetch_document` / `fetch_sources` avec d'autres noms du module | Nul | Noms non utilisés dans `rag_api.py` actuellement |

---

## Hors scope

- Webapp
- Authentification
- Pagination
- Téléchargement de fichier / ouverture NAS
- Chroma, LLM, ingestion
- Modification de `document_reader`, `document_search`, `sqlite_reader.py`
- Nouveau schéma SQLite
- Retour de contenu de chunk complet
- Refactor de `rag_api.py`

---

## Critères d'acceptation

- `GET /documents/{document_id}` existe et répond
- Appelle `fetch_document(document_id, SQLITE_DB_PATH)` et `fetch_sources(document_id, SQLITE_DB_PATH)`
- Document trouvé → HTTP 200, `{"document": {...}, "sources": [...]}`
- Document absent → HTTP 404
- Aucun appel Chroma ou LLM dans l'endpoint
- Aucun chunk Chroma retourné dans la réponse
- `/documents/search` et `/v1/chat/completions` : comportement inchangé
- Tests `test_documents_search_endpoint.py` : 14/14+ ✓ (9 T028 + ≥5 T029)
- Tests `test_sqlite_reader.py` + `test_build_doc_key.py` : 46/46 ✓
- Tests `document_search` : 15/15 ✓
