# Auth and Identity

MUTX uses real auth and identity layers, not just a demo login form.

## Current auth model
- bearer token auth exists
- RBAC is enforced across routes
- OIDC validation exists in `src/api/auth/oidc.py`
- browser-facing auth flows also exist through `app/api/auth/*`

## Important truth
Ownership and auth checks are part of the actual system contract. If docs or examples omit them, trust the backend code and OpenAPI truth.

## Main identity areas
- JWT and refresh flows
- API keys
- RBAC role checks
- OIDC provider integration
- operator identity in CLI and dashboard

## Where to verify truth
- `src/api/auth/`
- `src/api/security.py`
- `src/api/routes/`
- `docs/api/openapi.json`

## Related pages
- [[Control Plane API]]
- [[Observability and Governance]]
- [[CLI and SDK]]
