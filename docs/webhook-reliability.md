# Webhook reliability

[Showcase overview](../README.md) · [Marketplace integration](marketplace-integration.md)

Mercado Livre can deliver multiple notifications for one order. Separate deliveries may reach the application at the same time, and an individual attempt can fail after writing a deduction. StockBridge protects the local balance by recording deliveries and making the sale effect atomic and idempotent.

## Intake and processing

The route validates the notification signature and persists the event before sending an acknowledgement. If persistence fails, it returns a retryable server response. Acknowledgement confirms receipt. Next.js schedules the first processing attempt after the response, inside the same application runtime.

A conditional update claims the recorded event for processing. Finalization checks that the attempt still owns the claim. This coordinates competing attempts on one delivery record. Multiple records can still refer to the same sale, so the database also enforces a unique business-effect identity scoped to the tenant, seller, external order, and effect type. Supported sale topics share one identity, and returns use a separate effect type.

After checking eligibility and resolving product mappings against authoritative order details, the processor commits the effect record, local order, inventory deductions, stock movements, and successful event completion in one PostgreSQL transaction. A guarded update deducts stock only when sufficient units remain. A database constraint also enforces a nonnegative balance.

## Successful processing

In this synthetic example, a mapped product has **10 units** on hand and an eligible paid order requests **3 units**. The committed balance is **7 units**. The linked movement records the deduction against the local order.

```mermaid
sequenceDiagram
    participant ML as Mercado Livre
    participant App as Next.js application
    participant DB as PostgreSQL
    ML->>App: Deliver order notification
    App->>App: Validate signature
    App->>DB: Record delivery
    DB-->>App: Delivery persisted
    App-->>ML: Acknowledge receipt
    Note over App: Processing continues after the response
    App->>DB: Claim delivery conditionally
    App->>ML: Fetch authoritative order details
    ML-->>App: Return eligible paid order
    App->>DB: Commit effect, order, deduction, movement, and completion
    DB-->>App: Balance is 7
```

## Duplicate delivery

A duplicate can leave its own delivery record. Once the sale effect commits, the same effect identity cannot commit another deduction, even when deliveries race. The balance remains **7 units**.

```mermaid
flowchart TD
    A["Duplicate notification for the same sale"] --> B["Persist delivery and acknowledge"]
    B --> C["Claim delivery and resolve sale effect"]
    C --> D["Existing effect or competing transaction commits it"]
    D --> E["No second order or stock movement"]
    E --> F["Balance remains 7"]
```

## Failed processing

Consider a separate run of the original order starting again at **10 units**. If an error occurs after the tentative deduction of 3 but before commit, the transaction rolls back. The effect record, local order, stock movement, and deduction do not persist. The delivery record survives because intake committed it separately. The balance is **10 units**.

```mermaid
flowchart TD
    A["Persist and acknowledge original delivery"] --> B["Claim delivery and begin transaction"]
    B --> C["Write tentative order, movement, and deduction of 3"]
    C --> D["Processing fails before commit"]
    D --> E["Roll back every transactional write"]
    E --> F["Balance stays at 10"]
    E --> G["Record failure against the persisted delivery"]
```

## Retry, recovery, and traceability

An authorized recovery path can select eligible failed, stale, or unstarted events for retry. Recovery depends on that path being invoked. Production scheduling remains unverified. A later successful retry can apply an effect whose earlier transaction rolled back. A committed effect remains protected from replay even after delivery history is cleaned up.

Historical deductions without a linked order require reconciliation before replay. For a committed sale, the order-linked movement explains the local stock change. Delivery records track processing outcomes, while the durable business-effect record establishes whether the sale was applied.

[Testing strategy](testing.md)
