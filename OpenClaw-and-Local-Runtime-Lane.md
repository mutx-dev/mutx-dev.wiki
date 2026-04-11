# OpenClaw and Local Runtime Lane

OpenClaw is the first real runtime provider lane inside MUTX.

## What this area covers
- hosted and local setup that installs or adopts OpenClaw
- runtime tracking under `~/.mutx/providers/openclaw`
- handoff into `openclaw tui` / `openclaw configure`
- local truth versus hosted last-seen runtime state

## What questions this page should answer
- where local runtime truth lives
- how hosted and local setup differ
- how runtime inspection and resync are supposed to behave

## Main truth locations
- CLI setup commands
- runtime inspection/resync flows
- docs/cli.md
- docs/deployment/quickstart.md
- docs/releases/v1.1.md

## Operator questions
- is this a local runtime issue or hosted control-plane visibility issue
- did MUTX adopt/import OpenClaw correctly
- is the runtime state live or just last-seen synced posture

## What can drift
- setup docs versus actual OpenClaw import/install flow
- local runtime truth versus hosted dashboard snapshot
- operator assumptions that hosted surfaces can see everything local in real time

## Failure modes
- runtime exists locally but hosted surface is stale
- import/resync path is unclear or broken
- users confuse OpenClaw runtime ownership with MUTX control-plane ownership

## Why this matters
This is where MUTX stops being abstract and becomes a machine people actually operate.

## Related pages
- [[First Day with MUTX]]
- [[Quick Start]]
- [[Debugging MUTX]]
- [[CLI and SDK]]
