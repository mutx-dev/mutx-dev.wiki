# Route Family - Auth

## What it covers
- register
- login
- local bootstrap
- refresh
- logout
- current user
- password reset
- email verification
- OIDC token validation

## What questions this page should answer
- where auth truth lives
- which layer owns browser auth behavior versus backend auth behavior
- how identity and roles are enforced
- how auth drift infects the rest of the product

## Main truth locations
- `src/api/routes/auth.py`
- `src/api/auth/`
- `app/api/auth/*`
- `docs/api/authentication.md`
- `docs/api/openapi.json`

## Operator questions
- is login broken in backend, browser proxy, or both
- is role/ownership behavior actually enforced
- is OIDC configured or just assumed

## What can drift
- browser cookie behavior versus bearer-token prose
- role assumptions in examples
- auth payload examples lagging behind real route requirements

## Failure modes
- login works in CLI or direct API but not in browser
- examples omit required headers or ownership semantics
- OIDC prose sounds enabled while env/config is actually incomplete

## Why this matters
Auth drift ruins every other surface. If auth truth is wrong, the rest of the product lies by inheritance.

## Related pages
- [[Auth and Identity]]
- [[Runbook - Auth or Login Is Broken]]
- [[Control Plane API]]
