# Observability and Governance

MUTX is built to make agent operations legible.

## Observability
OpenTelemetry is used across the platform.

Span naming convention:
- `mutx.agent.execute`
- `mutx.agent.initialize`
- `mutx.llm.call`
- `mutx.tool.execution`
- `mutx.session.start`
- `mutx.session.end`

Standard attributes:
- `agent.id`
- `session.id`
- `trace.id`

Relevant code:
- `sdk/mutx/telemetry.py`
- `src/api/middleware/tracing.py`
- `/v1/telemetry/config`

## Governance
Governance is integrated through Faramesh.

Current capabilities include:
- policy enforcement
- approval workflows
- credential brokering
- governance webhooks
- Prometheus metrics export
- SPIFFE/SPIRE workload identity

Reality check:
- governance exists and is useful
- some governance/operator flows remain CLI-first or preview-heavy
- not every governance feature has a full polished dashboard editor yet

## Practical operator use
Use observability/governance to answer:
- what did the agent do
- what session and trace did it happen in
- what approval or denial path existed
- what policy or runtime posture applied

## Source docs
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/surfaces.md
