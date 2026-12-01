# Story index — DTS-DEV-Platform

17 stories · 83 points (≈ 498 hours) · 79 tasks. Sorted by execution order. Packets are in `tasks/S<sprint>/<KEY>.md`.

Start with the lowest order number whose dependencies are Done. ↗ marks a dependency owned by another squad: build against its contract and mock, never its code.

| Order | Key | Sprint | Pts | Title | Service | Depends on |
|---|---|---|---|---|---|---|
| 3 | `STRY0020024` | S1 | 4 | Admin workflows and access model discovery | platform | `STRY0010021` ↗ |
| 4 | `STRY0020087` | S1 | 3 | Database and storage cleanup review | platform | `STRY0010021` ↗ |
| 10 | `STRY0020086` | S1 | 3 | Registry-driven access management UI and ACLs | platform | `STRY0010021` ↗, `STRY0020024` |
| 17 | `N-REG` | S1 | 5 | Register supported operations and seeded grants | platform | `STRY0010021` ↗, `STRY0020086` |
| 23 | `N-SCOPE` | S1 | 5 | Assignment-bound entity scope and policy resolver | platform | `STRY0020086`, `N-REG`, `STRY0020034` ↗ |
| 24 | `STRY0020067` | S1 | 3 | Organization creation and setup entry points | platform | `STRY0010021` ↗, `STRY0020086`, `N-REG` |
| 29 | `N-AUDIT` | S1 | 5 | Access preview and protected audit | platform | `N-SCOPE` |
| 30 | `N-LICENSE` | S1 | 5 | License capacity and entitlement setup | platform | `N-REG`, `STRY0020067` |
| 31 | `STRY0020068` | S1 | 4 | Books setup guide and country tax configuration | platform | `STRY0010021` ↗, `STRY0020067` |
| 39 | `STRY0020087-S2` | S2 | 8 | Database and storage cleanup review — Sprint 2 integration & evidence | platform | `STRY0020087` |
| 51 | `STRY0020086-S2` | S2 | 8 | Registry-driven access management UI and ACLs — Sprint 2 integration & evidence | platform | `STRY0020086`, `N-REG`, `N-SCOPE`, `N-AUDIT`, `STRY0020034` ↗, `N-CICD` ↗ |
| 52 | `N-DOC` | S2 | 5 | Central documents and compliance catalog | documents | `STRY0020036` ↗, `N-SCOPE`, `N-CICD` ↗ |
| 54 | `STRY0020067-S2` | S2 | 6 | Organization creation and setup entry points — Sprint 2 integration & evidence | platform | `STRY0020067`, `N-LICENSE`, `STRY0020086-S2`, `N-CICD` ↗, `STRY0020011-S2` ↗ |
| 55 | `STRY0010031` | S2 | 3 | Secure employee document storage | documents | `STRY0020036` ↗, `STRY0020086-S2`, `N-DOC` |
| 57 | `STRY0020068-S2` | S2 | 6 | Books setup guide and country tax configuration — Sprint 2 integration & evidence | platform | `STRY0020068`, `STRY0020067-S2` |
| 60 | `N-SEED` | S2 | 5 | COA, accounting books, calendars and seed packs | platform | `N-SCOPE`, `STRY0020068`, `STRY0020067-S2`, `STRY0020068-S2` |
| 65 | `N-OPEN` | S2 | 5 | Opening balances and migration imports | platform | `STRY0020042` ↗, `N-SEED`, `N-GL` ↗ |
