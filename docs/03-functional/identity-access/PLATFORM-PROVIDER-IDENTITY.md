# Implementation note — trusted platform provider identity (M-A)

Written 2026-09-19 against `mfin-release-Sep17` @ `56be08b`. Developer 2 scope.

Ships: `supabase/migrations/20260927200000_platform_provider_identity.sql`,
its paired rollback, and `supabase/probes/platform_provider_identity_verify.sql`.

**Authored and validated only. Not applied to Supabase. Not committed.**

---

## 1. The defect this addresses

Platform authority on this database is anchored to an **editable business code**.
`organization_code = 'DRUTHION_PLATFORM'` appears **six times across four live
authorization functions** — measured from the live catalog in D2-00b, not read off a
migration file:

| Function | Occurrences |
|---|---|
| `admin.fn_effective_interface_privileges(bigint,bigint)` | 2 (arm 3, and the outer ceiling) |
| `admin.fn_platform_root_organization_picker()` | 2 |
| `admin.fn_is_confirmed_administrator_in_org(bigint)` | 1 |
| `admin.fn_user_holds_admin_role(bigint)` | 1 |

`admin.fn_is_confirmed_administrator()` is `fn_user_holds_admin_role(fn_caller_user_id())`,
and that predicate is the root of `admin.organization`'s UPDATE/DELETE policies, the
`organization_application` write policies, every application/module/interface/privilege
write policy, `fn_can_create_role`, `fn_can_manage_role`, and the hierarchy trigger.

**The risk is not tenant escalation.** A customer cannot forge it: creating a root is
refused by `fn_can_create_organization` (a NULL parent requires a confirmed
administrator), promoting a child to root is refused by `fn_can_update_organization`
("child cannot become a new root"), and each of the six occurrences is additionally
qualified with `parent_organization_id IS NULL AND status = true`.

**The risk is fragility and insider reach.** Nothing guards `organization_code` on
UPDATE: `trg_protect_organization_hierarchy` fires `BEFORE UPDATE OF
parent_organization_id` only. Renaming the provider row in the ordinary Organization
Hub edit form — or deactivating it — revokes every administrator's authority across the
whole platform, in one transaction, with no error and no warning.

This was reproduced, not reasoned about. On a disposable PostgreSQL 16 fixture carrying
the six live function bodies verbatim, renaming the provider away from the magic string
and another active root onto it moved the string identity from organization 1 to
organization 4. The resolver introduced here stayed on organization 1.

---

## 2. What M-A does — and the ordering that is the whole point

It introduces a trusted provider identity **alongside** the string match and proves the
two agree. **It changes no authorization behaviour.** None of the six occurrences is
rewired.

That ordering is deliberate. Rewiring them in the same transaction that first populates
the new table would mean a wrong backfill locks every administrator out of the system —
including the account needed to fix it — with the old identity already gone. This slice
establishes and proves the foundation; a later, separate migration consumes it, against
a table whose contents have by then been verified in production.

```sql
admin.platform_provider (organization_id, singleton, designated_at)
admin.fn_provider_organization_id() returns bigint
```

Three design decisions worth the reviewer's attention:

**Identity is `organization_id`. `organization_code` is not stored anywhere in the new
table.** That is what makes a business-code edit unable to move provider identity —
there is nothing for a rename to change.

**"At most one" is enforced by the type system, not a trigger.**
`singleton boolean PRIMARY KEY CHECK (singleton)` admits exactly one value and a primary
key admits it once. A second row is not improbable; it is impossible, because there is
no second legal key. A trigger could be disabled, deferred, or bypassed by a superuser
session. Both arms were proved on the fixture: `singleton = true` is rejected by the
primary key, `singleton = false` by the CHECK.

**The marker is a separate table, not a column on `admin.organization`.** D2-00 floated
adding `organization_type` or a provider boolean; both were rejected on measurement.
`organization_organization_type_check` permits exactly one value (`OPERATING_ENTITY`),
and — more seriously — either column would sit on a relation whose `organization_update`
policy has `WITH CHECK fn_can_update_organization`, a function that inspects neither
column. A tenant administrator holding ORGANIZATIONS/UPDATE on their own organization
could then designate themselves the provider with one PostgREST call. A separate table
is not reachable from that policy at all.

---

## 3. Deliberate departures from repository precedent

**No `service_role` grant.** Every `app_audit` table grants `service_role` full DML,
because Edge Functions write audit rows. Nothing writes this table but a migration: the
four Edge Functions in this repository (`bootstrap-administrator`, `provision-app-user`,
`set-temporary-password`, `signup-user`) have no reason to read or change provider
identity. Granting it to match a pattern would widen the surface for no caller. Adding
it later, when a real caller appears, is one line in a forward migration.

> ⚠️ **Correction, 2026-09-19 — that intent was stated but not achieved by
> `20260927200000` as applied.** Live verification returned FAIL on probe check 19:
> `service_role` held the full table privilege set (`arwdDxtm`) on
> `admin.platform_provider`, and EXECUTE on `admin.fn_provider_organization_id()`.
>
> No GRANT was issued anywhere. Schema-level default privileges did it at CREATE time:
> `postgres / tables in schema admin -> {service_role=arwdDxtm/postgres}` and
> `postgres / functions in schema admin -> {service_role=X/postgres}`. The migration's
> own post-conditions checked `anon`, `authenticated` and `PUBLIC` — and passed, because
> they never checked `service_role`.
>
> **The general rule this establishes: on this database, "I issued no GRANT" is not
> evidence that a role holds no privilege.** Any migration creating an object in schema
> `admin` that is meant to be unreachable must REVOKE from `service_role` explicitly and
> assert the absence afterwards. That applies to every future D1 and D2 migration, not
> just this one.
>
> Corrected forward by
> `supabase/migrations/20260927200100_platform_provider_acl_correction.sql`. The applied
> migration is not edited. `ALTER DEFAULT PRIVILEGES` is deliberately left alone: it
> affects every object in the schema including D1-owned ones, and narrowing it is a
> platform-wide decision for its own change.
>
> Note also that `service_role` carries `rolbypassrls = true`. That is a separate axis
> and confers no privilege by itself — but it means RLS-enabled-with-zero-policies never
> would have stopped `service_role`, because the privilege gate is checked first and
> BYPASSRLS removes the second one. The privilege revoke is what actually closes this.

**No `notify pgrst, 'reload schema'` in the forward migration.** Nothing here is meant
to be API-reachable. A reload would add the table to PostgREST's schema cache, after
which an unauthorized request returns a permission error that confirms the table exists;
without a reload the same request returns PGRST205 "could not find the table", which
confirms nothing. That is measured behaviour on this project — it is how the `app_audit`
tables behave today. The **rollback does** issue the reload, because there the opposite
risk applies: a cache left naming a dropped table answers with a server error instead of
a clean 404.

---

## 4. Not done here

Each is its own reviewed change, and none of them is a prerequisite for this one:

- rewiring the six string-match occurrences (the next slice — see §6)
- the hierarchy scope function (M-B)
- cycle and concurrency protection on `trg_protect_organization_hierarchy` (a write-path
  trigger change; the live trigger has neither)
- caller validation on `fn_effective_interface_privileges`, which is SECURITY DEFINER,
  granted to `authenticated`, and validates no caller (M-C)
- any `organization_code` write guard
- any change to a Developer 1 object — `app_user`, `user_creation_request`,
  `user_organization`, `user_context` and `user_role` are read by nothing in this slice

---

## 5. Rollback contract

Drops exactly `admin.fn_provider_organization_id()` and `admin.platform_provider`, in
that order, **never with CASCADE**, and refuses outright if anything has come to depend
on either.

The refusal runs three independent scans, and the second is the one that matters here:
every authorization function on this database has a **dollar-quoted body**, which
PostgreSQL stores as an opaque string and for which it records **no `pg_depend` edge at
all**. A rewired `fn_user_holds_admin_role` is invisible to a catalog-dependency check.
The rollback therefore also scans routine bodies, view definitions, policy expressions,
constraint definitions, column defaults, index expressions and trigger definitions.

Proved on the fixture: a dollar-quoted consumer function is caught **only** by the text
scan; a consuming policy, view and foreign key are each caught **twice**, by both
mechanisms. After every consumer is removed, the rollback succeeds and a full
forward → rollback → forward cycle returns the database to a byte-identical state hash.

---

## 6. Contract for the slice that consumes this

`admin.fn_provider_organization_id()` returns `NULL` when no provider is designated.
**Every consumer must treat NULL as "deny", never as a wildcard.** The function cannot
enforce what its callers do with a NULL, which is why the contract is stated here and in
the function's own comment.

The resolver deliberately contains no `limit 1` and no `max()`. Reading a single scalar
from a table that structurally holds at most one row should be written as exactly that.
If the structural guarantee were ever lost, this returning two rows and erroring is the
correct, loud outcome — silently picking a winner is how an ambiguous provider identity
survives unnoticed.

Two consequences for the rewiring slice:

1. It must **grant EXECUTE to nobody new** unless a client genuinely needs it. Today the
   resolver is granted to no client role, and the intended consumers are SECURITY
   DEFINER routines that execute as the owner.
2. It will drive probe check 24 ("occurrences of DRUTHION_PLATFORM across the six
   authority bodies") below 6. **That check is expected to fail at that point and must
   be updated together with that slice** — not before it, and not by relaxing it.

---

## 7. Verification

`supabase/probes/platform_provider_identity_verify.sql` — read-only, `BEGIN … ROLLBACK`,
`SET LOCAL TRANSACTION READ ONLY`, one result set (the Supabase SQL Editor shows only
the last). 30 checks; with `20260927200000` **and** `20260927200100` applied:
**27 PASS, 3 INFO, 0 FAIL**. With only `20260927200000` applied it returns
**25 PASS, 3 INFO, 2 FAIL** — checks 19 and 20 — which is what live verification found.

Checks 19 and 20 now test all eight table privilege types and all four roles. `MAINTAIN`
exists only on PostgreSQL 17+, so it is gated on `server_version_num`; the live ACL
string `arwdDxtm` carries `m`, which means **this database is PostgreSQL 17 or later**.

Each check was proved able to fail for its own reason, on the fixture, by provoking the
condition: granting `authenticated` SELECT, granting EXECUTE, disabling RLS, adding a
policy, rewiring an authority function, adding a provider column to
`admin.organization`, and introducing a consumer. Two checks are counterfactuals whose
job is to prove the privilege probes can return the other answer in the session they run
in — a privilege check that always answers "none" would pass on a database where every
role had full access.

Section 2 of the probe is a **disposable-database-only** counterfactual, commented out
and to stay that way in the repository. It performs the rename described in §1. It rolls
back, but "it rolls back" is not a reason to run it live: the UPDATE still locks the
provider organization row, still fires the hierarchy trigger and audit stamping, and
still renames the one organization every administrator's authority depends on. It
answers a structural question, and a structural question can be answered on a copy.

---

## 8. Two defects found in my own artefacts during validation

Both are recorded because they are the same class of mistake and the fix generalises.

**The probe crashed instead of reporting, on the one case it most needed to report.**
PostgreSQL resolves relation and function names at **parse** time, so a
`select count(*) from admin.platform_provider` guarded by
`where to_regclass(...) is not null` still fails with "relation does not exist" when the
table is absent. Running the probe against a database where M-A is not applied therefore
produced a bare error rather than `FAIL | admin.platform_provider exists`. The new
objects are now read through `query_to_xml()`, whose query is a string resolved at run
time, behind a CASE that short-circuits. A related pass also removed four checks that
returned a **vacuous PASS** ("0 policies", "0 triggers", "0 consumers") on a database
where the table did not exist; they report `n/a` now.

**The rollback emitted the wrong message for "nothing to roll back."** Its PART 0
baseline read `admin.platform_provider`, so on an unmigrated database it died with a raw
`relation does not exist` before PART 1 could say so in words — making the guard
unreachable in exactly the situation it was written for. Nothing was ever changed either
way; the capture now happens after the existence check, as PART 1B.

---

## 9. Provenance caveat carried forward from D2-00c

Nothing in the migration's preflight is inferred from a filename. Every precondition is
asked of the live catalog, because on this project the repository and the Supabase
ledger do not line up: `supabase_migrations.schema_migrations.version` records an
**execution** timestamp and `name` records the source identity, applied in an order that
is not repository-filename order. Two migrations known to be live —
`20260925100001_fix_signup_register_user_user_code` and
`20260925100002_fix_onboarding_organization_type` — exist in **no file on any local or
remote ref**. The second of those touches `organization_type`, a Developer 2 concern
whose SQL exists nowhere in the repository.

Live object state is the primary evidence. `ledger.name` is a provenance cross-check
only.
