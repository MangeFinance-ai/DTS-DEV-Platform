# Foundation issue register

STAGE FOUNDATION-1, against `feature/mfin-go-live-finance` @ `39ea8c7`.
Every entry carries the evidence it was found from. Nothing here was fixed
silently, and nothing outside this stage's remit was touched.

| | Count |
|---|---|
| BLOCKER | 3 |
| HIGH | 4 |
| MEDIUM | 5 |
| LOW | 3 |

---

## BLOCKER

### B1 — The repository cannot build a database

**Evidence.** `druthion_test_schema.sql` at the repository root is **0 bytes**.
`supabase/migrations/**` contains `create table` for **19** tables; the
application uses about **60**. `organization`, `app_user`, `role`, `privilege`,
`application`, `application_module`, `application_interface`,
`role_interface_privilege`, `customer`, `vendor`, `ar_invoice` and the rest are
*referenced* by migrations and created by none of them.
`supabase/migrations/20260908180000_grant_service_role_druthion_test.sql` says so
in its own header: the schema was *"set up outside these tracked migrations,
before this repo's migration history starts."*

**Affected.** Every clean deployment. Phases 6, 7, 9 and 13 of this stage.

**Demo impact.** A new Supabase project cannot be brought to a working state
from this repository at all. Applying the 54 migrations to an empty project
fails on the first statement naming a table nothing created.

**Production impact.** There is no disaster-recovery path, no staging
environment that can be rebuilt, and no way to test a migration before it
touches production.

**Recommended fix.** `scripts/foundation/capture-baseline.sh` (delivered).
`pg_dump --schema-only` against a database that already works, review, commit.
One command; it needs a connection string.

**Owner.** Whoever holds the database credential. Nobody else can do it.

---

### B2 — Part of the live schema exists in no file at all

**Evidence.** `supabase/audits/organization_context_asbuilt_audit.sql`, written
by Rao: `user_organization`, `user_context`, `organization_role`,
`role_application`, `role.application_id`, `role.organization_id` and *"roughly
45 RPC functions"* are live and *"NOT reflected in any file under
supabase/migrations/"* — including `fn_switch_organization`,
`fn_switch_application`, `fn_effective_interface_privileges`,
`fn_bootstrap_register_administrator`, `fn_platform_initialized` and the whole
`fn_mfin_*` tenant-alignment family.

The same audit explains why nobody has written them from observation: the
PostgREST OpenAPI endpoint exposes table shape but **not** RLS predicates,
trigger bodies, CHECK expressions or function source. Writing as-built
migrations from shape alone *"would mean inventing plausible-looking
authorization logic for a live financial system and presenting it as fact."*

**Affected.** The same as B1, plus any schema change to those objects.

**Demo impact.** A database built from this repository would have no
organization switching. Sign-in fails at `getActiveContext` (`user_context`
missing) or `getOrganizationMemberships` (`user_organization` missing).

**Production impact.** The authorization logic protecting a financial system
exists in exactly one place, with no reviewed copy and no history.

**Recommended fix.** Same capture as B1 — `pg_dump` includes function bodies,
policies and triggers, which is precisely what the OpenAPI route could not give.

**Owner.** Same as B1.

---

### B3 — The domain-schema move cannot be written or tested yet

**Evidence.** Consequence of B1 and B2, plus: **77** pinned
`search_path = druthion_test, pg_temp` clauses across `supabase/migrations/`;
**2,554** `druthion_test.`-qualified references; **28** files containing
`security definer`.

**Affected.** The team's request to organise objects into `admin`, `mfin` and
`wforce`.

**Demo impact.** None today — nothing moved, nothing broke.

**Production impact.** Had the move been written blind: moving a table means
knowing every policy, trigger, constraint and function that names it, and for
most of these tables that text exists only in the live database. A wrong pinned
`search_path` does not fail at deploy time; it fails at call time, in
production, on whichever code path runs first.

**Recommended fix.** The ordering in
`docs/platform/FOUNDATION-DOMAIN-SCHEMA.md` §8: capture → reconstruct → test the split
against the reconstruction → apply. Steps 1 and 2 of that are delivered;
`supabase/migrations/20260926100000_foundation_domain_schemas.sql` creates the
three schemas and asserts that it moved nothing.

**Owner.** Engineering, after B1.

---

## HIGH

### H1 — Workforce Ops is registered, granted and invisible <a id="wfo"></a>

**Evidence.** `src/features/wfo/wfo-navigation.service.ts:4`
`export const WFO_APPLICATION_CODE = 'WFO'`, used at line 26 as
`applications.find(app => app.application_code === WFO_APPLICATION_CODE)`,
returning `[]` when it finds nothing. The header of
`20260916150000_application_route_required_unique.sql` records the live rows,
*"confirmed live before writing this"*: **`ROOT /admin, MFIN /mfin, WFO00001
/wfo, DAI000001 /druthiai`**.

**Affected.** The whole Workforce product.

**Demo impact.** Workforce Ops does not appear in the launcher and its sidebar is
empty, for a user with every grant. No error, no empty state, no log line.

**Production impact.** Same, plus: `20260916142000_register_workforce_ops_navigation.sql`
inserts an application with code `WFO` at route `/wfo` *"where not exists … code
= 'WFO'"*. Against a database already holding `WFO00001` at `/wfo` that creates a
**second** application at the same route — which `20260916150000`'s unique
partial index on active routes then refuses. The two migrations cannot both
succeed in that order.

**Recommended fix.** `supabase/migrations/20260926110000_reconcile_workforce_application_identity.sql`
(delivered, **not applied**). It finds the application by **route**, not by the
string `WFO00001`, and renames its code — one column, keeping the
`application_id` every module, interface and grant already points at. It refuses
in the ambiguous states rather than guessing: no application at `/wfo`, two
applications at `/wfo`, or the code `WFO` already held elsewhere. All six states
were exercised against PostgreSQL 16.

**Team decision needed.** Only to confirm the direction: make the data match the
code (`WFO00001` → `WFO`, delivered) rather than the code match the data. The
data direction would mean editing three frontend constants and would leave
`ROOT` and `MFIN` bare while `WFO` carried a suffix.

---

### H2 — Two organization models are live at once

**Evidence.** `docs/identity-access/ORGANIZATION-IDENTITY-DECISION.md` (written 2026-09-17, still
unimplemented).

- **Model A** — `app_user.organization_id`, read by
  `fn_caller_organization_id()`: *"Never accept an organization id from a
  request body — derive it here."* Referenced by 11 migration files including
  every MFIN write contract.
- **Model B** — `user_organization` + `user_context` + `fn_switch_organization`,
  used by `src/features/auth/services/organization-context.service.ts`, whose own
  comment says `app_user.organization_id` is *"retained only for legacy
  primary-org"*.

**Affected.** Every MFIN write; every organization switch.

**Demo impact.** None for a single-organization administrator — the two models
agree when a user belongs to one organization.

**Production impact.** For a multi-organization user the UI's active
organization and the server's derived organization can disagree. The server
wins, so a write lands in the user's primary organization while the screen says
another. Model B's objects are also part of B2 (in no migration).

**Recommended fix.** None taken here — `docs/identity-access/ORGANIZATION-IDENTITY-DECISION.md`
lays out the options and **this is Havi's and Rao's decision to make**, not a
thing to settle inside a foundation stage.

**Status: BLOCKED on a team decision.** A single-organization sysadmin bootstrap
and demo are safe before it is resolved, because the two models cannot disagree
for a user who belongs to one organization. `useMfinData`'s own rule already
encodes that: `active.length === 1 ? active[0].organization_id : null` — exactly
one active organization, or refuse.

---

### H3 — `Dockerfile.migrate` cannot be built without BuildKit

**Evidence.** Reproduced during this stage. `.dockerignore` excludes `supabase`
and `docs` (correctly — the application image needs neither). With only that
file present, `COPY supabase/ ./supabase/` fails:

```
failed to calculate checksum of ref … "/supabase": not found
```

**Affected.** Any CI that builds the migration image with the legacy builder.

**Demo impact.** None.

**Production impact.** A build failure whose message names a directory that
plainly exists, which is a slow thing to diagnose.

**Recommended fix.** `Dockerfile.migrate.dockerignore` (delivered). BuildKit
looks for `<dockerfile>.dockerignore` first; **the legacy builder does not**.
Set `DOCKER_BUILDKIT=1` explicitly in CI — documented in
`docs/platform/GCP-FOUNDATION-DEPLOYMENT.md` §3.1. Both states were built and confirmed.

---

### H4 — No migration ledger existed

**Evidence.** `supabase/audits/stage2c/19_migration_state_fingerprint.sql`:
`supabase_migrations.schema_migrations` is *"either absent, empty, or — worst of
all — partially populated and therefore misleading."* No `supabase/config.toml`,
no CLI dependency: migrations are applied by hand through the SQL Editor.

**Affected.** Every deployment. "Which migrations has this environment had?" had
no answer.

**Demo impact.** Re-running a migration set is guesswork.

**Production impact.** Two environments can silently diverge, and an **edited**
applied migration can be re-applied, producing a schema matching neither the old
file nor the new — the thing `docs/DATABASE.md` forbids and had no way to
detect.

**Recommended fix.** `scripts/foundation/bootstrap-db.mjs` creates
`public.druthion_migration_log` (filename, SHA-256, applied_at), skips files
whose hash matches, and **refuses** when a recorded file's hash has changed. It
lives in `public` because `admin`/`mfin`/`wforce` are created by the last
migration and a ledger inside the product schema would vanish with a schema
drop; grants are revoked from `anon`/`authenticated` so it is never served over
the API. Both behaviours were exercised.

⚠️ **This adds a table to the database** — the one object this stage introduces
beyond the three empty schemas. Flagged rather than buried.

---

## MEDIUM

### M1 — `docs/identity-access/SYSTEM-ACCOUNT-AND-ROLE-NAMING.md` contradicts the migrations

It says MFIN's code is **`MFIN01`** and that *"the code itself is
display-only"*. Both claims look wrong:

- `20260916150000`'s header records **`MFIN`** live, *"confirmed live before
  writing this."*
- The code is **not** display-only. Three frontend constants compare it with
  `===` (`product-catalog.ts:32`, `mfin-navigation.service.ts:6`,
  `wfo-navigation.service.ts:4`), and H1 is what happens when one does not
  match.

**Fix.** One query settles it:
`select application_code, route from druthion_test.application order by 1;`
`supabase/probes/foundation_verify.sql` asks it as a check
(`application MFIN`), and `20260926110000` raises a **warning** — not an error —
if no row carries `MFIN`. Not resolved here, because resolving a documentation
conflict by picking the source you prefer is how the conflict got there.

### M2 — Nothing enforced that the frontend and the database agree on schema

Until this stage, 56 call sites across 25 files each spelled
`supabase.schema('druthion_test')`. **Fixed**: `src/lib/db.ts` holds the one
domain→schema map and a registry of every table and routine the browser names;
`src/lib/db-registry.test.ts` fails the build if a call site spells a schema for
itself, if a named object is unregistered, or if the three domains stop
resolving to one schema. All four guards were confirmed to fail when violated.

### M3 — The `admin` schema is created empty and may stay that way

`20260926100000` creates `admin`, `mfin` and `wforce` and asserts it moved
nothing. If the move (B3) is deferred indefinitely, three empty schemas sit in
production looking like an abandoned migration. The schema comments say so
explicitly (*"EMPTY as of FOUNDATION-1"*), and the migration is **not applied**,
so this costs nothing until someone applies it.

### M4 — PostgREST exposure is invisible from SQL and easy to forget

`pgrst.db_schemas` may live on the database, on the `authenticator` role, or in
platform configuration a query cannot read. The probe reports it as **INFO**,
never PASS/FAIL, because a null reading is "cannot tell", not "not exposed".
**⚠️ It must be changed before any object moves into the new schemas**, or the
API returns 404 for tables that exist. Documented in
`docs/platform/FOUNDATION-DOMAIN-SCHEMA.md` §2, `docs/platform/GCP-FOUNDATION-DEPLOYMENT.md` §7,
and in the migration's own header.

### M5 — No reference-data seed ships, deliberately

Countries, states, cities and currencies must exist before an organization can
be created, and this repository seeds none. That is **an existing decision, not
an oversight** — `20260923100000_mfin_oob_foundation.sql`'s header: *"it seeds NO
data … the draft's PART B inserted into `currency` and `country` with a column
list nobody has verified against the live schema, stamped `created_by` with
'whichever app_user happens to sort first', and would have failed or falsified
an audit trail … global reference data stays an operator procedure
(supabase/RUNBOOK.md)."*

That reasoning still holds, so no seed was written. `bootstrap-db.mjs` applies
anything in `supabase/seed/` and invents nothing;
`scripts/foundation/bootstrap-sysadmin.mjs` refuses with a readable message when
the country/state/city ids it needs were not supplied.

---

## LOW

### L1 — ESLint had no Node configuration

`scripts/foundation/*.mjs` produced 60+ `no-undef` errors for `process` and
`console` because `eslint.config.js` only declared browser globals.
**Fixed**: one config block for `scripts/**`. Ignoring the directory would have
left the one file holding a production connection string unlinted.

### L2 — The application image was not rebuilt in this stage

`Dockerfile` is unchanged by FOUNDATION-1. It was not rebuilt here because the
repository lives on the developer's machine and this environment cannot mount it
into a Docker build. The **migration** image was built and run end to end
against PostgreSQL 16 (image 243 MB; baseline → migrations → verify → exit 0,
plus the sysadmin step against a stub of the Edge Function).

### L3 — Two deployment targets are documented and only one is current

`service.yaml` describes Cloud Run (`druthionone-508521`, `us-central1`);
`docs/platform/GCP-GKE-CICD.md` describes GKE Autopilot. Both are in the repository and
neither says which is live. `docs/platform/GCP-FOUNDATION-DEPLOYMENT.md` documents the
migration job for Cloud Run Jobs, and notes the Kubernetes Job equivalent, but
somebody should retire whichever runbook is no longer true.
