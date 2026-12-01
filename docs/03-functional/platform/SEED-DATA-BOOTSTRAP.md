# Seed data bootstrap — running order

What to run, in what order, and which values you supply, to take a freshly
migrated Druthion One database to a state where a system administrator can sign
in and MFIN works.

**Nothing here has been run against a real database.** Every file was executed
and re-executed against a scratch PostgreSQL 16 built from the repository's own
column evidence.

---

## 1. The order

```
0  schema migration                         (already done — this doc starts after it)
1  supabase/seeds/001_platform_reference_seed.sql     countries, states, cities
2  supabase/seeds/002_rbac_seed.sql                   privileges, ADMIN
3  supabase/seeds/003_application_registry_seed.sql   ROOT + MFIN + Administration's 18 interfaces
3b supabase/seeds/002_rbac_seed.sql   ← again          FINADMIN (needs MFIN to exist)
4  supabase/seeds/004_organization_bootstrap.sql      the first tenant        ⟨optional — see §3⟩
5  scripts/foundation/bootstrap-sysadmin.mjs          the auth account         ⟨NOT SQL⟩
6  supabase/seeds/005_sysadmin_grants.sql             re-assert grants         ⟨repair, not create⟩
7  supabase/seeds/006_mfin_foundation_seed.sql        currency, legal entity, calendar, year, periods, book
8  fn_mfin_provision_simple_consulting(…)             COA, accounts, terms…    ⟨NOT SQL — see §5⟩
9  supabase/seeds/007_mfin_seed_verify.sql            read-only PASS/FAIL
```

### ⚠️ Step 3b is not a typo

`FINADMIN` carries `role.application_id`, and `20260911133000_register_mfin_parties.sql`
resolves it by joining on that column. The MFIN application row does not exist
until step 3, so 002 skips FINADMIN the first time and says so:

```
NOTICE:  No active application with code MFIN. Skipping FINADMIN — run
         003_application_registry_seed.sql, then re-run this file.
```

Running 002 again after 003 creates it. Both runs are idempotent, so this costs
nothing.

### ⚠️ And 002 must come before 003, not after

Inserting an `application_interface` fires
`fn_auto_provision_admin_for_interface`, which grants ADMIN `FULL_ACCESS` on the
new row. That trigger **returns quietly** when the ADMIN role or the
`FULL_ACCESS` privilege is missing. Register interfaces first and they are
created ungranted, permanently, with nothing in any log — and the first
administrator signs in to a sidebar missing those screens. 003's preflight
refuses to run for exactly this reason.

## 2. Values you supply

| Where | Value | Notes |
|---|---|---|
| 004, PART 1 | `v_organization_code` | Upper case. House convention is `<PREFIX><NNNNN>` (`docs/identity-access/SYSTEM-ACCOUNT-AND-ROLE-NAMING.md`). Never reused. |
| 004, PART 1 | `v_organization_name` | The legal or trading name. |
| 004, PART 1 | `v_country_code` / `v_state_code` / `v_city_code` | Defaults `US` / `AZ` / `PHX`. Codes, not ids. |
| 005, PART 1 | `v_email` | Leave the placeholder to re-assert every administrator — the usual intent. |
| 006, PART 1 | `v_organization_code` | The tenant from step 4. |
| 006, PART 1 | `v_admin_email` | **Its `auth_user_id` stamps `created_by` on every MFIN row.** Must be an active `app_user` with a linked auth identity, so step 5 comes first. |
| 006, PART 1 | `v_entity_code` / `v_entity_name` | The legal entity. |
| 006, PART 1 | `v_currency_code` / `v_currency_name` | Defaults `USD` / `US Dollar`. Three characters — the column is `character(3)`. |
| 006, PART 1 | `v_country_code` | Which country pack the provisioner seeds. `US` and `IN` are the two that exist. |
| 006, PART 1 | `v_year_start_month` / `v_year_start_day` | `1`/`1` is the calendar year; `4`/`1` an April–March year. |
| 006, PART 1 | `v_fiscal_year` | The first year to open. Twelve periods are generated across it. |
| Step 5, environment | `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `BOOTSTRAP_SETUP_TOKEN`, `BOOTSTRAP_SYSADMIN_EMAIL`, `BOOTSTRAP_SYSADMIN_PASSWORD`, `BOOTSTRAP_SYSADMIN_FIRST_NAME`, `BOOTSTRAP_SYSADMIN_LAST_NAME`, and either `BOOTSTRAP_ORGANIZATION_ID` or the five new-organization values | **Never committed.** The setup token must equal the secret set on the Supabase project. |

Each SQL file refuses to run while its settings are still placeholders, and the
guard is a **shape test** rather than a comparison with `<SET ME>` — so a
find-and-replace across the file does not accidentally satisfy it with the
placeholder itself.

## 3. Step 4 is optional

`fn_bootstrap_register_administrator` already creates the first organization when
you give it a code, a name and a country/state/city. So there are two entry
points to one path:

- **A.** Skip 004; pass `BOOTSTRAP_ORGANIZATION_CODE/_NAME/_COUNTRY_ID/_STATE_ID/_CITY_ID`
  to step 5.
- **B.** Run 004, then pass `BOOTSTRAP_ORGANIZATION_ID` to step 5.

⚠️ **Do not do both for the same tenant** — you get two organizations and the
administrator lands in the second.

## 4. Step 5 is not SQL, and must not become SQL

Nothing in this pack touches `auth.users`. Supabase owns it: it hashes
passwords, manages identities and issues refresh tokens. A row inserted by hand
produces an account that exists and can never sign in, with no error to read.

```bash
export SUPABASE_URL=https://<ref>.supabase.co
export SUPABASE_ANON_KEY=<public anon key>
export BOOTSTRAP_SETUP_TOKEN=<the secret set on the project>
export BOOTSTRAP_SYSADMIN_EMAIL=… BOOTSTRAP_SYSADMIN_PASSWORD=…
export BOOTSTRAP_SYSADMIN_FIRST_NAME=… BOOTSTRAP_SYSADMIN_LAST_NAME=…
export BOOTSTRAP_ORGANIZATION_ID=…
node scripts/foundation/bootstrap-sysadmin.mjs
```

That one call creates or finds `app_user`, links the organization, upserts
ADMIN's `FULL_ACCESS` grant on every active interface, inserts the per-interface
`user_role` assignments and stamps `installation_state` — under an advisory
lock, with resume support, deleting any auth account it created if the database
step then fails.

**Step 6 (`005_sysadmin_grants.sql`) does not repeat that.** It creates no
account, no user, no organization and no role. It re-asserts the two grant
statements afterwards, which matters because the bootstrap raises *'Setup has
already been completed.'* forever after its first success and can therefore never
repair anything again.

## 5. Step 8 is not SQL either

`fn_mfin_provision_simple_consulting` begins:

```sql
v_actor := auth.uid();
if v_actor is null then raise exception 'Not authenticated.' using errcode = '28000';
```

…then checks `fn_mfin_is_active_app_user()` and CREATE on five interfaces. A psql
session has no `auth.uid()`, so the call fails there **however privileged the
database role is**. Invoke it from a signed-in administrator session:

```js
await supabase.schema('druthion_test').rpc('fn_mfin_provision_simple_consulting', {
  p_legal_entity_id: '<the uuid 006 printed>',
  p_country_code: 'US',
})
```

⚠️ **Do not work around this with a service-role key or `set role`.** `auth.uid()`
reads a JWT claim, not a database role. Forcing it would write a fabricated
identity into `created_by` on 62 accounts — the exact failure
`20260923100000_mfin_oob_foundation.sql` rejected when it refused to seed with
*"whichever app_user happens to sort first"*.

It is safe to call twice: every insert inside is guarded per row, and an existing
chart is adopted rather than modified — which is what makes a half-finished first
run completable.

## 6. What each file seeds

| File | Category | Rows |
|---|---|---|
| 001 | A — global | 2 countries (US, IN), 2 states (AZ, TG), 6 cities (Phoenix, Tempe, Scottsdale, Mesa, Chandler, Hyderabad) |
| 002 | A — global | 5 privileges (FULL_ACCESS, CREATE, READ, UPDATE, DELETE); ADMIN; FINADMIN on the second pass |
| 003 | A — global | `ROOT` and `MFIN` application rows, the `ADMIN` module, 18 Administration interfaces |
| 004 | B — tenant | 1 organization |
| 005 | C — sysadmin | no rows created; grants and assignments re-asserted |
| 006 | B — tenant | 1 currency, 1 legal entity, 1 fiscal calendar, 1 fiscal year, 12 accounting periods, 1 accounting book |
| 007 | — | nothing; read-only |

**Category D — demo data (customers, vendors, projects, invoices, payments) is
not in this pack and must not be.** A tenant seeded with invented invoices has
financial records nobody can delete: no gateway in this repository exposes a
delete, and `e2e/mfin/support/config.ts` documents that as the shape of the
product.

### What 003 does NOT seed, on purpose

MFIN's modules and interfaces. They are registered by migrations that already
exist — `20260911100000`, `20260911133000`, `20260912100000`, `20260915100000`,
`20260916110000`, `20260920100000`, `20260925100000` — each resolving conflicts
and refusing ambiguity as it goes. Re-stating them in a seed would be a second
source of truth for the same registry, and the two would drift the first time
somebody added a screen.

Likewise Workforce Ops: `20260916142000` registers it. 003 only **looks**, and
warns if the application at `/wfo` carries a code other than `WFO` — because
`wfo-navigation.service.ts:4` matches that literal and an unmatched code renders
an empty product with no error. The fix is
`20260926110000_reconcile_workforce_application_identity.sql`.

## 7. Idempotency

Every file is safe to run again. Business keys used:

| Table | Key |
|---|---|
| country | `country_code` |
| state | (`country_id`, `state_code`) — codes are not globally unique; `TN` is Tennessee *and* Tamil Nadu |
| city | (`state_id`, `city_code`) |
| privilege / role | `privilege_code` / `role_code` |
| application | `application_code` |
| application_module | (`application_id`, `module_code`) |
| application_interface | (`application_id`, `interface_code`) |
| organization | `organization_code` |
| currency | `currency_code` |
| legal_entity | (`organization_id`, `legal_entity_code`) |
| fiscal_calendar | (`legal_entity_id`, `calendar_code`) |
| fiscal_year | (`fiscal_calendar_id`, `start_date`) |
| accounting_period | (`fiscal_year_id`, `period_number`) |
| accounting_book | (`legal_entity_id`, `book_code`) |

`ON CONFLICT` is used in exactly one place — `role_interface_privilege`, which
has a real unique constraint on (`role_id`, `interface_id`, `privilege_id`) —
and it is `DO UPDATE`, not `DO NOTHING`, because a stale `DENY` or inactive row
under that key is precisely what needs repairing. Everywhere else is
`INSERT … SELECT … WHERE NOT EXISTS`.

⚠️ **`user_role` has no unique constraint**, by design — 20260909020000's header
records it. `ON CONFLICT` there fails with *"no unique or exclusion constraint
matching"*, so the anti-join idiom is not a stylistic choice.

## 8. Every file preflights its own column list

Each seed begins by comparing the columns it supplies against the target table's
NOT NULL columns that have no default, and **stops before writing anything** if
the database wants something it does not provide:

```
ERROR:  This database requires column(s) this seed does not supply:
        legal_entity.registration_number (text). … Nothing was changed.
```

⚠️ The test is `column_default is null AND is_identity = 'NO'`, not
`is_nullable = 'NO'` alone — a serial primary key is NOT NULL with a `nextval`
default, and testing nullability by itself would report every primary key as
missing and make the preflight noise people learn to skip.

This matters because the repository does not contain the definitions of most of
these tables (`druthion_test_schema.sql` is 0 bytes — see
`docs/platform/FOUNDATION-ISSUES.md` B1/B2). Every column list here is taken from a
statement the application already executes successfully against the live
database, and the preflight is what checks that inheritance rather than trusting
it.

## 9. Verification

```bash
psql "$DATABASE_URL" -f supabase/seeds/007_mfin_seed_verify.sql
```

Read-only. One line per check, `PASS` / `FAIL` / `INFO`, with `FAIL` at the start
of a line — the same contract `supabase/probes/foundation_verify.sql` uses, so a
runner can grep both the same way.

The MFIN expectations are read from `fn_mfin_oob_*_spec()` **in the same
database** rather than typed in. A hardcoded `62` would pass even if the spec and
the data were both wrong in the same way.

⚠️ **Nine `mfin-oob` checks FAIL until step 8 has run, and that is correct.**
006 creates the prerequisites; the chart of accounts comes from the provisioner,
which is a separate session-bound step. A green section 6 with a red section 7
means exactly "the SQL is done, now sign in and call the RPC".
