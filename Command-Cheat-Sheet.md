# Command Cheat Sheet

## What this page should answer
- which commands matter most in practice
- how to bootstrap, inspect, and validate fast
- where to jump next when a command is not enough

## Quick bootstrap
```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

## Local bootstrap
```bash
mutx setup local
mutx doctor
```

## Runtime inspection
```bash
mutx runtime list
mutx runtime inspect openclaw
mutx runtime open openclaw --surface tui
```

## Assistant visibility
```bash
mutx assistant overview
mutx assistant sessions
```

## Validation
```bash
./scripts/test.sh
npm run build
npm run typecheck
pytest
npx playwright test
```

## Anti-pattern
Treating command memorization like understanding. Use this as a jump table, not as a substitute for route and subsystem truth.

## Use this page with
- [[Quick Start]]
- [[CLI and SDK]]
- [[Debugging MUTX]]
