# Database

Schema shape, migration discipline, and how to register a new screen.

Everything lives in the **`druthion_test`** schema on Supabase. The client is
bound to it explicitly:

```ts
supabase.schema('druthion_test').from('application')
```

---

## 1. The authorization tables

```
application  ────────┐
  application_id     │
  application_code   │   ROOT = Administration, MFIN, WFO
  application_name   │
                     │
application_module ──┤
  module_id          │
  application_id  ───┘
  module_code            MIN00001 = Money In, MOUT00001 = Money Out
  module_name

application_interface
  interface_id
  application_id
  module_id
  interface_code         MI_INVOICE, …
  interface_name
  interface_type         'PAGE'
  route                  /mfin/money-in/invoice
  component_key          mfin.money_in.invoice
  is_navigable           whether it may appear in a menu
  parent_interface_id    for nested entries
  status

privilege                CREATE / READ / UPDATE / DELETE / FULL_ACCESS
role
role_interface_privilege role × interface × privilege, effect ALLOW|DENY
user_role                user × role × organization

app_user                 the platform user, linked to auth.users
organization
installation_state       first-run bootstrap tracking
impersonation_audit      admin-acts-as-user sessions and their effective scope
```

Plus reference data — `country`, `state`, `city` — each with an Administration
CRUD screen.

### `route`, `component_key`, `is_navigable` and `interface_type`

These four columns are used by **ported products** (MFIN and Workforce Ops). Every Administration row leaves
them NULL: Administration resolves through a frontend registry and is not driven
by these columns.

They were introduced by the MFIN interface migration and are the mechanism that
lets a database row put a screen in the menu — see `AUTH-AND-RBAC.md` § 3.

---

## 2. Migration discipline

```
supabase/migrations/<timestamp>_<name>.sql
supabase/rollbacks/<timestamp>_<name>_rollback.sql
```

Non-negotiable rules:

1. **Every migration has a matching rollback.** Same timestamp, `_rollback`
   suffix. There are currently 15 migrations and 15 rollbacks.
2. **Applied migrations are immutable.** Correct a mistake with a *new*
   migration. Never edit history — the schema of a deployed environment cannot
   be changed by rewriting a file.
3. **Idempotent.** Re-running must be a no-op, not an error and not a duplicate.
4. **Transactional.** `begin; … commit;`.
5. **Preflight, then act.** Resolve and validate what you expect to find, and
   `raise exception` on anything ambiguous, *before* writing.

There is also `TEMPLATE_mfin_interfaces_DO_NOT_APPLY.sql` — a template, named so
it cannot be mistaken for a migration. Do not apply it.

### Standing policies a NEW table must carry (once `280000` / `290000` are applied)

Both migrations add their policies to the tables that exist *when they run*; a table created afterwards is not covered automatically.

- **Every RLS-enabled table in `admin`, `wfo` or `mfin`** needs the RESTRICTIVE `must_change_password_guard` policy (`for all to authenticated`,
  `using`/`with check ((select admin.fn_session_must_change_password()) is not true)`) — copy the `format()` in `280000` PART E. A table without it can be read and
  written by a session that must still change its temporary password (the pre-request hook aside).
- **Every RLS-enabled `wfo` table with an `organization_id`** needs the RESTRICTIVE `active_organization_only` policy from `290000`.
- The suites check both (`foundation_auth_guard_280000_test.sql` 1.2, `foundation_org_scope_290000_test.sql` ORG-10a) and will name the table that lacks one. A
  table with row security **off** is covered by neither — leave it off only deliberately, and list it.

---

## 3. Worked example: the MFIN interface migration

`20260911100000_register_mfin_prototype_interfaces.sql` is the best model in the
tree for a data migration that must be safe against an unknown existing state.
Read it before writing your own. Its structure:

| Part | Does |
|---|---|
| 1 | Declares the expected mapping **once**, in a temp table, used by every statement below |
| 2 | Preflight — resolve exactly one of each, refuse on any conflict |
| 3 | Insert the missing interfaces |
| 4 | Converge rows that exist but are incomplete or stale |
| 5 | Grants, through the existing role model |
| 6 | Report what is now registered, so applying it is self-verifying |

### The three safety ideas worth copying

**Identity is the full tuple, never the code alone.**
`interface_code` has no verified UNIQUE constraint, and the migration
deliberately does not add one. So a row is identified by

```
MFIN application  +  expected module_code  +  expected interface_code
```

Every statement resolves through that tuple. A stray row bearing one of these
codes under a *different* module can never be updated, granted, assigned or
reported by this file.

**Module identity is an id, not a code.**
`application_interface` carries `application_id` and `module_id` as separate
foreign keys with no verified composite key tying them together. Comparing
`module_code` alone would miss two real cases: a module belonging to a different
application that happens to share the code, and an inactive duplicate module
under MFIN with the same code. So the migration resolves the one expected active
MFIN module first, then compares `ai.module_id` against that `module_id`.

**No `ON CONFLICT (interface_code)`** — for the same reason: there may be no
index to conflict on. Idempotency comes from an explicit `NOT EXISTS` over the
full tuple, so re-running is a no-op whether or not such an index ever exists.

The single `on conflict` in the file is on
`role_interface_privilege (role_id, interface_id, privilege_id)` — and that key
is *known* to exist, because the already-deployed
`fn_auto_provision_admin_for_interface` uses it as its conflict target.

**Reactivation is scoped to current holders.** Part 5b reactivates existing
`user_role` rows only for users who are *currently* active ADMIN holders — not
anyone who ever held the role. A migration that quietly restores access to a
former administrator is a security regression.

The rollback mirrors all of this: the same tuple resolution, an identity
preflight that refuses if it finds more than one MFIN application or duplicate
`module_code`, and a per-tuple cardinality gate before any delete.

---

## 4. Registering a new screen

The end-to-end checklist. Miss a step and the screen is unreachable — which is
the correct failure mode, but a confusing one if you do not know the list.

1. **Build the page component** under the owning feature.
2. **Add it to the allowlist** — `MFIN_COMPONENT_REGISTRY` in
   `src/features/mfin/mfin-component-registry.ts`. An unknown `component_key`
   resolves to `null` and the entry silently does not exist.
3. **Write a migration** inserting the `application_interface` row: code, name,
   `interface_type`, `route`, `component_key`, `is_navigable`, under the correct
   application and module. Follow § 3's pattern.
4. **Write the rollback.**
5. **Grant it** — `role_interface_privilege` rows for the roles that should hold
   it. No grant means no access, including for administrators.
6. **If it is an MFIN tab**, add its label to `TAB_LABEL` in
   `mfin-workspace.service.ts`. An interface code not in that map has no tab,
   which is the correct outcome for a row the frontend cannot render.
7. **Test it** — that the route resolves, and that a user without the grant is
   refused.

> Steps 2 and 5 are the two that fail silently. If a new screen "does not
> appear", check the allowlist and the grants first.

---

## 5. Edge functions

`supabase/functions/bootstrap-administrator` — first-run provisioning. Runs as
`service_role` because it creates the first administrator, before any
administrator exists to authorize it. Guarded by `installation_state`.

Writes that need privileges the browser does not hold belong in an edge
function, never in the client. The browser holds no write grant on privileged
schemas and that must stay true.

---

## 6. Operator procedures

`supabase/RUNBOOK.md` holds manual, guarded SQL that is deliberately **not**
exposed through the app or any API — reopening bootstrap, scoped test resets.

Run those by hand against the confirmed schema. They are SQL-only on purpose: a
UI path to reopening unrestricted registration would be a vulnerability.

---

## 7. Known gaps

Recorded so they are not rediscovered as surprises. See `ROADMAP.md` for the
fuller list.

- **RLS coverage is incomplete.** Several tables allow full reads via the anon
  key with no restrictive policy. Tightening this is a larger change with its own
  regression risk and needs an explicitly scoped pass.
- **Impersonation scope is not enforced at the API layer.** Starting a session
  computes and records the admin ∩ target scope, and the frontend filters the nav
  tree and route guards to exactly that set. It is not attached to JWT claims or
  enforced at PostgREST/RLS. Frontend containment is not a security boundary.
- **`role_interface_privilege` is not organization-scoped.** A role's grants are
  global; `user_role` is where organization scoping lives. Making the same role
  hold different privileges in different organizations requires adding
  `organization_id` to that table — a schema change needing its own reviewed
  migration, not a silent addition.
