# Runbook - Docs Drift

## Symptoms
- docs example 404s
- payload shape no longer matches runtime
- route moved but docs stayed behind
- GitBook and repo docs say different things

## Check in this order
1. `src/api/main.py`
2. `src/api/routes/`
3. `app/api/`
4. `docs/api/openapi.json`
5. `docs/` prose
6. GitBook/rendered site last

## Commands
```bash
python scripts/generate_openapi.py
npm run generate-types
```

## Rule
GitHub repo truth first. GitBook is downstream, not canonical.
