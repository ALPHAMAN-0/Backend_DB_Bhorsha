# Documentation

Documentation for the Bhorsha database in this repository (`Backend_DB_Bhorsha`). The main project overview is in the [repository README](../README.md).

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation: 12 sections, one file each |
| [adr/](adr/README.md) | Architecture decision records, numbered, with a [template](adr/template.md) |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement, its design, its code and its tests |

The Bhorsha backend and frontend are separate repositories. They are documented there.

## Docs as code

These rules apply to every change in this repository.

1. **Docs live in the repo, next to the code.** They are Markdown files under `docs/`.
2. **Diagrams are Mermaid.** They are written as text inside Markdown, so they render on GitHub and are reviewed like code.
3. **Docs change in the same pull request as the code they describe.** A change to `db/init/`, `db/scripts/`, `src/database/` or the compose files updates the affected docs in that pull request.
4. **New architectural decisions get a new ADR.** Do not rewrite an accepted ADR. If a decision changes, write a new ADR that supersedes the old one, and mark the old one as superseded.
5. **Each new requirement gets a row in the RTM.** Add the design link, the code path, the test path and the status. Every backticked path in the matrix must exist.
6. **Facts come from the code.** If a value cannot be shown from the repo, mark it `(inferred)` or leave it out.

## Checking the docs

Before a pull request is opened:

- every file linked from `docs/` exists,
- every backticked path in the RTM exists in the repo,
- the constraint names in arc42 section 8 match the names in `db/init/01_schema.sql`,
- Mermaid diagrams render on GitHub (preview the Markdown file in the pull request).
