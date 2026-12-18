# 0002. PostgreSQL as the only stateful service

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

The system needs durable business data, geographic queries (zones, distances), the last known position of every courier, a history of GPS points and a way to tell screens that data changed. A typical setup adds Redis for live positions and pub/sub. The fleet is 10 to 30 couriers, sending a position every 10 to 25 seconds, on one VPS run by a small team.

## Decision

PostgreSQL 16 with PostGIS is the only stateful service:

- live positions in `courier_live_positions`, GPS history in `gps_positions` partitioned by month;
- change notifications through `LISTEN/NOTIFY` (see [ADR 0005](0005-real-time-updates-through-postgresql-notify.md));
- delta sync for the courier app through a `sync_log` table filled by triggers.

## Consequences

- One service to run, monitor and back up; positions and orders can be joined in one transaction.
- At 30 couriers every 10 s the write load is about 3 small inserts per second, far below what PostgreSQL handles.
- Login throttling and the dispatch snapshot live in the API process memory, which assumes a single API instance.
- **Revisit** when the fleet grows beyond a few dozen couriers or when a second API instance is needed: Redis for the last position and for throttling counters is the expected next step.
