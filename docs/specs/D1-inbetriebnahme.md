# D1 – Inbetriebnahme der Testumgebung

Welle 4 · Braucht: alle Cluster gemergt und abgenommen, Orga-Aufgaben erledigt · Parallel: nein · Ordner: `deploy/`, `scripts/`

## Ziel

Die Testversion läuft öffentlich erreichbar, per HTTPS, auf einem Server in Deutschland, und lässt sich wiederholbar ausliefern, sichern und am Ende vollständig löschen.

## Vorbedingungen aus der Orga-Spur (vom Gründer erledigt)

- IONOS-Konto mit AVV; ein Cloud Server (Ubuntu LTS, mind. 2 vCPU, 4 GB RAM), S3-Buckets `vault` und `exports` (privat), Zugangsschlüssel
- Domain und DNS-Zugang (z. B. `test.<domain>` und `statistik.test.<domain>`)
- SMTP-Zugang eines EU-Anbieters mit AVV; DNS-Einträge SPF, DKIM, DMARC gesetzt
- Datenschutzhinweis und Testbedingungen juristisch geprüft (Versionen auf `1.0`), einschließlich der Frage, ob die Persona-Regel (H-01) genügt
- Persona-Steckbriefe in `docs/testphase/personas.md` (je Persona: Name, Alter, Lebenslage, zwei bis drei Wünsche je Block A–H, Vertrauenspersonen), Versand mit der Einladung an die Testnutzer
- Zugangsdaten liegen im Passwortmanager und werden **vom Gründer** als Secrets hinterlegt, nie im Chat oder Repo

## Umfang

1. **Produktions-Compose** `deploy/docker-compose.prod.yml`: Anwendung, PostgreSQL 18 (Container mit Volume; IONOS DBaaS erst im MVP), Umami, Caddy als Reverse Proxy mit automatischem TLS. Garage und Mailpit entfallen; S3 und SMTP über IONOS bzw. den Mail-Anbieter.
2. **Container-Image** der Anwendung: mehrstufiger Build, läuft als Nicht-Root-Benutzer, nur benötigte Dateien.
3. **Konfiguration** über `.env` auf dem Server (Rechte `600`), Vorlage `deploy/.env.prod.example`. `NODE_ENV=production`, `ANALYTICS_ENABLED=true`, `ADMIN_EMAILS` mit mindestens einer Adresse; mit mindestens zwei, wenn C6b gebaut wurde.
4. **Server-Härtung** (Skript `deploy/setup-server.sh`, idempotent): automatische Sicherheitsupdates, Firewall nur 22, 80, 443; SSH nur mit Schlüssel, kein Root-Login, Passwort-Login aus; fail2ban.
5. **Sicherheits-Header** über Caddy bzw. Next.js: HSTS, Content-Security-Policy (nur eigene Domain plus S3-Endpoint für Uploads/Downloads), `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`.
6. **S3-CORS** für den Bucket `vault`: nur `PUT` und `GET` von der App-Domain.
7. **Auslieferung** `deploy/deploy.sh` bzw. GitHub-Actions-Workflow (manuell auslösbar): Image bauen, auf den Server übertragen, Migrationen ausführen, Container neu starten, Health-Check abwarten, bei Fehlschlag auf das vorige Image zurück.
8. **Kein Seed in Produktion** (Schutz aus F2). Optional `scripts/create-demo-account.ts` für ein Vorführkonto mit erfundenen Daten.
9. **Backups:** täglicher `pg_dump` (verschlüsselt mit einem eigenen Schlüssel) in einen separaten Bucket `backups`, Aufbewahrung 14 Tage. Dokumente: Versionierung des Buckets `vault` aktivieren, sofern IONOS es anbietet.
10. **Wiederherstellung** dokumentiert in `deploy/RESTORE.md` und einmal geprobt (auf einem zweiten, temporären Server oder lokal).
11. **Überwachung:** externer Uptime-Check auf `/api/health` (z. B. kostenloser EU-Dienst oder Umami-unabhängig), Benachrichtigung per E-Mail an den Gründer. Fehlerprotokolle der Anwendung als Docker-Logs mit Rotation.
12. **Bereinigung** `scripts/purge-testphase.ts`: löscht nach doppelter Bestätigung (`--confirm` und Eingabe des Domainnamens) alle Benutzer, Akten, Dokumente, Exporte, Feedback (vorher CSV-Export in einen lokalen Ordner) und Backups. Das Protokoll (`audit_event`) löscht es als einziger Weg, in einer Transaktion mit `SET LOCAL rdy.allow_audit_delete = 'on'` (siehe F2). Ausgabe einer Zusammenfassung.
13. **Betriebshandbuch** `deploy/BETRIEB.md`: Ausliefern, Logs ansehen, Backup prüfen, Wiederherstellen, Testphase beenden, Ansprechpartner.

## Nicht im Umfang

Mehrere Server, Load Balancer, Staging-Umgebung, OpenBao, IDnow, DBaaS (alles MVP).

## Akzeptanzkriterien

- **AK-D1-01** Die Testversion ist unter der Domain per HTTPS erreichbar; HTTP leitet auf HTTPS um.
- **AK-D1-02** Sicherheits-Header und Firewall entsprechen der Spezifikation.
- **AK-D1-03** E-Mails kommen bei gängigen Postfächern an und landen nicht im Spam (SPF/DKIM/DMARC bestehen).
- **AK-D1-04** Uploads und Downloads funktionieren mit IONOS S3; Buckets sind nicht öffentlich.
- **AK-D1-05** Eine Auslieferung mit fehlschlagendem Health-Check wird automatisch zurückgerollt.
- **AK-D1-06** Das tägliche Backup entsteht; die Wiederherstellung wurde einmal erfolgreich geprobt.
- **AK-D1-07** Der Uptime-Check meldet einen Ausfall per E-Mail.
- **AK-D1-08** Der vollständige Ende-zu-Ende-Lauf aller Testprotokolle (außer Seed-abhängigen Datentests) ist gegen die Testumgebung grün, mit eigens angelegten Testkonten.
- **AK-D1-09** Das Bereinigungsskript löscht auf einer Probeinstanz alle Daten nachweislich.
- **AK-D1-10** Im Repo und im Image befinden sich keine Zugangsdaten.
