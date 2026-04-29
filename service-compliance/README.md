# Service Layer Compliance Tracker

**Rule (ADR-007):** Route handlers MUST NOT contain SQL, business logic, or direct external
integration calls. All domain logic lives in a named service class under
`apps/api/src/services/`. Route files are thin HTTP adapters: parse input, call service,
return result.

## Status at a glance

| Bounded context | Route file(s) | Service class | Status |
|-----------------|--------------|---------------|--------|
| Jobs | `routes/v1/jobs.ts` | `services/job-service.ts` | ✅ Compliant |
| Inspection | `routes/v1/inspection.ts` | `services/inspection-service.ts` | ✅ Compliant |
| Artifacts | `routes/v1/artifacts.ts` | uses `@clark/storage` abstraction | ✅ Compliant |
| Events | `routes/v1/events.ts` | uses `@clark/events` EventStore directly | ⚠️ Low risk — read-only, no business logic |
| Identity / Auth | `routes/v1/auth.ts`, `plugins/auth.ts` | `services/identity-service.ts` | ✅ Compliant |
| Facilities | `routes/v1/facilities.ts`, `routes/v1/workstations.ts` | `services/facility-service.ts` | ✅ Compliant |
| Notes | `routes/v1/notes.ts` | `services/note-service.ts` | ✅ Compliant |
| Issues | `routes/v1/issues.ts` | `services/issue-service.ts` | ✅ Compliant |
| Conversations | `routes/v1/conversations.ts` | `services/conversation-service.ts` | ✅ Compliant |
| Presence | `routes/v1/presence.ts` | `services/presence-service.ts` | ✅ Compliant |
| Shifts | `routes/v1/shifts.ts` | `services/shift-service.ts` | ✅ Compliant |
| Permissions | `routes/v1/permissions.ts` | `services/permission-service.ts` | ✅ Compliant |
| AI Review | `routes/v1/ai.ts` | review writes delegated to `NoteService`/`ConversationService` | ✅ Compliant |
| Firmware | `routes/v1/firmware.ts` | `services/firmware-service.ts` | ✅ Compliant |
| AI Audit | `routes/v1/audit.ts` | `services/audit-service.ts` | ✅ Compliant |

## Per-context detail files

- [identity.md](projects/clarkware-dev/service-compliance/identity.md)
- [facilities.md](projects/clarkware-dev/service-compliance/facilities.md)
- [jobs.md](projects/clarkware-dev/service-compliance/jobs.md)
- [inspection.md](projects/clarkware-dev/service-compliance/inspection.md)
- [notes.md](projects/clarkware-dev/service-compliance/notes.md)
- [issues.md](projects/clarkware-dev/service-compliance/issues.md)
- [conversations.md](projects/clarkware-dev/service-compliance/conversations.md)
- [presence-shifts.md](projects/clarkware-dev/service-compliance/presence-shifts.md)
- [permissions.md](projects/clarkware-dev/service-compliance/permissions.md)
- [ai-review.md](projects/clarkware-dev/service-compliance/ai-review.md)
- [artifacts-events.md](projects/clarkware-dev/service-compliance/artifacts-events.md)
- [firmware.md](projects/clarkware-dev/service-compliance/firmware.md)
- [audit.md](projects/clarkware-dev/service-compliance/audit.md)

## How to use this tracker

When you (or another reviewer) extract a route's logic into a service class:
1. Create `apps/api/src/services/<context>-service.ts`
2. Rewrite the route file as a thin adapter (no SQL imports, no `@clark/db` import)
3. Update the relevant `.md` file in this directory to mark it compliant
4. Update the table above
