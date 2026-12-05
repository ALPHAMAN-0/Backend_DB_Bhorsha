# C4 Deployment: where the containers run

This supplementary diagram shows the three places where the database and its image live: the developer machine (or a demo machine) that runs the containers, Docker Hub that serves the published image, and the CI runner that builds and verifies it. It is for developers and operators.

```mermaid
flowchart TB
    subgraph devNode ["Developer machine [Deployment node: Docker Desktop or Docker Engine]"]
        dbI[("<b>PostgreSQL Database</b><br/>[Container: bhorsha-db]")]
        pgaI["<b>pgAdmin</b><br/>[Container: bhorsha-pgadmin]<br/>Only with docker-compose.yml"]
        volI[("<b>Data Volume</b><br/>[Container: pgdata]")]
        localArt["<b>bhorsha-db:dev</b><br/>[Artifact: local build from ./db]"]
    end

    subgraph hubNode ["Docker Hub [Deployment node: container registry]"]
        imgArt["<b>siam001/bhorsha-db</b><br/>[Artifact: tags 2.0.0, 2.0, latest]"]
    end

    subgraph ciNode ["CI runner [Deployment node: GitHub Actions ubuntu-latest]"]
        buildI["<b>Image Build Pipeline</b><br/>[Container: Docker Buildx]"]
    end

    imgArt -->|"Is pulled and started as<br/>[docker pull over HTTPS]"| dbI
    localArt -->|"Is started as<br/>[docker compose up --build]"| dbI
    dbI -->|"Writes files to<br/>[volume mount]"| volI
    pgaI -->|"Connects to<br/>[PostgreSQL protocol]"| dbI
    buildI -->|"Pushes the amd64 and arm64 image to<br/>[HTTPS registry API]"| imgArt

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class dbI,volI,pgaI,buildI c4container
    class localArt,imgArt c4artifact
    style devNode fill:none,stroke:#444444
    style hubNode fill:none,stroke:#444444
    style ciNode fill:none,stroke:#444444
```

Legend: see the [C4 README](README.md). Artifacts (the image and the local build) are the white boxes with a dashed blue border; the containers run from them.

## Elements

| Element | Type | Where | Responsibility |
|---------|------|-------|----------------|
| PostgreSQL Database | Container | Developer machine | Runs the image. Healthy only after the first-start scripts have loaded the schema and the demo data |
| Data Volume | Data store | Developer machine | Named volume `pgdata`. Deleted by `docker compose down -v` |
| pgAdmin | Container | Developer machine | Optional admin UI on port 5050. Desktop mode, no login (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)) |
| Image Build Pipeline | Container | CI runner (or the developer machine) | Runs the two-stage build. Pushes on `db-v` tags and manual runs |
| bhorsha-db:dev | Artifact | Developer machine | Built by `docker compose up -d --build` from `./db` |
| siam001/bhorsha-db | Artifact | Docker Hub | The published multi-arch image, pinned by version for teammates |

## Notes

- **Hosting:** Not applicable: the repository has no cloud, server or hosting configuration. The database runs on a developer or demo machine with Docker.
- **Ports:** the database is published on host port `DB_PORT` (default 5433), pgAdmin on `PGADMIN_PORT` (default 5050). Neither is bound to a specific host address in the compose files (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03).
- **Hub compose files** (`docker-compose.hub.yml`, `run-on-any-pc/docker-compose.yml`) run only the database, from the image named in `DB_IMAGE`.

**Evidence:** `docker-compose.yml`, `docker-compose.hub.yml`, `run-on-any-pc/docker-compose.yml`, `db/Dockerfile`, `.github/workflows/publish-db-image.yml`, `pgadmin/servers.json`, `README.md` (sections 3, 4 and 9).
