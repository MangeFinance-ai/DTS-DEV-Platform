# N-SEED — COA, accounting books, calendars and seed packs

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-SEED` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S2 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s2/platform/n-seed` → `integration/pi1-s2` |
| Integration gates | G2 |
| Epic · theme | Organization, licensing & accounting setup · Sign up to setup |
| Execution order · wave | 60 · S2.05 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-SCOPE` | Assignment-bound entity scope and policy resolver | DTS-DEV-Platform | S1 | same squad |
| `STRY0020068` | Books setup guide and country tax configuration | DTS-DEV-Platform | S1 | same squad |
| `STRY0020067-S2` | Organization creation and setup entry points — Sprint 2 integration & evidence | DTS-DEV-Platform | S2 | same squad |
| `STRY0020068-S2` | Books setup guide and country tax configuration — Sprint 2 integration & evidence | DTS-DEV-Platform | S2 | same squad |

## Description and scope

As a Controller, I want coa, accounting books, calendars and seed packs, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.

DEPENDENCIES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
THEME: Sign up to setup | EPIC: Organization, licensing & accounting setup | FLOW: 1 | SPRINT: 2
TASKS: N-SEED-T01 — Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and see...
N-SEED-T02 — Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holida...
N-SEED-T03 — Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed packs: COA, accounting books, calen...
N-SEED-T04 — Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs
N-SEED-T05 — Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and see...

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s2/platform/n-seed → integration/pi1-s2
READ: V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

## Acceptance criteria

Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.

V4.1 ACCEPTANCE — Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

## Handoff / completion boundary

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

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

Implement N-SEED — COA, accounting books, calendars and seed packs only after dependencies pass. Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. Acceptance: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance. and https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s2/platform/n-seed → integration/pi1-s2
Prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Acceptance: Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-SEED-T01` | Spike | Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and see... | N-SCOPE;STRY0020067-S2;STRY0020068;STRY0020068-S2 |
| `N-SEED-T02` | Development | Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holida... | N-SEED-T01 |
| `N-SEED-T03` | Development | Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed packs: COA, accounting books, calen... | N-SEED-T02 |
| `N-SEED-T04` | Test | Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs | N-SEED-T03 |
| `N-SEED-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and see... | N-SEED-T04 |

### N-SEED-T01 — Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, acc

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs
STORY: COA, accounting books, calendars and seed packs
SCOPE: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: STRY0020068;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
PLANNED PREDECESSOR: STRY0020068;N-SCOPE

REVISED STORY GATES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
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
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Done when.** Evidence for Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs; applicable cases: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Claude prompt.** Claude Code — N-SEED-T01 / Inventory exact existing implementation and approve design for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. For this task, demonstrate: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-seed; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-seed → integration/pi1-s2. Story prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

### N-SEED-T02 — Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fis

**Implementation instructions.** OUTCOME: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules: COA, accounting books, calendars and seed packs
STORY: COA, accounting books, calendars and seed packs
SCOPE: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020068;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
PLANNED PREDECESSOR: N-SEED-T01

REVISED STORY GATES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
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
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Done when.** Evidence for Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules: COA, accounting books, calendars and seed packs; applicable cases: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Claude prompt.** Claude Code — N-SEED-T02 / Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules: COA, accounting books, calendars and seed packs. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. For this task, demonstrate: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-seed; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-seed → integration/pi1-s2. Story prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

### N-SEED-T03 — Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed pac

**Implementation instructions.** OUTCOME: Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs
STORY: COA, accounting books, calendars and seed packs
SCOPE: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020068;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
PLANNED PREDECESSOR: N-SEED-T02

REVISED STORY GATES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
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
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Done when.** Evidence for Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs; applicable cases: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Claude prompt.** Claude Code — N-SEED-T03 / Wire the authorized workflow, operator controls and exception handling for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. For this task, demonstrate: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-seed; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-seed → integration/pi1-s2. Story prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

### N-SEED-T04 — Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting boo

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs
STORY: COA, accounting books, calendars and seed packs
SCOPE: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: STRY0020068;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
PLANNED PREDECESSOR: N-SEED-T03

REVISED STORY GATES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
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
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs; applicable cases: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Claude prompt.** Claude Code — N-SEED-T04 / Run the positive, boundary and denied scenarios for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. For this task, demonstrate: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s2/platform/n-seed; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-seed → integration/pi1-s2. Story prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

### N-SEED-T05 — Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, acc

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs
STORY: COA, accounting books, calendars and seed packs
SCOPE: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: STRY0020068;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
PLANNED PREDECESSOR: N-SEED-T04

REVISED STORY GATES: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2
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
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs; applicable cases: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.

**Claude prompt.** Claude Code — N-SEED-T05 / Record evidence, operational handoff and reviewer sign-off for COA, accounting books, calendars and seed packs: COA, accounting books, calendars and seed packs. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Reuse mfin legal_entity and provisioning functions. Seed approved industry COA, books, currencies, numbering, terms, fiscal periods, departments, holidays/pay calendars and tax placeholders. US/India distinct default currency and fiscal rules. For this task, demonstrate: Rerun same seed yields no duplicates or overwritten custom accounts; no overlapping periods; US/India seeds approved; control accounts and ledger mapping complete.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Seed Configuration; Target Tables/Columns; Country Compliance.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R07 — Setup sequence, COA, tax, opening balances and bank mapping.
R08 — Migration date, customer/vendor balances, inventory and control-account reconciliation.
R01 — Local rebuild from migrations, isolated credentials, staging promotion; do not reset remote.
https://www.zoho.com/practice/kb/accountant/set-up-accounts-taxes-opening-balances-banking.html
https://www.zoho.com/us/books/help/settings/opening-balances.html
https://supabase.com/docs/guides/deployment/managing-environments
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/platform/n-seed; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/platform/n-seed → integration/pi1-s2. Story prerequisites: N-SCOPE;STRY0020068;STRY0020067-S2;STRY0020068-S2.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Ledger owns COA/books/periods; Books owns finance setup, People owns workforce calendars, Payroll owns pay groups. Use provisioning commands and per-owner idempotency keys.
Task-specific evidence for the following parent acceptance (where applicable): Two synthetic US/India entities seed successfully; retry leaves one record per business key; no service writes another service’s tables.
