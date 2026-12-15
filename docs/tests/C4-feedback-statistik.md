# Testprotokoll C4 – Feedback und Nutzungsstatistik

Grundlage: `docs/specs/C4-feedback-statistik.md` · Pflichtprüfungen: alle

**Voraussetzungen:** F4 abgenommen, frischer Seed. Für T-C4-12 bis T-C4-15 `ANALYTICS_ENABLED=true` und Umami läuft; sonst `false`.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C4-01 | 01 | Als Anna jede `/app`-Seite öffnen. | „Rückmeldung geben“ sichtbar. |
| T-C4-02 | 01 | Bei 360 px auf Willensakte und Dokumente. | Knopf verdeckt keine Bedienelemente (alle Knöpfe der Seite klickbar). |
| T-C4-03 | 01 | Nur per Tastatur Dialog öffnen, ausfüllen, senden, schließen. | Möglich; Fokus kehrt zum Knopf zurück. |
| T-C4-04 | 02 | Auf einer Block-Seite Bewertung 4 und Text „Die Leitfragen helfen.“ senden. | Bestätigungstext; Zeile in `feedback` mit `kind = allgemein`, Bewertung 4, `page_path = /app/willensakte/[block]`. |
| T-C4-05 | 02 | Ohne Text bzw. mit 4 Zeichen bzw. 2001 Zeichen senden. | Abgelehnt, auch per direktem API-Aufruf. |
| T-C4-06 | 02 | Ohne Bewertung senden. | Gespeichert, `rating = NULL`. |
| T-C4-07 | 03 | 21 Rückmeldungen innerhalb einer Stunde. | Die 21. wird mit freundlicher Meldung abgelehnt. |
| T-C4-08 | 04 | `askAfterSimulation()` über eine Testseite oder einen Testaufruf zweimal auslösen. | Dialog nur beim ersten Mal; Zeile mit `kind = simulation`. |
| T-C4-09 | 05 | Als Admin `/admin/feedback`. | Alle Rückmeldungen, keine E-Mail-Adressen, Filter und Durchschnitt je Seite funktionieren. |
| T-C4-10 | 05 | Als Anna `/admin/feedback` und Export-Adresse. | 404. |
| T-C4-11 | 06 | CSV exportieren, in Excel öffnen (oder Inhalt prüfen: BOM, Semikolon, Anführungszeichen bei Zeilenumbrüchen). | Umlaute korrekt, eine Zeile je Rückmeldung, Text mit Zeilenumbruch bleibt in einer Zelle. |
| T-C4-12 | 07 | Willensakte, Block-Seite, Einladungslink aufrufen; Umami-Dashboard prüfen. | Seitenaufrufe mit Platzhaltern statt IDs; Einladungslink ohne Token. |
| T-C4-13 | 07 | Eintrag anlegen, Dokument hochladen, Feedback senden. | Ereignisse `will_entry_created` (mit Block), `document_uploaded` (mit Typ), `feedback_sent`; keine Namen, Titel oder Texte in den Eigenschaften. |
| T-C4-14 | 08 | Cookies im Browser nach mehreren Seitenaufrufen prüfen; Netzwerkprotokoll prüfen. | Keine Statistik-Cookies; alle Anfragen an die eigene Domain, Statistik-Anfragen nur an `/stats/script.js` und `/stats/api/send`. |
| T-C4-15 | 09 | Mit `ANALYTICS_ENABLED=false` Seiten aufrufen und Aktionen ausführen. | Kein Skript im HTML, keine Anfragen an Umami. |
| T-C4-16 | – | Feedback-Texte auf verbotene Begriffe in der Oberfläche prüfen (`check:words`). | Keine Treffer. |

**Abnahme:** alle Testfälle bestanden.
