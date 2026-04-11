# Operations and Validation

If you change MUTX, verify it like an operator, not a poet.

## Frontend checks
```bash
npm run build
npm run typecheck
npm run lint
```

## Backend checks
```bash
ruff check src/api cli sdk
black --check src/api cli sdk
python -m compileall src/api cli sdk/mutx
pytest
```

## E2E
```bash
npx playwright test
```

## Infra validation
```bash
make -C infrastructure tf-fmt
make -C infrastructure tf-validate
make -C infrastructure ansible-lint
```

## Good MUTX validation habits
- verify route truth in code before updating docs
- verify app truth before updating marketing claims
- build before Playwright when standalone output matters
- keep docs, CLI, SDK, and backend examples aligned to `/v1/*`

## Source of truth in code
- frontend checks: `package.json`, `playwright.config.ts`
- backend checks: `src/api/`, `tests/api/`
- frontend tests: `tests/unit/`, `tests/website.spec.ts`
- infra checks: `infrastructure/`

## Common operator truths
- `scripts/test.sh` is still the broad repo-native baseline
- dashboard maturity does not equal full backend parity
- preview surfaces should stay labeled preview
- signed desktop and release pages need extra honesty because users trust them first

## Best source file
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
