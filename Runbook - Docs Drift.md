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

## Operator questions
- is the bug in prose or in code
- is GitBook/rendering stale or is repo content stale
- is SUMMARY-driven nav still aligned with docs routes

## Common failure modes
- README/SUMMARY truth diverges from rendered docs navigation
- prose examples lag behind route/auth changes
- docs platform rendering hides the fact that source content drifted weeks ago

## Rule
GitHub repo truth first. GitBook is downstream, not canonical.

## Related pages
- [[Docs Platform Internals]]
- [[Workflow---Validate-Docs-Truth]]
- [[Where to Edit What]]
