# Request lifecycle

> One HTTP request, traced end to end: CORS, routing, validation, session resolution, the handler,
> response validation, and how every failure becomes `{ error, code }`. **Status: current.**

The app is assembled in `apps/backend/src/main.ts`:

```ts
new Elysia({ adapter })
  .decorate('repositories', repositories)          // DI for every route
  .use(cors({ origin: allowedOrigins, credentials: true }))
  .use(errorHandler)                               // onError, global scope
  .use(openapiPlugin)                              // dev only
  .use(createApiRoutes({ … }))                     // health, catalog, auth, compat
  .get('/', () => ({ message: 'Hello from tts-be!' }))
```

## The pipeline

```
HTTP request
   │
   ├─▶ 1. CORS                         main.ts — origin allowlist, credentials
   │
   ├─▶ 2. Route match                  api.routes.ts — no match → 404 not-found
   │
   ├─▶ 3. Request validation           params / query / body against Elysia `t` schemas
   │                                   failure → 422 validation-error
   │
   ├─▶ 4. Session resolution           auth middleware derives `user` from the cookie
   │                                   required group + no user → 401 unauthorized
   │
   ├─▶ 5. Handler
   │        route ──▶ (use-case) ──▶ repository port ──▶ Prisma ──▶ PostgreSQL
   │
   ├─▶ 6. Response validation          declared `response` schema; undeclared fields stripped
   │                                   failure → 500 internal-error (logged)
   │
   ├─▶ 7. Serialize + Set-Cookie       JSON body, redirect, or status()
   │
   └─▶ 8. onAfterHandle                OpenAPI sanitizer, dev only
```

**`onError` is not a step** — it can run at any point above. It is one global hook that turns every
failure into the same body.

## Step by step

### 1. CORS

`@elysiajs/cors` is mounted before everything else with `origin: ALLOWED_ORIGINS` and
`credentials: true`. A browser preflight (`OPTIONS`) is answered here and never reaches a route.
In production the frontend and API share an origin (`/api`); in dev they are `:3100` and `:3000`, so
the allowlist exists precisely for that split.

### 2. Route match

`createApiRoutes` mounts the groups:

| Group | Prefix |
| --- | --- |
| health | `/health` |
| faculties | `/v1/faculties` |
| courses | `/v1/courses` |
| course units | `/v1/course-units` |
| auth | `/v1/auth` |
| auth compat | root (`/oidc-auth/…`, `/auth/info/`, `/sigarra_login/`) |

No match → `onError` receives `NOT_FOUND` and answers:

```json
{ "error": "Route not found", "code": "not-found" }
```

A method mismatch is the same case: there is no route, so it is `404`, not `405`.

### 3. Request validation

Each route declares its input with Elysia's `t`:

```ts
query:  t.Object({ year: t.Optional(t.Integer()), faculty: t.Optional(t.String()) })
params: t.Object({ id: t.Integer() })
body:   t.Object({ username: t.Optional(t.String()), password: t.Optional(t.String()) })
```

- `?year=abc`, `/v1/courses/abc`, or malformed JSON → **`422 validation-error`** before the handler.
- Elysia coerces numeric strings, so `?year=2025` satisfies `t.Integer()`.
- A route only answers `400` when it reads a value itself and decides it is wrong. Schema failures
  are always `422`.

The handler never sees an invalid `params`/`query`/`body`; it can assume the declared shape.

> **Validation vs auth precedence:** request validation runs before the required-session guard. An
> anonymous request with a malformed id gets `422`, not `401`; a well-formed request without a
> session gets `401`. Both cases are covered in `tests/interface/routes/catalog/courses.test.ts`.

### 4. Session resolution

Two middleware flavours in `interface/middleware/auth.middleware.ts`:

| Middleware | Behaviour |
| --- | --- |
| `createAuthMiddleware` | Reads the `session` cookie, resolves it, exposes `user` / `sessionToken`; anonymous is allowed |
| `createRequiredAuthMiddleware` | Same, plus an `onBeforeHandle` guard: no user → `401 unauthorized` |

The required guard is mounted by each protected route group (`faculties`, `courses`,
`course-units`). It runs **before the handler**, so a handler cannot accidentally serve an anonymous
caller.

The cookie is opaque: the value is a session token, and `sessions.resolve(token)` returns an
`AuthUser` or `null`. An unknown or expired token is treated exactly like no cookie — `401` on a
required route, `{ signed: false }` on an optional one. There is no “session invalid” distinction on
the wire.

### 5. Handler

Two shapes, both covered in [Backend layers](Backend-layers):

- **Thin read** — validate, call one repository, choose a `404` if it returns `null`.
- **Use-case** — auth and other multi-step flows call `application/use-cases/…`, which calls ports.

The repository is already on the context (`repositories.courseRepository`). The handler never
imports Prisma; `main.ts` decorated it at boot.

### 6. Response validation

Every route declares a `response` schema, e.g. `{ 200: t.Array(courseSchema), 404: 'ApiError' }`.

- Elysia validates the returned value and **strips fields the schema does not list**. A new database
  column never leaks by accident.
- A response that fails its own schema is **our bug**, not the caller's: it is logged and answered
  with `500 internal-error`, never `422`.
- `404: 'ApiError'` is a named model registered per route instance. It types the error body for the
  Eden client and documents it in OpenAPI.

### 7. Serialize and set cookies

- A returned object becomes JSON.
- `redirect(url, 302)` returns a `Response`; it bypasses response-schema validation, so the `302`
  entries are documentation only.
- `status(404, body)` sends a custom status; the error handler recognizes `{ error, code }` and keeps
  it.
- Auth routes set cookies through the plugin-level `cookie` config (`HttpOnly`, `SameSite=Lax`,
  `Path=/`, `Secure` per config), overriding only `maxAge` per cookie.

### 8. `onAfterHandle`

The OpenAPI plugin registers an `onAfterHandle` that removes `content: { type: 'void' }` from the
generated document — `t.Void()` on the redirects would otherwise produce an invalid OpenAPI response
object. It touches the spec only and is present **only when `NODE_ENV !== 'production'`**.

## Every failure, in one table

The branches below are the full `onError` implementation in
`interface/middleware/error-handler.ts`.

| Trigger | Status | Body |
| --- | --- | --- |
| `HttpError` with a 4xx status | its status | its own `{ error, code }` |
| `HttpError` with a 5xx status | its status | `{ error: "Something went wrong", code }` — cause logged |
| `throw status(401)` / `status(403)` / `status(404)` with an `{ error, code }` body | that status | the body is kept |
| `throw status(…)` bare | that status | derived by `genericErrorForStatus` |
| Schema validation or JSON parse failure | `422` | `{ "error": "Request failed validation", "code": "validation-error" }` |
| Response fails its own schema | `500` | `{ "error": "Something went wrong", "code": "internal-error" }` |
| No route matches | `404` | `{ "error": "Route not found", "code": "not-found" }` |
| Anything else (bug, driver error) | `500` | `{ "error": "Something went wrong", "code": "internal-error" }` |

`genericErrorForStatus` maps `400`, `401`, `403`, `404`, `409` and `422`; an unmapped status keeps
its code but answers `internal-error`, because an unmapped failure is a bug.

## Worked examples

### A. `GET /v1/courses/22841`

| Step | What happens |
| --- | --- |
| CORS | Origin checked; credentials allowed |
| Match | `courses.routes.ts` → `GET /:id` |
| Validate | `params.id` must be an integer |
| Session | Required middleware resolves the cookie; no user → `401` |
| Handler | `findById(22841)` → `Course` or `null` |
| Response | `courseSchema`; unknown id → `404 course-not-found` |
| Result | `200` + the course |

Variants on the same route:

- `/v1/courses/abc` → `422 validation-error` (never reaches the handler)
- no/expired cookie → `401 unauthorized`
- `/v1/courses/999999` → `404 course-not-found`
- database down → logged, `500 internal-error`

### B. `POST /v1/auth/dev-login`

| Step | What happens |
| --- | --- |
| Match | `auth.routes.ts` → `POST /dev-login` |
| Validate | body is optional; unknown fields are ignored |
| Session | `createAuthMiddleware` (optional) — a caller may already be signed in |
| Handler | `devLoginEnabled`? → `404 not-found` if not |
| Use-case | configured account? → `503 dev-login-not-configured`; SIGARRA rejects → `401 invalid-credentials` |
| Success | upsert user, issue session, set `session` cookie with `maxAge` |
| Response | `sessionUser` schema |

The `404` when dev login is disabled is deliberate: the endpoint is not advertised in production.
It is a `404`, not a `403`, because the route does not exist there.

### C. An unexpected failure

A Prisma error (connection lost, constraint violated) is thrown from a repository. It is not an
`HttpError` and not a validation error, so it hits the final branch:

1. the handler logs `Unhandled error on <code> <path>` with the cause;
2. the caller gets `500 { "error": "Something went wrong", "code": "internal-error" }`.

No SQL, stack trace or upstream message is ever serialized.

## Gotchas that change the lifecycle

- **`errorHandler.as('global')` is required.** A local hook is dropped when the plugin is `.use()`d,
  and failures would fall back to Elysia's plain-text `error.message`.
- **`onBeforeHandle({ as: 'scoped' })`** lifts the required-session guard to the route group that
  mounts it, without leaking to sibling groups.
- **Named models are per instance.** `'ApiError'` must be registered on each route plugin that
  references it; the app-level registration is not visible in standalone plugins (and is skipped in
  production anyway).
- **Response-schema failures are 500s.** Only request input is a 4xx.
- **A bare `throw status(404)` loses the route's message.** Prefer
  `throw new HttpError('thing-not-found', '…', 404)`.
- **`redirect()` bypasses response validation.** The `302` schema exists for the spec, not runtime.

## Where to look

| Concern | File |
| --- | --- |
| App assembly and middleware order | `src/main.ts` |
| Route groups | `src/interface/routes/api.routes.ts` |
| Error normalization | `src/interface/middleware/error-handler.ts` |
| Error types and status mapping | `src/interface/errors/errors.ts` |
| Session derive + required guard | `src/interface/middleware/auth.middleware.ts` |
| CORS + cookies | `src/main.ts`, `src/interface/routes/auth/auth.routes.ts` |
| OpenAPI post-processing | `src/interface/plugins/openapi.ts` |

## See also

- [Backend layers](Backend-layers) — why the handler only knows ports
- [Adding an endpoint](Adding-an-endpoint) — declare these schemas yourself
- [API Catalog](API-Catalog) — the error contract
- *Error handling* 🚧 · *Validation* 🚧 · *Testing* 🚧

---

*Last verified: 2026-10-27*
