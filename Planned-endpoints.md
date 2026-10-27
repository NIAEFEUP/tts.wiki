# Planned endpoints

> **🚧 None of these routes exist.** They are the agreed design for the next stages of the backend,
> kept in one place so nobody mistakes them for a contract. **Do not build a client against them.**

The source of truth is
[`apps/backend/docs/endpoints.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md),
which carries the request/response shapes, query params and legacy mapping. This page is the map:
what is designed, in what order, and where the boundary is.

Per-resource wiki pages are written **when a group is implemented**, not before. Until then, this is
the only planned-endpoint page.

## What is live today

| Area | Routes | Page |
| --- | --- | --- |
| Auth | 9 | [Auth API](Auth-API) |
| Faculties, courses, course units | 8 | [Faculties API](Faculties-API) · [Courses API](Courses-API) · [Course units API](Course-units-API) |
| Service (`/`, `/health/`) | 2 | [API Catalog](API-Catalog) |

That is **19 registered routes**. Everything below is on top of them.

## Designed groups

| Status | Group | Key routes | Notes |
| --- | --- | --- | --- |
| 🚧 | Occurrences | `GET /occurrences`, `/:id`, `/:id/classes`, `/:id/slots`, `/hashes` | The occurrence is the teaching instance; classes and slots hang off it |
| 🚧 | Classes and slots | `GET /classes/:id`, `/:id/students`, `GET /slots/:id`, `/:id/professors` | Read models for the planner; admin sees enrolled students |
| 🚧 | Users and students | `GET /users/me`, `/schedule`, `/enrollments`, `/eligible-occurrences`, `GET /students/:nmec` | Profile, Sigarra resync, eligibility |
| 🚧 | Planner state | `GET`/`PUT`/`DELETE /users/me/planner-state/:year` | Cross-device sync of the frontend-owned blob |
| 🚧 | Exchanges | `GET`/`POST /exchanges`, `/:id`, `/accept`, `/claim`, `/related`, `/verify/:token` | `DIRECT`, `MARKETPLACE`, `URGENT` in one resource |
| 🚧 | Admin exchanges | `GET /admin/exchanges`, `/statistics`, `/:id/accept`, `/reject`, `/awaiting-information`, `/assign` | Scoped by `AdminCourse` / `AdminOccurrence` |
| 🚧 | Enrollment requests | `GET`/`POST /enrollment-requests`, `/:id`, admin accept/reject | Enrol or drop a class |
| 🚧 | Period management | `POST`/`PUT`/`DELETE /occurrences/:id/periods` | Exchange windows |
| 🚧 | Admin scoping | `GET /admin/courses`, `/admin/occurrences` | What the current admin can manage |
| 🚧 | Real-time collaboration | Socket.IO handshake + planner events | Designed only; no server implementation |
| 🗑 | Server-side CSV export | `GET /admin/exchanges/export.csv` | Dropped; the frontend exports CSV locally |

The design totals **69 core endpoints + 3 compatibility routes = 72**. The compatibility routes are
already live as aliases; the rest are not.

### Conventions the design assumes

- `?` = authenticated; `admin` = `isAdmin` **and** the relevant `AdminCourse` / `AdminOccurrence`
  scope.
- Admin lists use `?page=` / `?page_size=`.
- Exchange lists use `?page=` / `?limit=`.
- Admin filters: `activeCourse`, `activeCurricularYear`, `activeStates`.
- Every failure still uses the [`{ error, code }` contract](API-Catalog#error-contract); new domain
  codes are added at the throw site.
- **Planner state is an opaque blob.** The backend stores `{ state, schemaVersion }` as JSON and
  returns `updatedAt`; the frontend resolves conflicts. The backend does not validate the planner's
  internal shape, so the model can evolve without a migration.

## Suggested order

From the design document, in dependency order:

1. **Occurrences + classes + slots** — the planner cannot move off the legacy API without these.
2. **Student state** — schedule, enrolments, eligibility.
3. **Planner state** — cross-device persistence.
4. **Exchanges** — create, detail, lifecycle, claim.
5. **Admin** — exchange queue, statistics, scoping.
6. **Enrollment requests** — student create, admin decide.
7. **Periods** — admin-managed exchange windows.
8. **Collaboration** — Socket.IO, last.

Each step should also delete the corresponding legacy fetch helper from
`apps/frontend/src/api/backend.ts` once the frontend is migrated.

## Promoting a planned route

When a group is implemented:

1. write its resource page under `04-api/` (shapes, errors, examples);
2. move its rows into the [API Catalog](API-Catalog) index;
3. remove the group from this page;
4. update `apps/backend/docs/endpoints.md` if the contract changed during implementation;
5. link the resource page from `_Sidebar.md`.

The implementation checklist is in [Adding an endpoint](Adding-an-endpoint).

## Not designed

- **Pagination for catalog reads** — not needed at the current catalog size.
- **API version negotiation** — `/v1` in the path is the only mechanism.
- **Webhooks / public API tokens** — no consumers.

## See also

- [API Catalog](API-Catalog) — what is live
- [API design document](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md) — full shapes
- [Glossary](Glossary) — occurrence, class, exchange, enrollment request
- *Legacy route map* 🚧 — Django → new route appendix

---

*Last verified: 2026-10-27*