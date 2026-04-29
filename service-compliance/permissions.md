# Permissions — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/permission-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/permissions.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `permission_grants`
- Domain events: `permission.granted`, `permission.revoked` (compliance audit trail)
- No CFX messages needed
- Methods: `listGrants(actor, actorId)`, `createGrant(actor, input)`, `revokeGrant(actor, id)`

## Notes
- `DELETE /permissions/:id` returns HTTP 204 (no body) — `revokeGrant()` returns `void`.
- Request-level permission enforcement (`can()` helper, `request.actor.permissionGrants`)
  lives in `plugins/auth.ts` and `@clark/identity`. That is infrastructure, not a domain
  route — no service extraction needed there.
