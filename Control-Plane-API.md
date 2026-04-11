# Control Plane API

The public backend contract is mounted under `/v1/*`.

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

## Important reality notes
- RBAC is real and enforced
- OIDC support is real
- scheduler and RAG are no longer stubs
- route drift is always possible if prose docs get ahead of code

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

## Source of truth in code
- app factory: `src/api/main.py`
- route definitions: `src/api/routes/`
- browser proxy layer: `app/api/`
- OpenAPI snapshot: `docs/api/openapi.json`

## References
- API reference: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/reference.md
- API overview: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/index.md
- OpenAPI JSON: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/openapi.json
- agents route notes: https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/AGENTS.md
