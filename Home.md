# TTS — Time Table Selector

**TTS** lets FEUP students explore every valid combination of class schedules before the semester
starts. Pick your course units, choose classes, and the planner shows the timetables that actually
fit. Built and maintained by [NIAEFEUP](https://ni.fe.up.pt).

| | |
| --- | --- |
| **Production** | <https://tts.niaefeup.pt> |
| **Repository** | <https://github.com/NIAEFEUP/tts> — Bun workspace monorepo |
| **Issues** | <https://github.com/NIAEFEUP/tts/issues> |

> **Status (October 2026):** the backend rewrite is in progress. Auth and the read-only catalog are
> live; planner sync, exchanges, admin and collaboration are designed but not built. 🚧 means the
> feature does not exist yet.

## Start here

| | |
| --- | --- |
| **[What is TTS](What-is-TTS)** | The problem, what the app does, and what exists today |
| **[Reading paths](Reading-paths)** | Ordered guides for newcomers, backend, frontend, ops and reviewers |
| **[Glossary](Glossary)** | The vocabulary: course, course unit, occurrence, class, option |
| **[API Catalog](API-Catalog)** | The 19 live endpoints, auth rules, and the error contract |

## Reference

[README](https://github.com/NIAEFEUP/tts/blob/HEAD/README.md) ·
[CONTRIBUTING](https://github.com/NIAEFEUP/tts/blob/HEAD/.github/CONTRIBUTING.md) ·
[API design](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/endpoints.md) ·
[Tech stack](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/tech-stack.md) ·
[Database](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/database.md) ·
[SIGARRA SDK](https://github.com/NIAEFEUP/tts/blob/HEAD/packages/sigarra/README.md)

## About this wiki

- Pages live in `docs/wiki/` and are reviewed in the same PR as the code they describe. 
- Status markers: `✅` implemented · `🧪` untested · `🚧` planned · `🔁` compat · `🗑` dropped. 
- The page plan and what is still missing are tracked in [#931](https://github.com/NIAEFEUP/tts/issues/931).

## Help

- Found a bug or want a feature? [Open an issue](https://github.com/NIAEFEUP/tts/issues/new/choose).
- Not sure where to start? Read [Reading paths](Reading-paths) or ask a coordinator — issues are
  assigned by the project manager, not self-assigned.

---

*Last verified: 2026-10-27 · next review: 2027-01-27*