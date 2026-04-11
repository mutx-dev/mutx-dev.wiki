# What MUTX Is

MUTX is a control plane for AI agents.

Not a toy wrapper. Not a one-screen demo. A real operator substrate for agents that need identity, deployments, sessions, health, access control, runtime posture, observability, and governance.

## Core idea
Prototype an agent in an afternoon. Run one in production for a year - that is the hard part.

MUTX makes the hard part explicit:
- who is allowed to do what
- what is deployed where
- what happened during a run
- which sessions, traces, approvals, logs, and webhooks exist
- how to operate the system from dashboard, CLI, SDK, or direct API

## Main pieces
- FastAPI backend for the public control-plane contract
- Next.js surfaces for public site, docs alternative, and dashboard
- terminal-first CLI and TUI
- Python SDK
- deployment substrate across Docker, Terraform, Ansible, Helm, and monitoring

## Design stance
- truth over polish
- code over stale docs
- supported vs preview called explicitly
- no pretending every backend capability already has perfect frontend coverage

## Best next pages
- [[Surface Matrix]]
- [[Quick Start]]
- [[Architecture]]
- [[Control Plane API]]
