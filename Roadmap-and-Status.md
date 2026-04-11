# Roadmap and Status

The MUTX roadmap is intentionally short and grounded in code reality.

## Current themes
- keep API, CLI, SDK, and docs aligned to the live contract
- keep `/dashboard` the canonical supported operator surface
- keep `/control/*` clearly marked as preview/demo
- harden backend auth, ownership, lifecycle semantics, and tests
- reduce docs drift and GitBook sync nonsense

## Already shipped recently
- Pico progress API under `/v1/pico/progress`
- swarms DB persistence with PATCH/DELETE
- RAG ingest/embed/search
- sessions local discovery
- scheduler upgraded from stub to real asyncio task engine
- RBAC enforcement
- OIDC validation
- Helm chart
- autonomous dev lane

## Current status summary
- web: real site and dashboard exist; not every backend feature has finished UI
- API: real `/v1/*` contract, no longer mostly stub theater
- CLI: useful and broad; still needs disciplined docs truth
- SDK: useful sync client, async support still limited
- docs: useful but permanently at risk of drift
- PicoMUTX: preview

## Source docs
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/roadmap.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/project-status.md
