# Testing

[Showcase overview](../README.md)

StockBridge uses Vitest for unit, route, and integration tests. React Testing Library and happy-dom are used for component tests. The technical assessment inspected scenarios without running the suite.

| Test layer | Covered scenarios |
| --- | --- |
| Unit | Service and helper behavior, including password reset and marketplace token handling |
| Route | Authorization, listing import, webhook signature handling, retry requests, and health responses |
| PostgreSQL integration | Tenant isolation, concurrent inventory updates, duplicate deliveries, rollback, and recovery |
| React components | Tables, modals, navigation, and administrative interfaces |

## Inventory and isolation scenarios

- **Authorization and tenant isolation** · Exercise access checks and cross-tenant user management restrictions.
- **Duplicate Mercado Livre deliveries** · Verify that deliveries for the same order do not deduct stock twice.
- **Concurrent stock operations** · Exercise competing withdrawals and reversals against PostgreSQL.
- **Transaction rollback** · Trigger a failure on a later order item and check that earlier deductions and associated writes roll back.
- **Recovery** · Exercise retry behavior and cases where a legacy deduction requires reconciliation before replay.

## Continuous integration

CI normally runs the unit test project, which includes component tests, and the integration project against a migrated PostgreSQL service database. Integration files run serially across files. Individual scenarios can still exercise concurrent operations. The inspected configuration supports V8 coverage reporting and has no active coverage threshold. Current run results, coverage measurements, and browser-driven end-to-end coverage were outside the assessment.

[Webhook reliability](webhook-reliability.md) · [Infrastructure](infrastructure.md)
