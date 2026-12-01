# N-AUDIT — Access preview and protected audit

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-AUDIT` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S1 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s1/platform/n-audit` → `integration/pi1-s1` |
| Integration gates | G1 |
| Epic · theme | Identity, registry & policy enforcement · DruthionOne ART |
| Execution order · wave | 29 · S1.06 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `N-SCOPE` | Assignment-bound entity scope and policy resolver | DTS-DEV-Platform | S1 | same squad |

## Description and scope

As a Security auditor, I want access preview and protected audit, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.

DEPENDENCIES: N-SCOPE
THEME: DruthionOne ART | EPIC: Identity, registry & policy enforcement | FLOW: 1/3/6 | SPRINT: 1
TASKS: N-AUDIT-T01 — Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and protected audit
N-AUDIT-T02 — Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit
N-AUDIT-T03 — establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default: Access previ...
N-AUDIT-T04 — Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected audit
N-AUDIT-T05 — Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and protected audit

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s1/platform/n-audit → integration/pi1-s1
READ: V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.

## Acceptance criteria

Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.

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

Implement N-AUDIT — Access preview and protected audit only after dependencies pass. Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. Acceptance: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: N-SCOPE. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions. and https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s1/platform/n-audit → integration/pi1-s1
Prerequisites: N-SCOPE
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Acceptance: Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-AUDIT-T01` | Spike | Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and protected audit | N-SCOPE |
| `N-AUDIT-T02` | Development | Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit | N-AUDIT-T01 |
| `N-AUDIT-T03` | Development | establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default: Access previ... | N-AUDIT-T02 |
| `N-AUDIT-T04` | Test | Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected audit | N-AUDIT-T03 |
| `N-AUDIT-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and protected audit | N-AUDIT-T04 |

### N-AUDIT-T01 — Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and pr

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and protected audit
STORY: Access preview and protected audit
SCOPE: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
PLANNED PREDECESSOR: N-SCOPE

REVISED STORY GATES: N-SCOPE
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

**Done when.** Evidence for Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and protected audit; applicable cases: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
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

**Claude prompt.** Claude Code — N-AUDIT-T01 / Inventory exact existing implementation and approve design for Access preview and protected audit: Access preview and protected audit. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. For this task, demonstrate: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-audit; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-audit → integration/pi1-s1. Story prerequisites: N-SCOPE.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-AUDIT-T02 — Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit

**Implementation instructions.** OUTCOME: Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit
STORY: Access preview and protected audit
SCOPE: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
PLANNED PREDECESSOR: N-AUDIT-T01

REVISED STORY GATES: N-SCOPE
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

**Done when.** Evidence for Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit; applicable cases: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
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

**Claude prompt.** Claude Code — N-AUDIT-T02 / Resolve admin.access_change_audit vs app_audit.access_change_audit: Access preview and protected audit. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. For this task, demonstrate: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-audit; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-audit → integration/pi1-s1. Story prerequisites: N-SCOPE.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-AUDIT-T03 — establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impers

**Implementation instructions.** OUTCOME: establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default: Access preview and protected audit
STORY: Access preview and protected audit
SCOPE: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
PLANNED PREDECESSOR: N-AUDIT-T02

REVISED STORY GATES: N-SCOPE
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

**Done when.** Evidence for establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default: Access preview and protected audit; applicable cases: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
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

**Claude prompt.** Claude Code — N-AUDIT-T03 / establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default: Access preview and protected audit. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. For this task, demonstrate: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-audit; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-audit → integration/pi1-s1. Story prerequisites: N-SCOPE.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-AUDIT-T04 — Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected aud

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected audit
STORY: Access preview and protected audit
SCOPE: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
PLANNED PREDECESSOR: N-AUDIT-T03

REVISED STORY GATES: N-SCOPE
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

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected audit; applicable cases: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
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

**Claude prompt.** Claude Code — N-AUDIT-T04 / Run the positive, boundary and denied scenarios for Access preview and protected audit: Access preview and protected audit. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. For this task, demonstrate: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-audit; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-audit → integration/pi1-s1. Story prerequisites: N-SCOPE.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.

### N-AUDIT-T05 — Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and pr

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and protected audit
STORY: Access preview and protected audit
SCOPE: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: N-SCOPE
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
PLANNED PREDECESSOR: N-AUDIT-T04

REVISED STORY GATES: N-SCOPE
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

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and protected audit; applicable cases: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.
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

**Claude prompt.** Claude Code — N-AUDIT-T05 / Record evidence, operational handoff and reviewer sign-off for Access preview and protected audit: Access preview and protected audit. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Resolve admin.access_change_audit vs app_audit.access_change_audit; establish authoritative append-only audit and correlation IDs. Build preview via same authorization evaluator; no impersonation by default. For this task, demonstrate: Preview matches API decision; ALLOW/DENY reasons recorded without secrets; org admin cannot erase log; impersonation requires explicit separate authority.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-audit; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-audit → integration/pi1-s1. Story prerequisites: N-SCOPE.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Implement this existing story within its owning service. Reuse validated tables/functions, document external dependencies and use owner APIs instead of direct writes.
Task-specific evidence for the following parent acceptance (where applicable): Applicable service contract, negative authorization and independent build/health checks pass; existing business acceptance remains required.
