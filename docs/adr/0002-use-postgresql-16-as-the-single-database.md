# ADR-0002: Use PostgreSQL 16 as the single database

**Date**: 2026-11-11
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the first version in the README version history (1.0.0). The original decision date is unknown.

## Context
Bhorsha is a ride-sharing system. Seat booking and fares must change several tables in one transaction, for example a seat, its ride's free seat count and the join request that created it. The README section 7.3 says: "One PostgreSQL database, tables owned by modules. The seat transaction and money need one ACID transaction." The image in `db/Dockerfile` is built from `postgres:16-alpine`.

## Decision
We use PostgreSQL 16 as the only data store. All 13 tables live in one database. Modules (identity, fleet, pricing, trips, sharing, trust, audit) own groups of tables, but they share the database.

## Alternatives Considered
### Alternative 1: One database per module
- **Pros**: Clear ownership. Modules can change separately.
- **Cons**: The seat transaction spans `rides`, `join_requests` and `ride_passengers`. It cannot be one ACID transaction across databases.
- **Why not**: The README says the seat transaction needs one ACID transaction.

### Alternative 2: A document database
- **Pros**: Flexible shape for pricing snapshots.
- **Cons**: Cross-record rules such as "seats never go below zero" would live in application code (inferred).
- **Why not**: Not discussed in the repo. The schema relies on CHECK constraints and triggers, which are a relational feature (inferred).

### Alternative 3: Redis for live location and state
- **Pros**: Fast geo queries.
- **Cons**: Not part of the course release.
- **Why not**: `db/init/01_schema.sql` says live tracking "moves to Redis GEO in the full product". Redis is a planned change, not a rejected one.

## Consequences
### Positive
- One ACID transaction covers the seat booking, the fare and the request status.
- One image holds the whole schema, so the database is easy to start.

### Negative
- All modules share one database. A bad change affects every module.

### Risks
- A single database becomes the scaling limit (inferred). No scaling plan is in the repo.
