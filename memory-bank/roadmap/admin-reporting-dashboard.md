---
version: v1.0.0
status: planned
priority: medium
complexity: 3
linked_tasks: [admin-reporting-dashboard]
created: 2026-09-29
---

# Admin Reporting Dashboard

Master view of all player registrations across sessions for team/global admins (PRODDUCT-OVERVIEW §9). Its main job is chasing unpaid money (brainstorm 2026-12-04).

- One cross-team `/admin/payments` page: a team admin sees every team they administer, GLOBAL_ADMIN sees all teams
- Filter by status (default Unpaid = PENDING + OVERDUE), session date range and team; search by player name or email (email is searchable but never shown); sortable by due date, amount, player name and session date
- Server-side keyset pagination (50 per page), consistent with every other list
- Row action: send payment reminder, reusing the existing per-payment reminder endpoint (24h cooldown, hold refusal)
- `pg_trgm` GIN indexes on `users.full_name` and `users.email` for search

**Depends on**: wallet-and-akahu-billing (Phases 1-6 merged; reminders exist)

**Complexity rationale**: inferred by /yay:brainstorm. New migration with a Postgres extension, a new cross-team authorization policy, a new API module with multi-key keyset cursors, and a new web page with a header entry point → Level 3. (Was Level 2 at creation, before the cross-team scope and trigram search were settled.)
