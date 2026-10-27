> How the SPA boots, routes, holds state and talks to the API. **Status: current — and mid-migration.**

The frontend is a **React 19 single-page app** built with Vite. It renders the planner entirely in
the browser; the server only supplies auth and data. Most of its data layer still speaks the
**legacy Django route shapes**, while auth has moved to `/v1/auth/*` — see [Data flow](#data-flow).

## Stack

| Concern | Choice |
| --- | --- |
| UI | React 19, TypeScript (strict **off**), Tailwind CSS v4 |
| Build | Vite 5, `outDir: build`, sourcemaps on |
| Routing | React Router v6 (`BrowserRouter`) |
| Data | SWR + `fetch`; an Eden Treaty client exists but is unused |
| Forms / UI primitives | React Hook Form, Radix UI, Headless UI |
| Env | varlock (`ENV`), inlined at build time |
| Observability | Sentry (tunnel `/feedback`), Plausible pageviews |
| Tests | none wired — see [Known debt](#known-debt) |

## Bootstrap

`src/index.tsx`:

```
HelmetProvider
  └── App
        ├── health check (GET /health) on mount
        ├── Plausible auto-pageviews
        └── BrowserRouter
              └── CombinedProvider          (root state)
                    └── SentryRoutes        (React Router routes)
                          └── Layout → page
                          + Toaster
```

- **`StrictMode` is disabled** (`const strictMode = false`). Effects run once, as in production.
- **Sentry initialises before render.** `tunnel: '/feedback'` routes envelopes through the app's own
  origin. Tracing and session replay integrations are only added when
  `VITE_APP_SENTRY_TRACING` is true; passing `null` entries crashes Sentry's dedupe.
- **`./api/socket` is imported for its side effect**, initialising a Socket.IO client. No server
  implements the other end yet — collaboration is 🚧.
- **`HelmetProvider`** backs the `SEO` component: title, description, canonical, Open Graph and
  JSON-LD. `Layout` also sets `document.title` for the current page.

## Routing

Routes are declared in `src/App.tsx`, with paths coming from `src/config/local.json` /
`src/config/prod.json` (`getPath`). Both files currently define the same paths.

| Path | Page | Notes |
| --- | --- | --- |
| `/planner` | `TimeTableSelectorPage` | The product; login prompt when anonymous |
| `/about` | `AboutPage` | |
| `/faqs` | `FaqsPage` | |
| `/exchange` | `ExchangePage` | Legacy exchange UI; backend endpoints 🚧 |
| `/privacy-policy` | `PrivacyPolicyPage` | |
| `/exchange/verify/:token` | `ExchangeVerifyPage` | Declared outside the page list |
| `/admin`, `/admin/vacancies`, `/admin/settings`, `/admin/statistics` | `AdminPage` | Declared separately, **not** wrapped in `Layout` |
| `*` | `NotFoundPage` | Catch-all |

Redirects:

- `/` and the configured path prefix → `/planner`
- `/home` → `/about`

Characteristics:

- **No route-level code splitting.** Every page is a static import, so the whole app ships in the
  initial bundle.
- **No router-level guards.** Each page checks the session itself:
  - the planner renders a login prompt when `signedIn` is false;
  - the admin page redirects anonymous users to the OIDC login and non-admins to `/exchange`.
  This is **UX only** — every server route must still enforce its own auth.
- `Layout` wraps the public pages and provides the header, footer, feedback button and
  SEO metadata. Admin routes opt out and render their own shell.

## Providers and state

`CombinedProvider` mounts six root contexts, in this order:

| Context | Holds | Persisted |
| --- | --- | --- |
| `SessionContext` | `signedIn`, `user`, `isSessionLoading`, `forceScheduleRevalidation` | `signedIn` flag in `localStorage`; the session itself is the cookie |
| `ThemeContext` | dark mode | `localStorage` |
| `MajorContext` | the course list for the planner | no |
| `CourseContext` | picked courses, course info, checkbox selection, picker modals | picked courses in `localStorage` |
| `MultipleOptionsContext` | planner drafts (`multipleOptions`) and the selected draft | `localStorage` |
| `ConflictsContext` | conflict flags and severity | no |

Additional providers are mounted by **subtrees**, not globally:

- `ScheduleContext` — exchange and admin schedule previews;
- `CollabSessionContext` — the planner's collaborative-session sidebar;
- `ExchangeRequestCommonContext` — shared data for request cards.

Persistence is entirely **device-local** today:

```
niaefeup-tts.multiple-options     drafts, class choices, filters
niaefeup-tts.selected-option      active draft index
niaefeup-tts.selected-major       last picked course
niaefeup-tts.picked-courses       picked course list
niaefeup-tts.info                 cached backend info
signedIn                          display flag, not an auth token
```

`StorageAPI` reads/writes these keys. `MultipleOptionsContext` writes on every setter, so a reload
restores the planner exactly. Cross-device sync (`PlannerState`) is designed but 🚧; when it lands,
theme, active draft, names/icons, locks and hidden lesson types stay local.

> The detailed `Option` / `CourseOption` / `MultipleOptions` model and the known
> `course_id` vs `course_unit_id` mismatch are documented in *State & contexts* 🚧 and
> *Planner* 🚧. The old wiki's `State-variables-structure` page is being absorbed there, not kept
> standalone.

## Data flow

```
Component
  └── hook (SWR key)
        └── api/backend.ts  or  api/services/*
              └── fetch(`${BACKEND_URL}/…`, { credentials: 'include' })
                    └── API (Elysia or legacy Django)
```

`BACKEND_URL` is resolved once in `src/api/backend.ts`:

1. `VITE_APP_BACKEND_URL` when set (deployments set `<origin>/api`);
2. otherwise, in a production build, `${window.location.origin}/api`;
3. otherwise `http://localhost:3000`.

Every request uses `credentials: 'include'`, so the `session` cookie travels cross-origin in dev.

### What is migrated, and what is not

| Surface | Client | Endpoint |
| --- | --- | --- |
| Session | `useSession` (SWR key `v1/auth/me`) | ✅ `/v1/auth/me` |
| Login / logout / dev login | `api/backend.ts` URL constants | ✅ `/v1/auth/{login,logout,dev-login}` |
| Health | `healthService` | ✅ `/health` |
| Catalog + classes | `api/backend.ts` | 🚧 legacy `/course/:year`, `/course_units/:id/:year/:semester/`, `/class/:id/` |
| Student schedule | `useSchedule`, `studentScheduleRequestService` | 🚧 legacy `/student/schedule` |
| Exchanges | `exchangeRequestService`, hooks | 🚧 legacy `/exchange/*`, `/course_unit/:id/exchange/*` |
| Enrollment | `courseUnitEnrollmentService` | 🚧 legacy `/course_unit/enrollment/` |
| Info | `api/backend.ts#getInfo` | 🚧 legacy `/info/` |

`useSession` is the one fully migrated hook: it fetches the canonical user from `/v1/auth/me` and
maps it onto the field names the rest of the app still reads (`username`, `is_admin`,
`eligible_exchange`), so components did not have to change at the same time. `eligible_exchange` is
hardcoded `false` because the backend does not expose eligibility yet.

**Eden Treaty is not used.** `src/api/client.ts` creates a typed client from the backend `App`, but
nothing imports it. It is the intended replacement for the legacy fetch helpers, not the current
path. This is why backend type changes do not automatically surface in the frontend today.

### Error handling

- SWR hooks catch, log, and fall back to `[]` / `null`; there is no global error boundary.
- A failed startup health check only `console.warn`s, so a down backend does not block the UI.
- The legacy `fetch` helpers parse JSON and log failures; they do not inspect `{ error, code }` yet.
  Once a surface moves to Eden, branch on `code`.

## Build and serve

```bash
bun run dev       # vite --host, port 3100
bun run build     # tsc -b && vite build → build/
bun run preview   # serve the production build
```

- **varlock** validates and inlines env vars at build time. Only `VITE_*` values reach the bundle;
  they are public by definition.
- **Sentry's Vite plugin** uploads sourcemaps during the build.
- In production, **nginx** serves `build/`:
  - `try_files $uri $uri/ /index.html` — the SPA fallback that makes client routes work on refresh;
  - `location = /feedback` proxies to Sentry;
  - hashed JS/CSS get a one-year cache.
- The dev server proxies `/feedback` to Sentry too, so feedback works locally without an ad-block
  failure.

## Known debt

These are real and worth knowing before changing the frontend:

- **The data layer is mostly pre-rewrite.** Only auth and the health check use `/v1`; the catalog,
  schedule, exchange and enrollment calls still use legacy path shapes.
- **Eden is unwired.** `client.ts` exists; components use `api/backend.ts` instead.
- **No code splitting.** A change to any page affects the whole bundle.
- **No frontend tests in CI.** `tests/App.test.tsx` is a leftover CRA smoke test looking for a
  "learn react" link; there is no `test` script. CI typechecks the frontend only.
- **`StrictMode` is off**, so double-invocation bugs are not caught in dev.
- **Admin protection is client-side only.** The server must enforce roles and scope when admin
  endpoints land.
- **Planner state is per device**, and `PreviewContext` exists but is never mounted.

## See also

- [Architecture overview](Architecture-overview) — where the SPA sits in the system
- [What is TTS](What-is-TTS) — the product
- [API Catalog](API-Catalog) — the routes the frontend will migrate to
- *Frontend directory tour* 🚧 · *State & contexts* 🚧 · *Planner* 🚧 · *Data fetching* 🚧

---

*Last verified: 2026-10-27*
