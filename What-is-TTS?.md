# What is TTS

> The five-minute overview: the problem, what the app does, what exists today, and how the pieces
> fit together. **Status: current.**

**TTS (Time Table Selector)** is a web app that helps FEUP students build a class timetable that
actually fits. It is built and maintained by [NIAEFEUP](https://ni.fe.up.pt) and runs at
<https://tts.niaefeup.pt>.

## The problem

At the start of every semester each student has to choose, for every course unit, which **class**
(turma) to attend. A course unit usually has several classes, each with its own weekly lessons —
theoretical, practical, lab — and the combinations grow quickly:

- 5 course units × 4 classes each = 1,024 combinations before any constraint;
- many combinations clash in time;
- SIGARRA shows the catalog and each class's schedule, but not **which combinations fit together**.

Students end up doing this by hand, in a spreadsheet or on paper, and often discover a clash only
after enrolment.

## What TTS does

- **Browse the catalog** — faculties, degrees, course units and their classes, mirrored from SIGARRA.
- **Pick your course units** — add the units you are taking this semester.
- **Generate timetable options** — TTS combines classes and keeps the conflict-free schedules.
- **Compare and tune** — switch between options ("Horário 1", "Horário 2", …), lock a class you do
  not want to change, filter teachers, hide lesson types.
- **Export** — download the chosen timetable as CSV.
- **Exchange classes** — ask another student to swap classes when a schedule does not work out. 🚧
  Designed; not implemented in the new backend.
- **Plan together** — collaborative sessions for planning with friends. 🚧 Designed; not implemented.

## What exists today

| Area | Status | Notes |
| --- | --- | --- |
| Login — SIGARRA OIDC + local dev login | ✅ | Session cookie, roles assigned by seeding |
| Catalog reads | ✅ | Faculties, courses, course units, a unit's occurrences |
| Planner UI — options, conflicts, filters, CSV | ✅ | Runs in the browser; state currently in `localStorage` |
| Cross-device planner state | 🚧 | Model designed (`PlannerState`); no endpoint yet |
| Occurrence / class / slot detail API | 🚧 | Designed in the API doc |
| Exchange requests | 🚧 | Models designed; no endpoints |
| Enrollment requests | 🚧 | Models designed; no endpoints |
| Admin panel operations | 🚧 | Roles exist; scoped admin endpoints planned |
| Collaborative sessions | 🚧 | Designed; no server implementation |
| SIGARRA SDK | ✅ | `@tts/sigarra`, generated with Fern |

The API design doc marks individual routes with the same status markers:
[`apps/backend/docs/endpoints.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md).

## How it works

```
Browser
  React 19 + Vite + Tailwind
  SWR + Eden Treaty (typed API client)
        │ HTTPS, under /api
        ▼
  Elysia API (Bun)  ── Prisma 8 ──▶  PostgreSQL 16
        │
        ├──▶ SIGARRA      login (OIDC) + catalog source
        ├──▶ Resend       email (exchange verification — planned)
        └──▶ Sentry       errors and performance
```

- **The catalog is mirrored, not proxied.** A sync job copies faculties, courses, course units,
  occurrences, classes and slots from SIGARRA into PostgreSQL. SIGARRA is the source of truth; TTS
  only reads from it.
- **The planner runs in the browser.** Given the catalog, the frontend combines classes, detects
  conflicts and renders options. Picks and class choices are currently device-local; the planned
  `PlannerState` model will sync them across devices as an opaque hash.
- **Auth is a session cookie.** Production uses SIGARRA OIDC; local development uses a dev login
  gated by `DEV_LOGIN_ENABLED`. There is no JWT.
- **The API is public under `/api`.** The deployment (Niployments) adds that prefix; routes are
  declared under `/v1`.
- **The backend is mid-rewrite.** It replaces a Django app that still lives in
  `apps/backend/legacy/` for reference. Only the catalog and auth are live on the new backend.

## Built with

| Layer | Stack |
| --- | --- |
| Runtime & package manager | **Bun** ≥ 1.4 (workspace monorepo) |
| Backend | **Bun + Elysia**, **Prisma 8** (contract-first), **PostgreSQL 16** |
| Frontend | **React 19 + Vite 5**, **Tailwind CSS v4**, React Router v6 |
| Data fetching | **SWR** + **Eden Treaty** (type-safe client generated from the backend routes) |
| Real-time | **Socket.IO** — 🚧 collaborative sessions, not implemented |
| Validation | **Zod** (config/env) + **varlock** (typed env vars) |
| Formatting & linting | **Oxfmt** + **Oxlint** — *not* Prettier/ESLint |
| SIGARRA access | **`@tts/sigarra`** — Fern-generated TypeScript SDK from a hand-written OpenAPI spec |

More detail: [tech-stack.md](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/tech-stack.md).

## Who builds it

TTS is a NIAEFEUP project, maintained by FEUP students. Work is tracked in
[GitHub issues](https://github.com/NIAEFEUP/tts/issues); the contribution flow is in
[CONTRIBUTING.md](https://github.com/NIAEFEUP/tts/blob/HEAD/.github/CONTRIBUTING.md).

## See also

- [Reading paths](Reading-paths) — pick the guide for your role
- [Glossary](Glossary) — the vocabulary used across the codebase
- [Project map](Home#project-map) — repository layout
- [API design](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md)
- [Database guide](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md)

---

*Last verified: 2026-10-27 · source: `docs/wiki/00-orientation/what-is-tts.md`*
