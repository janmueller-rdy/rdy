# Testprotokoll C5 – Datenschutz-Grundlagen

Grundlage: `docs/specs/C5-datenschutz-grundlagen.md` · Pflichtprüfungen: alle; P-12 für Protokollanzeige jetzt aktiv

**Voraussetzungen:** F4 abgenommen, frischer Seed (inkl. Dokumente). Für T-C5-07 ff. sollten C1–C3 gemergt sein; sonst mit Seed-Daten testen.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C5-01 | 01 | Abgemeldet `/datenschutz`, `/testbedingungen` und `/impressum`. | Erreichbar; Entwurfsmarkierung oben; alle Pflichtpunkte vorhanden, im Datenschutz auch Server-Protokolle mit Speicherdauer; Impressum mit allen Feldern nach § 5 DDG (Platzhalter). |
| T-C5-02 | 01 | Fußbereich auf Start, Anmeldung und einer `/app`-Seite. | Links zu allen drei Seiten. |
| T-C5-03 | 02 | Version Datenschutz auf `0.2` erhöhen, als Anna `/app` aufrufen. | Zwischenseite mit Zustimmung; ohne Zustimmung kein Zugriff auf `/app/**`; nach Zustimmung neue `consent`-Zeile mit `0.2`. |
| T-C5-04 | 03 | Anzeigename auf „Anna B.“ ändern; leer bzw. 81 Zeichen versuchen. | Änderung sichtbar in der Kopfzeile; ungültige Eingaben abgelehnt. |
| T-C5-05 | 03 | Passwort ändern mit falschem aktuellen Passwort; dann korrekt. | Erst abgelehnt, dann geändert; neue Anmeldung mit neuem Passwort. |
| T-C5-06 | 04 | Als Anna exportieren, ZIP entpacken. | Alle Dateien laut Spezifikation; `willensakte.json` enthält alle nicht gelöschten Einträge; Dokumente vollständig unter Anzeigenamen; SHA-256 identisch mit Upload. |
| T-C5-07 | 04 | Als Ben exportieren. | `fuer-andere.json` nennt Anna und Bens Rechte, aber keine Inhalte von Annas Akte. |
| T-C5-08 | 04 | Zwei Dokumente mit gleichem Anzeigenamen, exportieren. | Beide im ZIP, unterscheidbar benannt. |
| T-C5-09 | 05 | Export-Adresse nach 11 Minuten aufrufen. | Abgelaufen. |
| T-C5-10 | 05 | Exportdatei auf > 24 h alt setzen, neuen Export erzeugen. | Alte Datei im Bucket gelöscht. |
| T-C5-11 | 06 | Als Anna Konto löschen ohne korrektes „LÖSCHEN“ bzw. mit falschem Passwort. | Abgelehnt, nichts gelöscht. |
| T-C5-12 | 06 | Als Anna (vorher Feedback abgegeben) Konto korrekt löschen. DB und Buckets prüfen. | Keine Zeilen mehr zu Annas Akte, Benutzer, Sitzungen, Einwilligungen; Annas Party anonymisiert (`display_name = 'Gelöschte Person'`, `email`, `user_id`, `upload_notice_ack_at` leer, `deleted_at` gesetzt); in keiner Tabelle mehr Annas Name oder E-Mail-Adresse (Volltextsuche über alle Text- und JSON-Spalten); keine Objekte ihrer Dokumente und Exporte; Feedback-Zeilen existieren mit `party_id = NULL`; alle früheren `audit_event`-Zeilen zu Annas Akte existieren unverändert; Eintrag `privacy.account.delete`; abgemeldet; Bestätigungsseite; Mail an alte Adresse. |
| T-C5-13 | 06 | Mit Annas alten Zugangsdaten anmelden. | Nicht möglich. |
| T-C5-14 | 07 | Frischer Seed. Vorher ein Protokolleintrag mit Ben als Akteur in Annas Akte (per Testdaten). Als Ben Konto löschen, dann als Anna `/app/vertrauenspersonen` und `/app/protokoll`. | Ben als „Gelöschte Person · entfernt“; `role_assignment` existiert mit `valid_to` gesetzt; keine `permission`- und keine `invitation`-Zeilen für Bens Party; Protokoll zeigt den früheren Eintrag als „Gelöschte Person hat …“; Annas Akte sonst unverändert. |
| T-C5-14a | 10 | Frischer Seed. Als Anna Konto löschen, dann als Ben `/app/fuer-andere` und Annas frühere Playbook-Adresse. | Anna erscheint nicht mehr; Adresse liefert 404. |
| T-C5-14b | 10 | Nach T-C5-12 mit `anna@example.test` neu registrieren. | Neue Party und leere Akte; keine Verbindung zu alten Daten, Protokolleinträgen oder Vertrauenspersonen. |
| T-C5-15 | 08 | Als Anna Eintrag anlegen, Dokument herunterladen, Recht ändern; `/app/protokoll`. | Drei neue Zeilen oben, in Klartext, mit Datum, Uhrzeit und Akteur. |
| T-C5-16 | 08 | Filter „Nur Aktionen anderer“ (nach einem Download durch Ben in einem aktiven Ernstfall, sofern C6 vorhanden; sonst per Testdaten). | Nur Bens Aktionen. |
| T-C5-17 | 08 | Mehr als 50 Ereignisse erzeugen. | Seitenweise Navigation, keine Lücken oder Dopplungen. |
| T-C5-18 | 08 | Ereignis mit unbekannter Aktion per Test einfügen. | Generische Zeile „Aktion: …“ erscheint. |
| T-C5-19 | 09 | Als Carla Annas Protokoll- und Export-Adressen aufrufen. | 404. |
| T-C5-20 | – | Texte auf verbotene Begriffe und „ready.“ prüfen. | Keine Treffer. |

**Abnahme:** alle Testfälle bestanden. Juristische Prüfung der Texte ist ein Orga-Gate, kein Testfall.
