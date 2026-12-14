# Testprotokoll F2 – Datenmodell

Grundlage: `docs/specs/F2-datenmodell.md` · Pflichtprüfungen: P-07, P-09, P-13

**Voraussetzungen:** F1 abgenommen, leere Datenbank. Prüfungen als Integrationstests mit Vitest gegen eine echte Postgres-Instanz (kein Mock).

| ID | AK | Schritte | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| T-F2-01 | 01 | Leere DB, `pnpm db:migrate`, dann erneut. | Erster Lauf fehlerfrei; zweiter Lauf meldet keine ausstehenden Migrationen. |
| T-F2-02 | 02 | Per `information_schema` alle Tabellen und Spalten der Spezifikation prüfen. | Alle vorhanden, Pflichtspalten `NOT NULL`. |
| T-F2-03 | 02 | Enum-Werte per `pg_enum` mit `00-gemeinsam.md` vergleichen. | Exakt gleiche Werte, gleiche Reihenfolge bei `level`. |
| T-F2-04 | 02 | Zweiten Eintrag in `will_file` für denselben `owner_party_id` anlegen. | Unique-Verletzung. |
| T-F2-05 | 02 | Zwei `permission`-Zeilen für dieselbe Kombination Akte/Person/Block. | Unique-Verletzung. |
| T-F2-06 | 02 | Zwei Versionen mit gleicher Nummer für dieselbe Akte. | Unique-Verletzung. |
| T-F2-07 | 03 | `UPDATE audit_event SET action='x'`. | Fehler, Zeile unverändert. |
| T-F2-07a | 03 | `DELETE FROM audit_event WHERE id = …` und `TRUNCATE audit_event`. | Beides Fehler, Zeilen unverändert. |
| T-F2-07b | 03 | In einer Transaktion `SET LOCAL rdy.allow_audit_delete = 'on'`, dann DELETE; danach in neuer Transaktion ohne Variable erneut DELETE. | Erst erfolgreich, dann wieder abgelehnt (Variable gilt nur in ihrer Transaktion). |
| T-F2-08 | 04 | Ernstfall `gemeldet` anlegen, zweiten `gemeldet` für dieselbe Akte anlegen. | Zweiter abgelehnt. |
| T-F2-09 | 04 | Ersten Fall auf `beendet` setzen, neuen anlegen. | Erfolgreich. |
| T-F2-10 | 05 | Akte mit Einträgen, Version, Dokument, Recht, Einladung, Ernstfall anlegen; Akte löschen. | Alle abhängigen Zeilen weg; alle Protokolleinträge unverändert, auch die mit der `will_file_id` der gelöschten Akte. |
| T-F2-11 | 05, 10 | `party` löschen, die in `role_assignment`, `audit_event` und `feedback` steht. | Abgelehnt (`restrict`); alle Zeilen unverändert. |
| T-F2-11a | 10 | `party` mit `email = NULL` und `deleted_at = NULL` anlegen; danach mit `deleted_at` gesetzt. | Erst Check-Verletzung, dann erfolgreich. |
| T-F2-11b | 10 | Zwei Personen mit `Felix@Example.test` und `felix@example.test` anlegen. | Unique-Verletzung. Zwei anonymisierte Personen (beide `email = NULL`) sind möglich. |
| T-F2-12 | 06 | `pnpm db:seed`; Datenbank mit dem Abschnitt „Seed-Daten (verbindlich)“ der Spezifikation vergleichen. | Fünf Konten (Anna, Ben, Carla, Admin, Admin2) mit je Party, Akte, Urheber-Rolle, 8 Blockzuständen (`done = false`); Annas 16 Einträge mit exakt den Werten der Tabelle; Version 1 mit Notiz „Erster Stand“ und 16 Einträgen im Snapshot; Dokumente DA, DF, DG (Objekte im Bucket vorhanden); Bens Rechte wie angegeben; Carlas 2 Einträge und 1 Dokument; keine Feedback-, Ernstfall- oder Protokollzeilen; alle IDs gleich denen aus `src/db/seed/ids.ts`. |
| T-F2-12a | 06 | Werte der Einträge per SQL gruppieren. | Jeder Wert von `category`, `priority`, `binding` und `entry_status` kommt in Annas Akte mindestens einmal vor. |
| T-F2-13 | 06 | `pnpm db:seed` zweimal. | Zeilenanzahl aller Tabellen nach Lauf 2 gleich wie nach Lauf 1. |
| T-F2-14 | 06 | Seed-Inhalte lesen. | Keine verbotenen Begriffe, keine echten Personen; Ton ruhig. |
| T-F2-15 | 07 | `NODE_ENV=production pnpm db:seed`. | Abbruch mit Meldung, keine Daten geschrieben. |
| T-F2-16 | 08 | Einladung über Seed oder Test anlegen, Tabelle lesen. | `token_hash` ist ein Hash (z. B. 64 Hex-Zeichen), kein Klartext-Token erkennbar. |
| T-F2-17 | 09 | `audit.log` mit allen Feldern aufrufen. | Zeile mit identischen Werten, `at` gesetzt. |

**Abnahme:** alle Testfälle bestanden.
