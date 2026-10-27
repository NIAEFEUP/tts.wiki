# Glossary

> The vocabulary of TTS. Read this before touching the planner, the API or the database — most
> confusion in issues and PRs comes from one word meaning two things.

TTS sits on top of **SIGARRA**, FEUP's academic information system. The backend mirrors SIGARRA's
catalog into PostgreSQL and the frontend adds the planner on top. Many terms below are SIGARRA's, so
the Portuguese word is included where it helps.

Two naming rules keep the rest of this page short:

- **`Course` is the degree, not the subject.** A subject is a **course unit**.
- **`Class` is the group (turma), not the lesson.** A lesson is a **schedule slot**.

## The five words people mix up

| Term | One-line meaning | Not to be confused with |
| --- | --- | --- |
| **Course** | The degree: L.EIC, M.EIC, MESW | Course unit (the subject) |
| **Course unit** | The subject: BD, COMP, SDLE | Occurrence (that subject in a given year/course) |
| **Occurrence** | "BD, at L.EIC, in 2025/26" | Course unit (the abstract template) |
| **Class** | The group students enrol in: `1LEIC01` | Schedule slot (a lesson in time) |
| **Option** | One timetable draft: "Horário 1" | Course option (one unit's choice inside a draft) |

---

## University catalog

> ✅ Implemented. The read-only catalog endpoints are live; see the
> [API design doc](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md).

### SIGARRA

FEUP's academic information system (`sigarra.up.pt`). It is the source of truth for faculties,
courses, course units, occurrences, classes, slots, professors, and a student's current enrollments.
TTS does not write to SIGARRA; it mirrors what it needs.

### TTS

**Time Table Selector** — the planner built by [NIAEFEUP](https://ni.fe.up.pt). Students pick their
course units and classes, and TTS generates conflict-free timetable options.

### Academic year

The year a course unit is taught, written as its starting calendar year: **`2025` means the 2025/26
academic year**. Stored as an integer everywhere (`Course.year`, `Occurrence.year`,
`PlannerState.year`). It is not a calendar year and not a date.

### Semester

One half of an academic year: **`1` or `2`**. A `CourseUnit` declares which semester it belongs to;
an `Occurrence` inherits that from its unit.

### Faculty

An organic unit of the university, e.g. **FEUP**. Primary key is the acronym (`Faculty.acronym`). A
faculty offers many courses and a course can be offered by several faculties, joined through
`FacultyCourse` (many-to-many, explicit — Prisma 8 has no implicit m2m).

### Course

The **degree programme** — "Licenciatura em Engenharia Informática e Computação" (L.EIC), "Mestrado
em Engenharia de Software" (MESW). Model: `Course`. One row per `(Sigarra course id, academic year)`.

Do **not** use "course" for a subject such as BD. That is a course unit. The legacy frontend called
this a **`Major`**; the API and the current model call it `Course`.

`Course.courseType` holds SIGARRA's *tipo de curso* code. The value set is not settled: observed
values are `L` (licenciatura), `M` (mestrado), `D` (doutoramento) and `MI` (mestrado integrado), while
the contract comment says `L | M | P` and the seed fixture ships `B` for L.EIC. Do not validate
against a fixed list until [#891](https://github.com/NIAEFEUP/tts/issues/891) is resolved.

### Course unit (UC)

The **subject**, abstract and year-agnostic — "Bases de Dados" (`BD`), "Compiladores" (`COMP`).
Model: `CourseUnit`. It has an acronym, a name, a semester and the course it belongs to. It owns no
classes, no timetable and no exchange data.

An occurrence is the concrete instance of a course unit. When someone says "the UC's classes", they
usually mean the **occurrence's** classes.

### Occurrence

"This course unit, in this course, in this academic year" — BD at L.EIC in 2025/26, BD at M.EIC in
2025/26. Model: `Occurrence`, the entity the planner actually works with.

- Its `id` is SIGARRA's `pv_ocorrencia_id`.
- SIGARRA **reuses the same occurrence id across years**, so the real primary key is `(id, year)`.
  Never look an occurrence up by `id` alone.
- It owns `Class`, `ExchangePeriod`, `ExchangeItem`, `EnrollmentRequestOption` and `AdminOccurrence`.
- It carries `ects`, the SIGARRA page `url`, and a `hash` used to detect timetable changes.

### ECTS

Credits of an occurrence. It lives on `Occurrence`, not `CourseUnit`, because the same unit can carry
different weights in different courses.

### Class (turma)

A **group students enrol in** within an occurrence — `1LEIC01`, `1LEIC02`, `3MIEIC05`. Model:
`Class`. It has a name and optional `vacancies` (capacity), and owns a set of schedule slots.

SIGARRA has no stable class id, so `Class.id` is synthetic and scoped to its occurrence via
`(occurrenceId, occurrenceYear)`.

A class is **not** a lesson. One class has many slots per week, and one lecture can be shared by
several classes.

### Schedule slot (lesson / aula)

One **block of time in the timetable** — "T, Monday 09:00–10:30, room B001". Model: `ScheduleSlot`.
Holds `lessonType`, `dayOfWeek` (0 = Sunday), `startMinute` (minutes since midnight),
`durationMin`, and an optional `location`.

One lesson can serve many classes, so the class link lives in the `SlotClass` join table, not on the
slot.

> Legacy used decimal hours (`start_time: 9.5`) and `day`; the new model uses integer
> `startMinute`/`durationMin` and `dayOfWeek`. Do not mix them.

### Lesson type

What kind of lesson a slot is:

| Code | Meaning |
| --- | --- |
| `T` | Ensino teórico — lecture |
| `TP` | Ensino teórico-prático |
| `P` | Ensino prático |
| `PL` | Ensino prático e laboratorial |
| `OT` | Orientação tutorial |
| `O` | Outra |
| `E` | Estágio |

### Professor

A teacher assigned to a slot. Model: `Professor`, keyed by SIGARRA's professor code, with optional
`acronym` and `name`. Linked to slots through `SlotProfessor`.

### Enrollment

A student's **current class assignment**, mirrored from SIGARRA — "this user is in class X". Model:
`Enrollment`, keyed by `(userId, classId)`. A student legitimately has several rows for one course
unit (one for the theoretical class, one for the practical), so do not assume one row per unit.

This is not an [enrollment request](#enrollment-request), which is a request to add or drop a unit.

### Occurrence hash

A short string on `Occurrence` that changes when the occurrence's timetable changes. The planner uses
it to detect stale cached schedules without re-fetching every occurrence. 🚧 The endpoint that
exposes it is designed but not implemented.

### Catalog

The read-only university data TTS mirrors from SIGARRA: faculties, courses, course units and
occurrences. It is seeded from fixtures in development and synced in production.

---

## The planner

> 🚧 Designed in the schema and the frontend, **not implemented in the new backend yet**. Planner
> state is currently local-only.

### Picked course

A course unit the student added to the planner. The frontend stores these in `pickedCourses` as
`CourseInfo` objects. Despite the name, a `CourseInfo` is **occurrence-shaped** — it carries the
occurrence/class data, not the `Course` (degree) fields.

### Option (draft)

One complete, generated timetable — shown in the UI as an icon and a name such as **"Horário 1"**.
Type: `Option`. The frontend keeps an array of them in `multipleOptions`, and `selectedOption` is the
index of the visible one.

Each option has its own choices, so switching to another icon shows a different timetable for the
same picked courses.

### Course option

One course unit's choice **inside one option** — which class was picked, whether it is locked, which
teachers are filtered out, and which lesson types are hidden. Type: `CourseOption`, stored in
`Option.course_options`.

### Locked

A course option whose class must not be changed when the planner regenerates the timetable. Locks
are a per-device preference and live in `localStorage`, not in the backend.

### Hidden lesson types

Lesson types filtered out of an option (for example, ignoring `T` lectures when checking for
conflicts). Also per-device, also in `localStorage`.

### Conflict

Two picked classes whose slots overlap in time. The frontend reports a severity:

- **2** — both clashing slots are mandatory;
- **1** — at least one is optional.

`T` lectures are optional unless the "theoretical class conflict" setting is on; `O` is never
mandatory. Conflicts are computed in the frontend, not stored.

### Class descriptor

The frontend's pairing of a `ClassInfo` with its `CourseInfo`, plus the optional `SlotInfo` that
caused a conflict. Used as the unit of schedule and conflict calculations.

### Schedule / timetable

The set of classes — one per picked course unit — that the student would attend. A **conflict-free**
schedule is one where no two selected classes overlap.

### Planner state

The student's cross-device planner data: which course units are picked and, for each option draft,
which class is chosen. Model: `PlannerState`, one row per `(userId, year)`. The backend stores a
**hash of the frontend's JSON**, not a parsed structure — the frontend canonicalises and hashes it,
and the backend is dumb storage.

Per-device settings — theme, active option, option names and icons, locks, hidden lesson types —
stay in `localStorage` and are **not** part of planner state.

### Preview / exchange schedule

A temporary schedule shown while building or reviewing an exchange. The planner keeps the original
schedule and an `exchangeSchedule` side by side so the user can compare before accepting.

---

## Exchanges

> 🚧 Designed, not implemented. The models exist in `contract.prisma`; no exchange endpoints are
> live yet.

### Exchange period

A window during which an occurrence accepts exchange requests. Model: `ExchangePeriod`, scoped to an
occurrence and defined by `startsAt`/`endsAt`.

Opening a whole course is a server-side fan-out over its occurrences. There is no
"course is open" flag — do not add one.

### Exchange request

A request to swap classes. Model: `ExchangeRequest`. It has a **type** and a **status**, and contains
one or more [exchange items](#exchange-item).

| Type | Meaning |
| --- | --- |
| `DIRECT` | Two named students swap classes with each other |
| `MARKETPLACE` | An open offer that any eligible student can claim |
| `URGENT` | One student asks; an admin approves and assigns a target |

### Exchange item

One participant's **move**: "I go from class A to class B, in occurrence X". Model: `ExchangeItem`.
A direct swap has one item per student — the row carries `userId` precisely because a two-way swap
cannot be represented without it. Each item has its own `accepted` flag; a direct exchange is accepted
when **every** item is accepted.

### Claim

Accepting a `MARKETPLACE` offer. Sets the request's `targetUserId` to the claiming student.

### Exchange status

The student-side lifecycle: **`PENDING` → `ACCEPTED`** (everyone accepted, the offer was claimed, or
an admin approved an urgent request) or **`PENDING` → `CANCELLED`** (creator withdrew, or a
conflicting exchange killed it).

### Admin validation state

The admin-side state, separate from the student lifecycle: `UNTREATED`, `TREATED`, `REJECTED`,
`AWAITING_INFORMATION`. Do not model admin decisions with booleans — that is what produced nonsense
states such as rejected-but-not-cancelled in the legacy system.

### Enrollment request

A request to **add or drop a course unit** (not a class swap). Model: `EnrollmentRequest`, with
options in `EnrollmentRequestOption`. Each option has an `enrolling` flag: `true` means "add this
unit", `false` means "drop it".

---

## Accounts, auth and permissions

> ✅ Implemented, except where marked.

### NMEC / "up" number

The student number, e.g. `202301234`. It is `User.id` — stored as **bare digits**, so
`up202207150` and `202207150` are the same user. `ADMIN_UP` in the backend env uses the `up…` form as
a convenience and is normalised on seed.

### Session

An opaque random token in an httpOnly cookie. Only its SHA-256 hash is stored (`Session.tokenHash`),
so a database leak does not yield usable cookies. Sessions are revocable; there is no JWT.

### Role

Global access tier on `User`, in strict ascending order: **`USER` → `ADMIN` → `SUPERUSER`**.
`ADMIN` unlocks the admin panel; `SUPERUSER` adds destructive/setup actions. Roles are assigned by
**seeding**, never by logging in.

### Admin scope

What an admin may actually act on, separate from the global role: `AdminCourse` (a whole course) and
`AdminOccurrence` (a single occurrence). `ADMIN` without a scope row can open the panel but not act
on everything.

### OIDC

The production login flow: `GET /v1/auth/login` redirects to SIGARRA, and `GET /v1/auth/callback`
exchanges the code for a user and sets the session cookie.

### Dev login

Local-only username/password login (`POST /v1/auth/dev-login`), gated by `DEV_LOGIN_ENABLED` and
forced off when `NODE_ENV=production`. With no body it uses `SIGARRA_USERNAME`/`SIGARRA_PASSWORD`.

### Compatibility route

A legacy route kept only because the un-migrated frontend still calls it — for example
`/oidc-auth/authenticate/`, `/auth/info/`, `/sigarra_login/`. They are mounted at the root, not under
`/v1`, and should be deleted once the frontend stops using them. Marked `🔁` in the API docs.

---

## Naming traps

These are the specific mistakes that have already caused bugs or confusing reviews.

| You see | It actually means |
| --- | --- |
| `Major` (legacy frontend) | `Course` — the degree |
| `CourseInfo` (frontend type) | An **occurrence** plus its classes, not a `Course` |
| `courseId` | `Course.id` — the degree id (e.g. L.EIC = 22841) |
| `courseUnitId` | `CourseUnit.id` — the subject id (synthetic) |
| `occurrenceId` | `Occurrence.id` — SIGARRA's `pv_ocorrencia_id`, unique only with `year` |
| `classId` | `Class.id` — synthetic; SIGARRA has no class id |
| `slotId` | `ScheduleSlot.id` — SIGARRA's lesson id |
| `year` | Academic year start (2025 = 2025/26), not a calendar year |
| `period` | Usually an **exchange period**, not a semester |
| `dayOfWeek` | 0 = Sunday; `day` (legacy) also used 0 = Sunday |
| `startMinute` | Minutes since midnight; legacy `start_time` was decimal hours (`9.5` = 09:30) |
| `course_unit_id` in a legacy URL | Usually the **occurrence** id (`pv_ocorrencia_id`), not `CourseUnit.id` |
| `classes` in the legacy API | Occurrence + class data, sometimes called `CourseInfo` |
| `enrollment` | Current class assignment; `enrollment request` is the add/drop request |
| `hash` | Occurrence timetable hash; `ExchangeRequest.hash` is an email-verification token |

## See also

- Data model: [`contract.prisma`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/src/infrastructure/database/contract.prisma)
- Wire schemas: [`catalog.schemas.ts`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/src/interface/routes/catalog.schemas.ts)
- Frontend types: [`@types/index.d.ts`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/frontend/src/@types/index.d.ts)
- API design (built + planned): [`endpoints.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md)
- Database guide: [`database.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md)

---

*Last verified: 2026-10-27 · source: `docs/wiki/00-orientation/glossary.md`*
