# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as a set of maps at different zoom levels, like a map service. Each level answers a different question, and each page below is one level.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The database as one box, its users and the external systems it talks to | Everyone |
| 2 | [Containers](02-container.md) | The runnable parts (PostgreSQL, the data volume, pgAdmin, the build pipeline, the data access library) and how they talk | Technical people |
| 3 | [Components](03-component.md) | The main parts inside the database schema and inside the data access library | Developers |
| 4 | [Code](04-code.md) | The core entities and their fields | Developers, only where it helps |
| + | [Deployment](05-deployment.md) | Where the containers run: a developer machine, Docker Hub, the CI runner | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. It is not the same as a Docker container, although here most containers are Docker containers.

## Names used on every page

These names are used the same way in the C4 pages, in arc42, in the ADRs and in the RTM.

| Name | Type | What it is |
|------|------|------------|
| Developer | Person | Runs the database locally and checks it with SQL tools |
| Bhorsha Database | Software system | This repository: schema, rules, demo data and image |
| PostgreSQL Database | Container | PostgreSQL 16 running the image `bhorsha-db` |
| Data Volume | Data store | Docker named volume `pgdata` holding the database files |
| pgAdmin | Container | pgAdmin 4 web UI, in the build compose file only |
| Image Build Pipeline | Container | Two-stage Dockerfile and `build-verify.sh`, run locally or in CI |
| Data Access Library | Container | Files in `src/database/` that are copied into the backend |
| Bhorsha Backend | External system | NestJS API in a separate repository, uses the data access library |
| Database Client Tools | External system | psql, pgAdmin in a browser, DBeaver and similar tools |
| Docker Hub | External system | Container registry that serves `siam001/bhorsha-db` |
| GitHub Actions | External system | CI service that runs the build workflow |
| Docker Compose | Deployment tool | Starts the containers from the compose files |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Dark blue is a person, blue is this system, light blue is a container, light blue-grey is a component and grey is an external system. Dashed boxes are boundaries.

## Notation rules

1. **Every element** shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. **Every arrow** points one way and has a label: what it does (a verb phrase) and the protocol or technology.
3. **Every diagram** has a heading that says its level and scope.
4. **At most about 15 to 20 elements** per diagram. Larger areas are split.
5. **Same names everywhere.** See the names list above.
6. **Only what exists.** Every element and arrow is backed by code, config or documentation in the repo. Platform behaviour that the code does not call directly is marked `(inferred)`.
