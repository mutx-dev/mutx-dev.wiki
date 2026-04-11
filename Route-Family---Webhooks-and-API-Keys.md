# Route Family - Webhooks and API Keys

## What it covers
- API key lifecycle
- webhook lifecycle
- delivery/test flows
- browser proxy and dashboard workflows

## Main truth locations
- `src/api/routes/api_keys.py`
- `src/api/routes/webhooks.py`
- `app/api/webhooks/*`
- dashboard API keys and webhooks pages
- docs/api/webhooks.md
- docs/api/api-keys.md

## Why this matters
Outbound integrations are where trust goes to die if the product overclaims.
