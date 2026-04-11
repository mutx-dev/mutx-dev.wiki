# Agents and Deployments

MUTX manages agent lifecycle through the control plane.

## Core areas
- agents
- deployments
- runtime state
- versions and lifecycle operations
- logs and metrics

## Practical operator truth
The browser dashboard covers important operator flows, but not every backend capability is guaranteed to have a perfect UI yet. Some workflows remain API-first or CLI-first.

## Main backend areas to inspect
- `src/api/routes/agents.py`
- `src/api/routes/deployments.py`
- `src/api/routes/runtime.py`
- `app/api/dashboard/*`
- `app/dashboard/*`

## Operator questions
- what is the real deployment state versus what is merely rendered
- which lifecycle actions are safe to trust from browser shell alone
- where should I inspect logs, metrics, and version posture

## What can drift
- lifecycle UI versus backend lifecycle semantics
- deployment state summaries versus actual runtime truth
- operator assumptions that browser coverage equals backend completeness

## Failure modes
- deployment UI looks healthy while runtime is stale or partial
- version/rollback semantics are weaker than the UI implies
- logs and metrics exist but are not tied back clearly to the deployment object

## Core operator questions
- what is deployed
- what version/config is active
- what status the runtime reports
- what logs/metrics exist
- whether the browser dashboard or CLI is the better lane for this task

## Related docs
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/api/AGENTS.md
- [[Control Plane API]]
- [[CLI and SDK]]
