# Clark Chat Extension — Architecture

*XMPP chat sub-interface for the Clarkware Integrated Production Environment*

March 2026. Internal architecture reference.

---

## Purpose

This document defines the architecture of `clark-chat-extension` — the Theia extension that wires real XMPP messaging into the IPE. It establishes the three-column layout model, the Discord-inspired conversation rail, the XMPP client wiring to Prosody, the message class rendering rules, the permission model for stories and feed, and the event coupling contract that binds job navigation to conversation context.

This extension implements Milestone M1.2: XMPP messaging operational.

---

## The Problem Being Solved

The Clarkware XMPP messaging backend is complete. Prosody runs in Docker Compose. The `@clark/messaging` package handles conversation threading, message persistence, and event emission. What does not exist is a UI that surfaces any of it. The current Messages panel shows WebSocket events — not real XMPP conversations, not job-linked threads, not AI agent messages.

Separately, the IPE has no answer to a design question that matters as the product grows: how do operators move between jobs, workstation rooms, and direct conversations in a way that feels natural without adding cognitive overhead? The existing Job Panel lists jobs for execution. There is no persistent communication surface that keeps conversation anchored next to the work.

`clark-chat-extension` solves both problems at once.

---

## Three-Column Layout Model

The extension introduces a third column to the IPE layout, turning the existing two-column design into a stable three-zone model:

```
┌──────┬────────────────────────────────────┬─────────────────────┐
│ RAIL │         MAIN WORK AREA             │    CHAT PANEL       │
│      │                                    │                     │
│  ●   │  Job Panel                         │  ┌───────────────┐  │
│  ●   │  ├─ Job card (active)              │  │ job.0042      │  │
│  ●   │  │   Work order · BOM · Customer   │  │───────────────│  │
│  ●   │  └─ Traveller steps                │  │ Taylor  13:27 │  │
│  ──  │                                    │  │ Scope drift   │  │
│  ◆   │  Workmanship Panel (upper right)   │  │ on ch2. Inv.  │  │
│  ♦   │  Firmware Panel (lower right)      │  │               │  │
│      │  Audit Panel (bottom)              │  │ [AI summary]  │  │
│      │                                    │  │ ◯ agent.sum01 │  │
│  ··  │                                    │  │ ╔══════════╗  │  │
│  ⊕   │                                    │  │ ║ accept ? ║  │  │
│      │                                    │  │ ╚══════════╝  │  │
│      │                                    │  └───────────────┘  │
└──────┴────────────────────────────────────┴─────────────────────┘
 48px            variable (existing)              ~320px resizable
```

### Zone 1 — The Conversation Rail (48px, far left)

A narrow, persistent icon strip modeled on Discord's guild list. The rail does not replace the Job Panel. It sits to the left of it, always visible, always showing the operator's full set of active conversation contexts at a glance.

### Zone 2 — The Main Work Area (center, unchanged)

The existing IPE panels — Job Panel, Workmanship Panel, Firmware Panel, Audit Panel — occupy this zone exactly as before. Nothing moves.

### Zone 3 — The Chat Panel (right, resizable)

A new panel on the right side of the DockPanel that shows the conversation thread for whichever entity is selected in the rail. Resizable to zero (focus mode) without hiding the rail.

---

## The Conversation Rail — Design Detail

The rail renders circular icons stacked vertically. Sections are separated by a thin horizontal divider. The order, from top to bottom:

**Jobs section**
- One circle per active or recently active job
- Icon: derived from job ID or customer logo initial (two-letter monogram, colored by job status)
- Badge: unread message count when new messages arrive in that job's thread
- Active state: ring highlight (similar to Discord's active-server indicator)

**Workspace channels section**
- One circle per workspace room the operator is a member of
- Icon: workstation or facility initial
- Typical: the current station's channel (e.g., `ws.ws_testbench_a01`)

**Individuals section** (DMs)
- One circle per active direct conversation
- Icon: person's initials or avatar

**AI agents section**
- One circle per AI agent with an active thread
- Distinct visual treatment: a subtle ring or spark indicator rather than a solid circle
- Label: agent identity, e.g., `agent.summary01`

**Feed circle** (bottom of rail, above settings)
- Hidden when `CLARK_FEED_ENABLED` permission is absent for this workstation
- Opens the stories and agent feed in the chat panel area

**Settings icon** (bottom)
- Presence state toggle, notification preferences

---

## Event Coupling Contract

The rail is not isolated from the main panels. Clicking a job circle fires both:

```
clark:chat-context-changed  { entityType, entityId, conversationId }
clark:job-selected          { jobId }
```

These are the same events that the Job Panel and the main work panels already listen to. The result: selecting a job in the rail simultaneously switches the main panels (Job Panel, Workmanship, Firmware) to that job's context AND opens that job's XMPP conversation thread in the Chat Panel.

The reverse also applies: selecting a job from within the Job Panel fires `clark:job-selected`, which the rail listens to and activates the corresponding job circle.

Conversation and work are always in sync. There is no state where the rail shows one job and the main panels show a different one.

---

## Extension Components

### `ClarkChatRailWidget`

- Theia widget, docked far-left using a narrow Lumino split or pre-main-panel column
- React component rendering the icon strip
- Subscribes to: `clark:job-selected`, `clark:presence-changed`, `clark:unread-count-changed`
- On circle click: emits `clark:chat-context-changed` and `clark:job-selected`
- Renders badges, active state rings, section dividers

### `ClarkChatPanelWidget`

- Theia widget, docked right in the DockPanel
- React component rendering the active conversation thread
- Subscribes to: `clark:chat-context-changed`
- On context change: fetches history from `ChatBackendService` via JSON-RPC, joins the relevant XMPP room via `XMPPClientService`
- Message rendering by class:

| Message Class | Rendering |
|--------------|-----------|
| `chat` | Standard bubble: sender avatar, name, timestamp, body |
| `status_update` | Slightly muted bubble with status indicator |
| `alert` | Highlighted row with originating service label and alert type |
| `recommendation` | AI card: agent identity label, body, accept/reject buttons, `review_state` badge |
| `handoff` | Handoff card: from/to identities, timestamp, body |
| `question` | Bubble with question indicator; triggers waiting-on-response presence for sender |
| `system_notice` | Dimmed system row with service origin |

- AI messages: always display `[AI — agent.identity]` prefix with distinct color; never anonymous
- Compose bar: text input, send, `message_class` selector (defaults to `chat`), attachment reference

### `ClarkFeedWidget`

- Theia widget, loads in the chat panel area when feed circle is selected
- Shows stories and posts from humans and AI agents, reverse-chronological
- Entry shape: author avatar, name, actor type badge, body, artifact thumbnails, timestamp
- AI posts: `[AI]` label, review state shown inline
- Not instantiated at all when `CLARK_FEED_ENABLED` is false for this workstation

### `XMPPClientService`

- Frontend service (injectable, singleton per browser session)
- Wraps `strophe.js` over WebSocket (`wss://`) connecting to Prosody
- JID derived from the current auth JWT: `person.{slug}@niagara.clark`
- Handles: connect, SASL auth, presence publish, MUC join/leave, message send, message receive stanza parsing
- On incoming stanza: parses message class from Clark custom payload, emits Theia event → `ClarkChatPanelWidget` renders
- On job context change: leaves previous job room, joins new job room
- Maintains presence, publishes `clark:presence-changed` for the status bar contribution

### `ChatBackendService`

- Theia backend service (Node.js), exposed via JSON-RPC
- Interface:
  - `getConversationHistory(conversationId): Message[]`
  - `getParticipants(conversationId): Actor[]`
  - `getWorkstationPermissions(workstationId): PermissionSet`
- Reads from PostgreSQL message store (via `@clark/messaging`)
- Enforces access control: checks `PermissionGrant` before returning conversation data
- Does not send messages — send path goes through `XMPPClientService` directly to Prosody

---

## XMPP Wiring

### Frontend → Prosody

```
ClarkChatPanelWidget
  → XMPPClientService (strophe.js, wss://)
    → Prosody (Docker Compose, port 5281 WSS or 5280 BOSH)
      → MUC room: room.{job_id}@conference.niagara.clark
```

### Prosody → Persistence

Two acceptable approaches for M1.2:

**Option A — Prosody webhook to Fastify**
Configure a Prosody module that POSTs incoming messages to the `@clark/messaging` Fastify API. The API writes to PostgreSQL and emits domain events. Clean but requires a custom Prosody module or `mod_http_post`.

**Option B — Prosody MAM (Message Archive Management)**
Enable `mod_mam` in Prosody. Prosody archives messages natively. `ChatBackendService` queries MAM via XMPP for history rather than PostgreSQL. Simpler to set up; message store lives in Prosody's own database. Loses some Clark-specific domain event integration.

Recommendation for M1.2: Option B (MAM) to get operational quickly. Option A is the right long-term path for full domain event emission.

### JID Patterns

| Actor | JID |
|-------|-----|
| Human operator | `person.taylor@niagara.clark` |
| AI agent | `agent.summary01@niagara.clark` |
| Automation service | `svc.adapter.scope01@niagara.clark` |
| Job room | `room.job_2026_niagara_tb_a01_0042@conference.niagara.clark` |
| Workspace channel | `room.ws_testbench_a01@conference.niagara.clark` |

---

## Permission Model for Stories and Feed

### `CLARK_FEED_ENABLED`

A boolean workstation-level permission in the `PermissionGrant` data model.

- Checked at startup by `ChatBackendService.getWorkstationPermissions(workstationId)`
- When false: feed circle is not rendered in the rail, `ClarkFeedWidget` is not instantiated
- Backend also refuses feed API requests from workstations without this grant
- Per-workstation configuration can be set in environment or Clarkware admin surface

### Why workstation-level, not user-level

The restriction is about the physical station, not the person. A station on a production floor with restricted policies should not show social features regardless of who is logged in. A manager's remote review station may have it enabled; a locked-down assembly bench may not.

---

## Presence Integration

Presence states are set automatically from job lifecycle events wherever possible — operators should not need to manage their own presence on the bench.

| Lifecycle Event | Presence State Set |
|----------------|--------------------|
| Job started | `on_station` |
| Job paused | `available` |
| Job completed | `available` |
| AI interaction in progress | `awaiting_response` |
| Manual operator override | `heads_down` / `unavailable` |

Presence is published to Prosody via `XMPPClientService` and displayed in the Network Status Bar via the existing `StatusBarContribution`.

---

## Files

### New — `clark-chat-extension`

```
extensions/clark-chat-extension/
├── package.json
├── src/
│   ├── browser/
│   │   ├── frontend-module.ts          — InversifyJS bindings
│   │   ├── chat-rail-widget.tsx        — 48px icon strip
│   │   ├── chat-panel-widget.tsx       — Conversation thread panel
│   │   ├── feed-widget.tsx             — Stories/feed, permission-gated
│   │   └── xmpp-client-service.ts     — Strophe.js WebSocket XMPP client
│   └── node/
│       ├── backend-module.ts           — Backend InversifyJS bindings
│       └── chat-backend-service.ts    — JSON-RPC history + permissions
```

### Modified

| File | Change |
|------|--------|
| `clark-core-extension/src/frontend-module.ts` | Open `CHAT_RAIL_WIDGET_ID` far-left, `CHAT_PANEL_WIDGET_ID` right |
| `apps/ipe/package.json` | Add `clark-chat-extension` workspace dep |
| `docker/compose.yml` | Expose Prosody WSS port 5281, enable MAM module |
| `clarkware-dev/planning/progress-assessment.md` | Update M1.2 status |

---

## Open Questions

1. **MAM vs webhook for message persistence**: MAM is faster to stand up; webhook gives fuller domain event coverage. Decide before implementation starts.
2. **Prosody TLS configuration**: WSS requires a valid cert at `niagara.clark`. Self-signed acceptable for pilot?
3. **Rail width vs operator display resolution**: At 1080p, 48px rail + 320px chat panel + remaining work area works. At smaller resolutions, the rail may need to collapse to icon-only mode by default.
4. **Feed post data shape**: Stories are distinct from operational messages. Define the feed post schema (body, media refs, TTL, actor type, visibility) before building `ClarkFeedWidget`.
5. **AI agent MUC participation**: Does the AI agent hold its own XMPP connection to Prosody, or does the IPE proxy its messages? Needs a decision before the AI extension wires into the chat rail.
