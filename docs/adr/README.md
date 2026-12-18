# Architecture decision records

> English only: ADRs are reference documents. For an overview, read the architecture document in [English](../architecture.md), [French](../architecture.fr.md) or [German](../architecture.de.md).

An ADR records one significant decision: the context, what was decided, and what it costs. ADRs are never rewritten once accepted; a later ADR supersedes an earlier one and both stay.

| # | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-postgresql-as-the-only-stateful-service.md) | PostgreSQL as the only stateful service | Accepted |
| [0003](0003-order-state-machine-in-the-database.md) | Enforce the order state machine in the database | Accepted |
| [0004](0004-application-level-encryption-of-personal-data.md) | Application-level encryption of personal data | Accepted |
| [0005](0005-real-time-updates-through-postgresql-notify.md) | Real-time updates through PostgreSQL NOTIFY | Accepted |
| [0006](0006-offline-first-courier-app.md) | Offline-first courier app | Accepted, amendment planned |
| [0007](0007-self-hosted-map-tiles.md) | Self-hosted map tiles | Accepted |

## Writing a new ADR

1. Copy [`template.md`](template.md) to `NNNN-short-title-in-kebab-case.md` with the next number.
2. Fill it in, with the status **Proposed**, in the pull request that implements the decision (or before it, for a decision to discuss).
3. Set the status to **Accepted** when the pull request is merged, and add a line to the table above.
