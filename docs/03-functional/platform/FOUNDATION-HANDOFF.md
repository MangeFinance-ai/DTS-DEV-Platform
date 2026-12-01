# Foundation handoff — STAGE FOUNDATION-1

**Nothing was committed, nothing was pushed, nothing was deployed, and no live
database was contacted.** Every migration in this stage is written and **not
applied**.

---

## 1. Branch and commit baseline

| | |
|---|---|
| Repository | `C:\Users\ychet\Desktop\MFIN\DruthionOne\DruthionOne` |
| Branch | `feature/mfin-go-live-finance` |
| HEAD | `39ea8c7` — *feat(mfin): complete chart of accounts frontend semantics* |
| Working tree at start | the uncommitted IMPORT-1 stage (15 files) |
| Working tree now | IMPORT-1 **plus** FOUNDATION-1, all uncommitted |

FOUNDATION-1 touched none of IMPORT-1's files except by running its tests.

## 2. Target schema architecture

```
auth      Supabase-managed authentication            (not ours)
admin     platform administration, security, and reference data 2+ products read
mfin      finance-domain canonical data + the fn_mfin_* contract functions
wforce    workforce-domain canonical data
```

Rules, in full, in `docs/platform/FOUNDATION-DOMAIN-SCHEMA.md`: object ownership,
cross-schema FK and function rules (always fully qualified), naming, the
privilege model, API exposure, and what a future product's migration must do.

Two decisions worth repeating here:

- **Geography is `admin`; currency and code lists are `mfin`.** Not by category —
  by reader count, evidenced per table. `country`/`state`/`city` are read by
  Administration *and* MFIN. `currency`/`code_list`/`code_value` are global rows
  whose RLS policies are named `mfin_*` and were written by the MFIN master-data
  contract, and no second product reads them. A blanket "reference data is
  platform data" rule would have orphaned six policies.
- **Database ownership is not the application SYSADMIN.** Schemas and tables stay
  owned by the migration role. A signed-in end user must never own a table: an
  owner is exempt from that table's RLS unless `force row level security` is
  set, so making the sysadmin a table owner would delete the tenant boundary for
  the one account that can see every tenant. The sysadmin's reach comes from RBAC
  rows and nothing else.

## 3. Objects moved

**None.** Deliberately. See §18 and `docs/platform/FOUNDATION-ISSUES.md` B1–B3.

`supabase/migrations/20260926100000_foundation_domain_schemas.sql` creates the
three schemas, grants them exactly as `druthion_test` is granted, and ends with
an assertion that **fails if any object is in them** — so a later edit that
slipped a move into this file cannot ship unnoticed.

## 4. Objects deliberately not moved

Everything: ~60 tables, 3 views and ~100 functions. The full inventory, with
target domain and move risk per object, is `docs/platform/FOUNDATION-DOMAIN-SCHEMA.md` §3.

Why, in one line each:

1. `druthion_test_schema.sql` is 0 bytes — the repository has no baseline.
2. ~45 RPCs and four tables exist live and in no file
   (`supabase/audits/organization_context_asbuilt_audit.sql`).
3. So the move cannot be **written** (dependents unknown) or **tested** (no
   second copy).
4. 77 pinned `search_path` clauses would each need rewriting, and a wrong pin
   fails at call time in production, not at deploy time.
5. PostgREST would not serve the result until a project setting changes.

**WForce is the one domain that could move on its own today** — eight tables,
created by migrations in this repository, with no cross-domain function
depending on them. Even that needs the PostgREST change first.

## 5. Foundation seed data

**None added, and that is an existing decision.**
`20260923100000_mfin_oob_foundation.sql` already refused to seed reference data,
because the draft it replaced used an unverified column list and a fabricated
`created_by`; global reference data is an operator procedure
(`supabase/RUNBOOK.md`). That reasoning has not changed.

What already seeds itself, and needed nothing new:

| Category | Where it comes from |
|---|---|
| Roles | live; `ADMIN` auto-provisions on every new interface (`fn_auto_provision_admin_for_interface`) |
| Privileges | live: `FULL_ACCESS`, `READ`, `CREATE`, `UPDATE`, `DELETE` |
| Applications | live: `ROOT`, `MFIN`, `WFO00001` → see §11 |
| Modules and interfaces | the 54 migrations. The registry **is** the seed |
| Organization | created by the bootstrap, chosen or entered by the installer |
| Geography | operator procedure |

`scripts/foundation/bootstrap-db.mjs` applies anything in `supabase/seed/` and
invents nothing.

## 6. Roles and privileges

Reconciled, not extended. The repository's vocabulary is `ADMIN`, `FINADMIN`
(and one reference to `SYSTEM_ADMINISTRATOR`, in
`20260925100000_register_mfin_import_interface.sql`), with privileges
`FULL_ACCESS`/`READ`/`CREATE`/`UPDATE`/`DELETE`.

**No `SYSADMIN` role was created.** The smallest consistent model is the one
already in place: **`ADMIN` with platform-wide grants**. `ADMIN` is already
auto-provisioned onto every interface as it is registered, which is exactly what
"system administrator" means here. A second synonymous role would be a second
set of grants to keep in step, and the brief says not to.

`foundation_verify.sql` accepts any of `ADMIN` / `SYSADMIN` /
`SYSTEM_ADMINISTRATOR` when checking that an administrator exists, so it reports
on a database that took a different path rather than failing it.

## 7. Sysadmin bootstrap

`scripts/foundation/bootstrap-sysadmin.mjs` — **a driver, not a second creation
path.** It calls the existing `bootstrap-administrator` Edge Function over HTTP
with the same two actions and the same payload the sign-up screen sends
(`BootstrapPage.tsx:136` and `:158`).

The existing function already does what is easy to get wrong: gated by
`BOOTSTRAP_SETUP_TOKEN` and **fails closed** without it; creates the Auth account
through the Admin API rather than inserting into `auth.users`; reuses an
already-registered account so a retry resumes; deletes an account it created if
the database step then fails; and holds the service-role key server-side, where
the script never sees it.

Credentials come from the environment. No password, token or key is printed on
any path. Exit 0 means created *or* already initialized — a re-run of a
deployment job is not a failure.

## 8. Organization bootstrap

**No placeholder organization was invented, and there is no `SYSTEM` default.**
The first organization is a real tenant: `app_user.organization_id` binds every
user to one and MFIN's write contracts derive the tenant from it, so a
manufactured organization would put the first administrator and everything they
create in a tenant nobody meant.

The installer picks an existing organization (`BOOTSTRAP_ORGANIZATION_ID`) or
supplies a real one (code, name, country, state, city). With neither, the script
refuses and lists the organizations that exist.

## 9. Application / interface bootstrap

Unchanged: interfaces are registered by migration, never by hand and never by
the frontend (CLAUDE.md rule 2). `mfin-navigation-registration.test.ts` already
enforces that every registered `component_key` resolves to a real component, and
IMPORT-1 strengthened it to read later registration migrations.

One defect found: `application_code` is load-bearing in the browser, and live
Workforce carries the wrong one. See §11.

## 10. MFIN status

**Unchanged and green.** No MFIN table, RPC, policy or screen was modified.

The 56 call-site edits are the `.schema('druthion_test')` → `dbFrom`/`dbRpc`
seam; the bytes on the wire are identical. The MFIN contract guards, the invoice
and settlement write-contract tests, the master-data gateway tests and the
chart-of-accounts tests all pass unchanged.

One source-text assertion was re-pinned, not weakened:
`go-live-finance.test.tsx` asserted that `useReferenceLabels` contains
`schema('druthion_test')`. The property — *this read goes through the RLS-scoped
schema and adds no client-side tenant filter* — is unchanged; the schema name
moved into `src/lib/db.ts`, so the test now asserts `dbFrom(` **and** the absence
of `.schema(`.

## 11. WForce status — WFO vs WFO00001, resolved by evidence

`wfo-navigation.service.ts:4` is `WFO_APPLICATION_CODE = 'WFO'`, used as
`applications.find(app => app.application_code === 'WFO')`, returning `[]` when
that finds nothing. `20260916150000`'s header records live as
`ROOT /admin, MFIN /mfin, **WFO00001** /wfo, DAI000001 /druthiai`.

So Workforce Ops is registered, granted and **invisible** — empty sidebar, no
error anywhere.

`20260926110000_reconcile_workforce_application_identity.sql` renames the code,
finding the row by **route** rather than by the literal `WFO00001`, keeping the
`application_id` every module, interface and grant already points at. It refuses
in the three ambiguous states. All six states were exercised against
PostgreSQL 16 before the file was written to the repository.

⚠️ **`20260916142000` must not be re-applied to a database holding `WFO00001`.**
Its `insert … where not exists (code = 'WFO')` would create a **second**
application at `/wfo`, which `20260916150000`'s unique active-route index then
refuses.

## 12. Supabase / PostgREST implications

| | |
|---|---|
| Exposed today | `public, druthion_test` (per `supabase/audits/stage2c/10_postgrest_exposure.sql`) |
| Needed before any move | add `admin`, `mfin`, `wforce`, then reload PostgREST |
| Where | Dashboard → Project Settings → API → Exposed schemas |
| Can a migration do it? | **No.** Project setting. |
| Symptom if forgotten | 404 from the API for a table that exists |

`foundation_verify.sql` reports this as **INFO**, never PASS/FAIL: the setting
may live somewhere a query cannot read, and "cannot tell" must not be reported as
"fine".

## 13. Docker — application image

`Dockerfile` is **unchanged**. Not rebuilt in this stage: the repository is on
the developer's machine and this environment cannot mount it into a Docker
build. Statically reviewed; `.dockerignore` is correct for it.

## 14. Docker — migration image

`Dockerfile.migrate` + `Dockerfile.migrate.dockerignore`. **Built and run end to
end.**

- `node:22-alpine` + `postgresql17-client` + `bash`. No `node_modules`, no
  `package.json`, no npm install: the orchestrator is dependency-free Node plus
  `psql`. **243 MB.**
- No secret in any layer. The only `ARG` is `GIT_COMMIT`.
- Runs as a non-root user.
- Entrypoint `scripts/foundation/run-migrations.sh`: database step always, the
  sysadmin step only when `BOOTSTRAP_SYSADMIN=1`.

Validated against a scratch PostgreSQL 16: baseline → 2 migrations → verify →
exit 0, and the sysadmin step against a stub of the Edge Function.

⚠️ **Requires BuildKit** — see `docs/platform/FOUNDATION-ISSUES.md` H3.

## 15. GCP execution

`docs/platform/GCP-FOUNDATION-DEPLOYMENT.md`: Artifact Registry, the build (with the
BuildKit requirement), Secret Manager entries, `gcloud run jobs create`
(`--max-retries=0`, deliberately), the ordinary execution, the one-time sysadmin
execution and how to strip its bindings afterwards, the four things the job
cannot do, the release order, and rollback.

**Nothing in it has been executed.** No GCP resource was created, changed or
contacted.

## 16. Tests

```
npx tsc -b        clean (exit 0)
npm test          87 files, 1882 tests, all passing   (was 86 / 1871)
npm run build     ✓ 2493 modules
npm run lint      0 errors, 30 warnings (all pre-existing)
git diff --check  clean
```

New: `src/lib/db-registry.test.ts`, 11 tests. Each of its four guards was
confirmed to **fail** when violated — a schema spelled at a call site, a table
removed from the registry, a `LookupField` prop naming an unregistered table (it
caught 8 real call sites), and the three domains diverging.

Two lint errors introduced by this stage were found and fixed:
`scripts/**` had no Node globals block, and five files kept a `supabase` import
the refactor had made unused.

## 17. Login verification

`e2e/foundation/` — a third Playwright project (`foundation-setup` +
`foundation`), 8 tests across 3 files: signs in as an administrator, asserts it
does not land in the launcher's "no application has been assigned" empty state,
that the session survives a reload, that the shell renders a non-empty sidebar,
and that Administration, MFIN and **Workforce** are each actually offered.

Read-only — no `_ALLOW_WRITES` gate, because there is nothing to gate. Skips with
a readable reason when credentials are absent.

**Not executed.** It needs a real administrator's credentials against a live
deployment, and this environment has no Playwright browser binary. It
typechecks, and `npx playwright test --list --project=foundation` collects all 8.

⚠️ **`02-application-identity.spec.ts` is expected to FAIL until
`20260926110000` is applied.** That is its job: a test that goes red because the
product is broken is working.

## 18. Unresolved blockers

| | |
|---|---|
| **B1** | The repository cannot build a database — `druthion_test_schema.sql` is 0 bytes |
| **B2** | ~45 RPCs and 4 tables exist live and in no file |
| **B3** | The domain-schema move therefore cannot be written or tested |
| **H2** | Two organization models live at once — **BLOCKED on Havi/Rao**, not on engineering |

B1 and B2 have one fix between them, and it is one command:
`scripts/foundation/capture-baseline.sh`.

## 19. Issue summary

3 BLOCKER, 4 HIGH, 5 MEDIUM, 3 LOW — `docs/platform/FOUNDATION-ISSUES.md`, each with its
evidence, demo impact, production impact and recommended fix. Five were fixed in
this stage (H3, H4, M2, L1, and H1's migration is written).

## 20. Exact next deployment step

**One command, by whoever holds the database credential:**

```bash
export DATABASE_URL='postgresql://…'     # the database that already works
scripts/foundation/capture-baseline.sh
```

Then read `druthion_test_schema.sql` — it will be the first time this schema has
existed as reviewable text — and commit it.

Everything else in this handoff is waiting on that file, and nothing else is
waiting on anything.

After it:

1. `DRY_RUN=1 scripts/foundation/bootstrap-db.mjs` against an **empty** Supabase
   project. Then for real. It must exit 0.
2. Apply `20260926110000` (Workforce identity) to the live database and confirm
   the Workforce sidebar fills.
3. Decide H2 — the organization identity model. Until then, keep the sysadmin
   demo single-organization, where the two models cannot disagree.
4. Then, and only then, write and test the domain-schema move against the
   reconstruction: `docs/platform/FOUNDATION-DOMAIN-SCHEMA.md` §6, in the order in §8.
