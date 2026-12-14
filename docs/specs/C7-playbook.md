# C7 – Playbook

Welle 3 · Braucht: C1, C2, C3 · Parallel: ja, mit C6 · Modul: `src/modules/playbook`, Routen `src/app/(app)/app/fuer-andere/[willFileId]/**`

## Ziel

Im aktiven Ernstfall bekommt jede Vertrauensperson ein auf sie zugeschnittenes Playbook: nicht alles, nur das Nötige – zuerst das Wichtigste, dann die eigenen Aufgaben, dann das Wissen und die Dokumente. Als Ansicht und als PDF.

## Umfang

### Zusammenstellung (`playbook.build(willFileId, partyId, { assumeActive })`)

1. Grundlage sind die erlaubten Blöcke und Stufen aus `access.getTrusteeView`. Blöcke mit `informieren` liefern keine Inhalte.
2. Abschnitte in dieser Reihenfolge:
   1. **Krisenbriefing** – höchstens 10 Einträge aus erlaubten Blöcken (Stufe ≥ `sehen`) mit Priorität `besonders_wichtig` oder `ausdruecklich_unerwuenscht`, sortiert: erst „ausdrücklich unerwünscht“, dann „besonders wichtig“; innerhalb nach Block A–H. Überschrift „Das Wichtigste zuerst“.
   2. **Deine Aufgaben** – Einträge aus Blöcken mit Stufe ≥ `vorbereiten`, gruppiert nach Stufe mit festen Einleitungen:
      - *ausführen* – „Hier setzt du um.“
      - *entscheiden* – „Hier entscheidest du.“
      - *bestätigen* – „Hier bestätigst du, was andere vorbereiten.“
      - *vorbereiten* – „Hier bereitest du vor.“
   3. **Was du wissen solltest** – Einträge aus Blöcken mit Stufe `sehen`, nach Block gegliedert.
   4. **Dokumente** – Dokumente aus erlaubten Blöcken (Stufe ≥ `sehen`), mit Download.
   5. **Wer noch beteiligt ist** – Namen der anderen Vertrauenspersonen und die Bereiche, in denen sie entscheiden oder ausführen (keine E-Mail-Adressen).
   6. **Hinweis** – „Dieses Playbook ersetzt kein Testament und keine Vollmacht. Rechtlich wirksam sind nur formgültige Dokumente.“
3. Jeder Eintrag zeigt Titel, Beschreibung, Badges für Priorität und Verbindlichkeit sowie den Block. Ein Eintrag erscheint nur einmal (Krisenbriefing hat Vorrang; in späteren Abschnitten ein Verweis „siehe oben“).
4. Gelöschte Einträge und Dokumente erscheinen nie. Grundlage ist der **aktuelle** Stand der Akte, nicht die letzte Version.

### Ansicht `/app/fuer-andere/[willFileId]`

5. Nur zugänglich, wenn `emergency.isActive` und der Nutzer Vertrauensperson ist (sonst Seite aus C3 ohne Inhalte bzw. 404).
6. Kopf: „Playbook für Ben Beispiel · für Anna Beispiel“, Zustand des Ernstfalls, Hinweis „Simulation“ bei `is_simulation`.
7. Inhaltsverzeichnis mit Sprungmarken zu den Abschnitten; leere Abschnitte werden ausgelassen.
8. Aufgaben lassen sich lokal abhaken (nur im Browser gespeichert, nicht in der Datenbank – Hinweis „Nur auf diesem Gerät gespeichert“).
9. Knopf „Als PDF speichern“.
10. Komponente `<PlaybookView data={…} preview />` wird von C6 für die Vorschau genutzt (`preview` blendet Downloads und Abhaken aus).

### PDF

11. Serverseitig mit @react-pdf/renderer, gleicher Inhalt und gleiche Reihenfolge wie die Ansicht, ohne Dokumentdateien (nur Liste der Dokumentnamen).
12. Kopfzeile „rdy.“, Fußzeile mit Erstellungsdatum und Seitenzahl. Bei Simulation diagonal und dezent „SIMULATION“ auf jeder Seite.
13. Dateiname `rdy-playbook-<urheber>-<JJJJ-MM-TT>.pdf` (Umlaute umgeschrieben, Leerzeichen als Bindestrich).
14. Schriften eingebettet; Umlaute korrekt.

### Schnittstellen und Protokoll

15. `playbook.build` ist eine reine Funktion über den Daten (gut als Unit-Test prüfbar).
16. Protokoll: `playbook.view`, `playbook.export`, Downloads über `vault.createDownloadUrl` (protokolliert dort). Statistik: `playbook_viewed`, `playbook_exported` (C4).

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9. Alle Routen prüfen über `access.requireTrusteeAccess`; ohne aktiven Ernstfall oder ohne ausreichende Stufe `404`.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| GET | `/api/app/playbook/{willFileId}` | – | `200` Ergebnis von `playbook.build` (protokolliert `playbook.view`) · `404` |
| GET | `/api/app/playbook/{willFileId}/entries/{entryId}` | – | `200` Eintrag, wenn Block ≥ `sehen` · `404` |
| GET | `/api/app/playbook/{willFileId}/pdf` | – | `200` PDF (protokolliert `playbook.export`) · `404` |
| POST | `/api/app/playbook/{willFileId}/documents/{documentId}/download` | – | `200 { url }` über `vault.createDownloadUrl` · `404` |

Die Vorschau (C6) nutzt keine dieser Routen, sondern ruft `playbook.build(…, { assumeActive: true })` serverseitig auf; Downloads sind in der Vorschau nicht möglich.

## Nicht im Umfang

Vorausgefüllte Formulare, Aufgabenstatus auf dem Server, gemeinsame Bearbeitung durch mehrere Vertrauenspersonen, Action Layer.

## Akzeptanzkriterien

- **AK-C7-01** `playbook.build` liefert für Bens Seed-Rechte genau die erwarteten Abschnitte und Einträge (Unit-Test mit festen Seed-Daten).
- **AK-C7-02** Krisenbriefing: höchstens 10 Einträge, Sortierung wie spezifiziert, keine Dopplung in späteren Abschnitten.
- **AK-C7-03** Aufgaben sind nach Stufen gruppiert mit den festen Einleitungen.
- **AK-C7-04** Blöcke mit `informieren` oder `keine` liefern keinerlei Inhalte oder Dokumente.
- **AK-C7-05** Die Ansicht ist nur im aktiven Ernstfall zugänglich; Dokumente lassen sich herunterladen.
- **AK-C7-06** Das PDF enthält dieselben Inhalte in derselben Reihenfolge, Simulationskennzeichnung, korrekte Umlaute und den festgelegten Dateinamen.
- **AK-C7-07** Lokales Abhaken bleibt nach Neuladen auf demselben Gerät erhalten und wird nicht an den Server gesendet.
- **AK-C7-08** Änderungen der Urheberin während eines aktiven Ernstfalls erscheinen beim nächsten Laden.
- **AK-C7-09** Ansicht, Export und Downloads werden protokolliert.
- **AK-C7-10** Datentrennung: Carla und nicht berechtigte Personen erhalten 404 für Ansicht und PDF.
