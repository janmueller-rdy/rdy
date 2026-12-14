# Testprotokoll C6 – Ernstfall-Simulation und Rollenwechsel

Grundlage: `docs/specs/C6-ernstfall-simulation.md` · Pflichtprüfungen: alle; P-03 muss vor **und** nach einer Simulation geprüft werden

**Voraussetzungen:** C1–C5 gemergt, frischer Seed, Mailpit. Für T-C6-15 ff. ein zweites Admin-Konto `admin2@example.test` in `ADMIN_EMAILS`. Zustandsmaschine zusätzlich als Unit-Tests.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C6-01 | 01 | Unit-Tests: jeden erlaubten Übergang ausführen. | Erfolgreich; je eine Zeile in `emergency_transition` und `audit_event`. |
| T-C6-02 | 01 | Unit-Tests: unerlaubte Übergänge (z. B. `gemeldet` → `aktiv`, `beendet` → `aktiv`, `abgelehnt` → `verifiziert`, `aktiv` → `abgelehnt`). | Fehler, Zustand unverändert. |
| T-C6-03 | 02 | Vorab als Ben Annas Block-A-Inhalte aufrufen. | 404. |
| T-C6-04 | 02 | Als Anna `/app/ernstfall`, „Ernstfall durchspielen“, bestätigen. | Zustand „Simulation aktiv seit …“; Ben in der Liste der Benachrichtigten. |
| T-C6-05 | 02 | Mailpit prüfen. | Mail an Ben, Betreff beginnt mit „[Simulation]“, mit Link; keine Inhalte der Akte im Text. |
| T-C6-06 | 02 | Zweite Vertrauensperson nur mit `informieren` (per Testdaten) vor der Simulation; Mail prüfen. | Mail ohne Link zu Inhalten. |
| T-C6-07 | 02 | Als Ben `/app/fuer-andere`, Annas Akte öffnen. | „Ernstfall aktiv“; Inhalte der Blöcke A, B, F, G sichtbar; C nur als „Du wurdest informiert“; D, E, H nicht vorhanden. |
| T-C6-08 | 02 | Als Ben direkte URL eines Eintrags aus Block D. | 404. |
| T-C6-09 | 03 | Als Anna „Simulation beenden“; als Ben Seite neu laden und Block-A-URL aufrufen. | Zustand „Kein Ernstfall“; Block A liefert 404. |
| T-C6-10 | 10 | Nach T-C6-09 als Anna weitere Seiten aufrufen; zweite Simulation durchspielen und beenden. | Rückfrage aus C4 erscheint nach der ersten Beendigung, nicht nach der zweiten. |
| T-C6-11 | 04 | Als Ben „Ernstfall melden“: „nicht mehr entscheidungsfähig“, Nachricht, erfundener Nachweis (PDF). | Fall `dokumente_eingereicht`; Mail an Anna „[Simulation] Ben Beispiel hat einen Ernstfall gemeldet“. |
| T-C6-12 | 06 | Als Anna `/app/dokumente`. | Nachweis erscheint nicht. |
| T-C6-13 | 04 | Als Anna `/app/ernstfall`: Fall sichtbar, „Mir geht es gut“. | Zustand `beendet`; Ben sieht „Kein Ernstfall“. |
| T-C6-14 | 07 | Als Ben erneut melden; danach nochmals „Ernstfall melden“ versuchen. | Zweite Meldung nicht möglich (Knopf fehlt, API lehnt ab). |
| T-C6-15 | 04, 05 | Als Admin `/admin/faelle`, Fall öffnen, Nachweis herunterladen, „Nachweis liegt vor – geprüft“. | Zustand `verifiziert`; in der Liste „wartet auf zweite Freigabe“; Übergang mit Admin als Akteur; Ben sieht weiterhin keine Inhalte (404). |
| T-C6-16 | 05 | Derselbe Admin klickt „Freigeben“; zusätzlich denselben Übergang als Admin direkt per API senden. | Beides abgelehnt mit „Die Freigabe braucht eine zweite Person.“; Zustand bleibt `verifiziert`. |
| T-C6-17 | 04, 05 | Als `admin2` „Freigeben“. | Zustand `aktiv`; Übergang mit Admin2 als Akteur; Benachrichtigungen wie T-C6-05; Ben sieht Inhalte. |
| T-C6-17a | 04 | Neuer Fall bis `verifiziert` (Admin); `admin2` lehnt mit Grund ab. | Zustand `abgelehnt`; Mail an Ben. |
| T-C6-18 | 05 | Konfiguration mit nur einem Admin; Fall öffnen. | Hinweis sichtbar; Knopf „Geprüft und freigegeben“ führt zu `aktiv`; beide Übergänge mit `reason = 'ohne zweite Prüfung'`, `audit_event.meta.second_check = false`. |
| T-C6-18a | 01, 05 | Weg 1 (Simulation durch Anna) nach Einführung der Vier-Augen-Regel. | Läuft ohne Admin bis `aktiv`; Übergänge nach `verifiziert` und `aktiv` mit Anna als Akteur. |
| T-C6-19 | 04 | Neuer Fall, Admin „Ablehnen“ ohne Grund, dann mit Grund. | Ohne Grund abgelehnt; mit Grund Zustand `abgelehnt`, Mail an Ben. |
| T-C6-20 | 08 | Alle Mails dieses Protokolls durchsehen. | Alle Betreffzeilen mit „[Simulation]“; keine Akteninhalte; keine verbotenen Begriffe; Wortmarke „rdy.“. |
| T-C6-21 | 09 | Als Anna Vorschau für Ben öffnen. | Banner „Vorschau: So sieht Ben Beispiel deine Akte im Ernstfall.“; genau die Blöcke laut Bens Rechten; keine Download-Knöpfe; direkte Download-Anfrage aus der Vorschau abgelehnt. |
| T-C6-22 | 09 | Protokoll nach T-C6-21. | Eintrag `emergency.preview`. |
| T-C6-23 | 11 | Als Carla: Meldeseite für Annas Akte, Annas `/app/ernstfall`-Daten per API, `/admin/faelle`. | Jeweils 404. |
| T-C6-24 | 11 | Als Ben: Annas Fall per API beenden oder freigeben. | 404 bzw. abgelehnt, Zustand unverändert. |
| T-C6-25 | – | Alle C6-Seiten bei 360 px und per Tastatur. | Bedienbar. |

**Nutzertest-Fragen (manuell, besonders wichtig):** Wie hat es sich angefühlt, die Simulation auszulösen? Was hat die Vertrauensperson als Erstes gesucht? Fehlte ihr etwas, um handeln zu können?

**Abnahme:** alle automatisierten Testfälle bestanden.
