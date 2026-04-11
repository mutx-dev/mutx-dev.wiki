# Runbook - Swarm or Orchestration Broken

## Symptoms
- swarm UI claims state the backend does not support
- orchestration flow is present but unstable
- direct API and browser shell disagree on swarm state

## Check in this order
1. `src/api/routes/swarms.py`
2. `app/api/dashboard/swarms*`
3. `app/dashboard/swarm/`
4. tests covering swarm persistence/lifecycle

## Operator questions
- is orchestration broken in backend, browser shell, or both
- is the page stable or still effectively preview
- does persisted swarm state exist or is the UI gesturing at intent

## Common failure modes
- orchestration UI gets ahead of backend lifecycle behavior
- state appears in one shell but not in persisted backend truth
- preview orchestration lanes get mistaken for stable operator tooling

## Rule
Do not call orchestration finished because the UI has nice boxes.

## Related pages
- [[Swarms]]
- [[Operator Dashboard Map]]
- [[Debugging MUTX]]
