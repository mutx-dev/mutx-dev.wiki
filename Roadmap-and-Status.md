# Roadmap and Status

The MUTX roadmap is intentionally short and grounded in code reality.

Current priority themes:
- API, CLI, SDK, and docs contract alignment
- dashboard truth and completeness
- docs drift and GitBook stability
- backend hardening
- honest handling of placeholder-backed subsystems

Recent shipped areas include:
- Pico progress API under `/v1/pico/progress`
- swarms DB persistence with PATCH/DELETE
- RAG ingest/embed/search
- sessions local discovery
- scheduler upgraded from stub to real asyncio task engine
- RBAC enforcement
- OIDC token validation
- Helm chart
- autonomous dev lane

Project status highlights:
- web: real landing and dashboard surfaces exist, but not every backend feature has finished UI
- API: real `/v1/*` contract, auth enforcement, RBAC, OIDC, scheduler and RAG are no longer stubs
- CLI: useful and broad, but docs/alias burden still exists
- SDK: useful sync client, async support still limited and should stay honestly documented
- docs: useful but drift risk always exists

Source docs:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/roadmap.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/project-status.md
