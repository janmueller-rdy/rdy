# C4 – Feedback und Nutzungsstatistik

Welle 2 · Braucht: F4 · Parallel: ja · Modul: `src/modules/feedback`, Routen `src/app/admin/feedback/**`, Komponente im App-Layout

## Ziel

Testnutzer können jederzeit mit wenig Aufwand rückmelden, was hilft, fehlt oder unklar ist. Das Team sieht, welche Funktionen tatsächlich genutzt werden – ohne Inhalte oder Namen zu erfassen. Die Testversion existiert, um genau diese Erkenntnisse zu gewinnen.

## Umfang

### Feedback

1. Knopf „Rückmeldung geben“ fest unten rechts auf allen Seiten unter `/app` (bei 360 px als kleiner Knopf, der nichts verdeckt, was bedient werden muss).
2. Dialog:
   - Frage „Wie nützlich war das gerade für dich?“ mit 1–5 (optional)
   - Textfeld „Was hat geholfen, was hat gefehlt, was war unklar?“ (Pflicht, 5–2000 Zeichen)
   - Hinweis: „Bitte keine echten persönlichen Daten eintragen.“
   - Die aktuelle Seite wird automatisch mitgespeichert (nur Pfad, ohne IDs: `/app/willensakte/[block]` statt der echten ID).
3. Nach dem Senden: Bestätigung „Danke. Deine Rückmeldung ist angekommen.“
4. Begrenzung: höchstens 20 Rückmeldungen pro Konto und Stunde.
5. **Rückfrage nach der Simulation:** Schnittstelle `feedback.askAfterSimulation()` – einmalig je Konto ein Dialog mit „Wie hilfreich wäre das für deine Angehörigen?“ (1–5) und „Was würdest du dir für diesen Moment wünschen?“ (optional). Gespeichert mit `kind = simulation`. C6 ruft die Schnittstelle auf.

### Auswertung für das Team `/admin/feedback`

6. Nur für Admins (`isAdmin`).
7. Tabelle: Datum, Art, Seite, Bewertung, Text, Konto (nur interne Kurz-ID, keine E-Mail).
8. Filter nach Art, Seite und Bewertung; Durchschnittsbewertung je Seite.
9. Export als CSV (UTF-8, Semikolon-getrennt, für Excel geeignet).

### Nutzungsstatistik

10. Umami als zusätzlicher Dienst in `docker-compose.yml` (eigene Datenbank in derselben Postgres-Instanz), erreichbar lokal auf eigenem Port.
11. Einbindung des Umami-Skripts aus der eigenen Domain (kein externer Server), ohne Cookies. **Gleiche Origin über Rewrite** (Entscheidung M-04 vom 14.12.2026): `next.config` leitet `/stats/script.js` und `/stats/api/send` an den Umami-Dienst weiter (Ziel aus `UMAMI_INTERNAL_URL`); das Skript-Tag lädt `/stats/script.js` mit `data-host-url="/stats"`. Der Browser spricht nie mit einer anderen Domain, die CSP braucht keine Ausnahme. Das Umami-Dashboard ist nicht öffentlich: lokal über den eigenen Port, in D1 nur per SSH-Tunnel.
12. Seitenaufrufe mit bereinigten Pfaden (keine IDs, keine Tokens). Einladungs- und Passwortlinks werden nie mit Token erfasst.
13. Ereignisse über `track(event)` in `src/modules/feedback/track.ts`, ohne personenbezogene Eigenschaften:
    - `will_entry_created` (Eigenschaft: Block)
    - `will_version_created`
    - `document_uploaded` (Eigenschaft: Typ)
    - `trustee_invited`
    - `trustee_accepted`
    - `emergency_simulated`
    - `playbook_viewed`
    - `playbook_exported`
    - `feedback_sent`
    Die jeweiligen Cluster rufen `feedback.track` in ihrem eigenen Modul auf (der Platzhalter aus F4 existiert von Anfang an); C4 ersetzt nur die Implementierung und ruft `track` selbst nur für `feedback_sent` auf. Fehlende Aufrufe in anderen Modulen meldet C4 als Issue an den zuständigen Cluster, statt sie selbst einzubauen.
14. Abschaltbar über Umgebungsvariable `ANALYTICS_ENABLED=false` (Standard in Tests).

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| POST | `/api/app/feedback` | `{ kind: "allgemein" \| "simulation", rating?, text, pagePath }` | `201` · `400` · `429` |
| GET | `/api/admin/feedback?kind=&page=&rating=` | – | `200 { items, averages }` |
| GET | `/api/admin/feedback/export.csv` | – | `200` CSV (UTF-8 mit BOM, Semikolon) |

`pagePath` wird serverseitig nochmals bereinigt (IDs und Tokens durch Platzhalter ersetzt).

## Nicht im Umfang

Umfragen außer der Rückfrage nach der Simulation, E-Mail-Benachrichtigung bei neuem Feedback, Heatmaps, Sitzungsaufzeichnung.

## Akzeptanzkriterien

- **AK-C4-01** Der Feedback-Knopf ist auf allen `/app`-Seiten erreichbar, auch per Tastatur und bei 360 px.
- **AK-C4-02** Feedback wird mit Bewertung, Text und bereinigtem Pfad gespeichert; Validierung greift.
- **AK-C4-03** Die Begrenzung von 20 pro Stunde greift.
- **AK-C4-04** `askAfterSimulation` zeigt den Dialog genau einmal je Konto und speichert `kind = simulation`.
- **AK-C4-05** `/admin/feedback` zeigt alle Rückmeldungen ohne E-Mail-Adressen, mit Filtern und Durchschnitt; nur für Admins.
- **AK-C4-06** Der CSV-Export öffnet sich in Excel mit korrekten Umlauten und Spalten.
- **AK-C4-07** Umami läuft lokal; Seitenaufrufe und Ereignisse kommen an, ohne IDs, Tokens, Namen oder Inhalte.
- **AK-C4-08** Keine Cookies durch die Statistik; keine Anfragen an fremde Domains.
- **AK-C4-09** Mit `ANALYTICS_ENABLED=false` wird kein Skript geladen und kein Ereignis gesendet.
