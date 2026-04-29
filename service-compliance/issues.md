# Issues — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/issue-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/issues.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `issues` table
- Domain events: `issue.opened` (on create), `issue.updated` (on status/resolution change)
- No CFX messages in Phase 1 (CFX NonConformance is covered by InspectionService defect flow)
- Methods: `listIssues(actor, q)`, `getIssue(actor, id)`, `createIssue(actor, input)`,
  `updateIssue(actor, id, input)`

## Notes
- Cross-context boundary: Issues reference jobs by `job_id` but IssueService does not query
  `defect_records` (owned by InspectionService). Defect → Issue linkage is handled at creation
  time by the caller passing `jobId`.
