# AI Review — Service Layer Compliance

**Status: ✅ Compliant**

## Route file
`apps/api/src/routes/v1/ai.ts` — thin adapter, no SQL, no direct DB access

## How AI review writes are handled
The `POST /v1/ai/review` endpoint:
1. Calls `buildReviewStateUpdate()` from `@clark/ai` (business logic — pure function)
2. Delegates the DB write to the **owning bounded context**:
   - `recordType === 'note'` → `NoteService.setReviewState()`
   - `recordType === 'message'` → `ConversationService.setMessageReviewState()`

This maintains bounded context data ownership: the AI route never writes directly to `notes`
or `messages` tables. The owning service owns both the data and the review lifecycle.

## Other AI endpoints in `ai.ts`
- `POST /v1/ai/summarize-job` — delegates to `@clark/ai` (no DB write)
- `POST /v1/ai/summarize-issue` — delegates to `@clark/ai` (no DB write)
- `POST /v1/ai/draft-note` — delegates to `@clark/ai` (no DB write)
- `POST /v1/ai/route-alert` — delegates to `@clark/ai` (no DB write)

All generative endpoints are pure pass-through to the AI package. Compliant.
