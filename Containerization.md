## What containerization means for us

Containerization means that every part of the backend is packaged together with everything it needs to run: the right Node.js version, its npm packages, its database tools and its start-up script. The package is a Docker **image**. A running copy of an image is a **container**.

Because the image has everything inside it, a service runs the same way on every laptop, on the GitHub Actions runners and on the demo machine. Nobody has to install Node, SQLite or Prisma by hand for each service, and a service that works in Docker on one machine works on all of them.

The assignment describes it as software that is "packaged, tested, and deployed with all the required dependencies". This page explains how we do each of those three steps with Docker:

1. [Packaging](#packaging-one-image-per-service): every service has its own `Dockerfile`.
2. [Running them together](#running-them-together-docker-compose): Docker Compose starts all of them as one system.
3. [Testing](#testing-in-containers): GitHub Actions builds the images and tests the services in containers on every push and pull request.
4. [Deploying](#deploying-and-running-it): one command builds and starts the whole backend on any machine with Docker.

Everything described here is in [`code/backend/`](https://github.com/fork-around-and-find-out/uvc-group-1/tree/main/code/backend).

## What runs in containers

The backend is made of eight microservices, and each one runs in its own container:

| Container | Port inside Docker | Reachable from your machine | Database (Docker volume) |
| --- | --- | --- | --- |
| `api-gateway-service` | 3000 | Yes, http://localhost:3000 | none |
| `auth-service` | 4001 | No | `auth-data` |
| `control-tower-service` | 4000 | No | `control-tower-data` |
| `hong-kong-service` | 4002 | No | `hong-kong-data` |
| `warehouse-service` | 4003 | No | `warehouse-data` |
| `dhl-service` | 4004 | No | `dhl-data` |
| `printz-service` | 4005 | No | `printz-data` |
| `webshop-service` | 4008 | No | `webshop-data` |

The six portals (the Svelte frontends) do **not** run in Docker. They run on your own machine as Vite development servers on ports 5173–5178 and talk to the backend through the gateway on port 3000.

```mermaid
flowchart LR
    subgraph host["Your machine"]
        FE["Six portals<br/>Vite development servers<br/>ports 5173–5178"]
    end
    subgraph compose["Docker Compose network: gifts-4-u"]
        GW["api-gateway-service<br/>:3000"]
        AUTH["auth-service<br/>:4001"]
        CT["control-tower-service<br/>:4000"]
        HK["hong-kong-service<br/>:4002"]
        WH["warehouse-service<br/>:4003"]
        DHL["dhl-service<br/>:4004"]
        PZ["printz-service<br/>:4005"]
        WS["webshop-service<br/>:4008"]
    end
    FE -- "http://localhost:3000" --> GW
    GW --> AUTH
    GW --> CT
    GW --> HK
    GW --> WH
    GW --> DHL
    GW --> PZ
    GW --> WS
```

Only the gateway is published on your machine. The other services can only be reached inside the Docker network, so every request from a portal has to go through the gateway. Services that call each other do so directly on the Docker network, for example the webshop reads stock levels from `http://warehouse-service:4003`.

## Packaging: one image per service

Every service folder has its own `Dockerfile` and `.dockerignore`. Nothing is shared between services, so each one can be built, run or moved on its own.

### The base image

All services use `node:24-bookworm-slim`: Node.js 24 LTS on a slim version of Debian. We picked Debian over the smaller Alpine image because two of our packages, `better-sqlite3` and Prisma's schema engine, come with ready-made binaries for Debian (glibc). On Alpine (musl) they would have to be compiled, which means adding a compiler to the image.

### A build in two stages

Each `Dockerfile` is a **multi-stage build**. The first stage builds the service, and the second stage only copies what is needed to run it. This keeps build tools and development packages out of the final image.

**Stage 1, build:**

1. Copy `package.json`, `package-lock.json`, `prisma.config.ts` and the `prisma/` folder.
2. Run `npm ci` to install the exact versions from the lock file. This also runs `prisma generate`, which needs a `DATABASE_URL`, so a temporary one is set just for this step.
3. Copy `tsconfig.json` and `src/`, then run `npm run build` to compile the TypeScript to JavaScript in `dist/`.
4. Remove the development packages with `npm prune --omit=dev`. Two of them are added back, at the exact version in the lock file: the `prisma` CLI (to run migrations) and `tsx` (to run the seed script). The container needs both when it starts.

**Stage 2, run:**

1. Start again from a clean `node:24-bookworm-slim`.
2. Set `NODE_ENV=production`.
3. Copy only `package.json`, `prisma.config.ts`, `node_modules`, `dist/`, `prisma/`, the generated Prisma client and `entrypoint.sh` from stage 1.
4. Make the `/data` folder for the database.
5. `EXPOSE` the service's port and start it with `entrypoint.sh`.

The tests, the linter, the test framework and the other development tools are not in the final image.

Two services are a bit different:

- The **api-gateway-service** has no database, so it skips everything about Prisma and starts with `node dist/server.js` directly.
- The **webshop-service** also copies its `public/` folder, which holds the images of the sample orders.

### What stays out of the image

The `.dockerignore` file in every service keeps these out of the image:

| Ignored | Why |
| --- | --- |
| `node_modules`, `dist`, `src/generated` | The image installs and builds these itself, for Linux, instead of copying the ones from your laptop |
| `.env` | It can contain secrets. Settings are passed in by Docker Compose instead (see [Environment parameters](Environment-parameters)) |
| `data`, `*.sqlite`, `*.db` | Your local database. The container gets its own |
| `.git` | Not needed to run the service |

### Line endings

`.gitattributes` makes Git always check out `*.sh` files with Linux line endings (`eol=lf`). Without this, `entrypoint.sh` could get Windows line endings when a teammate checks the code out on Windows, and the container would fail to start.

## What happens when a container starts

Every service with a database starts with its `entrypoint.sh`:

```sh
npx prisma migrate deploy          # bring the database up to date
if [ "$SEED_DATABASE" = "true" ]; then
  npx tsx prisma/seed.ts           # load the sample data
fi
exec node dist/server.js           # start the service
```

1. **Migrations.** `prisma migrate deploy` creates the SQLite database, or updates it to the latest schema. The database file is at `/data/database.sqlite`, in the service's own Docker volume.
2. **Sample data.** If `SEED_DATABASE` is `true`, the seed script fills the database with sample data. For the auth-service this creates or resets the three demo users and keeps any other users. For the other services it replaces their data with the sample data.
3. **Start.** `exec` replaces the script with the Node process, so Node gets Docker's stop signal directly instead of the shell.

## Running them together: Docker Compose

[`code/backend/docker-compose.yml`](https://github.com/fork-around-and-find-out/uvc-group-1/blob/main/code/backend/docker-compose.yml) describes the whole backend: which images to build, their settings, their volumes and the order they start in.

### Project name

The file sets a fixed project name, `gifts-4-u`. Without it, Docker Compose would name the project after its folder (`backend`), and another project in a folder called `backend` would share our containers, images and volumes.

### Finding each other

Inside the Docker network, every service can be reached by its name. That's why the settings in Docker Compose use addresses like `http://control-tower-service:4000` instead of `localhost`. Inside a container, `localhost` would point at the container itself. The code doesn't need to know any of this: it reads the addresses from its settings. See [Environment parameters](Environment-parameters).

### Health checks

Every container has a health check that calls `GET /health` on the service's own port. The images have no `curl` or `wget`, so the check uses Node's built-in `fetch`.

| Setting | Value | What it means |
| --- | --- | --- |
| `start_period` / `start_interval` | 60 s / 2 s | While the service starts (migrations, seeding), it is checked every 2 seconds, so it's marked healthy as soon as it's ready |
| `interval` | 30 s | After that, it is checked every 30 seconds |
| `timeout` | 5 s | A check that takes longer than 5 seconds fails |
| `retries` | 3 | After 3 failed checks in a row the container is marked `unhealthy` |

### Start order

- The **gateway** only starts once all seven other services are healthy. This way it never answers `502 Bad Gateway` because a service is still migrating or seeding. As soon as the gateway is up, the whole backend is ready.
- The **webshop-service** waits until the warehouse and PRINTZ are healthy, so its first stock and product lookups don't come back as unknown.
- The other services start at the same time.

### Staying up

- `restart: on-failure`: a service that crashes is restarted automatically.
- `init: true`: Docker runs a tiny init process (tini) as the first process in the container. It passes stop signals on to Node, so `docker compose down` stops each container right away instead of waiting 10 seconds for Docker to kill it.

### Data

Each service keeps its SQLite database in its own named volume (`auth-data`, `warehouse-data` and so on), mounted at `/data`. The data stays when a container is stopped or rebuilt, and is only removed with `docker compose down -v`.

Every service with a database has `SEED_DATABASE: "true"`, so the sample data is loaded again on every start. That's what we want for development and demos, because everyone starts from the same data. To keep your own data, set it to `"false"` for that service.

### Secrets

`JWT_SECRET` must be the same in the auth-service and the webshop-service. Docker Compose takes it from the `JWT_SECRET` variable on your machine, and uses `dev-secret-change-in-production` if it isn't set.

## Testing in containers

The **Tests** workflow ([`.github/workflows/tests.yml`](https://github.com/fork-around-and-find-out/uvc-group-1/blob/main/.github/workflows/tests.yml)) runs on every push and pull request. Its **API tests** jobs test the services in the same containers we run ourselves:

1. A clean GitHub Actions runner builds every image from the code on the branch, and starts the whole backend:

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.test.yml up --build -d --wait
   ```

   `--wait` only returns once every container passes its health check.
2. It runs the service's `npm run test:api`, which calls every route of the running service.
3. If the job fails, it prints the logs of every container.

[`docker-compose.test.yml`](https://github.com/fork-around-and-find-out/uvc-group-1/blob/main/code/backend/docker-compose.test.yml) is added on top of the normal file and only changes one thing: it also publishes every service on its own port (4000–4005 and 4008). That way the API tests can reach each service directly, the same way as when it runs locally with `npm run dev`.

This runs for every service. The webshop-service is the one exception: its API tests don't use Docker, because they start their own server next to fake versions of the other services. So every pull request shows whether the images still build from scratch, whether every container starts and turns healthy, and whether the services work together inside Docker. A red check means the pull request breaks something and has to be fixed before review (see [Using pull requests](Using-pull-requests), [CIN development pipeline](CIN-development-pipeline) and [Tests](Tests)).

On the feature freeze date, the team also runs the full order, re-order, exception and return flows together in Docker as a system test (see [Release schedule](Release-schedule)).

## Deploying and running it

To run the backend, the only thing you need is Docker (Docker Desktop on Windows and macOS). Node, SQLite and Prisma don't have to be installed for it, because they are inside the images. The portals run outside Docker, so they also need Node.js on your machine.

### The whole system

To start the backend in Docker and all six portals, run this in `code/frontend`:

```bash
npm run dev
```

This runs `docker compose up -d --build --wait` for the backend, waits until every container is healthy, and then starts the six portals. `Ctrl+C` stops the portals but leaves the containers running, so the next start is quicker. `npm run down` stops the containers.

### Only the backend

From `code/backend`:

| Command | What it does |
| --- | --- |
| `docker compose up --build` | Builds the images and starts every container. It's ready when the gateway logs `API gateway running at http://localhost:3000` |
| `docker compose up --build -d --wait` | The same, in the background. It returns once every container is healthy |
| `docker compose ps` | Shows each container and its health (`starting`, `healthy` or `unhealthy`) |
| `docker compose logs <service>` | Shows a service's logs, e.g. `docker compose logs dhl-service` |
| `docker compose down` | Stops and removes the containers. The data stays in the volumes |
| `docker compose down -v` | The same, and also removes the volumes with the databases |

The first build takes a few minutes. After that, Docker reuses the layers of services that didn't change, so a rebuild is much quicker. Run `--build` again after you change code, so the containers use your changes.

### Running a release

Every release has a Git tag. To run exactly that version, check out the tag and start it the same way:

```bash
git fetch --tags
git checkout v2.0
cd code/frontend
npm run dev
```

The images are built from the code of that tag, so you get exactly what was released. See [Releases](Releases).

## What is not containerized yet

- **The portals** run as Vite development servers on the developer's machine, not in containers.
- **The images are built on each machine** from the source code. They are not published to an image registry (like the GitHub Container Registry) yet, so running the system means checking out the code and building it.
- **The settings are for development and demos.** Before real use, `SEED_DATABASE` has to be `"false"` everywhere, otherwise every restart replaces the real data with the sample data. `JWT_SECRET` also has to be set to a real secret instead of the default.
- **One container per service.** Each service keeps its data in a SQLite file in its own volume, so it can't run as several copies at once.