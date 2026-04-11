# Control Plane API

The public backend contract is mounted under `/v1/*`.

## What questions this page should answer
- what the real public contract is
- where browser proxy behavior ends and backend truth begins
- how to refresh contract artifacts
- where drift usually shows up first

## Source of truth order
When docs and implementation disagree:
1. `src/api/main.py` and `src/api/routes/*.py`
2. `docs/api/openapi.json`
3. prose docs

## Hosted endpoints
- `https://api.mutx.dev` - direct API base
- `https://app.mutx.dev` - browser-facing app and same-origin proxy layer

## Major backend areas
- auth
- agents
- deployments
- sessions
- runs
- webhooks
- budgets
- swarms
- RAG
- telemetry
- Pico progress

## Operator questions this page answers
- where is the canonical API truth
- which route families matter most to operators
- how do I regenerate and inspect contract artifacts
- how do I avoid repeating stale prose

## Important reality notes
- RBAC is real and enforced
- OIDC support is real
- scheduler and RAG are no longer stubs
- route drift is always possible if prose docs get ahead of code
- app-level dashboard routes are not the same thing as backend contract truth

## Source of truth in code
- app factory: `src/api/main.py`
- route definitions: `src/api/routes/`
- browser proxy layer: `app/api/`
- OpenAPI snapshot: `docs/api/openapi.json`

## Contract maintenance
Regenerate OpenAPI snapshot:

```bash
python scripts/generate_openapi.py
```

Regenerate frontend/API TS types:

```bash
npm run generate-types
```

Quick route inventory:

```bash
jq -r '.paths | keys[]' docs/api/openapi.json | sort
```

## What can drift
- route examples in prose docs
- app proxy behavior diverging from backend semantics
- auth/header requirements in examples
- marketing or dashboard copy implying capabilities not fully backed by the route contract

## Failure modes
- docs say a route exists but backend moved it
- UI uses same-origin proxy semantics while docs describe direct backend semantics
- auth examples omit required headers or ownership behavior

## Related pages
- [[API Prefix Index]]
- [[Route Family - Auth]]
- [[Route Family - Agents and Deployments]]
- [[Route Family - Webhooks and API Keys]]
- [[Route Family - Telemetry]]

## References
- API reference: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/reference.md
- API overview: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/index.md
- OpenAPI JSON: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/openapi.json
- agents route notes: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/AGENTS.md
