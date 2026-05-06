# T021 — Ajouter un préfiltrage SQLite / Python avant enrichissement RAG

## Contexte

Le système documentaire dispose maintenant des briques suivantes :

- T018 : `rag-admin` peut lire SQLite pour enrichir les résultats RAG
- T019 : l'ingestion alimente réellement SQLite
- T020 : le pipeline d'ingestion est configurable pour les runs de dev

À ce stade :
- Chroma contient les chunks vectorisés
- SQLite contient les entités documentaires structurées
- `rag-admin` sait enrichir les documents agrégés avec les métadonnées SQLite

Cependant, le pipeline de recherche reste encore majoritairement piloté par la recherche vectorielle Chroma.

Cela limite la précision sur des requêtes où une partie du travail devrait être faite de manière déterministe :
- filtrage par type de source
- filtrage simple par mots-clés documentaires
- présélection de documents avant enrichissement RAG
- réduction du bruit avant appel LLM

---

## Objectif

Ajouter dans `rag-admin` une première couche de préfiltrage SQLite / Python avant enrichissement RAG, afin de réduire le bruit remonté par Chroma et de mieux exploiter la base documentaire structurée.

Le but n'est pas de remplacer Chroma, mais de faire un premier filtrage logique avant la génération de réponse.

---

## Périmètre

### Inclus

- lecture SQLite dans `rag-admin` pour présélectionner des documents
- filtres simples pilotés par Python / SQLite
- recherche simple sur des champs structurés (`title`, `file_name`, `subject`, `sender`)
- récupération d'une liste de `document_id` candidats
- limitation du scope Chroma aux documents présélectionnés si possible
- fallback propre si SQLite n'est pas disponible
- implémentation simple et lisible

### Exclus

- remplacement complet de Chroma
- moteur de recherche SQL avancé
- filtres complexes de date/intervalles
- ranking avancé
- API documentaire séparée
- webapp
- refonte du pipeline RAG complet
- optimisations de performance poussées

---

## Travail attendu

- ajouter une couche de préfiltrage documentaire dans `rag-admin`
- interroger SQLite avec une logique simple et déterministe
- sélectionner des `document_id` candidats à partir de la requête utilisateur
- utiliser cette présélection pour réduire le bruit du pipeline listing
- garder un fallback complet si SQLite est absent ou ne remonte rien
- conserver le pipeline RAG existant fonctionnel

---

## Contraintes

- utiliser uniquement `sqlite3`
- aucune dépendance externe
- ne pas modifier le schéma SQLite
- ne pas casser le pipeline Chroma existant
- ne pas modifier l'ingestion
- diff minimal
- simplicité maximale
- Python / SQL avant LLM
- SQLite = source de vérité structurée

---

## Critères de validation

- `rag-admin` peut produire une liste de `document_id` candidats via SQLite
- le préfiltrage repose sur une logique déterministe simple
- le pipeline listing utilise cette présélection si elle existe
- si SQLite est absent ou ne renvoie rien, le pipeline existant continue de fonctionner
- le bruit est réduit sur les requêtes simples de type listing documentaire
- aucune régression majeure n'est introduite

---

## Risques

- faux négatifs si le préfiltrage est trop strict
- complexification excessive du pipeline si le scope dérive
- incohérence entre documents SQLite et chunks Chroma
- mélange entre logique documentaire et logique sémantique

---

## Hors scope

- date parsing avancé
- filtres multi-critères complexes
- recherche plein texte avancée SQLite
- scoring hybride complexe
- endpoint API dédié
- refonte du mode `rag`
- UI ou webapp