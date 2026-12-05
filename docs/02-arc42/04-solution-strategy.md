# 4. Solution Strategy

This section gives the main technology and structure choices and how each quality goal is met. Each choice links to the decision record that explains it.

| Goal or problem | Approach | Decision |
|---|---|---|
| One database and one ACID transaction for seat and fare changes | One PostgreSQL 16 database for all modules | [ADR-0002](../04-adr/0002-use-postgresql-16-as-the-single-database.md) |
| Data integrity even when the backend has a bug (quality goal 1) | Constraints, partial unique indexes and triggers in the database | [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) |
| One schema source for the image and the backend, no drift | Plain SQL file, run by the image and by a TypeORM baseline migration. `synchronize` off. | [ADR-0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) |
| Exact fares (quality goal 2) | Integer paisa in `bigint` | [ADR-0005](../04-adr/0005-store-money-as-integer-paisa.md) |
| Anyone starts the same schema with one command (quality goal 4) | Verified multi-arch image on Docker Hub, pinned tags | [ADR-0006](../04-adr/0006-publish-verified-multi-arch-docker-image.md) |
| Exactly one winner for a seat or a ride (quality goal 3) | Conditional updates with a `version` column, partial unique indexes, row locks in the seat transaction | [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md) |
| Secrets stay out of selects and the audit log (quality goal 5) | `select: false` in TypeORM, a CHECK on the audit log, env variables for credentials | [arc42 §8](08-crosscutting-concepts.md#security-and-privacy) |

## Structure choices

- **One folder for the image, one for the backend copy.** `db/` holds everything that goes into the image. `src/` holds TypeORM files that the backend copies. A `.dockerignore` file in `db/` sends only the SQL, the verify script, the build gate and the Dockerfile to the builder.
- **Module grouping in names, not in folders.** The 13 tables are grouped in the README and in the entity files as identity, fleet, pricing, trips, sharing, trust and audit. The SQL file is one flat file.
- **Verification as part of the build.** `db/build-verify.sh` runs inside the first Docker stage. A failure stops the image build.
- **Append-only where history matters.** `audit_logs` refuses updates and deletes. Ratings and strike activity are computed on read, so nothing stored can drift.
- **Frozen baseline.** After 2.0.0 the baseline SQL does not change. Every later change is a new file.

## Quality strategy

- Integrity first: CHECK constraints and triggers ([§10](10-quality-requirements.md)).
- Concurrency through conditional updates and unique indexes, with a `version` column on rides ([ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md)).
- Secrets kept out of selects and the audit log.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Architecture decisions](09-architecture-decisions.md)
- [C4 Level 2: Containers](../03-c4-model/02-container.md)

**Evidence:** `db/init/01_schema.sql`, `db/Dockerfile`, `db/build-verify.sh`, `db/.dockerignore`, `src/database/typeorm.config.ts`, `src/database/entities/ride.entity.ts`, `README.md` (sections 7.3 and 11).
