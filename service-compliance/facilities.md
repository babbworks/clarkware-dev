# Facilities / Workstations — Service Layer Compliance

**Status: ✅ Compliant**

## Service class
`apps/api/src/services/facility-service.ts` — fully implemented

## Route files
- `apps/api/src/routes/v1/facilities.ts` — thin adapter, no SQL
- `apps/api/src/routes/v1/workstations.ts` — thin adapter, delegates to FacilityService

## What the service owns
- Data: `facilities`, `workstations`
- No domain events or CFX messages (configuration data, not operational events)
- Methods: `listFacilities(actor)`, `getFacility(actor, id)`, `createFacility(actor, input)`,
  `listWorkstations(actor)`
