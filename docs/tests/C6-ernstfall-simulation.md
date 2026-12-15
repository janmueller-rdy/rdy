# Testprotokoll C6 – Ernstfall-Simulation und Rollenwechsel

Grundlage: `docs/specs/C6-ernstfall-simulation.md` · Pflichtprüfungen: alle; P-03 muss vor **und** nach einer Simulation geprüft werden

**Voraussetzungen:** C1–C5 gemergt, frischer Seed, Mailpit. Zustandsmaschine zusätzlich als Unit-Tests. Die früheren Fälle T-C6-11 bis 19 (Weg 2, Admin-Prüfung) stehen jetzt im optionalen Protokoll C6b; die IDs bleiben hier frei.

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
| T-C6-14 | 07 | Während einer laufenden Simulation als Anna erneut `POST /api/app/emergency/simulation`. | `409`; weiterhin genau ein offener Fall. |
| T-C6-18a | 01 | Weg 1 (Simulation durch Anna). | Läuft ohne Admin bis `aktiv`; Übergänge nach `verifiziert` und `aktiv` mit Anna als Akteur. |
| T-C6-20 | 08 | Alle Mails dieses Protokolls durchsehen. | Alle Betreffzeilen mit „[Simulation]“; keine Akteninhalte; keine verbotenen Begriffe; Wortmarke „rdy.“. |
| T-C6-21 | 09 | Als Anna Vorschau für Ben öffnen. | Banner „Vorschau: So sieht Ben Beispiel deine Akte im Ernstfall.“; genau die Blöcke laut Bens Rechten; keine Download-Knöpfe; direkte Download-Anfrage aus der Vorschau abgelehnt. |
| T-C6-22 | 09 | Protokoll nach T-C6-21. | Eintrag `emergency.preview`. |
| T-C6-23 | 11 | Während Annas Simulation als Carla: `/app/fuer-andere/<Annas willFileId>`, `/app/vertrauenspersonen/<Bens partyId>/vorschau`. | Jeweils 404. |
| T-C6-24 | 11 | Während Annas Simulation als Ben: `POST /api/app/emergency/end`; danach als Anna Zustand prüfen. | Ben erhält `404` (er hat keinen eigenen offenen Fall); Annas Fall bleibt `aktiv`. |
| T-C6-25 | – | Alle C6-Seiten bei 360 px und per Tastatur. | Bedienbar. |

**Nutzertest-Fragen (manuell, besonders wichtig):** Wie hat es sich angefühlt, die Simulation auszulösen? Was hat die Vertrauensperson als Erstes gesucht? Fehlte ihr etwas, um handeln zu können? Hätte sie sich in diesem Moment eine Person von rdy. gewünscht, die begleitet – und wofür genau (Hinweis N-09, menschliche Begleitung ist in Phase 0 nicht enthalten)?

**Abnahme:** alle automatisierten Testfälle bestanden.
