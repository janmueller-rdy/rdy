# Testprotokoll F1 – Projektgerüst

Grundlage: `docs/specs/F1-projektgeruest.md` · Pflichtprüfungen: P-07, P-09 (übrige übersprungen)

**Voraussetzungen:** Rechner mit Node LTS, pnpm, Docker. Kein vorheriger Stand des Projekts.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-F1-01 | 01 | Repo frisch klonen, README Schritt für Schritt befolgen, Zeit messen. | Anwendung läuft unter `BETTER_AUTH_URL`; Dauer ≤ 15 Minuten; keine Schritte außerhalb der README nötig. |
| T-F1-02 | 02 | `docker compose up -d`, dann `docker compose ps`. | `postgres`, `garage`, `mailpit` mit Status „healthy“; `garage-init` mit „Exited (0)“; Buckets `vault` und `exports` vorhanden. |
| T-F1-03 | 03 | `GET /api/health`. | 200, Antwort `{"status":"ok","db":"ok","storage":"ok"}`. |
| T-F1-04 | 04 | `docker compose stop postgres`, `GET /api/health`; danach Postgres starten, Garage stoppen, erneut aufrufen. | Erst 503 mit `"db":"error"`, dann 503 mit `"storage":"error"`. Kein Absturz der Anwendung. |
| T-F1-05 | 05 | `DATABASE_URL` aus `.env` entfernen, `pnpm dev`. | Start bricht ab; Meldung nennt `DATABASE_URL`. |
| T-F1-06 | 05 | Jede Pflichtvariable aus `.env.example` einzeln entfernen. | Jede fehlende Variable führt zu einer Meldung mit ihrem Namen. |
| T-F1-07 | 06 | In eine Komponente `<p>Upsell</p>` einfügen, `pnpm check:words`. | Exit-Code 1, Ausgabe nennt Datei und Zeile. |
| T-F1-08 | 06 | In einen String `"ready."` einfügen, `pnpm check:words`. | Exit-Code 1 mit Fundstelle. |
| T-F1-09 | 06 | Eine Variable `leadTime` im Code anlegen, `pnpm check:words`. | Exit-Code 0 (Bezeichner werden nicht geprüft). |
| T-F1-10 | 06 | Ohne verbotene Begriffe `pnpm check:words`. | Exit-Code 0. |
| T-F1-11 | 07 | Ohne Zugangsschlüssel per HTTP ein Objekt aus `vault` und `exports` abrufen bzw. die Bucket-Liste abrufen. | Zugriff verweigert. |
| T-F1-12 | 07 | Über `storage.putUrl` eine Datei hochladen, über `storage.getUrl` laden. | Inhalt identisch. |
| T-F1-13 | 08 | `sendMail` mit Testempfänger aufrufen (Unit-Test oder Skript). | Mail in Mailpit sichtbar, Betreff und Text korrekt. |
| T-F1-14 | 09 | Pull Request mit absichtlichem Lint-Fehler öffnen. | CI schlägt fehl; nach Korrektur grün. |
| T-F1-15 | 09 | Pull Request mit einer Datei, die einen erfundenen AWS-Schlüssel enthält. | gitleaks-Schritt schlägt fehl. |
| T-F1-16 | 10 | `CLAUDE.md` und `README.md` lesen. | Alle in der Spezifikation genannten Inhalte vorhanden. |
| T-F1-17 | – | `pnpm typecheck`, `pnpm lint`, `pnpm build`. | Ohne Fehler. |
| T-F1-18 | 11 | `pnpm list --depth 0`, `node -v`, `pnpm -v`, `docker-compose.yml` lesen. | Hauptversionen wie in der Versionstabelle von `00-gemeinsam.md`; jedes Image mit Versions-Tag, keines mit `latest`; `pnpm-lock.yaml` eingecheckt. |

**Abnahme:** alle Testfälle bestanden.
