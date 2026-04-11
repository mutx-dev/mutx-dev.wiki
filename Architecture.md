# Architecture

MUTX is organized as a few clear surfaces sharing one contract.

## High-level shape

```text
mutx.dev ------------ Next.js public site
app.mutx.dev -------- authenticated operator dashboard + control demo
api.mutx.dev -------- FastAPI control plane
cli/ ---------------- terminal-first workflows
sdk/mutx/ ----------- Python SDK
infrastructure/ ----- Docker, Terraform, Ansible, Helm, monitoring
```

## Main code areas
- `app/` - Next.js App Router frontend
- `app/api/` - browser-facing route handlers and proxies
- `src/api/` - FastAPI backend, models, services, middleware, integrations
- `cli/` - Click CLI and TUI
- `sdk/mutx/` - Python SDK
- `infrastructure/` - Terraform, Ansible, Helm, Docker, monitoring
- `agents/` - specialist agent definitions

## Contract boundary
The backend contract is mounted under `/v1/*`.

When docs drift, check:
1. `src/api/main.py`
2. `src/api/routes/`
3. `docs/api/openapi.json`
4. prose docs after that

## Security and control primitives
- RBAC enforced across routes
- OIDC validation exists in `src/api/auth/oidc.py`
- OpenTelemetry tracing across the platform
- governance integrates with Faramesh
- dashboard and same-origin app proxies sit in front of parts of the backend contract

## What matters operationally
- `mutx.dev` is not the operator dashboard
- `docs.mutx.dev` is not runtime truth by itself
- `app.mutx.dev/dashboard` is the supported browser operator lane
- `app.mutx.dev/control/*` is preview
- `/docs` is the self-hosted docs alternative

## Deeper reading
- [[Control Plane API]]
- [[Observability and Governance]]
- [[Repository Map]]
- source whitepaper: https://github.com/mutx-dev/mutx-dev/blob/main/docs/whitepaper.md
