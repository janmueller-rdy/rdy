# C3 – Vertrauenspersonen und Rechte

Welle 2 · Braucht: F4 · Parallel: ja (mit C1, C2, C4, C5) · Modul: `src/modules/access`, Routen `src/app/(app)/app/vertrauenspersonen/**`, `src/app/(app)/app/fuer-andere/**`, `src/app/(public)/einladung/**`

## Ziel

Die Urheberin benennt Vertrauenspersonen und legt pro Themenblock fest, was jede Person im Ernstfall darf. Vertrauenspersonen nehmen die Einladung an und sehen, für wen sie benannt sind. Kern ist die zentrale Zugriffsprüfung, die alle späteren Cluster nutzen.

## Umfang

### Vertrauenspersonen verwalten `/app/vertrauenspersonen`

1. Liste mit Name, E-Mail, Status: „eingeladen“, „angenommen“, „abgelaufen“, „widerrufen“, und einer Kurzfassung der Rechte („sieht 3 Bereiche, entscheidet in 1“). Personen mit beendeter Rolle (entfernt oder Konto gelöscht) stehen darunter in einem eingeklappten Abschnitt „Frühere Vertrauenspersonen“ mit Status „entfernt“ und Datum, ohne Rechte und ohne Aktionen.
2. „Vertrauensperson hinzufügen“: Name (Pflicht, 1–80 Zeichen), E-Mail (Pflicht, gültig). Höchstens 10 aktive Vertrauenspersonen. Die eigene E-Mail ist nicht erlaubt.
3. Beim Hinzufügen in einer Transaktion:
   - `party` suchen (per E-Mail) oder ohne `user_id` anlegen
   - `role_assignment` mit Rolle `vertrauensperson`, `subject_party_id` = Urheberin
   - acht `permission`-Zeilen mit `level = keine`
   - `invitation` mit zufälligem Token (32 Byte, URL-sicher), gespeichert als SHA-256-Hash, gültig 14 Tage
   - E-Mail an die Person (Vorlage unten)
4. Aktionen: „Einladung erneut senden“ (neues Token, altes ungültig; Mailbegrenzung aus F3 gilt für Hinzufügen und erneut Senden: höchstens 20 Einladungsmails je Konto und 24 Stunden, höchstens 3 je Empfänger und Stunde, sonst `429` mit der Meldung aus F3; dann wird kein neues Token erzeugt und nichts angelegt), „Einladung widerrufen“, „Vertrauensperson entfernen“ (mit Nachfrage; setzt `valid_to` an der Rolle, löscht Rechte, widerruft offene Einladung).

### Rechte `/app/vertrauenspersonen/[partyId]`

5. Matrix: Zeilen = Blöcke A–H, je Zeile Auswahl der Handlungsstufe (`keine` … `ausfuehren`).
6. Erklärungen der Stufen (als Hilfetext neben der Auswahl):
   - *informieren* – wird im Ernstfall benachrichtigt, sieht keine Inhalte
   - *sehen* – sieht Einträge und Dokumente dieses Bereichs
   - *vorbereiten* – sieht und bereitet Schritte vor
   - *bestätigen* – sieht und bestätigt Schritte anderer
   - *entscheiden* – trifft Entscheidungen in diesem Bereich
   - *ausführen* – setzt Entscheidungen um
7. Schnellauswahl „Überall sehen“ und „Alles zurücksetzen“.
8. Ab Stufe *entscheiden* ein Hinweis: „Im späteren Produkt braucht diese Stufe eine Identitätsprüfung.“
9. Speichern mit Bestätigung; jede geänderte Zeile wird protokolliert (alt → neu).

### Einladung annehmen `/einladung/[token]`

10. Token gültig und nicht angenommen:
    - Nicht angemeldet: Seite zeigt „Anna Beispiel hat dich als Vertrauensperson benannt.“ mit Erklärung (was das bedeutet, was du vor dem Ernstfall siehst: nichts außer dieser Benennung) und Knöpfen „Anmelden“ / „Registrieren“; danach Rückkehr auf diese Seite.
    - Angemeldet mit passender E-Mail: Knopf „Annehmen“ → `accepted_at`, `party.user_id` verknüpfen falls leer.
    - Angemeldet mit anderer E-Mail: Hinweis, dass die Einladung an eine andere Adresse ging; keine Annahme.
11. Token ungültig, abgelaufen, widerrufen oder angenommen: neutrale Meldung „Diese Einladung ist nicht mehr gültig.“

### Für andere `/app/fuer-andere`

12. Liste der Akten, für die der Nutzer angenommene Vertrauensperson ist: Name der Urheberin, eigene Rechte in Kurzform, Zustand „Kein Ernstfall“ oder „Ernstfall aktiv“ (Zustand liefert C6; bis dahin immer „Kein Ernstfall“).
13. Vor dem Ernstfall keine Inhalte, nur der Satz: „Du wirst benachrichtigt, wenn deine Unterstützung gebraucht wird.“

### Zentrale Zugriffsprüfung

14. `access.requireTrusteeAccess(party, willFileId, block, minLevel)` ersetzt den Platzhalter aus F3 (wirft `NotFoundError`, siehe `00-gemeinsam.md` Abschnitt 3). Zugriff nur, wenn **alle** Bedingungen gelten:
    - aktueller Nutzer hat eine gültige Rolle `vertrauensperson` (ohne `valid_to` in der Vergangenheit) für die Akte und hat die Einladung angenommen
    - es gibt für die Akte einen Ernstfall im Zustand `aktiv` (Abfrage über `emergency.isActive(willFileId)` aus `src/modules/emergency/index.ts`; bis C6 fertig ist, liefert der Platzhalter aus F4 `false`; in Unit-Tests wird er gestubbt)
    - `permission.level` für den Block ≥ `minLevel`
    Sonst `notFound()`.
15. `access.getTrusteeView(willFileId, partyId, { assumeActive })` → erlaubte Blöcke mit Stufe; `assumeActive` wird von der Vorschau in C6 genutzt und ignoriert dann die Ernstfall-Bedingung.
16. `access.listTrustees(willFileId)` → Vertrauenspersonen mit Rechten (für C6, C7).
17. Protokoll: `access.trustee.add`, `access.trustee.remove`, `access.invitation.send`, `access.invitation.revoke`, `access.invitation.accept`, `access.permission.change`.

### E-Mail-Vorlage Einladung

18. Betreff: „Anna Beispiel hat dich bei rdy. als Vertrauensperson benannt“. Text: wer, was das bedeutet, Link, Gültigkeit 14 Tage, Hinweis „Testumgebung“. Ruhiger Ton, keine Dringlichkeit.

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9. `{partyId}` muss eine Vertrauensperson der **eigenen** Akte sein, sonst `404`.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| GET | `/api/app/access/trustees` | – | `200 { active, former }` |
| POST | `/api/app/access/trustees` | `{ name, email }` | `201` · `400` (Validierung, eigene E-Mail, Grenze 10) |
| DELETE | `/api/app/access/trustees/{partyId}` | – | `204` · `404` |
| POST | `/api/app/access/trustees/{partyId}/invitation/resend` | – | `200` · `404` · `429` |
| POST | `/api/app/access/trustees/{partyId}/invitation/revoke` | – | `200` · `404` |
| GET | `/api/app/access/trustees/{partyId}/permissions` | – | `200 { A: "<level>", …, H: "<level>" }` · `404` |
| PUT | `/api/app/access/trustees/{partyId}/permissions` | `{ A?: "<level>", …, H?: "<level>" }` | `200` · `400` · `404` |
| POST | `/api/app/access/invitations/{token}/accept` | – | `200` · `400 { code: "wrong_email" }` · `404` (ungültig, abgelaufen, widerrufen, angenommen – nicht unterscheidbar) |
| GET | `/api/app/access/for-others` | – | `200` Liste der Akten, für die ich angenommene Vertrauensperson bin |

## Nicht im Umfang

Initiator-Rolle, Aufsichtsperson, Identitätsprüfung, Benachrichtigung im Ernstfall (C6), Playbook (C7).

## Akzeptanzkriterien

- **AK-C3-01** Vertrauenspersonen lassen sich hinzufügen; Einladung kommt per E-Mail mit funktionierendem Link.
- **AK-C3-02** Grenzen und Validierung: 10 aktive Personen, keine eigene E-Mail, gültige E-Mail, Name Pflicht.
- **AK-C3-03** Einladung annehmen funktioniert für bestehende und neue Konten; falsche E-Mail und ungültige Tokens werden abgewiesen.
- **AK-C3-04** Erneut senden macht das alte Token ungültig; widerrufene und abgelaufene Tokens funktionieren nicht. Die Mailbegrenzung aus F3 greift beim Einladen und erneut Senden.
- **AK-C3-05** Rechte pro Block lassen sich setzen, Schnellauswahl funktioniert, Änderungen bleiben nach Neuladen.
- **AK-C3-06** Entfernen beendet die Rolle (historisiert, nicht gelöscht) und entfernt die Rechte.
- **AK-C3-07** `requireTrusteeAccess` gewährt nur bei angenommener Rolle, aktivem Ernstfall und ausreichender Stufe Zugriff (Unit-Tests für jede Bedingung einzeln).
- **AK-C3-08** „Für andere“ zeigt Ben Annas Benennung ohne Inhalte.
- **AK-C3-09** Alle Aktionen erscheinen im Protokoll, Rechteänderungen mit altem und neuem Wert.
- **AK-C3-10** Datentrennung: Carla kann Annas Vertrauenspersonen weder sehen noch ändern; Ben kann seine eigenen Rechte nicht ändern.
