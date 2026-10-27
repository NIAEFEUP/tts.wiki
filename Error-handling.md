> The one error contract, how the handler enforces it, the live code inventory, and how to add a code
> without breaking clients. **Status: current.**

Every failing response in the API is:

```json
{ "error": "Faculty FEUP was not found", "code": "faculty-not-found" }
```

`code` is the contract. `error` is a human-readable message that may change. Clients branch on
`code`; nothing else is guaranteed.

## The handler

`src/interface/middleware/error-handler.ts` registers a single **global** `onError` hook in
`main.ts`. Every route inherits it — routes never build error responses by hand.

```ts
export const errorHandler = new Elysia({ name: 'errorHandler' })
  .onError(({ code, error, set, path }) => { … })
  .as('global')
```

`.as('global')` is load-bearing: without it Elysia drops the plugin's local hooks and failures fall
back to plain text.

The branches, in order:

1. **`HttpError`** → its own status. A 4xx keeps its message; a 5xx keeps its code but the body
   message becomes `Something went wrong`.
2. **`ElysiaCustomStatusResponse`** (`throw status(…)`) → the status; if the thrown body already has
   `error` and `code`, keep it, otherwise derive a body from the status.
3. **`VALIDATION` / `PARSE`** → `422 validation-error` — unless the failure is the route's own
   **response** schema, which is a server bug: logged, then `500`.
4. **`NOT_FOUND`** → `404 not-found` (`Route not found`).
5. **Anything else** → logged, then `500 internal-error`.

## Raising an error

### Prefer the factories

```ts
import { httpError } from '@/interface/errors/errors'

throw httpError.notFound(`Faculty ${acronym} not found`)
throw httpError.badRequest('page_size must be a positive integer')
throw httpError.unauthorized()
```

| Factory | Status | Code |
| --- | --- | --- |
| `badRequest` | `400` | `bad-request` |
| `unauthorized` | `401` | `unauthorized` |
| `forbidden` | `403` | `forbidden` |
| `notFound` | `404` | `not-found` |
| `conflict` | `409` | `conflict` |
| `internal` | `500` | `internal-error` |

### Use a domain code when the client needs to distinguish

```ts
throw new HttpError('faculty-not-found', `Faculty ${acronym} not found`, 404)
```

The status lives at the throw site, so it cannot disagree with the code. Codes are kebab-case and
**not validated** by the type system — a typo produces a wrong code on the wire, not a wrong status.

### `status()` is for what is not a failure

```ts
return status(204)
return status(503, { error: 'Sigarra OIDC is not configured', code: 'oidc-not-configured' })
```

Bare `status(404)` loses the route's message (it becomes the generic `Resource not found`), so prefer
`HttpError` for a missing resource.

## 400 vs 422

This is the distinction most likely to be got wrong:

| Situation | Status | Code |
| --- | --- | --- |
| Body/query/path did not match the declared schema, or malformed JSON | `422` | `validation-error` |
| Route read a valid value and decided it is semantically wrong | `400` | `bad-request` or a domain code |
| Missing resource | `404` | `…-not-found` |
| State conflict (already accepted, overlapping classes) | `409` | `conflict` or a domain code |
| Auth missing/invalid | `401` | `unauthorized` / `invalid-credentials` |
| Authenticated but not allowed | `403` | `forbidden` |

Schema failures answer `422` **whether or not the route noticed**, because Elysia rejects them
before the handler. A `400` is only for a decision the route actually makes.

## Live code inventory

| Code | Status | Raised by | Meaning |
| --- | --- | --- | --- |
| `unauthorized` | 401 | required-session middleware | No or unknown `session` cookie |
| `invalid-credentials` | 401 | dev login, `/sigarra_login/` | SIGARRA rejected the username/password |
| `oidc-auth-error` | 401 | OIDC callback | The IdP returned an `error` |
| `oidc-missing-code` | 400 | OIDC callback | Neither `code` nor `error` was present |
| `oidc-state-mismatch` | 400 | OIDC callback | `state` did not match the cookie |
| `oidc-not-configured` | 503 | login, callback | OIDC client id/secret missing |
| `oidc-callback-failed` | 502 | OIDC callback | Token or userinfo exchange failed |
| `dev-login-not-configured` | 503 | dev login | No request or configured dev credentials |
| `faculty-not-found` | 404 | faculties routes | Unknown faculty acronym |
| `course-not-found` | 404 | courses routes | Unknown course id |
| `course-unit-not-found` | 404 | course-units routes | Unknown course unit id |
| `not-found` | 404 | error handler; disabled dev login | No route matches, or the route is hidden |
| `validation-error` | 422 | error handler | Request did not match its schema |
| `internal-error` | 500 | error handler | Bug, unexpected failure, or bad response schema |

`unauthorized` is thrown by the required-session middleware and `internal-error` is produced by the
handler. `bad-request`, `forbidden` and `conflict` are **not thrown by any live route**; they are
reserved for the endpoints that will need them.

## Reserved / planned codes

These appear in the design or the legacy frontend but are **not emitted by the current backend**:

| Code | Intended status | Where it will come from |
| --- | --- | --- |
| `classes-overlap` | 409 | Exchange creation — a swap would create a timetable clash |
| `students-with-incorrect-classes` | 409 | Exchange validation — a participant is not in the stated class |
| `duplicate-request` | 409 | Exchange creation — an equivalent request already exists |
| `forbidden` | 403 | Admin scope checks (role + `AdminCourse` / `AdminOccurrence`) |

Do not emit these until the corresponding feature exists; a client cannot distinguish a reservation
from a bug.

## The frontend side

`apps/frontend/src/utils/error.ts` maps exchange codes to Portuguese copy:

```ts
export const exchangeErrorToText = {
  'classes-overlap': 'Ao realizar esta troca, haveriam conflitos …',
  'students-with-incorrect-classes': '…',
  'duplicate-request': '…',
}
```

**Known mismatch:** the map is keyed by **codes**, but the legacy call sites look it up with the
`error` field, because the old API put the code there:

```ts
// today — legacy shape
setError(exchangeErrorToText[error] || 'Erro desconhecido')

// after migrating — new shape
setError(exchangeErrorToText[body.code] || 'Erro desconhecido')
```

The comment in `interface/errors/errors.ts` flags this explicitly. Until the exchange UI migrates,
it will not understand `{ error: <message>, code: <code> }`.

Other frontend behaviour:

- Dev login logs `body.code` on failure; everything else logs the raw response.
- There is **no global error boundary**; SWR hooks fall back to `[]`/`null` and log.
- Unknown codes should fall back to generic copy, never crash. There is no exhaustive switch to
  update when a code is added.

## Adding a code

1. Pick a **stable, specific, kebab-case** name: `course-unit-not-found`, not `notFound2`.
2. Decide the status at the throw site. Domain codes do not go in `ErrorCode`; that map is only for
   the generic cases.
3. Throw `new HttpError(code, message, status)` or a factory.
4. Add it to [API Catalog](API-Catalog) if it changes a documented route, and to the resource page.
5. Update the frontend map **if** the UI needs specific copy.
6. Test the body, not just the status:

```ts
const { status, body } = await get('/v1/courses/999999')

expect(status).toBe(404)
expect(body).toEqual({ error: 'Course 999999 not found', code: 'course-not-found' })
```

**Never rename or repurpose a code** a client already reads. Add a new one instead.

## Typing error responses

Declare the body on every route that can fail:

```ts
response: { 200: courseSchema, 404: 'ApiError' }
```

`'ApiError'` resolves to the shared `{ error, code }` model, registered **per route instance** (the
app-level registration is not visible in standalone plugins and is skipped in production). This types
the error body for the Eden client and documents it in OpenAPI.

## Logging and leakage

| Failure | Logged? | Body |
| --- | --- | --- |
| 4xx `HttpError` | no | its message and code |
| 5xx `HttpError` | yes, with cause | fixed message, original code |
| Unexpected error | yes, with stack | `Something went wrong` / `internal-error` |
| Response-schema failure | yes | `Something went wrong` / `internal-error` |
| Unmatched route | no | `Route not found` / `not-found` |

5xx messages are scrubbed because they can contain SQL, hostnames or upstream errors. The log line is
`Unhandled error on <code> <path>`, with the cause. Backend Sentry is not installed yet; logs are the
only sink.

## Pitfalls

- **The custom-status branch trusts its body.** `throw status(500, { error: 'secret' })` would leak
  it — do not throw a hand-built 5xx body.
- **Unmapped statuses keep their status but answer `internal-error`** with `Request failed`. A `429`
  thrown bare becomes `429 { error: "Request failed", code: "internal-error" }`.
- **Bare `status(404)` loses the message.** Use `HttpError`.
- **Response-schema failures are 500s**, never 422.
- **Codes are not type-checked.** A typo is a silently wrong contract.
- **The handler must stay global.** Local scope breaks every failure.
- **Only one error per response.** There is no `details` array; choose the first blocking failure.

## Tests

`apps/backend/tests/interface/middleware/error-handler.test.ts` is the reference suite: it appends
throwing routes to `createApp()` and asserts status, code and body, including the logging side
effect. Route suites assert their own bodies through the shared helpers
(`UNAUTHORIZED_BODY`, `VALIDATION_ERROR_BODY`).

## See also

- [Request lifecycle](Request-lifecycle) — when each branch runs
- [API Catalog](API-Catalog) — the wire contract
- [Backend layers](Backend-layers) — why repositories return `null` instead of throwing HTTP errors
- [Adding an endpoint](Adding-an-endpoint) — declare the error schemas
- *Validation* 🚧 · *Testing* 🚧

---

*Last verified: 2026-10-27*
