# Authentication, authorization, and the product lifecycle

Who you are, what you may reach, and what happens between signing in and signing
out.

---

## 1. The authorization model

Five tables carry the whole model. Names are as they appear in the
`druthion_test` schema.

```
application            a product            (ROOT = Administration, MFIN, WFO)
  └── application_module     a section      (MIN00001 = Money In, …)
        └── application_interface  a screen (MI_INVOICE, route, component_key)

role                       a named bundle of grants
  └── role_interface_privilege   role × interface × privilege → ALLOW/DENY

user_role                  user × role × organization
privilege                  CREATE / READ / UPDATE / DELETE / FULL_ACCESS
```

Read it as a sentence: **a user holds a role in an organization; the role grants
privileges on interfaces; an interface belongs to a module; a module belongs to
an application.**

Everything the UI shows is a rendering of that chain. There is no menu constant
anywhere in the codebase.

### FULL_ACCESS

`FULL_ACCESS` is a single privilege row that implies all four CRUD privileges.
It is expanded in two places that must agree:

- database — `druthion_test.fn_effective_interface_privileges()`
- frontend — `expandFullAccessWithMap()` in
  `src/features/auth/services/grants.service.ts`

The frontend expansion exists so that every consumer can ask "does this user
hold READ?" without also special-casing FULL_ACCESS. If you change one, change
the other.

---

## 2. Sign-in, step by step

`AuthProvider` (`src/features/auth/context/AuthContext.tsx`) drives a state machine:

```
checking → signed-out | recovery | password-change | no-grants | no-organization-membership | organization-inactive | authorized
```

**Identity model.** Authentication identity is `auth.users.id`. The person is `wfo.wfo_employee`, linked by the exact `auth_user_id`. Membership is `admin.user_organization.auth_user_id`, role
assignments `admin.user_role.auth_user_id`, session context `admin.user_context.auth_user_id`. `admin.app_user` takes no part in sign-in, profile resolution, directories, routing or
authorization, and people are never matched by email. (Design and cutover: `docs/identity-access/APP-USER-DECOMMISSION-PLAN.md`.)

`resolveIdentity(authUserId)` is the path from a Supabase auth user to an authorized session. It makes **one caller-bound read**
(`src/features/auth/services/access.service.ts` → `admin.fn_current_identity_and_access(p_organization_id)`):

1. The function derives the caller from `auth.uid()`. The browser sends no user id, employee id or email -- at most an organization id, which is validated against the caller's own
   organizations (an organization the caller may not use raises `42501` / hint `identity_access:organization_not_permitted`).
2. For a normal employee access requires, **in the same organization**: a usable `auth.users` account; an active `user_organization` membership; a `wfo.wfo_employee` row with the same
   `auth_user_id`; an employment status of `prospective`, `active`, `on_leave` or `on_notice`; and effective interface grants. A global System Administrator (the global `ADMIN` role,
   role_id 1) needs no employee row -- authority comes from the role, never from employment status or the selected organization/application -- and is given a safe platform profile.
3. It returns the profile, the organizations, the effective application/module/interface/privilege tree and, when nothing is reachable, **blocker codes**: `ROLE_WITHOUT_MEMBERSHIP`,
   `MEMBERSHIP_WITHOUT_EMPLOYEE_RECORD`, `EMPLOYEE_NOT_ACTIVE`.
4. `status` is `authorized` when there is a grant; `no-organization-membership` when the caller is not an administrator, has no organization and the function reported a blocker; otherwise
   `no-grants`. Choosing the active organization/application then uses scoped snapshots of the same function; a failure there degrades to "no context yet", never to broader access.

There is **no fallback** from this function to any profile table: if it fails, sign-in fails closed.

### Every failure gets its own outcome

| Situation | Outcome | Tested |
|---|---|---|
| Wrong password | *Invalid email or password.* (the credential check only) | ✓ |
| Signed in, but the snapshot read **threw** (network, `PGRST202` missing function / schema cache, a database error) | *Your account was found, but your access could not be loaded.* — signed out, and the failure is logged with code, status and correlation id | ✓ |
| Snapshot says `MEMBERSHIP_WITHOUT_EMPLOYEE_RECORD`, `ROLE_WITHOUT_MEMBERSHIP` or `EMPLOYEE_NOT_ACTIVE` and no organization | `no-organization-membership` screen | ✓ |
| Employee with an active membership but no effective grant | `no-grants` screen | ✓ |
| Active organization (or an ancestor) is inactive | `organization-inactive` screen | ✓ |

A thrown error means the read itself failed; an empty answer is a real answer. Collapsing these would hide a deployment problem behind a credentials message and send people to reset a password
that was never wrong. **If you see the load-failure message, open the browser Network tab first**: a `404` / `PGRST202` on `/rest/v1/rpc/fn_current_identity_and_access` means the frontend is
newer than the database (migration `20261007120000` not applied, or PostgREST's schema cache not reloaded); `42501` carries the reason in its hint.

### Password recovery is checked synchronously

A reset link lands with `#access_token=…&type=recovery` in the fragment, and the
Supabase client auto-establishes a session from it. That would otherwise race
`resolveIdentity` straight into the app. So the fragment is checked
**synchronously, before any async call**, and routes to the reset form instead.

### A temporary password stops at Change Password

When an administrator (or the creator of an organization or employee) sets a password *for* someone, that password is
temporary and the account is flagged: `auth.users.raw_app_meta_data.must_change_password = true`. Status
`'password-change'` is the whole enforcement, and it is checked at every door into `resolveIdentity`: a restored session, a
fresh sign-in, and a token refresh of a long-lived session (from `authorized` only, so it never hijacks a recovery flow).
While in it **nothing is loaded** — no profile, no grants, no organizations — and `AuthGate` returns `ChangePasswordPage`
*before* any product route, so a typed `/admin`, `/mfin` or `/wfo` URL cannot get past it.

- **The flag is on the Auth user, not on any profile table.** It is `app_metadata`, which only the service role can write
  (`user_metadata` is user-editable and is **never** consulted), it is keyed by the Auth UUID, and it is already on the
  session — no query, and an account with no employee record is still stopped. Only the boolean `true` counts.
- **It is set in the same call as the password** (`set-user-password`, `onboard-organization`, `provision-employee`), so the two
  cannot disagree; `set-user-password` also sets it explicitly `false` for a permanent password, clearing an old flag.
- **Only `change-own-password` clears it**, in the same service-role call that replaces the password, acting on the verified
  caller and only while the flag is set. The browser cannot clear it, so it cannot skip the password step.
- **The app opens only when the refreshed session agrees** (`completePasswordChange` re-reads the session and checks).
- **This is a client route guard, like every other one here — and, from migration `280000`, no longer *only* that.** The
  session still authenticates API calls; before `280000` the database ignored the flag, so a token issued with a temporary
  password could call any table or RPC directly. `280000` (**written, not applied to any database, never run**) makes the
  DATABASE refuse a flagged session at three layers plus the Edge boundary — see the next section. What stops someone *else*
  who knows the password is still the credential-reset rule (`fn_can_reset_user_credentials`) deciding who may set one at all.
- A recovery-link reset does not clear the flag (the client cannot); a still-flagged user is asked once more at next sign-in.

#### Server enforcement (migration `280000` — unapplied; `docs/wfo/WFO-FOUNDATION-TEST-MATRIX.md`, AUTH-01..06)

One rule, `admin.fn_session_must_change_password()`: true when the request's own JWT carries `app_metadata.must_change_password = true`
**or** the account's *current* `auth.users.raw_app_meta_data` flag is true (so a token issued before an administrator set a
temporary password is denied at once, and a token issued while flagged stays denied until the session is **refreshed** after the
change). `user_metadata` is never read; `anon` and `service_role` are never "flagged".

1. **The PostgREST pre-request hook** (`admin.fn_pre_request_guard`, set with `ALTER ROLE authenticator SET pgrst.db_pre_request` — a
   *platform setting*; the migration warns and continues if it may not set it) refuses every table, view and RPC request → 403.
   The only layer that covers a routine that neither reads a table nor checks a privilege. **Its activation is proven only by a real
   HTTP request (rehearsal R5d-http).**
2. **A RESTRICTIVE RLS policy** `must_change_password_guard` on every RLS-enabled table in `admin`, `wfo`, `mfin` and on `storage.objects`.
3. **The RBAC engine**: `fn_effective_interface_privileges` is empty for a flagged *caller* (never for a target evaluated on someone
   else's behalf), `fn_caller_organization_id` is NULL, and `fn_switch_organization` / `fn_switch_application` refuse.
4. **The Edge Functions** (`supabase/functions/_shared/session-guard.ts`) refuse a flagged caller with 403 before any service-role client exists.

What stays available to a flagged session: Supabase Auth's own endpoints (sign in, sign out, token refresh) and `change-own-password`, which
authenticates through the Auth server, not the database. Cleared by nothing else.

#### The active organization is decided by the database (migration `290000` — unapplied)

`admin.fn_caller_organization_id()` (the caller's `admin.user_context`, else their primary membership; changed only by
`fn_switch_organization`, which re-validates membership) is authoritative; browser input never selects scope. `290000` adds a RESTRICTIVE
`active_organization_only` policy to every RLS-enabled `wfo` table with an `organization_id`, so a person who holds Workforce privileges in
two organizations reads and writes only the *active* one through the tables too, not just on screen. `admin.*` and `mfin.*` tables are
deliberately not narrowed (see `ROADMAP.md`).

---

## 3. How the frontend asks "may I?"

```ts
const { hasPrivilege, hasInterface, grantedApplications } = useAuth()
hasPrivilege('MI_INVOICE', 'READ')   // interface code + action
```

Three consumers, all reading the same resolved grants:

- **Navigation** — `buildMfinNavigation()` transforms `grantedApplications` into
  the sidebar tree.
- **Route guards** — `MfinRequireInterface` refuses a route the user does not
  hold.
- **Row actions** — buttons check the specific privilege they would exercise.

Because the sidebar and the guard read the same predicate, **the sidebar cannot
show a link the guard would then refuse.** That invariant is worth preserving.

### An interface must clear four tests to appear in navigation

From `toNavInterface()` in `mfin-navigation.service.ts`. Failing any one means
the entry simply does not exist — not greyed out, not disabled:

1. the user holds READ (FULL_ACCESS already expanded);
2. `is_navigable` is true — the row is meant to appear in a menu at all;
3. `route` is set — there is somewhere to go;
4. `component_key` is set **and present in the frontend allowlist** — there is
   something to render.

Test 4 is what stops a row added to the database from putting a dead link in the
sidebar. If the running frontend does not know the key, the entry does not
exist.

> **Frontend checks are not the security boundary.** They decide what is
> *offered*. The database decides what is *permitted*. Never treat a frontend
> check as sufficient for a write.

---

## 4. Module container routes

`/mfin/money-in` and `/mfin/money-out` are **containers**, not interfaces. There
is no `application_interface` row for either and none is planned.

The rule, stated once in `tabsForModule()`
(`src/features/mfin/services/mfin-workspace.service.ts`):

> A module container is reachable exactly when the user holds READ on at least
> one interface belonging to that module.

This introduces no new permission mechanism. It is a statement *about* the
existing grants — `tabsForModule` calls the same `buildMfinNavigation` the
sidebar is built from, with the same `hasPrivilege(code, 'READ')` predicate the
route guard uses. Nothing in it can grant what the database did not.

An empty result and "no access" are the same thing: a workspace with no readable
interface in it does not render.

A user who holds `MI_INVOICE` but not `MI_PAYMENT` sees a Money In workspace
with **one** tab. Not a disabled second tab — no second tab.

---

## 5. The product-selection lifecycle

### The launcher rule

After a successful sign-in, the user lands at `/`, which renders
`ProductLauncher`:

| Authorized products | Result |
|---|---|
| More than one | the launcher — a genuine choice |
| MFIN only | redirect straight into `/mfin` |
| Administration only | redirect straight into `/admin/applications` |
| None | "no application has been assigned" |

The launcher never renders when there is one product. A choice with one option
is not a choice.

The product list comes from `authorizedProducts()` in
`src/features/launcher/product-catalog.ts`. That function is the **single**
answer to "which products may this user enter" — see § 5.1 for why it has to be.

### 5.1 Switching application without signing out

From inside either product shell, the user menu offers **Switch application**,
which navigates to `/` — the launcher — with the session untouched. Changing
application is navigation, not re-authentication.

Two pieces have to agree, and the catalog is what makes them:

| Piece | Asks |
|---|---|
| `ProductLauncher` | which cards to render, and whether to redirect instead |
| `UserMenu`, via `AdminLayout` / `MfinLayout` | whether to show the item at all |

`canSwitchApplication()` is `authorizedProducts(...).length > 1`. If the menu
counted products differently from the launcher, "Switch application" on a
single-product account would navigate to `/`, the launcher would immediately
redirect back, and the item would look broken while being perfectly logical.
A test asserts the two agree across every grant shape.

`UserMenu` itself decides nothing: `onSwitchApplication` is an **optional** prop,
and omitting it is how a shell says "this user has nowhere to switch to". The
item is then absent rather than disabled — a control that cannot do anything
should not be there.

> ⚠️ The two coming-soon placeholder cards are deliberately **not** returned by
> `authorizedProducts()`. Counting them would make every single-product user
> look multi-product, which would both put a pointless launcher in front of them
> and add a dead "Switch application" item to their menu.

MFIN counts as accessible only if at least one of its screens survives grant
filtering. Holding the `MFIN` application row with no readable interface inside
it is not access to anything, and MFIN does not appear.

### ⚠️ The URL *is* the selected product

There is no persisted "last product" key — no `localStorage`, no
`sessionStorage`, nothing in the launcher. Which application you are in is
`window.location.pathname`:

```
/admin/...  →  Administration
/mfin/...   →  MFIN
/           →  undecided  →  the launcher renders
```

**That makes the pathname session state, not a bookmark.**

The consequence, and the defect it caused: ending a session without clearing the
pathname left the old path in the address bar, so

```
choose Administration → Sign Out → sign in again
```

re-rendered at `/admin/applications` and went straight back into Administration.
The launcher never appeared, and a product selection had outlived the session
that made it.

The fix is in `reset()`, not `signOut()`:

```ts
const reset = useCallback(() => {
  setRealAppUser(null)
  setRealOrganizations([])
  setRealGrantedApplications([])
  setStatus('signed-out')
  if (window.location.pathname !== '/') replaceWith('/')
}, [])
```

It lives in `reset()` because **all three of its callers are a session ending**:

- the explicit sign-out;
- a failed identity resolution inside `resolveIdentity`;
- Supabase's own `SIGNED_OUT` event — another tab, or a revoked token.

All three must land on the launcher next time, not on whatever was last open.

`replaceWith` rather than `navigateTo`: `pushState` would leave the dead
session's URL one Back press away, and going Back then signing in would skip the
launcher again.

### What sign-out deliberately does *not* clear

| Kept | Why |
|---|---|
| `druthion-sidebar-collapsed` | per-viewer display convenience, no bearing on which product opens |
| `druthion-mfin-modules-collapsed` | same |
| theme | same — wiping it would make signing out feel like a factory reset |

The impersonation session **is** session state, and `signOut` ends it
explicitly before dropping the Supabase session.

### ⚠️ A refresh is not a sign-out

These are different scenarios and the code treats them differently:

```
refresh while signed in   → getSession() resolves → resolveIdentity
                          → status 'authorized' → stay exactly where you were

explicit Sign Out         → reset() → status 'signed-out' + pathname cleared
                          → Login → launcher decision made fresh
```

A signed-out visitor who simply *loads* a URL does **not** go through `reset()` —
that path sets `status` directly. Two things depend on this:

- the bootstrap route `/welcometodruthion` stays reachable;
- a deep link survives sign-in, so someone following a shared `/mfin/...` link
  lands where they were headed.

If you ever move the pathname-clearing logic, preserve both.

### Recomputing from RBAC

Nothing extra is needed for "recompute the authorized applications on the next
login". `resolveIdentity` re-reads grants, organizations and the privilege map on
**every** sign-in, and the launcher derives its product list from that fresh
tree. Access revoked between sessions is reflected immediately — covered by a
test that revokes MFIN while signed out and asserts the second sign-in goes to
Administration rather than the MFIN last chosen.

---

## 6. Bootstrap

First-run installation lives at its own URL, `/welcometodruthion`.

`fn_platform_initialized()` is a security-definer RPC callable by `anon` that
reveals exactly one boolean. The gate calls it only when a signed-out visitor is
at the bootstrap path. If bootstrap is already complete, the URL is redirected
back to `/` — in an effect rather than during render, so it cannot re-trigger a
render loop through the `popstate` listener.

Root and every other path always show Sign In when unauthenticated, regardless
of bootstrap state. Reopening bootstrap is an operator-only SQL procedure; see
`supabase/RUNBOOK.md`.

---

## 7. Tests

| File | Covers |
|---|---|
| `auth/context/AuthContext.test.tsx` | how `status` is arrived at; the four distinct error messages |
| `auth/pages/auth-gate.test.tsx` | for a given status at a given URL, what renders (including `password-change` at every URL) |
| `auth/context/AuthContext.password-change.test.tsx` | the forced-change flag at every door; `app_metadata` only; nothing loaded; opens only when the refreshed session agrees |
| `auth/pages/ChangePasswordPage.test.tsx` | the only screen while flagged: validation, order of calls, failures, sign out |
| `supabase/functions/change-own-password/index.test.ts` | the only clearer: caller-only, flag-only, one call, no echo |
| `auth/pages/product-lifecycle.test.tsx` | the full sign-in → choose → sign-out → sign-in cycle, and switching product mid-session |
| `launcher/switch-application.test.tsx` | the switch predicate, and that it agrees with the launcher |
| `mfin/pages/product-launcher.test.tsx` | what the launcher offers, to whom, and where a click goes |
| `auth/pages/bootstrap.test.tsx` | first-run registration |
| `mfin/mfin-prototype.test.tsx` | RBAC-driven tabs, route guards, the component allowlist |

`product-lifecycle.test.tsx` drives the **real** `AuthProvider` and `App`,
mocking only the two Supabase service modules. That is deliberate: a mocked
`useAuth` cannot catch a lifecycle defect, because the defect is not in any
single render — it is in what survives between two of them.

---

## 8. Organization admin full access

**The rule (owner, 31 Oct 2026; it overrides any older wording in the docs).** The organization admin is the head of the organization and has
full access to every screen of that organization. It is automatic. Nobody can reduce it: not a supervisor, not the root, not any screen of the
app. Every new screen, every new privilege and every new role reaches organization admins with no manual step.

**Who is an organization admin.** A person who holds `ORG_ADMIN` in an organization, with an active membership and an active account. This is
*not* `DTS_CORE_ADMIN`, the root (one person per organization), which stays exactly as it is and is never given to org admins.

**What they hold.** Two kinds of role, both *protected*:

1. `ORG_ADMIN` for the platform (Administration) screens.
2. The default administrator role of every business application, read from `admin.application.default_admin_role_code`: today `MFIN_ADMIN`,
   `WFO_ADMIN`, `DRUTHIAI_ADMIN`. An application whose code is set later is covered the moment it is set.

Each protected role holds, on every active screen of its own application, `FULL_ACCESS` plus every active privilege that `FULL_ACCESS` does not
expand to (today `PUBLISH`, `DOWNLOAD`, `IMPORT`, `EXPORT`) as explicit `ALLOW` rows. On production `FULL_ACCESS` itself expands to `CREATE`, `READ`,
`UPDATE`, `DELETE` and `APPROVE` (the owner's read of the live function, 31 Oct 2026; the repo migration that defines it is older and omits `APPROVE`, and
`docs/wfo-specs/WFO-RULES.md` line 36 repeats the older wording). The privilege check has no administrator bypass, so
those need real rows. The expansion set is read from the body of `admin.fn_effective_interface_privileges`, never typed in, so a new privilege is
picked up by itself. This is how an org admin reaches payroll (`MFIN_MONTHLY_PAYROLL`): through `MFIN_ADMIN`. `PAYROLL_ADMIN` stays a separate,
org-assignable role for payroll staff who are not admins.

**Exclusions (ORG_ADMIN only, one list: `admin.fn_org_admin_excluded_interfaces`).** Global platform-catalog screens whose rows are shared by every
organization: `PRIVILEGES`, `APPLICATION_INTERFACES`, `APPLICATION_MODULES`, `APPLICATIONS`, `ROLE_INTERFACES`, and `FOUNDATION` (no screen and no
organization-scoped table, so it cannot be proven safe). The privilege check is per organization but that data is not, so granting them per
organization would be a cross-organization grant. The one role exclusion is `DTS_CORE_ADMIN` (`admin.fn_org_admin_excluded_role_codes`).

**Mechanism (files `24_org_admin_full_access_REVIEW.sql`, applied on production 31 Oct 2026 as `20261031100000`, and `26_org_admin_full_access_lock_REVIEW.sql`, applied on production 31 Oct 2026 as `20261031110000`).** The rule is automatic and locked. The refusals were proven only on a local stand-in schema; production's VERIFY shows the guards and grants in place but no refusal has been exercised there.

| Event | What happens, with no manual step |
|---|---|
| A screen is registered or turns active | its application's protected roles get the grant rows, and every current holder gets the per-screen `user_role` rows |
| A privilege is added or turns active | every protected role gets it on every covered screen |
| An application gets a `default_admin_role_code` | that role becomes protected, authorized and enabled |
| An application is provisioned to an organization | the organization's admins get the application's administrator role |
| A person is assigned `ORG_ADMIN` or gets an active membership | they get the administrator role of every application the organization has |
| A new global org-assignable role is created | the existing trigger enables it in every organization; org admins need no assignment for it because they already hold every screen |

All of it runs through one internal function, `admin.fn_org_admin_apply`, which needs no `auth.uid()` and is callable by nobody from the app. The
triggers fail soft (a warning, never a broken onboarding); the VERIFY file finds any gap. Every path that creates an organization or grants an
application is covered at table level, including the browser-driven two-step "add application" path.

**The lock (file 26).** Six *deferred* constraint triggers check the end state at commit and refuse, with SQLSTATE `42501` and the message
"Organization administrator access is permanent and cannot be reduced", any change that would: disable, flip or delete a protected grant row;
deactivate, delete or re-home a protected role; disable or delete its `role_application` or `organization_role` row; disable or delete an active org
admin's administrator-role assignment while they remain an active `ORG_ADMIN`; thin an active `ORG_ADMIN`'s own rows; or clear or change a set
`default_admin_role_code`. Allowed: the sync itself, deleting an organization, removing or demoting a person (remove their `ORG_ADMIN` assignment
first, or both together), deactivating or deleting a screen, and everything about roles that are not protected. The Access Control screens show the
refusal through their normal error state (`describeWriteError` and the remove-access tab pass the sentence through untouched; see
`src/lib/supabase-error.org-admin-lock.test.ts`).

**How a future change must be made.** The rule cannot be changed from the app, by the root, or by any role below table owner. Changing it is a new
reviewed database migration that drops or replaces those triggers (their names are in the file 26 rollback), reviewed like any other `*_REVIEW.sql`.

**Consequence worth knowing.** A brand-new organization has exactly one admin. The payroll approver must differ from the person who generated the
run (admins included), so a second `MFIN_ADMIN` or `PAYROLL_ADMIN` person is needed before the first run can be approved.
