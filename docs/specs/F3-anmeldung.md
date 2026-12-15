# F3 – Anmeldung und Datentrennung

Welle 1 · Braucht: F2 · Parallel: nein · Grundlage: `00-gemeinsam.md`

## Ziel

Nutzer können sich registrieren, anmelden und abmelden. Jede Person sieht ausschließlich die eigenen Daten. F3 stellt die Zugriffsfunktionen bereit, die alle späteren Cluster verwenden.

## Umfang

1. **Better Auth** mit Drizzle-Adapter und E-Mail/Passwort.
   - Passwort mindestens 12 Zeichen; keine weiteren Komplexitätsregeln.
   - E-Mail-Bestätigung vor der ersten Nutzung von `/app` (Mail über `src/lib/mail`).
   - Passwort zurücksetzen per E-Mail-Link (gültig 60 Minuten).
   - **Kontosperre nach Fehlversuchen (Entscheidung H-04 vom 14.12.2026):** Better Auth begrenzt nur je IP und Pfad, eine Sperre je Konto bringt es nicht mit. Deshalb ein eigener Zähler in `src/modules/identity/login-throttle.ts`, eingehängt über die Hooks von Better Auth vor und nach `/sign-in/email`:
     - Tabelle `login_throttle` (F2), Schlüssel ist die normalisierte E-Mail (`lower(trim(email))`); gezählt wird für **jede** eingegebene Adresse, auch unbekannte, damit sich registrierte und nicht registrierte Adressen gleich verhalten (AK-F3-10).
     - **5 Fehlversuche innerhalb von 15 Minuten** → Sperre für **15 Minuten** (`locked_until`). Während der Sperre wird jede Anmeldung für diese Adresse abgelehnt, auch mit richtigem Passwort, ohne das Passwort zu prüfen.
     - Meldung für falsches Passwort, unbekannte Adresse und Sperre: jeweils „Anmeldung nicht möglich. Prüfe deine Angaben oder versuche es in 15 Minuten erneut.“ HTTP `401` bzw. bei Sperre `429`, für bekannte und unbekannte Adressen gleich.
     - Erfolgreiche Anmeldung löscht die Zeile. Ein erfolgreiches Zurücksetzen des Passworts hebt die Sperre ebenfalls auf.
     - Protokoll: `auth.login_locked` beim Setzen einer Sperre für ein bestehendes Konto (ohne E-Mail in `meta`).
     - Schwelle und Dauer als Konstanten in `login-throttle.ts`, nicht als Umgebungsvariablen.
   - Zusätzlich die eingebaute Begrenzung von Better Auth je IP mit `storage: "database"` aktivieren (Standardregeln; übersteht Neustarts).
   - **Begrenzung ausgehender Mails (Entscheidung M-03 vom 14.12.2026):** `src/lib/mail/throttle.ts`, aufgerufen von `sendMail` vor jedem Versand an eine Adresse, die nicht die des angemeldeten Kontos ist, sowie bei Registrierung und „Passwort vergessen“. Gezählt wird in `mail_throttle` (F2):
     - je Empfängeradresse höchstens **3 Mails derselben Art pro Stunde** und **10 Mails insgesamt pro 24 Stunden**
     - je Absenderkonto höchstens **20 Einladungsmails pro 24 Stunden** (Einladen und „erneut senden“, C3)
     - Wird eine Grenze erreicht, geht keine Mail hinaus. Bei Registrierung und „Passwort vergessen“ bleibt die Antwort an den Browser unverändert (AK-F3-10: nichts verraten); bei Einladungen antwortet die Route mit `429` und „Du hast heute schon viele Einladungen verschickt. Versuche es morgen erneut.“
     - Grenzen als Konstanten in `throttle.ts`. Jeder unterdrückte Versand wird als Warnung ohne Adresse geloggt.
   - Sitzung als `httpOnly`-, `secure`- (außer lokal) und `sameSite=lax`-Cookie, Laufzeit 7 Tage.
2. **Registrierung** (`/registrieren`): Name, E-Mail, Passwort, zwei Pflicht-Checkboxen „Ich habe die Datenschutzhinweise gelesen“ und „Ich akzeptiere die Testbedingungen und trage nur erfundene Angaben meiner Testperson ein“. Beide werden in `consent` mit der Version aus `src/modules/privacy/versions.ts` gespeichert (Datei in F3 mit Version `0.1` anlegen; Texte liefert C5).
3. **Nach der Registrierung** in einer Transaktion: `party` (mit `user_id`), `will_file`, `role_assignment` (Rolle `urheber`, `subject_party_id` = eigene Party), acht `will_block_state`-Zeilen.
   - Existiert bereits eine `party` mit dieser E-Mail ohne `user_id` (eingeladene Vertrauensperson), wird sie verknüpft statt neu angelegt.
4. **Seiten:** `/anmelden`, `/registrieren`, `/passwort-vergessen`, `/passwort-neu`, `/email-bestaetigen`. Schlicht, Texte nach Abschnitt 5 von `00-gemeinsam.md`. Gestaltung wird in F4 vereinheitlicht.
5a. **Sicherheitsrichtlinie:** `src/proxy.ts` setzt zusätzlich die CSP mit Nonce laut D1 Nr. 5 (Entscheidung M-05); `connect-src` mit dem S3-Endpoint aus der Umgebung.
5. **Schutz der Routen:** `src/proxy.ts` (Next.js 16, früher „Middleware“) leitet nicht angemeldete Aufrufe von `/app/**` auf `/anmelden?weiter=…` um. API-Routen unter `/api/app/**` liefern 401. Unter `/admin/**` und `/api/admin/**` erhalten **alle Nicht-Admins, auch nicht angemeldete, `404`** – der Admin-Bereich verrät seine Existenz nicht (Entscheidung M-08). Admins melden sich über `/anmelden` an und rufen `/admin` danach direkt auf. Öffentlich ohne Anmeldung bleiben `/api/auth/**` (Better Auth) und `/api/health`.
6. **Admin-Erkennung:** `isAdmin(user)` prüft die E-Mail gegen `ADMIN_EMAILS` (kommagetrennt). Nicht-Admins erhalten unter `/admin/**` eine 404. F3 legt `/admin` als Platzhalterseite an: Überschrift „Interner Bereich“ und eine Liste der Admin-Seiten, die spätere Cluster ergänzen (C4 `/admin/feedback`, F4 `/admin/komponenten`, C6b `/admin/faelle`).
7. **Sitzung und Zugriffsfunktionen** (Regel „Module ohne Framework“, `00-gemeinsam.md` Abschnitt 3):
   - `src/lib/auth/session.ts`: `getCurrentParty()` → eigene `party` oder Weiterleitung (Seiten) bzw. 401 (API)
   - `src/modules/identity/access.ts`, jeweils mit der Party als erstem Parameter:
     - `getOwnWillFile(party)` → eigene Akte
     - `requireOwnWillFile(party, willFileId)` → Akte, wenn sie der Party gehört, sonst `NotFoundError`
     - `requireOwned(party, table, id)` → Datensatz, wenn er zur eigenen Akte gehört, sonst `NotFoundError`
   - Schnittstelle `requireTrusteeAccess(party, willFileId, block, minLevel)` in `src/modules/access/index.ts` als Platzhalter, der immer `NotFoundError` wirft; C3 ersetzt die Implementierung.
8. **Protokoll:** `auth.login`, `auth.logout`, `auth.password_reset` über `audit.log`.
9. **Seed vervollständigen**, falls F2 die Benutzer nicht über Better Auth anlegen konnte; die Seed-Konten sind bereits bestätigt.

## Nicht im Umfang

Passkeys, zweiter Faktor, Login per Link, Social Login (alle erst im MVP). Rechte von Vertrauenspersonen (C3). Texte der Datenschutzhinweise (C5).

## Akzeptanzkriterien

- **AK-F3-01** Registrierung mit gültigen Daten legt Benutzer, Party, Akte, Rolle, acht Blockzustände und zwei Einwilligungen an.
- **AK-F3-02** Ohne bestätigte E-Mail ist `/app` nicht nutzbar; nach Klick auf den Link schon.
- **AK-F3-03** Passwort unter 12 Zeichen und fehlende Checkboxen werden mit verständlicher Meldung abgelehnt.
- **AK-F3-04** Anmelden, Abmelden und Passwort zurücksetzen funktionieren; der Link läuft nach 60 Minuten ab und ist nur einmal nutzbar.
- **AK-F3-05** Nach 5 falschen Passwörtern innerhalb von 15 Minuten ist das Konto 15 Minuten gesperrt: auch das richtige Passwort wird abgelehnt, von jeder IP. Nach Ablauf oder nach Zurücksetzen des Passworts ist die Anmeldung wieder möglich. Für unbekannte Adressen verhält sich das System gleich.
- **AK-F3-06** Nicht angemeldet: `/app/**` leitet um, `/api/app/**` liefert 401, `/admin/**` und `/api/admin/**` liefern 404.
- **AK-F3-07** `requireOwned` liefert für Datensätze fremder Akten 404 (Unit-Test mit Annas und Carlas Daten).
- **AK-F3-08** Registriert sich eine zuvor eingeladene E-Mail-Adresse, wird die vorhandene Party verknüpft; es entsteht keine zweite.
- **AK-F3-09** Anmeldung, Abmeldung und Passwortänderung erscheinen in `audit_event`.
- **AK-F3-10** Fehlermeldungen beim Anmelden verraten nicht, ob eine E-Mail-Adresse registriert ist.
- **AK-F3-11** An dieselbe Adresse gehen höchstens 3 Mails derselben Art pro Stunde und 10 pro 24 Stunden; die Antwort an den Browser ändert sich dabei nicht.
