> The GitHub Actions workflows, the local hooks, and what they do (and do not) gate.
> **Status: current**, with two legacy workflows flagged at the end.

## Local gates

Husky runs before code reaches CI:

| Hook | Command | Covers |
| --- | --- | --- |
| `pre-commit` | `oxfmt --check apps/backend/src apps/backend/tests apps/frontend/src` | formatting |
| `pre-commit` | `oxlint .` | lint |
| `pre-push` | branch-name check | new remote branches only |

`pre-push` rejects a **new** branch that does not match:

```
<user>/<issue-number>-<short-description>
e.g. francisca/499-fix-navbar-overflow
```

`main`, `develop`, `beta` are exempt, and existing remote branches are grandfathered in (the hook
only checks the first push). This mirrors `branch_name.yaml`; keep the two regexes in sync.

Hooks can be bypassed (`--no-verify`), so CI is still the authority.

## Workflows

| Workflow | Trigger | What it does | Blocking |
| --- | --- | --- | --- |
| **Code analysis** (`codeanalysis.yaml`) | PRs to `develop`/`main`/`beta`, non-draft, opened/synchronize/reopened/ready | Emit contract → backend typecheck → backend tests → frontend typecheck → SIGARRA typecheck → lint | Yes |
| **SIGARRA SDK** (`sigarra.yaml`) | PRs touching `packages/sigarra/**`, `bun.lock`, or the workflow | Regenerate the SDK and fail if `git status` differs | Yes |
| **Branch Name Check** (`branch_name.yaml`) | PR opened against `beta` | Comments if the branch name breaks the convention | No (informational) |
| **CodeQL** (`codeql.yaml`) | Push/PR to `develop`/`main`; Mondays 06:00 UTC | JavaScript/TypeScript `security-and-quality` analysis | Depends on branch protection |
| **Check Package Version** (`release_version.yaml`) | PR to `main` | Requires the package version to be greater than `main`'s | Depends on branch protection |
| **Netlify preview** (`deploy.yaml`) | Push to `develop`; any PR opened/synchronize/reopened | Waits for `tts-fe-preview` and comments the URL | No (`continue-on-error`) |
| **Deploy** (`niployments.yaml`) | Push to `main`/`develop`/`beta` | Builds and uploads `tts-fe` + `tts-be` images to Niployments | Deployment only |
| **Sentry Release** (`sentry.yaml`) | Push to `main`/`develop` | Creates a Sentry release for `./build` | Observability only |

> Two different workflows are named **Deploy**: `deploy.yaml` (Netlify preview) and
> `niployments.yaml` (image upload). Check the filename, not the workflow name.

### Code analysis

The main gate. It runs on every non-draft PR to the three long-lived branches:

```text
bun install --frozen-lockfile
cd apps/backend && bun run contract:emit
cd apps/backend && bun run typecheck
cd apps/backend && bun run test        # boots createApp(), no database
cd apps/frontend && bun run typecheck
cd packages/sigarra && bun run typecheck
bun run lint
```

The contract emit is explicit because `contract.json` / `contract.d.ts` are git-ignored; without it,
every import of the Prisma client fails. Tests are the only step that boots the app, so they catch
wiring errors that typecheck cannot.

### SIGARRA SDK drift

On PRs that touch the package (or the lockfile), it:

1. installs with the lockfile;
2. runs `bun run generate` (Fern, in Docker);
3. fails if `packages/sigarra` is dirty.

The committed SDK must match a fresh generation. See [SIGARRA SDK](Sigarra-SDK).

### Branch names

`branch_name.yaml` uses `pull_request_target` so it can comment on PRs from forks without checking out
their code. It only triggers for PRs **against `beta`**, and it never blocks. The local `pre-push`
hook is the blocking version, and only for new branches.

### CodeQL and version bump

- **CodeQL** runs on `develop`/`main` (not `beta`) and weekly. It uploads results to the security tab;
  whether it blocks a PR depends on the repository's branch protection, not this file.
- **Check Package Version** runs only for PRs to `main` and compares the **root** `package.json`
  version with `main`'s. It is CRA-era and currently suspect — see the notes below.

## What CI does *not* run

- **Frontend tests** — there is no test runner; `tests/` is a stale CRA smoke test.
- **Database integration** — backend tests use fake repositories; no migration is applied.
- **End-to-end / browser tests** — none.
- **Formatting** — CI runs `oxlint` but not `oxfmt --check`; formatting is enforced by the pre-commit
  hook, which can be skipped.
- **Docs link check** — planned, not wired.

## Reproduce the gate locally

```bash
bun install --frozen-lockfile

cd apps/backend
bun run contract:emit
bun run typecheck
bun run test

cd ../frontend
bun run typecheck

cd ../../packages/sigarra
bun run typecheck

cd ../..
bun run lint
bun run format:check
```

Regenerating the SDK needs Docker:

```bash
cd packages/sigarra && bun run generate
```

## Branch flow

```
<user>/<issue>-<slug>
        │ PR
        ▼
      beta  ──▶  develop  ──▶  main
        │           │            │
   branch-name   Netlify      version bump
   comment       preview      (PR to main)
        │           │            │
        └───────────┴────────────┴──▶ Niployments on push
```

- Pull requests are opened against `beta` (the default) or `develop`; `main` is the release branch.
- The branch-name check only fires on PRs to `beta`.
- Required checks are configured in GitHub branch protection, not in the repo — check the PR page.

## Dependabot

`.github/dependabot.yml` opens grouped monthly PRs against **`develop`** for npm dependencies (max 2)
and GitHub Actions (max 1). Bot PRs skip the branch-name comment.

## Known issues

Two workflows still carry CRA-era assumptions:

1. **Sentry Release** runs `npm install` and `npm run build` at the repository root, then uploads
   `./build`. The root `package.json` has **no `build` script** (the frontend build lives in
   `apps/frontend`), so this workflow likely fails. Sentry releases may only be correct via the Vite
   plugin/upload step.
2. **Check Package Version** reads the **root** `package.json` version, but the root package has no
   `version` field. The comparison is therefore not meaningful until it is pointed at the frontend
   package (or the root gets a version).

Also note:

- The Netlify preview workflow is not a required check; a broken preview does not block a PR.
- CodeQL does not run on `beta`, the main integration branch.
- CI validates the generated SDK only when the package/lockfile changes; an unrelated PR cannot
  detect a stale SDK that was already committed.

## See also

- [Environments](Environments) — where the deploy workflows send images
- [Testing](Testing) — what `bun run test` actually covers
- [SIGARRA SDK](Sigarra-SDK) — the drift check
- [Contributing guide](https://github.com/NIAEFEUP/tts/blob/HEAD/.github/CONTRIBUTING.md) — branch/PR rules
- *Deployment* 🚧 · *Monitoring* 🚧 · *Runbooks* 🚧

---

*Last verified: 2026-11-02*
