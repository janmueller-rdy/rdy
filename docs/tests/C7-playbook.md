# Testprotokoll C7 – Playbook

Grundlage: `docs/specs/C7-playbook.md` · Pflichtprüfungen: alle

**Voraussetzungen:** C1–C3 gemergt; für die Ende-zu-Ende-Fälle auch C6 (sonst aktiver Ernstfall per Testdaten). Frischer Seed. Bens Rechte laut Seed: A=`entscheiden`, B=`sehen`, C=`informieren`, F=`ausfuehren`, G=`sehen`, übrige `keine`.

**Zusätzliche Testdaten** (im Test anlegen): In Annas Block H ein Eintrag „Keine künstliche Ernährung über Monate“ (ausdrücklich unerwünscht) – Block H ist für Ben nicht freigegeben. In Block A zwölf Einträge mit „besonders wichtig“.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C7-01 | 01 | Unit-Test `playbook.build(Anna, Ben, {assumeActive: true})` mit Seed (ohne Zusatzdaten). | Genau diese Abschnitte und Einträge (IDs laut Seed-Tabelle F2):<br>1. Krisenbriefing: B2, A1, B1, F1 (erst „ausdrücklich unerwünscht“, dann „besonders wichtig“ nach Block)<br>2. Deine Aufgaben: ausführen – F1 (siehe oben), F2; entscheiden – A1 (siehe oben), A2<br>3. Was du wissen solltest: B – B1, B2 (beide siehe oben); G – G1, G2<br>4. Dokumente: DA, DF, DG<br>5. Wer noch beteiligt ist: entfällt (Ben ist einzige Vertrauensperson)<br>6. Hinweis<br>Keine Einträge aus C, D, E, H. |
| T-C7-02 | 04 | Unit-Test: Ergebnis aus T-C7-01 nach Einträgen und Dokumenten aus C, D, E, H durchsuchen. | Keine gefunden; der H-Eintrag aus den Zusatzdaten fehlt. |
| T-C7-03 | 02 | Unit-Test mit zwölf „besonders wichtig“-Einträgen in A. | Krisenbriefing hat genau 10 Einträge; „ausdrücklich unerwünscht“ aus erlaubten Blöcken stehen vorne. |
| T-C7-04 | 02 | Unit-Test: Eintrag im Krisenbriefing auch in „Deine Aufgaben“ suchen. | Dort nur Verweis „siehe oben“, kein zweiter Volltext. |
| T-C7-05 | 03 | Ansicht prüfen. | Gruppen in der Reihenfolge ausführen, entscheiden, bestätigen, vorbereiten (nur vorhandene); Einleitungen exakt wie spezifiziert. |
| T-C7-06 | 04 | Bens Rechte auf Block A = `informieren` ändern, Playbook neu laden. | Keine Inhalte und Dokumente aus A mehr. |
| T-C7-07 | 05 | Ohne aktiven Ernstfall als Ben `/app/fuer-andere/[Anna]` und PDF-Adresse. | Seite ohne Inhalte bzw. 404 für das PDF. |
| T-C7-08 | 05 | Aktiver Ernstfall (Simulation über C6). Als Ben Playbook öffnen. | Kopf mit beiden Namen, Hinweis „Simulation“, Inhaltsverzeichnis, leere Abschnitte ausgelassen. |
| T-C7-09 | 05 | Dokument aus Block G herunterladen, Prüfsumme vergleichen. | Identisch mit dem Original. |
| T-C7-10 | 06 | „Als PDF speichern“. | Dateiname `rdy-playbook-anna-beispiel-<Datum>.pdf`; Text des PDFs (z. B. mit pdf-parse) enthält dieselben Abschnitte und Einträge in derselben Reihenfolge; „SIMULATION“ auf jeder Seite; Umlaute korrekt; Kopfzeile „rdy.“; Seitenzahlen. |
| T-C7-11 | 06 | PDF nach Dateiinhalten der Dokumente durchsuchen. | Nur Dokumentnamen, keine eingebetteten Dateien. |
| T-C7-12 | 07 | Zwei Aufgaben abhaken, neu laden; Netzwerkprotokoll prüfen. | Haken bleiben; keine Anfrage an den Server beim Abhaken; Hinweis „Nur auf diesem Gerät gespeichert“ sichtbar. |
| T-C7-13 | 08 | Während aktivem Ernstfall: Anna ändert einen Eintrag in Block B und löscht einen in Block G; Ben lädt neu. | Änderung sichtbar, gelöschter Eintrag fehlt. |
| T-C7-14 | 09 | Protokoll von Annas Akte nach T-C7-08 bis T-C7-10. | `playbook.view`, `vault.document.download`, `playbook.export` mit Ben als Akteur. |
| T-C7-15 | 10 | Als Carla Playbook- und PDF-Adresse für Annas Akte (Ernstfall aktiv). | 404. |
| T-C7-16 | 10 | Eine zweite Vertrauensperson nur mit `informieren` in allen Blöcken öffnet das Playbook (Ernstfall aktiv). | Nur Information „Du wurdest informiert“, keine Inhalte, kein PDF mit Inhalten. |
| T-C7-17 | – | Vorschau aus C6 mit `<PlaybookView preview />`. | Gleiche Inhalte wie Bens echte Ansicht, ohne Download-Knöpfe und Abhaken. |
| T-C7-18 | – | Playbook bei 360 px, per Tastatur, axe-core. | Bedienbar, keine schweren Verstöße. |

**Nutzertest-Fragen (manuell):** Findet die Vertrauensperson innerhalb von 30 Sekunden heraus, was sie als Erstes tun soll? Ist „Das Wichtigste zuerst“ wirklich das Wichtigste?

**Abnahme:** alle automatisierten Testfälle bestanden.
