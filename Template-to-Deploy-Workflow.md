# Template to Deploy Workflow

This page maps the path from starter template to running deployment.

## Typical flow
1. choose template
2. create/deploy starter assistant or agent
3. verify deployment and runtime state
4. inspect via dashboard, CLI, or API

## What questions this page should answer
- which path takes a user from starter template to durable deploy
- where template truth hands off to deployment truth
- how to verify the first deploy actually happened

## Main truth locations
- template routes
- deploy routes
- dashboard template and deployment pages
- CLI setup and assistant overview flows

## Operator questions
- is the template lane really connected to deploy lifecycle state
- does the browser starter path match the CLI starter path
- where should I inspect if the deploy feels fake or partial

## What can drift
- onboarding copy overselling a starter deploy path
- template names and starter promises changing without matching deploy support
- browser-first flows and CLI-first flows drifting apart

## Failure modes
- template selection works but deploy action is partial
- starter assistant exists conceptually but not as a live deployment
- user reaches a success screen before runtime truth exists

## Why this matters
The fastest path to user value is usually a template-backed deployment. If that path drifts, onboarding collapses.

## Related pages
- [[Templates and Starter Flows]]
- [[Workflow---Deploy-First-Assistant]]
- [[Agents and Deployments]]
- [[Quick Start]]
