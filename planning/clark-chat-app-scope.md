# Clark Chat — Scope Document

**Last updated:** 2026-03-27
**Status:** Scoped, not started

---

## What it is

A standalone web application — separate from the IPE — that gives Clark operators, supervisors, and AI agents a Discord-like interface for real-time communication across the facility. It connects directly to the Prosody XMPP server, not to the Clark REST API.

Think: Discord's server/channel model, but for a manufacturing facility floor. Rooms are job channels, zone channels, workstation channels, and AI-assisted conversation threads. Human and AI participants coexist in the same rooms.

---

## What it is NOT

- Not a replacement for the IPE messaging panel (that stays for in-context job communication)
- Not a general-purpose chat app (scoped to Clark facility operations)
- Not dependent on the Clark REST API (pure XMPP client)

---

## Connection model

```
Clark Chat App (browser)
    │
    │  WebSocket XMPP (port 5280, ws://clark.local:5280/xmpp-websocket)
    ▼
Prosody XMPP Server (clark.local)
    │
    ├── Human operators: alice.chen@clark.local
    ├── AI agents: agent.inspection-assistant@clark.local (via API component)
    └── MUC rooms: job.{id}@conference.clark.local, zone.{id}@conference.clark.local, etc.
```

Users authenticate with their Clark username + password (same credentials, synced by `IdentityService` on login).

---

## UI model (Discord analogy)

| Discord concept | Clark Chat equivalent |
|----------------|----------------------|
| Server | Facility (e.g. "DEVFAC") |
| Category | Context type (Jobs, Zones, Workstations, AI) |
| Channel | MUC room (job.{id}, zone.{id}, ws.{id}) |
| DM | Direct XMPP chat (1:1) |
| Bot | AI agent (agent.inspection-assistant, agent.job-summarizer) |
| Member list | Participants in the room (humans + AI agents) |
| Message history | MAM archive (Prosody stores full history, replayed on join) |

---

## Core features (Phase 1)

1. **Login** — XMPP auth with Clark credentials (`{username}@clark.local` + password)
2. **Facility sidebar** — list of available rooms grouped by type (Jobs, Zones, Workstations)
3. **Room view** — message history (MAM replay), real-time messages, participant list
4. **Message input** — send messages, Enter to send
5. **Participant list** — shows humans and AI agents, with visual distinction (avatar/badge)
6. **AI agent indicator** — messages from `agent.*` JIDs rendered with an AI badge
7. **Presence indicators** — online/away/busy dots next to participant names
8. **Unread badges** — room list shows unread count

---

## Deferred (Phase 2)

- File/image attachments
- Message reactions
- Thread replies
- Push notifications
- Mobile app (React Native wrapping the same XMPP client)
- Federation (connecting to external XMPP servers)
- Voice/video (XMPP Jingle — significant complexity)

---

## Technical stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Framework | React + Vite | Fast dev, no SSR needed, familiar |
| XMPP client | `strophejs` or `@xmpp/client` (browser build) | Both support WebSocket transport |
| State management | Zustand | Lightweight, no boilerplate |
| Styling | Tailwind CSS | Fast, consistent with dark theme |
| Build | Vite | Fast HMR, simple config |

**Recommended XMPP library:** `strophejs` — it's the most battle-tested browser XMPP library, has built-in MUC and MAM plugins, and is specifically designed for browser WebSocket/BOSH connections. `@xmpp/client` is Node-first and requires a browser bundle.

---

## Project structure

```
apps/chat/
├── src/
│   ├── xmpp/
│   │   ├── client.ts          — Strophe connection + auth
│   │   ├── muc.ts             — MUC room join/leave/send
│   │   ├── mam.ts             — Message archive replay
│   │   └── presence.ts        — Presence subscription + roster
│   ├── store/
│   │   ├── rooms.ts           — Room list + unread counts
│   │   ├── messages.ts        — Per-room message history
│   │   └── participants.ts    — Room participant list
│   ├── components/
│   │   ├── Sidebar.tsx        — Facility/room navigation
│   │   ├── RoomView.tsx       — Message list + input
│   │   ├── ParticipantList.tsx — Members panel
│   │   └── MessageBubble.tsx  — Human vs AI message rendering
│   └── App.tsx
├── package.json
└── vite.config.ts
```

---

## Key implementation decisions

**Room discovery:** On login, the app queries the MUC service (`conference.clark.local`) for available rooms via XMPP service discovery (XEP-0030). Rooms are grouped by JID prefix (`job.*`, `zone.*`, `ws.*`).

**AI agent presence:** AI agents don't maintain persistent XMPP connections. They appear in rooms because the Clark API component joins them when a conversation is created. Their presence is synthetic — the app renders them as "always online" with an AI badge.

**Message history:** On joining a room, the app sends a MAM query (XEP-0313) to retrieve the last N messages. Prosody's `mod_mam` handles this — already enabled in the config.

**Authentication flow:**
1. User enters Clark username + password
2. App connects to Prosody WebSocket: `ws://clark.local:5280/xmpp-websocket`
3. SASL PLAIN auth with `{username}@clark.local` + password
4. On success: load room list, join last-visited rooms

---

## What needs to exist before building

- ✅ Prosody running with WebSocket transport enabled (port 5280)
- ✅ `mod_mam` enabled for message history
- ✅ XMPP accounts auto-provisioned on Clark login
- ✅ MUC rooms created when conversations are created (via XMPP bridge)
- ✅ AI agents joined to rooms via API component

All prerequisites are met. Ready to build.

---

## Estimated effort

| Phase | Work | Estimate |
|-------|------|----------|
| XMPP client + auth | Strophe setup, WebSocket connect, SASL auth | 1 day |
| Room list + navigation | Service discovery, sidebar, room grouping | 1 day |
| Message view + MAM | History replay, real-time receive, send | 1 day |
| Participant list + presence | Roster, presence subscription, AI badge | 0.5 day |
| Polish + unread badges | Unread counts, scroll-to-bottom, timestamps | 0.5 day |

Total: ~4 days of focused development.
