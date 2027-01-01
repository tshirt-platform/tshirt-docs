# Deployment

Four pieces: **tshirt-store** (Next.js), **tshirt-backend** (Medusa), **tshirt-render** (FastAPI preview
service, internal), and their datastores: Postgres, Redis and an S3-compatible bucket (Cloudflare R2 or AWS S3).

## Environment variables

### tshirt-backend

The server validates these at startup (`src/lib/env-check.ts`). In production a problem stops it from
starting; in development it prints a warning.

| Variable | Required | Notes |
|---|---|---|
| `DATABASE_URL` | yes | Postgres connection string. In production Medusa connects with SSL: a managed database works as it is; for one without SSL (such as the compose container) append `?sslmode=disable` |
| `REDIS_URL` | production | events and caching |
| `ADMIN_SESSION_TTL_HOURS` | no | admin login lifetime in hours, default 10. Sliding once set. Sessions are kept in Redis, so they survive a backend restart. Development may use up to 720 (e.g. 336); production refuses more than 24 |
| `JWT_SECRET`, `COOKIE_SECRET` | production | at least 32 characters, not a placeholder. Generate with `openssl rand -hex 32` |
| `STORE_CORS`, `ADMIN_CORS`, `AUTH_CORS` | yes | comma-separated origins. Production refuses `*` and `localhost` |
| `SETTINGS_ENCRYPTION_KEY` | no | encrypts the bucket, SePay, OpenAI and Turnstile keys entered in the admin. As strong as `JWT_SECRET`; a weak one stops production. Falls back to `JWT_SECRET`. Changing the one in use means entering those keys again, and makes the exports of the last day unreadable |
| `S3_BUCKET_NAME` | no | the bucket is normally chosen in the admin (Cài đặt > Lưu trữ file), which wins over this variable. The `S3_*` and `AWS_*` ones are the fallback. With neither, production refuses uploads |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | with a bucket | R2 API token scoped to the bucket, Object Read & Write (listing is needed for the clean-up) |
| `AWS_REGION` | with a bucket | `auto` for R2 |
| `S3_ENDPOINT` | R2 only | `https://<account-id>.r2.cloudflarestorage.com` |
| `S3_PUBLIC_URL` | with `S3_ENDPOINT` | where files are served from: absolute r2.dev URL or custom domain, no trailing slash |
| `S3_FORCE_PATH_STYLE` | MinIO only | `true` for a bucket served under the host name |
| `DESIGN_FILE_ORIGINS` | no | other origins the print package may download design files from, comma separated. The current and former buckets are allowed already |
| `BACKEND_PUBLIC_URL` | production | absolute. Builds the SePay webhook address shown in the admin, and file URLs when files are on local disk |
| `SEPAY_API_URL` | tests only | leave it out: the default is SePay's own API |
| `RENDER_SERVICE_URL`, `RENDER_API_KEY` | preview | address and key of the render service |
| `SHARPEN_SECONDS` | no | how long a print package waits for its AI pictures, 5 to 600, default 40. See Cài đặt > Tạo ảnh AI below |

### tshirt-store

| Variable | Notes |
|---|---|
| `NEXT_PUBLIC_MEDUSA_URL` | backend origin |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | from the Medusa admin (Settings > Publishable API keys) |
| `NEXT_PUBLIC_STORE_URL` | the store's own public origin: canonical links, sitemap, Open Graph |
| `NEXT_PUBLIC_ADMIN_ORIGINS` | optional, read at build time: the admin's origins, for template previews when they differ from the backend's |
| `RENDER_SERVICE_URL`, `RENDER_API_KEY` | server-side only, for `/api/preview` and `/api/mockups` |

The store holds no storage credentials: uploads go to the backend.

### tshirt-render

`RENDER_API_KEY` (the service checks `X-Api-Key` on everything except `/health`). Bind it to a private
network or `127.0.0.1`; only the store's server and the backend call it.

## Files and payment, set up in the admin

**Cài đặt > Lưu trữ file.** Enter the R2 or S3 bucket; it is tested before it is saved. The secret is stored encrypted and never
shown again. Old files stay where they are: a former bucket (or `./static`) keeps serving the orders made with it, so do not
delete or close it while those orders matter. Use a custom domain for the shop: r2.dev addresses are rate limited.

**Cài đặt > Thanh toán.** Choose which of COD, deposit and full transfer the shop offers, the deposit percentage, and the bank
account; then follow the steps there to connect SePay.

- `POST /webhooks/sepay` must be reachable over HTTPS, and the proxy must pass its body on unchanged (it is signed)
- The server's clock must be right (NTP): a signature older than five minutes is refused
- The server needs outgoing access to `userapi.sepay.vn` for the reconciliation every 15 minutes, and to `vietqr.app` for the QR picture
- Press "Gửi thử" there and at my.sepay.vn, then make one small real transfer

**Cài đặt > Tạo ảnh AI.** Optional, and off until the OpenAI key is saved there and the tool is switched on. Every picture costs the
shop money (about $0.0255 at the lowest quality, $0.0535 at the highest, January 2027): the daily number for the whole shop is what caps the bill, since the
limit per customer can be got round. One network gets at most 30% of it, or what one customer may have in a day if that is more. What customers typed and the pictures are removed after
a week; a design keeps its own copy.

- Set a monthly spend limit in the OpenAI account as well, and keep credit on it: without credit the tool rests for everyone
- The backend needs outgoing access to `api.openai.com`, and to `challenges.cloudflare.com` with the bot check; browsers load the latter too
- The bot check is Cloudflare Turnstile: create a widget for the store's domain and paste its two keys on the same page
- Deploy `tshirt-render` together with the backend. Without its `/sharpen`, AI pictures are printed as small as they were drawn. It needs
  some 1.5 GB of memory for one print of 35 x 50 cm, on top of what it uses for previews
- `SHARPEN_SECONDS` on the backend (default 40, 5 to 600) is how long one package waits for AI pictures, about 20 seconds each on four
  cores. What is not ready then is printed small and the work order says so: wait a minute and download again. The renderer keeps finished
  pictures in memory for up to an hour, so the next download gets further
- Give `/admin/print-orders/` a read timeout of 180 seconds in the proxy (`proxy_read_timeout 180s` in nginx). Behind Cloudflare, which
  gives up after about 100 seconds, set `SHARPEN_SECONDS=30`. With a higher `SHARPEN_SECONDS`, allow that plus 140 seconds
- What a customer types goes to OpenAI, with a random id of their browser: say so in the shop's privacy text
- Before opening it to customers, draw some pictures from Vietnamese descriptions and print one on a shirt

**Nội dung.** Name, logo, colours, contact, menus, home page, pages and every text of the store. `STORE_CORS` must hold the store's public address:
the text page asks the store for its list of texts. Fill in and publish the drafts for returns, delivery and terms before selling, and
check the privacy page: it describes what this application keeps.

**Cài đặt > Email.** SMTP account of Gmail, Resend, Brevo or any other server. Off until it is switched on, which needs a login that works.

- The server needs outgoing SMTP, port 465 or 587. Some hosts block it; in production only ports 25, 465, 587 and 2525 and public hosts are
  accepted. `SMTP_PRIVATE_HOSTS=true` lifts these checks, for a mail server of your own inside the network
- Set SPF and DKIM for the sender's domain, or emails land in spam
- Links use the store's address from `STORE_CORS`, or the one given on that page
- A database copied to another server keeps the switch on: switch it off on copies

**Cài đặt > Lưu trữ file > clean-up.** Off by default. Removes designs that no order, print job or cart uses after the chosen number of days; look at
the preview first. In production it needs a public `BACKEND_PUBLIC_URL`, only runs at the address where it was switched on, and its storage key must be allowed to list and delete.
Never share a bucket between the live shop and a test server.

## Building the backend image

Outside Docker, build with `pnpm build` rather than `medusa build`: it also copies the pictures of the starting templates. Deploy the
backend before the store. `medusa db:migrate` adds the seven starting templates once; deleted ones do not come back.

`@tshirt-platform/shared` is a private GitHub Packages package, so the build needs a token that can read
packages. It is passed as a build secret and never stored in a layer.

```bash
GITHUB_TOKEN=$(gh auth token) docker compose --profile backend build backend
docker compose --profile backend up -d backend      # needs tshirt-backend/.env.production
```

The container runs `medusa db:migrate --execute-safe-links --execute-safe-search` and then `medusa start`, so a new
image brings its own schema. The flags keep it from stopping to ask a question nobody can answer; a change Medusa calls
unsafe is skipped and has to be run by hand.
Its health check is `GET /health`.

The store's build needs the same token in `.npmrc` (`read:packages`).

### Upgrading Medusa from 2.13 to 2.25

Needs Node 22.22 or newer outside Docker too. The migrations also rewrite existing rows (product option link ids, currency
codes, reserved quantities, refund status). The old image does not run on the migrated database, so rolling back means
restoring the backup from step 1.

`src/migration-scripts/rank-product-option-values.ts` runs with them and stores the order of sizes and colours, which 2.13
never saved. Known sizes and colours get their catalogue order. Check products with other options in the admin afterwards.

1. Back up the database.
2. Deploy the new image. Migrations run on start.
3. Run `pnpm exec medusa db:sync-links` by hand and select `product_variant_inventory_item`: it widens
   `required_quantity` from `integer` to `numeric`. No row changes value.
4. Check the store: product list, a product page, the cart. Run `pnpm smoke` on staging only, since it places a real order.

## Checklist before going live

- [ ] `JWT_SECRET` and `COOKIE_SECRET` generated (32+ characters), different per environment
- [ ] CORS lists only the real store and admin origins
- [ ] Bucket created; API token limited to that bucket; public access on (r2.dev for testing, a custom domain for production)
- [ ] Cài đặt > Lưu trữ file: "Kiểm tra kết nối" passes
- [ ] Exports made before this version deleted from the backend's disk (`static/private-*`): they were readable by anyone with the address
- [ ] Cài đặt > Thanh toán filled in, both test buttons pass, one small real transfer arrives on its order
- [ ] `RENDER_API_KEY` set on both the render service and its callers; the service is not reachable from the internet
- [ ] Backend behind exactly one reverse proxy that sets `X-Forwarded-For` (Medusa trusts one hop). With none, or two, the rate limiters see the wrong address
- [ ] `medusa db:migrate` run; `pnpm seed` only on a new empty database
- [ ] Admin user created (`pnpm medusa user -e <email> -p <password>`) with a strong password
- [ ] Publishable API key created in the admin and set in the store's environment
- [ ] Shipping options and prices exist for the region (the seed creates three flat rates)
- [ ] Products carry `print_config` (`pnpm exec medusa exec ./src/scripts/backfill-print-config.ts` fills it for the products of the seed and adds a print setup where there is none; what an admin set is kept. **Polo fronts become a 9 x 9 cm chest logo**, since the buttons are in the way of a larger print; change it per product if that is not wanted. Products made in the admin are not touched: open each one and save its "Cấu hình in")
- [ ] Mockups uploaded **and approved** in the admin (Product > Cấu hình in). Without an approved one, previews use the flat drawing
- [ ] The seven starter mockups install themselves on the first start of `tshirt-render`. Check their photo licences and model releases, and delete what is not cleared with `DELETE /admin/mockups/:id` (the admin page only takes a photo off one product). Deleted ones do not come back
- [ ] Coming from the old preview templates: `data/templates` is not read any more. Pick mockups again for every product that lists old ids
- [ ] `pnpm smoke` passes against staging
- [ ] A backup has been taken and restored once (see below)

## Backups

**Database.** `tshirt-backend/scripts/backup-db.sh [dir]` writes a compressed `pg_dump` and checks it can be
read back with `pg_restore --list`. Run it nightly and copy the file off the database's disk, for example
into a second R2 bucket. Keep about 14 daily and 8 weekly copies. If Postgres is managed (Neon, RDS,
Supabase), turn on its point-in-time recovery as well. Restore into a scratch database first:

```bash
createdb tshirt_restore && pg_restore --no-owner -d tshirt_restore backups/tshirt_db-<stamp>.dump
```

**Design files.** They are the customer's artwork and the source of every print. Turn on R2 object
versioning or a lifecycle rule that keeps deleted objects for 30 days. Designs that never became an
order are not cleaned up yet: a later job can delete `designs/*` older than N days whose id appears in
no order.

**Mockups.** The render service keeps them on its `/data` volume (`tshirt_renderdata`). Back that volume up
too: uploading the photos again would lose the meshes, corrections and approvals.

## Scaling notes

- The rate limiters (design upload, order lookup) count in memory per backend instance. With several
  instances, each keeps its own count; move them to Redis before scaling out.
- Medusa runs subscribers in the same process, so a second backend instance also handles events: keep
  Redis (`REDIS_URL`) as the event bus in production.
