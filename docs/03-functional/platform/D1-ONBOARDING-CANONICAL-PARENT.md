# D1 integration patch proposal — attach new customer organizations to the canonical hierarchy

**Owner: Developer 1.** This is a proposal, not a migration. Nothing in it has been applied, and the
D2 migration `20260927200800_canonical_tenant_creation_and_attachment.sql` deliberately does **not**
contain it — that migration hash-pins `admin.fn_complete_organization_onboarding` at `18af20d6fd92`
and refuses to commit if it has moved.

## The change, in full

One assignment replaces one INSERT inside `admin.fn_complete_organization_onboarding`. Everything
before it and everything after it stays exactly as it is.

**Today**

```sql
  select coalesce(max(display_order), 0) + 1 into v_display_order from admin.organization;

  insert into admin.organization (
    organization_code, organization_name, country_id, state_id, city_id,
    time_zone, currency_code, currency_symbol, display_order, status
  )
  values (
    upper(btrim(p_organization_code)), btrim(p_organization_name),
    p_country_id, p_state_id, p_city_id, nullif(btrim(coalesce(p_time_zone, '')), ''),
    nullif(btrim(coalesce(p_currency_code, '')), ''), nullif(btrim(coalesce(p_currency_symbol, '')), ''),
    v_display_order, true
  )
  returning organization_id into v_org_id;
```

**Proposed**

```sql
  -- The canonical tenant organization is created by the D2-owned primitive, which resolves the
  -- platform provider internally and writes parent_organization_id itself. Validation, code and
  -- name normalisation, the duplicate-code refusal and sibling ordering all move with it.
  v_org_id := admin.fn_create_tenant_organization(
                p_organization_code, p_organization_name, p_organization_type,
                p_country_id, p_state_id, p_city_id,
                p_time_zone, p_currency_code, p_currency_symbol);
```

`v_display_order` becomes unused and its `select` is deleted with the INSERT. No other local
variable, parameter, return value or downstream statement changes.

## Why this is safe to make as a one-liner

| concern | answer |
|---|---|
| **Atomicity** | A nested `SECURITY DEFINER` call runs in the *same* transaction. If membership, role or application provisioning fails afterwards, the organization row rolls back with the whole onboarding call, exactly as it does today. |
| **Privilege** | `fn_create_tenant_organization` is granted to nobody — not PUBLIC, anon, authenticated or service_role. It is callable here because EXECUTE is checked against the **definer** (`postgres`), not the session role. No grant changes, and `fn_provider_organization_id()` stays `postgres`-only. |
| **Behaviour** | The primitive reproduces onboarding's own semantics: `upper(btrim())` on the code, `btrim()` on the name, `nullif(btrim(coalesce(...,'')),'')` on time zone / currency, `status = true`, the same duplicate-code message, and `p_organization_type` accepted but not written (the column's CHECK permits one value, so its default applies). |
| **Error surface** | Message text for the duplicate-code case is unchanged, so the frontend's existing handling still matches. "Organization code is required", "Organization name is required" and "Country, state, and city are required" now come from the primitive instead of from onboarding's own guards — same wording, raised slightly earlier in the body. |
| **Ordering** | `display_order` becomes the next position among the **provider's children** instead of `max()` across the entire table, and is computed under a transaction-scoped advisory lock. Two simultaneous signups can no longer land on the same value — measured: without the lock, two concurrent creations both got `7`; with it, `5` and `6`. |

## One call-shape requirement

Call it as a scalar **assignment**, as above. Do not place it in a `WHERE` clause or any other
row-evaluated position:

```sql
-- WRONG — a VOLATILE function in a predicate is evaluated once per row of the table,
-- so the second evaluation fails with "Organization code X is already in use".
select ... from admin.organization where organization_id = admin.fn_create_tenant_organization(...);
```

This was hit while building the M-G test harness; it is a PostgreSQL evaluation rule, not a defect in
the primitive.

## What this fixes, and what it does not

Fixes: every organization created by self-service signup from that point on is a direct child of the
platform provider, so `fn_tenant_root_organization_id` resolves it and its whole subtree, and M-F's
rules apply to it normally.

Does **not** fix, and is out of scope for this patch:

- **Organizations already created as non-provider roots.** They are repaired one at a time by a
  confirmed Platform Administrator reparenting them under the provider — the attachment rule M-G adds
  to the hierarchy trigger. Live currently has zero of these.
- **The admin Organization Hub form**, which still permits a blank parent. That path is authorized by
  `fn_can_create_organization` (a NULL parent requires a confirmed administrator), so it is not a
  privilege hole, but it remains a second source of rootless organizations until a later slice closes
  INSERT.

## Sequencing and rollback interaction

1. D2's `20260927200800` lands first. It must, or this patch calls a function that does not exist.
2. This patch lands second.
3. From then on, **M-G's rollback refuses to run** while this patch is in place — guard R2 reads the
   catalog for consumers of `fn_create_tenant_organization` and stops with the offending routine
   named. To roll M-G back, revert this patch first. That ordering is enforced, not documented-and-hoped.

## Suggested filename

`supabase/migrations/20260927200900_onboarding_canonical_parent.sql` — a D1-authored migration
containing the single `create or replace function admin.fn_complete_organization_onboarding(...)`
with the body above, plus its own preflight pinning the pre-image at `18af20d6fd92` and the presence
of `admin.fn_create_tenant_organization` at `8f7848141f6e`.
