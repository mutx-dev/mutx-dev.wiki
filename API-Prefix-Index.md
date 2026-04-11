# API Prefix Index

This is the fast map of major API prefix families.

## What this page should answer
- which top-level backend families exist
- where to jump when you know the prefix but not the file

## Core families
- `/v1/auth`
- `/v1/agents`
- `/v1/deployments`
- `/v1/sessions`
- `/v1/runs`
- `/v1/webhooks`
- `/v1/api-keys`
- `/v1/budgets`
- `/v1/swarms`
- `/v1/rag`
- `/v1/telemetry`
- `/v1/pico`

## Where to verify
- `src/api/main.py`
- `src/api/routes/`
- `docs/api/openapi.json`

## What can drift
Prefix lists in docs can survive long after route semantics change underneath them.

## Companion pages
- [[Control Plane API]]
- [[Route Family - Auth]]
- [[Route Family - Agents and Deployments]]
- [[Route Family - Webhooks and API Keys]]
- [[Route Family - Telemetry]]
