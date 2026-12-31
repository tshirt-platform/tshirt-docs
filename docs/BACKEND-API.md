# Backend API

Routes that `tshirt-backend` adds to Medusa, plus the standard Medusa routes the storefront depends on.
Every `/store/*` call needs the header `x-publishable-api-key`. Every `/admin/*` call needs an admin
session or bearer token. Errors are `{ "message": "..." }`.

`BASE` is the backend origin, `http://localhost:9000` in development.

## Storefront (custom)

### `PUT /store/designs/:designId/:side/:kind`

Stores one file of a saved design. The storefront calls it three times per side.

| Part | Rule |
|---|---|
| `designId` | 8-64 characters of `A-Z a-z 0-9 -` (the storefront sends a UUID) |
| `side` | `front` or `back` |
| `kind` | `png` (print file, max 80 MB), `jpg` (preview, max 10 MB), `json` (editor scene, max 5 MB) |
| Body | the raw bytes. The Content-Type header is ignored; the kind decides it |

The bytes are checked against the kind (PNG or JPEG signature, or a JSON object). The file is named
`designs/{designId}/{side}.{kind}` by the server.

- `201 { "url": "https://.../designs/{designId}/{side}.{kind}" }`
- `400` invalid reference, or the bytes are not what the kind says
- `413` too large (also enforced while streaming, so a false `Content-Length` does not help)
- `429` more than 60 uploads in 10 minutes from one address (`Retry-After` says when to retry)
- `502` the bucket refused or was unreachable

### `GET /store/designs/:designId/:side/:kind`

`json` returns the editor scene, so a design can be reopened without any CORS rule on the bucket. `png` returns
the print file; the storefront shrinks it on its own server (`/api/design-art/...`) for the 3D order page.
Knowing the random design id is what gives access. `jpg` answers `404`: previews are read from their own URL.

### `POST /store/order-lookup`

Order tracking without an account.

```json
{ "order": "#12", "email": "customer@example.com" }
```

`order` is the number shown to the customer (`#12` or `12`) or the full id (`order_01...`).

- `200 { "order": { ... } }` with `id`, `display_id`, `created_at`, `currency_code`, `items[]`
  (`title`, `quantity`, `unit_price`, `thumbnail`, `designs[] {side, image_url, print}`, `garment`),
  `subtotal`, `shipping_total`, `total`, `shipping_address`, `payment {method, status}`, `note`,
  `jobs[] {id, order_item_id, side, status, tracking_number}`
- `400` malformed input
- `404` no order matches. **A wrong number and a wrong email get the same answer**, so the endpoint cannot
  be used to find out which orders exist
- `429` more than 10 attempts in 10 minutes from one address

`print` is `{side, width_mm, height_mm, top_mm, offset_x_mm}`: size and place of the print frame on the garment, or `null` for designs
saved without a placement.

Not returned: print-shop file URLs, internal notes, the email. Totals are summed from the lines.

## Storefront (standard Medusa)

Used in this order by the storefront:

| Step | Call |
|---|---|
| Regions, products | `GET /store/regions`, `GET /store/products?region_id=...&fields=+variants.calculated_price` |
| Cart | `POST /store/carts`, `POST /store/carts/:id/line-items` (design in `metadata`), `POST /store/carts/:id/line-items/:line_id` |
| Checkout | `GET /store/shipping-options?cart_id=`, `POST /store/carts/:id` (email, addresses, `metadata.note`), `POST /store/carts/:id/shipping-methods`, `POST /store/payment-collections`, `POST /store/payment-collections/:id/payment-sessions` (`pp_system_default` = cash on delivery), `POST /store/carts/:id/complete` |

Completing the cart emits `order.placed`; a subscriber creates one print job per printed side.
Line item `metadata` carries `garment` and `designs[]` (`side`, `png_url`, `json_url`, `preview_url`, `placement`);
the shapes are `CartLineItemMetadata` and `DesignAsset` in `@tshirt-platform/shared`.

## Admin: print jobs

| Method | Route | Action |
|---|---|---|
| GET | `/admin/print-orders?status=&order_id=&offset=&limit=` | List (`limit` up to 100). Returns `{ print_jobs, count, offset, limit }` |
| GET | `/admin/print-orders/:id` | One job |
| POST | `/admin/print-orders/:id` | Body `{ status, tracking_number?, notes? }`. Moves the job along its status flow |
| POST | `/admin/print-orders/:id/cancel` | Cancel (only before shipping) |
| GET | `/admin/print-orders/:id/package?method=` | Zip for the print shop, made for one print method (below) |

Status flow (a job cannot enter production before the customer's proof is approved):

```
pending -> proof_approved -> processing -> shipped -> delivered
   \             \               \
    +-------------+---------------+--> cancelled
```

An invalid move answers `400` with the reason. The package route only downloads design files from the
origins in `DESIGN_FILE_ORIGINS`, because a customer can edit the URLs in their cart.

### Print board (whole orders)

Behind the "Đơn in" admin page (`/app/print-orders`) and the "In áo" box on an order's own page. The routes
above work on one printed side; these work on all sides of an order.

| Method | Route | Does |
|---|---|---|
| GET | `/admin/print-board?status=&q=&offset=&limit=` | Orders with their print jobs, newest first. `q` finds an order number, name, phone, email or tracking number, with or without accents. Returns `{ orders, count, counts, offset, limit }` |
| GET | `/admin/print-board/:orderId` | One order; `jobs` is empty when it has no print jobs |
| POST | `/admin/print-board/:orderId` | Body `{ status, tracking_number?, notes? }`. Moves the jobs standing just before `status`, in one write. `cancelled` takes the whole order or nothing |
| PUT | `/admin/print-board/:orderId/tracking` | Body `{ tracking_number }`. Corrects the number while the order is on its way; an empty one clears it |

An order stands where its least advanced printed side stands. Cancelling here stops the printing only: the
Medusa order and its payment stay as they are. "Đã giao" does not capture a cash payment either; that is the
"Capture payment" button on the order's page.

### The print package

`method` is `dtf`, `dtg`, `screen`, `sublimation` or `vinyl`; anything else answers `400`. Without it the package is
made for the method the order was placed with, then the product's own, then `dtf`. The files come from
`POST /print-files` of `tshirt-render`, whose README says what each one holds:

| Method | Files besides `spec.json`, `workorder.html` and the proof |
|---|---|
| `dtf`, `dtg` | Artwork cut to its ink, white layer |
| `screen` | White layer, one plate per ink with registration marks, a PDF of all plates at true size, a composite to look at |
| `sublimation` | Artwork, already mirrored |
| `vinyl` | One SVG of cutting lines per colour in millimetres, already mirrored, a composite to look at |

`spec.json` is version 2.0. `print_size_mm` and `placement` describe **the ink itself**, not the frame it was designed
in; the frame is under `frame`. `below_collar_mm` is measured from the collar edge (a bag's top edge), `top_offset_mm`
from the highest shoulder point. `warnings` are `{code, value, problem, action}` with Vietnamese texts.

Headers: `X-Package-Warnings` (count) and `X-Package-Files`, which is `original` when no print files could be made
(renderer down, artwork refused, nothing drawn, or an old order without a recorded size). The package then holds the customer's
original file and claims no size.

## Admin: mockup packages

A mockup is a photo of a person in a plain shirt, split into layers. Proxied to the render service
(`tshirt-render`), which has no accounts of its own. Uploads are streamed.

| Method | Route | Does |
|---|---|---|
| GET / POST | `/admin/mockups` | List, or upload (multipart: `image`, `name`, the print's size in mm). The upload is split and its mesh guessed |
| GET / PATCH / DELETE | `/admin/mockups/:id` | Read, change `name`, `mesh`, `checked`, `away`, `lit`, or remove |
| PUT | `/admin/mockups/:id/hints` | Corrections circled by the admin: `shirt`, `not_shirt`, `front` outlines. Splits the photo again, keeps the mesh and takes back the approval |
| GET | `/admin/mockups/:id/files/:name` | `cloth`, `plate`, `maps`, `front`, `photo` |
| GET | `/admin/mockups/:id/sample` | A sample design or the grid on the photo in a garment colour |
| GET | `/admin/mockups/:id/checks` | What would make a print look stuck on this photo: `[{ code, level, value }]`, `level` is `good`, `weak` or `bad`. The admin page asks twice before it approves a photo with a `bad` one |

The files in a package are described in `tshirt-render/README.md`.

`product.metadata.print_config.mockups` is `{ front: string[], back: string[] }`: mockup ids in the order the
storefront shows them (an older single id still reads as a list of one). Bright colours are shown on
photos of white shirts, black and navy on photos of black ones, so a product should have both.

## Print setup of a product

`product.metadata.print_config.print` is set in the "Cấu hình in" box of the product page and decides the frame in the
design editor and the files a print shop gets:

```json
{
  "method": "dtf", "dpi": 300, "min_image_dpi": 150, "min_line_mm": 0.5, "max_colors": null,
  "frames": { "front": { "width_mm": 264, "height_mm": 292, "top_mm": 50, "offset_x_mm": 0 } }
}
```

- A side missing from `frames` is not printed and not offered to customers.
- `top_mm` starts at the collar edge, or the top edge of a bag. `offset_x_mm` goes right as seen in the picture.
- One frame serves every size, so it must fit the smallest one (`printSetupProblems` in shared).
- Products without `print` get a frame worked out from their size chart.
- `shirt_type` is `tshirt`, `longsleeve`, `polo`, `hoodie`, `tote` or `other` (any flat panel). For the last two the size
  chart holds width x 2 as `chest` and height as `length` (`panelRow` in shared).
- A malformed `print` makes the whole `print_config` unusable; it is never replaced by a guess.

## Health

`GET /health` answers `200` when the server is up (open, no key).

## Checking it

`pnpm smoke` (in `tshirt-backend`) plays the whole storefront flow against a running backend:
upload, cart, COD checkout, order lookup, print job. It places a real order for `smoke@example.com`,
so use development or staging.

```bash
BACKEND_URL=http://localhost:9000 PUBLISHABLE_KEY=pk_... pnpm smoke
```
