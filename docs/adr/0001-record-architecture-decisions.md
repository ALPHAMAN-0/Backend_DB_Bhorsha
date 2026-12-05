# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the day this record set was written.

## Context
The repository has no decision records. Its design choices are visible only in the README (section 7.3 "Design decisions" and section 3 "How I pushed the database to Docker Hub") and in code comments in `db/init/01_schema.sql` and `src/database/typeorm.config.ts`. The README is long (about 800 lines) and mixes usage guides with design reasons. Other Bhorsha repositories (backend and frontend) are separate and cannot be seen from here.

## Decision
We record each architecture decision as a numbered Markdown file in `docs/adr/`, using the Nygard format from adr.github.io. An accepted ADR is never rewritten. A later decision supersedes it with a new ADR.

## Alternatives Considered
### Alternative 1: Keep decisions only in the README
- **Pros**: One file, already exists.
- **Cons**: The README mixes setup steps with reasons. Decisions have no status or date, and they cannot be superseded cleanly.
- **Why not**: The README is already long, and it covers usage, not the history of choices (inferred).

### Alternative 2: Keep decisions in an external wiki
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code. It can drift from the SQL and the images.
- **Why not**: The repository rules put docs next to the code (inferred).

### Alternative 3: Do not record decisions
- **Pros**: No upkeep.
- **Cons**: Reasons for rules such as "the database refuses an oversold seat" are lost when the team changes.
- **Why not**: Not acceptable for a system with fixed legal and money rules (inferred).

## Consequences
### Positive
- Each important choice has a number, a status and a reason.
- Reviewers can see which decisions the schema depends on.

### Negative
- Authors must write an ADR for each new architectural choice.

### Risks
- ADRs go stale if pull requests change architecture without adding a record. The docs rules in `docs/README.md` ask for an ADR in the same pull request.
