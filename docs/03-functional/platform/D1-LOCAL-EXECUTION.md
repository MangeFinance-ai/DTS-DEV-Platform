# Developer 1 local execution record

This record separates work that was safely verifiable from the checkout from work that requires
the disposable Supabase project required by the Developer 1 handoff. It is **not** evidence of a
deployment, SMTP delivery, or an authenticated RLS test.

## Evidence captured locally

- Branch at start: `Sai`; working tree was clean.
- The frontend routes platform objects through the `admin` schema in `src/lib/db.ts`.
- The checked-in historical D1 onboarding and activation migrations still contain
  `druthion_test` definitions, while the current frontend calls `admin` RPCs. They cannot be
  used as a substitute for a current remote function definition.
- The local Supabase CLI is installed but not linked. `supabase migration list` reports
  `LegacyProjectNotLinkedError`.
- TypeScript passes with `npx tsc -b`. Vite/Vitest cannot start in the current environment because
  it is Node `16.20.2`; installed Vite requires Node `20.19+` or `22.12+` and fails before tests
  load with `crypto.getRandomValues is not a function`.

## Completed locally

### D1-11 — safe frontend identity errors

`src/lib/identity-error.ts` now provides the shared browser-facing error boundary for signup,
onboarding, activation, App User form operations, and user-creation request RPCs. It maps
missing-RPC, duplicate, authorization, validation, and invitation-delivery failures to stable
safe messages. Unknown provider messages are not rendered. A correlation id is shown only when a
server supplied a conservative identifier; the browser never invents an untraceable reference.

Unit coverage in `src/lib/identity-error.test.ts` covers those mappings and rejection of malformed
correlation identifiers. Existing request and signup/onboarding tests were updated to assert the
safe public outcome rather than database text.

The D2 secure audit/error adapter is still required to persist sanitized diagnostics and issue
correlation ids. This checkout-only change cannot create that server-side record.

## Deferred by required remote evidence

| Stories | Why local source is insufficient |
| --- | --- |
| D1-01, D1-05 | Verified Auth callback, durable idempotency, live `user_code` constraints, and the canonical D2 tenant/owner transaction must be inspected in the remote catalog. |
| D1-02–D1-04, D1-08, D1-10 | The current direct-create/request code has legacy scalar assignments and browser/table write paths. Replacing them requires exact D2 operation-specific scope and role/entitlement signatures, plus authenticated RLS tests. |
| D1-06–D1-07 | Auth email-change, invitation, redirect, expiry, SMTP, and controlled-mailbox behavior are project configuration and cannot be verified from code alone. |
| D1-09 | Membership/context correctness depends on live `user_organization`, `user_context`, scope helpers, and stale-session behavior. |
| D1-12 | D2 owns the secure append/read audit adapter. No browser-side substitute is safe. |
| D1-VAL | Its 36 cases explicitly require real personas, authenticated API/RPC calls, migrations, and a controlled inbox. |

## D2 dependency contract to verify after linking

The repository registry names the following candidate `admin` RPCs, but names are not a contract
until their remote signatures, privileges, bodies, and denial behavior are captured:

- `fn_provider_create_organization` and `fn_create_descendant_organization`
- `fn_authorized_organizations`
- `fn_save_organization_application`
- `fn_complete_organization_onboarding`
- `fn_switch_organization` and `fn_switch_application`

The Developer 2 handoff additionally requires one operation-specific authority contract for
ordinary-user creation, designated-owner management, review, assignment, and membership; an
effective entitlement/allowed-descendant-allocation contract; scoped role validation; and a
trusted audit/error append contract. No client-supplied user id may establish authority.

## Next safe gate

Link a disposable test project, run `supabase migration list --linked`, capture the catalog and
the exact D2 contracts above, then generate new forward-only migrations and matching rollbacks.
Do not replay the historical `druthion_test` migrations or use `supabase db reset --linked`.
