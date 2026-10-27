> The class-exchange and enrolment UI. **Status: current frontend, legacy API only.** The new
> backend has no exchange endpoints yet — see [Planned endpoints](Planned-endpoints).

## Routes and access

| Path | Page |
| --- | --- |
| `/exchange` | `ExchangePage` — requests + enrolments |
| `/exchange/verify/:token` | `ExchangeVerifyPage` — email verification link |

- The page renders a login prompt for anonymous users.
- The **requests** tab is gated on `user.eligible_exchange`. That flag is hardcoded `false` in
  `useSession` because `/v1/auth/me` does not expose eligibility, so **the request UI is currently
  unreachable** against the new backend. The enrolments tab still renders.
- The header links to `/exchange` for everyone; hiding the link is not authorization.

## Layout

```
ExchangePage
├── ExchangeSchedule            own schedule + the proposed exchange (right pane)
│   └── RefreshScheduleButton   PUT /student/schedule, then refresh
└── Sidebar tabs
    ├── Pedidos                 ViewRequests | CreateRequest
    └── Inscrições              Enrollments
```

`ScheduleContext` supplies the original and proposed schedules to the cards, so previewing a request
can highlight the changed classes without leaving the page.

## Creating a request

1. **Choose course units** — `ChooseIncludedCourseUnits` lists the student's enrolled units
   (`/student/course_units/eligible`) and lets them pick which ones the request covers.
2. **Customise** — `CustomizeRequest` builds a `CreateRequestData` per unit:
   - `classNameRequesterGoesFrom` / `classNameRequesterGoesTo` — the swap;
   - `other_student` — present for a **direct** exchange, absent for a **marketplace** offer.
   - The “student to exchange” switch toggles direct vs marketplace.
3. **Check related exchanges** — `useRelatedExchanges` POSTs the draft to `/exchange/related/`. If
   conflicts exist, the UI shows them before submission.
4. **Preview** — `PreviewRequestForm` shows the resulting schedule, conflict warnings, an optional
   urgent message, and a duplicate warning.
5. **Submit** — `submitExchangeRequest` posts `FormData` to `/exchange/direct/` when every row has
   `other_student`, otherwise to `/exchange/marketplace/`.
6. **Result** — success → acceptance view; a `duplicate-request` failure offers “cancel the previous
   request and submit this one”.

Conflicts are classified with the same severity rules as the planner: hard conflicts block practical
swaps; soft conflicts (theoreticals) are allowed with a warning.

## Viewing and acting on requests

`ViewRequests` uses three tabs — **Todos**, **Enviados**, **Recebidos** — backed by:

| Tab | Endpoint |
| --- | --- |
| Todos | `/exchange/marketplace` |
| Enviados | `/student/exchange/sent` |
| Recebidos | `/student/exchange/received` |

Pagination is `useSWRInfinite` with `limit=10` and `?page=`; the last page's `has_next` drives
“Ver mais”. Filters (course-unit names and class filters) are part of the cache key.

Card actions depend on the type and the current user:

| Action | Hook | Endpoint |
| --- | --- | --- |
| Accept the direct swap | `useAcceptDirectExchange` | `PUT /exchange/direct/:id` |
| Claim a marketplace offer | `useMarketplaceAcceptExchange` | marketplace accept endpoint |
| Cancel my offer | `useCancelMarketplaceExchange` | `PUT /exchange/marketplace/:id/cancel/` |
| Edit an urgent message | inline in `MineRequestCard` | `PUT /exchange/urgent/` |
| See related conflicts | `useRelatedExchanges` | `POST /exchange/related/` |

Accepted/cancelled/pending are legacy booleans on the response (`accepted`, `canceled`), not the new
`ExchangeStatus` enum.

## Email verification

The legacy backend emails a link to `/exchange/verify/:token`. The page:

1. reads the token from the route;
2. `useExchangeVerify` base64-decodes it and POSTs `/exchange/verify/:token` (with CSRF);
3. shows success, “expired”, or “invalid”;
4. on expiry, offers **Revalidar** → `POST /exchange/:id/revalidate/`.

The token is in the URL, so it appears in history and referrer headers. The new backend has no email
integration (Resend is 🚧), so this flow is legacy-only.

## Enrolments tab

`Enrollments` is a separate flow from exchanges:

- the course picker is restricted to **L.EIC** and **M.EIC**;
- selected units are marked **ENROLLING** or **DISENROLLING**;
- submit builds `enrollCourses[]` JSON rows (`course_unit_id`, `enrolling`) and POSTs
  `/course_unit/enrollment/`;
- currently enrolled units come from `/student/course_units/eligible`.

This maps to the planned `EnrollmentRequest` / `EnrollmentRequestOption` model, but the endpoint is
legacy.

## Hooks and data

| Hook | Purpose |
| --- | --- |
| `useSchedule` | Current schedule (`/student/schedule`) |
| `useStudentRefreshSchedule` | PUT refresh + revalidation |
| `useStudentCourseUnits` | Enrolled/eligible units |
| `useMarketplaceRequests` | `useSWRInfinite` for all/mine/received |
| `useSentRequests` / `useReceivedRequests` | Dedicated infinite lists |
| `useAcceptDirectExchange` | Accept a direct swap |
| `useMarketplaceAcceptExchange` | Claim/accept a marketplace offer |
| `useCancelMarketplaceExchange` | Cancel an offer |
| `useRelatedExchanges` | Pre-submit conflict check |
| `useExchangeVerify` | Verify an email token |
| `useEligibleExchange` | **Defined but unused** — eligibility comes from the session flag |

All fetchers use `credentials: 'include'`; writes send `X-CSRFToken` from the `csrftoken` cookie.
Errors are legacy `{ error: <code> }` bodies, mapped by `exchangeErrorToText` for the three known
codes (`classes-overlap`, `students-with-incorrect-classes`, `duplicate-request`).

## Endpoints (all legacy)

| Method | Path |
| --- | --- |
| `GET` | `/exchange/marketplace`, `/student/exchange/sent`, `/student/exchange/received` |
| `POST` | `/exchange/direct/`, `/exchange/marketplace/`, `/exchange/related/` |
| `PUT` | `/exchange/direct/:id`, `/exchange/marketplace/:id/cancel/`, `/exchange/urgent/` |
| `POST` | `/exchange/verify/:token`, `/exchange/:id/revalidate/` |
| `GET/PUT` | `/student/schedule` |
| `GET` | `/student/course_units/eligible`, `/student/exchange/eligible` |
| `POST` | `/course_unit/enrollment/` |

The replacement design collapses direct/marketplace/urgent into one `ExchangeRequest` with
`type`, `status` and `adminState`, and items per participant. None of those routes exist yet.

## Known gaps

- **The request tab is gated off** by `eligible_exchange = false`. Eligibility is designed but not
  implemented.
- **No new-backend endpoints.** Every call above is a legacy Django path.
- **No email.** The new backend has no Resend integration; verification links are legacy.
- **Legacy shapes leak into the UI**: `accepted`/`canceled` booleans, `admin_state` strings,
  `urgentexchange` type names, `issuer_nmec`, `participant_nmec`.
- **`useEligibleExchange` is dead code.**
- **The token is in the URL** and base64 is not encryption.
- **Admin operations** live in the separate `/admin` page, not here.

## See also

- [Planned endpoints](Planned-endpoints) — the unified exchange design
- [Data fetching](Data-Fetching) — caching, mutations and error handling
- [Planner](Planner) — the conflict severity rules reused here
- [Auth & sessions](Auth-&-Sessions) — why `eligible_exchange` is always false
- *Admin* 🚧

---

*Last verified: 2026-10-27*
