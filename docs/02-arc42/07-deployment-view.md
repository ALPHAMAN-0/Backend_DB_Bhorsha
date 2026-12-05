# 7. Deployment View

This section describes how the image is built, how it is run, which environment variables it reads and how a new version is released. The run layout is drawn in the [C4 deployment diagram](../03-c4-model/05-deployment.md).

## Build

The image is built from `db/Dockerfile`, with `db/` as the build context. `db/.dockerignore` excludes everything except `init/*.sql`, `scripts/*.sql`, `build-verify.sh` and the Dockerfile.

| Item | Value | Source |
|---|---|---|
| Base image | `postgres:16-alpine`, overridable with the build argument `PG_IMAGE` | `db/Dockerfile` |
| Build arguments | `VERSION` (default `dev`), `REVISION` (default `unknown`) | `db/Dockerfile`, `.github/workflows/publish-db-image.yml` |
| Labels | OCI title, description, version, revision, and `licenses=MIT` | `db/Dockerfile` |
| Platforms | `linux/amd64` and `linux/arm64` | `.github/workflows/publish-db-image.yml`, `README.md` section 3 |
| Stage 1 | Runs on the build machine's CPU. Runs `build-verify.sh`. | `db/Dockerfile` |
| Stage 2 | Copy-only. Cannot be built unless stage 1 passes. | `db/Dockerfile` |
| Password | Not in the image. Supplied at container start. | `db/Dockerfile`, `README.md` section 3 |

The local build command is `docker compose up -d --build`, which uses `docker-compose.yml`. The published build uses `docker buildx build` or the CI workflow.

## Run

The run layout (containers, volume, ports) is in the [C4 deployment diagram](../03-c4-model/05-deployment.md). The compose files:

| Compose file | Image | Adds pgAdmin | Typical user |
|---|---|---|---|
| `docker-compose.yml` | Built locally from `./db`, tag `bhorsha-db:dev` | Yes | Database developers |
| `docker-compose.hub.yml` | `DB_IMAGE`, default `siam001/bhorsha-db:2.0.0` | No | Frontend developers, testers and demo machines |
| `run-on-any-pc/docker-compose.yml` | `DB_IMAGE`, default `siam001/bhorsha-db:latest` | No | Teammates who only use the database |

Ports: the database is published on `DB_PORT` (default 5433, mapped to 5432 in the container) and pgAdmin on `PGADMIN_PORT` (default 5050, mapped to 80).

## Environment variables

Only names are listed. Values are set in a local `.env`, which is not committed. `.env.example` holds placeholders, and this document does not repeat any value.

| Variable | Used by | Default in repo | Purpose | Required |
|---|---|---|---|---|
| `POSTGRES_DB` | Compose, backend | `bhorsha` | Database name | Backend and Compose: default in Compose |
| `POSTGRES_USER` | Compose, backend | `bhorsha` | Database user | Backend: yes. Compose: default |
| `POSTGRES_PASSWORD` | Compose, backend | none, must be set | Password of the database user | Yes, for Compose and the backend |
| `DB_PORT` | Compose, backend | `5433` | Host port for the database | No |
| `DB_IMAGE` | Hub compose files | `siam001/bhorsha-db:2.0.0` or `:latest` (see above) | Image to run | No |
| `DB_HOST` | Backend | `localhost` | Database host for the backend | No |
| `DB_POOL_MAX` | Backend | `10` | Connection pool size | No |
| `DB_LOGGING` | Backend | `false` | When `true`, TypeORM logs all queries | No |
| `PGADMIN_PORT` | Compose | `5050` | Host port for pgAdmin | No |
| `PGADMIN_EMAIL` | Compose | a placeholder value | pgAdmin login name | No |
| `PGADMIN_PASSWORD` | Compose | a weak fallback value is set in `docker-compose.yml` (not copied here) | pgAdmin password | No, but see [§11](11-risks-and-technical-debt.md) R-02 |

Not in the image: `POSTGRES_PASSWORD` and `PGADMIN_PASSWORD`.

## Hosting

Not applicable: the repository has no cloud, server or hosting configuration. The database runs on the developer's machine, a demo machine or any host with Docker. `README.md` section 2 says the image runs on "any PC".

## Environments

Only the local and demo environments are visible in the repository. There is no preview or production environment in the code. Each environment runs the same image version, if the team pins it.

## Versioning and upgrades

| Change in `db/init/` | Next version | Example |
|---|---|---|
| Seed data only | patch | `2.0.1` |
| New tables or columns | minor | `2.1.0` |
| Renamed or removed items | major | `3.0.0` |

Teammates pin an exact version. After a version change, they run `docker compose down -v` once, because the init SQL runs only on an empty volume (`README.md` section 9).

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

CI secrets and variables used by the workflow are named `DOCKERHUB_USERNAME` (variable) and `DOCKERHUB_TOKEN` (secret). Their values are not in the repository.

A release tag must start with `db-v`. Tags named `vX.Y.Z` are labels only and do not start the workflow (`README.md` section 9).

## Related

- [Runtime view](06-runtime-view.md)
- [ADR-0006: publish verified multi-architecture image](../04-adr/0006-publish-verified-multi-arch-docker-image.md)
- [C4 deployment diagram](../03-c4-model/05-deployment.md)

**Evidence:** `db/Dockerfile`, `db/.dockerignore`, `docker-compose.yml`, `docker-compose.hub.yml`, `run-on-any-pc/docker-compose.yml`, `.env.example`, `run-on-any-pc/.env.example`, `.github/workflows/publish-db-image.yml`, `README.md` (sections 2, 3, 9).
