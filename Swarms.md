# Swarms

Swarms are part of the orchestration side of MUTX.

## What this area covers
- swarm state and persistence
- orchestration surface expectations
- browser/dashboard maturity versus backend reality

## What questions this page should answer
- where swarm truth lives
- whether orchestration state is persisted or mostly UI posture
- when to trust the dashboard and when to inspect backend truth directly

## Main truth locations
- `src/api/routes/swarms.py`
- `app/api/dashboard/swarms*`
- `app/dashboard/swarm/`

## Operator questions
- is the swarm broken in backend, browser shell, or both
- is orchestration actually supported or still effectively preview-ish
- what state is durable versus inferred

## What can drift
- orchestration UI overpromising capability
- persisted swarm semantics lagging behind surface claims
- browser shell implying lifecycle guarantees that backend does not yet earn

## Failure modes
- orchestration page exists but runtime state is shallow
- backend and browser disagree on swarm state
- operators trust boxes and labels instead of persisted truth

## Reality note
Swarms are exactly the kind of feature area that can look done in UI before the contract is really stable. Verify code and tests before making claims.

## Related pages
- [[Runbook - Swarm or Orchestration Broken]]
- [[Operator Dashboard Map]]
- [[Control Plane API]]
