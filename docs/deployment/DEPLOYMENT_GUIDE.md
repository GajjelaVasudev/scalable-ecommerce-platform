# OMIZON Deployment Guide (Budget-Friendly Stack)

**Target Stack:**
- **Frontend:** Vercel (Free Hobby Plan) — Root: `Frontend_Ecommerce`
- **Backend:** Render (Free Web Service) — Root: `Backend`
- **Database:** MongoDB Atlas (Free M0 Shared Cluster)
- **Payments:** Razorpay Test Mode

> **Status:** Deployment configuration files (`render.yaml`, `Frontend_Ecommerce/vercel.json`) and production CORS/cookie patches are prepared in the repository. Live deployment requires your Render, Vercel, MongoDB Atlas, and Razorpay Test accounts/credentials.

---

## 1. Public URLs (Fill After Deploying)

| Service | URL |
|---|---|
| **Frontend (Vercel)** | `https://<your-vercel-app>.vercel.app` |
| **Backend (Render)** | `https://<your-render-service>.onrender.com` |
| **Backend Health Check** | `https://<your-render-service>.onrender.com/health` |
| **Backend Readiness Check** | `https://<your-render-service>.onrender.com/ready` |
| **Razorpay Webhook Endpoint** | `https://<your-render-service>.onrender.com/api/payments/webhook` |

---

## 2. Database Configuration (MongoDB Atlas — Free M0)

1. Log in to [MongoDB Atlas](https://cloud.mongodb.com/) and create (or reuse) a **Free M0** cluster.
2. Create a database user with read/write permissions on the `ecommerce` database.
3. Under **Network Access**, add `0.0.0.0/0` (Allow Access from Anywhere) because Render free-tier services use dynamic outbound IPs.
4. Copy the **Drivers (Node.js)** SRV connection string and append the database name:
   `mongodb+srv://<username>:<password>@<cluster>.mongodb.net/ecommerce?retryWrites=true&w=majority`
   *(Never commit or share your actual database password.)*

> **Note on Redis:** `Backend/src/config/redis.js` gracefully degrades if `REDIS_URL` is omitted or unreachable. You can omit `REDIS_URL` on Render free tier, or optionally attach a free Upstash Redis URL (`rediss://...`).

---

## 3. Environment Variable Checklist

### A. Render Backend Environment Variables (`Backend`)

| Variable | Purpose | Required | Value / Guidance |
|---|---|---|---|
| `NODE_ENV` | Enables production error handling & secure cookies | Yes | `production` |
| `PORT` | HTTP port bound by Express | Auto | Provided automatically by Render |
| `MONGODB_URI` | MongoDB Atlas connection string | **Yes (You provide)** | `mongodb+srv://...` |
| `JWT_SECRET` | Signs/verifies auth JWTs (min 32 chars) | **Yes (Generate/Provide)** | Random 32+ char secret |
| `CORS_ORIGIN` | Allowed frontend origin(s) for CORS + credentials | **Yes (You provide)** | `https://<your-vercel-app>.vercel.app` (comma-separated if multiple) |
| `COOKIE_SAME_SITE` | Cross-origin cookie policy for Vercel ↔ Render | Yes | `none` |
| `RAZORPAY_KEY_ID` | Razorpay Test Mode Key ID | **Yes (You provide)** | `rzp_test_...` |
| `RAZORPAY_KEY_SECRET` | Razorpay Test Mode Key Secret | **Yes (You provide)** | From Razorpay Dashboard (Test Mode) |
| `RAZORPAY_WEBHOOK_SECRET` | Verifies `/api/payments/webhook` raw-body signatures | **Yes (You provide)** | From Razorpay Webhook Settings (Test Mode) |
| `REDIS_URL` | Optional Redis cache & distributed rate limiting | Optional | Omit for free tier (graceful degradation) or use Upstash `rediss://...` |
| `RETURN_WINDOW_DAYS` | Optional override for customer return eligibility window | Optional | Defaults to `returnPolicy.config.js` value |

### B. Vercel Frontend Environment Variables (`Frontend_Ecommerce`)

| Variable | Purpose | Required | Value / Guidance |
|---|---|---|---|
| `VITE_API_BASE_URL` | Backend API base URL used by `src/services/api.ts` | **Yes (You provide)** | `https://<your-render-service>.onrender.com/api` *(must include `/api`, no trailing slash)* |

---

## 4. Deployment Configuration & Steps

### Step 1: Deploy Backend on Render
1. Push the branch `integration/backend-complete` (after reviewing & authorizing commit of the deployment prep files).
2. In [Render Dashboard](https://dashboard.render.com/), click **New +** → **Blueprint** (to use `render.yaml`) OR **Web Service** and connect `GajjelaVasudev/scalable-ecommerce-platform` (`integration/backend-complete`).
3. Confirm settings:
   - **Root Directory:** `Backend`
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/health`
   - **Instance Type:** `Free`
4. Add the Render environment variables from Section 3A (initially set `CORS_ORIGIN` to a placeholder, then update it once Vercel gives you the frontend URL).
5. Verify `https://<your-render-service>.onrender.com/health` returns `200 OK` and `/ready` returns `{"status":"ready","database":"connected",...}`.

### Step 2: Deploy Frontend on Vercel
1. In [Vercel Dashboard](https://vercel.com/new) (or run `npx vercel login` locally), import `GajjelaVasudev/scalable-ecommerce-platform`.
2. Set **Root Directory** to `Frontend_Ecommerce`.
3. Confirm build settings:
   - **Framework Preset:** `Vite`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add `VITE_API_BASE_URL=https://<your-render-service>.onrender.com/api` in Vercel Environment Variables.
5. Deploy. `Frontend_Ecommerce/vercel.json` ensures nested React Router routes (`/account/returns`, `/seller/returns`, `/admin/returns`, `/orders/:id`) resolve cleanly on refresh.
6. Copy the deployed `https://<your-vercel-app>.vercel.app` URL and set it as `CORS_ORIGIN` in Render, then redeploy/restart Render.

### Step 3: Configure Razorpay Test Mode Webhook
1. Open [Razorpay Dashboard](https://dashboard.razorpay.com/) in **Test Mode**.
2. Go to **Account & Settings → Webhooks → Add New Webhook**.
3. **Webhook URL:** `https://<your-render-service>.onrender.com/api/payments/webhook`
4. **Secret:** Set a strong secret and save the exact same value in Render as `RAZORPAY_WEBHOOK_SECRET`.
5. **Active Events:** Select payment capture/failure events (`payment.captured`, `payment.failed`) and refund events (`refund.processed`, `refund.failed`).

---

## 5. File Storage Limitation (Important)

- `Backend/src/services/storage.service.js` currently writes avatars (`/uploads/avatars/...`) and return evidence (`/uploads/returns/...`) to **ephemeral local disk**.
- **Limitation:** On Render's Free tier, local disk files are **wiped on every redeploy, restart, or spin-down**. Additionally, relative `/uploads/...` URLs stored in MongoDB will not resolve from the Vercel origin without a backend origin prefix or object storage URLs.
- **Recommended Lowest-Cost Production Solution:** **Cloudflare R2** (10 GB/month free, zero egress fees, S3-compatible) or **Cloudinary** free tier. `storage.service.js` already documents the `STORAGE_PROVIDER=s3`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, and `AWS_REGION` variables for future S3/R2 adapter wiring.

---

## 6. Post-Deployment Smoke-Test Checklist

Run these checks once both Render and Vercel are live:
- [ ] `GET https://<backend>/health` returns `200 OK`
- [ ] `GET https://<backend>/ready` shows `database: "connected"`
- [ ] Public storefront loads on `https://<frontend>` and products list from backend
- [ ] Refreshing nested routes (`/account/returns`, `/orders`, `/seller/returns`) returns `200` (no 404)
- [ ] Register / Login sets HTTP-only `token` cookie (`SameSite=None; Secure`) and `/api/auth/me` succeeds
- [ ] Protected routes (`/account/*`, `/seller/*`, `/admin/*`) block unauthenticated/unauthorized users
- [ ] Cart, Checkout (Razorpay Test Mode), Order History, Wishlist, Notifications, and Return Request creation succeed

---

## 7. Future Redeployment

- **Automatic:** Pushing to `integration/backend-complete` (once connected in Render & Vercel) triggers automatic redeploys for both services.
- **Manual:** Use **Manual Deploy → Deploy latest commit** in Render, or **Redeploy** in Vercel.
