# Portfolio — Twin Brother Studio · 2020–Present

## TBS ERP (E-Proc TGM) · 2024–Present

Enterprise Purchase-to-Pay: procurement, logistics, finance, fixed assets, and the identity layer under all of it.

Multi-repo ecosystem, one gateway in front:

| Component | What it does |
| --- | --- |
| `api-gateway` | Single entry point (port 8000), reverse proxy, rate limiter |
| `auth-service` | IAM/UAM — dynamic RBAC, JWT Ed25519, gRPC auth for the other services |
| `app-service` | Core ERP — procurement, logistics, finance, assets |
| `proto` | Shared Protocol Buffers contracts between services |
| `frontend` | Nuxt 4 / Vue 3 + Tailwind, universal DataGrid |
| `agents` | The `tbs_*` persona squad and the delivery rules each one follows |

**Stack** — Go, Fiber v2, gRPC + grpc-gateway, PostgreSQL (multi-tenant), Redis, JWT Ed25519, Nuxt 4 / Vue 3, Tailwind, Docker Compose, K3s, OpenObserve, OpenTelemetry, SonarQube.

**Domain shape** — a purchase request becomes a purchase order, a goods receipt, an invoice, a payment. Each step has its own approval chain and its own permission set. The interesting part isn't any single step, it's that a document can sit at any stage in any of four modules without state drifting out of sync.

## comodo.id · 2023

Cross-border e-commerce for marine commodities. Go backend, Next.js frontend.

- **Admin** — product and catalog management, orders, RBAC, inventory, payments, reporting.
- **Storefront** — listing and search, cart and checkout, order tracking.
- **Cross-border bit** — the reason it can't be a normal shop: currency, shipping legs, and customs documentation per destination.

## Astra International — SO Imam Bonjol · 2022–2023

Internal event monitoring app. An event is submitted, routed through an approval chain, and once approved it appears on a live map with its status.

- Submission → approval flow with the same state machine the ERP world uses.
- Live map so the operations team can see where events are happening instead of reading a list.
- Small surface area, but it's the same submission/approval/reporting pattern I've built at bigger scale since.
