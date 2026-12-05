# Architecture (arc42)

This folder describes the Bhorsha database: its purpose, its schema and rules, how it is built and run, and its known risks. It follows the [arc42](https://arc42.org) template, one file per section. The database is one PostgreSQL 16 instance with 13 tables. Its rules live in the database, so invalid seats, fares and state changes are refused even when the backend has a bug. The image is built and tested from the SQL files in `db/`, and the NestJS backend, which lives in a separate repository, uses the TypeORM files in `src/`.

| # | Section | What it covers |
|---|---------|----------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, top quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [Solution strategy](04-solution-strategy.md) | Main technology and structure choices, linked to ADRs |
| 5 | [Building block view](05-building-block-view.md) | Repository blocks, schema modules, TypeScript groups |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: first start, image build, last seat, health check |
| 7 | [Deployment view](07-deployment-view.md) | Build, run options, environment variable names, release pipeline |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Keys, money, time, validation, errors, concurrency, security, logging |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks with suggested mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Requirements and their tests are in [the traceability matrix](../requirements/traceability-matrix.md). Decision records are in [the ADR index](../adr/README.md).
