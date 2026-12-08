# QORVA store: setup guide

Your original storefront (3D pads, bouncy animations, inspect view, clicky layer) is unchanged in look and feel. It now reads products and stock from **Supabase**, takes **prepaid-only payments through Razorpay** (UPI, cards, net banking), and runs on **Netlify** with Netlify Functions as the server.

```
Browser (public/index.html)  ──►  Netlify Functions  ──►  Supabase (Postgres, RLS, Storage)
                                        │
                                        └──►  Razorpay API / webhook,  Resend email,  WhatsApp Cloud API
Admin (public/admin/)  ── signs in with Supabase Auth, edits data under RLS, calls functions for orders/invoices
```

## What is where

| Path | Purpose |
|---|---|
| `public/index.html` | The storefront (same design, now wired to the backend) |
| `public/demo-assets.js` | Demo artwork, only used if the backend is not connected |
| `public/admin/index.html` | Admin dashboard at `/admin` |
| `netlify/functions/` | `config`, `quote`, `create-order`, `verify-payment`, `razorpay-webhook`, `track-order`, `invoice`, `admin-orders` (+ `_lib/`) |
| `supabase/schema.sql` | Tables, Row Level Security, stock/payment functions, image bucket (safe to re-run) |
| `supabase/seed.sql` | Your 4 designs, stock 25 per size, coupon `QORVA10` |
| `tests/` | `db_test.sh` (66 database checks), `functions.test.js` (40 payment/security checks) |

## Security model (what protects the money)

- **Prices never come from the browser.** The cart sends only product id, size and quantity. Postgres recomputes prices, discount, shipping and total.
- **An order is only paid after the server verifies it:** the Razorpay signature is checked with your key secret *and* the payment is fetched from Razorpay's API (amount, currency, order id and status must match). The browser's "success" is never trusted.
- **Webhook and browser confirmation share one idempotent path.** Repeats and races cannot double-deduct stock or create duplicate orders. Webhook signatures are verified against the raw body.
- **Stock is deducted inside a locked database transaction.** If two people pay for the last unit, the second order is flagged "needs attention" (refund it in Razorpay) and stock never goes negative.
- **Secrets stay on the server.** The Supabase *secret* key and Razorpay *secret* only exist in Netlify environment variables. The browser gets only the publishable key and Razorpay key id.
- **RLS:** the public can read active products, stock and settings only. Orders, payments, customers, coupons and all writes need a signed-in admin (a row in `admin_users`).
- **COD is not possible:** there is no COD option, and Razorpay Checkout is opened with UPI, card and net banking only.

## Setup (about 30 minutes, all free tiers)

### 1. Supabase (database)
1. Create a project at supabase.com (free plan). Choose the region closest to India.
2. **SQL Editor → New query:** paste `supabase/schema.sql` → Run. Then paste `supabase/seed.sql` → Run.
3. **Project Settings → API Keys:** copy the **Project URL**, the **publishable** key (`sb_publishable_…`) and the **secret** key (`sb_secret_…`). (Older projects: `anon` and `service_role` keys work the same way.)
4. **Authentication → Users → Add user:** create your admin login (email + password, tick *Auto confirm*). Then in the SQL Editor run:
   ```sql
   insert into public.admin_users (user_id, email)
   select id, email from auth.users where email = 'YOU@example.com';
   ```
5. **Authentication → Sign In / Providers:** switch off *Allow new users to sign up* so nobody else can create accounts.

### 2. Razorpay (payments)
1. Sign up at razorpay.com. **Test Mode** works immediately, with no KYC.
2. **Account & Settings → API Keys → Generate Test Key.** Save the key id and secret.
3. **Settings → Payment Methods:** enable UPI, Cards and Net Banking. Leave wallets, EMI and Pay Later off.
4. **Settings → Payment Capture:** set to **Automatic** (the code also captures an authorized payment itself as a backup).
5. After deploying (step 3), **Webhooks → Add:** URL `https://YOUR-SITE.netlify.app/.netlify/functions/razorpay-webhook`, set a secret (this is `RAZORPAY_WEBHOOK_SECRET`), and tick `payment.captured`, `payment.failed`, `order.paid`, `refund.processed`.

### 3. Netlify (hosting + functions)
1. Put this folder in a GitHub repository and use **Add new site → Import from Git** (or drag the folder into Netlify). Build settings come from `netlify.toml`, and there is no build command.
2. **Site configuration → Environment variables:** add everything from `.env.example` (at minimum the six required ones).
3. Deploy. Open `/.netlify/functions/config`. It should show `"ready": true`.
4. Add the webhook in Razorpay (step 2.5), then open `/admin` and sign in.

### 4. Order emails (Resend, free)
Create an account at resend.com and add `RESEND_API_KEY`, `MAIL_FROM` and `ADMIN_NOTIFY_EMAIL`. **Every paid order is emailed to you** with the invoice PDF attached. Emailing *customers* needs a domain you own, verified in Resend. Without one, Resend only delivers to your own address.

### 5. WhatsApp (optional, prepared)
Create a WhatsApp Business Cloud API app in Meta, get a permanent token and phone number id, and create four **approved templates** (body parameters in order):
- `qorva_order_success`: {{1}} name, {{2}} order number
- `qorva_payment_confirmed`: {{1}} name, {{2}} amount, {{3}} order number
- `qorva_order_shipped`: {{1}} name, {{2}} order number, {{3}} tracking
- `qorva_order_delivered`: {{1}} name, {{2}} order number

Then set `WHATSAPP_TOKEN` and `WHATSAPP_PHONE_NUMBER_ID`. Messages are best-effort: if WhatsApp fails, the order is not affected.

## Using the admin (`/admin`)
- **Overview:** revenue, paid / to-ship / in-transit / completed orders, low stock, orders needing attention.
- **Orders:** search and filter, see customer, address, items and Razorpay payment details, set status (processing → packed → shipped → out for delivery → delivered / cancelled), add courier and tracking link, download the invoice PDF. Customers see this live on **Track order**.
- **Products:** add, edit, hide or delete; upload images (stored in Supabase Storage); set sale price, per-size stock and price, specs, pad colours and an optional `.glb` 3D model URL. If no model URL is set, the generated 3D pad is used (the model URL path could not be tested in my environment; if a model fails to load it falls back automatically).
- **Coupons:** percent or flat, minimum order, max uses, expiry.
- Shipping threshold and fee (₹1,499 / ₹79) are rows in the `settings` table (Table Editor).

## Test Mode checklist (do this before going live)
Use Razorpay **test** keys. Test UPI: `success@razorpay` (success) and `failure@razorpay` (failure). Test card: `4111 1111 1111 1111`, any future expiry, any CVV, any OTP.
1. Add a pad → checkout → pay with test UPI. You should land on "Payment received" and get an email.
2. In `/admin → Orders` the order shows **paid / processing**, and stock dropped by the quantity.
3. Pay with the failure UPI. The order stays unpaid and stock is unchanged.
4. Apply `QORVA10`. The discount appears and the Razorpay amount matches the total.
5. Set the order to **Shipped** with tracking, then check **Track order** on the site and the shipped email.
6. Download the invoice from the admin.
7. In Razorpay → Webhooks, resend an event. Nothing should change (no double stock deduction).
8. Switch to live keys (needs Razorpay KYC), update the webhook secret and redeploy.

Run the automated tests anytime (needs a local Postgres 16): `bash tests/db_test.sh`, and `node tests/functions.test.js` with the `PG*` variables used in the test header.

## Costs and limits (check current pricing before launch)
| Service | Free tier | Unavoidable cost |
|---|---|---|
| Netlify | Free plan (functions included, with monthly limits) | none for a small store |
| Supabase | Free plan, with 500 MB database, 1 GB file storage. **Free projects pause after about a week with no activity** (restore from the dashboard; a paid plan or a simple weekly ping avoids it). | none at small scale |
| Razorpay | No setup fee. Test Mode is free. | **Per-transaction fee**, about 2% plus 18% GST on the fee for UPI/cards. The standard KYC and activation fee applies. Confirm current offers on razorpay.com. |
| Resend | 3,000 emails per month, 100 per day | a domain name (~₹500–800 a year) to email customers |
| WhatsApp Cloud API | Limited free conversations | Meta charges per conversation beyond the free allowance |
| Shipping | n/a | Courier charges (Shiprocket, Delhivery and similar) are per shipment |

## Known limits
- Invoices use plain "Rs." and Latin characters (the standard PDF fonts have no ₹ glyph). They show an invoice number, not a GST tax breakdown. If you are GST-registered, ask your accountant for the required format.
- Refunds are done in the Razorpay dashboard. The `refund.processed` webhook then marks the order refunded; tick "put the items back in stock" when cancelling if needed.
- The shipping fee and free-shipping threshold are global, not per product.
