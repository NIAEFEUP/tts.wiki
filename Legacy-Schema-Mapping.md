> How the 26 Django tables became 22 Prisma models. **Status: current — reference only.**
> The full field-by-field document is
> [`apps/backend/docs/schema-migration.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/schema-migration.md);
> this page is the map, not a second copy.

The rewrite reduced 26 legacy tables to **22 models**. Most of the reduction is the exchange domain
(6 tables → 2); `PlannerState` is the only model with no legacy source. The legacy Django code in
`apps/backend/legacy/` is **reference only — do not modify it**.

## Table map

### Identity

| Legacy | New | Change |
| --- | --- | --- |
| Django `auth_user` | `User` | New table. PK is the bare NMEC string; no surrogate key. Legacy scattered `user_nmec` / `user_name` across tables. |
| Django `django_session` | `Session` | Opaque token, `sha256(token)` as PK; replaces Django's session table. |
| `exchange_admin` | — | Dropped. A one-column username list becomes `User.role`. |

### Catalog

| Legacy | New | Change |
| --- | --- | --- |
| `faculty` | `Faculty` | `last_updated` dropped; the course FK becomes the explicit `FacultyCourse` join. |
| `course` | `Course` | `faculty` FK removed → `FacultyCourse`; `plan_url` and `last_updated` dropped; `url` kept. |
| `course_unit` | `CourseUnit` + `Occurrence` | Split into the abstract unit and the `(unit, course, year)` teaching instance. `ects`, `url`, `hash`, `schedule_url` move to `Occurrence`. |
| `class` | `Class` | Composite FK `(occurrenceId, occurrenceYear) → Occurrence(id, year)`; the course unit is derived via the occurrence. |
| `professor` | `Professor` | Column renames (`professor_acronym` → `acronym`). |
| `slot` | `ScheduleSlot` | `day` → 0-based `dayOfWeek`; decimal hours → integer minutes. `classId` is **not** folded in. |
| `slot_class` | `SlotClass` | Kept as a real join: one lesson genuinely serves many classes (shared `T` lectures). |
| `slot_professor` | `SlotProfessor` | Composite PK `(slotId, professorId)`; legacy's OneToOne silently limited a slot to one professor. |
| `course_metadata` | — | Dropped; its only content was `ects`, now on `Occurrence`. |
| `course_group` | — | Dropped; no frontend consumer. |
| `course_unit_course_group` | — | Dropped; existed only to join the two above. |

### Student state

| Legacy | New | Change |
| --- | --- | --- |
| `user_course_units` | `Enrollment` | `user_nmec` → `userId`; the course unit is derived via `class.occurrence.courseUnit`. One row per class, so a student has several per unit. |

### Configuration

| Legacy | New | Change |
| --- | --- | --- |
| `exchange_expirations` | `ExchangePeriod` | Occurrence-scoped only; `is_course_expiration` deleted; `active_date`/`end_date` → `startsAt`/`endsAt`. |
| `exchange_admin` | — | Dropped → `User.role`. |
| `exchange_admin_courses` | `AdminCourse` | `exchange_admin` → `userId`. |
| `exchange_admin_course_units` | `AdminOccurrence` | Scoped to an **occurrence**, not an abstract unit; composite `(occurrenceId, occurrenceYear)`. |
| `info` | — | Dropped; no reader. |

### Exchanges — 6 tables → 2

| Legacy | New | Change |
| --- | --- | --- |
| `direct_exchange` | `ExchangeRequest` | `issuer_nmec` → `creatorId`; `accepted` + `canceled` → `status`; `admin_state` → enum; gains `type`. |
| `marketplace_exchange` | `ExchangeRequest` | Same folds; `targetUserId` + `status` replace the marketplace FK. |
| `exchange_urgent_requests` | `ExchangeRequest` | Same folds; `message` survives (urgent only). |
| `direct_exchange_participants` | `ExchangeItem` | **Gains `userId`** — two rows per swap, one per student. Class-name strings → `fromClassId` / `toClassId`. |
| `marketplace_exchange_class` | `ExchangeItem` | One row; `userId` = issuer. |
| `exchange_urgent_request_options` | `ExchangeItem` | One row; `userId` = issuer. |

### Enrollment requests

| Legacy | New | Change |
| --- | --- | --- |
| `course_unit_enrollments` | `EnrollmentRequest` | `user_nmec` → `userId`; `accepted` → `status`; `admin_state` → enum. |
| `course_unit_enrollment_options` | `EnrollmentRequestOption` | FK → `requestId`; `date` dropped. |
| `student_course_metadata` | `StudentCourseMetadata` | Unchanged shape. |

### Planner

| Legacy | New | Change |
| --- | --- | --- |
| *(none)* | `PlannerState` | New. One row per `(user, year)`; `state` is an opaque hash string, not JSON. |

## State normalization

Legacy stored lifecycle as free text plus booleans, which allowed contradictory states.

| Legacy | New |
| --- | --- |
| `accepted = true`, `canceled = false` | `status = ACCEPTED` |
| `canceled = true` | `status = CANCELLED` |
| `accepted = false`, `canceled = false` | `status = PENDING` |
| `accepted = true`, `canceled = true` | `status = CANCELLED` — **canceled wins** |
| `admin_state = 'untreated'` | `adminState = UNTREATED` |
| `admin_state = 'treated'` | `adminState = TREATED` |
| `admin_state = 'rejected'` | `adminState = REJECTED` |
| `admin_state = 'awaiting-information'` | `adminState = AWAITING_INFORMATION` |
| Table tells the type | `type = DIRECT` / `MARKETPLACE` / `URGENT` |

The `accepted = true, canceled = true` row is real: re-submitting a marketplace offer set
`canceled = True` without clearing `accepted`. It means “claimed, then superseded” — no longer
active, so `CANCELLED` is correct. Apply `canceled` first, then `accepted`.

`status` and `adminState` are deliberately independent: an admin can approve while students are still
deciding, and rejection exists in exactly one place.

## Structural changes worth knowing

- **`ExchangeItem` is per participant.** A direct swap has two rows, each with its own `from`/`to`
  and `accepted`. “Accepted by all” is derived, not stored.
- **Class references are enforced at the DB level.** `fromClassId` / `toClassId` are composite FKs
  including the item's occurrence, so a class cannot be from a different occurrence.
- **`userId` is `ON DELETE RESTRICT`.** Cascading away one side would make “all accepted” true with a
  participant missing; deletion must cancel requests explicitly.
- **`CourseUnit` and `Occurrence` are separate.** `ects`, `url` and `hash` are per occurrence; the
  same subject in another course or year is another occurrence.
- **Time is integer minutes.** The legacy `decimal(3,1)` hours made overlap checks compare floats.
- **`is_composed` is gone.** The fact it encoded — which classes share a lesson — is `SlotClass`.

## Dropped columns

| Column | Why |
| --- | --- |
| `last_updated` (faculty, course, course_unit, class, slot) | Written by the fetcher, never read |
| `plan_url` (course) | No consumer |
| `is_course_expiration` | Made the same row visible through one endpoint and invisible through another |
| `is_composed` (slot) | Replaced by `SlotClass` |
| `schedule_url` (course_unit) | No consumer |
| `professor_id` (slot) | Redundant with `slot_professor` |
| `course_unit_id` (user_course_units) | Derivable via `class.occurrence.courseUnit` |
| `course_unit`, `course_unit_name`, `course_unit_acronym` (options) | Denormalized copies that could disagree |
| `participant_name`, `issuer_name`, `user_name` | Denormalized copies of `User.name` |
| `date` (option tables) | Parent row has `createdAt` |

## Migration hazards

The full document details four hazards that make the exchange step the hardest. Summary:

1. **Class names are strings** on legacy option tables (`1LEIC01`). They must resolve via
   `(name, occurrenceId, occurrenceYear)`; unresolved rows need a decision, not a silent drop.
2. **Course-level periods collide.** Legacy could insert the same `(occurrence, year, starts, ends)`
   twice with different `is_course_expiration` flags; deduplicate before the new PK rejects it.
3. **Duplicate direct-exchange items** exist in legacy. The new per-participant PK will reject them;
   preserve distinct moves/acceptance or quarantine them.
4. **Participants without accounts.** Legacy stored `participant_nmec` as free text. `ExchangeItem`
   now needs a `User` row: create shadow users (`email = NULL`) or require login and quarantine the
   rest. Never invent emails.

## See also

- [Domain model](Domain-model) — the new relationships and invariants
- [Data model](Data-model) — columns, keys and indexes
- [Contract & migrations](Contract-and-migrations) — how to apply schema changes
- [Full legacy mapping](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/schema-migration.md)
- *Legacy route map* 🚧

---

*Last verified: 2026-10-27*
