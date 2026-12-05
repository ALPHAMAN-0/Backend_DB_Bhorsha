# 9. Architecture Decisions

Each decision has its own file in [`docs/adr/`](../adr/README.md). An accepted decision is never rewritten. A later decision supersedes it.

| ADR | Title | Status | Date | Main arc42 section |
|-----|-------|--------|------|--------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | [§9](09-architecture-decisions.md) |
| [0002](../adr/0002-use-postgresql-16-as-the-single-database.md) | Use PostgreSQL 16 as the single database | accepted | 2026-11-11 | [§4](04-solution-strategy.md) |
| [0003](../adr/0003-enforce-business-rules-in-the-database.md) | Enforce business rules in the database | accepted | 2026-11-12 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0004](../adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) | Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration | accepted | 2026-11-12 | [§5](05-building-block-view.md), [§8](08-crosscutting-concepts.md) |
| [0005](../adr/0005-store-money-as-integer-paisa.md) | Store money as integer paisa in bigint columns | accepted | 2026-11-12 | [§8](08-crosscutting-concepts.md) |
| [0006](../adr/0006-publish-verified-multi-arch-docker-image.md) | Publish a verified multi-architecture database image to Docker Hub | accepted | 2026-11-11 | [§6](06-runtime-view.md), [§7](07-deployment-view.md) |

Dates of ADR-0002 to ADR-0006 come from the README version history. They are the earliest dated evidence in the repo. The original decision dates are unknown.

## Decisions not yet recorded
These choices are visible in the code but have no ADR. Add one when they change.

- The TypeORM naming strategy (`src/database/naming-strategy.ts`) is written in-house to avoid an extra npm package. The file comment says so.
- Demo data uses relative timestamps so the demo never looks old (`db/init/02_seed.sql`, README section 7.3).
