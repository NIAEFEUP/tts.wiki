# Deployment

> How the two images are built, what runs inside them, and the release/rollback flow.
> **Status: current.** Platform-side rollout is owned by Niployments; this page covers the repo side.

## Topology

```
GitHub Actions (push to main / develop / beta)
        │  build + push images
        ▼
Niployments registry
        │  deploy
        ├── tts-fe  (nginx, port 80)  ──▶  https://<origin>/
        └── tts-be  (Bun, port 3000)  ──▶  https://<origin>/api/*
                                              │
                                              └──▶ PostgreSQL
```

- The frontend is served at the origin root.
- The backend is mounted by the platform under **`/api`**; the app declares routes under `/v1`, so
  the public path is `/api/v1/…`.
- The frontend and API share an origin in production. nginx does **not** proxy `/api`; the platform
  routes it to the backend container.
- `/feedback` stays on the frontend origin and is proxied by nginx to Sentry.

## Building the images

One multi-stage `Dockerfile` at the repo root:

```bash
docker build --target backend-prod  -t tts-be .
docker build --target frontend-prod -t tts-fe .
```

| Stage | What it does |
| --- | --- |
| `deps` | `bun install --frozen-lockfile` for `tts-be` + `tts-fe` |
| `backend-build` | copies backend source + migrations, runs `bun run contract:emit` |
| `backend-prod-deps` | production-only install for `tts-be` |
| `backend-prod` | copies production deps + source incl. generated contract, runs as `bun` |
| `frontend-build` | builds **on top of `backend-build`**, because the SPA typechecks against `tts-be` |
| `frontend-prod-build` | decodes `TTS_FE_VARS_CONTENT` (or copies `.env`) and runs `bun run build` |
| `frontend-prod` | nginx + `apps/frontend/build` + `nginx.tts.conf` |

Two build-time dependencies matter:

- **The contract must be emitted** before anything imports the Prisma client. The backend stage does
  it; the frontend stage inherits the result.
- **Frontend config is baked in.** `VITE_*` values are inlined by Vite at build time; changing one
  requires a new image, not a restart.

## What runs

### Backend

```text
NODE_ENV=production
PORT=3000
USER bun
CMD bun --bun x varlock run -- bun --tsconfig-override tsconfig.lib.json src/main.ts
```

- **varlock validates the environment at boot**; a missing required variable (`DATABASE_URL`) stops
  the container instead of failing on the first request.
- Bun runs the TypeScript entry directly; there is no compiled `dist` server in the image.
- The database client is **lazy**: the process boots without a connection, and `/health` answers even
  if PostgreSQL is down. A health check is not a database check.
- `PUBLIC_API_PREFIX` defaults to `/api` when `NODE_ENV=production`; it is used only for
  browser-visible URLs such as the compat login redirect.

### Frontend

```text
nginx:alpine, port 80
root /usr/share/nginx/html   (the Vite build output)
```

`nginx.tts.conf`:

- `try_files $uri $uri/ /index.html` — SPA deep links and refreshes work;
- `location = /feedback` — Sentry envelope tunnel;
- 1-year cache for `.js`/`.css`, 1 month for media;
- requests with a file extension are served as files, not the SPA shell.

The Sentry ingest URL is hardcoded in `nginx.tts.conf`. Changing the Sentry project means changing both
the nginx proxy target and `VITE_APP_SENTRY_DSN` (plus the tunnel in `index.tsx`).

## Release flow

```text
1. PR → CI (typecheck, tests, lint, SDK drift)
2. merge to the branch
3. deploy workflow builds tts-fe + tts-be and uploads them to Niployments
4. platform rolls the services out
5. run database migrations (separate release step)
6. verify /health, login, a catalog read
```

Details:

- **Migrations are not automatic.** The API does not run them at boot. Run `bun run migrate` against
  the environment's `DATABASE_URL` as an explicit release step; preview with `bun run migrate:show`.
- **Frontend config is immutable per image.** `TTS_FE_VARS_CONTENT` must set `VITE_APP_PROD=true` and
  the environment's `VITE_APP_BACKEND_URL`.
- **Backend config is read at boot.** Changing a secret or `ALLOWED_ORIGINS` requires a restart/
  redeploy of the backend container.
- **Verify the mount**: `/api/v1/...` must answer on the same origin as the SPA; if it 404s, the
  platform route or `PUBLIC_API_PREFIX` is wrong.

## Rollback

- **Image rollback:** redeploy the previous `tts-fe` / `tts-be` image from Niployments.
- **Schema compatibility:** a rollback is only safe if the old code works with the current schema.
  Migrations are forward-planned; if the schema changed incompatibly, roll forward with a fix instead.
- **Database restore:** a last resort; use the platform/backup procedure and then `bun run db:verify`.
- **Never** use `db:update` or `db:seed` to “fix” a deployed database — no history and total
  truncation respectively.

## Local image checks

```bash
# build both production images
docker build --target backend-prod  -t tts-be .
docker build --target frontend-prod -t tts-fe .

# frontend prod image on :3100 → nginx :80
cd apps/frontend
touch .env                 # TTS_FE_DOTENV_FILE for the local build
./build.sh prod
./prod.sh
```

The optional `apps/frontend/docker-compose.yaml` also defines a dev target on `:3100` for testing the
image with hot reload.

## Failure modes

| Symptom | Likely cause |
| --- | --- |
| `/api/v1/...` 404 on the deployed origin | platform mount missing, or `PUBLIC_API_PREFIX` / `VITE_APP_BACKEND_URL` disagree |
| Browser blocks requests / cookie not sent | `ALLOWED_ORIGINS` does not include the frontend origin, or cookie `Secure`/scheme mismatch |
| Login redirects to the wrong place | `OIDC_REDIRECT_URI` or `FRONTEND_URL` wrong for this environment |
| Container exits immediately | varlock validation failed (missing/invalid env var) |
| `/health` is 200 but data calls fail | database unreachable — health does not touch it |
| Refreshing a deep link 404s | nginx SPA fallback missing/overridden |
| Old frontend after deploy | browser/CDN cache; hashed assets are safe, `index.html` should not be cached long |
| Sentry events missing | `/feedback` proxy or DSN changed in only one place |

## Security notes

- The backend image runs as the non-root `bun` user.
- Secrets arrive as runtime environment variables; they are not baked into the frontend image.
- `TTS_FE_VARS_CONTENT` is base64, not encryption; only public `VITE_*` config belongs there.
- `.env` files are not copied into the backend production image; varlock reads the injected env.
- The database is never exposed by the app; only the API process talks to it.

## See also

- [Environments](Environments) — branch→environment mapping and variables
- [CI](CI) — what runs before the deploy workflow
- [Contract & migrations](Contract-&-Migrations) — the migration release step
- [Diagnostics](Diagnostics) — database failures after a deploy
- *Monitoring* 🚧 · *Runbooks* 🚧

---

*Last verified: 2026-11-02*
