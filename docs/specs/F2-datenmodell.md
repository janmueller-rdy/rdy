# F2 – Datenmodell

Welle 1 · Braucht: F1 · Parallel: nein · Grundlage: `00-gemeinsam.md`

## Ziel

Das vollständige Datenbankschema der Testversion. Für das MVP sind nur die Spalten vorbereitet, deren Konzept schon feststeht (`document.encryption_scheme`, Tabelle `wrapped_key`); Schlüssel je Person (öffentlicher Schlüssel, verpackter persönlicher Schlüssel) kommen mit dem Entwurf der Verschlüsselung vor Phase 1 als eigene Migration hinzu (Hinweis N-03). Nach F2 sollen die Cluster der Wellen 2 und 3 ohne Schemaänderung auskommen.

## Umfang

1. **Drizzle-Schema** in `src/db/schema/*.ts`, eine Datei je Modul.
2. **Enums** als PostgreSQL-Enums mit den Werten aus `00-gemeinsam.md`, Abschnitt 4: `block`, `category`, `priority`, `binding`, `entry_status`, `origin`, `level`, `role`, `case_state`, zusätzlich `feedback_kind` (`allgemein`, `simulation`), `consent_kind` (`datenschutz`, `testbedingungen`), `document_status` (`ausstehend`, `bereit`) und `mail_kind` (`verify_email`, `password_reset`, `invitation`, `other`).
3. **Tabellen** (alle mit `id uuid` als Primärschlüssel, außer `audit_event`; Zeitstempel `timestamptz`, Standard `now()`):

| Tabelle | Spalten (Auswahl, Pflicht fett) | Hinweise |
| --- | --- | --- |
| `user`, `session`, `account`, `verification`, `rateLimit` | wie von Better Auth benötigt (`rateLimit` für die Begrenzung je IP mit `storage: "database"`, F3) | Schema mit dem CLI von Better Auth erzeugen und hier einchecken |
| `mail_throttle` | **recipient_hash** (SHA-256 von `lower(trim(email))`), **kind** (`verify_email`, `password_reset`, `invitation`, `other`), sender_party_id (fk `party`, nullable), **sent_at** | Begrenzung ausgehender Mails (F3, Entscheidung M-03). Speichert keine E-Mail-Adresse im Klartext. Zeilen älter als 24 Stunden löscht `src/lib/mail` bei jedem Versand mit; das Bereinigungsskript (D1) leert die Tabelle. Index auf `(recipient_hash, sent_at)` und `(sender_party_id, sent_at)` |
| `login_throttle` | **email_key** (Primärschlüssel, `lower(trim(email))`), **failed_count**, **window_started_at**, locked_until (nullable), updated_at | Kontosperre nach Fehlversuchen (F3, Entscheidung H-04). Kein Fremdschlüssel, weil auch unbekannte Adressen gezählt werden. Enthält E-Mail-Adressen: wird bei Kontolöschung (C5) und vom Bereinigungsskript (D1) geleert; Zeilen ohne aktive Sperre, deren Zeitfenster älter als 24 Stunden ist, löscht F3 bei jeder Anmeldung mit |
| `party` | **display_name**, email (nullable, siehe Hinweis), user_id (fk `user`, nullable, unique, `on delete set null`), upload_notice_ack_at (nullable), created_at, deleted_at (nullable) | Eine Person; Vertrauenspersonen existieren vor ihrer Registrierung ohne `user_id`. **Wird nie gelöscht, sondern bei Kontolöschung anonymisiert** (siehe Nr. 5). Check: `email IS NOT NULL OR deleted_at IS NOT NULL`. Unique-Index auf `lower(email)` (nur wo `email IS NOT NULL`) |
| `role_assignment` | **subject_party_id**, **party_id**, **role**, **valid_from**, valid_to, created_by_party_id | Rolle von `party` gegenüber dem Urheber `subject_party_id`; historisiert, nie überschreiben |
| `will_file` | **owner_party_id** (unique), title, created_at | Eine Willensakte je Urheber |
| `will_block_state` | **will_file_id**, **block**, **done** (bool, Standard false), updated_at | unique (will_file_id, block) |
| `will_entry` | **will_file_id**, **block**, **title** (≤120), body (≤5000), **category**, **priority**, **binding**, **status** (Standard `offen`), **origin** (Standard `original`), sort_index, created_at, updated_at, deleted_at | |
| `will_version` | **will_file_id**, **number**, **snapshot** (jsonb), note, created_by_party_id, created_at | unique (will_file_id, number); `snapshot` enthält alle nicht gelöschten Einträge und Blockzustände |
| `document` | **will_file_id**, **block**, **display_name**, **original_name**, **mime_type**, **size_bytes**, **storage_key** (unique), **status** (`ausstehend`, `bereit`), encryption_scheme (Standard `'none'`), uploaded_by_party_id, created_at, deleted_at | `encryption_scheme` für das spätere MVP |
| `wrapped_key` | **document_id**, **party_id**, **wrapped_key** (bytea), **algorithm**, created_at | in Phase 0 ungenutzt |
| `permission` | **will_file_id**, **party_id**, **block**, **level**, updated_at | unique (will_file_id, party_id, block) |
| `invitation` | **will_file_id**, **party_id**, **email**, **token_hash**, **expires_at**, accepted_at, revoked_at, created_at | Token nur als Hash speichern |
| `emergency_case` | **will_file_id**, **state**, **is_simulation**, reported_by_party_id, created_at, activated_at, ended_at | höchstens ein Fall je Akte mit Zustand außer `beendet`/`abgelehnt` (partieller Unique-Index) |
| `emergency_transition` | **case_id**, from_state, **to_state**, actor_party_id, reason, at | |
| `evidence` | **case_id**, **document_id**, note, created_at | Nachweise im Ernstfall |
| `case_lead_assignment` | **case_id**, **party_id**, valid_from, valid_to | in Phase 0 ungenutzt |
| `audit_event` | **id** (bigserial), **at**, actor_party_id (fk `party`), will_file_id (uuid **ohne** Fremdschlüssel), **action**, target_type, target_id, meta (jsonb) | Unveränderlich: Trigger lehnt jedes UPDATE ab und jedes DELETE, außer die Sitzungsvariable `rdy.allow_audit_delete` ist `on` (nur im Bereinigungsskript D1). Ein Trigger auf TRUNCATE gilt entsprechend. `will_file_id` ist bewusst kein Fremdschlüssel, damit Einträge das Löschen der Akte überdauern |
| `feedback` | party_id (nullable), **kind**, **page_path**, rating (1–5, nullable), **text**, user_agent, created_at | |
| `consent` | **user_id**, **kind**, **version**, **given_at** | |

4. **Indizes** auf alle Fremdschlüssel sowie `will_entry (will_file_id, block)`, `audit_event (will_file_id, at desc)`.
5. **Löschverhalten:**
   - Fremdschlüssel innerhalb einer Akte mit `on delete cascade` ab `will_file`.
   - **Alle Fremdschlüssel auf `party` mit `on delete restrict`.** Eine Person wird nie hart gelöscht, sondern anonymisiert: `display_name = 'Gelöschte Person'`, `email = NULL`, `user_id = NULL`, `upload_notice_ack_at = NULL`, `deleted_at = now()`. So bleiben historisierte Verweise (Rollen, Protokoll, Übergänge im Ernstfall, Nachweise, Versionen) gültig, ohne personenbezogene Daten zu tragen. Die Anonymisierung führt C5 durch.
   - Einzige Ausnahme: Das Bereinigungsskript (D1) leert alle Tabellen vollständig.
   - **Protokoll:** `audit_event` wird weder durch Löschen einer Akte noch durch Kontolöschung berührt. Weil Personen anonymisiert werden und `meta` keine personenbezogenen Daten enthält, bleiben nach einer Kontolöschung nur Einträge ohne Personenbezug zur gelöschten Urheberin. Das erfüllt die Regel aus dem Fahrplan „kein Datensatz wird hart gelöscht, ohne dass ein Protokolleintrag bleibt“. Gelöscht wird das Protokoll nur am Ende der Testphase durch das Bereinigungsskript.
   - Anonymisierte Personen haben keine E-Mail und werden deshalb bei Registrierung (F3) und Einladung (C3) nie wiedergefunden; eine erneute Registrierung mit derselben Adresse legt eine neue Person an.
   - `audit_event.meta` enthält keine E-Mail-Adressen, Namen oder Inhalte, nur IDs und Codewerte (z. B. alte und neue Stufe).
6. **Seed-Skript** `pnpm db:seed` (idempotent, bricht in Produktion ab, wenn `NODE_ENV=production`):
   - Konten Anna, Ben, Carla, Admin, Admin2 mit den Namen laut `00-gemeinsam.md`, Abschnitt 7 (Benutzer über Better Auth anlegen, damit Passwörter korrekt gehasht sind; wenn F3 noch fehlt, Seed in F3 vervollständigen)
   - Inhalte **genau** wie im Abschnitt „Seed-Daten (verbindlich)“ unten. Tests verlassen sich auf diese Werte; Änderungen daran sind Änderungen der Spezifikation (eigener Pull Request, Testprotokolle mitziehen).
   - Feste UUIDs für alle Seed-Datensätze in `src/db/seed/ids.ts`, exportiert für Tests (z. B. `SEED.anna.entries.A1`).

### Seed-Daten (verbindlich)

**Für jedes Konto** wie bei der Registrierung (F3): `party`, `will_file`, `role_assignment` (`urheber`), acht `will_block_state`-Zeilen mit `done = false`, zwei `consent`-Zeilen (Version aus `versions.ts`), E-Mail bestätigt. Bens, Admins und Admin2s Akten sind leer.

**Annas Akte** – 16 Einträge, `sort_index` in der Reihenfolge der Tabelle (je Block 1, 2), `origin = original`, kein Block abgeschlossen:

| ID | Block | Titel | Kategorie | Priorität | Verbindlichkeit | Status |
| --- | --- | --- | --- | --- | --- | --- |
| A1 | A | Lebensqualität vor Lebensdauer | `bewahren` | `besonders_wichtig` | `verbindlich` | `bestaetigt` |
| A2 | A | Patientenverfügung liegt beim Hausarzt | `weitergeben` | `wichtig` | `leitend` | `aktuell` |
| B1 | B | Ben spricht in Gesundheitsfragen für mich | `weitergeben` | `besonders_wichtig` | `verbindlich` | `bestaetigt` |
| B2 | B | Mein Onkel soll nicht für mich entscheiden | `nicht_zugaenglich` | `ausdruecklich_unerwuenscht` | `verbindlich` | `aktuell` |
| C1 | C | Zuerst meine Schwester anrufen | `erinnern` | `wichtig` | `leitend` | `aktuell` |
| C2 | C | Arbeitgeber erst nach einer Woche informieren | `erinnern` | `nachrangig` | `optional` | `ersetzt` |
| D1 | D | Zuhause bleiben, solange es geht | `bewahren` | `besonders_wichtig` | `leitend` | `aktuell` |
| D2 | D | Musik von früher im Zimmer | `erinnern` | `optional` | `optional` | `offen` |
| E1 | E | Organspende: ja | `weitergeben` | `wichtig` | `verbindlich` | `bestaetigt` |
| E2 | E | Bestattung im Wald | `bewahren` | `unklar` | `leitend` | `rechtlich_zu_pruefen` |
| F1 | F | Kater Moritz zieht zu Ben | `weitergeben` | `besonders_wichtig` | `verbindlich` | `bestaetigt` |
| F2 | F | Ehrenamt im Nachbarschaftsverein übergeben | `schliessen` | `nachrangig` | `optional` | `offen` |
| G1 | G | Versicherungsordner im Arbeitszimmer | `archivieren` | `wichtig` | `leitend` | `aktuell` |
| G2 | G | Fotoalbum für die Familie freigeben | `veroeffentlichen` | `optional` | `optional` | `veraltet` |
| H1 | H | Keine Gedenkseite in sozialen Netzwerken | `loeschen` | `ausdruecklich_unerwuenscht` | `verbindlich` | `bestaetigt` |
| H2 | H | Keine Trauerfeier in der Kirche | `nicht_zugaenglich` | `ausdruecklich_unerwuenscht` | `leitend` | `aktuell` |

Jeder Eintrag hat eine Beschreibung von ein bis drei ruhigen Sätzen (Text frei, erfunden). Alle Werte jeder Werteliste kommen mindestens einmal vor.

- **Version 1:** Snapshot aller 16 Einträge und Blockzustände, Notiz „Erster Stand“, erstellt von Anna.
- **Dokumente** (Status `bereit`, Dateien aus `src/db/seed/files/`, je unter 100 KB, Inhalt erkennbar als Muster):

| ID | Block | Anzeigename | Datei |
| --- | --- | --- | --- |
| DA | A | Patientenverfügung (Muster) | `patientenverfuegung-muster.pdf` |
| DF | F | Versorgung von Moritz (Muster) | `versorgung-moritz-muster.pdf` |
| DG | G | Versicherungsübersicht (Muster) | `versicherungsuebersicht-muster.pdf` |

- `upload_notice_ack_at` gesetzt für Anna und Carla, nicht für Ben.
- **Ben als Vertrauensperson von Anna:** Rolle `vertrauensperson`, angenommene Einladung, Rechte A=`entscheiden`, B=`sehen`, C=`informieren`, F=`ausfuehren`, G=`sehen`, D, E, H=`keine`. Keine weiteren Vertrauenspersonen.

**Carlas Akte:** Einträge „Am Meer sein“ (D, `bewahren`, `wichtig`, `leitend`, `aktuell`) und „Keine laute Musik“ (H, `nicht_zugaenglich`, `ausdruecklich_unerwuenscht`, `leitend`, `aktuell`); ein Dokument „Mietvertrag (Muster)“ in G. Keine Version, keine Vertrauenspersonen, kein Bezug zu Anna.

**Nicht im Seed:** Feedback, Ernstfälle, `audit_event`-Zeilen, offene Einladungen.

Erfundene Inhalte, ruhig formuliert; keine echten Namen von Personen des öffentlichen Lebens.

### Weitere Bestandteile
7. **Typen**: exportierte TypeScript-Typen für alle Tabellen und Enums aus `src/db`.
8. **Audit-Funktion** `src/modules/audit/log.ts`: `log({actorPartyId, willFileId, action, targetType, targetId, meta})`. Aktionen als String-Union, erweiterbar durch die Cluster.

## Nicht im Umfang

Geschäftslogik, Zugriffsprüfung, Oberfläche.

## Akzeptanzkriterien

- **AK-F2-01** `pnpm db:migrate` auf leerer Datenbank läuft fehlerfrei; erneuter Aufruf ändert nichts.
- **AK-F2-02** Alle Tabellen, Spalten, Enums und Unique-Regeln der Tabelle oben existieren.
- **AK-F2-03** UPDATE, DELETE und TRUNCATE auf `audit_event` werden von der Datenbank abgelehnt; DELETE gelingt nur mit `SET LOCAL rdy.allow_audit_delete = 'on'` in derselben Transaktion.
- **AK-F2-04** Ein zweiter offener Ernstfall für dieselbe Akte wird abgelehnt; nach `beendet` ist ein neuer möglich.
- **AK-F2-05** Löschen einer `will_file` entfernt Einträge, Versionen, Blockzustände, Dokument-Zeilen, Rechte, Einladungen und Ernstfälle dieser Akte; alle `audit_event`-Einträge bleiben erhalten, auch die dieser Akte.
- **AK-F2-06** `pnpm db:seed` erzeugt die beschriebenen Daten; zweimal ausgeführt entstehen keine Duplikate.
- **AK-F2-07** `pnpm db:seed` mit `NODE_ENV=production` bricht ab.
- **AK-F2-08** `invitation` enthält keine Klartext-Tokens.
- **AK-F2-09** `audit.log` schreibt einen Eintrag mit allen übergebenen Feldern.
- **AK-F2-10** Eine referenzierte `party` lässt sich nicht löschen (`restrict`); eine `party` ohne E-Mail ist nur mit gesetztem `deleted_at` möglich; zwei Personen mit derselben E-Mail (unabhängig von Groß-/Kleinschreibung) werden abgelehnt.
