# ADR-0003: Enforce business rules in the database

**Date**: 2026-11-12
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the v2.0.0 release in the README version history. The original decision date is unknown.

## Context
The rules are strict. A seat cannot be sold twice, a fare cannot exceed the legal ceiling, a ride cannot skip a state, and a strike officer cannot decide their own appeal. The README rules section says: "The database enforces these rules. The app must work with them, not against them." Section 7.3 adds that the database must refuse an oversold seat "even if the app is wrong". The TypeORM entities cannot express CHECK constraints, partial unique indexes or triggers (see `src/database/entities/ride.entity.ts`).

## Decision
We keep the invariants in the database. We use CHECK constraints, partial unique indexes, composite foreign keys and PL/pgSQL triggers in `db/init/01_schema.sql`. Constraint names follow the `ck_`, `uq_`, `fk_` and `trg_` pattern, so the API can map a refused write to an HTTP status.

## Alternatives Considered
### Alternative 1: Check rules only in NestJS services
- **Pros**: Rules sit next to the code that uses them. Easier for backend developers.
- **Cons**: A bug in one service can break a rule. Two services could disagree.
- **Why not**: The README requires the database to refuse bad data whatever the app does.

### Alternative 2: TypeORM validation decorators only
- **Pros**: Familiar for NestJS developers.
- **Cons**: Decorators do not create CHECK constraints or triggers. They run in the app only.
- **Why not**: `src/database/entities/audit-log.entity.ts` and the other entity comments say TypeORM does not model these rules.

### Alternative 3: Let TypeORM generate the schema
- **Pros**: No SQL to write.
- **Cons**: TypeORM would drop the constraints and triggers it does not model.
- **Why not**: `src/database/typeorm.config.ts` sets `synchronize: false` and says so.

## Consequences
### Positive
- `db/scripts/constraint-tests.sql` tests 47 refused or accepted operations. The build fails if any check fails.
- Rules hold even when the backend has a bug.

### Negative
- Business logic is split between SQL and TypeScript. Backend developers must read the SQL.

### Risks
- Error mapping depends on constraint names. A renamed constraint breaks the HTTP mapping. `db/scripts/verify.sql` checks that the names listed there exist, but it cannot check the backend's mapping.
- The trigger order matters (see the comment above the triggers in `db/init/01_schema.sql`).
