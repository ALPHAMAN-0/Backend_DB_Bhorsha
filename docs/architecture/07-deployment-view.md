# 7. Deployment View

## Build

The image is built from `db/Dockerfile`, with `db/` as the build context. `db/.dockerignore` excludes everything except `init/*.sql`, `scripts/*.sql`, `build-verify.sh` and the Dockerfile.

| Item | Value | Source |
|---|---|---|
| Base image | `postgres:16-alpine`, overridable with the build argument `PG_IMAGE` | `db/Dockerfile` |
| Build arguments | `VERSION` (default `dev`), `REVISION` (default `unknown`) | `db/Dockerfile`, `.github/workflows/publish-db-image.yml` |
| Labels | OCI title, description, version, revision, and `licenses=MIT` | `db/Dockerfile` |
| Platforms | `linux/amd64` and `linux/arm64` | `.github/workflows/publish-db-image.yml`, README section 3 |
| Stage 1 | Runs on the build machine's CPU. Runs `build-verify.sh`. | `db/Dockerfile` |
| Stage 2 | Copy-only. Cannot be built unless stage 1 passes. | `db/Dockerfile` |
| Password | Not in the image. Supplied at container start. | `db/Dockerfile`, README section 3.3 |

The local build command is `docker compose up -d --build`, which uses `docker-compose.yml`. The published build uses `docker buildx build` or the CI workflow.

## Run

```mermaid
flowchart TB
    subgraph HOST["Developer machine or demo machine"]
        P1["host port 5433"]
        P2["host port 5050"]
    end

    subgraph COMPOSE["Docker Compose project bhorsha"]
        DBC["container bhorsha-db"]
        PGA["container bhorsha-pgadmin"]
        VOL1[("volume pgdata")]
        VOL2[("volume pgadmin-data")]
        CFG["pgadmin/servers.json mounted read only"]
    end

    P1 -->|"port 5432 inside"| DBC
    P2 -->|"port 80 inside"| PGA
    DBC --- VOL1
    PGA --- VOL2
    CFG --> PGA
    PGA -->|"depends on healthy db"| DBC
```

pgAdmin is only in `docker-compose.yml` (the build compose file). `docker-compose.hub.yml` and `run-on-any-pc/docker-compose.yml` run only the database.

| Compose file | Image | Adds pgAdmin | Typical user |
|---|---|---|---|
| `docker-compose.yml` | Built locally from `./db`, tag `bhorsha-db:dev` | Yes | Database developers |
| `docker-compose.hub.yml` | `DB_IMAGE`, default `siam001/bhorsha-db:2.0.0` | No | Frontend, testers and the viva machine |
| `run-on-any-pc/docker-compose.yml` | `DB_IMAGE`, default `siam001/bhorsha-db:latest` | No | Teammates who only use the database |

## Environment variables

Only names are listed. Values are set in a local `.env`, which is not committed. `.env.example` holds placeholders.

| Variable | Used by | Default in repo | Purpose |
|---|---|---|---|
| `POSTGRES_DB` | Compose, backend | `bhorsha` | Database name |
| `POSTGRES_USER` | Compose, backend | `bhorsha` | Database user |
| `POSTGRES_PASSWORD` | Compose (required), backend (required) | none, must be set | Password of the database user |
| `DB_PORT` | Compose | `5433` | Host port for the database |
| `DB_IMAGE` | Hub compose files | `siam001/bhorsha-db:2.0.0` or `latest` (see above) | Image to run |
| `DB_HOST` | Backend | `localhost` | Database host for the backend |
| `DB_POOL_MAX` | Backend | `10` | Connection pool size |
| `DB_LOGGING` | Backend | `false` | When `true`, TypeORM logs all queries |
| `PGADMIN_PORT` | Compose | `5050` | Host port for pgAdmin |
| `PGADMIN_EMAIL` | Compose | placeholder address | pgAdmin login name |
| `PGADMIN_PASSWORD` | Compose | a weak fallback is set in the compose file (value not copied here) | pgAdmin password |

Not in the image: `POSTGRES_PASSWORD`, `PGADMIN_PASSWORD`.

## Hosting

Not applicable: the repository has no cloud, server or hosting configuration. The database runs on the developer's machine, a demo machine or any host with Docker. README section 2 says the image runs on "any PC".

## Versioning and upgrades

| Change in `db/init/` | Next version | Example |
|---|---|---|
| Seed data only | patch | `2.0.1` |
| New tables or columns | minor | `2.1.0` |
| Renamed or removed items | major | `3.0.0` |

Teammates pin an exact version. After a version change, they run `docker compose down -v` once, because the init SQL runs only on an empty volume (README section 9).

## Release pipeline

```mermaid
flowchart LR
    PR["pull request touching db"] --> BUILD["build and verify both platforms"]
    TAG["push tag db-v with a version"] --> BUILD
    MAN["manual run"] --> BUILD
    BUILD -->|"tests fail"| STOP["job fails, nothing pushed"]
    BUILD -->|"pull request"| CHECK["check passes, nothing pushed"]
    BUILD -->|"db-v tag"| PUSHV["push version, minor and latest tags"]
    BUILD -->|"manual run"| PUSHS["push sha-commit tag"]
```

CI secrets and variables used by the workflow are named `DOCKERHUB_USERNAME` (variable) and `DOCKERHUB_TOKEN` (secret). Their values are not in the repo.

## Related
- [Runtime view](06-runtime-view.md)
- [ADR-0006: publish verified multi-architecture image](../adr/0006-publish-verified-multi-arch-docker-image.md)
