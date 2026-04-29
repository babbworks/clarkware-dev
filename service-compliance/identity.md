# Identity / Auth — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/identity-service.ts` — fully implemented

## Route file
`apps/api/src/routes/v1/auth.ts` — thin adapter, no SQL, no business logic

## What the service owns
- Data: `actors`, `persons`, `refresh_tokens`
- Methods: `login(username, password)`, `refresh(refreshToken)`
- No domain events (auth operations are operational, not domain events)

## Notes
- `plugins/auth.ts` retains its own SQL for building `request.actor` on each request.
  This is an acceptable carve-out: the auth plugin is infrastructure, not a domain route.
  Extracting it to `IdentityService.resolveActor()` is a low-priority P2 task.
- Logout (`DELETE /v1/auth/logout`) is handled inline in the route as a one-line token
  revocation; no business logic, no service needed.
