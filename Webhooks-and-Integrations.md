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

## Operator advice
Treat browser and CLI webhook flows as equivalent only when the current code proves it. The right answer may still be CLI/API-first for some operations.

## Related pages
- [[Control Plane API]]
- [[CLI and SDK]]
- [[Operations and Validation]]
