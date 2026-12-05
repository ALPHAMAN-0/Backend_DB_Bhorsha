---
status: accepted
date: 2026-11-13
decision-makers: project maintainers
---

# Publish a verified multi-architecture database image to Docker Hub

## Context and Problem Statement

Teammates, a demo machine and the backend team need the database without installing SQL tools. The README section 3 says the team uses Windows PCs (amd64) and Apple Silicon Macs (arm64). The README section 6 says a public image needs no Docker Hub login. The schema must be tested before anyone uses it. How should the database be distributed?

## Decision Drivers

* Anyone starts the same schema with one command.
* No account or login needed for teammates.
* A broken schema or seed must not be published.

## Considered Options

* Build one image from `db/Dockerfile`, test it in stage 1, publish it to Docker Hub for amd64 and arm64 (chosen)
* Share the SQL files and tell each person to run them
* A private Docker Hub or private registry image
* Build locally only, with docker compose

## Decision Outcome

Chosen option: "One verified multi-arch image on a public Docker Hub account", because the README goal is "You need no SQL files and you don't build anything", and a public image needs no login. The image is built from `db/Dockerfile` in two stages. Stage 1 starts a throwaway PostgreSQL, loads the SQL and runs the test scripts with `db/build-verify.sh`. Stage 2 copies only the SQL files into the final image. The image is published as `siam001/bhorsha-db` for amd64 and arm64, with tags for the exact version, the minor version and `latest`. The GitHub Actions workflow `.github/workflows/publish-db-image.yml` runs the same build on pull requests and publishes on `db-v` tags.

### Consequences

* Good, because a broken schema or seed fails the build before anything is pushed.
* Good, because pinned tags give the same schema to everyone.
* Bad, because the image and the repository are public. The demo password is public on purpose (the README says so).
* Bad, because the `latest` tag moves. `run-on-any-pc/docker-compose.yml` uses `latest` by default, while the root `.env.example` pins `2.0.0` (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-12).
* Bad, because the 2.0.0 image carries the label `licenses=UNLICENSED`, which was set before the MIT license was added (README section 13).

### Confirmation

`.github/workflows/publish-db-image.yml` builds both platforms and runs the gate in stage 1 before it pushes. Pull requests change nothing on Docker Hub (`PUSH` is false for them).

## Pros and Cons of the Options

### Share the SQL files and tell each person to run them

* Good, because no registry is needed.
* Bad, because each person needs `psql` and the right order of files, and results differ by machine.

### A private Docker Hub or private registry image

* Good, because the image is not public.
* Bad, because every teammate needs an account and a login. The README (section 6) gives this as the reason for a public image.

### Build locally only, with docker compose

* Good, because nothing is published.
* Bad, because each machine builds its own image, and the versions can differ. It is kept for database developers only: `docker-compose.yml` builds locally, and teammates use `docker-compose.hub.yml` (README section 5).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `db/Dockerfile`, `db/build-verify.sh`, `.github/workflows/publish-db-image.yml`, `docker-compose.hub.yml`, `README.md` (sections 3, 5, 6 and 13). The original reasoning was not recorded; points marked (inferred) are reconstructed. The date is the first git evidence (commit `4b29620`, 2026-11-13). The README version history gives 2026-11-11 for the first published version (1.0.0), before the first commit of this repository.
