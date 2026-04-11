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

## Reality note
Use this area as proof of operational truth, not marketing garnish.

## Related pages
- [[Observability and Governance]]
- [[Operations and Validation]]
- [[Control Plane API]]
