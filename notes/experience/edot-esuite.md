# eDOT — eSuite eProcurement · AI-Augmented Engineer · 2026–Present

Multi-module enterprise procurement platform for a national EDI company. Procurement, supply, QSR, and finance each live as their own Go service with their own Next.js app on top.

## Stack

**Backend** — Go, hexagonal layout, Fiber v2, gRPC via the internal `sdk-grpc-go`, MongoDB (v1 + v2 drivers), Redis, RabbitMQ, OpenTelemetry (OTLP traces + metrics, otelfiber, otelmongo, redisotel), Swagger.

**Frontend** — Turborepo + pnpm monorepo. Next.js apps: procurement, supply, inventory, finance, sales, marketing, QSR, ework, emitra, hcms, human-resources, home. TanStack Query for server state, vitest + Playwright for tests.

**Services I touched** — `sourcing`, `inventory`, `zeus`, `hermes-service` / `svc-hermes`, `notification-engine`, `finance-and-accounting`, plus the shared `proto` contracts.

## What I actually built

| Area | Work |
| --- | --- |
| **Process Automator** | No-code automation builder for procurement documents: trigger, ordered steps, and a Send Notification action. Flag-gated per company so it can ship dark; wired into Add/Edit Step with a template picker, save-time validation, User Activities diff so the change is auditable, and Execution History per run |
| **Notification pipeline** | Template-driven email where each document type has its own layout and recipient rules. Hard 3 s ceiling when calling the Notification Engine so a slow render can't hang the request. Invalid templates rejected both on save and on deactivate |
| **Custom Views** | Reusable saved grids across ~10 modules. Fixed a real leak: a default view set by one user was bleeding into other users' screens — now creator-scoped. Delete failures surfaced instead of silently swallowed. Active-view wiring pinned by tests per module |
| **Purchase Order & PO Changes** | Multi-column document search, status shown as human labels instead of raw slugs in activity logs, pinned action column, sort-indicator fix, "+N others" hover on line items, related-document tables aligned to the Figma spec |
| **Catalogue & branch availability** | Branch availability became editable per line, branch stored per import row instead of inferred from an empty field, "All Branches" persisted explicitly rather than as a special case of nothing |
| **Scheduled Reports** | Recipient rendered as the email address instead of a display name, saved custom view shown by name instead of an id, report history generation skipping legacy files that no longer resolve |
| **Sourcing Event** | Only published and active forms offered in form pickers, approver name rendered once in the approval progress |
| **Comment attribution** | Vendor/buyer company name stamped on comments for PO, PO Change, Contract and Job Request, so the same comment reads correctly across brands |
| **Access control** | Bank Statement sidebar and route gated by the RNP permission instead of being visible to everyone |
| **Data operations** | Media bucket migration public → private with a production runbook, VIR sequence backfill, feeder sequence design |

## How the AI workflow runs here

The pipeline is mine, written as skills and rules in the repo (`.claude/`), not a chat habit.

**1 — PRD intake (gate).** The PRD comes from the tracker or the wiki and gets checked against a six-point completeness list. Verdict is binary: READY, or NOT READY and the pipeline **stops** and emits the open questions back to the PM. Output: a verify report plus a questions file.

**2 — Upstream (plan before code).**
- Context bundle: both repo sides, the PRD, the design system, Figma — one briefing instead of a scavenger hunt.
- `PLAN.md`: decisions locked, each with the rejected alternative, so the agent can't drift back to the cheaper option mid-implementation.
- `TASK.md`: EPIC → Story → Subtask, sized and ordered into waves.
- `SCENARIO.md` + `INTEGRATION_SCENARIO.md`: browser-level scenarios per user story including sad paths, and per-service integration scenarios — written before any test code exists.

**3 — Downstream (execute).** Three routing modes: **bundle** (one agent end-to-end), **direct** (sequential in the main session), **parallel** (agents in separate git worktrees, capped at three concurrent).

**4 — Test cases.** Unit coverage tiered by domain sensitivity — 80 / 90 / 95 — because procurement state transitions deserve more than a settings page. Then endpoint tests validated against the API spec, E2E in Maestro and Playwright, and a live browser walk for what unit tests structurally cannot catch: stale query keys after a mutation, token refresh storms, swallowed modal errors.

**5 — Gates.** Sonar KPI ≥ 90 scored on the diff only, same ruleset as the office server. Semgrep + Gitleaks before push. AI review threads resolved. `check-types` / `vitest` / `lint` green; on the backend `go test -race` and swagger regenerated. Anything touching shared infrastructure also has to answer blast radius and the cost of shipping with the flag off — in writing, before the code, not at review.

**6 — Track.** Tracker state follows the MR: Draft → Ready to Review → merged → Ready to Test → QA → Done. Code that's done but mis-stated loses its story points, so state sync is a rule.

## Delivery rules

- **1 repo + 1 target branch = 1 MR.** One commit per ticket, so any ticket reverts alone.
- **Per-ticket test table.** One row per expected condition — not a fixed three — each with before/after evidence. A "Pass" with an empty evidence cell is not a pass. Unit tests are tabulated separately and never substitute for evidence.
- **Continuity on disk** — `logwork/` (rolling five days, each entry ends with a `Next` line), `worktodo/` for per-day investigation and triage sweeps, `daily/` standup reports, `pr-notes/` per-ticket MR notes with screenshots.

## Hardest part

The Process Automator. It's a feature that mutates how other documents transition, so every change has a blast radius into flows other teams own. That's where the flag gating, the activity diff, and the execution history stopped being nice-to-haves and became the thing that made it shippable.
