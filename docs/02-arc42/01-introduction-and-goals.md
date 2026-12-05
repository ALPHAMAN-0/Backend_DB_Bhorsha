# 1. Introduction and Goals

This section says what the database is for, which features it provides and which quality goals matter most.

**Last reviewed:** 2026-12-06 (static reading of the repository at commit `25230e0`; no tests were run)

## Purpose

This repository holds the **database of Bhorsha**, a ride-sharing app for Bangladesh. It offers bike, car and CNG rides, and shared rides where several riders split one vehicle.

The repository is the source of the Docker image `siam001/bhorsha-db`. The image is PostgreSQL 16 with the schema (13 tables), the business rules, and demo data. The repository also holds TypeORM files that the NestJS backend copies in. The backend code and the frontend code are in other repositories (see [§3](03-context-and-scope.md)).

## Requirements overview

The database provides these features (from the README and the SQL files). The full list with IDs and tests is in the [RTM](../05-rtm/README.md).

- User accounts with roles RIDER, DRIVER, ADMIN and SUPPORT.
- Driver verification. A driver goes online only after an admin verifies them.
- Vehicles of three types (BIKE, CAR, CNG), with seat limits by type.
- Fare rules per vehicle type, with a legal fare ceiling that admins cannot change.
- Ride life cycle with guarded status changes.
- Shared rides. Riders have their own seat, pickup PIN, fare and state.
- Route offers ("going this way") and join requests (a rider asks, or a driver invites).
- Ratings, support cases, strikes and appeals, with separation of duties.
- An append-only audit log.
- Demo data that loads on first start.

## Quality goals

| Priority | Quality goal | Motivation |
|---|---|---|
| 1 | Data integrity (ISO 25010: reliability). [NFR-01](../05-rtm/README.md#non-functional-requirements) | Invalid data is refused by the database, even if application code has a bug. |
| 2 | Correct money (ISO 25010: functional correctness). [NFR-05](../05-rtm/README.md#non-functional-requirements) | Fares are exact integer paisa and never exceed the legal ceiling. |
| 3 | One winner for a seat (ISO 25010: reliability). [NFR-03](../05-rtm/README.md#non-functional-requirements) | Two requests for the last seat cannot both succeed. |
| 4 | Easy, repeatable setup (ISO 25010: portability). [FR-18](../05-rtm/README.md#functional-requirements) | One command starts the same schema for every team member. |
| 5 | Secrets stay out (ISO 25010: security). [NFR-04](../05-rtm/README.md#non-functional-requirements) | Password hashes and pickup PINs are never selected by default or stored in the audit log. |

The priority order is taken from the README and the design comments in the schema. The ISO 25010 mapping is `(inferred)`.

## Stakeholders

| Role | Interest |
|---|---|
| Database developer (maintainer of this repository) | Keep the schema, the tests and the image correct and published. |
| Backend developer (NestJS, separate repository) | Use the TypeORM entities and the rules. Pin the image version. |
| Frontend developer or tester | Run the database with one command. Use the demo accounts. |
| Reviewer or course staff | Read the design, the rules and the tests without access rights. The README says the repository is public for this purpose. |

## Related documents

- [Requirements and traceability](../05-rtm/README.md)
- [Architecture decisions](../04-adr/README.md)
- [C4 Level 1: System context](../03-c4-model/01-system-context.md)
- [Repository README](../../README.md)

**Evidence:** `README.md` (sections 1, 6, 7 and 11), `db/init/01_schema.sql` (header and comments), `db/scripts/constraint-tests.sql`.
