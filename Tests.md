This page explains how we test GIFTS-4-U and how the tests run.

## How we run tests

The `.github/workflows/tests.yml` file is the YAML file GitHub Actions uses to run the tests we have.
We use GitHub Actions because it is extremely easy to use and well-supported.

We use the Jest library, so we can run all the tests in any specific testing folder with `npx jest` or `npm test`.
We use Jest because it is extremely easy to use and well-supported.

## Test levels

| Level | What it checks | Tool | Where | Command | Workflow |
| --- | --- | --- | --- | --- | --- |
| Unit tests | One backend service's code on its own. Other services are faked | Jest | `code/backend/<service>/tests/` | `npm test` | **Tests** (`tests.yml`) |
| API tests | Every route of one running backend service | `test-api.js` | `code/backend/<service>/` | `npm run test:api` | **Tests** (`tests.yml`) |
| System tests | The whole deployed application, used through its six portals in a real browser | Playwright | `code/system-tests/` | `npm test` | **System tests** (`system-tests.yml`) |

## System tests

Added in [PR #295](https://github.com/fork-around-and-find-out/uvc-group-1/pull/295), which closes [#286](https://github.com/fork-around-and-find-out/uvc-group-1/issues/286).

The system tests check the complete application from the outside. Nothing is faked and nothing runs in isolation: the backend and the six portals are built from the branch's code and run in Docker. Each test plays out a story of the people who use GIFTS-4-U. That means a customer in the webshop and the staff of the warehouse, DHL, PRINTZ and Hong Kong, each in their own portal. They only click and type in the browser. The services pass the order between them, and the test checks that it shows up everywhere it should, including the Control Tower.

Full details are in the [system tests README](https://github.com/fork-around-and-find-out/uvc-group-1/blob/dev/code/system-tests/README.md).

### What is tested

There are 14 tests in 6 files.

| File | Tests | What it checks | Issues / user stories |
| --- | --- | --- | --- |
| `deployment.spec.ts` | 7 | The deployment is complete. The gateway reaches every service (and the auth-service through a login), and every portal opens with data from the services behind it | |
| `order-flow.spec.ts` | 1 | **Basic order flow.** A customer orders a personalised mug and pays by card. The warehouse picks and packs it, DHL takes it to PRINTZ, PRINTZ prints it, DHL delivers it and the customer confirms it arrived. The Control Tower shows the right owner and status at every step | [#244](https://github.com/fork-around-and-find-out/uvc-group-1/issues/244), US-004, US-033, US-038 – US-041 |
| `reorder-flow.spec.ts` | 1 | **Re-order flow.** A business orders more shirts than the warehouse has. The warehouse reorders through the Control Tower, Hong Kong prepares the purchase order, DHL brings it in, and after the reception the waiting order moves on to Picking | [#245](https://github.com/fork-around-and-find-out/uvc-group-1/issues/245), US-003, US-015 – US-018, US-035, US-037 |
| `exception-flows.spec.ts` | 2 | **Exception flows.** Hong Kong reports an incident on a restock (+5 days), and DHL reports a staff shortage on the way to PRINTZ (+2 days). Each time the Control Tower gets a task, and the customer sees the new expected delivery and the reason | [#246](https://github.com/fork-around-and-find-out/uvc-group-1/issues/246), US-019, US-020, US-025 – US-027 |
| `return-flow.spec.ts` | 1 | **Return flow.** A customer returns a delivered order. The Control Tower gets exactly one task that gives the reason and what comes back | [#247](https://github.com/fork-around-and-find-out/uvc-group-1/issues/247), FR28 |
| `bank-transfer.spec.ts` | 2 | **Bank transfer.** The order waits at the webshop until staff mark it paid, a late payment adds 2 days, and the paid order goes to the warehouse and PRINTZ (B2B produced first). Only staff accounts can log in as staff | US-007, US-014 |

The user stories are described on the [User Stories](User-Stories) page.

### How the test deployment works

```mermaid
flowchart LR
    T["Playwright<br/>(Chromium)"] --> P["Six portals<br/>nginx, ports 5273–5278"]
    P --> G["API gateway<br/>port 3100"]
    T -. health checks .-> G
    G --> S["Backend services<br/>control tower, webshop, warehouse,<br/>Hong Kong, PRINTZ, DHL, auth"]
```

- `npm run deploy` starts the backend from `code/backend/docker-compose.yml` and adds the six portals from `code/system-tests/docker-compose.system-test.yml`.
- Each portal is built for production with `frontend.Dockerfile` and served as static files by nginx, the same way it would really be deployed. The gateway address (`VITE_API_URL=http://localhost:3100`) is baked into the build.
- The test deployment has its own Docker project name (`gifts-4-u-system-test`), so it has its own containers, databases and ports. It can run next to the `npm run dev` stack without getting in its way:

| | `npm run dev` | System tests |
| --- | --- | --- |
| API gateway | 3000 | 3100 |
| Control Tower | 5173 | 5273 |
| Webshop | 5174 | 5274 |
| Warehouse | 5175 | 5275 |
| DHL | 5176 | 5276 |
| PRINTZ | 5177 | 5277 |
| Hong Kong | 5178 | 5278 |

### How to run them yourself

You need Docker and Node.js 24. In `code/system-tests`:

```bash
npm ci                            # once: install Playwright
npx playwright install chromium   # once: install the browser
npm run deploy                    # build and start the whole application
npm test                          # run all system tests (about a minute)
npm run undeploy                  # stop it and remove its databases
```

The first deploy builds every image and takes a few minutes. Deploy again after changing code so the tests use your changes. To run one file, use `npm test -- tests/order-flow.spec.ts`. To watch the browser, use `npm test -- --headed`.

If a test fails:

- The output names the step that failed and what the page showed instead.
- `npm run report` opens the HTML report with a screenshot and a trace of the failed test. `npx playwright show-trace <trace.zip>` replays every click.
- `npm run logs` shows the logs of every service.
- "The application is not deployed" means you need to run `npm run deploy` first.

### In GitHub Actions

The **System tests** workflow (`.github/workflows/system-tests.yml`) runs on every push and pull request. In one job it:

1. installs Node.js 24, the dependencies and Chromium
2. deploys the whole application with `npm run deploy`
3. runs `npm test`

If a test fails, the HTML report and traces are attached to the run as `system-test-report` (kept for 7 days), and the logs of every service are printed. In CI a failed test is retried once. A newer push to the same branch cancels a run that is still going, and the job times out after 30 minutes.

### Design choices

- **Only through the portals.** Tests find elements the way a user would, by label, role or visible text, and check what a person would see rather than the API responses.
- **One test at a time.** All tests share one deployment, so they run serially (`workers: 1`). Two order flows at once would change the portals' tables and the stock under each other.
- **Independent and repeatable.** Every test registers its own new customer and only looks at its own orders, so it does not depend on the seed data or on other tests. Tests that need a restock order 5000 items, so stock is short even when the tests run again on the same deployment.
- **Waiting for other organisations.** The warehouse, DHL, PRINTZ and Hong Kong portals load their data once when they open, so the helpers reload them until another organisation's change shows up (`reloadUntil`). The Control Tower refreshes every 5 seconds, so its page can stay open.
- **Fail fast.** A global setup checks that the gateway and all six portals answer before any test runs. If not, it stops right away and says to deploy first.
- **Dates.** The browser runs in the `Europe/Amsterdam` time zone with the `en-GB` locale, because the portals show every date in CET (NFR7).
- **Readable failures.** Each story is split into `test.step`s, so a failure says where the story broke.

### Writing a new system test

Start by reading `tests/order-flow.spec.ts`. A test asks for the people it needs (`customer`, `webshopStaff`, `warehouse`, `dhl`, `printz`, `hongKong`, `controlTower`), and each one gets their own browser page. Shared actions live in `tests/support/`: `webshop.ts` for the customer and webshop staff, `partners.ts` for the warehouse, DHL, PRINTZ and Hong Kong, and `controlTower.ts` for finding orders and tasks in the Control Tower. When a step is needed in more than one test, add a helper there.