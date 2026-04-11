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

## Rule
Do not call orchestration finished because the UI has nice boxes.
