# Subsystem Source Map

This page answers one question fast: where in the code do I verify a subsystem?

## Core mappings
- auth and identity
  - `src/api/auth/`
  - `src/api/security.py`
  - `src/api/routes/auth.py`
  - `app/api/auth/*`
- agents and deployments
  - `src/api/routes/agents.py`
  - `src/api/routes/deployments.py`
  - `app/api/dashboard/agents*`
  - `app/api/dashboard/deployments*`
  - `app/dashboard/agents/`
  - `app/dashboard/deployments/`
- sessions, runs, traces
  - `src/api/routes/sessions.py`
  - `src/api/routes/observability.py`
  - `app/api/dashboard/runs*`
  - `app/api/dashboard/sessions*`
  - `app/dashboard/observability`
- webhooks and api keys
  - `src/api/routes/webhooks.py`
  - `src/api/routes/api_keys.py`
  - `app/api/webhooks/*`
  - `app/dashboard/webhooks/`
  - `app/dashboard/api-keys/`
- RAG and scheduler
  - `src/api/routes/rag.py`
  - `src/api/routes/scheduler.py`
- telemetry
  - `src/api/routes/telemetry.py`
  - `src/api/middleware/tracing.py`
  - `sdk/mutx/telemetry.py`
- PicoMUTX
  - `app/pico/`
  - `components/pico/`
  - `lib/pico/`
- downloads and releases
  - `app/download/`
  - `app/releases/`
  - `docs/releases/`
  - desktop helpers in `lib/`
- docs platform
  - `app/docs/`
  - `lib/docs.ts`
  - `SUMMARY.md`
  - `docs/`

## Rule
When in doubt, verify the subsystem here before repeating a stale claim.
