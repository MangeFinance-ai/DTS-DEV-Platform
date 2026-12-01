# N-DOC — Central documents and compliance catalog

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-DOC` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S2 · 5 (1 point = 6 hours) |
| Service · lane | documents · Documents |
| Branch → merge target | `feat/s2/documents/n-doc` → `integration/pi1-s2` |
| Integration gates | — |
| Epic · theme | Documents, privacy & compliance · Hire to onboard |
| Execution order · wave | 52 · S2.02 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `STRY0020036` | Protect employee personal data and export paths | DTS-DEV-People | S1 | ↗ other squad: use its contract/mock |
| `N-SCOPE` | Assignment-bound entity scope and policy resolver | DTS-DEV-Platform | S1 | same squad |
| `N-CICD` | Automated environment promotion pipeline | Core (master repo) | S2 | ↗ other squad: use its contract/mock |

## Description and scope

As a Document administrator, I want central documents and compliance catalog, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.

DEPENDENCIES: STRY0020036;N-SCOPE
THEME: Hire to onboard | EPIC: Documents, privacy & compliance | FLOW: 1/3 | SPRINT: 2
TASKS: N-DOC-T01 — Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documents and compliance catalog
N-DOC-T02 — Reuse document/folder/link metadata and storage: Central documents and compliance catalog
N-DOC-T03 — private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations: Central d...
N-DOC-T04 — Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and compliance catalog
N-DOC-T05 — Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documents and compliance catalog

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s2/people/n-doc → integration/pi1-s2
READ: V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.

V4.1 ACCEPTANCE — Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Handoff / completion boundary

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Architecture reference

V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.

## Learning references

https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs

## Claude implementation prompt

Implement N-DOC — Central documents and compliance catalog only after dependencies pass. Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. Acceptance: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: STRY0020036;N-SCOPE. Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables. and https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s2/documents/n-doc → integration/pi1-s2
Prerequisites: STRY0020036;N-SCOPE;N-CICD
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-DOC-T01` | Spike | Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documents and compliance catalog | N-SCOPE;STRY0020036 |
| `N-DOC-T02` | Development | Reuse document/folder/link metadata and storage: Central documents and compliance catalog | N-DOC-T01 |
| `N-DOC-T03` | Development | private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations: Central d... | N-DOC-T02 |
| `N-DOC-T04` | Test | Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and compliance catalog | N-DOC-T03 |
| `N-DOC-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documents and compliance catalog | N-DOC-T04 |

### N-DOC-T01 — Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documen

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documents and compliance catalog
STORY: Central documents and compliance catalog
SCOPE: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: STRY0020036;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
PLANNED PREDECESSOR: STRY0020036;N-SCOPE

REVISED STORY GATES: STRY0020036;N-SCOPE
HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documents and compliance catalog; applicable cases: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
Apply story integration scope: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.

**Cross-module handoff.** Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-DOC-T01 / Inventory exact existing implementation and approve design for Central documents and compliance catalog: Central documents and compliance catalog. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. For this task, demonstrate: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
Respect updated story dependencies and handoff: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/people/n-doc; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/documents/n-doc → integration/pi1-s2. Story prerequisites: STRY0020036;N-SCOPE;N-CICD.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-DOC-T02 — Reuse document/folder/link metadata and storage: Central documents and compliance catalog

**Implementation instructions.** OUTCOME: Reuse document/folder/link metadata and storage: Central documents and compliance catalog
STORY: Central documents and compliance catalog
SCOPE: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020036;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
PLANNED PREDECESSOR: N-DOC-T01

REVISED STORY GATES: STRY0020036;N-SCOPE
HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Reuse document/folder/link metadata and storage: Central documents and compliance catalog; applicable cases: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
Apply story integration scope: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.

**Cross-module handoff.** Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-DOC-T02 / Reuse document/folder/link metadata and storage: Central documents and compliance catalog. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. For this task, demonstrate: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
Respect updated story dependencies and handoff: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/people/n-doc; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/documents/n-doc → integration/pi1-s2. Story prerequisites: STRY0020036;N-SCOPE;N-CICD.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-DOC-T03 — private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS temp

**Implementation instructions.** OUTCOME: private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations: Central documents and compliance catalog
STORY: Central documents and compliance catalog
SCOPE: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020036;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
PLANNED PREDECESSOR: N-DOC-T02

REVISED STORY GATES: STRY0020036;N-SCOPE
HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations: Central documents and compliance catalog; applicable cases: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
Apply story integration scope: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.

**Cross-module handoff.** Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-DOC-T03 / private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations: Central documents and compliance catalog. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. For this task, demonstrate: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
Respect updated story dependencies and handoff: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/people/n-doc; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/documents/n-doc → integration/pi1-s2. Story prerequisites: STRY0020036;N-SCOPE;N-CICD.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-DOC-T04 — Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and comp

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and compliance catalog
STORY: Central documents and compliance catalog
SCOPE: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: STRY0020036;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
PLANNED PREDECESSOR: N-DOC-T03

REVISED STORY GATES: STRY0020036;N-SCOPE
HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and compliance catalog; applicable cases: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
Apply story integration scope: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.

**Cross-module handoff.** Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-DOC-T04 / Run the positive, boundary and denied scenarios for Central documents and compliance catalog: Central documents and compliance catalog. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. For this task, demonstrate: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R32 — Browser E2E, fixtures, trace artifacts and user journeys.
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://playwright.dev/docs/intro
Respect updated story dependencies and handoff: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/people/n-doc; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/documents/n-doc → integration/pi1-s2. Story prerequisites: STRY0020036;N-SCOPE;N-CICD.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-DOC-T05 — Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documen

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documents and compliance catalog
STORY: Central documents and compliance catalog
SCOPE: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: STRY0020036;N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
PLANNED PREDECESSOR: N-DOC-T04

REVISED STORY GATES: STRY0020036;N-SCOPE
HANDOFF: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documents and compliance catalog; applicable cases: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.
Apply story integration scope: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.

**Cross-module handoff.** Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Documents. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-DOC-T05 / Record evidence, operational handoff and reviewer sign-off for Central documents and compliance catalog: Central documents and compliance catalog. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Reuse document/folder/link metadata and storage; private upload/download, archive/restore, retention/legal hold, approved sharing scope expiry; employee/finance/ATS templates and obligations. For this task, demonstrate: Unauthorized document blocked even via signed-link creation; archive not delete; legal hold blocks purge; new operations only active after tested handler.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Field Policies; RLS Security; Target Tables/Columns; Admin audit document tables.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R27 — Separate protected field access from row access; verify projections and exports.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
https://supabase.com/docs/guides/database/postgres/column-level-security
https://supabase.com/docs/guides/database/postgres/row-level-security
https://owasp.org/projects/asvs
Respect updated story dependencies and handoff: Use People ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s2/people/n-doc; merge via PR into integration/pi1-s2.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s2/documents/n-doc → integration/pi1-s2. Story prerequisites: STRY0020036;N-SCOPE;N-CICD.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Documents. Data boundary: admin document/folder/link candidates; private storage. Candidate API: /v1/documents; /v1/download-authorizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
