---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration

## Context and Problem Statement

The image must create the schema on first start. The backend uses TypeORM, which must not change the schema. Two paths must give the same result. The header of `db/init/01_schema.sql` says the file is "SINGLE SOURCE OF TRUTH" and "FROZEN once v2.0.0 is published". The baseline migration `src/database/migrations/1794441600000-SchemaBaseline.ts` runs the same file, and `db/init/03_typeorm_baseline.sql` marks that migration as applied inside the image. How should the schema be written so that both paths agree?

## Decision Drivers

* One file defines the schema for the image and for the backend.
* Generated migrations must not drop CHECK constraints, partial indexes, composite foreign keys or triggers.

## Considered Options

* Plain SQL in `db/init/01_schema.sql`, run by the image and by a TypeORM baseline migration (chosen)
* TypeORM `synchronize` or `migration:generate`
* Write the schema twice, once for the image and once for TypeORM
* A migration tool such as Flyway or Liquibase

## Decision Outcome

Chosen option: "Plain SQL in `db/init/01_schema.sql`, run by the image and by a TypeORM baseline migration", because the README says the single file means "they can never drift apart". The Docker image runs the file, and the TypeORM baseline migration runs it too. TypeORM `synchronize` is off, and `migration:generate` is not used. Each later change is a new raw SQL migration, registered in `MIGRATIONS` in `src/database/typeorm.config.ts`, plus a new `db/init/0N_*.sql` file for the next image version.

### Consequences

* Good, because one file defines the schema for both the image and the backend.
* Good, because the baseline migration and the image give the same tables.
* Bad, because `01_schema.sql` is frozen. Every change needs a new file, which is more work than editing one file.
* Bad, because the freeze is enforced only by comments (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-14).

### Confirmation

`src/database/typeorm.config.ts` sets `synchronize: false` and `migrationsRun: false`. The only migration in `src/database/migrations/` runs the SQL file. Nothing in the repository tests the migration path (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), TD-01).

## Pros and Cons of the Options

### TypeORM synchronize or migration:generate

* Good, because there is no SQL to write by hand.
* Bad, because generated migrations would drop CHECK constraints, partial indexes, composite foreign keys and triggers. The README (section 8) says "Don't use `migration:generate`", and the comment on `synchronize` in `src/database/typeorm.config.ts` says the same.

### Write the schema twice, once for the image and once for TypeORM

* Good, because each path can change on its own.
* Bad, because the two copies drift apart. The README says the single file means "they can never drift apart".

### A migration tool such as Flyway or Liquibase

* Good, because it is standard tooling with a version table.
* Bad, because it is a second tool to learn and run, and the repository does not use one (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `db/init/01_schema.sql` (header), `db/init/03_typeorm_baseline.sql`, `src/database/migrations/1794441600000-SchemaBaseline.ts`, `src/database/typeorm.config.ts`, `README.md` (sections 8 and 9). The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the first git evidence (commit `4b29620`, 2026-11-13). The README version history gives 2026-11-12 for version 2.0.0, before the first commit of this repository.

Risks of this decision: the baseline reads the SQL file from the current working directory (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-15), and its `down()` drops all tables (R-10).
