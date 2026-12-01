# N-REG — Register supported operations and seeded grants

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-REG` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S1 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s1/platform/n-reg` → `integration/pi1-s1` |
| Integration gates | G1 |
| Epic · theme | Identity, registry & policy enforcement · DruthionOne ART |
| Execution order · wave | 17 · S1.04 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `STRY0010021` | Validate development schema and sanitized baseline | Core (master repo) | S1 | ↗ other squad: use its contract/mock |
| `STRY0020086` | Registry-driven access management UI and ACLs | DTS-DEV-Platform | S1 | same squad |

## Description and scope

As a Platform administrator, I want register supported operations and seeded grants, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.

DEPENDENCIES: STRY0010021;STRY0020086
THEME: DruthionOne ART | EPIC: Identity, registry & policy enforcement | FLOW: 1/3/6 | SPRINT: 1
TASKS: N-REG-T01 — Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register supported operations and seeded...
N-REG-T02 — Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants u...
N-REG-T03 — retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported operations and seeded grants
N-REG-T04 — Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported operations and seeded grants
N-REG-T05 — Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register supported operations and seeded...

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s1/platform/n-reg → integration/pi1-s1
READ: V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.

V4.1 ACCEPTANCE — Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Handoff / completion boundary

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Architecture reference

V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

## Learning references

https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

## Claude implementation prompt

Implement N-REG — Register supported operations and seeded grants only after dependencies pass. Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. Acceptance: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: STRY0010021;STRY0020086. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions. and https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s1/platform/n-reg → integration/pi1-s1
Prerequisites: STRY0010021;STRY0020086
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-REG-T01` | Spike | Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register supported operations and seeded... | STRY0010021;STRY0020086 |
| `N-REG-T02` | Development | Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants u... | N-REG-T01 |
| `N-REG-T03` | Development | retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported operations and seeded grants | N-REG-T02 |
| `N-REG-T04` | Test | Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported operations and seeded grants | N-REG-T03 |
| `N-REG-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register supported operations and seeded... | N-REG-T04 |

### N-REG-T01 — Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register supported operations and seeded grants
STORY: Register supported operations and seeded grants
SCOPE: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: STRY0010021;STRY0020086
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
PLANNED PREDECESSOR: STRY0010021;STRY0020086

REVISED STORY GATES: STRY0010021;STRY0020086
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register supported operations and seeded grants; applicable cases: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-REG-T01 / Inventory exact existing implementation and approve design for Register supported operations and seeded grants: Register supported operations and seeded grants. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. For this task, demonstrate: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.; Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-reg; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-reg → integration/pi1-s1. Story prerequisites: STRY0010021;STRY0020086.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-REG-T02 — Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability 

**Implementation instructions.** OUTCOME: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes: Register supported operations and seeded grants
STORY: Register supported operations and seeded grants
SCOPE: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0010021;STRY0020086
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
PLANNED PREDECESSOR: N-REG-T01

REVISED STORY GATES: STRY0010021;STRY0020086
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes: Register supported operations and seeded grants; applicable cases: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-REG-T02 / Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes: Register supported operations and seeded grants. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. For this task, demonstrate: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-reg; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-reg → integration/pi1-s1. Story prerequisites: STRY0010021;STRY0020086.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-REG-T03 — retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported

**Implementation instructions.** OUTCOME: retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported operations and seeded grants
STORY: Register supported operations and seeded grants
SCOPE: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0010021;STRY0020086
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
PLANNED PREDECESSOR: N-REG-T02

REVISED STORY GATES: STRY0010021;STRY0020086
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported operations and seeded grants; applicable cases: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-REG-T03 / retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table: Register supported operations and seeded grants. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. For this task, demonstrate: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.; Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-reg; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-reg → integration/pi1-s1. Story prerequisites: STRY0010021;STRY0020086.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-REG-T04 — Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported 

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported operations and seeded grants
STORY: Register supported operations and seeded grants
SCOPE: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: STRY0010021;STRY0020086
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
PLANNED PREDECESSOR: N-REG-T03

REVISED STORY GATES: STRY0010021;STRY0020086
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported operations and seeded grants; applicable cases: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-REG-T04 / Run the positive, boundary and denied scenarios for Register supported operations and seeded grants: Register supported operations and seeded grants. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. For this task, demonstrate: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.; Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-reg; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-reg → integration/pi1-s1. Story prerequisites: STRY0010021;STRY0020086.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-REG-T05 — Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register supported operations and seeded grants
STORY: Register supported operations and seeded grants
SCOPE: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: STRY0010021;STRY0020086
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
PLANNED PREDECESSOR: N-REG-T04

REVISED STORY GATES: STRY0010021;STRY0020086
HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
LEARNING: Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
REFERENCE URLS:
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

V4.1 TASK UPDATE — Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register supported operations and seeded grants; applicable cases: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

**Claude prompt.** Claude Code — N-REG-T05 / Record evidence, operational handoff and reviewer sign-off for Register supported operations and seeded grants: Register supported operations and seeded grants. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Reconcile 5 apps, 24 modules, 166 interfaces and 10 current privileges. Seed approved catalog categories, applicability and explicit ALLOW/DENY grants using existing codes; retain CRUD FULL_ACCESS semantics. Draft operations not grantable; no duplicate permission-set table. For this task, demonstrate: Register synthetic Inventory TRANSFER and map one interface; dynamic UI discovers only supported operations; no automatic sensitive execution; seed rerun unchanged.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.; Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.
https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/
Respect updated story dependencies and handoff: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Branch feat/s1/platform/n-reg; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-reg → integration/pi1-s1. Story prerequisites: STRY0010021;STRY0020086.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
