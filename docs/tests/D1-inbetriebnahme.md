# Testprotokoll D1 – Inbetriebnahme der Testumgebung

Grundlage: `docs/specs/D1-inbetriebnahme.md` · Pflichtprüfungen: alle, gegen die Testumgebung

**Voraussetzungen:** Orga-Vorbedingungen erledigt, Anwendung ausgeliefert. Testkonten in der Testumgebung manuell angelegt (`qa-anna@…`, `qa-ben@…`, `qa-carla@…` mit echten, vom Team kontrollierten Postfächern). Einige Prüfungen sind manuell; sie sind mit (m) markiert.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-D1-01 | 01 | `http://<domain>` und `https://<domain>` aufrufen. | HTTP leitet auf HTTPS um; gültiges Zertifikat. |
| T-D1-02 | 02 | Header prüfen (z. B. `curl -I`, Mozilla Observatory, securityheaders). | HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` vorhanden. |
| T-D1-03 | 02 | Portscan von außen (nur eigener Server). | Offen nur 22, 80, 443. |
| T-D1-04 | 02 | SSH mit Passwort und als `root` versuchen. | Beides abgewiesen. |
| T-D1-05 | 02 | (m) Server-Härtungsskript erneut ausführen. | Läuft ohne Fehler, ändert nichts (idempotent). |
| T-D1-06 | 03 | Registrierungs- und Einladungsmail an Postfächer bei mindestens zwei großen Anbietern (z. B. Gmail, GMX/Web.de); Kopfzeilen prüfen. | Zustellung im Posteingang; SPF, DKIM, DMARC „pass“. |
| T-D1-07 | 04 | Als `qa-anna` PDF hochladen und herunterladen; Prüfsumme vergleichen. | Identisch. |
| T-D1-08 | 04 | Bucket-URLs von `vault`, `exports`, `backups` ohne Zugangsdaten aufrufen. | Zugriff verweigert. |
| T-D1-09 | 04 | Upload von einer fremden Origin (z. B. Testseite auf anderer Domain) versuchen. | Durch CORS blockiert. |
| T-D1-10 | 05 | (m) Absichtlich defektes Image ausliefern (Health-Check schlägt fehl). | Automatische Rückkehr zum vorigen Image; Anwendung bleibt erreichbar. |
| T-D1-11 | 06 | Nach 24 Stunden Bucket `backups` prüfen. | Neuer, verschlüsselter Dump vorhanden; Dumps älter als 14 Tage werden entfernt (per Testdatum prüfen). |
| T-D1-12 | 06 | (m) Wiederherstellung nach `RESTORE.md` auf Probeinstanz. | Daten vollständig, Anmeldung mit Testkonto möglich; Dauer notiert. |
| T-D1-13 | 07 | (m) Anwendung stoppen. | E-Mail des Uptime-Checks innerhalb der eingestellten Frist; nach Start Entwarnung. |
| T-D1-14 | 08 | Ende-zu-Ende-Lauf aller Cluster-Protokolle gegen die Testumgebung mit den QA-Konten (Konfiguration `E2E_BASE_URL`). | Grün, außer als „nur lokal“ markierte Fälle (Seed, Zeitmanipulation in der DB). |
| T-D1-15 | 08 | Pflichtprüfungen P-01 bis P-13 gegen die Testumgebung. | Grün. |
| T-D1-16 | 09 | (m) Probeinstanz mit Daten befüllen, `purge-testphase.ts` ohne `--confirm`, dann mit falschem Domainnamen, dann korrekt. | Erst zwei Abbrüche ohne Änderung; dann alle Tabellen leer (außer Migrationsstand), einschließlich `audit_event`, Buckets leer, Feedback-CSV lokal gespeichert, Zusammenfassung ausgegeben. |
| T-D1-17 | 10 | Secret-Scan über Repo und über das gebaute Image (`docker history`, Dateisystem). | Keine Zugangsdaten. |
| T-D1-18 | – | `/api/health` in Produktion. | 200; Antwort enthält keine internen Details (Versionen, Pfade, Hostnamen). |
| T-D1-19 | – | `pnpm db:seed` in Produktion. | Abbruch. |
| T-D1-20 | – | (m) `BETRIEB.md` von einer zweiten Person befolgen: Logs ansehen, Backup prüfen. | Ohne Rückfragen möglich. |

**Abnahme:** alle Testfälle bestanden. Danach Freigabe für die ersten Testnutzer durch den Gründer.
