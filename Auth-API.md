# Auth API

> Login, session and logout. **Status: current.** Part of the [API Catalog](API-Catalog).

TTS uses a **server-side session cookie**. There is no JWT, no bearer token, and no token in
`localStorage`. The browser holds an opaque `session` cookie; the session row lives in PostgreSQL.

- Canonical routes: `/v1/auth/*`
- Legacy aliases for the un-migrated frontend: `/oidc-auth/*`, `/auth/info/`, `/sigarra_login/`

## Flow

```
Browser                    TTS API                         SIGARRA (OIDC)
  │  GET /v1/auth/login       │                                   │
  │ ───────────────────────▶ │ 302 ───────────────────────────▶ │
  │                           │                                   │
  │  GET /v1/auth/callback?code=…&state=…                         │
  │ ───────────────────────▶ │ exchange code ─────────────────▶ │
  │                           │ ◀───────────────── user claims   │
  │                           │ upsert user, create session       │
  │ ◀── 302 + Set-Cookie ─── │                                   │
  │  GET /v1/auth/me          │                                   │
  │ ───────────────────────▶ │ resolve cookie → user             │
```

`GET /v1/auth/login` stores two short-lived cookies before redirecting:

| Cookie | Purpose | TTL |
| --- | --- | --- |
| `oidc_state` | CSRF state echoed back by the IdP | 600 s |
| `oidc_return_to` | Sanitised post-login destination | 600 s |

The callback verifies `state` against `oidc_state`, deletes both transient cookies, creates the
session, and sets `session`.

### Redirect safety

`?return_to=` cannot be used as an open redirect. A relative path resolves against `FRONTEND_URL`;
an absolute URL is accepted **only** if its origin matches `FRONTEND_URL`. Anything else falls back
to `FRONTEND_URL` itself.

### Cookie attributes

| Attribute | Value |
| --- | --- |
| Name | `session` |
| `HttpOnly` | always |
| `SameSite` | `Lax` |
| `Path` | `/` |
| `Secure` | per config (`secureCookies`; on in production) |
| `Max-Age` | `SESSION_TTL_DAYS` (default 30) converted to seconds |

CORS is credentialed and restricted to `ALLOWED_ORIGINS`, because the dev frontend (`:3100`) and the
API (`:3000`) are different origins.

## Canonical endpoints

### `GET /v1/auth/login`

Starts the OIDC flow. Public.

| Query | Required | Notes |
| --- | --- | --- |
| `return_to` | no | Same-origin frontend URL or relative path |

| Status | Body | When |
| --- | --- | --- |
| `302` | — | Redirect to the SIGARRA authorization endpoint |
| `503` | `{ "error": "Sigarra OIDC is not configured on this server", "code": "oidc-not-configured" }` | OIDC env vars are missing |

### `GET /v1/auth/callback`

The IdP redirects here. Public — the `state` cookie is the proof. On success it sets `session` and
redirects (`302`) to the sanitised `return_to`.

| Query | Required | Notes |
| --- | --- | --- |
| `code` | yes, unless `error` is present | Authorization code |
| `state` | yes | Must match the `oidc_state` cookie |
| `error`, `error_description` | no | IdP-reported failure |

| Status | `code` | When |
| --- | --- | --- |
| `302` | — | Session created; redirect to the frontend |
| `400` | `oidc-missing-code` | No `code` and no `error` |
| `400` | `oidc-state-mismatch` | `state` does not match the cookie |
| `401` | `oidc-auth-error` | The IdP returned an error; the body carries its description |
| `502` | `oidc-callback-failed` | Code exchange or user-info request failed |
| `503` | `oidc-not-configured` | OIDC is not configured |

### `GET /v1/auth/me`

Session optional. Returns the current identity or the signed-out marker.

```json
{
  "signed": true,
  "id": "up202100000",
  "name": "Ana Silva",
  "email": "up202100000@fe.up.pt",
  "isAdmin": false,
  "role": "USER"
}
```

```json
{ "signed": false }
```

- `id` is the NMEC (`up…`), not a numeric database id.
- `email` can be `null`; SIGARRA does not always release one.
- `role` is `USER`, `ADMIN` or `SUPERUSER`, assigned **by seeding**, never by logging in.
- `isAdmin` is `role === 'ADMIN' || role === 'SUPERUSER'`.

### `POST /v1/auth/dev-login`

Development only. Public while enabled, `404` while disabled.

```json
{ "username": "up202100000", "password": "…" }
```

Both fields are optional: the server falls back to `SIGARRA_USERNAME` / `SIGARRA_PASSWORD` from the
environment. `username` is normalised as an NMEC.

| Status | `code` | When |
| --- | --- | --- |
| `200` | — | Session set; returns the same shape as `/me` |
| `401` | `invalid-credentials` | SIGARRA rejected the credentials |
| `404` | `not-found` | `DEV_LOGIN_ENABLED` is off (forced off in production) |
| `503` | `dev-login-not-configured` | No request credentials and no configured dev account |

On success the user is upserted: the name comes from SIGARRA, falling back to the stored name and
then `Student`; the email falls back to `<nmec>@fe.up.pt`.

### `POST /v1/auth/logout`

Session optional and **idempotent**: it revokes the server-side session if one exists, removes the
cookie, and always answers:

```json
{ "signed": false }
```

## Legacy compatibility routes

These exist so the un-migrated frontend keeps working. They are mounted at the **root**, not under
`/v1`, and should be dropped once the frontend calls `/v1/auth/*`.

| Status | Method | Path | Behaviour |
| --- | --- | --- | --- |
| 🔁 | `GET` | `/oidc-auth/authenticate/` | `302` to `${PUBLIC_API_PREFIX}/v1/auth/login`, forwarding `return_to` |
| 🔁 | `POST` | `/oidc-auth/logout/` | Same as `/v1/auth/logout`; ignores the old CSRF header |
| 🔁 | `GET` | `/auth/info/` | Legacy session shape |
| 🔁 | `POST` | `/sigarra_login/` | Dev-only direct login; same gating as `/v1/auth/dev-login` |

`/auth/info/` keeps the old field names the frontend reads:

```json
{
  "signed": true,
  "username": "up202100000",
  "name": "Ana Silva",
  "eligible_exchange": false,
  "is_admin": false
}
```

`eligible_exchange` is **always `false`** on the new backend — it gates the exchange UI, and
eligibility is not implemented. `POST /sigarra_login/` answers:

```json
{ "message": "Login successful", "user": { "id": "up202100000", "name": "…", "email": "…", "role": "USER" } }
```

The compat login route builds an absolute redirect URL and honours `X-Forwarded-Proto`, because the
Node adapter rejects relative redirects and the dev TLS proxy terminates HTTPS in front of the app.

## Roles

Roles are not part of authentication; they are data.

| Role | How it is assigned | Effect today |
| --- | --- | --- |
| `USER` | Seeded default | Normal access |
| `ADMIN` | `ADMIN_UP` + `ADMIN_ROLE=ADMIN` during `db:seed:demo` | `isAdmin: true` on the session |
| `SUPERUSER` | `ADMIN_UP` + `ADMIN_ROLE=SUPERUSER` during seeding | `isAdmin: true` on the session |

No implemented route checks the role. When admin endpoints land, they must gate on the role **and**
the relevant `AdminCourse` / `AdminOccurrence` scope — see *Admin* 🚧.

## Implementation

| Concern | File |
| --- | --- |
| Canonical routes | `apps/backend/src/interface/routes/auth/auth.routes.ts` |
| Compatibility routes | `apps/backend/src/interface/routes/auth/auth-compat.routes.ts` |
| Wire schemas | `apps/backend/src/interface/routes/auth/auth.schemas.ts` |
| Cookie names, transient TTL | `apps/backend/src/interface/routes/auth/auth.utils.ts` |
| Login / callback / dev-login use-cases | `apps/backend/src/application/use-cases/auth/` |
| Session middleware | `apps/backend/src/interface/middleware/auth.middleware.ts` |
| Session repository (Prisma) | `apps/backend/src/infrastructure/database/repositories/session.repository.ts` |
| Tests | `apps/backend/tests/interface/routes/auth/` |

## See also

- [API Catalog](API-Catalog) — auth requirements for every route
- [Glossary](Glossary) — `session`, `role`, `NMEC`
- *Auth in development* 🚧 — hosts entry, dev login, local OIDC
- *Auth & sessions* 🚧 — the architecture deep dive

---

*Last verified: 2026-10-27*
