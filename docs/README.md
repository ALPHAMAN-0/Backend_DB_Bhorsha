# Bhorsha database: documentation

The database of Bhorsha, a ride-sharing app for Bangladesh (bike, car and CNG rides, with shared rides). This repository holds the PostgreSQL 16 schema, its business rules, the demo data and the scripts that build the Docker image `siam001/bhorsha-db` from them. The NestJS backend and the frontend are in other repositories. For setup steps, see the [repository README](../README.md).

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the schema, the image or the TypeORM files | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 deployment](03-c4-model/05-deployment.md) |

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `25230e0` | Whole repository. Migrated from the 2026-12-05 layout: arc42, ADRs and RTM moved into the numbered folders, and the C4 model and Docs as Code pages added. |
