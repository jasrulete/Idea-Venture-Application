# Pulse: fixing and securing a broken WebRTC app

A take-home assessment. I was handed **Pulse**, a Next.js app that puts every
online user on a world map as an anonymous dot you can tap to start a text chat
or a video call, and it didn't work. Over four phases I made it run, redesigned
it, audited and hardened its API, and added features.

**🔗 Live: [idea-venture-application.vercel.app](https://idea-venture-application.vercel.app)**.
To try it you need two participants: open it in a normal window and an incognito
window, give each a different mock location in DevTools → Sensors, then tap the
other dot.

![Pulse: a dark world map with two anonymous dots over the Philippines and an open peer-to-peer text chat between them](docs/screenshots/map-and-chat.webp)

The full write-up, phase by phase, is in **[NOTES.md](NOTES.md)**. The original
brief is in [docs/ASSIGNMENT.md](docs/ASSIGNMENT.md).

## What I did

### 1. Made it run: 4 bugs, each traced to its root cause

| Symptom | Root cause | Fix |
|---|---|---|
| Dots stayed on the map long after people left | The poll heartbeat ran `updateMany({ where: {} })`, refreshing **every** user's `lastSeen` | Scope the heartbeat to the caller's own row |
| Chat only appeared for the sender | The sender sent `{ t: "msg" }`, the receiver only handled `{ t: "chat" }` | Use one message type on both sides |
| Users stuck "busy" after a call | `busy` was cleared on decline but not on end | Clear it on end too |
| Video often connected with no remote stream | ICE candidates were flushed before `setRemoteDescription` | Set the remote description first, then flush |

### 2. Audited the API: 7 security issues, 2 critical

Every endpoint trusted whatever session ID the client sent.

| Severity | Issue |
|---|---|
| Critical | **Session impersonation**: knowing someone's session UUID let you read their inbox, send signals as them, or knock them offline |
| Critical | **Mailbox drain**: an unauthenticated poll could read and delete another user's signaling queue |
| High | Unauthenticated leave: anyone could force a user offline |
| High | Spoofed `fromId` on signals, enabling connection spam and busy-state manipulation |
| Medium | No rate limits on any route |
| Medium | Unbounded signal payloads |
| Low | No baseline security headers |

**Fixes shipped:** a server-issued secret on join that every protected route checks;
create-only joins with UUID validation; ownership, type, size and peer-state checks
on signals; per-IP rate limits returning `429` with `Retry-After`; and baseline
security headers. My own security changes introduced one regression (a user's busy
flag cleared mid-call); I caught it in the next phase's audit and fixed it.

### 3. Redesigned it and made it work on phones

A new visual design, an entry screen, a map HUD, connection toasts, and chat and
video panels; `100dvh` layouts, a bottom-sheet chat, safe-area padding and a
keyboard that no longer resizes the page on mobile.

### 4. Added features

Map recenter, a nearby-people list sorted by distance, mute / camera-off /
camera-flip during calls, and an optional nickname that is shared peer-to-peer
and never touches the server.

### Not solved (and why)

- **No TURN server**, so a minority of strict networks can't connect video.
- **Rate limits are per serverless instance** (in memory), so they are best-effort
  on Vercel; a shared store like Redis would fix that.
- Peer IDs stay visible on the map, because tap-to-connect needs them.

## How it works

- **The server only coordinates.** Presence and the WebRTC signaling handshake are
  stored briefly in PostgreSQL (via Prisma) and delivered by HTTP polling, since
  WebSockets don't run on Vercel serverless.
- **Chat and video are peer-to-peer** over WebRTC data channels and media, so
  messages and video never pass through or get stored on the server.
- **The map is Mapbox GL JS.** Each dot is placed 1–3 km from the user's real
  location, randomised every session.

**Stack:** Next.js 16, React 19, TypeScript, Prisma 7, PostgreSQL, WebRTC, Mapbox GL JS, Tailwind CSS.

## Run it locally

1. `npm install`
2. Copy `.env.example` to `.env` and add a Postgres URL (Neon or Vercel Postgres
   work on their free tiers) and a free [Mapbox token](https://account.mapbox.com/access-tokens/).
3. `npx prisma db push`
4. `npm run dev`, then open http://localhost:4000 in two browser profiles with
   different mock locations (DevTools → Sensors).
