# MUTX Wiki

MUTX is a source-available control plane for running AI agents in production.

This wiki is the operator-facing map of the product: what exists, how the pieces fit, how to deploy it, and where the live source of truth lives in the repo.

Best starting points:
- [[Quick Start]]
- [[Architecture]]
- [[API and Contracts]]
- [[Deployment]]
- [[Surface Matrix]]
- [[PicoMUTX]]
- [[Operations and Validation]]
- [[Roadmap and Status]]
- [[FAQ]]

Core product surfaces:
- mutx.dev - public landing, downloads, releases
- docs.mutx.dev - canonical docs and API reference
- app.mutx.dev/dashboard - supported operator dashboard
- pico.mutx.dev - PicoMUTX beta / guided first-agent path
- api.mutx.dev - public API base

Repo truth:
- Main repo: https://github.com/mutx-dev/mutx-dev
- Default branch: `main`
- Backend contract lives under `/v1/*`

What MUTX includes:
- FastAPI control plane API
- Next.js landing site and operator surfaces
- macOS desktop download lane
- CLI and TUI
- Python SDK
- Docker, Terraform, Ansible, Helm, monitoring

Principles:
- Trust code over stale prose
- Keep supported vs preview surfaces explicit
- Prefer truthful operator docs over polished fiction
- Treat dashboard, API, CLI, SDK, and docs as one contract
