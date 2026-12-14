# Testprotokoll C6b – Ernstfall-Meldung und Prüfung (optional)

Grundlage: `docs/specs/C6b-ernstfall-meldung-pruefung.md` · Pflichtprüfungen: alle; P-03 vor **und** nach einer Freigabe

**Voraussetzungen:** C6 gemergt, frischer Seed, Mailpit. Zweites Admin-Konto `admin2@example.test` in `ADMIN_EMAILS`; für T-C6b-08 das Playwright-Projekt `single-admin` (F4). Testnachweis `e2e/C6b/fixtures/nachweis.pdf`, Inhalt erfunden. Die Fälle T-C6b-01 bis 11 stammen aus dem früheren C6-Protokoll (T-C6-11 bis 19).

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C6b-01 | 01 | Als Ben „Ernstfall melden“: „nicht mehr entscheidungsfähig“, Nachricht, erfundener Nachweis (PDF). | Fall `dokumente_eingereicht`; Mail an Anna „[Simulation] Ben Beispiel hat einen Ernstfall gemeldet“. |
| T-C6b-02 | 03 | Als Anna `/app/dokumente`; zusätzlich `GET /api/app/vault/documents`. | Nachweis erscheint nicht; `usage` unverändert gegenüber vor der Meldung. |
| T-C6b-03 | 03 | Datenbank: `document`-Zeile des Nachweises. | `will_file_id` = Annas Akte, `block = 'G'`, `uploaded_by_party_id` = Ben; Zeile in `evidence`. |
| T-C6b-04 | 01 | Als Anna `/app/ernstfall`: Fall sichtbar, „Mir geht es gut“. | Zustand `beendet`; Ben sieht „Kein Ernstfall“. |
| T-C6b-05 | 05 | Als Ben erneut melden; danach nochmals „Ernstfall melden“ versuchen. | Zweite Meldung nicht möglich (Knopf fehlt, API `409`). |
| T-C6b-06 | 01, 02 | Als Admin `/admin/faelle`, Fall öffnen, Nachweis herunterladen, „Nachweis liegt vor – geprüft“. | Zustand `verifiziert`; in der Liste „wartet auf zweite Freigabe“; Übergang mit Admin als Akteur; Download im Protokoll; Ben sieht weiterhin keine Inhalte (404). |
| T-C6b-07 | 02 | Derselbe Admin klickt „Freigeben“; zusätzlich denselben Übergang als Admin direkt per API senden. | Beides abgelehnt mit „Die Freigabe braucht eine zweite Person.“; Zustand bleibt `verifiziert`. |
| T-C6b-08 | 01, 02 | Als `admin2` „Freigeben“. | Zustand `aktiv`; Übergang mit Admin2 als Akteur; Benachrichtigungen wie T-C6-05; Ben sieht Inhalte. |
| T-C6b-09 | 01 | Neuer Fall bis `verifiziert` (Admin); `admin2` lehnt mit Grund ab. | Zustand `abgelehnt`; Mail an Ben. |
| T-C6b-10 | 02 | Projekt `single-admin`; Fall öffnen. | Hinweis sichtbar; Knopf „Geprüft und freigegeben“ führt zu `aktiv`; beide Übergänge mit `reason = 'ohne zweite Prüfung'`, `audit_event.meta.second_check = false`. |
| T-C6b-11 | 01 | Neuer Fall, Admin „Ablehnen“ ohne Grund, dann mit Grund. | Ohne Grund abgelehnt (`400`); mit Grund Zustand `abgelehnt`, Mail an Ben. |
| T-C6b-12 | 03 | Nach einer Meldung mit Nachweis als Anna „Meine Daten exportieren“; ZIP öffnen. | Nachweis nicht im Ordner `dokumente/`. |
| T-C6b-13 | 04 | Annas Akte mit Nachweis (Konto per `factories`); Konto der Urheberin löschen; Bucket `vault` prüfen. | Objekt des Nachweises entfernt. |
| T-C6b-14 | 07 | Als Ben Nachweis-Upload für einen Fall, den er nicht gemeldet hat, bzw. für einen Fall im Zustand `dokumente_eingereicht`. | `404`. |
| T-C6b-15 | 07 | Als Carla: Meldeseite für Annas Akte, `POST /api/app/emergency/reports` mit Annas `willFileId`, `/admin/faelle`. | Jeweils 404. |
| T-C6b-16 | 07 | Als Ben: `check`, `approve`, `reject` für Annas Fall per API. | `404`, Zustand unverändert. |
| T-C6b-17 | 06 | Alle Mails dieses Protokolls durchsehen. | Alle Betreffzeilen mit „[Simulation]“; keine Akteninhalte; keine verbotenen Begriffe; Wortmarke „rdy.“. |
| T-C6b-18 | – | Meldeseite und `/admin/faelle` bei 360 px und per Tastatur. | Bedienbar. |
