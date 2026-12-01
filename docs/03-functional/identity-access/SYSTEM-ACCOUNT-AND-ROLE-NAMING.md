# System, account and role naming conventions

This documents the naming conventions actually in use in `druthion_test` today,
plus the conventions to follow when adding new codes. It does not introduce any
new database rows — see "Status" at the end for what would need a reviewed
migration to adopt.

## Organization code

Short, human-assignable, upper-case. Root/hub and top-level legal entities use a
`DTS`-prefixed sequence; entities that already had a distinct external identity
(an acquired or branded subsidiary) keep their own short code instead of being
forced into the sequence.

| Organization | Code |
|---|---|
| Druthion Technology Services LLC | `DTS00002` |
| Druthion Technology Services PVT LTD | `DTS00001` |
| Vignx Enterprise Solutions | `VX00001` |

Convention: `<PREFIX><zero-padded sequence>`, prefix chosen per legal entity
family, sequence unique within that prefix. Never reused after an organization
is retired.

## User code (universal user identity)

**Not yet implemented.** `app_user` currently has no immutable user-code column
— identity is keyed by `user_id` (surrogate) and `email`. Section 6 of the DTS
Core / MFIN access-hierarchy spec calls for one:

- Format: `USR` + zero-padded sequence, e.g. `USR000001`.
- Must be immutable once assigned and independent of role or department —
  never a role-based code like `AR0001`, because a person's role changes over
  their employment but their identity does not.
- Adding this column is a schema change (new `NOT NULL UNIQUE` column, backfill
  for existing rows) and is deferred to its own migration, not bundled into
  this document.

## Application code

Upper-case, short, no separators. Assigned once per product at registration
under DTS Core and never reused.

| Application | Code |
|---|---|
| Administration (this platform) | `ROOT` |
| MFIN | `MFIN01` (see `application.application_code` — some fixtures use plain `MFIN`; both resolve through the same `application_id`, the code itself is display-only) |

## Module / interface code

`<APPLICATION_PREFIX>_<AREA>_<PAGE>`, upper snake case, stable once shipped
(interfaces are referenced by code from RLS functions and from
`role_interface_privilege`, so a rename is a data migration, not a rename).

Examples actually registered for MFIN:

| Interface | Code |
|---|---|
| Legal Entities | `MFIN_ADM_ENTITY` |
| Locations | `MFIN_ADM_LOCATION` |
| Accounting Books | `MFIN_ADM_BOOK` |
| Chart of Accounts | `MFIN_ADM_COA` |
| Money In → Invoice | `MFIN_MI_INVOICE` |
| Money In → Receipt | `MFIN_MI_RECEIPT` |
| Money Out → Invoice | `MFIN_MO_INVOICE` |
| Money Out → Payment | `MFIN_MO_PAYMENT` |

Administration's own interfaces follow the same shape without an application
prefix (e.g. `ORGANIZATIONS`, `APP_USERS`, `ROLE_INTERFACES`), since `ROOT` is
implicit for the platform's own screens.

## Role code

Upper snake case, short enough to read in a picker. Two roles exist in
`druthion_test.role` today:

| Role code | Role name | Scope |
|---|---|---|
| `ADMIN` | System Administrator | Global (`organization_id` is `NULL`) — the platform's own root role |
| `FINADMIN` | (MFIN administrator template) | Global (`organization_id` is `NULL`) |

**Recommended convention for new roles**, not yet created (adopting these is a
data-only migration — new rows in `role`/`role_application`, no schema change
— and should happen alongside the role/grant screens that will actually assign
them, not speculatively):

| Role code | Role name |
|---|---|
| `PLATFORM_ROOT_ADMIN` | Platform Root Administrator |
| `DTS_CORE_ADMIN` | DTS Core Administrator |
| `DTS_CORE_DATA_DICTIONARY_EDITOR` | Data Dictionary Editor |
| `DTS_CORE_SECURITY_ADMIN` | Security Administrator |
| `MFIN_ADMIN` | MFIN Administrator |
| `MFIN_AR_ADMIN` | Accounts Receivable Administrator |
| `MFIN_AP_ADMIN` | Accounts Payable Administrator |
| `MFIN_ACCOUNTING_ADMIN` | Accounting Administrator |
| `MFIN_REPORTING_VIEWER` | MFIN Reporting Viewer |
| `MFIN_READ_ONLY` | MFIN Read-Only User |

A role with `organization_id IS NULL` is a **global template**, assignable in
any organization; a role with `organization_id` set belongs to exactly that
organization and must never be offered when a different organization is
active (enforced in `RoleListPage`/`RoleForm`/`UserRoleForm` — see
`role.organization_id`).

Do not confuse a platform/user role with a Chart of Accounts entry. "Accounts
Receivable" and "Accounts Payable" as **finance accounts** belong to MFIN's
Chart of Accounts setup (`chart_of_accounts`), a completely separate concept
from the `MFIN_AR_ADMIN` / `MFIN_AP_ADMIN` **user role** that grants access to
manage them.

## Privilege code

Fixed CRUD vocabulary, shared by every interface: `CREATE`, `READ`, `UPDATE`,
`DELETE`. A grant is the pair (interface, privilege) on a role — there is no
per-interface privilege vocabulary to invent.

## Status naming convention

Boolean `status` columns (`organization.status`, `app_user.status`,
`role.status`, `user_role.status`, `organization_application.status`, …) are
rendered in the UI as **Active** / **Inactive**, never "Enabled/Disabled" or
"Yes/No", so the same word means the same thing on every grid in the app.
Retiring a grant or user sets `status = false`; it is never hard-deleted, so
audit history survives (see `role_interface_privilege`, `user_role`).

The multi-step User Creation Request workflow (Section 7 of the spec) uses a
distinct, ordered status vocabulary because it is a workflow, not a toggle:
`Draft → Submitted → Approved/Rejected → Provisioned → Invitation Sent →
Activated → Retired`. That table does not exist yet — see the delivery report
this document shipped alongside.

## Examples: DTS Core vs MFIN

| Concern | DTS Core (`ROOT`) | MFIN (`MFIN01`) |
|---|---|---|
| Admin role | `ADMIN` | `FINADMIN` (recommended future: `MFIN_ADMIN`) |
| An interface code | `ORGANIZATIONS` | `MFIN_ADM_COA` |
| A business record's tenant column | n/a (DTS Core screens are platform catalogs) | `chart_of_accounts.organization_id`, `ar_invoice.organization_id`, … |

## Status

This document describes conventions and codes **already live** in
`druthion_test`, plus a **recommended, not-yet-created** role set for the
remaining access-hierarchy work. Adopting the recommended roles or the user
code column requires its own reviewed migration with a rollback, per
`docs/DATABASE.md` — not a side effect of this document.
