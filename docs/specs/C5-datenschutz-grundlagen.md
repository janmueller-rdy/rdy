# C5 – Datenschutz-Grundlagen

Welle 2 · Braucht: F4 · Parallel: ja · Modul: `src/modules/privacy`, Routen `src/app/(public)/datenschutz`, `src/app/(public)/testbedingungen`, `src/app/(app)/app/einstellungen/**`, `src/app/(app)/app/protokoll/**`

## Ziel

Testnutzer wissen, was mit ihren Daten geschieht, können alles exportieren und ihr Konto vollständig löschen. Die Urheberin sieht im Protokoll, wer wann was mit ihren Daten getan hat.

## Umfang

### Texte

1. Seiten `/datenschutz` und `/testbedingungen` mit **Entwurfstexten**, oben deutlich markiert: „Entwurf – juristische Prüfung ausstehend“. Inhalte mindestens:
   - Datenschutz: Verantwortlicher (Platzhalter), welche Daten (Konto, Willensdaten, Dokumente, Feedback, anonyme Nutzungsstatistik, Server-Protokolle mit IP-Adressen und ihre Speicherdauer laut D1), Zweck (Test des Produkts), Speicherort (EU, Anbieter als Platzhalter), Dauer (bis Ende der Testphase, dann vollständige Löschung), Rechte (Auskunft, Export, Löschung, Widerruf), Kontakt.
   - Testbedingungen: Testnutzer spielen eine vorgegebene Persona; nur erfundene Dokumente und Angaben, ausdrücklich keine eigenen Gesundheitsdaten (H-01); keine Verfügbarkeitszusage, keine Rechtsberatung, Ende der Testphase mit Löschung, Feedback darf ausgewertet werden.
2. Versionsnummern in `src/modules/privacy/versions.ts` (aus F3). Ändert sich eine Version, muss jeder Nutzer beim nächsten Aufruf von `/app` auf einer Zwischenseite erneut zustimmen; erst dann geht es weiter.
2a. **Impressum** `/impressum` (Entscheidung M-10 vom 14.12.2026): Angaben nach § 5 DDG als Platzhalter in `src/modules/privacy/impressum.ts` (Name, Anschrift, E-Mail, ggf. Register und USt-ID), markiert wie die Entwurfstexte. Die echten Angaben trägt die Orga vor D1 ein. Ohne Anmeldung erreichbar.
3. Links zu Datenschutz, Testbedingungen und Impressum im Fußbereich jeder Seite, auch vor der Anmeldung.

### Einstellungen `/app/einstellungen`

4. Bereich „Profil“: Anzeigename ändern (1–80 Zeichen); E-Mail-Adresse nur anzeigen.
5. Bereich „Passwort ändern“ (aktuelles + neues Passwort, Regeln aus F3).
6. Bereich „Meine Daten exportieren“:
   - Knopf erzeugt eine ZIP-Datei mit: `willensakte.json` (Einträge und Blockzustände), `versionen.json`, `vertrauenspersonen.json` (Namen, E-Mails, Rechte), `fuer-andere.json` (Akten, für die ich Vertrauensperson bin – nur Name und Rechte), `protokoll.json`, `einwilligungen.json`, `feedback.json` (eigene Rückmeldungen), Ordner `dokumente/` mit allen eigenen Dokumenten unter Anzeigenamen (über `vault.listDocuments`, also ohne Nachweise aus dem Ernstfall, Entscheidung H-10) (Namenskollisionen mit Zähler auflösen), `LIESMICH.txt` mit Erklärung der Dateien.
   - Erzeugung synchron (Testmengen), Ablage im Bucket `exports`, Download über signierte Adresse (10 Minuten).
   - Exportdateien älter als 24 Stunden werden beim nächsten Export oder durch das Bereinigungsskript (D1) gelöscht.
7. Bereich „Konto löschen“:
   - Erklärung, was gelöscht wird und dass das nicht rückgängig zu machen ist.
   - Bestätigung durch Eingabe von „LÖSCHEN“ und des Passworts.
   - Ablauf in dieser Reihenfolge (Datenbankschritte in einer Transaktion; Bucket-Objekte zuerst, damit keine verwaisten Dateien bleiben):
     1. Alle Dokumente der eigenen Akte im Bucket löschen, einschließlich Nachweisen, die Vertrauenspersonen dort abgelegt haben (`vault.deleteAllForWillFile`), eigene Exporte im Bucket `exports` löschen.
     2. Alle Rollen mit `subject_party_id` = eigene Party beenden (`valid_to = now()`): die eigene Urheber-Rolle und die Rollen aller Vertrauenspersonen dieser Akte. Diese sehen die Akte danach nicht mehr unter „Für andere“.
     3. Eigene Akte mit allem Abhängigen löschen (`will_file`, Kaskade laut F2). Protokolleinträge (`audit_event`) bleiben unverändert stehen; sie tragen nach Schritt 7 keinen Personenbezug zur Urheberin mehr.
     4. Eigene Rollen als Vertrauensperson in fremden Akten beenden (`valid_to = now()`), zugehörige `permission`-Zeilen löschen, `invitation`-Zeilen an die eigene Party löschen (sie enthalten die E-Mail-Adresse), `wrapped_key`-Zeilen der eigenen Party löschen.
     5. Feedback vom Personenbezug lösen (`party_id = NULL`).
     6. Einwilligungen, Sitzungen, Konten und Benutzer (Better Auth) löschen, ebenso die Zeile in `login_throttle` zur eigenen E-Mail-Adresse.
     7. Eigene Party **anonymisieren** laut F2 Nr. 5 (nicht löschen). Verweise in fremden Akten (Protokoll, Nachweise, Übergänge im Ernstfall, Rollen) bleiben gültig und zeigen „Gelöschte Person“.
     8. Protokolleintrag `privacy.account.delete` (Akteur: die anonymisierte Party, kein Personenbezug in `meta`).
   - Andere Urheber, bei denen die Person Vertrauensperson war, sehen sie als „Gelöschte Person · entfernt“ (Rolle beendet). Ihre früheren Aktionen bleiben im Protokoll dieser Urheber als „Gelöschte Person hat …“ sichtbar.
   - **Für die juristische Prüfung:** Bei nur einer Vertrauensperson kann die Urheberin „Gelöschte Person“ im Protokoll weiterhin zuordnen. Das Fortbestehen des Protokolls wird mit der Nachvollziehbarkeit von Zugriffen auf ihre Daten begründet; diese Abwägung ist Teil der Orga-Aufgabe „Datenschutzhinweis juristisch prüfen“.
   - Danach Abmeldung und Seite „Dein Konto wurde gelöscht.“
   - Bestätigungsmail an die alte Adresse.

### Protokoll `/app/protokoll`

8. Liste der `audit_event`-Einträge zur eigenen Akte, neueste zuerst, 50 pro Seite.
9. Jede Zeile in Klartext, z. B. „14.12.2026, 10:32 · Ben Beispiel hat das Dokument ‚Patientenverfügung (Muster)‘ heruntergeladen.“ Unbekannte Aktionen werden generisch dargestellt („Aktion: …“), nie ausgelassen.
10. Filter: „Alle“, „Nur meine Aktionen“, „Nur Aktionen anderer“.
11. Den Klartext der Aktionen liest C5 aus der Registry `src/modules/audit/registry.ts` (F4); jeder Cluster pflegt seine Aktionen in seiner eigenen `audit-actions.ts` (siehe `00-gemeinsam.md`, Abschnitt 3). C5 trägt dort nur die eigenen `privacy.*`-Aktionen ein.

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| POST | `/api/app/privacy/consent` | `{ kind, version }` | `201` · `400` (Version nicht aktuell) |
| PATCH | `/api/app/privacy/profile` | `{ displayName }` | `200` · `400` |
| POST | `/api/app/privacy/password` | `{ currentPassword, newPassword }` | `200` · `400` |
| POST | `/api/app/privacy/export` | – | `201 { url }` (10 Minuten gültig) |
| POST | `/api/app/privacy/delete-account` | `{ confirm: "LÖSCHEN", password }` | `200` (abgemeldet) · `400` |
| GET | `/api/app/privacy/audit?filter=alle\|meine\|andere&page=<n>` | – | `200 { items, page, pages }` |

## Nicht im Umfang

Endgültige Rechtstexte, Cookie-Banner (nicht nötig, da keine Cookies außer der Sitzung), Auskunft per Formular, Löschfristen-Automatik außer Exporten.

## Akzeptanzkriterien

- **AK-C5-01** Datenschutz, Testbedingungen und Impressum sind öffentlich erreichbar, als Entwurf markiert und enthalten die genannten Punkte; alle drei sind im Fußbereich verlinkt.
- **AK-C5-02** Eine Erhöhung der Version erzwingt beim nächsten Aufruf von `/app` die erneute Zustimmung.
- **AK-C5-03** Profilname und Passwort lassen sich ändern.
- **AK-C5-04** Der Export enthält alle genannten Dateien vollständig und korrekt; Dokumente sind byte-identisch.
- **AK-C5-05** Die Export-Adresse verfällt nach 10 Minuten; alte Exporte werden bereinigt.
- **AK-C5-06** Kontolöschung entfernt alle Daten laut Spezifikation, inkl. Objekten im Bucket; die Party ist anonymisiert und enthält keine personenbezogenen Daten mehr; Feedback bleibt ohne Personenbezug.
- **AK-C5-07** Nach Löschung einer Vertrauensperson sieht die Urheberin deren Rolle als beendet („Gelöschte Person · entfernt“); Rolle und frühere Protokolleinträge bleiben erhalten, Einladungen mit ihrer E-Mail-Adresse nicht.
- **AK-C5-10** Nach Löschung einer Urheberin sehen ihre Vertrauenspersonen die Akte nicht mehr. Eine erneute Registrierung mit derselben E-Mail-Adresse legt ein neues, leeres Konto an ohne Bezug zu den alten Daten.
- **AK-C5-08** Das Protokoll zeigt alle Aktionen zur eigenen Akte in Klartext, mit Filtern und Seiten.
- **AK-C5-09** Datentrennung: Niemand sieht Protokolle oder Exporte anderer.
