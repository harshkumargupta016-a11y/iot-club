# Contributing

## 1. Local Development Workflow

1. Ensure Node.js `>= 20` and `pnpm` (`12.x`) are installed.
2. Install dependencies and start the local MongoDB Replica Set:
   ```bash
   pnpm install
   pnpm db:up
   ```
3. Copy `.env.example` to `.env`, configure secrets, sync indexes (`pnpm --filter api db:sync-indexes`), and run `pnpm dev`.
4. Keep changes scoped to their domain:
   - Shared schemas, enums, and DTO types live in `packages/shared/src/`.
   - Backend routes stay thin (`apps/api/src/routes/`); business logic, RBAC, transactions, and audit logging belong in `apps/api/src/services/`.
   - Portal styles belong in the matching module under `apps/web/src/features/portal/styles/` (never append feature CSS directly to `portal.css`).
   - Use semantic `hsl(...)` tokens in `apps/web/src/` (zero raw hex/rgb/rgba colors outside `tokens.css`, zero `animate-bounce`, `TODO`, `FIXME`, `any`, `@ts-ignore`, `@ts-expect-error`, or `eslint-disable`).
5. **Multi-contributor & AI agent guardrails:**
   - Rebuild `@iot-club/shared` (`pnpm --filter @iot-club/shared build`) immediately after modifying `packages/shared/src/` so `apps/api` and `apps/web` resolve updated types/schemas.
   - Every `z.object(...)` in `packages/shared/src/schemas/` must use `.strict()`.
   - Keep modules focused (target `<= 400` lines) with zero circular imports across `packages/shared`, `apps/api`, and `apps/web`.
   - Keep DTO mappers defensive when reading existing MongoDB documents (handle missing optional/newly-required legacy fields or pair schema changes with an idempotent backfill in `db:sync-indexes`).

## 2. Commit Format

Use Conventional Commits with a concise scope and imperative summary:

```text
<type>(<scope>): <short description>
```

Examples:
- `feat(shared,api): add hackathon slug resolution, postRegistrationMessage, and socket privacy`
- `feat(web): add /events/hack-the-things page, align modals, and polish UX`
- `fix(security): harden JWT pinning, logo uploads, auth rate limits, and deps`
- `test(e2e): add Playwright smoke suite with isolated test server`

## 3. Required Verification Before Opening a PR

Run all checks from the repo root and confirm zero errors or skipped tests:

```bash
pnpm --filter @iot-club/shared build
pnpm -r typecheck
pnpm -r lint
pnpm -r test
pnpm -r build
npx knip
pnpm --filter web test:e2e
```

If you modify formatting-sensitive files, also verify:

```bash
pnpm format:check
```

## 4. Git & PR Workflow (`protect-main`)

With `protect-main` active on `main`, every change (from developers or AI agents) must go through a Pull Request:

1. **Start every task on a fresh branch** (never work directly on `main` — direct pushes are rejected):
   ```bash
   git checkout main
   git pull
   git checkout -b feat/short-description   # or fix/..., chore/..., docs/...
   ```
2. **Code & verify locally before pushing:**
   If anything in `packages/shared/src/` changed, rebuild `@iot-club/shared` first:
   ```bash
   pnpm --filter @iot-club/shared build
   ```
   Then run the full verification gate:
   ```bash
   pnpm -r typecheck && pnpm -r lint && pnpm -r test && pnpm -r build && npx knip
   ```
3. **Commit & push your branch** using Conventional Commits:
   ```bash
   git add <files>
   git commit -m "feat(events): add something"
   git push -u origin feat/short-description
   ```
4. **Open a PR & merge:**
   - Open a PR into `main` (`.github/pull_request_template.md` auto-populates the checklist).
   - Wait for **`Typecheck, Lint, Test & Build`** to pass (and Code Owner review if enabled).
   - Click **Squash and merge** on GitHub and delete the merged remote branch.
   - When `main` updates, `deploy_api` in `.github/workflows/ci.yml` triggers Render automatically (when `RENDER_DEPLOY_ENABLED=true`).
5. **Sync local `main` & clean up:**
   ```bash
   git checkout main
   git pull
   git branch -d feat/short-description
   ```

### Parallel Agents & Devs

- **One feature/fix = one branch:** Do not have two people or agents editing the same area on one branch.
- **Coordinate high-contention files:** Keep PRs small when touching `apps/web/src/App.tsx`, `apps/web/src/components/layout/app-nav-config.ts`, `packages/shared/src/index.ts`, or `apps/api/src/app.ts`, and rebase onto `main` (`git fetch origin && git rebase origin/main`) if `main` moved ahead.
