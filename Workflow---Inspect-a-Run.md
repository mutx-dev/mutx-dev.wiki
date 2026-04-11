# Workflow - Inspect a Run

## Goal
Understand what an agent actually did.

## Flow
1. [[Sessions, Runs, and Traces]]
2. [[How to Audit a Bad Run]]
3. [[Observability and Governance]]
4. [[Debugging MUTX]]
5. [[Budgets and Usage]] if cost matters

## What questions this workflow should answer
- which session owns the incident
- what run record captures the failure
- whether trace/cost/approval data actually reconciles

## Validation exit
You are done when you can explain the run from session -> run -> trace -> governance/cost, not when you merely found a scary dashboard card.

## What can drift
- summary views versus run-level truth
- governance approval posture versus run UI storytelling
- costs shown in one surface but not tied clearly to the bad run

## Anti-patterns
- starting with generic charts instead of concrete run/session identifiers
- trusting the first UI surface that looks descriptive

## Rule
Start from session and run records, not vibes.
