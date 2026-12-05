# ADR-0005: Store money as integer paisa in bigint columns

**Date**: 2026-11-12
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the v2.0.0 release in the README version history. The original decision date is unknown.

## Context
Fares are in Bangladeshi taka and are compared with a legal ceiling. The 1.0.0 version stored money as `numeric(10,2)`, according to the README version history. The 2.0.0 version changed this. The README section 7 says: "Money is stored as integer paisa (`bigint`, 1 Tk = 100 paisa), never as floats." The SQL file `db/init/01_schema.sql` refers to "ADR-008" in a comment. That record is not in this repo.

## Decision
All money columns are `bigint` values with a `_paisa` suffix. Fare calculations use integer paisa and round once, half up. The TypeScript side reads them through `paisaTransformer` in `src/database/columns.ts`.

## Alternatives Considered
### Alternative 1: numeric(10,2), as in 1.0.0
- **Pros**: Standard decimal type for money. Used in the first version.
- **Cons**: The app must still choose a rounding rule and convert values.
- **Why not**: Replaced in 2.0.0. The repo does not give the full reason (inferred: integer arithmetic is exact and simple to check in CHECK constraints).

### Alternative 2: Floating-point taka
- **Pros**: Simple to read.
- **Cons**: Rounding errors. A fare can differ from the ceiling by a fraction.
- **Why not**: The README and `src/database/columns.ts` say floating-point Taka must not be used.

## Consequences
### Positive
- Fares are exact. The CHECK constraints compare integers.
- `db/scripts/verify.sql` checks fare and ceiling amounts for 10 km in paisa.

### Negative
- Every value must be converted for display.

### Risks
- JavaScript numbers are exact only up to `Number.MAX_SAFE_INTEGER` paisa. `paisaTransformer` throws above that.
- The rounding rule lives in the backend. This repo checks only the bounds.
