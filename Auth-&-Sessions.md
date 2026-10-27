> How identity moves through the system: the OIDC flow, the opaque session, roles and scope, the dev
> login, and what the frontend actually sees. **Status: current.** Wire-level status codes and shapes
> are in [Auth API](Auth-API).

TTS does **not** use JWT. Identity is a row in PostgreSQL, reached through an opaque cookie. That
choice buys immediate revocation and keeps the browser from ever holding a signed token it can read.

## The model in one picture

```
Browser                          API                           PostgreSQL
  │                               │                                │
  │  session=<opaque token>       │  sha256(token) ──────────────▶ Session(tokenHash, userId, expiresAt)
  │ ────────────────────────────▶ │                                │
  │                               │  resolve → User ─────────────▶ User(id=NMEC, name, email, role)
  │ ◀──── { signed: true, … } ─── │                                │
```

| Piece | Property |
| --- | --- |
| Cookie value | 32 random bytes, base64url — never stored in plaintext |
| Database key | `sha256(token)` — a DB leak yields no usable cookie |
| Lifetime | `SESSION_TTL_DAYS` (default 30), absolute expiry |
| Revocation | `DELETE` the row; logout revokes only the current token |
| Multiple devices | Allowed — one row per session |

`User.id` is the **bare NMEC** (`202301234`), not `up202301234`. `normalizeNmec` strips the `up`
prefix in one place, so the OIDC login, dev login and seeder all point at the same row.

`email` is nullable and unique: SIGARRA does not always release one, and a student referenced by a
direct exchange may never have logged in.

## Production: the OIDC flow

TTS is a **confidential OIDC client** of the SIGARRA realm. The browser never sees the client secret
or the access token.

```
1. GET /v1/auth/login?return_to=…
     API: build authorize URL (state, client_id, redirect_uri, scope)
          set oidc_state + oidc_return_to cookies (10 min)
         302 → SIGARRA

2. SIGARRA authenticates the student
     302 → /v1/auth/callback?code=…&state=…

3. GET /v1/auth/callback
     API: state == oidc_state cookie?            no → 400 oidc-state-mismatch
          POST token endpoint (server-side)      fail → 502 oidc-callback-failed
          GET userinfo with the access token
          map claims → { nmec, name, email }
          upsert User by NMEC
          insert Session(sha256(token), expiresAt)
          clear transient cookies
          set session cookie
         302 → sanitised return_to
```

Design points:

- **State is bound to a cookie**, not to the URL alone, so a callback cannot be replayed into another
  browser. The cookie is single-use: it is deleted on success and on the handled failure paths.
- **`return_to` cannot open-redirect.** A relative path resolves against `FRONTEND_URL`; an absolute
  URL is accepted only when its origin matches. Everything else falls back to `FRONTEND_URL`.
- **The role is never taken from the IdP.** Claims give identity (`nmec`, `name`, `email`) only.
  Roles come from the database.
- **Scopes** default to `openid email profile uporto_data`. The `nmec` claim is required; a userinfo
  response without it is an error, not a user with an empty id.
- **OIDC is optional at boot.** Without `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET`, the routes answer
  `503 oidc-not-configured` and the rest of the app still runs.

## Development: the dev login

Local work would otherwise need a real SIGARRA round-trip. Instead:

```
POST /v1/auth/dev-login   { username?, password? }
  → validate against SIGARRA's credential endpoint (server-side)
  → upsert the User, issue the same session cookie
```

- Credentials come from the request or fall back to `SIGARRA_USERNAME` / `SIGARRA_PASSWORD`.
- It is enabled by `DEV_LOGIN_ENABLED` and **forced off when `NODE_ENV=production`**, even if a
  deploy forgets the flag. Disabled means `404 not-found`, so the route is not advertised.
- With no credentials configured and none supplied → `503 dev-login-not-configured`.
- The frontend picks the button with `VITE_APP_FEDERATED_AUTH`: false → dev login form, true → OIDC
  link. The default is false, which suits local development.

Both paths converge on the same `SessionRepository.issue()`; there is no “dev session” type.

## Roles and scope

Roles are a **data classification**, not a login result.

| Role | Meaning | Today |
| --- | --- | --- |
| `USER` | Default student | Normal access |
| `ADMIN` | May open the admin panel | `isAdmin: true` |
| `SUPERUSER` | Admin plus destructive/setup actions | `isAdmin: true` |

- `isAdmin(user)` is `role !== 'USER'` — a strict hierarchy.
- The role is assigned by seeding: `ADMIN_UP` names the account, `ADMIN_ROLE` picks the role
  (default `ADMIN`). Logging in never elevates anyone.
- **Scope is separate from the role.** `AdminCourse` and `AdminOccurrence` rows say what an admin may
  act on; the planned admin routes must check both the role and the scope.
- **No implemented route enforces a role.** The admin UI hides itself client-side; that is UX, not
  security. When admin endpoints land, the check must be server-side.

## What the frontend sees

`useSession` is the only fully migrated data hook:

```
SWR key: 'v1/auth/me'  →  GET ${BACKEND_URL}/v1/auth/me  (credentials: include)
```

It maps the canonical response onto the legacy field names the components already read:

| API (`/v1/auth/me`) | Frontend (`SessionUser`) |
| --- | --- |
| `id` | `username` |
| `isAdmin` | `is_admin` |
| `role` | `role` |
| — | `eligible_exchange` (always `false`) |

- `signedIn` in `localStorage` is a **display flag**, not an auth token. The cookie is the only
  credential, and it is `HttpOnly` — JavaScript cannot read it.
- **Login:** `LoginButton` either links to `/v1/auth/login` (federated) or POSTs `/v1/auth/dev-login`
  and reloads.
- **Logout:** `authService.logout` POSTs `/v1/auth/logout`, clears the local schedule and revalidates
  the session. The server revokes the row and removes the cookie.
- **Admin:** `AdminPage` redirects anonymous users to the OIDC login and non-admins to `/exchange`.
  Again: client-side convenience only.

## Security properties and their limits

| Property | How | Limit |
| --- | --- | --- |
| DB leak does not leak sessions | Only `sha256(token)` is stored | A stolen live cookie still works until expiry |
| Cookie is not readable by JS | `HttpOnly` | XSS can still issue requests as the user |
| Cookie is not sent cross-site | `SameSite=Lax` | Not a full CSRF framework; legacy POSTs rely on this plus CORS |
| Transport is encrypted | `Secure` in production | Local dev is HTTP |
| No open redirect | `return_to` origin check | — |
| OIDC callback is CSRF-safe | `state` bound to a single-use cookie | — |
| Dev login cannot exist in prod | `NODE_ENV` forces it off | — |
| Roles cannot be self-assigned | Seeding only | Admin endpoints must still check scope |
| Session fixation | Token minted **after** successful auth | — |
| Immediate revocation | Row delete; no JWT to outlive it | Logout is per device |

There is **no CSRF token** on the new routes. The posture is `SameSite=Lax` + a CORS allowlist +
JSON bodies. The legacy compatibility logout deliberately ignores the old `X-CSRFToken` header.

## Where the code lives

| Concern | File |
| --- | --- |
| OIDC provider adapter | `src/infrastructure/external/sigarra-oidc.provider.ts` |
| Dev credential check | `src/infrastructure/external/sigarra-direct-auth.ts` |
| Session persistence | `src/infrastructure/database/repositories/session.repository.ts` |
| User persistence / upsert | `src/infrastructure/database/repositories/user.repository.ts` |
| Login use-cases | `src/application/use-cases/auth/` |
| Route wiring + cookies | `src/interface/routes/auth/auth.routes.ts` |
| Session middleware | `src/interface/middleware/auth.middleware.ts` |
| Config / env | `src/core/config/auth.ts` |
| Frontend session hook | `apps/frontend/src/hooks/useSession.tsx` |
| Frontend login/logout UI | `apps/frontend/src/components/auth/` |

## See also

- [Auth API](Auth-API) — routes, status codes, compatibility aliases
- [Request lifecycle](Request-lifecycle) — where the session derive and guard run
- [Backend layers](Backend-layers) — ports and adapters used here
- [Frontend architecture](Frontend-architecture) — how `useSession` fits the SPA
- *Auth in development* 🚧 · *Admin* 🚧 · *Exchanges* 🚧

---

*Last verified: 2026-10-27*