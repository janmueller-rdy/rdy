# D1 – Inbetriebnahme der Testumgebung

Welle 4 · Braucht: alle Cluster gemergt und abgenommen, Orga-Aufgaben erledigt · Parallel: nein · Ordner: `deploy/`, `scripts/`

## Ziel

Die Testversion läuft öffentlich erreichbar, per HTTPS, auf einem Server in Deutschland, und lässt sich wiederholbar ausliefern, sichern und am Ende vollständig löschen.

## Vorbedingungen aus der Orga-Spur (vom Gründer erledigt)

- IONOS-Konto mit AVV; ein Cloud Server (Ubuntu LTS, mind. 2 vCPU, 4 GB RAM), S3-Buckets `vault` und `exports` (privat), Zugangsschlüssel
- Domain und DNS-Zugang (z. B. `test.<domain>`; keine eigene Subdomain für die Statistik, siehe C4 Nr. 11)
- Angaben für das Impressum (C5 Nr. 2a) eingetragen
- Ein GitHub-Token nur mit Leserecht auf Pakete (`read:packages`) für den Server, als Datei auf dem Server hinterlegt, nicht in GitHub
- SMTP-Zugang eines EU-Anbieters mit AVV; DNS-Einträge SPF, DKIM, DMARC gesetzt
- Datenschutzhinweis und Testbedingungen juristisch geprüft (Versionen auf `1.0`), einschließlich der Frage, ob die Persona-Regel (H-01) genügt
- Persona-Steckbriefe in `docs/testphase/personas.md` juristisch und inhaltlich geprüft, Musterdokumente je Persona erstellt (Entwurf liegt vor; je Persona: Name, Alter, Lebenslage, zwei bis drei Wünsche je Block A–H, Vertrauenspersonen), Versand mit der Einladung an die Testnutzer
- Zugangsdaten liegen im Passwortmanager und werden **vom Gründer** als Secrets hinterlegt, nie im Chat oder Repo

## Umfang

1. **Produktions-Compose** `deploy/docker-compose.prod.yml`: Anwendung, PostgreSQL 18 (Container mit Volume; IONOS DBaaS erst im MVP), Umami (nur im internen Docker-Netz, ohne veröffentlichten Port; erreichbar für Besucher ausschließlich über den Rewrite `/stats/**` der Anwendung, das Dashboard nur per SSH-Tunnel), Caddy als Reverse Proxy mit automatischem TLS. Garage und Mailpit entfallen; S3 und SMTP über IONOS bzw. den Mail-Anbieter.
2. **Container-Image** der Anwendung: mehrstufiger Build, läuft als Nicht-Root-Benutzer, nur benötigte Dateien.
3. **Konfiguration** über `.env` auf dem Server (Rechte `600`), Vorlage `deploy/.env.prod.example`. `NODE_ENV=production`, `ANALYTICS_ENABLED=true`, `ADMIN_EMAILS` mit mindestens einer Adresse; mit mindestens zwei, wenn C6b gebaut wurde.
4. **Server-Härtung** (Skript `deploy/setup-server.sh`, idempotent): automatische Sicherheitsupdates, Firewall nur 22, 80, 443; SSH nur mit Schlüssel, kein Root-Login, Passwort-Login aus; fail2ban.
5. **Sicherheits-Header** über Caddy bzw. Next.js: HSTS, Content-Security-Policy, `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`.
   - **CSP mit Nonce** (Entscheidung M-05 vom 14.12.2026): `src/proxy.ts` erzeugt je Anfrage eine Nonce und setzt den Header; Next.js versieht seine eigenen Inline-Skripte damit. Richtlinie: `default-src 'self'; script-src 'self' 'nonce-<n>' 'strict-dynamic'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self' <S3-Endpoint>; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; object-src 'none'`. Kein `unsafe-inline` und kein `unsafe-eval` bei Skripten. Seiten werden dadurch dynamisch gerendert; das ist für die Testversion in Ordnung.
   - Die CSP baut bereits F3 in `src/proxy.ts`; sie gilt lokal und im CI (`connect-src` mit dem Garage-Endpoint), damit Verstöße vor D1 auffallen. Pflichtprüfung P-14; F4 liefert die Playwright-Fixture, die CSP-Verstöße aus der Konsole als Fehler wertet. D1 setzt nur noch die Produktionswerte (S3-Endpoint von IONOS).
6. **S3-CORS** für den Bucket `vault`: nur `PUT` und `GET` von der App-Domain.
6a. **Verschlüsselung im Ruhezustand** (Hinweis N-05): serverseitige Verschlüsselung der Buckets `vault`, `exports` und `backups` durch IONOS aktivieren, sofern angeboten (sonst in `BETRIEB.md` als bekannte Lücke vermerken). Das Postgres-Volume liegt auf einem verschlüsselten Datenträger (LUKS auf einem eigenen Block-Storage-Volume, Schlüssel nicht auf demselben Datenträger; Einrichtung in `setup-server.sh`, Entsperren nach Neustart in `BETRIEB.md` beschrieben).
7. **Auslieferung per Abholung** (Entscheidung M-12 vom 14.12.2026): GitHub erhält **keinen** Zugang zum Server und keine IONOS-Schlüssel.
   - GitHub-Actions-Workflow `build-image` (bei Merge nach `main` und manuell): baut das Image und legt es in der GitHub Container Registry (`ghcr.io/janmueller-rdy/rdy`, privat) mit dem Commit-Hash als Tag ab. Das Image enthält keine Zugangsdaten (AK-D1-10).
   - Auf dem Server `deploy/deploy.sh <commit-hash>`, ausgeführt vom Gründer per SSH: Image mit dem Lese-Token holen, Migrationen ausführen, Container neu starten, Health-Check abwarten, bei Fehlschlag auf das vorige Image zurück. Das Skript merkt sich das zuletzt laufende Tag in `deploy/.current`.
   - Alle Zugangsdaten für IONOS, SMTP und Datenbank liegen nur in der `.env` auf dem Server (Nr. 3).
8. **Kein Seed in Produktion** (Schutz aus F2). Optional `scripts/create-demo-account.ts` für ein Vorführkonto mit erfundenen Daten.
9. **Backups:** täglicher `pg_dump` (verschlüsselt mit einem eigenen Schlüssel) in einen separaten Bucket `backups`, Aufbewahrung 14 Tage. Dokumente: Versionierung des Buckets `vault` aktivieren, sofern IONOS es anbietet.
10. **Wiederherstellung** dokumentiert in `deploy/RESTORE.md` und einmal geprobt (auf einem zweiten, temporären Server oder lokal).
11. **Überwachung:** externer Uptime-Check auf `/api/health` (z. B. kostenloser EU-Dienst oder Umami-unabhängig), Benachrichtigung per E-Mail an den Gründer.
   - **Protokolle und Speicherdauer** (Entscheidung M-10 vom 14.12.2026): Docker-Logs aller Container mit `json-file`-Treiber, `max-size: 10m`, `max-file: 3`, zusätzlich täglich Löschung von Einträgen älter als **7 Tage**. Caddy schreibt Zugriffsprotokolle mit gekürzter IP-Adresse (letztes Oktett bzw. letzte 80 Bit entfernt), ebenfalls 7 Tage. Die Anwendung loggt keine E-Mail-Adressen, Tokens oder Inhalte. Die Speicherdauer steht im Datenschutzhinweis (C5).
12. **Bereinigung** `scripts/purge-testphase.ts`: löscht nach doppelter Bestätigung (`--confirm` und Eingabe des Domainnamens) alle Benutzer, Akten, Dokumente, Exporte, Feedback (vorher CSV-Export in einen lokalen Ordner), Backups, die Umami-Datenbank (eigene Datenbank in derselben Instanz) und die Server-Protokolle. Das Protokoll (`audit_event`) löscht es als einziger Weg, in einer Transaktion mit `SET LOCAL rdy.allow_audit_delete = 'on'` (siehe F2). Ausgabe einer Zusammenfassung.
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
