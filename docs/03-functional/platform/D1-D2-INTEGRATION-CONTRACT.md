# D1 / D2 integration contract

This is a source-verified contract captured from commit `2db2245`
(`origin/mfin-release-Sep17`, which is the current checkout). It is an implementation
contract for Developer 1, not evidence that a remote project has applied these migrations.

## D2-owned functions D1 must consume

| Contract concern | Current function | Invocation / result | D1 use |
| --- | --- | --- | --- |
| Provider creates a tenant | `admin.fn_provider_create_organization(text,text,text,bigint,bigint,bigint,text,text,text)` | Authenticated confirmed Platform Administrator only; returns `jsonb` organization metadata. | Root-assisted customer creation only; D1 performs owner identity/provisioning after creation. |
| Tenant creates a descendant | `admin.fn_create_descendant_organization(bigint,text,text,text,bigint,bigint,bigint,text,text,text)` | Authenticated caller; returns `jsonb`; validates caller scope, tenant boundary, hierarchy, code, and geography. | D1 never writes `admin.organization`. |
| Caller organization scope | `admin.fn_authorized_organizations()` | No user-id argument; returns organization rows plus `scope_source` and anchor. | D1 consumes this only as a control-plane scope projection; it is not business-data access. |
| Effective application entitlement | `admin.fn_effective_organization_application(bigint,bigint)` | Internal security-definer boolean; fails closed for inactive/out-of-ceiling applications. | D1 provisioning functions must call it, never infer entitlement from a browser selection or a raw `organization_application` row. |
| Role/interface tuple validity | `admin.fn_is_valid_user_role_assignment(bigint,bigint,bigint,bigint,bigint,bigint)` | Existing D2 shared validator. | D1 must validate each approved user-role/interface assignment with it. |

`admin.fn_can_manage_user_organization(bigint,text)` and
`admin.fn_has_interface_privilege_in_org(bigint,text[],text)` are existing shared authority
helpers. A D1 security-definer function must still derive its actor from `auth.uid()` and check
the requested operation itself; it must not accept a browser-supplied actor/user id as authority.

## Boundaries

- D1 owns `app_user`, request/membership/context/user-role writes, Auth and invitation functions,
  and the corresponding UI.
- D2 owns organization hierarchy, application entitlement, roles/privileges, and their RLS.
- D1 must not copy hierarchy traversal, tenant-root resolution, or entitlement calculation into a
  D1 migration or browser service.
- The current branch has no source-verified D2 audit append API. D1 audit producers therefore
  require the audit adapter signature before they can be implemented safely.

## Still required before database application

The target project's migration ledger and live function definitions remain the execution authority.
Before applying any new D1 migration, compare the remote definitions and ACLs with this contract;
in particular, verify the `admin` schema is exposed to PostgREST and capture the D2 audit/error
append interface.
