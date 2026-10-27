> **Internal build tracker** — not a published wiki page, and excluded from the wiki navigation.
> It records what is written, what is missing, and what each page is supposed to cover.

The plan behind this tracker is issue [#931 — Docs: Set up the centralized wiki](https://github.com/NIAEFEUP/tts/issues/931).
The API-related pages pair with [#930 — automate the OpenAPI ↔ catalog drift check](https://github.com/NIAEFEUP/tts/issues/930).

## Status key

- `[x]` done and linked from the home page
- `[ ]` missing
- `[ ] **Next**` the next page to write, in order

Keep this file updated **in the same PR** that adds or removes a page. When a page lands, also add it
to the relevant table on the home page (`docs/wiki/README.md`).

## Phase 0 — decisions & freeze

- [ ] `09-decisions/0001-wiki-publishing.md` — hosting decision: GitHub Wiki mirror (PAT/deploy key,
  since `GITHUB_TOKEN` cannot push wikis) vs. GitHub Pages build. Record the trade-off and the
  chosen sync mechanism.
- [ ] Old wiki `Home.md` banner pointing at the new entry point (done on GitHub, not in this repo).

## Phase 1 — foundation

- [x] `README.md` — home / navigation hub
- [x] `_Sidebar.md` — wiki sidebar; only existing pages are linked, planned pages stay italic
- [x] `00-orientation/what-is-tts.md` — problem, capabilities, feature status, architecture summary
- [x] `00-orientation/reading-paths.md` — newcomer, backend, frontend, ops and reviewer paths
- [x] `00-orientation/glossary.md` — faculty, course, course unit, occurrence, class, slot,
  period, exchange, enrollment request, planner state, option, picked course
- [ ] `01-getting-started/local-setup.md` — full-stack setup: Bun, Docker PostgreSQL on 5434,
  `contract:emit`, `db:init`, `db:seed:demo`, ports 3000/3100, daily loop
- [ ] `01-getting-started/environment-variables.md` — varlock, backend/frontend split, `ADMIN_UP`,
  `DEV_LOGIN_ENABLED`, OIDC vars, `VITE_APP_FEDERATED_AUTH`, secrets, what is safe to commit
- [ ] `01-getting-started/auth-in-development.md` — hosts entry, dev login, OIDC redirect in dev,
  compat routes, roles via seeding
- [ ] `01-getting-started/troubleshooting.md` — `MIGRATION.PLANNING_FAILED`, CORS, missing contract
  types, seed mistakes, port clashes, Docker health

## Phase 2 — API reference

- [x] `04-api/README.md` — conventions (base URL, `/api` mount, `/v1`, auth, error contract,
  status legend), the catalog table with the **19 registered routes**, and the designed-but-unbuilt
  groups
- [x] `04-api/adding-an-endpoint.md` — runbook: contract → port → repository → route → registration →
  auth guard → OpenAPI tag → tests/fakes → frontend client → catalog update
- [x] `04-api/auth.md` — login, callback, me, dev-login, logout, compat aliases, session cookie
- [x] `04-api/faculties.md` — list, detail, courses per faculty
- [x] `04-api/courses.md` — list, detail, units
- [x] `04-api/course-units.md` — detail, occurrences
- [x] `04-api/planned.md` — the 72-endpoint design in one page, behind a "not implemented" banner;
  per-group pages (`occurrences`, `users-and-planner`, `exchanges`, `admin`,
  `enrollment-requests`) are written **when the code lands**, not before
- [ ] `04-api/legacy-route-map.md` — Django → new route appendix
- [ ] Retire `apps/backend/docs/endpoints.md` into the pages above (or reduce it to a pointer)

## Phase 3 — architecture & internals

**Architecture**

- [x] `03-architecture/overview.md` — system diagram: browser → SPA → API → PostgreSQL / SIGARRA;
  trust boundaries, state map, environments
- [x] `03-architecture/backend-layers.md` — clean architecture, dependency rule, where new code goes
- [x] `03-architecture/request-lifecycle.md` — middleware → route → use-case → domain → repository →
  Prisma → error handler
- [x] `03-architecture/frontend-architecture.md` — rendering, routing, providers, data flow
- [x] `03-architecture/auth-and-sessions.md` — OIDC, opaque sessions, roles, dev login, compat routes
- [x] `03-architecture/domain-model.md` — entities and relationships, with a diagram
- [x] `03-architecture/sigarra-sdk.md` — Fern pipeline, post-generation patches, CI drift check
- [x] `03-architecture/real-time-collaboration.md` — 🚧 client skeleton only; event contract, gaps, security notes

**Backend**

- [x] `05-backend/directory-tour.md` — what lives where in `apps/backend/src`
- [x] `05-backend/error-handling.md` — `HttpError`, `ErrorCode`, handler, 422 vs 400, error-code map
- [x] `05-backend/validation.md` — Elysia `t` schemas vs Zod, where each is used
- [x] `05-backend/repositories.md` — ports, Prisma implementations, fakes for tests
- [x] `05-backend/testing.md` — `bun:test`, route tests through `createApp()`, support helpers, no DB
- [ ] `05-backend/email.md` — not implemented: no Resend dependency or code; email verification belongs to the planned exchange flow

**Database**

- [ ] **Next** `06-database/contract-and-migrations.md` — contract-first Prisma 8, quick vs formal path
- [ ] `06-database/data-model.md` — ER diagram + table reference
- [ ] `06-database/seeding.md` — catalog vs demo, what gets truncated, `ADMIN_UP`
- [ ] `06-database/diagnostics.md` — `db:verify`, recovery from common errors
- [ ] `06-database/legacy-schema-mapping.md` — Django → Prisma mapping (from `schema-migration.md`)

**Frontend**

- [ ] `07-frontend/directory-tour.md` — absorbs the old wiki `File-Structure` page, keeps the React primer
- [ ] `07-frontend/routing.md` — routes, guards, layout
- [ ] `07-frontend/state-and-contexts.md` — the context map, what is local vs backend-persisted;
  absorbs the old wiki `State-variables-structure` page (contexts, storage keys, selected option)
- [ ] `07-frontend/data-fetching.md` — SWR + Eden Treaty, caching, error handling
- [ ] `07-frontend/planner.md` — options, picked courses, schedule generation, locks; absorbs the old
  `Option` / `CourseOption` / `MultipleOptions` deep dive
- [ ] `07-frontend/exchange.md` — exchange flow end to end
- [ ] `07-frontend/styling.md` — Tailwind v4, `cn()`, Radix/Headless UI, theming

## Phase 4 — operations, decisions, archive

- [ ] `08-operations/environments.md` — local / dev / staging / production, URLs, secrets
- [ ] `08-operations/ci.md` — every workflow in `.github/workflows/` and what it gates
- [ ] `08-operations/deployment.md` — Docker images, Niployments `/api` mount, nginx, release flow
- [ ] `08-operations/monitoring.md` — Sentry tunnel, analytics, where to look when something breaks
- [ ] `08-operations/runbooks.md` — rollback, restore, rotate secrets, incident checklist
- [ ] `09-decisions/` — short ADRs: monorepo, Prisma 8, Elysia, Eden Treaty, varlock, Oxlint/Oxfmt,
  SIGARRA SDK, auth
- [ ] `10-archive/cutover-issues.md` — `docs/all-issues-guide.md`, clearly marked historical
- [ ] `01-getting-started/newcomer-workshop.md` — rewrite the old workshop against the monorepo

## Phase 5 — publishing & guardrails

- [ ] Sync `docs/wiki/**` to `NIAEFEUP/tts.wiki` on merge to `develop` (Action + PAT/deploy key),
  rewriting repo-relative links and mapping `README.md` → `Home.md`
- [ ] Markdown link checker in CI
- [ ] Wire the endpoint drift check from #930 to the catalog table
- [ ] PR template + `CONTRIBUTING.md` definition of done: docs updated in the same PR
- [ ] Quarterly stale review (check `Last verified` dates)

## Deliberately not duplicated

These topics already have a canonical home; the wiki links to them instead of copying them.

| Topic | Canonical home |
| --- | --- |
| Quick start, commands, env var reference, Docker | `README.md` |
| Branching, commits, PR flow, code standards | `.github/CONTRIBUTING.md` |
| Issue labels, milestones, assignment process | `.github/CONTRIBUTING.md` |
| SIGARRA SDK usage | `packages/sigarra/README.md` |
| API endpoint design (until Phase 2 lands) | `apps/backend/docs/endpoints.md` |
| Tech-stack rationale | `apps/backend/docs/tech-stack.md` |
| Database internals | `apps/backend/docs/database.md` |
| Django → Prisma schema mapping | `apps/backend/docs/schema-migration.md` |
| Cutover issue plan (historical) | `docs/all-issues-guide.md` |

Also merged or dropped from the original tree to avoid duplicate pages:

- `02-contributing/*` → `CONTRIBUTING.md` stays canonical; no wiki copies.

## Existing wiki disposition

| Old page | Disposition |
| --- | --- |
| `Home.md` | replaced by `docs/wiki/README.md` |
| `Running-the-project.md` | rewrite → `01-getting-started/local-setup.md` |
| `Federated-authentication-in-development-environment.md` | rewrite → `01-getting-started/auth-in-development.md` |
| `File-Structure.md` | absorb (keep React primer) → `07-frontend/directory-tour.md` |
| `State-variables-structure.md` | absorb → `07-frontend/state-and-contexts.md` |
| `Newcomer-workshop.md` | rewrite for the monorepo → `01-getting-started/newcomer-workshop.md` |
| `Contributing.md` | replace with a pointer to `.github/CONTRIBUTING.md` |

## Definition of done for a page

- [ ] Every claim verified against the code or a live run — no copied assumptions
- [ ] Links resolve (repo-relative links only; the publishing step rewrites them)
- [ ] 🚧 banner if the feature does not exist yet
- [ ] `Last verified` footer with date and source path
- [ ] Linked from the home page and removed from this tracker
- [ ] No duplication of a topic another page already owns

## Page template

```md
# Page title

> One-line purpose. Status: current / 🚧 designed, not implemented.

## Section

...

---

*Last verified: YYYY-MM-DD · source: `docs/wiki/<path>.md`*
```

## Publishing notes

- `README.md` maps to the wiki's `Home.md`.
- `_Sidebar.md` is a special wiki page: paste it into a page titled `_Sidebar` and GitHub renders it
  on every page.
- Wiki has no directories; paths become page names (e.g. `04-api/courses.md` → `04-api-courses`).
  The sync script decides the slug format; links must be rewritten consistently.
- Page titles are flat, human-readable names (`Local Setup`, `API Catalog`, `Planner`), not paths.
  When a page is written, turn its italic sidebar entry into a link and keep the order.
- Exclude this file (`TODO.md`) from the published navigation.
- `GITHUB_TOKEN` cannot push to wikis — use a PAT or an SSH deploy key.

## Log

| Date | Change |
| --- | --- |
| 2026-10-27 | Created the tracker; added the home page (`docs/wiki/README.md`). |
| 2026-10-27 | Added the glossary (`docs/wiki/00-orientation/glossary.md`); next page is the API catalog. |
| 2026-10-27 | Added the wiki sidebar (`docs/wiki/_Sidebar.md`): mirrors the folder structure, only Home and Glossary linked. |
| 2026-10-27 | Split `What is TTS` and `Reading paths` out of Home into `00-orientation/`; Home is now a hub. |
| 2026-10-27 | Trimmed Home to pitch + links; repository map and quick start moved to `What is TTS` / README. |
| 2026-10-27 | Added the API Catalog (`04-api/README.md`): 19 live routes marked ✅, designed groups marked 🚧. |
| 2026-10-27 | Added the adding-an-endpoint runbook (`04-api/adding-an-endpoint.md`). |
| 2026-10-27 | Split the API reference by resource: slimmed `04-api/README.md` to an index + cross-cutting rules; added `auth.md`, `faculties.md`, `courses.md`, `course-units.md`. |
| 2026-10-27 | Consolidated the design-only API pages into `04-api/planned.md`; per-resource pages now land with the code. |
| 2026-10-27 | Added the architecture overview (`03-architecture/overview.md`): diagram, state map, trust boundaries, environments. |
| 2026-10-27 | Added the backend layers guide (`03-architecture/backend-layers.md`): allowed imports, request shapes, where code goes. |
| 2026-10-27 | Added the request lifecycle (`03-architecture/request-lifecycle.md`): pipeline, failure table, worked examples. |
| 2026-10-27 | Added the frontend architecture (`03-architecture/frontend-architecture.md`): bootstrap, routes, providers, legacy data layer. |
| 2026-10-27 | Added auth & sessions (`03-architecture/auth-and-sessions.md`): OIDC flow, hashed session tokens, roles and scope, security limits. |
| 2026-10-27 | Added the domain model (`03-architecture/domain-model.md`): ER diagram, keys, invariants, schema caveats. |
| 2026-10-27 | Added the SIGARRA SDK guide (`03-architecture/sigarra-sdk.md`): spec, auth, Fern pipeline, patches, CI drift check. |
| 2026-10-27 | Added real-time collaboration (`03-architecture/real-time-collaboration.md`): client skeleton, assumed events, missing server, security notes. |
| 2026-10-27 | Added error handling (`05-backend/error-handling.md`): contract, live code inventory, 400 vs 422, frontend mismatch. |
| 2026-10-27 | Added validation (`05-backend/validation.md`): Elysia `t`, varlock, frontend Zod, response schemas. |
| 2026-10-27 | Added repositories (`05-backend/repositories.md`): ports, Prisma 8 patterns, mappers, fakes. |
| 2026-10-27 | Added testing (`05-backend/testing.md`): bun:test, in-process app, support helpers, what is not covered. |
| 2026-10-27 | Added the backend directory tour (`05-backend/directory-tour.md`): file map, task lookup, generated vs committed. |
