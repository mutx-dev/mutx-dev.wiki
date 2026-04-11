# Local Developer Bootstrap

## Goal
Get a contributor machine into a real working state.

## Core steps
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e ".[dev]"
npm install
cp .env.example .env
./dev.sh
```

## Verify
- backend health
- frontend build
- tests
- local docs rendering

## Operator questions
- is my local machine actually bootstrapped or just half-installed
- which lane should I use next: backend, frontend, CLI, or full stack
- are docs and local routing rendering cleanly

## What can drift
- bootstrap docs versus current dependency reality
- local env assumptions versus current app/backend start flow
- developer expectations versus what the repo-native validation actually checks

## Failure modes
- local stack starts partially but DB/readiness is wrong
- frontend runs but standalone/build/test path is broken
- docs render path drifts from SUMMARY-driven truth

## Related pages
- [[Quick Start]]
- [[Deployment]]
- [[Operations and Validation]]
- [[Debugging MUTX]]
