# C1 – Willensakte

Welle 2 · Braucht: F4 · Parallel: ja (mit C2–C5) · Modul: `src/modules/will`, Routen `src/app/(app)/app/willensakte/**`

## Ziel

Die Urheberin erfasst ihren Willen geführt entlang der acht Themenblöcke, ordnet jeden Wunsch ein und hält Stände als Versionen fest. Testnutzer sollen erleben, dass rdy. hilft, Gedanken zu ordnen, ohne sie zu überfordern.

## Umfang

### Übersicht `/app/willensakte`

1. Acht Karten für die Blöcke A–H mit Name, einem Satz Erklärung, Anzahl Einträge und Zustand: „noch nicht begonnen“ (0 Einträge), „begonnen“ (≥ 1 Eintrag), „abgeschlossen“ (`will_block_state.done = true`).
2. Fortschritt oben: „3 von 8 Bereichen abgeschlossen“. Kein Prozentwert, keine Gamification.
3. Knopf „Stand festhalten“ und Link „Frühere Stände“.

### Block-Seite `/app/willensakte/[block]`

4. Kopf mit Blockname, Erklärung und **Leitfragen** (als ruhige Anregung, nicht als Pflichtfelder):

| Block | Leitfragen |
| --- | --- |
| A Medizinischer Wille | Welche Behandlungen möchtest du, wenn du nicht mehr selbst entscheiden kannst? · Was ist dir wichtiger: möglichst lange leben oder möglichst gut leben? · Gibt es eine Patientenverfügung, und wo liegt sie? |
| B Vertrauensstruktur | Wer soll für dich sprechen, wenn du es nicht kannst? · Wem vertraust du bei Gesundheit, wem bei Geld? |
| C Wer informiert wird | Wer soll als Erstes erfahren, wenn dir etwas passiert? · Wer soll ausdrücklich nicht informiert werden? |
| D Letzte Lebensphase | Wo möchtest du deine letzte Zeit verbringen? · Wer soll bei dir sein, und was soll dich umgeben? |
| E Organe und Körper | Wie stehst du zur Organspende? · Was soll nach deinem Tod mit deinem Körper geschehen? |
| F Verantwortung für andere | Für wen oder was trägst du Verantwortung – Kinder, Angehörige, Tiere? · Wer soll das übernehmen? |
| G Dokumente | Welche wichtigen Dokumente gibt es, und wo liegen sie? |
| H Was ausdrücklich nicht passieren soll | Was soll auf keinen Fall geschehen? |

4a. In den Blöcken A, D und E (Gesundheit, letzte Lebensphase, Körper) zusätzlich ein ruhiger Hinweis über den Leitfragen: „Bitte trage hier die Wünsche deiner Testperson ein, nicht deine eigenen.“ Auf der Übersicht einmal oberhalb der Karten: „Du spielst in diesem Test eine erfundene Person. Alles, was du einträgst, gehört zu ihr.“ (Entscheidung H-01, `00-gemeinsam.md` Abschnitt 1.)
5. In den Blöcken A, B und G ein Hinweis: „Einträge hier ersetzen keine Patientenverfügung, Vorsorgevollmacht oder kein Testament. Rechtlich wirksam sind nur formgültige Dokumente.“
6. Liste der Einträge, sortiert nach `sort_index`, mit Titel, gekürztem Text, Badges für Priorität, Verbindlichkeit und Status. Reihenfolge per Hoch/Runter-Knöpfen änderbar (kein Drag & Drop nötig).
7. Knopf „Eintrag hinzufügen“ und Schalter „Diesen Bereich als abgeschlossen markieren“.

### Eintrag anlegen und bearbeiten (Dialog oder eigene Seite)

8. Felder:
   - Titel (Pflicht, 1–120 Zeichen)
   - Beschreibung (optional, bis 5000 Zeichen, Zeichenzähler)
   - Willenskategorie (Pflicht, Auswahl mit kurzer Erklärung je Wert)
   - Priorität (Pflicht)
   - Verbindlichkeit (Pflicht) mit Erklärung: *verbindlich* – „So soll es geschehen.“ · *leitend* – „Daran sollen sich andere orientieren.“ · *optional* – „Ein Wunsch, kein Auftrag.“
   - Status (Standard „offen“)
9. In Block H ist die Priorität „ausdrücklich unerwünscht“ vorausgewählt.
10. Bearbeiten ändert `updated_at`; Löschen fragt nach („Eintrag entfernen? Frühere festgehaltene Stände bleiben unverändert.“) und setzt `deleted_at`.

### Versionen

11. „Stand festhalten“ öffnet einen Dialog mit optionaler Notiz (bis 200 Zeichen) und legt `will_version` mit der nächsten Nummer und einem Snapshot aller nicht gelöschten Einträge und Blockzustände an.
12. `/app/willensakte/versionen`: Liste mit Nummer, Datum, Notiz, Anzahl Einträge. Klick zeigt den Stand schreibgeschützt, gegliedert nach Blöcken.
13. Auf der Übersicht steht „Zuletzt festgehalten am …“ bzw. „Noch kein Stand festgehalten“.

### Schnittstellen für andere Cluster

14. `will.getSummary(willFileId)` → `{ blocksDone, blocksStarted, entryCount, lastVersionAt }` (für die Übersicht aus F4).
15. `will.listEntries(willFileId, { blocks })` → nicht gelöschte Einträge der genannten Blöcke (für C3/C6/C7; Zugriffsprüfung macht der Aufrufer).
16. Protokoll: `will.entry.create`, `will.entry.update`, `will.entry.delete`, `will.version.create`, `will.block.done`.

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9. Alle Routen wirken nur auf die eigene Akte; IDs fremder Akten liefern `404`.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| GET | `/api/app/will/entries?block=<A–H>` | – | `200` Liste |
| POST | `/api/app/will/entries` | `{ block, title, body?, category, priority, binding, status? }` | `201` · `400` |
| PATCH | `/api/app/will/entries/{id}` | Teilmenge der Felder außer `block` | `200` · `400` · `404` |
| DELETE | `/api/app/will/entries/{id}` | – | `204` · `404` |
| POST | `/api/app/will/entries/{id}/move` | `{ direction: "up" \| "down" }` | `200` · `404` |
| PUT | `/api/app/will/blocks/{block}` | `{ done: boolean }` | `200` |
| GET | `/api/app/will/versions` | – | `200` Liste |
| POST | `/api/app/will/versions` | `{ note? }` | `201` · `400` |
| GET | `/api/app/will/versions/{id}` | – | `200` · `404` |
| PUT, PATCH, DELETE | `/api/app/will/versions/{id}` | – | `405` (eigene) · `404` (fremde) |

## Nicht im Umfang

Dokumente in Blöcken anzeigen (C2/C7), KI-Vorschläge, Konsistenzprüfung, Vergleich zweier Versionen, Wiederherstellen einer Version.

## Akzeptanzkriterien

- **AK-C1-01** Übersicht zeigt acht Blöcke mit korrekter Anzahl und korrektem Zustand.
- **AK-C1-02** Jede Block-Seite zeigt Name, Erklärung und die Leitfragen aus der Tabelle; A, B und G zusätzlich den Rechtshinweis.
- **AK-C1-03** Einträge lassen sich mit allen Pflichtfeldern anlegen, bearbeiten und entfernen; Validierung mit verständlichen Meldungen.
- **AK-C1-04** In Block H ist „ausdrücklich unerwünscht“ vorausgewählt.
- **AK-C1-05** Reihenfolge lässt sich ändern und bleibt nach Neuladen erhalten.
- **AK-C1-06** Block als abgeschlossen markieren und zurücknehmen wirkt sich auf die Übersicht aus.
- **AK-C1-07** „Stand festhalten“ erzeugt eine Version mit fortlaufender Nummer; spätere Änderungen verändern sie nicht.
- **AK-C1-08** Frühere Stände sind schreibgeschützt einsehbar.
- **AK-C1-09** Alle Aktionen erscheinen im Protokoll.
- **AK-C1-10** Datentrennung: Carla kann Annas Einträge und Versionen weder sehen noch ändern (404).
- **AK-C1-11** Die Oberfläche enthält keine verbotenen Begriffe und keine Ausrufezeichen.
- **AK-C1-12** Der Persona-Hinweis steht auf der Übersicht und in den Blöcken A, D und E, in keinem anderen Block.
