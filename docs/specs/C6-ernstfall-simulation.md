# C6 – Ernstfall-Simulation und Rollenwechsel

Welle 3 · Braucht: C3 (und C2 für Nachweise) · Parallel: ja, mit C7 · Modul: `src/modules/emergency`, Routen `src/app/(app)/app/ernstfall/**`, `src/app/(app)/app/fuer-andere/[willFileId]/melden/**`, `src/app/admin/faelle/**`

## Ziel

Testnutzer erleben den entscheidenden Moment: Was passiert, wenn der Ernstfall eintritt, und was sehen meine Vertrauenspersonen dann? Zwei Wege werden simuliert – die schnelle Simulation durch die Urheberin selbst und der realistische Weg über eine Meldung durch die Vertrauensperson mit Prüfung durch das rdy.-Team. Dazu eine Vorschau „So sieht Ben deine Akte“.

## Umfang

### Zustände

1. Zustände und Übergänge laut `00-gemeinsam.md`. Erlaubte Übergänge:
   - `gemeldet` → `dokumente_eingereicht` → `verifiziert` → `aktiv` → `beendet`
   - `gemeldet`, `dokumente_eingereicht` oder `verifiziert` → `abgelehnt`
   - jeder offene Zustand → `beendet` (Abbruch durch Urheberin oder Admin)
   Jeder Übergang schreibt `emergency_transition` und `audit_event`. Unerlaubte Übergänge werfen einen Fehler (Unit-Test je Übergang).
2. `emergency.isActive(willFileId)` → `true`, wenn ein Fall im Zustand `aktiv` existiert. Ersetzt den Platzhalter aus C3.
3. `emergency.getState(willFileId)` → aktueller offener Fall oder `null` (für „Für andere“ aus C3 und die Übersicht).

### Weg 1: Simulation durch die Urheberin `/app/ernstfall`

4. Seite erklärt in wenigen Sätzen den echten Ablauf (Meldung durch Vertrauensperson, Nachweis, Prüfung durch rdy., Freigabe) und dass hier simuliert wird.
5. Knopf „Ernstfall durchspielen“ → Dialog: „Deine Vertrauenspersonen erhalten eine E-Mail, die als Simulation gekennzeichnet ist, und sehen deine Akte so, wie du es festgelegt hast. Du kannst die Simulation jederzeit beenden.“
6. Nach Bestätigung: Fall mit `is_simulation = true` durchläuft alle Zustände bis `aktiv` (Übergänge mit Akteur = Urheberin, Grund „Simulation“), `activated_at` gesetzt.
7. **Benachrichtigung** aller angenommenen Vertrauenspersonen mit Stufe ≥ `informieren` in mindestens einem Block:
   - Betreff beginnt mit „[Simulation]“, z. B. „[Simulation] Anna Beispiel braucht jetzt deine Unterstützung“
   - Personen nur mit `informieren`: Text ohne Link zu Inhalten („Du wirst informiert, dass …“)
   - Personen mit ≥ `sehen`: Link zu `/app/fuer-andere/[willFileId]`
8. Seite zeigt danach: Zustand „Simulation aktiv seit …“, Liste der benachrichtigten Personen, Knopf „Simulation beenden“ → Zustand `beendet`, Zugriff der Vertrauenspersonen endet sofort.
9. Nach dem ersten Beenden: `feedback.askAfterSimulation()` (C4).

### Weg 2: Meldung durch die Vertrauensperson

10. Auf `/app/fuer-andere` bei jeder Akte der Knopf „Ernstfall melden“ (nur wenn kein offener Fall).
11. Meldeseite: Erklärung, Auswahl „Was ist passiert?“ („nicht mehr entscheidungsfähig“, „verstorben“), optionale Nachricht (bis 1000 Zeichen), Upload eines Nachweises (PDF/JPG/PNG, Regeln wie C2, Hinweis „nur erfundene Nachweise“).
12. Speichern: Fall `gemeldet` (`is_simulation = true`, `reported_by_party_id`), mit Nachweis direkt weiter auf `dokumente_eingereicht`. Nachweise werden über `vault` gespeichert und in `evidence` verknüpft. Sie erscheinen **nicht** in der Dokumentenliste der Urheberin (`vault.listDocuments` schließt Nachweise aus – Änderung in C2-Modul im Pull Request nennen).
13. Die Urheberin erhält eine E-Mail „[Simulation] Ben Beispiel hat einen Ernstfall gemeldet“ mit Link auf `/app/ernstfall`, wo sie den Fall sieht und ihn abbrechen kann („Mir geht es gut“ → `beendet`).
14. Nachweis nachreichen ist möglich, solange der Fall `gemeldet` ist.

### Prüfung durch das rdy.-Team `/admin/faelle`

15. Liste offener Fälle mit Akte (Name der Urheberin), Meldender, Zeitpunkt, Zustand, Art.
16. Detail: Nachricht, Nachweis herunterladen, Verlauf der Übergänge (wer, wann), Knöpfe je nach Zustand:
    - im Zustand `dokumente_eingereicht`: „Nachweis liegt vor – geprüft“ (→ `verifiziert`)
    - im Zustand `verifiziert`: „Freigeben“ (→ `aktiv`, Benachrichtigung wie Punkt 7); in der Liste erscheint der Fall als „wartet auf zweite Freigabe“
    - in `gemeldet`, `dokumente_eingereicht` und `verifiziert`: „Ablehnen“ (Grund Pflicht, → `abgelehnt`, Mail an Meldenden). Damit kann auch der zweite Admin widersprechen.
17. **Vier-Augen-Simulation:** „Geprüft“ und „Freigeben“ sind zwei Übergänge. Gespeichert wird das ausschließlich über `emergency_transition` (keine neue Spalte): „Freigeben“ ist nur erlaubt, wenn `actor_party_id` des Übergangs nach `aktiv` **verschieden** ist vom `actor_party_id` des letzten Übergangs nach `verifiziert`. Sonst Fehler „Die Freigabe braucht eine zweite Person.“ – serverseitig geprüft, nicht nur durch Ausblenden des Knopfs.
    - **Nur ein Admin konfiguriert** (`ADMIN_EMAILS` mit einer Adresse): Hinweis auf der Seite; ein Knopf „Geprüft und freigegeben“ führt beide Übergänge nacheinander aus. Beide Übergänge erhalten `reason = 'ohne zweite Prüfung'`, das `audit_event` `meta = {"second_check": false}`.
    - Die Regel gilt nur für Übergänge über `/admin/faelle`. Weg 1 (Simulation durch die Urheberin) durchläuft `verifiziert` und `aktiv` mit der Urheberin als Akteur und ist ausgenommen.
18. Grundsatz im Text der Admin-Seite: „rdy. prüft, ob ein Nachweis vorliegt, nicht ob er echt ist.“

### Vorschau „So sieht … deine Akte“

19. Auf `/app/vertrauenspersonen/[partyId]` Knopf „Vorschau ansehen“ → `/app/vertrauenspersonen/[partyId]/vorschau`.
20. Zeigt die Ansicht der Vertrauensperson im aktiven Ernstfall mit Banner „Vorschau: So sieht Ben Beispiel deine Akte im Ernstfall.“ Nutzt `access.getTrusteeView(…, { assumeActive: true })` und die Playbook-Komponente aus C7 (bis C7 fertig ist: einfache Liste der sichtbaren Blöcke und Einträge).
21. Schreibgeschützt, keine Downloads, protokolliert als `emergency.preview`.

### Übersicht

22. `emergency.getSummary(willFileId)` → `{ state, since }` für die Übersicht (F4) und „Für andere“ (C3).

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| GET | `/api/app/emergency` | – | `200` offener Fall der eigenen Akte oder `null` |
| POST | `/api/app/emergency/simulation` | – | `201` · `409` (offener Fall vorhanden) |
| POST | `/api/app/emergency/end` | – | `200` (eigener offener Fall → `beendet`) · `404` (keiner offen) |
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

Echte Identitätsprüfung, Secret Sharing, automatische Bewertung von Signalen, Fristen und Erinnerungen, Begleiter-Zuweisung.

## Akzeptanzkriterien

- **AK-C6-01** Nur erlaubte Zustandsübergänge sind möglich; jeder wird doppelt protokolliert.
- **AK-C6-02** Weg 1: Simulation starten aktiviert den Fall, benachrichtigt korrekt nach Stufen und gibt Vertrauenspersonen Zugriff entsprechend ihrer Rechte.
- **AK-C6-03** Simulation beenden entzieht den Zugriff sofort.
- **AK-C6-04** Weg 2: Meldung mit Nachweis, Benachrichtigung der Urheberin, Abbruch durch die Urheberin, Freigabe und Ablehnung durch Admins funktionieren.
- **AK-C6-05** Vier-Augen-Freigabe verlangt zwei verschiedene Admins; Sonderfall mit einem Admin wird protokolliert.
- **AK-C6-06** Nachweise erscheinen nicht in der Dokumentenliste der Urheberin.
- **AK-C6-07** Höchstens ein offener Fall je Akte; „Ernstfall melden“ ist bei offenem Fall nicht möglich.
- **AK-C6-08** Alle E-Mails sind als Simulation gekennzeichnet und enthalten keine Inhalte der Akte.
- **AK-C6-09** Die Vorschau zeigt genau die Blöcke, die die Person sehen dürfte, ohne Downloads.
- **AK-C6-10** Nach dem ersten Beenden erscheint die Rückfrage aus C4.
- **AK-C6-11** Datentrennung: Carla kann für Annas Akte weder melden noch Fälle sehen; Ben kann Fälle nicht freigeben oder beenden.
