# Route Family - Sessions, Runs, and Traces

## What it covers
- session inventory
- run history
- traces and observability detail
- cost and runtime visibility

## What questions this page should answer
- where run/session truth lives
- how to move from symptom to session to run to trace
- which surfaces expose run visibility today

## Main truth locations
- `src/api/routes/sessions.py`
- `src/api/routes/observability.py`
- `app/api/dashboard/runs*`
- `app/api/dashboard/sessions*`
- dashboard observability pages

## Operator questions
- what exactly happened in this run
- which session owns the incident
- where do costs, traces, and run metadata actually reconcile

## What can drift
- pretty observability UI outrunning actual run/tracing detail
- cost summaries not clearly traceable back to runs
- docs or UI flattening distinctions between sessions and runs

## Failure modes
- session exists but traces are partial or missing
- run cost and trace visibility disagree across surfaces
- operators inspect the wrong abstraction first and miss the real failure path

## Why this matters
This is where MUTX proves it can explain what an agent actually did.

## Related pages
- [[Sessions, Runs, and Traces]]
- [[How to Audit a Bad Run]]
- [[Debugging MUTX]]
