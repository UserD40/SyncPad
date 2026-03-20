# SyncPad

Real-time collaborative notes. Open a room, share the link, and everyone edits the same pad simultaneously — changes appear instantly for every connected user.

Built with React and Socket.io. No database, no auth, no friction.

---

## Features

- **Rooms** — create or join a room with a code; shareable via URL (`/room/:id`)
- **Live sync** — every keystroke broadcasts to all users in the room in real time
- **Presence** — see who is in the room with coloured user indicators
- **Auto-generated room codes** — human-readable, no sign-up required
- **Copy link** — one click to copy the room URL to your clipboard

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router |
| Backend | Node.js, Express, Socket.io |
| Transport | WebSockets (via Socket.io) |
| Persistence | In-memory (session lifetime) |

---

## Getting Started

### Prerequisites
- Node.js 18+

### Installation

```bash
git clone git@github.com:UserD40/SyncPad.git
cd SyncPad

# Install server dependencies
npm install

# Install client dependencies
cd client && npm install && cd ..
```

### Run in development

```bash
npm run dev
```

- Server: `http://localhost:3001`
- App: `http://localhost:3000`

Open two browser windows to the same room URL to see live sync in action.

---

## Socket Events

```
Client → Server
  join_room     { roomId, username }
  text_change   { roomId, content }
  leave_room    { roomId }

Server → Client
  room_joined   { content, users }     current pad content + connected users
  text_updated  { content }            broadcast to room (excluding sender)
  user_joined   { users }              updated user list
  user_left     { users }              updated user list
```

---

## Project Structure

```
SyncPad/
├── server/
│   └── index.js          Express + Socket.io, in-memory room state
├── client/
│   └── src/
│       ├── components/
│       │   ├── JoinScreen.jsx    Room entry / code generation
│       │   ├── Pad.jsx           Shared textarea + socket wiring
│       │   └── Presence.jsx      Live user indicator strip
│       ├── hooks/
│       │   └── useSocket.js      Socket.io client + event handlers
│       └── App.jsx
└── package.json
```

---

## Notes

- Room content is held in memory on the server. Restarting the server clears all rooms — intentional for this scope.
- Scaling to multiple server instances would require replacing the in-memory store with Redis pub/sub and using `socket.io-redis` as the adapter.
- Debouncing is applied on the client (16ms) to avoid flooding the socket on fast typing.
