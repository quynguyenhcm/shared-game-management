---
slug: admin-reporting-dashboard
feature: admin-reporting-dashboard
status: PLANNING_COMPLETE
---

# admin-reporting-dashboard: Cross-team payments report for admins

**Complexity**: Level 3
**Complexity rationale**: inferred by /yay:brainstorm
**Status**: PLANNING_COMPLETE
**Roadmap**: admin-reporting-dashboard
**Branch**: feature/admin-reporting-dashboard
**Worktree**: /Users/admin/yay-wt/shared-game-management/feature-admin-reporting-dashboard

## Task Description

Build the admin master report from PRODDUCT-OVERVIEW §9 as one cross-team page whose main job is **chasing unpaid money**. Today an admin sees payments one team at a time on `/teams/[teamId]/manage/payments` (status filter, reminder action, fixed order, no search, no date range). This task adds `/admin/payments`:

- **Who**: a team admin sees payments of every team where they hold an APPROVED `TEAM_ADMIN` membership; a `GLOBAL_ADMIN` (platform operator, granted only via `users set-role`) sees every team. The legacy `TEAM_ADMIN` value of the `global_role` enum is ignored; team-admin status comes from memberships only.
- **Rows**: one row per payment (payments.registration_id is UNIQUE, so one row per registration).
- **Filters**: status (default `UNPAID` = PENDING + OVERDUE; also OVERDUE, PENDING, PAID, FAILED, ALL), session date range (NZ local date of the session start, inclusive), team (scoped), and `q` search on player full name OR email (case-insensitive substring).
- **Privacy**: email is searchable but is **never returned** in the report (keeps the "admin lists never select email" rule from `billing/repo.ts`). Search text is never logged.
- **Sort**: `dueDate` (default, asc), `amount`, `playerName`, `sessionDate`, each asc/desc, with keyset cursors encoding sort key + value + id and bound to the filter set. Page size 50. Previous/Next, no page numbers.
- **Row action**: send payment reminder, reusing `POST /teams/:teamId/payments/:paymentId/reminders` unchanged (24h cooldown, `payment_on_hold`, `payment_settled`, changeKey idempotency). Per-row only; no bulk reminders.
- **Search performance**: a migration enables `pg_trgm` and adds GIN trigram indexes on `users.full_name` and `users.email`.

Out of scope: bulk reminders, CSV export of the report (income exports already exist), showing email, changes to the per-team payments page, hold resolution from this page (it links to the team's manage/payments page instead).

## Specification

**Feature Type**: End-User Feature
**Primary Persona**: Team Admin (`TEAM_ADMIN` per team: "payment reminders" is one of their responsibilities in productBrief) who runs one or more teams and wants to chase unpaid game fees in one list; secondary: Global Admin (`GLOBAL_ADMIN`, platform operator giving support, "payment reminders for any team")
**Creative Exploration Needed**: No. The design is approved (`memory-bank/creative/admin-reporting-dashboard-design.md`). Three small gap-fills carry a default and need a human glance at review (see the last section).

### Invocation Method
- **Location**: the site header on every page, rendered by `apps/web/src/components/site-header-links.tsx` (`SiteHeaderLinks`, signed-in branch). The header state comes from `apps/web/src/components/site-header.tsx` `headerState()`, which today carries only `fullName`.
- **Element**: an `<a href="/admin/payments">Payments report</a>` using `LINK_CLASS` and `aria-current={current('/admin/payments')}` like its neighbours, placed immediately after the `Dashboard` link and before `Find a team`.
- **Visibility**: conditional. Shown only when `GET /auth/me` answers `canViewPaymentsReport: true` (caller is `GLOBAL_ADMIN`, or holds at least one `team_members` row with `status = 'APPROVED'` and `role = 'TEAM_ADMIN'`). Not shown in the anonymous or `unavailable` header states.
- **Navigation**: sign in, click `Payments report` in the header, land on `/admin/payments` (no query) showing Unpaid (PENDING + OVERDUE), all dates, all of the caller's teams, sorted by due date oldest first. The page is bookmarkable: every filter, sort and cursor is in the URL.
- **Confidence**: HIGH for the header location and link order (exact file and pattern found). MEDIUM for where `canViewPaymentsReport` lives in the `/me` payload (see last section).

### Success Criteria
- **User sees**: a heading and filter bar, then a table (cards below 640 px) with columns Player, Team, Session date, Guests, Amount, Status (plus an `On hold` badge when held), Due, Last reminded, Action. After sending a reminder the announcement `Reminder sent to <first name> for $<amount>.` is read out, the row's Last reminded cell shows the sent time, and the Send reminder button becomes the disabled cooldown control.
- **Verifiable at**: `/admin/payments` (the row), the same payment on `/teams/[teamId]/manage/payments` (identical `lastReminderAt`), and Mailpit in dev/CI (one `payment-reminder` email to the player).
- **API response**: `GET /admin/payments-report` answers `{ rows, nextCursor, prevCursor, teams }`. `teams` is `[{ id, name }]`: the caller's whole scope (every team for a `GLOBAL_ADMIN`, the APPROVED `TEAM_ADMIN` teams otherwise), ordered by name, and independent of every filter, sort and cursor. The Team select is built from it.
- **Data persisted**: nothing new by the report itself (it is read-only). A reminder writes one `payment_reminders` row plus one `send-email` job in one transaction, through the existing endpoint. The migration adds the `pg_trgm` extension and two GIN indexes only; no table or column changes.
- **Observable within**: immediate (server-rendered on every request, `force-dynamic`, `cache-control: no-store`). The reminder email is enqueued in the reminder's transaction and delivered by the worker within the usual job latency.

### Acceptance Criteria

Scope terms used below: a team admin's scope is the set of teams where they hold an APPROVED `TEAM_ADMIN` membership, read fresh from `team_members` on every request. A `GLOBAL_ADMIN` (`users.role`) is scoped to every team. The legacy `TEAM_ADMIN` value of the `global_role` enum grants nothing.

#### AC-ENTRY-1: Team admin finds the Payments report link
**Priority**: MUST
**Given** a signed-in user with an APPROVED `TEAM_ADMIN` membership in at least one team
**When** any page renders the site header
**Then** a `Payments report` link to `/admin/payments` appears directly after `Dashboard`, and on `/admin/payments` it carries `aria-current="page"`

#### AC-ENTRY-2: Global admin finds the Payments report link
**Priority**: MUST
**Given** a signed-in `GLOBAL_ADMIN` with no team membership at all
**When** any page renders the site header
**Then** the `Payments report` link is shown in the same position

#### AC-ENTRY-3: Everyone else does not see the link
**Priority**: MUST
**Given** a signed-in plain player, a player whose only admin membership is PENDING, REJECTED or BANNED, a user whose legacy `global_role` is `TEAM_ADMIN` with no APPROVED admin membership, an anonymous visitor, and the header's `unavailable` state
**When** the header renders for each
**Then** no `Payments report` link is rendered for any of them

#### AC-ENTRY-4: The link flag follows membership changes on the next request
**Priority**: MUST
**Given** a team admin whose only APPROVED `TEAM_ADMIN` membership is then demoted to `MEMBER` or banned
**When** the next `GET /auth/me` is made (and so the next page render)
**Then** `canViewPaymentsReport` is `false` and the link is gone; promoting them again restores `true`; nothing is cached between requests

#### AC-HAPPY-1: Default view lists unpaid money across the caller's teams
**Priority**: MUST
**Given** a team admin of Team A and Team B with PENDING, OVERDUE and PAID payments in A, B and an unrelated Team C
**When** they open `/admin/payments` with no query
**Then** the table lists exactly the PENDING and OVERDUE payments of A and B (none of C, none PAID or FAILED), oldest due date first, 50 rows at most, each with Player, Team name, Session date, Guests, Amount, Status, Due, Last reminded and an Action cell, and no email address anywhere in the page

#### AC-HAPPY-2: Global admin sees every team
**Priority**: MUST
**Given** a `GLOBAL_ADMIN` and unpaid payments in three different teams, none of which they belong to
**When** they open `/admin/payments`
**Then** rows from all three teams are listed, each labelled with its team name

#### AC-HAPPY-3: Status, session-date and team filters narrow the list
**Priority**: MUST
**Given** payments in every status over several session dates (`game_sessions.date`, the NZ local date) and teams
**When** the admin submits the filter form (plain GET) with each status in turn (Unpaid, Pending, Overdue, Paid, Failed, All), with `from` and `to` set, and with a Team chosen
**Then** each result contains only matching rows; `from` and `to` are inclusive, so a session on the `from` date and one on the `to` date are both included and the day before and after are not; the page URL carries the chosen values (`status`, `from`, `to`, `teamId`, `q`), the form re-renders with them selected, and reloading or sharing the URL gives the same view

#### AC-HAPPY-4: Search finds a player by name or email without showing the email
**Priority**: MUST
**Given** a player whose full name is "Jane Smith" and whose email is `jsmith@example.test`
**When** the admin searches `smi`, then `JSMITH@EXAMPLE`, then `ane sm` (case-insensitive substring of full name OR email, 2 to 100 characters)
**Then** each search lists the player's rows, and the page and response never display or contain `jsmith@example.test`; a search of `%` or `_` or `\` matches only a name or email that literally contains that character (wildcards are escaped)

#### AC-HAPPY-5: Sorting by each key and direction is correct and stable
**Priority**: MUST
**Given** more than 50 matching rows with deliberate ties on due date, amount, player name (different letter case) and session date
**When** the admin sorts by `dueDate` (default, ascending), `amount`, `playerName`, `sessionDate`, each ascending and descending, by clicking the column headers
**Then** rows are in the requested order (amounts compared as money, not text; ties broken by payment id), clicking the active header flips the direction through the URL, the header exposes `aria-sort`, and paging through every page returns each row exactly once with none repeated or skipped

#### AC-HAPPY-6: Previous and Next move through pages and keep the filters
**Priority**: MUST
**Given** 120 matching rows and the default page size of 50
**When** the admin follows Next twice and Previous once
**Then** pages hold 50, 50 and 20 rows, Next is absent on the last page and Previous is absent on the first, and the links keep every filter and the sort in the URL; the API returns `nextCursor` and `prevCursor` (null at the ends) and no page numbers or totals exist

#### AC-HAPPY-7: Admin sends a reminder from the report
**Priority**: MUST
**Given** an OVERDUE, not held, never-reminded payment of Team B in the list
**When** they:
  1. press `Send reminder` on that row (opens the existing `ReminderConfirm` disclosure showing `Email <first name> a reminder for $<amount>?`)
  2. press the confirm `Send reminder`
**Then** the existing `POST /teams/:teamId/payments/:paymentId/reminders` is called with the row's `teamId`, the announcement `Reminder sent to <first name> for $<amount>.` is read out, the row now shows the sent time in Last reminded and a disabled cooldown control (`Reminder sent <time>. You can send another after <time>.`), a `payment_reminders` row and one `payment-reminder` email exist, and the team's `/teams/[teamId]/manage/payments` page shows the same last-reminder time

#### AC-HAPPY-8: Empty states say what is going on and how to get out
**Priority**: MUST
**Given** (a) default filters with nothing unpaid in scope, and (b) any non-default filter or search with no match
**When** the page renders
**Then** (a) shows `No unpaid payments across your teams` followed by the party-popper emoji from the approved design; (b) shows `No payments match these filters` with a `Clear filters` link to `/admin/payments`; neither shows an empty table

#### AC-HAPPY-9: The Team select lists exactly the caller's scope
**Priority**: MUST
**Given** (a) a `GLOBAL_ADMIN` with no team membership, on a database of several teams; (b) a team admin of exactly two of those teams; (c) a team admin of exactly one team
**When** each opens `/admin/payments` (and again with a status, date range, search, sort and cursor applied)
**Then** the API's `teams` array holds, ordered by name, (a) every team (including teams with no payments), (b) only their two teams, (c) only their one team, and is identical whatever the filters, sort or cursor; the page builds the Team select from `teams` ("All teams" plus one option per team) when it has 2 or more entries, so (a) and (b) see a Team select listing exactly those teams, and (c) sees no Team control (the Team column still shows the name); choosing a team sets `teamId` and narrows the list to it, and a `teamId` not in `teams` stays the uniform 404 of AC-ERROR-3

#### AC-ERROR-1: Unauthenticated callers are turned away
**Priority**: MUST
**Given** a request with no or a dead session
**When** it calls `GET /admin/payments-report`, or opens `/admin/payments`
**Then** the API answers 401 (`unauthenticated` or `session_expired`) before reading the query; the page redirects to sign in with `returnTo` set to the report URL including its filters, and after sign-in the admin lands back on the same view

#### AC-ERROR-2: Signed-in non-admins get 403, never a 422
**Priority**: MUST
**Given** a signed-in user who is not `GLOBAL_ADMIN` and has no APPROVED `TEAM_ADMIN` membership (including a plain member and a banned admin)
**When** they call `GET /admin/payments-report` with a valid query and with an invalid query (unknown key, bad status)
**Then** both answer 403 `forbidden` (the policy runs in `onRequest`, before query validation, so the query shape is never leaked); `/admin/payments` renders the existing `NoAccess` page and none of the report's content

#### AC-ERROR-3: A team outside the caller's scope is a uniform 404
**Priority**: MUST
**Given** a team admin of Team A, and Team C which they do not administer, and a random unknown UUID
**When** they request `teamId=<C>`, then `teamId=<unknown>`
**Then** both answer an identical 404 `not_found` (same status, code, message; no timing or body difference that reveals Team C exists); for a team admin of A, a `teamId` of a team where they are only a MEMBER, or PENDING, is also that 404; a `GLOBAL_ADMIN` gets 404 only for an unknown id; the page shows the standard not-found view for such a URL

#### AC-ERROR-4: Bad query values are refused with field messages
**Priority**: MUST
**Given** an authorised caller
**When** the query has an unknown key, a `status` outside the six values, `q` shorter than 2 or longer than 100 characters after trim, a `from` or `to` that is not a real calendar date, `from` later than `to`, a `sort` or `dir` outside the allowed values, or a non-UUID `teamId`
**Then** the API answers 422 `validation_failed` with `fieldErrors` naming the field, and runs no query; on the page, a too-short `q` shows an inline message beside the Search field and an invalid `status`, `sort` or `dir` in the URL falls back to its default, so the admin never sees an error page for a hand-edited URL

#### AC-ERROR-5: A cursor from other filters or a tampered cursor is refused
**Priority**: MUST
**Given** a cursor issued for one filter set and sort
**When** it is sent with a different status, date range, team, `q`, sort or dir, or its bytes are edited, truncated or not base64url, or it names a value of the wrong type
**Then** the API answers 422 `invalid_cursor` and executes nothing from the cursor's contents; the page recovers by showing the first page of the current filters (like `paged()` in the dashboard page) instead of an error

#### AC-ERROR-6: A racing reminder refusal is shown inline and the row refreshes
**Priority**: MUST
**Given** a row that looked sendable when the page loaded, but meanwhile another admin sent a reminder (409 `reminder_too_soon`), the payment was put on hold (409 `payment_on_hold`), it was paid (409 `payment_settled`), or the admin lost access or the payment vanished (403 or 404)
**When** the admin confirms `Send reminder`
**Then** the matching message appears inline in the page's status region (no `alert`, `confirm` or `prompt`), the row re-renders from fresh data (cooldown text, `On hold` badge or no button, or dropped from an Unpaid list), no second email is sent, and the admin's filters and position are kept; a 401 sends them through `sessionExpiredUrl` back to this view

#### AC-ERROR-7: Blocked reminder states are explained, not silently missing
**Priority**: MUST
**Given** rows that cannot be reminded
**When** the Action cell renders
**Then** a PAID or FAILED row shows no button; a held row (`onHold`) shows `On hold` with the text `On hold - resolve in team payments` linking to that team's `/teams/[teamId]/manage/payments`; a row inside the 24 h cooldown shows the disabled button with `Reminder sent <time>. You can send another after <time>.`; a row of a payout-blocked team shows no button and the banking-blocked notice (see last section)

#### AC-ERROR-8: A failed report load is shown, not thrown
**Priority**: MUST
**Given** the API is unreachable or answers 5xx for the report
**When** the page renders
**Then** it shows a plain failure line with a retry link to the same URL (the header and filters still render), logs only the action, status and code, and does not leak a stack trace or any filter text

#### AC-ASYNC-1: Sending is observable and a repeat press sends one email
**Priority**: MUST
**Given** the reminder confirm is open on a row
**When** the admin confirms, and then presses confirm again or retries after a dropped connection with the same `changeKey`
**Then** the confirm shows the pending label `Sending...` and is not pressable twice while in flight; the `changeKey` is generated when the panel opens and kept until success; a replay answers the same 202 and sends no second email (existing server behaviour, relied on here)

#### AC-ASYNC-2: The cooldown ends visibly
**Priority**: SHOULD
**Given** a row in cooldown whose `reminderAvailableAt` has now passed
**When** the admin reloads or re-submits the filter form
**Then** the row offers an enabled `Send reminder` again (the page's `now` is a single server clock per render, so server and browser agree); before that instant the control stays `aria-disabled` and does nothing when activated

#### AC-VERIFY-1: The response and the page never contain an email address
**Priority**: MUST
**Given** seeded players with distinct emails, and a search that matched one by its email
**When** the API response (all statuses, all sorts, errors included) and the rendered HTML are scanned
**Then** no seeded email string appears; `AdminPaymentsReportRow` is a strict schema without an email field, and the repo query never selects `users.email` into the result (it is used only in the `WHERE`)

#### AC-VERIFY-2: Logs never contain the search text or cursor
**Priority**: MUST
**Given** a request with `q=<distinctive text>` that succeeds, one that is refused (403, 404, 422), and one with a `cursor`
**When** the API's log output for those requests is captured
**Then** the distinctive `q` text appears in no line, including Fastify's request/response lines (the logger's query masking has `q` added to `EXACT_QUERY_NAMES`, and `cursor` too, since a cursor can carry a player-name sort value); the module's own event logs the filter shape (status, whether a date range, team, search or cursor was used, sort, dir) and the row count only

#### AC-VERIFY-3: Every answer is uncacheable
**Priority**: MUST
**Given** the report route
**When** it answers 200, 401, 403, 404 or 422
**Then** each response carries `cache-control: no-store`; the `/admin/payments` path is added to `PROTECTED` in `apps/web/src/proxy.ts` so it is also marked `no-store` and signed-out visitors are redirected

#### AC-VERIFY-4: The policy is default-deny and reads membership fresh
**Priority**: MUST
**Given** the new `requireAnyTeamAdminOrGlobal()` policy kind in `apps/api/src/lib/auth/policy.ts` with its check in `guards.ts`
**When** the route-policy enumeration test and the guard tests run
**Then** `GET /admin/payments-report` declares exactly that policy; the check passes `GLOBAL_ADMIN` or any APPROVED `TEAM_ADMIN` row, fails PENDING, REJECTED, BANNED and `MEMBER` rows, caches nothing, and the OpenAPI document gains the bearer requirement plus 401 and 403 responses through the existing `withAuthDocs`

#### AC-VERIFY-5: The report is read-only and money stays exact
**Priority**: MUST
**Given** the `apps/api/src/modules/admin-report/` module
**When** the structural boundary test (like `billing/boundaries.test.ts`) and the money test run
**Then** the module contains only SELECTs, no write to `payments`, `payment_reminders` or any table; amounts leave as `moneyStringSchema` 2-dp strings, `amount` sorts numerically in SQL, and no `number`, `parseFloat` or float conversion touches a money value (P2)

#### AC-VERIFY-6: The migration enables trigram search and is reversible
**Priority**: MUST
**Given** `db/migrations/20261204000100000_admin_payments_report.sql` applied to a fresh Postgres 17
**When** the migration test inspects `pg_extension` and `pg_indexes`, then applies the Down Migration
**Then** `pg_trgm` is installed and GIN `gin_trgm_ops` indexes exist on `users.full_name` and `users.email`; the Down Migration drops both indexes (and the extension if nothing else uses it) cleanly; `types.generated.ts` shows no drift

#### AC-VERIFY-7: pg_trgm on the production Postgres is a hard prerequisite of Phase 1
**Priority**: MUST
**Given** the production managed Postgres
**When** Phase 1 is about to start
**Then** the owner has confirmed `CREATE EXTENSION pg_trgm` is permitted, recorded in the task's Execution State; if it is not permitted, or the answer is not yet known, Phase 1 HALTS and the task returns to the human for a re-plan; there is no silent fallback to unindexed `ILIKE`, and no migration or search work proceeds on the assumption that one exists

#### AC-VERIFY-10: A global-admin search at scale uses the trigram index
**Priority**: MUST
**Given** an integration database seeded with at least 5,000 users and at least 20,000 payments across at least 20 teams, statistics refreshed (`ANALYZE`)
**When** a `GLOBAL_ADMIN` report query with `status=ALL`, no dates, no `teamId` and a `q` search (for example 4 characters of a name, and separately of an email) is run under `EXPLAIN` through the same repo query the route uses
**Then** the plan contains a Bitmap Index Scan on the `users` trigram index (the `full_name` index for a name search, the `email` index for an email search) and not a sequential scan of `users`; the test asserts the plan shape only, with no wall-clock threshold

#### AC-VERIFY-8: Contracts and docs match the code
**Priority**: MUST
**Given** the new shared schemas in `packages/shared/src/api/admin-report.ts`, the `GET /auth/me` change and the new `invalid_cursor` error code
**When** the OpenAPI drift check, schema tests and enum-parity tests run
**Then** `apps/api/openapi.yaml` contains `listAdminPaymentsReport` and the updated `getMe` response with no drift, the query schema is strict with the documented defaults (`status=UNPAID`, `sort=dueDate`, `dir=asc`), `invalid_cursor` is in `ErrorCode` with a 422 mapping and a safe message in `apps/api/src/lib/http/errors.ts`, and the web `api-client` imports the same schemas

#### AC-VERIFY-9: The page is usable on a phone and by keyboard and screen reader
**Priority**: MUST
**Given** `/admin/payments` at 360 px and at desktop width, with rows, an open reminder confirm and an empty state
**When** the Playwright `scan` helper (axe, no-horizontal-scroll, 44 px targets) runs
**Then** there is no axe violation of impact critical, no horizontal scroll, every control is at least 44 px, rows stack into labelled cards below 640 px with the header row kept for screen readers (same pattern as `admin-payments-table.tsx`), sortable headers are real links/buttons with `aria-sort`, and the filter form works with JavaScript disabled

#### AC-INTEGRATION-1: Scope, filters, sort and paging are proven against a real Postgres
**Priority**: MUST
**Given** a seeded database with three teams, a team admin of two of them, a plain member, a banned admin and a `GLOBAL_ADMIN`, and payments across every status
**When** the API integration suite calls the real route (no mocked repo) for each caller kind with and without `teamId`, each status, date range, search, each sort key and direction, and follows cursors to the end
**Then** every response equals what direct SQL over the seeded rows predicts: scope, the `teams` list (name order, filter-independent), counts, order, no duplicates, `onHold` equal to an existing HELD attempt, `lastReminderAt` equal to the newest `payment_reminders` row, `reminderAvailableAt` equal to that instant plus 24 h (null when none)

#### AC-INTEGRATION-2: The reminder from the report is the real reminder
**Priority**: MUST
**Given** the E2E stack with Mailpit and a team admin of two teams
**When** the journey in `apps/web/e2e/admin-payments-report.spec.ts` filters Unpaid, searches a player, sends a reminder, tries a second one, and a plain player visits the URL
**Then** Mailpit holds exactly one `payment-reminder` email to that player, the second attempt is blocked by the disabled cooldown control, the same `lastReminderAt` shows on the team's manage/payments page, and the plain player has no header link and gets the no-access page

### Scope Boundaries
- **In scope**: the `/admin/payments` page and header link; `GET /admin/payments-report` with scope resolution, six statuses, NZ session-date range, team filter, name-or-email search, four sort keys, keyset paging (50, next and previous); the `teams` scope list in the response; the `requireAnyTeamAdminOrGlobal()` policy; `canViewPaymentsReport` on `GET /auth/me`; the `pg_trgm` migration; the new `invalid_cursor` error code; reuse of `ReminderConfirm` and the existing reminder endpoint; masking `q` and `cursor` in request logs; OpenAPI regeneration; the Phase 3 E2E spec.
- **Out of scope**: bulk reminders; CSV or Excel export of the report; showing any email; changes to `/teams/[teamId]/manage/payments` or to the reminder rules (cooldown, hold, idempotency); resolving a hold from this page (link only); invoice download links on report rows; hold or payout-block actions; offset or page-number paging; totals or charts; subscription payments. Subscription billing is out of scope per productBrief and no code path writes a `payments` row with `registration_id` NULL today, so the report intentionally lists registration payments only (an inner join through `registrations` and `game_sessions`). Building subscription billing must revisit this report.
- **Dependencies**: wallet-and-akahu-billing (payments, reminders, `payment_attempts`, `payout_blocked_at`), player-dashboard (header link pattern, `paged()` fallback), auth-and-user-roles (`requireAuth`, guards, `/auth/me`), team-management (`team_members`, `teams`), platform-foundation (migrations, Kysely codegen, OpenAPI drift check), and, as a hard prerequisite, a production Postgres that permits `CREATE EXTENSION pg_trgm` (AC-VERIFY-7; Phase 1 halts if not).
- **NFR implications**: privacy (NZ Privacy Act 2020: email never returned, search text and cursors never logged, `no-store`); P1 (reads trust DB constraints, one row per payment because `payments.registration_id` is UNIQUE); P2 (exact money); P3 (the session-date filter uses the existing `game_sessions.date`, the NZ local date, so no time-zone arithmetic in app code; instants returned as UTC ISO and formatted for Pacific/Auckland only in the UI); P7 (no new config); accessibility (44 px targets, axe clean, no-JS filter form); observability (`traceId` on request lines, structured event with filter shape and row count only). Performance: one report query per page plus a small scope lookup for `teams`; search relies on the trigram GIN indexes on `users.full_name` and `users.email` (required, not optional; plan shape asserted in AC-VERIFY-10), and the default view on the existing `payments(team_id, status, due_date)` index.

### Creative Exploration Needed
Specification is concrete: proceed to implementation planning. These gap-fills were not settled by the approved design; each has a default used above, flagged for a quick human check at spec review.

- **Payout-blocked teams (MEDIUM-LOW).** The per-team page hides Send reminder for a payout-blocked team (`adminRowAction` with `payoutBlocked`), but the approved row shape has no such flag and `ReminderConfirm` requires the prop. Default used: add `payoutBlocked: boolean` to `AdminPaymentsReportRow` (joined from `teams.payout_blocked_at`; no new data exposure) so the report matches the per-team page. If you would rather leave reminders enabled, drop the field and pass `false`.
- **`canViewPaymentsReport` placement and web action reuse (MEDIUM).** Default: a top-level sibling of `user` in `MeResponse` (`{ user, canViewPaymentsReport }`), not a field of `PublicUser`, so sign-in and register responses are unchanged. `sendReminderAction` (`apps/web/src/lib/billing/actions.ts`) revalidates only `/teams/[teamId]/manage/payments` and uses it for session-expiry `returnTo`; reuse therefore needs a small web-side extension (a hidden `returnTo`/surface field so it revalidates and returns to `/admin/payments?...`). The API endpoint stays unchanged. The page also needs `ManageProvider` and a `SectionStatus section="payments"` because `ReminderConfirm` reads the manage context.
- **Smaller defaults (MEDIUM).** `dir` defaults to `asc` for every sort key; row copy for the cooldown and sent time reuses the existing `reminderCell` and `cooldownText` helpers (`Reminder sent <time>. You can send another after <time>.`) instead of the shorthand `Reminded <time>; available <time>` in the design; adding `q` to the logger's `EXACT_QUERY_NAMES` also masks the `q` of `GET /teams/find` in logs (harmless, arguably better).

New files not in the roadmap list: none beyond those already listed, apart from edits to `apps/api/src/lib/logger/logger.ts`, `apps/api/src/lib/http/errors.ts` + `packages/shared/src/api/errors.ts` (`invalid_cursor`), `apps/web/src/proxy.ts`, `apps/web/src/lib/billing/actions.ts`, `apps/web/src/components/billing/reminder-confirm.tsx` (optional surface prop), and `apps/web/src/lib/api-client.ts` (new `adminPaymentsReport`).

## User Journey Definition

**Feature Type**: End-User Feature
**Creative Phase Required**: Yes - Architecture + UI/UX (completed conversationally by /yay:brainstorm; see `memory-bank/creative/admin-reporting-dashboard-design.md`)

### Invocation Method (End-User Features)
- **Location**: site header (`apps/web/src/components/site-header-links.tsx`), on every page
- **Element**: `Payments report` link, immediately after the `Dashboard` link, to `/admin/payments`
- **Visibility**: conditional, shown only when the signed-in user is GLOBAL_ADMIN or holds at least one APPROVED TEAM_ADMIN membership (`canViewPaymentsReport` from `GET /auth/me`)
- **Navigation**: sign in → header `Payments report` → `/admin/payments` opens filtered to Unpaid, all dates, oldest due first

### Success Criteria (End-User Features)
- **User sees**: a table of unpaid payments across their teams (Player · Team · Session date · Guests · Amount · Status/On hold · Due · Last reminded · Action); after sending a reminder, the row shows `Reminded just now` and the button is disabled until the cooldown ends
- **User can verify at**: `/admin/payments` (row's Last reminded) and the team's `/teams/[teamId]/manage/payments` (same lastReminderAt); Mailpit in dev shows the `payment-reminder` email
- **Data persisted**: a `payment_reminders` row (existing table) per sent reminder; the report itself is read-only
- **Observable within**: immediately on reload; email enqueued in the same transaction

### Acceptance Criteria
The full acceptance criteria list (AC-ENTRY, AC-HAPPY, AC-ERROR, AC-ASYNC, AC-VERIFY, AC-INTEGRATION) is in `## Specification` > `### Acceptance Criteria` above.

## Test Strategy

### Approach
- **Emphasis**: integration (API against a real Postgres, per systemPatterns Testing Patterns), with unit tests for cursor/schema logic and web component tests; E2E after UAT
- **Target test count**: about 55 across phases. Justified by the scope matrix (three caller kinds × team filter), six statuses, four sort keys × two directions with paging, and search escaping.

### File Organization
- **New test files**:
  - `apps/api/src/modules/admin-report/cursor.test.ts`: encode/decode per sort key, filter binding, tamper rejection
  - `packages/shared/src/api/admin-report.test.ts`: query schema (defaults, strictness, q length, from ≤ to)
  - `apps/api/test/integration/admin-payments-report.int.test.ts`: scope, filters, search, sort/paging, no email in payload, 401/403/404/422
  - `apps/api/test/integration/admin-report-migration.int.test.ts`: extension and indexes exist; search plan can use the trigram index
  - `apps/web/src/components/admin-report/admin-report.test.tsx`: table, filter URL round-trip, empty states, reminder disabled reasons
  - `apps/web/e2e/admin-payments-report.spec.ts` (Phase 3, from the UAT E2E spec)
- **Extend existing**:
  - `apps/web/src/components/site-header.test.tsx`: link shown/hidden by `canViewPaymentsReport`
  - `packages/shared/src/api/auth.test.ts` and the auth `/me` integration test: new flag
  - `apps/api/src/lib/auth/policy` tests: new policy kind
  - `apps/api/src/openapi.test.ts`: new operation present

### What NOT to Test
- Reminder cooldown/hold/idempotency server rules: already covered by billing reminder tests; the endpoint is reused unchanged
- Email rendering of `payment-reminder`: existing tests
- Postgres trigram matching semantics: the database's job; we only test that indexes exist and search results are correct

### Per-Phase Test Guidance
- Phase 1: about 38 tests. Cursor and schema units; policy; full API integration matrix; migration; `/me` flag; OpenAPI.
- Phase 2: about 14 tests. Header link visibility; page renders rows and empty states; filters/sort round-trip through the URL; reminder button disabled reasons and inline 409 handling.
- Phase 3: about 3 E2E journeys. Team admin of two teams filters Unpaid, searches, sends a reminder; second reminder blocked; plain player has no link and gets 403 on the URL.

## Implementation Roadmap

### New Source Files (pin path + extension)
- [ ] `db/migrations/20261204000100000_admin_payments_report.sql`: `CREATE EXTENSION IF NOT EXISTS pg_trgm`; GIN `gin_trgm_ops` indexes on `users.full_name` and `users.email`
- [ ] `packages/shared/src/api/admin-report.ts`: `AdminPaymentsReportQuery`, `AdminPaymentsReportRow`, `AdminPaymentsReportResponse` (`rows`, `nextCursor`, `prevCursor`, `teams`)
- [ ] `apps/api/src/modules/admin-report/routes.ts`: `GET /admin/payments-report` (operationId `listAdminPaymentsReport`, `cache-control: no-store`)
- [ ] `apps/api/src/modules/admin-report/service.ts`: scope resolution + team filter check
- [ ] `apps/api/src/modules/admin-report/repo.ts`: single Kysely query with keyset seek
- [ ] `apps/api/src/modules/admin-report/cursor.ts`: opaque cursor bound to filters and sort
- [ ] extend `apps/api/src/lib/auth/policy.ts` (+ guards): `requireAnyTeamAdminOrGlobal()`
- [ ] extend `apps/api/src/app.ts`: register module with `/admin` prefix
- [ ] extend `packages/shared/src/api/auth.ts` + auth service: `canViewPaymentsReport` on `GET /auth/me`
- [ ] regenerate `apps/api/openapi.yaml` (`pnpm openapi`)
- [ ] `apps/web/src/app/admin/payments/page.tsx`: server page reading `searchParams`
- [ ] `apps/web/src/components/admin-report/admin-report-filters.tsx`: GET form (status, from, to, team, q)
- [ ] `apps/web/src/components/admin-report/admin-report-table.tsx`: sortable headers, mobile cards, paging links, empty states
- [ ] `apps/web/src/lib/admin-report/view.ts`: searchParams ⇄ query mapping, sort-toggle URLs, reminder availability text
- [ ] extend `apps/web/src/components/site-header-links.tsx` (+ session state): `Payments report` link
- [ ] reuse `apps/web/src/components/billing/reminder-confirm.tsx` with the row's `teamId`

### Phases
- [ ] Phase 1: Migration and API. `pg_trgm` + indexes (hard gate: confirm production Postgres allows `pg_trgm` first; if not, HALT and return to the human for a re-plan, no unindexed fallback), new policy, `admin-report` module, shared schemas, `/me` flag, OpenAPI regen
- [ ] Phase 2: Web. Header link, `/admin/payments` page, filters, sortable table, paging, reminder row action, empty states
- [ ] Phase 3: E2E. Implement the UAT-generated E2E spec

## Creative Phases

- [x] Architecture design → complete (`memory-bank/creative/admin-reporting-dashboard-design.md`, via /yay:brainstorm)
- [x] UI/UX design → complete (`memory-bank/creative/admin-reporting-dashboard-design.md`, via /yay:brainstorm)

---

## Execution State

**Build Status**: IDLE
**Current Phase**: BUILD
**Last Completed**: Brainstorm (design approved 2026-12-04)
**Can Resume**: NO

### Active Sub-Agents
(none)

### Completed Steps
- Brainstorm: design approved 2026-12-04 by Quy Nguyen
- Quality gates: taxonomy CLEAN (35 ACs); concrete-spec PASS (End-User Feature); glossary skipped (c4-glossary.md not built); Test Strategy populated
- BRAINSTORM CRITIQUE: codex — usable

## Plan Critique

**Backend**: Codex (`adversarial-review`, creative-critique seam) · **Verdict**: needs-attention · **Date**: 2026-12-04

Summary: the plan had a broken GLOBAL_ADMIN team-filter UX, an unsafe search-performance fallback, and an overstated claim about subscription payments.

| Severity | Finding | Disposition |
|---|---|---|
| high | GLOBAL_ADMIN with no memberships gets no Team select (spec sourced options from `GET /teams/mine`, contradicting the approved design) | applied: response carries `teams` (caller's scope, every team for GLOBAL_ADMIN); AC-HAPPY-9, AC-INTEGRATION-1 updated (Spec Writer re-dispatch) |
| high | Unindexed-ILIKE fallback can scan everything for a GLOBAL_ADMIN search | applied: `pg_trgm` is a hard Phase 1 prerequisite (HALT and re-plan if not permitted); AC-VERIFY-7 rewritten; AC-VERIFY-10 asserts the trigram index is used at scale; design doc Risks and Phase 1 text updated |
| medium | Subscription payments (`registration_id` NULL) silently excluded | applied: Scope Boundaries states the exclusion as deliberate (subscriptions out of scope, no writer exists) and that building subscriptions must revisit the report |
