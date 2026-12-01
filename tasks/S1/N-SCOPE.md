# N-SCOPE — Assignment-bound entity scope and policy resolver

| Field | Value |
|---|---|
| Story key (= ServiceNow number = branch suffix = PR title prefix) | `N-SCOPE` — CREATE in ServiceNow first, then record the number |
| Sprint · points | S1 · 5 (1 point = 6 hours) |
| Service · lane | platform · Platform IAM |
| Branch → merge target | `feat/s1/platform/n-scope` → `integration/pi1-s1` |
| Integration gates | G1;G3 |
| Epic · theme | Identity, registry & policy enforcement · DruthionOne ART |
| Execution order · wave | 23 · S1.05 |

> ⚠️ 5 points is above the squad's 3-point story limit. Ask your lead which tasks to take first; do not start the whole story as one unit.

## Depends on

| Story | Title | Owner | Sprint | Handling |
|---|---|---|---|---|
| `STRY0020086` | Registry-driven access management UI and ACLs | DTS-DEV-Platform | S1 | same squad |
| `N-REG` | Register supported operations and seeded grants | DTS-DEV-Platform | S1 | same squad |
| `STRY0020034` | ADLC CI/CD gap analysis | Core (master repo) | S1 | ↗ other squad: use its contract/mock |

## Description and scope

As a Security architect, I want assignment-bound entity scope and policy resolver, so the corresponding Druthion business workflow is reliable and secure.

IMPLEMENTATION: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.

DEPENDENCIES: STRY0020086;N-REG
THEME: DruthionOne ART | EPIC: Identity, registry & policy enforcement | FLOW: 1/3/6 | SPRINT: 1
TASKS: N-SCOPE-T01 — Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and poli...
N-SCOPE-T02 — Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound entity scope and policy resolver
N-SCOPE-T03 — model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing: ...
N-SCOPE-T04 — Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver
N-SCOPE-T05 — Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and poli...

GUARDRAILS: Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes.

EXECUTION / HANDOFF: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
BRANCH: feat/s1/platform/n-scope → integration/pi1-s1
READ: V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.

V4.1 MICROservices — V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

## Acceptance criteria

US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.

V4.1 ACCEPTANCE — Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

## Handoff / completion boundary

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

## Architecture reference

V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions.

V4.1 Microservices Interface and Role Privilege Plan, section 7; service ownership, contracts and deployment.

## What to study

R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

## Learning references

https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/

R48 — https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/

## Claude implementation prompt

Implement N-SCOPE — Assignment-bound entity scope and policy resolver only after dependencies pass. Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. Acceptance: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return implementation plan, exact existing/new objects, UI states where relevant, seed changes, test evidence and blockers.
Use updated dependency gate: STRY0020086;N-REG. Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Read V4 Blueprint: Privilege Catalog; Interface Operations; Seed Role Grants; RLS Security; ADMIN Functions. and https://supabase.com/docs/guides/database/postgres/row-level-security
https://supabase.com/docs/guides/database/postgres/testing-row-level-security
https://owasp.org/projects/asvs
https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/. Return source-based notes, exact contracts, negative cases and PR evidence.

V4.1 OVERRIDES EARLIER ARCHITECTURE/BRANCH/ENVIRONMENT INSTRUCTIONS.
Branch: feat/s1/platform/n-scope → integration/pi1-s1
Prerequisites: STRY0020086;N-REG;STRY0020034
V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Acceptance: Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

## Tasks

| Task | Type | Title | Predecessors |
|---|---|---|---|
| `N-SCOPE-T01` | Spike | Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and poli... | N-REG;STRY0020086 |
| `N-SCOPE-T02` | Development | Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound entity scope and policy resolver | N-SCOPE-T01 |
| `N-SCOPE-T03` | Development | model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing: ... | N-SCOPE-T02 |
| `N-SCOPE-T04` | Test | Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver | N-SCOPE-T03 |
| `N-SCOPE-T05` | Documentation | Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and poli... | N-SCOPE-T04 |

### N-SCOPE-T01 — Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assign

**Implementation instructions.** OUTCOME: Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver
STORY: Assignment-bound entity scope and policy resolver
SCOPE: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.
TASK INSTRUCTIONS: Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code.

DEPENDENCIES: STRY0020086;N-REG
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
PLANNED PREDECESSOR: STRY0020086;N-REG

REVISED STORY GATES: STRY0020086;N-REG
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
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Done when.** Evidence for Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver; applicable cases: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

**Reading and expected knowledge.** Extract workflow states, required fields, country rules, and existing objects; cite section and compare to current implementation.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Claude prompt.** Claude Code — N-SCOPE-T01 / Inventory exact existing implementation and approve design for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver. Read-only discovery: identify exact existing tables, columns, functions, route files, dependencies and gaps. Output comparison and options; stop for approval before code. Use this scope: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. For this task, demonstrate: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-scope; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-scope → integration/pi1-s1. Story prerequisites: STRY0020086;N-REG;STRY0020034.
Investigate and document the actual service ownership, dependencies, APIs, gaps, and migration impact relevant to this task. Do not claim implementation.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

### N-SCOPE-T02 — Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound ent

**Implementation instructions.** OUTCOME: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound entity scope and policy resolver
STORY: Assignment-bound entity scope and policy resolver
SCOPE: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020086;N-REG
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
PLANNED PREDECESSOR: N-SCOPE-T01

REVISED STORY GATES: STRY0020086;N-REG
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
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Done when.** Evidence for Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound entity scope and policy resolver; applicable cases: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Claude prompt.** Claude Code — N-SCOPE-T02 / Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection: Assignment-bound entity scope and policy resolver. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. For this task, demonstrate: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-scope; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-scope → integration/pi1-s1. Story prerequisites: STRY0020086;N-REG;STRY0020034.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

### N-SCOPE-T03 — model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, 

**Implementation instructions.** OUTCOME: model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing: Assignment-bound entity scope and policy resolver
STORY: Assignment-bound entity scope and policy resolver
SCOPE: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.
TASK INSTRUCTIONS: Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior.

DEPENDENCIES: STRY0020086;N-REG
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
PLANNED PREDECESSOR: N-SCOPE-T02

REVISED STORY GATES: STRY0020086;N-REG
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
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Done when.** Evidence for model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing: Assignment-bound entity scope and policy resolver; applicable cases: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

**Reading and expected knowledge.** Implement this task only; map reference behavior to existing schema/function, UI state and authorization; use synthetic fixtures.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Claude prompt.** Claude Code — N-SCOPE-T03 / model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing: Assignment-bound entity scope and policy resolver. Implement only this task slice; use reviewed migrations and deterministic backend authorization; wire only supported operations; preserve compatible existing behavior. Use this scope: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. For this task, demonstrate: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-scope; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-scope → integration/pi1-s1. Story prerequisites: STRY0020086;N-REG;STRY0020034.
Implement the task-specific portion of the V4.1 scope on the owning service; use contract fixtures where the downstream service is not ready. Do not implement unrelated tasks.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

### N-SCOPE-T04 — Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound 

**Implementation instructions.** OUTCOME: Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver
STORY: Assignment-bound entity scope and policy resolver
SCOPE: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.
TASK INSTRUCTIONS: Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run.

DEPENDENCIES: STRY0020086;N-REG
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
PLANNED PREDECESSOR: N-SCOPE-T03

REVISED STORY GATES: STRY0020086;N-REG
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
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Done when.** Evidence for Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver; applicable cases: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

**Reading and expected knowledge.** Turn reference behavior into expected values and positive/negative test cases; attach actual results and trace.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Claude prompt.** Claude Code — N-SCOPE-T04 / Run the positive, boundary and denied scenarios for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver. Execute positive, boundary and negative cases for this task; attach commands, fixture IDs, expected/actual and screenshots or logs; fail if any required check is not run. Use this scope: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. For this task, demonstrate: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-scope; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-scope → integration/pi1-s1. Story prerequisites: STRY0020086;N-REG;STRY0020034.
Execute task-specific positive/negative contract, tenant/entity, failure/replay and regression cases as applicable; record actual outputs, not assumed passes.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

### N-SCOPE-T05 — Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assign

**Implementation instructions.** OUTCOME: Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver
STORY: Assignment-bound entity scope and policy resolver
SCOPE: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing.
TASK INSTRUCTIONS: Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers.

DEPENDENCIES: STRY0020086;N-REG
DONE WHEN: Task-specific artifact or code is reviewed; applicable story checks pass: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
PLANNED PREDECESSOR: N-SCOPE-T04

REVISED STORY GATES: STRY0020086;N-REG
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
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Done when.** Evidence for Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver; applicable cases: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.
Apply story integration scope: Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
Attach reference section/effective date (where statutory), expected vs actual, PR or design evidence.

Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.

**Reading and expected knowledge.** Record decision, source section, effective date, inputs/outputs and implementation handoff; no unsupported statutory claim.
R02 — USING/WITH CHECK, authenticated identity, grants and indexes; test every tenant operation.
R03 — Allow/deny fixtures as real database roles; direct REST/RPC checks.
R05 — ASVS 5.0 verification requirements; access, session, data and API testing.
R06 — Object-level, property-level and function-level authorization, resource limits.

R48 — Service-owned data and transitional shared database; identify cross-owner writes.

**Cross-module handoff.** Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.

Use Platform ownership; publish approved schema/API/UI changes and tests to sprint integration; do not write another module’s tables directly.
V4.1 owner: Platform IAM. Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.

**Claude prompt.** Claude Code — N-SCOPE-T05 / Record evidence, operational handoff and reviewer sign-off for Assignment-bound entity scope and policy resolver: Assignment-bound entity scope and policy resolver. Produce/update the intent, spec, ADR, prompt dictionary or runbook relevant to this task; include exact references, decision owner and unresolved blockers. Use this scope: Reuse fn_effective_interface_privileges and fn_has_interface_privilege_in_org after SQL inspection; model assignment+scope, field and workflow policy gates, delegated grant bounds and revocation. RLS deny missing scope, no Cartesian permission mixing. For this task, demonstrate: US AP + India AR cannot do India AP/US AR; direct RPC and reports denied; revoked assignment expires; missing scope fails closed.. Work only in verified DEV/scratch. Inspect actual schema, SQL bodies, grants, RLS, API and React components before changing; classify REUSE/EXTEND/NEW. Use synthetic US/India data, preserve codes and current working functionality. Do not run production changes, live payment, destructive SQL or unapproved statutory filings. Attach PR, test evidence and rollback/recovery notes. Return changed files, exact reuse decisions, checks run, expected/actual results and blockers. Do not mark complete if evidence is missing.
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
Branch feat/s1/platform/n-scope; merge via PR into integration/pi1-s1.

V4.1 OVERRIDES earlier architecture/branch/environment instructions. Branch feat/s1/platform/n-scope → integration/pi1-s1. Story prerequisites: STRY0020086;N-REG;STRY0020034.
Record service/contract version, ownership, PR, acceptance evidence, open gaps and reviewer sign-off for the task.
Parent service scope: V4.1: independently deployable services in a monorepo; owner-only writes, versioned API/events, scoped workload identity + delegated actor, tenant/entity policy at each service. Existing Supabase schemas stay initially; no cross-owner direct writes. DEV+TEST (disposable), UAT/QA, PROD. Preserve existing role identifiers and draft grants.
Owner: Platform IAM. Data boundary: admin registry, organization, assignments, licensing; protected audit. Candidate API: /v1/authorize; /v1/assignments; /v1/organizations.
Specific work: Expose central policy decision contract, validate workload identity and delegated human actor at each service; fail closed on missing scope or unavailable decision; service-owned DB roles/RLS.
Task-specific evidence for the following parent acceptance (where applicable): Direct service/API call denied despite UI bypass; cross-tenant/cross-entity and stale grants denied; no shared service-role key in clients; authorization decision trace.
