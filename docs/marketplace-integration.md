# Marketplace integration

[Showcase overview](../README.md)

Mercado Livre is the primary implemented marketplace integration. Sellers authorize an account, select listings to import, and receive local inventory changes for supported order events.

## OAuth 2.0 and token lifecycle

An authorized tenant user starts the authorization-code flow. The application checks that the signed callback state matches the active tenant session, exchanges the code server-side, and stores the seller association and token metadata.

```mermaid
sequenceDiagram
    actor Seller as Tenant user
    participant App as StockBridge
    participant ML as Mercado Livre
    participant DB as PostgreSQL
    Seller->>App: Start connection
    App-->>Seller: Redirect to authorize
    Seller->>ML: Authorize seller account
    ML-->>Seller: Redirect with authorization code and state
    Seller->>App: Follow callback redirect
    App->>App: Verify state against tenant session
    App->>ML: Exchange code server-side
    ML-->>App: Return token pair
    App->>DB: Persist seller association and token metadata
    App-->>Seller: Show connection status
```

Expiring access tokens can be refreshed on demand. A successful refresh stores the replacement token pair and updated timestamps. Connection health reflects token age and conditions that require reauthorization.

## Listing discovery and import

StockBridge browses active listings in pages and fetches item details in batches. A user selects which listings to import. Import creates or reuses local products and establishes mappings scoped to the integration. Mappings can identify listing variations so later order items resolve to the intended local product.

New products can take their initial quantity from the listing snapshot. Existing products retain their local balance. Already mapped listings are skipped and item-level failures are reported. Product and mapping writes can succeed independently, so an item may need mapping follow-up after a partial import.

## Inbound orders and scope

StockBridge verifies incoming notifications and fetches authoritative order details from Mercado Livre. It checks seller and order identity, eligibility, quantities, and product mappings. Eligible paid orders create a local order and apply linked stock deductions together. A missing mapping blocks the effect until the issue is resolved.

Recognized returns can add stock back when a corresponding local order exists. Partial returns and the full cancellation and returns lifecycle remain unverified. Outbound stock publishing and scheduled reconciliation are outside the demonstrated scope. Shopee has partial implementation and is outside this case study.

[Webhook reliability](webhook-reliability.md)
