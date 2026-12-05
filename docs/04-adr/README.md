# Architecture Decision Records

This folder records the significant technical decisions of the Bhorsha database in the [MADR](https://adr.github.io/madr/) format (version 4.0): one file per decision, numbered, never deleted. Each accepted decision is kept as written. A later decision supersedes it with a new ADR. The blank template is [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-postgresql-16-as-the-single-database.md) | Use PostgreSQL 16 as the single database | accepted | 2026-11-13 |
| [0003](0003-enforce-business-rules-in-the-database.md) | Enforce business rules in the database | accepted | 2026-11-13 |
| [0004](0004-schema-as-plain-sql-with-typeorm-baseline.md) | Keep the schema as plain SQL, shared by the Docker image and a TypeORM baseline migration | accepted | 2026-11-13 |
| [0005](0005-store-money-as-integer-paisa.md) | Store money as integer paisa in bigint columns | accepted | 2026-11-13 |
| [0006](0006-publish-verified-multi-arch-docker-image.md) | Publish a verified multi-architecture database image to Docker Hub | accepted | 2026-11-13 |
| [0007](0007-use-conditional-updates-for-concurrency-control.md) | Use conditional updates and a version column for concurrency control | accepted | 2026-11-13 |

The dates are the earliest git evidence in this repository. The first commit of the repository is dated 2026-11-13, so the original decision dates of ADR-0002 to ADR-0007 are not known. ADR-0001 is dated with the commit that first recorded it.

The index is also linked from [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` while it is drafted.
3. Set `status: accepted` in the same commit (or pull request) as the code change, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
