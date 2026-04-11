# FAQ

## What is MUTX?
A source-available control plane for running AI agents in production.

## Is MUTX just a demo UI?
No. It has a real FastAPI backend, operator dashboard, CLI, SDK, deployment assets, and observability substrate. Some surfaces are still preview, and those should be called preview.

## What is the canonical API base?
`/v1/*` on the backend.

## What is the supported operator UI?
`app.mutx.dev/dashboard`

## What is preview?
- `pico.mutx.dev`
- `app.mutx.dev/control/*`

## Where should I look when docs drift?
Code first:
- `src/api/routes/`
- `app/api/`
- `app/`
- `docs/api/openapi.json`

## How do I validate local changes?
Use repo-native checks:
- `./scripts/test.sh`
- `npm run build`
- `npm run typecheck`
- `pytest`
- `npx playwright test`

## Does MUTX support OIDC and RBAC?
Yes. OIDC validation exists and RBAC is enforced across routes.

## Is PicoMUTX fully launched?
No. It is preview.
