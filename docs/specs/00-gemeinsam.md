# 00 – Gemeinsame Grundlagen (gilt für alle Cluster)

Stand: 14.12.2026 · Gilt für: Phase 0, Testversion (MVP light)

Diese Datei ist verbindlich für jeden Cluster. Widerspricht eine Cluster-Spezifikation dieser Datei, gilt diese Datei, und der Widerspruch wird als Issue gemeldet.

## 1. Zweck der Testversion

Testnutzer prüfen mit **erfundenen Dokumenten**, ob rdy. ihnen einen Nutzen bringt. Alle Funktionen werden abgebildet; die Sicherheitsschicht des echten MVP (Ende-zu-Ende-Verschlüsselung, Identitätsprüfung, echte Nachweisprüfung) fehlt bewusst. In den MVP übernommen werden das Datenmodell, die Oberfläche und die Fachlogik in `src/modules`. Ob das MVP-Backend bei Next.js bleibt oder auf NestJS wechselt, ist offen und wird vor Phase 1 zusammen mit dem Entwurf der Verschlüsselung entschieden (Entscheidung H-03 vom 14.12.2026). Damit die Fachlogik in beiden Fällen mitziehen kann, gilt die Regel „Module ohne Framework“ in Abschnitt 3. Der Fahrplan nennt für das MVP zusätzlich die Module `party` und `backoffice`; in Phase 0 stecken sie in `identity` bzw. in den Admin-Seiten von C4 und C6b und werden bei dieser Entscheidung mit zugeschnitten (Hinweis N-02).

**Personas statt eigener Daten (Entscheidung H-01 vom 14.12.2026):** Testnutzer spielen eine vorgegebene Persona und tragen ausschließlich deren erfundene Angaben ein – Willenseinträge, Dokumente und Nachrichten. Eigene Gesundheitsdaten (Art. 9 DSGVO), etwa eigene Behandlungswünsche oder die eigene Haltung zur Organspende, gehören nicht in die Testversion. Damit verarbeitet Phase 0 keine besonderen Kategorien personenbezogener Daten; echte Daten sind nur Konto (Name, E-Mail), Einladungen an andere Testnutzer, Feedback und Nutzungsstatistik. Die Steckbriefe liegen in `docs/testphase/personas.md` (Orga-Aufgabe vor D1); jeder Testnutzer erhält einen davon mit der Einladung. Die Oberfläche erinnert daran (C1 Nr. 4a, F3 Nr. 2, C5 Testbedingungen). Die juristische Prüfung (Orga) bekommt die Frage gestellt, ob diese Regel genügt.

## 2. Tech-Stack (fest)

| Bereich | Festlegung |
| --- | --- |
| Sprache | TypeScript, `strict: true` |
| Anwendung | Next.js (App Router), eine Anwendung für Oberfläche und Server |
| Paketmanager | pnpm |
| Datenbank | PostgreSQL 18, Zugriff über Drizzle ORM, Migrationen mit drizzle-kit |
| Anmeldung | Better Auth mit Drizzle-Adapter |
| Dokumentenspeicher | S3-Schnittstelle (AWS SDK v3, eigener Endpoint). Lokal: Garage. Später: IONOS S3 |
| E-Mail | SMTP über ein internes Modul `src/lib/mail`. Lokal: Mailpit |
| PDF | @react-pdf/renderer |
| Nutzungsstatistik | Umami, selbst betrieben, ohne Cookies |
| Tests | Vitest (Unit/Integration), Playwright (End-to-End), axe-core (Barrierefreiheit) |
| UI-Komponenten | shadcn/ui auf Tailwind CSS |
| Code-Hosting und CI | GitHub, privates Repository; CI über GitHub Actions; Befunde als GitHub Issues; Merge in den Hauptbranch nur per Pull Request mit menschlicher Freigabe (Branch-Schutz) |

Neue Abhängigkeiten nur, wenn die Spezifikation sie nennt oder der Pull Request sie begründet.

### Versionen (Stand 14.12.2026, Entscheidung H-05)

Festgelegt wird die **Hauptversion** (bei 0.x die Nebenversion). Genaue Versionen hält die Lockfile `pnpm-lock.yaml` fest, die ab F1 eingecheckt ist; Docker-Images werden mit Versions-Tag gepinnt, nie `latest`. Neben- und Patch-Updates kommen als eigener Pull Request; ein Wechsel der Hauptversion ist eine Änderung dieser Spezifikation.

| Komponente | Version | Hinweis |
| --- | --- | --- |
| Node.js | 26 LTS | Active LTS seit 28.10.2026; in `.nvmrc` und `engines` |
| pnpm | 12.x | über das Feld `packageManager` und Corepack festgelegt |
| TypeScript | 6.x | 7.0 (nativer Compiler) ist stabil, aber typescript-eslint und Framework-Prüfer brauchen laut Ankündigung noch die 6.0-Schnittstelle bis 7.1; Wechsel auf 7.x, sobald Next.js und typescript-eslint ihn unterstützen |
| Next.js | 16.x (App Router) | Routenschutz über `proxy.ts` (ersetzt seit Next.js 16 `middleware.ts`, läuft in der Node.js-Laufzeit) |
| React | 19.x | wie von Next.js 16 vorgegeben |
| Better Auth | 1.7.x, mindestens 1.7.30 | Sicherheitsrelease November 2026 beachten; keine Beta-Versionen (1.8.0-beta) |
| Drizzle ORM / drizzle-kit | 0.45.x | 1.0 ist noch Release Candidate; Umstieg auf 1.0 erst nach stabilem Release, als eigener Pull Request |
| PostgreSQL | 18 | Unterstützung bis 2030. Für das MVP prüfen, welche Version IONOS DBaaS anbietet |
| Tailwind CSS | 4.x | shadcn/ui in der Tailwind-4-Variante (Komponenten werden kopiert, keine Paketversion) |
| zod | 4.x | |
| @react-pdf/renderer | 4.x | unterstützt React 19 |
| AWS SDK | v3 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`) | |
| Vitest | 5.x | |
| Playwright | 1.66 oder neuer 1.x | |
| axe-core | `@axe-core/playwright` 4.x | |
| Garage (lokal) | v2.x, Image `dxflrs/garage` mit Versions-Tag | v1.x ist nicht mehr unterstützt |
| Mailpit (lokal) | aktuelle 1.x, Image mit Versions-Tag | |
| Umami | aktuelle stabile Hauptversion, Image mit Versions-Tag | in C4 festhalten |

Die Versionen beruhen auf einer Web-Recherche am 14.12.2026 über Release-Trackern und Herstellerseiten; F1 prüft jede Hauptversion vor dem ersten Commit mit `npm view <paket> version` bzw. auf der Release-Seite und weicht nur nach Rückfrage ab.

## 3. Ordnerstruktur

```
src/
  app/                  Routen (Next.js)
    (public)/           Start, Login, Registrierung, Datenschutz, Einladung
    (app)/app/...       Bereich nach Anmeldung
    admin/...           Interner Bereich (nur ADMIN_EMAILS)
  modules/
    identity/           F3
    will/               C1
    vault/              C2
    access/             C3
    feedback/           C4
    privacy/            C5
    emergency/          C6 (Erweiterung durch C6b, optional)
    playbook/           C7
    audit/              F2/F3 (Schreiben), C5 (Anzeige)
  db/                   Schema und Migrationen (nur F2 ändert hier, siehe Regel 6.3)
  lib/                  mail, storage, ui-Helfer
  components/ui/        gemeinsame Komponenten (F4)
docs/specs/, docs/tests/
e2e/                    Playwright-Tests, ein Ordner je Cluster
```

Ein Cluster ändert nur Dateien in seinem Modulordner, seinen Routen und `e2e/<cluster>/`. Braucht er Änderungen außerhalb, beschreibt er sie im Pull Request und begründet sie.

**Öffentliche Schnittstelle je Modul:** Jedes Modul hat eine Datei `src/modules/<modul>/index.ts`. Andere Module und Routen importieren ausschließlich daraus, nie aus inneren Dateien. F4 legt alle `index.ts` mit den in den Spezifikationen genannten Funktionssignaturen als Platzhalter an (z. B. `emergency.isActive()` → `false`, `feedback.track()` → tut nichts); der zuständige Cluster ersetzt die Implementierung in seinem eigenen Ordner, ohne die Signatur zu ändern.

**Module ohne Framework:** Dateien in `src/modules/**` importieren nichts aus `next`, `next/*`, `react` oder `react-dom` und kennen Anfrage, Antwort, Cookies und Sitzung nur über Parameter (z. B. `actorPartyId`). Fehler werden als eigene Fehlerklassen geworfen (`NotFoundError`, `ValidationError`, `ConflictError`); erst die Route Handler in `src/app` übersetzen sie in HTTP-Codes bzw. `notFound()`/`redirect()`. Ausgenommen sind nur Darstellungsordner `src/modules/<modul>/ui/**` (React-Komponenten, z. B. `PlaybookView`) und `src/modules/<modul>/pdf/**` (@react-pdf). Route Handler bleiben dünn: Eingabe prüfen, Modulfunktion aufrufen, Ergebnis zurückgeben. Die Sitzung liest ausschließlich `src/lib/auth/session.ts` (`getCurrentParty()`, framework-abhängig) und reicht die Party an die Module weiter. Wo Spezifikationen bei Modulfunktionen „`notFound()`“ schreiben, ist das Werfen von `NotFoundError` gemeint.

**Protokoll-Aktionen je Modul:** Jedes Modul pflegt seine Aktionen und deren Klartext in `src/modules/<modul>/audit-actions.ts`. Die Registry `src/modules/audit/registry.ts` (F4) sammelt sie ein; daraus ergeben sich der Typ der erlaubten Aktionen für `audit.log` und die Anzeige im Protokoll (C5). Kein Cluster ändert Dateien eines anderen, um Aktionen hinzuzufügen.

## 4. Fachbegriffe und Wertelisten

Codeschlüssel ASCII, Anzeige Deutsch.

**Themenblöcke** (`block`) – zugleich die Datenkategorien für Rechte und Dokumente:

| Schlüssel | Anzeige |
| --- | --- |
| `A` | Medizinischer Wille |
| `B` | Vertrauensstruktur |
| `C` | Wer informiert wird |
| `D` | Letzte Lebensphase |
| `E` | Organe und Körper |
| `F` | Verantwortung für andere |
| `G` | Dokumente |
| `H` | Was ausdrücklich nicht passieren soll |

**Willenskategorie** (`category`): `bewahren`, `weitergeben`, `schliessen`, `loeschen`, `erinnern`, `archivieren`, `veroeffentlichen`, `nicht_zugaenglich` (Anzeige: „nicht zugänglich machen“).

**Priorität** (`priority`): `besonders_wichtig`, `wichtig`, `nachrangig`, `optional`, `ausdruecklich_unerwuenscht`, `unklar`.

**Verbindlichkeit** (`binding`): `verbindlich`, `leitend`, `optional`.

**Status eines Eintrags** (`entry_status`): `offen`, `aktuell`, `bestaetigt`, `veraltet`, `ersetzt`, `rechtlich_zu_pruefen`.

**Herkunft** (`origin`): `original`, `ki_vorschlag`, `bestaetigt`. In Phase 0 immer `original`.

**Handlungsstufen** (`level`), aufsteigend geordnet: `keine` < `informieren` < `sehen` < `vorbereiten` < `bestaetigen` < `entscheiden` < `ausfuehren`.

Die Stufen sind **kumulativ**: Je Person und Block gibt es genau eine Stufe, und jede Stufe schließt alle niedrigeren ein (wer `ausfuehren` darf, darf auch sehen, vorbereiten, bestätigen und entscheiden). Handlung setzt Einsicht voraus. Zugriffsprüfungen vergleichen deshalb immer `level ≥ minLevel`. (Entscheidung B-02 vom 14.12.2026; eine spätere Trennung in Einsicht und Auftrag ist aus diesem Modell verlustfrei ableitbar.)

**Rollen** (`role`): `urheber`, `vertrauensperson`, `initiator` (Phase 0 ungenutzt), `begleiter` (Phase 0 ungenutzt).

**Ernstfall-Zustände** (`case_state`): `gemeldet` → `dokumente_eingereicht` → `verifiziert` → `aktiv` → `beendet`. Zusätzlich `abgelehnt`.

## 5. Sprache und Marke

- Wortmarke immer **rdy.** (klein, mit Punkt). Nie „ready.“, „Ready“, „RDY“.
- Ansprache der Nutzer: **du**.
- Ton: ruhig, klar, würdevoll. Keine Ausrufezeichen in der Oberfläche, keine Todessymbolik, keine Dringlichkeitsrhetorik.
- **Verbotene Begriffe in Oberflächentexten, E-Mails und PDFs:** Funnel, Lead, Upsell, Conversion, Case, Abwicklung, Paket. Im Code (Bezeichner, Tabellennamen) sind sie erlaubt.
- Überall sichtbar: Hinweis „Testumgebung – bitte keine echten Dokumente oder persönlichen Daten eingeben.“
- Rechtlicher Grundsatz: rdy. ersetzt keine formgültigen Dokumente. Wo Einträge rechtlich wirken könnten (Blöcke A, B, G), steht ein kurzer Hinweis.

## 6. Technische Regeln

1. **Datentrennung:** Jede Abfrage auf Willensdaten geht über die Zugriffsfunktionen aus `modules/identity` (Eigentümer) bzw. `modules/access` (Vertrauenspersonen). Direkte Abfragen ohne diese Prüfung sind ein Blocker im Review.
2. **Fremde Ressourcen:** Zugriff auf eine Ressource ohne Berechtigung liefert **404**, nie 403. So verrät das System nicht, dass es sie gibt.
3. **Schema:** Änderungen am Datenbankschema nur über eine Migration in `src/db`. Ab Abschluss von F2 braucht jede Schemaänderung einen eigenen, kleinen Pull Request mit Begründung, getrennt vom Feature.
4. **Protokoll:** Jede Änderung und jeder Download von Willensdaten oder Dokumenten schreibt ein `audit_event` (Funktion `audit.log(...)`), gleich wer handelt. **Ansichten** werden nur protokolliert, wenn jemand anderes als die Urheberin der Akte sie aufruft (Vertrauenspersonen, Admins) sowie bei der Vorschau (C6, `emergency.preview`). Das Aufrufen eigener Seiten durch die Urheberin erzeugt keinen Eintrag. Das Protokoll ist unveränderlich und bleibt auch nach Kontolöschung bestehen (Einzelheiten F2). (Entscheidung B-03/B-04 vom 14.12.2026.)
5. **Keine Geheimnisse im Repo.** Konfiguration über Umgebungsvariablen; `.env.example` dokumentiert jede Variable ohne echte Werte.
6. **Löschen:** Willensdaten werden weich gelöscht (`deleted_at`). Das endgültige Löschen erfolgt nur über die Kontolöschung (C5) und das Bereinigungsskript (D1).
7. **Barrierefreiheit:** Bedienbar per Tastatur, Kontrast nach WCAG 2.1 AA, Formularfelder mit Beschriftung.
8. **Mindestbreite:** Alle Seiten funktionieren ab 360 px Breite.
9. **HTTP-Schnittstellen:** Jede Änderung von Daten läuft über einen Route Handler unter `/api/app/<modul>/…` (angemeldete Nutzer) bzw. `/api/admin/<modul>/…` (Admins). **Keine Server Actions für Änderungen.** Seiten dürfen zum Lesen Modulfunktionen direkt aufrufen. Jede Cluster-Spezifikation listet ihre Routen im Abschnitt „Schnittstellen (HTTP)“; diese Liste ist für Entwicklungs- und Testagent verbindlich. Antworten:
   - Erfolg: `200` (mit JSON), `201` (angelegt, mit `{ "id": … }`), `204` (gelöscht)
   - `400` Validierung: `{ "error": { "code": "validation", "field": "<feld>", "message": "<deutscher Text>" } }`
   - `401` nicht angemeldet · `404` nicht vorhanden **oder** keine Berechtigung (Regel 2) · `405` Methode für diese Ressource nicht erlaubt (z. B. Ändern einer Version) · `409` Konflikt (z. B. offener Ernstfall vorhanden) · `429` Begrenzung erreicht
   - Unter `/admin/**` und `/api/admin/**` erhalten alle Nicht-Admins `404`, auch nicht angemeldete (Entscheidung M-08). Ohne Anmeldung öffentlich sind nur `/api/auth/**` und `/api/health`.
10. **Selektoren für Tests:** Tests finden Elemente über ihre Rolle und die in der Spezifikation genannte deutsche Beschriftung (`getByRole('button', { name: 'Stand festhalten' })`). Wo es keine eindeutige Beschriftung gibt (Listenzeilen, Karten, Badges), setzt die Entwicklung `data-testid="<cluster>-<element>[-<id>]"`, z. B. `data-testid="c1-entry-<id>"`, `data-testid="c1-block-card-A"`. Beschriftungen aus der Spezifikation zu ändern, ist eine Änderung der Spezifikation.

## 7. Testkonten (Seed, nur lokal und im CI; Phase 0 hat keine Staging-Umgebung)

| Konto | Name | Rolle | Zweck |
| --- | --- | --- | --- |
| `anna@example.test` | Anna Beispiel | Urheberin mit vollständig gefüllter Akte | Hauptpfad |
| `ben@example.test` | Ben Beispiel | Vertrauensperson von Anna, Rechte gemischt | Sicht der Vertrauensperson |
| `carla@example.test` | Carla Muster | Urheberin, ohne Bezug zu Anna | Datentrennung |
| `admin@example.test` | Team rdy. | in `ADMIN_EMAILS` | Admin-Bereich |
| `admin2@example.test` | Team rdy. 2 | in `ADMIN_EMAILS` | Vier-Augen-Freigabe (C6b, optional) |

Passwort für alle aus der Umgebungsvariable `SEED_PASSWORD`.

## 8. Definition of Done (für jeden Cluster)

- Alle Akzeptanzkriterien der Spezifikation erfüllt
- Testprotokoll des Clusters vollständig grün, als automatisierte Tests in `e2e/<cluster>/` bzw. als Unit-Tests
- Pflichtprüfungen (`docs/tests/00-pflichtpruefungen.md`) grün
- `pnpm lint`, `pnpm typecheck`, `pnpm check:words` ohne Fehler
- Pull Request beschreibt: was gebaut wurde, was bewusst nicht, Änderungen außerhalb des eigenen Moduls, offene Fragen
- Menschliche Freigabe erteilt
