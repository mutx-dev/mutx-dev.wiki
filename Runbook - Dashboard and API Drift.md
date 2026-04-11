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

## Decision rule
If backend is real and dashboard is partial, document it as partial. Do not lie with UI copy.
