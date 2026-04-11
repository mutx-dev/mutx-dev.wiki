# Operations and Validation

Baseline validation commands:

Frontend:
```bash
npm run build
npm run typecheck
npm run lint
```

Backend:
```bash
ruff check src/api cli sdk
black --check src/api cli sdk
python -m compileall src/api cli sdk/mutx
pytest
```

Playwright:
```bash
npx playwright test
```

Infra:
```bash
make -C infrastructure tf-fmt
make -C infrastructure tf-validate
make -C infrastructure ansible-lint
```

Observability conventions:
- span naming pattern: `mutx.<operation>`
- common attributes:
  - `agent.id`
  - `session.id`
  - `trace.id`

Examples:
- `mutx.agent.execute`
- `mutx.llm.call`
- `mutx.tool.execution`
- `mutx.session.start`

Telemetry source:
- `sdk/mutx/telemetry.py`
- `src/api/middleware/tracing.py`
- `/v1/telemetry/config`

Best grounding doc:
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
