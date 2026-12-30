# Custom T-Shirt Platform — Monorepo Root

## Architecture
Four packages, deployed independently:

| Package | Tech | Port | Purpose |
|---|---|---|---|
| `tshirt-store/` | Next.js 16 (App Router) | :3000 | Customer-facing storefront |
| `tshirt-backend/` | Medusa.js v2 | :9000 | E-commerce backend + admin |
| `tshirt-shared/` | TypeScript + tsup | — | Shared types and print maths (`@tshirt-platform/shared`) |
| `tshirt-render/` | Python, FastAPI, OpenCV | :8001 | Splits photos of people in plain shirts into mockup layers, and renders designs on them. Internal, never exposed to browsers |

## Shared Coding Rules
1. TypeScript strict — no `any`, no `@ts-ignore`
2. Comments in English only
3. Max 200 lines per file — extract if exceeding
4. Absolute imports where supported

## Cross-Package Dependencies
- `tshirt-store` and `tshirt-backend` both depend on `@tshirt-platform/shared`
- `tshirt-store` communicates with `tshirt-backend` via Medusa JS SDK
- Design files (PNG, editor scene, preview) are uploaded to `tshirt-backend` (`PUT /store/designs/...`), which validates them and stores them in S3-compatible storage (Cloudflare R2 or AWS S3). The storefront holds no storage credentials.

## Releasing `@tshirt-platform/shared`
Hosted on GitHub Packages (`https://npm.pkg.github.com`). The scope must equal the org name, so the package is `@tshirt-platform/shared`.

1. Bump `version` in `tshirt-shared/package.json` and merge to `master`
2. `git tag vX.Y.Z && git push --tags` — `.github/workflows/publish.yml` tests, builds and publishes (the tag must match `version`)
3. In `tshirt-store` and `tshirt-backend` set `"@tshirt-platform/shared": "^X.Y.Z"`, run `pnpm install`, commit the lockfile

**Installing needs a token, even for public packages** (scope `read:packages`). Put it in your user-level `~/.npmrc`, never in the repo:
```bash
gh auth refresh -s read:packages,write:packages
npm config set //npm.pkg.github.com/:_authToken "$(gh auth token)"
```
CI and hosting need the same line (`//npm.pkg.github.com/:_authToken=<token>`) written to `.npmrc` before `pnpm install`.

**Before the first release, or to try shared changes locally:** `pnpm add @tshirt-platform/shared@file:../tshirt-shared` in the consumer (do NOT commit it), then `pnpm build` in shared and `pnpm install` in the consumer after each edit.

**Never set `turbopack.root` in `tshirt-store/next.config.ts`.** It makes Next 16.2 respawn PostCSS workers without limit and freezes the machine. Bundled code must come from inside the project's `node_modules`, which is why shared is installed rather than linked.

## Package-Specific Instructions
- See `tshirt-store/CLAUDE.md` for frontend patterns
- See `tshirt-backend/CLAUDE.md` for backend patterns

## Development Workflow Commands

| Command | Description |
|---|---|
| `/setup-project` | Set up a machine: repos, Postgres and Redis, dependencies, env files, database, seed |
| `/plan-task FE04` | Plan a task without changing files |
| `/dev BE01`, `/dev BE03.2` | Take a task, or one subtask, from plan to tested pull request |
| `/test-task BE03` | Run the checks that apply to a task and report, without changing code |
| `/check-status`, `/check-status BE03` | Checklist progress |

One session plans, codes and tests a task. Subagents are for wide searches and for the independent review
of a pull request before it merges, not for splitting a task by role.

### Git Flow Rules
- Each task works on branch `feat/<task-id>` (e.g., `feat/BE01`), in every repository it changes
- Commit after each subtask — no `Co-Authored-By` in messages
- After all checks pass → push → create PR to `master` via `gh`

### Merge rule
Claude merges its own pull request without asking once all of these hold:
- The checks that apply to the change pass on the head commit, and none of them was skipped
- An independent review of that same commit passes (see `/dev`). A new commit needs a new review
- No conflict with `master`, no failing CI, no unresolved comment or requested change from a person

Merge with a merge commit, pinned to the reviewed commit so that a later push cannot slip in:
`gh api -X PUT repos/tshirt-platform/<repo>/pulls/<n>/merge -f merge_method=merge -f sha=<reviewed-sha>`

When a task spans repositories, check every pull request first and merge in dependency order: shared, render,
backend, store, docs. If one fails a condition, leave it and everything after it open, and tell the user which
condition. The docs one ticks the checklist, so it never merges before the code.

If `@tshirt-platform/shared` changed, stop after merging it. The user publishes the new version; then update the
version and lockfile in the consumers, check and review them again, and merge the rest. A local `file:` install
hides this: checks pass against code that is not published.

This covers merging only. Publishing and deploying still need the user.

### Testing
Which checks apply to which change, and the exact commands per package, are in `.claude/skills/test-task/SKILL.md`.

## Available Skills (Reference)
- `design-editor` — scene units, print area, export, saving and reopening designs
- `medusa-v2` — where to copy patterns from, migrations, pitfalls
- `print-shop` — print job status flow, print package, design files

## Task Tracking
- Master checklist: `docs/CHECKLIST.md`
- Test strategies: `docs/tasks/test-strategies.md`
- Backend routes and payloads: `docs/BACKEND-API.md`
- Deploying: `docs/DEPLOYMENT.md` (environment variables, Docker image, go-live checklist, backups)
- Whole-flow check against a running backend: `pnpm smoke` in `tshirt-backend`
- FE task docs: `docs/tasks/fe/FE*.md`
- BE task docs: `docs/tasks/be/BE*.md`

## Running Locally
```bash
# Terminal 1: Backend
cd tshirt-backend && pnpm dev     # :9000

# Terminal 2: Frontend
cd tshirt-store && pnpm dev       # :3000

# Terminal 3: Shared types (watch mode)
cd tshirt-shared && pnpm dev

# Terminal 4: Preview renderer (first time: python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt)
cd tshirt-render && .venv/bin/python -m app.starter && .venv/bin/uvicorn app.main:app --port 8001
```
Or run it in Docker with the rest: `docker compose up -d render`. Tests: `cd tshirt-render && .venv/bin/python -m pytest`.

## Lessons Learned

### Medusa Store API
- **`region_id` is REQUIRED** for any query involving `calculated_price`. Always fetch region first, then pass to product/variant queries.
- **`x-publishable-api-key` header** is required for all `/store/*` routes. JS SDK handles it automatically; manual testing (api-tester, curl) must set it.

### Medusa Module System
- **Custom module `linkable` keys are camelCase** — `PrintOrderModule.linkable.printJob`; `PrintJob` throws "Invalid linkable".
- **`WorkflowData` wrappers exist only inside the workflow definition** — a step receives plain data.

### Next.js 16
- **`params` and `searchParams` are Promises** — must `await` them. Breaking change from Next.js 14/15.
- **Use `<Link>` from `next/link`** — not `<a>` tags — for client-side navigation.
- Read `node_modules/next/dist/docs/` for latest API reference.

### Windows Development
- **Inline env vars in npm scripts don't work on Windows cmd** — `TEST_TYPE=unit jest` fails. Use Git Bash or prefix with `cross-env`.

### Testing
- **Always run E2E browser tests after API tests** — unit tests with mocks can pass while real API calls fail (e.g., missing `region_id`).
- **Each child package has its own git repo** — commit/branch/push from inside `tshirt-backend/` or `tshirt-store/`, not from monorepo root.
