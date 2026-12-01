# Decommissioning `admin.app_user` — target model, findings and staged cutover

Status 2026-10-07: **the complete cutover passes locally on a freshly dumped, anonymized production-shaped scratch database. Nothing has been applied to production; `admin.app_user` remains intact there.** Production execution is governed by [APP-USER-PRODUCTION-CUTOVER-RUNBOOK.md](APP-USER-PRODUCTION-CUTOVER-RUNBOOK.md).
The earlier `app_user`-based access snapshot is withdrawn (`supabase/withdrawn/20261006-app-user-snapshot/`). Inventory: [APP-USER-DECOMMISSION-INVENTORY.md](APP-USER-DECOMMISSION-INVENTORY.md) (regenerate with `python3 supabase/audits/app_user_dependency_inventory.py`).

"MWF employee" is read as **`wfo.wfo_employee`** (the only canonical employee table; `auth_user_id` links it to Auth).

## 1. Target identity model
| Concern | Source of truth |
|---|---|
| Session identity | `auth.users.id` (`auth.uid()`) |
| Person / profile / name / contact / employment | `wfo.wfo_employee` (keyed by `organization_id, auth_user_id`) and its WFO tables |
| Membership | `admin.user_organization.auth_user_id` |
| Assignments | `admin.user_role.auth_user_id` |
| Active context | `admin.user_context.auth_user_id` |
| Definitions / grants | `admin.role`, `role_application`, `organization_role`, `role_interface_privilege` |
| System Administrator | active global `ADMIN` (role_id 1) in `user_role.auth_user_id`; **no employee row required** |
Three separate predicates replace `fn_is_active_app_user()`: *Auth account usable* (exists, not deleted/banned, password-change guard clear), *employee active in organization X* (`wfo_employee` row for that organization with a permitting `employment_status`), *global administrator*. A person is never globally deactivated because one organization's employee record ended.

## 2. What the audit found (live, 2026-10-06)
**Scale.** 114 foreign keys onto `app_user(user_id)` (10 identity-key, 104 actor/audit); 106 functions whose source references `app_user` / `fn_caller_user_id` / `fn_legacy_user_id_for` / `fn_is_active_app_user` (69 browser-callable, 4 dynamic SQL); 30 RLS policies; 2 views; 44 triggers; 114 numeric user/actor columns; 59 frontend source files, 8 Edge Functions, 99 historical migrations. This is a multi-migration programme, not a patch.

**Login blockers (all four must be replaced together):** `AuthContext` → `getAppUserByAuthId()` (reads `app_user` directly, also used by `wfo-employee.service` for the Manage-Access route); `fn_is_active_app_user()` and `mfin.fn_mfin_is_active_app_user()`; `fn_caller_user_id()` / `fn_legacy_user_id_for()` (called by 60+ functions and policies); `fn_auth_user_is_active()` (reads `app_user.status`).

**Stage 1 ambiguity report (read-only) — the core UUID columns are already clean:** active `user_role` rows without a valid Auth UUID **0**; active `user_organization` **0**; `user_context` without UUID **0** (7 rows, no duplicate key); login-linked employees without UUID **0**; `(organization_id, auth_user_id)` duplicates **0** in both `user_organization` and `wfo_employee`; terminated/suspended employees with an active login **0**. Foreign keys to `auth.users` already exist on all four UUID columns.
**Gaps to close in Stage 1:**
1. No UNIQUE `(organization_id, auth_user_id)` on `user_organization`, and no NOT NULL on the UUID columns of `user_role` / `user_organization` / `user_context` (data is clean, so both can be added).
2. Only about 14 UUID actor/audit columns exist; **~100 numeric actor columns** (`created_by`, `updated_by`, `verified_by`, `reviewed_by`, `actor_user_id`, ...) have no UUID twin. Plan: generate the UUID columns, backfill through the app_user mapping, and move every `*_stamp_audit` trigger from `fn_caller_user_id()` to `auth.uid()`.
3. **Six temporary principals (app_user 9–14) have no employee row** (one, #11, holds `MFINADMIN`). The owner approved deletion by six exact Auth UUIDs. They are archived and removed by `20261007102000`; no mapping is guessed from email and no retained employee can pass its preflight.

## 3. The staged cutover as built (all migrations written and tested on the LOCAL scratch database; **none applied to production**)

Each file in `supabase/migrations/` has a standalone rollback in `supabase/rollbacks/`. Apply them in this order (it is also the timestamp order, i.e. the order `supabase db push` would take):

| # | Migration | Stage | What it does |
|---|---|---|---|
| 0 | `20261005120000_wfo_ats_hardening` | (existing, unapplied) | ATS revokes + cascade ATS block. **Must go first**: its md5 preflight matches only today's cascade body. |
| 0 | `20261006130000_wfo_update_employee` | (existing, unapplied) | `wfo.fn_update_employee` (employee edit persistence) |
| 1 | `20261007100000_uuid_identity_integrity` | 1 | UUID twin columns for every numeric actor/audit column + exact-mapping backfill; NOT NULL/uniques on the UUID keys |
| 1a | `20261007102000_temporary_test_users_cleanup` | 1b | Owner-approved and scratch-proven. Deletes only the six approved exact Auth UUIDs; archives every application-owned row; aborts on any other reference; migrates retained UUID `4da4deab-33ef-4a16-8107-aefe569ea5a4` from grant-equivalent `MFINADMIN` to `MFIN_ADMIN`; retires and blocks reassignment of the obsolete role |
| 1c | `20261007104000_user_role_dedupe_and_uniqueness` | 1c | removes surplus ACTIVE duplicate grants (keeper = earliest `created_at`, lowest id; archived), proves the set of distinct effective grants is unchanged, adds `uq_user_role_active_assignment` on `(auth_user_id, organization_id, role_id, application_id, module_id, interface_id) WHERE status` |
| 1b | `20261007105000_role_convergence_matrices` | 7 | role/matrix convergence (ROOT default NULL, EMPLOYEE/HRMANAGER/HRADMIN matrices) |
| 2 | `20261007110000_wfo_employee_backfill` | 2 | safety-net backfill for any *remaining* active legacy identity without an employee, by exact UUID and organization. After the approved six-user cleanup it inserts zero rows in scratch; any unexpected survivor/conflict aborts |
| 3 | `20261007120000_current_identity_and_access` | 2 | `admin.fn_current_identity_and_access(p_organization_id)` — one caller-bound read (9–24 ms in scratch) |
| 4 | `…130000_uuid_native_foundation`, `…135000_uuid_native_table_relaxations` | 3 | UUID active-account predicates, validators, evaluator; numeric NOT NULLs relaxed |
| 5 | `…140000` access management, `…150000` role management, `…160000` organizations, `…165000` ATS cascade block, `…170000` session/context, `…180000` user requests | 3–4 | every authorization function re-written on `auth.uid()`; numeric overloads kept side by side until stage 8 |
| 6 | `…190000_uuid_native_employee_provisioning`, `…195000_wfo_admin_template_completion` | 6 | New Employee = Auth user + employee + membership + roles, atomically; zero-grant refusal; WFO_ADMIN authority fix |
| 6b | `…197000_user_role_idempotent_inserts` | 6b | the three `user_role` writers end with `ON CONFLICT … WHERE status DO NOTHING` (idempotent provisioning) |
| 7 | `…200000_employee_directories`, `…205000_organization_people`, `…206000_actor_display_names` | 5 | directories from `wfo_employee` only |
| 7b | `…201000_employee_directory_all_employees` | 5b | Administration > Employees lists EVERY employee of the active organization (removes the ADMIN/ORG_ADMIN + has-login filter from the live body; permission boundary, exact-organization scope and ROOT entitlement unchanged); employees without a login are `NO_LOGIN` |
| 8 | `…210000_uuid_native_mfin`, `…212000_uuid_native_storage_policies` | 3 | MFIN and storage policies on the Auth UUID |
| 9 | `…214000_app_users_interface_route` | — | `APP_USERS` route → `/admin/employees` (no grant changes) |
| 10 | `…220000_legacy_function_cleanup` | 8a | archive + drop 37 legacy functions/overloads and 2 triggers; repoint 4 RLS policies; rewrite `fn_has_any_interface_privilege` |
| 11 | `…225000_legacy_numeric_columns_cleanup` | 8b | preflight (twin populated), archive, drop 111 numeric columns + `wfo_employee.id` (112 columns), with 115 constraints and 8 indexes; CHECKs re-stated on the twins |
| 12 | `…230000_app_user_quarantine` | 9 | rename to `admin.app_user_quarantine_20261007`, revoke every grant, preflight asserts zero dependents |
| — | `supabase/pending/20261007250000_drop_app_user.sql` | 10 | **NOT in `migrations/`.** Irreversible and separately invoked. Requires four same-session confirmations covering backup/restore test, UUID-only clients, controlled logins and quarantine observation; performs an immediate zero-dependency inventory and plain `DROP TABLE admin.app_user` without `CASCADE` |

`20261007104000` resolves the approved duplicate set: 170 active duplicate groups / 437 surplus rows were archived and removed in scratch while 1,053 distinct effective grants remained unchanged, then the partial unique index was added.

### 3a. Scratch results (`supabase/scratch/full_cycle.sh`, from a freshly rebuilt production-shaped database)

The approved deletion set is exact and closed:

| Legacy ID | Auth UUID | Label |
|---:|---|---|
| 9 | `4677a9c9-2fea-4b17-8962-380673510b2c` | Apple Admin |
| 10 | `68b71d6f-ea21-462d-afbb-29cbb53b29a1` | Tejasri Mulabachala |
| 11 | `54eaa4a4-5c55-41ea-b2ca-fd78d6b9936b` | Harry Potter |
| 12 | `a8346690-3a46-42c6-8517-1d77b55b1ec7` | Spider Man |
| 13 | `3b7d53c5-3ba0-4a20-a9fc-88e4c54610a1` | Wanda Witch |
| 14 | `8c488b67-dd83-407f-8edd-8a1434ae19c5` | Bruce Lee |

| Check | Result |
|---|---|
| all 29 forward migrations | applied, in order (the final drop is separate: `supabase/pending/20261007250000_drop_app_user.sql`) |
| SQL suites 10–70 (104 checks: 20+12+18+16+12+18+8) | all pass after forward; all pass again after rollback + reapply; all pass again with both **`admin.app_user` and its quarantine name physically absent**. Suite 40 reads 16, not 15: its ordinary-employee check used to sit behind `if v_child is not null` and silently vanished once the temporary accounts (the only `EMPLOYEE` holders) were deleted; it now builds its own persona and is unconditional (+1 fixture assertion). Suite 50 treats a login that still holds a creator-set temporary password as correctly refused (`must_change_password`) rather than as a failure |
| every rollback, newest first (incl. the previously untested 130000, 160000–212000) | all run; schema fingerprint (functions by body md5 CR-normalised, columns, constraints, indexes, policies, triggers, ACLs, key row counts) identical to the pre-cutover baseline **except one line**: `wfo.fn_ats_decide_offer` is not re-granted to `authenticated` — that is the existing ATS rollback's documented intent, not this series |
| dependency counts, before → after quarantine | FKs onto `app_user` 114 → 0; policies 28 → 0; views 2 → 0; triggers 44 → 0; functions naming it 105 → 3 (all three only contain the interface code `'APP_USERS'`) |
| cleanup | exact legacy IDs 9–14; 48 temporary dependent rows (41 `user_role`, 1 `user_context`, 6 `user_organization`) plus 6 `app_user` and 6 sanitized Auth archives; no employee row; administrator excluded; shared definition counts unchanged |
| retained MFIN access | both role matrices are the same 41 `FULL_ACCESS` grants across the same 41 interfaces and seven modules; bidirectional differences 0; effective grants 41 before and 41 after; obsolete role has 0 active holders |
| final-drop guard | refuses without confirmations; succeeds with all four in one local session; restricted plain drop; final table and quarantine name both absent |
| frontend / repository validation | `npm test`: 150 files / 2,675 tests pass (one earlier run under heavy CPU load showed 1 unidentified failure; the immediate rerun was fully green — recorded, not explained); `npm run build`: TypeScript + Vite pass; `npm run lint`: 0 errors, 55 pre-existing warnings (the `prefer-const` error in `previewAuthStorage.ts` is fixed; `supabase/scratch/**` is excluded as local tooling) |
| local browser validation (`npx playwright test --project=local-cutover`) | 13/13 against a LOCAL GoTrue + PostgREST stack over the scratch database (`supabase/scratch/local_stack.sh up`, `local_personas.sh`), passing both while `admin.app_user` is quarantined and with it physically absent. Every request is asserted loopback and free of `app_user`; the identity RPC is 200 for each persona; `/admin/app-users` (and numeric edit URLs) redirect to `/admin/employees`; the directory lists every employee of the active organization including a `NO_LOGIN` one, with Manage Access only on linked rows; org switching re-calls the same RPC; inactive, no-grant, no-login and other-organization personas fail closed |
| local Edge Functions (`local_stack.sh edge`, `local_edge_check.py`) | provision-employee (Add Login, create, replay), set-user-password, change-own-password, set-temporary-password (token) and the refusals all pass against the local runtime; none references `app_user` |
| quarantine observation | the quarantine table's `pg_stat` counters did not move across the browser and Edge flows (192/1363/24/0/12 before and after) |
Limits (unchanged): the simulation does not run PostgREST's pre-request hook or its 8 s role timeout, and the original production login failure was never captured, so the slow-read theory is **not** claimed as the root cause.

## 4. Approval gates (three separate approvals)
1. **UUID cutover**: apply the compatibility migrations through `214000`, deploy the exact UUID-only frontend/Edge build, then apply `220000` and `225000`. Not before the runbook preflight and logical-backup restoration test.
2. **Quarantine** (migration 12): only after the cutover has been live and observed, and PITR/backup availability has been confirmed in the Supabase dashboard (not verifiable from SQL).
3. **Final drop** (`supabase/pending/…250000`): only after a logical backup of the quarantine table is stored and the soak period has passed. **Not fixed until** controlled production accounts log in through the new path.

### 3b. Production deployment order

Use [APP-USER-PRODUCTION-CUTOVER-RUNBOOK.md](APP-USER-PRODUCTION-CUTOVER-RUNBOOK.md). The linked migration ledger diverges from the repository and `supabase db push --linked --dry-run` refuses, so this cutover uses reviewed manual `psql` application and separate post-success ledger reconciliation. Quarantine and final drop remain later, separately approved operations.

### 3c. Recovery plan
* **Before the numeric cleanup (migrations ≤ 9):** roll back newest-first with `supabase/rollbacks/`; nothing is destructive.
* **Cleanup (10–11):** the rollbacks replay the archives in `app_audit.legacy_object_archive` / `legacy_numeric_column_archive` (owner-only): functions with their ACLs, triggers, policies, columns, values, indexes and constraints. They refuse to run without the archive rows.
* **Quarantine (12):** rename back (`rollbacks/…230000`).
* **After the final drop:** SQL cannot undo it. Restore the quarantine table from the logical backup taken before the drop, then run the quarantine rollback and the earlier rollbacks. **Never rebuild the UUID↔legacy mapping from email.**

## 5. Immediate production safety
`admin.app_user` was verified present and populated (17/17 with UUID) on 2026-10-06. If it is ever found dropped or emptied: stop; confirm what is missing (table, constraints, rows); restore the table and its UUID↔legacy-id mapping from the latest verified backup or point-in-time recovery — **never rebuild a mapping from email**; restore service only long enough to run the controlled migration; report exactly what was restored. The 114 foreign keys mean a partial restore is not safe: restore table + constraints together. (PITR availability on this project has not been verified — confirm in the Supabase dashboard before any quarantine step.)

## 6. Timeout concepts (documented, none changed)
| Concept | Where it lives | Current value / unit | Owner |
|---|---|---|---|
| Frontend inactivity lock | `VITE_INACTIVITY_LOCK_SECONDS` read in `InactivityGate.tsx` (`Number()`, positive, else default) | **seconds**; `.env` = 2000; code fallback = 600 | frontend env |
| HTTP request timeout | supabase-js client (`src/lib/supabase.ts`) sets none | browser default | not configured |
| PostgreSQL `statement_timeout` | role settings: `anon` 3 s, `authenticated` 8 s, `authenticator` 8 s; database default 120 s | ms-parsed server settings | Supabase / DBA |
| `lock_timeout` | `authenticator` 8 s | | DBA |
| `idle_session_timeout`, `idle_in_transaction_session_timeout` | 0 (disabled) | ms | DBA |
| PostgREST request limit | not readable from SQL | unknown | Supabase dashboard |
| Auth session lifetime / JWT expiry | not readable from SQL | unknown | Supabase dashboard |
No frontend variable changes a PostgreSQL role timeout. The access function must stay well inside the existing 8 s limit. If a value of `2000` is intended for the inactivity lock, say whether it means seconds (33 min) or milliseconds — it is **not** being guessed; today 600 means ten minutes.
