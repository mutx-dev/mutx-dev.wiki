# Runbook - Auth or Login Is Broken

## Symptoms
- dashboard login fails
- bearer-auth examples fail unexpectedly
- whoami/status mismatch between CLI and app
- docs imply auth behavior that runtime rejects

## Check in this order
1. `src/api/auth/`
2. `src/api/security.py`
3. `src/api/routes/auth.py`
4. `app/api/auth/*`
5. `docs/api/openapi.json`

## Commands
```bash
pytest tests/api -q
npm run build
npm run typecheck
```

## Common reality checks
- OIDC config present?
- RBAC dependency actually attached?
- browser proxy route preserving upstream status?
- docs example still using stale payload shape?

## Use the right lane
- browser issue: inspect `app/api/auth/*`
- backend issue: inspect `src/api/routes/auth.py`
- contract issue: inspect OpenAPI snapshot
