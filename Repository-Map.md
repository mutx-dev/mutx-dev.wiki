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

## Ground truth notes
- public backend routes live under `/v1/*`
- RBAC and OIDC are real
- docs can drift; source code wins
- website behavior belongs in `app/`
- backend control-plane behavior belongs in `src/api/`

Best grounding file:
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
