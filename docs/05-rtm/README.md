# Requirements Traceability Matrix

**Last updated:** 2026-12-06, traced against commit `25230e0` (the code last changed in `4b29620`). Static reading of the repository. No tests were run for this matrix.

**Scope:** the database repository. Requirements of the backend and the frontend are not listed here.

The requirements come from four places: the repository README (database design in section 7, demo story in section 10, team rules in section 11, setup in section 1); the SQL comments in `db/init/01_schema.sql` and `db/scripts/constraint-tests.sql` (some cite an external architecture document, v3.1, with labels such as `NFR-03` or `FR-HO-2`; those labels are not in this repository and are kept in the Verification column where a test uses them); the docblocks in `src/database/entities/`; and behaviour that the code clearly implements (marked `Inferred from code`). No requirements document is in the repository.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Store user accounts with a unique phone number, an optional lower-case email and one role: RIDER, DRIVER, ADMIN or SUPPORT. | `README.md` (section 7.1) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/user.entity.ts` | `db/scripts/constraint-tests.sql` (Identity tests) | Implemented |
| FR-02 | A driver is PENDING until an admin verifies or rejects them. Only a verified driver can go ONLINE. | `README.md` (sections 7.1 and 10) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/driver-profile.entity.ts` | `db/scripts/constraint-tests.sql` (Fleet tests) | Implemented |
| FR-03 | Vehicles of type BIKE, CAR or CNG, with seats set by type. A vehicle is soft-deleted. One active registration number belongs to one vehicle. | `README.md` (section 7.1) | [§5](../02-arc42/05-building-block-view.md) | `db/init/01_schema.sql`, `src/database/entities/vehicle.entity.ts`, `src/database/entities/enums.ts` | `db/scripts/constraint-tests.sql` (Fleet tests) | Implemented |
| FR-04 | A fare rule per vehicle type sets the base fare, the per-km fare and the shared discount. Admins can change these, but not the legal ceiling. | `README.md` (section 7.3, "Legal fare guard"), `db/init/01_schema.sql` (fare_rules comments) | [§8](../02-arc42/08-crosscutting-concepts.md#money), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md), [ADR-0005](../04-adr/0005-store-money-as-integer-paisa.md) | `db/init/01_schema.sql`, `src/database/entities/fare-rule.entity.ts` | `db/scripts/constraint-tests.sql` (pricing tests) | Implemented |
| FR-05 | A ride moves only along the allowed status path, from REQUESTED to COMPLETED or CANCELLED. A ride cannot complete while a passenger is still waiting or on board. | `README.md` (section 7.2) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts`, `src/database/entities/enums.ts` | `db/scripts/constraint-tests.sql` (Ride tests) | Implemented |
| FR-06 | Each rider on a ride has a 4-digit pickup PIN, a locked fare and a state: CONFIRMED, PICKED_UP, DROPPED, CANCELLED or NO_SHOW. NO_SHOW is allowed only after the driver arrives. | `README.md` (section 7.2) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride-passenger.entity.ts` | `db/scripts/constraint-tests.sql` (Passenger tests) | Implemented |
| FR-07 | A shared ride never has more live seats than its vehicle allows. A solo ride has no co-rider. A bike is never shared. | `README.md` (sections 7.1 and 7.3) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts` | `db/scripts/constraint-tests.sql` (FR-SH-1 tests), `db/scripts/verify.sql` (seat accounting) | Implemented |
| FR-08 | A driver with free seats publishes a route offer. The offer is live until it expires or is withdrawn. | `README.md` (section 7.1, route_offers), `db/init/01_schema.sql` (comments) | [§5](../02-arc42/05-building-block-view.md), [TD-04](../02-arc42/11-risks-and-technical-debt.md) | `db/init/01_schema.sql`, `src/database/entities/route-offer.entity.ts` | `db/scripts/constraint-tests.sql` (heading-home test) | Partial |
| FR-09 | A rider can ask to join a shared ride, or a driver can invite a waiting rider. A request is PENDING until it is ACCEPTED, DECLINED or EXPIRED. An accepted request cannot be declined. | `README.md` (section 7.2), `db/init/01_schema.sql` (join_requests comments) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/join-request.entity.ts` | `db/scripts/constraint-tests.sql` (Request tests) | Partial |
| FR-10 | Accepting a join request creates exactly one seat. The last free seat goes to one rider only. | `README.md` (sections 7.3 and 11) | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md), [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md) | `db/init/01_schema.sql`, `src/database/entities/ride-passenger.entity.ts` | `db/scripts/constraint-tests.sql` (last-seat race test) | Partial |
| FR-11 | A rider and a driver can rate each other once per direction per ride, from 1 to 5 stars. A user's average is computed on read. | `README.md` (section 7.1), `src/database/entities/rating.entity.ts` (docblock) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/rating.entity.ts` | `db/scripts/verify.sql` (ratings average) | Implemented |
| FR-12 | A user can open a support case about an overcharge, a safety issue, conduct or another matter. A decision needs a written reason, a time and a named officer. | `README.md` (section 7.1), `db/init/01_schema.sql` (support_cases comments) | [§5](../02-arc42/05-building-block-view.md) | `db/init/01_schema.sql`, `src/database/entities/support-case.entity.ts` | `db/scripts/constraint-tests.sql` (case decision test) | Implemented |
| FR-13 | A strike comes from a case and names that case's subject. One standing strike per person per case. A strike has an expiry time (its length is not stated in the repository). Three active strikes suspend the user for 7 days, according to a column comment. | `db/init/01_schema.sql` (strikes and users comments), `README.md` (section 7.1) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/strike.entity.ts`, `src/database/entities/user.entity.ts` | `db/scripts/constraint-tests.sql` (strike tests), `db/scripts/verify.sql` (threshold count) | Partial |
| FR-14 | A strike can be appealed once. The officer who issued the strike cannot decide the appeal. | `db/init/01_schema.sql` (appeals comments), `README.md` (section 7.3) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/appeal.entity.ts` | `db/scripts/constraint-tests.sql` (appeal and separation of duties tests) | Partial |
| FR-15 | Every write request is recorded in an append-only audit log. The log refuses password and PIN fields. | `src/database/entities/audit-log.entity.ts` (docblock), `README.md` (section 11, rule 8) | [§8](../02-arc42/08-crosscutting-concepts.md#audit), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/audit-log.entity.ts` | `db/scripts/constraint-tests.sql` (audit tests) | Partial |
| FR-16 | A new database loads a demo story on first start: accounts, rides, cases, strikes and appeals. | `README.md` (section 10), `db/init/02_seed.sql` | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-publish-verified-multi-arch-docker-image.md) | `db/init/02_seed.sql`, `db/init/03_typeorm_baseline.sql` | `db/scripts/verify.sql` (demo story and shape checks), `db/build-verify.sh` | Implemented |
| FR-17 | `GET /health/db` returns the database name, the latest migration name, and counts of users, rides and live rides. | `src/database/db-health.controller.ts` (docblock), `README.md` (section 8) | [§6](../02-arc42/06-runtime-view.md#scenario-4-health-check-of-the-backend-against-the-database) | `src/database/db-health.controller.ts`, `src/database/database.module.ts` | None (no automated test) | Implemented |
| FR-18 | The database starts with one command, either from Docker Hub or from a local build. | `README.md` (section 1) | [§7](../02-arc42/07-deployment-view.md), [C4 deployment](../03-c4-model/05-deployment.md) | `docker-compose.hub.yml`, `docker-compose.yml`, `run-on-any-pc/docker-compose.yml`, `db/Dockerfile` | None (no automated test of the compose files) | Implemented |
| FR-19 | An assigned driver of a ride is never replaced, except during a breakdown handover. | `db/init/01_schema.sql` (`rides_update_guards`), `src/database/entities/ride.entity.ts` (docblock) | [§8](../02-arc42/08-crosscutting-concepts.md#concurrency), [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts` | `db/scripts/constraint-tests.sql` (NFR-03 "an assigned driver is never replaced") | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Integrity: invalid data is refused by the database, even if the backend has a bug. | `README.md` (section 7.3), `db/init/01_schema.sql` (header) | [§4](../02-arc42/04-solution-strategy.md), [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql` | `db/scripts/constraint-tests.sql` (47 test calls) | Implemented |
| NFR-02 | A broken schema or seed cannot be published. The image build runs the tests, and CI runs the same build on pull requests. | `README.md` (section 3), `db/Dockerfile` (comments) | [§6](../02-arc42/06-runtime-view.md), [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-publish-verified-multi-arch-docker-image.md) | `db/Dockerfile`, `db/build-verify.sh`, `.github/workflows/publish-db-image.yml` | `db/scripts/verify.sql`, `db/scripts/constraint-tests.sql`, `db/build-verify.sh` | Implemented |
| NFR-03 | Concurrency: when two requests compete for one ride or one seat, exactly one succeeds. | `README.md` (section 11, rules 4 and 5), `src/database/entities/ride.entity.ts` (docblock) | [§8](../02-arc42/08-crosscutting-concepts.md#concurrency), [§6](../02-arc42/06-runtime-view.md), [ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts` | `db/scripts/constraint-tests.sql` ("accept race" and "last-seat race" tests, run one after another) | Partial |
| NFR-04 | Secrets: password hashes and pickup PINs are not returned by default, and the audit log cannot store them. | `README.md` (sections 6 and 11, rule 8), `db/init/01_schema.sql` (comments) | [§8](../02-arc42/08-crosscutting-concepts.md#security-and-privacy) | `src/database/entities/user.entity.ts`, `src/database/entities/ride-passenger.entity.ts`, `db/init/01_schema.sql` | `db/scripts/constraint-tests.sql` ("audit log never stores a password" test) | Implemented |
| NFR-05 | Money: amounts are integer paisa, and a fare is rounded half up once. | `README.md` (section 7), `src/database/columns.ts` (docblock) | [§8](../02-arc42/08-crosscutting-concepts.md#money), [ADR-0005](../04-adr/0005-store-money-as-integer-paisa.md) | `db/init/01_schema.sql`, `src/database/columns.ts`, `src/database/entities/pricing-snapshot.ts` | `db/scripts/verify.sql` (pricing checks), `db/scripts/constraint-tests.sql` (pricing tests) | Partial |
| NFR-06 | One schema source: the image and the TypeORM baseline migration give the same schema. The image version is pinned for teammates. | `README.md` (sections 8 and 9), `db/init/01_schema.sql` (header) | [§4](../02-arc42/04-solution-strategy.md), [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) | `db/init/01_schema.sql`, `src/database/migrations/1794441600000-SchemaBaseline.ts`, `db/init/03_typeorm_baseline.sql`, `docker-compose.hub.yml` | None (the migration path is not tested) | Unverified |
| NFR-07 | Operability: the container reports healthy only after the data has loaded. Statements slower than 250 ms are logged. | Inferred from code: `db/Dockerfile` (HEALTHCHECK and CMD), `README.md` (section 3.3) | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#logging-and-observability) | `db/Dockerfile` | None (no automated test) | Implemented |
| NFR-08 | Timestamps are stored in UTC. | Inferred from code: `db/init/01_schema.sql` (timestamptz columns), `db/Dockerfile` (`TZ=UTC`) | [§8](../02-arc42/08-crosscutting-concepts.md#time) | `db/Dockerfile`, `src/database/columns.ts`, `db/init/01_schema.sql` | None (no automated test) | Implemented |
| NFR-09 | Passwords are stored only as bcrypt hashes (cost 12). The hashing is done by the backend, which is not in this repository. | `db/init/01_schema.sql` (`users.password_hash` comment), `src/database/entities/user.entity.ts` | [§8](../02-arc42/08-crosscutting-concepts.md#security-and-privacy) | `db/init/01_schema.sql`, `src/database/entities/user.entity.ts` | None (no automated test) | Partial |
| NFR-10 | Constraint, index and trigger names are stable and follow the `pk_`, `fk_`, `uq_`, `ck_`, `ix_` and `trg_` pattern, so the API can map each refused write to a response. | `db/init/01_schema.sql` (header), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling-and-api-mapping), [ADR-0003](../04-adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql` | `db/scripts/verify.sql` (checks that every named constraint, index and trigger exists), `db/scripts/constraint-tests.sql` | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 19 |
| Non-functional requirements (NFR) | 10 |
| Total requirements | 29 |
| With automated tests (SQL tests in `db/scripts/`) | 23 (17 FR, 6 NFR) |
| Without automated tests | 6 (FR-17, FR-18, NFR-06, NFR-07, NFR-08, NFR-09) |
| Status `Implemented` | 19 (13 FR, 6 NFR) |
| Status `Partial` | 9 (6 FR, 3 NFR) |
| Status `Unverified` | 1 (NFR-06) |
| Status `Not implemented` | 0 |
| Status `Removed` | 0 |

The SQL tests in `db/scripts/constraint-tests.sql` contain 47 test calls (37 refused operations and 10 allowed ones), which matches the README claim of "47 passed". The script covers the integrity, race, pricing, trust and audit rules. It was not run for this matrix.

New rows in this version: FR-19, NFR-09 and NFR-10. They cover rules that the code has but the earlier matrix did not list.

## Gaps

**Requirements without automated tests**

- FR-17: `GET /health/db` has no test in this repository.
- FR-18: the compose files and the one-command start have no test.
- NFR-06: nothing checks that `migration:run` gives the same schema as the image.
- NFR-07: the healthcheck and slow-query setting have no test.
- NFR-08: timezone settings have no test.
- NFR-09: the bcrypt cost is a column comment, not a test or a check.

**Partial or unverified requirements**

- FR-08, FR-09, FR-10, FR-13, FR-14, FR-15 and NFR-03: part of the behaviour is in the backend, which is not in this repository. The rules that protect the data are here and tested.
- NFR-03: the races are run one after another in the tests. A real parallel race is not tested.
- NFR-05: the rounding rule is applied in the backend. The verification checks sample values and bounds only.
- NFR-06: unverified, see above.
- NFR-09: the hashing happens in the backend.

**Documented features that this repository does not contain**

- The strike suspension rule (3 active strikes mean 7 days). Only the `suspended_until` column is here (FR-13).
- The route offer and join request expiry sweeps and the 12-second and 60-second answer windows (FR-08, FR-09).
- The seat transaction code that README section 11 describes (FR-10).
- The audit interceptor that writes the audit rows (FR-15).
- The step that sets a strike to OVERTURNED when an appeal is accepted (FR-14).
- The `db:migrate`, `db:revert` and `db:status` scripts that README section 8 asks the backend to add to `package.json`. No `package.json` is in this repository.
- The backend modules `./app.controller.js` and `./app.service.js` imported by `src/app.module.ts`. They are not in this repository.

## Related

- [Architecture (arc42)](../02-arc42/README.md)
- [Architecture decisions](../04-adr/README.md)
- [C4 model](../03-c4-model/README.md)
