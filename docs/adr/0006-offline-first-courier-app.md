# 0006. Offline-first courier app

- **Status:** Accepted, amendment planned
- **Date:** 2026-12-16

## Context

Couriers lose mobile coverage during deliveries. Before this decision a step taken without network failed, and the courier had to retry by hand or call the base. The specification (§7.3) requires the app to work with an unreliable network.

## Decision

- The server remains the **single source of truth**. The phone keeps a SQLite database (`ongola.db`) with a read **cache** of the last server answers and an ordered **outbox** of what the courier did.
- Each queued action keeps its idempotency key and the device time it was taken, so the server applies it once and records when it happened.
- The app learns what changed through **delta sync**: `GET /me/sync?since=<cursor>`, fed by triggers into `sync_log`. The WebSocket only signals that a sync is due.
- Actions that need the server's answer at once (accepting an offer, the pickup scan) still require network.
- **Conflicts:** the server decides. A step it refuses is dropped with the later steps of the same order, and the courier sees a banner asking them to call the base. Nothing is dropped silently.

## Planned amendment

When a courier's offline step contradicts a later action of the base (delivered offline at 14:02, taken back by the dispatcher at 14:05), the **field fact wins** if it happened first: the parcel is physically with the recipient, and refusing the step would record a false state. The server will compare the step's device time with the conflicting base action. This will be recorded as a new ADR when implemented.

## Consequences

- Couriers keep working through coverage gaps; nothing they did is lost on restart.
- The phone holds personal data (recipients' names and addresses) in its private storage; logging out empties it.
- The local schema is versioned (`PRAGMA user_version`), and shipped migrations are never edited.
