# Route Family - Agents and Deployments

## What it covers
- agent CRUD
- deployment create/list/detail
- runtime posture
- logs and metrics
- lifecycle controls

## What questions this page should answer
- where agent and deployment truth lives
- which parts of lifecycle are browser-visible versus backend-only
- how to verify runtime state without trusting UI theater

## Main truth locations
- `src/api/routes/agents.py`
- `src/api/routes/deployments.py`
- `src/api/routes/runtime.py`
- `app/api/dashboard/agents*`
- `app/api/dashboard/deployments*`
- dashboard agents/deployments pages

## Operator questions
- is this agent/deployment state persisted or just rendered
- are logs and metrics actually tied to the right runtime objects
- is the dashboard enough for this task or is CLI/API better

## What can drift
- browser lifecycle affordances outrunning backend semantics
- deployment UI not matching version/rollback/restart reality
- route examples lagging behind resource model changes

## Failure modes
- dashboard page exists but lifecycle route is partial
- runtime state is stale or indirect
- operators trust deployment UI more than the underlying contract deserves

## Why this matters
This is the control plane heart. If this drifts, MUTX becomes a dashboard costume.

## Related pages
- [[Agents and Deployments]]
- [[Template to Deploy Workflow]]
- [[Runbook - Dashboard and API Drift]]
