# Operator Dashboard Map

This page maps the supported operator dashboard lanes.

## What questions this page should answer
- which browser surface is the supported one
- which dashboard sections are stable enough to trust
- where the browser layer gets its truth
- where UI drift tends to happen

## Canonical supported browser surface
- `app.mutx.dev/dashboard`

## Major dashboard areas
- agents
- deployments
- analytics
- observability
- sessions
- templates
- swarm
- webhooks
- API keys
- security
- budgets

## Source of truth in code
- `app/dashboard/`
- `app/api/dashboard/*`
- matching backend routes under `src/api/routes/`

## Operator questions this page answers
- where should I look when the dashboard and backend disagree
- which dashboard sections exist at all
- whether the dashboard is the right lane for this task

## What can drift
- browser UI maturity versus backend contract maturity
- preview routes accidentally presented like stable ones
- dashboard copy outrunning what the underlying route chain can do

## Failure modes
- page exists but backend route is partial
- same-origin proxy preserves behavior differently than docs imply
- preview area leaks into primary stable framing

## Rule
The dashboard is the supported browser lane for stable routes, but it is not proof that every backend capability has a finished UI.

## Related pages
- [[Dashboard Page-by-Page Map]]
- [[Runbook - Dashboard and API Drift]]
- [[Surface Matrix]]
- [[Control Plane API]]
