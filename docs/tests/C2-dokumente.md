# Testprotokoll C2 – Dokumente

Grundlage: `docs/specs/C2-dokumente.md` · Pflichtprüfungen: alle; P-02, P-10, P-12 für Dokumente jetzt aktiv

**Voraussetzungen:** F4 abgenommen, frischer Seed. Testdateien in `e2e/C2/fixtures/`: `muster-verfuegung.pdf` (ca. 200 KB), `foto.jpg`, `scan.png`, `gross.pdf` (10,5 MB), `programm.exe`, `getarnt.pdf` (Inhalt einer `.exe`, Endung `.pdf`), `text.txt`. Alle Inhalte erfunden.

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-C2-01 | 02 | Als neue Nutzerin Dora `/app/dokumente`, Datei auswählen. | Testhinweis-Dialog erscheint; ohne „Verstanden“ kein Upload. |
| T-C2-02 | 02 | Nach Bestätigung zweite Datei hochladen; abmelden, anmelden, dritte Datei. | Dialog erscheint nicht mehr. |
| T-C2-03 | 01 | `muster-verfuegung.pdf` per Drag & Drop in Block A. | Fortschritt sichtbar; Eintrag in der Liste mit Block A, Typ PDF, korrekter Größe. |
| T-C2-04 | 01 | `foto.jpg` und `scan.png` gleichzeitig auswählen. | Beide hochgeladen, je eigener Fortschritt; Block Standard „G“. |
| T-C2-05 | 03 | `text.txt` und `programm.exe` auswählen. | Im Browser abgelehnt mit Hinweis auf erlaubte Typen. |
| T-C2-06 | 03 | `gross.pdf` auswählen. | Abgelehnt mit Hinweis auf 10 MB. |
| T-C2-07 | 03 | Upload-Adresse per direktem API-Aufruf für `text/plain` bzw. 11 MB anfordern. | Serverseitig abgelehnt. |
| T-C2-08 | 03 | Akte per `factories.createDocuments` auf 50 Dokumente bringen, 51. hochladen. | Abgelehnt mit Hinweis auf die Grenze. Gleiches für 200 MB Gesamtgröße. |
| T-C2-09 | 04 | `getarnt.pdf` hochladen. | Nach Upload Fehlermeldung; nicht in der Liste; Objekt nicht im Bucket; keine Zeile in `document`. |
| T-C2-10 | 04 | Upload-Adresse anfordern, aber nicht hochladen; Zeitstempel der Zeile auf > 1 Stunde zurücksetzen; Liste aufrufen. | Ausstehende Zeile bereinigt. |
| T-C2-11 | 05 | `muster-verfuegung.pdf` herunterladen, Prüfsumme (SHA-256) vergleichen. | Identisch; Dateiname = Anzeigename; Browser lädt herunter statt anzuzeigen. |
| T-C2-11a | 05 | Dokument in „Patientenverfügung – Müller „Entwurf““ umbenennen und herunterladen; Header `Content-Disposition` der signierten Adresse prüfen. | Gespeicherter Dateiname `Patientenverfügung – Müller „Entwurf“.pdf` mit Umlauten; Header enthält `filename*=UTF-8''…` und einen ASCII-Ersatz in `filename`. |
| T-C2-12 | 06 | Download-Adresse abgreifen, 90 Sekunden warten, aufrufen. | Abgelaufen. |
| T-C2-13 | 07 | Dokument umbenennen in „Patientenverfügung (Muster)“, Block auf F ändern, neu laden. | Beides gespeichert; Filter „F“ zeigt es. |
| T-C2-14 | 07 | Umbenennen auf leeren Namen bzw. 121 Zeichen. | Abgelehnt. |
| T-C2-15 | 07 | Dokument entfernen, Nachfrage bestätigen; Bucket prüfen. | Nicht mehr in der Liste; Objekt im Bucket gelöscht; Zeile mit `deleted_at`. |
| T-C2-16 | 08 | `storage_key` aller Dokumente in der DB prüfen. | Nur UUIDs, keine Dateinamen. |
| T-C2-17 | 09 | Protokoll nach T-C2-03 bis T-C2-15. | Einträge für upload, download, rename, move, delete. |
| T-C2-18 | 10 | Als Carla: Annas Dokument-IDs für Download, Umbenennen, Entfernen und Upload-Abschluss aufrufen. | 404; Annas Dokumente unverändert. |
| T-C2-19 | 10 | Als Ben (kein Ernstfall) Download-Adresse für Annas Dokument anfordern. | 404. |
| T-C2-20 | 10 | Als Carla `POST /api/app/vault/uploads` mit zusätzlichem Feld `willFileId` = Annas Akte senden und hochladen. | Feld wird ignoriert: Das Dokument landet in Carlas Akte; Annas Dokumente unverändert. |
| T-C2-21 | – | Belegungsanzeige nach Uploads und Entfernen. | Zahlen stimmen mit der DB überein. |
| T-C2-22 | – | Seite bei 360 px und nur per Tastatur (Auswahl-Knopf statt Drag & Drop). | Hochladen und alle Aktionen möglich. |
| T-C2-23 | – | Bucket-Inhalt ohne Zugangsschlüssel abrufen. | Verweigert. |
| T-C2-25 | 03 | Upload-Adresse für `muster-verfuegung.pdf` mit korrekter Größe anfordern, dann mit der Adresse direkt (ohne Browser) `gross.pdf` per PUT senden; zweiter Versuch mit korrekter Datei, aber anderem `Content-Type`. | Speicher lehnt beide Uploads ab (Signatur passt nicht); Dokument bleibt `ausstehend` und wird nach T-C2-10 bereinigt. |
| T-C2-24 | 11 | Per Testhilfe (`e2e/helpers/db`) für Annas Akte einen Fall und ein `bereit`-Dokument mit Zeile in `evidence` anlegen (Block G, 1 MB). Danach `/app/dokumente` und `GET /api/app/vault/documents?block=G`; zusätzlich Unit-Test für `vault.listDocuments` und die Grenzprüfung mit 49 eigenen Dokumenten plus einem Nachweis. | Nachweis nicht in Liste und `items`; `usage` ohne den Nachweis; das 50. eigene Dokument ist erlaubt, das 51. abgelehnt. |

**Abnahme:** alle Testfälle bestanden.
