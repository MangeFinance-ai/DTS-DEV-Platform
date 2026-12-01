# N-OPEN — Opening balances and migration imports

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-OPEN` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S2 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s2/platform/n-open` → `integration/pi1-s2` |
| Integration gates | G2 |
| Epic · theme | Organization, licensing & accounting setup · Sign up to setup |
| Execution order · wave | 65 · S2.07 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `STRY0020042` | AR-01 shared contact model — database validation | DTS-DEV-Books | S1 | ↗ other squad: use its contract/mock |
| `N-SEED` | COA, accounting books, calendars and seed packs | DTS-DEV-Platform | S2 | same squad |
| `N-GL` | Shared accounting engine and posting integrity | DTS-DEV-Books | S2 | ↗ other squad: use its contract/mock |

## Description and scope

As a Accountant, I want opening balances and migration imports, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.

DEPENDENCIES: STRY0020042;N-SEED;N-GL
THEME: Sign up to setup | EPIC: Organization, licensing & accounting setup | FLOW: 1 | SPRINT: 2
TASKS: N-OPEN-T01 — Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances and migration imports
N-OPEN-T02 — Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconcili...
N-OPEN-T03 — Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Opening balances and migration imports
N-OPEN-T04 — Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migration imports
N-OPEN-T05 — Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances and migration imports

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s2/platform/n-open → integration/pi1-s2
READ: V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.

V4.1 ACCEPTANCE — Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Handoff / completion boundary

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Architecture reference

V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

## Learning references

https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments

## Claude implementation prompt

Implement N-OPEN — Opening balances and migration imports only after dependencies pass. Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. Acceptance: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: STRY0020042;N-SEED;N-GL. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance. and https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s2/platform/n-open → integration/pi1-s2
Prerequisites: STRY0020042;N-SEED;N-GL
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-OPEN-T01` | Spike | Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances and migration imports | N-GL;N-SEED;STRY0020042 |
| `N-OPEN-T02` | Development | Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconcili... | N-OPEN-T01 |
| `N-OPEN-T03` | Development | Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Opening balances and migration imports | N-OPEN-T02 |
| `N-OPEN-T04` | Test | Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migration imports | N-OPEN-T03 |
| `N-OPEN-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances and migration imports | N-OPEN-T04 |

### N-OPEN-T01 — Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances 

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances and migration imports
STORY: Opening balances and migration imports
SCOPE: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: N-SEED;STRY0020042
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
PLANNED PREDECESSOR: N-SEED;STRY0020042

REVISED STORY GATES: STRY0020042;N-SEED;N-GL
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
REFERENCE URLS:
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances and migration imports; applicable cases: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-OPEN-T01 / Inventory exact existing implementation and approve design for Opening balances and migration imports: Opening balances and migration imports. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. For this task, demonstrate: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-open; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-open → integration/pi1-s2. Story prerequisites: STRY0020042;N-SEED;N-GL.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-OPEN-T02 — Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate 

**Implementation instructions.** OUTCOME: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply: Opening balances and migration imports
STORY: Opening balances and migration imports
SCOPE: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-SEED;STRY0020042
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
PLANNED PREDECESSOR: N-OPEN-T01

REVISED STORY GATES: STRY0020042;N-SEED;N-GL
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
REFERENCE URLS:
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply: Opening balances and migration imports; applicable cases: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-OPEN-T02 / Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply: Opening balances and migration imports. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. For this task, demonstrate: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-open; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-open → integration/pi1-s2. Story prerequisites: STRY0020042;N-SEED;N-GL.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-OPEN-T03 — Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Openi

**Implementation instructions.** OUTCOME: Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Opening balances and migration imports
STORY: Opening balances and migration imports
SCOPE: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-SEED;STRY0020042
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
PLANNED PREDECESSOR: N-OPEN-T02

REVISED STORY GATES: STRY0020042;N-SEED;N-GL
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
REFERENCE URLS:
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Opening balances and migration imports; applicable cases: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-OPEN-T03 / Wire the authorized workflow, operator controls and exception handling for Opening balances and migration imports: Opening balances and migration imports. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. For this task, demonstrate: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-open; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-open → integration/pi1-s2. Story prerequisites: STRY0020042;N-SEED;N-GL.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-OPEN-T04 — Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migrati

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migration imports
STORY: Opening balances and migration imports
SCOPE: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: N-SEED;STRY0020042
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
PLANNED PREDECESSOR: N-OPEN-T03

REVISED STORY GATES: STRY0020042;N-SEED;N-GL
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migration imports; applicable cases: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-OPEN-T04 / Run the positive, boundary and denied scenarios for Opening balances and migration imports: Opening balances and migration imports. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. For this task, demonstrate: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-open; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-open → integration/pi1-s2. Story prerequisites: STRY0020042;N-SEED;N-GL.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-OPEN-T05 — Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances 

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances and migration imports
STORY: Opening balances and migration imports
SCOPE: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: N-SEED;STRY0020042
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
PLANNED PREDECESSOR: N-OPEN-T04

REVISED STORY GATES: STRY0020042;N-SEED;N-GL
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
REFERENCE URLS:
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances and migration imports; applicable cases: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-OPEN-T05 / Record evidence, operational handoff and reviewer sign-off for Opening balances and migration imports: Opening balances and migration imports. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Map customer/vendor/project/COA, open AR/AP, bank, opening trial balance and payroll YTD. Staging validation, duplicate keys, balanced control reconciliation, review and atomic apply. For this task, demonstrate: Reimport idempotent; unbalanced batch rejected; control account equals subledger; row-level errors downloadable with scope; rollback rehearsal.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-open; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-open → integration/pi1-s2. Story prerequisites: STRY0020042;N-SEED;N-GL.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
