# Budgets and Usage

Budgets and usage are part of the real operator contract, not just dashboard garnish.

## What this area covers
- budget state
- budget usage tracking
- cost visibility
- guardrail and operator implications when spend matters

## What questions this page should answer
- where budget truth lives
- how budget state ties back to real usage/run records
- whether browser cost views are earned by backend records

## Main truth locations
- `src/api/routes/budgets.py`
- `app/api/dashboard/budgets*`
- `app/dashboard/budgets/`
- related analytics and usage routes

## Operator questions
- is the cost spike real or reporting drift
- do budgets reconcile with run/session cost records
- is this a dashboard summary problem or backend accounting problem

## What can drift
- analytics summaries versus actual budget records
- dashboard cards versus backend route semantics
- operator assumptions that costs are traceable when they are only summarized

## Failure modes
- spend views disagree across surfaces
- usage records exist but are not legibly connected to runs
- budget warnings feel real but have weak data lineage

## Why this matters
If spend visibility is fake, operators lose trust fast. A control plane has to show not just what ran, but what it cost.

## Related pages
- [[Analytics and Observability Surfaces]]
- [[How to Audit a Bad Run]]
- [[Runbook - Budget or Cost Spike]]
