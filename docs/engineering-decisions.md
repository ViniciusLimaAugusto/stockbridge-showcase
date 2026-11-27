# Engineering decisions

[Showcase overview](../README.md)

The observed choices below come from the implementation and configuration. The trade-offs are architectural interpretations.

| Observed decision | Architectural interpretation |
| --- | --- |
| Deploy a layered Next.js monolith | One operational unit simplifies coordination for an early-stage SaaS. Web requests and post-response work share a runtime and deployment lifecycle. |
| Use shared tenant-scoped PostgreSQL tables | A shared schema simplifies migration and deployment. Isolation depends on consistent tenant scope in authorization and data access. |
| Persist deliveries before acknowledgement | Downstream order lookup stays off the response path, and persisted deliveries support recovery. A retry still requires invocation of the recovery path. |
| Separate delivery history from applied effects | Multiple deliveries can remain visible while a unique sale effect protects the inventory balance. Replay and operational corrections must account for the durable effect state. |
| Apply inventory updates in one transaction | Order creation, stock deductions, movements, and deduplication state succeed or roll back together. Concurrent writers can contend on the same inventory rows. |
| Store balances alongside movement history | Stored quantities support efficient catalog and low-stock reads. Movement records explain changes, and write paths must keep the two consistent. |
| Run Compose on Linux with Caddy, GitHub Actions, and SSH deployment | A small set of deployment components fits the MVP. Recovery readiness still depends on verified backups, restores, and deployment procedures. |

[Architecture](architecture.md) · [Webhook reliability](webhook-reliability.md) · [Infrastructure](infrastructure.md)
