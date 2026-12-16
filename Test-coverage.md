## What we measure

Test coverage shows how much of our code is run by our unit tests. We measure **lines covered**: of all the lines in each service's `src` folder, how many run during the tests. Every file counts, also files that no test touches, so the number can't look better than it is.

We measured it at the end of every sprint, and once in the middle of sprint 2.

## Coverage per sprint

| When | Lines covered | Unit tests |
|---|---|---|
| v1.0, end of sprint 1 (26-11-2026) | 0% (0 of 363) | 2 |
| Middle of sprint 2 (08-12-2026) | 0% (0 of 3,974) | 4 |
| v2.0, end of sprint 2 (15-12-2026) | 43.6% (3,836 of 8,792) | 449 |
| Sprint 3 so far (16-12-2026) | 44.1% (3,915 of 8,880) | 461 |

```mermaid
xychart-beta
    title "Lines covered by unit tests (%)"
    x-axis ["v1.0", "Mid sprint 2", "v2.0", "Sprint 3 so far"]
    y-axis "Coverage %" 0 --> 100
    bar [0, 0, 43.6, 44.1]
```

In sprint 1 we only had two sample tests (`sum` and `subtract`) to set up Jest, so no real code was tested yet. In the first half of sprint 2 we built the services. In the second half we added unit tests to most of them, which brought coverage from 0% to almost 44%, while the codebase more than doubled.

## Coverage per service

| Part | v2.0 | Sprint 3 so far |
|---|---|---|
| Control Tower portal | 94.6% | 95.6% |
| Webshop portal | 89.6% | 89.6% |
| PRINTZ portal | 91.3% | 91.3% |
| Warehouse portal | 89.8% | 89.8% |
| DHL portal | 83.3% | 83.5% |
| Hong Kong portal | 68.9% | 68.9% |
| Warehouse service | 72.3% | 72.3% |
| PRINTZ service | 68.4% | 68.4% |
| Hong Kong service | 33.4% | 33.4% |
| Webshop service | 33.1% | 33.1% |
| Control Tower service | 0% | 0% |
| DHL service | 0% | 0% |
| Auth service | 0% | 0% |
| API gateway | 0% | 0% |
| **All frontends** | **89.7%** | **90.2%** |
| **All backends** | **30.7%** | **30.7%** |

The frontends are well covered. In the backend, the Control Tower and DHL services still only have the sample tests, and auth and the gateway have no unit tests. These are tested through their API tests (`npm run test:api`), but those don't count for coverage. Adding unit tests to them is our plan for sprint 3.

## Output of the tools

Control Tower service at v1.0 (Jest), only the sample tests:

```
=============================== Coverage summary ===============================
Statements   : 0% ( 0/87 )
Branches     : 0% ( 0/8 )
Functions    : 0% ( 0/8 )
Lines        : 0% ( 0/87 )
================================================================================
Tests:       2 passed, 2 total
```

Warehouse service at v2.0 (Jest):

```
=============================== Coverage summary ===============================
Statements   : 72.26% ( 594/822 )
Branches     : 84.67% ( 105/124 )
Functions    : 48.83% ( 21/43 )
Lines        : 72.26% ( 594/822 )
================================================================================
Tests:       60 passed, 60 total
```

Control Tower portal in sprint 3 (Vitest):

```
=============================== Coverage summary ===============================
Statements   : 95.2% ( 894/939 )
Branches     : 88.65% ( 430/485 )
Functions    : 95.61% ( 240/251 )
Lines        : 95.57% ( 691/723 )
================================================================================
      Tests  133 passed (133)
```

## How to measure it yourself

Check out the release you want (for example `git checkout v2.0`), then run this in a service or portal folder:

- Backend with Jest (Control Tower, DHL, PRINTZ, warehouse, webshop):
  `npm test -- --coverage --coverageProvider=v8 --roots='<rootDir>/tests' --roots='<rootDir>/src' --collectCoverageFrom='src/**/*.ts' --collectCoverageFrom='!src/generated/**'`
- Hong Kong service (Node test runner):
  `npx c8 --all --src src --include 'src/**/*.ts' --exclude 'src/generated/**' npm test`
- Frontends (Vitest): first `npm i --no-save @vitest/coverage-v8`, then
  `npx vitest --run --coverage.enabled --coverage.include='src/**/*.{ts,svelte}'`

The webshop service's tests crashed before writing the coverage report because of a bug, so it was measured with the fix from hotfix [v2.0.1](Hotfix-releases).