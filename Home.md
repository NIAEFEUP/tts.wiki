# TTS — Time Table Selector

**TTS** lets FEUP students explore every valid combination of class schedules before the semester
starts. Pick the courses you are taking, choose classes, and the planner shows the timetables that
actually fit. Class exchanges and collaborative planning build on top of that.

Built and maintained by **[NIFEUP](https://ni.fe.up.pt)**.

| | |
| --- | --- |
| **Production** | <https://tts.niaefeup.pt> |
| **Repository** | <https://github.com/NIAEFEUP/tts> |
| **Issues & milestones** | <https://github.com/NIAEFEUP/tts/issues> |

> **Project status (October 2026)** — the backend is being rewritten from the legacy Django app to
> Bun + Elysia + Prisma 8. Session auth and the read-only catalog (faculties, courses, course units,
> a unit's occurrences) are implemented. Occurrence/class detail, planner state, exchanges, admin
> tooling and real-time collaboration are **designed but not built**. Anything marked 🚧 in these
> docs does not exist yet.

## Start here

| I want to… | Go to |
| --- | --- |
| **Run TTS on my machine** | [Quick start in the repo README](../../README.md#quick-start-fresh-clone) |
| **Contribute a change** | [CONTRIBUTING.md](../../.github/CONTRIBUTING.md) — branching, commits, PRs, code standards |
| **Understand the codebase** | [Project map](#project-map) below; the architecture guide is 🚧 |
| **Call or extend the API** | [API design doc](../../apps/backend/docs/endpoints.md) and the live spec at `/openapi` in dev |
| **Work on the backend** | [Tech stack](../../apps/backend/docs/tech-stack.md) · [Database](../../apps/backend/docs/database.md) |
| **Work on the frontend** | The frontend guide is 🚧 — start from `apps/frontend/src` |
| **Deploy or operate it** | [Docker section of the README](../../README.md#docker); ops pages are 🚧 |
| **Learn the domain language** | [Glossary](https://github.com/NIAEFEUP/tts/blob/HEAD/docs/wiki/00-orientation/glossary.md) — `course` ≠ `course unit` ≠ `occurrence` ≠ `class` |

> Pages marked 🚧 are still being written. The full inventory, including every missing page, lives in
> the [wiki tracker](TODO.md). If a topic you need is not there yet, open an issue — that is how it
> gets prioritised.

## What TTS is made of

| Layer | Stack |
| --- | --- |
| Runtime & package manager | **Bun** ≥ 1.4 (workspace monorepo) |
| Backend | **Bun + Elysia**, **Prisma 8** (contract-first), **PostgreSQL 16** |
| Frontend | **React 19 + Vite 5**, **Tailwind CSS v4**, React Router v6 |
| Data fetching | **SWR** + **Eden Treaty** (type-safe client generated from the backend routes) |
| Real-time | **Socket.IO** (collaborative sessions — 🚧 not implemented) |
| Validation | **Zod** (config/env) + **varlock** (typed env vars) |
| Formatting & linting | **Oxfmt** + **Oxlint** — *not* Prettier/ESLint |
| SIGARRA access | **`@tts/sigarra`** — Fern-generated TypeScript SDK from a hand-written OpenAPI spec |

## Project map

```
.
├── apps/
│   ├── backend/                 # Bun + Elysia + Prisma 8 API
│   │   ├── src/
│   │   │   ├── application/     # Use-cases (business logic)
│   │   │   ├── core/            # Auth, config, utilities
│   │   │   ├── domain/          # Entities, ports, value objects (framework-free)
│   │   │   ├── infrastructure/  # Prisma, external adapters
│   │   │   └── interface/       # Routes, middleware, validators
│   │   ├── docs/                # API design, tech stack, database, schema migration
│   │   ├── tests/               # bun:test suites (no database required)
│   │   └── legacy/              # Old Django backend — deprecated, do not modify
│   └── frontend/                # React + Vite SPA
│       └── src/                 # pages, components, contexts, hooks, api services
├── packages/
│   └── sigarra/                 # @tts/sigarra — Fern-generated SDK
├── docs/                        # Cross-cutting documentation (this wiki lives in docs/wiki/)
├── .github/                     # CI workflows, issue/PR templates, CONTRIBUTING
├── docker-compose.yaml          # PostgreSQL for local development
└── Dockerfile                   # Multi-stage images for both apps
```

The backend follows a layered, domain-driven pattern — dependencies point inward:
`interface` (thin routes) → `application` (use-cases) → `domain` (framework-free) ←
`infrastructure` (Prisma, adapters). Business logic never lives in a route, and `domain/` never
imports from the other layers.

## Quick start

From the repository root:

```bash
git clone git@github.com:NIAEFEUP/tts.git
cd tts

bun install                     # all workspaces: backend, frontend, sigarra
docker compose up -d --wait     # PostgreSQL on 127.0.0.1:5434 (tts/tts/tts)

cp apps/backend/.env.schema  apps/backend/.env
cp apps/frontend/.env.schema apps/frontend/.env
# set ADMIN_UP in apps/backend/.env to your NMEC to get an admin account

cd apps/backend
bun run contract:emit           # generate contract.json + contract.d.ts
bun run db:init                 # create tables (empty database only)
bun run db:seed:demo            # catalog + demo data; TRUNCATES every table
cd ../..
```

Then run the two dev servers in separate terminals:

```bash
cd apps/backend  && bun run dev   # http://localhost:3000
cd apps/frontend && bun run dev   # http://localhost:3100
```

Open <http://localhost:3100>. The full setup, environment variables and troubleshooting live in the
[README](../../README.md); a dedicated setup page is 🚧.

> ⚠️ `db:seed` and `db:seed:demo` truncate **all** tables. Never run either against a database whose
> data you care about.

## How this wiki works

- **One home per topic.** Each subject has exactly one canonical page; everything else links to it.
  Setup lives in the README, workflow in `CONTRIBUTING.md`, and deep dives here.
- **Status is explicit.** `✅` implemented · `🧪` implemented but untested · `🚧` planned or being
  written · `🔁` compatibility alias · `🗑` dropped.
- **Stale pages are visible.** Every page ends with the date and commit it was last verified
  against. If that date is old, treat the page as a lead, not a fact.

## Help

- Found a bug or want a feature? [Open an issue](https://github.com/NIAEFEUP/tts/issues/new/choose).
- Not sure where to start? Read [CONTRIBUTING.md](../../.github/CONTRIBUTING.md) and ask a
  coordinator — issues are assigned by the project manager, not self-assigned.
- SIGARRA SDK questions: [`packages/sigarra/README.md`](../../packages/sigarra/README.md).

---

*Last verified: 2026-10-27 · next review: 2027-01-27*
