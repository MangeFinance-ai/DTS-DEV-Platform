# Integrations

Administration Hub → **Integrations** lets an organization connect its own accounts at Google,
Outlook (Microsoft 365), Stripe, Twilio and Mapbox. An organization administrator connects, re-tests and disconnects them for their
own organization; the system administrator can do it for any organization.

Nothing in the platform *uses* a connection yet. The features that will — maps and address search
on Locations (Mapbox), payments against MFIN invoices (Stripe), Workspace and Outlook mail/calendar
features (Google, Microsoft), SMS and voice (Twilio) — come
next, and each adds its own read path when it is built.

## How it fits together

```
Browser (features/integrations)
  list  ──dbRpc──────────────►  admin.fn_integration_list        READ on INTEGRATIONS; never a secret
  connect / test / disconnect / start Google or Outlook
        ──functions.invoke──►  manage-integration (Edge Function)
                                 1. caller verified on their own token, password-change guard
                                 2. fn_has_interface_privilege_in_org(org, INTEGRATIONS, UPDATE|DELETE)
                                 3. the provider is asked whether the credential works
                                 4. service role stores it: key → Supabase Vault, facts → config
Google / Microsoft consent ──redirect──►  integration-oauth-callback (Edge Function, no JWT)
                                 single-use state + PKCE → refresh token → Vault → back to the app
                                 (which provider comes from the stored state, never the request)
```

| Provider | What is entered | Where it is kept | How it is checked |
|---|---|---|---|
| Google | Nothing: the administrator signs in at Google | Refresh token in Vault | Refreshing an access token |
| Outlook | Nothing: the administrator signs in at Microsoft | Refresh token in Vault, **replaced after every re-test** (Microsoft rotates them) | Refreshing an access token |
| Stripe | A secret (`sk_`) or, preferably, restricted (`rk_`) key | Key in Vault, last four characters shown | `GET /v1/account` |
| Twilio | Account SID, optional API Key SID (recommended), and the API key secret or Auth Token | Secret in Vault; SIDs in settings | `GET /2010-04-01/Accounts/{sid}.json` |
| Mapbox | A **public** token (`pk.`) | In the connection's settings (it is meant for browsers) | Mapbox's token API |

Google asks only for `openid email profile`; Microsoft for `openid email profile offline_access
User.Read`. Calendar, Drive or Mail scopes are added by the feature that needs them, and the
administrator reconnects to approve them.

## Rules that keep it safe

- **No secret ever reaches a browser.** Keys and refresh tokens are encrypted in Supabase Vault.
  The only function a signed-in user can call returns the last four characters at most.
- **Only the service role writes or decrypts.** Every function that stores, decrypts or removes a
  connection is executable by `service_role` alone, and the Edge Function calls them only after
  checking the caller's privilege in that organization. Both tables have Row Level Security on and
  no client grants.
- **A credential is stored only if the provider accepted it.** If the provider cannot be reached,
  nothing changes.
- **Removing a connection removes its secret**, through a trigger, whether by disconnecting,
  deleting the organization or running the rollback.
- **Disconnecting Stripe, Twilio, Mapbox or Outlook does not revoke at the provider.** The page says
  so and where to do it. Google's access is revoked automatically. Microsoft offers no per-app
  revoke (its `revokeSignInSessions` would sign the person out of everything, so it is never called).
- **Microsoft refresh tokens rotate.** A token that is never refreshed dies 90 days after issue;
  each re-test stores the new one through `admin.fn_integration_rotate_secret` (admin_04).

## Turning it on

**Status (18 Nov 2026), production (DruthionOne):** steps 1–3 are done — admin_03, its grants and
admin_04 applied; screen is interface 187; both Edge Functions deployed (`manage-integration` with
JWT verification, the callback without); `INTEGRATIONS_ALLOWED_ORIGINS` =
`http://localhost:5173,http://localhost:5174` (add the production app origin when it exists).
Stripe, Twilio and Mapbox work now. **Step 4 is not done:** Google and Outlook answer "sign-in is
not set up" until their OAuth client secrets are set.

1. **Database.** Run `supabase/ats-adoption/admin_03_integrations_VERIFY.sql` (query 1 must show
   Vault installed), then apply `admin_03_integrations_PROPOSED.sql`. It creates the tables, the
   functions and the `INTEGRATIONS` screen. Rollback:
   `supabase/ats-adoption/rollbacks/admin_03_integrations_PROPOSED_rollback.sql`.
   Then apply `admin_04_integrations_outlook_twilio_PROPOSED.sql` (adds OUTLOOK and TWILIO and the
   rotate function). Its rollback refuses while any Outlook or Twilio connection exists.
   ⚠️ On any database with migration `20261031100000_org_admin_full_access` (production has it), the
   trigger `trg_org_admin_access_on_interface` grants ORG_ADMIN full access to the new screen the
   moment it is registered. Organization administrators see Integrations, and can connect Stripe,
   from step 1 on. The file's postcheck accepts exactly those automatic rows and nothing else.
2. **Grants.** Review and apply `admin_03_integrations_grants_REVIEW.sql` (ORG_ADMIN: CREATE, READ,
   UPDATE, DELETE; ADMIN: FULL_ACCESS). Where the automatic rule exists this mainly adds ADMIN;
   without it, nobody sees the menu entry until this step.
3. **Edge Functions.**
   ```sh
   supabase functions deploy manage-integration --project-ref <ref>
   supabase functions deploy integration-oauth-callback --project-ref <ref> --no-verify-jwt
   supabase secrets set --project-ref <ref> INTEGRATIONS_ALLOWED_ORIGINS=https://app.example.com,http://localhost:5174
   ```
   `--no-verify-jwt` is required on the callback: the provider's redirect carries no Supabase
   token. The single-use `state` authorizes it instead. `manage-integration` keeps JWT verification
   on: it is only called with a signed-in user's token, and also checks the caller itself.
4. **Google and Microsoft OAuth clients (each optional until someone connects it).** Both use the
   same redirect URI: `https://<ref>.supabase.co/functions/v1/integration-oauth-callback`.
   - *Google:* Google Cloud Console → APIs & Services → Credentials → Create OAuth client ID, type
     *Web application*, add that redirect URI. (Configure the OAuth consent screen first.)
   - *Microsoft:* Microsoft Entra admin center → App registrations → New registration. Supported
     account types: *Accounts in any organizational directory and personal Microsoft accounts*
     (matches the default tenant `common`). Redirect URI: platform *Web*, the URI above. Then
     Certificates & secrets → New client secret (note its expiry date and rotate before it).
     API permissions: Microsoft Graph delegated `User.Read`, `offline_access`, `openid`, `email`,
     `profile` (the defaults plus `offline_access`).
   ```sh
   supabase secrets set --project-ref <ref> GOOGLE_OAUTH_CLIENT_ID=… GOOGLE_OAUTH_CLIENT_SECRET=…
   supabase secrets set --project-ref <ref> MICROSOFT_OAUTH_CLIENT_ID=… MICROSOFT_OAUTH_CLIENT_SECRET=…
   # optional: restrict who can sign in — organizations | consumers | <tenant id or domain>
   supabase secrets set --project-ref <ref> MICROSOFT_OAUTH_TENANT=organizations
   ```
   Without them, the key-based providers work and "Connect with Google / Microsoft" explains that
   sign-in is not set up.

## Files

| Part | Files |
|---|---|
| Database | `supabase/ats-adoption/admin_03_integrations_{PROPOSED,VERIFY,grants_REVIEW}.sql`, `admin_04_integrations_outlook_twilio_PROPOSED.sql`, rollbacks in `rollbacks/`, test (both files, plus the production auto-grant trigger) in `tests/admin_03_integrations_pglite.mjs` |
| Edge Functions | `supabase/functions/manage-integration/`, `supabase/functions/integration-oauth-callback/`, shared provider logic in `supabase/functions/_shared/integrations.ts` |
| Screen | `src/features/integrations/` (catalog, service, page, connect dialog); menu entry in `src/lib/admin-interfaces.ts`; route in `src/App.tsx` |

## Adding a provider

1. Add it to the `provider_code` CHECK constraint in a new migration.
2. Add its check to `_shared/integrations.ts` and its `connect` / `test` branches to
   `manage-integration`.
3. Add it to `INTEGRATION_CATALOG` and to `describeConnection` in
   `src/features/integrations/integration-catalog.ts`.
