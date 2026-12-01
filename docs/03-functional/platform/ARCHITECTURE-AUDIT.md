# Architecture, Code Quality, Performance & Scalability Audit — Phase 1 (read-only)

| | |
|---|---|
| **Status** | Phase 1, read-only. **No code, schema or config was changed.** |
| **Date** | 2026-11-06 |
| **Branch** | `payroll-prototype` |
| **Method** | Static inspection of the repository plus one local `dist/` measurement. Nothing was run against the live database, a browser, or a profiler. |
| **Companion** | [`ARCHITECTURE.md`](../ARCHITECTURE.md) is the descriptive map. This file is the *critical* review. |

**Evidence labels used throughout:** **Verified** = read in source or measured
locally. **Inferred** = follows from verified facts but was not exercised.
**Not verified** = no evidence gathered; listed in § 9 as something needed.

---

## 0. Read this first: the premise of the brief does not match the repo

The audit brief was written for **Next.js**. This repository is **not** a
Next.js application.

| Brief assumes | Repository reality (Verified) |
|---|---|
| Next.js `app/` or `pages/` router | **Vite 7 + React 19 SPA.** `vite.config.ts` is three plugins; entry is `src/main.tsx`. No `next` dependency, no `next.config.*`. |
| SSR / RSC / ISR / streaming / Server Actions | **None exist.** Every screen is client-rendered. There are no `"use client"` directives because everything is a client component. |
| Next.js Route Handlers as a BFF | **None.** The UI talks to Supabase directly, plus 5 Edge Functions. |
| Hydration, SSR cache leakage between requests | **Not applicable.** No server renders React. |

Consequences for the audit:

- **Phase 4 (rendering strategy) is largely moot.** The honest question is not
  "which Next.js rendering mode per route" but "should this app move to Next.js
  at all". Evidence says **no**: every route sits behind sign-in, all data is
  tenant-private (nothing to SEO, nothing safely cacheable on a shared edge), and
  the product is a dense back-office tool. SSR would add operational surface
  without a verified benefit. Revisit only if a public, indexable surface is
  confirmed (§ 9, item 1).
- **Phase 5 (BFF) maps onto what already exists:** Supabase (PostgREST + RLS)
  is the data API, and Supabase **Edge Functions are the de facto BFF** for
  privileged operations.
- The brief also says "do not assume React Query / Redux exist". Verified:
  **none of them is used**, although TanStack packages are declared in
  `package.json` (§ 5).

---

## 1. Executive assessment (Deliverable A)

**Maturity.** A disciplined, unusually well-documented codebase with strong
guard-rails: strict TypeScript, ~220 test files, lint + test + build in CI,
forward-only migrations with rollbacks, a single schema registry (`src/lib/db.ts`),
fail-closed registries instead of dynamic imports, and "errors are surfaced, not
swallowed" enforced in tests. Its main weaknesses are **size concentration**
(MFIN is ~65% of the code), **a few very large files**, **no server-state
cache**, **dependency hygiene**, and **security properties that live in the
database and could not be verified from the repo alone**.

**Top risks (ranked):**

1. **RLS coverage is not demonstrable from the repo** (P0 until verified live —
   § 4.2).
2. **Large single-purpose-violating files** concentrate change risk in finance
   code (§ 3).
3. **`xlsx@0.18.5`** is the last npm-published community release and has
   publicly known advisories; it parses user-supplied files (Inferred — confirm
   with `npm audit`, § 6).
4. **No e2e in CI** although Playwright is configured; tenant-switch and
   permission behaviour is therefore not regression-gated (Verified: CI runs
   lint → test → build only).
5. **Unused dependencies** (≈ 45 packages) inflate install, audit and
   supply-chain surface (§ 6).

**Top simplification opportunities:**
- Remove unused dependencies and the unreferenced `src/integrations/supabase/`
  folder.
- Split the 3–4 largest MFIN modules along their existing seams (§ 3).
- Replace 25 ad-hoc `window.confirm` call sites with one confirm component
  (also an accessibility fix).
- Make the 15 repeated `popstate` subscriptions one `usePathname()` hook.

**State management.** Keep what you have. Do **not** add Redux, MobX or
Zustand: there is no verified shared client state that Context + local state
fails to serve. The one real gap is **server-state caching/dedup**; if profiling
shows repeated fetches hurting, adopt TanStack Query (already installed) — see § 2.

**Rendering.** Stay a Vite SPA. Add product-level `lazy()` code splitting
(§ 7) — the measurable win available today.

**BFF.** Not needed as a new tier. Keep Edge Functions for privileged work; do
not build a separately deployed BFF (§ 5.2).

**Microservices.** There are none. This is a **modular monolith on one Supabase
database with schema-per-domain** (`admin`, `mfin`, `wfo`). That is the right
shape for the evidence; do not extract services (§ 4.1).

---

## 2. Answers to the 12 questions

| # | Question | Answer (evidence) |
|---|---|---|
| 1 | Existing architecture | SPA (Vite/React 19/TS strict) → `supabase-js` → Postgres with 3 schemas; 12 Edge Functions (5 invoked by UI). Deployed as a container image built in GitHub Actions and pushed to GCP Artifact Registry (`.github/workflows/cicd.yaml`). Runtime target (Cloud Run vs GKE): **Not verified** here — see `docs/platform/GCP-GKE-CICD.md`. |
| 2 | Largest DRY/SOLID violations | § 3. Biggest: 1,000+-line MFIN screens and gateways mixing UI/data/validation; 25× `window.confirm`; 15× `popstate` subscription; ~12+ component/page files referencing Supabase outside `services/`. |
| 3 | What can be simplified | § 3 table. |
| 4 | State patterns now | 4 Context providers + page-local state. Counts (Verified): `useState` 867, `useEffect` 272, `useMemo` 138, `useCallback` 63, `useReducer` 0, `useContext` 9. No store, no query cache. URL = product/page. |
| 5 | Best state combination | Context for auth/theme/impersonation (keep) + local state/`useReducer` for forms + URL params for filters + **optionally** TanStack Query for server state. Not Redux/MobX/Zustand. Details § 2.1. |
| 6 | Excess client rendering / rerenders | Everything is client-rendered by design. Rerender hot spots are **Inferred only** (e.g. `AuthContext` publishes one 542-line value to all consumers); no profiling exists. |
| 7 | Next.js BFF? | No. Edge Functions already cover the privileged path. § 5. |
| 8 | Real services/modules/schemas | Modules in one deployment; schemas `admin` (32 listed tables), `mfin` (42), `wfo` (49) in `src/lib/db.ts`; 256 migrations (~90,900 SQL lines). No microservices. § 4.1. |
| 9 | Boundaries vs domains | Schema-per-domain aligns with product-per-domain. Cross-domain coupling goes through `admin` (orgs, roles, grants) — expected for a platform. Cross-schema FK/read inventory: **Not verified.** |
| 10 | Packages | § 6. |
| 11 | Highest-risk problems | § 1 list; RLS verification first. |
| 12 | Roadmap | § 8. |

### 2.1 State classification (Deliverable C)

| State | Today (Verified) | Category | Verdict |
|---|---|---|---|
| Modal/tab/drawer flags | `useState` per component | Local UI | Keep. |
| Selected product / page | URL pathname | URL | Keep. Make a shared `usePathname()` (§ 3). |
| Table filters / search | Mostly local state; MFIN has its own `FilterProvider` | URL candidate | Move to URL params **only** where deep-linking/sharing is wanted. Not blanket. |
| Lists, entities, reports | `useEffect` + `useState` in each page; hooks like `useReport`, `useMfinList` | Server state | Fine now. **Candidate for TanStack Query** if duplicate fetches are measured. |
| Session, grants, privilege map, org/app context | `AuthContext` | Auth + tenant | Keep. Consider splitting into identity vs. org-context contexts if profiling shows rerender cost. |
| Active organization | `AuthContext.activeOrganizationId`, referenced in 59 non-test files | Tenant | Keep server-validated. If a query cache is introduced, **every key must include user id + org id** and the cache must be cleared on switch/sign-out. |
| Theme | `ThemeProvider` + `localStorage` | Theme | Keep. |
| Impersonation | `sessionStorage`, contained in `AuthProvider` | Auth | Keep (the containment is a strength). |
| Persistent prefs | `localStorage` keys: theme, dark variant, sidebar-collapsed | Preferences | Keep. Per-viewer only, as documented. |
| Forms | hand-rolled controls + `useUnsavedChangesGuard` | Form | Keep; RHF/zod are installed but unused — adopt only if form code is measurably duplicated. |
| Workflow state (draft→approved, payroll runs, journals, period close) | Persisted in DB; UI reflects it | Workflow | Correct approach. **Backend enforcement of transitions: Not verified** (§ 4.3). |

**Option comparison (condensed):**

| Option | Fit here | Verdict |
|---|---|---|
| Context + `useReducer` | Already the pattern | **Keep** |
| TanStack Query | Solves cache/dedup/invalidation; installed, unused | **Adopt conditionally** |
| Zustand / Redux Toolkit / MobX | Solve shared *client* state; none verified to exist | **Reject** (no problem to solve) |
| Next.js data fetching | N/A | **N/A** |
| XState | Only if multi-step frontend flows prove tangled | **Defer** |

---

## 3. File-level code quality audit (Deliverable B — evidence so far)

> Scope note: this table reports what static size/grep evidence supports. A
> true SOLID review needs reading each file; the items marked ⏭ are queued for
> Phase 2 and are *not* concluded here.

| File / Module | Evidence | Principle | Sev. | Recommended direction |
|---|---|---|---|---|
| `src/features/mfin/services/mfin-contracts.ts` | 1,660 lines | SRP | P2 | Split by domain (invoices, parties, ledger, payroll…) along existing type groupings; keep one barrel re-export so imports don't change. |
| `src/features/mfin/services/mfin-master-data.gateway.ts` | 1,621 lines | SRP | P2 | Split per entity group; ⏭ check for repeated query/transform shape worth one helper. |
| `src/features/mfin/screens/PartyScreen.tsx` | 1,158 lines | SRP | P2 | ⏭ Separate list, form and data hook. |
| `src/features/mfin/screens/ChartOfAccountsScreen.tsx`, `MasterDataScreen.tsx`, `InvoiceFormModal.tsx`, `MoneyWorkspace.tsx`, `BankReconciliationScreen.tsx`, `FiscalPeriodsScreen.tsx` | 760–960 lines each | SRP | P2 | Same: extract data hook + presentational parts. Characterise with tests first. |
| `src/features/mfin/vendor/**` (`workspace.tsx` 1,203, `filter-state.tsx` 1,027, `list-engine.tsx` 865) | Large, but **port-identical by policy** | — | **Do not touch** | Excluded by `CLAUDE.md` rule 1 / `docs/mfin/MFIN-PORT.md`. Not a finding. |
| `window.confirm(...)` in 25 non-test files | e.g. `StateListPage.tsx` | DRY / a11y | P2 | One `useConfirm()` / `ConfirmDialog`. Blocking native dialogs are inaccessible and untestable-by-style. |
| `popstate` subscription in 15 non-test files | `AuthGate`, `AdminRoutes`, `MfinLayout`… | DRY | P3 | `ARCHITECTURE.md` § 2 says the repetition is deliberate. A single `usePathname()` hook is still a smaller, safer shape; low risk, do it. |
| Supabase referenced from component/page files (≥ 12 matches, e.g. `OrganizationForm.tsx`, `RoleForm.tsx`, `ApplicationGrantMatrix.tsx`, `ActivationPage.tsx`, `AdminImportPage.tsx`) | grep for `supabase\|db(` outside `services/` and `vendor/` | DIP; violates the repo's own rule "components never query directly" | P2 | ⏭ **Each match must be read** — some may be imports for auth only or comments. Move genuine queries into the feature's service. |
| `src/features/auth/context/AuthContext.tsx` | 542 lines, ≥ 10 state slices in one provider | SRP / ISP | P2 (Inferred) | Only split if profiling shows rerender cost; the cohesion (one place for session truth) is also a feature. |
| `src/integrations/supabase/{auth-middleware,client.server,client,previewAuthStorage,types}.ts` | Imports `@tanstack/react-start`; nothing in `src/` imports it | Dead code | P2 | Delete after confirming no build config references it. |
| `useReducer` count 0, `useState` 867 | Complex forms/wizards on many `useState` | Simplicity | P3 | ⏭ Candidate: wizards (`OrganizationOnboardingWizard`, employee provisioning) → `useReducer`. |

**Legitimate duplication (do not "fix"):** the entity list/form pages across
Administration look alike but diverge in fields and privileges; a mega-generic
CRUD component would be the over-abstraction the brief warns against. Share only
`DataTable`, `FormPage`, `Field`, `LookupField` (already shared).

**Refactoring examples (Deliverable F):** at least five concrete
before/after examples are **deferred to Phase 2** because they need file-by-file
reading; inventing them now would violate the brief's "do not invent existing
code" rule. The five lowest-risk candidates are: `useConfirm`, `usePathname`,
split `mfin-contracts.ts`, one `useReducer` wizard conversion, remove
`src/integrations/supabase/`.

---

## 4. Architecture, tenancy and workflow

### 4.1 Current architecture (Verified unless labelled)

```mermaid
flowchart TD
    subgraph SPA["Vite + React 19 SPA (all client-rendered)"]
        APP["App.tsx<br/>Theme→Impersonation→Auth→OrgTheme→AuthGate"]
        APP --> ADM["Administration<br/>~25 feature folders"]
        APP --> MF["MFIN<br/>~93k LOC (vendor port + native)"]
        APP --> WF["WFO<br/>~18k LOC"]
        ADM & MF & WF --> SVC["services / gateways"]
        SVC --> DBREG["src/lib/db.ts<br/>domain → schema registry"]
    end
    DBREG --> JS["supabase-js (anon key + user JWT)"]
    JS --> PGR["PostgREST / RPC"]
    PGR --> PG[("One Postgres database<br/>schemas: admin · mfin · wfo")]
    SVC -->|"functions.invoke"| EF["Edge Functions (12; 5 called by UI)<br/>service-role, server-side"]
    EF --> PG
    EF --> AUD[("app_audit — server-written only")]
    JS --> AUTHS["Supabase Auth"]
    JS --> STO["Storage"]
    GHA["GitHub Actions: lint → test → build"] --> IMG["Docker image → GCP Artifact Registry"]
```

**Domain / service inventory (Deliverable table from § 6.1 of the brief):**

| Domain | Actual implementation | Schema / tables | Deployment | Owner |
|---|---|---|---|---|
| Identity & RBAC | `admin` schema + `AuthContext`; Edge Functions for provisioning | `admin` (32 tables listed in `db.ts`) | Same SPA + Supabase | Not verified |
| Workforce | `src/features/wfo`, `wfo` schema | `wfo` (49 tables listed) | Same | Not verified |
| Payroll | Spans `mfin` (runs, UI at `/mfin/payroll/*`) and `wfo` (setup, statutory, payslips) | both | Same | Not verified |
| Invoicing, Vendors/Parties, Accounting, Tax | `src/features/mfin`, `mfin` schema | `mfin` (42 tables listed) | Same | Not verified |
| AI apps / integrations | `src/features/mfin/ai/` exists; scope **Not verified** | Not verified | Not verified | Not verified |

**Verdict:** *Modular monolith, schema-per-domain.* Not microservices.
Extraction is **not justified** by any verified evidence (no independent scaling
need, no independent team ownership, no separate deploy). Payroll straddling
`mfin` and `wfo` is the one boundary worth a deliberate decision (ADR-5).

### 4.2 Multi-tenant security

```mermaid
sequenceDiagram
    actor U as User
    participant UI as SPA (AuthContext)
    participant API as supabase-js / PostgREST
    participant DB as Postgres (RLS + access fns)
    U->>UI: switch to Organization B
    UI->>API: set active org / context (server call)
    API->>DB: validate membership (user_organization)
    DB-->>UI: effective grants for org B
    UI->>UI: reload privilege map, navigation
    Note over UI: no cache layer → org A data not retained by a cache<br/>(page-local state must be unmounted/refetched — Inferred)
    U->>API: tamper: request org A id while in org B
    API->>DB: query
    DB-->>API: RLS / effective-privilege function decides (NOT VERIFIED here)
```

What is **Verified** from the repo:
- The frontend states it is a courtesy, not the boundary (`App.tsx` comments:
  RLS via `admin.fn_effective_interface_privileges` refuses protected queries
  for ineffective organizations).
- `activeOrganizationId` is server-context-backed; org switching clears the
  active application and shows `ApplicationRequiredScreen` rather than reusing
  the previous page's state.
- Audit tables are written server-side only.
- A migration exists named `…wfo_active_organization_rls.sql`.

What is **Not verified** and therefore **P0 until proven**:
- **That every table in `ADMIN_TABLES` / `MFIN_TABLES` / `WFORCE_TABLES` has RLS
  enabled and a correct tenant-scoped policy.** A repo grep finds `CREATE
  POLICY` in only a handful of migration files (≈ 5, ≈ 14 statements), against
  123 tables listed in the registry. That is consistent with policies being
  created through helper functions or dynamic SQL, **or** with gaps. The repo
  cannot say which. Verify read-only against the live database
  (`pg_policies`, `pg_class.relrowsecurity`), per the standing rule that
  read-only live checks are permitted but not changes (§ 9, item 2).
- Edge Function authorisation (JWT check + org membership) for each of the 5
  UI-invoked and 7 other functions.
- Exports, uploads, and storage-bucket policies respecting tenant scope.
- Behaviour of the 10 "critical validation scenarios" in the brief — none is
  covered by CI e2e today.

### 4.3 Workflow integrity (Not verified)

Payroll runs, journal posting, period close and employee lifecycle persist
state in the database (correct). Whether **illegal transitions are rejected by
the database/RPC** (as opposed to by a disabled button) was not checked. Method
for Phase 2: for each workflow list states, transitions, actor privilege, RPC
that performs the change, constraint/trigger that rejects an illegal jump,
idempotency key, and audit row. Existing Phase-1 backend rehearsal docs
(`supabase/REHEARSAL-BACKEND-PHASE-1.md`) are the starting evidence.

---

## 5. State, API and BFF verdicts

### 5.1 Current frontend data flow

```mermaid
flowchart LR
    PAGE["Page / Screen<br/>useState + useEffect"] --> HOOK["hooks e.g. useReport,<br/>useMfinList, useMfinData()"]
    HOOK --> SVC["service / gateway<br/>(throws on failure)"]
    SVC --> DB["db.ts"]
    DB --> SB[("Supabase")]
    PAGE -. "no shared cache:<br/>every mount refetches" .-> SB
    CTX["AuthContext: grants, org, privileges"] --> PAGE
```

### 5.2 BFF decision

| Option | Verdict |
|---|---|
| A — UI calls Supabase directly | **Current. Adequate**: RLS is the enforcement point and the typed client is centralised in `db.ts` + services. |
| B — Integrated BFF (route handlers) | **N/A** (no Next.js). Edge Functions already fill this role for privileged, multi-step, or secret-bearing work. |
| C — Separately deployed BFF | **Not justified** (no verified aggregation pain, no second client such as mobile). |
| D — Gateway + BFF + services | **Not justified.** |

Triggers that would change this: a native/mobile client needing different DTOs;
a screen verified (HAR) to make > N sequential calls; a third-party
integration needing secrets or webhooks; independent team ownership of a
domain. None is evidenced today.

### 5.3 API contracts

`src/integrations/supabase/types.ts` exists (generated `Database` type) but is
**unreferenced**; `db.ts` uses a literal-union schema type instead. Whether
service return types are generated or hand-written per service: **Not
verified** (⏭ Phase 2 sample). `supabase gen types` wired into the build would
be the lowest-effort contract guard (§ 6).

---

## 6. Packages (Deliverable E)

**Retain (verified in use):** `react`, `react-dom`, `@supabase/supabase-js`,
`lucide-react`, `apexcharts`, `d3`, `@react-pdf/renderer`, `xlsx` (see below),
`tailwindcss` + `@tailwindcss/vite` (MFIN only), `vite`, `vitest`,
`@testing-library/*`, `@playwright/test`, `typescript`, `eslint` stack.

**Remove (declared, **no imports in `src/`**; confirm with a build):**
all 27 `@radix-ui/*`, `react-hook-form`, `zod`, `@hookform/resolvers`,
`recharts`, `sonner`, `cmdk`, `date-fns`, `react-day-picker`, `vaul`,
`embla-carousel-react`, `class-variance-authority`, `react-resizable-panels`,
`input-otp`, `tw-animate-css`, `@tanstack/react-router`,
`@tanstack/react-start`, `@tanstack/router-plugin`, `@lovable.dev/mcp-js`,
`vite-tsconfig-paths`, `clsx` (verify each — `tw-animate-css`, `clsx` and
`vite-tsconfig-paths` may be referenced from CSS/config rather than TS).
`@tanstack/react-query`: **keep installed only if you adopt it** (§ 2.1);
otherwise remove.

**Upgrade / replace:**
- `xlsx@0.18.5` — stale on npm, known advisories (Inferred from public
  record; **run `npm audit`** to confirm). It parses user-supplied files. Options:
  vendor SheetJS's maintained build, or restrict to CSV for untrusted imports.
  Needs a decision on import formats (§ 9).
- `lucide-react@^0.468` is far behind current; low risk, low priority.

**New packages worth considering (each only if its trigger fires):**

| Package | Trigger | Not recommended when |
|---|---|---|
| TanStack Query | HAR shows duplicate/waterfall fetches or stale-list complaints | Pages are already one fetch each |
| Sentry (or equivalent) | No production error telemetry exists (**Not verified**) | Already have one |
| `supabase gen types` (not a package) | Hand-written row types drift from schema | Types already generated |
| Storybook | A design-system team forms | Today |
| TanStack Table / Virtual | A list is measured > ~1–2k rows rendered | Lists are paginated |

**Not recommended:** Redux Toolkit, MobX, Zustand, XState (no verified need);
Radix/shadcn migration (rewrites working hand-built UI for no measured gain);
Next.js (§ 0).

---

## 7. Performance (measured vs unmeasured)

**Measured locally (Verified, `npm run build` output in `dist/`):**

| Metric | Value |
|---|---|
| Main JS chunk (all 3 products) | 2.95 MB raw / **776 KB gzip** |
| `react-pdf` chunk (lazy) | 1.24 MB / 453 KB gzip |
| PDF fonts (lazy) | ~0.83 MB each (~0.4 MB gzip) |
| CSS | 279 KB / 48 KB gzip |
| `dist/` total | 5.9 MB |
| Build gate | `tsc -b && vite build` |

**Unmeasured (no tooling run — do not trust any figure for these):** LCP, INP,
CLS, route-navigation latency, API p50/p95, requests per page, React commit
times, query execution times, build duration.

**Evidence-backed opportunities:**

1. **Product-level code splitting.** `React.lazy` around `MfinRoutes` /
   `WfoRoutes` / `AdminRoutes` in `ProductRoutes`. MFIN alone is ~65% of the
   code, and an Administration-only user pays for it today. This does not
   conflict with `CLAUDE.md` rule 5, because the split is on fixed imports, not
   on database values. Expected benefit: large reduction in first-load JS for
   non-MFIN users; **verify with a before/after build report**.
2. **Rerender work only after profiling.** 138 `useMemo` and 63 `useCallback`
   already exist; adding more without a profile is the anti-pattern the brief
   warns about.
3. **Request deduplication** only if a HAR shows duplicate fetches (TanStack
   Query is the tool; § 2.1).
4. **Database:** index/query review requires `pg_stat_statements` and
   `EXPLAIN` against production-shaped data. **Not verified**; do not add
   indexes from the repo alone.

---

## 8. Roadmap (Deliverable G / § 14)

### Stage 1 — Stabilize (P0/P1)
| Story | Objective | Acceptance |
|---|---|---|
| **S1.1 Verify RLS coverage (read-only)** | Prove every table in the 3 registries has RLS + tenant-scoped policy | Report of `relrowsecurity` + policies per table; gaps listed as new-migration stories; **no live change** |
| **S1.2 Edge Function authz review** | Each of 12 functions validates JWT, caller privilege and org membership | Table: function × check × evidence |
| **S1.3 Tenant-isolation test suite** | Automate brief's 10 scenarios in the scratch project | Playwright/SQL suite green in scratch; added to CI once stable |
| **S1.4 `npm audit` + xlsx decision** | Close known advisories | Audit output reviewed; decision recorded |
| **S1.5 Workflow-transition audit** | Prove illegal transitions are rejected server-side | Per-workflow matrix (§ 4.3) |

### Stage 2 — Simplify (P2)
Delete unused dependencies and `src/integrations/supabase/`; `useConfirm`
replacing 25 `window.confirm`s; `usePathname()` replacing 15 listeners; move
genuine component-level queries into services; split `mfin-contracts.ts` and
`mfin-master-data.gateway.ts` behind barrels. Each with a characterisation test
first.

### Stage 3 — Standardize
Add e2e (at least the tenant-switch and permission scenarios) to CI; generate
Supabase types in CI; decide TanStack Query (ADR-1); document the service
contract (typed result, thrown error, retry semantics).

### Stage 4 — Optimize
Product-level `lazy()`; profile top 5 screens; HAR the top 5 screens; act only
on measured findings.

### Stage 5 — Scale (only on trigger)
Gateway/BFF, service extraction, events — see triggers in § 5.2 and ADR-3/ADR-5.
Currently: **none triggered.**

---

## 9. Items needed to complete the audit

These are the inputs the audit cannot produce from the repository alone. Ordered
by how much they unblock.

| # | Item needed | Why | Who / gate |
|---|---|---|---|
| 1 | **Confirmation that the target is Vite/React, not a Next.js migration** — and whether any **public, SEO-relevant** page is planned | Decides whether Phase 4 (SSR/RSC) is dropped or designed | Product/tech owner |
| 2 | **Approval for read-only queries on the live database**: `pg_policies`, `pg_class.relrowsecurity`, `pg_proc` grants, `pg_indexes`, `pg_stat_statements`, table row counts. (DruthionOne only; never SSN; no writes.) | RLS coverage, index review, workflow constraints — the P0 questions | Owner approval, per standing rule |
| 3 | **A scratch Supabase project** with 2 organizations and users of differing roles (employee, manager, HR, finance, org-admin, platform-admin, multi-org user) | Run the 10 tenant-isolation scenarios and workflow tests safely | Approval to create/seed (scratch tooling exists in `supabase/scratch/`) |
| 4 | **Deployed staging URL + test credentials** | Lighthouse (LCP/INP/CLS), React Profiler, HAR (requests/page, waterfalls), network throttling | Owner |
| 5 | **Output of `npm audit`, `npm outdated`**, and permission to run them | Advisory and upgrade list (§ 6) | Developer, no approval needed |
| 6 | **Production-shaped scale facts**: users, organizations, largest tables' row counts, peak concurrency, biggest report/export | Sizing, pagination, virtualisation, index decisions | Owner |
| 7 | **Confirmed future requirements** (mobile client? AI apps? external API consumers? new domains? multi-region?) | Separates current from speculative (brief § 13); only these can trigger BFF/service extraction | Product owner |
| 8 | **Other repositories / services in scope** — the brief mentions AI applications, integrations and separate schemas; `src/features/mfin/ai/` exists. Are there backend services outside this repo? | Complete the service inventory; today only Edge Functions are known | Owner |
| 9 | **Deployment facts**: Cloud Run vs GKE, environments, rollback method, secrets handling, who owns what | Deployment row of the discovery table and rollback plan | Platform owner |
| 10 | **Error/telemetry access** (logs, Sentry-like, Supabase logs, edge-function logs) | Real failure modes, slow endpoints, retry behaviour | Owner |
| 11 | **Team size and ownership map** (who owns Admin / MFIN / WFO / DB) | The "Owner" column and the feature-folder/ownership rules | Owner |
| 12 | **Import-format policy** (XLSX required from untrusted users, or CSV acceptable?) | Drives the `xlsx` decision | Product owner |
| 13 | **Approval gates per phase**: confirm Phase 1 read-only report is accepted before any refactor; separate approval for each of migration / scratch / deploy / commit / push | Standing rule; Stage 2+ change code | Owner |

---

## 10. Architecture Decision Records (Deliverable H — drafts)

| ADR | Decision | Status | Rationale |
|---|---|---|---|
| ADR-1 State management | Keep Context + local state. Adopt TanStack Query **only if** HAR/profiling shows a need; query keys must include user id + org id and clear on switch/sign-out. No Redux/MobX/Zustand. | Proposed | No verified shared-client-state or cache problem |
| ADR-2 Rendering | Stay Vite SPA; add product-level `lazy()` | Proposed | All routes private; SSR gives no verified benefit; bundle size is measurable |
| ADR-3 BFF | No new BFF tier; Edge Functions for privileged work | Proposed | Triggers in § 5.2 not met |
| ADR-4 API contract | Generate Supabase types in CI; typed service returns | Proposed | Low cost, catches schema drift |
| ADR-5 Domain ownership | Modular monolith, schema-per-domain; decide payroll ownership (`mfin` vs `wfo`) explicitly | Proposed | Payroll straddles two schemas |
| ADR-6 Microservices | Do not extract | Proposed | No independent scale/team/deploy need |
| ADR-7 Shared UI | Share only stable primitives; no mega-configurable CRUD | Proposed | Admin entity pages legitimately diverge |
| ADR-8 Dependencies | Remove unused packages; resolve `xlsx` | Proposed | Audit surface, supply-chain |

---

## 11. Verification plan (Deliverable I)

| Check | Command / method | Gate |
|---|---|---|
| Types + build | `npm run build` (`tsc -b && vite build`) | Every change |
| Lint | `npm run lint` | Every change |
| Unit/component | `npm test` (Vitest, ~220 test files) | Every change; record flaky/unexplained failures honestly |
| E2E | `npm run test:e2e` (needs a configured test Supabase project) | Add to CI in Stage 3 |
| Tenant isolation | Scratch project, 10 scenarios (§ 9 item 3) | Before any cache/state change |
| RLS coverage | Read-only catalog queries (§ 9 item 2) | Stage 1 |
| Bundle | `vite build` output before/after `lazy()` | Stage 4 |
| Runtime perf | Lighthouse + React Profiler + HAR on staging | Stage 4 |
| Rollback | Revert commit; migrations have rollbacks in `supabase/rollbacks/`; applied migrations are never edited | Always |

---

## 12. What this document deliberately does not claim

- No LCP/INP/CLS, API latency, render-time, query-time or build-time figure —
  none was measured.
- No statement that RLS is complete or incomplete — only that it is
  **unproven from the repo** and needs the live read-only check.
- No concluded SOLID verdict on individual large files — only size and grep
  evidence; reading them is Phase 2.
- No five-example refactoring catalogue — deferred rather than invented.
- No owner names or service ownership — not discoverable from the repo.
