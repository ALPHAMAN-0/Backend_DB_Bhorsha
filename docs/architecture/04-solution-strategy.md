# 4. Solution Strategy

The strategy has five parts. Each part links to the decision record that explains it.

| Area | Choice | Why (short) | Decision record |
|---|---|---|---|
| Data store | One PostgreSQL 16 database for all modules | One ACID transaction for seat and fare changes | [ADR-0002](../adr/0002-use-postgresql-16-as-the-single-database.md) |
| Rules | Constraints, partial unique indexes and triggers in the database | Rules hold even when app code is wrong | [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) |
| Schema source | Plain SQL file, run by the image and by a TypeORM baseline migration. `synchronize` off. | One source, no drift | [ADR-0004](../adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) |
| Money | Integer paisa in `bigint` | Exact arithmetic and simple checks | [ADR-0005](../adr/0005-store-money-as-integer-paisa.md) |
| Distribution | Verified multi-arch image on Docker Hub, pinned tags | Anyone starts the same schema with one command | [ADR-0006](../adr/0006-publish-verified-multi-arch-docker-image.md) |

## Structure choices

- **One folder for the image, one for the backend copy.** `db/` holds everything that goes into the image. `src/` holds TypeORM files that the backend copies. A `.dockerignore` file in `db/` sends only the SQL, the verify script and the Dockerfile to the builder.
- **Module grouping in names, not in folders.** The 13 tables are grouped in the README and in the entity files as identity, fleet, pricing, trips, sharing, trust and audit. The SQL file is one flat file.
- **Verification as part of the build.** `db/build-verify.sh` runs inside the first Docker stage. A failure stops the image build.
- **Append-only where history matters.** `audit_logs` refuses updates and deletes. Ratings and strike activity are computed on read, so nothing stored can drift.
- **Frozen baseline.** After 2.0.0 the baseline SQL does not change. Every later change is a new file.

## Quality strategy
- Integrity first: CHECK constraints and triggers ([§10](10-quality-requirements.md)).
- Concurrency through conditional updates and unique indexes, with a `version` column on rides.
- Secrets kept out of selects and the audit log.

## Related
- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Architecture decisions index](09-architecture-decisions.md)
