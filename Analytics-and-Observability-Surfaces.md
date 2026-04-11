# Analytics and Observability Surfaces

Analytics and observability are related but not identical in MUTX.

## What this area covers
- analytics summaries and charts
- observability pages for runs/traces/costs
- browser/dashboard views versus backend truth

## What questions this page should answer
- where analytics truth lives versus observability truth
- whether a chart is backed by real route data
- how to debug when summary surfaces and run-level records disagree

## Main truth locations
- `src/api/routes/analytics.py`
- `src/api/routes/observability.py`
- `app/api/dashboard/analytics*`
- `app/dashboard/analytics/`
- `app/dashboard/observability/`

## Operator questions
- is this number a summary, an estimate, or a direct record view
- which backend route family owns the data behind this chart
- when should I leave the dashboard and inspect run/session truth directly

## What can drift
- pretty charts outrunning the backend data model
- analytics summaries being treated like canonical run truth
- observability pages implying completeness they do not yet earn

## Failure modes
- aggregated values do not reconcile with run/session records
- dashboard analytics hides data lineage
- users trust charts without validating route support

## Why this matters
A dashboard chart is only useful if it maps back to real backend records.

## Related pages
- [[Sessions, Runs, and Traces]]
- [[Budgets and Usage]]
- [[Observability and Governance]]
- [[How to Audit a Bad Run]]
