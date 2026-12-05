# 8. Crosscutting Concepts

This section describes the ideas that apply across the schema and the backend data access code: keys, money, time, validation, errors, concurrency, security, logging, audit, schema changes and testing.

## Persistence and keys

- Primary keys are `integer GENERATED ALWAYS AS IDENTITY`. The audit log uses `bigint`. Clients never insert explicit ids (`README.md` section 11, rule 2).
- `driver_profiles` uses the user id as its primary key (1:1 with `users`).
- Soft delete is used where history matters: `vehicles.deleted_at`. Users are deactivated with `is_active`, not deleted. Strikes are revoked with `status` and `revoked_at`.
- Foreign keys use `ON DELETE RESTRICT` throughout.
- Composite foreign keys prove a relation in one check. Examples: `(vehicle_id, driver_id, vehicle_type)` on rides and route offers, and `(case_id, user_id)` on strikes.

## Money

- Money is `bigint` paisa with a `_paisa` suffix. Read and write go through `paisaTransformer` (`src/database/columns.ts`), which throws on a value above `Number.MAX_SAFE_INTEGER`.
- The fare formula and the legal ceiling are written in comments in `src/database/entities/pricing-snapshot.ts` and `db/init/01_schema.sql`. The ceiling is the base amount plus a per-km amount, computed from the base distance.
- Each seat and each join request stores a `pricing_snapshot` JSONB. A dispute can be replayed after a fare rule changes.
- Ceiling columns and `base_distance_m` are frozen by the trigger `trg_fare_rules_regulation_frozen`.

## Time

- All timestamps are `timestamptz` in UTC. The image sets `TZ=UTC` and `PGTZ=UTC`.
- Seed data uses times relative to `now()`, so the demo does not look old (`db/init/02_seed.sql`).
- Ratings and strike activity are computed on read, so no stored average or count can drift.

## Validation

- Input checks live in the database: CHECK constraints such as `ck_users_phone_format`, `ck_rides_seats_free` and `ck_join_requests_fare_within_ceiling`.
- The README says the backend DTO normalises input (lower-case email, E.164 phone). This repository does not contain the DTOs.

## Error handling and API mapping

The backend maps database errors to HTTP status codes (`README.md` section 11, rule 7):

| SQLSTATE | Meaning | HTTP |
|---|---|---|
| `23505`, `23503`, `23514` | unique, foreign key, check violation | 409 |
| `23514` with constraint name `ck_appeals_separation_of_duties` | officer decides own appeal | 403 |
| `40P01`, `40001`, `55P03` | deadlock, serialisation failure, lock not available | 409, client retries |

The triggers that raise a constraint violation name it with `CONSTRAINT =` in the error, so the mapping works for trigger errors too (`ck_rides_driver_locked`, `ck_appeals_separation_of_duties`).

Every state change is a conditional update. Zero rows updated means 409 (`src/database/entities/ride.entity.ts`).

## Concurrency

- `rides.version` is incremented by the trigger `trg_rides_update_guards` on every update.
- Partial unique indexes allow one active ride per driver (`uq_rides_one_active_per_driver`) and one live seat per rider (`uq_ride_passengers_one_live_seat_per_rider`).
- A driver who is already assigned to a ride cannot be replaced, except during a breakdown handover (`ck_rides_driver_locked`).
- The design is recorded in [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md).

## Security and privacy

- `password_hash` on users and `pickup_pin` on ride passengers have `select: false` in TypeORM. Login must add them on purpose.
- `audit_logs` refuses top-level keys named `password`, `passwordHash`, `password_hash`, `pickupPin` and `pickup_pin` (`ck_audit_logs_no_secrets`). The check looks only at top-level keys. The audit interceptor, in the backend, must allow-list fields.
- Secrets are not in git. `.gitignore` excludes `.env` and `.env.*` and keeps `.env.example`. Compose files read values from `.env`.
- Authentication and authorisation are not in this repository. `src/database/db-health.controller.ts` says a global JWT guard is expected in the backend.
- Demo accounts share one documented password. The README lists it and warns against using the seed on any server reachable from the internet. This document does not repeat it.
- Password hashes are bcrypt with cost 12, according to the column comment in `db/init/01_schema.sql`. The hashing itself happens in the backend.

## Logging and observability

- Postgres logs statements slower than 250 ms (`CMD` in `db/Dockerfile`).
- The backend's TypeORM logging is off by default. Setting `DB_LOGGING=true` logs queries (`src/database/typeorm.config.ts`).
- The audit log records each write request with an optional request id (`src/database/entities/audit-log.entity.ts`). The interceptor that writes it is in the backend.
- Container health comes from `pg_isready` on `127.0.0.1` (`db/Dockerfile`).

## Audit

- `audit_logs` is append-only. The trigger `trg_audit_logs_append_only` refuses `UPDATE` and `DELETE`.
- `user_id` is null for system actions.

## Schema change management

- `db/init/01_schema.sql` is frozen after 2.0.0. Changes come as new migrations and new init files ([ADR-0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md)).
- Every constraint, index and trigger name that the API relies on is checked for existence by `db/scripts/verify.sql`.
- Status transition triggers list their allowed edges as arguments. `verify.sql` checks that each edge names real enum labels.

## Testing

- The build gate runs `verify.sql` and `constraint-tests.sql` on the freshly loaded schema (`db/build-verify.sh`). The image is not built if one test fails.
- Each constraint test runs in a sub-transaction that is always rolled back.
- The tests are SQL only. Nothing in the repository runs the TypeORM code or the backend, and the migration path is not tested (see [§11](11-risks-and-technical-debt.md), TD-01).

## Internationalisation

Not applicable: the schema holds no translated text. Enum values are English codes, and the user-facing messages come from the backend, which is outside this repository.

## Related

- [Architecture decisions](09-architecture-decisions.md)
- [Quality requirements](10-quality-requirements.md)
- [C4 Level 4: Code](../03-c4-model/04-code.md)

**Evidence:** `db/init/01_schema.sql`, `db/scripts/verify.sql`, `db/scripts/constraint-tests.sql`, `db/build-verify.sh`, `db/Dockerfile`, `src/database/columns.ts`, `src/database/typeorm.config.ts`, `src/database/entities/` (ride, user, ride-passenger, audit-log, pricing-snapshot), `src/database/db-health.controller.ts`, `README.md` (section 11).
