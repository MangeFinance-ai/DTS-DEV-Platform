# Dependencies on other squads — DTS-DEV-Platform

Each row is a story outside this squad that one of ours needs. Until it is Done, build against its contract and a mock (contract-first). Core publishes the contracts.

| Upstream story | Title | Owner | Sprint | Needed by (our stories) |
|---|---|---|---|---|
| `STRY0010021` | Validate development schema and sanitized baseline | Core (master repo) | S1 | `STRY0020024`, `STRY0020087`, `STRY0020086`, `N-REG`, `STRY0020067`, `STRY0020068` |
| `STRY0020036` | Protect employee personal data and export paths | DTS-DEV-People | S1 | `N-DOC`, `STRY0010031` |
| `STRY0020042` | AR-01 shared contact model — database validation | DTS-DEV-Books | S1 | `N-OPEN` |
| `STRY0020034` | ADLC CI/CD gap analysis | Core (master repo) | S1 | `N-SCOPE`, `STRY0020086-S2` |
| `N-CICD` | Automated environment promotion pipeline | Core (master repo) | S2 | `STRY0020086-S2`, `N-DOC`, `STRY0020067-S2` |
| `STRY0020011-S2` | Integration registry and API inventory — Sprint 2 integration & evidence | Core (master repo) | S2 | `STRY0020067-S2` |
| `N-GL` | Shared accounting engine and posting integrity | DTS-DEV-Books | S2 | `N-OPEN` |
