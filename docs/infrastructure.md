# Infrastructure

[Showcase overview](../README.md)

The repository defines a Linux deployment using Docker Compose. A multi-stage Node.js build uses locked dependencies to produce the application image. Startup applies Prisma migrations. Compose defines the application, PostgreSQL, and Caddy, which reverse proxies public HTTPS traffic.

## Deployment topology

```mermaid
flowchart LR
    Browser["Web browser"] -->|HTTPS| Proxy
    ML["Mercado Livre"] -->|HTTPS webhooks| Proxy
    CI["GitHub Actions"] -->|SSH deployment| Host
    subgraph Host["Linux host with Docker Compose"]
        Proxy["Caddy reverse proxy"] --> App["Next.js application"]
        App --> DB[("PostgreSQL")]
        DB --> Storage[("Persistent storage")]
    end
    App -->|Authenticated API requests| ML
```

## Health and delivery

PostgreSQL has a readiness check. The application health check runs a lightweight database query and returns an uncached response that reflects database availability.

GitHub Actions normally generates Prisma Client, runs unit tests, migrates a PostgreSQL service database, runs integration tests, and builds a production image on pull requests and pushes targeting the main branch. A workflow-only push can bypass the test job. Eligible pushes deploy over SSH and rebuild the Compose application on the Linux host. Post-deploy HTTP smoke gating and automated rollback remain unverified.

## Persistence, backup, and recovery

Compose configures persistent PostgreSQL storage. The repository includes a logical backup script, systemd service and timer definitions, and an isolated restore procedure. The recovery runbook records a local exercise and describes an off-host backup design.

| Area | Evidence and verification status |
| --- | --- |
| HTTPS | Caddy is configured for automatic HTTPS. Live certificate issuance and renewal remain unverified. |
| Deployment | The SSH workflow and smoke-test notes exist. Live deployment and current service health were outside the assessment. |
| Backup | Backup tooling, scheduling definitions, and restore instructions exist. Active production scheduling, off-host retention, and production restore readiness remain unverified. |

[Testing and CI](testing.md)
