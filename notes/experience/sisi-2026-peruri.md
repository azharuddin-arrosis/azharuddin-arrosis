# PT. Sinergi Informatika Semen Indonesia (SISI) — Senior Software Engineer · 2026–Present

Second tour. I was at SISI in 2017–2018 on the internal platform; in 2026 I came back to build the Peruri e-procurement portal as a senior engineer on an agent-run team.

## The project

State-owned (BUMN) procurement portal — tender preparation, KKPK/D document flows, supplier registration, and the admin side behind it. Laravel 11 API, React 18 SPA, PostgreSQL.

## Stack

**Backend** — PHP 8.2, Laravel 11, REST API, JWT auth, `spatie/laravel-permission` for roles, queued jobs, S3-compatible file storage, Scramble for generated API docs, Dompdf + Laravel Excel for documents and exports, QR support.

**Frontend** — React 18, Redux, React Router, Bootstrap 4 via reactstrap, Sass, webpack build (ejected CRA). Feature libraries where the domain needed them: CKEditor 5 for rich documents, Handsontable for spreadsheet-style entry, ApexCharts, FilePond for uploads, i18next through Tolgee.

**Realtime** — Pusher + Laravel Echo.

**Testing** — PHPUnit / Pest on the API, Jest on components, Playwright on browser flows, plus a visual pass that diffs the built UI against the Figma reference.

## The team model

Five roles, least privilege, enforced by what each agent is allowed to touch:

| Role | Allowed to |
| --- | --- |
| `eproc_pm` | Orchestrate, split tickets, assign — **not** write code |
| `ai-assistant-be` | Write backend code (coder) |
| `ai-assistant-fe` | Write frontend code (coder) |
| `ai-assistant-reviewer` | Review diffs, block merges — **not** write code |
| `eproc_qa_audit_compliance` | Test in the browser, capture screenshots, report — **not** write code |

The split is the point. If the reviewer can also patch the code, review becomes cosmetic.

## How work moves

1. **Plan** — the parent ticket in OpenProject is broken into subtasks, each carrying acceptance criteria and a named co-assignee agent.
2. **Isolate** — each coder works in its own git worktree, so two agents never fight over the same branch.
3. **Build** — implementation, then tests: Pest/PHPUnit for API behaviour, Jest for components, Playwright for flows, visual diff against Figma for anything the designer specified.
4. **Gate** — `npm run build` is mandatory and blocks the MR if it fails. PHPStan + Pint on the backend, ESLint on the frontend, zero code smell before merge.
5. **Ship** — 1 ticket = 1 commit, MR description with problem / solution / impact / test results.
6. **Verify** — post-merge retest, then the ticket moves to `Ready to Test` for the human QA pass.

## Continuity

`WORKLOG.md` is the shared memory. The top of the file is read at the start of every session and prepended at the end of every task — what was done, what's pending, what was decided and why. It's the reason a new session (or a different machine) doesn't restart from zero.

## Notes to self

- The build gate earns its keep. Most of the "it works locally" MRs that would have bounced came from a build that was never run in production mode.
- Worktree isolation removes the class of bug where two agents revert each other's edits — worth the extra cleanup.
- Visual diff against Figma catches spacing and state issues that no unit test will ever see.
