# Testprotokoll C3 – Vertrauenspersonen und Rechte

Grundlage: `docs/specs/C3-vertrauenspersonen-rechte.md` · Pflichtprüfungen: alle; P-03 jetzt aktiv

**Voraussetzungen:** F4 abgenommen, frischer Seed, Mailpit. Automatisiert in `e2e/C3/`; Zugriffsprüfung zusätzlich als Unit-Tests.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C3-01 | 01 | Als Anna „Vertrauensperson hinzufügen“: „Felix Test“, `felix@example.test`. | Felix in der Liste, Status „eingeladen“, alle Rechte „keine“; Mail in Mailpit mit Betreff laut Spezifikation und Link. |
| T-C3-02 | 01 | Mail-Text prüfen. | Name der Urheberin, Erklärung, Gültigkeit 14 Tage, Testhinweis; keine verbotenen Begriffe, keine Ausrufezeichen. |
| T-C3-03 | 02 | Hinzufügen ohne Namen; mit `kein-at-zeichen`; mit Annas eigener E-Mail. | Jeweils abgelehnt mit Meldung. |
| T-C3-04 | 02 | Anna auf 10 aktive Vertrauenspersonen bringen, 11. hinzufügen. | Abgelehnt. |
| T-C3-05 | 03 | Link aus T-C3-01 abgemeldet öffnen. | Erklärung mit Annas Namen, Knöpfe Anmelden/Registrieren. |
| T-C3-06 | 03 | Über diese Seite als Felix registrieren, E-Mail bestätigen. | Rückkehr zur Einladung; „Annehmen“ → Status bei Anna „angenommen“; nur eine Party für Felix. |
| T-C3-07 | 03 | Konto Gina (`gina@example.test`, bestätigt) per `factories.createUser` anlegen. Als Anna neue Einladung an Gina; Link öffnen, als Ben angemeldet. | Hinweis „andere Adresse“, keine Annahme möglich. |
| T-C3-08 | 03 | Als Gina annehmen. | Erfolgreich (bestehendes Konto). Carla bleibt ohne Bezug zu Anna. |
| T-C3-09 | 03 | Link aus T-C3-06 erneut öffnen. | „Diese Einladung ist nicht mehr gültig.“ |
| T-C3-10 | 03 | Zufälliges Token aufrufen. | Gleiche neutrale Meldung. |
| T-C3-11 | 04 | Neue Einladung, dann „erneut senden“; alten Link öffnen. | Alter Link ungültig, neuer gültig. |
| T-C3-12 | 04 | Einladung widerrufen, Link öffnen. | Ungültig; Status „widerrufen“. |
| T-C3-13 | 04 | `expires_at` einer Einladung in die Vergangenheit setzen, Link öffnen. | Ungültig; Status „abgelaufen“. |
| T-C3-14 | 05 | Für Felix: A=`sehen`, F=`entscheiden`, speichern, neu laden. | Werte bleiben; bei F Hinweis zur Identitätsprüfung. |
| T-C3-15 | 05 | „Überall sehen“, speichern; dann „Alles zurücksetzen“. | Erst alle `sehen`, dann alle `keine`. |
| T-C3-16 | 06 | Felix entfernen, Nachfrage bestätigen; DB prüfen. | Nicht mehr unter den aktiven Personen, sondern unter „Frühere Vertrauenspersonen“ mit Status „entfernt“; `role_assignment.valid_to` gesetzt (Zeile existiert noch); keine `permission`-Zeilen mehr. |
| T-C3-17 | 07 | Unit-Tests `requireTrusteeAccess` für Ben auf Annas Akte, Block A, `minLevel = sehen`: (a) kein Ernstfall, (b) Ernstfall aktiv, (c) aktiv aber Einladung nicht angenommen, (d) aktiv aber Rolle beendet, (e) aktiv, Block C (`informieren`), (f) aktiv, Block A mit `minLevel = ausfuehren`. | Nur (b) gewährt Zugriff; alle anderen `notFound()`. Ernstfall per Test-Stub von `emergency.isActive`. |
| T-C3-18 | 07 | `getTrusteeView` für Ben mit `assumeActive = true`. | Blöcke A, B, F, G mit den Seed-Stufen; C mit `informieren`; D, E, H fehlen. |
| T-C3-19 | 08 | Als Ben `/app/fuer-andere`. | Annas Name, Kurzfassung der Rechte, „Kein Ernstfall“, keine Inhalte. |
| T-C3-20 | 09 | Protokoll nach den obigen Schritten. | Einträge für add, invitation.send, accept, revoke, permission.change (mit alt/neu), remove. |
| T-C3-21 | 10 | Als Carla Annas Vertrauenspersonen-Seiten und Rechte-API (lesen, schreiben). | 404, nichts geändert. |
| T-C3-22 | 10 | Als Ben die Rechte-API für seine eigene Zeile in Annas Akte aufrufen. | 404, nichts geändert. |
| T-C3-23 | – | Rechte-Matrix bei 360 px und per Tastatur. | Bedienbar. |
| T-C3-24 | 04 | Eigenes Konto per `factories`; eine Vertrauensperson einladen und 3-mal „erneut senden“ innerhalb einer Stunde. | Die 3. Wiederholung (4. Mail an dieselbe Adresse) liefert `429` mit „Du hast heute schon viele Einladungen verschickt. Versuche es morgen erneut.“; das zuletzt verschickte Token bleibt gültig. |
| T-C3-25 | 04 | Eigenes Konto; per `e2e/helpers/db` 20 Zeilen `mail_throttle` (Art `invitation`, Absender = Konto) der letzten Stunde anlegen; neue Vertrauensperson hinzufügen. | `429`; keine Mail in Mailpit; keine neue Vertrauensperson angelegt. |

**Nutzertest-Fragen (manuell):** Verstehst du den Unterschied zwischen „vorbereiten“, „bestätigen“ und „entscheiden“? Wie lange brauchst du, um für eine Person die Rechte festzulegen? Gibt es jemanden, der für dich handeln soll, aber nicht alles in diesem Bereich sehen darf? (Häufige Ja-Antworten sprechen im MVP für getrennte Achsen Einsicht und Auftrag, siehe Entscheidung B-02.)

**Abnahme:** alle automatisierten Testfälle bestanden.
