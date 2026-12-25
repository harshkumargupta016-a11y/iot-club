# Deployment Guide

## 1. Environment Variables

All backend environment variables are validated at startup by `apps/api/src/config/env.ts` (startup fails immediately if any required variable is missing or malformed). Frontend environment variables are validated by `apps/web/src/lib/env.ts`.

### Backend (`apps/api`)

| Variable | Required | Default | Notes |
| :--- | :--- | :--- | :--- |
| `NODE_ENV` | No | `development` | `development`, `test`, or `production` |
| `PORT` | No | `4000` | Integer `1-65535` |
| `CORS_ORIGINS` | Yes (`CORS_ORIGIN` fallback) | - | Comma-separated valid `http://` or `https://` origins |
| `APP_BASE_URL` | Yes | - | Valid URL for frontend links in emails |
| `LOG_LEVEL` | No | `info` | `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `silent` |
| `MONGODB_URI` | Yes | - | MongoDB Atlas `mongodb+srv://...` URI (or local Replica Set URI) |
| `JWT_ACCESS_SECRET` | Yes | - | Minimum 32 characters |
| `JWT_REFRESH_SECRET` | Yes | - | Minimum 32 characters |
| `QR_SIGNING_SECRET` | Yes | - | Minimum 32 characters |
| `ACCESS_TOKEN_TTL` | No | `15m` | Access JWT lifetime |
| `REFRESH_TOKEN_TTL_DAYS` | No | `14` | Integer `1-90` |
| `COOKIE_SECURE` | No | `false` | Forced `true` when `NODE_ENV=production` |
| `CLOUDINARY_CLOUD_NAME` | Yes | - | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | - | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | - | Cloudinary API secret |
| `EMAIL_ENABLED` | No | `false` | `"true"` or `"false"` |
| `BREVO_API_KEY` | When `EMAIL_ENABLED=true` | - | Brevo REST API key |
| `EMAIL_FROM_ADDRESS` | When `EMAIL_ENABLED=true` | - | Valid sender email address |
| `EMAIL_FROM_NAME` | No | `"IoT Club"` | Sender display name |

### One-Time Admin Bootstrap CLI Variables

Used only by `pnpm --filter api bootstrap:admin`:
- `BOOTSTRAP_ADMIN_EMAIL` (valid email)
- `BOOTSTRAP_ADMIN_NAME` (2-120 chars)
- `BOOTSTRAP_ADMIN_PASSWORD` (10-128 chars)

### Frontend (`apps/web`)

| Variable | Required | Default | Notes |
| :--- | :--- | :--- | :--- |
| `VITE_API_BASE_URL` | No | `http://localhost:4000/api/v1` | Baked at Vite build time (`apps/web/vite.config.ts` reads `.env` from repo root) |

---

## 2. Production Build & Database Bootstrap

1. **Install and build:**
   ```bash
   pnpm install --frozen-lockfile
   pnpm -r build
   ```
2. **Sync MongoDB indexes** (safe, non-destructive; syncs all 15 model files via `apps/api/src/cli/sync-indexes.ts`):
   ```bash
   pnpm --filter api db:sync-indexes
   ```
3. **Bootstrap initial admin account** (run once on an empty `users` collection):
   ```bash
   pnpm --filter api bootstrap:admin
   ```
4. **Start API server:**
   ```bash
   pnpm --filter api start
   ```
5. **Serve Frontend (`apps/web/dist/`):** Configure your static host/CDN or reverse proxy to serve `index.html` for client-side routes (SPA fallback). Ensure the API sits behind a single trusted reverse proxy matching `app.set("trust proxy", 1)`.

> [!CAUTION]
> `pnpm --filter api db:reset-data -- --confirm` deletes all documents in every non-system collection except `users` and `whitelistedemails`. Always run with `--dry-run` first and verify `MONGODB_URI` before running against Atlas.

---

## 3. Continuous Integration & Deployment (`.github/workflows/ci.yml`)

- **`verify` job** (runs on `push` / `pull_request` to `main` and `workflow_dispatch`):
  - Checks forbidden patterns (`TODO`, `FIXME`, `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `:\s*any\b`, `\bas\s+any\b`, `<any>`) and raw UI colors outside `tokens.css` (`#hex`, `rgb(`, `rgba(`, `animate-bounce`).
  - Builds `@iot-club/shared`, then runs `pnpm -r typecheck`, `pnpm -r lint`, `pnpm -r test`, and `pnpm -r build`.
- **`deploy_api` job** (runs on `push` to `main` after `verify` passes, when `vars.RENDER_DEPLOY_ENABLED == 'true'`):
  - Triggers `secrets.RENDER_DEPLOY_HOOK_URL` via `curl -X POST` so Render only deploys verified builds.

---

## 4. Live Smoke-Test Checklist

After deploying to staging or production:
1. `GET /api/v1/health` returns `200` with `{ status: "ok", database: "connected" }`.
2. Public portal routes (`/`, `/events`, `/events/hack-the-things`, `/hackathons`, `/projects`) load without console errors.
3. Auth flow (`/login`, refresh cookie rotation, `/logout`) works over HTTPS with `CORS_ORIGINS` configured.
