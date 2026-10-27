# Architecture overview

> How the pieces fit together, what state lives where, and where the trust boundaries are.
> **Status: current.**

TTS is a **single-page frontend** talking to a **typed HTTP API**, backed by PostgreSQL. SIGARRA is
the source of truth for the academic catalog and the identity provider for production login, but it
is **not** proxied per request.

## At a glance

```
┌─────────────────────────────────────────────────────────────────────┐
│ Browser (untrusted)                                                 │
│   React 19 SPA · Vite · Tailwind · React Router                     │
│   SWR / fetch / Eden Treaty · socket.io-client (🚧 unused)          │
│   localStorage: theme, active draft, locks, teacher filters         │
│   Sentry envelopes → own origin /feedback → Sentry                  │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ HTTPS, session cookie
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Edge / platform (Niployments)                                       │
│   nginx: static SPA, SPA fallback, /feedback → Sentry               │
│   routes /api → backend container                                   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ /api/v1/*
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ API — Bun + Elysia (stateless containers)                           │
│   interface → application → domain ← infrastructure                │
│   CORS · error handler · session middleware · OpenAPI (dev only)    │
└───────┬───────────────────────────┬─────────────────────────────────┘
        │ Prisma 8                  │ HTTPS
        ▼                           ▼
┌───────────────────┐   ┌─────────────────────────────────────────────┐
│ PostgreSQL 16     │   │ SIGARRA                                     │
│ catalog, users,   │   │ OIDC login · credential check · catalog     │
│ sessions, demo    │   │ source (imported offline, not at runtime)   │
│ exchange data     │   └─────────────────────────────────────────────┘
└───────────────────┘
        │
        └──▶ stdout logs (Sentry for the backend is 🚧)
```

## Components

| Component | What it is | Owns |
| --- | --- | --- |
| **SPA** | React 19 + Vite + Tailwind, served as static files | Rendering, routing, planner computation, local UI settings |
| **API** | Bun + Elysia, stateless | Auth, catalog reads, validation, error contract |
| **PostgreSQL 16** | Single database | Catalog snapshot, users, sessions, demo exchange data |
| **SIGARRA** | External university system | Identity (OIDC) and the real catalog |
| **`@tts/sigarra`** | Fern-generated TypeScript SDK from a hand-written OpenAPI spec | Typed SIGARRA access for server-side jobs/tools |
| **Niployments** | NIAEFEUP deployment platform | Builds images, routes `/api`, provides `DATABASE_URL` and env secrets |
| **nginx** | Frontend container | Static files, SPA fallback, Sentry tunnel |
| **Sentry** | External observability | Frontend errors through `/feedback`; backend reporting is 🚧 |
| **Resend** | External email (🚧) | Exchange verification emails — not integrated |

## Request path

1. nginx serves `index.html` and the built assets. Any unknown path falls back to `index.html`, so
   React Router owns client-side routing.
2. The SPA calls `https://<origin>/api/v1/…`. The platform forwards `/api` to the backend container;
   the app itself only declares `/v1/…`.
3. Elysia runs, in order: credentialed **CORS** (allowlist from `ALLOWED_ORIGINS`) → **error
   handler** (`{ error, code }`) → session middleware (reads the `session` cookie) → the route.
4. The route validates `params`/`query`/`body`, calls a **repository port**, and returns a value that
   must match its declared response schema.
5. Prisma talks to PostgreSQL. The route never imports Prisma or the infrastructure layer.
6. Failures are normalized: schema mismatch → `422`, missing resource → `404` with a stable code,
   unexpected bug → logged and `500` with a generic message.

The detailed layer rules are in *Backend layers* 🚧 and the step-by-step in
[Adding an endpoint](Adding-an-endpoint).

## Where state lives

| State | Location | Survives a new device? |
| --- | --- | --- |
| Catalog (faculties, courses, units, occurrences) | PostgreSQL | Yes (shared) |
| Users, roles, sessions | PostgreSQL | Yes (role) / session per cookie |
| Planner picks and class choices | `localStorage` today | **No** — `PlannerState` sync is 🚧 |
| Theme, active draft, draft names/icons, locks, teacher filters | `localStorage` | No, by design |
| Exchange requests | PostgreSQL (demo seed only) | No real endpoints yet |
| Logged-in identity | `session` cookie + session row | Cookie is per browser |

### The catalog is a snapshot, not a live mirror

There is **no request-time SIGARRA call** for catalog data. The flow is offline:

```
database.db (scraper SQLite)  ──bun run catalog:extract──▶  fixtures/feup-leic-meic-mesw.json
                                                                    │
                                                    bun run db:seed │
                                                                    ▼
                                                            PostgreSQL
```

- The fixture is committed at
  `apps/backend/src/scripts/fixtures/feup-leic-meic-mesw.json`.
- `catalog:extract` takes the FEUP slice (L.EIC, M.EIC, MESW) from the repo-root `database.db`.
- `db:seed` / `db:seed:demo` **truncate** and reload; they are not incremental syncs.
- Refreshing the catalog today means regenerating the fixture and re-seeding. A scheduled sync is not
  implemented.

This is why the catalog endpoints are fast and why a SIGARRA outage does not break browsing. It also
means the catalog can be stale between seeds — a known limitation, not a bug.

## Trust boundaries

| Boundary | Rule |
| --- | --- |
| **Browser → API** | The browser is untrusted. Every route re-checks the session server-side; the cookie is `HttpOnly`, so JavaScript cannot read it. CORS is an allowlist, not `*`. |
| **SPA build** | Only `VITE_APP_*` values reach the bundle. They are **public**; no secret may be named `VITE_*`. |
| **API → database** | Only the API talks to PostgreSQL. The dev database is bound to `127.0.0.1:5434`; production reaches it through `DATABASE_URL`. |
| **API → SIGARRA** | Server-side only. Dev credentials and the OIDC client secret never reach the browser; the direct-login credential check runs on the server. SIGARRA sessions are short-lived and IP-bound. |
| **API → operations** | Failures are logged to stdout with the path and cause. Backend Sentry is planned (`@sentry/bun`), not installed. |
| **Browser → Sentry** | The SPA posts envelopes to its **own origin** `/feedback`, which nginx proxies to Sentry, so ad blockers do not drop errors. |
| **Roles** | `USER` / `ADMIN` / `SUPERUSER` are assigned by seeding, never by logging in. No implemented route is admin-gated yet; planned admin routes must also check `AdminCourse` / `AdminOccurrence` scope. |

Dev login is a deliberate hole in the boundary: it accepts a username/password and is **forced off
when `NODE_ENV=production`**, answering `404` so it is not advertised.

## Environments

| Environment | Frontend | API | Database |
| --- | --- | --- | --- |
| **Local** | `http://localhost:3100` (Vite) | `http://localhost:3000` | Docker, `127.0.0.1:5434` |
| **CI** | typecheck, tests, lint, build | same | none — route tests use fake repositories |
| **Preview** | Netlify preview on PRs (`deploy.yaml`) | whatever the preview's `VITE_APP_BACKEND_URL` points at | — |
| **Deployed** | nginx container | Niployments, mounted at `/api` | `DATABASE_URL` |

Pushes to `main`, `develop` and `beta` each register images with Niployments under their branch
environment; production is <https://tts.niaefeup.pt>. Exact URLs and secrets per environment are in
*Environments* 🚧 and `README.md`.

## Repository boundaries

| Path | Boundary |
| --- | --- |
| `apps/backend/src/domain/` | Framework-free entities, ports, value objects. Imports nothing outward. |
| `apps/backend/src/application/` | Use-cases; orchestrates domain objects. |
| `apps/backend/src/interface/` | Elysia routes, middleware, schemas, error transport. Thin. |
| `apps/backend/src/infrastructure/` | Prisma, SIGARRA adapters — the only layer that talks to the outside. |
| `apps/frontend/src/` | SPA: `pages/`, `components/`, `contexts/`, `hooks/`, `api/`. |
| `packages/sigarra/` | Generated SDK + hand-written OpenAPI spec; never edit `src/generated/`. |
| `apps/backend/legacy/` | Old Django app — **reference only, do not modify**. |

Dependencies point inward: `interface → application → domain`, with `infrastructure` implementing
domain ports. A `domain/` file importing from `interface/` or `infrastructure/` is a bug even if it
compiles.

## What is not built

The planner UI works in the browser, but the server side is still mostly the catalog and auth. Not
implemented: occurrence/class/slot endpoints, student schedule and eligibility, cross-device planner
state, exchanges, admin operations, enrollment requests, Socket.IO collaboration. See
[Planned endpoints](Planned-endpoints).

## See also

- [What is TTS](What-is-TTS) — the product overview
- [API Catalog](API-Catalog) — the live HTTP surface
- [Planned endpoints](Planned-endpoints) — what comes next
- [Glossary](Glossary) — occurrence, class, planner state
- *Backend layers* 🚧 · *Request lifecycle* 🚧 · *Auth & sessions* 🚧 · *Data model* 🚧

---

*Last verified: 2026-10-27*
