# 2. Architecture Constraints

## Technical constraints

| Constraint | Source |
|---|---|
| PostgreSQL 16 (`postgres:16-alpine` base image) | `db/Dockerfile` |
| Schema defined in SQL. TypeORM `synchronize` must stay off. | `src/database/typeorm.config.ts`, `db/init/01_schema.sql` |
| Money stored as `bigint` paisa, 1 Tk = 100 paisa | `README.md` section 7, `src/database/columns.ts` |
| Timestamps stored as `timestamptz` in UTC. The image sets `TZ=UTC` and `PGTZ=UTC`. | `db/Dockerfile`, `src/database/columns.ts` |
| Keys are `GENERATED ALWAYS AS IDENTITY`. Clients never insert explicit ids. | `db/init/01_schema.sql`, `README.md` section 11 |
| Coordinates are `numeric(9,6)` domains with range checks. No PostGIS. | `db/init/01_schema.sql` (the comment says "no PostGIS yet") |
| Bangladesh mobile numbers in E.164 form: `+8801`, then a digit from 3 to 9, then 8 digits | `db/init/01_schema.sql` (`ck_users_phone_format`) |
| Image builds for `linux/amd64` and `linux/arm64` | `README.md` section 3, `.github/workflows/publish-db-image.yml` |
| Runtime requirement for the CLI loader: Node 20.12 or newer (`process.loadEnvFile`) | `src/database/data-source.ts` |
| The backend must run on NestJS with TypeORM. Versions are stated in the README (NestJS 12, TypeORM 1.x, TypeScript 6). No manifest in this repo confirms them. | `README.md` section 8 |

## Organisational constraints

| Constraint | Source |
|---|---|
| The backend code is in a separate repository, and the `src/` files are copied into it. | `README.md` sections 5 and 6 |
| Repository is public. Secrets stay in a local `.env` and in CI secrets. | `README.md` section 6, `.gitignore` |
| The image is published to a public Docker Hub account and pinned by version. | `README.md` section 9 |
| Schema changes need a new version. `db/init/` changes need a patch, minor or major bump. | `README.md` section 9 (version table) |
| The team rule: never edit `db/init/01_schema.sql` after 2.0.0. | `db/init/01_schema.sql` header, `src/database/migrations/1794441600000-SchemaBaseline.ts` |

## Conventions

| Convention | Source |
|---|---|
| Constraint, index and trigger names use `ck_`, `fk_`, `uq_`, `ix_`, `trg_` prefixes. The API maps them to responses. | `db/init/01_schema.sql` header |
| Snake case in SQL, camel case in TypeScript. Done by `SnakeNamingStrategy`. | `src/database/naming-strategy.ts` |
| Each state change is a conditional `UPDATE ... WHERE status = expected AND version = v`. Zero rows means HTTP 409. | `README.md` section 11, `src/database/entities/ride.entity.ts` |
| Passwords and PINs are never selected by default. | `src/database/entities/user.entity.ts`, `src/database/entities/ride-passenger.entity.ts` |
| Emails stored lower-case, phones as `+8801XXXXXXXXX`. Normalised in the DTO. | `README.md` section 11 |
| Deletes are `ON DELETE RESTRICT`. Users are deactivated, not deleted. | `db/init/01_schema.sql` header |

## Related
- [Solution strategy](04-solution-strategy.md)
- [Architecture decisions](../adr/README.md)
