# rdy. Testversion – Spezifikationen und Testprotokolle

Stand: 14.12.2026 · Phase 0 (MVP light) · Grundlage: Technischer Fahrplan zum MVP, Abschnitt „Umsetzung mit Claude Code“

## Inhalt

| Welle | Cluster | Spezifikation | Testprotokoll | Braucht |
| --- | --- | --- | --- | --- |
| – | Gemeinsame Grundlagen | [specs/00-gemeinsam.md](specs/00-gemeinsam.md) | [tests/00-pflichtpruefungen.md](tests/00-pflichtpruefungen.md) | – |
| 1 | F1 Projektgerüst | [specs/F1-projektgeruest.md](specs/F1-projektgeruest.md) | [tests/F1-projektgeruest.md](tests/F1-projektgeruest.md) | – |
| 1 | F2 Datenmodell | [specs/F2-datenmodell.md](specs/F2-datenmodell.md) | [tests/F2-datenmodell.md](tests/F2-datenmodell.md) | F1 |
| 1 | F3 Anmeldung | [specs/F3-anmeldung.md](specs/F3-anmeldung.md) | [tests/F3-anmeldung.md](tests/F3-anmeldung.md) | F2 |
| 1 | F4 Oberfläche und Testgerüst | [specs/F4-oberflaeche-testgeruest.md](specs/F4-oberflaeche-testgeruest.md) | [tests/F4-oberflaeche-testgeruest.md](tests/F4-oberflaeche-testgeruest.md) | F3 |
| 2 | C1 Willensakte | [specs/C1-willensakte.md](specs/C1-willensakte.md) | [tests/C1-willensakte.md](tests/C1-willensakte.md) | F4 |
| 2 | C2 Dokumente | [specs/C2-dokumente.md](specs/C2-dokumente.md) | [tests/C2-dokumente.md](tests/C2-dokumente.md) | F4 |
| 2 | C3 Vertrauenspersonen und Rechte | [specs/C3-vertrauenspersonen-rechte.md](specs/C3-vertrauenspersonen-rechte.md) | [tests/C3-vertrauenspersonen-rechte.md](tests/C3-vertrauenspersonen-rechte.md) | F4 |
| 2 | C4 Feedback und Statistik | [specs/C4-feedback-statistik.md](specs/C4-feedback-statistik.md) | [tests/C4-feedback-statistik.md](tests/C4-feedback-statistik.md) | F4 |
| 2 | C5 Datenschutz-Grundlagen | [specs/C5-datenschutz-grundlagen.md](specs/C5-datenschutz-grundlagen.md) | [tests/C5-datenschutz-grundlagen.md](tests/C5-datenschutz-grundlagen.md) | F4 |
| 3 | C6 Ernstfall-Simulation | [specs/C6-ernstfall-simulation.md](specs/C6-ernstfall-simulation.md) | [tests/C6-ernstfall-simulation.md](tests/C6-ernstfall-simulation.md) | C1–C5 (Welle 2 vollständig; C3 für Rechte, C4 für die Rückfrage) |
| 3 | C7 Playbook | [specs/C7-playbook.md](specs/C7-playbook.md) | [tests/C7-playbook.md](tests/C7-playbook.md) | C1, C2, C3; für T-C7-08 und T-C7-17 zusätzlich C6 (bis dahin aktiver Ernstfall per Testdaten) |
| optional | C6b Ernstfall-Meldung und Prüfung (nicht Teil der Schätzung, Entscheidung H-02) | [specs/C6b-ernstfall-meldung-pruefung.md](specs/C6b-ernstfall-meldung-pruefung.md) | [tests/C6b-ernstfall-meldung-pruefung.md](tests/C6b-ernstfall-meldung-pruefung.md) | C6 |
| 4 | D1 Inbetriebnahme | [specs/D1-inbetriebnahme.md](specs/D1-inbetriebnahme.md) | [tests/D1-inbetriebnahme.md](tests/D1-inbetriebnahme.md) | alle + Orga |

Für die Testphase: [testphase/personas.md](testphase/personas.md) – Persona-Steckbriefe für Testnutzer (Entwurf, Entscheidung H-01). QS-Bericht: [qs/QS-Pruefbericht-2026-12-14.md](qs/QS-Pruefbericht-2026-12-14.md).

## Ablauf je Cluster

1. **Testagent zuerst:** setzt das Testprotokoll als automatisierte Tests um (ab F4 in `e2e/<cluster>/`). Die Tests sind anfangs rot.
2. **Entwicklungsagent:** baut den Cluster in einem eigenen Branch/Worktree, bis die Tests grün sind.
3. **Testagent prüft unabhängig:** führt Cluster-Tests und Pflichtprüfungen aus, prüft manuelle Fälle, legt Befunde als Issues an.
4. **Entwicklungsagent behebt** die Befunde; zurück zu Schritt 3, bis alles grün ist.
5. **Mensch gibt frei** und merged.

**Zweite Durchsicht für C3 und C6 (Hinweis N-08):** Spezifikationen und Testprotokolle sind gemeinsam entstanden; die Unabhängigkeit des Testagenten gilt nur gegenüber dem Code. Bevor der Testagent für C3 (Rechte) und C6 (Ernstfall) startet, liest deshalb ein Mensch, der an den Dokumenten nicht mitgeschrieben hat, Spezifikation und Testprotokoll gegeneinander und prüft besonders: Wer sieht wann was, und gibt es einen Weg an der Zugriffsprüfung vorbei? Ergebnis als Kommentar im Pull Request des Testagenten.

Die Testprotokolle sind die Referenz. Weicht der Code davon ab, ist der Code falsch – es sei denn, ein Mensch entscheidet, dass Spezifikation und Protokoll angepasst werden. Dann ändert ein Mensch (oder auf ausdrückliche Anweisung ein Agent) beide Dokumente in einem eigenen Pull Request.

## Vorlage: Auftrag an den Entwicklungsagenten

```
Du baust Cluster <ID> der rdy.-Testversion.

Lies zuerst: CLAUDE.md, docs/specs/00-gemeinsam.md, docs/specs/<datei>.md,
docs/tests/<datei>.md und docs/tests/00-pflichtpruefungen.md.

Regeln:
- Arbeite nur in den Ordnern, die die Spezifikation nennt. Änderungen außerhalb
  begründest du im Pull Request.
- Ändere keine Dateien in docs/tests/ und keine Tests in e2e/<cluster>/,
  die der Testagent geschrieben hat. Hältst du einen Test für falsch, schreibe
  das als offene Frage in den Pull Request.
- Ändere das Datenbankschema nicht. Brauchst du eine Änderung, stoppe und
  beschreibe sie.
- Baue die Routen genau wie im Abschnitt „Schnittstellen (HTTP)“ der
  Spezifikation, Änderungen nur über Route Handler (keine Server Actions).
  Verwende die Beschriftungen der Spezifikation und data-testid nach
  00-gemeinsam.md, Regel 6.10.
- Greife auf andere Module nur über deren index.ts zu. Ersetze die
  Platzhalter deines eigenen Moduls, ohne ihre Signatur zu ändern.
- Trage deine Protokoll-Aktionen nur in der audit-actions.ts deines Moduls ein.
- Fertig ist der Cluster, wenn die Definition of Done aus 00-gemeinsam.md erfüllt ist.

Liefere am Ende: Branch, Pull Request mit Beschreibung (gebaut / bewusst nicht /
Änderungen außerhalb des Moduls / offene Fragen).
```

## Vorlage: Auftrag an den Testagenten

```
Du bist der unabhängige Testagent für Cluster <ID> der rdy.-Testversion.
Du kennst den Code der Entwicklung nicht und richtest dich nur nach
docs/specs/<datei>.md, docs/tests/<datei>.md und docs/tests/00-pflichtpruefungen.md.

Phase A (vor der Entwicklung): Setze jeden Testfall des Protokolls als
automatisierten Test in e2e/<cluster>/ um (Playwright bzw. Vitest), mit der
Testfall-ID im Testnamen. Manuelle Fälle (m) listest du in e2e/<cluster>/MANUELL.md.
Halte dich an die Routen aus „Schnittstellen (HTTP)“, an die Selektor-Regel
(00-gemeinsam.md, Regel 6.10) und an die Testisolation aus F4 (Reset je Datei,
eigene Konten über factories für zerstörende Tests, Testhilfen nur aus
e2e/helpers/). Entferne in e2e/00-pflicht/ die test.skip-Markierungen, die auf
diesen Cluster verweisen.

Phase B (nach der Entwicklung): Führe alle Tests des Clusters und die
Pflichtprüfungen aus. Prüfe die manuellen Fälle. Ändere keinen Anwendungscode.

Berichte: Commit-Hash, Tabelle Testfall-ID / Ergebnis (bestanden, fehlgeschlagen,
übersprungen) und je Fehlschlag ein Issue mit Schritten zum Nachstellen,
erwartetem und tatsächlichem Ergebnis.
```
