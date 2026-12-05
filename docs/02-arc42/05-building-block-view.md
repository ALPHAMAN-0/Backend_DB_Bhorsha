# 5. Building Block View

This section shows the parts of the repository and how they fit together. The container and component diagrams are in the C4 model.

## Level 1: the repository (whitebox)

The repository has three groups: the `db/` folder that goes into the image, the `src/` folder that the backend copies, and the run and publish files. The containers are drawn in [C4 Level 2](../03-c4-model/02-container.md) and the parts of the data access library in [C4 Level 3](../03-c4-model/03-component.md).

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
| Constraint tests | 47 tests (37 refused operations, 10 allowed ones). Each runs in a sub-transaction that is rolled back. | `db/scripts/constraint-tests.sql` |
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

The 13 tables follow the module grouping in `src/database/entities/index.ts`. The diagram is in [C4 Level 3](../03-c4-model/03-component.md#postgresql-database-schema).

| Module | Tables | Triggers and checks in `01_schema.sql` |
|---|---|---|
| identity | `users` | `trg_users_updated_at`, `ck_users_phone_format`, `uq_users_phone` |
| fleet | `driver_profiles`, `vehicles` | `trg_driver_profiles_updated_at`, `trg_vehicles_updated_at`, `uq_vehicles_reg_no_active` (partial index) |
| pricing | `fare_rules` | `trg_fare_rules_regulation_frozen`, `trg_fare_rules_updated_at`, `ck_fare_rules_within_ceiling` |
| trips | `rides`, `ride_passengers`, `ratings` | `trg_rides_status_transition`, `trg_rides_update_guards`, `trg_ride_passengers_status_transition`, `uq_rides_one_active_per_driver`, `uq_ride_passengers_one_live_seat_per_rider`, plus updated_at triggers |
| sharing | `route_offers`, `join_requests` | `trg_join_requests_status_transition`, `ck_join_requests_fare_within_ceiling`, plus updated_at triggers |
| trust | `support_cases`, `strikes`, `appeals` | `trg_appeals_separation_of_duties`, `uq_strikes_case_user_live` (partial index), plus updated_at triggers |
| audit | `audit_logs` | `trg_audit_logs_append_only`, `ck_audit_logs_no_secrets` |

The main foreign keys are: driver profile to user (1:1), vehicle to driver, ride to driver and vehicle (a composite key), ride passenger to ride and user, join request to ride or route offer, strike to support case and user, appeal to strike. Every foreign key uses `ON DELETE RESTRICT`.

Source for the table: `db/init/01_schema.sql`.

## Level 2: the TypeScript side

| Group | Files | Note |
|---|---|---|
| Entities | `src/database/entities/user.entity.ts`, `driver-profile.entity.ts`, `vehicle.entity.ts`, `fare-rule.entity.ts`, `ride.entity.ts`, `ride-passenger.entity.ts`, `route-offer.entity.ts`, `join-request.entity.ts`, `rating.entity.ts`, `support-case.entity.ts`, `strike.entity.ts`, `appeal.entity.ts`, `audit-log.entity.ts` | Each has a comment that names the module and the rule it relies on. |
| Shared types | `src/database/entities/enums.ts`, `src/database/entities/pricing-snapshot.ts`, `src/database/entities/index.ts` | `index.ts` exports the `ENTITIES` list. |

## Important interfaces

- **SQL to the backend:** the TypeORM connection, configured by the environment variables listed in [§7](07-deployment-view.md#environment-variables).
- **Constraint names to the API:** a refused write is reported with its SQLSTATE and constraint name. The backend maps them to HTTP statuses ([§8](08-crosscutting-concepts.md#error-handling-and-api-mapping)).
- **Schema to the backend migration:** the baseline migration reads `db/init/01_schema.sql` at run time, relative to the working directory.

**Evidence:** `db/init/01_schema.sql`, `db/scripts/constraint-tests.sql`, `db/build-verify.sh`, `db/Dockerfile`, `src/database/entities/index.ts`, `src/database/typeorm.config.ts`, `src/database/migrations/1794441600000-SchemaBaseline.ts`, `docker-compose.yml`.
