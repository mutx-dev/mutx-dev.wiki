# Repository Map

## Top-level areas
- `app/` - Next.js App Router frontend
- `app/api/` - browser-facing route handlers and proxies
- `components/` - shared UI components
- `lib/` - shared TS utilities and product helpers
- `src/api/` - FastAPI backend, middleware, routes, services, models
- `cli/` - Click CLI and TUI
- `sdk/mutx/` - Python SDK
- `tests/api/` - pytest API tests
- `tests/unit/` - Jest frontend tests
- `tests/website.spec.ts` - Playwright smoke tests
- `infrastructure/` - Terraform, Ansible, Docker, Helm, monitoring
- `agents/` - specialist agent definitions

## What questions this page should answer
- where a subsystem actually lives
- where to start reading when debugging a surface
- how not to patch the wrong layer

## Ground truth notes
- public backend routes live under `/v1/*`
- auth + RBAC are real and enforced
- docs can drift; source code wins
- website behavior belongs in `app/`
- backend control-plane behavior belongs in `src/api/`

## What can drift
- contributors remembering old file ownership patterns
- UI people patching backend problems in frontend copy
- docs/rendering changes made without touching SUMMARY or render helpers

## Anti-patterns
- fixing symptoms in the nearest visible file
- assuming repo proximity equals ownership

## Best grounding file
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
