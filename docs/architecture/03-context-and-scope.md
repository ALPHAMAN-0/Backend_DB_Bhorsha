# 3. Context and Scope

## Business context
Bhorsha is a ride-sharing app for Bangladesh. Riders book a bike, car or CNG. Drivers accept rides. A driver going the same way can share a car with other riders. Admins verify drivers and set fares. Support officers handle cases, strikes and appeals.

This repository covers only the data side of that system. It stores the state, enforces the rules and gives demo data.

## Scope

**In this repository:**
- PostgreSQL schema, rules, triggers and indexes (`db/init/01_schema.sql`).
- Demo seed data (`db/init/02_seed.sql`).
- Verification scripts that run in the build (`db/scripts/verify.sql`, `db/scripts/constraint-tests.sql`).
- Docker image build, CI workflow and Docker Compose files.
- TypeORM entities, naming strategy, baseline migration and `GET /health/db` controller in `src/`. These files are meant to be copied into the backend.

**Not in this repository:**
- The NestJS backend (REST API, authentication, seat transaction code, expiry jobs). It is the external system Bhorsha_Backend.
- The frontend. It is the external system Bhorsha_Frontend.
- The Bhorsha architecture document v3.1, cited in the SQL comments and the README. It is not in the repo.

## Context diagram

```mermaid
flowchart LR
    subgraph EXT_FE["External system: Bhorsha_Frontend (separate repo)"]
        FE["Web or mobile client"]
    end

    subgraph EXT_BE["External system: Bhorsha_Backend (separate repo)"]
        BE["NestJS API using TypeORM"]
    end

    subgraph THIS["This repository: Backend_DB_Bhorsha"]
        DB[("PostgreSQL 16 with 13 tables")]
        IMG["Docker image siam001/bhorsha-db"]
    end

    HUB[("Docker Hub")]
    GHA["GitHub Actions workflow"]
    TOOLS["Developer tools: psql, pgAdmin, DBeaver"]

    FE -->|"HTTP requests"| BE
    BE -->|"TCP port 5432 or host port 5433"| DB
    IMG -->|"runs as container"| DB
    GHA -->|"build and verify on pull requests, push on db-v tags"| HUB
    HUB -->|"docker pull"| IMG
    TOOLS -->|"SQL connection"| DB
```

## Technical context

| Partner | Channel | Direction | Notes |
|---|---|---|---|
| Bhorsha_Backend | PostgreSQL protocol through TypeORM. Environment variables `DB_HOST`, `DB_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. | Backend to database | The backend reads the same `.env` as Docker Compose (see [§7](07-deployment-view.md)). |
| Bhorsha_Frontend | Not direct. Goes through the backend. | None | Frontend developers run a local database from the published image (header comment of `docker-compose.hub.yml`). |
| Docker Hub | `docker pull`, `docker push` | Publish and consume | Public repository `siam001/bhorsha-db`. Tags `2.0.0`, `2.0` and `latest`. |
| GitHub Actions | Workflow `.github/workflows/publish-db-image.yml` | Build, verify, publish | Uses repository variable `DOCKERHUB_USERNAME` and secret `DOCKERHUB_TOKEN` (names only). |
| pgAdmin | Container `dpage/pgadmin4:9` on port 5050 | Admin UI, optional | Pre-registered server in `pgadmin/servers.json`. |
| Mobile and web apps | None | None | Not in this repository. |

## Related
- [Building blocks](05-building-block-view.md)
- [Deployment](07-deployment-view.md)
