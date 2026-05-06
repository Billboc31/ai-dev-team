# Plan T008 — Mise en conformité des métadonnées Chroma avec le contrat documentaire

## Objectif

Mettre 100 % des chunks de la collection `documents` en conformité avec le contrat minimal T006 (`document_id`, `source_type`, `file_name`, `chunk_index`) via :

1. une correction ciblée de `index_docs.py` (seul script non conforme en code)
2. une re-indexation intégrale de la collection Chroma

**Constat préalable décisif :**
`index_safe_into_existing_rag.py` (life-rag) contient **déjà** les champs `document_id` et `source_type` dans son bloc `metadatas` (lignes 248–263). L'écart détecté en T007 (0 % de conformité) est dû à des données indexées avec une version antérieure du script. Aucune modification de code n'est nécessaire côté life-rag.

---

## Clarification de périmètre

Le ticket exclut « rag-admin (lecture seule) » en tant qu'API consommatrice, et inclut explicitement « ingestion fichiers locaux (`index_docs.py`) ». `index_docs.py` est un indexeur — il est dans le dépôt rag-admin mais ne fait pas partie de l'API. Sa modification est dans le scope.

**Fichiers hors scope absolus :** `rag_api.py`, `ask_rag.py`, et tout fichier de l'API rag-admin.

---

## Fichiers à créer / modifier

| Fichier | Action | Raison |
|---|---|---|
| `index_docs.py` | Modifier — bloc `metadatas` uniquement | Manque `document_id`, `source_type`, `file_name` |
| `~/life-rag/scripts/index_safe_into_existing_rag.py` | **Aucune modification** | Déjà conforme en code |
| `~/rag-admin/index_state.json` | Réinitialiser (vider ou supprimer) | Forcer la re-indexation complète par `index_docs.py` |
| `~/life-rag/state/safe_to_documents_state.json` | Réinitialiser (vider ou supprimer) | Forcer la re-indexation complète par life-rag |
| `~/rag-admin/chroma_db` | Backup puis suppression de la collection | Re-indexation intégrale |

---

## Étapes

### Phase 1 — Préparation (lecture, aucune modification)

**Étape 1 — Confirmer l'état du code life-rag**

Lire le bloc `metadatas` de `~/life-rag/scripts/index_safe_into_existing_rag.py` (autour de la ligne 248).

Vérifier que les champs suivants sont présents et non vides :
- `"document_id": document_id`
- `"source_type": "gmail_attachment"`
- `"file_name": file_path.name`
- `"chunk_index": i`

Résultat attendu : aucune modification nécessaire — passer directement à l'étape 2.

Si un champ manque : le noter explicitement avant de continuer. Ne pas l'ajouter sans avoir réévalué le scope.

*Dépendances : aucune*

---

**Étape 2 — Confirmer que `data/` et les sources life-rag sont disponibles**

Vérifier l'existence et la non-vacuité de :
- `~/rag-admin/data/` — fichiers locaux pour `index_docs.py`
- `~/life-rag/safe/` — attachments Gmail pour life-rag
- `~/admin-assistant/vault/metadata/` — fichiers JSON de métadonnées life-rag

**Ne pas passer aux étapes suivantes si une de ces sources est absente ou vide.** La suppression de la collection Chroma serait irréversible sans backup.

*Dépendances : aucune*

---

### Phase 2 — Modification de code (`index_docs.py` uniquement)

**Étape 3 — Ajouter le calcul de `document_id` dans `index_docs.py`**

Dans la boucle principale (`main()`), juste avant la boucle de chunking (`chunks = chunk_text(text)`), ajouter :

```python
document_id = hashlib.sha256(path.read_bytes()).hexdigest()
```

Justification du choix des raw bytes :
- SHA256 des bytes bruts du fichier est stable indépendamment de l'extraction de texte (OCR, parsing PDF)
- Cohérent avec `resolve_document_id()` dans life-rag (même algorithme, même type d'input)
- `hashlib` est déjà importé dans `index_docs.py` (ligne 5)

Ne pas utiliser `hash_text(text)` (SHA256 du texte extrait) : ce hash varie si la librairie d'extraction change.

*Dépendances : aucune*

---

**Étape 4 — Enrichir le bloc `metadatas` dans `index_docs.py`**

Modifier le bloc `metadatas=[{...}]` du `collection.upsert()` (autour de la ligne 128) pour ajouter trois champs :

```python
metadatas=[{
    "source": str(path),       # conserver — inchangé
    "chunk_index": i,          # conserver — inchangé
    "document_id": document_id, # AJOUT
    "source_type": "local_file", # AJOUT
    "file_name": path.name,    # AJOUT
}],
```

Contraintes strictes :
- Conserver les champs `source` et `chunk_index` existants
- Ne pas modifier le chunking, l'embedding, le state management, ni la logique de hash
- Ne modifier que ces trois lignes dans le bloc `metadatas`

*Dépendances : étape 3*

---

### Phase 3 — Re-indexation intégrale

**Étape 5 — Sauvegarder la collection Chroma**

```bash
cp -r ~/rag-admin/chroma_db ~/rag-admin/chroma_db_backup_$(date +%Y%m%d)
```

Cette copie doit exister et être vérifiable **avant** toute suppression.
Ne pas supprimer ce backup avant que la validation (étape 9) soit confirmée.

*Dépendances : étapes 3 et 4 terminées et validées (lire le code modifié avant de continuer)*

---

**Étape 6 — Réinitialiser les fichiers d'état**

```bash
echo "{}" > ~/rag-admin/index_state.json
echo "{}" > ~/life-rag/state/safe_to_documents_state.json
```

Objectif : forcer chaque script à traiter tous les fichiers comme nouveaux.
Sans cette réinitialisation, les scripts skiperaient les fichiers déjà connus.

*Dépendances : étape 5*

---

**Étape 7 — Supprimer la collection Chroma existante**

Via Python (script jetable) :

```python
import chromadb
client = chromadb.PersistentClient(path=str(Path.home() / "rag-admin" / "chroma_db"))
client.delete_collection("documents")
```

La collection sera recréée automatiquement au premier `get_or_create_collection()` dans chaque script.

*Dépendances : étape 6*

---

**Étape 8 — Ré-indexer avec `index_safe_into_existing_rag.py` (life-rag)**

```bash
cd ~/life-rag && python scripts/index_safe_into_existing_rag.py
```

Prérequis vérifiés à l'étape 2 : `safe/` et `vault/metadata/` disponibles.

Points d'attention :
- L'opération peut prendre plusieurs dizaines de minutes (23 000+ chunks, embedding Ollama par chunk)
- Ne pas interrompre avant la fin
- Ne pas lancer `index_docs.py` en parallèle (risque de lock Chroma)

*Dépendances : étape 7*

---

**Étape 9 — Ré-indexer avec `index_docs.py` (fichiers locaux)**

```bash
cd ~/rag-admin && python index_docs.py
```

Attendre la fin complète de l'étape 8 avant de lancer.

*Dépendances : étape 8 terminée*

---

### Phase 4 — Validation

**Étape 10 — Vérifier la conformité de la collection**

Exécuter un script d'inspection en lecture seule (script temporaire, non conservé) pour mesurer :

- Nombre total de chunks
- % de chunks avec `document_id` présent et non vide → attendu : 100 %
- % de chunks avec `source_type` présent et non vide → attendu : 100 %
- % de chunks avec `file_name` présent et non vide → attendu : 100 %
- % de chunks avec `chunk_index` présent → attendu : 100 %
- Nombre de chunks sans aucun champ de regroupement (fallback niveau 8) → attendu : 0
- Valeurs distinctes de `source_type` → attendu : `"gmail_attachment"` et `"local_file"` uniquement

Si un critère n'est pas satisfait → ne pas supprimer le backup, analyser avant de décider.

*Dépendances : étapes 8 et 9*

---

## Contraintes

- Ne modifier que le bloc `metadatas` de `index_docs.py` — ne pas toucher au chunking, à l'embedding, au state management
- Ne pas modifier `index_safe_into_existing_rag.py` (code déjà conforme)
- Ne pas modifier `rag_api.py`, `ask_rag.py` ni aucun fichier de l'API rag-admin
- La re-indexation est tout-ou-rien : pas de migration partielle
- Chaque étape de la phase 3 est séquentielle — pas de parallélisme entre les deux scripts d'indexation
- Le backup de la collection doit exister avant toute suppression

---

## Risques

| Risque | Probabilité | Impact | Atténuation |
|---|---|---|---|
| Échec de la re-indexation life-rag (interruption, erreur Ollama) | Modéré | Élevé — collection vide | Backup étape 5 — restaurer si échec |
| Sources manquantes (`safe/`, `vault/metadata/`) | Faible | Élevé — re-indexation impossible | Vérification obligatoire étape 2 |
| Durée excessive (23 000+ embeddings) | Élevé | Faible — juste du temps | Prévoir exécution sans interruption |
| Conflit de lock Chroma si les deux scripts tournent simultanément | Certain | Modéré — erreurs d'écriture | Ne jamais lancer en parallèle |
| `document_id` différent entre ancienne et nouvelle indexation | Certain | Faible — voulu et attendu | Aucune — les anciens chunks sont remplacés |

---

## Hors scope

- Modification de `build_doc_key()` ou de toute logique rag-admin
- Ajout de `file_path` aux métadonnées (champ recommandé T006 — pas un critère T008)
- Résolution de l'incohérence `message_id` vs `gmail_message_id` (documentée T007 — ticket futur)
- Résolution de l'incohérence `sha256` vs `attachment_sha256` (documentée T007 — ticket futur)
- Migration douce (coexistence anciens/nouveaux chunks) — explicitement interdite par le ticket
- Ajout de champs recommandés (`date`, `subject`, `from`) dans `index_docs.py` — hors critères T008

---

## Critères d'acceptation

Conformes au ticket :

- [ ] 100 % des chunks contiennent `document_id` (présent et non vide)
- [ ] 100 % des chunks contiennent `source_type` (présent et non vide)
- [ ] 100 % des chunks contiennent `file_name` (présent et non vide)
- [ ] 100 % des chunks contiennent `chunk_index` (présent)
- [ ] Aucun chunk ne produit un regroupement en fallback textuel (niveau 8) dans `build_doc_key()`
- [ ] Les métadonnées sont homogènes entre les sources Gmail (`source_type = "gmail_attachment"`) et les fichiers locaux (`source_type = "local_file"`)
- [ ] Aucune modification de `rag_api.py` ou de tout autre fichier de l'API rag-admin
