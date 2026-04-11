# Templates and Starter Flows

Templates are how MUTX turns theory into first deploys.

## What questions this page should answer
- how a user gets from blank state to starter deployment
- which layers own template truth
- how browser and CLI starter flows connect

## What this area covers
- starter assistant paths
- template-backed deploy flows
- browser and CLI paths that create real starter deployments

## Main truth locations
- `src/api/routes/templates.py`
- `app/api/dashboard/templates*`
- `app/dashboard/templates/`
- `app/api/dashboard/templates/[templateId]/deploy/route.ts`
- CLI setup/assistant flows

## Why this matters
If templates are fake, onboarding is fake.

## Source of truth in code
- backend template routes
- dashboard template pages and deploy handlers
- CLI setup / assistant overview / starter flow commands

## What can drift
- template names and starter promises in copy
- browser template UI versus actual backend route support
- starter deploy path versus real deployment lifecycle behavior

## Failure modes
- template list renders but deploy action fails
- setup flow claims a first agent payoff without a durable deploy path
- dashboard starter flow differs from CLI starter flow in capability or truthfulness

## Related pages
- [[Template to Deploy Workflow]]
- [[Workflow---Deploy-First-Assistant]]
- [[Quick Start]]
- [[Agents and Deployments]]
