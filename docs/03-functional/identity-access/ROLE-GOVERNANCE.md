# Role governance: context model, visibility, and retirement

Written for: engineers picking up role management after this story
(`20260930353000`–`20260930357000`). Read this before touching `admin.role`,
`role_interface_privilege`, `organization_role`, or the Roles / Role
Permissions screens.

None of the migrations this document describes are applied live. They are
written, locally tested (Vitest + pglast-syntax-checked SQL), and awaiting
explicit approval.

## The three contexts

The platform has exactly three ways a caller can be looking at role data, and
each one gets different write authority. There is no fourth.

| Context | How it's detected | Write authority |
|---|---|---|
| **Provider-root management** | `admin.fn_is_confirmed_administrator_at_provider_root()` — a confirmed System Administrator whose *current* active organization (`admin.fn_caller_organization_id()`) is the platform provider itself | Full: create/edit global roles, edit their permissions, retire eligible custom global ones |
| **Tenant inspection** | A confirmed System Administrator whose active organization is a tenant (Switch Entity, not impersonation) | Read-only, always — for both global role definitions and that tenant's own roles |
| **Ordinary Organization Administrator** | Not a confirmed System Administrator at all | Read eligible global roles + full read/write on their own organization's roles only |

This is not a new idea. `20260930200000_root_tenant_read_only_and_org_onboarding.sql`
already established "ROOT gets full write authority only in its own home
organization, read-only everywhere else it can enter" for organization
membership and access assignment. `admin.fn_is_confirmed_administrator_at_provider_root()`
extends the exact same principle to global role management, which 200000
deliberately left unrestricted because at the time no global-role check
depended on the caller's active organization. It does now.

**Impersonation is a client-side visibility simulation, not a real identity
switch.** `admin.fn_start_impersonation_session` computes the intersection of
the initiator's and target's effective privileges and hands it to the
frontend (`ImpersonationContext`, `AuthContext`'s `filterGrantedApplicationsToScope`)
to restrict *what renders*. `auth.uid()` never changes — every backend RPC
still authorizes as the real, root identity. This is a pre-existing,
platform-wide characteristic, not something introduced or silently
papered-over by this story. The role-management UI honors the same
`hasPrivilege`/`hasInterface` mechanism every other screen already does
during impersonation; the RPCs added here (`fn_retire_role`,
`fn_role_directory`, etc.) use `fn_is_confirmed_administrator()` /
`fn_can_manage_role()` exactly like every other admin RPC, so impersonation's
existing blind spot at the RPC layer is not made any wider by this work — see
the audit report delivered with this story for the full discussion.

## The one role directory

`admin.fn_role_directory()` (zero arguments) is the *only* place role
visibility is decided. It replaces a client-side call
(`getRoles(activeOrganizationId, activeApplicationId)`) that filtered by
whichever product happened to be active in the top nav — the actual root
cause of "global roles disappear at provider root": a role's own
`application_id` has nothing to do with which product the caller currently
has open, and filtering on the second hid every role that didn't match it.

Every row carries `can_edit` and `is_root_context`, computed server-side.
**The frontend renders these flags; it never re-derives read-only-ness from
its own `activeOrganizationId` comparisons.** If you're tempted to add a
`.eq('organization_id', ...)` filter to a role query in the frontend, don't —
extend `fn_role_directory()` instead.

Visibility rule, exactly:

- **Root context:** every active global role (`organization_id IS NULL`) from
  every application, plus the provider's own organization-owned roles.
  Never gated on `organization_role` enablement — a global role must not
  disappear from the root list merely because it hasn't been enabled for any
  tenant yet.
- **Everywhere else** (switched-in root, ordinary Organization Administrator,
  or any caller holding `ROLES:READ`): that caller's own active
  organization's roles, plus a global role only when **all** of:
  1. it is active,
  2. its owning application is provisioned to that organization
     (`admin.fn_effective_organization_application`),
  3. it is explicitly enabled there (`admin.organization_role`, status
     `true`), and
  4. it is not the literal `ADMIN` role (never tenant-eligible, full stop).
- **No `ROLES` privilege at all:** an empty list, from the RPC itself, not
  just a hidden page.

## Role Permissions: Organization is never a choice

`role_interface_privilege` carries no `organization_id`. A role's
permissions are one set, shared by every organization that holds it. The
"Organization" field on `ApplicationGrantMatrix` is fixed, read-only text —
`All organizations` for a global role, the owning organization's name for an
organization-owned one — derived from `role.organization_id` alone. It was
previously a dropdown populated from "every organization where anyone
happens to hold this role," which looked exactly like a per-organization
scope picker when no such scope exists. Application is likewise fixed to
`role.application_id`, locked since `20260930353000`.

The screen renders read-only (no Save button, disabled checkboxes) whenever
`can_edit` is false for the loaded role, using the same rule
`fn_role_directory()` computes.

## Organization-role enablement

`admin.organization_role` has a SELECT policy only — no INSERT policy, no
exposed RPC existed before `20260930354000`. Every existing enablement was
written as a side effect of *something else* (a brand-new organization-owned
role's own creation, or an application's single `default_admin_role_code` at
onboarding). There was no way to enable a pre-existing global role — exactly
what this pilot needs for `EMPLOYEE`/`HR_MANAGER`/`FINANCE_ADMIN` — for an
organization that didn't get it at onboarding time.
`admin.fn_enable_role_for_organization` / `fn_disable_role_for_organization`
fill that gap, gated by the same `fn_can_create_role` oracle role creation
itself uses, and surfaced in the Role edit page's **Organizations** panel.

## Protected roles

`admin.fn_is_platform_protected_role(role_id)` is the one place "may this
role ever be retired or deleted" is decided — checked three ways together
(the `admin.role.is_platform_protected` flag, a hardcoded code list, and any
application's own `default_admin_role_code`), so a single wrong flag can
never under-protect a role:

```
ADMIN, ORG_ADMIN, WFO_ADMIN, MFIN_ADMIN, PLATFORM_ADMINISTRATOR,
DTS_CORE_ADMIN, DRUTHIAI_ADMIN, and any application's default admin role
```

Protected roles can still have their **permissions** edited by a confirmed
System Administrator at provider root (that's ordinary platform
administration — granting `WFO_ADMIN` a new interface when a screen ships).
They can never be **retired or hard-deleted**, by anyone, under any
authorization level.

## Role retirement

`admin.fn_retire_role(role_id, 'RETIRE')` (confirmation string required)
replaces "rely on foreign-key behavior" with an explicit, atomic, idempotent
operation:

1. `admin.role.status = false`.
2. Every active `admin.user_role` row that role granted, across every
   organization, deactivated.
3. Every `admin.organization_role` enablement deactivated.
4. Every `admin.role_interface_privilege` grant deactivated.
5. New assignments become impossible automatically (steps 1–3 are exactly
   what `fn_assign_access` checks).
6. Employees, memberships, Auth identities and existing audit rows are never
   touched.
7. One `admin.access_change_audit` row is written (`RETIRE_ROLE`).

Retiring an already-retired role returns `outcome: 'already_retired'`, not an
error. Protected roles are refused unconditionally.

`admin.fn_hard_delete_role(role_id, 'DELETE')` physically removes a role row,
but only when `admin.fn_can_hard_delete_role(role_id)` reports
`eligible: true` — no assignment ever (active or historical), no interface
grants, no organization enablements, no `role_application` link, not an
application's default admin role, no `access_change_audit` history, no
user-creation-request reference, and nothing else contains it
(`parent_role_id`). `admin.fn_role_retirement_preview(role_id)` is the
confirmation screen's data source (`RoleRetirementDialog.tsx`): scope,
application, how many organizations enable it, how many employees hold it,
how many grants it carries, whether it's protected, and whether hard delete
is even on the table.

## Organization deletion

`admin.fn_delete_organization_cascade` (`20260930210000`) is unmodified — it
remains the real, working, root-context-gated physical-purge primitive, and
is exactly right for an empty/test organization. It has no precondition on
*how much* it's about to delete, though, which is wrong for anything real.
`admin.fn_request_organization_deletion` (`20260930357000`) is a gate in
front of it, not a second implementation: it fails closed
(`safe_to_cascade_delete = false`) whenever the target has a child
organization or any WFO/MFIN business-data row, unless
`force_cascade_with_business_data` is passed explicitly. `admin.fn_organization_deletion_impact`
extends the existing `fn_preview_organization_deletion` (also unmodified)
with `membership_count`, `role_assignment_count`, and the business-data
count the safety check itself uses. Neither new function is wired into any
UI — this story implements the operation; it does not offer a button for it.

## Files

| Concern | Migration | Rollback |
|---|---|---|
| Role/interface application alignment, role-code uniqueness | `20260930353000` | matching rollback |
| `organization_role` enable/disable + Organizations panel | `20260930354000` | matching rollback |
| Context model, protected-role flag, `fn_role_directory` | `20260930355000` | matching rollback |
| Role retirement / hard delete | `20260930356000` | matching rollback |
| Organization-deletion fail-closed gate | `20260930357000` | matching rollback |
