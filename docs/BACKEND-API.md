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
- `503` no storage has been set up (production)

### `GET /store/designs/:designId/:side/:kind`

`json` returns the editor scene, so a design can be reopened without any CORS rule on the bucket. `png` returns
the print file; the storefront shrinks it on its own server (`/api/design-art/...`) for the 3D order page.
Knowing the random design id is what gives access. More than 600 reads in 10 minutes from one address get `429`. `jpg` answers `404`: previews are read from their own URL.

### `POST /store/order-lookup`

Order tracking without an account.

```json
{ "order": "#12", "email": "customer@example.com" }
```

`order` is the number shown to the customer (`#12` or `12`) or the full id (`order_01...`).

- `200 { "order": { ... } }` with `id`, `display_id`, `created_at`, `currency_code`, `items[]`
  (`title`, `quantity`, `unit_price`, `thumbnail`, `designs[] {side, image_url, print}`, `garment`),
  `subtotal`, `shipping_total`, `total`, `shipping_address`, `payment {method: cod|deposit|full, status, transfer}` (`transfer` is `null` or `{waiting, due, received, missing, on_delivery, to_return}`), `note`,
  `jobs[] {id, order_item_id, side, status, tracking_number}`, `canceled`, `adjustment` (discounts and the like, so that the lines add up)
- `400` malformed input
- `404` no order matches. **A wrong number and a wrong email get the same answer**, so the endpoint cannot
  be used to find out which orders exist
- `429` more than 10 attempts in 10 minutes from one address

`print` is `{side, width_mm, height_mm, top_mm, offset_x_mm}`: size and place of the print frame on the garment, or `null` for designs
saved without a placement.

Not returned: print-shop file URLs, internal notes, the email. Totals are summed from the lines.

### `GET /store/design-templates?product_id=`

The shop's ready-made designs for a product (all of them without `product_id`). `400` for a malformed id. Cached for 20 seconds.

`200 { "design_templates": [{ id, name, kind, cloth, lines, picture, thumb_version }] }`. `lines` is set for lettering, `picture
{width, height, version}` for pictures. The files are at `GET /store/design-templates/:id/picture?v=` and `/thumb?v=`.

### AI pictures

`GET /store/ai-pictures` answers `{offered, per_request, bot_check}`. `offered` is false until the shop has set up a service and
switched it on, and the editor then hides the tool. `bot_check` is the site key of Cloudflare Turnstile, or `null` without that check.

`POST /store/ai-pictures` with `{request_key, visitor, prompt, cloth, bot_token?}` (two UUIDs, 3-300 characters, `light` or `dark`,
Turnstile's token while that check is on) starts drawing and answers 202 with
`{job: {id, status, pictures, message}}`. The same `request_key` finds the first job again and draws nothing new.
400 is a description that cannot be used, 403 a failed bot check, 429 a limit or an earlier request still being drawn, 503 a tool that is
switched off. `message` is in Vietnamese, for the customer.

`GET /store/ai-pictures/:id` tells how the job is doing (`running`, `done`, `failed`). When it is done, the PNG files are at
`/store/ai-pictures/:id/0`, `/1` and so on, for a week (300 reads per address in 10 minutes).

### `GET /store/payment-options`

`200 { "payment_options": [{ id: cod|deposit|full, provider_id, percent }] }`: the ways to pay the shop has switched on.

### `GET /store/transfer-payments/:orderId`

What the payment page shows. `200 { "payment": { order_id, display_id, plan, status, total, due, received, missing, on_delivery,
to_return, transfer } }`, with `status` one of `waiting`, `partial`, `paid`, `canceled`. `transfer {bank, account, holder, memo, amount,
qr_url}` is `null` when nothing is to be paid. `404` for an order not paid by transfer, `429` above 900 reads in 10 minutes.

`GET /store/transfer-payments/:orderId/qr` answers the QR as a PNG, for a phone's share sheet.

The storefront puts the deposit percentage the customer saw in the cart metadata as `deposit_percent`; completing the cart is refused
when the shop has changed it since.

### Site content
- `GET /store/site` -> `{ site }`: brand, status, announcement (`{ text, link_label, link_href }` while it is to be shown, else `null`), contact, seo, menus, delivery, home sections, design tool settings, changed texts and the published pages.
  Half a minute of caching in the store on top of the 20 seconds here
- `GET /store/pages/:slug` -> `{ page: { slug, title, body, seo_title, seo_description, updated_at } }`, `body` in markdown; `404` while unpublished
- `GET /store/site-files/:name`, or `/site-files/:name` without a publishable key: an uploaded picture

### Discounts
- `GET /store/quantity-discounts`: the rows that are on
- `POST /store/carts/:id/discount-code` with `{ "code": "SALE10" }` puts a code on the cart, `DELETE` takes it off. 20 tries per 10 minutes and network.
  A cart below the smallest order of the code answers `400` `discount_minimum` with `values: { from, missing }`
  Medusa's own cart routes refuse `promo_codes`

### Group orders
Pieces ordered together carry `metadata.group` (`GroupMember` in `@tshirt-platform/shared`): `id` and `kind` of the group (`sizes`, `pictures`,
`names`), the place `no` in it, and who it is for or what is printed (`member`, `print_name`, `print_number`).
- `PUT /store/carts/:id/groups/:groupId` with `{ items: [{ variant_id, quantity, metadata }] }` puts a whole group in the cart in place of what it
  had there. `400` with `group_broken` or `group_too_large` (not for the kind `sizes`), `409` with `cart_closed`. Answers `{ id }`; read the cart again after it
- `DELETE` on the same address takes the group out
- Prices sent along are ignored. What a second side and a name add to a piece are settings of the shop (`selling` in `GET /store/site`) and are put
  on every line by the server, in this route and in Medusa's own cart routes
- Completing the cart is refused with `price_changed` when a fee changed meanwhile, and with `group_needs_deposit` when a large group is to be paid on
  delivery while the shop has another way to pay

### Refusals
What a customer may meet is refused with `{ code, message, values? }`. The store shows its own, editable text for a code it knows and the
message otherwise. Codes are never renamed.

## Webhook: SePay

`POST /webhooks/sepay` receives bank transactions. Signed with `X-SePay-Signature: sha256=HMAC(key, "{timestamp}.{body}")` and
`X-SePay-Timestamp` (at most five minutes old), or `Authorization: Apikey <key>`.

`200 {"success": true}` stored or seen before, `400` malformed, `401` not signed, `413` above 64 KB, `500` try again. Id `0` is SePay's
test and is not stored. A transaction is matched by the order's code in its memo.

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
shop's own storage, present and former, and the origins in `DESIGN_FILE_ORIGINS`, because a customer can edit the URLs in their cart.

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

Customers only ever get a small AI picture. It is drawn again at print size here, by `POST /sharpen` of `tshirt-render`, before the
files are made: up to eight per side, about 20 seconds each, one at a time for the whole shop, for `SHARPEN_SECONDS` at most. The
package comes either way, and a second download goes on where the first stopped; the work order warns with `not_sharpened` (at least one picture is as small as it was), `lettering_unsure` (compare the lettering on top of it with
the proof), `outline_soft` (sharp inside, but its outline lies on or under something else and stayed as it was; another download does not help) or
`scene_unreadable` (the design's scene could not be read, so nobody checked).

`spec.json` is version 2.0. `print_size_mm` and `placement` describe **the ink itself**, not the frame it was designed
in; the frame is under `frame`. `below_collar_mm` is measured from the collar edge (a bag's top edge), `top_offset_mm`
from the highest shoulder point. `warnings` are `{code, value, problem, action}` with Vietnamese texts.

Headers: `X-Package-Warnings` (count) and `X-Package-Files`, which is `original` when no print files could be made
(renderer down, artwork refused, nothing drawn, or an old order without a recorded size). The package then holds the customer's
original file and claims no size.

## Admin: storage

| Method | Route | Action |
|---|---|---|
| GET | `/admin/storage-settings` | where files go now, former places; never returns the secret |
| PUT | `/admin/storage-settings` | `provider`, `endpoint` (or the account id for R2), `bucket`, `region`, `public_url`, `access_key_id`, `secret_access_key` (empty keeps the stored one), `force` |
| POST | `/admin/storage-settings/check` | writes, reads, lists, opens through the public address and deletes a test file. `200` with `test {ok, steps, problem}`, also when the test fails |
| DELETE | `/admin/storage-settings` | back to the environment variables |
| DELETE | `/admin/storage-settings/former` | `{address}`: stop reading from a former bucket. `removable` only says that it can be removed here: nobody checks the orders, and those with files there can no longer be printed |
| GET | `/admin/private-files/:name` | an export or import file. `404` expired, `410` unreadable, `502` storage down |

`400` carries one message per field. `PUT` and both `DELETE` routes answer `409` when someone else saved meanwhile. So does
`PUT` when the test fails without `force`, and `DELETE /admin/storage-settings` in production when the environment names no bucket.

## Admin: ready-made designs

| Method | Route | Action |
|---|---|---|
| GET, POST | `/admin/design-templates` | list, add (at most 200) |
| POST, DELETE | `/admin/design-templates/:id` | change, delete |
| PUT | `/admin/design-templates/order` | `{ids}` |
| POST | `/admin/design-templates/files?use=picture\|thumb` | raw bytes: picture 10 MB and 200-5000 px a side, thumb 1 MB and 1000 px |
| GET | `/admin/design-templates/:id/files/picture`, `/thumb` | the files |

An empty product list means every product. Lettering has 1 to 8 lines: `text` (1-60), `font`, `color`, `width` (60-800), `y` (40-800), and
optionally `outline`, `block`, `band`, `x` (±360), `maxHeight` (20-800), `curve` (±100), `spacing` (0-300), `angle` (±90), `worn`. A new
font goes in both `DESIGN_FONTS` (store) and `TEMPLATE_FONTS` (backend).

## Admin: AI pictures

| Method | Route | What |
|---|---|---|
| GET | `/admin/ai-pictures/settings` | settings, services, pictures and cost of today and this month; of a key only how it ends |
| POST | `/admin/ai-pictures/settings` | `{enabled, provider, quality, per_request, shop_daily, customer_daily, bot_site_key, key?, bot_secret?}`. Leave `key` or `bot_secret` out to keep it, `null` removes it |
| POST | `/admin/ai-pictures/check` | `{provider, key?}`: tries the key, makes no picture and saves nothing |

## Admin: bank transfers

| Method | Route | Action |
|---|---|---|
| GET, POST | `/admin/transfers/settings` | ways to pay, deposit percentage, bank account, SePay keys (never returned) |
| POST | `/admin/transfers/check` | send a signed test to the webhook |
| POST | `/admin/transfers/sync` | reconcile now |
| GET | `/admin/transfers/transactions?filter=open\|matched\|all&offset&limit` | bank transactions |
| POST | `/admin/transfers/transactions/:id` | `action`: `assign` (with `order`), `set_aside`, `same_money`, `more_money` |
| POST | `/admin/print-board/:orderId/payment` | `{action:"received", total, note}` or `{action:"returned", amount, note}` |

The print board counts these orders under `waiting_payment`, and orders with money to give back under `to_return`. `payment.unrecorded`
says that money arrived which Medusa had no place for, after an order was edited. Moving one on answers `400` until its money has arrived; `cod_total` is
what is left to collect on delivery.

## Admin: content, discounts and emails

| Method | Route | Action |
|---|---|---|
| GET, PUT | `/admin/site`, `/admin/site/:group` | Settings of the "Nội dung" pages; saving an outdated form answers `409` |
| GET, PUT | `/admin/site/texts` | Interface texts: the store's catalog and the shop's own wordings |
| POST | `/admin/site/files?use=logo\|favicon\|share\|content` | Upload a picture (raw body) |
| GET, POST, DELETE, PUT | `/admin/content-pages[/:id]`, `/order` | Pages and their order |
| GET, POST | `/admin/quantity-discounts` | Rows "from N pieces: P%" |
| GET, POST | `/admin/promotion-minimums/:id` | `{ minimum }`: the smallest order, in dong before discounts, a promotion counts for. 0 is none, `null` where it cannot be set |
| GET, POST | `/admin/emails/settings`, POST `/check`, `/preview`, `/try` | Mail server and the wording of each email |
| GET, POST | `/admin/emails/log`, `/log/:id/resend`, `/log/retry-failed` | What was sent, and sending it again |

Discount codes are made on Medusa's own Promotions page; see `CLAUDE.md` in tshirt-backend.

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
