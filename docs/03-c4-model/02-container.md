# C4 Level 2: Containers, Bhorsha Database

This diagram zooms into the Bhorsha Database box. It shows the runnable parts and the data store, the build pipeline that makes the image, and how the backend and the tools reach them. It is for technical people who run, build or change the system.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    gha["<b>GitHub Actions</b><br/>[External System: CI service]"]
    be["<b>Bhorsha Backend</b><br/>[External System: NestJS API]"]
    tools["<b>Database Client Tools</b><br/>[External System: psql, DBeaver]"]
    hub["<b>Docker Hub</b><br/>[External System: container registry]"]

    subgraph boundary ["Bhorsha Database [Software System]"]
        pg[("<b>PostgreSQL Database</b><br/>[Container: PostgreSQL 16, image bhorsha-db]<br/>Holds the schema, rules, triggers and demo data")]
        vol[("<b>Data Volume</b><br/>[Container: Docker volume pgdata]<br/>Keeps the database files between restarts")]
        pga["<b>pgAdmin</b><br/>[Container: pgAdmin 4]<br/>Web admin UI, in the build compose file only"]
        build["<b>Image Build Pipeline</b><br/>[Container: Docker BuildKit, build-verify.sh]<br/>Loads the SQL, runs the tests and builds the image"]
        lib["<b>Data Access Library</b><br/>[Container: TypeScript with NestJS and TypeORM]<br/>Entities, connection settings and baseline migration for the backend"]
    end

    dev -->|"Runs SQL using<br/>[psql or GUI client, TCP 5433]"| pg
    dev -->|"Administers the server using<br/>[HTTP, port 5050]"| pga
    tools -->|"Runs SQL using<br/>[PostgreSQL protocol]"| pg
    pga -->|"Connects to and manages the server using<br/>[PostgreSQL protocol]"| pg
    pg -->|"Writes the database files to<br/>[filesystem mount]"| vol
    be -->|"Reads and writes data using<br/>[SQL over TCP]"| pg
    lib -->|"Is copied into the backend and used by<br/>[TypeScript import]"| be
    build -->|"Pushes the verified image to<br/>[Docker registry API]"| hub
    gha -->|"Runs the build of<br/>[workflow file]"| build
    hub -->|"Provides the image that runs as<br/>[docker pull]"| pg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class pg,vol,pga,build,lib c4container
    class be,tools,gha,hub c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

Legend: see the [C4 README](README.md). The data access library is not run on its own: the backend copies its files and runs them. Its internal parts are in [Level 3](03-component.md).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| PostgreSQL Database | Container | PostgreSQL 16 (`postgres:16-alpine`), image `bhorsha-db` | Runs the 13-table schema, the rules and the demo data after the first start |
| Data Volume | Data store | Docker named volume `pgdata` | Holds the database files. Removed by `docker compose down -v` |
| pgAdmin | Container | `dpage/pgadmin4:9` | Web UI to manage the server. Pre-registered from `pgadmin/servers.json`. Not in the Hub compose files |
| Image Build Pipeline | Container | Docker BuildKit, `db/Dockerfile`, `db/build-verify.sh` | Stage 1 runs the gate. Stage 2 copies the SQL into the image. Multi-arch push |
| Data Access Library | Container | TypeScript, NestJS, TypeORM | Entities, connection settings, naming strategy, baseline migration and the `GET /health/db` endpoint, copied into the backend |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | PostgreSQL Database | Runs SQL checks | psql or a GUI client, TCP host port `DB_PORT` (default 5433) |
| Developer | pgAdmin | Administers the server | HTTP, host port `PGADMIN_PORT` (default 5050) |
| pgAdmin | PostgreSQL Database | Manages the server | PostgreSQL protocol, server definition in `pgadmin/servers.json` |
| PostgreSQL Database | Data Volume | Stores database files | Filesystem mount at `/var/lib/postgresql/data` |
| Bhorsha Backend | PostgreSQL Database | Reads and writes data | SQL over TCP, `DB_HOST`, `DB_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` (names only) |
| Data Access Library | Bhorsha Backend | Is copied into the backend | File copy (`src/` into the NestJS project), per `README.md` section 8 |
| Image Build Pipeline | Docker Hub | Publishes the image for two platforms | Docker registry API, tags `2.0.0`, `2.0` and `latest` (on `db-v` tags) |
| GitHub Actions | Image Build Pipeline | Runs the build | Workflow `.github/workflows/publish-db-image.yml` |
| Docker Hub | PostgreSQL Database | Provides the image that runs the container | `docker pull`, default `DB_IMAGE` in the Hub compose files |

## Why these containers

- The schema and the rules run inside PostgreSQL, not in the backend, so that a backend bug cannot break a rule ([ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md)).
- The data volume is separate from the image, so the image can be replaced without losing data (and `down -v` deletes it on purpose).
- The build pipeline is a container of its own, so a broken schema fails before anything is pushed ([ADR-0006](../04-adr/0006-publish-verified-multi-arch-docker-image.md)).

**Evidence:** `docker-compose.yml`, `docker-compose.hub.yml`, `run-on-any-pc/docker-compose.yml`, `db/Dockerfile`, `db/build-verify.sh`, `pgadmin/servers.json`, `src/database/database.module.ts`, `.github/workflows/publish-db-image.yml`.
