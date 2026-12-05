# 9. Architecture Decisions

This section lists every architecture decision record. Each decision has its own file in the [ADR folder](../04-adr/README.md). An accepted decision is never rewritten. A later decision supersedes it.

| ADR | Title | Status | Date | Main arc42 section |
|-----|-------|--------|------|--------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | [§9](09-architecture-decisions.md) |
| [0002](../04-adr/0002-use-postgresql-16-as-the-single-database.md) | Use PostgreSQL 16 as the single database | accepted | 2026-11-13 | [§4](04-solution-strategy.md) |
| [0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | Enforce business rules in the database | accepted | 2026-11-13 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) | Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration | accepted | 2026-11-13 | [§5](05-building-block-view.md), [§8](08-crosscutting-concepts.md) |
| [0005](../04-adr/0005-store-money-as-integer-paisa.md) | Store money as integer paisa in bigint columns | accepted | 2026-11-13 | [§8](08-crosscutting-concepts.md) |
| [0006](../04-adr/0006-publish-verified-multi-arch-docker-image.md) | Publish a verified multi-architecture database image to Docker Hub | accepted | 2026-11-13 | [§6](06-runtime-view.md), [§7](07-deployment-view.md) |
| [0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md) | Use conditional updates and a version column for concurrency control | accepted | 2026-11-13 | [§6](06-runtime-view.md), [§8](08-crosscutting-concepts.md) |

The dates of ADR-0002 to ADR-0007 are the earliest git evidence in this repository (the first commit, 2026-11-13). Their original decision dates are not known. ADR-0001 is dated with the commit that first recorded it.

## Decisions not yet recorded

These choices are visible in the code but have no ADR. Add one when they change.

- The TypeORM naming strategy (`src/database/naming-strategy.ts`) is written in-house to avoid an extra npm package. The file comment says so.
- Demo data uses relative timestamps so the demo never looks old (`db/init/02_seed.sql`, `README.md` section 7.3).
- Ratings and strike activity are computed on read, not stored (`README.md` section 7.3).

**Evidence:** `docs/04-adr/` (all records), `README.md` (section 7.3), `src/database/naming-strategy.ts`, `db/init/02_seed.sql`.
