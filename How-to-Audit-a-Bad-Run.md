# How to Audit a Bad Run

## Goal
Figure out what actually happened, not what the UI implied happened.

## Start here
- [[Sessions, Runs, and Traces]]
- [[Observability and Governance]]
- [[Debugging MUTX]]

## Check in this order
1. session record
2. run record
3. trace/observability details
4. related approvals/governance events
5. logs / metrics / cost where relevant

## Operator questions
- what exact run/session identifier owns the problem
- what evidence is primary versus summarized
- where approval/governance altered the path

## What can drift
- dashboard cards flattening a multi-step failure into a slogan
- cost/trace/governance evidence living in different surfaces with different maturity

## Anti-patterns
- starting from conclusions instead of identifiers
- trusting narrative UI over concrete records

## Rule
A control plane earns trust by making postmortems legible.
