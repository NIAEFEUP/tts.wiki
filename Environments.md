> Where TTS runs, which branch deploys where, and which variables each environment needs.
> **Status: current.** Exact per-branch URLs live in Niployments; this page documents the repo side.

## At a glance

| Environment | Frontend | API | Database |
| --- | --- | --- | --- |
| **Local (host)** | `http://localhost:3100` (Vite) | `http://localhost:3000` | `127.0.0.1:5434` (Docker) |
| **Local (Docker)** | `http://localhost:3100` (dev or nginx prod target) | host backend or container | compose volume |
| **PR preview** | Netlify `tts-fe-preview` | whatever the preview's `VITE_APP_BACKEND_URL` points at | — |
| **Branch deployments** | Niployments, per GitHub environment | Niployments, mounted at `/api` | `DATABASE_URL` per environment |
| **Production** | <https://tts.niaefeup.pt> | `https://tts.niaefeup.pt/api/v1` | production `DATABASE_URL` |

The public API path is always **`/api/v1/…`** in deployed environments. The app declares routes under
`/v1`; Niployments adds `/api`.

## How a deployment is selected

`.github/workflows/niployments.yaml` runs on pushes to **`main`**, **`develop`** and **`beta`**. For
each branch it:

1. uses the GitHub environment named after the branch (`name: ${{ github.ref_name }}`);
2. builds the `frontend-prod` and `backend-prod` Docker targets from the root `Dockerfile`;
3. uploads both images to the Niployments registry.

That means each branch has its **own environment secrets and variables** in GitHub. The workflow does
not contain URLs or credentials; they come from the environment.

The frontend image receives its config through a **base64 `.env`**:

```text
TTS_FE_VARS_METHOD=content-var
TTS_FE_VARS_CONTENT=<base64 of the environment's .env>
```

The decoded file must set at least:

```dotenv
VITE_APP_PROD=true
VITE_APP_BACKEND_URL=https://<environment-origin>/api
```

If `VITE_APP_BACKEND_URL` is omitted in a production build, the client falls back to
`${window.location.origin}/api` — fine only when the frontend and API share an origin.

### PR previews

`.github/workflows/deploy.yaml` runs on pushes to `develop` and on pull requests. It waits for the
**Netlify** preview (`tts-fe-preview`), then comments the URL on the PR. Netlify uses the
`apps/frontend/netlify.toml`: `npm run build`, publish `build`, SPA redirect to `/index.html`.

### Sentry labels

`.github/workflows/sentry.yaml` creates a release on `main` and `develop`:

| Branch | Sentry environment |
| --- | --- |
| `main` | `production` |
| anything else in the workflow (`develop`) | `staging` |

The release uploads `./build` sourcemaps. The app itself chooses `environment` from
`VITE_APP_PROD` in `index.tsx`.

## Local development

```bash
docker compose up -d --wait     # PostgreSQL 16 on 127.0.0.1:5434
cd apps/frontend && bun run dev # Vite on :3100
cd apps/backend  && bun run dev # Elysia on :3000
```

- The frontend sends credentialed requests to `:3000`; the backend allows `http://localhost:3100` via
  `ALLOWED_ORIGINS`.
- OIDC redirect: `http://localhost:3000/v1/auth/callback`.
- Dev login is enabled (`DEV_LOGIN_ENABLED=true`) and does not need OIDC credentials.
- Database defaults: user `tts`, password `tts`, database `tts`, port `5434`.

The optional frontend containers (`apps/frontend/docker-compose.yaml`) expose the dev target on
`:3100`, and the prod target on `:3100` → nginx `:80`. They are for testing the image, not required
for day-to-day work.

## Backend variables

All are declared in `apps/backend/.env.schema`; local values go in a git-ignored `.env`.

| Variable | Local default | Deployed | Notes |
| --- | --- | --- | --- |
| `PORT` | `3000` | platform | |
| `DATABASE_URL` | `postgresql://tts:tts@localhost:5434` | per environment | **secret** |
| `OIDC_CLIENT_ID` | empty | set | **secret**; absent → `oidc-not-configured` |
| `OIDC_CLIENT_SECRET` | empty | set | **secret** |
| `OIDC_REDIRECT_URI` | `http://localhost:3000/v1/auth/callback` | `https://<origin>/api/v1/auth/callback` | must be registered on Keycloak |
| `OIDC_*_ENDPOINT` | U.Porto realm | same | override only if the realm changes |
| `OIDC_SCOPES` | `openid email profile uporto_data` | same | `uporto_data` provides `nmec` |
| `SESSION_TTL_DAYS` | `30` | `30` | |
| `FRONTEND_URL` | `http://localhost:3100` | deployed origin | post-login default + `return_to` allowlist |
| `ALLOWED_ORIGINS` | `http://localhost:3100` | deployed origin(s) | comma-separated; **must match** or CORS blocks cookies |
| `COOKIE_SECURE` | `false` | `true` | defaults to true when `NODE_ENV=production` |
| `DEV_LOGIN_ENABLED` | `true` | `false` | forced off in production regardless |
| `PUBLIC_API_PREFIX` | `""` | `/api` | only used to build browser-visible URLs |
| `ADMIN_UP` | placeholder | your NMEC | seed only |
| `ADMIN_ROLE` | `ADMIN` | `ADMIN`/`SUPERUSER` | seed only |
| `SIGARRA_USERNAME` / `PASSWORD` | empty | empty | dev login only |

Rules:

- **Only `VITE_`-prefixed frontend values are public.** Backend variables never reach the browser.
- **`DEV_LOGIN_ENABLED` is not a production switch you can forget.** `NODE_ENV=production` disables
  it even if the variable says true.

## Frontend variables

Declared in `apps/frontend/.env.schema`; read through `ENV` from `varlock/env`, inlined at build time.

| Variable | Local default | Deployed | Notes |
| --- | --- | --- | --- |
| `VITE_APP_PROD` | `false` | `true` | selects prod config/paths and Sentry environment |
| `VITE_APP_STAGING` | `false` | platform | staging-only UI/features |
| `VITE_APP_RELEASE_DATE` | `2023-01-27` | build date | declared in the schema; not read by any component today |
| `VITE_APP_BACKEND_URL` | empty → `:3000` | `https://<origin>/api` | must include `/api` when not same-origin |
| `VITE_APP_FEDERATED_AUTH` | `false` | `true` | switches login button to OIDC |
| `VITE_APP_SEMESTER` | empty → current | per deployment | academic semester |
| `VITE_APP_SITE_TITLE` | empty | optional | overrides the site title |
| `VITE_APP_T_CLASS_CONFLICTS` | `false` | `false` | exchange schedule only; planner forces it off |
| `VITE_APP_PLAUSIBLE_DOMAIN/HOST` | empty | per deployment | analytics, optional |
| `VITE_APP_SENTRY_DSN` | DSN committed | same | empty disables Sentry |
| `VITE_APP_SENTRY_TRACING` | `false` | optional | tracing + replay |
| `PORT` | `3100` | `80` in the image | nginx listens on 80 |

`SENTRY_AUTH_TOKEN` is **build-only** and sensitive; it must not be a `VITE_` variable.

## Secrets and where they live

| Secret | Where |
| --- | --- |
| `DATABASE_URL` | backend environment (GitHub environment / Niployments) |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | backend environment |
| `SIGARRA_USERNAME` / `PASSWORD` | local `.env` only |
| `TTS_FE_VARS_CONTENT` | GitHub **environment** secret, base64 `.env` |
| `NIPLOYMENTS_REGISTRY_PASSWORD` | GitHub environment secret |
| `SENTRY_AUTH_TOKEN` | GitHub environment secret / build arg |
| `ADMIN_UP` | local `.env` (seed only) |

- `.env` files are git-ignored; `.env.schema` is committed and contains defaults only.
- **Base64 is encoding, not encryption.** `TTS_FE_VARS_CONTENT` is readable by anyone who can see the
  secret; it is public config, not a place for secrets.
- Never put a secret in a `VITE_*` variable — it ships in the bundle.

## URL and prefix consistency

Three values must agree for login and API calls to work in a deployed environment:

| Value | Example |
| --- | --- |
| `VITE_APP_BACKEND_URL` | `https://tts.niaefeup.pt/api` |
| `OIDC_REDIRECT_URI` | `https://tts.niaefeup.pt/api/v1/auth/callback` |
| `PUBLIC_API_PREFIX` | `/api` |

`FRONTEND_URL` and `ALLOWED_ORIGINS` must also be the deployed frontend origin, or the post-login
redirect and credentialed CORS fail. The `/api` segment is added by the deployment; route
declarations never include it.

## Database per environment

- **Local:** the Docker volume from `docker-compose.yaml`; safe to wipe and re-seed.
- **Deployed:** `DATABASE_URL` from the environment; migrations are a release step, not something the
  API runs at boot.
- **Never** run `db:update`, `db:seed` or `db:seed:demo` against a deployed database. The seed scripts
  truncate every table and only refuse non-loopback hosts as a last guard.

## Docker images

Root `Dockerfile`, multi-stage:

| Target | Result |
| --- | --- |
| `backend-dev` | Bun + `src`, hot reload |
| `backend-prod` | Bun + production deps + emitted contract |
| `frontend-dev` | Vite dev server on `3100` |
| `frontend-prod` | nginx serving `build/`, with `/feedback` proxy |

The frontend build depends on the backend's emitted types, which is why the `frontend-build` stage
builds on top of `backend-build`.

## Adding a new environment

1. Create the GitHub environment with the branch name.
2. Set backend secrets/vars (`DATABASE_URL`, OIDC, `FRONTEND_URL`, `ALLOWED_ORIGINS`,
   `PUBLIC_API_PREFIX`).
3. Set the frontend `TTS_FE_VARS_CONTENT` with `VITE_APP_PROD=true` and the matching
   `VITE_APP_BACKEND_URL`.
4. Register the OIDC redirect URI on the Keycloak client.
5. Point DNS / the platform at the images.
6. Run migrations as a release step.
7. Verify `/health`, login, and a catalog read with the session cookie.

## See also

- [Architecture overview](Architecture-Overview) — components and trust boundaries
- [Auth & sessions](Auth-&-Sessions) — cookie, OIDC and dev-login behavior
- [Contract & migrations](Contract-&-Migrations) — schema changes per environment
- [Seeding](Seeding) — why seeds are local-only
- *CI* 🚧 · *Deployment* 🚧 · *Runbooks* 🚧

---

*Last verified: 2026-11-02*
