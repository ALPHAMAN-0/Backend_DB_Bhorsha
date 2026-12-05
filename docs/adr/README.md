# Architecture Decision Records

Architecture decision records (ADRs) for the Bhorsha database. Format: Nygard style, see
[template.md](template.md). Each accepted ADR is kept as written. A later decision supersedes it with a new ADR.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-use-postgresql-16-as-the-single-database.md) | Use PostgreSQL 16 as the single database | accepted | 2026-11-11 |
| [0003](0003-enforce-business-rules-in-the-database.md) | Enforce business rules in the database | accepted | 2026-11-12 |
| [0004](0004-schema-as-plain-sql-with-typeorm-baseline.md) | Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration | accepted | 2026-11-12 |
| [0005](0005-store-money-as-integer-paisa.md) | Store money as integer paisa in bigint columns | accepted | 2026-11-12 |
| [0006](0006-publish-verified-multi-arch-docker-image.md) | Publish a verified multi-architecture database image to Docker Hub | accepted | 2026-11-11 |

Dates for ADR-0002 to ADR-0006 come from the version history in the README (section 13). They are the
earliest dated evidence in the repository. The original decision dates are unknown. ADR-0001 is dated with the day the set was written.
