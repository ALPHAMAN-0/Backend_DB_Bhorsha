# ADR-0004: Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration

**Date**: 2026-11-12
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the v2.0.0 release in the README version history. The original decision date is unknown.

## Context
The image must create the schema on first start. The backend uses TypeORM, which must not change the schema. Two paths must give the same result. The header of `db/init/01_schema.sql` says the file is "SINGLE SOURCE OF TRUTH" and "FROZEN once v2.0.0 is published". The baseline migration `src/database/migrations/1794441600000-SchemaBaseline.ts` runs the same file. `db/init/03_typeorm_baseline.sql` marks that migration as applied inside the image.

## Decision
We write the schema as plain SQL in `db/init/01_schema.sql`. The Docker image runs it, and the TypeORM baseline migration runs it too. TypeORM `synchronize` is off, and `migration:generate` is not used. Each later change is a new raw SQL migration, registered in `MIGRATIONS` in `src/database/typeorm.config.ts`, plus a new `db/init/0N_*.sql` file for the next image version.

## Alternatives Considered
### Alternative 1: TypeORM synchronize or migration:generate
- **Pros**: No SQL to write by hand.
- **Cons**: Generated migrations would drop CHECK constraints, partial indexes, composite foreign keys and triggers.
- **Why not**: Stated in the README section 8 ("Don't use `migration:generate`") and in the comment on `synchronize` in `src/database/typeorm.config.ts`.

### Alternative 2: Write the schema twice, once for the image and once for TypeORM
- **Pros**: Each path can change on its own.
- **Cons**: The two copies drift apart.
- **Why not**: The README says the single file means "they can never drift apart".

### Alternative 3: A migration tool such as Flyway or Liquibase
- **Pros**: Standard tooling with a version table.
- **Cons**: A second tool to learn and run. Not used in the repo.
- **Why not**: Not discussed in the repo (inferred).

## Consequences
### Positive
- One file defines the schema for both the image and the backend.
- The baseline migration and the image give the same tables.

### Negative
- `01_schema.sql` is frozen. Every change needs a new file, which is more work than editing one file.

### Risks
- The baseline reads `db/init/01_schema.sql` from the current working directory. The TypeORM CLI must run from the backend root, or the migration fails.
- `down()` in the baseline drops all 13 tables and all types. Reverting the baseline erases the data.
- Nothing in this repo tests the migration path. See the Gaps list in `docs/requirements/traceability-matrix.md`.
