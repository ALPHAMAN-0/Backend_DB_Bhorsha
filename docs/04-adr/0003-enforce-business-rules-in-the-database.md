---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Enforce business rules in the database

## Context and Problem Statement

The rules are strict. A seat cannot be sold twice, a fare cannot exceed the legal ceiling, a ride cannot skip a state, and a strike officer cannot decide their own appeal. The README rules section says: "The database enforces these rules. The app must work with them, not against them." Section 7.3 adds that the database must refuse an oversold seat "even if the app is wrong". The TypeORM entities cannot express CHECK constraints, partial unique indexes or triggers (see `src/database/entities/ride.entity.ts`). Where should these rules live?

## Decision Drivers

* Rules must hold even when the backend has a bug.
* A refused write must map to a clear HTTP status.

## Considered Options

* Keep the invariants in the database: CHECK constraints, partial unique indexes, composite foreign keys and triggers (chosen)
* Check the rules only in the NestJS services
* TypeORM validation decorators only
* Let TypeORM generate the schema

## Decision Outcome

Chosen option: "Keep the invariants in the database", because the README requires the database to refuse bad data whatever the application does. `db/init/01_schema.sql` holds the CHECK constraints, partial unique indexes, composite foreign keys and PL/pgSQL triggers. Constraint names follow the `ck_`, `uq_`, `fk_` and `trg_` pattern, so the API can map a refused write to an HTTP status.

### Consequences

* Good, because `db/scripts/constraint-tests.sql` tests 47 operations (refused or accepted). The build fails if any check fails.
* Good, because the rules hold even when the backend has a bug.
* Bad, because business logic is split between SQL and TypeScript. Backend developers must read the SQL.
* Bad, because error mapping depends on constraint names. A renamed constraint breaks the HTTP mapping. `db/scripts/verify.sql` checks that the names listed there exist, but it cannot check the backend's mapping.
* Bad, because the trigger order matters (see the comment above the triggers in `db/init/01_schema.sql`).

### Confirmation

The build gate (`db/build-verify.sh`) runs `db/scripts/constraint-tests.sql` and fails on any failed test. `db/scripts/verify.sql` checks that every named constraint, index and trigger exists.

## Pros and Cons of the Options

### Check the rules only in NestJS services

* Good, because the rules sit next to the code that uses them. This is easier for backend developers.
* Bad, because a bug in one service can break a rule, and two services could disagree. The README requires the database to refuse bad data whatever the app does.

### TypeORM validation decorators only

* Good, because it is familiar for NestJS developers.
* Bad, because decorators do not create CHECK constraints or triggers. They run in the app only. `src/database/entities/audit-log.entity.ts` and the other entity comments say TypeORM does not model these rules.

### Let TypeORM generate the schema

* Good, because there is no SQL to write.
* Bad, because TypeORM would drop the constraints and triggers it does not model. `src/database/typeorm.config.ts` sets `synchronize: false` and says so.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (sections 7.3 and 11), `db/init/01_schema.sql`, `db/scripts/constraint-tests.sql`, `src/database/entities/ride.entity.ts`, `src/database/typeorm.config.ts`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the first git evidence (commit `4b29620`, 2026-11-13). The README version history gives 2026-11-12 for version 2.0.0, before the first commit of this repository.
