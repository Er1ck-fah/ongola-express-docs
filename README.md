<div align="center">

<img src="docs/assets/logo.svg" alt="Ongola Express logo" width="72" height="72">

# Ongola Express

**Motorbike parcel delivery management for Yaoundé, Cameroon**

English · [Français](README.fr.md) · [Deutsch](README.de.md)

![Go 1.27](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Flutter 3.44](https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white)
![PostgreSQL 16 + PostGIS](https://img.shields.io/badge/PostgreSQL-16%20%2B%20PostGIS%203.4-4169E1?logo=postgresql&logoColor=white)
![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey)

</div>

> [!NOTE]
> Public documentation repository. The source code of Ongola Express is private.

Ongola Express runs a parcel delivery service from its base in Mimboman, Yaoundé. The system is made of the API, the dashboard used at the base, the Android app carried by the couriers, the public tracking page and a self-hosted map of Cameroon.

- **At the base**, storekeepers register senders and parcels, print labels and hand parcels over; dispatchers offer rounds to couriers and follow them live on a map; the admin manages money, accounts, the fleet and permissions.
- **On the road**, couriers accept rounds, scan parcels at pickup, record every delivery step with a proof photo and the cash collected — even without network.
- **Recipients and senders** follow their parcel through an expiring link sent by SMS.

## Screenshots

The web dashboard, captured on a demo database filled with made-up senders, recipients and couriers. The interface is in French, the language of its users.

![Overview](docs/screenshots/overview.png)

![Live dispatch on the self-hosted map of Yaoundé](docs/screenshots/dispatch.png)

| | |
|---|---|
| ![Parcel intake](docs/screenshots/intake.png)<br>**Parcel intake** | ![Assignment of rounds](docs/screenshots/assignment.png)<br>**Assignment of rounds** |
| ![Pickup at the base](docs/screenshots/pickup.png)<br>**Pickup at the base** | ![Couriers](docs/screenshots/couriers.png)<br>**Couriers** |
| ![Motorbike fleet](docs/screenshots/motorbikes.png)<br>**Motorbike fleet** | ![Courier ↔ base messages](docs/screenshots/messages.png)<br>**Courier ↔ base messages** |
| ![Role permissions](docs/screenshots/roles.png)<br>**Role permissions** | ![Dark theme](docs/screenshots/overview-dark.png)<br>**Dark theme** |

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        W["Web dashboard<br/>React · TypeScript"]
        M["Courier app<br/>Flutter · SQLite offline"]
        T["Tracking page<br/>public link"]
    end
    subgraph Server["VPS (Docker Compose)"]
        N["nginx<br/>static files · reverse proxy · CSP"]
        A["API<br/>Go · REST · WebSocket"]
        D[("PostgreSQL 16<br/>PostGIS")]
        TS["TileServer GL<br/>Cameroon tiles"]
    end
    W --> N
    T --> N
    N -- "/api, /t" --> A
    N -- "/tiles" --> TS
    M -- "HTTPS + WebSocket" --> A
    A <-- "SQL · LISTEN/NOTIFY" --> D
    A -. "push" .-> F["FCM"]
    A -. "SMS" .-> S["SMS provider"]
```

One Go binary serves the REST API and the WebSocket feeds. PostgreSQL is the only stateful component: it enforces the order state machine, holds live courier positions and broadcasts changes to every screen through `LISTEN/NOTIFY`. The design targets 10 to 30 couriers on a single VPS and keeps every map and every personal datum on that server.

The full picture, with the main flows and the reasons behind them, is in [**docs/architecture.md**](docs/architecture.md); individual decisions are recorded as [ADRs](docs/adr/README.md).

## Components

| Component | Technology | State |
|---|---|---|
| Backend (REST API + WebSocket) | Go, chi, pgx, PostgreSQL 16 + PostGIS 3.4 | In use |
| Web dashboard (admin, dispatcher, storekeeper) | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, MapLibre GL JS | In use |
| Courier app | Flutter (Android first), SQLite | In use, pre-release |
| Tracking page (recipients, senders) | Served by the backend | In use, no map yet |
| Map | OpenStreetMap → Planetiler → TileServer GL, Cameroon only | In use |
| Notifications | FCM push, SMS (provider to choose), dashboard inbox | Push and inbox in use; SMS logged until a provider is chosen |
| Routing | OSRM, self-hosted | Not started |

## Documentation

Entry documents exist in English, French and German. English is the source: when they differ, the English version is right. Reference documents are in English only.

| Document | English | Français | Deutsch |
|---|---|---|---|
| Overview (this file) | [README](README.md) | [README.fr](README.fr.md) | [README.de](README.de.md) |
| Architecture | [architecture](docs/architecture.md) | [architecture.fr](docs/architecture.fr.md) | [architecture.de](docs/architecture.de.md) |
| Security policy | [SECURITY](SECURITY.md) | [SECURITY.fr](SECURITY.fr.md) | [SECURITY.de](SECURITY.de.md) |

Reference (English only):

- [Specification v1.4](docs/specification-v1.4.md) — requirements (public edition, without costs, schedule estimates and open questions)
- [Database schema](docs/database.md) — PostgreSQL + PostGIS: tables, constraints and design decisions
- [Architecture decision records](docs/adr/README.md) — why the system is built this way
- [Changelog](CHANGELOG.md)

The API reference and the developer guides stay in the private repository.

## Engineering practices

- **Domain-first packages.** The backend is split by business domain (`order`, `cash`, `courier`…), not by technical layer; handlers depend on small interfaces and are tested with fakes.
- **The database guards the invariants.** Order transitions, amounts, phone numbers and uniqueness are checked by PostgreSQL constraints and triggers, not only by the code. Migrations are numbered, embedded in the binary and never edited once merged.
- **Idempotent writes.** Every write a client may retry (intake, transitions, messages, offline steps) carries an idempotency key.
- **Security by default.** argon2id passwords, rotating refresh tokens with reuse detection, `HttpOnly` session cookies, strict CSP, AES-256-GCM encryption of personal data with blind indexes, an append-only audit log. Details: [SECURITY.md](SECURITY.md).
- **Offline-first courier app.** The server stays the source of truth; the phone keeps a read cache and an ordered outbox, and resynchronises with a delta feed.
- **Tests at every layer.** Go unit and integration tests against a real PostGIS, Vitest + Testing Library for the dashboard, Flutter widget tests against a fake API.
- **Self-hosted, no third party.** No Google Maps, Mapbox or analytics: couriers' positions and customers' data stay on the server.

## Status and roadmap

Phase 1 (MVP) is in progress. In place today:

- **Accounts and access:** web sessions and mobile tokens, staff accounts, password resets, deactivation, role permissions configurable by the admin.
- **Senders and orders:** registration with an encrypted CNI number, intake with parcel photos, zone-based fees, printable labels, a database-enforced state machine.
- **Dispatch:** rounds of up to 20 orders, acceptance timeout, take-back with a reason; two-party pickup at the base (courier scan + storekeeper confirmation).
- **Delivery:** every step, failure reasons, proof photo, cash collected at the door.
- **Money:** cash handed in at the base, sender payouts, courier pay rules and settlements.
- **Live operations:** real-time map of the couriers, paths, signal-lost and idle alerts; every screen updates as data changes.
- **Fleet and papers:** motorbikes, courier documents with encrypted scans; an expired paper stops new orders.
- **Communication:** push notifications, dashboard inbox, one courier ↔ base conversation per order, tracking links for recipients and senders.
- **Courier app:** rounds, scans, delivery steps, cash, earnings, history, background GPS, offline steps and delta sync.

Next: version conflicts on the dashboard, zone and pricing editing, reports and exports, map matching and deviation alerts (OSRM), CNI check with OCR (phase 3).

## Security

How to report a vulnerability, and the security design in brief: [SECURITY.md](SECURITY.md).

## License

Proprietary. Copyright © 2026 Ongola Express. All rights reserved. See [LICENSE](LICENSE).

Map data © OpenStreetMap contributors, under the [ODbL](https://opendatacommons.org/licenses/odbl/).
