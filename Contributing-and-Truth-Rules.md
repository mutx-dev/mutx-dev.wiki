# Contributing and Truth Rules

## Non-negotiable rule
Trust source code and config over stale docs.

## When docs and implementation disagree
Check in this order:
- `src/api/main.py`
- `src/api/routes/`
- `app/api/`
- `app/`
- `docs/api/openapi.json`

## Contribution discipline
- make minimal targeted changes
- do not do repo-wide cleanup unless asked
- preserve local file style where possible
- update docs when behavior changes
- keep supported vs preview explicit
- keep dashboard, API, CLI, SDK, and docs aligned

## Claim discipline
Do not say something is shipped because the UI exists.
Verify:
- route behavior
- auth behavior
- test coverage where relevant
- whether the surface is actually supported or still preview

## Best grounding doc
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
