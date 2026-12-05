---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Use PostgreSQL 16 as the single database

## Context and Problem Statement

Bhorsha is a ride-sharing system. Seat booking and fares must change several tables in one transaction, for example a seat, its ride's free seat count and the join request that created it. The README section 7.3 says: "One PostgreSQL database, tables owned by modules. The seat transaction and money need one ACID transaction." The image in `db/Dockerfile` is built from `postgres:16-alpine`. Which data store should hold the whole system's state?

## Decision Drivers

* One transaction must cover a seat, its fare and the request status.
* Cross-record rules must hold in the database (see [ADR-0003](0003-enforce-business-rules-in-the-database.md)).

## Considered Options

* One PostgreSQL 16 database for all modules (chosen)
* One database per module
* A document database
* Redis for live location and state

## Decision Outcome

Chosen option: "One PostgreSQL 16 database for all modules", because the seat transaction and the fare need one ACID transaction. All 13 tables live in one database. The modules (identity, fleet, pricing, trips, sharing, trust and audit) own groups of tables, but they share the database.

### Consequences

* Good, because one ACID transaction covers the seat booking, the fare and the request status.
* Good, because one image holds the whole schema, so the database is easy to start.
* Bad, because all modules share one database. A bad change affects every module.
* Bad, because a single database becomes the scaling limit (inferred). No scaling plan is in the repository.

### Confirmation

`docker-compose.yml`, `db/Dockerfile` and `src/database/typeorm.config.ts` each configure one database (`POSTGRES_DB`). A review checks that new tables go into `db/init/` and not into a second data store.

## Pros and Cons of the Options

### One database per module

* Good, because it gives clear ownership, and modules can change separately.
* Bad, because the seat transaction spans `rides`, `join_requests` and `ride_passengers`. It cannot be one ACID transaction across databases. The README says the seat transaction needs one ACID transaction.

### A document database

* Good, because its flexible shape suits pricing snapshots.
* Bad, because cross-record rules such as "seats never go below zero" would live in application code (inferred).
* Neutral, because the repository does not discuss it. The schema relies on CHECK constraints and triggers, which are a relational feature (inferred).

### Redis for live location and state

* Good, because it gives fast geo queries.
* Neutral, because it is not part of the course release. `db/init/01_schema.sql` says live tracking "moves to Redis GEO in the full product". Redis is a planned change, not a rejected one.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (section 7.3), `db/Dockerfile`, `db/init/01_schema.sql`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the first git evidence (commit `4b29620`, 2026-11-13). The README version history gives 2026-11-11 for version 1.0.0 and 2026-11-12 for version 2.0.0, both before the first commit of this repository.
