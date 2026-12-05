# C4 Level 1: System Context, Bhorsha Database

This diagram shows the database as one box, the developer who runs it, the backend that uses it, and the external services that build and distribute its image. It is for everyone who needs to know what the database connects to.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Runs the database locally and checks it with SQL tools"])
    db["<b>Bhorsha Database</b><br/>[Software System]<br/>Stores the ride-sharing state and enforces its business rules"]
    be["<b>Bhorsha Backend</b><br/>[External System: NestJS API, separate repository]<br/>Reads and writes the data through TypeORM"]
    tools["<b>Database Client Tools</b><br/>[External System: psql, pgAdmin, DBeaver]<br/>Run SQL and inspect the data"]
    hub["<b>Docker Hub</b><br/>[External System: container registry]<br/>Serves the published image"]
    gha["<b>GitHub Actions</b><br/>[External System: CI service]<br/>Builds, verifies and publishes the image"]

    dev -->|"Starts and resets the database using<br/>[Docker Compose]"| db
    dev -->|"Checks the data using<br/>[SQL over TCP]"| tools
    tools -->|"Runs SQL against<br/>[PostgreSQL protocol, port 5433 on the host]"| db
    be -->|"Reads and writes data using<br/>[SQL over TCP, PostgreSQL protocol]"| db
    gha -->|"Builds, tests and pushes the image to<br/>[Docker registry API]"| hub
    hub -->|"Provides the image that starts the database using<br/>[docker pull over HTTPS]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class db c4system
    class be,tools,hub,gha c4external
```

Legend: see the [C4 README](README.md). The frontend is not shown: it reaches the data only through the backend (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Not applicable | Starts the database, runs the SQL checks and reads the schema |
| Bhorsha Database | Software system | PostgreSQL 16 | Stores the state of rides, users, fares and trust cases, and refuses invalid writes |
| Bhorsha Backend | External system | NestJS, TypeORM (separate repository) | The API. It owns authentication, the seat transaction and the expiry jobs (inferred from the README and the repo scope) |
| Database Client Tools | External system | psql, pgAdmin, DBeaver | Run SQL and show the data |
| Docker Hub | External system | Container registry | Stores the image `siam001/bhorsha-db` with tags for each version |
| GitHub Actions | External system | Workflow `publish-db-image.yml` | Runs the build gate on pull requests and publishes on `db-v` tags |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Bhorsha Database | Starts and resets the database | Docker Compose (`docker compose up`, `down -v`) |
| Developer | Database Client Tools | Checks the data | Local application |
| Database Client Tools | Bhorsha Database | Runs SQL | PostgreSQL protocol over TCP, host port `DB_PORT` (default 5433) |
| Bhorsha Backend | Bhorsha Database | Reads and writes data | PostgreSQL protocol over TCP, env `DB_HOST`, `DB_PORT` |
| GitHub Actions | Docker Hub | Builds, verifies and pushes the image | Docker registry API, `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (names only) |
| Docker Hub | Bhorsha Database | Provides the image | `docker pull` over HTTPS |

**Evidence:** `docker-compose.yml`, `docker-compose.hub.yml`, `run-on-any-pc/docker-compose.yml`, `src/database/typeorm.config.ts`, `.github/workflows/publish-db-image.yml`, `README.md` (sections 2 and 3).
