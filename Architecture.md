# Architecture

MUTX is split into a few clean surfaces:

- `mutx.dev` - public landing, releases, download handoff
- `app.mutx.dev/dashboard` - authenticated operator dashboard
- `src/api/` - FastAPI control plane mounted under `/v1/*`
- `cli/` - Click CLI and terminal workflows
- `sdk/mutx/` - Python SDK
- `infrastructure/` - Docker, Terraform, Ansible, Helm, monitoring
- `agents/` - specialist agent definitions

High-level shape:

```text
mutx.dev ------------ Next.js public site
app.mutx.dev -------- operator dashboard + control surfaces
api.mutx.dev -------- FastAPI control plane
cli/ ---------------- terminal-first workflows
sdk/mutx/ ----------- Python SDK
infrastructure/ ----- deploy and runtime substrate
```

Security and governance:
- RBAC enforced across routes
- OIDC token validation exists in `src/api/auth/oidc.py`
- OpenTelemetry is used for distributed tracing
- Governance integrates with Faramesh

Truth rule:
- Source code and config beat docs when they disagree.

Useful source docs:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/architecture/README.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/whitepaper.md
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
