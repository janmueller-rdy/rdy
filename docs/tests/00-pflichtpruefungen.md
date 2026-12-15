# 00 – Pflichtprüfungen (bei jedem Merge)

Diese Prüfungen laufen bei jedem Pull Request, unabhängig vom Cluster. Sie werden ab F4 automatisiert in der CI ausgeführt. Ein roter Befund blockiert den Merge.

**Voraussetzungen:** Seed-Daten geladen (Konten siehe `docs/specs/00-gemeinsam.md`, Abschnitt 7). Prüfungen, deren Funktion noch nicht existiert, werden als „übersprungen“ markiert, nicht als „bestanden“.

| ID | Prüfung | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| P-01 | Datentrennung über die Oberfläche | Als Carla anmelden. Alle Seiten unter `/app` aufrufen. | Nirgends erscheinen Annas Einträge, Dokumente, Vertrauenspersonen oder Protokolleinträge. |
| P-02 | Datentrennung über direkte Adressen | Als Carla die IDs von Annas Einträgen, Versionen, Dokumenten, Einladungen und Ernstfällen direkt aufrufen (Seiten und API-Routen, GET und schreibende Methoden). | Jede Anfrage liefert 404. Keine Daten im Antworttext. In der Datenbank hat sich nichts geändert. |
| P-03 | Vertrauensperson vor dem Ernstfall | Als Ben anmelden, solange bei Anna kein Ernstfall aktiv ist. Annas Inhalte über Oberfläche und direkte Adressen aufrufen. | Ben sieht nur, dass er als Vertrauensperson benannt ist. Inhalte und Dokumente liefern 404. |
| P-04 | Ohne Anmeldung | Abgemeldet alle Routen unter `/app`, `/api/app`, `/admin` und `/api/admin` aufrufen. | `/app/**` leitet zum Login um; `/api/app/**` liefert 401 ohne Daten; `/admin/**` und `/api/admin/**` liefern 404. `/api/auth/**` und `/api/health` sind ausgenommen. |
| P-05 | Admin-Bereich | Als Anna `/admin`, jede Admin-Seite des Clusters und jede Route unter `/api/admin` aufrufen. | 404. |
| P-06 | Testhinweis | Jede Seite (öffentlich und angemeldet) bei 360 px und 1280 px Breite aufrufen. | Der Hinweis „Testumgebung – bitte keine echten Dokumente oder persönlichen Daten eingeben.“ ist sichtbar und lässt sich nicht schließen. |
| P-07 | Verbotene Begriffe | `pnpm check:words` ausführen. | Keine Treffer für Funnel, Lead, Upsell, Conversion, Case, Abwicklung, Paket oder „ready.“ in Oberflächentexten, E-Mail-Vorlagen und PDF-Vorlagen. |
| P-08 | Wortmarke | Alle Seiten, E-Mails (Mailpit) und PDFs ansehen. | Die Marke erscheint ausschließlich als „rdy.“. |
| P-09 | Geheimnisse | Secret-Scan (gitleaks) über das Repo. | Keine Treffer. `.env` ist nicht eingecheckt. |
| P-10 | Download-Adressen | Eine Download-Adresse eines Dokuments erzeugen, 90 Sekunden warten, erneut aufrufen. | Abgelaufen, kein Inhalt. |
| P-11 | Barrierefreiheit | axe-core auf Start, Login, Übersicht, Willensakte, Dokumente, Vertrauenspersonen, Ernstfall, Playbook. | Keine Verstöße der Stufe „critical“ oder „serious“. |
| P-12 | Protokoll | Als Anna einen Eintrag anlegen, ein Dokument herunterladen, ein Recht ändern. Tabelle `audit_event` prüfen. | Für jede Aktion genau ein Eintrag mit Akteur, Zeit, Aktion, Ziel. Das Aufrufen ihrer eigenen Seiten durch Anna erzeugt keine Einträge. `meta` enthält keine Namen, E-Mail-Adressen oder Inhalte. |
| P-13 | Protokoll unveränderlich | Per SQL versuchen, ein `audit_event` zu ändern, zu löschen und die Tabelle zu leeren (ohne `rdy.allow_audit_delete`). | Die Datenbank verweigert alle drei Versuche. |
| P-14 | Sicherheitsrichtlinie (CSP) | Jede Seite des Clusters aufrufen und bedienen; Browserkonsole und Antwort-Header prüfen (automatisch über eine Playwright-Fixture aus F4, die Konsolenmeldungen zu CSP-Verstößen als Fehler wertet). | Header `Content-Security-Policy` mit Nonce, ohne `unsafe-inline`/`unsafe-eval` bei Skripten; keine CSP-Verstöße in der Konsole. Gilt ab dem Cluster, der die CSP einführt (D1 Nr. 5; die Umsetzung in `src/proxy.ts` gehört zu F3). |

## Ergebnisbericht

Der Testagent liefert je Lauf: Commit-Hash, Datum, Tabelle mit ID und Ergebnis (bestanden / fehlgeschlagen / übersprungen) und für jeden Fehlschlag ein Issue mit Schritten zum Nachstellen.
