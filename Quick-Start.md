# Quick Start

Canonical fast path for MUTX:

```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

For most people, hosted is the default path.

## What questions this page should answer
- what is the fastest truthful path into MUTX
- when should I choose hosted versus local
- what does “done” look like after setup

## Local Docker-backed setup

```bash
mutx setup local
mutx doctor
```

## Developer bootstrap

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e ".[dev]"
npm install
cp .env.example .env
```

## Useful local URLs
- http://localhost:3000 - landing site
- http://localhost:3000/dashboard - operator dashboard
- http://localhost:8000 - API
- http://localhost:8000/docs - Swagger

## Validation baseline

```bash
./scripts/test.sh
npm run build
npm run typecheck
ruff check src/api cli sdk
pytest
npx playwright test
```

## Validation exit
You are done when you have one real runtime/deployment path you can inspect, not when the installer finished printing text.

## What can drift
- setup docs versus current CLI/runtime behavior
- hosted and local setup claims versus real bootstrap requirements
- “quick” path versus actually validated path

## Anti-patterns
- skipping verification because setup looked smooth
- trying both hosted and local at once before one path is stable

## More detail
- Repo quickstart: https://github.com/mutx-dev/mutx-dev/blob/main/README.md
- Canonical quickstart doc: https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/quickstart.md
