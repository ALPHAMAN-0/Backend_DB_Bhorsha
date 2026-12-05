# 11. Risks and Technical Debt

This section lists the risks and the technical debt found in the repository, highest priority first. Each item was seen in the files named in the Evidence column. Likelihood is an estimate by the author of this page, marked `(inferred)`. Mitigations are suggestions. None is in the code yet.

## Risks

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|---|---|---|---|
| R-01 | The seed and its shared demo password are public. Anyone who runs the seed on a server reachable from the internet can log in with the demo accounts. | `README.md` sections 6 and 10, `db/init/02_seed.sql` | High for any shared server. Likelihood medium (inferred). | Keep the seed for local and demo use. Add a warning in the compose files. Never publish the seed to a shared host. |
| R-02 | Default local credentials. The root `.env.example` contains a sample database password value, and the compose file sets a short fallback value for the pgAdmin password. Values are not copied here. | `.env.example`, `docker-compose.yml` | Medium. Likelihood medium (inferred). | Use an obvious placeholder in `.env.example`. Remove the default for pgAdmin and make the user set every password. |
| R-03 | Published ports have no host address. The database port and the pgAdmin port are published without an address, so Docker listens on all host interfaces (inferred from Docker's default). pgAdmin runs in desktop mode with no login. | `docker-compose.yml` (ports and `PGADMIN_CONFIG_SERVER_MODE`), `docker-compose.hub.yml` | High on a shared network. Likelihood medium (inferred). | Publish on `127.0.0.1` only, by setting the host address in the port mapping. |
| R-04 | The health endpoint has no authentication. It returns the database name, the latest migration, and counts of users and rides. | `src/database/db-health.controller.ts` (its own comment says it is a dev aid) | Low to medium. Medium if deployed as is. | Remove it, or put it behind the guard, before any shared deployment. |
| R-05 | The backend files do not compile on their own. There is no package manifest. `src/app.module.ts` imports `./app.controller.js` and `./app.service.js`, which are not in this repository. | `src/app.module.ts`, repository root | Medium: copying errors are found late. Likelihood high. | Add a compile check of the copied files against a backend template. Document the files that must be provided. |
| R-06 | Conflicting tooling statements. The README uses `pnpm start:dev`. Code comments say `npm run build` and that `ts-node` is not installed. The README gives the NestJS, TypeORM and TypeScript versions, and no manifest confirms them. | `README.md` section 8, `src/database/data-source.ts` | Low to medium. Likelihood high. | Pick one package manager and state the versions in one place. |
| R-07 | The concurrency tests run in sequence. The races for a ride and for the last seat are simulated one after another. A real parallel race is not tested. | `db/scripts/constraint-tests.sql` (labels "accept race", "last-seat race") | Medium. Likelihood medium (inferred). | Add a test that uses two database sessions at once, run outside the build gate. |
| R-08 | Suspension and strike thresholds are not in this repository. The schema says three active strikes mean a 7-day suspension. Only the column exists. | `db/init/01_schema.sql` (`users.suspended_until` comment) | Medium. Likelihood unknown. | Document the rule in the backend. Add a test when the logic exists. |
| R-09 | Legal fare figures come from a regulation named in the schema. The regulation text is not in this repository. The ceiling values are stored as data. | `db/init/01_schema.sql` (`fare_rules` comment) | High if the values are wrong. Likelihood unknown. | Record the source of each value. Have the owner check them before each release. |
| R-10 | Reverting the baseline erases the data. The baseline `down()` drops all 13 tables and all types. | `src/database/migrations/1794441600000-SchemaBaseline.ts` | High. Likelihood low. | Do not run `migration:revert` on a database with data. Consider removing `down()`. |
| R-11 | Data loss by volume reset. `docker compose down -v` deletes the `pgdata` volume. The README says so and gives a `pg_dump` backup command. | `README.md` section 12 | High for real data. Likelihood medium (inferred). | Back up before any reset. Keep real data out of the demo volume. |
| R-12 | Tag drift. The team kit defaults to `latest`, while the root example pins `2.0.0`. A `latest` pull can change the schema under a team. | `run-on-any-pc/docker-compose.yml`, `.env.example` | Medium. Likelihood medium. | Pin the default in the team kit. |
| R-13 | The 2.0.0 image carries the label `licenses=UNLICENSED`. The README explains why. | `README.md` section 13 | Low. Certain. | Rebuild with the MIT label, or keep the note. |
| R-14 | The frozen schema rule is enforced by comments only. Nothing stops an edit to `db/init/01_schema.sql` after 2.0.0. | `db/init/01_schema.sql` header, `src/database/migrations/1794441600000-SchemaBaseline.ts` | High: the image and migrations can drift. Likelihood medium (inferred). | Add a CI check that the file is unchanged since its tag. |
| R-15 | The baseline reads the SQL file from the current working directory. Running the CLI from another folder fails. | `src/database/migrations/1794441600000-SchemaBaseline.ts` (`process.cwd()`) | Low. Likelihood medium. | Resolve the path relative to the file, or document the required folder. |
| R-16 | The verification scripts check demo numbers. A change to the seed can break the build, for example a changed ride seat count. | `db/scripts/verify.sql` | Low, but blocks publishing. Likelihood medium. | Keep both files changed in one commit (or pull request). The README troubleshooting section covers this. |
| R-17 | The audit secret check looks only at top-level keys. A secret nested inside a JSON value is not caught by the table. | `db/init/01_schema.sql` (`ck_audit_logs_no_secrets`) | Medium. Likelihood medium (inferred). | The backend interceptor must allow-list fields. Add a nested-key check if the schema allows nesting. |
| R-18 | One database for all modules. A bad migration affects every module. | [ADR-0002](../04-adr/0002-use-postgresql-16-as-the-single-database.md) | Medium. Likelihood medium (inferred). | Review migrations closely. Keep them small. |

## Technical debt

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|---|---|---|---|---|
| TD-01 | The TypeORM baseline path is not tested in CI. Nothing checks that `migration:run` gives the same schema as the image. | `.github/workflows/publish-db-image.yml`, `db/build-verify.sh` | Medium: the two schema paths can drift (see [ADR-0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md)). | Add a CI job that runs the baseline on an empty database and compares the catalogue with the image. |
| TD-02 | Two ride statuses and one passenger state are reserved for the full product: `OFFERING` and `AWAITING_HANDOVER`. Course code does not use them. | `src/database/entities/enums.ts`, `db/init/01_schema.sql` (types header) | Low. | Keep them, and document each use when the feature lands. |
| TD-03 | Distances are straight-line. No PostGIS. The schema says this is a course-release choice. | `db/init/01_schema.sql` (geo comment) | Medium for a production system. | Use PostGIS when live tracking moves to the full product. |
| TD-04 | Route offer expiry and join request expiry are checked at query time or by a sweep in the backend. Nothing stored changes status by itself. | `db/init/01_schema.sql` (`route_offers.expires_at` and `join_requests.expires_at` comments) | Medium: a stale status can be read if the sweep does not run. | Run the sweep in the backend and test it. |
| TD-05 | No version history for fare rules. Each change overwrites the rule. Pricing snapshots keep the history per ride. | `db/init/01_schema.sql` (`fare_rules` comment) | Medium. | Add a history table if the owner needs to audit fare changes. |
| TD-06 | Demo data depends on exact ids and counts. The verification script asserts them. | `db/scripts/verify.sql` | Low. | Keep the seed and the verification script in one commit (see R-16). |

## Related

- [Quality requirements](10-quality-requirements.md)
- [Traceability gaps](../05-rtm/README.md#gaps)

**Evidence:** the files named in each row, `README.md` (sections 6, 8, 10, 12 and 13), `.env.example`, `docker-compose.yml`.
