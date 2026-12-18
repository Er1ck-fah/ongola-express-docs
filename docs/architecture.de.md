# Architektur

[English](architecture.md) · [Français](architecture.fr.md) · Deutsch

> [!NOTE]
> Übersetzung von [architecture.md](architecture.md). Bei Abweichungen gilt die englische Fassung.

Dieses Dokument erklärt, wie Ongola Express aufgebaut ist und warum. Es ist der Ausgangspunkt, bevor etwas geändert wird, das eine Komponentengrenze überschreitet. Die Anforderungen stammen aus dem [Lastenheft v1.4](specification-v1.4.md); die Tabellen stehen im [Datenbankschema](database.md); jede wesentliche Entscheidung hat ein [ADR](adr/README.md) (Referenzdokumente auf Englisch).

## 1. Kontext

```mermaid
flowchart TB
    subgraph Base["Basis (Mimboman)"]
        SK["Lagerist"]
        DI["Disponent"]
        AD["Administrator"]
    end
    CO["Kurier<br/>(Android-Telefon, lückenhaftes Netz)"]
    RE["Empfänger / Absender<br/>(beliebiges Telefon)"]
    OE["System Ongola Express"]
    SK -- "Annahme, Etiketten, Abholung, Rückläufer" --> OE
    DI -- "Touren, Live-Karte, Störungen" --> OE
    AD -- "Geld, Konten, Fuhrpark, Berechtigungen" --> OE
    CO -- "Angebote, Scans, Zustellschritte, Bargeld, GPS" --> OE
    OE -- "Tracking-Link per SMS" --> RE
    RE -- "öffnet den Link, teilt eine Position" --> OE
```

Rahmenbedingungen, die jede Entscheidung prägen:

- **Kleine Flotte, ein Standort.** 10 bis 30 Kuriere, eine Basis, ein VPS. Betriebssicherheit zählt mehr als horizontale Skalierung.
- **Unzuverlässiges Mobilfunknetz.** Kuriere verlieren mitten in einer Zustellung den Empfang; die App muss weiterarbeiten und danach aufholen.
- **Bargeldwirtschaft.** Keine elektronische Zahlung: Gebühren und Nachnahmebeträge werden bar kassiert und an der Basis abgeglichen.
- **Personenbezogene Daten.** Nummern und Scans nationaler Personalausweise (CNI) werden gespeichert; ohne Schlüssel, die außerhalb des Servers liegen, müssen sie unlesbar bleiben.
- **Keine Dritten.** Positionen der Kuriere und Adressen der Kunden gehen weder an Karten- noch an Analyseanbieter.

## 2. Container

```mermaid
flowchart LR
    W["Web-Dashboard<br/>React-SPA"] --> N
    T["Tracking-Seite<br/>/t/{token}"] --> N
    N["nginx<br/>(Web-Image)"] -- "/api/, /t/" --> A
    N -- "/tiles/" --> TS["TileServer GL"]
    M["Kurier-App<br/>Flutter + SQLite"] -- "HTTPS, WebSocket" --> A
    A["API — Go-Binary<br/>REST · WebSocket · Hintergrundjobs"] <--> D[("PostgreSQL 16 + PostGIS")]
    A --> FS[("Dateispeicher<br/>Fotos, verschlüsselte Scans")]
    A -. "Push" .-> FCM["Firebase Cloud Messaging"]
    A -. "SMS" .-> SMS["SMS-Anbieter (noch offen)"]
```

| Container | Aufgabe | Hinweise |
|---|---|---|
| **nginx** (`web/`) | Liefert das Dashboard aus, leitet `/api/`, `/t/` und `/tiles/` unter einer Origin weiter, setzt CSP und Sicherheits-Header | Eine Origin heißt: kein CORS, und Session-Cookies können `SameSite=Strict` sein |
| **API** (`backend/`) | REST-API, WebSocket-Feeds, Hintergrundjobs (Benachrichtigungen, Ablauf von Angeboten, GPS-Partitionen), CLI (`migrate`, `admin create`) | Ein Binary, Distroless-Image ohne Root |
| **PostgreSQL + PostGIS** | Der gesamte Zustand: Aufträge, Geld, Live-Positionen, Audit-Log, Änderungsbenachrichtigungen, Sync-Log | Zonen und Distanzen als PostGIS-Geometrie |
| **Dateispeicher** | Paketfotos, Zustellnachweise, verschlüsselte Dokumentscans | Lokales Verzeichnis hinter einem Interface (`internal/storage`); später S3-kompatibel |
| **TileServer GL** (`maps/`) | Vektorkacheln und Schriften von Kamerun, aus OpenStreetMap erzeugt | Optional: Ohne Kacheln zeigt die Karte einen einfarbigen Hintergrund |
| **Kurier-App** (`mobile/`) | Offline-fähiger Android-Client | SQLite-Postausgang, Lese-Cache und Delta-Synchronisation |

## 3. Aufbau des Backends

Der Go-Code unter `backend/internal/` ist nach **Fachdomänen** geschnitten — `order`, `sender`, `cash`, `payout`, `settlement`, `courier`, `motorbike`, `tracking`, `message`… — dazu einige gemeinsame technische Pakete (`database`, `auth`, `pii`, `storage`, `apperr`, `audit`). Nur `httpapi` kennt HTTP: eine Handler-Datei pro Domäne, jede abhängig von einem kleinen Interface des aufgerufenen Service. So werden Handler mit Fakes getestet und Services gegen eine echte Datenbank.

Paketübergreifende Konventionen:

- **Fehler** überqueren die HTTP-Grenze nur als `apperr`-Werte: eine Art (auf einen Statuscode abgebildet) und ein stabiler, maschinenlesbarer Code (`invalid_transition`, `courier_papers_expired`…). Alles andere wird ein generischer 500er.
- **Akteure.** Jeder Service-Aufruf erhält den handelnden `actor` (einen Benutzer mit Rolle oder das System); er steuert Berechtigungsprüfungen und Audit-Einträge.
- **Berechtigungen.** Routen verlangen eine Berechtigung (`internal/perm`), keine Rolle; welche Rolle welche Berechtigung hat, sind Daten (`internal/access`), die der Administrator ändern kann.
- **Transaktionen.** Ein fachlicher Vorgang und sein Audit-Eintrag werden in derselben Transaktion geschrieben.

## 4. Zentrale Abläufe

### 4.1 Lebenszyklus eines Auftrags

```mermaid
stateDiagram-v2
    [*] --> at_base
    at_base --> assigned
    assigned --> accepted
    assigned --> at_base: Ablehnung / Frist abgelaufen
    accepted --> at_base: Rücknahme
    accepted --> picked_up: Scans + Lagerist
    picked_up --> en_route
    picked_up --> returning_to_base
    en_route --> arrived
    arrived --> unloading
    unloading --> unloaded
    unloaded --> id_verified
    id_verified --> delivered
    en_route --> delivery_failed
    arrived --> delivery_failed
    unloading --> delivery_failed
    unloaded --> delivery_failed
    id_verified --> delivery_failed
    delivery_failed --> en_route: neuer Versuch
    delivery_failed --> returning_to_base
    returning_to_base --> at_base
    at_base --> returned_to_sender
    at_base --> cancelled
    delivered --> [*]
    returned_to_sender --> [*]
    cancelled --> [*]
```

Die erlaubten Übergänge stehen in der Tabelle `order_status_transitions`, und der Trigger `orders_enforce_status` weist jede andere Änderung von `orders.status` zurück, egal wer schreibt. Die Service-Schicht ergänzt die Regeln, die Kontext brauchen (welche Rolle, welcher Kurier, welche Bedingungen: alle Pakete gescannt, Beweisfoto, Inkasso bestätigt) und schreibt für jeden Übergang eine Zeile in `order_events`. Siehe [ADR 0003](adr/0003-order-state-machine-in-the-database.md).

### 4.2 Echtzeit-Aktualisierungen

```mermaid
sequenceDiagram
    participant S as Beliebiger Schreiber (API, Job, CLI)
    participant DB as PostgreSQL
    participant B as Verteiler (internal/changes)
    participant C as Dashboard / Kurier-App
    S->>DB: COMMIT (orders, couriers, cash…)
    DB-->>B: NOTIFY oe_changes 'orders'
    B-->>C: {"type":"changed","topics":["orders"]} über /api/v1/events/ws
    C->>DB: GET der Ressourcen des Themas (über die API, mit eigenen Berechtigungen)
```

Trigger veröffentlichen beim Commit einer Transaktion ein **Thema**, niemals Daten, auf dem Kanal `oe_changes`. Ein einziger Listener pro API-Instanz verteilt die Themen an die WebSocket-Clients, die sie sehen dürfen, und fasst Schübe innerhalb von 150 ms zusammen. Danach lesen die Clients über die normale API neu: Berechtigungen werden einmal, an einer Stelle, angewendet. Polling bleibt als langsameres Sicherheitsnetz. Siehe [ADR 0005](adr/0005-real-time-updates-through-postgresql-notify.md).

Die **Live-Dispositionskarte** nutzt einen eigenen Feed (`/api/v1/dispatch/ws`), der höchstens einmal pro Sekunde einen vollständigen Schnappschuss (Kuriere, Positionen, Alarme, wartende Aufträge) sendet — einmal für alle offenen Karten berechnet und gar nicht, wenn niemand zusieht.

### 4.3 Kurier-App offline und Synchronisation

```mermaid
sequenceDiagram
    participant U as Kurier
    participant App as App (SQLite)
    participant API as API
    U->>App: „Je suis arrivé“ (ohne Netz)
    App->>App: Postausgang += Schritt, Idempotenzschlüssel, Gerätezeit
    App->>App: Auftrag als „· à envoyer“ angezeigt
    Note over App,API: Netz ist zurück
    App->>API: POST Übergang (gleicher Schlüssel, recorded_at)
    API-->>App: 200, oder 409, falls die Basis den Auftrag inzwischen geändert hat
    App->>API: GET /me/sync?since=Cursor
    API-->>App: geänderte Ressourcen
    App->>API: GET nur dieser Ressourcen, Cache aktualisieren
```

- **Der Server ist die Quelle der Wahrheit.** Das Telefon behält die letzte Kopie dessen, was der Server gesagt hat (`cache`), und reiht ein, was der Kurier getan hat, als Absichten (`outbox`), die in Reihenfolge mit Idempotenzschlüssel und Gerätezeit gesendet werden.
- **Delta-Synchronisation.** Trigger füllen `sync_log` mit den Ressourcen, die sich für einen Kurier geändert haben; `GET /me/sync?since=<Cursor>` liefert sie, und der WebSocket meldet nur, dass sich etwas geändert hat.
- **Konflikte.** Heute entscheidet der Server: Ein abgelehnter Schritt wird mit den späteren Schritten desselben Auftrags verworfen, und der Kurier wird gebeten, die Basis anzurufen. Für einen Widerspruch zwischen einem Schritt im Feld und einer späteren Aktion der Basis gilt die vereinbarte Regel, dass die Tatsache im Feld gewinnt, wenn sie zuerst geschah; die Umsetzung auf dem Server ist geplant. Siehe [ADR 0006](adr/0006-offline-first-courier-app.md).

### 4.4 GPS-Ortung

Die App liest die Position alle 10 s in Bewegung und alle 25 s im Stand und sendet Stapel (ein leerer Stapel ist ein Lebenszeichen). Der Server verwirft unplausible Punkte (außerhalb Kameruns, Genauigkeit schlechter als 100 m, schneller als 180 km/h, zu alt oder in der Zukunft), speichert den Rest in `gps_positions` (monatlich partitioniert, Aufbewahrung konfigurierbar) und bewegt `courier_live_positions` nur in Gerätezeit vorwärts: Ein verspäteter Offline-Stapel setzt eine Markierung nie zurück. Kuriere, die offline sind und nichts transportieren, werden nicht geortet.

## 5. Sicherheitsarchitektur

| Thema | Mechanismus |
|---|---|
| Anmeldung des Personals | argon2id-Passwörter; Dashboard-Sitzung = 15-Minuten-Access-Token im Speicher + `HttpOnly`-`SameSite=Strict`-Refresh-Cookie, beschränkt auf `/api/v1/auth/web`; CSRF-Header auf diesen Routen Pflicht |
| Anmeldung der Kuriere | JWT-Access-Token + rotierendes Refresh-Token im Android Keystore; die Wiederverwendung eines alten Refresh-Tokens widerruft alle Sitzungen |
| Autorisierung | Eine Berechtigung pro Route, fachliche Prüfungen in den Services (ein Kurier handelt nur an eigenen Aufträgen) |
| Personenbezogene Daten | AES-256-GCM, an die Zeile gebunden; HMAC-SHA256-Blind-Indexes für Suchen; Schlüssel außerhalb des Servers ([ADR 0004](adr/0004-application-level-encryption-of-personal-data.md)) |
| Tracking-Links | 256-Bit-Token per HMAC abgeleitet, nur sein Hash gespeichert, Ablauf 24 h nach Abschluss des Auftrags |
| Browser | Strikte CSP (kein Inline-Code), `nosniff`, `Referrer-Policy`, `Permissions-Policy`; die WebSocket-Origin muss zum Host passen |
| Missbrauch | Drosselung von Anmeldeversuchen pro Konto und pro Client-Adresse; Größenlimits für Anfragen; Typerkennung bei Uploads |
| Nachvollziehbarkeit | `audit_log` nur zum Anhängen (ein Trigger verbietet Änderungen und Löschungen) |

Details und Meldeverfahren: [SECURITY.de.md](../SECURITY.de.md).

## 6. Bereitstellung und Betrieb

- **Topologie.** Ein VPS mit Docker Compose: `db`, `api`, `web`, `tiles`. Davor sitzt ein TLS-Terminator (Caddy, Traefik…), der die Client-Adresse weitergeben muss.
- **Migrationen** sind ins Binary eingebettet und werden beim Start (`MIGRATE_ON_START`) oder von Hand (`ongola migrate up`) angewendet.
- **Gesundheit.** `/healthz` (Prozess läuft) und `/readyz` (Datenbank erreichbar); der `HEALTHCHECK` des Images ruft `ongola healthcheck` auf.
- **Logs.** Strukturiertes JSON (`log/slog`); Tracking-Tokens werden in Anfrage-Logs maskiert.
- **Sicherungen.** Die Datenbank, das Verzeichnis des Dateispeichers und — getrennt, außerhalb des Servers — die beiden PII-Schlüssel.

## 7. Annahmen zur Skalierung und ihre Grenzen

| Annahme | Gilt, solange | Was sich darüber hinaus ändert |
|---|---|---|
| Eine API-Instanz | Anmeldedrosselung und Dispositions-Schnappschuss im Speicher liegen | Drosselung nach PostgreSQL oder Redis verlagern; der Änderungsverteiler funktioniert bereits über Instanzen hinweg |
| PostgreSQL hält die Live-Positionen | Einige Dutzend Kuriere alle 10–25 s senden | Redis für die letzte Position ([ADR 0002](adr/0002-postgresql-as-the-only-stateful-service.md)) |
| Lokaler Dateispeicher | Die VPS-Festplatte reicht | S3-kompatibler Speicher hinter demselben Interface |
| Selbst gehostete Kacheln nur für Kamerun | Der Betrieb in Kamerun bleibt | Kacheln für einen größeren Ausschnitt neu erzeugen |

## 8. Entscheidungsprotokoll

| ADR | Entscheidung |
|---|---|
| [0001](adr/0001-record-architecture-decisions.md) | Architekturentscheidungen festhalten |
| [0002](adr/0002-postgresql-as-the-only-stateful-service.md) | PostgreSQL als einziger zustandsbehafteter Dienst (kein Redis) |
| [0003](adr/0003-order-state-machine-in-the-database.md) | Den Zustandsautomaten der Aufträge in der Datenbank erzwingen |
| [0004](adr/0004-application-level-encryption-of-personal-data.md) | Verschlüsselung personenbezogener Daten auf Anwendungsebene mit Blind Indexes |
| [0005](adr/0005-real-time-updates-through-postgresql-notify.md) | Echtzeit über PostgreSQL-`NOTIFY`, nur Themen |
| [0006](adr/0006-offline-first-courier-app.md) | Offline-first-Kurier-App mit Postausgang und Delta-Synchronisation |
| [0007](adr/0007-self-hosted-map-tiles.md) | Selbst gehostete Kartenkacheln von Kamerun |
