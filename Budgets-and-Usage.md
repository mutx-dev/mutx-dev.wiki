# Budgets and Usage

Budgets and usage are part of the real operator contract, not just dashboard garnish.

## What this area covers
- budget state
- budget usage tracking
- cost visibility
- guardrail and operator implications when spend matters

## Main truth locations
- `src/api/routes/budgets.py`
- `app/api/dashboard/budgets*`
- `app/dashboard/budgets/`
- related analytics and usage routes

## Why this matters
If spend visibility is fake, operators lose trust fast. A control plane has to show not just what ran, but what it cost.

## Related pages
- [[Agents and Deployments]]
- [[Sessions, Runs, and Traces]]
- [[Observability and Governance]]
