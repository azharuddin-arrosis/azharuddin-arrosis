# Twin Brother Studio — Founder & Owner · 2020–Present

My own studio. Every client since 2020 came from my own outreach — no agency in between, no reseller, no referral chain.

## How I run it

- **Solo principal.** I take the requirement, write the spec, decide the architecture, and ship. When a project needs hands, I bring people in per project and review their output.
- **No sales layer.** Fixed scope per phase, demo at the end of each phase, invoice on delivery.
- **Bias toward boring stacks.** Go for services, whatever the client's team can maintain for the frontend (Nuxt/Vue, Next.js). I pick the stack the client can hand to someone else later, not the one that's fun this year.

## Clients

| Client | Years | Scope |
| --- | --- | --- |
| TBS ERP (E-Proc TGM) | 2024–Present | Enterprise Purchase-to-Pay: procurement → logistics → accounting → fixed assets, plus the IAM layer under all of it |
| Comodo Tech | 2023 | Cross-border e-commerce for marine commodities — admin and storefront |
| Astra International — SO Imam Bonjol | 2022–2023 | Internal event monitoring: submission → approval with a live map |

## Stack I default to

- **Services** — Go, hexagonal layout (ports & adapters), gRPC for internal contracts, REST for the public edge, PostgreSQL/MongoDB, Redis, RabbitMQ.
- **Frontend** — Nuxt 3/4 + Vue 3 with Tailwind for admin-heavy ERP, Next.js when the client ships marketing and app from one repo.
- **Delivery** — Docker multi-stage, one deployable per service, gateway in front, structured logs + tracing from day one.
- **Quality** — coverage floor on the modules that move money, Sonar + linter gates in CI, ADRs for anything that can't be reversed cheaply.

## Working with AI

Every project since 2024 runs on the same pipeline: PRD intake gate → plan and scenario artifacts on disk → execution in isolated worktrees → test evidence per ticket → review gate before merge. Detail is in the eDOT notes; that's where the pipeline is most exercised.

The point isn't speed. It's that the artifacts survive the session, so week three doesn't restart from zero and a decision can't quietly drift because nobody wrote down why.
