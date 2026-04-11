# Analytics and Observability Surfaces

Analytics and observability are related but not identical in MUTX.

## What this area covers
- analytics summaries and charts
- observability pages for runs/traces/costs
- browser/dashboard views versus backend truth

## Main truth locations
- `src/api/routes/analytics.py`
- `src/api/routes/observability.py`
- `app/api/dashboard/analytics*`
- `app/dashboard/analytics/`
- `app/dashboard/observability/`

## Why this matters
A dashboard chart is only useful if it maps back to real backend records.

## Related pages
- [[Sessions, Runs, and Traces]]
- [[Budgets and Usage]]
- [[Observability and Governance]]
