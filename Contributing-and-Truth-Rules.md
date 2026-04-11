# Contributing and Truth Rules

MUTX has one rule above all others:
- trust source code and config over stale docs

When docs and implementation disagree:
- check `src/api/main.py`
- check `src/api/routes/`
- check `app/api/`
- check `app/`
- check `docs/api/openapi.json`

Contribution rules that matter:
- make minimal, targeted changes
- do not do repo-wide cleanup unless asked
- preserve local file style where possible
- keep dashboard, API, CLI, SDK, and docs aligned
- update docs when behavior changes
- keep supported vs preview surfaces explicit

Validation before claiming success:
- run repo-native tests/builds
- verify route or metadata reality in code
- do not let docs outrun implementation

Canonical contributor note:
- https://github.com/mutx-dev/mutx-dev/blob/main/AGENTS.md
