# Architecture

English · [Français](architecture.fr.md) · [Deutsch](architecture.de.md)

This document explains how Ongola Express is put together and why. It is the place to start before changing anything that crosses a component boundary. Requirements come from the [specification v1.4](specification-v1.4.md); tables are in the [database schema](database.md); each significant decision has an [ADR](adr/README.md).

## 1. Context

```mermaid
flowchart TB
    subgraph Base["Base (Mimboman)"]
        SK["Storekeeper"]
        DI["Dispatcher"]
        AD["Admin"]
    end
    CO["Courier<br/>(Android phone, patchy network)"]
    RE["Recipient / sender<br/>(any phone)"]
    OE["Ongola Express system"]
    SK -- "intake, labels, pickup, returns" --> OE
    DI -- "rounds, live map, exceptions" --> OE
    AD -- "money, accounts, fleet, permissions" --> OE
    CO -- "offers, scans, delivery steps, cash, GPS" --> OE
    OE -- "tracking link by SMS" --> RE
    RE -- "opens the link, shares a position" --> OE
```

Constraints that shape every choice:

- **Small fleet, one site.** 10 to 30 couriers, one base, one VPS. Operations matter more than horizontal scale.
- **Unreliable mobile network.** Couriers lose coverage in the middle of a delivery; the app must keep working and catch up.
- **Cash economy.** No electronic payment: fees and cash on delivery are collected in cash and reconciled at the base.
- **Personal data.** National identity card (CNI) numbers and scans are held; they must stay unreadable without keys kept off the server.
- **No third party.** Couriers' positions and customers' addresses are not sent to map or analytics providers.

## 2. Containers

```mermaid
flowchart LR
    W["Web dashboard<br/>React SPA"] --> N
    T["Tracking page<br/>/t/{token}"] --> N
    N["nginx<br/>(web image)"] -- "/api/, /t/" --> A
    N -- "/tiles/" --> TS["TileServer GL"]
    M["Courier app<br/>Flutter + SQLite"] -- "HTTPS, WebSocket" --> A
    A["API — Go binary<br/>REST · WebSocket · workers"] <--> D[("PostgreSQL 16 + PostGIS")]
    A --> FS[("File storage<br/>photos, encrypted scans")]
    A -. "push" .-> FCM["Firebase Cloud Messaging"]
    A -. "SMS" .-> SMS["SMS provider (to choose)"]
```

| Container | Responsibility | Notes |
|---|---|---|
| **nginx** (`web/`) | Serves the dashboard, proxies `/api/`, `/t/` and `/tiles/` on one origin, sets CSP and security headers | Same origin means no CORS, and session cookies can be `SameSite=Strict` |
| **API** (`backend/`) | REST API, WebSocket feeds, background workers (notifications, acceptance timeouts, GPS partitions), CLI (`migrate`, `admin create`) | One binary, distroless non-root image |
| **PostgreSQL + PostGIS** | Every piece of state: orders, money, live positions, audit log, change notifications, sync log | Zones and distances are PostGIS geometry |
| **File storage** | Parcel photos, proofs of delivery, encrypted document scans | Local directory behind an interface (`internal/storage`); S3-compatible later |
| **TileServer GL** (`maps/`) | Vector tiles and fonts of Cameroon built from OpenStreetMap | Optional: without tiles the map shows a plain background |
| **Courier app** (`mobile/`) | Offline-capable Android client | SQLite outbox, read cache and delta sync |

## 3. Backend structure

The Go code under `backend/internal/` is split by **business domain** — `order`, `sender`, `cash`, `payout`, `settlement`, `courier`, `motorbike`, `tracking`, `message`… — with a few shared technical packages (`database`, `auth`, `pii`, `storage`, `apperr`, `audit`). `httpapi` is the only HTTP-aware package: one handler file per domain, each depending on a small interface of the service it calls, so handlers are tested with fakes and services are tested against a real database.

Conventions that hold across packages:

- **Errors** cross the HTTP boundary only as `apperr` values: a kind (mapped to a status code) and a stable machine-readable code (`invalid_transition`, `courier_papers_expired`…). Anything else becomes a generic 500.
- **Actors.** Every service call receives the `actor` performing it (a user with a role, or the system), which drives permission checks and audit entries.
- **Permissions.** Routes require a permission (`internal/perm`), not a role; which role holds which permission is data (`internal/access`), editable by the admin.
- **Transactions.** A business operation and its audit entry are written in the same transaction.

## 4. Key flows

### 4.1 Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> at_base
    at_base --> assigned
    assigned --> accepted
    assigned --> at_base: decline / timeout
    accepted --> at_base: take back
    accepted --> picked_up: scans + storekeeper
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
    delivery_failed --> en_route: retry
    delivery_failed --> returning_to_base
    returning_to_base --> at_base
    at_base --> returned_to_sender
    at_base --> cancelled
    delivered --> [*]
    returned_to_sender --> [*]
    cancelled --> [*]
```

The allowed transitions live in the table `order_status_transitions`, and the trigger `orders_enforce_status` rejects any other change of `orders.status`, whoever writes it. The service layer adds the rules that need context (which role, which courier, which conditions: all parcels scanned, proof photo, cash confirmed) and records an `order_events` row for each transition. See [ADR 0003](adr/0003-order-state-machine-in-the-database.md).

### 4.2 Real-time updates

```mermaid
sequenceDiagram
    participant S as Any writer (API, worker, CLI)
    participant DB as PostgreSQL
    participant B as Broker (internal/changes)
    participant C as Dashboard / courier app
    S->>DB: COMMIT (orders, couriers, cash…)
    DB-->>B: NOTIFY oe_changes 'orders'
    B-->>C: {"type":"changed","topics":["orders"]} over /api/v1/events/ws
    C->>DB: GET the resources of that topic (through the API, with its own permissions)
```

Triggers publish a **topic**, never data, on the channel `oe_changes` when a transaction commits. One listener per API instance fans the topics out to the WebSocket clients allowed to see them, batching bursts within 150 ms. Clients then read again through the normal API, so permissions are applied once, in one place. Polling remains as a slower safety net. See [ADR 0005](adr/0005-real-time-updates-through-postgresql-notify.md).

The **live dispatch map** uses a separate feed (`/api/v1/dispatch/ws`) that pushes a complete snapshot (couriers, positions, alerts, orders waiting) at most once a second, computed once for every open map, and not at all when nobody is watching.

### 4.3 Courier app offline and sync

```mermaid
sequenceDiagram
    participant U as Courier
    participant App as App (SQLite)
    participant API as API
    U->>App: "Je suis arrivé" (no network)
    App->>App: outbox += step, idempotency key, device time
    App->>App: order shown as "· à envoyer"
    Note over App,API: network comes back
    App->>API: POST transition (same key, recorded_at)
    API-->>App: 200, or 409 if the base changed the order meanwhile
    App->>API: GET /me/sync?since=cursor
    API-->>App: resources that changed
    App->>API: GET only those resources, refresh the cache
```

- **Server is the source of truth.** The phone keeps the last copy of what the server said (`cache`) and queues what the courier did as intentions (`outbox`), sent in order with their idempotency keys and device times.
- **Delta sync.** Triggers fill `sync_log` with which resources changed for which courier; `GET /me/sync?since=<cursor>` returns them, and the WebSocket only signals that something changed.
- **Conflicts.** Today the server decides: a step it refuses is dropped with the later steps of that order, and the courier is told to call the base. The agreed rule for a contradiction between a field step and a later base action is that the field fact wins when it happened first; implementing it on the server is planned. See [ADR 0006](adr/0006-offline-first-courier-app.md).

### 4.4 GPS tracking

The app reads the position every 10 s when moving and 25 s when stopped, and sends batches (an empty batch is a heartbeat). The server drops implausible points (outside Cameroon, accuracy worse than 100 m, faster than 180 km/h, too old or in the future), stores the rest in `gps_positions` (partitioned by month, retention configurable) and moves `courier_live_positions` forward in device time only, so a late offline batch never moves a marker back. Couriers who are offline and carry nothing are not tracked.

## 5. Security architecture

| Concern | Mechanism |
|---|---|
| Staff authentication | argon2id passwords; dashboard session = in-memory 15-minute access token + `HttpOnly` `SameSite=Strict` refresh cookie scoped to `/api/v1/auth/web`; CSRF header required on those routes |
| Courier authentication | JWT access token + rotating refresh token kept in the Android Keystore; reuse of an old refresh token revokes every session |
| Authorization | Permission per route, business checks in services (a courier only acts on their own orders) |
| Personal data | AES-256-GCM, bound to the row; HMAC-SHA256 blind indexes for lookups; keys off the server ([ADR 0004](adr/0004-application-level-encryption-of-personal-data.md)) |
| Tracking links | 256-bit token derived with HMAC, only its hash stored, expires 24 h after the order closes |
| Browser | Strict CSP (no inline code), `nosniff`, `Referrer-Policy`, `Permissions-Policy`; WebSocket origin must match host |
| Abuse | Login throttling per account and per client address; request size limits; upload type sniffing |
| Accountability | Append-only `audit_log` (a trigger forbids updates and deletes) |

Details and the reporting policy: [SECURITY.md](../SECURITY.md).

## 6. Deployment and operations

- **Topology.** One VPS running Docker Compose: `db`, `api`, `web`, `tiles`. A TLS terminator (Caddy, Traefik…) goes in front and must forward the client address.
- **Migrations** are embedded in the binary and applied at start (`MIGRATE_ON_START`) or by hand (`ongola migrate up`).
- **Health.** `/healthz` (process up) and `/readyz` (database reachable); the image's `HEALTHCHECK` calls `ongola healthcheck`.
- **Logs.** Structured JSON (`log/slog`); tracking tokens are masked in request logs.
- **Backups.** The database, the file storage directory and — separately, off the server — the two PII keys.

## 7. Scaling assumptions and their limits

| Assumption | Holds while | What changes past it |
|---|---|---|
| One API instance | Login throttling and the dispatch snapshot are in memory | Move throttling to PostgreSQL or Redis; the change broker already works across instances |
| PostgreSQL holds live positions | A few dozen couriers sending every 10–25 s | Redis for the last position ([ADR 0002](adr/0002-postgresql-as-the-only-stateful-service.md)) |
| Local file storage | The VPS disk is large enough | S3-compatible storage behind the same interface |
| Self-hosted tiles of Cameroon only | Operations stay in Cameroon | Rebuild tiles for a larger extract |

## 8. Decision records

| ADR | Decision |
|---|---|
| [0001](adr/0001-record-architecture-decisions.md) | Record architecture decisions |
| [0002](adr/0002-postgresql-as-the-only-stateful-service.md) | PostgreSQL as the only stateful service (no Redis) |
| [0003](adr/0003-order-state-machine-in-the-database.md) | Enforce the order state machine in the database |
| [0004](adr/0004-application-level-encryption-of-personal-data.md) | Application-level encryption of personal data with blind indexes |
| [0005](adr/0005-real-time-updates-through-postgresql-notify.md) | Real-time updates through PostgreSQL `NOTIFY`, topics only |
| [0006](adr/0006-offline-first-courier-app.md) | Offline-first courier app with an outbox and delta sync |
| [0007](adr/0007-self-hosted-map-tiles.md) | Self-hosted map tiles of Cameroon |
