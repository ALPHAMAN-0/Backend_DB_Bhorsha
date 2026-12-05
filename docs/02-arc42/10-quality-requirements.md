# 10. Quality Requirements

This section turns the quality goals of [§1](01-introduction-and-goals.md) into scenarios that can be checked. The scenarios describe the behaviour the repository's tests check. Nothing in this review ran the tests.

## Quality tree

```mermaid
flowchart LR
    Q["Quality of the Bhorsha database"]
    Q --> R["Reliability"]
    Q --> C["Correctness"]
    Q --> S["Security and privacy"]
    Q --> M["Maintainability"]
    Q --> O["Operability and usability"]

    R --> R1["Data integrity: QS-1"]
    R --> R2["One winner for a seat: QS-2"]
    C --> C1["Legal fare ceiling: QS-3"]
    C --> C2["Exact money in paisa (NFR-05)"]
    S --> S1["Secrets not selected or logged: QS-4"]
    M --> M1["One schema source (NFR-06)"]
    M --> M2["Build gate blocks broken images: QS-5"]
    O --> O1["One-command start: QS-6"]
    O --> O2["Healthcheck after load (NFR-07)"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is a real number only where the repository states one. Otherwise it is `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|---|---|---|---|---|
| QS-1 | Integrity | An update sets `seats_free` below zero on a ride. The database refuses it with `ck_rides_seats_free`. | Target not defined. The test refuses the write (`last seat` test). | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-2 | Concurrency | Two accept requests for one ride, one after the other in the test. The first updates one row. The second updates zero rows, and the API returns 409. | Target not defined. Parallel timing is not tested. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-3 | Correctness | An admin sets a car base fare above the legal ceiling. The database refuses it with `ck_fare_rules_within_ceiling`. The ceiling itself cannot change. | Target not defined. The ceiling values are data, and their source is not in the repository (see [§11](11-risks-and-technical-debt.md), R-09). | [FR-04](../05-rtm/README.md#functional-requirements), [NFR-05](../05-rtm/README.md#non-functional-requirements) |
| QS-4 | Privacy | A password key is written to the audit log, or a passenger PIN is read by default. The audit log refuses the write. The PIN is not selected unless asked for. | Target not defined. | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-5 | Maintainability | A seed row breaks a rule, or a stored total is wrong. `docker build` fails at stage 1. Nothing is pushed. | Target not defined. The gate runs on every pull request that changes `db/**`. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-6 | Usability | A teammate starts the database on a new machine with one command. The README says the container is "healthy" after about 10 seconds. | About 10 seconds (README claim, not measured here). | [FR-18](../05-rtm/README.md#functional-requirements) |

## Verification status per scenario

- **QS-1:** covered by the constraint test for `ck_rides_seats_free` (the "last seat" test in `db/scripts/constraint-tests.sql`).
- **QS-2:** partly covered. The "accept race" and "last-seat race" tests run one after another, not in parallel.
- **QS-3:** covered by the pricing tests in `db/scripts/constraint-tests.sql`.
- **QS-4:** partly covered. The audit-log test is there. The `select: false` setting is not tested.
- **QS-5:** covered by the build gate (`db/build-verify.sh`, `db/scripts/verify.sql`), which runs in CI for pull requests that change `db/**`. Not run in this review.
- **QS-6:** not tested. Documented in `README.md` section 1.

## Measures not in the repository

The repository does not state performance targets, availability targets or data volumes. The README gives no timings other than the 10-second healthcheck note. These are not invented here. See the [risks](11-risks-and-technical-debt.md) list for what is missing.

## Related

- [Requirements and traceability](../05-rtm/README.md)
- [Crosscutting concepts](08-crosscutting-concepts.md)

**Evidence:** `db/scripts/constraint-tests.sql`, `db/scripts/verify.sql`, `db/build-verify.sh`, `db/Dockerfile`, `README.md` (sections 1 and 11), `src/database/entities/ride.entity.ts`.
