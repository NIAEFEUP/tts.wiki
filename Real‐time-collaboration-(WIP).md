> **🚧 Client-side skeleton only. There is no Socket.IO server, no authentication and no planner-state
> sync.** What exists is a modal that can open a socket and exchange presence events. Do not treat it
> as a working feature.

The goal is to plan a timetable with friends: one person shares a link, everyone sees the same
draft and changes land live. Today the UI and the transport client exist; the server side does not.

## What exists

### UI

- A **Users** button in the planner sidebar opens `CollabModal`.
- Create a session → the client connects and gets a session id.
- Join a session by opening `/planner?session=<id>`; the modal reads the query param on mount.
- The session link is `${origin}/planner?session=<id>`, copyable from the modal.
- Participants are listed by name; the current user can rename themselves.
- Sessions are cached in `localStorage` under `collab-sessions` and filtered by `expirationTime` on
  mount.

### Transport client

`apps/frontend/src/api/socket.ts` wraps `socket.io-client`:

```
URL:   wss://<host>            (ws:// when the backend URL is http)
path:  /<path-from-BACKEND_URL>/socket.io
auth:  { token: 'dummy' }      ← TODO, not authentication
query: { session_id?, participant_name }
```

In production `BACKEND_URL` is `<origin>/api`, so the socket path is `/api/socket.io`. In local dev
`BACKEND_URL` is `http://localhost:3000` with **no path segment**, and the current builder produces
`/undefined/socket.io` — a real bug to fix when the server lands.

### The contract the client assumes

These event names are inferred from the client code; there is no server-side spec or implementation.

| Direction | Event | Payload |
| --- | --- | --- |
| client → server | connection query | `session_id?`, `participant_name` |
| client → server | `ping` | `{ id }` (every second while in a session) |
| client → server | `update_participant` | `{ name }` |
| server → client | `connected` | `{ client_id, session_id, session_info }` |
| server → client | `update_session_info` | `{ session_id, session_info }` |
| server → client | `ping` | `{ id }` |
| server → client | `disconnect` | — |

`session_info` is read as `{ expiration_time, participants }`, where a participant is
`{ client_id, name }`.

**No event carries planner state.** There is no `update_options`, no draft patch, no class choice
sync. Even with a server, the current client only shares presence and a session link — not the
timetable itself.

## What does not exist

| Missing | Consequence |
| --- | --- |
| Socket.IO server in `apps/backend` | Every connection fails; the modal shows an error toast |
| Handshake authentication | `auth.token` is the literal string `'dummy'`; no cookie is checked |
| Authorization | If a server existed, anyone with the link could join |
| Planner-state events | No draft/class synchronisation |
| Persistence | Sessions live in browser `localStorage` and server memory (hypothetically) |
| Expiry cleanup | The client filters expired sessions; nothing server-side guarantees it |
| Reconnect / conflict handling | No merge strategy; last write would win |
| Tests | None |
| Feature flag | The button is always available in the planner sidebar |

So “collaborative planning” today means **“copy a link”**. The presence UI cannot work against the
current backend.

## Security and privacy notes

Before this is built, decide these explicitly:

- **Authentication.** The session cookie already identifies the user. The client should not send a
  bearer token it made up; the server should resolve the cookie on the handshake.
- **Authorization.** A session id in a URL is a capability: anyone with the link joins. That may be
  acceptable for a planning tool, but it must be a decision — and the id must be unguessable.
- **URL leakage.** `?session=` ends up in history, screenshots and referrer headers. Do not put
  anything sensitive in it; consider a short-lived join token instead.
- **Display names are user-controlled** and rendered in the participant list. Treat them as untrusted
  text.
- **Expiry** must be enforced server-side, not by the client filtering `localStorage`.
- **Rate limits** on `ping`/`update_participant`, or one client can spam every room.

## If you pick this up

A reasonable order:

1. **Specify the session model** — id, owner, expiry, participants, and whether the planner state is
   authoritative on the server or relayed peer-to-peer with the server as a mailbox.
2. **Implement the server** in Elysia with Socket.IO (or a plain WebSocket) and authenticate the
   handshake from the existing session cookie.
3. **Fix the path builder** so a backend URL without a path prefix yields `/socket.io`, not
   `/undefined/socket.io`.
4. **Add state events** — the smallest useful pair is “send my draft” and “apply a draft”, with a
   version/`updatedAt` to reject stale writes.
5. **Serve the same origin** (`/api/socket.io`) so the session cookie and CORS behave like the REST
   API.
6. **Add expiry and cleanup**, then tests for join/leave/rename/expiry.

Until step 2 lands, keep the feature visually marked as experimental or hide it behind a flag.

## See also

- [Frontend architecture](Frontend-architecture) — where the modal and socket client live
- [Auth & sessions](Auth-and-sessions) — the cookie the handshake should reuse
- [Planned endpoints](Planned-endpoints) — planner state sync over REST
- [Architecture overview](Architecture-overview) — the missing server box in the diagram
- *Planner* 🚧 · *State & contexts* 🚧

---

*Last verified: 2026-10-27*
