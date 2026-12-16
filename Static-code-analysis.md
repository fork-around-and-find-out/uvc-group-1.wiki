# Static code analysis

Static code analysis checks the code without running the application. Our pipeline does it on every push and pull request for each backend service. It reports **code smells**, **cyclomatic complexity** and **test coverage**, and it fails when code becomes too complex to test.

## What runs

The workflow [`static-code-analysis.yml`](https://github.com/fork-around-and-find-out/uvc-group-1/blob/dev/.github/workflows/static-code-analysis.yml) runs next to the [build and lint](Backend-setup-checks) and [Tests](Tests) workflows. It has one job per service, plus an overview job.

| Step | Tool | What it measures |
|---|---|---|
| Measure test coverage | [c8](https://github.com/bcoe/c8) runs the service's own `npm test` | Which share of the lines, branches and functions in `src/` the tests execute. `--all` also counts files no test touches, so untested code shows as 0%. |
| Analyse the code | ESLint with [eslint-plugin-sonarjs](https://github.com/SonarSource/SonarJS) and the `complexity` rule (`code/backend/static-analysis/analyse.mjs`) | Lines of code, functions, cyclomatic complexity of every function, code smells |
| Quality gate | `analyse.mjs` | Fails the job when a function has a cyclomatic complexity above **20** |
| Overview | The `Overview` job | One table with all services on the run's summary page |

The code lives in [`code/backend/static-analysis/`](https://github.com/fork-around-and-find-out/uvc-group-1/tree/dev/code/backend/static-analysis). It is one shared package, so the eight services don't each need their own copy of the tools, and the services' own `npm run lint` stays as it is.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant SA as Static code analysis job (per service)
    participant OV as Overview job
    Dev->>GH: push / open pull request
    GH->>SA: start one job per service
    SA->>SA: npm ci (analysis tools and service)
    SA->>SA: c8 npm test → coverage-summary.json
    SA->>SA: node analyse.mjs → metrics, code smells, quality gate
    SA-->>GH: report on the summary page + artifact
    alt a function has complexity > 20
        SA-->>GH: job fails (red check on the PR)
        GH-->>Dev: email: build failed
    end
    GH->>OV: after all services
    OV-->>GH: table with every service
```

## The metrics

**Cyclomatic complexity** counts the independent paths through a function: 1, plus one for every `if`, loop, `case`, `&&`, `||`, `??` and `?:`. A function with complexity 12 needs at least 12 tests to cover every path. Up to 10 is easy to test. Above 10 the report lists the function as hard to test. Above 20 the quality gate fails, because such a function should be split up.

**Code smells** are pieces of code that work but are hard to read or likely to cause bugs later, such as a nested ternary (`no-nested-conditional`), the same string literal repeated (`no-duplicate-string`) or a template literal inside another one (`no-nested-template-literals`). We use the rules that SonarJS turns on by default. That is the same rule set SonarQube uses for JavaScript and TypeScript. The rule names in the report link to their explanation.

**Test coverage** is the share of the code the unit tests run. It shows which services and files have no tests at all. High coverage alone doesn't prove the tests are good, but low coverage does prove code is untested.

## Where to find the results

1. Open the pull request's checks, or **Actions → Static code analysis** and the run.
2. The **summary page** of the run shows the overview table, and per service the metrics, the five most complex functions and the code smells per rule.
3. Every job also uploads its numbers as an artifact (`static-analysis-<service>`), so you can compare runs.

Run it locally as described in the folder's [README](https://github.com/fork-around-and-find-out/uvc-group-1/blob/dev/code/backend/static-analysis/README.md).

## Baseline (16-12-2026, `dev` after sprint 2)

| Service | Lines of code | Functions | Avg. complexity | Max. complexity | Complexity > 10 | Code smells | Line coverage | Branch coverage |
|---|---|---|---|---|---|---|---|---|
| api-gateway-service | 97 | 20 | 1.15 | 2 | 0 | 3 | no tests | no tests |
| auth-service | 142 | 14 | 1.93 | 6 | 0 | 2 | no tests | no tests |
| control-tower-service | 954 | 111 | 1.85 | 10 | 0 | 4 | 0% | 0% |
| dhl-service | 393 | 38 | 2.50 | 9 | 0 | 2 | 0% | 0% |
| hong-kong-service | 471 | 44 | 1.95 | 7 | 0 | 2 | 33.4% | 62.2% |
| printz-service | 411 | 45 | 2.20 | 11 | 1 | 2 | 69.3% | 80.5% |
| warehouse-service | 616 | 55 | 2.22 | 12 | 1 | 2 | 73.4% | 85.4% |
| webshop-service | 2120 | 218 | 2.36 | 15 | 5 | 5 | 33.4% | 74.5% |
| **Total** | **5204** | **545** | | | **7** | **22** | | |

What this tells us:

- The code is simple overall: the average complexity is around 2, and no function comes near the gate of 20. The most complex functions are in the webshop (`OrderService.update`, `OrderReportService.create`, `OrderTrackingService.getExpectedDeliveries`, `ShipmentService.customerShipments`, all 15).
- Every service has the code smells `x-powered-by` and `cors`: Express tells every client it is Express, and CORS is open to every origin. Both are a one-line fix in `server.ts`.
- **Coverage is the weak point.** The control tower and DHL only have the example tests (`sum`, `subtract`), so their real code has 0% coverage. The gateway and auth service have no tests.

## Goals per sprint

We keep a row per sprint here, taken from the overview of the last run on `dev` before the release. Coverage should go up every sprint, and the number of code smells and functions above 10 should not grow.

| Sprint | Release | Total LOC | Code smells | Functions > 10 | Services with tests | Lowest line coverage |
|---|---|---|---|---|---|---|
| 2 | `v2.0` | 5204 | 22 | 7 | 6 of 8 | 0% (control tower, DHL) |
| 3 | `v3.0` | | | | | |

For sprint 3: real unit tests for the control tower and DHL instead of the examples, and the `x-powered-by` and `cors` smells fixed.

## Why this tool

We considered three options:

| | ESLint + SonarJS + c8 (chosen) | SonarQube Cloud | GitHub CodeQL |
|---|---|---|---|
| Code smells | Yes (SonarJS rules) | Yes (same rules) | No, only security issues |
| Cyclomatic complexity | Yes, per function | Yes | No |
| Test coverage | Yes (c8) | Yes, with a coverage report from us | No |
| Extra account or secret | None | A SonarCloud account, organisation and `SONAR_TOKEN` secret | None |
| Results | On the run's summary page in GitHub | On sonarcloud.io | In the Security tab |

**SonarQube Cloud** gives the nicest dashboard, but every teammate would need an account on another platform, and the pipeline would depend on a secret only one person manages. **CodeQL** is free and built into GitHub, but it only looks for security vulnerabilities, not for complexity or code smells. Running the SonarJS rules ourselves gives the same code smell rules as SonarQube, inside the GitHub Actions pipeline we already use (see [CIN development pipeline](CIN-development-pipeline)), with nothing extra to set up. If we want the SonarQube dashboard later, the coverage reports c8 makes can be sent to it unchanged.

## Benefits for us

- **Feedback on every pull request.** The reviewer sees the complexity and coverage of the change next to the build and tests, without running anything.
- **Problems are found before the demo,** not by Mike. Complex functions and untested services are visible, so we can plan tests for them in the sprint backlog.
- **Measurable quality.** The per-sprint table shows whether the code got better or worse. That is what we need to show for the CIN assessment (LO5: an advanced static code analysis tool in the pipeline that reports code smells, cyclomatic complexity and code coverage, and coverage that goes up every sprint).
- **A shared standard.** The gate and the rule set are in the repository, so changing them goes through a pull request like any other change.

## Changing the rules

- **Gate:** `GATE.maxFunctionComplexity` in `code/backend/static-analysis/analyse.mjs`.
- **Code smell rules:** `code/backend/static-analysis/eslint.config.js`. Turn a rule off there with a comment that says why.
- **A new service:** add it to the `matrix.service` list in `static-code-analysis.yml`, like in the other workflows.
