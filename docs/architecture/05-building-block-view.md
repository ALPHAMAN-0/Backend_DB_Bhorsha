# 5. Building Block View

## Level 1: the repository

```mermaid
flowchart TB
    subgraph IMGSRC["db folder: built into the image"]
        INIT["db/init: schema, seed, baseline marker"]
        SCRIPTS["db/scripts: verify and constraint tests"]
        GATE["db/build-verify.sh: test gate"]
        DF["db/Dockerfile: two stages"]
    end

    subgraph SRC["src folder: copied into the backend"]
        ENT["src/database/entities: 13 entities and enums"]
        CFG["src/database/typeorm.config.ts: connection settings"]
        DS["src/database/data-source.ts: CLI entry point"]
        MIG["src/database/migrations: baseline migration"]
        MOD["src/database/database.module.ts and src/app.module.ts"]
        HEALTH["src/database/db-health.controller.ts: GET health db"]
        UTIL["naming-strategy.ts and columns.ts"]
    end

    subgraph RUN["run and publish files"]
        COMP["docker-compose.yml and docker-compose.hub.yml"]
        KIT["run-on-any-pc: compose file and example env"]
        PGA["pgadmin/servers.json"]
        CI[".github/workflows/publish-db-image.yml"]
    end

    DF -->|"stage 1 copies"| INIT
    DF -->|"stage 1 copies"| SCRIPTS
    DF -->|"stage 1 runs"| GATE
    GATE -->|"loads then tests"| INIT
    GATE -->|"runs"| SCRIPTS
    CFG -->|"entity list"| ENT
    CFG -->|"baseline list"| MIG
    MIG -->|"reads file at run time"| INIT
    DS -->|"uses"| CFG
    MOD -->|"uses"| CFG
    MOD -->|"registers"| HEALTH
    ENT -->|"uses"| UTIL
    COMP -->|"builds"| DF
    KIT -->|"pulls image from Docker Hub"| DF
    PGA -->|"registers server in pgAdmin"| COMP
    CI -->|"builds with"| DF
```

| Block | Responsibility | Source path |
|---|---|---|
| Schema | Tables, types, constraints, indexes and triggers. Single source of truth. | `db/init/01_schema.sql` |
| Seed | Demo accounts and a demo story with times relative to now. | `db/init/02_seed.sql` |
| Baseline marker | Records the baseline migration in `typeorm_migrations`. | `db/init/03_typeorm_baseline.sql` |
| Verification | Checks shape, pricing, seats, demo story and trust rules. | `db/scripts/verify.sql` |
| Constraint tests | 47 tests. Each refused or accepted operation runs in a rolled-back sub-transaction. | `db/scripts/constraint-tests.sql` |
| Test gate | Starts a throwaway PostgreSQL, loads the SQL and runs both test scripts. | `db/build-verify.sh` |
| Image recipe | Stage 1 tests. Stage 2 copies files into the published image. | `db/Dockerfile` |
| Build context filter | Lets only the SQL, the gate script and the Dockerfile reach the builder. | `db/.dockerignore` |
| Entities | 13 TypeORM classes that mirror the tables, plus enums and a pricing type. | `src/database/entities/` |
| Connection settings | One function that builds the TypeORM options from environment variables. | `src/database/typeorm.config.ts` |
| CLI entry | Loads `.env` and exports a DataSource for the TypeORM CLI. | `src/database/data-source.ts` |
| Baseline migration | Runs `01_schema.sql` through TypeORM. Its `down` drops all tables. | `src/database/migrations/1794441600000-SchemaBaseline.ts` |
| Naming | Maps camelCase in TypeScript to snake_case in SQL. | `src/database/naming-strategy.ts` |
| Column helpers | Paisa, geo and timestamp column types. | `src/database/columns.ts` |
| Database module | Registers TypeORM for Nest with retries. | `src/database/database.module.ts` |
| Health endpoint | `GET /health/db`: database name, latest migration, user and ride counts. | `src/database/db-health.controller.ts` |
| Compose for developers | Builds the image locally and adds pgAdmin. | `docker-compose.yml` |
| Compose for everyone | Pulls the pinned image from Docker Hub. | `docker-compose.hub.yml` |
| Team kit | Compose file with `latest` as default, and an example env file. | `run-on-any-pc/docker-compose.yml`, `run-on-any-pc/.env.example` |
| pgAdmin server | Pre-registers the database. | `pgadmin/servers.json` |
| CI | Builds and verifies on pull requests. Publishes on `db-v` tags. | `.github/workflows/publish-db-image.yml` |

## Level 2: the schema by module

The 13 tables follow the module grouping in `src/database/entities/index.ts`.

```mermaid
flowchart LR
    subgraph IDN["identity"]
        users["users"]
    end
    subgraph FLT["fleet"]
        dp["driver_profiles"]
        veh["vehicles"]
    end
    subgraph PRC["pricing"]
        fr["fare_rules"]
    end
    subgraph TRP["trips"]
        rides["rides"]
        rp["ride_passengers"]
        rat["ratings"]
    end
    subgraph SHR["sharing"]
        ro["route_offers"]
        jr["join_requests"]
    end
    subgraph TRS["trust"]
        sc["support_cases"]
        st["strikes"]
        ap["appeals"]
    end
    subgraph AUD["audit"]
        al["audit_logs"]
    end

    dp --> veh
    dp --> rides
    veh --> rides
    rides --> rp
    rides --> rat
    dp --> ro
    ro --> jr
    rides --> jr
    jr --> rp
    sc --> st
    st --> ap
    users --> dp
    users --> rp
    users --> sc
    users --> al
```

| Module | Tables | Triggers in `01_schema.sql` |
|---|---|---|
| identity | `users` | `trg_users_updated_at` |
| fleet | `driver_profiles`, `vehicles` | `trg_driver_profiles_updated_at`, `trg_vehicles_updated_at` |
| pricing | `fare_rules` | `trg_fare_rules_regulation_frozen`, `trg_fare_rules_updated_at` |
| trips | `rides`, `ride_passengers`, `ratings` | `trg_rides_status_transition`, `trg_rides_update_guards`, `trg_ride_passengers_status_transition`, plus updated_at triggers |
| sharing | `route_offers`, `join_requests` | `trg_join_requests_status_transition`, plus updated_at triggers |
| trust | `support_cases`, `strikes`, `appeals` | `trg_appeals_separation_of_duties`, plus updated_at triggers |
| audit | `audit_logs` | `trg_audit_logs_append_only` |

Source for the table: `db/init/01_schema.sql`. The diagram shows the main foreign keys only.

## Level 2: the TypeScript side

| Group | Files | Note |
|---|---|---|
| Entities | `src/database/entities/user.entity.ts`, `driver-profile.entity.ts`, `vehicle.entity.ts`, `fare-rule.entity.ts`, `ride.entity.ts`, `ride-passenger.entity.ts`, `route-offer.entity.ts`, `join-request.entity.ts`, `rating.entity.ts`, `support-case.entity.ts`, `strike.entity.ts`, `appeal.entity.ts`, `audit-log.entity.ts` | Each has a comment that names the module and the rule it relies on. |
| Shared types | `src/database/entities/enums.ts`, `src/database/entities/pricing-snapshot.ts`, `src/database/entities/index.ts` | `index.ts` exports the `ENTITIES` list. |

## Related
- [Runtime view](06-runtime-view.md)
- [Deployment view](07-deployment-view.md)
