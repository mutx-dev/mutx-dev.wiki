# MUTX Wiki

![MUTX demo](https://raw.githubusercontent.com/mutx-dev/mutx-dev/main/public/demo.gif)

MUTX is a source-available control plane for running AI agents in production.

This wiki is the serious operator map: product surfaces, architecture, contracts, deployment paths, validation rules, incident runbooks, release history, subsystem source maps, operator workflows, and the repo truth you actually need when shipping or operating MUTX.

## Start here
- [[What MUTX Is]]
- [[Glossary]]
- [[Quick Start]]
- [[First Day with MUTX]]
- [[Command Cheat Sheet]]
- [[Screenshot Atlas]]
- [[Surface Matrix]]
- [[Surface Validation Matrix]]
- [[Architecture]]
- [[Control Plane API]]
- [[Release History]]
- [[Release Operator Checklist]]
- [[Runbooks]]
- [[Troubleshooting-Decision-Trees]]
- [[Debugging MUTX]]
- [[Operations and Validation]]
- [[FAQ]]

## Product surfaces
- `mutx.dev` - public landing, releases, downloads
- `docs.mutx.dev` - canonical docs and API reference
- `app.mutx.dev/dashboard` - supported operator dashboard
- `app.mutx.dev/control/*` - preview control demo
- `pico.mutx.dev` - PicoMUTX beta
- `api.mutx.dev` - direct API base

## What MUTX actually includes
- FastAPI control plane mounted under `/v1/*`
- Next.js website and operator surfaces
- CLI and TUI
- Python SDK
- signed desktop download lane
- Docker, Terraform, Ansible, Helm, monitoring
- observability and governance primitives

## Truth rules
- Trust source code and config over stale docs
- Keep supported vs preview explicit
- Treat dashboard, API, CLI, SDK, and docs as one contract
- Do not let marketing copy outrun implementation

## Repo truth
- Main repo: https://github.com/mutx-dev/mutx-dev
- Default branch: `main`
- Backend source of truth: `src/api/`
- Frontend/operator source of truth: `app/`
- Canonical contributor operating note: `AGENTS.md`
