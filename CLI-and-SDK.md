# CLI and SDK

CLI
- terminal-first operator workflows
- grouped commands include auth, agent, deployment, assistant, runtime, setup, governance, and observability
- compatibility aliases still exist, but they increase docs burden

SDK
- Python SDK under `sdk/mutx/`
- useful sync client with real `/v1/*` coverage
- `MutxAsyncClient` remains limited and should be documented honestly as such

Install / bootstrap examples:

```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

Developer install:

```bash
pip install -e ".[dev]"
```

Docs and source:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/cli.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/sdk.md
- https://github.com/mutx-dev/mutx-dev/tree/main/cli
- https://github.com/mutx-dev/mutx-dev/tree/main/sdk/mutx
