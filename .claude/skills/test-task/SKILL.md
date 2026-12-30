---
name: test-task
description: "Run the checks that apply to a task and report real results, without changing code. Usage: /test-task BE03"
disable-model-invocation: true
argument-hint: "<task-id>, e.g. BE01, FE04"
allowed-tools: Read, Bash, Glob, Grep, mcp__api-tester__*, mcp__claude-in-chrome__*
disallowed-tools: Edit, Write, NotebookEdit
---

# Test $ARGUMENTS

Run the checks that apply and report what happened. Do not change code; describe failures and their likely cause.

Take the acceptance criteria from the task document and `docs/tasks/test-strategies.md`. Skip anything there that
no longer exists in the code (print shop webhooks, the retry route, presigned uploads in the store, districts in
addresses) and use `docs/BACKEND-API.md` for the current routes. Where the code has moved past
the document, test the code's behaviour and mention the difference.

## Commands

| Package | Types and build | Tests |
|---|---|---|
| `tshirt-backend` | `pnpm build` | `pnpm test:unit` |
| `tshirt-store` | `pnpm exec tsc --noEmit`, `pnpm lint`, `pnpm build` | `pnpm test` |
| `tshirt-shared` | `pnpm build` | `pnpm test` |
| `tshirt-render` | | `.venv/bin/python -m pytest` |

`tsc` reports missing test globals in the store's `__tests__` files, and the store's lint has older errors.
Compare with `master` and report only what is new.

## What applies

| The task touches | Also check |
|---|---|
| Database models | Migration applied; the table has the expected columns (`\d print_job`) |
| Seed data | `/store/products` with a `region_id` returns priced products; `/store/collections` returns tshirt, polo, hoodie |
| Modules, routes, workflows, subscribers | Call the route on a running backend: success, invalid input, missing auth. Then `pnpm smoke` |
| Store pages or the editor | Drive the page in a real browser |
| Preview rendering | Render a sample through the running service and look at the image |

- Database, from `tshirt-backend`: `psql "$(grep '^DATABASE_URL=' .env | cut -d= -f2-)"`. The publishable key is in
  `tshirt-store/.env.local`.
- Admin routes need a bearer token from `POST /auth/user/emailpass` with the local admin login (see the
  setup-project skill). Use `curl` when no API tool is connected.
- `/store/*` needs the `x-publishable-api-key` header; without it the answer is 400.
- `pnpm smoke` needs `PUBLISHABLE_KEY` and places a real order: development or staging only. Order lookup allows
  10 calls per 10 minutes, so a third run in a row fails until the backend restarts.
- Unit tests with mocks have passed here while the real call failed, so a route or page is not checked until it
  has been exercised for real.

Clean up what the checks create in `tshirt-backend`: your own smoke run's folder under `static/designs`. `.medusa/` is
generated and ignored by git; on a fresh clone run `pnpm build` before `tsc`, which needs its types. Don't run `pnpm build` in the store while its dev server
is running; they share `.next`.

## Browser checks

Use whichever browser tool the session has (Claude in Chrome, or Playwright). For each page the task touches:
walk through the user flow in the acceptance criteria, look at a screenshot at desktop width and at 375 px,
and read the console for errors. To check that something saved can be reopened, use a new browser profile with
the draft or cart key copied into `localStorage`: a reload in the same tab can show cached images that are gone.

## Report

One line per check with the command and its actual result, then each failure with its error and likely cause.
Say which checks did not run and why; a check that was skipped is not a pass.
