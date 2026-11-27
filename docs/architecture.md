# Architecture

[Showcase overview](../README.md)

StockBridge is a layered Next.js monolith. One application serves the Brazilian Portuguese UI, handles application APIs, and receives marketplace notifications.

## System context

```mermaid
flowchart LR
    Seller["Seller or tenant operator"] --> Browser["Web browser"]
    Admin["Platform administrator"] --> Browser
    Browser --> App["StockBridge application"]
    App --> DB[("Shared PostgreSQL database")]
    ML["Mercado Livre"] -->|Webhook notifications| App
    App -->|Authenticated marketplace reads| ML
```

## Application components

```mermaid
flowchart TD
    Browser["Web browser"] --> Pages
    Browser --> UI
    Marketplace["Mercado Livre"] --> Routes
    subgraph Runtime["Next.js application runtime"]
        Pages["Server-rendered pages"]
        UI["Interactive React components"]
        Routes["API route handlers"]
        Access["Session, module, or webhook checks"]
        Services["Business services"]
        Repos["Repositories"]
        Prisma["Prisma data access"]
        UI --> Routes
        Pages --> Access
        Routes --> Access
        Access --> Services
        Access --> Repos
        Services --> Repos
        Repos --> Prisma
        Services -->|Webhook orchestration| Prisma
        Routes -->|Listing import| Prisma
    end
    Prisma --> DB[("PostgreSQL")]
```

Server-rendered pages can read through services or repositories after access checks. Interactive components call route handlers for operations such as editing products and importing listings. Services implement business rules and coordinate marketplace operations. Repositories encapsulate Prisma queries and transactional writes. Listing import and webhook orchestration also access Prisma directly.

## Authentication and tenant isolation

NextAuth credentials sign-in uses JWT sessions. Session and module checks govern tenant operations. Global administration and delegated tenant user management use distinct access paths, with tenant and module restrictions on delegated management.

StockBridge uses shared PostgreSQL tables with tenant identifiers. Tenant routes derive scope from the authenticated session, and data access applies tenant predicates. Marketplace events resolve tenant scope through the seller integration and verify the marketplace order identity. Database uniqueness rules scope SKUs to the tenant and integrations to the tenant and marketplace.

Tenant isolation is primarily enforced by the application. Database row-level security was outside the verified architecture.

## Trade-offs

A single deployment keeps application changes and database migrations coordinated. Post-response processing shares the web application's runtime and lifecycle. Shared tables simplify schema management while making correct authorization and consistent tenant scoping important across all data access paths.

[Engineering decisions](engineering-decisions.md) · [Deployment topology](infrastructure.md)
