# AI Audit — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/audit-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/audit.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `ai_audit_records` table
- No domain events or CFX messages (audit records are observability, not operational state)
- Methods: `createRecord(actor, input)`, `reviewRecord(actor, id, input)`,
  `getRecordsForJob(actor, jobId)`

## Notes
- `ai_audit_records` is written by the Theia AI backend (`ClarkAIServiceImpl`) via
  `POST /v1/audit/records` on every LLM response. This ensures every AI response is
  persisted with its input summary, model ID, agent ID, and workstation context.
- Review actions (accept/reject/annotate) are operator-controlled decisions applied through
  `PATCH /v1/audit/records/:id/review`.
