# Observability and Governance

MUTX is built to make agent operations legible.

## What questions this page should answer
- how MUTX proves what happened
- where telemetry truth lives
- what governance actually does today
- where CLI/dashboard/operator flows still differ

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

## Practical operator use
Use observability/governance to answer:
- what did the agent do
- what session and trace did it happen in
- what approval or denial path existed
- what policy or runtime posture applied

## Source of truth in code
- `src/api/routes/telemetry.py`
- `src/api/middleware/tracing.py`
- `sdk/mutx/telemetry.py`
- governance CLI commands and policy packs
- docs/governance.md

## What can drift
- dashboard storytelling outrunning telemetry/governance reality
- policy examples in docs diverging from shipped packs
- operator assumptions that browser flows cover every governance operation

## Failure modes
- metrics exist but do not answer the operator question that matters
- approval path exists but is only clearly usable in CLI/TUI
- governance prose sounds broader than the real implemented path

## Reality check
- governance exists and is useful
- some governance/operator flows remain CLI-first or preview-heavy
- not every governance feature has a full polished dashboard editor yet

## Related pages
- [[Governance Policy Examples]]
- [[Approvals and Governance Workflows]]
- [[How to Audit a Bad Run]]
- [[Debugging MUTX]]
