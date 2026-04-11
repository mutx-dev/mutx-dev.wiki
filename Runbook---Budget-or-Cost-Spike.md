# Runbook - Budget or Cost Spike

## Symptoms
- unexpected spend growth
- budget view disagrees with expected usage
- analytics/cost surfaces feel wrong or stale

## Check in this order
1. `src/api/routes/budgets.py`
2. analytics and usage routes
3. `app/api/dashboard/budgets*`
4. `app/dashboard/budgets/`
5. observability/cost records tied to runs

## Commands
```bash
pytest
npm run build
```

## Rule
Cost visibility that cannot be traced back to real backend records is theater.
