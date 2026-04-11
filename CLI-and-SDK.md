# CLI and SDK

## CLI
The CLI is terminal-first and broad enough for real operator workflows.

Main command groups include:
- auth
- agent
- deployment
- assistant
- runtime
- setup
- governance
- observability

Reality note:
- compatibility aliases still exist
- aliases help users, but they increase docs burden and drift risk

## SDK
- Python SDK lives under `sdk/mutx/`
- sync client is useful and aligned with the real `/v1/*` contract
- async support exists but remains limited and should stay documented honestly

## What questions this page should answer
- when should I use CLI versus SDK versus dashboard
- where does CLI/SDK truth live in code
- where do alias and contract drift risks show up

## Install / bootstrap examples

```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

Developer install:

```bash
pip install -e ".[dev]"
```

## Source of truth in code
- `cli/`
- `sdk/mutx/`
- route contract under `/v1/*`
- docs/cli.md and docs/sdk.md as secondary prose

## What can drift
- CLI aliases versus docs examples
- SDK support claims versus actual implemented methods
- browser/dashboard docs overshadowing terminal-first truth

## Failure modes
- users rely on stale alias docs
- SDK examples imply parity where async or method coverage is limited
- CLI feels broken because the route contract changed first

## Docs and source
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/cli.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/sdk.md
- https://github.com/mutx-dev/mutx-dev/tree/main/cli
- https://github.com/mutx-dev/mutx-dev/tree/main/sdk/mutx
