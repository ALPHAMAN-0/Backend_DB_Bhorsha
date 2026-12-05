---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The design choices are visible only in the README (section 7.3 "Design decisions" and section 3 "How I pushed the database to Docker Hub") and in code comments in `db/init/01_schema.sql` and `src/database/typeorm.config.ts`. The README is long and mixes usage guides with design reasons. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes that alter the architecture include a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short and widely known.
* Bad, because it has no standard sections for options and consequences, so the options and trade-offs tend to be left out (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and can drift from the SQL and the images (inferred).

### No written records

* Good, because there is no upkeep.
* Bad, because the reasons for rules such as "the database refuses an oversold seat" are lost when the team changes (inferred).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which was written the same day as the first set of records. The decision to record architecture decisions was first recorded in git in commit `25230e0` on 2026-12-05, so that is the date above. This version was converted to MADR on 2026-12-06. Evidence: `docs/README.md`, `README.md` (sections 3 and 7.3), `db/init/01_schema.sql`. MADR: https://adr.github.io/madr/
