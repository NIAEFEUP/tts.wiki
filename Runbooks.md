> First response and repeatable fixes for the failures that actually happen. **Status: current.**
> Platform console/UI details live in Niployments; this page covers the repo-side commands and
> decisions.

## First five minutes

```
1. Scope        Is it the frontend, the API, the database, or login only?
2. Signals      Sentry (frontend), platform logs (backend), /health, /api/health
3. Stabilise    Roll back the image if the last deploy is the trigger
4. Communicate  Say what is affected and what you are doing
5. Preserve     Copy the log/error text before restarting or redeploying
6. Verify       Re-test the user path, not just the health endpoint
```

Useful checks:

| Check | Expected |
| --- | --- |
| `GET https://<origin>/api/health` | `200 { "status": "ok" }` |
| `GET https://<origin>/` | the SPA shell |
| `GET https://<origin>/api/v1/courses` | `401 unauthorized` when signed out (proves routing + auth) |
| Sentry → Issues | recent frontend exceptions, filtered by environment |
| Platform logs | `Unhandled error on …`, varlock startup failure |

**`/health` does not touch the database.** A 200 only proves the API process is up.

## Severity

No formal on-call rota is documented in the repo. Use a lightweight split:

| Level | Meaning | Response |
| --- | --- | --- |
| **SEV1** | Site unusable, data loss risk, auth broken for everyone | Drop work, stabilise/rollback, tell the team |
| **SEV2** | A core flow broken (planner/exchange/catalog) but site loads | Fix or rollback within the working day |
| **SEV3** | Cosmetic, single-user, or a workaround exists | Normal issue flow |

When unsure, treat it as one level higher until scoped.

## Runbook: roll back a deploy

**Trigger:** errors started immediately after a release; the previous image was healthy.

1. Identify the previous known-good `tts-fe` / `tts-be` image in Niployments.
2. Check whether the release included a **schema migration**.
   - No schema change → redeploy the previous image.
   - Schema changed → only roll back if the old code works against the new schema. Otherwise roll
     forward with a fix; do not “undo” the migration casually.
3. Redeploy the previous image through the platform.
4. Verify `/api/health`, login, and one catalog request.
5. Record the image tag and time in the incident notes.

Never restore an old database just to match an old image unless you have accepted the data loss.

## Runbook: API 5xx / database unreachable

**Signals:** Sentry frontend errors, `502`/`500` on API calls, logs with `DRIVER.NOT_CONNECTED`,
`ECONNREFUSED`, `ETIMEDOUT`, or auth failures.

1. Check `/api/health` — it may still be 200; that only proves the process is alive.
2. Read the backend logs for the first `Unhandled error on …`.
3. Verify `DATABASE_URL` is present and points at the right host/port/database.
4. Check whether the database is reachable from the platform (not just from your machine).
5. If the DB is up but the app is not, restart the backend container; the Prisma client is lazy and a
   stale pool can recover on restart.
6. If the DB is down, restore/scale it through the platform, then restart the API.
7. After recovery, run `bun run db:verify` (exit `0` = contract matches).

Do not run `db:update`, `db:seed` or `db:seed:demo` against a deployed database.

## Runbook: migration failed mid-deploy

1. Do **not** deploy the new image again until the schema state is understood.
2. Run `bun run migrate:show` and `bun run migration:status`.
3. Read the structured error (`MIGRATION.UNFILLED_PLACEHOLDER`, `HASH_MISMATCH`, `RUNNER_FAILED`, …).
4. Fix forward:
   - placeholder → fill `migration.ts`, self-emit with `node …/migration.ts`, then `bun run migrate`;
   - hash mismatch → re-emit, never edit the manifest;
   - runner failure → read `why`/`meta`, fix the SQL/constraint, re-run.
5. Only use `bun run db:sign` when you have **verified** the schema is correct and only the marker is
   behind. It does not fix drift.
6. Re-deploy after the migration is applied and verified.

## Runbook: restore the database

The repo has **no backup tooling**; use the platform's snapshot/backup.

1. Announce the restore: writes during/after it may be lost.
2. Restore the chosen snapshot through the platform.
3. Point the API at the restored database; restart it.
4. Run `bun run db:verify`:
   - exit `0` → done;
   - exit `4` → the schema does not match the contract. Migrate forward; only `db:sign` if the schema
     is deliberately correct.
5. Re-test login and a catalog read.

Local restore/reset (destroys local data only):

```bash
docker compose down -v
docker compose up -d --wait
cd apps/backend
bun run contract:emit
bun run db:init
bun run db:seed:demo
```

## Runbook: login broken

| Symptom | Check |
| --- | --- |
| Redirect loop | `OIDC_REDIRECT_URI`, `FRONTEND_URL`, `return_to` origin |
| `503 oidc-not-configured` | `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` on the backend |
| `400 oidc-state-mismatch` | cookies blocked, stale `oidc_state`, or multiple tabs |
| Cookie set but not sent | `Secure`/scheme mismatch, `ALLOWED_ORIGINS`, SameSite, cross-origin setup |
| Login succeeds, `/me` anonymous | cookie domain/path, reverse proxy, session row expired |
| `404` on `/v1/auth/dev-login` in production | intended: dev login is forced off |

After changing OIDC config, restart the backend and retry in a fresh private window.

## Runbook: deploy workflow failed

1. Read the failing step in GitHub Actions:
   - `bun install` / lockfile → fix the lockfile;
   - contract emit → fix `contract.prisma`;
   - frontend build → backend type emission, `TTS_FE_VARS_CONTENT`, or a TS error;
   - registry push → `NIPLOYMENTS_REGISTRY_*` secrets/vars.
2. Re-run the job after fixing.
3. If the image was pushed but rollout failed, check the platform deployment logs and the container
   command (`varlock run` exits on invalid env).

## Runbook: frontend blank, stale, or deep links 404

| Symptom | Fix |
| --- | --- |
| Blank page, assets 404 | the image is missing `build/` or nginx is serving the wrong root |
| Deep link 404 | SPA fallback (`try_files … /index.html`) missing/overridden |
| Old UI after deploy | cached `index.html`/CDN; hashed assets are safe, the shell should revalidate |
| API calls go to the wrong host | `VITE_APP_BACKEND_URL` baked at build; rebuild the image |
| Sentry blocked | `/feedback` proxy or DSN mismatch |

## Runbook: rotate a secret

| Secret | Steps | Side effects |
| --- | --- | --- |
| **OIDC client secret** | rotate in Keycloak → update backend env → restart | existing sessions stay valid (opaque DB sessions) |
| **Database password** | change the role password → update `DATABASE_URL` → restart API | brief connection errors during restart |
| **`TTS_FE_VARS_CONTENT`** | update the GitHub environment secret → redeploy/rebuild frontend | none; it is public config, **not** a secret store |
| **Registry password** | update `NIPLOYMENTS_REGISTRY_PASSWORD` | next deploy only |
| **Sentry auth token** | update the environment secret | next build/sourcemap upload |
| **Sentry DSN/project** | update `VITE_APP_SENTRY_DSN` **and** the nginx `/feedback` proxy target, rebuild frontend | events before the switch stay in the old project |

Rotating a secret **never** means committing it. Update the environment and redeploy.

### Revoke all sessions

There is no session-secret rotation (tokens are random, stored hashed). To force everyone to log in
again, delete the session rows:

```sql
DELETE FROM "Session";
```

Run it against the target database with the platform's SQL console/`psql`; cookies remain in browsers
but stop resolving. This logs out every device, including yours.

## Runbook: accidental seed / destructive command

`db:seed` and `db:seed:demo` **truncate every table**; `db:update` has no history. If one hit a shared
database:

1. Stop the process; do not run it again.
2. Treat it as data loss: restore the latest snapshot.
3. Run `bun run db:verify` after the restore.
4. Add a guard or document the near miss.

The loopback check in the seed scripts is a last line of defence, not a guarantee (tunnels and
platform hostnames can still look local).

## After the incident

- Open an issue with timeline, impact, root cause and the fix.
- Add a regression test where possible (backend: `bun:test`; frontend: no runner yet).
- Update this runbook if a step was missing or wrong.
- Check whether monitoring would have caught it sooner; if not, add an alert or log.

## Do not

- Run `db:update`, `db:seed`, `db:seed:demo` against a deployed database.
- `db:sign` to silence schema drift you have not verified.
- Edit migration snapshots or `ops.json` by hand.
- Restore an old database to match an old image without accepting data loss.
- Commit a secret, or put one in a `VITE_*` variable.
- Assume `/health` proves the database is reachable.

## See also

- [Diagnostics](Diagnostics) — error envelopes and database triage
- [Deployment](Deployment) — image/release mechanics and rollback constraints
- [Monitoring](Monitoring) — where the signals come from
- [Environments](Environments) — variables and where they live
- [Auth & sessions](Auth-&-Sessions) — cookie/OIDC failure modes

---

*Last verified: 2026-11-02*
