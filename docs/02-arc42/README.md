# 2. arc42: the architecture

This folder describes the Bhorsha database: its purpose, its schema and rules, how it is built and run, and its known risks. It follows the [arc42](https://arc42.org) template, one file per section. The database is one PostgreSQL 16 instance with 13 tables. Its rules live in the database, so invalid seats, fares and state changes are refused even when the backend has a bug. The image is built and tested from the SQL files in `db/`, and the NestJS backend, which lives in a separate repository, uses the TypeORM files in `src/`.

The diagrams are in the [C4 model](../03-c4-model/README.md). The decisions are in the [ADR index](../04-adr/README.md). The requirements are in the [RTM](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, the features, five quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical limits (PostgreSQL 16, paisa, UTC), organisational rules and naming conventions |
| 3 | [Context and scope](03-context-and-scope.md) | The backend and tools that reach the database, Docker Hub and CI, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | One database, rules in the database, plain SQL schema, paisa, verified image, conditional updates |
| 5 | [Building block view](05-building-block-view.md) | The repository's blocks, the schema modules and the TypeScript groups |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: first start, image build, the last seat, and the health check |
| 7 | [Deployment view](07-deployment-view.md) | Build, the run options, environment variable names and the release pipeline |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Keys, money, time, validation, errors, concurrency, security, logging and testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all ADRs with links |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and six quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks and debt found in the repository, with suggested mitigations |
| 12 | [Glossary](12-glossary.md) | Domain, role and technical terms |

## Quick tour

For a 10-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md), then [C4 Level 2](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `db/init/01_schema.sql`, `src/database/`, `db/Dockerfile`.
