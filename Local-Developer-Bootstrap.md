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

## Related pages
- [[Quick Start]]
- [[Deployment]]
- [[Operations and Validation]]
- [[Debugging MUTX]]
