# Clarkware — Progress Assessment and Next Steps

**Last updated:** 2026-03-27 (session 5)

---

## Current State Summary

### What exists in `clarkware/` (P1V1 — feature complete)

| Feature | Status |
|---------|--------|
| Theia IPE shell (browser-based) | Working |
| Job list, create, full lifecycle | Working |
| Job context panel (live detail view) | Working |
| Notes — view and post, append-only | Working |
| Real-time WebSocket event stream per job | Working |
| Auth — login form, token refresh, logout, JWT, session-expired handling | Working |
| RBAC enforcement on all protected routes | Working |
| AI assistant (Anthropic + Ollama fallback, MCP agentic loop, audit trail) | Working |
| Artifact upload/download (MinIO presigned URLs) | Working |
| PostgreSQL domain event store | Working |
| Docker Compose infra (PG, MinIO, Prosody, OpenSearch, RabbitMQ) | Working |
| IPC-A-610 Workmanship inspection panel | Working |
| Firmware flash record panel | Working |
| Issues panel | Working |
| Shifts + Presence panel | Working |
| Reporting dashboard | Working |
| Export (compliance record package download) | Working |
| XMPP messaging (Conversations API + XMPP bridge) | Working |
| CFX/AMQP integration (RabbitMQ outbox) | Working |
| Service layer compliance (ADR-007) — all 15 contexts | Green |

| Feature | Status |
|---------|--------|
| Offline sync | Conflict handler implemented, not activated |
| Firmware debug mode (OpenOCD/J-Link) | Phase 2 |
| RTOS thread awareness | Phase 2 |
| Tiered AMQP broker topology | Phase 2 |
| Clark Firmware SDK | Phase 2 |
| Discord-like chat app | Scoped — see below |

### Known technical debt

| Issue | Risk Level |
|-------|-----------|
| Compiled bundle committed to git | LOW |
| Zero automated tests | MEDIUM |
| `@xmpp/component` optional dep — XMPP delivery silently disabled if not installed | LOW |

---

## Milestone Tracker

| Milestone | Status |
|-----------|--------|
| M1.1: IPE shell operational at pilot station | ✅ Done — auth, layout, all panels |
| M1.2: XMPP messaging operational for pilot users | ✅ Done — Conversations API + XMPP bridge + Prosody provisioning |
| M1.3: First evidence import from pilot tool | ✅ Done — firmware flash record panel |
| M1.4: First AI-assisted summary or routing loop | ✅ Done — AI extension + MCP agentic loop |
| M1.5: First exportable record package | ✅ Done — export widget + ExportService |

---

## Completed Steps

### Step 1 — Fix `initializeLayout` ✅
### Step 2 — CFX/AMQP + RabbitMQ ✅
### Step 3 — IPC Criteria + Inspection Service + Workmanship Panel ✅
### Step 4 — Firmware Panel (flash-only) ✅
### Step 5 — Theia AI + MCP server + agentic loop ✅

### Session 5 additions ✅
- **Service layer compliance** — all 15 bounded contexts green (ADR-007)
- **Auth UI** — real login form, sign-out, session-expired handling
- **MCP SSE transport** — `MCP_SSE=true` activates HTTP/SSE on port 3002 for Claude Desktop
- **Ollama provider** — `CLARK_LLM_PROVIDER=ollama` for air-gapped deployments
- **Export (M1.5)** — `ExportService` + `ExportWidget` — full compliance JSON package download
- **Issues UI** — `clark-issues-extension` with create/investigate/resolve
- **Shifts + Presence UI** — `clark-shifts-extension` with shift start/handoff + presence state
- **Reporting dashboard** — `clark-reporting-extension` with stat grid + task progress bar
- **Messaging rewire** — `MessagingWidget` now uses Conversations API (not raw WebSocket notes)
- **XMPP infrastructure** — Prosody config hardened, `mod_http_admin_api` removed (uses `prosodyctl` via docker exec), JID scheme (`{username}@clark.local`), `xmpp-jid.ts`, `prosody-admin.ts`, XMPP component plugin (`fastify.xmpp`), `IdentityService` auto-provisions XMPP accounts on login
- **ConversationService XMPP bridge** — `createConversation` derives + stores room JID; `postMessage` route bridges to XMPP MUC via `fastify.xmpp.sendGroupchat()` (best-effort, non-blocking)
- **Progress doc** — updated to reflect session 5 state

---

## Open Architectural Questions

1. ~~**Theia version upgrade:**~~ **DONE** — 1.68.0
2. **J-Link license procurement:** ~$400/unit. Confirm with CLARK ops before finalising probe strategy.
3. **Air-gapped LLM model:** `llama3.1:8b` or `phi3:medium`? Depends on GPU at nodes.
4. **IPC criteria licensing:** Criteria DB authored from scratch (structured summaries, not verbatim IPC text). ✅ Done.
5. ~~**MCP server transport:**~~ **DONE** — stdio default, SSE via `MCP_SSE=true`.

---

## Next: Discord-like Chat App (scoped below)

See `clarkware-dev/planning/clark-chat-app-scope.md`
