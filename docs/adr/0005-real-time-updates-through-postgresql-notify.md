# 0005. Real-time updates through PostgreSQL NOTIFY

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Dispatchers, storekeepers and couriers look at the same orders from different screens. Polling every few seconds made screens lag and multiplied requests. Writes come from many places (requests, workers, the CLI), so notifying from the HTTP handlers alone would miss some.

## Decision

- Triggers send a **topic** (`orders`, `couriers`, `cash`…, or `notifications:<user id>`) on the channel `oe_changes` when a transaction commits a change to a table that screens show.
- One listener per API instance (`internal/changes`) fans topics out over the WebSocket `/api/v1/events/ws`, batching bursts within 150 ms and filtering by what each user may see.
- Messages carry **no data**. Clients read again through the normal API, with their own permissions.
- After a lost connection the broker sends `*` and clients read everything again. Polling stays, slower, as a safety net.

## Consequences

- Every writer is covered, including SQL run by hand and several API instances.
- Permissions are enforced in one place (the API), never duplicated in the push channel.
- Each change costs one extra read per interested client, which is acceptable at this scale.
- The live dispatch map uses its own coalesced snapshot feed (`internal/live`), because it needs positions several times a minute.
