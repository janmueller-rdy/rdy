# C6 – Ernstfall-Simulation und Rollenwechsel

Welle 3 · Braucht: C1–C5 (C3 für Rechte, C4 für die Rückfrage; Testprotokoll setzt Welle 2 vollständig voraus) · Parallel: ja, mit C7 · Modul: `src/modules/emergency`, Routen `src/app/(app)/app/ernstfall/**`, `src/app/(app)/app/vertrauenspersonen/[partyId]/vorschau/**`

## Ziel

Testnutzer erleben den entscheidenden Moment: Was passiert, wenn der Ernstfall eintritt, und was sehen meine Vertrauenspersonen dann? In Phase 0 spielt die Urheberin den Ernstfall selbst durch (Weg 1); der realistische Weg über eine Meldung mit Nachweis und Prüfung durch das rdy.-Team ist optional (C6b). Dazu eine Vorschau „So sieht Ben deine Akte“.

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

### Weg 2 und Prüfung durch das rdy.-Team

Nicht in Phase 0 (Entscheidung H-02 vom 14.12.2026), siehe optionalen Cluster `C6b-ernstfall-meldung-pruefung.md`. Die Zustandsmaschine (Nr. 1–3) baut C6 trotzdem vollständig, damit C6b nur Seiten und Routen ergänzt.

### Vorschau „So sieht … deine Akte“

10. Auf `/app/vertrauenspersonen/[partyId]` Knopf „Vorschau ansehen“ → `/app/vertrauenspersonen/[partyId]/vorschau`.
11. Zeigt die Ansicht der Vertrauensperson im aktiven Ernstfall mit Banner „Vorschau: So sieht Ben Beispiel deine Akte im Ernstfall.“ Nutzt `access.getTrusteeView(…, { assumeActive: true })` und die Playbook-Komponente aus C7 (bis C7 fertig ist: einfache Liste der sichtbaren Blöcke und Einträge).
12. Schreibgeschützt, keine Downloads, protokolliert als `emergency.preview`.

### Übersicht

13. `emergency.getSummary(willFileId)` → `{ state, since }` für die Übersicht (F4) und „Für andere“ (C3).

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| GET | `/api/app/emergency` | – | `200` offener Fall der eigenen Akte oder `null` |
| POST | `/api/app/emergency/simulation` | – | `201` · `409` (offener Fall vorhanden) |
| POST | `/api/app/emergency/end` | – | `200` (eigener offener Fall → `beendet`) · `404` (keiner offen) |

Die Routen für Meldung, Nachweise und `/api/admin/emergency/**` beschreibt C6b.

## Nicht im Umfang

Weg 2 mit Meldung, Nachweisen und Admin-Prüfung (C6b, optional). Echte Identitätsprüfung, Secret Sharing, automatische Bewertung von Signalen, Fristen und Erinnerungen, Begleiter-Zuweisung.

## Akzeptanzkriterien

- **AK-C6-01** Nur erlaubte Zustandsübergänge sind möglich; jeder wird doppelt protokolliert.
- **AK-C6-02** Weg 1: Simulation starten aktiviert den Fall, benachrichtigt korrekt nach Stufen und gibt Vertrauenspersonen Zugriff entsprechend ihrer Rechte.
- **AK-C6-03** Simulation beenden entzieht den Zugriff sofort.
- **AK-C6-04** entfällt (nach C6b verschoben, AK-C6b-01).
- **AK-C6-05** entfällt (nach C6b verschoben, AK-C6b-02).
- **AK-C6-06** entfällt (nach C6b verschoben, AK-C6b-03).
- **AK-C6-07** Höchstens ein offener Fall je Akte; eine zweite Simulation bei offenem Fall wird mit `409` abgelehnt.
- **AK-C6-08** Alle E-Mails sind als Simulation gekennzeichnet und enthalten keine Inhalte der Akte.
- **AK-C6-09** Die Vorschau zeigt genau die Blöcke, die die Person sehen dürfte, ohne Downloads.
- **AK-C6-10** Nach dem ersten Beenden erscheint die Rückfrage aus C4.
- **AK-C6-11** Datentrennung: Carla sieht Annas Fall nicht; Ben kann Annas Simulation weder starten noch beenden; Annas Vorschau ist nur für Anna erreichbar.
