# Presence / Shifts — Service Layer Compliance

**Status: ✅ Compliant**

## Service classes
- `apps/api/src/services/presence-service.ts` — fully implemented
- `apps/api/src/services/shift-service.ts` — fully implemented

## Route files
- `apps/api/src/routes/v1/presence.ts` — thin adapter; calls `broadcastEvent()` after
  `PresenceService.upsert()` (transient WebSocket push, not business logic)
- `apps/api/src/routes/v1/shifts.ts` — thin adapter, no SQL, no business logic

## What the services own

### PresenceService
- Data: `presence_states`
- Methods: `getForWorkstation(actor, workstationId)`, `getForActor(actor)`,
  `upsert(actor, workstationId, state, statusMessage?)`, `remove(actor, workstationId)`
- `upsert()` returns a broadcast-ready event object; the route calls `broadcastEvent()` with it

### ShiftService
- Data: `shifts`
- Domain events: `shift.started`, `shift.handed_off`
- Methods: `getForWorkstation(actor, workstationId)`, `start(actor, input)`,
  `handoff(actor, id, input)`

## Known gap (P2)
`OperatorActivity` CFX message (IPC-CFX v2.0) is not yet wired. `ShiftService.start()` and
`handoff()` should write to `cfx_outbox` in the same transaction as the `shifts` mutation.
Deferred to Phase 2 when CFX v2.0 operator tracking is scoped.
