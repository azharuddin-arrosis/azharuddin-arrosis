# PT. Ming Jaya Sejahtera (Catalyst Tech / Machtwatch) — Backend Engineer · 2018–2026

One multi-tenant platform, two premium sub-brands: **Jamtangan.com** (watches) and **Voila**. Started as a PHP (Slim) monolith and was rebuilt, domain by domain, into dozens of independently deployable Go services behind a GraphQL Federation gateway — Go 1.13 to 1.24 over the course of the migration.

## Stack

**Backend** — Go, GraphQL Federation gateway in front, gRPC contracts between services, an internal SDK every service imports (cache, HMAC auth, middleware, encryption).

**Data & search** — Elasticsearch for catalog and search, Typesense for autocomplete, Redis for cache and quota counters.

**Messaging** — NSQ and RabbitMQ, Protobuf payloads.

**Ops** — Docker multi-stage builds, Kubernetes with Helm charts, AWS CodeBuild pipelines.

**Observability** — OpenTelemetry traces, Prometheus metrics, New Relic APM.

**Frontend** — React for the backoffice, POS, reseller portal and internal tools.

**Quality** — ≥80% coverage floor, SonarQube + golangci-lint gates in CI.

## What I owned

| Domain | Scope |
| --- | --- |
| Multi-tenant core | Custom `X-Client-Id` routing in Go chi. Business logic isolates per brand: separate payment flows, notification templates, ERP handlers for Jamtangan vs Voila. One codebase, two products that behave differently where it matters |
| Catalog & search | Elasticsearch indexing, Typesense autocomplete, product pages, reviews, watch comparison, flashsale engine |
| Orders & checkout | Full lifecycle placed → delivered, multi-channel, marketplace ingestion from Shopee, Tokopedia and Lazada |
| Payments | Midtrans, bank transfer, e-wallet, COD. Submission → settlement, refunds, invoicing, reconciliation |
| Inventory & ERP | Multi-location stock (warehouse + store) synced in real time across brands and marketplaces. Purchase orders, supplier notification, incoming purchase with quality check, stock allocation per channel with quota management, ERP bridge with per-brand handlers |
| Fulfillment | Shipment orders, AWB tracking, multi-warehouse with stock transfer |
| Notifications | Email, push, WhatsApp, with a per-brand template engine |
| Omnichannel & POS | POS for physical stores, channel source tracking so online and offline stock tell the same story |
| CMS & backoffice | Content, product publishing, order dashboard, user management with RBAC — roles, permissions, activity log |
| Platform | Internal SDK, messaging, containers, CI, tracing — the shared floor everything else stands on |

## What I learned here

- **Tenancy is an architecture decision, not a column.** Once `X-Client-Id` routing existed, adding a brand became a config change instead of a fork. Before it, every brand-specific rule was an `if`.
- **Marketplace ingestion is where correctness goes to die.** Three marketplaces, three interpretations of the same order, and no shared idempotency key. Most of the ugly work lived there.
- **Stock is the hardest invariant.** Warehouse, store, marketplace, channel quota — four sources of truth that all have to agree within seconds. Every bug report about overselling started here.
- **A monolith migration is a routing problem.** The PHP code kept running while domains moved out behind the gateway. Nothing was ever "big bang".
