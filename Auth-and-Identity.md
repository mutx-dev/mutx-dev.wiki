# Auth and Identity

MUTX uses real auth and identity layers, not just a demo login form.

## What questions this page should answer
- how operator auth actually works
- where RBAC and OIDC live
- which layers own identity truth
- how browser auth differs from backend auth semantics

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

## Source of truth in code
- `src/api/auth/`
- `src/api/security.py`
- `src/api/routes/auth.py`
- `app/api/auth/*`
- `docs/api/openapi.json`

## What can drift
- examples missing auth requirements
- browser cookie semantics versus bearer-token docs
- role assumptions in prose
- OIDC setup prose versus actual env/config requirements

## Failure modes
- login works in one surface but not another
- docs describe auth behavior too loosely
- ownership checks break expectations for users who assume admin-style global access

## Related pages
- [[Route Family - Auth]]
- [[Runbook - Auth or Login Is Broken]]
- [[Control Plane API]]
- [[Observability and Governance]]
