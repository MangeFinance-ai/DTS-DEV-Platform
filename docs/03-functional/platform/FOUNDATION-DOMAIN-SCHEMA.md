# Foundation — domain schema architecture

Written for STAGE FOUNDATION-1 against `feature/mfin-go-live-finance` @ `39ea8c7`.

**Status: design + one implemented seam. No object has been moved, and no
migration in this stage has been applied.** Section 8 says what has to be true
before anything moves, and why that list is not negotiable.

---

## 1. Where everything lives today

One schema. All of it.

```
druthion_test          every table, view and function this product owns
auth                   Supabase-managed authentication
storage                Supabase-managed object storage
```

`druthion_test` was created, and granted to `anon`/`authenticated`, **before this
repository's migration history begins** — migration
`20260908180000_grant_service_role_druthion_test.sql` says so in its own header.
Nothing in `supabase/migrations/` creates it.

The name is a leftover: it reads like a scratch schema and is in fact the
production schema of a financial system. Renaming it is not on the table here
(section 8 explains why), but the domain split below makes it disappear as a
name anyone has to type.

## 2. Target architecture

| Schema | Holds | Exposed to PostgREST |
|---|---|---|
| `auth` | Supabase-managed authentication. Not ours. | no |
| `admin` | Platform administration: organizations, users, RBAC, the application/module/interface registry, audit trails, themes, and the reference data more than one product reads. | yes |
| `mfin` | Finance-domain canonical data and the `fn_mfin_*` contract functions. | yes |
| `wforce` | Workforce-domain canonical data. | yes |
| *(future product)* | its own schema, same rules | yes |

### Object ownership rules

1. **A table belongs to the product that owns its lifecycle**, not to whoever
   happens to read it. `customer` is MFIN's because MFIN creates, updates and
   governs customers; the fact that Administration can see one does not make it
   platform data.
2. **Reference data follows its readers.** Read by two or more products →
   `admin`. Read by exactly one → that product's schema. The evidence for each
   call is recorded in section 3, not assumed.
3. **Audit tables live with the thing they audit.** `access_change_audit` is
   `admin` because access is; `ar_invoice`'s stamping columns stay on the
   invoice.
4. **A function lives with the data it reads.** A function that reads across
   domains lives with the domain whose invariant it enforces, and is granted
   `execute` to the other.
5. **No object exists in two schemas.** Not as a copy, not as a convenience
   view. If two products need the same rows, the rows have one home and the
   other product reads them there.

### Naming conventions

Unchanged from what the repository already does, minus the redundant prefixes
the single schema forced:

- Tables: singular, `snake_case` — `ar_invoice`, not `ar_invoices`.
- Views: `v_` prefix.
- Functions: `fn_` prefix. **The `fn_mfin_` prefix becomes redundant once the
  schema says `mfin`, and it is still not to be renamed** — see section 8;
  renaming a function is a new function plus a drop, and every caller and every
  migration assertion that names it has to move in the same transaction.
- New products: the schema name is the product's lowercase code (`wforce` is
  the exception the WFO/WFO00001 reconciliation creates — see
  `docs/platform/FOUNDATION-ISSUES.md`).

### Cross-schema foreign keys

Allowed, and unavoidable. `mfin.legal_entity.organization_id` references
`admin.organization`; `wforce.wfo_person` will do the same. PostgreSQL does not
care which schema a referenced table is in.

What breaks is not the FK, it is the **name resolution around it**:

- A `references organization(organization_id)` written without a schema
  qualifier resolves through `search_path` at DDL time. After a split it either
  fails or — worse — resolves to a different table.
- **Therefore: every cross-schema reference is written fully qualified.** No
  exceptions, including inside function bodies.

### Cross-schema function calls

- Fully qualified, always: `admin.fn_caller_organization_id()`, never
  `fn_caller_organization_id()`.
- Every `SECURITY DEFINER` function keeps a pinned `search_path`, and the pin
  lists **only the schemas that function actually reads**, plus `pg_temp` last.
  A definer function pinned to all four schemas is a definer function nobody can
  reason about.
- There are **77 pinned `search_path = druthion_test, pg_temp` clauses** in
  `supabase/migrations/` today. Every one of them is wrong the moment its
  objects move, and none of them fails loudly when it is — it resolves to
  nothing and raises `relation does not exist` at call time, in production, on
  whichever code path ran first. This is the single largest mechanical risk in
  the move.

### Privilege model

Unchanged in shape, repeated per schema:

```
grant usage on schema <s> to anon, authenticated, service_role;
grant select, insert, update on <selected tables> to authenticated;   -- never `all`
grant all on all tables in schema <s> to service_role;
alter default privileges in schema <s> grant …;
```

RLS remains the boundary. Schema `usage` is not authorization — the existing
`20260908180000` migration exists precisely because someone assumed it was.

### API exposure

PostgREST serves the schemas named in `pgrst.db_schemas`. Today that is
`public, druthion_test` (the repository's own audit,
`supabase/audits/stage2c/10_postgrest_exposure.sql`, exists to confirm it).
**This is a Supabase project setting, not something a migration can change** —
Dashboard → Project Settings → API → *Exposed schemas*, or
`alter role authenticator set pgrst.db_schemas = …` if you have that level of
access. A migration that moves a table into an unexposed schema takes it off
the API, and the application sees `404` for a table that exists.

### Migration rules for future products

1. A new product gets a schema in its own forward-only migration, with grants
   and default privileges, before any of its tables.
2. Its `application` row, modules and interfaces are registered by migration —
   never by hand, never by the frontend. (CLAUDE.md rule 2.)
3. Its `application_code` is the schema name upper-cased, and is used verbatim
   by the frontend. See `docs/platform/FOUNDATION-ISSUES.md#wfo` for what happens when it
   is not.
4. Its schema goes into `pgrst.db_schemas` **and** into `DOMAIN_SCHEMA` in
   `src/lib/db.ts` in the same change.

## 3. Object inventory and target domain

Derived from `supabase/migrations/**` (2,554 `druthion_test.`-qualified
references) and from the frontend's own call sites. **Move risk** is: *L* — no
dependents outside its own domain; *M* — referenced by another domain's
function or FK; *H* — referenced by RLS policy predicates, definer functions, or
the frontend by name.

### A. Platform / admin

| Object | Target | Referenced by | Risk |
|---|---|---|---|
| `organization` | `admin` | everything; 90 refs | H |
| `app_user` | `admin` | RLS predicates in all three domains; 129 refs | H |
| `role`, `user_role`, `privilege`, `role_interface_privilege` | `admin` | RBAC functions, 255 refs combined | H |
| `application`, `application_module`, `application_interface` | `admin` | navigation, 294 refs | H |
| `organization_application`, `organization_location` | `admin` | admin screens | M |
| `installation_state`, `impersonation_audit`, `access_change_audit`, `acl_restore_point`, `password_admin_audit` | `admin` | admin only | L |
| `user_creation_request`, `user_login_session` | `admin` | admin only | L |
| `themes`, `organization_theme_settings` | `admin` | theme system | L |
| `user_organization`, `user_context`, `organization_role`, `role_application` | `admin` | **live only — not in any migration** | H |
| `v_user_effective_access`, `v_organization_user_access`, `v_organization_application_hierarchy` | `admin` | admin screens | M |
| `fn_caller_user_id`, `fn_caller_organization_id`, `fn_is_active_app_user`, `fn_is_confirmed_administrator`, `fn_has_interface_privilege_in_org`, `fn_has_any_interface_privilege`, `fn_effective_interface_privileges` | `admin` | **called from MFIN and WForce RLS policies** | H |
| the remaining ~30 `fn_*` admin routines (access, impersonation, bootstrap, login events, user-creation requests, themes) | `admin` | admin screens and triggers | M |

### B. Shared reference

| Object | Target | Why | Risk |
|---|---|---|---|
| `country`, `state`, `city` | `admin` | Read by Administration (organization addresses, access-control workspace) **and** by MFIN (`20260923100000_mfin_oob_foundation`). Two products → platform. | M |
| `currency`, `code_list`, `code_value` | `mfin` | Global rows with no tenant, but their RLS policies are named `mfin_*` and were written by `20260913100000_mfin_master_data_rls`. One product reads them. Promoting them to `admin` would move a policy set out from under the MFIN contract with nobody asking. Promote when a second product needs them, with the grant work that implies. | M |

**This is the answer to "does reference data belong in admin".** Not by
category — by reader count, evidenced per table. A blanket rule would have put
`currency` in `admin` and quietly orphaned six MFIN policies.

### C. MFIN

`legal_entity`, `legal_entity_currency`, `accounting_book`, `fiscal_calendar`,
`fiscal_year`, `accounting_period`, `chart_of_accounts`, `account`, `customer`,
`vendor`, `project`, `payment_term`, `document_sequence`, `service_item`,
`tax_regime`, `tax_jurisdiction`, `tax_category`, `tax_rate`, `ar_invoice`,
`ar_invoice_line`, `ap_invoice`, `ap_invoice_line`, `receipt`,
`receipt_allocation`, `payment`, `payment_allocation` → `mfin`.

Plus every `fn_mfin_*` routine (~30, including the whole tenant-alignment
family). Risk **H** across the board: each write contract's RLS and each
`fn_mfin_org_of_*` helper names its tables explicitly.

### D. WForce

`wfo_person`, `wfo_project`, `wfo_task`, `wfo_timesheet`, `wfo_leave_request`,
`wfo_requirement`, `wfo_onboarding_item`, `wfo_knowledge_article` → `wforce`.

Risk **L**. These are the youngest objects, created by four migrations in this
repository (`20260916142000`–`20260916145000`), with no cross-domain function
depending on them. **WForce is the only domain that could be moved on its own
today** — and even it needs the PostgREST exposure change first.

### E. Auth / Supabase-managed

`auth.users` and everything else under `auth`, `storage`, `realtime`. Not ours,
never moved, referenced by `app_user.auth_user_id` only.

### F. Legacy / unknown

`druthion_test_schema.sql` at the repository root is **0 bytes**. It is the file
whose name promises the baseline and it contains nothing. See section 8.

## 4. Database ownership is not the SYSADMIN role

The team's phrasing — *"admin tables … will be owned by sysadmin"* — reads two
ways, and only one of them is safe.

| | Database ownership | Application SYSADMIN |
|---|---|---|
| What it is | The PostgreSQL role in `pg_class.relowner` / `pg_namespace.nspowner` | A row in `admin.role` plus grants in `role_interface_privilege` |
| Who holds it | The migration role (`postgres` on Supabase) | A person, signed in through Supabase Auth |
| What it grants | DDL, and **RLS bypass on tables you own** | Whatever the RBAC rows say, and nothing else |
| Changed by | `alter … owner to` | Administration screens |

**A signed-in end user must never be a table or schema owner.** On Supabase the
browser reaches Postgres as `anon`/`authenticated`; the whole authorization
model is RLS. A table owner is exempt from RLS on that table unless
`force row level security` is set — so making the sysadmin account a table
owner would silently delete the tenant boundary for the one account that can see
every tenant. That is the worst possible place to lose it.

So:

- Schemas and tables are owned by the **migration role**, exactly as now.
- The application SYSADMIN gets platform-wide reach through **RBAC rows**, seeded
  idempotently, and through nothing else.
- No frontend code special-cases the sysadmin. (CLAUDE.md rule 2 already says
  this; it is repeated here because "make the demo work" is how it gets broken.)

## 5. The seam that exists now: `src/lib/db.ts`

The frontend used to spell `supabase.schema('druthion_test')` at **56 call sites
across 25 files**. Every one of those is a place the split would have had to
touch, and a place a reviewer would have had to check object by object.

`src/lib/db.ts` now holds:

- `DOMAIN_SCHEMA` — the domain → schema map. All three entries are
  `druthion_test` today, deliberately.
- `TABLE_DOMAIN` / `FUNCTION_DOMAIN` — every table and routine the frontend
  names, and which domain owns it. This doubles as the frontend's contract
  surface: it is the list of database objects the browser is allowed to know
  about.
- `dbFrom(table)` and `dbRpc(fn, args)` — what call sites use.

`src/lib/db-registry.test.ts` enforces three things: no file outside `db.ts`
spells a schema; every table and routine named anywhere in `src/` is registered
(including the ones passed to `LookupField` as a prop, which no `dbFrom(...)`
grep would find); and **all three domains still resolve to one schema**, so a
premature flip fails the build instead of the deployment.

**The seam changes no behaviour.** The bytes on the wire are identical. What it
changes is that the split becomes a one-file edit with a test in front of it.

## 6. What the move would actually take

In dependency order, once section 8's preconditions hold:

1. `create schema admin/mfin/wforce`, grants, default privileges.
   *(Written: `supabase/migrations/20260926100000_foundation_domain_schemas.sql` — **not applied.**)*
2. Add all three to `pgrst.db_schemas` **and reload PostgREST**. Project setting.
3. Move tables innermost-first, per domain, in one transaction per domain:
   `alter table druthion_test.x set schema mfin;`. FKs, indexes, triggers,
   constraints and RLS policies follow the table automatically. **Grants follow
   the table; grants on the schema do not.**
4. Re-create every function with a corrected pinned `search_path` and fully
   qualified bodies. `alter function … set schema` moves the function but does
   **not** fix its `search_path` or its unqualified references — this step is a
   rewrite, not a move, for all 77.
5. Re-create the three views (a view's stored parse tree pins the OID, so a view
   survives a table move, but its own schema must be set).
6. Flip `DOMAIN_SCHEMA` in `src/lib/db.ts`; update `db-registry.test.ts`'s no-op
   assertion in the same commit.
7. Re-run `supabase/probes/foundation_verify.sql` and the MFIN contract tests.

Steps 3–5 are **not safely writable from this repository today**, for the reason
in section 8.

## 7. The alternative that was considered and rejected

*Keep the tables in `druthion_test`; create `admin`/`mfin`/`wforce` as schemas
of views over them.*

Rejected. It is the "duplicate copies to force schema purity" the brief warns
about, wearing a different hat:

- An updatable view loses `returning` semantics and column defaults in ways each
  write contract would have to be re-verified against.
- RLS on the base table applies to the view only when the view is
  `security_invoker`; five views in this repository are, 70-odd functions are
  not, and the mixed model is exactly the kind of thing that reads as secure and
  is not.
- It doubles the object count permanently, so the real move never happens.

## 8. Why nothing was moved — the precondition that is not met

**The repository is not the source of truth for this database.**

Evidence, all of it from the repository itself:

1. `druthion_test_schema.sql` — the baseline — is **0 bytes**.
2. `supabase/migrations/**` creates **19 tables**. The application uses
   **60-odd**. `organization`, `app_user`, `role`, `application`, `customer`,
   `ar_invoice` and the rest are referenced by migrations and created by none of
   them.
3. `supabase/audits/organization_context_asbuilt_audit.sql` records that
   `user_organization`, `user_context`, `organization_role`, `role_application`
   and *"roughly 45 RPC functions"* exist live and are *"NOT reflected in any
   file under supabase/migrations/"*.
4. `supabase/audits/stage2c/19_migration_state_fingerprint.sql` records that
   `supabase_migrations.schema_migrations` is *"either absent, empty, or — worst
   of all — partially populated and therefore misleading."*

Consequences, in order of severity:

- **A clean database cannot be built from this repository.** Applying all 54
  migrations to an empty Supabase project fails on the first statement that
  references a table nothing creates. This is the blocker behind Phase 13, and
  behind Phases 6–9 too: there is nothing to seed into.
- **A schema move cannot be written safely.** Moving a table means knowing every
  policy, trigger, constraint and function that names it. For most of these
  tables that text exists only in the live database. Writing
  `alter table … set schema` for an object whose dependents you have not read is
  the definition of the dangerous migration the brief says to stop for.
- **A schema move cannot be tested.** There is no reconstructible copy to test
  it against, and the only instance is the live one.

### The one ordering that works

```
1. capture      scripts/foundation/capture-baseline.sh   → druthion_test_schema.sql
                (pg_dump --schema-only, run by an operator against their own DB)
2. reconstruct  bootstrap an empty PostgreSQL from that baseline + the 54
                migrations, and make it pass supabase/probes/foundation_verify.sql
3. THEN split   write and test steps 3–5 of section 6 against the reconstruction
4. THEN move    apply to the live database, with the PostgREST setting changed
                in the same maintenance window
```

Step 1 is a single command and needs a connection string nobody should paste
into a chat window. Everything after it is ordinary engineering. Nothing after
it is safe before it.

## 9. What this stage delivered against this design

| | |
|---|---|
| Domain architecture, ownership rules, cross-schema rules, privilege model | this document |
| The frontend seam, with tests | `src/lib/db.ts`, `src/lib/db-registry.test.ts` |
| Schema creation + grants, forward-only | `supabase/migrations/20260926100000_foundation_domain_schemas.sql` — **not applied** |
| Baseline capture | `scripts/foundation/capture-baseline.sh` |
| Clean bootstrap orchestrator | `scripts/foundation/bootstrap-db.mjs` — refuses to run on an empty baseline |
| Sysadmin bootstrap | `scripts/foundation/bootstrap-sysadmin.mjs`, driving the **existing** Edge Function |
| One-shot migration image | `Dockerfile.migrate`, `docs/platform/GCP-FOUNDATION-DEPLOYMENT.md` |
| Verification | `supabase/probes/foundation_verify.sql` |
| What is still blocked | `docs/platform/FOUNDATION-ISSUES.md` |
