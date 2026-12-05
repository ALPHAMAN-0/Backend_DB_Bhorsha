# 1. Introduction and Goals

**Last reviewed:** 2026-12-05 (static reading of the repository)

## Purpose
This repository holds the **database of Bhorsha**, a ride-sharing app for Bangladesh. It offers bike, car and CNG rides, and shared rides where several riders split one vehicle.

The repository is the source of the Docker image `siam001/bhorsha-db`. The image is PostgreSQL 16 with the schema (13 tables), the business rules, and demo data. The repository also holds TypeORM files that the NestJS backend copies in. The backend code and the frontend code are in other repositories (see [§3](03-context-and-scope.md)).

## Key features
The database provides these features (from the README and the SQL files):

- User accounts with roles RIDER, DRIVER, ADMIN and SUPPORT.
- Driver verification. A driver goes online only after an admin verifies them.
- Vehicles of three types, with seat limits by type.
- Fare rules per vehicle type, with a legal fare ceiling that admins cannot change.
- Ride life cycle with guarded status changes.
- Shared rides. Riders have their own seat, pickup PIN, fare and state.
- Route offers ("going this way") and join requests (a rider asks, or a driver invites).
- Ratings, support cases, strikes and appeals, with separation of duties.
- An append-only audit log.
- Demo data that loads on first start.

## Top quality goals

| Priority | Goal | What it means here |
|---|---|---|
| 1 | Data integrity | Invalid data is refused by the database, even if application code has a bug. |
| 2 | Correct money | Fares are exact integer paisa and never exceed the legal ceiling. |
| 3 | One winner for a seat | Two requests for the last seat cannot both succeed. |
| 4 | Easy, repeatable setup | One command starts the same schema for every team member. |
| 5 | Secrets stay out | Password hashes and pickup PINs are never selected by default or stored in the audit log. |

## Stakeholders

| Role | Interest |
|---|---|
| Database developers (maintainers of this repo) | Keep the schema, the tests and the image correct and published. |
| Backend developers (NestJS, separate repo) | Use the TypeORM entities and the rules. Pin the image version. |
| Frontend developers and testers | Run the database with one command. Use the demo accounts. |
| Reviewers and course staff | Read the design, the rules and the tests without access rights. The README says the repo is public for this purpose. |

## Related documents
- [Requirements and traceability](../requirements/traceability-matrix.md)
- [Architecture decisions](../adr/README.md)
- [Repository README](../../README.md)
