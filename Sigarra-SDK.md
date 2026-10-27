> `@tts/sigarra` — a typed TypeScript client for SIGARRA, generated with Fern from a hand-written
> OpenAPI spec and committed to the repo. **Status: package current; not wired into the backend yet.**

SIGARRA is U.Porto's academic system: the source of truth for students, courses and schedules. The
SDK exists so server-side code can call it with types instead of hand-rolled `fetch` + `any`.

## What it is

| | |
| --- | --- |
| Package | `@tts/sigarra` — private workspace package |
| Entry | `packages/sigarra/src/index.ts` → `src/generated/` |
| Client | `SigarraClient` with one namespace per tag |
| Spec | `packages/sigarra/openapi.json` — **hand-written**, 52 paths, 12 tags |
| Generator | Fern `fernapi/fern-typescript-sdk` 3.98.4 |
| Base URL | `https://sigarra.up.pt` |
| Output | `src/generated/` — **committed**, never edited by hand |

Namespaces exposed by the client:

`auth` · `student` · `course` · `courseUnit` · `professor` · `people` · `home` ·
`calendar` · `canteen` · `parking` · `summaries` · `finances`

```ts
import { SigarraClient } from '@tts/sigarra'

const sigarra = new SigarraClient()
await sigarra.home.getHomePage({ faculty: 'feup', language: 'pt' })
```

## Authentication

The SDK **does not manage sessions**. SIGARRA uses two cookies, `SI_SESSION` and `SI_SECURITY`; the
SDK leaves them to you and sends whatever you put in the `headers` option.

```ts
const { data, rawResponse } = await new SigarraClient().auth
  .login({ faculty: 'feup', language: 'pt', pv_login: username, pv_password: password })
  .withRawResponse()

const cookie = rawResponse.headers
  .getSetCookie()
  .map((setCookie) => setCookie.split(';')[0])
  .join('; ')

const sigarra = new SigarraClient({ headers: { Cookie: cookie } })
await sigarra.student.getProfile({ faculty: 'feup', language: 'pt', pv_codigo: data.codigo })
```

Properties that matter for the backend:

- **Sessions last ~2 hours** and are **bound to the IP that logged in**. A session used from another
  address is treated as unauthenticated. Use the SDK **server-side only**, and re-authenticate when it
  expires.
- **No refresh endpoint.** Get new cookies.
- **A wrong password throws `Sigarra.ForbiddenError`.** Unauthenticated JSON calls answer `403` with
  `{ erro, erro_msg }`; HTML pages answer `403` with an error page.
- **OIDC is available** (`GET /auth/oidc/token` exchanges an access token for cookies), but the
  backend's production login uses OIDC directly, not the SDK.
- Some JSON endpoints are served with an inaccurate content type; the spec notes them individually.

## The spec

`openapi.json` is the single source of truth **for the SDK**, not for SIGARRA. It is hand-written and
kept accurate; generated code follows from it.

- 52 paths across 12 tags.
- Paths under `/{faculty}/{language}/` are PL/SQL procedures: an unknown or missing parameter is a
  `404`.
- The `info.description` documents the three login mechanisms, cookie names, the 2-hour lifetime and
  the IP binding.

### Why `fern/openapi-overrides.yml` exists

Fern cannot generate **cookie API keys**. Left alone, it ignores `SI_SESSION` / `SI_SECURITY` and makes
every endpoint require the only scheme it can see (`uportoOidc`). The override file therefore:

- clears `security` globally;
- removes the OIDC security scheme;
- adds the `Authorization: Bearer …` header explicitly on `/auth/oidc/token`;
- clears `security` on the handful of endpoints that declare optional sessions.

`openapi.json` stays the accurate description of SIGARRA; the overrides only adjust what Fern can
express.

## Generation pipeline

```bash
cd packages/sigarra
bun run generate
```

That runs:

```text
fern generate --local --force
  └── fern/openapi.json + openapi-overrides.yml
        └── src/generated/          (local file system, committed)
bun scripts/patch-generated.ts      (post-processing, must be idempotent)
```

Requirements and rules:

- **Docker** is required — Fern runs its TypeScript generator in a container. `node` is needed too.
- **Never edit `src/generated/` by hand.** Change the spec or the patch script, regenerate, commit.
- **Commit both** the spec change and the regenerated output in the same PR.
- CI regenerates on any PR touching `packages/sigarra/**`, `bun.lock` or the workflow, then fails if
  `git status` shows a diff. A stale SDK cannot merge.

### The patch script

`scripts/patch-generated.ts` fixes two things Fern's output gets wrong for this repo:

| File | Patch | Why |
| --- | --- | --- |
| `core/fetcher/Headers.ts` | `IterableIterator` → `HeadersIterator` | Current DOM/Node typings require the disposable iterator members; the generated file would not typecheck |
| `core/fetcher/requestWithRetries.ts` | `DEFAULT_MAX_RETRIES = 2` → `0` | Fern retries every request twice by default, **including POSTs** — login and `finances.generateMbReference` are not safe to replay |
| `BaseClient.ts`, `makePassthroughRequest.ts` | Doc strings `Defaults to 2` → `Defaults to 0` | Keep the public docs in step with the behaviour |

Retries are now **opt-in**:

```ts
const sigarra = new SigarraClient({ maxRetries: 2 })            // whole client
await sigarra.home.getHomePage({ … }, { maxRetries: 1 })         // one request
```

Only enable them for idempotent requests.

The script is deliberately **fail-loud**: if an expected string is missing and its replacement is not
already present, it exits non-zero. A Fern upgrade that changes the generated code cannot silently
drop a patch.

## Using it today

**Nothing imports `@tts/sigarra` yet.** This is intentional state, not an oversight:

| Concern | Current implementation |
| --- | --- |
| Dev-login credential check | Raw `fetch` in `src/infrastructure/external/sigarra-direct-auth.ts` |
| Production login | Own OIDC client in `sigarra-oidc.provider.ts` |
| Catalog | Imported offline from the scraper fixture, not fetched per request |

So the SDK is ready for **server-side jobs and tools** (catalog sync, profile refresh, exchange
metadata), but the backend has not migrated to it. When it does, the natural home is
`src/infrastructure/external/` behind a domain port — never in a route or the frontend, because the
session cookies are IP-bound and must stay server-side.

## Changing the spec

1. Edit `packages/sigarra/openapi.json` (or `fern/openapi-overrides.yml` for generator-only tweaks).
2. `cd packages/sigarra && bun run generate`.
3. Check the diff in `src/generated/`; it should only reflect the intended change.
4. `bun run typecheck` in the package.
5. Commit the spec, overrides and generated output together.
6. Let CI prove the SDK is reproducible.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `fern generate` cannot pull the generator image | With Podman, unqualified names like `fernapi/fern-typescript-sdk` must resolve to Docker Hub. Point `CONTAINERS_REGISTRIES_CONF` at a file containing `unqualified-search-registries = ["docker.io"]` |
| Patch script exits with “revisit this patch” | Fern changed its output. Update the expected strings in `scripts/patch-generated.ts` and regenerate |
| CI says the SDK is out of date | You edited the spec but did not commit `src/generated/`; run `bun run generate` and commit |
| `403` on a call that worked before | Session expired (~2 h) or the request came from a different IP; log in again |
| Types compile in the package but not in an app | The app imports the workspace package; run `bun install` at the root and check the export path |

## See also

- [`packages/sigarra/README.md`](https://github.com/NIAEFEUP/tts/blob/HEAD/packages/sigarra/README.md) — auth, retries, generation
- [Architecture overview](Architecture-overview) — where SIGARRA sits
- [Domain model](Domain-model) — catalog entities
- [Planned endpoints](Planned-endpoints) — occurrence/class reads the SDK would feed
- *Repositories* 🚧 · *Data model reference* 🚧

---

*Last verified: 2026-10-27*
