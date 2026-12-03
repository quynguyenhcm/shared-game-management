# admin-reporting-dashboard: Design (via /yay:brainstorm)

**Date**: 2026-12-04
**Approved by**: Quy Nguyen
**Covers**: Architecture, UI/UX (conversational equivalent of /yay:creative)

## Context found in the codebase

- `GET /teams/:teamId/payments` + `/teams/[teamId]/manage/payments` already list one team's payments with a status filter, fixed sort, 50-row keyset pages, and a reminder row action. They never select email (`billing/repo.ts`).
- `POST /teams/:teamId/payments/:paymentId/reminders` (`billing/service.ts` `sendReminder`) already enforces the 24h cooldown, refuses held payments, and is idempotent by `changeKey`. It accepts TEAM_ADMIN of the team or GLOBAL_ADMIN.
- Every admin route is scoped to one team by path. No cross-team admin list exists.
- `findTeams` (`teams/search.ts`) is the only search example: escaped ILIKE + bidirectional keyset cursors.
- No list in the codebase uses offset pagination. No Postgres extension is enabled yet; `postgres:17` ships `pg_trgm`.

## Decisions

| # | Question | Decision | Rationale |
|---|---|---|---|
| D1 | Main job of the report | Chase unpaid money | Default filter Unpaid, oldest due first; PAID rows are context |
| D2 | Where it lives | New cross-team `/admin/payments` page | Admins of several teams and support (GLOBAL_ADMIN) get one table; the per-team page is left unchanged |
| D3 | Email | Searchable, never shown | Admins can find a player by address without the list exposing everyone's email; keeps the existing rule |
| D4 | Sorting and paging | Four sort keys (due date, amount, player name, session date) × asc/desc, keyset cursors | Consistent with every other list; offset paging would be a first and degrades on deep pages |
| D5 | Date range | On the session date (NZ local), default all dates | Admins think "who owes for last Tuesday" |
| D6 | Bulk reminders | No; per-row only | The daily overdue job already nudges everyone; bulk can be a later feature |
| D7 | Search indexing | Add `pg_trgm` GIN indexes on `users.full_name` and `users.email` now | Human choice (A + trigram) over the leaner "add later" option |
| D8 | GLOBAL_ADMIN meaning | Platform operator (`users.role`), granted only by `users set-role`; sees every team | Matches productBrief persona; legacy `global_role.TEAM_ADMIN` is ignored |

## Approaches considered

- **A. New `admin-report` API module, one scoped SQL query (chosen, + trigram index).** `GET /admin/payments-report` with a new `requireAnyTeamAdminOrGlobal()` policy; scope (caller's APPROVED TEAM_ADMIN team ids, or all for GLOBAL_ADMIN) resolved on the server per request; one Kysely query over payments → registrations → game_sessions → teams → users with keyset seek. Follows the module/route/repo conventions and gives correct sort and paging across teams.
- **B. Merge in the web app** from per-team calls. Rejected: cannot sort or page correctly across teams; no search; N calls for GLOBAL_ADMIN.
- **C. Reporting view or materialised table.** Rejected: migration plus staleness handling for data already indexed by `payments(team_id, status, due_date)`.

## Architecture

- Migration `20261204000100000_admin_payments_report.sql`: `CREATE EXTENSION IF NOT EXISTS pg_trgm`; GIN trigram indexes on `users.full_name`, `users.email`.
- Module `apps/api/src/modules/admin-report/` (`routes.ts`, `service.ts`, `repo.ts`, `cursor.ts`), registered under `/admin`.
- `GET /admin/payments-report`, operationId `listAdminPaymentsReport`, `cache-control: no-store`.
  - Query (strict zod, `packages/shared/src/api/admin-report.ts`): `status` (UNPAID default | PENDING | OVERDUE | PAID | FAILED | ALL), `from`/`to` (session date, inclusive), `teamId`, `q` (2–100 chars, `%`, `_`, `\` escaped), `sort` (dueDate default | amount | playerName | sessionDate), `dir`, `cursor`.
  - Response: `{ rows, nextCursor, prevCursor }`; row = paymentId, teamId, teamName, playerName, sessionId, sessionStartsAt, guestCount, totalAmount, status, dueDate, paidAt, onHold, lastReminderAt, reminderAvailableAt. No email.
  - Errors: 422 validation / `invalid_cursor` (cursor from other filters or tampered); 403 for a signed-in user with no admin scope; uniform 404 for a `teamId` outside scope; 401 unauthenticated.
  - Logs carry filter shape and row count only, never `q`.
- `GET /auth/me` gains `canViewPaymentsReport` for the header link.
- Reminders: unchanged existing endpoint, called with the row's `teamId`.

## UI/UX

- Header: `Payments report` link after `Dashboard`, only when `canViewPaymentsReport`.
- `/admin/payments` server page; all state in the URL (bookmarkable, shareable).
- Filter bar (plain GET form, works without JS): Status, Session date from/to, Team (only when 2+ teams in scope), Search.
- Table: Player · Team · Session date · Guests · Amount · Status (+ `On hold` badge) · Due · Last reminded · Action. Sortable headers toggle asc/desc via URL. Stacks into cards on mobile like `admin-payments-table.tsx`.
- Paging: Previous / Next.
- Empty states: default filters, "No unpaid payments across your teams 🎉"; filtered, "No payments match these filters" + `Clear filters`.
- Row action: `ReminderConfirm` with the row's `teamId`. Disabled reasons: PAID/FAILED (no button), on hold ("On hold — resolve in team payments", links to that team's manage/payments), cooldown ("Reminded <time>; available <time>"). A racing 409 shows inline and refreshes the row; no native dialogs.

## Risks

- Production managed Postgres must allow `CREATE EXTENSION pg_trgm`. This is a hard prerequisite, checked at the start of Phase 1: if it is not permitted, Phase 1 halts and returns to the human for a re-plan. There is no silent unindexed-ILIKE fallback, because a GLOBAL_ADMIN search over all teams and all statuses is not bounded by team or status filters (plan critique, Codex, 2026-12-04).
- Team select source: the report response carries `teams: [{ id, name }]` (the caller's scope; every team for GLOBAL_ADMIN), so a GLOBAL_ADMIN with no memberships can still filter by team (plan critique, Codex, 2026-12-04).
- Subscription payments (`registration_id` NULL) are excluded by design: subscription billing is out of scope and nothing writes such rows today. Building subscription billing must revisit this report.
- The keyset cursor across four sort keys with nullable values (e.g. `paidAt` is not a sort key, but `amount`/`playerName` ties) needs `id` as the tiebreaker on every key.
