---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Use conditional updates and a version column for concurrency control

## Context and Problem Statement

Two riders can accept the last free seat at the same moment, and two drivers can try to accept the same ride. Exactly one request must win, and the loser must get a clear refusal (HTTP 409), not a half-done change. "One winner for a seat" is quality goal 3 in [arc42 §1](../02-arc42/01-introduction-and-goals.md). How should the database and the backend agree on who wins?

## Decision Drivers

* Exactly one winner for a seat or a ride (NFR-03).
* A loser gets a clean refusal that the API can map to 409.
* Locks are held as briefly as possible, and the order of locks avoids deadlocks.

## Considered Options

* Conditional updates guarded by status and a `version` column, with partial unique indexes and row locks in the seat transaction (chosen)
* Pessimistic locking only, with `SELECT ... FOR UPDATE` on every change
* Serializable isolation for every transaction, with retries on serialisation failure

## Decision Outcome

Chosen option: "Conditional updates guarded by status and a `version` column, with partial unique indexes and row locks in the seat transaction", because the database then holds the rule: the second writer updates zero rows, the backend returns 409, and the unique indexes refuse a second active ride or a second live seat. `README.md` section 7.3 gives the mix: `SELECT ... FOR UPDATE`, a `version` column, and partial unique indexes for one active ride per driver and one live seat per rider.

### Consequences

* Good, because the second writer updates zero rows and the API can return 409 without a special error path.
* Good, because `uq_rides_one_active_per_driver` and `uq_ride_passengers_one_live_seat_per_rider` refuse duplicates even if the backend has a bug.
* Good, because `trg_rides_update_guards` increments `rides.version` on every update, so stale updates are visible.
* Bad, because the backend must check the affected row count on every state change. A missed check silently loses the guard.
* Bad, because the seat transaction takes row locks in id order. The order is written in the README (section 11, rule 5) and is in the backend, not in this repository.
* Bad, because the tests run the races one after another, so a real parallel race is not tested (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-07).

### Confirmation

- `src/database/entities/ride.entity.ts` documents that every transition is a conditional update, and that `save()` never adds the version check.
- `db/init/01_schema.sql` (`rides_update_guards`, `uq_rides_one_active_per_driver`, `uq_ride_passengers_one_live_seat_per_rider`) and the trigger `trg_rides_update_guards`.
- `db/scripts/constraint-tests.sql` runs the last-seat test, the accept race test and the driver lock test.

## Pros and Cons of the Options

### Pessimistic locking only, with SELECT ... FOR UPDATE on every change

* Good, because a waiting transaction is served in turn, and the code reads like a plain lock.
* Bad, because locks are held for longer, and more code paths can deadlock (inferred).
* Neutral, because the repository uses `FOR UPDATE` in the seat transaction, so the two options are not exclusive.

### Serializable isolation for every transaction

* Good, because the database checks the whole transaction.
* Bad, because every call can fail with a serialisation error and must retry. The repository maps SQLSTATE `40001` to 409 with a client retry (`README.md` section 11, rule 7), which shows that retries are expected (inferred for this option's cost).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts`, `db/scripts/constraint-tests.sql`, `README.md` (sections 7.3 and 11), `docs/02-arc42/08-crosscutting-concepts.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. This decision is shown in the code from the first commit (2026-11-13). Earlier records in this folder use the same date for the same reason.
