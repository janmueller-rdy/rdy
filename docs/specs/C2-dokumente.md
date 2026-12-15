# C2 – Dokumente

Welle 2 · Braucht: F4 · Parallel: ja (mit C1, C3–C5) · Modul: `src/modules/vault`, Routen `src/app/(app)/app/dokumente/**`

## Ziel

Die Urheberin lädt Dokumente per Drag & Drop hoch, ordnet sie einem Themenblock zu und lädt sie wieder herunter. In Phase 0 ohne Ende-zu-Ende-Verschlüsselung; der Ablauf ist so gebaut, dass sie im MVP ergänzt werden kann.

## Umfang

### Hochladen

1. Seite `/app/dokumente` mit Ablagefläche („Dateien hierher ziehen oder auswählen“) und Knopf „Dateien auswählen“. Mehrere Dateien gleichzeitig möglich.
2. **Erster Upload:** Vor dem ersten Hochladen pro Konto ein Dialog: „Dies ist eine Testumgebung. Bitte lade nur erfundene Dokumente hoch.“ mit Checkbox „Verstanden“. Die Bestätigung wird in `party.upload_notice_ack_at` gespeichert.
3. **Erlaubt:** PDF, JPG, PNG. Bis 10 MB je Datei. Höchstens 50 Dokumente und 200 MB je Akte; Nachweise aus dem Ernstfall (Dokumente mit Zeile in `evidence`, C6b) zählen nicht mit. Verstöße werden vor dem Upload im Browser und erneut auf dem Server geprüft.
4. **Ablauf:**
   1. Browser fragt beim Server eine Upload-Adresse an (Dateiname, Typ, Größe, Block).
   2. Server prüft Zugriff und Grenzen, legt `document` mit `status = ausstehend` und zufälligem `storage_key` (UUID, ohne Dateiname) an, liefert eine signierte PUT-Adresse (gültig 5 Minuten). **Größe und Typ sind mitsigniert** (Entscheidung M-02 vom 14.12.2026): `PutObjectCommand` mit `ContentLength` = angegebene Größe und `ContentType` = angegebener Typ, beide als signierte Header (`signableHeaders`), sodass der Speicher einen Upload mit anderer Größe oder anderem Typ ablehnt. Der Browser sendet genau diese Header. Die Prüfung per `head` im Abschlussschritt bleibt als zweite Sicherung. F1 prüft mit Garage, dass der Speicher abweichende Größen ablehnt (T-C2-25); für IONOS prüft es D1 (T-D1-07a). Lehnt ein Speicher nicht ab, ist auf Presigned POST mit `content-length-range` umzustellen.
   3. Browser lädt direkt in den Bucket `vault` hoch und zeigt den Fortschritt je Datei.
   4. Browser meldet den Abschluss; Server prüft per `head` Größe und liest die ersten Bytes (`readRange`), vergleicht die Dateisignatur mit dem angegebenen Typ (PDF `%PDF`, PNG `89 50 4E 47`, JPG `FF D8 FF`). Passt alles: `status = bereit`. Sonst: Objekt löschen, Zeile löschen, Fehlermeldung.
5. `ausstehend`-Dokumente älter als 1 Stunde werden beim nächsten Aufruf der Dokumentenliste bereinigt (Objekt und Zeile).
6. **Block-Zuordnung:** Beim Hochladen auswählbar, Standard „G Dokumente“. Später änderbar.

### Liste und Verwaltung

7. Liste aller `bereit`-Dokumente ohne Nachweise (kein Eintrag in `evidence`): Anzeigename, Block, Typ, Größe (lesbar, z. B. „1,2 MB“), Datum. Filter nach Block, Sortierung nach Datum oder Name.
8. Aktionen je Dokument: Herunterladen, Umbenennen (Anzeigename 1–120 Zeichen), Block ändern, Entfernen (mit Nachfrage).
9. **Herunterladen:** Server prüft Zugriff, erzeugt signierte GET-Adresse mit 60 Sekunden Gültigkeit und `Content-Disposition: attachment; filename="<ASCII-Ersatz>"; filename*=UTF-8''<Anzeigename, prozentkodiert>` (RFC 6266/5987, damit Umlaute wie in „Patientenverfügung“ erhalten bleiben; der ASCII-Ersatz ersetzt ä/ö/ü/ß durch ae/oe/ue/ss und entfernt Anführungszeichen). Die Dateiendung passend zum Typ wird angehängt, falls der Anzeigename keine hat. Keine Vorschau im Browser.
10. **Entfernen:** Objekt im Bucket sofort löschen, Zeile mit `deleted_at` markieren.
11. Leerer Zustand: kurze Erklärung, welche Dokumente sinnvoll sind (z. B. Patientenverfügung, Vollmachten, Versicherungen), mit dem Hinweis „nur erfundene Beispiele“.
12. Belegung: „12 von 50 Dokumenten · 34 von 200 MB“.

### Schnittstellen für andere Cluster

13. `vault.getSummary(willFileId)` → `{ count, bytes }` ohne Nachweise.
14. `vault.listDocuments(willFileId, { blocks })` → bereite Dokumente der Blöcke ohne Nachweise (Zugriffsprüfung macht der Aufrufer). Damit sehen auch Vertrauenspersonen (C7) und der Export (C5) keine Nachweise.
15. `vault.createDownloadUrl(documentId, actorPartyId)` → Adresse; schreibt das Protokoll. Wird von C7 für Vertrauenspersonen genutzt.
16. `vault.deleteAllForWillFile(willFileId)` → für die Kontolöschung (C5); löscht alle Objekte der Akte einschließlich Nachweisen.
17. Protokoll: `vault.document.upload`, `vault.document.download`, `vault.document.rename`, `vault.document.move`, `vault.document.delete`.

### Schnittstellen (HTTP)

Konventionen laut `00-gemeinsam.md`, Regel 6.9. Uploads gehen immer in die eigene Akte; ein mitgeschicktes Feld `willFileId` wird ignoriert.

| Methode | Pfad | Body | Antwort |
| --- | --- | --- | --- |
| POST | `/api/app/vault/upload-notice` | – | `204` (setzt `upload_notice_ack_at`) |
| POST | `/api/app/vault/uploads` | `{ fileName, mimeType, sizeBytes, block? }` | `201 { id, uploadUrl }` · `400` (Typ, Größe, Grenzen, Hinweis nicht bestätigt) |
| POST | `/api/app/vault/uploads/{id}/complete` | – | `200` · `400` (Signatur passt nicht, Zeile und Objekt entfernt) · `404` |
| GET | `/api/app/vault/documents?block=<A–H>&sort=date\|name` | – | `200 { items, usage: { count, bytes } }` |
| PATCH | `/api/app/vault/documents/{id}` | `{ displayName?, block? }` | `200` · `400` · `404` |
| DELETE | `/api/app/vault/documents/{id}` | – | `204` · `404` |
| POST | `/api/app/vault/documents/{id}/download` | – | `200 { url }` (60 s gültig, protokolliert) · `404` |

## Nicht im Umfang

Verschlüsselung im Browser, Vorschau, Texterkennung, Ordner, Versionen von Dokumenten, Hochladen und Prüfen von Nachweisen im Ernstfall (C6b, optional; C2 schließt Nachweise nur aus Liste, Grenzen und Summen aus, Entscheidung H-10).

## Akzeptanzkriterien

- **AK-C2-01** PDF, JPG und PNG lassen sich per Drag & Drop und per Auswahl hochladen, auch mehrere gleichzeitig, mit Fortschritt.
- **AK-C2-02** Vor dem ersten Upload erscheint der Testhinweis-Dialog genau einmal je Konto.
- **AK-C2-03** Andere Dateitypen, Dateien über 10 MB und Überschreitungen der Grenzen je Akte werden abgelehnt – im Browser und serverseitig.
- **AK-C2-04** Eine Datei mit falscher Endung (z. B. `.exe` umbenannt in `.pdf`) wird nach dem Upload erkannt und entfernt.
- **AK-C2-05** Heruntergeladene Dateien sind byte-identisch mit den hochgeladenen.
- **AK-C2-06** Download-Adressen verfallen nach 60 Sekunden.
- **AK-C2-07** Umbenennen, Block ändern und Entfernen funktionieren; entfernte Objekte sind im Bucket nicht mehr vorhanden.
- **AK-C2-08** Der `storage_key` enthält keinen Dateinamen.
- **AK-C2-09** Alle Aktionen erscheinen im Protokoll.
- **AK-C2-10** Datentrennung: Carla und Ben (ohne aktiven Ernstfall) erhalten für Annas Dokumente 404, auch beim Anfordern von Download- oder Upload-Adressen.
- **AK-C2-11** Dokumente mit Zeile in `evidence` erscheinen nicht in Liste, Belegung und `vault.listDocuments` und zählen nicht zu den Grenzen.
