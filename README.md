# StockBridge Showcase

StockBridge is a Brazilian Portuguese SaaS application for inventory and order management. This engineering case study follows a Mercado Livre order from listing mapping to a traceable local stock deduction.

**Product stage:** The implementation supports a deployable MVP for controlled early access. Live operation and customer adoption were outside the scope of the technical assessment.

[Live website](https://stockbridge.com.br) · [Vinicius Augusto de Jesus on LinkedIn](https://www.linkedin.com/in/vinicius-augusto-de-jesus)

## Business problem

Sellers need to match marketplace listings to local products, keep stock accurate as orders arrive, and trace each change back to its cause. A marketplace can deliver the same notification more than once. If each delivery deducts stock, the local balance can drift even when the seller fulfilled only one order.

## Core capabilities

- Manage a tenant-scoped catalog, stock balances, low-stock thresholds, and movement history.
- Create manual orders, update fulfillment status, and use a dedicated picking view.
- Connect Mercado Livre, browse active listings, and import selected items or maintain product mappings.
- Create local orders and linked stock movements from eligible paid Mercado Livre orders.
- Administer tenant users and control access by module.

Marketplace activity drives local stock changes for supported events. Outbound quantity publishing and scheduled reconciliation remain unverified. See [Marketplace integration](docs/marketplace-integration.md) for scope.

## Architecture and stack

StockBridge runs as a layered Next.js monolith. Server-rendered pages and interactive React components share the application with API route handlers. Services coordinate business operations, and repositories encapsulate data access. PostgreSQL tables are shared across tenants, with application-enforced scoping.

| Area | Technologies |
| --- | --- |
| Application | TypeScript, Node.js 22, Next.js 16 App Router, React 19 |
| UI | Tailwind CSS 4, Recharts |
| Data | PostgreSQL 15 in Compose and CI, Prisma 7 |
| Authentication and logging | NextAuth, Pino |
| Testing and delivery | Vitest, React Testing Library, Docker Compose, Caddy, GitHub Actions |

## Engineering highlight · Webhook reliability

StockBridge records an incoming Mercado Livre event before acknowledging it. Processing then continues inside the application runtime. Conditional claims coordinate attempts, while a durable record of the applied sale prevents separate deliveries from deducting stock twice.

With **10 units** on hand, a paid order for **3 units** leaves **7**. A duplicate leaves **7**. If the original attempt fails after writing the deduction but before commit, the balance stays at **10** and the associated order and movements roll back. A guarded database update and a nonnegative-stock constraint protect the balance.

[Read the webhook reliability case study](docs/webhook-reliability.md)

## Testing and quality

Vitest covers business logic and route handlers, React Testing Library covers UI behavior, and PostgreSQL integration tests exercise concurrency, tenant isolation, duplicate deliveries, rollback, and recovery. GitHub Actions is configured to run tests and build a production image. The assessment inspected test scenarios without executing them.

## Documentation

| Document | Focus |
| --- | --- |
| [Webhook reliability](docs/webhook-reliability.md) | Duplicate delivery, concurrency, rollback, and traceability |
| [Architecture](docs/architecture.md) | Application layers and tenant boundaries |
| [Marketplace integration](docs/marketplace-integration.md) | OAuth, listing import, and inbound orders |
| [Infrastructure](docs/infrastructure.md) | Deployment topology, CI/CD, and recovery procedures |
| [Testing](docs/testing.md) | Test layers and critical scenarios |
| [Engineering decisions](docs/engineering-decisions.md) | Observed choices and their trade-offs |

StockBridge is a commercial product. Its application source code is private.
