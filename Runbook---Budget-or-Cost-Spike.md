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

## Operator questions
- is this real spend or a reporting issue
- do budget and run/cost records reconcile
- is the browser summarizing stale or incomplete backend data

## Common failure modes
- budget route and analytics route disagree on what counts as usage
- dashboard budget cards hide backend record gaps
- operators trust rounded summaries without checking run-level cost truth

## Rule
Cost visibility that cannot be traced back to real backend records is theater.

## Related pages
- [[Budgets and Usage]]
- [[Analytics and Observability Surfaces]]
- [[How to Audit a Bad Run]]
