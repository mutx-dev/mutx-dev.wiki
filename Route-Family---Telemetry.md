# Route Family - Telemetry

## What it covers
- telemetry config endpoint
- tracing middleware
- SDK telemetry helpers
- OTLP/exporter behavior

## What questions this page should answer
- where telemetry truth lives
- how traces are named and propagated
- how runtime/exporter behavior is decided

## Main truth locations
- `src/api/routes/telemetry.py`
- `src/api/middleware/tracing.py`
- `sdk/mutx/telemetry.py`

## Operator questions
- is telemetry configured or just claimed
- are trace headers propagating end to end
- what exporter/endpoint is the system actually using

## What can drift
- telemetry docs versus actual exporter config
- SDK helpers versus backend route/config behavior
- observability marketing copy versus trace reality

## Failure modes
- spans exist but do not map to operator questions
- route says telemetry is enabled while exporter path is broken
- propagation assumptions break across service boundaries

## Why this matters
Telemetry is not decoration. It is how MUTX earns the “control plane” label.

## Related pages
- [[Observability and Governance]]
- [[Analytics and Observability Surfaces]]
- [[Control Plane API]]
