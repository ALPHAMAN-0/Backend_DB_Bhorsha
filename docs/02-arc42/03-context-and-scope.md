# 3. Context and Scope

This section says who uses the database, which systems it talks to, and where its scope ends.

## Business context

Bhorsha is a ride-sharing app for Bangladesh. Riders book a bike, car or CNG. Drivers accept rides. A driver going the same way can share a car with other riders. Admins verify drivers and set fares. Support officers handle cases, strikes and appeals.

This repository covers only the data side of that system. It stores the state, enforces the rules and gives demo data.

| Actor / partner | What it sends to the database | What it gets back |
|---|---|---|
| Rider, driver, admin and support users (through the backend) | Requests that change rides, seats, fares, cases and strikes | Rows, or a refusal that the backend maps to an HTTP status |
| Bhorsha Backend | SQL statements through TypeORM | Rows, counts, and SQLSTATE codes for refused writes |
| Developer or tester | SQL checks, psql or GUI commands | The demo data and the check results |

## Technical context

| Interface | Protocol / format | Channel |
|---|---|---|
| Bhorsha Backend to the database | PostgreSQL protocol through TypeORM. Environment variables `DB_HOST`, `DB_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. | TCP, port 5432 inside the container, host port `DB_PORT` (default 5433) |
| Developer tools to the database | PostgreSQL protocol | The same host port |
| Docker Hub | `docker pull`, `docker push` | Public repository `siam001/bhorsha-db`, tags `2.0.0`, `2.0` and `latest` |
| GitHub Actions | Workflow `.github/workflows/publish-db-image.yml` | Build, verify, and push on `db-v` tags. Uses the repository variable `DOCKERHUB_USERNAME` and the secret `DOCKERHUB_TOKEN` (names only). |
| pgAdmin | Container `dpage/pgadmin4:9` on host port `PGADMIN_PORT` (default 5050) | Admin UI, optional. Pre-registered server in `pgadmin/servers.json`. |
| Frontend | None directly. The frontend goes through the backend. | None |

The context diagram is in [C4 Level 1: System context](../03-c4-model/01-system-context.md).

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
- The Bhorsha architecture document v3.1, cited in the SQL comments and the README. It is not in the repository.

## Related

- [Building blocks](05-building-block-view.md)
- [Deployment](07-deployment-view.md)
- [C4 Level 1: System context](../03-c4-model/01-system-context.md)

**Evidence:** `db/init/01_schema.sql` (header), `db/init/02_seed.sql`, `db/scripts/`, `src/database/`, `docker-compose.yml`, `docker-compose.hub.yml`, `pgadmin/servers.json`, `.github/workflows/publish-db-image.yml`, `README.md` (sections 5, 6 and 8).
