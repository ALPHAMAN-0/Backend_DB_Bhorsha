# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or pull request) as the code change.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a decision updates the docs in the same commit (or pull request). The owner commits straight to `main`, so the docs and the code land together.
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files, no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in [03-c4-model](../03-c4-model/README.md); arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the [RTM](../05-rtm/README.md). An ID never changes or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets.** Docs name environment variables, never their values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The full architecture, 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

The code is in `db/` (the image: SQL, test scripts, Dockerfile), `src/` (TypeORM files copied into the backend), `docker-compose*.yml`, `run-on-any-pc/` and `.github/workflows/`.

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New database rule, table, column or trigger (a new numbered file in the `db/init/` folder, or a migration) | C4 Level 3 (schema modules). arc42 §5 and §8. RTM row. |
| Schema change to the frozen file `db/init/01_schema.sql` | Not allowed after v2.0.0. Write a new file instead (see [ADR-0004](../04-adr/0004-schema-as-plain-sql-with-typeorm-baseline.md)). |
| New or changed SQL test in `db/scripts/` | RTM Verification column. arc42 §10 scenarios. |
| New or changed entity, migration or connection setting in `src/database/` | C4 Level 3 (data access library). arc42 §5. C4 Level 4 if the domain model changes. |
| New feature or user-visible behaviour | RTM: new row. arc42 §6 if it adds an important flow. |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4. |
| New framework, library, database or service | New ADR. arc42 §4. C4 Level 2. |
| New external system or API | C4 Level 1. arc42 §3. |
| Dockerfile, compose file, CI workflow or environment variable | arc42 §7. C4 deployment diagram. |
| Auth, logging, error mapping or validation change | arc42 §8. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Change the code and the affected docs together, in the same commit (or pull request) as the code change.
2. For an architectural decision, copy [template.md](../04-adr/template.md) to the next free number, set `status: proposed` while it is drafted, and set `status: accepted` when it is committed. Add the row to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
3. Check the image build gate. It runs on every pull request that changes `db/**` (see Automated checks).
4. Go through the review checklist below before the commit goes to `main`.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed`, then `accepted` (or `rejected`), later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.

## Updating the RTM

- New requirement: new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or the plain words None (no automated test)).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.
- The test labels in `db/scripts/constraint-tests.sql` cite requirement labels from the architecture document (for example `FR-HO-2`). Those labels are kept in the RTM Verification column.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the notation in [the C4 README](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility; every arrow has a label.
- Use the same names for the same things in every diagram and page (the names list is in the C4 README).

## Style guide

- Plain English, short sentences, present tense ("The database refuses the write").
- Relative links between docs files. Repository paths in backticks: `db/init/01_schema.sql`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist (for every commit or pull request)

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data. No value from `.env` or from a seed file is copied into the docs.

## Automated checks

Run by the repository:

| Check | Where | What it does |
|-------|-------|--------------|
| Image build gate | `db/build-verify.sh`, called from `db/Dockerfile` | Loads `db/init/*.sql` into a throwaway PostgreSQL, runs `db/scripts/verify.sql` (must print ALL CHECKS PASSED) and `db/scripts/constraint-tests.sql` (must report 0 failed). A failure stops the build. |
| CI | `.github/workflows/publish-db-image.yml` | Runs the gate on pull requests that change `db/**` and on `db-v*` tags. Pushes to Docker Hub only on tags or manual runs. |

Not set up in the repository yet. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
