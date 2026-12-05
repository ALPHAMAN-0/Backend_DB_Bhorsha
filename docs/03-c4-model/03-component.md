# C4 Level 3: Components, Bhorsha Database and Data Access Library

This level zooms into the two containers that have internal structure: the PostgreSQL Database (its schema modules and integrity rules) and the Data Access Library (the TypeScript files). It is for developers who change the schema or the backend data access code.

The Data Volume, pgAdmin and the Image Build Pipeline have no component diagram: the Data Volume and pgAdmin are one-purpose containers, and the build pipeline is described in [arc42 §5](../02-arc42/05-building-block-view.md).

## PostgreSQL Database (schema)

The schema is one flat SQL file, grouped into seven modules by the table they own. The modules are a naming convention, not separate schemas.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    be["<b>Bhorsha Backend</b><br/>[External System]"]

    subgraph pgBoundary ["PostgreSQL Database [Container: PostgreSQL 16]"]
        ident["<b>Identity Module</b><br/>[Component: tables]<br/>users: accounts, roles and login state"]
        fleet["<b>Fleet Module</b><br/>[Component: tables]<br/>driver_profiles and vehicles"]
        pricing["<b>Pricing Module</b><br/>[Component: table]<br/>fare_rules with the legal ceiling"]
        trips["<b>Trips Module</b><br/>[Component: tables]<br/>rides, ride_passengers and ratings with their state machines"]
        sharing["<b>Sharing Module</b><br/>[Component: tables]<br/>route_offers and join_requests"]
        trust["<b>Trust Module</b><br/>[Component: tables]<br/>support_cases, strikes and appeals"]
        audit["<b>Audit Module</b><br/>[Component: table]<br/>audit_logs, append only"]
        rules["<b>Integrity Rules</b><br/>[Component: CHECK constraints, unique indexes, triggers]<br/>Refuse invalid seats, fares, state changes and edits"]
    end

    dev -->|"Checks the schema using<br/>[SQL]"| trips
    be -->|"Reads and writes using<br/>[SQL over TCP]"| trips
    ident -->|"Owns driver profiles in<br/>[foreign key]"| fleet
    fleet -->|"Drives rides and posts route offers in<br/>[foreign keys]"| trips
    fleet -->|"Posts route offers in<br/>[foreign keys]"| sharing
    sharing -->|"Creates seats in<br/>[foreign keys]"| trips
    trust -->|"Refers to rides and users in<br/>[foreign keys]"| trips
    pricing -->|"Supplies fare limits to<br/>[pricing_snapshot JSONB, CHECK]"| trips
    rules -->|"Enforces invariants on<br/>[CHECK, unique index, trigger]"| trips
    rules -->|"Refuses updates and deletes of<br/>[trigger]"| audit

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class be c4external
    class ident,fleet,pricing,trips,sharing,trust,audit,rules c4component
    style pgBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Identity Module | Component | Tables | `users`: accounts with one role, phone and email. Trigger keeps `updated_at` |
| Fleet Module | Component | Tables | `driver_profiles` (1:1 with `users`) and `vehicles` (soft-deleted with `deleted_at`) |
| Pricing Module | Component | Table | `fare_rules`: tariff per vehicle type, with a legal ceiling that a trigger freezes |
| Trips Module | Component | Tables | `rides` (state machine, `version`), `ride_passengers` (one seat per rider and ride, PIN, locked fare), `ratings` |
| Sharing Module | Component | Tables | `route_offers` (a driver's free seats on a route) and `join_requests` (a request that becomes a seat only after both sides agree) |
| Trust Module | Component | Tables | `support_cases`, `strikes` (issued from a case) and `appeals` (one per strike, separation of duties) |
| Audit Module | Component | Table | `audit_logs`: append-only, refuses keys named like secrets |
| Integrity Rules | Component | CHECK constraints, partial unique indexes, triggers | Enforce the invariants in every module. Names follow the `ck_`, `uq_`, `fk_`, `ix_` and `trg_` pattern |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Identity Module | Fleet Module | Owns driver profiles | `fk_driver_profiles_user` |
| Fleet Module | Trips Module | Drives rides and uses vehicles | Composite foreign key `(vehicle_id, driver_id, vehicle_type)` on `rides` |
| Fleet Module | Sharing Module | Posts route offers | `fk_route_offers_driver`, `fk_route_offers_vehicle` |
| Sharing Module | Trips Module | Creates seats (passengers) from accepted requests | `fk_ride_passengers_join_request` (one seat per request) |
| Trust Module | Trips Module | Refers to rides and users in cases | `fk_support_cases_ride`, `fk_strikes_user` |
| Pricing Module | Trips Module | Supplies fare limits to each seat and request | `pricing_snapshot` JSONB and `ck_ride_passengers_fare_within_ceiling` |
| Integrity Rules | Trips Module | Refuses invalid seats, states and edits | CHECK, unique index and trigger (SQL) |
| Integrity Rules | Audit Module | Refuses updates and deletes | `trg_audit_logs_append_only` |

**Evidence:** `db/init/01_schema.sql`, `db/scripts/verify.sql`, `db/scripts/constraint-tests.sql`, `README.md` (section 7).

## Data Access Library (src/)

The backend copies these files into its own NestJS project. The backend provides the parts that are not in this repository (`app.controller.js`, `app.service.js`, the package manifest).

```mermaid
flowchart TB
    be["<b>Bhorsha Backend</b><br/>[External System: NestJS]"]
    dev(["<b>Developer</b><br/>[Person]"])
    pg[("<b>PostgreSQL Database</b><br/>[Container: PostgreSQL 16]")]

    subgraph libBoundary ["Data Access Library [Container: TypeScript]"]
        ent["<b>Entities</b><br/>[Component: TypeORM entities]<br/>13 classes that mirror the tables"]
        cfg["<b>Connection Settings</b><br/>[Component: TypeORM options function]<br/>Builds the options from environment variables"]
        cli["<b>CLI Data Source</b><br/>[Component: TypeORM DataSource]<br/>Entry point for the TypeORM CLI"]
        mig["<b>Baseline Migration</b><br/>[Component: TypeORM migration]<br/>Runs the schema file on an empty database"]
        naming["<b>Naming Strategy</b><br/>[Component: TypeORM naming strategy]<br/>camelCase in TypeScript, snake_case in SQL"]
        cols["<b>Column Helpers</b><br/>[Component: TypeORM transformers]<br/>Paisa, geo and timestamp columns"]
        dbmod["<b>Database Module</b><br/>[Component: NestJS module]<br/>Registers TypeORM with retries"]
        health["<b>Health Controller</b><br/>[Component: NestJS controller]<br/>GET /health/db"]
    end

    be -->|"Imports the module from<br/>[NestJS import]"| dbmod
    dev -->|"Runs migrations with<br/>[TypeORM CLI]"| cli
    cli -->|"Uses the options from<br/>[import]"| cfg
    dbmod -->|"Uses the options from<br/>[import]"| cfg
    dbmod -->|"Registers the controller<br/>[NestJS module]"| health
    cfg -->|"Lists the entities from<br/>[import]"| ent
    cfg -->|"Uses the naming strategy from<br/>[import]"| naming
    cfg -->|"Lists the migration in<br/>[MIGRATIONS array]"| mig
    ent -->|"Uses the column types from<br/>[import]"| cols
    mig -->|"Runs the schema file through<br/>[SQL]"| pg
    health -->|"Counts users and rides with<br/>[SQL via DataSource]"| pg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class dev c4person
    class pg c4container
    class be c4external
    class ent,cfg,cli,mig,naming,cols,dbmod,health c4component
    style libBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entities | Component | TypeORM entities | 13 classes for the 13 tables, plus enums and the pricing snapshot type | `src/database/entities/` |
| Connection Settings | Component | TypeORM options function | Builds the options from `POSTGRES_*`, `DB_HOST`, `DB_PORT`, `DB_POOL_MAX`, `DB_LOGGING`. Sets `synchronize: false` | `src/database/typeorm.config.ts` |
| CLI Data Source | Component | TypeORM DataSource | Loads `.env` with Node's built-in loader and exports the DataSource for the CLI | `src/database/data-source.ts` |
| Baseline Migration | Component | TypeORM migration | Runs `db/init/01_schema.sql` on an empty database. Its `down()` drops all tables | `src/database/migrations/1794441600000-SchemaBaseline.ts` |
| Naming Strategy | Component | TypeORM naming strategy | Maps `lockedFarePaisa` to `locked_fare_paisa`. Written in-house to avoid an extra package | `src/database/naming-strategy.ts` |
| Column Helpers | Component | TypeORM transformers | `paisaTransformer` (bigint to number, refuses unsafe values), `numericTransformer`, `PaisaColumn`, `GeoColumn`, `TimestampColumn` | `src/database/columns.ts` |
| Database Module | Component | NestJS module | Registers TypeORM for the backend, with 5 retries 2 seconds apart | `src/database/database.module.ts` |
| Health Controller | Component | NestJS controller | `GET /health/db`: database name, latest migration and counts. No authentication in this repo | `src/database/db-health.controller.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Bhorsha Backend | Database Module | Imports the module | NestJS import |
| Developer | CLI Data Source | Runs migrations from the built `dist/` folder | TypeORM CLI |
| Connection Settings | Entities | Lists the entities | `ENTITIES` array in `src/database/entities/index.ts` |
| Connection Settings | Baseline Migration | Lists the migration | `MIGRATIONS` array (explicit list, not a file glob) |
| Baseline Migration | PostgreSQL Database | Runs the schema file | SQL, read from `db/init/01_schema.sql` relative to the working directory |
| Health Controller | PostgreSQL Database | Counts users, rides and live rides | SQL through the DataSource |

**Evidence:** `src/database/typeorm.config.ts`, `src/database/data-source.ts`, `src/database/database.module.ts`, `src/database/db-health.controller.ts`, `src/database/migrations/1794441600000-SchemaBaseline.ts`, `src/database/naming-strategy.ts`, `src/database/columns.ts`, `src/database/entities/index.ts`, `src/app.module.ts`.
