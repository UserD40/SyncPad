# PRD — SyncPad

**Tagline:** Real-time collaborative notes — multiple users, one pad, instant sync.

**Why it punches above its weight:** Real-time WebSocket programming is a completely different
mental model to request/response. Very few junior-to-mid portfolios touch it. A recruiter who
sees this immediately knows you can handle event-driven systems, which is a significant signal.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | React 18 | State management for live updates |
| Backend | Node.js + Express + Socket.io | Industry-standard real-time library |
| Styling | Plain CSS | Keep it minimal and clean |
| Persistence | In-memory (Map) on server | Keeps scope tight — rooms persist for the session |

No database needed. The point of this project is the real-time mechanics, not persistence.
Mention in the README that adding Redis pub/sub would make it production-scalable.

---

## Core Features (MVP — build only these)

### Rooms
- User visits the app and enters (or generates) a room code
- Shareable URL: `syncpad.app/room/abc123`
- Anyone with the code can join — no auth required (intentional simplicity)
- Show a live count of how many users are in the room

### Real-Time Text Sync
- Single shared textarea per room
- Every keystroke broadcasts to all other users in the room instantly
- Debounce emit on the client (16ms) to avoid flooding the socket
- On join, new user receives the current content of the pad

### Presence
- Show coloured avatars / initials for each connected user
- When a user disconnects, their avatar disappears immediately
- Each user gets a random colour assigned on join

### What to cut
- Collaborative cursors (too complex for MVP)
- Rich text / formatting — plain text only
- Persistence across server restarts — in-memory is fine
- Auth — no login, room code is the "key"

---

## Socket Events

```
Client → Server
  join_room       { roomId, username }
  text_change     { roomId, content }
  leave_room      { roomId }

Server → Client
  room_joined     { content, users }          current pad content + user list
  text_updated    { content }                 broadcast to room (excl. sender)
  user_joined     { users }                   updated user list
  user_left       { users }                   updated user list
```

---

## Server State (in-memory)

```js
const rooms = new Map();
// rooms.get(roomId) = {
//   content: string,
//   users: Map<socketId, { username, colour }>
// }
```

---

## File Structure

```
SyncPad/
├── server/
│   └── index.js          Express + Socket.io server, room logic
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── JoinScreen.jsx     Room code entry / generate
│   │   │   ├── Pad.jsx            The textarea + sync logic
│   │   │   └── Presence.jsx       User avatar strip
│   │   ├── hooks/
│   │   │   └── useSocket.js       Socket.io client setup + event wiring
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
├── package.json
└── README.md
```

---

## UI Sketch

```
┌─────────────────────────────────────────┐
│  SyncPad  [room: dragon-apple-7]  📋    │
│  ● Joe  ● Alice  ● Tom                  │
├─────────────────────────────────────────┤
│                                         │
│  (shared textarea — full height)        │
│                                         │
│                                         │
└─────────────────────────────────────────┘
```

- Room name displayed top-left
- Copy-link button top-right
- User presence strip below header
- Textarea takes remaining space

---

## What Makes This Impressive

1. **WebSockets** — shows a different programming paradigm entirely.
2. **Event design** — clean separation of concerns between socket events.
3. **Debouncing** — shows awareness of performance (don't flood the server).
4. **Presence system** — real-time user list is a non-trivial UX detail.
5. **Stateless room joining** — no DB, yet it works. Shows you pick the right tool.
6. **README scaling note** — mention Redis pub/sub for multi-server scaling. Shows system design awareness.

---

## README Must Include

- Live demo (deploy to Render — open two browser tabs to demo it)
- GIF or screenshot showing two windows syncing
- Architecture diagram: client ↔ Socket.io ↔ server rooms
- How to run locally
- Note on scaling to production (Redis pub/sub)

---

## Build Order

1. Server: Express + Socket.io, in-memory rooms, all socket events
2. Client: `useSocket` hook wired to Socket.io client
3. JoinScreen — generate or enter room code, navigate to `/room/:id`
4. Pad — textarea with debounced emit + receive updates
5. Presence — user list with colour dots
6. Polish: copy link button, user count, empty state
7. Deploy, README, demo GIF
