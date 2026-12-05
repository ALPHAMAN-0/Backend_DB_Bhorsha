# 12. Glossary

This section defines the domain terms, the roles and the technical terms used in the code and in these docs. Terms are sorted alphabetically within each table.

## Domain terms

| Term | Meaning in this repository |
|---|---|
| Appeal | A rider's or driver's request to overturn a strike. One per strike. Decided by an officer who did not issue the strike. |
| Bhorsha | The ride-sharing system. This repository is its database. |
| Ceiling | The legal maximum fare for a vehicle type, as a base amount plus a per-km amount. Frozen in `fare_rules`. |
| Fare rule | The tariff for one vehicle type: base fare, per-km fare, base distance, ceiling and shared discount. |
| Join request | A proposal to share a seat. A rider asks to join, or a driver invites a waiting rider. It becomes a seat only after both sides agree. |
| Legal fare guard | The set of checks that keep every fare at or below the ceiling. |
| Paisa | The smallest unit. 1 taka (Tk) equals 100 paisa. All money is stored in paisa. |
| PIN | A four-digit code shown to one rider. The driver types it at pickup. |
| Ride | One vehicle trip, from request to completion or cancellation. |
| Ride passenger | One rider's seat on one ride, with its own fare, PIN and state. |
| Route offer | A driver's "going this way" offer. It publishes free seats on the rest of a route until it expires. |
| Seat transaction | The backend steps that turn an accepted join request into a seat. The database rules protect it. |
| Shared ride | A car ride with more than one rider. Bikes are never shared. |
| Strike | A penalty for a rider or driver, issued from a support case. It has an expiry time (`expires_at`). The length of that time is not stated in the repository. |
| Support case | A complaint about an overcharge, a safety issue, a conduct issue or another matter. |
| Suspension | A time limit on a user, stored in `suspended_until`. |
| Vehicle type | One of BIKE, CAR or CNG. |

## Roles

| Term | Meaning |
|---|---|
| ADMIN | Verifies drivers and edits fare rules. |
| DRIVER | Drives a vehicle. Accepts rides and publishes route offers. |
| RIDER | A passenger. Books rides and requests to join shared rides. |
| SUPPORT | Works support cases, issues strikes and decides appeals. |

## Technical terms

| Term | Meaning |
|---|---|
| ACID | Atomicity, consistency, isolation, durability: the transaction guarantees of PostgreSQL. |
| ADR | Architecture decision record. See the [ADR index](../04-adr/README.md). |
| arc42 | A template for architecture documentation with twelve sections. See [arc42.org](https://arc42.org). |
| Baseline migration | The TypeORM migration `SchemaBaseline1794441600000`. It runs `01_schema.sql` on an empty database. |
| Build gate | The test run inside the first Docker stage. See `db/build-verify.sh`. |
| C4 model | The model for architecture diagrams at four zoom levels (context, container, component, code). See [the C4 README](../03-c4-model/README.md). |
| Check constraint | A database rule on a row or a set of columns, such as `ck_rides_seats_free`. |
| CI | Continuous integration. Here, GitHub Actions. |
| Composite foreign key | A foreign key on several columns, such as `(vehicle_id, driver_id, vehicle_type)`. It proves a relation and its attributes in one check. |
| Conditional update | An `UPDATE` that changes a row only when its status and version match. Zero rows updated means a conflict. |
| Constraint test | One of 47 tests in `db/scripts/constraint-tests.sql`. Each runs in a sub-transaction that is rolled back. |
| Docker Hub | The public registry where `siam001/bhorsha-db` is published. |
| DTO | Data transfer object: the input shape in the backend. |
| E.164 | The international phone number format, here `+8801` followed by nine digits. |
| Enum type | A PostgreSQL enumerated type, such as `ride_status`. TypeScript enums mirror them. |
| Healthcheck | A Docker command that reports the container as healthy. Here it is `pg_isready`. |
| Identity column | A column whose value the database generates (`GENERATED ALWAYS AS IDENTITY`). |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4.0). See [the ADR README](../04-adr/README.md). |
| Multi-arch image | One image name with builds for amd64 and arm64. |
| Naming strategy | The rule that maps `lockedFarePaisa` to `locked_fare_paisa`. Implemented in `src/database/naming-strategy.ts`. |
| Partial unique index | A unique index with a `WHERE` clause, such as one active ride per driver. |
| pgAdmin | A web tool for PostgreSQL. Included in the build compose file. |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md). |
| Separation of duties | The rule that the officer who issued a strike cannot decide its appeal. |
| SLA | Service level agreement. Not defined in this repository. |
| SQLSTATE | The five-character error code that PostgreSQL returns. The backend maps some codes to HTTP statuses. |
| Soft delete | Marking a row as deleted (`deleted_at`) instead of removing it. |
| Synchronize | A TypeORM option that changes the schema to match the entities. It is off here. |
| Trigger | A PL/pgSQL function that runs on a table change. Used for state machines, versions and the audit log. |
| TypeORM | The object-relational mapper used by the NestJS backend. |
| Version column | An integer incremented on every update of a row (`rides.version`). Used for optimistic concurrency. |
| Volume | A Docker-managed storage area. Here `pgdata` holds the database files. |

**Evidence:** `db/init/01_schema.sql`, `db/scripts/constraint-tests.sql`, `src/database/`, `README.md` (sections 7, 10 and 11).
