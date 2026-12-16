## What we measure

Test coverage shows how much of our code is run by our unit tests. We count all the lines in each service's `src` folder, also files no test touches, so the number can't look better than it is.

## Coverage per sprint

| When | Lines covered | Unit tests |
|---|---|---|
| v1.0, end of sprint 1 | 0% | 2 |
| Middle of sprint 2 | 0% | 4 |
| v2.0, end of sprint 2 | 43.6% | 449 |
| Sprint 3 so far | 44.1% | 461 |

```mermaid
xychart-beta
    title "Lines covered by unit tests (%)"
    x-axis ["v1.0", "Mid sprint 2", "v2.0", "Sprint 3 so far"]
    y-axis "Coverage %" 0 --> 100
    bar [0, 0, 43.6, 44.1]
```

In sprint 1 we only had two sample tests to set up Jest. In sprint 2 we built the services first and then added unit tests, which brought coverage up to almost 44%.

The frontends are at 90% and the backends at 31%. The Control Tower, DHL, auth and gateway services have no real unit tests yet. They're tested with API tests (`npm run test:api`) on every pull request, but those don't count here. Adding unit tests to them is our plan for sprint 3.

## Proof from the tools

Control Tower service at v1.0 (Jest):

```
Lines        : 0% ( 0/87 )
Tests:       2 passed, 2 total
```

Warehouse service at v2.0 (Jest):

```
Lines        : 72.26% ( 594/822 )
Tests:       60 passed, 60 total
```

Control Tower portal in sprint 3 (Vitest):

```
Lines        : 95.57% ( 691/723 )
      Tests  133 passed (133)
```

## How to measure it yourself

In a backend service folder: `npm test -- --coverage`
In a frontend folder: `npm i --no-save @vitest/coverage-v8`, then `npx vitest --run --coverage.enabled`