# Dashboard Page-by-Page Map

This page maps the major dashboard areas and their truth sources.

## Major areas
- agents
- deployments
- analytics
- observability
- sessions
- templates
- swarm
- webhooks
- API keys
- budgets
- security

## What questions this page should answer
- where each dashboard area gets its truth
- which backend route family likely backs a page
- where to look first when a page misbehaves

## Main truth locations
- `app/dashboard/`
- `app/api/dashboard/*`
- matching backend route modules under `src/api/routes/`

## What can drift
- page labels and cards versus real route support
- stable/preview lines getting blurred in nav or copy
- dashboard sections existing before their route chain is really mature

## Failure modes
- a page renders but its proxy route is partial
- proxy route exists but semantics differ from direct backend contract
- operators assume page presence equals production readiness

## Rule
A dashboard page is only as real as the route chain behind it.

## Related pages
- [[Operator Dashboard Map]]
- [[Runbook - Dashboard and API Drift]]
- [[Where to Edit What]]
