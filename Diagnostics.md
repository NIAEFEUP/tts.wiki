> Triage for database problems: how to tell a connection issue from a stale contract, a migration
> failure from schema drift, and what to run before asking for help. **Status: current.**

The migration workflow is in [Contract & migrations](Contract-and-migrations); this page is the
“something is wrong, where do I look?” path.

## First 60 seconds

```
A DB command or query failed
│
├─ "Cannot find module './contract.d.ts'" / unknown model or field
│     └─▶ stale artefacts: bun run contract:emit
│
├─ DRIVER.NOT_CONNECTED / ECONNREFUSED / connection refused
│     └─▶ PostgreSQL is down or DATABASE_URL is wrong
│
├─ MIGRATION.* / CONTRACT.MARKER_* / schema verification
│     └─▶ migration state: see the tables below
│
└─ the API answers but data is empty/wrong
      └─▶ check the seed and the actual row, not the schema
```

**`GET /health` does not check the database.** It returns `{ "status": "ok" }` from a static handler.
A healthy API with a dead database fails only when a route touches a repository.

## Two error shapes

Prisma 8 emits structured envelopes. Read the `code`, not just the human summary.

**CLI envelope** (`prisma …` commands):

```json
{
  "ok": false,
  "code": "MIGRATION.UNFILLED_PLACEHOLDER",
  "severity": "error",
  "summary": "Unfilled migration placeholder",
  "why": "…",
  "fix": "…",
  "meta": { "slot": "…" },
  "docsUrl": "https://docs.prisma.io/docs/orm/v8/reference/error-reference#MIGRATION.UNFILLED_PLACEHOLDER"
}
```

**Runtime envelope** (a query throws):

```ts
{ name: 'RuntimeError', code: 'DRIVER.NOT_CONNECTED', category: 'DRIVER', severity: 'error', message: '…', details: { … } }
```

Raw SQL driver errors carry no dotted code; route on `sqlState` (Postgres `23505` = unique violation,
`23503` = foreign-key violation) plus `constraint` / `table` / `column`.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Ran; no findings (warnings may still be present) |
| `2` | Could not run (config, missing file, cannot connect) |
| `3` | User aborted |
| `4` | Ran and **found something** — `db verify` / `db sign` drift or marker problems |

`4` is not a crash. Read the diagnostics in the envelope. Add `--json` for the machine envelope or
`-v` for the full fields.

## Commands

| Command | Answers | Clean result |
| --- | --- | --- |
| `bun run db:verify` | Does the live schema satisfy the contract? | Exit `0`; exit `4` = drift |
| `bun run db:schema` | What is actually in the database? | Printed tree |
| `bun run migration:status` | Pending vs applied, per space | Exit `0`; `warn` diagnostics are findings |
| `bun run migration:list` | What migrations exist in the graph? | Graph listing |
| `bun run migrate:show` | What would `migrate` run? | Ordered plan, **no writes** |
| `bun run db:sign` | Re-sign the marker after a deliberate manual fix | Exit `0`; `4` if the schema still disagrees |

`db:sign` does **not** fix drift. It records “the database is correct even though the marker says
otherwise”. If `db:verify` reports schema differences, reconcile them first.

## Symptom → cause → fix

### The API cannot reach PostgreSQL

| Check | Command |
| --- | --- |
| Is the container up and healthy? | `docker compose ps`, `docker compose logs postgres` |
| Is it accepting connections? | `docker compose exec postgres pg_isready -U tts -d tts` |
| Is the URL right? | `DATABASE_URL` should point at `127.0.0.1:5434` in local dev |
| Did the URL change? | Restart the backend; the client is constructed at boot but connects lazily |

Typical failures:

- `DRIVER.NOT_CONNECTED` / `ECONNREFUSED` — nothing listening, or the wrong host/port.
- `CONFIG.DB_CONNECTION_REQUIRED` — `DATABASE_URL` is unset for a CLI command.
- `password authentication failed` — wrong credentials (local defaults are `tts/tts/tts`).

The Prisma client is **lazy**: `createApp()` boots and `/health` answers even when the database is
down. The first repository call is what fails.

### Types are missing or stale

`contract.json` / `contract.d.ts` are git-ignored and generated. A fresh clone or a pulled contract
change leaves the client missing or out of date:

```
Cannot find module './contract.d.ts'
Property 'Occurrence' does not exist on type …
```

Fix:

```bash
cd apps/backend
bun run contract:emit
```

`bun run typecheck` and CI emit first, so direct `tsc` is the usual way to see this. Do not edit the
generated files.

### A migration will not apply

| Code | Meaning | Fix |
| --- | --- | --- |
| `MIGRATION.UNFILLED_PLACEHOLDER` | A `NOT NULL` column needs a backfill | Fill `placeholder(...)` in `migration.ts`, self-emit, migrate |
| `MIGRATION.HASH_MISMATCH` | `migration.ts` was edited without re-emitting | `node migrations/app/<dir>/migration.ts`, then `bun run migrate` |
| `MIGRATION.PLAN_ORIGIN_UNKNOWN` | No `db` ref, migrations exist | `bun run db:update`, or plan with `--from <hash>` |
| `MIGRATION.HASH_NOT_IN_GRAPH` | The `db` ref points past the graph | `bun run migration:ref:set -- db <hash>`, then re-plan |
| `MIGRATION.PATH_UNREACHABLE` | No path from the marker to the target | `bun run migrate:show`, then `migration:plan --from … --to …` |
| `MIGRATION.RUNNER_FAILED` | The runner could not classify an apply failure | Read `why` and `meta`; fix the reported SQL/constraint, re-run |
| `MIGRATION.PLANNING_FAILED` | The diff could not be planned | Read `meta.conflicts`; on `db:init` it usually means the DB is not empty |
| `CONTRACT.MARKER_MISSING` | The database has no marker | `bun run db:init` (empty DB), or `db:sign` if it already matches |
| `CONTRACT.MARKER_MISMATCH` | Marker hash ≠ contract hash | Migrate forward, or `db:sign` if the schema is deliberately correct |
| `CONTRACT.SCHEMA_VERIFICATION_FAILED` | Live schema does not satisfy the contract | `db:verify` for `meta.issues`; reconcile with `db:update` locally, or a migration |

Before applying anything to a shared database, run `bun run migrate:show` and review the package’s
`ops.json` and `migration.ts`.

### The database is “already initialised”

`bun run db:init` only works on an **empty** database. If tables exist, it fails with
`MIGRATION.PLANNING_FAILED`. Either migrate it forward, or wipe the local volume:

```bash
# local only — destroys the volume
docker compose down -v
docker compose up -d --wait
cd apps/backend
bun run contract:emit
bun run db:init
bun run db:seed:demo
```

### Data is empty or unexpected

- **Catalog empty** → wrong `DATABASE_URL` (seeded another database), or `db:init` was never run.
- **Exchange pages empty** → you ran `db:seed`, which wipes the demo layer. Re-run `db:seed:demo`.
- **Faculty lookups 404** → the fixture stores the acronym lowercase (`feup`), while the API compares
  exactly. See [Seeding](Seeding#fixture-quirk-lowercase-faculty).
- **Admin has no access** → `ADMIN_ROLE=USER`, or you logged in as a different account.
- **Ids changed** → `TRUNCATE … RESTART IDENTITY` resets sequences; request UUIDs are random by
  design.

### Runtime-only failures

| Code | Meaning | Fix |
| --- | --- | --- |
| `RUNTIME.TEMPORAL_UNAVAILABLE` | A query touched a Temporal-backed column without a global `Temporal` | Import `temporal-polyfill/global` before the first query (the client and seed already do) |
| `DRIVER.NOT_CONNECTED` with “Runtime is closed” | The client was closed before an awaited lazy query ran | `return await` the query, or move `db.close()` later |
| Unique violation (`23505`) | Duplicate key — often `User.email` or a natural key | Inspect `constraint`; fix the data or the upsert |
| Foreign-key violation (`23503`) | A referenced row is missing or being deleted | Inspect `table`/`constraint`; do not cascade away exchange sides |

## Reading a failed migration package

```
migrations/app/<dir>/
├── migration.json   from/to hashes + migration hash
├── ops.json         operations — do not edit
└── migration.ts     source; edit only for data transforms
```

- `migration.json` and `ops.json` describe **what** will run.
- `migration.ts` is where a `placeholder(...)` becomes a real backfill closure over `endContract`.
- After editing `migration.ts`, **self-emit** it (`node …/migration.ts`), or the next command throws
  `MIGRATION.HASH_MISMATCH`.
- Never edit `migrations/snapshots/`; they are the contract each package was planned against.

## Before asking for help

Include:

1. the exact command and its `--json` (or `-v`) output;
2. `bun run db:verify` and `bun run migration:status` output;
3. whether the database is local Docker or shared;
4. the migration directory involved, if any;
5. what changed immediately before it broke (contract edit, pull, restore, manual SQL).

## Rules

- **Do not use `db:update` on a shared database.** No history, no replay.
- **Do not `db:sign` to silence drift.** Sign only when you know the schema is correct.
- **Do not edit snapshots or `ops.json`.** Change the contract and re-plan.
- **Do not assume `/health` proves the DB is reachable.** It does not touch it.
- **Do not wipe a shared volume to “fix” init.** That is a local-only move.

## See also

- [Contract & migrations](Contract-and-migrations) — the workflow these commands belong to
- [Seeding](Seeding) — empty or missing demo data
- [Domain model](Domain-model) — what the schema should contain
- [Database guide](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md)
- [Prisma 8 error reference](https://docs.prisma.io/docs/orm/v8/reference/error-reference)

---

*Last verified: 2026-10-27*
