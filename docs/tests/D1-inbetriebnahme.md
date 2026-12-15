# Testprotokoll D1 – Inbetriebnahme der Testumgebung

Grundlage: `docs/specs/D1-inbetriebnahme.md` · Pflichtprüfungen: alle, gegen die Testumgebung

**Voraussetzungen:** Orga-Vorbedingungen erledigt, Anwendung ausgeliefert. Testkonten in der Testumgebung manuell angelegt (`qa-anna@…`, `qa-ben@…`, `qa-carla@…` mit echten, vom Team kontrollierten Postfächern). Einige Prüfungen sind manuell; sie sind mit (m) markiert.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-D1-01 | 01 | `http://<domain>` und `https://<domain>` aufrufen. | HTTP leitet auf HTTPS um; gültiges Zertifikat. |
| T-D1-02 | 02 | Header prüfen (z. B. `curl -I`, Mozilla Observatory, securityheaders). | HSTS, CSP mit Nonce (bei zwei Aufrufen verschieden, ohne `unsafe-inline`/`unsafe-eval` bei Skripten), `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` vorhanden; keine CSP-Verstöße in der Konsole beim Durchklicken der Hauptseiten. |
| T-D1-02a | 02 | Netzwerkprotokoll beim Aufruf mehrerer Seiten; Ports des Servers von außen; `https://statistik.<domain>`. | Statistik nur über `/stats/**` der App-Domain; Umami hat keinen öffentlichen Port und keine eigene Subdomain. |
| T-D1-03 | 02 | Portscan von außen (nur eigener Server). | Offen nur 22, 80, 443. |
| T-D1-04 | 02 | SSH mit Passwort und als `root` versuchen. | Beides abgewiesen. |
| T-D1-05 | 02 | (m) Server-Härtungsskript erneut ausführen. | Läuft ohne Fehler, ändert nichts (idempotent). |
| T-D1-06 | 03 | Registrierungs- und Einladungsmail an Postfächer bei mindestens zwei großen Anbietern (z. B. Gmail, GMX/Web.de); Kopfzeilen prüfen. | Zustellung im Posteingang; SPF, DKIM, DMARC „pass“. |
| T-D1-07 | 04 | Als `qa-anna` PDF hochladen und herunterladen; Prüfsumme vergleichen. | Identisch. |
| T-D1-07a | 04 | Upload-Adresse für eine kleine Datei anfordern und per `curl` eine größere Datei bzw. einen anderen `Content-Type` an IONOS senden. | IONOS lehnt beide ab (sonst Umstellung auf Presigned POST laut C2 Nr. 4). |
| T-D1-07b | 02 | (m) Bucket-Einstellungen bei IONOS ansehen; auf dem Server `lsblk -f` und Einhängepunkt des Postgres-Volumes prüfen. | Serverseitige Verschlüsselung aktiv (oder Lücke in `BETRIEB.md` vermerkt); Postgres-Daten auf einem `crypto_LUKS`-Datenträger. |
| T-D1-08 | 04 | Bucket-URLs von `vault`, `exports`, `backups` ohne Zugangsdaten aufrufen. | Zugriff verweigert. |
| T-D1-09 | 04 | Upload von einer fremden Origin (z. B. Testseite auf anderer Domain) versuchen. | Durch CORS blockiert. |
| T-D1-10 | 05 | (m) Absichtlich defektes Image ausliefern (Health-Check schlägt fehl). | Automatische Rückkehr zum vorigen Image; Anwendung bleibt erreichbar. |
| T-D1-10a | 10 | GitHub-Secrets und Workflows des Repositorys durchsehen. | Keine Server-, SSH-, IONOS- oder SMTP-Zugangsdaten bei GitHub; der Workflow baut nur und legt das Image in der GitHub Container Registry ab. |
| T-D1-10b | – | `docker inspect` der Container; Caddy-Zugriffsprotokoll ansehen; (m) nach 8 Tagen ältesten Log-Eintrag prüfen. | Log-Rotation gesetzt; IP-Adressen gekürzt; keine Einträge älter als 7 Tage; keine E-Mail-Adressen oder Tokens in den Anwendungslogs. |
| T-D1-10c | – | `/impressum` in Produktion. | Echte Angaben nach § 5 DDG, keine Platzhalter mehr. |
| T-D1-11 | 06 | Nach 24 Stunden Bucket `backups` prüfen. | Neuer, verschlüsselter Dump vorhanden; Dumps älter als 14 Tage werden entfernt (per Testdatum prüfen). |
| T-D1-12 | 06 | (m) Wiederherstellung nach `RESTORE.md` auf Probeinstanz. | Daten vollständig, Anmeldung mit Testkonto möglich; Dauer notiert. |
| T-D1-13 | 07 | (m) Anwendung stoppen. | E-Mail des Uptime-Checks innerhalb der eingestellten Frist; nach Start Entwarnung. |
| T-D1-14 | 08 | Ende-zu-Ende-Lauf aller Cluster-Protokolle gegen die Testumgebung mit den QA-Konten (Konfiguration `E2E_BASE_URL`). | Grün, außer als „nur lokal“ markierte Fälle (Seed, Zeitmanipulation in der DB). |
| T-D1-15 | 08 | Pflichtprüfungen P-01 bis P-14 gegen die Testumgebung. | Grün. |
| T-D1-16 | 09 | (m) Probeinstanz mit Daten befüllen, `purge-testphase.ts` ohne `--confirm`, dann mit falschem Domainnamen, dann korrekt. | Erst zwei Abbrüche ohne Änderung; dann alle Tabellen leer (außer Migrationsstand), einschließlich `audit_event`, `mail_throttle` und `login_throttle`, Umami-Datenbank leer, Server-Protokolle gelöscht, Buckets leer, Feedback-CSV lokal gespeichert, Zusammenfassung ausgegeben. |
| T-D1-17 | 10 | Secret-Scan über Repo und über das gebaute Image (`docker history`, Dateisystem). | Keine Zugangsdaten. |
| T-D1-18 | – | `/api/health` in Produktion. | 200; Antwort enthält keine internen Details (Versionen, Pfade, Hostnamen). |
| T-D1-19 | – | `pnpm db:seed` in Produktion. | Abbruch. |
| T-D1-20 | – | (m) `BETRIEB.md` von einer zweiten Person befolgen: Logs ansehen, Backup prüfen. | Ohne Rückfragen möglich. |

**Abnahme:** alle Testfälle bestanden. Danach Freigabe für die ersten Testnutzer durch den Gründer.
