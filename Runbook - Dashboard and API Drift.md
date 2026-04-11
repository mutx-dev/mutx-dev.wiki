# Runbook - Dashboard and API Drift

## Symptoms
- UI claims a feature exists but backend contract disagrees
- dashboard route fails while direct API works
- docs or marketing claim parity that the browser does not earn

## Check in this order
1. `src/api/routes/`
2. `app/api/dashboard/*`
3. `app/dashboard/*`
4. `docs/api/openapi.json`
5. page copy only after that

## Commands
```bash
npm run build
npm run typecheck
pytest
```

## Operator questions
- is this a backend gap or a browser-shell gap
- is the route real but the UI partial
- is a preview path being framed like a supported one

## Common failure modes
- same-origin proxy shape differs from direct backend shape
- dashboard card exists but underlying route contract is incomplete
- copy promises parity where only partial browser support exists

## Decision rule
If backend is real and dashboard is partial, document it as partial. Do not lie with UI copy.

## Related pages
- [[Operator Dashboard Map]]
- [[Dashboard Page-by-Page Map]]
- [[Control Plane API]]
