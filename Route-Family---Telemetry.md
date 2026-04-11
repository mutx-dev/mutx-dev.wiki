# Route Family - Telemetry

## What it covers
- telemetry config endpoint
- tracing middleware
- SDK telemetry helpers
- OTLP/exporter behavior

## Main truth locations
- `src/api/routes/telemetry.py`
- `src/api/middleware/tracing.py`
- `sdk/mutx/telemetry.py`

## Why this matters
Telemetry is not decoration. It is how MUTX earns the “control plane” label.
