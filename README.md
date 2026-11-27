# StockBridge Showcase

StockBridge is a multi-tenant SaaS product built for Brazilian sellers who manage inventory, fulfill orders, and sell on Mercado Livre. This case study follows a real engineering problem from listing to fulfillment: how to turn an eligible marketplace order into a traceable stock deduction when notifications can arrive twice or processing can fail midway.

![StockBridge dashboard showing inventory summaries, low-stock indicators, and sales panels](assets/screenshots/dashboard.png)

**Product stage:** Deployable MVP for controlled early access. Live operation and customer adoption remain unverified for this showcase.

[Live website](https://stockbridge.com.br) · [Vinicius Augusto de Jesus on LinkedIn](https://www.linkedin.com/in/vinicius-augusto-de-jesus)

## Engineering highlight · Webhook reliability

StockBridge persists each incoming Mercado Livre event before acknowledging receipt. Processing continues inside the Next.js runtime after the response. A conditional claim coordinates concurrent attempts on the same event record, while a durable record of the applied sale prevents separate deliveries from deducting stock twice.

The local order, guarded stock deduction, movement history, and record of the applied sale commit in one PostgreSQL transaction. A database constraint also protects against negative stock.

| Example with 10 units on hand and an order for 3 | Final balance |
| --- | --- |
| Successful processing commits the deduction and its linked movement. | **7 units** |
| A duplicate delivery arrives after the sale commits. | **7 units** |
| In a separate run, the initial attempt fails before commit and all associated writes roll back. | **10 units** |

[Read the webhook reliability case study](docs/webhook-reliability.md)

## Product preview

The Brazilian Portuguese interface is shown with test data. Expand a workflow to see the relevant screens.

<details>
<summary>Catalog and inventory history</summary>

![Product catalog with SKUs, prices, and quantities](assets/screenshots/product-catalog.png)

![Stock movement history with a deduction linked to a manual order](assets/screenshots/stock-movement.png)

</details>

<details>
<summary>Mercado Livre connection, listing import, and event history</summary>

![Marketplace connections showing an active Mercado Livre integration](assets/screenshots/marketplace-integration.png)

![Mercado Livre import screen indicating that all loaded listings are mapped](assets/screenshots/listing-import.png)

![Webhook event history with an empty event list](assets/screenshots/webhook-events.png)

</details>

<details>
<summary>Order management and picking</summary>

![Orders table showing a pending manual order](assets/screenshots/order-management.png)

![Picking card showing the item and quantity to pick](assets/screenshots/order-picking.png)

</details>

Sellers can browse and selectively import Mercado Livre listings. Eligible paid orders create local orders and apply stock deductions to mapped products. Outbound quantity publishing and scheduled reconciliation remain unverified.

## Architecture and stack

```mermaid
flowchart LR
    Browser["Browser"] -->|Pages and application requests| App["Next.js application"]
    App -->|Tenant-scoped reads and writes| DB[("PostgreSQL")]
    ML["Mercado Livre"] -->|Order webhooks| App
    App -->|Authenticated listing and order reads| ML
```

StockBridge is a layered Next.js monolith with server-rendered pages, interactive React components, and API route handlers. Services coordinate business operations, and repositories encapsulate data access. The application enforces tenant scope over shared PostgreSQL tables.

| Area | Technologies |
| --- | --- |
| Application | TypeScript, Node.js 22, Next.js 16 App Router, React 19 |
| UI | Tailwind CSS 4, Recharts |
| Data | PostgreSQL 15 in Compose and CI, Prisma 7 |
| Authentication and logging | NextAuth, Pino |
| Testing and delivery | Vitest, React Testing Library, Docker Compose, Caddy, GitHub Actions |

## Testing and quality

The test suite includes Vitest unit and route tests, React component tests, and PostgreSQL integration scenarios for tenant isolation, concurrent stock updates, duplicate deliveries, rollback, and recovery. GitHub Actions is configured to run tests and build a production image. The scenarios were reviewed for this showcase without running the suite.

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
