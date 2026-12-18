# Database schema

PostgreSQL 16 + PostGIS 3.4. Versioned SQL migrations run with [golang-migrate](https://github.com/golang-migrate/migrate).

References to "the spec" point to the project's specification (v1.4), which is not published here.

## Migrations

| # | File | Contents |
|---|---|---|
| 1 | `extensions_and_helpers` | PostGIS, btree_gist, pg_trgm; `phone_e164` and `amount_xaf` domains; `set_updated_at()` and `forbid_modification()` triggers |
| 2 | `users_and_files` | `users`, `refresh_tokens`, `stored_files` |
| 3 | `reference_data` | `zones`, `pricing_grids`, `pay_rules`, `settings` (seeded with spec defaults) |
| 4 | `senders_and_couriers` | `senders`, `couriers`, `courier_documents` |
| 5 | `orders_and_parcels` | `order_statuses`, `order_status_transitions` (seeded), `orders`, `parcels`, status trigger |
| 6 | `assignments_and_delivery` | `assignments`, `order_events`, `parcel_scans`, `delivery_attempts`, `cni_verifications`, `proofs_of_delivery` |
| 7 | `cash_and_settlements` | `cash_handovers`, `sender_payouts`, `cash_collections`, `settlements`, `settlement_lines` |
| 8 | `tracking_and_notifications` | `tracking_links`, `notifications` |
| 9 | `gps_positions` | Monthly-partitioned GPS history + `ensure_gps_partition()` |
| 10 | `audit_log` | Append-only audit log |
| 11 | `parcel_photo_unique` | A photo belongs to one parcel only (unique `parcels.photo_file_id`) |
| 12 | `sender_payout_details` | Payout statements: `sender_payouts` amounts, `sender_payout_fees` (fees deducted once) |
| 13 | `settlement_details` | Each settlement line keeps the pay rule it was priced with; payment note |
| 14 | `courier_live_positions` | Last position and heartbeat of each courier |
| 15 | `role_permissions` | `role_permission_overrides`: the admin's changes to the default permissions |
| 16 | `motorbikes` | `motorbikes`, `motorbike_assignments`, `motorbike_events`; existing couriers' bikes imported; `couriers.plate_number` nullable |
| 17 | `courier_documents` | `courier_documents` narrowed to licence and CNI, encrypted number, optional scan; view `courier_papers` |
| 18 | `notification_delivery` | `push_devices` (FCM tokens), `notifications.next_attempt_at` (retries) and `read_at` (inbox) |
| 19 | `change_notifications` | Triggers that send a topic on the `oe_changes` channel when a table the screens show changes (real-time updates) |
| 20 | `base_phone` | Setting `base.phone`: the number couriers call from the app (empty until set) |
| 21 | `order_messages` | `order_messages` (one conversation per order, idempotency key) and `order_message_reads` (who read up to when); topic `messages` |
| 22 | `sync_log` | `sync_log` (what changed for which courier, per transaction) and `sync_horizon`, filled by triggers for `GET /me/sync`; topic `sync:<user id>` |

The API applies pending migrations when it starts (`ongola serve`), and `ongola migrate up|down|version` runs them by hand.

## Entity-relationship overview

```mermaid
erDiagram
    users ||--o| couriers : "is"
    senders ||--o{ orders : "sends"
    orders ||--|{ parcels : "contains"
    orders ||--o{ assignments : "assigned through"
    couriers ||--o{ assignments : "receives"
    orders ||--o{ order_events : "history"
    orders ||--o{ delivery_attempts : "attempts"
    assignments ||--o{ delivery_attempts : "during"
    orders ||--o{ cni_verifications : "checked by"
    orders ||--o| proofs_of_delivery : "proved by"
    orders ||--o| cash_collections : "collects"
    cash_handovers ||--o{ cash_collections : "covers"
    sender_payouts ||--o{ cash_collections : "pays out"
    couriers ||--o{ settlements : "paid by"
    settlements ||--|{ settlement_lines : "lists"
    delivery_attempts ||--o| settlement_lines : "paid in"
    orders ||--o{ tracking_links : "tracked via"
    couriers ||--o{ gps_positions : "reports"
    couriers ||--o{ courier_documents : "holds"
    motorbikes ||--o{ motorbike_assignments : "ridden through"
    couriers ||--o{ motorbike_assignments : "rides"
    motorbikes ||--o{ motorbike_events : "history"
    couriers ||--o| courier_live_positions : "last seen at"
    zones ||--o{ orders : "located in"
    pricing_grids ||--o{ orders : "priced with"
    pay_rules ||--o{ settlements : "computed with"
```

## Design decisions

### Identifiers and types
- **UUID primary keys** (`gen_random_uuid()`): IDs can be generated on the phone for offline-created records and do not leak volumes. High-volume, internal tables (`order_events`, `parcel_scans`, `audit_log`) use `bigint` identity instead.
- **Money is `amount_xaf` (bigint, ≥ 0)**: the FCFA has no subunit, so integers are exact. Never use floating point for money.
- **Phone numbers are `phone_e164`** (`+2376…`): one format everywhere, ready for SMS providers.
- **Enumerations use `text` + `CHECK`** rather than PostgreSQL `ENUM` types: values can be added or removed in a migration without `ALTER TYPE` limitations. Order statuses are a **reference table** instead, because they carry data (final flag, French tracking label) and drive the transition table.
- **Locations are `geography(Point, 4326)`** (distances in metres). Zones are `geometry(MultiPolygon, 4326)` for fast point-in-polygon tests.

### State machine in the database
- `order_status_transitions` holds every allowed `(from, to)` pair from spec §5.2, and the `orders_enforce_status` trigger rejects anything else (SQLSTATE `23514`). It also forces new orders to start at `at_base`, sets `closed_at` on final states and increments `row_version`.
- **Role checks stay in the Go transition service.** The trigger is a safety net against bugs and manual SQL, not the main rule engine.
- `row_version` supports optimistic locking: `UPDATE … WHERE id = $1 AND row_version = $2`.
- **Addition to the spec:** `picked_up → returning_to_base`. Spec §5.2 had no way back once a parcel was picked up but before the courier left (breakdown, accident, courier unavailable). This transition fills that gap; the spec has been updated accordingly.

### Assignments
- A partial unique index guarantees **at most one open assignment per order** (`offered` or `accepted`).
- Reassignment = close the current assignment (`withdrawn`) + order back to `at_base` + new assignment. The full history stays in `assignments`.

### Offline sync and idempotency
- Every record the mobile app can create offline (`order_events`, `parcel_scans`, `cni_verifications`, `proofs_of_delivery`, `cash_collections`) has a unique `idempotency_key` generated on the phone. Re-sending a batch after a network failure cannot create duplicates.
- Records carry both `device_time` (when it happened) and `server_time` / `created_at` (when it arrived).
- GPS points are deduplicated by their primary key `(courier_id, recorded_at)`.

### Personal data and security
- **CNI numbers are encrypted** at application level (AES-256-GCM, key outside the database). An **HMAC-SHA256 blind index** (`cni_number_hmac`) allows exact lookup and duplicate detection without decrypting.
- **OCR data is encrypted** (`extracted_data_enc`).
- `stored_files` refuses unencrypted identity documents (`CHECK`). Scans of courier documents are encrypted by the backend before storage (`is_encrypted`).
- **Courier document numbers are encrypted** too (`courier_documents.number_enc`).
- **Image retention:** a backend job deletes CNI scan objects after `cni.image_retention_days` and sets `purged_at`. The row and the SHA-256 stay as evidence.
- **Tracking links store only the SHA-256 of the token**: a database leak does not expose working links.
- `order_events` and `audit_log` are **append-only**: triggers block `UPDATE`, `DELETE` and `TRUNCATE` (SQLSTATE `23001`). In production, the application role should also lack those privileges.

### Business rules enforced by constraints
| Rule | Where |
|---|---|
| A third party or a manual entry can never be a `valid` CNI result | `cni_verifications` CHECK |
| A `to_review` CNI result requires the courier's decision | `cni_verifications` CHECK |
| Cash discrepancy requires a reason | `cash_collections`, `cash_handovers` CHECK |
| One successful delivery per order | partial unique index on `delivery_attempts` |
| A delivery attempt cannot be paid twice | `settlement_lines.delivery_attempt_id` UNIQUE |
| No overlapping settlement periods per courier | `settlements` EXCLUDE constraint |
| Deductions cannot exceed gross amount | `settlements` CHECK |
| One current document of each kind per courier | partial unique index on `courier_documents` |
| A motorbike has at most one rider, a courier at most one motorbike | partial unique indexes on `motorbike_assignments` (open rows) |
| Plate numbers and chassis numbers are unique, whatever their case | unique indexes on `upper(...)` in `motorbikes` |

### GPS history
- `gps_positions` is **partitioned by month**. Retention drops whole partitions (`DROP TABLE gps_positions_2026_06`), which is instant, instead of a large `DELETE`.
- There is deliberately **no default partition**: a default partition holding rows would block creating the matching monthly partition later. Instead, a daily backend job calls `ensure_gps_partition()` for the current and next two months. The migration creates the previous, current and next two months.
- The latest position of each courier is one small row in `courier_live_positions` (migration 14), updated with each batch. At 10 to 30 couriers PostgreSQL handles it; Redis (GEOADD) can replace it if the fleet grows.

### Settings
Runtime parameters from the spec (acceptance timeout, max attempts, retention periods, alert thresholds) are rows in `settings`, editable by the admin without a deployment. `gps.retention_days` (180) is a placeholder: the spec does not define it yet.

## Not in the schema yet

- **Initial admin account:** created by a CLI command of the backend (`ongola admin create`), never by a migration, so no password ends up in the repository.
- **Database roles** (application role without `UPDATE`/`DELETE` on append-only tables, read-only reporting role): set up in deployment scripts.
- **Data for zones and the first pricing grid:** depends on the Mimboman site visit.

## Testing

The schema was checked on `postgis/postgis:16-3.4`: full `up`, constraint and trigger tests (valid status path, invalid transitions, append-only tables, CNI rules, overlapping settlements, GPS partition routing and deduplication), full `down` with no table left, then `up` again.
