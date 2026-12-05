# 10. Quality Requirements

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
    C --> C2["Exact money in paisa"]
    S --> S1["Secrets not selected or logged: QS-4"]
    M --> M1["One schema source"]
    M --> M2["Build gate blocks broken images: QS-5"]
    O --> O1["One-command start: QS-6"]
    O --> O2["Healthcheck after load"]
```

## Quality scenarios

The scenarios describe the behaviour the repo's tests check. The status column says whether a test in this repo covers the scenario. The tests are SQL. Nothing in this review ran them.

| ID | Quality | Stimulus | Expected response | Verified by | Status |
|---|---|---|---|---|---|
| QS-1 | Integrity | An update sets `seats_free` below zero on a ride. | The database refuses it with `ck_rides_seats_free`. | `db/scripts/constraint-tests.sql` ("last seat" test) | Covered |
| QS-2 | Concurrency | Two accept requests for one ride, one after the other in the test. | The first updates one row. The second updates zero rows, and the API returns 409. | `db/scripts/constraint-tests.sql` ("accept race" test) | Partly covered: the test runs in sequence, not in parallel. |
| QS-3 | Correctness | An admin sets a car base fare above the legal ceiling. | The database refuses it with `ck_fare_rules_within_ceiling`. The ceiling itself cannot change. | `db/scripts/constraint-tests.sql` (pricing tests) | Covered |
| QS-4 | Privacy | A password key is written to the audit log, or a passenger PIN is read by default. | The audit log refuses the write. The PIN is not selected unless asked for. | `db/scripts/constraint-tests.sql` ("audit log never stores a password" test). The `select: false` setting is not tested. | Partly covered |
| QS-5 | Maintainability | A seed row breaks a rule, or a stored total is wrong. | `docker build` fails at stage 1. Nothing is pushed. | `db/build-verify.sh`, `db/scripts/verify.sql`, CI on pull requests | Covered by the build, not run in this review |
| QS-6 | Usability | A teammate starts the database on a new machine. | One command. The README says the container is "healthy" after about 10 seconds. | Not tested. Documented in `README.md` section 1. | Not tested |

## Measures not in the repo
The repo does not state performance targets, availability targets or data volumes. The README gives no timings other than the 10-second healthcheck note. These are not invented here. See the [risks](11-risks-and-technical-debt.md) list for what is missing.

## Related
- [Requirements and traceability](../requirements/traceability-matrix.md)
- [Crosscutting concepts](08-crosscutting-concepts.md)
