# Portfolio — PT. Ming Jaya Sejahtera (Catalyst Tech / Machtwatch) · 2018–2026

One multi-tenant platform, two brands: **Jamtangan.com** and **Voila**. Ten products on top of the same core.

## Storefronts

| Product | What it is |
| --- | --- |
| **Jamtangan.com — Storefront** | Premium watch storefront: catalog, product detail pages, reviews, checkout, flashsale engine. Elasticsearch for catalog, Typesense for autocomplete |
| **Voila — Storefront** | Second-brand storefront running on the same multi-tenant core — same code, different brand rules |

## Backoffice

| Product | What it is |
| --- | --- |
| **XMS — Catalyst Backoffice** | Multi-tenant backoffice for products, orders, content and RBAC across brands |
| **XMS — Multi-Tenant** | The tenant switcher and per-brand data isolation on top of the `X-Client-Id` routing layer |
| **Internal Tools — Jamtangan** | Operational tooling: order, content and config management |
| **Internal Tools — Voila** | Voila operational panel, sharing components with the Jamtangan tools |

## Commerce & operations

| Product | What it is |
| --- | --- |
| **POS — Jamtangan** | Point-of-sale for physical stores with stock sync and channel source tracking |
| **POS — Voila** | Voila POS on the same engine, configured per tenant |
| **Reseller — Voila** | Reseller portal: order management, special pricing, performance tracking |
| **Inventory Management** | Multi-location inventory: real-time stock, ERP integration, fulfillment |

## The threading that ties them together

- **Tenancy** — `X-Client-Id` decides which brand's rules apply, so one deployment serves both storefronts and both backoffices.
- **Stock** — warehouse, store, marketplace and channel quota all feed the same inventory service. POS, storefront and marketplace ingestion all write through it.
- **Orders** — one lifecycle (placed → delivered) regardless of whether the order came from the site, a marketplace, or a store.
- **Payments** — Midtrans, bank transfer, e-wallet and COD behind one payment abstraction, with refunds, invoicing and reconciliation on top.
- **Notifications** — email, push and WhatsApp through a per-brand template engine.

## Platforms I built along the way

The internal SDK (cache, HMAC auth, middleware, encryption) that every Go service imports; gRPC contracts between services; NSQ + RabbitMQ with Protobuf payloads; Docker multi-stage builds and Helm charts; AWS CodeBuild pipelines; OpenTelemetry + Prometheus + New Relic for tracing and metrics.
