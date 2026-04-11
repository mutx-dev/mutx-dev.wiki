# FAQ

## What is MUTX?
A source-available control plane for running AI agents in production.

## Is MUTX just a demo UI?
No. It has a real backend, dashboard, CLI, SDK, deploy substrate, and observability stack. Some surfaces are preview. They should stay labeled preview.

## What is the canonical API base?
`/v1/*` on the backend.

## What is the supported operator UI?
`app.mutx.dev/dashboard`

## What is preview?
- `pico.mutx.dev`
- `app.mutx.dev/control/*`

## Where do I check truth when docs drift?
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
Yes.

## Is PicoMUTX fully launched?
No. It is preview.
