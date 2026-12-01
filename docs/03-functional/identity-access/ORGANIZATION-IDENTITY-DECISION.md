# Decision memo — which organization is a user "in"?

Written 2026-09-17 against `feature/mfin-go-live-finance` @ `5e19dad` (the merged
`mfin-release` baseline). **Report only — nothing in this memo has been
implemented.** It exists so Havi and Rao can agree on one model before either
builds further on their own.

---

## 1. What the application actually uses today

There are two models live at once, and the split is not client-versus-server by
accident — it is client-versus-server exactly.

### Model A — `app_user.organization_id` (one user, one organization)

Introduced by `supabase/migrations/20260910100000_organization_binding.sql`, which
defines:

```sql
create or replace function druthion_test.fn_caller_organization_id() returns bigint …
  select au.organization_id from druthion_test.app_user au
  where au.auth_user_id = auth.uid() and au.status = true limit 1;
```

with the comment *"The signed-in app user's primary organization… Never accept an
organization id from a request body — derive it here."* The same migration's PART 2
adds a composite foreign key that structurally enforces one user, one organization.

**This is the server's answer, and it is load-bearing.** `fn_caller_organization_id()`
is referenced by 11 migration files, including every MFIN write contract:

| Migration | Uses |
|---|---|
| `20260910100000_organization_binding` | 14 |
| `20260915000000_organization_theme_system` | 10 |
| `20260916130000_app_user_insert_admin_org_scope` | 6 |
| `20260910120000_role_organization_scope` | 6 |
| `20260916100000_mfin_settlement_write_contract` | 5 |
| `20260923110000_mfin_oob_provisioning` | 3 |
| `20260914100000_mfin_invoice_write_contract` | 3 |
| `20260919100000_mfin_invoice_line_audit_stamping` | 2 |
| …and 3 more | |

### Model B — `user_organization` + `user_context` (many organizations, one active)

Used by `src/features/auth/services/organization-context.service.ts`, whose own
comment is explicit: memberships come *"from `user_organization` — never derived
from `app_user.organization_id` alone (that column is retained only for legacy
primary-org…)"*. The active organization lives server-side in `user_context` and is
changed through `fn_switch_organization`.

⚠️ **None of Model B's objects exist in `supabase/migrations/`.** Not
`user_organization`, not `user_context`, not `fn_switch_organization`, not
`fn_switch_application`, not `organization_role`, not `role_application`. Rao
documented this himself in `supabase/audits/organization_context_asbuilt_audit.sql`:
they are live but *"NOT reflected in any file under supabase/migrations/"*, along
with roughly 45 other RPCs.

**This has a consequence beyond the memo's subject: a fresh Supabase database built
from this repository would not have organization switching at all.** Sign-in would
fail at `getActiveContext` (`user_context` missing) or at `getOrganizationMemberships`
(`user_organization` missing). Whatever is decided below, as-built migrations for
these objects are a prerequisite for the new database.

---

## 2. Where the two models disagree

**2a. The security boundary.** The UI's active organization and the server's derived
organization are different values and nothing reconciles them. `switchOrganization`
in `AuthContext.tsx` sets `activeOrganizationId`, clears the active application,
and re-fetches grants for the new organization. It never touches `appUser`, and
there is no `setAppUser` call in the file. So for a user who belongs to organizations
A and B with `app_user.organization_id = A`, switching the UI to B leaves every
`fn_caller_organization_id()` call still answering **A**. An invoice created after
the switch is stamped with A's organization, or is refused outright where the
function cross-checks the referenced entity's organization against the caller's —
which is what `fn_mfin_provision_simple_consulting` does. RLS predicates keyed on
the same function filter to A while the sidebar says B.

**2b. Three different patterns in the frontend.** The merge left the codebase
reading the organization three ways:

| Pattern | Sites |
|---|---|
| Pure Model B — `activeOrganizationId` | ~20 files, including `AdminLayout`, `MfinLayout`, `AdminHeaderBar`, `RoleListPage`, `AppUserListPage`, `role-interface.service` |
| Hybrid — `activeOrganizationId ?? appUser?.organization_id` | `RoleForm.tsx:31`, `UserCreationRequestForm.tsx:28`, `UserRoleForm.tsx:41` |
| Pure Model A — `appUser?.organization_id` | `AssignAccessTab.tsx:35`, `RemoveAccessTab.tsx:29`, `OrganizationThemeContext.tsx:26`, `AppearancePage.tsx:15`, `WfoPage.tsx:30` (twice) |

**2c. Cardinality.** `20260910100000` PART 2 enforces one-user-one-organization with
a composite FK. `user_organization` is a many-to-many. Both are live on the same
database.

**2d. The documentation contradicts itself.** `20260916160000_dts_core_mfin_identity_and_views.sql`
states *"app_user.organization_id remains the one-owning-organization model;
user_organization stays available for the admin-sees-every-organization case, never
as a normal user's access path."* Havi's later commit `f11503c` is titled *"Fix
primaryOrganizationId to derive from is_primary membership, not legacy
app_user.organization_id."* Both are in `mfin-release`.

---

## 3. Why the theme does not follow organization switching

`src/features/organization-theme/context/OrganizationThemeContext.tsx:26`:

```ts
const organizationId = appUser?.organization_id ?? null
```

and the effect at line 58 re-runs on `[organizationId]`. Since `switchOrganization`
never changes `appUser`, that value never changes, so the effect never re-fires and
`getActiveOrganizationTheme` is never re-called. A user switching from A to B gets
B's grants, B's applications and B's sidebar, with A's theme still painted.

The context's own comment at line 61 says it re-runs *"since impersonating a user in
another organization changes `appUser.organization_id` without a page reload"* —
which is true, and is a different code path. Theme follows **impersonation** and not
**switching**, and nothing in the file is wrong on its own; it was written before the
switcher existed.

`AppearancePage.tsx:15` has the same source, so the admin screen edits the theme of
the sign-in organization rather than the active one.

---

## 4. Why WFO has no organization switching

`src/features/wfo/components/WfoLayout.tsx:26` destructures only:

```ts
const { appUser, grantedApplications, hasPrivilege, signOut } = useAuth()
```

and passes `UserMenu` none of `organizationOptions`, `activeOrganizationId`,
`onSelectOrganization`, `applicationOptions`, `onSelectApplication`, `theme` or
`onToggleTheme`. `AdminLayout` and `MfinLayout` pass all of them. `WfoPage.tsx:30`
then reads `appUser?.organization_id` directly for both `Tasks` and `Profile`.

This is not a decision anyone took — Sai's product (`9ce72fa`, 2026-09-16) and Rao's
organization-context work (`1e88bce`, same day) were authored in parallel and merged
in sequence. WFO simply predates the switcher in its own branch's history.

---

## 5. Recommended canonical model

**Model B for identity; `app_user.organization_id` demoted to a legacy primary-org
pointer, not deleted.** Three reasons:

1. It is the only model that expresses the requirement. A consultancy platform with
   an organization hierarchy and a "Switch organization" control has, by
   definition, users in more than one organization. Model A cannot represent that,
   and the composite FK actively forbids it.
2. It is what is live and what the UI already assumes in ~20 files.
3. Model A cannot be made correct by a frontend change. Switching is a
   server-side authorization question, and the server's answer is a single function.

**The change that actually matters is server-side, and it is security-sensitive.**
`fn_caller_organization_id()` should resolve the caller's **active** organization
from `user_context`, validate it against an active `user_organization` membership,
and fall back to `app_user.organization_id` when no active context is set. Written
carelessly this is a cross-tenant hole: if it returned `user_context.active_organization_id`
without re-validating membership, any caller who could write `user_context` could
write into another tenant. That validation must live in the function, must be tested
against a cross-tenant fixture, and must not be inferred from the live body — the
live text has to be read first, as `organization_context_asbuilt_audit.sql` was
written to do.

**Do not start with the frontend.** Changing `OrganizationThemeContext` to
`activeOrganizationId` makes the theme follow the switch while every write still
lands in the sign-in organization — the UI would become *more* convincing about a
switch that the database does not honour.

**Sequence:** (1) capture the as-built objects as real migrations; (2) redefine
`fn_caller_organization_id()` with membership re-validation, plus a cross-tenant
test; (3) then the frontend cleanup below; (4) then revisit `20260910100000` PART 2's
composite FK in a forward migration.

---

## 6. Exact files that would change later

**Database (new, forward-only — no applied migration is edited):**

- as-built migrations for `user_organization`, `user_context`, `organization_role`,
  `role_application`, `fn_switch_organization`, `fn_switch_application`, written from
  the live text that `supabase/audits/organization_context_asbuilt_audit.sql`
  retrieves — not from a guess
- one migration redefining `druthion_test.fn_caller_organization_id()`, plus its
  rollback and a cross-tenant test under `supabase/tests/`
- one migration revisiting the one-user-one-organization composite FK in
  `20260910100000_organization_binding.sql` PART 2
- a read-only probe that reports, for a given user, the active organization, the
  memberships, and what `fn_caller_organization_id()` returns — the three values
  this memo is about

**Frontend — switch Model A reads to the active organization:**

- `src/features/organization-theme/context/OrganizationThemeContext.tsx` (line 26, and the comment at 61)
- `src/features/organization-theme/pages/AppearancePage.tsx` (line 15)
- `src/features/access-control/components/AssignAccessTab.tsx` (line 35)
- `src/features/access-control/components/RemoveAccessTab.tsx` (line 29)
- `src/features/wfo/pages/WfoPage.tsx` (line 30, both call sites)

**Frontend — retire the hybrid fallback once the server agrees:**

- `src/features/roles/components/RoleForm.tsx` (line 31)
- `src/features/user-creation-requests/components/UserCreationRequestForm.tsx` (line 28)
- `src/features/user-roles/components/UserRoleForm.tsx` (line 41)

**Frontend — give WFO the same shell contract as Administration and MFIN:**

- `src/features/wfo/components/WfoLayout.tsx` (organization/application switcher, theme toggle)
- `src/features/wfo/WfoRoutes.tsx` if navigation has to re-resolve on switch

**Documentation to correct once decided:**

- the Model-A paragraph in `20260916160000_dts_core_mfin_identity_and_views.sql`
  cannot be edited (applied); the correction belongs in `docs/AUTH-AND-RBAC.md`
  and in the new migration's header
- `docs/AUTH-AND-RBAC.md`, `CLAUDE.md` / `AGENTS.md` where organization scope is described

**Tests that would need to change:** `AuthContext.test.tsx`,
`OrganizationThemeContext.test.tsx`, `app-user-pages.test.tsx`, `role-pages.test.tsx`,
`OrganizationListPage.test.tsx`, `RoleInterfaceListPage.test.tsx`,
`UserCreationRequestForm.test.tsx`, `switch-application.test.tsx`.

---

## 7. Open question for Havi and Rao

Is a Druthion user ever a member of more than one organization *as a normal user* —
not as a system administrator who sees all of them? Model A says no and the composite
FK enforces it. Model B says yes and is what is deployed. Everything above follows
from that one answer, and it is a product question, not an engineering one.
