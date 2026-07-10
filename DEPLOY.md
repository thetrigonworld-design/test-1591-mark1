# Deploying Mboost — Cloudflare Pages + Stripe

The site is static HTML/CSS/JS plus two serverless functions in `functions/api/`
(Cloudflare Pages picks that folder up automatically — no build step, no framework).

Until Stripe keys are configured, checkout automatically runs in **demo mode**
(orders saved locally, no payment), so you can deploy first and wire Stripe after.

## 1. Put the site on GitHub

1. Create a repo (e.g. `mboost-site`) at github.com.
2. Upload the contents of this `mboost/` folder — `index.html` at the repo
   root, with `assets/` and `functions/` beside it. (Don't upload `builds/`.)

## 2. Cloudflare Pages

1. Sign up / log in at dash.cloudflare.com → **Workers & Pages** → **Create** →
   **Pages** → **Connect to Git** → pick your repo.
2. Build settings: framework preset **None**, build command **empty**,
   output directory **/** (root). Deploy.
3. You get `your-project.pages.dev` immediately. Every git push auto-deploys.

### Custom domain
Pages project → **Custom domains** → add your domain. If you also buy the
domain at Cloudflare (Registrar, at-cost pricing), DNS is wired automatically.
After that, update `sitemap.xml`, `robots.txt`, and `BRAND_TLD` in
`assets/app.js` to the real domain.

## 3. Stripe

1. Create your account at stripe.com and complete business verification.
   Describe the business as a **content marketing agency selling campaign
   packs** — consistent with the site.
2. **Developers → API keys** → copy the **Secret key** (`sk_test_...` first;
   switch to `sk_live_...` when going live).
3. Cloudflare Pages project → **Settings → Variables and Secrets** → add
   (type: Secret, environment: Production):
   - `STRIPE_SECRET_KEY` = your secret key
4. Redeploy (Deployments → Retry, or push any commit). Checkout now redirects
   to Stripe's hosted payment page. Test with card `4242 4242 4242 4242`,
   any future date, any CVC.

## 4. Stripe webhook (marks orders paid, server-side)

1. Stripe Dashboard → **Developers → Webhooks → Add endpoint**.
2. URL: `https://YOUR-DOMAIN/api/webhook` — event: `checkout.session.completed`.
3. Copy the **Signing secret** (`whsec_...`) and add it in Cloudflare as
   secret `STRIPE_WEBHOOK_SECRET`. Redeploy.

## 5. Optional now, useful later: order storage (KV)

For a real admin panel / order API:

1. Cloudflare dashboard → **Storage & Databases → KV** → create namespace `ORDERS`.
2. Pages project → **Settings → Bindings** → add KV binding, variable name
   `ORDERS`, select the namespace.

The webhook then stores every paid order under `order:<id>`. A future
`/api/orders` admin endpoint (or a D1 SQL database, if you outgrow KV) can
read these — that's the "more complex things later" path, no re-hosting needed.

## How the pieces talk

```
order.html  ── POST /api/checkout ──▶  functions/api/checkout.js
                                        · validates platform/goal/pack
                                        · prices SERVER-side (client never sets price)
                                        · creates Stripe Checkout Session
            ◀── { url } ──────────────  redirects customer to Stripe

Stripe ──── POST /api/webhook ───────▶ functions/api/webhook.js
                                        · verifies signature (HMAC)
                                        · stores paid order in KV (if bound)

Stripe ──── success_url ────────────▶ order.html?paid=1&oid=…  → success screen
```

## When you change pricing

Prices live in **two places** — keep them in sync:
- `assets/app.js` → `PLATFORM_CONFIG` (what the customer sees)
- `functions/api/checkout.js` → `PRICING` (what Stripe actually charges)

The server-side copy is what protects you from someone editing prices in
their browser.

## Coupons

Defined in both `assets/app.js` and `functions/api/checkout.js`
(`COUPONS = { HELLOWORLD: 0.20, LAUNCH50: 0.50 }`). Edit both together.
