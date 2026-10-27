> The timetable planner: ten drafts, manual class selection, conflict detection, random fill, copy/paste
> and CSV. It runs **entirely in the browser**. **Status: current.**

## What it is — and what it is not

- It is **ten independent drafts** (“Horário 1”…“Horário 10”) over the same picked courses.
- It is **manual selection**: you choose a class per course in the active draft.
- It has **random fill**: sample conflict-free permutations and apply one.
- It is **not a solver**. There is no “generate every valid timetable” endpoint or algorithm; the
  drafts are user-authored, and “options” means those drafts.

All computation — conflicts, schedule placement, CSV — happens client-side. Picks are stored in
`localStorage`; cross-device sync (`PlannerState`) is 🚧.

## Data flow

```
CoursePicker
  └── pick a course → CourseInfo (occurrence + embedded classes + slots)
        └── added to every draft as a default CourseOption

ClassSelector (active draft)
  └── choose a class → CourseOption.picked_class_id

Schedule
  └── usePickedClasses() → ClassDescriptor[] → slots → LessonBoxes
        └── conflict detection → ConflictsContext

SelectedOptionController
  ├── rename draft
  ├── copy / paste (base64)
  ├── random fill
  └── CSV export
```

`CourseInfo` is the **legacy occurrence-shaped** type (`id`, `course_unit_id`, `course`, `ects`,
`classes`, `slots`), not the catalog `Course`. See [State & contexts](State-&-Contexts) and the
[glossary](Glossary).

## Components

| Component | Role |
| --- | --- |
| `Sidebar` | Shell: session, drafts, active draft controls, courses, clear button |
| `sidebar/SessionController` | Login/user, collaborative session entry, CSV export |
| `sidebar/OptionsController` | Sortable list of the ten drafts; click to select |
| `sidebar/SelectedOptionController` | Rename, copy/paste, random fill |
| `sidebar/CoursesController` | Picked courses, class selectors, course picker |
| `sidebar/CoursesController/PlannerClassSelector` | Class selection + per-course lock + preview |
| `schedule/PlannerSchedule` | Derives classes/slots and renders `Schedule` |
| `Schedule` | Day/hour grid, hidden lesson types, grid toggle, conflicts |
| `schedules/SlotBoxes` → `LessonBox` | One lesson box; computes conflicts against the other classes |
| `ScheduleType` | Lesson-type visibility checkboxes |
| `ResetDataModal` | Clear planner storage (modal) |

## The draft model

See [State & contexts](State-&-Contexts#planner-shapes) for the full shapes. The essentials:

- `multipleOptions: Option[]` — always ten entries, ids `0`–`9`, names `Horário 1`–`Horário 10`.
- `selectedOption` — an **index** into that array.
- Each `Option.course_options` has one `CourseOption` per picked course.
- `picked_class_id` — the class chosen in this draft, or `null`.
- `locked` — per course **per draft**; random fill and manual changes should respect it.
- `filteredTeachers` / `hide` — teacher filter and hidden lesson types for the draft.

Adding a course appends a default `CourseOption` to **all ten drafts**. Removing it removes it from
all ten. Clearing the active draft (`Limpar`) sets every `picked_class_id` to `null` and every
`locked` to `false` in that draft only.

## Class selection

`PlannerClassSelector` finds the `CourseOption` by `course.id` in the active draft and renders the
class selector with:

- **lock** — writes `locked` back to the draft; also used by random fill;
- **preview** — shows a class without committing it; `removePreview` restores the previous id;
- **selection** — writes `picked_class_id` and closes the selector.

The class list comes from `CourseInfo.classes`, which was fetched when the course was picked
(`/class/:id/` on the legacy API). There is no per-class fetch at selection time.

## Conflict detection

Two slots conflict when they overlap on the same day:

```ts
first.day === second.day &&
first.start_time < second.start_time + second.duration &&
second.start_time < first.start_time + first.duration
```

Severity depends on the lesson types:

| Severity | Meaning |
| --- | --- |
| `2` | Hard conflict — both lessons are mandatory |
| `1` | Soft conflict — at least one side is `T` (theoretical) or `O` (other) |
| `0` | No conflict |

`isMandatory` treats `O` as never mandatory, and `T` as mandatory only when `tClassConflicts` is on.
**The planner forces `tClassConflicts = false` on mount**, so T×anything is always soft here; the env
flag only affects the exchange schedule.

`ConflictsContext` exposes:

- `hasSomeConflict` — any severity ≥ 1;
- `conflictSeverity` — any severity === 2 (hard);
- `tClassConflicts` — the flag above.

The schedule also lets you hide lesson types; hidden slots are filtered out of rendering, so they do
**not** participate in the visible conflict calculation.

## Random fill

`RandomFill` builds a Cartesian product generator over the classes of each picked course and keeps
only conflict-free combinations (`isValidSchedule`). It samples up to **1000** permutations
(`STEP`), chooses one at random, and writes its classes into the active draft.

- Locked courses are fixed to their current class.
- The class-name filter (`uniqueClasses`) restricts which class names may be used.
- No candidate → a toast says no conflict-free combination was found.

Performance is bounded by the 1000-step sample, not by the full search space, but the generator still
enumerates lazily and can be slow with many courses/classes.

## Copy / paste

- **Copy** encodes `course_id#picked_class_id;…` as base64 and writes it to the clipboard.
- **Paste** decodes the string, fetches any courses not yet picked (`/course_unit/:id/`), appends
  them to the picked list and to every draft, then applies the class ids to the active draft.

The encoded ids are **occurrence-shaped**, not a portable catalog id. Pasting works because the
legacy API accepts the same ids; it is not a stable share format across API versions.

## CSV export

`CsvExport` writes one row per picked course:

```
Ano,Nome,Sigla,Horário 1,…,Horário 10
```

Each draft column is the class name chosen in that draft (empty if none). The file is generated in the
browser as `schedule.csv`; there is no server-side export.

## Persistence

Everything survives a reload through `localStorage` (`niaefeup-tts.multiple-options`,
`.selected-option`, `.picked-courses`, …). The setters in `MultipleOptionsContext` write through on
every change.

- Nothing is sent to the backend today.
- `PlannerState` is designed to sync picks/classes per `(user, year)` as an opaque hash; per-device
  settings stay local. See [Planned endpoints](Planned-endpoints).

## Known issues

These are real and affect behaviour; do not treat the old wiki page as authoritative.

1. **`CourseOption.course_id` is used inconsistently.** It is created from `CourseInfo.id`, but:
   - the CSV export, random-fill **generation**, and class selector compare it to `CourseInfo.id`;
   - random-fill **application**, `courseHasClassPicked`, and the teacher-filter storage compare it to
     `course_unit_id`.

   At least one group is wrong whenever those two ids differ. Trace every use before changing the
   field.
2. **Random fill can select classes it then fails to apply** for the same reason: generation matches
   on occurrence id, application looks up `course_unit_id`. Treat random fill as unreliable until the
   id semantics are normalised.
3. **`filteredTeachers` starts as `null`** although the type says `Array<number>`; it is filled when
   the course is added, but a default `CourseOption` violates the type.
4. **`picked_class_id` is typed `number` but is `null`** until a class is chosen.
5. **T-class conflicts are disabled** in the planner (`setTClassConflicts(false)`), regardless of
   `VITE_APP_T_CLASS_CONFLICTS`.
6. **No cross-device sync, no real collaboration.** The collaborative session modal shares presence,
   not the planner state.

## Adding a planner feature

1. Decide whether it is **per draft** or **global**; per-draft fields belong on `CourseOption` or
   `Option`.
2. Read/write through `MultipleOptionsContext` so `localStorage` stays in sync.
3. Respect `locked` for anything that changes a class.
4. Use `schedulesConflict` / `conflictsSeverity` instead of re-implementing overlap math.
5. If it changes the schedule, verify the conflict context updates (`hasSomeConflict`,
   `conflictSeverity`).
6. Add an analytics event if the feature is user-visible and measurable.
7. Update this page and [State & contexts](State-&-Contexts) if the shape changes.

## See also

- [State & contexts](State-&-Contexts) — drafts, storage keys and known mismatches
- [Data fetching](Data-Fetching) — where `CourseInfo` and classes come from
- [Glossary](Glossary) — occurrence, class, option, picked course
- [Real-time collaboration](Real%E2%80%90time-collaboration-%28WIP%29) — the presence-only modal
- [Planned endpoints](Planned-endpoints) — `PlannerState` sync

---

*Last verified: 2026-10-27*