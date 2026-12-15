# Testprotokoll F3 – Anmeldung und Datentrennung

Grundlage: `docs/specs/F3-anmeldung.md` · Pflichtprüfungen: P-04, P-05, P-07, P-09, P-13

**Voraussetzungen:** F2 abgenommen, Seed geladen, Mailpit läuft. Automatisierung: Unit-Tests (Vitest) für Zugriffsfunktionen, Ende-zu-Ende-Tests mit Playwright, sobald F4 das Testgerüst liefert; bis dahin manuell oder mit einem einfachen Playwright-Setup im Cluster.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-F3-01 | 01 | Neu registrieren: „Dora Test“, `dora@example.test`, gültiges Passwort, beide Checkboxen. DB prüfen. | Benutzer, Party, Akte, Rolle `urheber`, 8 Blockzustände, 2 `consent`-Zeilen mit Version `0.1`. |
| T-F3-02 | 02 | Direkt nach Registrierung `/app` aufrufen. | Hinweis, die E-Mail zu bestätigen; kein Zugriff auf Inhalte. |
| T-F3-03 | 02 | Bestätigungslink aus Mailpit öffnen, `/app` aufrufen. | Zugriff möglich. |
| T-F3-04 | 03 | Registrieren mit 11-Zeichen-Passwort. | Abgelehnt, Meldung nennt die Mindestlänge. |
| T-F3-05 | 03 | Registrieren ohne eine der Checkboxen. | Abgelehnt, Meldung am betreffenden Feld. |
| T-F3-06 | 03 | Registrieren mit bereits vorhandener E-Mail. | Keine zweite Registrierung; Meldung verrät nicht eindeutig, ob die Adresse existiert (oder: Hinweis per Mail an die Adresse). |
| T-F3-07 | 04 | Als Anna anmelden, abmelden, `/app` aufrufen. | Nach Abmeldung Umleitung zu `/anmelden`. |
| T-F3-08 | 04 | Passwort vergessen für Anna, Link öffnen, neues Passwort setzen, damit anmelden. | Erfolgreich; altes Passwort funktioniert nicht mehr. |
| T-F3-09 | 04 | Denselben Link ein zweites Mal öffnen. | Ungültig. |
| T-F3-10 | 04 | Link erzeugen, Systemzeit bzw. Ablauf auf > 60 Minuten setzen, öffnen. | Ungültig. |
| T-F3-11 | 05 | Eigenes Konto per `factories`. 4 falsche Passwörter, dann das richtige. | Anmeldung erfolgreich; Zeile in `login_throttle` danach gelöscht. |
| T-F3-11a | 05 | Eigenes Konto per `factories`. 5 falsche Passwörter, dann das richtige. | 5. Versuch und richtiges Passwort: `429` mit „Anmeldung nicht möglich. Prüfe deine Angaben oder versuche es in 15 Minuten erneut.“; `locked_until` ≈ jetzt + 15 Minuten; Protokolleintrag `auth.login_locked` ohne E-Mail in `meta`. |
| T-F3-11b | 05 | Nach T-F3-11a `locked_until` per `time.backdate` in die Vergangenheit setzen, mit richtigem Passwort anmelden. | Erfolgreich. |
| T-F3-11c | 05 | Konto wie in T-F3-11a sperren, dann Passwort über den E-Mail-Link zurücksetzen und mit dem neuen Passwort anmelden. | Erfolgreich, Sperre aufgehoben. |
| T-F3-11d | 05, 10 | 5 Fehlversuche mit `niemand@example.test` (nicht registriert); Antworten mit T-F3-11a vergleichen. | Gleiche Codes und gleiche Meldung wie beim bestehenden Konto. |
| T-F3-11e | 05 | Unit-Test `login-throttle`: 5 Fehlversuche mit 16 Minuten Abstand zwischen dem ersten und dem fünften. | Keine Sperre (Zeitfenster abgelaufen, Zähler beginnt neu). |
| T-F3-12 | 06 | Abgemeldet `/app/willensakte` aufrufen. | Umleitung auf `/anmelden?weiter=/app/willensakte`; nach Anmeldung Rückkehr dorthin. |
| T-F3-13 | 06 | Abgemeldet `GET /api/app/…` (beliebige vorhandene Route). | 401 ohne Daten. |
| T-F3-14 | 06 | `weiter=https://example.com` an `/anmelden` anhängen, anmelden. | Keine Weiterleitung auf fremde Domain; Ziel ist `/app`. |
| T-F3-15 | 07 | Unit-Test: `requireOwned('will_entry', <Annas Eintrag>)` als Carla. | `notFound()`. Als Anna: Datensatz. |
| T-F3-16 | 07 | Unit-Test: `requireTrusteeAccess` als Ben für Annas Akte. | `notFound()` (Platzhalter bis C3). |
| T-F3-17 | 08 | Party `eva@example.test` ohne `user_id` anlegen (wie durch Einladung), dann mit dieser E-Mail registrieren. | Genau eine Party, jetzt mit `user_id`. |
| T-F3-18 | 09 | Nach T-F3-07 und T-F3-08 `audit_event` lesen. | Einträge `auth.login`, `auth.logout`, `auth.password_reset` mit Annas Party. |
| T-F3-19 | 10 | Anmelden mit unbekannter E-Mail und mit bekannter E-Mail + falschem Passwort. | Identische Fehlermeldung. |
| T-F3-20 | – | Cookie-Attribute im Browser prüfen. | `HttpOnly`, `SameSite=Lax`; außerhalb von localhost `Secure`. |
| T-F3-21 | 06 | `/admin` als Admin, als Anna und abgemeldet aufrufen; abgemeldet zusätzlich `GET /api/admin/beliebig`. | Admin: Seite „Interner Bereich“; Anna: 404; abgemeldet: 404 ohne Umleitung zum Login, auch die API. |
| T-F3-22 | 11 | Eigenes Konto per `factories`; „Passwort vergessen“ 4-mal hintereinander für dieselbe Adresse; Mailpit prüfen. | 4-mal dieselbe Antwort im Browser; genau 3 Mails in Mailpit. |
| T-F3-23 | 11 | „Passwort vergessen“ für `niemand@example.test` 4-mal. | Gleiche Antworten wie in T-F3-22; keine Mail; `mail_throttle` enthält keine Adresse im Klartext. |

**Abnahme:** alle Testfälle bestanden.
