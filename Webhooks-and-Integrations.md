# Webhooks and Integrations

Webhooks are part of the real operator contract in MUTX.

## Core topics
- outbound webhook lifecycle
- API-key backed service integrations
- browser proxy surfaces vs direct API usage
- trustworthiness of webhook delivery and inspection flows

## Source areas
- `src/api/routes/webhooks.py`
- `app/api/webhooks/*`
- dashboard API key and webhook surfaces
- docs/api/webhooks.md

## Operator questions
- is the browser flow equivalent to direct backend behavior here
- where do delivery/test records actually come from
- which integration claims are fully earned versus partially surfaced

## What can drift
- dashboard integration UX overpromising backend completeness
- webhook examples drifting behind current route semantics
- browser success states masking backend delivery weakness

## Failure modes
- webhook looks configured but delivery/test truth is thin
- browser path and direct API path differ subtly
- operators trust integration posture because the UI looks mature

## Operator advice
Treat browser and CLI webhook flows as equivalent only when the current code proves it. The right answer may still be CLI/API-first for some operations.

## Related pages
- [[Route Family - Webhooks and API Keys]]
- [[Leads, Newsletter, and Contact Flows]]
- [[Runbook - Dashboard and API Drift]]
