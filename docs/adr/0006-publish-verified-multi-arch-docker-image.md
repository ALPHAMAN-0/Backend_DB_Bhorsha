# ADR-0006: Publish a verified multi-architecture database image to Docker Hub

**Date**: 2026-11-11
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the first published version (1.0.0) in the README version history. The original decision date is unknown.

## Context
Teammates, a demo machine and the backend team need the database without installing SQL tools. The README section 3 says the team uses Windows PCs (amd64) and Apple Silicon Macs (arm64). The README section 6 says a public image needs no Docker Hub login. The schema must be tested before anyone uses it.

## Decision
We build one image from `db/Dockerfile` in two stages. Stage 1 starts a throwaway PostgreSQL, loads the SQL and runs the test scripts with `db/build-verify.sh`. Stage 2 copies only the SQL files into the final image. The image is published to Docker Hub as `siam001/bhorsha-db` for amd64 and arm64, with tags for the exact version, the minor version and `latest`. The GitHub Actions workflow `.github/workflows/publish-db-image.yml` runs the same build on pull requests and publishes on `db-v` tags.

## Alternatives Considered
### Alternative 1: Share SQL files and tell each person to run them
- **Pros**: No registry needed.
- **Cons**: Each person needs `psql` and the right order of files. Results differ by machine.
- **Why not**: The README goal is "You need no SQL files and you don't build anything."

### Alternative 2: Private Docker Hub or private registry image
- **Pros**: The image is not public.
- **Cons**: Every teammate needs an account and a login.
- **Why not**: The README section 6 gives this as the reason for a public image.

### Alternative 3: Build locally only, with docker compose
- **Pros**: No publishing.
- **Cons**: Each machine builds its own image, and the versions can differ.
- **Why not**: Kept for database developers only. `docker-compose.yml` builds locally. Teammates use `docker-compose.hub.yml` (README section 5).

## Consequences
### Positive
- A broken schema or seed fails the build before anything is pushed.
- Pinned tags give the same schema to everyone.

### Negative
- The image and the repo are public. The demo password is public on purpose.

### Risks
- The `latest` tag moves. `run-on-any-pc/docker-compose.yml` uses `latest` by default, while the root `.env.example` pins `2.0.0`.
- The 2.0.0 image carries the label `licenses=UNLICENSED`, because it was built before the MIT license was added (README section 13).
