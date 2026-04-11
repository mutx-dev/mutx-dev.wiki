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

## Main truth locations
- `src/api/routes/auth.py`
- `src/api/auth/`
- `app/api/auth/*`
- `docs/api/authentication.md`
- `docs/api/openapi.json`

## Why this matters
Auth drift ruins every other surface. If auth truth is wrong, the rest of the product lies by inheritance.
