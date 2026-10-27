> Two seed scripts: **catalog only** and **catalog + demo exchange data**. Both truncate every table.
> **Status: current.**

## Commands

```bash
cd apps/backend
bun run db:seed        # catalog only — faculties, courses, course units, occurrences
bun run db:seed:demo   # catalog + users, classes, enrollments, exchanges, enrollment requests
```

| | `db:seed` | `db:seed:demo` |
| --- | --- | --- |
| Catalog | ✅ | ✅ |
| Demo users / classes / enrollments | ❌ (wiped) | ✅ |
| Exchange periods / requests | ❌ (wiped) | ✅ |
| Enrollment requests | ❌ (wiped) | ✅ |
| Admin scope | ❌ | ✅ |

The two are **mutually exclusive**. `db:seed` truncates the demo tables and leaves them empty;
`db:seed:demo` rebuilds everything. If you want the exchange UI to have data, finish with
`db:seed:demo`.

## Safety

Both scripts call one `TRUNCATE` across **every table in the contract**, with
`RESTART IDENTITY CASCADE`:

- all catalog rows, users, sessions, enrollments, exchanges, planner state — everything;
- auto-increment sequences reset, so a re-seed produces the same `CourseUnit` and `Class` ids;
- the whole seed runs inside one transaction, so a failure leaves the previous state intact.

There is a second guard: `assertLocalDatabase()` refuses to run unless `DATABASE_URL` points at a
**loopback host** (`127.0.0.1`, `localhost`, `::1`). That protects a deployed database from an
accidental local command — it is not a licence to point `DATABASE_URL` at staging.

> ⚠️ There is no “seed just one course” or “append” mode. Re-running is a full rebuild.

## What the catalog seed creates

The catalog comes from the committed fixture:

```
apps/backend/src/scripts/fixtures/feup-leic-meic-mesw.json
```

Current contents:

| Entity | Count | Notes |
| --- | --- | --- |
| Faculties | 1 | `feup` (see the case quirk below) |
| Courses | 3 | L.EIC (`22841`), M.EIC (`22862`), MESW (`10861`) |
| Course units | 97 | one per course-unit row in the scraper dump |
| Occurrences | 97 | one per `pv_ocorrencia_id` |

The fixture is real scraper data, not hand-written. It stores one `CourseUnit` per course rather than
guessing which units are shared across courses — the dump only exposes the occurrence id, not a
stable course-unit id.

### Fixture quirk: lowercase faculty

The fixture stores `faculty.acronym` as **`feup`** (lowercase), and the repository compares acronyms
exactly. A freshly seeded database therefore answers `404` for `/v1/faculties/FEUP` until the fixture
is normalised. Use the case that is actually stored, or fix the fixture/seed to normalise it.

## What the demo seed adds

Everything below is **hand-authored mock data**, not scraped:

| Area | What is created |
| --- | --- |
| Admin | `ADMIN_UP` (or `admin`), role from `ADMIN_ROLE`, full `AdminCourse` / `AdminOccurrence` scope unless the role is `USER` |
| Students | 9 fixed NMECs (L.EIC and M.EIC), names, one `StudentCourseMetadata` row each |
| Classes | 2 per demo occurrence (`1LEIC01`, `1LEIC02`, …), 30 vacancies |
| Enrollments | 4 occurrences per student, alternating classes so pairs end up in opposite classes |
| Exchange periods | every demo occurrence, 2026-09-01 → 2026-12-20 |
| Exchange requests | 9 requests covering `DIRECT` / `MARKETPLACE` / `URGENT` and the status/admin-state combinations |
| Enrollment requests | 4 requests covering pending, accepted, cancelled and awaiting-information |

The demo layer covers **L.EIC and M.EIC only**. MESW is in the catalog but not part of exchanges.

Student NMECs deliberately end in `999`; the frontend maps those to a mock avatar. They are not real
SIGARRA credentials — log in through dev login/OIDC as yourself and use the demo students as exchange
counterparts.

## `ADMIN_UP` and `ADMIN_ROLE`

| Variable | Default | Effect |
| --- | --- | --- |
| `ADMIN_UP` | `admin` | NMEC of the seeded admin account; `up…` is normalised away |
| `ADMIN_ROLE` | `ADMIN` | `USER`, `ADMIN` or `SUPERUSER` |

- Set `ADMIN_UP` to your own NMEC in `apps/backend/.env` to become the admin.
- `ADMIN_ROLE=USER` seeds the account but gives it **no** admin scope.
- If `ADMIN_UP` collides with a seeded student NMEC, the seed aborts with a clear error.
- The role is written at seed time only; logging in never elevates anyone.

## Regenerating the fixture

```bash
cd apps/backend
bun run catalog:extract
```

- Input: the repo-root **`database.db`**, the scraper's SQLite output. It is not committed, so a
  clean checkout cannot regenerate the fixture.
- Output: the committed JSON above.
- The extractor takes a FEUP slice and maps each legacy `course_unit` row to an `Occurrence` plus its
  own `CourseUnit`.
- Re-run it only when the scraper data changes; commit the resulting JSON.

## Typical workflow

```bash
# first setup
docker compose up -d --wait
cd apps/backend
bun run contract:emit
bun run db:init          # empty database only
bun run db:seed:demo

# after changing the schema locally
bun run contract:emit
bun run db:update
bun run db:seed:demo     # if the change dropped or reset data

# reset a messy local database
bun run db:seed:demo
```

`db:init` creates the tables on an **empty** database; it is not a reset command. If tables already
exist, use the migration path or drop the volume first.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Refusing to seed … only runs against a loopback DATABASE_URL` | `DATABASE_URL` points at a non-local host | Fix `.env`; never bypass this for a shared DB |
| `ADMIN_UP … collides with a seeded student NMEC` | You picked one of the demo `…999` NMECs | Choose another NMEC |
| Admin has no access | `ADMIN_ROLE=USER`, or you logged in as a different account | Set `ADMIN_ROLE=ADMIN` and re-seed |
| Exchange pages are empty | You ran `db:seed` instead of `db:seed:demo` | Re-run `db:seed:demo` |
| `db:init` fails with `MIGRATION.PLANNING_FAILED` | The database already has tables | Drop/wipe it, or migrate it forward |
| Catalog is empty after seeding | Wrong `DATABASE_URL` (seeded another DB) | Check the URL, then re-seed |

## Rules

- **Never run a seed against production.** The truncate is total; the loopback guard is the last
  line, not the first.
- **Finish with `db:seed:demo`** if you need exchanges.
- **Do not hand-edit the fixture.** Regenerate it with `catalog:extract`.
- **Do not rely on demo NMECs as logins.** They are roster data, not credentials.

## See also

- [Contract & migrations](Contract-and-migrations) — schema changes before seeding
- [Domain model](Domain-model) — what the rows represent
- [API Catalog](API-Catalog) — endpoints that read this data
- [Database guide](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md)
- *Diagnostics* 🚧

---

*Last verified: 2026-10-27*
