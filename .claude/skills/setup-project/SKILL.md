---
name: setup-project
description: "Set up the whole project on a new machine: repos, Postgres and Redis, dependencies, env files, database, seed. Usage: /setup-project"
disable-model-invocation: true
---

# Set up the project

Get the store, backend and renderer running locally. Check before each step whether it is already done, and never
overwrite an existing `.env` file or database. If a step fails, fix it or stop there: later steps depend on it.

Never print or store a token. Let the user put it in place.

## 1. Repositories

`tshirt-docs` is the workspace root; `tshirt-backend`, `tshirt-shared`, `tshirt-store` and `tshirt-render`
(all under `github.com/tshirt-platform`) are cloned inside it, where git ignores them and `docker-compose.yml`
expects them. Cloud sessions put the five side by side instead. That works too, except that compose cannot build
`render` and `backend`; run the commands below from the folder that holds the packages.

## 2. Postgres 16 and Redis 7

From `tshirt-docs`, where `docker-compose.yml` is:

```bash
docker compose up -d postgres redis
```

Name the services: a bare `up -d` also builds the renderer. Without Docker, use local servers with user and
password `postgres`, database `tshirt_db`, on ports 5432 and 6379.

## 3. Dependencies

```bash
(cd tshirt-shared && pnpm install && pnpm build)
(cd tshirt-render && python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt)
```

`tshirt-backend` and `tshirt-store` install `@tshirt-platform/shared` from GitHub Packages, which needs a token with
`read:packages` in `~/.npmrc` (see "Releasing" in the root `CLAUDE.md`). With it, run `pnpm install` in both.

Without a token (`401`), install the local build in each and put the manifests back. Do this only when
`package.json` and `pnpm-lock.yaml` have no changes of their own:

```bash
pnpm add @tshirt-platform/shared@file:../tshirt-shared && git checkout -- package.json pnpm-lock.yaml
```

## 4. Backend env file, before migrating

`tshirt-backend/.env` (`.env.template` there does not fit this project). Generate each secret with
`openssl rand -hex 32`:

```env
DATABASE_URL=postgres://postgres:postgres@localhost:5432/tshirt_db
REDIS_URL=redis://localhost:6379
JWT_SECRET=<generated>
COOKIE_SECRET=<generated>
STORE_CORS=http://localhost:3000
ADMIN_CORS=http://localhost:9000
AUTH_CORS=http://localhost:3000,http://localhost:9000
S3_BUCKET_NAME=
DESIGN_FILE_ORIGINS=http://localhost:9000,http://localhost:3000
BACKEND_PUBLIC_URL=http://localhost:9000
RENDER_SERVICE_URL=http://localhost:8001
```

`DESIGN_FILE_ORIGINS` needs both origins: print packages read files from `:9000`, and the unit tests expect `:3000`.

## 5. Database

In `tshirt-backend`:

```bash
pnpm exec medusa db:migrate
pnpm seed
pnpm exec medusa user -e admin@tshirt.vn -p admin123456
```

The seed creates 4 products, the Vietnam region, 3 shipping rates and a publishable key, but no admin user. The
login above is for local use only. If the seed fails halfway, recreate the empty database and start this step
again; a second run over partial data fails. Ask first if the database could hold anything worth keeping.

## 6. Store env file

`tshirt-store/.env.local`, with the key from
`psql <DATABASE_URL> -tAc "select token from api_key where type='publishable' limit 1"`:

```env
NEXT_PUBLIC_MEDUSA_URL=http://localhost:9000
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=<key>
NEXT_PUBLIC_STORE_URL=http://localhost:3000
RENDER_SERVICE_URL=http://localhost:8001
```

## 7. Start and verify

Start the renderer, backend and store as in "Running Locally" in the root `CLAUDE.md`, then check:

- `http://localhost:9000/health`, `http://localhost:8001/health` and `http://localhost:3000/products` answer 200
- `PUBLISHABLE_KEY=<key> pnpm smoke` in `tshirt-backend` passes

Report what runs and where, the admin login, and anything skipped. AI analysis of mockup photos stays off until
`VISION_API_KEY` and `VISION_MODEL` are set in `tshirt-render/.env`.
