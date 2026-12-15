# F4 – Oberfläche und Testgerüst

Welle 1 · Braucht: F3 · Parallel: nein · Grundlage: `00-gemeinsam.md`

## Ziel

Ein einheitlicher App-Rahmen mit rdy.-Gestaltung, gemeinsamen Komponenten und Platzhalterseiten, in die die Cluster der Welle 2 ihre Funktionen einsetzen. Dazu das vollständige End-to-End-Testgerüst und die automatisierten Pflichtprüfungen.

## Umfang

### Gestaltung

1. **Design-Tokens** in `tailwind.config` und CSS-Variablen. Vorläufige Werte, bis die Markengestaltung sie bestätigt:

| Token | Wert | Verwendung |
| --- | --- | --- |
| `--rdy-bg` | `#F5F0E8` (warmes Beige) | Seitenhintergrund |
| `--rdy-surface` | `#FFFDF9` | Karten, Dialoge |
| `--rdy-ink` | `#1A1A1A` | Text |
| `--rdy-ink-muted` | `#5C5A55` | Nebentext |
| `--rdy-primary` | `#0E5C63` (Petrol-Teal) | Hauptaktionen, Links |
| `--rdy-accent` | `#B08D3C` (Gold) | sparsame Akzente, nie für Text auf Beige |
| `--rdy-border` | `#E2DACB` | Linien |
| `--rdy-danger` | `#9B2C2C` | Löschen, Fehler |

   Alle Kombinationen Text/Hintergrund erfüllen WCAG AA. Keine Verläufe, keine Schatten über `shadow-sm`.
2. **Schrift:** eine ruhige Sans-Serif (z. B. Inter), selbst gehostet, keine externen Schriftdienste.
3. **Wortmarke:** „rdy.“ als Text in der Kopfzeile, Punkt in `--rdy-primary`.

### Rahmen und Navigation

4. **Layout `/app`:** Kopfzeile mit Wortmarke und Kontomenü (Einstellungen, Abmelden), Navigation links (ab 1024 px) bzw. als Menü (darunter):
   - Übersicht (`/app`)
   - Willensakte (`/app/willensakte`)
   - Dokumente (`/app/dokumente`)
   - Vertrauenspersonen (`/app/vertrauenspersonen`)
   - Ernstfall (`/app/ernstfall`)
   - Für andere (`/app/fuer-andere`) – nur sichtbar, wenn der Nutzer Vertrauensperson ist
   - Protokoll (`/app/protokoll`)
   - Einstellungen (`/app/einstellungen`)
5. **Testhinweis:** fest oben auf jeder Seite (öffentlich und angemeldet), nicht schließbar, Text: „Testumgebung – bitte keine echten Dokumente oder persönlichen Daten eingeben.“
6. **Platzhalterseiten** für alle Navigationspunkte mit `EmptyState` („Dieser Bereich entsteht gerade.“). Die Cluster ersetzen sie.
7. **Übersicht `/app`:** Begrüßung mit Namen, Karten zu Willensakte, Dokumente, Vertrauenspersonen mit Platzhalterzahlen. Die Cluster liefern später die Zahlen über eine Funktion je Modul (`getSummary()`), F4 definiert die Schnittstelle.
8. **Öffentliche Seiten** aus F3 auf das neue Layout umstellen. Startseite `/`: ein Satz zu rdy., Knöpfe „Anmelden“ und „Registrieren“.
9. **Fehlerseiten:** 404 und 500 im rdy.-Stil, ohne technische Details.

### Komponenten (`src/components/ui`)

10. Auf Basis von shadcn/ui, an Tokens angepasst: `Button` (primär, sekundär, Gefahr), `Input`, `Textarea`, `Select`, `Checkbox`, `RadioGroup`, `Card`, `Dialog` (mit Bestätigungsvariante), `Toast`, `Badge`, `EmptyState`, `Tooltip`, `PageHeader`, `FormField` (Beschriftung, Hilfetext, Fehlermeldung).
11. **Badges für Werte** aus `00-gemeinsam.md`: `PriorityBadge`, `BindingBadge`, `StatusBadge`, `LevelBadge` mit festen deutschen Beschriftungen. Die Anzeige-Texte liegen zentral in `src/lib/labels.ts`.

### Modul-Schnittstellen

11a. **Platzhalter** `src/modules/<modul>/index.ts` für alle Module aus `00-gemeinsam.md`, Abschnitt 3, mit allen Funktionen, die die Spezifikationen der Wellen 2 und 3 unter „Schnittstellen für andere Cluster“ nennen. Platzhalter liefern neutrale Werte (`isActive` → `false`, `getState` → `null`, `getSummary` → Nullwerte, `track` und `askAfterSimulation` tun nichts) und tragen einen Kommentar mit dem zuständigen Cluster.
11b. **Protokoll-Registry** `src/modules/audit/registry.ts` und je Modul eine leere `audit-actions.ts` (Regel in `00-gemeinsam.md`, Abschnitt 3). F4 trägt die Aktionen aus F3 (`auth.*`) ein.

### Testgerüst

12. **Playwright** mit:
    - Projekten für Desktop (1280 px) und Mobil (360 px)
    - Fixtures `asAnna`, `asBen`, `asCarla`, `asAdmin`, `asAdmin2` (Anmeldung über gespeicherten Sitzungszustand)
    - eigener Test-Datenbank (`TEST_DATABASE_URL`, eigene Buckets mit Präfix `test-`), konfiguriert in `.env.test`
    - Hilfsfunktion `mailpit.lastMailTo(email)` zum Lesen von Mails
    - axe-core-Integration (`expectNoA11yViolations(page)`)
13. **Testisolation** (verbindlich für alle Cluster):
    - Vor **jeder Testdatei** wird die Test-Datenbank zurückgesetzt und neu geseedet (`resetDb()` in `beforeAll`). Tests innerhalb einer Datei laufen nacheinander in der Reihenfolge des Testprotokolls (`test.describe.configure({ mode: 'serial' })`); Dateien laufen nacheinander (`workers: 1`). Vitest-Integrationstests entsprechend (`fileParallelism: false`).
    - Steht in einem Testfall „Frischer Seed“, ruft der Test `resetDb()` selbst auf.
    - Tests, die Seed-Konten in ihrem Wesen verändern (löschen, zu Vertrauenspersonen anderer machen), verwenden stattdessen eigene Konten aus `factories.createUser()` – Ausnahme nur, wo das Testprotokoll ausdrücklich ein Seed-Konto verlangt und danach `resetDb()` folgt.
    - Optional später: Parallelisierung über je eine Datenbank pro Worker. Bis dahin hat Verlässlichkeit Vorrang vor Laufzeit.
14. **Testhilfen** in `e2e/helpers/` (auch von Vitest nutzbar), **niemals als Route oder Code in `src/`**:
    - `db` – direkter SQL-Zugriff auf die Test-Datenbank; bricht ab, wenn `TEST_DATABASE_URL` fehlt oder nicht auf `rdy_test` zeigt
    - `resetDb()` – Tabellen leeren (mit `rdy.allow_audit_delete`), Test-Buckets leeren, Seed laden
    - `time.backdate(table, id, column, interval)` – Zeitstempel zurücksetzen (für Ablauf von Links, Einladungen, Exporten, ausstehenden Uploads)
    - `factories` – `createUser({ name, email, verified })`, `createEntries(willFileId, n, values)`, `createDocuments(willFileId, n, sizeBytes)` (legt Zeilen und Objekte direkt an), `createTrustee(ownerParty, email, levels)`, `createEmergency(willFileId, state)`
    - `SEED` – Re-Export der festen IDs aus `src/db/seed/ids.ts`
    - **Ein-Admin-Konfiguration:** zusätzliches Playwright-Projekt `single-admin` mit eigenem Webserver (anderer Port, `ADMIN_EMAILS=admin@example.test`); nur Tests mit dem Tag `@single-admin` laufen dort.
15. **Pflichtprüfungen automatisieren** in `e2e/00-pflicht/` (P-01 bis P-14 aus `docs/tests/00-pflichtpruefungen.md`). Für P-14 eine automatische Fixture in `e2e/helpers/`, die in jedem Test Konsolenmeldungen zu CSP-Verstößen sammelt und den Test dann fehlschlagen lässt. Prüfungen für noch fehlende Funktionen werden mit `test.skip` und Verweis auf den Cluster markiert. **Der Testagent** des jeweiligen Clusters entfernt dessen `skip`s in Phase A; der Entwicklungsagent ändert diese Dateien nicht.
16. **CI erweitern:** Docker-Dienste starten, migrieren, seeden, Playwright (beide Projekte) ausführen, Bericht als Artefakt speichern.

## Nicht im Umfang

Fachfunktionen der Welle 2 und 3.

## Akzeptanzkriterien

- **AK-F4-01** Alle Navigationspunkte führen zu einer Seite im neuen Layout; „Für andere“ erscheint nur für Ben.
- **AK-F4-02** Der Testhinweis steht auf jeder Seite, auch auf 404 und Anmeldeseiten, und lässt sich nicht entfernen.
- **AK-F4-03** Layout funktioniert bei 360 px ohne horizontales Scrollen; Navigation über Menü erreichbar.
- **AK-F4-04** Alle Seiten sind vollständig per Tastatur bedienbar; Fokus sichtbar.
- **AK-F4-05** axe-core meldet auf allen vorhandenen Seiten keine Verstöße „critical“ oder „serious“.
- **AK-F4-06** Alle Komponenten aus Punkt 10 und 11 existieren und werden auf einer internen Seite `/admin/komponenten` gezeigt.
- **AK-F4-07** Playwright läuft lokal mit `pnpm test:e2e` und in der CI; Fixtures für alle fünf Konten funktionieren.
- **AK-F4-08** Die Pflichtprüfungen sind als Tests angelegt; vorhandene Funktionen werden geprüft, fehlende sind übersprungen.
- **AK-F4-09** Keine externen Anfragen beim Laden der Seiten (Schriften, Skripte, Bilder nur von der eigenen Domain).
- **AK-F4-10** Testisolation wirkt: Eine Testdatei, die Anna löscht, beeinflusst die Ergebnisse folgender Testdateien nicht.
- **AK-F4-11** Alle Testhilfen aus Nr. 14 existieren, liegen ausschließlich unter `e2e/helpers/` und verweigern den Betrieb gegen eine andere Datenbank als die Test-Datenbank.
- **AK-F4-12** Alle Modul-Platzhalter aus Nr. 11a existieren mit den Signaturen der Spezifikationen; `pnpm typecheck` ist grün, wenn ein Modul ausschließlich über `index.ts` anderer Module zugreift (ESLint-Regel gegen tiefe Importe aus fremden Modulen). Dieselbe Regel verbietet in `src/modules/**` außerhalb von `ui/` und `pdf/` Importe aus `next`, `next/*`, `react` und `react-dom` (Regel „Module ohne Framework“); die Fehlerklassen `NotFoundError`, `ValidationError`, `ConflictError` und ihre Übersetzung in HTTP-Codes liegen in F4 bereit.
- **AK-F4-13** Die Registry sammelt Aktionen aus allen `audit-actions.ts`; `audit.log` akzeptiert nur dort eingetragene Aktionen (Typfehler sonst).
