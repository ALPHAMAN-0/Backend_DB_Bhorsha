# 6. Runtime View

Four scenarios show how the parts work at run time. Scenario 3 describes the backend's seat transaction. It is shown here because the database rules exist to support it. The code that runs it is in the backend repository, not in this one.

## Scenario 1: first start of the container with an empty volume

The Postgres entrypoint runs the SQL files copied from `db/init/` (into the image's docker-entrypoint-initdb.d folder) only when the data folder is empty. The healthcheck turns green only after the load finishes, because Postgres listens on a socket only during init.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Compose as Docker Compose
    participant Container as bhorsha-db container
    participant Volume as pgdata volume
    participant Health as HEALTHCHECK

    User->>Compose: docker compose up -d
    Compose->>Container: start image with POSTGRES_PASSWORD from .env
    Container->>Volume: is the data folder empty
    alt empty volume
        Container->>Volume: create role bhorsha and database bhorsha
        Container->>Container: run 01_schema.sql
        Container->>Container: run 02_seed.sql
        Container->>Container: run 03_typeorm_baseline.sql
        Container->>Container: restart and listen on TCP 5432
    else volume has data
        Container->>Container: skip init and keep the data
    end
    loop every 5 seconds
        Health->>Container: pg_isready on 127.0.0.1
    end
    Health-->>Compose: healthy
    User->>Container: connect on host port 5433
```

Sources: `db/Dockerfile` (healthcheck and `CMD`), `docker-compose.yml`, `db/init/`.

## Scenario 2: building and verifying the image

This runs on a pull request that touches `db/**`, on a `db-v` tag, or locally with `docker build`. Stage 1 runs the tests on the build machine's own CPU. Stage 2 is copy-only and is built for each platform.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer or CI
    participant Docker as Docker build
    participant Stage1 as Stage verify
    participant Gate as build-verify.sh
    participant PG as throwaway PostgreSQL
    participant Stage2 as Stage final
    participant Hub as Docker Hub

    Dev->>Docker: build ./db for amd64 and arm64
    Docker->>Stage1: FROM postgres 16 alpine, copy init, scripts and gate
    Stage1->>Gate: run gate
    Gate->>PG: initdb and start on a socket
    Gate->>PG: load every init file in order
    Gate->>PG: run verify.sql, expect ALL CHECKS PASSED
    Gate->>PG: run constraint-tests.sql, expect 0 failed
    alt any SQL error or failed check
        Gate-->>Docker: exit 1, build stops
    else all checks pass
        Stage1-->>Stage2: marker file /tmp/verified
        Stage2->>Stage2: copy SQL into init and scripts folders
        alt pull request
            Docker-->>Dev: check passes, nothing pushed
        else db-v tag or manual run
            Stage2->>Hub: push image with tags
            Hub-->>Dev: tags 2.0.0, 2.0 and latest
        end
    end
```

Sources: `db/Dockerfile`, `db/build-verify.sh`, `.github/workflows/publish-db-image.yml`.

## Scenario 3: last seat taken by two riders (backend seat transaction)

The database refuses an oversell. The backend must follow the order in README section 11, rule 5. The sequence below shows the database side only. Names are generic.

```mermaid
sequenceDiagram
    autonumber
    participant A as Rider A request
    participant B as Rider B request
    participant API as Backend API
    participant DB as PostgreSQL

    A->>API: accept join request
    B->>API: accept join request
    API->>DB: BEGIN, lock route offer row
    API->>DB: lock rides rows in id order
    API->>DB: conditional update seats_free WHERE status and version match
    DB-->>API: one row updated, seats_free now 0
    API->>DB: insert ride_passengers row, mark request ACCEPTED
    API->>DB: COMMIT
    API-->>A: accepted
    API->>DB: BEGIN, lock rides row, conditional update of seats_free
    DB-->>API: check constraint ck_rides_seats_free refuses a negative value
    API->>DB: ROLLBACK
    API-->>B: 409 seat no longer available
```

Sources: `db/init/01_schema.sql` (`ck_rides_seats_free`, `uq_ride_passengers_one_live_seat_per_rider`, `trg_join_requests_status_transition`), `README.md` section 11, `db/scripts/constraint-tests.sql` (last-seat race test).

## Scenario 4: health check of the backend against the database

`GET /health/db` runs one SQL query. It returns the current database name, the newest migration name, and counts of users, rides and live rides. The controller has no authentication. Its own comment says to mark it public or remove it once the global guard is in place.

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Ctrl as DbHealthController
    participant DS as TypeORM DataSource
    participant PG as PostgreSQL

    Caller->>Ctrl: GET health db
    Ctrl->>DS: query one SELECT with sub-selects
    DS->>PG: run query
    PG-->>DS: database, latestMigration, users, rides, liveRides
    DS-->>Ctrl: row
    Ctrl-->>Caller: status ok plus the row
```

Sources: `src/database/db-health.controller.ts`, `src/database/database.module.ts`.

## Related
- [Deployment view](07-deployment-view.md)
- [Crosscutting concepts](08-crosscutting-concepts.md)
