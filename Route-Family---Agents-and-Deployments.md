# Route Family - Agents and Deployments

## What it covers
- agent CRUD
- deployment create/list/detail
- runtime posture
- logs and metrics
- lifecycle controls

## Main truth locations
- `src/api/routes/agents.py`
- `src/api/routes/deployments.py`
- `src/api/routes/runtime.py`
- `app/api/dashboard/agents*`
- `app/api/dashboard/deployments*`
- dashboard agents/deployments pages

## Why this matters
This is the control plane heart. If this drifts, MUTX becomes a dashboard costume.
