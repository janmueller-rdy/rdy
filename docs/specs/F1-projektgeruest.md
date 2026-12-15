# F1 – Projektgerüst

Welle 1 · Braucht: – · Parallel: nein · Grundlage: `00-gemeinsam.md`

## Ziel

Ein leeres, lauffähiges Projekt, das jede weitere Session ohne Rückfragen aufsetzen und starten kann. Nach F1 läuft die Anwendung lokal mit Datenbank, S3-Speicher und Mail-Postfach.

## Umfang

1. **Next.js-Projekt** mit App Router, TypeScript `strict`, pnpm, Tailwind CSS, ESLint und Prettier.
2. **Ordnerstruktur** wie in `00-gemeinsam.md`, Abschnitt 3. Leere Modulordner enthalten je eine `README.md` mit einem Satz zum Zweck.
3. **`docker-compose.yml`** für die lokale Entwicklung:
   - `postgres` (Version 18, Image mit Versions-Tag), Volume, Healthcheck
   - `garage` (S3-kompatibel), mit Init-Skript, das die Buckets `vault` und `exports` sowie einen Zugangsschlüssel anlegt. Das offizielle Image `dxflrs/garage` enthält voraussichtlich nur das Programm, keine Shell (vor dem Bau prüfen). Deshalb: Healthcheck in Exec-Form ohne Shell (`["CMD", "/garage", "status"]`), und das Init-Skript läuft in einem eigenen kurzlebigen Dienst `garage-init` (kleines Image mit Shell, ruft die Garage-Admin-API bzw. `garage` über das Docker-Netz auf, `depends_on` mit `condition: service_healthy`). Die Anwendung wartet auf `garage-init` mit `condition: service_completed_successfully` (Hinweis N-07).
   - `mailpit` (SMTP auf 1025, Weboberfläche auf 8025)
4. **`.env.example`** mit allen Variablen und einer Zeile Erklärung je Variable, mindestens: `DATABASE_URL`, `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET_VAULT`, `S3_BUCKET_EXPORTS`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, `ADMIN_EMAILS`, `SEED_PASSWORD`, `TEST_DATABASE_URL`, `ANALYTICS_ENABLED`, `UMAMI_INTERNAL_URL`. Die Namen von Better Auth werden unverändert übernommen (Better Auth liest sie selbst); `BETTER_AUTH_URL` ist zugleich die öffentliche Adresse der Anwendung für Links in E-Mails. `src/lib/env.ts` prüft alle Variablen beim Start mit zod und bricht mit verständlicher Meldung ab, wenn eine fehlt (Entscheidung M-07).
5. **Konfigurationsmodul** `src/lib/env.ts`: liest und prüft alle Variablen beim Start (z. B. mit zod). Fehlt eine Pflichtvariable, bricht der Start mit klarer Meldung ab.
6. **Speicher-Client** `src/lib/storage.ts`: S3-Client mit Funktionen `putUrl`, `getUrl`, `head`, `remove`, `readRange`. Keine anbieterspezifischen Funktionen.
7. **Mail-Modul** `src/lib/mail.ts`: Funktion `sendMail({to, subject, text, html})` über SMTP. Vorlagen folgen in den Clustern.
8. **Health-Endpunkt** `GET /api/health`: prüft Datenbank und Speicher. Antwort `200 {"status":"ok","db":"ok","storage":"ok"}` oder `503` mit dem fehlerhaften Teil auf `"error"`.
9. **Startseite** `/`: Platzhalter mit Wortmarke „rdy.“.
10. **Skripte** in `package.json`: `dev`, `build`, `start`, `lint`, `typecheck`, `test`, `test:e2e` (darf in F1 leer sein), `db:generate`, `db:migrate`, `db:reset` (Datenbank leeren und neu migrieren; bricht bei `NODE_ENV=production` ab), `db:seed` (leer in F1), `check:words`.
11. **Wortprüfung** `scripts/check-words.ts`: durchsucht `src/**/*.{tsx,ts,md}` außer Kommentaren und Bezeichnern, sowie Vorlagen in `src/**/templates/**`, nach den verbotenen Begriffen aus `00-gemeinsam.md` (ganze Wörter, Groß- und Kleinschreibung beachten wie dort angegeben) und nach „ready.“. Gibt Datei und Zeile aus, Exit-Code 1 bei Treffern. Pragmatische Umsetzung: geprüft werden Zeichenketten-Literale und JSX-Text.
12. **`CLAUDE.md`** im Projektwurzelverzeichnis mit: Kurzbeschreibung rdy., Verweis auf `docs/specs/00-gemeinsam.md`, Befehle zum Starten und Testen, die Regeln aus Abschnitt 6 von `00-gemeinsam.md` in Kurzform, Hinweis „Testprotokolle in `docs/tests/` nie ändern“.
13. **`README.md`** mit Einrichtung in nummerierten Schritten (Voraussetzungen: Node.js und pnpm in den Versionen aus `00-gemeinsam.md` Abschnitt 2, Docker).
16. **Versionen festhalten:** `.nvmrc`, `engines` und `packageManager` in `package.json`, `pnpm-lock.yaml` eingecheckt, Docker-Images mit Versions-Tag. Vor dem ersten Commit jede Hauptversion aus `00-gemeinsam.md` gegen die Paketquelle prüfen; Abweichungen als Frage an den Menschen, nicht eigenmächtig.
14. **CI** (GitHub Actions): bei jedem Pull Request `lint`, `typecheck`, `test`, `check:words`, Secret-Scan mit gitleaks.
15. **`.gitignore`** schließt `.env`, `node_modules`, Build-Ordner und lokale Volumes aus.

## Nicht im Umfang

Datenbanktabellen (F2), Anmeldung (F3), Gestaltung und Komponenten (F4), Playwright (F4).

## Akzeptanzkriterien

- **AK-F1-01** Ein frischer Klon lässt sich nach README in höchstens 15 Minuten starten.
- **AK-F1-02** `docker compose up -d` startet alle drei dauerhaften Dienste; alle melden „healthy“; `garage-init` hat sich mit Code 0 beendet.
- **AK-F1-03** `/api/health` liefert 200 mit `db` und `storage` auf `ok`, wenn alles läuft.
- **AK-F1-04** Ist Postgres gestoppt, liefert `/api/health` 503 mit `"db":"error"`; ist Garage gestoppt, `"storage":"error"`.
- **AK-F1-05** Fehlt `DATABASE_URL`, bricht `pnpm dev` mit einer Meldung ab, die die Variable nennt.
- **AK-F1-06** `pnpm check:words` findet einen absichtlich eingefügten Begriff „Upsell“ in einem JSX-Text und „ready.“ in einem String und endet mit Exit-Code 1; ohne Treffer mit 0.
- **AK-F1-07** Die Buckets `vault` und `exports` existieren nach dem Start und sind nicht öffentlich lesbar.
- **AK-F1-08** Eine Mail über `sendMail` erscheint in Mailpit.
- **AK-F1-09** CI läuft bei einem Pull Request und schlägt bei einem Lint-Fehler fehl.
- **AK-F1-10** `CLAUDE.md` und `README.md` existieren mit den genannten Inhalten.
- **AK-F1-11** Installierte Hauptversionen entsprechen der Versionstabelle in `00-gemeinsam.md`; kein Docker-Image ohne Versions-Tag.
