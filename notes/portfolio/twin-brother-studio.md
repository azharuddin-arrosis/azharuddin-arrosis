# Twin Brother Studio — Portfolio

Founder & owner, 2020–present. Every client below was found, scoped, architected and shipped by me.

---

## TBS ERP (E-Proc TGM) — enterprise Purchase-to-Pay

A procurement-to-payment ERP built as separate services in separate repositories, one repo per
bounded context, each deployable on its own.

### Repo layout

| Repo | Responsibility |
| --- | --- |
| `workspace` | Parent orchestrator — `make setup/pull-all/status-all/test-all`, docker-compose, K3s + OpenObserve manifests, docs |
| `api-gateway` | Single entry point on :8000 — routing, proxy, rate limiting |
| `auth-service` / `iam-service` | UAM: users, roles, privileges, menus, modules, companies, employees, audit trail, approvals |
| `app-service` | ERP core: organization, procurement, logistics, accounting, treasury, assets, sales, manufacturing |
| `proto` | Protocol Buffer contracts shared between services (gRPC) |
| `frontend` | Nuxt 4 / Vue 3 + Tailwind, universal DataGrid, Playwright E2E |

### What I built

I authored `app-service` (the ERP core, eight modules) and `iam-service`, plus the initial
`api-gateway` and `proto` commits. The other services consume the contracts I set.

**Procurement** — the deepest module:

- Purchase requisition with items and delivery schedules, approve/reject with reason
- Purchase order, including PO generated directly from a BAHP award decision
- PO amendment: header + detail, mandatory reason, and a delta view of what changed
- Blanket orders with allocation, plus colour and size breakdowns
- RFI / inquiry: questionnaire with weighted scoring, evaluation matrix, one-click shortlist into RFQ
- RFQ: vendor quotation submission and comparison
- Three-way match across goods receipt, supplier invoice and PO — tolerance handling, dispute resolution, clearing
- Purchase returns with item-level reasons
- Approvals: approval tiers, approval matrix, approval logs
- Vendors: registration periods, candidate registration, verification, documents, fast-track, provisional credit limit guard
- Settings that actually gate behaviour: budget plafon per division, transaction locking, franco logistics, inspection rules, payment terms
- Vendor self-service portal: tenders, quotations, invoices, payment tracker, dashboard summary

**Logistics & inventory** — item/SKU catalog with category tree and UOM, warehouses and storage
locations, goods receipt (LPB), inventory stock + stock card, transfers, dispatches, stock opname
with item entries, QC inspection and quarantine, weighbridge integration.

**Accounting** — chart of accounts, bank accounts, taxes, currencies, payment terms, journal entries,
general ledger, trial balance, fiscal periods, AP payment vouchers (approve → post), AR invoices and
receipts.

**Treasury** — cash budget, authorization limits, bank reconciliation, employee loans (kasbon) with
installments.

**Assets** — fixed asset registry with barcode, heavy-equipment fleet, asset transactions.

**IAM / UAM** — multi-tenant schema provisioning, company hierarchy, module subscription per company,
hierarchical menu management, role management, per-user privilege overrides, separation-of-duties
checks, credential and password-reset flows, custom-domain branding, audit trail. The approval engine
supports consensus modes `ANY_ONE`, `ALL` and `N_OF_M` per department, with PLT (acting-official)
delegation — tested across eight multi-role scenarios.

### Stack

Go · hexagonal (ports & adapters) · Fiber v2 · gRPC + grpc-gateway · Protocol Buffers ·
PostgreSQL (multi-tenant schemas, 22 migrations) · Redis · RabbitMQ · JWT Ed25519 · Nuxt 4 · Vue 3 ·
TypeScript · Tailwind · Docker Compose · K3s · OpenObserve · OpenTelemetry · SonarQube · golangci-lint

---

## Comodo Tech — cross-border commerce

Marine commodities traded across borders, so the money layer is the interesting part: prices are held
in a base currency and converted through an exchange-rate master, and every order can carry a
different settlement currency.

**Storefront** — catalog and search, product detail, cart, checkout, order tracking.

**CMS** — products, packages, orders and invoice orders (with order-item editing), customers, admin
users, currency master and exchange-rate master with exchange transactions.

Stack: Go · Next.js · TypeScript · Ant Design · REST.

---

## Astra International — SO Imam Bonjol, event monitoring

A web app for the motorcycle sales network (Astra Honda dealers under SO Imam Bonjol) to monitor
promotional events from proposal to execution. The unit that matters is the **promo point** (titik):
each proposed point carries its own budget, and the app has to answer "what did we plan, what did we
spend, and did the event actually run there".

- **Submission** — an event proposal is filed per promo point, with the budget line attached to that point
- **Approval** — tiered approval before an event may run; status visible to the requester
- **Execution** — each event tracked from approved to running to finished, with realised spend against the budget per point
- **Map** — live map of event locations so the operations team can see coverage, not just a table
- **Reporting** — plan vs realisation per point, per period

The distinguishing constraint: budget is not a monthly pool but a per-point allocation, so the data
model has to keep plan and spend keyed to a specific location and a specific promo — which is also
what makes the map meaningful.
