---
name: medusa-v2
description: Medusa 2.13 conventions and pitfalls in this project — modules, migrations, links, workflows, subscribers, routes, store API pricing. Use when changing tshirt-backend or calling the Medusa store API.
---

# Medusa v2 in `tshirt-backend`

Follow the existing code as the pattern; for anything it does not show, read the installed packages in
`node_modules/@medusajs` (2.13.1) before relying on memory.

| Building a | Copy from (`src`) |
|---|---|
| Module, model, service | `modules/print-order/` (registered in `medusa-config.ts`) |
| Workflow and steps with rollback | `workflows/create-print-job.ts`, `workflows/steps/` |
| Subscriber | `subscribers/` |
| Admin route with validation (`safeParse`, so bad input is a 400) | `api/admin/print-orders/[id]/`, `api/middlewares.ts` |
| Public route with a rate limit | `api/store/order-lookup/`, `lib/rate-limit.ts` |
| Admin widget | `admin/widgets/product-print-config.tsx` |

Tests go in `tests/unit/**/*.unit.spec.ts`; the test script does not pick up specs placed next to the source.

## Migrations

After changing a model, pass the module's registered name, then apply:

```bash
pnpm exec medusa db:generate printOrder
pnpm exec medusa db:migrate
```

## Pitfalls

- **Prices need a region.** Any store query for `calculated_price` fails without `region_id`. Fetch the region first.
- **Store routes need `x-publishable-api-key`.** The JS SDK sends it; curl and test clients must set it.
- **Store query parameters are strict.** An unknown one is a 400, not ignored: products filter by `collection_id`,
  `category_id` or `tag_id`, not by the collection's handle or `tag`.
- **`defineLink` with a custom module:** the `linkable` key is the camelCase model name (`printJob`). `PrintJob` fails with
  "Invalid linkable". `links/print-job-order.ts` writes the same shape by hand, which also works.
- **Values are wrapped only inside the workflow definition.** A step receives plain data. Default fields that
  Medusa types as optional, such as an order's `items`.
- **Code in a workflow definition runs once, at load.** Put logic in steps or `transform`.
- **zod must stay on v3 here**, while the store uses v4.
- **Events are in-process.** `REDIS_URL` only backs sessions, so a restart between an order and its subscriber
  loses the event.
