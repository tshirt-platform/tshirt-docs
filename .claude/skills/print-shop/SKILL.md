---
name: print-shop
description: Print job rules — status flow, how an order becomes print jobs, the print package zip, design file storage. Use when changing print orders, the order.placed workflow or design files in tshirt-backend.
---

# Print jobs

Printing is handled by hand: an admin downloads a package, takes it to a print shop and updates the status.
There is no print shop API and there are no webhooks.

## Where things are (`tshirt-backend/src`)

| What | File |
|---|---|
| Model, status rules (`VALID_TRANSITIONS`) | `modules/print-order/models/print-job.ts`, `modules/print-order/service.ts` |
| Status list | `PRINT_JOB_STATUSES` in `@tshirt-platform/shared` |
| Order to print jobs | `subscribers/`, `workflows/create-print-job.ts`, `workflows/steps/` |
| Zip, `spec.json`, work order | `modules/print-order/print-package.ts`, `print-spec.ts`, `work-order*.ts` |
| Files per print method | `POST /print-files` in `tshirt-render/app/printing`, called from `modules/print-order/render-files.ts` |
| Print setup of a product (frame, method, quality) | `print_config.print`, types and checks in `@tshirt-platform/shared` `src/print/print-setup.ts`, admin in `admin/components/print-config/` |
| Admin routes | `api/admin/print-orders/` per job, `api/admin/print-board/` per order (documented in `docs/BACKEND-API.md`) |
| Admin page and order widget | `admin/routes/print-orders/`, `admin/widgets/order-print-status.tsx`, `admin/components/print-orders/` |
| Design upload and storage | `api/store/designs/`, `lib/design-storage/` |

## Rules that are easy to break

- `pending -> proof_approved -> processing -> shipped -> delivered`. A job cannot enter production before the
  proof is approved. Cancelling is possible until it ships.
- One job per printed side of a line item, so a two-sided shirt makes two jobs.
- Line item metadata carries `designs[]` and `garment`. Items saved earlier have only `design_png_url`,
  `design_json_url` and `design_side`; keep reading both.
- One line item without design data makes the workflow throw, and the subscriber only logs it: the order
  succeeds with no print jobs. Look in the backend log when jobs are missing.
- Design URLs come from cart metadata, which a customer can edit. Download them only through
  `fetchDesignFile`. It accepts the shop's own storage, present and former, by itself; `DESIGN_FILE_ORIGINS` only adds other
  origins. The package route answers 422 for anything else.
- Files live at `designs/{designId}/{side}.{png|json|jpg}`. The storefront uploads them through the backend,
  never straight to the bucket. Limits are in `lib/design-storage/keys.ts` (png 80 MB, json 5 MB, jpg 10 MB).
- The size a shop prints is that of the ink (`report.ink_mm`), never the design frame: a 15 cm line of text in a
  35 cm frame was once handed over as 35 cm.
- An order remembers its method and collar height in the placement. Orders placed before shared 1.3.0 do not, so
  keep the fallbacks.
- The backend refuses a renderer answer with an unknown file kind or warning code and hands out the original
  instead. Release the backend before the renderer when adding one.
- A new status or column needs a migration, and a new status also a release of `@tshirt-platform/shared`.
- The admin works on whole orders ("Đơn in"), not on single jobs. An order stands where its least advanced side
  stands; `lib/print-board/board.ts` decides which jobs a click moves. Change the rules there, not in the page.
- An order paid by transfer waits under "Chờ chuyển khoản" and cannot be printed until its money is in. `lib/transfer` decides
  that; every new way of moving a job must ask it.
- Marking an order delivered or cancelling its printing does not touch the Medusa payment or order.
