# Workflow - Deploy First Assistant

## Goal
Get from install to a real first deployment without wandering.

## Flow
1. [[Quick Start]]
2. [[OpenClaw and Local Runtime Lane]]
3. [[Templates and Starter Flows]]
4. [[Template to Deploy Workflow]]
5. [[Agents and Deployments]]
6. [[Sessions, Runs, and Traces]]

## Commands you will probably use
```bash
mutx setup hosted
mutx doctor
mutx assistant overview
mutx runtime inspect openclaw
```

## Validation exit
You are done when there is a real deployment/runtime object to inspect, not when the onboarding copy says “success.”

## What can drift
- onboarding promise versus actual deploy lifecycle
- runtime presence versus last-seen or inferred state
- browser and CLI starter flows diverging

## Anti-patterns
- bouncing between random surfaces before one real deploy exists
- treating a setup wizard completion as proof of a durable runtime

## Rule
One narrow path. One real deployment. No fake progress.
