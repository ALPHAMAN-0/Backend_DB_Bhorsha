# Requirements Traceability Matrix

**Last updated:** 2026-12-05 (static reading of the repository, no tests were run)
**Scope:** the database repository `Backend_DB_Bhorsha`. Requirements of the backend and the frontend are not listed here.

## 1. Where the requirements come from

No requirements document is in this repo. The requirements below come from four places:

- `README.md` in the repo root: the database design (section 7), demo story (section 10), team rules (section 11) and setup steps (section 1).
- SQL comments in `db/init/01_schema.sql` and `db/scripts/constraint-tests.sql`. Some of these cite an external architecture document (v3.1) and its requirement labels, such as NFR-03 or FR-SH-1. Those labels are not in this repo. They are kept in the Verification column where a test uses them.
- Docblocks in `src/database/entities/`.
- Requirements inferred from code, marked `Inferred from code` in the Source column.

**Status legend**

| Status | Meaning |
|--------|---------|
| `Implemented` | The database code in this repo does what the requirement says. Backend parts, if any, are outside this repo. |
| `Partial` | Part of the requirement is in this repo. The rest is in the backend, or is missing. |
| `Not implemented` | Described in a document but missing from the code. No item in this matrix has this status. |
| `Unverified` | Cannot be decided by reading the code. Needs a run or a test. |

**Automated tests:** the SQL tests in `db/scripts/` run in the image build (`db/build-verify.sh`) and in CI on pull requests that change `db/`. They were not run for this matrix.

## 2. Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Store user accounts with a unique phone number, an optional lower-case email and one role: RIDER, DRIVER, ADMIN or SUPPORT. | `README.md` (section 7.1) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/user.entity.ts` | `db/scripts/constraint-tests.sql` (Identity tests) | Implemented |
| FR-02 | A driver is PENDING until an admin verifies or rejects them. Only a verified driver can go ONLINE. | `README.md` (sections 7.1 and 10) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/driver-profile.entity.ts` | `db/scripts/constraint-tests.sql` (Fleet tests) | Implemented |
| FR-03 | Vehicles of type BIKE, CAR or CNG, with seats set by type. A vehicle is soft-deleted. One active registration number belongs to one vehicle. | `README.md` (section 7.1) | [§5](../architecture/05-building-block-view.md) | `db/init/01_schema.sql`, `src/database/entities/vehicle.entity.ts`, `src/database/entities/enums.ts` | `db/scripts/constraint-tests.sql` (Fleet tests) | Implemented |
| FR-04 | A fare rule per vehicle type sets the base fare, the per-km fare and the shared discount. Admins can change these, but not the legal ceiling. | `README.md` (section 7.3, "Legal fare guard"), `db/init/01_schema.sql` (fare_rules comments) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md), [ADR-0005](../adr/0005-store-money-as-integer-paisa.md) | `db/init/01_schema.sql`, `src/database/entities/fare-rule.entity.ts` | `db/scripts/constraint-tests.sql` (FR-PR tests) | Implemented |
| FR-05 | A ride moves only along the allowed status path, from REQUESTED to COMPLETED or CANCELLED. A ride cannot complete while a passenger is still waiting or on board. | `README.md` (section 7.2) | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts`, `src/database/entities/enums.ts` | `db/scripts/constraint-tests.sql` (Ride tests) | Implemented |
| FR-06 | Each rider on a ride has a 4-digit pickup PIN, a locked fare and a state: CONFIRMED, PICKED_UP, DROPPED, CANCELLED or NO_SHOW. NO_SHOW is allowed only after the driver arrives. | `README.md` (section 7.2) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride-passenger.entity.ts` | `db/scripts/constraint-tests.sql` (Passenger tests) | Implemented |
| FR-07 | A shared ride never has more live seats than its vehicle allows. A solo ride has no co-rider. A bike is never shared. | `README.md` (sections 7.1 and 7.3) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts` | `db/scripts/constraint-tests.sql` (Seats and sharing tests), `db/scripts/verify.sql` (seat accounting) | Implemented |
| FR-08 | A driver with free seats publishes a route offer. The offer is live until it expires or is withdrawn. | `README.md` (section 7.1, route_offers), `db/init/01_schema.sql` (comments) | [§5](../architecture/05-building-block-view.md) | `db/init/01_schema.sql`, `src/database/entities/route-offer.entity.ts` | `db/scripts/constraint-tests.sql` (heading-home test) | Partial |
| FR-09 | A rider can ask to join a shared ride, or a driver can invite a waiting rider. A request is PENDING until it is ACCEPTED, DECLINED or EXPIRED. An accepted request cannot be declined. | `README.md` (section 7.2), `db/init/01_schema.sql` (join_requests comments) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/join-request.entity.ts` | `db/scripts/constraint-tests.sql` (Request tests) | Partial |
| FR-10 | Accepting a join request creates exactly one seat. The last free seat goes to one rider only. | `README.md` (sections 7.3 and 11) | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride-passenger.entity.ts` | `db/scripts/constraint-tests.sql` (last-seat race test) | Partial |
| FR-11 | A rider and a driver can rate each other once per direction per ride, from 1 to 5 stars. A user's average is computed on read. | `README.md` (section 7.1), `src/database/entities/rating.entity.ts` (docblock) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/rating.entity.ts` | `db/scripts/verify.sql` (ratings average) | Implemented |
| FR-12 | A user can open a support case about an overcharge, a safety issue, conduct or another matter. A decision needs a written reason, a time and a named officer. | `README.md` (section 7.1), `db/init/01_schema.sql` (support_cases comments) | [§5](../architecture/05-building-block-view.md) | `db/init/01_schema.sql`, `src/database/entities/support-case.entity.ts` | `db/scripts/constraint-tests.sql` (FR-TS-2 test) | Implemented |
| FR-13 | A strike comes from a case and names that case's subject. One standing strike per person per case. A strike lasts 90 days. Three active strikes suspend the user for 7 days. | `db/init/01_schema.sql` (strikes and users comments, architecture section 16) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/strike.entity.ts`, `src/database/entities/user.entity.ts` | `db/scripts/constraint-tests.sql` (FR-TS-3 tests), `db/scripts/verify.sql` (threshold count) | Partial |
| FR-14 | A strike can be appealed once. The officer who issued the strike cannot decide the appeal. | `db/init/01_schema.sql` (appeals comments), `README.md` (section 7.3) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/appeal.entity.ts` | `db/scripts/constraint-tests.sql` (FR-TS-4 and FR-TS-3 tests) | Partial |
| FR-15 | Every write request is recorded in an append-only audit log. The log refuses password and PIN fields. | `src/database/entities/audit-log.entity.ts` (docblock), `README.md` (section 11, rule 8) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/audit-log.entity.ts` | `db/scripts/constraint-tests.sql` (FR-OP-2 and NFR-07 tests) | Partial |
| FR-16 | A new database loads a demo story on first start: accounts, rides, cases, strikes and appeals. | `README.md` (section 10), `db/init/02_seed.sql` | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-publish-verified-multi-arch-docker-image.md) | `db/init/02_seed.sql`, `db/init/03_typeorm_baseline.sql` | `db/scripts/verify.sql` (demo story and shape checks), `db/build-verify.sh` | Implemented |
| FR-17 | `GET /health/db` returns the database name, the latest migration name, and counts of users, rides and live rides. | `src/database/db-health.controller.ts` (docblock), `README.md` (section 8) | [§6](../architecture/06-runtime-view.md) | `src/database/db-health.controller.ts`, `src/database/database.module.ts` | None (no automated test) | Implemented |
| FR-18 | The database starts with one command, either from Docker Hub or from a local build. | `README.md` (section 1) | [§7](../architecture/07-deployment-view.md) | `docker-compose.hub.yml`, `docker-compose.yml`, `run-on-any-pc/docker-compose.yml`, `db/Dockerfile` | None (no automated test of the compose files) | Implemented |

## 3. Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Integrity: invalid data is refused by the database, even if the backend has a bug. | `README.md` (section 7.3), `db/init/01_schema.sql` (header) | [§4](../architecture/04-solution-strategy.md), [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql` | `db/scripts/constraint-tests.sql` (47 test calls) | Implemented |
| NFR-02 | A broken schema or seed cannot be published. The image build runs the tests, and CI runs the same build on pull requests. | `README.md` (section 3), `db/Dockerfile` (comments) | [§6](../architecture/06-runtime-view.md), [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-publish-verified-multi-arch-docker-image.md) | `db/Dockerfile`, `db/build-verify.sh`, `.github/workflows/publish-db-image.yml` | `db/scripts/verify.sql`, `db/scripts/constraint-tests.sql`, `db/build-verify.sh` | Implemented |
| NFR-03 | Concurrency: when two requests compete for one ride or one seat, exactly one succeeds. | `README.md` (section 11, rules 4 and 5), `src/database/entities/ride.entity.ts` (docblock) | [§8](../architecture/08-crosscutting-concepts.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-enforce-business-rules-in-the-database.md) | `db/init/01_schema.sql`, `src/database/entities/ride.entity.ts` | `db/scripts/constraint-tests.sql` ("accept race" and "last-seat race" tests, run one after another) | Partial |
| NFR-04 | Secrets: password hashes and pickup PINs are not returned by default, and the audit log cannot store them. | `README.md` (sections 6 and 11, rule 8), `db/init/01_schema.sql` (comments) | [§8](../architecture/08-crosscutting-concepts.md) | `src/database/entities/user.entity.ts`, `src/database/entities/ride-passenger.entity.ts`, `db/init/01_schema.sql` | `db/scripts/constraint-tests.sql` (audit never stores a password test) | Implemented |
| NFR-05 | Money: amounts are integer paisa, and a fare is rounded half up once. | `README.md` (section 7), `src/database/columns.ts` (docblock) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-store-money-as-integer-paisa.md) | `db/init/01_schema.sql`, `src/database/columns.ts`, `src/database/entities/pricing-snapshot.ts` | `db/scripts/verify.sql` (pricing checks), `db/scripts/constraint-tests.sql` (FR-PR tests) | Partial |
| NFR-06 | One schema source: the image and the TypeORM baseline migration give the same schema. The image version is pinned for teammates. | `README.md` (sections 8 and 9), `db/init/01_schema.sql` (header) | [§4](../architecture/04-solution-strategy.md), [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-schema-as-plain-sql-with-typeorm-baseline.md) | `db/init/01_schema.sql`, `src/database/migrations/1794441600000-SchemaBaseline.ts`, `db/init/03_typeorm_baseline.sql`, `docker-compose.hub.yml` | None (the migration path is not tested) | Unverified |
| NFR-07 | Operability: the container reports healthy only after the data has loaded. Statements slower than 250 ms are logged. | Inferred from code: `db/Dockerfile` (HEALTHCHECK and CMD), `README.md` (section 3.3) | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `db/Dockerfile` | None (no automated test) | Implemented |
| NFR-08 | Timestamps are stored in UTC. | Inferred from code: `db/init/01_schema.sql` (timestamptz columns), `db/Dockerfile` (`TZ=UTC`) | [§8](../architecture/08-crosscutting-concepts.md) | `db/Dockerfile`, `src/database/columns.ts`, `db/init/01_schema.sql` | None (no automated test) | Implemented |

## 4. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 18 |
| Non-functional requirements (NFR) | 8 |
| Total requirements | 26 |
| With automated tests (SQL tests in `db/scripts/`) | 21 (16 FR, 5 NFR) |
| Without automated tests | 5 (FR-17, FR-18, NFR-06, NFR-07, NFR-08) |
| Status `Implemented` | 17 (12 FR, 5 NFR) |
| Status `Partial` | 8 (6 FR, 2 NFR) |
| Status `Unverified` | 1 (NFR-06) |
| Status `Not implemented` | 0 |

`db/scripts/constraint-tests.sql` contains 47 test calls, which matches the README claim of "47 passed". The script covers the integrity, race, pricing, trust and audit rules. It was not run for this matrix.

## 5. Gaps

**Requirements without automated tests**
- FR-17: `GET /health/db` has no test in this repo.
- FR-18: the compose files and the one-command start have no test.
- NFR-06: nothing checks that `migration:run` gives the same schema as the image.
- NFR-07: the healthcheck and slow-query setting have no test.
- NFR-08: timezone settings have no test.

**Partial or unverified requirements**
- FR-08, FR-09, FR-10, FR-13, FR-14, FR-15 and NFR-03: part of the behaviour is in the backend, which is not in this repo. The rules that protect the data are here and tested.
- NFR-03: the races are run one after another in the tests. A real parallel race is not tested.
- NFR-05: the rounding rule is applied in the backend. The verification checks sample values and bounds only.
- NFR-06: unverified, see above.

**Documented features that this repo does not contain**
- The strike suspension rule (3 active strikes mean 7 days). Only the `suspended_until` column is here (FR-13).
- The route offer and join request expiry sweeps and the 12-second and 60-second answer windows (FR-08, FR-09).
- The seat transaction code that README section 11 describes (FR-10).
- The audit interceptor that writes the audit rows (FR-15).
- The step that sets a strike to OVERTURNED when an appeal is accepted (FR-14).
- The `db:migrate`, `db:revert` and `db:status` scripts that README section 8 asks the backend to add to `package.json`. No `package.json` is in this repo.
- The backend modules `./app.controller.js` and `./app.service.js` imported by `src/app.module.ts`. They are not in this repo.

## Related
- [Architecture (arc42)](../architecture/README.md)
- [Architecture decisions](../adr/README.md)
