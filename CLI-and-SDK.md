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

## Typical install path
```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

Developer install:
```bash
pip install -e ".[dev]"
```

References:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/cli.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/sdk.md
- https://github.com/mutx-dev/mutx-dev/tree/main/cli
- https://github.com/mutx-dev/mutx-dev/tree/main/sdk/mutx
