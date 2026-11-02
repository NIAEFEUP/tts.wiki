> What is observed today: frontend Sentry, Plausible analytics, and backend stdout logs. There is no
> backend error tracker, metrics or uptime monitoring in the repo. **Status: current.**

## What is monitored

| Signal | Tool | Where |
| --- | --- | --- |
| Frontend exceptions, traces, replay | Sentry | Browser → `/feedback` tunnel → Sentry |
| User feedback / bug reports | Sentry Feedback | `FeedbackReport` button |
| Product analytics | Plausible | Browser → Plausible |
| Backend errors / startup | stdout logs | Platform log viewer |
| Liveness | `GET /health` | Static `{ status: "ok" }` |
| Database health | — | manual `db:verify` / diagnostics |

## Sentry (frontend)

Initialised in `src/index.tsx` before render:

```ts
Sentry.init({
  environment: ENV.VITE_APP_PROD ? 'production' : 'development',
  dsn: import.meta.env.VITE_APP_SENTRY_DSN,
  tunnel: '/feedback',
  integrations: sentryIntegrations,
  tracesSampleRate: 1.0,
  replaysSessionSampleRate: ENV.VITE_APP_PROD ? 0.1 : 1.0,
  replaysOnErrorSampleRate: 1.0,
})
```

| Setting | Behaviour |
| --- | --- |
| `environment` | `production` when `VITE_APP_PROD=true`, otherwise `development` |
| `dsn` | committed default; empty disables reporting |
| `tunnel` | `/feedback` — same-origin proxy, so ad blockers don't drop envelopes |
| `integrations` | tracing + replay + React Router tracing **only** when `VITE_APP_SENTRY_TRACING` is true |
| `tracesSampleRate` | `1.0`, but inert without the tracing integration |
| `replaysSessionSampleRate` | 10% in production, 100% in dev |
| `replaysOnErrorSampleRate` | 100% — the replay buffer is sent when an error occurs |

The **tunnel is duplicated in three places** and must stay in sync:

1. `Sentry.init({ tunnel: '/feedback' })` in `index.tsx`;
2. `SENTRY_TUNNEL` in `FeedbackReport.tsx`;
3. `location = /feedback` in `apps/frontend/nginx.tts.conf` (and the Vite dev proxy).

Changing the Sentry project means updating the nginx proxy target and the DSN too.

### Feedback

`FeedbackReport` opens a “Sugestão / Bug” form. On submit it:

1. probes `/feedback` with a `no-cors` request to detect an ad blocker/failing tunnel;
2. calls `Sentry.captureMessage(reportType)` to get an event id;
3. attaches `Sentry.captureFeedback({ type, email, message, associatedEventId })`.

The email is optional. If the probe fails, the user is told to disable the blocker or email
`ni@aefeup.pt`.

### Sourcemaps

`sentryVitePlugin` is configured in `vite.config.ts` with `org: niaefeup`, `project: tts`. Upload
requires `SENTRY_AUTH_TOKEN`; the Docker build does **not** pass it, so sourcemap upload depends on the
CI/environment setup (and the Sentry release workflow currently looks stale — see [CI](CI#known-issues)).

## Backend

There is **no Sentry SDK, metrics client or structured logger** in the backend. It writes to stdout:

| Event | Log |
| --- | --- |
| 5xx `HttpError` | `Unhandled error on <code> <path>:` + cause |
| Unexpected error | same, with stack |
| Response-schema failure | `Response validation failed on <path>:` |
| OIDC callback failure | `Sigarra OIDC callback failed:` |
| Unmapped status | `Unhandled status <n> with no error body` |
| Startup | `Server running at http://localhost:<port>` |

- **4xx are not logged.** A 404 or 401 is expected traffic.
- **5xx bodies are scrubbed** (`Something went wrong`); the cause exists only in logs.
- Logs go wherever the platform collects container stdout; the repo has no retention or alerting
  configuration.
- `/health` does **not** check the database, so it cannot detect a DB outage.

## Analytics (Plausible)

Configured in `src/utils/index.ts`:

```ts
Plausible({
  domain: import.meta.env.VITE_APP_PLAUSIBLE_DOMAIN,
  apiHost: import.meta.env.VITE_APP_PLAUSIBLE_HOST,
  trackLocalhost: !ENV.VITE_APP_PROD,
})
```

- `enableAutoPageviews()` runs once in `App`.
- Both variables are optional; with an empty domain/host, events have nowhere to go.
- Local development still tracks (`trackLocalhost` true outside production).

Custom events (`utils/AnalyticsTracker.ts`):

| Event | Props |
| --- | --- |
| `Major Selected` | `major.name` |
| `Faculty` | `faculty` (uppercased) |
| `Feature` | `feature_counter` — copy/paste, random fill, lock, CSV, grid, rename, reorder, screenshot, ICS |
| `FAQ` | `faq` |
| `Emoji` | `emoji` |

No analytics is collected server-side.

## Where to look

| Symptom | First place | Then |
| --- | --- | --- |
| User reports a crash | Sentry issues (filter by release/environment) | Replay, breadcrumbs, sourcemap |
| “It worked yesterday” | Sentry releases + deploy time | Platform logs |
| API 500 | Backend stdout logs (`Unhandled error…`) | [Diagnostics](Diagnostics) |
| API 200 but no data | Browser network tab | DB rows / seed |
| Login loop | Backend OIDC logs, `OIDC_REDIRECT_URI`, cookies | [Auth & sessions](Auth-&-Sessions) |
| Health says ok, app broken | `/health` is static | Check DB and `/api/v1` directly |
| Usage/feature question | Plausible dashboard | Event props |

## Gaps

- **Backend errors are not in Sentry.** Only container logs; no alert when the API starts failing.
- **No metrics** (latency, error rate, DB pool, queue).
- **No uptime check** beyond the static `/health`.
- **No alerting rules in the repo**; Sentry/Plausible configuration lives outside it.
- **Session replay may capture sensitive screens.** No explicit masking config is committed; review
  Sentry's project settings before relying on it.
- **Sourcemap upload is not guaranteed** by the Docker build.
- **The Sentry release workflow is stale** (`npm run build` at the root; no root build script).

## Adding monitoring

1. **Frontend errors** — already automatic through Sentry; add a boundary only if a subtree should
   degrade gracefully.
2. **Backend errors** — `@sentry/bun` is planned but not installed. Until then, make sure the failure
   goes through `HttpError`/the error handler so it is logged with a path and code.
3. **Metrics** — nothing exists; define what matters (request rate, p95, 5xx rate, DB latency) before
   adding a client.
4. **Alerts** — configure them in Sentry/Plausible/platform, not in this repo.
5. **Do not log secrets or full request bodies.** The error handler already scrubs 5xx responses; logs
   still carry the cause.

## See also

- [Deployment](Deployment) — where container logs and the `/feedback` proxy live
- [CI](CI) — the Sentry release workflow and its stale root build
- [Diagnostics](Diagnostics) — database triage
- [Environments](Environments) — Sentry environment mapping and DSNs
- *Runbooks* 🚧

---

*Last verified: 2026-11-02*
