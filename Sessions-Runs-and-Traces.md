# Sessions, Runs, and Traces

MUTX is supposed to make agent activity inspectable.

## What this area covers
- sessions
- runs
- traces
- observability surfaces in dashboard and API
- local discovery of supported runtimes/tools where applicable

## Why it matters
A control plane is worthless if you cannot answer:
- what happened
- in which session
- under which trace
- with what runtime/tool posture

## Main truth locations
- `src/api/routes/sessions.py`
- `src/api/routes/observability.py`
- `app/api/dashboard/runs*`
- `app/api/dashboard/sessions*`
- dashboard observability pages
- telemetry middleware and SDK helpers

## Operator questions
- what is the canonical session/run record for this incident
- which UI surfaces are summaries and which are source-level records
- where do trace, cost, and session data actually reconcile

## What can drift
- dashboards flattening session/run/trace distinctions
- trace visibility sounding richer than the actual route/data chain
- operators assuming all “history” surfaces mean the same thing

## Failure modes
- run record exists but trace trail is incomplete
- session and run surfaces disagree on what happened
- cost/telemetry data is present but not obviously attached to the bad run

## Reality note
Use this area as proof of operational truth, not marketing garnish.

## Related pages
- [[How to Audit a Bad Run]]
- [[Workflow---Inspect-a-Run]]
- [[Observability and Governance]]
- [[Debugging MUTX]]
