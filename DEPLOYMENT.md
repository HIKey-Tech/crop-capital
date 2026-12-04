# Deploying CropCapital on Dokploy (Contabo VPS)

CropCapital runs as **two Dokploy applications** built from this repository, plus **MongoDB**:

| Service | What it is | Dockerfile | Container port |
|---|---|---|---|
| `cropcapital-backend` | Express API (`/api/*`, health check on `/`) | `apps/backend/Dockerfile` | `5000` |
| `cropcapital-frontend` | Vite/React single-page app served by nginx | `apps/frontend/Dockerfile` | `80` |
| MongoDB | Database | Your existing MongoDB Atlas cluster (recommended), or a Dokploy MongoDB service | `27017` |

The layout matches the old Vercel + Render setup: the site and the API sit on separate subdomains.

```
browser ──https──▶ Traefik ──www.cropcapitals.com──▶ cropcapital-frontend:80   (static files)
                           └──api.cropcapitals.com──▶ cropcapital-backend:5000 ──▶ MongoDB
```

Login uses a bearer token held in the browser (no cookies), so separate domains work as they did before.

> **Domains below are examples.** These steps use `www.cropcapitals.com` for the site and `api.cropcapitals.com` for the API. Replace them with your real domains everywhere.

---

## 0. Before you start

- **Dokploy is installed** on the Contabo VPS, and you can log in to its dashboard (`http://<VPS-IP>:3000` until you give it a domain).
- **RAM:** 2 GB is enough for CropCapital. If the VPS also runs other apps (Sparktool), check that there is spare memory for the frontend build (about 1–2 GB while building).
- **Commit and push this repo's deployment files** (`apps/backend/Dockerfile`, `apps/frontend/Dockerfile`, `apps/frontend/nginx.conf`, `.dockerignore`, this file) to the branch you deploy, normally `main`. Dokploy builds from Git, not from your laptop.
- **DNS:** add two `A` records pointing to the VPS public IP:
  - `www.cropcapitals.com → <VPS IP>` (plus the bare `cropcapitals.com` if you use it)
  - `api.cropcapitals.com → <VPS IP>`

  Do this early, because Let's Encrypt can't issue certificates until DNS resolves. If you use Cloudflare, set the records to **DNS only** (grey cloud), at least until the certificates are issued.
- **Collect the secrets** from the old Render dashboard (Environment tab): `MONGO_URI`, `JWT_SECRET`, `PAYSTACK_SECRET_KEY`, `PAYSTACK_PUBLIC_KEY`, `EMAIL_*`, `CLOUDINARY_*`, `TENANT_HEADER_SECRET`.
  **Reuse the same `JWT_SECRET`**, or every logged-in user is signed out and pending invite/activation links stop working.

---

## 1. Create a project

Dokploy → **Projects** → **Create Project** → name it `cropcapital`.

## 2. Connect GitHub (skip if already done for Sparktool)

Dokploy → **Settings → Git → GitHub** → **Create GitHub App**, and install it on the `HIKey-Tech` organisation (or at least on the `crop-capital` repository).

---

## 3. Database

### Option A (recommended): keep the existing MongoDB Atlas cluster

- Use the same `MONGO_URI` as Render. All users, farms, investments and the `cropcapital` tenant carry over.
- In Atlas → **Network Access**, add the **Contabo VPS public IP**. Without it, the backend can't connect and the container keeps restarting (logs show `❌ MongoDB connection failed`).

### Option B: new MongoDB inside Dokploy

Only for a fresh start, since this option begins with an empty database.

1. In the project: **Create Service → Database → MongoDB**. Set a user and password, then **Deploy**.
2. Copy the **Internal Connection URL** and add the database name, e.g. `mongodb://user:pass@cropcapital-mongo-xxxx:27017/cropcapital?authSource=admin`.
3. After the backend is up, create the tenant (see step 7).

---

## 4. Backend application

In the project: **Create Service → Application** → name `cropcapital-backend`.

**General tab → Provider**
- Provider: **GitHub**, repository `crop-capital`, branch `main`
- Build Type: **Dockerfile**
- Docker File: `apps/backend/Dockerfile`
- Docker Context Path: `.`
- Watch Paths (optional, so frontend-only commits don't rebuild the API): `apps/backend/**`, `pnpm-lock.yaml`

**Environment tab** (runtime variables):

```env
NODE_ENV=production
PORT=5000

MONGO_URI=<from Render / Atlas>
JWT_SECRET=<SAME value as Render>

PAYSTACK_SECRET_KEY=<sk_live_...>
PAYSTACK_PUBLIC_KEY=<pk_live_...>

# Email is sent through the Resend HTTP API: EMAIL_PASS is the Resend API key
EMAIL_HOST=smtp.resend.com
EMAIL_PORT=465
EMAIL_USER=resend
EMAIL_PASS=<re_...>
EMAIL_FROM=<noreply@your-verified-domain>

CLOUDINARY_CLOUD_NAME=<...>
CLOUDINARY_API_KEY=<...>
CLOUDINARY_API_SECRET=<...>

# Public site URL, used in emails and Paystack redirects. No trailing slash.
FRONTEND_URL=https://www.cropcapitals.com

# Every origin the site is served from, comma-separated. REQUIRED: the server will not start without it.
ALLOWED_ORIGINS=https://www.cropcapitals.com,https://cropcapitals.com

# Tenancy
TENANCY_STRICT_MODE=true
TENANT_HEADER_SECRET=<same as Render, or leave out>
TENANT_CACHE_TTL_SECONDS=30
```

Leave out `DEFAULT_TENANT_SLUG` (it is ignored in production) and `PLATFORM_ROOT_DOMAIN` (only needed for `<tenant>.cropcapitals.com` subdomain tenants).

**Domains tab → Add Domain**
- Host: `api.cropcapitals.com`
- Path: `/`
- Container Port: `5000`
- HTTPS: **on**, Certificate: **Let's Encrypt**

Click **Deploy**. In **Logs** you should see:

```
✅ MongoDB connected
Server running on port 5000
```

Check: `https://api.cropcapitals.com/` returns `{"status":"CropCapital Backend running"}`.

---

## 5. Frontend application

In the project: **Create Service → Application** → name `cropcapital-frontend`.

**General tab → Provider**
- Provider: **GitHub**, repository `crop-capital`, branch `main`
- Build Type: **Dockerfile**
- Docker File: `apps/frontend/Dockerfile`
- Docker Context Path: `.`
- Watch Paths (optional): `apps/frontend/**`, `pnpm-lock.yaml`

**Environment tab → Build-time Arguments.** These must go in **build-time arguments**, not only the normal environment, because Vite bakes them into the JavaScript at build time:

```env
VITE_API_BASE_URL=https://api.cropcapitals.com/api
```

(`VITE_PLATFORM_ROOT_DOMAIN` is optional. Set it only if you use subdomain tenants.)

The build fails with `VITE_API_BASE_URL build arg is required` if this value is missing. After changing it, **redeploy** for it to take effect.

**Domains tab → Add Domain** (once per hostname)
- Host: `www.cropcapitals.com` (and a second entry for `cropcapitals.com` if used)
- Path: `/`
- Container Port: `80`
- HTTPS: **on**, Certificate: **Let's Encrypt**

Click **Deploy**.

---

## 6. Point the tenant at the new API domain (important)

The backend identifies the tenant partly from the hostname it is called on. The `cropcapital` tenant's domain list currently contains the old Render hostname (`crop-capital.onrender.com`). Until you add the new API host, pages outside `/cropcapital/...` (landing page, `/login`) fail with **"Unable to resolve tenant"**.

1. Open `https://www.cropcapitals.com/login` and sign in as the **super admin**. Login works without a tenant.
2. Go to **Super Admin → Tenants** → edit **CropCapital**.
3. In **Domains**, add `api.cropcapitals.com`, then save. Keep `crop-capital.onrender.com` until Render is switched off.

If you can't reach the UI, run the script from a laptop with the repository checked out:

```bash
cd apps/backend
MONGO_URI="<production uri>" JWT_SECRET=x PAYSTACK_SECRET_KEY=x FRONTEND_URL=x ALLOWED_ORIGINS=x PORT=1 \
TENANT_DOMAINS="api.cropcapitals.com,crop-capital.onrender.com" \
pnpm patch:domains
```

(Changes take up to `TENANT_CACHE_TTL_SECONDS`, 30 s, to take effect.)

---

## 7. Fresh database only (Option B)

Create the CropCapital tenant and set its domains. Run this from a laptop with the production `MONGO_URI` (use a temporary IP allow-list or an SSH tunnel to reach the database):

```bash
cd apps/backend
MONGO_URI="<uri>" JWT_SECRET=<prod secret> PAYSTACK_SECRET_KEY=x FRONTEND_URL=x ALLOWED_ORIGINS=x PORT=1 \
CROPCAPITAL_TENANT_DOMAINS="api.cropcapitals.com" \
CROPCAPITAL_SUPER_ADMIN_EMAIL="<admin email>" \
pnpm onboard:cropcapital
```

---

## 8. Update Paystack

In the Paystack dashboard → **Settings → API Keys & Webhooks**:

- **Webhook URL:** `https://api.cropcapitals.com/api/webhooks/paystack`
- **Transfer Approval URL** (if you use it): `https://api.cropcapitals.com/api/webhooks/paystack/approve-transfer`
- If **IP whitelisting** is enabled on your Paystack account, add the Contabo VPS IP.

Without this, payments still go through, but investments and orders stay **pending**, because the webhook that marks them paid goes to the old Render server.

---

## 9. Smoke test

1. `https://api.cropcapitals.com/` returns the status JSON.
2. `https://www.cropcapitals.com/` loads. Refreshing a deep link such as `/cropcapital/dashboard` does not 404.
3. Log in as an investor and as an admin.
4. Browse farms and the marketplace. Images load from Cloudinary.
5. **Forgot password**: the email arrives, and its link points at the new domain.
6. Make a small test payment: Paystack redirects back to `/cropcapital/payment/callback`, and the investment changes from pending to completed (this proves the webhook works).

If the browser console shows CORS errors, the site origin is missing from `ALLOWED_ORIGINS`. Add it and redeploy the backend.

---

## 10. Cut over and clean up

- Once everything passes, **suspend the Render service and the Vercel projects**. Leaving them running means two copies of the backend run the stale-order cron against the same database. It is safe, but wasteful and confusing in the logs.
- Then remove `crop-capital.onrender.com` from the tenant's domains (step 6).
- Turn on **Auto Deploy** in each Dokploy app if you want every push to `main` to deploy.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Backend restarts in a loop, log says `Missing required env variable: X` | Add `X` to the backend Environment tab and redeploy. |
| `MongoDB connection failed` | VPS IP not in the Atlas Network Access list, or wrong `MONGO_URI`. |
| Frontend calls `https://www.../api` and gets HTML or a 404 | `VITE_API_BASE_URL` was not set as a **build-time** argument. Set it and redeploy. |
| `Unable to resolve tenant` on landing/login | Step 6: add the API host to the tenant's domains. |
| `Tenant context is required` | The request came from an origin missing from `ALLOWED_ORIGINS`. |
| Payments stay pending | Step 8: Paystack webhook URL still points at Render. |
| `429 Too many requests` | Rate limit is 100 requests / 15 min per IP. If you put Cloudflare (proxied) in front, every user shares Cloudflare's IPs. Use DNS-only, or ask a developer to adjust `trust proxy`. |
