# API Catalog

> The index of the HTTP API: what is live today, how requests and errors are shaped, and where the
> designed-but-unbuilt routes live. **Status: current.** Only the routes marked ✅ exist.

The backend is an **Elysia** app running on Bun. The full design — including everything that is not
built yet — is in
[`apps/backend/docs/endpoints.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md).

## Base URL

| Environment | Base URL | Notes |
| --- | --- | --- |
| Production | `https://tts.niaefeup.pt/api/v1` | Niployments mounts the service under `/api` |
| Local | `http://localhost:3000/v1` | `PUBLIC_API_PREFIX` is empty outside production |

The **`/api` segment is added by the deployment**, not declared in the code. Routes are declared under
`/v1` in `apps/backend/src/interface/routes/`, so a route written as `/v1/courses` is
`/api/v1/courses` in production and `/v1/courses` locally.

`GET /` and `/health/` are the only paths outside `/v1`. The legacy compatibility routes are mounted
at the root as well (see [Auth](#auth)).

The frontend resolves the same base in `apps/frontend/src/api/client.ts`:
`VITE_APP_BACKEND_URL` if set, otherwise `http://localhost:3000` in dev and
`${window.location.origin}/api` in a production build.

## Authentication

Auth is a **session cookie**, never a JWT or bearer token.

1. `GET /v1/auth/login` redirects to SIGARRA's OIDC provider.
2. SIGARRA redirects back to `GET /v1/auth/callback`, which sets an `HttpOnly`, `SameSite=Lax`,
   `Secure` (per config) `session` cookie and redirects to the frontend.
3. Every later request sends that cookie. `POST /v1/auth/logout` deletes both the server-side session
   and the cookie.

Cookies are scoped to `/` and CORS is credentialed (`ALLOWED_ORIGINS`, credentials enabled), because
the dev frontend (`:3100`) and API (`:3000`) are different origins.

| Requirement | Routes |
| --- | --- |
| **Session required** — anonymous callers get `401 unauthorized` before the handler runs | `/v1/faculties/*`, `/v1/courses/*`, `/v1/course-units/*` |
| **Session optional** — answers `{ signed: false }` when anonymous | `/v1/auth/me`, `/v1/auth/logout`, `/auth/info/`, `/oidc-auth/logout/` |
| **Public** | `/`, `/health/`, `/v1/auth/login`, `/v1/auth/callback`, `/v1/auth/dev-login` (dev only), `/oidc-auth/authenticate/`, `/sigarra_login/` (dev only) |

There are **no role gates on any implemented route**. `isAdmin` and `role` are exposed on the session,
but admin-only endpoints do not exist yet.

> Dev login is enabled by `DEV_LOGIN_ENABLED` and is **forced off in production**. When disabled,
> `POST /v1/auth/dev-login` and `POST /sigarra_login/` answer `404 not-found` instead of `403`, so the
> endpoint is not advertised.

## Error contract

Every failure — thrown, validated, unmatched or unexpected — is normalized by the global `onError`
hook to the same body:

```json
{ "error": "Faculty FEUP was not found", "code": "faculty-not-found" }
```

- `code` is **stable and machine-readable**; branch on it.
- `error` is a human-readable message, safe to show.
- Every 5xx body is exactly `{ "error": "Something went wrong", "code": "<code>" }` — the cause is
  logged, never returned.

| Status | `code` | When |
| --- | --- | --- |
| `400` | route-specific (`oidc-missing-code`, …) | The route decided the input is semantically wrong |
| `401` | `unauthorized`, `invalid-credentials`, `oidc-auth-error` | No session, or login failed |
| `403` | `forbidden` | Reserved; no implemented route uses it |
| `404` | `not-found`, `faculty-not-found`, `course-not-found`, `course-unit-not-found` | No route, or a well-formed id/acronym that does not exist |
| `409` | `conflict` | Reserved for the exchange lifecycle |
| `422` | `validation-error` | Body/query/path did not match the Elysia schema |
| `500` | `internal-error` | Bug, or a route failed its own response schema |
| `502` | `oidc-callback-failed` | SIGARRA token exchange failed |
| `503` | `oidc-not-configured`, `dev-login-not-configured` | Required configuration is missing |

**400 vs 422:** a schema mismatch (e.g. `?year=abc`, `/:id/not-a-number`, malformed JSON) is `422`.
A `400` is only used when the route checks the value itself and rejects it — for example a missing
OIDC authorization code.

## Conventions

- **JSON in, JSON out.** No form encoding, no XML.
- **Response schemas are enforced.** Every route declares a `response` schema; Elysia strips fields
  the schema does not list. A response that fails its own schema becomes `500 internal-error`, not a
  client error.
- **Pagination is not implemented.** No list endpoint accepts `page`/`limit` today. The ~72-route
  design adds it for admin and exchange lists.
- **Versioning** is the `/v1` path segment. There is no `Accept-Version` header.
- **Localization** is not implemented; every message is English.
- **Trailing slashes** follow the declaration: catalog routes have none (`/v1/courses`), `/health/`
  and the legacy compatibility routes keep theirs (`/oidc-auth/logout/`, `/auth/info/`,
  `/sigarra_login/`).
- **OpenAPI is dev-only.** With `NODE_ENV !== 'production'`, Scalar is served at `/openapi` and the
  document at `/openapi/json`. The plugin is not registered in production.

## Implemented routes

19 routes are registered. All are `GET` except logout and the two login posts.

### Service

| Status | Method | Path | Auth | Description |
| --- | --- | --- | --- | --- |
| ✅ | `GET` | `/` | public | Liveness greeting: `{ "message": "Hello from tts-be!" }` |
| ✅ | `GET` | `/health/` | public | Health check: `{ "status": "ok" }` |

### Auth

| Status | Method | Path | Auth | Description |
| --- | --- | --- | --- | --- |
| ✅ | `GET` | `/v1/auth/login` | public | Begin OIDC login; `302` to SIGARRA |
| ✅ | `GET` | `/v1/auth/callback` | public | OIDC return; sets the session cookie, `302` to the frontend |
| ✅ | `GET` | `/v1/auth/me` | optional | Current user or `{ "signed": false }` |
| ✅ | `POST` | `/v1/auth/dev-login` | public (dev only) | Username/password login for local development |
| ✅ | `POST` | `/v1/auth/logout` | optional | Deletes the session and clears the cookie |
| 🔁 | `GET` | `/oidc-auth/authenticate/` | public | Legacy alias → `/api/v1/auth/login`; `302` |
| 🔁 | `POST` | `/oidc-auth/logout/` | optional | Legacy logout |
| 🔁 | `GET` | `/auth/info/` | optional | Legacy session shape (`username`, `eligible_exchange`, `is_admin`) |
| 🔁 | `POST` | `/sigarra_login/` | public (dev only) | Legacy dev login |

### Catalog

| Status | Method | Path | Auth | Description |
| --- | --- | --- | --- | --- |
| ✅ | `GET` | `/v1/faculties` | session | All faculties, ordered by acronym |
| ✅ | `GET` | `/v1/faculties/:acronym` | session | One faculty |
| ✅ | `GET` | `/v1/faculties/:acronym/courses` | session | Courses offered by a faculty; optional `?year=` |
| ✅ | `GET` | `/v1/courses` | session | All courses; optional `?year=` and `?faculty=` |
| ✅ | `GET` | `/v1/courses/:id` | session | One course |
| ✅ | `GET` | `/v1/courses/:id/units` | session | Course units of a course |
| ✅ | `GET` | `/v1/course-units/:id` | session | One abstract course unit |
| ✅ | `GET` | `/v1/course-units/:id/occurrences` | session | Every occurrence of a unit, newest year first |

## Request and response shapes

### Faculties

```http
GET /v1/faculties
→ 200 [{ "acronym": "FEUP", "name": "Faculdade de Engenharia da Universidade do Porto" }]
```

`name` can be `null`. The list is ordered by acronym.

```http
GET /v1/faculties/FEUP
→ 200 { "acronym": "FEUP", "name": "…" }
→ 404 { "error": "Faculty XX not found", "code": "faculty-not-found" }
```

```http
GET /v1/faculties/FEUP/courses?year=2025
→ 200 [Course]
→ 404 { "error": "Faculty XX not found", "code": "faculty-not-found" }
→ 422 { "error": "Request failed validation", "code": "validation-error" }
```

`year` is optional and must be an integer. The faculty is checked first: an unknown acronym is a
`404`, not an empty list.

### Courses

```http
GET /v1/courses?year=2025&faculty=FEUP
→ 200 [Course]
```

Both filters are optional and combine. Unlike the faculty-scoped route, an unknown `faculty` here
simply matches nothing and returns `[]`.

```http
GET /v1/courses/22841
→ 200 Course
→ 404 { "error": "Course 22841 not found", "code": "course-not-found" }
```

```http
GET /v1/courses/22841/units
→ 200 [CourseUnit]
→ 404 { "error": "Course 22841 not found", "code": "course-not-found" }
```

A course that exists but offers no units returns `[]`.

**`Course`**

```json
{
  "id": 22841,
  "acronym": "MEIC",
  "name": "Mestrado em Engenharia Informática e Computação",
  "courseType": "M",
  "year": 2025,
  "url": "https://sigarra.up.pt/feup/pt/cur_geral.cur_view?pv_curso_id=22841",
  "faculties": ["FEUP"]
}
```

`faculties` is an array because a course can be shared by several faculties. See the
[glossary](Glossary) for why `courseType` is not a reliable "degree type" and is tracked in
[#891](https://github.com/NIAEFEUP/tts/issues/891).

### Course units and occurrences

```http
GET /v1/course-units/42
→ 200 CourseUnit
→ 404 { "error": "Course unit 42 not found", "code": "course-unit-not-found" }
```

```http
GET /v1/course-units/42/occurrences
→ 200 [Occurrence]
→ 404 { "error": "Course unit 42 not found", "code": "course-unit-not-found" }
```

A unit that exists but has never run returns `[]`.

**`CourseUnit`**

```json
{ "id": 42, "courseId": 22841, "acronym": "BD", "name": "Bases de Dados", "semester": 1 }
```

**`Occurrence`**

```json
{
  "id": 9001,
  "courseUnitId": 42,
  "courseId": 22841,
  "year": 2025,
  "ects": 6,
  "url": "https://sigarra.up.pt/feup/pt/ucurr_geral.ficha_uc_view?pv_ocorrencia_id=9001",
  "hash": "…"
}
```

A course unit is the abstract, year-agnostic template; an **occurrence** is the
`(unit, course, year)` tuple where it is actually taught, and its `id` is unique per academic year.
Classes, periods and schedule slots hang off the occurrence — **they are not exposed yet**. The
*Occurrences* page is 🚧.

### Auth

```http
GET /v1/auth/me
→ 200 { "signed": true, "id": "up202100000", "name": "…", "email": "…", "isAdmin": false, "role": "USER" }
→ 200 { "signed": false }
```

`email` may be `null`, because SIGARRA does not always release one. `role` is one of `USER`,
`ADMIN`, `SUPERUSER`, assigned by seeding — never by logging in.

```http
POST /v1/auth/dev-login
{ "username": "up202100000", "password": "…" }
→ 200 SessionUser
→ 401 { "error": "Invalid Sigarra credentials", "code": "invalid-credentials" }
→ 404 { "error": "Not found", "code": "not-found" }
→ 503 { "error": "Dev login is not configured …", "code": "dev-login-not-configured" }
```

```http
POST /v1/auth/logout
→ 200 { "signed": false }
```

Logout is idempotent: it succeeds even without a session.

**Legacy shapes.** `/auth/info/` intentionally keeps the old field names the un-migrated frontend
reads:

```json
{ "signed": true, "username": "up202100000", "name": "…", "eligible_exchange": false, "is_admin": false }
```

`eligible_exchange` is **always `false`** on the new backend. It gates the exchange UI, so it stays
false until eligibility is implemented. `POST /sigarra_login/` answers
`{ "message": "Login successful", "user": { "id", "name", "email", "role" } }`.

## Designed, not implemented

These groups come from the API design document and are **not registered**. They are listed here only
so nobody mistakes the design for a contract.

| Status | Group | Examples |
| --- | --- | --- |
| 🚧 | Occurrences and classes | `GET /courses/:id/occurrences`, `GET /occurrences/:id/classes`, `GET /occurrences/hashes` |
| 🚧 | Classes and schedule slots | Classes, lesson types, slots, teacher assignment |
| 🚧 | Student / user data | Profile, current schedule, enrolled units, eligibility |
| 🚧 | Planner state | `GET`/`PUT /users/me/planner-state/:year` — cross-device sync |
| 🚧 | Exchanges | Create, detail, message, claim, accept, delete, lifecycle |
| 🚧 | Enrollment requests | Student create, admin list and decide |
| 🚧 | Admin operations | Scoped courses/occurrences, exchange queue, statistics |
| 🚧 | Period management | `POST /occurrences/:id/periods`, `POST /courses/:id/periods` |
| 🚧 | Real-time collaboration | Socket.IO handshake and planner events |
| 🗑 | CSV export (server-side) | Dropped; the frontend exports CSV in the browser |

The full list counts **69 core endpoints + 3 compatibility routes = 72 designed**, of which 9 auth
routes, 8 catalog routes and 2 service routes are live. Until the per-group pages exist, treat
`endpoints.md` as the design source.

> Note: `endpoints.md` lists `/courses/:id/occurrences` and `/courses/:id/periods`. Neither is
> implemented. Occurrences are only reachable today through `/v1/course-units/:id/occurrences`.

## Adding or changing a route

Anything that changes the wire contract must update, in the same pull request:

1. the route and its schemas in `apps/backend/src/interface/routes/`;
2. registration in `api.routes.ts` and the auth middleware it mounts;
3. a `detail` tag/summary for OpenAPI;
4. this catalog and the relevant resource page;
5. a route test under `apps/backend/tests/interface/routes/` using the shared fakes;
6. the frontend Eden service, if the web app consumes it.

The step-by-step runbook is *Adding an endpoint* 🚧. The drift between this
catalog and `/openapi/json` is meant to be caught automatically — see
[#930](https://github.com/NIAEFEUP/tts/issues/930).

## See also

- [Glossary](Glossary) — `course`, `course unit`, `occurrence`, `class`
- [What is TTS](What-is-TTS) — how the API fits into the system
- [Reading paths](Reading-paths) — the backend path
- [API design document](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md)
- *Error handling* 🚧 · *Adding an endpoint* 🚧
- *Planned endpoints* 🚧 · *Legacy route map* 🚧

---

*Last verified: 2026-10-27 · source: `docs/wiki/04-api/README.md`*
