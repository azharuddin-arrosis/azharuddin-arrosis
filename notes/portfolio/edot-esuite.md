# Portfolio — eDOT eSuite eProcurement · 2026–Present

Multi-module enterprise procurement platform. Each module is its own Go service with its own Next.js app; they share Protobuf contracts and a common platform SDK.

## Module map

| Service | Owns |
| --- | --- |
| `sourcing` | Sourcing events, forms and item responses, contracts, catalogues and catalogue lines |
| `inventory` | Stock, branches, item imports, branch availability |
| `zeus` | Master data and configuration |
| `notification-engine` | Outbound notification dispatch with a hard timeout budget |
| `hermes-service` / `svc-hermes` | Template rendering for email and documents |
| `finance-and-accounting` | Finance documents and postings |
| `proto` | The contracts everything else compiles against |

Frontend apps on the same monorepo: procurement, supply, inventory, finance, sales, marketing, QSR, ework, emitra, hcms, human-resources, home.

## Features I worked on

**Process Automator** — the flagship. A no-code builder where a procurement document gets a trigger and an ordered list of steps, one of which is Send Notification. Flag-gated per company so it can ship dark. Editors see an activity diff so a change to an automation is auditable; every run leaves an execution history entry. The hard part was blast radius: an automation mutates transitions other teams rely on.

**Notification pipeline** — each document type (job request, contract, purchase request) renders its own email. Calls into the Notification Engine are capped at 3 seconds so a slow render can't hold a request open. Templates are validated on save and re-validated on deactivate.

**Custom Views** — saved grids reused across roughly ten modules. Fixed a leak where a user's default view bled into other users' screens; delete failures now surface instead of being swallowed; active-view wiring is pinned by tests per module.

**Purchase Order & PO Changes** — multi-column document search, human-readable status labels in activity logs instead of raw slugs, pinned action column, sort indicator fix, "+N others" hover on line items, related-document tables redrawn to match the Figma spec.

**Catalogue & branch availability** — branch availability editable per line, branch persisted per imported row instead of inferred from an empty field, "All Branches" stored explicitly.

**Scheduled Reports** — recipients rendered as email addresses, saved custom views shown by name rather than id, history generation skipping legacy files that no longer resolve.

**Sourcing Event** — only published and active forms in pickers; approver rendered once in approval progress.

**Comment attribution** — vendor/buyer company name stamped on comments for PO, PO Change, Contract and Job Request so the thread reads correctly across brands.

**Access control** — Bank Statement sidebar and route gated by the RNP permission.

**Data operations** — media bucket migration public → private with a production runbook, VIR sequence backfill, feeder sequence design.

## Delivery pipeline

PRD intake gate → plan artifacts on disk (`PLAN.md`, `TASK.md`, `SCENARIO.md`, `INTEGRATION_SCENARIO.md`) → execution in isolated git worktrees (bundle / direct / parallel, max 3 concurrent) → test evidence per ticket → Sonar + Semgrep + Gitleaks gates → MR. One MR per repo + target branch, one commit per ticket.
