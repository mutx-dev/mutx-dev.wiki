# API and Contracts

The public MUTX backend contract is mounted under `/v1/*`.

Important rule:
- When docs and implementation disagree, use this order:
  1. `src/api/main.py` and `src/api/routes/*.py`
  2. `docs/api/openapi.json`
  3. prose docs

Hosted surfaces:
- Marketing site: https://mutx.dev
- Docs: https://docs.mutx.dev
- Operator app: https://app.mutx.dev
- Direct API base: https://api.mutx.dev

Core backend areas include:
- auth
- agents
- deployments
- sessions
- runs
- webhooks
- budgets
- swarms
- RAG
- Pico progress
- telemetry

Regenerate contract artifacts:

```bash
python scripts/generate_openapi.py
npm run generate-types
```

Fast checks:

```bash
jq -r '.paths | keys[]' docs/api/openapi.json | sort
```

Key references:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/reference.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/index.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/openapi.json
