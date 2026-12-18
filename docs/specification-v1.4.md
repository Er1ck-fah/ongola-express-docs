# SOFTWARE REQUIREMENTS SPECIFICATION
## Delivery Management System — Ongola Express

| | |
|---|---|
| **Version** | 1.4 |
| **Date** | December 14, 2026 |
| **Location** | Yaoundé, Cameroon (base: Mimboman) |
| **Status** | Draft |

> Public edition: costs, schedule estimates and open questions are left out. The requirements are those of the internal version 1.4. Where the system differs from them, the [architecture](architecture.md) and the [decision records](adr/README.md) describe what was built.

**Glossary**
- **CNI** (*Carte Nationale d'Identité*): Cameroonian national identity card.
- **FCFA**: Central African CFA franc.
- **MRZ**: machine-readable zone of an identity document.
- **Base**: the Ongola Express depot in Mimboman, where parcels are dropped off and picked up.

---

## 0. Revision history

| Version | Date | Changes |
|---|---|---|
| 1.3 | 2026-12-14 | Initial reference version |
| 1.4 | 2026-12-14 | Technical review: clarified data model (Customer / Order / Parcel), completed state machine with transition table, cash on delivery, third-party recipient, assisted dispatch specified, tracking link security, stack and compliance corrections, CNI proof of concept moved to phase 1 |

### 0.1 Summary of changes from v1.3 to v1.4

1. **Data model**: `Order` and `Parcel` are separate (an order may contain several parcels); the Customer role is clarified (§2); new entities `Recipient`, `CashCollection`, `DeliveryAttempt`, `TrackingLink`, `Zone`, `PricingGrid`, `CourierDocument`.
2. **State machine**: new states `accepted`, `delivery_failed`, `returning_to_base`, `returned_to_sender`, `cancelled`; "reassigned" is now a **transition**, not a state; transition table with allowed roles (§5).
3. **Cash on delivery**: couriers may collect cash, with collection tracking and reconciliation, without electronic payment (§4.1.7).
4. **CNI verification**: third-party recipient case, "TO REVIEW" procedure specified, OCR proof of concept moved to phase 1 (§4.2.5, §9).
5. **Stack**: `nhooyr.io/websocket` replaced by `github.com/coder/websocket` (same library, new repository); Redis Pub/Sub postponed; map matching moved server-side (OSRM `/match`); map data preprocessing done off the VPS.
6. **Compliance**: the ARCEP reference (the French regulator) is replaced by **ART** (*Agence de Régulation des Télécommunications*, Cameroon) and by Cameroon's personal data protection law.

---

## 1. Context and objective

Ongola Express is a motorbike delivery company based in Yaoundé. Senders drop off parcels at the base, couriers pick them up at the base, then deliver them to the recipient.

The system must cover the full cycle:
- sender registration;
- parcel intake at the base;
- assignment to couriers;
- real-time tracking;
- delivery with unloading and CNI verification;
- failed deliveries and returns;
- cash on delivery and courier settlements.

**Out of scope for this version:** electronic payment (Orange Money / MTN MoMo). Amounts (fees, cash collections, settlements) are computed, tracked and approved in the system, but money changes hands outside the system (cash, bank transfer). Mobile Money integration is planned for phase 5.

The system consists of three interfaces (web dashboard, courier mobile app, customer tracking page) and a central backend.

---

## 2. Actors and roles

| Actor | Role |
|---|---|
| **Sender** | Person or business that drops off a parcel at the base and pays (or has the recipient pay) for delivery. **The sender is Ongola Express's customer.** Either *regular* (permanent account) or *occasional*. |
| **Recipient** | Person the parcel is addressed to; shows their CNI on delivery. Receives the tracking link. |
| **Third-party recipient** | Person authorized to receive the parcel on behalf of the recipient (see §4.2.5). |
| **Courier** | Accepts the order, picks up the parcel at the base, navigates, unloads, verifies the CNI, collects cash if needed, confirms delivery. |
| **Storekeeper** | Registers senders, receives parcels (photo), hands parcels to couriers, receives returns. |
| **Dispatcher** | Assigns orders, supervises deliveries, handles exceptions. |
| **Admin** | Manages accounts, pricing grid, settlements, settings and reports. |

> **v1.4 clarification:** v1.3 distinguished "Customer" and "Sender" without defining Customer. In this model, **the customer is the sender**. The recipient has no account: they interact only through the tracking link and at handover.
---

## 3. Overall architecture

| Interface | Users | Platform |
|---|---|---|
| Web dashboard | Admin / Dispatcher / Storekeeper | Web browser |
| Mobile app | Courier | Android (priority), iOS |
| Tracking page | Sender / Recipient | Web page via link (SMS / WhatsApp) |
| Backend | — | Server (REST API + WebSocket) |

### 3.1 Technology stack

| Layer | Technology | Rationale |
|---|---|---|
| Mobile | Flutter | Single codebase for Android and iOS, suited to entry-level Android phones |
| Backend | Go 1.22+ | Native concurrency for WebSocket, small memory footprint |
| HTTP framework | Chi | Lightweight, compatible with standard `net/http` |
| WebSocket | `github.com/coder/websocket` | Formerly `nhooyr.io/websocket` (repository moved in 2024), modern API, native context support |
| Database | PostgreSQL + PostGIS (pgx driver) | Relational + geospatial |
| Cache / geo | Redis (go-redis/v9) | Latest courier positions (GEOADD / GEOSEARCH) |
| Multi-instance fan-out | Redis Pub/Sub — **postponed** | Not needed while a single backend instance is enough (≤ 30 couriers). The code keeps an interface so it can be enabled without a rewrite. |
| Migrations | golang-migrate | Standard |
| Authentication | JWT (golang-jwt) + refresh token | Roles: admin, dispatcher, storekeeper, courier |
| Logging | slog (stdlib) | Structured, lightweight |
| Push notifications | Firebase Cloud Messaging (FCM) | Free, Android + iOS |
| SMS / WhatsApp | Provider to be selected (local SMS aggregator or WhatsApp Business API) | — |
| CNI OCR | Google ML Kit Text Recognition (on-device) + custom parser | Offline, free; no reliable SDK dedicated to Cameroonian CNIs is known at this time (see §7.2) |
| Maps (web) | MapLibre GL JS | Open source, no API key |
| Maps (mobile) | flutter_map | Flutter ecosystem |
| Tile server | Planetiler (generation) + TileServer GL (serving) | Self-hosted, Cameroon only |
| Routing | OSRM (motorbike profile adapted from `car`/`bicycle`) | Routes + server-side map matching (`/match`) |
| Deployment | Docker Compose, single instance | Simple to start; scale out if needed |

### 3.2 Self-hosted map (Cameroon only)

- **Data:** OpenStreetMap extract for Cameroon (`.osm.pbf` ≈ 212 MB).
- **Preprocessing off the VPS:** tile generation (Planetiler) and OSRM preprocessing briefly need several GB of RAM. They run **on a development machine or a temporary machine**. Only the output files (`.mbtiles`, `.osrm` files) are copied to the VPS.
- **Serving:** TileServer GL (Docker), compatible with MapLibre GL JS and flutter_map.
- **Updates:** monthly or quarterly regeneration from a fresh OSM extract (documented procedure).

---

## 4. Functional requirements

### 4.1 Web dashboard (admin / dispatcher / storekeeper)

#### 4.1.1 Sender registration (storekeeper)
- Fields: full name (as on the CNI), CNI number, date of birth, phone number, type (*regular* / *occasional*).
- Photo of the sender's CNI (front/back), stored encrypted.
- Consistency check between the entered data and the CNI (pre-filled by OCR when available, otherwise manual entry).
- Unique identifier; duplicate detection on CNI number and phone number.
- Status: active / inactive.
- **Regular:** permanent account, CNI verified once, re-verified when the CNI expires.
- **Occasional:** record looked up by CNI number or phone number at each drop-off; created if missing.

#### 4.1.2 Parcel intake at the base (storekeeper)
- Create an **order** linked to a sender, containing **one or more parcels**.
- Per order: recipient (full name as on the CNI, phone number), delivery address (text + map pin + landmark), zone, computed fee, fee payment method, amount to collect (see §4.1.7).
- Per parcel: description, photo taken at the base, label with a code (QR or barcode) printed and stuck on the parcel.
- Initial status: `at_base`.
- List of orders awaiting assignment, sorted by age.

> **Addresses:** in Yaoundé many addresses are descriptive ("behind pharmacy X"). The storekeeper drops a pin on the map and enters a free-text landmark. The recipient can also share their location from the tracking link (§4.3.1).

#### 4.1.3 Order assignment (dispatcher)
- Courier list: name, status (available / on delivery / offline), current position, number of active orders, last heartbeat.
- Assignment sheet: parcel photos, recipient, address on the map, amount to collect.
- Filters by zone and availability.
- A courier can hold **several orders** at once (a round).
- Assignment → push notification to the courier ("order to pick up at the base").
- Status after assignment: `assigned`.
- **Timeout:** if the courier does not accept within a configurable delay (default 10 min), the order returns to `at_base` and the dispatcher is alerted.

#### 4.1.4 Courier overview (dispatcher / admin)
- Real-time map of active couriers (MapLibre GL JS + Cameroon tiles).
- Distinct marker per courier (motorbike icon + name), colored by status.
- Continuous updates over WebSocket.
- Filters: status, zone, courier.
- Tooltip: name, status, active orders, time of last position.
- Visual alerts: route deviation, abnormal idling (configurable, default 15 min outside a delivery stop), signal loss (no heartbeat for 2 min).

#### 4.1.5 Summary dashboard
- Couriers active / on delivery / available / offline.
- Orders awaiting assignment, in progress, delivered, failed, being returned (day / week).
- Open alerts (deviation, delay, CNI mismatch, unreconciled cash collection).
- Courier list sortable by status or last activity.

#### 4.1.6 Exception handling (dispatcher)
- **Failed delivery** with mandatory reason: recipient absent, unreachable, CNI mismatch, parcel refused, address not found, parcel damaged.
- **New attempt:** delivery rescheduled (configurable maximum number of attempts, default 2).
- **Return to base:** the courier brings the parcel back; the storekeeper confirms receipt (visual check against the original photo).
- **Return to sender:** after the maximum number of attempts or at the sender's request.
- **Reassignment:** take an order from one courier and give it to another (allowed until pickup; after pickup, only via return to base).
- **Cancellation:** by the dispatcher, only while the parcel is at the base.
- Every exception action is recorded in the audit log with its reason.

#### 4.1.7 Fees, cash collection and settlements (admin) — no electronic payment

**Delivery fees**
- Computed by zone and/or distance from the pricing grid (§4.4.4).
- Fee payment method: *paid at drop-off* / *collected from the recipient* / *billed to a regular sender's account* (periodic invoicing).

**Cash on delivery**
- An order may carry an **amount to collect** from the recipient (item price on behalf of the sender, and/or delivery fee).
- The courier confirms the collection in the app (amount received).
- In the evening (or on return), the courier hands the cash in at the base; the storekeeper or admin records the **handover** and the system **reconciles** expected vs. handed-in amounts. Any discrepancy raises an alert.
- Payout to the sender: statement per sender (collected amounts − fees), status *to pay out* / *paid out outside the system*.

**Courier settlements**
- Pay rule **configurable** by the admin: flat amount per successful delivery, percentage of fees, or a combination; optional amount for a failed attempt.
- Statement per courier and per period: number of deliveries, amount due, deductions (unexplained cash discrepancies).
- Statuses: `pending` → `approved` (admin) → `paid_outside_system` (admin, after payment).
- Searchable history; every approval and every "paid" mark is audited.

#### 4.1.8 Account management (admin)
- Create and manage accounts: admin, dispatcher, storekeeper, courier.
- Deactivation (an account with history is never deleted).
- Courier documents: driving licence, CNI, vehicle registration, motorbike insurance, with expiry date and an alert 30 days before.
- A courier with an expired mandatory document can no longer be assigned orders.

### 4.2 Courier mobile app

#### 4.2.1 Receiving orders
- Push notification on assignment.
- Display: parcel photos, recipient, address on the map, amount to collect.
- **Accept** → status `accepted`. **Decline** (reason) → back to `at_base`, dispatcher notified.

#### 4.2.2 Pickup at the base
- The courier visually compares each parcel with its photo.
- **Two-party confirmation:** the courier scans each parcel's label; the storekeeper confirms the handover on the dashboard. Both confirmations are timestamped.
- Status: `picked_up`.

#### 4.2.3 Navigation
- Route to the delivery point (OSRM), suggested stop order when there are several orders.
- Statuses: `en_route` ("I'm leaving" button) → `arrived` (button, with an automatic prompt when the courier comes within 100 m of the address).
- One-tap call to the recipient from the order sheet.

#### 4.2.4 Unloading
- Manual confirmation of unloading start and end, with timestamp and position.
- Per-parcel confirmation (label scan) or for the whole order.
- Statuses: `unloading` → `unloaded`.
- Works offline.

#### 4.2.5 CNI verification
- CNI scan with the phone camera.
- On-device OCR extraction: last name, first name, date of birth, document number, expiry date (MRZ read first when present, otherwise the printed text).
- Side-by-side display of order data and CNI data.
- Tolerant comparison: accents, case, last/first name order, compound first names, small OCR errors (edit distance).
- Three-level result:
  - **VALID**: name matches and CNI not expired → `id_verified`.
  - **TO REVIEW**: partial match or uncertain OCR. The courier compares visually and confirms or rejects; confirmation requires a photo of the CNI, is flagged in the audit log and reported to the dispatcher.
  - **REJECTED**: clear mismatch or expired CNI → the parcel is not handed over; status `delivery_failed` (reason "CNI mismatch").
- **Manual entry fallback** when OCR fails (damaged CNI, poor lighting): treated as "TO REVIEW".
- **Third-party recipient:** if the sender allowed it when the order was created ("handover to a third party allowed" option), the courier scans the third party's CNI and records their relationship to the recipient; the result is forced to "TO REVIEW". Otherwise, handover to a third party is not possible.
- Works fully offline.

#### 4.2.6 Cash collection
- If the order carries an amount to collect: confirmation screen for the amount received (mandatory before final delivery).
- Reported discrepancy → mandatory reason, alert to the dispatcher.

#### 4.2.7 Proof of delivery
- Proof photo (parcel handed over).
- Final confirmation → status `delivered`.
- Works offline (synced later).

#### 4.2.8 Earnings
- Completed deliveries per period.
- Pending cash collections (to hand in at the base) and confirmed handovers.
- Settlement statements and their status (pending / approved / paid outside system).

#### 4.2.9 Technical features
- **Background GPS**, screen off:
  - Android: foreground service with a persistent notification; in-app guide to disable battery optimization (Tecno, Infinix and Itel aggressively kill background apps).
  - iOS: "location" background mode declared.
- **On-device filtering (light):** discard points with poor accuracy (> 50 m) or implausible speed.
- **Server-side processing:** smoothing, map matching (OSRM `/match`), deviation detection (80 m threshold, 3 consecutive readings). This keeps the phone's workload low and lets thresholds be tuned without shipping a new app version.
- **Adaptive send rate:** every 10 s when moving fast, 25 s when stopped (heartbeat); several points batched per request to save data.
- **Offline mode:** local SQLite queue (positions + events), batch upload when the network returns, idempotency guaranteed by a unique ID per event.
- **Minimum requirements** checked on first launch (Android version, RAM, autofocus camera, GPS) with a clear message if not met.

### 4.3 Tracking page (sender / recipient)

#### 4.3.1 Tracking page via link
- Link sent by SMS or WhatsApp to the recipient (and to the sender if they wish).
- **Link security:** random, unguessable token (≥ 128 bits), specific to one order, **expiring** 24 h after delivery or closure.
- Displayed statuses (customer-facing labels, see mapping in §5.3): *Waiting for a courier*, *Courier on the way to the base*, *Parcel picked up*, *On the way to you*, *Courier has arrived*, *Delivered*, *Delivery postponed*.
- Courier position on the map **only** between `en_route` and `delivered`/`delivery_failed`; never before departure or after delivery.
- The recipient only sees their own order.
- The recipient can **share their location** to refine the address (before the courier leaves).
- Updates over WebSocket, falling back to periodic refresh (30 s) if the WebSocket connection fails.
- Lightweight page (< 300 KB excluding tiles) for slow connections.

#### 4.3.2 Notifications
- SMS / WhatsApp to the recipient: assignment (with link), en route, arrived, delivered, failure with reason.
- SMS / WhatsApp to the sender (optional): delivered, failed, returned to base.
- Notifications are configurable by the admin to control cost.

### 4.4 Backend (Go)

#### 4.4.1 REST API
- Resources: senders, orders, parcels, couriers, assignments, events, CNI verifications, cash collections, settlements, pricing grid, zones, accounts.
- Every status change goes through a **single transition service** that enforces the table in §5.2 (allowed role, valid source state, business checks). No direct `UPDATE status`.
- Batch sync endpoint for the mobile app (idempotent).
- Generated and maintained OpenAPI documentation.

#### 4.4.2 WebSocket
- **Dispatch channel:** positions of all active couriers to the dashboard (JWT authentication, dispatcher/admin roles).
- **Tracking channel:** position of the courier assigned to an order, filtered by order (authenticated by tracking token).
- Central hub with read/write goroutines per connection, buffer reuse (`sync.Pool`), ping every 25 s, idle connections closed.

#### 4.4.3 Storage
- **PostgreSQL + PostGIS:** relational data and position history (table partitioned by month, purged per the retention policy).
- **Redis:** latest position of each courier (GEOADD / GEOSEARCH).
- **Files:** parcel photos and proofs of delivery behind a storage interface: on the VPS file system to start (a Docker volume, backed up with the database), S3-compatible object storage later without changing the rest of the code.
- **Sensitive data:** CNI images and OCR data encrypted at application level (AES-256-GCM, key kept outside the database).

#### 4.4.4 Fee calculation
- By zone (PostGIS polygons) and/or by OSRM route distance from the base.
- Configurable surcharges: bulky parcel, express delivery, extra attempt.
- Versioned grid: an order keeps the price in force when it was created.

#### 4.4.5 Notifications
- Push to the courier app (FCM).
- SMS / WhatsApp to recipient and sender through the selected provider.
- Delivery log (status, unit cost when available).

#### 4.4.6 Assisted dispatch (phase 4)
- The system **suggests** a courier for each waiting order, based on a score: courier distance to the base, number of active orders, usual zone, valid documents.
- The dispatcher accepts or changes the suggestion (no fully automatic assignment in this version).

#### 4.4.7 Audit log
- Append-only (no update or delete by the application).
- Events recorded: CNI verifications (result, OCR data, courier ID, timestamp, image reference), sender creation and changes, assignments and reassignments, every status transition, exceptions with reason, cash collections and handovers, settlement approvals and payments, access to CNI images.

---

## 5. Order state machine

### 5.1 States

| State | Description |
|---|---|
| `at_base` | Order registered, parcel at the base, awaiting assignment |
| `assigned` | Offered to a courier, awaiting acceptance |
| `accepted` | Accepted by the courier, awaiting pickup at the base |
| `picked_up` | Parcel handed to the courier (two-party confirmation) |
| `en_route` | Courier on the way to the recipient |
| `arrived` | Courier at the address |
| `unloading` | Unloading started |
| `unloaded` | Unloading finished |
| `id_verified` | Identity of the recipient (or authorized third party) verified |
| `delivered` | **Final.** Parcel handed over, proof recorded |
| `delivery_failed` | Failed attempt (reason required) |
| `returning_to_base` | Courier bringing the parcel back to the base |
| `returned_to_sender` | **Final.** Parcel given back to the sender |
| `cancelled` | **Final.** Order cancelled before any pickup |

> v1.3's "reassigned" is no longer a state: it is the transition `assigned`/`accepted` → `at_base` followed by a new assignment. Assignment history keeps the record.
> v1.3's "refused" becomes `delivery_failed` with reason "CNI mismatch" or "refused by recipient".

### 5.2 Allowed transitions

| From | To | Trigger | Role | Conditions / effects |
|---|---|---|---|---|
| `at_base` | `assigned` | Assign | Dispatcher | Courier active, documents valid |
| `assigned` | `accepted` | Accept | Courier (assigned) | — |
| `assigned` | `at_base` | Decline / timeout / unassign | Courier, system, dispatcher | Reason recorded |
| `accepted` | `at_base` | Reassign | Dispatcher | Reason required |
| `accepted` | `picked_up` | Pickup | Courier + storekeeper | All parcels scanned + storekeeper confirmation |
| `picked_up` | `en_route` | Depart | Courier | — |
| `picked_up` | `returning_to_base` | Cannot continue (breakdown, accident) | Courier / dispatcher | Reason required |
| `en_route` | `arrived` | Arrive | Courier | Position recorded |
| `arrived` | `unloading` | Start unloading | Courier | — |
| `unloading` | `unloaded` | Finish unloading | Courier | All parcels confirmed |
| `unloaded` | `id_verified` | CNI check | Courier | Result VALID, or TO REVIEW confirmed with photo |
| `id_verified` | `delivered` | Final confirmation | Courier | Proof photo; cash collection confirmed if required |
| `en_route`, `arrived`, `unloading`, `unloaded`, `id_verified` | `delivery_failed` | Fail | Courier | Reason required; CNI REJECTED → automatic |
| `delivery_failed` | `en_route` | Immediate retry | Dispatcher | Recipient contacted again, attempts < max |
| `delivery_failed` | `returning_to_base` | Return | Courier / dispatcher | — |
| `returning_to_base` | `at_base` | Receive return | Storekeeper | Visual check against the photo; attempt counter incremented |
| `at_base` | `returned_to_sender` | Give back | Storekeeper | Sender's signature or CNI |
| `at_base` | `cancelled` | Cancel | Dispatcher | Never picked up, or back at the base |

Any other transition is rejected by the backend (HTTP 409) and logged.

> **Note:** unloading comes before CNI verification, as in v1.3. An unloaded parcel stays in the courier's custody until the CNI is verified.

### 5.3 Mapping to tracking page labels

| Internal states | Displayed label |
|---|---|
| `at_base` | Waiting for a courier |
| `assigned`, `accepted` | Courier on the way to the base |
| `picked_up` | Parcel picked up by the courier |
| `en_route` | On the way to you |
| `arrived`, `unloading`, `unloaded`, `id_verified` | Courier has arrived |
| `delivered` | Delivered |
| `delivery_failed`, `returning_to_base` | Delivery postponed — we will contact you |
| `returned_to_sender`, `cancelled` | Delivery cancelled |

> Labels are shown to end users in French; the English text above is the reference meaning.

### 5.4 Courier status (independent)

`offline` ↔ `available` ↔ `on_delivery`. Derived from the heartbeat and active orders: `on_delivery` if the courier holds at least one order between `picked_up` and `returning_to_base`.

---

## 6. Data model (main entities)

| Entity | Main fields |
|---|---|
| **Sender** | id, type (regular / occasional), full_name, cni_number, date_of_birth, cni_expiry_date, phone, cni_photo (encrypted), registered_at, registered_by, status |
| **Order** | id, tracking_code, sender_id, recipient_name, recipient_phone, address_text, landmark, location (PostGIS), zone_id, third_party_allowed (bool), fee, pricing_grid_version, fee_payment_method, amount_to_collect, status, attempt_count, created_at, created_by |
| **Parcel** | id, order_id, label_code, description, base_photo, weight/volume (optional) |
| **Courier** | id, user_id, name, phone, motorbike (plate, model), home_zone, status, last_heartbeat |
| **CourierDocument** | id, courier_id, type (licence, CNI, registration, insurance), file, expiry_date |
| **Assignment** | id, order_id, courier_id, assigned_by, assigned_at, accepted_at, picked_up_at, confirmed_by_storekeeper, status (active / declined / expired / withdrawn / completed), end_reason |
| **OrderEvent** | id, order_id, from_status, to_status, actor_id, device_timestamp, server_timestamp, location, reason, idempotency_key |
| **DeliveryAttempt** | id, order_id, assignment_id, number, result (delivered / failed), failure_reason, timestamp |
| **CniVerification** | id, order_id, courier_id, person_type (recipient / third_party), scan_image (encrypted, reference), ocr_data (encrypted), mode (OCR / manual), score, result (VALID / TO_REVIEW / REJECTED), courier_confirmation, relationship_to_recipient, timestamp |
| **ProofOfDelivery** | id, order_id, photo, location, timestamp |
| **CashCollection** | id, order_id, courier_id, expected_amount, received_amount, discrepancy_reason, timestamp |
| **CashHandover** | id, courier_id, amount_handed_in, received_by, covered_collections, discrepancy, timestamp |
| **SenderPayout** | id, sender_id, period, amount, status (to_pay_out / paid_out_outside_system), date |
| **Settlement** | id, courier_id, period_start, period_end, delivery_count, gross_amount, deductions, net_amount, status (pending / approved / paid_outside_system), approved_by, approved_at, paid_at |
| **PayRule** | id, type (flat / percentage / mixed), values, effective_date |
| **Zone** | id, name, polygon (PostGIS) |
| **PricingGrid** | id, version, rules (zone/distance/surcharges), effective_date |
| **GpsPosition** | courier_id, location, accuracy, speed, heading, device_timestamp, server_timestamp (partitioned table) |
| **TrackingLink** | token (hashed), order_id, expires_at |
| **Notification** | id, channel (push / SMS / WhatsApp), recipient, template, status, cost, timestamp |
| **User** | id, role (admin / dispatcher / storekeeper / courier), login, password (hashed, argon2id), active, last_login |
| **AuditLog** | id, event_type, actor_id, target_type, target_id, timestamp, details (JSON) |

---

## 7. Non-functional requirements

### 7.1 Real-time location
- Continuous background GPS (Android foreground service, iOS background location).
- Light on-device filtering; map matching and deviation detection on the server.
- Offline cache and batch upload, idempotent.
- Data usage target: < 5 MB per courier per working day for GPS tracking (to be measured in phase 2).

### 7.2 CNI verification
- OCR fully offline, on the device.
- Support for the Cameroonian CNIs in circulation (old model and secure model).
- **Main project risk:** no dedicated, reliable SDK has been identified so far. A **proof of concept** is run in phase 1 (§9) on real entry-level devices and a sample of real CNIs (with consent). Proposed acceptance criterion: name and number correctly extracted on ≥ 85 % of scans in normal lighting. If it fails, fall back to assisted manual entry + photo.
- Field comparison done locally, without a server.
- Retention: original CNI images of recipients deleted after **30 days** (configurable); only extracted data, the result and an image hash are kept beyond that.

### 7.3 Network and devices
- Each courier uses their own phone (BYOD).
- Target: Android 8.0+ with 2 GB RAM (Tecno, Infinix, Itel).
- Offline mode required for: unloading, CNI scan, cash collection, proof of delivery.
- Minimum requirements checked at install.
- App size < 30 MB (downloaded over mobile data).

### 7.4 Security and compliance
- Personal data (CNIs of senders, recipients and third parties) encrypted at rest (application-level encryption) and in transit (TLS 1.2+).
- Access to CNI images restricted (admin, and dispatcher in case of dispute); every access is audited.
- Passwords hashed (argon2id); short-lived JWTs (15 min) + revocable refresh tokens.
- Unguessable, expiring tracking links (§4.3.1).
- Daily encrypted backups of PostgreSQL and files, stored **off the VPS**, restore tested every quarter.
- **Compliance:**
  - Cameroon's personal data protection law (adopted December 2024).
  - Electronic communications regulation (ART — *Agence de Régulation des Télécommunications*) for SMS/WhatsApp sending, if applicable.
  - Privacy notice given to senders and shown on the tracking page (purpose, retention period, rights).

### 7.5 Performance
- The dispatch map supports 10 to 30 simultaneous active couriers without degradation.
- One update per courier every 10 to 25 s.
- Beyond 30 couriers: marker clustering and reduced rate for stationary couriers.
- API response time: < 300 ms at the 95th percentile (excluding OSRM routing).

### 7.6 Availability and operations
- Offline degraded mode on mobile (§7.3), automatic sync when the network returns.
- Basic monitoring: health checks, alert if the backend, PostgreSQL or TileServer is down.
- Structured logs kept for 30 days.

### 7.7 VPS
- Recommended minimum: **2 vCPU, 4 GB RAM, 80 GB SSD** (PostgreSQL, Redis, backend, TileServer GL, OSRM Cameroon, MinIO).

---

## 8. Constraints and assumptions

- The mobile network in Cameroon is unstable; the system must work in an offline degraded mode.
- Mobile data is expensive; GPS send frequency is optimized.
- The Cameroonian CNI has no online verification API; verification relies on OCR and local comparison.
- Couriers use their own phones (entry-level Android).
- Addresses are often descriptive; GPS location and a landmark complement the address.
- The sender may be a regular seller (permanent account) or an occasional individual.
- Map limited to Cameroon (self-hosted).
- No electronic payment in this version.

---

## 9. Development phases

| Phase | Scope |
|---|---|
| **Phase 0 — Scoping** | Site visit, specification sign-off, mockups of the main screens |
| **Phase 1 — MVP** | Sender registration, order and parcel intake (labels), assignment, courier app (acceptance, two-party pickup, statuses up to `delivered` without CNI), transition service + transition audit, fee calculation (simple zone grid), push notifications. **In parallel: CNI OCR proof of concept** |
| **Phase 2 — Real time** | Self-hosted Cameroon map + OSRM, background GPS + offline mode, dispatch map, WebSocket (dispatch and tracking), tracking page + secure links, SMS/WhatsApp |
| **Phase 3 — CNI, unloading, cash** | Offline CNI scan + comparison, third-party recipient, unloading, proof of delivery, cash on delivery, encryption and retention policy, full audit |
| **Phase 4 — Exceptions, settlements, oversight** | Failures/returns/return to sender, cash reconciliation, sender payouts, courier settlements, assisted dispatch, summary dashboard, document alerts |
| **Phase 4b — Pilot** | Rollout with 3 to 5 couriers, fixes, training |
| **Phase 5 — Mobile Money** (later) | Orange Money / MTN MoMo integration (fees, collections, payouts, settlements) |

---

## 10. Deliverables

- Web dashboard (admin / dispatcher / storekeeper).
- Courier mobile app (Android first, iOS), published on the stores or distributed as an APK.
- Tracking page via link.
- Go backend (REST API + WebSocket) with OpenAPI documentation.
- Database (PostgreSQL + PostGIS + Redis) with migrations.
- Cameroon tile server (Planetiler + TileServer GL) + OSRM, with an update procedure.
- Docker Compose files and deployment, backup and restore procedures.
- Technical documentation: API, data model, state machine and transition table.
- User guides: storekeeper, dispatcher, courier (illustrated, in French).
- CNI OCR proof-of-concept report (phase 1).
- Test report on entry-level Android devices (background location, offline CNI scan, data and battery usage).
