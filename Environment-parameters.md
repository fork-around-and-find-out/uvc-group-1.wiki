## What they are

Environment parameters are settings that change depending on where the app runs. Examples are the port a service runs on, where its database is, and where the other services are. We keep them out of the code, so the same code works on a laptop, in Docker and in GitHub Actions without changing anything.

For example, on your laptop the Control Tower is at `http://localhost:4000`, but inside Docker it's at `http://control-tower-service:4000`. The code doesn't need to know this, it just reads the address from the settings.

## How we use them

Each backend service has one file, `src/config.ts`, that reads all its settings when the service starts. Every setting has a default for running locally, so a service also works without a `.env` file. The rest of the code gets its settings from this file instead of reading them itself, so there is only one place to look when you want to know what a service needs.

There is one exception: the auth-service won't start without `JWT_SECRET`, because it can't make login tokens without it. It shows a clear error message instead. The webshop-service still starts without it, but its staff pages won't work.

## Where the values come from

When you run a service on your own machine, the values come from its `.env` file. To make one, copy `.env.example` to `.env` in the service's folder and change what you need.

In Docker the values are set in `code/backend/docker-compose.yml`, under `environment:` for each service. In GitHub Actions they're set in the workflow files in `.github/workflows/`.

The `.env` file is never committed and isn't copied into the Docker images, because it can contain secrets. Only `.env.example` is in the repository, so everyone can see which settings a service needs.

## The settings we have

- `PORT`: the port the service runs on
- `NODE_ENV`: `development` or `production`
- `DATABASE_URL`: where the service's database file is
- `CONTROL_TOWER_SERVICE_URL`, `DHL_SERVICE_URL` and the other `_SERVICE_URL` settings: where the other services are
- `JWT_SECRET`: the secret for login tokens. It has to be the same in the auth-service and the webshop-service
- `JWT_EXPIRES_IN`: how long a login lasts, 7 days by default
- `STAFF_EMAIL`: where the webshop sends staff emails
- `SUPPLIER_DELAY_DAYS`: extra days the webshop adds when a product has to be restocked from Hong Kong

## Adding a new setting

1. Add it to the service's `src/config.ts` with a default for local use.
2. Add it to the service's `.env.example`, so others know it exists.
3. If Docker needs a different value, add it to `docker-compose.yml`.
4. Use `config.yourSetting` in the code.