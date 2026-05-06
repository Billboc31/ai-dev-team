# Plan - T024

## Objectif

Enrichir le `debug_payload` du chemin listing dans `rag_api.py` avec un bloc `"prefilter"` qui retrace la cascade de préfiltrage SQLite (T023 structuré → T021 LIKE → fallback complet), sans modifier aucune logique métier.

---

## Fichiers à créer/modifier

| Fichier | Nature |
|---|---|
| `rag_api.py` | Modification — ajout de variables de tracking + injection `debug_payload["prefilter"]` |

Aucun autre fichier n'est à toucher.

---

## Étapes

### Étape 1 — Identifier les points de capture dans la cascade listing

Repérer dans `rag_api.py` (autour de la ligne 942) les 5 moments clés à capturer :

- `len(all_docs)` **avant** tout filtrage → `aggregated_before_filter`
- résultat de `fetch_candidates_structured` → `structured_candidate_count`
- résultat de `fetch_candidate_document_ids` → `like_candidate_count`
- quelle branche a produit les `candidate_ids` → `strategy_used`
- `len(all_docs)` **après** filtrage → `aggregated_after_filter`
- motif d'absence de filtrage, si applicable → `fallback_reason`

---

### Étape 2 — Déclarer les variables de tracking locales

Juste après `all_docs = aggregate_by_document(retrieved_chunks)`, déclarer avec des valeurs par défaut :

```python
_aggregated_before = len(all_docs)
_structured_count: int | None = None
_like_count: int | None = None
_strategy_used = "none"
_candidate_source: str | None = None
_fallback_reason: str | None = None
```

Ces variables restent purement locales et ne modifient aucun flux existant.

---

### Étape 3 — Mettre à jour les variables au fil de la cascade

Sans toucher à la logique de filtrage, intercaler des affectations de tracking :

**Branche filtres structurés (T023) :**
```
après fetch_candidates_structured  →  _structured_count = len(candidate_ids) si non-None
si empty set + fallback            →  _fallback_reason = "structured_empty"
```

**Branche LIKE (T021) :**
```
quand fetch_candidate_document_ids est appelée  →  _like_count = len(résultat) si non-None
```

**Après le bloc `if candidate_ids:` :**
```
si filtrage appliqué avec recoupement non vide  →  _strategy_used = "structured" ou "like"
si candidate_ids mais aucun recoupement Chroma  →  _strategy_used = "none"
                                                     _fallback_reason = "no_chroma_overlap"
si candidate_ids est None ou vide               →  _strategy_used = "none"
                                                     _fallback_reason (déjà assigné ou "no_candidates")
```

La logique pour distinguer "structured" de "like" repose sur le fait que `_structured_count` est non-`None` et que `candidate_ids` est non-vide avant le filtre.

---

### Étape 4 — Capturer `aggregated_after_filter`

Après le bloc de filtrage (`if candidate_ids:`) et avant `total_found_docs = len(all_docs)`, lire :

```python
_aggregated_after = len(all_docs)
```

---

### Étape 5 — Injecter `debug_payload["prefilter"]`

Après la capture de `_aggregated_after`, avant la ligne `total_found_docs = len(all_docs)` :

```python
debug_payload["prefilter"] = {
    "structured_filters": filters,
    "structured_candidate_count": _structured_count,
    "like_candidate_count": _like_count,
    "strategy_used": _strategy_used,
    "aggregated_before_filter": _aggregated_before,
    "aggregated_after_filter": _aggregated_after,
    "fallback_reason": _fallback_reason,
}
```

`filters` est un `dict[str, str]` — JSON-sérialisable directement.

---

## Contraintes

- Aucune modification de la logique de préfiltrage (T021, T023)
- Aucune modification de `sqlite_reader.py`
- Aucune modification du mode `rag`
- Aucun endpoint debug supplémentaire
- Aucune dépendance externe ajoutée
- Diff minimal : uniquement des affectations de variables locales + 1 dict injecté dans `debug_payload`
- Toutes les valeurs du bloc `"prefilter"` doivent être JSON-sérialisables nativement

---

## Risques

| Risque | Probabilité | Mitigation |
|---|---|---|
| `filters` contient une valeur non JSON-sérialisable | Faible — `filters` est `dict[str, str]` | Vérifier le type de retour de `extract_query_filters` |
| Confusion entre `strategy_used="none"` et absence totale de SQLite | Modérée | Documenter via `fallback_reason` les cas distincts |
| Les variables de tracking obscurcissent la lecture de la cascade | Faible | Nommer avec préfixe `_`, regrouper l'injection après la cascade |

---

## Hors scope

- Modification du comportement de filtrage
- Modification des requêtes SQLite
- Ajout de tests (le bloc est purement déclaratif et n'introduit pas de logique métier)
- Modification de la webapp ou des endpoints existants
- Modification du mode `rag` ou des endpoints debug

---

## Critères d'acceptation

- `debug_payload["prefilter"]` est présent dans chaque réponse du chemin listing
- Les 7 champs du ticket sont renseignés dans le bloc `"prefilter"`
- `strategy_used` vaut `"structured"` uniquement si les candidats structurés ont effectivement réduit `all_docs`
- `strategy_used` vaut `"like"` uniquement si le LIKE T021 a effectivement réduit `all_docs`
- `strategy_used` vaut `"none"` dans tous les autres cas (fallback complet)
- `fallback_reason` est `None` quand un filtrage a été appliqué avec succès
- Aucun comportement fonctionnel modifié (résultats identiques avant/après)
- `rag_api.py` importable sans erreur
- Aucune régression sur les tests existants
