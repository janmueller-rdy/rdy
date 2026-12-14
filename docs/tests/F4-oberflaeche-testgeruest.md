# Testprotokoll F4 – Oberfläche und Testgerüst

Grundlage: `docs/specs/F4-oberflaeche-testgeruest.md` · Pflichtprüfungen: alle vorhandenen (ab hier automatisiert)

**Voraussetzungen:** F3 abgenommen, Seed geladen.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-F4-01 | 01 | Als Anna jeden Navigationspunkt anklicken. | Jede Seite lädt im App-Layout, aktiver Punkt markiert. „Für andere“ fehlt. |
| T-F4-02 | 01 | Als Ben anmelden. | „Für andere“ ist sichtbar. |
| T-F4-03 | 02 | Start, Anmelden, Registrieren, eine unbekannte URL (404), alle `/app`-Seiten aufrufen. | Testhinweis jeweils sichtbar, exakter Text, kein Schließen-Knopf. |
| T-F4-04 | 02 | Testhinweis per Entwicklerwerkzeug ausblenden, Seite neu laden. | Hinweis wieder da (kein gespeicherter Zustand). |
| T-F4-05 | 03 | Alle Seiten bei 360 px. | Kein horizontales Scrollen; Menü öffnet sich und erreicht alle Punkte. |
| T-F4-06 | 04 | Nur mit Tastatur: anmelden, alle Navigationspunkte erreichen, Kontomenü öffnen, abmelden. | Alles erreichbar, Fokus jederzeit sichtbar, Reihenfolge logisch. |
| T-F4-07 | 05 | axe-core auf allen Seiten (Desktop und Mobil). | Keine Verstöße „critical“/„serious“. |
| T-F4-08 | 06 | `/admin/komponenten` als Admin. | Alle Komponenten sichtbar, inkl. aller Werte von Priorität, Verbindlichkeit, Status und Handlungsstufe mit deutschen Beschriftungen. |
| T-F4-09 | 06 | Beschriftungen der Badges mit `00-gemeinsam.md` vergleichen. | Identisch („ausdrücklich unerwünscht“, „nicht zugänglich machen“ usw.). |
| T-F4-10 | 07 | `pnpm test:e2e` lokal. | Läuft durch; Bericht wird erzeugt. |
| T-F4-11 | 07 | In der CI einen Pull Request öffnen. | Playwright-Schritt läuft, Bericht als Artefakt verfügbar. |
| T-F4-12 | 07 | Je ein Test mit `asAnna`, `asBen`, `asCarla`, `asAdmin`, `asAdmin2`. | Jeweils als richtige Person angemeldet (Name in der Kopfzeile). |
| T-F4-13 | 07 | Zwei Testläufe nacheinander. | Zweiter Lauf startet mit frischem Seed; Ergebnisse unabhängig vom ersten. |
| T-F4-14 | 08 | Ordner `e2e/00-pflicht/` prüfen. | Je ein Test für P-01 bis P-13; übersprungene mit Verweis auf den zuständigen Cluster. |
| T-F4-15 | 09 | Netzwerkprotokoll beim Laden von Start und Übersicht. | Nur Anfragen an die eigene Domain. |
| T-F4-16 | – | Kontrast von Text auf Beige, Weiß auf Petrol, Nebentext prüfen. | Mindestens 4,5 : 1. |
| T-F4-17 | – | 404-Seite und erzwungener 500-Fehler. | Seiten im rdy.-Stil, ohne Stacktrace. |
| T-F4-18 | 10 | Testdatei A löscht Annas Akte per `db`; Testdatei B (danach) prüft P-01 und Annas Einträge. | B ist grün; Anna hat in B wieder alle 16 Einträge. |
| T-F4-19 | 11 | `TEST_DATABASE_URL` auf die Entwicklungsdatenbank zeigen lassen, `resetDb()` aufrufen. | Abbruch mit Meldung, nichts gelöscht. |
| T-F4-20 | 11 | `src/` nach Importen aus `e2e/` und nach Test-Routen durchsuchen. | Keine Treffer. |
| T-F4-21 | 11 | `time.backdate` auf eine Einladung, `factories.createUser`, `createDocuments(…, 50, …)` ausführen. | Zeitstempel geändert; Konto anmeldbar; 50 Zeilen und 50 Objekte im Test-Bucket. |
| T-F4-22 | 12 | Jede Funktion, die die Spezifikationen der Wellen 2 und 3 unter „Schnittstellen für andere Cluster“ nennen, in `src/modules/*/index.ts` suchen. | Alle vorhanden, Platzhalter mit neutralen Werten. |
| T-F4-23 | 12 | In einem Modul einen Import aus einer inneren Datei eines anderen Moduls einfügen, `pnpm lint`. | Fehler. |
| T-F4-23a | 12 | In `src/modules/will/` (außerhalb `ui/`) `import { notFound } from 'next/navigation'` einfügen, `pnpm lint`; dasselbe in `src/modules/playbook/ui/`. | Erst Fehler, dann kein Fehler. |
| T-F4-23b | 12 | Route Handler, deren Modulfunktion `NotFoundError`, `ValidationError` bzw. `ConflictError` wirft. | Antworten `404`, `400` mit Fehlerformat aus Regel 6.9, `409`. |
| T-F4-24 | 13 | `audit.log` mit einer nicht registrierten Aktion aufrufen, `pnpm typecheck`. | Typfehler. Mit `auth.login` kein Fehler. |
| T-F4-25 | 07 | Test mit Tag `@single-admin` und Fixture `asAdmin2`. | Läuft im Projekt `single-admin`; `asAdmin2` ist als Admin2 angemeldet. |

**Abnahme:** alle Testfälle bestanden.
