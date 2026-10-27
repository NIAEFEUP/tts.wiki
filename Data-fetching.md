> SWR + `fetch`, the key/caching conventions, mutations, and what is still on the legacy API.
> **Status: current — mid-migration.** The Eden Treaty client exists but is not used yet.

## The stack

| Piece | Role |
| --- | --- |
| **SWR** | Cache, revalidation, request dedupe, pagination, mutations |
| **`fetch`** | Transport, always with `credentials: 'include'` |
| **`api/backend.ts`** | Base URL + legacy endpoint helpers and auth URLs |
| **`api/services/*`** | Feature fetchers (exchange, schedule, enrolment, health, auth) |
| **Eden Treaty** (`api/client.ts`) | Typed client generated from the backend `App` — **unused** |

There is **no global `SWRConfig`**. Each hook uses SWR defaults unless it overrides them, so the
cache is shared across the app and every key is a plain string.

## Backend URL

`src/api/backend.ts` resolves the origin once:

```ts
VITE_APP_BACKEND_URL
  ?? (VITE_APP_PROD ? `${window.location.origin}/api` : 'http://localhost:3000')
```

- In production the backend is mounted at `/api`, and the deployed env var includes it.
- In dev the API is reached directly on `:3000` with no prefix.
- Every request sends the `session` cookie (`credentials: 'include'`), which is why dev CORS is
  credentialed.

## The SWR pattern

A typical hook is a key plus a fetcher, wrapped in `useMemo` for derived data:

```ts
const getSchedule = async () => {
  const res = await fetch(`${api.BACKEND_URL}/student/schedule`, { credentials: 'include' })
  return res.ok ? await res.json() : []
}

const { data, error, mutate, isValidating } = useSWR('schedule', getSchedule, {})
const schedule = useMemo(() => (data ? data.schedule : null), [data])

return { schedule, error, loading: !data, isValidating, mutate }
```

Conventions:

- **Keys are strings** (`'schedule'`, `'eligibleCourseUnits'`, `course-units-of-<id>`). They are the
  cache identity — two hooks with the same key share a request and a cache entry.
- **Fetchers return the parsed body**, not the `Response`, except the exchange services that return
  `Response` so the caller can inspect `ok` and read the error body.
- **Hooks return a stable shape** (`{ data, error, loading, isValidating, mutate }` or a named
  equivalent) so components do not import SWR directly.
- **Derived values use `useMemo`**, not a new fetch.

## Keys and caching

| Key | Hook | Notes |
| --- | --- | --- |
| `v1/auth/me` | `useSession` | `focusThrottleInterval: 30 min`; maps to the legacy user shape |
| `schedule` | `useSchedule` | Current student schedule |
| `eligibleCourseUnits` | `useStudentCourseUnits` | Enrolled/eligible units |
| `course-units-of-<courseId>` | `useCourseUnits` | `revalidateIfStale/Focus/Reconnect: false` — cached until `mutate()` |
| `classes-of-<courseId>-<pickedCount>` | `useCourseUnitClasses` | `dedupingInterval: 0`; the count is in the key to refetch when picks change |
| course-unit array | `useVerifyCourseUnitHashes` | Array key, `dedupingInterval: 1 h` |
| `admin-exchange-*` | admin hooks | Static keys per panel |
| `<nmec>-<courseIds>` | `useStudentCourseMetadata` | Identity-scoped |
| request id / token | `useExchangeVerify`, mutations | One-shot verification |

Revalidation choices are deliberate in places and accidental in others:

- `useSession` throttles focus revalidation to 30 minutes.
- `useCourseUnits` disables all automatic revalidation; the picker must call `mutate()`.
- `useCourseUnitClasses` disables dedupe, so opening the same course twice refetches.
- Everything else revalidates on focus/reconnect with SWR defaults.

## Pagination

Marketplace, sent and received requests use `useSWRInfinite`:

```ts
const getKey = (pageIndex) =>
  `${api.BACKEND_URL}/${url}/?${pageIndex ? `page=${pageIndex + 1}&` : ''}limit=10&${filters}`

const { data, size, setSize, isLoading, isValidating, mutate } =
  useSWRInfinite(getKey, exchangeRequestService.retrieveMarketplaceRequest)
```

- Page size is **10**; the next page URL is derived from the index.
- The last page's `page.has_next` drives the “load more” button.
- Filters (course-unit names, base64-encoded class filters) are part of the URL and therefore part of
  the key — changing a filter produces a new cache entry.

## Mutations

Writes use `useSWRMutation`:

```ts
const submit = async () => exchangeRequestService.acceptDirectExchangeRequest(id)
const { trigger, isMutating, error } = useSWRMutation(`${id}`, submit)
```

After a successful write, components usually call `mutate()` on the relevant list hook or
`trigger()` again. There is **no optimistic update layer** and no global invalidation helper, so:

- lists can stay stale until their hook remounts or is mutated;
- two panels showing the same data do not update each other unless they share a key and are mutated
  together;
- `mutate()` without a key mutates the nearest hook's cache entry.

Legacy writes are `FormData` + `X-CSRFToken` (read from the `csrftoken` cookie). New `/v1` routes do
**not** use CSRF tokens; the session cookie plus `SameSite=Lax` is the posture.

## Errors and auth

Most fetchers **swallow errors**:

```ts
try {
  const res = await fetch(url, { credentials: 'include' })
  return res.ok ? await res.json() : []
} catch (e) {
  console.error(e)
  return []
}
```

Consequences:

- `error` is often `undefined` even when the request failed; the UI sees empty data.
- A `401` does not redirect. Pages render their signed-out state (`useSession` returns
  `{ signed: false }`).
- There is no global error boundary. A thrown render error is not caught.
- The startup `healthService.checkHealth()` only warns; a down backend does not block the SPA.

When migrating a surface to `/v1`, read the `{ error, code }` body and branch on `code` rather than
showing a generic empty state.

## Eden Treaty

`src/api/client.ts`:

```ts
export const client: Treaty.Create<App> = treaty<App>(backendUrl)
```

- Typed directly from the backend `App`, so a new route appears without regenerating a schema.
- **Nothing imports it.** Components still use `api/backend.ts` and the service fetchers.
- It is the intended replacement for the legacy helpers, not a second parallel client — do not add a
  feature to both.

The frontend imports the backend's emitted types (`tts-be`), so a backend type change requires
`bun run typecheck` in `apps/backend` before the SPA sees it.

## What is migrated

| Surface | Client | Endpoint |
| --- | --- | --- |
| Session | `useSession` (SWR) | ✅ `/v1/auth/me` |
| Login/logout/dev login | URL constants + `authService` | ✅ `/v1/auth/*` |
| Health | `healthService` | ✅ `/health` |
| Catalog/classes | `api/backend.ts` | 🚧 legacy `/course/:year`, `/course_unit/…`, `/class/:id/` |
| Schedule | `useSchedule` | 🚧 legacy `/student/schedule` |
| Exchanges | `exchangeRequestService` | 🚧 legacy `/exchange/*` |
| Enrolment | `courseUnitEnrollmentService` | 🚧 legacy `/course_unit/enrollment/` |

## Adding a query or mutation

1. **Put the fetcher in a service or `api/backend.ts`**, not inline in a component.
2. **Choose a stable key** that includes every input (id, filters, page). Do not embed a count unless
   a change in that count must force a refetch.
3. **Return parsed data**, and decide explicitly whether to throw or return an empty value. Do not
   silently swallow a 4xx you intend to show.
4. **Wrap it in a hook** under `hooks/`, returning `{ data, error, loading, isValidating, mutate }`.
5. **Define the invalidation** for writes: which key does `mutate()` target?
6. **Use `credentials: 'include'`**; add `X-CSRFToken` only for legacy Django routes.
7. **Update the [API Catalog](API-Catalog) / resource page** if the endpoint is new.

## Pitfalls

- **Swallowed errors make `error` useless.** Check `res.ok` and surface the code where the UI needs it.
- **Key collisions** silently share data. Namespace keys (`classes-of-…`, `admin-…`).
- **Counts in keys** (`pickedCourses.length`) force refetches but are brittle; prefer explicit
  invalidation.
- **Disabled revalidation** (`useCourseUnits`) means stale data until a manual `mutate()`.
- **No global SWR config** means every override is local; check the hook before assuming behavior.
- **No optimistic updates**; list refresh depends on manual mutation.
- **Eden is unused**; adding calls to both clients doubles the migration work.
- **`signedIn` in `localStorage` is not auth**; only the cookie is.

## See also

- [State & contexts](State-&-Contexts) — where fetched planner data is stored
- [Frontend architecture](Frontend-Architecture) — bootstrap and providers
- [API Catalog](API-Catalog) — the endpoints being migrated to
- [Planned endpoints](Planned-endpoints) — the replacement surface
- *Planner* 🚧 · *Exchange* 🚧

---

*Last verified: 2026-10-27*
