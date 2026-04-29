# Conversations / Messaging — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/conversation-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/conversations.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `conversations`, `conversation_participants`, `messages`
- Methods: `listConversations(actor, q)`, `getConversation(actor, id)`,
  `getMessages(actor, id, opts)`, `createConversation(actor, input)`,
  `addParticipant(actor, conversationId, input)`, `postMessage(actor, conversationId, input)`,
  `updateStatus(actor, id, status)`, `setMessageReviewState(reviewedBy, msgId, newState, reviewedAt)`

## Notes
- `setMessageReviewState` is called by `ai.ts` for AI-generated message review — same
  pattern as NoteService. Keeps ownership clean without cross-context writes.
- XMPP wiring (`@clark/messaging`) is P2 — `postMessage()` currently writes to the DB only.
  Real XMPP stanza delivery will be added to `ConversationService.postMessage()` in Phase 2.
- The Messages panel in the Theia UI currently shows WebSocket domain events rather than
  querying the `messages` table. This remains a P2 gap (M1.2).
