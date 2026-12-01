# N-LICENSE — License capacity and entitlement setup

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-LICENSE` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S1 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s1/platform/n-license` → `integration/pi1-s1` |
| Integration gates | G2 |
| Epic · theme | Organization, licensing & accounting setup · Sign up to setup |
| Execution order · wave | 30 · S1.06 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-REG` | Register supported operations and seeded grants | DTS-DEV-Platform | S1 | same squad |
| `STRY0020067` | Organization creation and setup entry points | DTS-DEV-Platform | S1 | same squad |

## Description and scope

As a Platform operator, I want license capacity and entitlement setup, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.

DEPENDENCIES: N-REG;STRY0020067
THEME: Sign up to setup | EPIC: Organization, licensing & accounting setup | FLOW: 1 | SPRINT: 1
TASKS: N-LICENSE-T01 — Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity and entitlement setup
N-LICENSE-T02 — Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement setup
N-LICENSE-T03 — identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and entitlement setup
N-LICENSE-T04 — Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitlement setup
N-LICENSE-T05 — Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity and entitlement setup

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s1/platform/n-license → integration/pi1-s1
READ: V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.

V4.1 ACCEPTANCE — Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Handoff / completion boundary

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Architecture reference

V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.

## Learning references

https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html

## Claude implementation prompt

Implement N-LICENSE — License capacity and entitlement setup only after dependencies pass. Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. Acceptance: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-REG;STRY0020067. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance. and https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s1/platform/n-license → integration/pi1-s1
Prerequisites: N-REG;STRY0020067
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-LICENSE-T01` | Spike | Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity and entitlement setup | N-REG;STRY0020067 |
| `N-LICENSE-T02` | Development | Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement setup | N-LICENSE-T01 |
| `N-LICENSE-T03` | Development | identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and entitlement setup | N-LICENSE-T02 |
| `N-LICENSE-T04` | Test | Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitlement setup | N-LICENSE-T03 |
| `N-LICENSE-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity and entitlement setup | N-LICENSE-T04 |

### N-LICENSE-T01 — Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity 

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity and entitlement setup
STORY: License capacity and entitlement setup
SCOPE: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: N-REG;STRY0020067
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
PLANNED PREDECESSOR: N-REG;STRY0020067

REVISED STORY GATES: N-REG;STRY0020067
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity and entitlement setup; applicable cases: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-LICENSE-T01 / Inventory exact existing implementation and approve design for License capacity and entitlement setup: License capacity and entitlement setup. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. For this task, demonstrate: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-license; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-license → integration/pi1-s1. Story prerequisites: N-REG;STRY0020067.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-LICENSE-T02 — Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement set

**Implementation instructions.** OUTCOME: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement setup
STORY: License capacity and entitlement setup
SCOPE: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-REG;STRY0020067
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
PLANNED PREDECESSOR: N-LICENSE-T01

REVISED STORY GATES: N-REG;STRY0020067
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement setup; applicable cases: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-LICENSE-T02 / Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable): License capacity and entitlement setup. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. For this task, demonstrate: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-license; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-license → integration/pi1-s1. Story prerequisites: N-REG;STRY0020067.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-LICENSE-T03 — identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and en

**Implementation instructions.** OUTCOME: identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and entitlement setup
STORY: License capacity and entitlement setup
SCOPE: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-REG;STRY0020067
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
PLANNED PREDECESSOR: N-LICENSE-T02

REVISED STORY GATES: N-REG;STRY0020067
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and entitlement setup; applicable cases: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-LICENSE-T03 / identical features, user seat count rules and atomic allocation, entitlement separate from role: License capacity and entitlement setup. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. For this task, demonstrate: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-license; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-license → integration/pi1-s1. Story prerequisites: N-REG;STRY0020067.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-LICENSE-T04 — Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitle

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitlement setup
STORY: License capacity and entitlement setup
SCOPE: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: N-REG;STRY0020067
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
PLANNED PREDECESSOR: N-LICENSE-T03

REVISED STORY GATES: N-REG;STRY0020067
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitlement setup; applicable cases: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-LICENSE-T04 / Run the positive, boundary and denied scenarios for License capacity and entitlement setup: License capacity and entitlement setup. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. For this task, demonstrate: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-license; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-license → integration/pi1-s1. Story prerequisites: N-REG;STRY0020067.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-LICENSE-T05 — Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity 

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity and entitlement setup
STORY: License capacity and entitlement setup
SCOPE: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: N-REG;STRY0020067
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
PLANNED PREDECESSOR: N-LICENSE-T04

REVISED STORY GATES: N-REG;STRY0020067
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity and entitlement setup; applicable cases: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-LICENSE-T05 / Record evidence, operational handoff and reviewer sign-off for License capacity and entitlement setup: License capacity and entitlement setup. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Implement Brass 1–100, Gold 101–500, Platinum 501+ (unlimited policy configurable); identical features, user seat count rules and atomic allocation, entitlement separate from role. For this task, demonstrate: Boundary 100/101/500/501 tests; concurrent seat allocation cannot exceed cap; expiry policy approved, no unauthorized access; downgrade review.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R42 — Concurrency, transaction boundary and retry behavior for ledger/idempotency.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://www.postgresql.org/docs/current/transaction-iso.html
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-license; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-license → integration/pi1-s1. Story prerequisites: N-REG;STRY0020067.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
