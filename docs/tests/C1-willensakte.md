# Testprotokoll C1 – Willensakte

Grundlage: `docs/specs/C1-willensakte.md` · Pflichtprüfungen: alle; P-01, P-02, P-12 müssen für Einträge und Versionen jetzt aktiv sein (kein `skip` mehr)

**Voraussetzungen:** F4 abgenommen, frischer Seed. Automatisiert in `e2e/C1/`.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C1-01 | 01 | Als Anna `/app/willensakte`. | 8 Karten A–H; je Block 2 Einträge; Zustand überall „begonnen“; „0 von 8 Bereichen abgeschlossen“; „Zuletzt festgehalten am …“ (Version 1 aus dem Seed). |
| T-C1-02 | 01 | Als neue Nutzerin Dora (frisch registriert) `/app/willensakte`. | Alle 8 Blöcke „noch nicht begonnen“, „0 von 8 Bereichen abgeschlossen“, „Noch kein Stand festgehalten“. |
| T-C1-03 | 02 | Jede Block-Seite A–H öffnen. | Leitfragen exakt wie in der Spezifikation; Rechtshinweis nur in A, B, G. |
| T-C1-04 | 03 | In Block D Eintrag anlegen: Titel „Zuhause bleiben“, Beschreibung, Kategorie „bewahren“, Priorität „wichtig“, Verbindlichkeit „leitend“. | Eintrag erscheint in der Liste mit korrekten Badges, Status „offen“. |
| T-C1-05 | 03 | Eintrag ohne Titel bzw. ohne Kategorie speichern. | Abgelehnt, Meldung am Feld, nichts gespeichert. |
| T-C1-06 | 03 | Titel mit 121 Zeichen, Beschreibung mit 5001 Zeichen. | Abgelehnt mit Hinweis auf die Länge (auch serverseitig: direkter API-Aufruf ebenfalls abgelehnt). |
| T-C1-07 | 03 | Eintrag aus T-C1-04 bearbeiten (Priorität „besonders wichtig“), neu laden. | Änderung gespeichert, `updated_at` neuer. |
| T-C1-08 | 03 | Eintrag entfernen, Nachfrage bestätigen. | Nicht mehr sichtbar; in der DB `deleted_at` gesetzt. |
| T-C1-09 | 03 | Entfernen-Nachfrage abbrechen. | Eintrag bleibt. |
| T-C1-10 | 04 | In Block H „Eintrag hinzufügen“. | Priorität „ausdrücklich unerwünscht“ vorausgewählt; in Block A nicht. |
| T-C1-11 | 05 | In Block A zweiten Eintrag nach oben schieben, neu laden. | Neue Reihenfolge bleibt. |
| T-C1-12 | 06 | Block C als abgeschlossen markieren, Übersicht öffnen; dann zurücknehmen. | „abgeschlossen“ und Zähler +1; danach wieder „begonnen“ und Zähler zurück. |
| T-C1-13 | 07 | „Stand festhalten“ mit Notiz „Nach Gespräch mit Ben“. | Version 2 (Seed hat 1) in der Liste, Notiz und Datum korrekt. |
| T-C1-14 | 07 | Nach T-C1-13 einen Eintrag ändern und einen löschen; Version 2 öffnen. | Version 2 zeigt den alten Inhalt, inklusive des gelöschten Eintrags. |
| T-C1-15 | 08 | In einer Version nach Bearbeiten-Knöpfen suchen; direkten Schreibaufruf auf eine Version senden. | Keine Bearbeitungselemente; Schreibaufruf abgelehnt. |
| T-C1-16 | 09 | Nach T-C1-04 bis T-C1-13 `/app/protokoll` bzw. `audit_event` prüfen. | Einträge für create, update, delete, block.done, version.create mit Annas Party. |
| T-C1-17 | 10 | Als Carla die URLs von Annas Block-Seiten, Einträgen und Versionen aufrufen; als Carla Annas Eintrag per API ändern und löschen. | Jeweils 404; Annas Daten unverändert. |
| T-C1-18 | 10 | Als Ben (Vertrauensperson, kein Ernstfall) Annas Willensakte-URLs. | 404. |
| T-C1-19 | 11 | `pnpm check:words`; Oberflächentexte von C1 auf „!“ durchsuchen. | Keine Treffer. |
| T-C1-20 | – | Alle C1-Seiten bei 360 px und per Tastatur. | Bedienbar, kein horizontales Scrollen. |
| T-C1-21 | – | `will.getSummary` für Anna (Unit-Test). | Werte passen zu den Seed-Daten. |
| T-C1-22 | 12 | Übersicht und jede Block-Seite A–H öffnen. | Übersicht: „Du spielst in diesem Test eine erfundene Person. Alles, was du einträgst, gehört zu ihr.“; Hinweis „Bitte trage hier die Wünsche deiner Testperson ein, nicht deine eigenen.“ genau in A, D und E. |

**Nutzertest-Fragen (manuell, für Testpersonen):** Verstehst du ohne Erklärung, was „leitend“ bedeutet? Fühlst du dich durch die Leitfragen geführt oder gedrängt?

**Abnahme:** alle automatisierten Testfälle bestanden; Nutzertest-Fragen sind Beobachtungen, keine Abnahmekriterien.
