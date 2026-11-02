> Short architecture decision records (ADRs): the choice, the reason, and the consequence.
> **Status: current.** The long-form rationale is in
> [`apps/backend/docs/tech-stack.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/tech-stack.md);
> where the implementation diverged, the record says so.

## How to read these

- **Accepted** — implemented and in use.
- **Accepted, partially implemented** — the direction is settled; parts are still missing.
- **Proposed** — agreed in the tech-stack document but not built.

**Recorded** is the date this record was written, not necessarily the date the decision was first
made. Replace it with the decision date when that is known.

Records are append-only. If a decision changes, add a new record that supersedes the old one instead
of rewriting history.

| ID | Decision | Status | Recorded |
| --- | --- | --- | --- |
| [0001](#0001-monorepo-with-bun-workspaces) | Monorepo with Bun workspaces | Accepted | 2026-11-02 |
| [0002](#0002-bun--elysia) | Bun + Elysia runtime | Accepted | 2026-11-02 |
| [0003](#0003-prisma-8-contract-first) | Prisma 8, contract-first | Accepted | 2026-11-02 |
| [0004](#0004-clean-architecture-layers) | Clean architecture layers | Accepted | 2026-11-02 |
| [0005](#0005-oidc--opaque-session-cookie) | Sigarra OIDC + opaque session cookie, no JWT | Accepted | 2026-11-02 |
| [0006](#0006-elysia-t-for-http-validation-not-zod) | Elysia `t` for HTTP validation, not Zod | Accepted | 2026-11-02 |
| [0007](#0007-error-contract-error-code) | `{ error, code }` error contract | Accepted | 2026-11-02 |
| [0008](#0008-rest-under-v1-platform-adds-api) | REST under `/v1`, platform adds `/api` | Accepted | 2026-11-02 |
| [0009](#0009-varlock-environment-schemas) | varlock environment schemas | Accepted | 2026-11-02 |
| [0010](#0010-oxlint--oxfmt) | Oxlint + Oxfmt, not ESLint/Prettier | Accepted | 2026-11-02 |
| [0011](#0011-fern-generated-sigarra-sdk) | Fern-generated SIGARRA SDK, committed | Accepted, not wired into the API | 2026-11-02 |
| [0012](#0012-buntest-with-fake-repositories) | `bun:test` with fake repositories | Accepted | 2026-11-02 |
| [0013](#0013-catalog-is-a-seeded-snapshot) | Catalog is a seeded snapshot, not a live sync | Accepted | 2026-11-02 |
| [0014](#0014-docker-images--niployments--nginx) | Docker images + Niployments + nginx | Accepted, partially implemented | 2026-11-02 |
| [0015](#0015-sentry-frontend--plausible-backend-logs) | Sentry frontend, Plausible, backend logs | Accepted, partially implemented | 2026-11-02 |
| [0016](#0016-resend-for-email--proposed) | Resend for email | Proposed | 2026-11-02 |

*0001 to 00016 were not all made in 2026-11-02 but it was when this page was created*

---

## 0001. Monorepo with Bun workspaces

**Recorded:** 2026-11-02

**Context.** The backend, frontend and SIGARRA SDK share types and a release cadence.

**Decision.** One repository with Bun workspaces: `apps/backend`, `apps/frontend`,
`packages/sigarra`. One lockfile, one CI, one `bun install`.

**Consequences.** Backend types flow into the frontend (`tts-be`); a backend type change can break the
SPA build, so both typecheck together. The SDK is a workspace package, not an npm dependency. Root
scripts (`lint`, `format`) cover the workspace.

## 0002. Bun + Elysia

**Recorded:** 2026-11-02

**Context.** Small student team, TypeScript end to end, short deadline.

**Decision.** Run on Bun and build the API with Elysia.

**Reasons.** Native TypeScript execution, built-in test runner, fast startup, Elysia's type-safe
handler/validation and Eden integration.

**Consequences.** Some Node-only packages are unusable; prefer `fetch`-based libraries. The dev server
still uses `tsx watch` because of the toolchain, while production runs Bun directly.

## 0003. Prisma 8, contract-first

**Recorded:** 2026-11-02

**Context.** The schema changes frequently and migrations must be reviewable.

**Decision.** Use Prisma 8 (`@prisma/orm-postgres`), not Prisma 6/7.

**Reasons.** One `contract.prisma` source; emitted `contract.json`/`contract.d.ts`; content-hashed,
reviewable migrations; typed ORM and SQL lanes.

**Consequences.** `contract:emit` must run before typecheck/tests/build; artefacts are git-ignored.
Migrations follow the `db` ref model and **do not chain from the newest file** — see
[Contract & migrations](Contract-&-Migrations). Prisma 6/7 docs and examples are wrong here.

## 0004. Clean architecture layers

**Recorded:** 2026-11-02

**Context.** Routes had accumulated business logic in the legacy backend.

**Decision.** Four layers plus a shared kernel: `interface → application → domain ← infrastructure`,
with `core/` shared and `main.ts` as the composition root.

**Consequences.** Import boundaries are enforced by Oxlint. Routes stay thin, repositories implement
domain ports, and tests inject fakes. Framework-free domain means no Elysia/Prisma imports there.

## 0005. OIDC + opaque session cookie

**Recorded:** 2026-11-02

**Context.** Students already have SIGARRA accounts; sessions must be revocable.

**Decision.** Use Sigarra OIDC in production, a dev username/password flow locally, and a server-side
session referenced by an opaque `HttpOnly` cookie.

**Reasons.** No new passwords, no token in `localStorage`, immediate revocation, no JWT signing keys.

**Consequences.** Every protected request hashes the cookie and hits the `Session` table. Logout
revokes one device; deleting all rows logs everyone out. Roles come from seeding, never from the IdP.

## 0006. Elysia `t` for HTTP validation, not Zod

**Recorded:** 2026-11-02

**Context.** The tech-stack document proposed Zod for request validation.

**Decision.** HTTP input/output is validated with Elysia's `t` (TypeBox). Zod is used only for
frontend forms.

**Reasons.** `t` drives the OpenAPI document and Eden types from the same declaration; a second Zod
schema would duplicate the wire shape and drift.

**Consequences.** This **supersedes the Zod section of `tech-stack.md`** for the backend. Backend
`interface/validators/` is empty by design. Frontend forms still use Zod + React Hook Form.

## 0007. `{ error, code }` error contract

**Recorded:** 2026-11-02

**Context.** Clients need to distinguish failures without parsing prose.

**Decision.** Every failure is `{ "error": string, "code": string }`, produced by one global handler.
`code` is stable; `error` is human-readable. 5xx messages are scrubbed.

**Consequences.** Routes throw `HttpError`/factories instead of building responses. Schema failures are
`422`; route-decided invalid input is `400`. Clients branch on `code`. Adding a code is a contract
change — see [Error handling](Error-handling).

## 0008. REST under `/v1`, platform adds `/api`

**Recorded:** 2026-11-02

**Context.** The deployment mounts services behind a path prefix.

**Decision.** Declare routes under `/v1` only; Niployments mounts the service at `/api`.

**Consequences.** The public URL is `/api/v1/...`; `PUBLIC_API_PREFIX` and `VITE_APP_BACKEND_URL` must
include `/api`, while route files and the OpenAPI spec must not. The OIDC callback includes `/api`.

## 0009. varlock environment schemas

**Recorded:** 2026-11-02

**Context.** Two apps, many environments, secrets that must not leak.

**Decision.** Commit `.env.schema` per app; keep real values in git-ignored `.env`; read through
varlock (`ENV` in the frontend, validated `process.env` in the backend).

**Consequences.** Invalid/missing config fails at boot/build instead of at first use. Only `VITE_*`
values are public. Env changes require a restart (backend) or rebuild (frontend).

## 0010. Oxlint + Oxfmt

**Recorded:** 2026-11-02

**Context.** The team wanted fast feedback and one formatter, without the ESLint/Prettier plugin
matrix.

**Decision.** Use **Oxlint** for lint and **Oxfmt** for formatting; do not add ESLint or Prettier.

**Consequences.** `bun run lint` / `format:check` are the commands; Husky runs both before commit.
Editor integrations for ESLint/Prettier are not authoritative. Layer import rules live in
`.oxlintrc.json`.

## 0011. Fern-generated SIGARRA SDK

**Recorded:** 2026-11-02

**Context.** SIGARRA has no official client; its HTML/JSON surface is irregular.

**Decision.** Maintain a hand-written OpenAPI spec, generate a TypeScript SDK with Fern, patch the
output, and commit the result.

**Reasons.** Typed SIGARRA access, reproducible generation, reviewable diffs.

**Consequences.** Docker is required to regenerate; CI fails on drift; never edit `src/generated/`.
Retries are patched to **0** because Fern would replay POSTs. **Status:** the package works, but the
API still uses raw `fetch` for dev login and has no catalog sync — see [SIGARRA SDK](Sigarra-SDK).

## 0012. `bun:test` with fake repositories

**Recorded:** 2026-11-02

**Context.** Route tests must be fast and runnable without PostgreSQL.

**Decision.** Use Bun's test runner; drive the real app with `createApp().handle(request)` and inject
fake repositories through the composition root.

**Consequences.** No listener, no database, no network. Tests assert HTTP status/body and can cover
auth guards. The trade-off: no real SQL/constraint coverage; migrations and queries need separate
checks.

## 0013. Catalog is a seeded snapshot

**Recorded:** 2026-11-02

**Context.** SIGARRA is the source of truth, but scraping it per request is slow and fragile.

**Decision.** Import the catalog offline from the committed fixture and load it with `db:seed`; do not
proxy SIGARRA at request time.

**Consequences.** Catalog reads are fast and survive a SIGARRA outage, but the data is stale between
seeds. Refreshing means re-extracting + re-seeding. A scheduled sync is **not** implemented, despite
the “sync job” wording in the contract comments.

## 0014. Docker images + Niployments + nginx

**Recorded:** 2026-11-02

**Context.** NIAEFEUP deploys through Niployments; the frontend needs static hosting with an SPA
fallback.

**Decision.** Build `backend-prod` and `frontend-prod` images from one root `Dockerfile`; let
Niployments route `/api` to the backend and serve the nginx frontend image at the origin.

**Consequences.** This **supersedes the “Docker Compose with nginx TLS” wording** in `tech-stack.md`:
TLS/routing are platform concerns; nginx here only serves the SPA, caches assets and proxies
`/feedback`. Per-branch GitHub environments supply config. Migrations are a separate release step.

## 0015. Sentry frontend, Plausible, backend logs

**Recorded:** 2026-11-02

**Context.** The team needs error visibility without running observability infrastructure.

**Decision.** Sentry for the SPA (tunnelled through `/feedback`), Plausible for product analytics, and
stdout logs for the backend.

**Consequences.** Frontend errors are searchable with replays; backend errors are only in platform
logs, with no metrics/alerting. Backend Sentry (`@sentry/bun`) is proposed but **not installed** —
despite `tech-stack.md` listing it.

## 0016. Resend for email — proposed

**Recorded:** 2026-11-02

**Context.** Exchange verification and admin notifications need email.

**Decision (proposed).** Use Resend's `fetch`-based SDK for transactional email.

**Status.** **Not implemented.** No dependency, no env var, no sender. The frontend still handles
legacy verification links; the new backend has no email integration. Do not assume an email will be
sent by any `/v1` route today.

---

## See also

- [Architecture overview](Architecture-Overview) — how the decisions fit together
- [Backend layers](Backend-Layers) — 0004 in practice
- [Contract & migrations](Contract-&-Migrations) — 0003 in practice
- [Auth & sessions](Auth-&-Sessions) — 0005 in practice
- [Environments](Environments) — 0008/0009/0014 in practice
- [Tech-stack rationale](https://github.com/NIAEFEUP/tts/blob/HEAD/apps/backend/docs/tech-stack.md)

---

*Last verified: 2026-11-02 · source: `docs/wiki/09-decisions/README.md`*