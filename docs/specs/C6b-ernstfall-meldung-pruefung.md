# C6b – Ernstfall-Meldung und Prüfung (optional)

Optional, nicht Teil der Schätzung für Phase 0 · Braucht: C6 (und C2) · Parallel: ja, mit D1 · Modul: `src/modules/emergency` (Erweiterung), Routen `src/app/(app)/app/fuer-andere/[willFileId]/melden/**`, `src/app/admin/faelle/**`

Entscheidung H-02 vom 14.12.2026: Der Fahrplan lässt den echten Ernstfall-Prozess mit Nachweisen, Prüfung durch das rdy.-Team und Vier-Augen-Freigabe für Phase 0 bewusst weg. Phase 0 enthält deshalb nur Weg 1 (Simulation durch die Urheberin, C6). Dieser Cluster beschreibt Weg 2 vollständig, damit er gebaut werden kann, wenn Zeit bleibt oder die Auswertung der Testphase ihn verlangt. Ohne C6b gilt die Testversion als vollständig.

## Ziel

Testnutzer erleben den realistischen Weg: Eine Vertrauensperson meldet den Ernstfall mit einem Nachweis, die Urheberin kann widersprechen, das rdy.-Team prüft und gibt zu zweit frei.

## Umfang

### Meldung durch die Vertrauensperson

1. Auf `/app/fuer-andere` bei jeder Akte der Knopf „Ernstfall melden“ (nur wenn kein offener Fall).
2. Meldeseite: Erklärung, Auswahl „Was ist passiert?“ („nicht mehr entscheidungsfähig“, „verstorben“), optionale Nachricht (bis 1000 Zeichen), Upload eines Nachweises (PDF/JPG/PNG, bis 10 MB, Signaturprüfung wie C2), Hinweis „Bitte lade nur einen erfundenen Nachweis hoch.“
3. Speichern: Fall `gemeldet` (`is_simulation = true`, `reported_by_party_id`), mit Nachweis direkt weiter auf `dokumente_eingereicht`.
4. Die Urheberin erhält eine E-Mail „[Simulation] Ben Beispiel hat einen Ernstfall gemeldet“ mit Link auf `/app/ernstfall`, wo sie den Fall sieht und ihn abbrechen kann („Mir geht es gut“ → `beendet`).
5. Nachweis nachreichen ist möglich, solange der Fall `gemeldet` ist.

### Nachweise (Entscheidung H-10 vom 14.12.2026)

6. **Hochladen über eigene Routen** (siehe Schnittstellen), nicht über die Upload-Routen von C2. Zugriffsprüfung: angemeldete Party ist `reported_by_party_id` des Falls, hat eine gültige Rolle `vertrauensperson` für die Akte, und der Fall ist `gemeldet`. Sonst `404`.
7. **Speicherung:** Ein Nachweis ist ein `document` in der Akte der Urheberin mit `block = 'G'`, `uploaded_by_party_id` = Meldender, plus eine Zeile in `evidence`. Gleicher Bucket `vault`, gleicher Upload-Ablauf (signierte PUT-Adresse, Abschluss mit Signaturprüfung). Die Funktionen dafür stellt `vault` über `index.ts` bereit (`vault.createEvidenceUpload`, `vault.completeEvidenceUpload`); C6b ergänzt sie im eigenen Pull Request und nennt das als Änderung außerhalb des Moduls.
8. **Abgrenzung zu den Dokumenten der Urheberin** – diese Regeln setzen C2 und C5 bereits um, C6b muss dort nichts ändern:
   - erscheint nicht in der Dokumentenliste und nicht in `vault.listDocuments` (C2)
   - zählt nicht zu den Grenzen von 50 Dokumenten und 200 MB (C2)
   - ist nicht im Export der Urheberin enthalten (C5); der Meldende bekommt ihn ebenfalls nicht im Export
   - wird bei Löschung des Kontos der Urheberin mit allen anderen Dokumenten der Akte gelöscht (`vault.deleteAllForWillFile`, C5); löscht der **Meldende** sein Konto, bleibt der Nachweis in der fremden Akte, der Meldende erscheint als „Gelöschte Person“
   - Download nur für Admins über `/admin/faelle`, protokolliert als `vault.document.download`; die Urheberin sieht den Nachweis nicht

### Prüfung durch das rdy.-Team `/admin/faelle`

9. Liste offener Fälle mit Akte (Name der Urheberin), Meldender, Zeitpunkt, Zustand, Art.
10. Detail: Nachricht, Nachweis herunterladen, Verlauf der Übergänge (wer, wann), Knöpfe je nach Zustand:
    - im Zustand `dokumente_eingereicht`: „Nachweis liegt vor – geprüft“ (→ `verifiziert`)
    - im Zustand `verifiziert`: „Freigeben“ (→ `aktiv`, Benachrichtigung wie C6 Nr. 7); in der Liste erscheint der Fall als „wartet auf zweite Freigabe“
    - in `gemeldet`, `dokumente_eingereicht` und `verifiziert`: „Ablehnen“ (Grund Pflicht, → `abgelehnt`, Mail an Meldenden). Damit kann auch der zweite Admin widersprechen.
11. **Vier-Augen-Simulation:** „Geprüft“ und „Freigeben“ sind zwei Übergänge. Gespeichert wird das ausschließlich über `emergency_transition` (keine neue Spalte): „Freigeben“ ist nur erlaubt, wenn `actor_party_id` des Übergangs nach `aktiv` **verschieden** ist vom `actor_party_id` des letzten Übergangs nach `verifiziert`. Sonst Fehler „Die Freigabe braucht eine zweite Person.“ – serverseitig geprüft, nicht nur durch Ausblenden des Knopfs.
    - **Nur ein Admin konfiguriert** (`ADMIN_EMAILS` mit einer Adresse): Hinweis auf der Seite; ein Knopf „Geprüft und freigegeben“ führt beide Übergänge nacheinander aus. Beide Übergänge erhalten `reason = 'ohne zweite Prüfung'`, das `audit_event` `meta = {"second_check": false}`.
    - Die Regel gilt nur für Übergänge über `/admin/faelle`. Weg 1 (Simulation durch die Urheberin, C6) durchläuft `verifiziert` und `aktiv` mit der Urheberin als Akteur und ist ausgenommen.
12. Grundsatz im Text der Admin-Seite: „rdy. prüft, ob ein Nachweis vorliegt, nicht ob er echt ist.“
13. Protokoll: `emergency.report`, `emergency.evidence.upload`, `emergency.check`, `emergency.approve`, `emergency.reject` in `src/modules/emergency/audit-actions.ts`.

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| POST | `/api/app/emergency/reports` | `{ willFileId, kind: "nicht_entscheidungsfaehig" \| "verstorben", message? }` | `201 { id }` · `400` · `404` (keine angenommene Vertrauensperson dieser Akte) · `409` |
| POST | `/api/app/emergency/reports/{caseId}/evidence` | `{ fileName, mimeType, sizeBytes }` | `201 { id, uploadUrl }` · `400` · `404` (nicht Meldender oder Fall nicht `gemeldet`) |
| POST | `/api/app/emergency/reports/{caseId}/evidence/{id}/complete` | – | `200` (Fall → `dokumente_eingereicht`) · `400` · `404` |
| GET | `/api/admin/emergency/cases` | – | `200` Liste offener Fälle |
| GET | `/api/admin/emergency/cases/{caseId}` | – | `200` Detail mit Verlauf · `404` |
| POST | `/api/admin/emergency/cases/{caseId}/evidence/{id}/download` | – | `200 { url }` · `404` |
| POST | `/api/admin/emergency/cases/{caseId}/check` | – | `200` (→ `verifiziert`) · `409` (falscher Zustand) |
| POST | `/api/admin/emergency/cases/{caseId}/approve` | – | `200` (→ `aktiv`) · `409` (falscher Zustand oder gleiche Person wie bei `check`) |
| POST | `/api/admin/emergency/cases/{caseId}/approve-single` | – | `200` (→ `verifiziert` → `aktiv`) · `409` (mehr als ein Admin konfiguriert) |
| POST | `/api/admin/emergency/cases/{caseId}/reject` | `{ reason }` | `200` · `400` (Grund fehlt) · `409` |

Ben ist kein Admin: alle `/api/admin/**`-Routen liefern ihm `404`.

## Nicht im Umfang

Echte Identitätsprüfung, Echtheitsprüfung von Nachweisen, Fristen und Erinnerungen, Begleiter-Zuweisung, automatische Bewertung von Signalen.

## Akzeptanzkriterien

- **AK-C6b-01** Meldung mit Nachweis, Benachrichtigung der Urheberin, Abbruch durch die Urheberin, Freigabe und Ablehnung durch Admins funktionieren.
- **AK-C6b-02** Vier-Augen-Freigabe verlangt zwei verschiedene Admins; Sonderfall mit einem Admin wird protokolliert.
- **AK-C6b-03** Nachweise liegen in Block G der Akte der Urheberin, erscheinen nicht in ihrer Dokumentenliste, zählen nicht zu ihren Grenzen und sind nicht in ihrem Export.
- **AK-C6b-04** Bei Kontolöschung der Urheberin werden die Nachweise aus dem Bucket entfernt.
- **AK-C6b-05** „Ernstfall melden“ ist bei offenem Fall nicht möglich.
- **AK-C6b-06** Alle E-Mails sind als Simulation gekennzeichnet und enthalten keine Inhalte der Akte.
- **AK-C6b-07** Datentrennung: Carla kann für Annas Akte weder melden noch Fälle sehen; Ben kann Fälle nicht prüfen, freigeben oder ablehnen und keine Nachweise anderer Fälle hochladen.
