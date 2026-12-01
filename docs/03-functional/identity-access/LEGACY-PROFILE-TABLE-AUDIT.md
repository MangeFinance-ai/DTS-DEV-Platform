# Legacy profile table (`admin.app_user`) — read-only audit and retirement plan

Recorded 2026-09-26. Everything below is from **read-only** queries against live DruthionOne (`<PROD_PROJECT_REF_REDACTED>`) and from reading the
repository; nothing was written anywhere. Row-level facts (a user id, a role) are counts and ids only — no name or e-mail address appears
below. The runnable version of the inventory queries is [`supabase/audits/legacy_profile_table_inventory_2026-09-26.sql`](../../supabase/audits/legacy_profile_table_inventory_2026-09-26.sql).

## 1. The table exists, renamed, outside the migration system

Live: `admin.app_user` **does not exist**; `admin.app_user_old` does (11 rows, RLS on). Its primary key, unique indexes and sequence still
carry the original `app_user_*` names — the signature of a plain `ALTER TABLE ... RENAME`, not a rebuild. No file in any branch of this
repository mentions `app_user_old`, so the rename happened outside the migration system, after `20260930220000` was applied live but before
this audit. Consequence: `admin.fn_caller_user_id()` (and everything built on it) currently raises `relation "admin.app_user" does not exist`
the moment it runs — confirmed live. Migration **`20260930225000`** (proposed, not applied) renames the table back to `admin.app_user` — a
single `ALTER TABLE`, refusing to run if both or neither name exists — so that `230000` onward, which all assume the original name, can be
applied. See §7 for why the model keeps that name for the transitional foreign key.

## 2. What depends on it (repository, latest definition of each object)

| Kind | Count | Detail |
|---|---:|---|
| Functions naming `admin.app_user` | 39 | listed by the inventory script §2; includes every legacy identity resolver |
| Functions calling `fn_caller_user_id` / `fn_is_active_app_user` / `fn_mfin_is_active_app_user` | 50 | the resolvers themselves and everything that calls them |
| RLS policies calling those resolvers | 24, on 21 tables | `admin.application*`, `admin.city/country/state`, `admin.privilege`, `admin.role_application`, `admin.user_context`, `admin.user_creation_request`, `admin.user_organization` (×3), `admin.user_role` (×3), `app_audit.user_login_session`, `mfin.code_list`, `mfin.code_value`, `mfin.currency`, and the eight `wfo.*` self-service policies below |
| Foreign keys into the table | ~40 | audit-stamp columns (`created_by`, `actor_user_id`, …) across `admin.*`, `app_audit.*`, `wfo.*`; every one is `ON DELETE RESTRICT` / `NO ACTION` / `SET NULL`, none `CASCADE` |
| Views | 2 | `admin.v_organization_user_access`, `admin.v_user_effective_access` (both `security_invoker`) |
| Storage policies | 2 | `employee manages own profile photo`, `employee manages own documents` — both key the folder off `wfo_employee.app_user_id` via `fn_caller_user_id()`, both `to public` |
| Unconstrained legacy-id columns (no FK, just a bare bigint) | ~60 | `created_by` / `updated_by` on most `admin.*` and `mfin.*` master-data tables — informational only; nothing here reads them for authorization |

## 3. `wfo_employee.app_user_id` specifically — 14 functions named in the task, classified

| Function | Repo source | Reads / writes `app_user_id` | Disposition |
|---|---|---|---|
| `wfo.fn_current_employee_id()` | `230000` | reads — **already Auth UUID** (`auth_user_id = auth.uid()`) | re-asserted verbatim by `305000`, not changed |
| `wfo.fn_my_profile_summary()` | `300000` | reads `auth.uid()` only | already Auth UUID; not touched by `305000` |
| `wfo.fn_update_my_profile_photo(text,timestamptz)` | `110000` | reads+writes via `fn_caller_user_id()` | **rewritten** to `auth.uid()` + active organization (`305000`) |
| `wfo.fn_create_employee_record(bigint,uuid,bigint,jsonb)` | `260000` | **writes** `app_user_id` on INSERT | **rewritten**: the parameter stays (no caller signature breaks) but is ignored; every new row has `app_user_id = NULL` |
| `wfo.fn_provision_employee(jsonb)` | `300000` | **writes** `app_user_id` on Add Login (`UPDATE ... SET app_user_id = v_profile`) and via `fn_create_employee_record` | **rewritten**: Add Login sets `auth_user_id` only; `mode = 'existing'` (conversion) now raises `0A000` |
| `admin.fn_provision_app_user_from_request(bigint,uuid)` | `250000` | **writes** `app_user_id` (and `auth_user_id`) when linking the requesting employee | **rewritten**: the link sets `auth_user_id` only |
| `wfo.fn_hire_employee(jsonb)` | `230000` | reads (the "convert app user" branch) + writes on INSERT; no UI caller | **retired** to a refusing stub (`0A000`) |
| `wfo.fn_link_employee_login(uuid,bigint)` | `230000` | reads + **writes** `app_user_id` and `auth_user_id`; no UI caller (`auth-uuid-discipline.test.ts` fences it) | **retired** to a refusing stub |
| `wfo.fn_eligible_app_users_for_employee(text)` | `110000` | reads (`fn_caller_user_id`, and matches `e.app_user_id = au.user_id`); no UI caller | **retired** to a refusing stub |
| `wfo.fn_request_employee_login(uuid,bigint,bigint)` | `220000` | reads `v_employee.app_user_id` to refuse a double-request; the *approved* path still runs through `fn_provision_app_user_from_request` | **retired** to a refusing stub — Request Login (Administration's own approval queue) is a *different*, still-current path (see below) |
| `admin.fn_delete_organization_cascade(bigint,text,text)` | `210000` | reads (cascades other tables keyed by legacy id) | **kept, documented transitional** — deletes admin-side rows, not an employee-creation path |
| `admin.fn_provisioning_diagnostics(bigint)` | `220000` | reads (`admin.app_user%rowtype`, an admin-only read tool) | **kept, documented transitional** |
| `admin.fn_record_activity_ping/_login_event/_logout_event` | `160000`/`240000`(record_login_event is separate)/`916000` | read `fn_caller_user_id()` to stamp `app_audit.*` session rows | **kept, documented transitional** — session/audit plumbing, not identity or authorization |
| `admin.fn_submit_user_creation_request(...)` | `926000`/`230000` | reads `fn_caller_user_id()`; writes `admin.user_creation_request`, not `wfo_employee` | **kept, documented transitional** — Administration's request-queue path, separate from Workforce employee creation |

**Important distinction the audit surfaced:** `wfo.fn_request_employee_login` (retired) is the button on an *employee's* record that raised a
request through `admin.fn_submit_user_creation_request`. That underlying request-queue mechanism, and its approval path
(`admin.fn_provision_app_user_from_request`), are **not** retired — they are how Administration's "User Creation Requests" screen works for
every kind of account, not only Workforce employees. Retiring the *employee-side convenience button* does not retire the *queue*.

## 4. Backfill eligibility — `wfo_employee.app_user_id → admin.app_user_old.user_id → .auth_user_id → auth.users.id`

Live: **0 employee rows** (`wfo.wfo_employee` is empty — Workforce has not been used yet). The eligibility rule implemented in
`wfo.fn_backfill_employee_auth_user_id` (migration `305000`) is written for when it is not, and requires **all** of:

1. an employee row with `app_user_id` set and no `auth_user_id` yet;
2. a legacy profile row for that `user_id`;
3. that profile has an `auth_user_id`, and that Auth user **exists and is not soft-deleted**;
4. the mapping is **unambiguous** — exactly one legacy profile row carries that `auth_user_id` (the legacy table has no unique constraint on it);
5. the profile's e-mail equals the Auth user's e-mail (a cross-check against a hand-edited or drifted profile row);
6. the resulting `(organization, auth_user_id)` pair does not already belong to a **different** employee in that organization.

Any row failing (2)–(6) is reported (`not_migrated`, with the specific reason) and **never guessed**; an employee whose `auth_user_id` is
already set is reported `already_linked` (matches) or `needs_review` (disagrees with the legacy mapping) and is **never overwritten**. On the
live data there is nothing to report because there are no employee rows yet; `supabase/audits/org_admin_employee_backfill_preview.sql` and a
dry run of the new function (`select * from wfo.fn_backfill_employee_auth_user_id(true)`) are how to re-check this on a database that has any.

## 5. RLS and storage policies — legacy identity in, Auth UUID out

Eight `wfo.*` self-service policies and both storage policies key off `wfo_employee.app_user_id = admin.fn_caller_user_id()`. Migration
`305000` rewrites each **in place** (`ALTER POLICY`, never `DROP`+`CREATE`, so a table or bucket is never unprotected for even an instant) to:

```
auth.uid() = wfo_employee.auth_user_id   -- via wfo.fn_is_own_employee_record(organization_id, employee_id)
  AND organization_id = admin.fn_caller_organization_id()   -- the ACTIVE organization
  AND admin.fn_has_interface_privilege_in_org(organization_id, array['WFO_MY_*'], '<privilege>')
```

Two gaps `130000` opened (self-read of **personal data** and of **certifications**) are **repaired** here as new permissive policies, not
reopened at the old, wider scope: read-only, same Auth-UUID-and-active-organization shape, same interface privilege gate
(`WFO_MY_PERSONAL` / `WFO_MY_CERTIFICATION`). A **document self-read** policy is added the same way (there was none before). Storage
policies are also narrowed from `to public` to `to authenticated`.

## 6. Edge Functions and frontend — not touched in this pass

No Edge Function or frontend file references `wfo_employee.app_user_id` directly today (`db.ts`'s allow-list already only exposes the
Auth-UUID-keyed RPCs; `auth-uuid-discipline.test.ts` already fences the retired names out of the UI). This is a **backend-only** migration;
no frontend or Edge file is touched by it, per this task's constraint.

## 7. What stays, and why (`app_user_id` is not dropped)

`wfo_employee.app_user_id` keeps its column, its foreign key to the legacy table, and its existing values. A trigger
(`trg_wfo_employee_app_user_id_readonly`) makes it **read-only** from `305000` onward: a new row must have it `NULL`; an existing value cannot
change. Nothing is guessed, cleared or migrated into it. It is dropped only after every remaining reader in §3 (the four "kept,
transitional" functions) has migrated to something else, or been retired in its own reviewed migration — a decision for whoever owns those
call sites, not a side effect of this one.

## Staged retirement plan (this migration is Stage 0 + most of Stage 3/4)

| Stage | What | Status |
|---|---|---|
| 0 | Table has its original name (`225000`) | proposed |
| 1 | Auth UUID column, FK, partial unique index on `wfo_employee` | already done by `230000`; re-asserted by `305000`'s preflight |
| 2 | Employee / admin backfill (`wfo.fn_backfill_employee_auth_user_id`, `wfo.fn_backfill_organization_administrators`) | proposed (`305000`, `310000`) — nothing to backfill live today |
| 3 | Migrate callers (RLS, storage, the six functions in §3 marked *rewritten*, four retired) | proposed (`305000`) |
| 4 | Remove legacy writes (`app_user_id` made read-only) | proposed (`305000`, PART G) |
| 5 | Validate (SQL suite, rehearsal) | not run — see the checkpoint report |
| 6 | Archive / retire the column, with a reversible backup | **not proposed here** — needs the four transitional functions in §3 migrated first |
