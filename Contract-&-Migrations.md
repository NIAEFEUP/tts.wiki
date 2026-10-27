> Prisma 8 is **contract-first**: you edit a data contract, the system emits typed artefacts and plans
> migrations from the diff. **Status: current.**

This page is the workflow and the failure modes. The schema itself is in [Domain model](Domain-model);
the raw commands and recovery notes also live in
[`apps/backend/docs/database.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md).

## The pieces

| File | Role | Committed? |
| --- | --- | --- |
| `src/infrastructure/database/contract.prisma` | The data contract — the source of truth | ✅ edit this |
| `contract.json` | Machine-readable contract emitted from the source | ❌ generated, git-ignored |
| `contract.d.ts` | TypeScript types for the client and queries | ❌ generated, git-ignored |
| `src/infrastructure/database/prisma.ts` | Runtime client (`db`, `Db`) built from the artefacts | ✅ |
| `migrations/app/<timestamp>_<slug>/` | Migration packages | ✅ |
| `migrations/snapshots/<hash>/` | Contract snapshot each migration was planned against | ✅ |
| `migrations/app/refs/db.json` | The `db` ref: the contract hash the local DB was last brought to | ✅ |

`contract:emit` must run before anything imports the client. CI does it explicitly before the
typecheck and tests, because the artefacts are git-ignored and a fresh checkout does not have them.

## The loop

```
edit contract.prisma
      │
      ├── bun run contract:emit
      │
      ├── local dev ──▶ bun run db:update        (apply diff, no history)
      │
      └── shared/prod ─▶ bun run migration:plan  (write a migration package)
                              │
                              ├── review migration:show / migrate:show
                              ├── fill data transforms if needed
                              └── bun run migrate
```

## Quick path — local only

```bash
cd apps/backend
# 1. edit src/infrastructure/database/contract.prisma
bun run contract:emit        # regenerate contract.json + contract.d.ts
bun run db:update            # diff and apply directly
```

- It writes **no migration history** and cannot be replayed.
- It updates the `db` ref, so the next `migration:plan` knows where to start.
- **Never run this against a shared or production database.**

Use it for fast iteration on a throwaway local DB; switch to the formal path before opening a PR
that changes the schema.

## Formal path — reviewed and replayable

```bash
cd apps/backend
# 1. edit contract.prisma
bun run contract:emit
# 2. plan; writes migrations/app/<timestamp>_<slug>/
bun run migration:plan -- --name <slug>
# 3. inspect the package
bun run migration:show -- <dir-name-or-hash-prefix>
# 4. preview the full ordered plan, then apply
bun run migrate:show
bun run migrate
# 5. refresh the local db ref (it lags after a plain migrate)
bun run db:update
```

A package contains:

```
migrations/app/20261001T1200_add_users_table/
├── migration.json   manifest: from/to contract hashes + migration hash
├── ops.json         canonical operation list — do not edit
└── migration.ts     reviewable source; edit only for data transforms
```

- **Commit the package.** It is the migration history.
- **Review `ops.json` and `migration.ts`** before applying; destructive operations are called out by
  the planner.
- `migrate:show` previews everything that would run and writes nothing.

## The `db` ref and plan origin

Prisma 8's migration graph is a set of edges between contract hashes — there is no implicit “tip”.
`migration:plan` starts from:

1. `--from <hash>`, if given;
2. otherwise the `db` ref (`migrations/app/refs/db.json`);
3. otherwise an **empty database**.

Consequences:

- `db:init` and `db:update` write the `db` ref automatically.
- A plain `migrate` advances the database marker **but not the ref**. Refresh it with `db:update`
  (a no-op against an already-current DB).
- If migrations exist and there is no `db` ref, planning fails with
  `MIGRATION.PLAN_ORIGIN_UNKNOWN` rather than silently generating a full-create package.
- Do not reach for `--from @empty` reflexively: over an existing database it plans a from-scratch
  package that will collide with what is already there.

## Data transforms (backfills)

A new `NOT NULL` column with no default cannot be filled by the planner. It leaves a
`placeholder("slot-name")` in `migration.ts`.

Signs you need a transform:

- `migration:plan` reports `pendingPlaceholders: true`;
- `migrate` throws `MIGRATION.UNFILLED_PLACEHOLDER`.

How to fill it:

1. Open the generated `migration.ts`.
2. Replace each `() => placeholder("…")` with a real query closure built against `endContract` (the
   end-state client).
3. Self-emit the package:

   ```bash
   node migrations/app/<dir>/migration.ts
   ```

4. Apply:

   ```bash
   bun run migrate
   ```

Editing `migration.ts` without self-emitting produces `MIGRATION.HASH_MISMATCH`: the manifest hash no
longer matches the source.

## Verify and diagnose

```bash
bun run db:verify          # live DB vs contract: 0 = clean, 4 = drift
bun run db:schema          # print the live schema
bun run migration:status   # pending / applied state
bun run migration:list     # migration graph
```

- Run `db:verify` after manual SQL, a restore, or a failed migration.
- `db:sign` re-signs the database marker after a deliberate manual fix.
- Drift is not repaired by editing snapshots; reconcile the contract and the DB, then re-plan.

## Recovery

| Error | Cause | Fix |
| --- | --- | --- |
| `MIGRATION.HASH_MISMATCH` | `migration.ts` edited without self-emitting | `node migrations/app/<dir>/migration.ts`, then `bun run migrate` |
| `MIGRATION.UNFILLED_PLACEHOLDER` | A backfill placeholder is still there | Fill the transform, self-emit, migrate |
| `MIGRATION.PLAN_ORIGIN_UNKNOWN` | No `db` ref and migrations already exist | `bun run db:update`, or pass `--from <hash>` |
| `MIGRATION.HASH_NOT_IN_GRAPH` | The `db` ref points past the graph | `bun run migration:ref:set -- db <hash>`, then re-plan |
| `CONTRACT.MARKER_MISSING` | Fresh DB or wiped marker | `bun run db:init` |
| `CONTRACT.MARKER_MISMATCH` | DB is at a different contract version | Migrate forward, or `db:sign` if the DB is correct |
| `MIGRATION.PLANNING_FAILED` on `db:init` | The database is not empty | Drop/wipe it, or migrate it forward instead of init |

`db:init` only works on an **empty** database. If tables already exist, it is already initialised —
use the migration path.

## In CI and on deploy

- CI emits the contract before typecheck/tests; it does **not** apply migrations.
- Applying migrations is a deployment step (`bun run migrate`), not something the API does at boot.
- A migration package is reviewed like code: `ops.json` for the operations, `migration.ts` for any
  backfill logic, and the snapshot for the contract it targets.

## Rules

- **Do not edit `contract.json`, `contract.d.ts` or `migrations/snapshots/`.** Regenerate.
- **Do not hand-edit `ops.json`.** Change the contract and re-plan.
- **Do not run `db:update` against a shared database.** No history, no replay.
- **Do not run `db:seed` / `db:seed:demo` casually** — both **truncate every table**.
- **One logical change per migration**, with a clear `--name` (e.g. `add_planner_state`).
- **Commit the migration package and the contract change together.**

## See also

- [Domain model](Domain-model) — the entities and keys
- [Database guide](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md) — commands and recovery
- [Schema migration](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/schema-migration.md) — Django → Prisma mapping
- *Seeding* 🚧 · *Diagnostics* 🚧
- [Repositories](Repositories) — how the emitted contract is used at runtime

---

*Last verified: 2026-10-27*
