> Django route → new API, with the **current** status of the replacement. **Status: current.**
> The full design (shapes, query params, bodies) is in
> [`apps/backend/docs/endpoints.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md).

**Legend**

| Marker | Meaning |
| --- | --- |
| ✅ | New route is live |
| 🔁 | Compatibility alias is live (legacy path still served) |
| 🚧 | New route is designed but **not implemented** |
| 🗑 | Dropped; no replacement |

Only **auth and the read-only catalog** are ✅ today. The un-migrated frontend still calls many of the
legacy paths directly; those calls will fail once the legacy Django backend is retired.

## Auth and session

| Legacy Django route | New route | Status |
| --- | --- | --- |
| `GET /oidc-auth/authenticate/` | `GET /v1/auth/login` | 🔁 alias |
| `POST /oidc-auth/logout/` | `POST /v1/auth/logout` | 🔁 alias |
| `POST /sigarra_login/` | `POST /v1/auth/dev-login` | 🔁 alias (dev only) |
| `GET /auth/info/` | `GET /v1/auth/me` | 🔁 legacy shape |
| `GET /info/` | `GET /v1/auth/me` | ✅ `/v1/auth/me`; legacy path not served |
| `GET /csrf/` | — | 🗑 no CSRF token with cookie sessions |
| `GET /student_data/<codigo>/` | — | 🗑 absorbed into OIDC claims |

## Catalog

| Legacy Django route | New route | Status |
| --- | --- | --- |
| `GET /faculty/` | `GET /v1/faculties` | ✅ |
| `GET /course/<int:year>` | `GET /v1/courses?year=` | ✅ |
| `GET /course_units/<course>/<year>/<semester>/` | `GET /v1/courses/:id/occurrences?year=&semester=` | 🚧 |
| `GET /course_unit/<id>/` | `GET /v1/occurrences/:id` | 🚧 (abstract unit `GET /v1/course-units/:id` is ✅) |
| `GET /class/<course_id>/` | `GET /v1/occurrences/:id/classes` | 🚧 |
| `GET /professors/<slot>/` | `GET /v1/slots/:id/professors` | 🚧 |
| `GET /course_unit/hash?ids=` | `GET /v1/occurrences/hashes` | 🚧 |
| `GET /course/<id>/groups` | — | 🗑 course groups removed |
| `GET /course_group/<id>/course_units` | — | 🗑 course groups removed |

Live catalog routes today: faculties, courses, course units, and occurrences **of a unit**
(`/v1/course-units/:id/occurrences`). The occurrence/class/slot reads are designed, not built.

## Student state

| Legacy Django route | New route | Status |
| --- | --- | --- |
| `GET /student/schedule` | `GET /v1/users/me/schedule` | 🚧 |
| `PUT /student/schedule` | `PUT /v1/users/me/schedule/refresh` | 🚧 |
| `GET /student/exchange/sent/` | `GET /v1/users/me/exchanges?role=sent` | 🚧 |
| `GET /student/exchange/received/` | `GET /v1/users/me/exchanges?role=received` | 🚧 |
| `GET /student/<nmec>/<course_id>/metadata` | `GET /v1/students/:nmec/courses/:courseId/metadata` | 🚧 |
| `GET /student/course_units/eligible` | `GET /v1/users/me/eligible-occurrences` | 🚧 |
| `GET /student/<nmec>/photo` | `GET /v1/students/:nmec/photo` | 🚧 |
| `POST /course_unit/enrollment/` | `POST /v1/enrollment-requests` | 🚧 |
| `GET /course_unit/enrollment/?page=&page_size=` | `GET /v1/admin/enrollment-requests` | 🚧 |
| `GET /student/exchange/eligible` | — | 🗑 not a real legacy endpoint (frontend bug) |

## Exchanges

| Legacy Django route | New route | Status |
| --- | --- | --- |
| `GET /exchange/marketplace/` | `GET /v1/exchanges?type=MARKETPLACE` | 🚧 |
| `POST /exchange/marketplace/` | `POST /v1/exchanges` (`type: MARKETPLACE`) | 🚧 |
| `POST /exchange/direct/` | `POST /v1/exchanges` (`type: DIRECT`) | 🚧 |
| `POST /exchange/urgent/` | `POST /v1/exchanges` (`type: URGENT`) | 🚧 |
| `GET /exchange/direct/<id>` | `GET /v1/exchanges/:id` | 🚧 |
| `PUT /exchange/direct/<id>` | `POST /v1/exchanges/:id/accept` | 🚧 |
| `GET /exchange/direct/validate/<id>` | `POST /v1/exchanges/:id/revalidate` | 🚧 |
| `POST /exchange/<id>/revalidate/` | `POST /v1/exchanges/:id/revalidate` | 🚧 |
| `PUT /exchange/urgent/` | `PUT /v1/exchanges/:id/message` | 🚧 |
| `PUT /exchange/<type>/<id>/cancel/` | `DELETE /v1/exchanges/:id` | 🚧 |
| `POST /exchange/related/` | `GET /v1/exchanges/:id/related` | 🚧 |
| `GET /exchange/verify/<token>` | `POST /v1/exchanges/verify/:token` | 🚧 |
| `GET /course_unit/<id>/exchange/metadata` | `GET /v1/occurrences/:id/exchange-metadata` | 🚧 |
| `GET /exchange/export/csv` | — | 🗑 client-side CSV instead |

## Admin

| Legacy Django route | New route | Status |
| --- | --- | --- |
| `GET /exchange/direct/?page=&page_size=` | `GET /v1/admin/exchanges?type=DIRECT` | 🚧 |
| `GET /exchange/urgent/?page=&page_size=` | `GET /v1/admin/exchanges?type=URGENT` | 🚧 |
| `GET /exchange/admin/marketplace` | `GET /v1/admin/exchanges?type=MARKETPLACE` | 🚧 |
| `GET /exchange/admin/statistics/` | `GET /v1/admin/exchanges/statistics` | 🚧 |
| `PUT /exchange/admin/request/<type>/<id>/accept/` | `POST /v1/admin/exchanges/:id/accept` | 🚧 |
| `PUT …/reject/` | `POST /v1/admin/exchanges/:id/reject` | 🚧 |
| `PUT …/awaiting-information/` | `POST /v1/admin/exchanges/:id/awaiting-information` | 🚧 |
| `GET /exchange/admin/courses/` | `GET /v1/admin/courses` | 🚧 |
| `GET /exchange/admin/course_units/` | `GET /v1/admin/occurrences` | 🚧 |
| `POST /exchange/admin/course/<id>/period/` | `POST /v1/courses/:id/periods` | 🚧 |
| `POST /exchange/admin/course_unit/<id>/period/` | `POST /v1/occurrences/:id/periods` | 🚧 |
| `PUT/DELETE …/period/<period_id>/` | `PUT/DELETE /v1/…/:id/periods/:periodId` | 🚧 |
| `GET /exchange/admin/classes/` | — | 🗑 dropped |
| `GET /exchange/admin/course_unit/periods/` | — | 🗑 dropped |
| `GET /exchange/admin/courses/periods/` | — | 🗑 dropped |

## Why this page exists

The new API is resource-oriented and unifies the three legacy exchange tables into one
`ExchangeRequest`. The legacy UI still speaks the old paths, so migration is per-surface:

1. pick a legacy route;
2. implement the new one (see [Planned endpoints](Planned-endpoints));
3. switch the frontend service/hook;
4. delete the legacy path/shim;
5. move the row here from 🚧/🔁 to ✅ (or remove it if the surface is gone).

Do not build new features on the legacy paths.

## See also

- [API Catalog](API-Catalog) — what is live
- [Planned endpoints](Planned-endpoints) — the design and implementation order
- [Exchange](Exchange) — the frontend still calling these legacy paths
- [Full route map](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md#15-full-legacy-to-new-route-map)

---

*Last verified: 2026-11-02*
