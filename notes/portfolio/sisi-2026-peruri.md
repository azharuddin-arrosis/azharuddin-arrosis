# Portfolio — PT. SISI · 2026–Present

## Peruri E-Procurement

State-owned (BUMN) procurement portal. Laravel 11 API, React 18 SPA, PostgreSQL. Built by a five-role agent team under least privilege, with the human reviewing diffs and running the QA pass.

### Surfaces

| Area | What it covers |
| --- | --- |
| Procurement preparation | Tender preparation flows, including the KKPK/D document path — the pre-tender work that has to be complete and legally correct before anything is published |
| Document engine | Generated PDFs and exports: Dompdf for documents, Laravel Excel for spreadsheets, QR codes for verification, PDF parsing for uploaded supplier files |
| Rich authoring | CKEditor 5 for tender documents and announcements, including collaborative editing pieces |
| Tabular data | Handsontable for spreadsheet-style entry where the data genuinely is a table (pricing, item lists) |
| Supplier & admin | Roles and permissions via `spatie/laravel-permission`, admin screens, datatable-driven listings |
| Realtime | Pusher + Laravel Echo for live updates |
| Internationalisation | i18next with Tolgee so translations can be edited without a deploy |

### Engineering detail

- **API** — REST, JWT auth, generated OpenAPI docs through Scramble, queued work on the database driver, S3-compatible storage.
- **Frontend** — React 18, Redux for state, React Router, Bootstrap 4 via reactstrap, Sass, webpack build.
- **Tests** — Pest/PHPUnit on the API, Jest on components, Playwright on browser flows.
- **QA** — a visual pass that diffs the running UI against the Figma reference and attaches screenshots to the ticket.
- **Gates** — `npm run build` mandatory before any MR; PHPStan + Pint on the backend, ESLint on the frontend; 1 ticket = 1 commit; MR carries problem / solution / impact / test results; post-merge retest then `Ready to Test`.

### Why the role split matters

Five agents, two of them allowed to write code. The PM, the reviewer and the QA auditor can read everything and change nothing. It sounds bureaucratic until you watch a reviewer "fix" a problem by weakening the test that caught it — that failure mode is designed out, not argued about.
