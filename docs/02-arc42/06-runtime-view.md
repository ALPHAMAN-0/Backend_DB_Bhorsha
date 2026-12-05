# 6. Runtime View

This section shows how the parts work at run time in four scenarios. Scenario 3 describes the backend's seat transaction. It is shown here because the database rules exist to support it. The code that runs it is in the backend repository, not in this one.

## Scenario 1: first start of the container with an empty volume

The Postgres entrypoint runs the SQL files copied from `db/init/` (into the image's `docker-entrypoint-initdb.d` folder) only when the data folder is empty. The healthcheck turns green only after the load finishes, because Postgres listens on a socket only during init.

```mermaid
sequenceDiagram
    autonumber
    actor Developer
    participant Compose as Docker Compose
    participant DB as PostgreSQL Database
    participant Vol as Data Volume
    participant Health as HEALTHCHECK

    Developer->>Compose: docker compose up -d
    Compose->>DB: start image with POSTGRES_PASSWORD from .env
    DB->>Vol: is the data folder empty
    alt empty volume
        DB->>Vol: create role bhorsha and database bhorsha
        DB->>DB: run 01_schema.sql
        DB->>DB: run 02_seed.sql
        DB->>DB: run 03_typeorm_baseline.sql
        DB->>DB: restart and listen on TCP 5432
    else volume has data
        DB->>DB: skip init and keep the data
    end
    loop every 5 seconds
        Health->>DB: pg_isready on 127.0.0.1
    end
    Health-->>Compose: healthy
    Developer->>DB: connect on host port 5433
```

Sources: `db/Dockerfile` (healthcheck and `CMD`), `docker-compose.yml`, `db/init/`.

## Scenario 2: building and verifying the image

This runs on a pull request that touches `db/**`, on a `db-v` tag, or locally with `docker build`. Stage 1 runs the tests on the build machine's own CPU. Stage 2 is copy-only and is built for each platform.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer or GitHub Actions
    participant Pipe as Image Build Pipeline
    participant PG as throwaway PostgreSQL
    participant Stage2 as Stage final
    participant Hub as Docker Hub

    Dev->>Pipe: build ./db for amd64 and arm64
    Pipe->>PG: FROM postgres 16 alpine, copy init, scripts and gate
    Pipe->>PG: initdb and start on a socket
    Pipe->>PG: load every init file in order
    Pipe->>PG: run verify.sql, expect ALL CHECKS PASSED
    Pipe->>PG: run constraint-tests.sql, expect 0 failed
    alt any SQL error or failed check
        Pipe-->>Dev: exit 1, build stops
    else all checks pass
        Pipe-->>Stage2: marker file /tmp/verified
        Stage2->>Stage2: copy SQL into init and scripts folders
        alt pull request
            Pipe-->>Dev: check passes, nothing pushed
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
    participant API as Bhorsha Backend
    participant DB as PostgreSQL Database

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

Sources: `db/init/01_schema.sql` (`ck_rides_seats_free`, `uq_ride_passengers_one_live_seat_per_rider`, `trg_join_requests_status_transition`), `README.md` section 11, `db/scripts/constraint-tests.sql` (the last-seat and accept race tests). The design decision is in [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md).

## Scenario 4: health check of the backend against the database

`GET /health/db` runs one SQL query. It returns the current database name, the newest migration name, and counts of users, rides and live rides. The controller has no authentication. Its own comment says to mark it public or remove it once the global guard is in place.

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Ctrl as Health Controller
    participant DS as TypeORM DataSource
    participant DB as PostgreSQL Database

    Caller->>Ctrl: GET health db
    Ctrl->>DS: query one SELECT with sub-selects
    DS->>DB: run query
    DB-->>DS: database, latestMigration, users, rides, liveRides
    DS-->>Ctrl: row
    Ctrl-->>Caller: status ok plus the row
```

Sources: `src/database/db-health.controller.ts`, `src/database/database.module.ts`.

**Evidence:** `db/Dockerfile`, `db/build-verify.sh`, `docker-compose.yml`, `.github/workflows/publish-db-image.yml`, `db/init/01_schema.sql`, `db/scripts/constraint-tests.sql`, `src/database/db-health.controller.ts`, `README.md` (section 11).
