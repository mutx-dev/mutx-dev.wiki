# Repository Map

Top-level map:
- `app/` - Next.js App Router frontend
- `app/api/` - browser-facing route handlers and proxies
- `components/` - shared UI
- `lib/` - shared TS utilities
- `src/api/` - FastAPI backend, models, services, integrations
- `cli/` - Click CLI
- `sdk/mutx/` - Python SDK
- `tests/api/` - pytest API tests
- `tests/unit/` - Jest frontend tests
- `tests/website.spec.ts` - Playwright smoke tests
- `infrastructure/` - Terraform, Ansible, Helm, monitoring

Important truth notes:
- public backend routes live under `/v1/*`
- auth + RBAC are real and enforced
- docs can drift; source code wins

Best repo-grounding file:
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
