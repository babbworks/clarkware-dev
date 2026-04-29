# Firmware — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/firmware-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/firmware.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `firmware_records` table
- Domain events: `firmware.provisioned` (on successful flash)
- CFX outbox: `FIRMWARE_PROVISIONED` (on flash success, same transaction as DB update)
- Methods: `createRecord(actor, input)`, `recordFlashResult(actor, id, result)`,
  `getRecordsForJob(actor, jobId)`

## Audit invariant
`operator_id` is non-nullable — no anonymous flash operations permitted. The actor who
initiates the flash (calls `createRecord`) is always recorded. This matches the workflow
invariant in `clarkware-dev/workflows/firmware-flash-cycle.md`.
