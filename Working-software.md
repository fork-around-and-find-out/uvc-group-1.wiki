This page explains how our CI pipeline makes sure that what we merge is working software. It belongs to issue [#279](https://github.com/fork-around-and-find-out/uvc-group-1/issues/279).

## What we mean by working software

For GIFTS-4-U, a change only counts as working when all of these are true:

1. **It installs.** Every service and portal installs from its `package-lock.json` with `npm ci`, so there are no missing or mismatched dependencies.
2. **It compiles.** The TypeScript and Svelte code type checks, and every backend service and every portal builds.
3. **It does what it should.** The code passes its unit tests, and every route of every running service answers correctly.
4. **It runs together.** The backend starts in Docker with all services talking to each other, and a user can go through the main flows in the portals.
5. **It stays maintainable.** The code passes the linter and stays under our complexity limit.

Each point is checked by a workflow in `.github/workflows/` that runs on **every push and every pull request**. Its result shows as a check on the PR, so a reviewer can see if anything is broken before approving.

## The checks

| What is checked | Workflow | File | Per | Steps |
| --- | --- | --- | --- | --- |
| Backend installs, lints and builds | **Set Up (Build and Lint) Backend Service Checks** | `backend-set-up.yaml` | Backend service (8) | `npm ci`, `npm run lint`, `npm run build` |
| Backend unit tests | **Tests**, job *Unit tests* | `tests.yml` | Backend service (8) | `npm test` (Jest) |
| Backend routes, with the whole backend running | **Tests**, job *API tests* | `tests.yml` | Backend service (8) | `docker compose up --build --wait`, then `npm run test:api` |
| Portals type check, test and build | **Frontend checks** | `frontend-checks.yml` | Portal (6) | `npm ci`, `npm run check`, `npm test` (Vitest), `npm run build` |
| Code metrics, code smells and coverage | **Static code analysis** | `static-code-analysis.yml` | Backend service (8) | ESLint with SonarJS, c8 coverage, fails above complexity 20 |
| The whole application in a browser | **System tests** | `system-tests.yml` | Whole application | Playwright, through the six portals |

Static code analysis is added in [PR #296](https://github.com/fork-around-and-find-out/uvc-group-1/pull/296) and the system tests in [PR #295](https://github.com/fork-around-and-find-out/uvc-group-1/pull/295). The details of each check are on its own page: [Backend setup checks](Backend-setup-checks), [Tests](Tests) and [Static code analysis](Static-code-analysis).

### Frontend checks

Until #279, only the backend was checked. A broken portal (a type error in a Svelte page, a failing test, a build that doesn't finish) could be merged without anyone noticing until the demo. The **Frontend checks** workflow closes that gap ([first run](https://github.com/fork-around-and-find-out/uvc-group-1/actions/runs/50536273099)). For each of the six portals (control-tower, dhl, hong-kong, printz, warehouse, webshop) it:

1. installs the dependencies with `npm ci`,
2. type checks the Svelte and TypeScript code with `npm run check` (svelte-check),
3. runs the Vitest tests in `src/` with `npm test`,
4. builds the static site with `npm run build`, the same build that is served in production.

The portals run in parallel and `fail-fast` is off, so one broken portal doesn't hide the results of the others. When a new pull request is pushed, the older run of the same branch is cancelled.

When we add a portal, we add its folder to the `frontend` matrix in `frontend-checks.yml`.

## How it fits together

```mermaid
flowchart LR
    A[Push / pull request] --> B[Install<br/>npm ci]
    B --> C[Lint and type check]
    C --> D[Build<br/>services and portals]
    D --> E[Unit tests<br/>Jest and Vitest]
    E --> F[API tests<br/>backend in Docker]
    F --> G[System tests<br/>Playwright]
    C --> H[Static code analysis]
    G --> I{All green?}
    H --> I
    I -- no --> J[Fix on the branch]
    J --> A
    I -- yes --> K[Review by a teammate]
    K --> L[Merge to dev]
```

The checks go from fast and narrow to slow and broad. A type error shows up within a minute, a broken route after a few minutes, and a broken flow through the portals in the system tests. Every level catches mistakes the level before it can't see:

- **Build** catches code that doesn't compile, or imports that don't exist.
- **Unit tests** catch wrong logic inside one service or portal, for example how the Control Tower decides that an order is projected late.
- **API tests** catch services that start but answer wrongly, or can't reach each other.
- **System tests** catch problems between the portals and the services, the way a real user would hit them.

## What "working" does not cover yet

- **Merging is not blocked by red checks.** Our ruleset requires one approval, but not that the checks pass (see [Using pull requests](Using-pull-requests)). Until "Require status checks to pass" is turned on for `main` and `dev`, a reviewer must look at the checks before approving. Now that the pipeline checks the backend and the frontends, we can turn it on.
- **Not every service has unit tests.** The API gateway and the auth-service have none yet; the static code analysis shows the coverage of each service.
- **No deployment.** The pipeline proves the software builds, runs and works, but doesn't publish Docker images or deploy them.

## Running the checks yourself

Run the same commands as the pipeline before you push.

For a backend service, in `code/backend/<service>/`:

```bash
npm ci
npm run lint
npm run build
npm test
```

For a portal, in `code/frontend/<portal>/`:

```bash
npm ci
npm run check
npm test
npm run build
```
