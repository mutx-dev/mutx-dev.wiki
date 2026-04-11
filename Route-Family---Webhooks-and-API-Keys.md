# Route Family - Webhooks and API Keys

## What it covers
- API key lifecycle
- webhook lifecycle
- delivery/test flows
- browser proxy and dashboard workflows

## What questions this page should answer
- where integration truth lives
- how browser and backend webhook flows relate
- where API key trust boundaries exist

## Main truth locations
- `src/api/routes/api_keys.py`
- `src/api/routes/webhooks.py`
- `app/api/webhooks/*`
- dashboard API keys and webhooks pages
- docs/api/webhooks.md
- docs/api/api-keys.md

## Operator questions
- does the webhook flow really work or just render nicely
- does API key lifecycle reflect backend truth
- is the browser path equivalent to direct API usage here

## What can drift
- dashboard webhook affordances outrunning backend delivery/test semantics
- docs describing older API key flows
- integration promises that ignore partial browser support

## Failure modes
- delivery pages look complete but backend data is thin
- rotate/delete semantics differ across surfaces
- outbound integration trust breaks because examples are stale

## Why this matters
Outbound integrations are where trust goes to die if the product overclaims.

## Related pages
- [[Webhooks and Integrations]]
- [[Leads, Newsletter, and Contact Flows]]
- [[Runbook - Dashboard and API Drift]]
