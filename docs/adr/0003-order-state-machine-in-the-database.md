# 0003. Enforce the order state machine in the database

- **Status:** Accepted
- **Date:** 2026-12-14

## Context

An order goes through 14 states (specification v1.4, §5). Several writers change orders: API handlers, the offer-expiry worker, the CLI, and later imports or fixes run by hand. A wrong transition (a delivered order going back to `en_route`) corrupts cash reconciliation and courier pay.

## Decision

- The states are rows of `order_statuses`, the allowed moves are rows of `order_status_transitions`, and the trigger `orders_enforce_status` rejects any other change of `orders.status`, whoever writes it.
- The Go service (`internal/order`) checks what needs context: the role, that the courier is the assigned one, that all parcels are scanned, that a proof photo exists, that cash is confirmed. It writes an `order_events` row for each transition, in the same transaction.
- A rejected transition is answered with `409 invalid_transition`.

## Consequences

- No code path, present or future, can put an order in an impossible state.
- Adding a transition needs a migration as well as code, which is deliberate.
- The transition table is also what the API uses to tell clients which next statuses are allowed (`next_statuses`), so the courier app never shows a button the server would refuse.
