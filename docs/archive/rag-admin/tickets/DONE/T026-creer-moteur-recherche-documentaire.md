# T026 — Créer le moteur de recherche documentaire structuré dans packages/core

## Contexte

T025 a extrait la lecture SQLite générique de `rag-admin` vers :

doc-platform/packages/core/document_reader/

Le système dispose maintenant d’une couche core capable de lire et filtrer les documents depuis SQLite.

Cependant, il manque encore une brique produit essentielle :

- transformer une requête utilisateur en recherche documentaire structurée
- appliquer des filtres SQLite déterministes
- produire une liste de documents candidats exploitable
- préparer la future API / webapp / RAG

Aujourd’hui, `rag-admin` utilise encore directement des fonctions bas niveau comme :

- `extract_query_filters`
- `fetch_candidate_document_ids`
- `fetch_candidates_structured`

Il faut créer une couche de recherche documentaire plus claire dans `packages/core`.

---

## Objectif

Créer un module de recherche documentaire structuré dans :

doc-platform/packages/core/document_search/

Ce module doit orchestrer les fonctions existantes de `document_reader` pour produire un résultat de recherche exploitable par :

- rag-admin
- future API REST
- future webapp
- futurs agents IA

Le moteur doit rester simple, déterministe et sans LLM.

---

## Périmètre

### Inclus

- créer `packages/core/document_search/`
- ajouter une fonction principale de recherche documentaire
- utiliser SQLite via `document_reader`
- utiliser les filtres structurés existants
- retourner un résultat structuré
- ajouter des tests unitaires
- ne pas modifier le comportement actuel de `rag-admin`

### Exclus

- modification de Chroma
- modification du LLM
- modification de l’ingestion
- modification du schéma SQLite
- ranking sémantique
- embeddings
- API REST
- webapp
- refactor global de `rag-admin`

---

## Travail attendu

Créer une structure proche de :

packages/core/document_search/
  __init__.py
  search.py
  models.py
  tests/
    __init__.py
    test_search.py

La fonction principale attendue peut être :

search_documents(query, db_path, limit=50)

Elle doit :

1. extraire les filtres structurés via `extract_query_filters`
2. tenter une recherche structurée via `fetch_candidates_structured`
3. fallback sur `fetch_candidate_document_ids`
4. retourner un résultat structuré contenant :
   - query
   - filters
   - strategy_used
   - document_ids
   - candidate_count
   - fallback_reason

Exemple de retour attendu :

```python
{
    "query": query,
    "filters": filters,
    "strategy_used": "structured",
    "document_ids": [...],
    "candidate_count": 12,
    "fallback_reason": None,
}

---

### Contraintes
aucun LLM
aucun Chroma
aucun changement SQL non nécessaire
aucune modification de rag_api.py
aucun changement de comportement fonctionnel existant
utiliser les fonctions déjà extraites dans document_reader
rester simple
pas d’abstraction prématurée
résultat facilement exploitable par une API future
Critères d’acceptation

Le ticket est terminé si :

packages/core/document_search/ existe
search_documents fonctionne avec filtres structurés
search_documents fallback correctement sur LIKE/T021
le résultat est structuré et testable
les tests unitaires passent
rag-admin n’est pas cassé
aucun comportement RAG existant n’est modifié
la brique peut être réutilisée plus tard par API/webapp