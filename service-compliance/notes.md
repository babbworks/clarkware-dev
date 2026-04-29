# Notes — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/note-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/notes.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `notes` table (append-only; revisions via `supersedes_note_id` + `revision_chain_id`)
- No domain events (notes are append-only audit records, not state machines)
- Methods: `listNotes(actor, q)`, `createNote(actor, input)`, `reviseNote(actor, id, body)`,
  `setReviewState(reviewedBy, noteId, newState, reviewedAt)` — last method used by AI review flow

## Notes
- `setReviewState` is called by `ai.ts` (not `notes.ts`) to update AI-generated note review
  state. This keeps the `notes` bounded context ownership correct while allowing the AI context
  to drive the review lifecycle.
- No `broadcastEvent` calls — notes don't require real-time push; clients poll or listen to job
  event stream.
