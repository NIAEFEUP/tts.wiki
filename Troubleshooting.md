> A triage index for local setup and first-run problems. Each row points at the page or command that
> owns the fix; this page does not duplicate the deep references. **Status: current.**

## Before anything else

```bash
bun --version          # ≥ 1.4
docker compose ps      # postgres healthy?
curl -s localhost:3000/health
curl -s -o /dev/null -w '%{http_code}\n' localhost:3100
```

| Check | Expected |
| --- | --- |
| `docker compose ps` | `postgres` healthy on `127.0.0.1:5434` |
| `/health` | `200 { "status": "ok" }` |
| `localhost:3100` | SPA loads |
| `apps/backend/.env` | exists, with `DATABASE_URL` and `ADMIN_UP` |
| `apps/frontend/.env` | exists (optional; schema defaults work) |

## Symptom → where to go

| Symptom | Likely cause | Fix / owner |
| --- | --- | --- |
| `docker compose up` fails / port busy | something already uses `5434` | stop the other Postgres, or change the port and `DATABASE_URL` |
| `bun run db:init` → `MIGRATION.PLANNING_FAILED` | database is not empty | [Diagnostics](Diagnostics#the-database-is-already-initialised) |
| `Cannot find module './contract.d.ts'` / unknown model | contract artefacts missing/stale | `cd apps/backend && bun run contract:emit` |
| Backend typecheck fails after a pull | stale contract or real type error | `bun run contract:emit`, then read the error |
| Frontend build can't resolve `tts-be` | backend declarations not emitted | `cd apps/backend && bun run typecheck` |
| CORS error / cookie not sent | wrong backend URL or origin allowlist | [Environments](Environments#url-and-prefix-consistency) |
| Login button does nothing / 404 | dev login disabled or wrong auth mode | [Auth in development](Auth-in-development#troubleshooting) |
| `401 unauthorized` on catalog calls | no session cookie | [Auth in development](Auth-in-development) |
| Exchange request tab says nothing is eligible | `eligible_exchange` is hardcoded false | [Exchange](Exchange#known-gaps) |
| Seeded catalog looks empty | wrong `DATABASE_URL`, or seeded another DB | [Seeding](Seeding) |
| Exchange pages have no demo data | ran `db:seed` instead of `db:seed:demo` | re-run `db:seed:demo` (truncates) |
| `/v1/faculties/FEUP` is 404 | fixture stores lowercase `feup` | [Seeding](Seeding#fixture-quirk-lowercase-faculty) |
| Admin menu missing | role is `USER`, or wrong account | [Auth in development](Auth-in-development#roles-and-the-admin-account) |
| Migration fails | placeholder/hash/origin problem | [Diagnostics](Diagnostics#a-migration-will-not-apply) |
| `/health` is 200 but data calls fail | health does not check the DB | [Diagnostics](Diagnostics) |
| Deep link 404s on refresh | SPA fallback missing | [Routing](Routing#deep-links-and-the-spa-fallback) |
| Blank page after deploy | stale shell/asset mismatch | [Monitoring](Monitoring#runbook-frontend-blank-stale-or-deep-links-404) |
| Frontend tests fail / none run | no runner is wired | expected; see [CI](CI#what-ci-does-not-run) |

## First-run checklist

```bash
# from the repo root
bun install
docker compose up -d --wait

cp apps/backend/.env.schema  apps/backend/.env
cp apps/frontend/.env.schema apps/frontend/.env
# edit apps/backend/.env: ADMIN_UP, dev SIGARRA credentials if needed

cd apps/backend
bun run contract:emit
bun run db:init
bun run db:seed:demo
```

Then:

```bash
cd apps/backend  && bun run dev
cd apps/frontend && bun run dev
```

If a step fails, stop there; later steps assume the previous one succeeded. Full setup:
[Local setup](Local-Setup) or the
[README](https://github.com/NIAEFEUP/tts/blob/HEAD/README.md#quick-start-fresh-clone).

## Resetting local state

```bash
# database volume + tables + seed (local only)
docker compose down -v
docker compose up -d --wait

cd apps/backend
bun run contract:emit
bun run db:init
bun run db:seed:demo
```

To reset only demo data, re-run `bun run db:seed:demo` (it truncates). To clear the planner in the
browser, use the planner reset control or delete the `niaefeup-tts.*` `localStorage` keys.

## Where the deep references live

| Topic | Page |
| --- | --- |
| Database errors, markers, drift | [Diagnostics](Diagnostics) |
| Migration workflow | [Contract & migrations](Contract-&-Migrations) |
| Seeds and what gets truncated | [Seeding](Seeding) |
| Auth failures | [Auth in development](Auth-in-development) |
| Runtime incidents / rollback | [Runbooks](Runbooks) |
| CI failures | [CI](CI) |
| Deployment failures | [Deployment](Deployment) |
| Variables per environment | [Environments](Environments) |

## Asking for help

Include:

1. the command you ran and its **full** error (not the last line);
2. `bun --version`, OS, and whether Docker is running;
3. `docker compose ps` output;
4. whether the error is local or deployed;
5. what changed immediately before it broke.

Post in the team channel or open an issue; issues are assigned by the project manager, not
self-assigned.

## See also

- [Local setup](Local-Setup) — the happy path
- [Reading paths](Reading-Paths) — role-based guides
- [README troubleshooting](https://github.com/NIAEFEUP/tts/blob/HEAD/README.md#troubleshooting)
- [Diagnostics](Diagnostics) · [Runbooks](Runbooks)

---

*Last verified: 2026-11-02*
