---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Store money as integer paisa in bigint columns

## Context and Problem Statement

Fares are in Bangladeshi taka and are compared with a legal ceiling. The 1.0.0 version stored money as `numeric(10,2)`, according to the README version history. The 2.0.0 version changed this. The README section 7 says: "Money is stored as integer paisa (`bigint`, 1 Tk = 100 paisa), never as floats." The SQL file `db/init/01_schema.sql` refers to "ADR-008" in a comment. That record is not in this repository. How should money be stored so that fares and the ceiling compare exactly?

## Decision Drivers

* Fare comparisons with the legal ceiling must be exact.
* Rounding must happen once, in one place.

## Considered Options

* Integer paisa in `bigint` columns with a `_paisa` suffix (chosen)
* `numeric(10,2)`, as in version 1.0.0
* Floating-point taka

## Decision Outcome

Chosen option: "Integer paisa in `bigint` columns", because integer arithmetic is exact and simple to check in CHECK constraints (inferred: the repository does not give the full reason). All money columns are `bigint` values with a `_paisa` suffix. Fare calculations use integer paisa and round once, half up. The TypeScript side reads them through `paisaTransformer` in `src/database/columns.ts`.

### Consequences

* Good, because fares are exact, and the CHECK constraints compare integers.
* Good, because `db/scripts/verify.sql` checks fare and ceiling amounts for 10 km in paisa.
* Bad, because every value must be converted for display.
* Bad, because JavaScript numbers are exact only up to `Number.MAX_SAFE_INTEGER` paisa. `paisaTransformer` throws above that.
* Bad, because the rounding rule lives in the backend. This repository checks only the bounds.

### Confirmation

Money columns in `db/init/01_schema.sql` end in `_paisa` (for example `base_paisa`, `locked_fare_paisa`, `quoted_fare_paisa`). `src/database/columns.ts` refuses unsafe values. `db/scripts/verify.sql` checks the fare numbers.

## Pros and Cons of the Options

### numeric(10,2), as in version 1.0.0

* Good, because it is the standard decimal type for money, and version 1.0.0 used it.
* Bad, because the application must still choose a rounding rule and convert values.
* Neutral, because it was replaced in version 2.0.0. The repository does not give the full reason (inferred: integer arithmetic is exact).

### Floating-point taka

* Good, because it is simple to read.
* Bad, because of rounding errors. A fare can differ from the ceiling by a fraction. The README and `src/database/columns.ts` say floating-point taka must not be used.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (section 7 and 13), `db/init/01_schema.sql`, `src/database/columns.ts`, `src/database/entities/pricing-snapshot.ts`, `db/scripts/verify.sql`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the first git evidence (commit `4b29620`, 2026-11-13). The README version history gives 2026-11-12 for version 2.0.0, before the first commit of this repository.
