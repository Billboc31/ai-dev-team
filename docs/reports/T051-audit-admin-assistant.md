# Rapport d’audit — admin-assistant → doc-platform (Gmail)

**Ticket :** T052 (exécution) — rapport nommé selon référence T051.  
**Plan d’exécution :** `plans/T052-plan.md`  
**Date d’audit :** 2026-05-03 (UTC)  
**Environnement :** poste de travail local ; chemins génériques `~/admin-assistant`, `~/life-rag/safe`, `~/doc-platform/runtime/documents.db`.  
**Méthode d’échantillonnage :** graine **`seed = 42`** (`random.seed(42)`), Python 3 ; échantillon de **40** fichiers JSON sur 5445 pour l’analyse de clés (reproductible).  
**Contraintes respectées :** aucune modification de code doc-platform ni admin-assistant ; aucune écriture SQLite/Chroma ; aucun token ni PII collé dans ce document.

---

## 1. Architecture admin-assistant

| Élément | Constat |
|---------|---------|
| Dépôt | `~/admin-assistant` (projet Python autonome, hors monorepo doc-platform). |
| Point d’entrée | `main.py` — charge `config.yaml`, initialise le logger, instancie `GmailFetcher`, appelle `run()`. |
| Cœur métier | `gmail_fetch.py` — classe `GmailFetcher` : OAuth2, liste messages Gmail, pagination, filtrage extensions, téléchargement PJ, dédup SHA-256, écriture vault. |
| Utilitaires | `utils.py` — I/O JSON, hash SHA-256, `safe_filename`, etc. |
| Configuration | `config.yaml` — scopes, query Gmail, extensions autorisées, chemins `vault/`. |
| Documentation interne | `docs/architecture-current.md`, `docs/handoff.md`, `docs/ai/global-context.md` — alignés avec le code observé. |
| Vault | `vault/inbox_raw/` (binaires), `vault/metadata/*.json` (métadonnées par PJ), `vault/duplicates/` (doublons hash), `vault/state/` (`checkpoint.json`, `downloaded_hashes.json`), `vault/logs/`. |

**Hors périmètre du code admin-assistant :** la copie / promotion des fichiers vers `~/life-rag/safe` n’apparaît pas dans `gmail_fetch.py` ; elle relève d’un **processus externe** (manuel, script séparé, ou outil d’indexation) à documenter côté exploitation si besoin de traçabilité bout-en-bout.

---

## 2. Flux Gmail détaillé *(observé dans le code + config)*

```text
[credentials.json] + [token.json] (OAuth2, hors git)
        │
        ▼
InstalledAppFlow / Credentials.from_authorized_user_file
        │
        ▼
build("gmail", "v1")  ──►  users.messages.list(userId=me, q=config.query, maxResults=100, pagination pageToken)
        │
        ▼
Pour chaque message_id (hors checkpoint "done") :
        │
        ├── users.messages.get(id, format="full")
        ├── extraction headers (Subject, From, To, Date, …)
        ├── flatten payload.parts → parts avec attachmentId
        ├── filtre extension (allowed_extensions) ; skip inline sans filename si config
        ├── users.messages.attachments.get → décodage base64 → octets
        ├── sha256(octets) ; safe_name = f"{message_id}__{safe_filename(filename)}"
        │
        ├── si hash déjà vu → vault/duplicates/ + .json dans duplicates
        └── sinon → vault/inbox_raw/{safe_name} + vault/metadata/{safe_name}.json + mise à jour downloaded_hashes.json
        │
        ▼
checkpoint.json : message_id ajouté à "done" après traitement message
```

| Paramètre | Valeur *(fichier `config.yaml`)* |
|-----------|-----------------------------------|
| Scope | `https://www.googleapis.com/auth/gmail.readonly` |
| Query | `has:attachment -in:chats` |
| Pagination | `max_results_per_page: 100` |
| API | Gmail REST v1 (`google-api-python-client`). |

---

## 3. Structure metadata JSON réelle

| Métrique | Valeur mesurée |
|----------|----------------|
| Fichiers `vault/metadata/*.json` | **5445** |
| Clés présentes dans **100 %** des 40 fichiers de l’échantillon *(seed=42)* | `message_id`, `thread_id`, `filename`, `safe_filename`, `sha256`, `mime_type`, `size_bytes`, `subject`, `from`, `date` |
| Clé `to` | Présente dans l’échantillon ; types `str` **ou** `null` (champs optionnels réels). |

**Écart / alignement T040 :** le backfill doc-platform attend les mêmes champs sémantiques (`subject`, `from`, `to`, `date`, `thread_id`, `message_id`, `sha256`, etc.) ; la structure observée **valide** l’hypothèse T040 pour le mapping `sources` / `documents`.

---

## 4. Analyse des données *(anonymisée)*

| Contrôle | Résultat |
|----------|----------|
| Échantillon JSON | **40** chemins tirés avec `seed=42` parmi 5445 ; analyse **uniquement** des noms de clés et types Python, **sans** reproduction des valeurs de `subject`, `from`, `to`, `filename` utilisateur. |
| Schéma d’exemple *(structure seule)* | Objet JSON racine à plat avec les 11 clés listées §3 ; toutes les valeurs scalaires traitées comme sensibles — **non** incluses dans ce rapport. |
| Corrélation `safe_filename` (stem JSON) ↔ fichier dans `~/life-rag/safe` | Fichiers metadata : **5445** stems uniques ; fichiers dans safe : **5418** ; intersection **5396** ; metadata sans fichier safe correspondant : **49** ; fichier safe sans JSON metadata : **22**. |
| Multi-PJ par message *(sous-échantillon 2000 JSON)* | **1526** `message_id` distincts ; **265** messages avec **>1** pièce jointe enregistrée dans cet échantillon — confirme le besoin d’un ordinal / clé composite côté modèle cible. |

---

## 5. Mapping vers SQLite cible *(format strict — obligatoire T053)*

| Champ source | Origine | Champ cible | Table cible | Transformation | Obligatoire |
|--------------|---------|-------------|-------------|----------------|-------------|
| `message_id` | metadata JSON | `id` | email_messages | identité (PK logique message) | oui |
| `thread_id` | metadata JSON | `thread_id` | email_messages | identité (FK vers email_threads.id) | oui |
| `subject` | metadata JSON | `subject` | email_messages | copie / troncature UX (ex. 512) | oui |
| `from` | metadata JSON | `from_header` | email_messages | copie texte en-tête (PII — chiffrement / masquage hors scope T052) | oui |
| `to` | metadata JSON | `to_header` | email_messages | nullable ; copie | non |
| `date` | metadata JSON | `sent_at` | email_messages | parse RFC5322 → ISO8601 UTC | oui |
| `message_id` | metadata JSON | `gmail_message_id` | email_attachments | identité (FK vers email_messages.id) | oui |
| *(ordinal)* | dérivé ordre PJ par message | `attachment_ordinal` | email_attachments | entier 0..N-1 stable (tri par `safe_filename` ou ordre d’écriture historique à figer T053) | oui |
| `filename` | metadata JSON | `original_filename` | email_attachments | copie | oui |
| `mime_type` | metadata JSON | `mime_type` | email_attachments | copie | oui |
| `size_bytes` | metadata JSON | `size_bytes` | email_attachments | entier | oui |
| `sha256` | metadata JSON | `sha256` | email_attachments | identité contenu | oui |
| `safe_filename` | metadata JSON | `safe_filename` | email_attachments | lien nom fichier courant safe | oui |
| `sha256` | metadata JSON | `id` | documents | identité = `document_id` actuel doc-platform (déjà aligné backfill) | oui |
| `safe_filename` | metadata JSON | `file_name` | documents | identité nom sous `LIFE_RAG_DATA_PATH` | oui |
| `subject` | metadata JSON | `title` | documents | priorité sujet tronqué sinon `filename` (règle T040) | oui |
| — | règle métier | `primary_source_type` | documents | littéral `email` si metadata présente | oui |
| `message_id` | metadata JSON | `uri` | sources | identité (déjà utilisé comme `uri` backfill) | oui |
| `message_id` | metadata JSON | `document_id` | sources | FK vers `documents.id` | oui |
| — | règle | `source_type` | sources | littéral `gmail` | oui |
| `date` | metadata JSON | `fetched_at` | sources | parse → ISO8601 | oui |
| `subject` | metadata JSON | `subject` | sources | copie | oui |
| `from` | metadata JSON | `sender` | sources | copie | oui |
| `to` | metadata JSON | `recipient` | sources | copie nullable | non |
| `thread_id` | metadata JSON | `thread_id` | sources | copie | oui |
| `mime_type` | metadata JSON | `mime_type` | sources | copie | oui |
| *(objet complet)* | metadata JSON | `raw_metadata` | sources | `json.dumps` archive (déjà T040) | non |
| `thread_id` | agrégat messages | `id` | email_threads | identité thread Gmail | oui |
| `subject` | agrégat / premier message | `subject_canonical` | email_threads | règle produit (ex. dernier non vide) | non |
| `document_id` | résolution `sha256` | `document_id` | email_attachments | FK nullable après création ligne `documents` | oui |

---

## 6. Modèle SQLite proposé (`email_*`) *(texte — non appliqué)*

- **`email_threads`** : `id` TEXT PK (= `thread_id` Gmail), `subject_canonical` TEXT NULL, `first_message_at` TEXT NULL, `last_message_at` TEXT NULL, `message_count` INT NULL.  
- **`email_messages`** : `id` TEXT PK (= `message_id` Gmail), `thread_id` TEXT NOT NULL REFERENCES `email_threads(id)`, `sent_at` TEXT, `subject` TEXT, `from_header` TEXT, `to_header` TEXT NULL.  
- **`email_attachments`** : `id` TEXT PK *(UUID ou `sha256`+ordinal — à trancher T053)*, `gmail_message_id` TEXT NOT NULL REFERENCES `email_messages(id)`, `attachment_ordinal` INT NOT NULL, `original_filename` TEXT, `safe_filename` TEXT NOT NULL, `mime_type` TEXT, `size_bytes` INT, `sha256` TEXT NOT NULL, `document_id` TEXT NULL REFERENCES `documents(id)`, UNIQUE(`gmail_message_id`, `attachment_ordinal`).  

**Index suggérés :** `(sha256)`, `(document_id)`, `(safe_filename)`.

---

## 7. Gestion des pièces jointes

| Sujet | Constat |
|-------|---------|
| Multi-PJ | Un même `message_id` peut produire **plusieurs** JSON / fichiers (`safe_name` = `{mid}__{nom}`) — confirmé statistiquement §4. |
| Inline sans nom | `skip_inline_without_filename: true` → pièces ignorées si pas de `filename` (compteur `skipped` dans les logs). |
| Extensions | Liste fermée dans `config.yaml` ; cohérente avec la distribution observée sous `life-rag/safe` (PDF, images, Office, zip, etc.). |
| Doublons contenu | Fichier déjà vu (`downloaded_hashes.json`) → écriture sous `vault/duplicates/` + métadonnée JSON dans duplicates. |

---

## 8. Lien documents ↔ emails

| Mécanisme | Détail |
|-----------|--------|
| Clé fichier | `documents.file_name` = `safe_filename` du metadata (déjà pratique backfill). |
| Clé contenu | `documents.id` = `sha256` du fichier (= champ dans metadata). |
| Lien explicite futur | `email_attachments.document_id` → `documents.id` ; clé naturelle avant migration : `(gmail_message_id, attachment_ordinal)` ou `sha256` + ordinal. |
| Orphelins | **49** metadata sans fichier safe ; **22** fichiers safe sans metadata — à traiter en T053 (réconciliation, skip, ou import partiel). |

---

## 9. Analyse duplication

| Indicateur | Valeur mesurée *(SQLite lecture seule)* |
|------------|----------------------------------------|
| `documents` — groupes `content_hash` en doublon | **0** |
| `documents` — `file_name` dupliqué | **0** |
| Vault | Dédup **avant** écriture raw via `downloaded_hashes.json` (logique code). |
| Métadonnées / safe | Écarts d’intersection §4 (pas des doublons de hash en base, mais **désalignement** stockage). |

---

## 10. Analyse volumétrie

### Métadonnées

| Métrique | Valeur |
|----------|--------|
| Fichiers JSON `vault/metadata` | **5445** |

### `life-rag/safe` — histogramme par extension *(fichiers, n=5418)*

| Extension | Compte |
|-----------|--------|
| `.pdf` | 2640 |
| `.jpg` | 1527 |
| `.png` | 709 |
| `.jpeg` | 144 |
| `.doc` | 106 |
| `(sans extension)` | 97 |
| `.zip` | 70 |
| `.docx` | 59 |
| `.xlsx` | 41 |
| autres | ≤14 chacun (.xls, .txt, .csv, .ics, .html) |

### Regroupement familles *(même total)*

| Famille | Fichiers | % |
|---------|----------|---|
| PDF | 2640 | ~48,7 % |
| Images (.jpg/.jpeg/.png/.gif/.webp/.bmp/.tif/.tiff) | 2380 | ~43,9 % |
| JSON dans safe | 0 | 0 % |
| Autre | 398 | ~7,3 % |

### SQLite `~/doc-platform/runtime/documents.db`

| Table | Lignes |
|-------|--------|
| `documents` | **5412** |
| `sources` | **5412** |
| `chunks` | **1** |
| `ingestions` | **8165** |

| `documents.primary_source_type` | Count |
|-----------------------------------|-------|
| `email` | 5407 |
| `file` | 5 |

| `sources.source_type` | Count |
|-----------------------|-------|
| `gmail` | 5407 |
| `file` | 5 |

| `sources` avec `thread_id` vide | **14** |

---

## 11. Sécurité Gmail

| Thème | Constat |
|-------|---------|
| Scope | `gmail.readonly` uniquement — moindre privilège raisonnable pour fetch PJ. |
| Secrets | Fichiers `credentials.json` et `token.json` présents à la racine du projet ; permissions observées **644** (`-rw-r--r--`) — **recommandation T053** : durcir en **600** et vérifier `.gitignore`. |
| Logs | Le code log des `message_id` et compteurs — **ne pas** activer de log de payloads ou tokens. |
| Réseau | Client Google officiel ; TLS géré par la stack HTTP. |

**Aucun** secret, token ou en-tête d’authentification n’est reproduit dans ce rapport.

---

## 12. Risques

| Risque | Gravité | Commentaire |
|--------|---------|-------------|
| Désalignement metadata ↔ safe ↔ SQLite | Moyenne | 49 + 22 + écart counts (5412 vs 5418) — migration doit définir règles de réconciliation. |
| `thread_id` partiellement vide en SQLite | Faible | 14 lignes — à investiguer (messages sans thread côté API ou import partiel). |
| Promotion hors code | Moyenne | Traçabilité Gmail → safe non visible dans le repo admin-assistant — risque opérationnel si process manuel. |
| PII dans futures tables `email_messages` | Haute | Exiger chiffrement / masquage / politique de rétention en T053+. |
| Volumétrie `ingestions` | Faible | 8165 lignes historiques — stratégie d’archivage optionnelle. |

---

## 13. Recommandations pour T053+

1. **T053 — Schéma** : migration versionnée créant `email_threads`, `email_messages`, `email_attachments` + index ; **sans** DROP des tables existantes.  
2. **T054 — Backfill email_*** : script one-shot lecture metadata + SQLite + remplissage tables `email_*` + lien `document_id` (idempotent).  
3. **T055 — Ingestion unifiée** : soit déplacer fetch Gmail dans doc-platform, soit pont synchronisé ; feature flag + rollback documenté (plan T051).  
4. **T056 — API / UX** : exposer fil de discussion et PJ depuis `email_*` avec fallback `sources` ; ne pas casser le contrat actuel tant que la double lecture est nécessaire.  
5. **Sécurité** : chmod 600 sur `token.json` / `credentials.json` ; rotation documentée ; audit des logs.  
6. **Orphelins** : ticket dédié règles métier (supprimer, rattacher, ou ignorer).  
7. **Ordinal PJ** : algorithme déterministe (ex. tri par `safe_filename`) pour rejouer le même `attachment_ordinal` que l’historique.

---

## Synthèse exécutive

- **Observations clés :** pipeline Gmail → vault **clair et stable** dans le code ; métadonnées **homogènes** (11 champs systématiques sur l’échantillon) ; volumétrie **~5,4k** JSON / fichiers safe ; SQLite **aligné** à grande échelle avec les emails indexés (`gmail` / `email`).  
- **Anomalies :** orphelins metadata/safe ; léger décalage de volumes ; `thread_id` vide sur 14 `sources` ; secrets en **644**.  
- **Points critiques T053 :** normalisation `attachment_ordinal`, résolution orphelins, durcissement fichiers OAuth, décision produit sur **PII** dans `email_messages`, et documentation du **processus** safe hors repo.

---

*Fin du rapport — prêt pour découpage tickets T053+.*
