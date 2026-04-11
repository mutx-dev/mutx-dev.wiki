# Workflow - Ship a Release

## Goal
Ship a release without public-surface drift.

## Flow
1. [[Release Operator Checklist]]
2. [[How to Ship a Release]]
3. [[Desktop and Downloads]]
4. [[Surface Validation Matrix]]
5. [[Release History]]

## Commands you will likely need
```bash
npm run release:check
npm run build
npm run desktop:release:validate
```

## Validation exit
You are done when docs, release summary, download lane, GitHub release, and health checks all tell the same story.

## What can drift
- release notes versus public download route
- GitHub release versus docs-backed release narrative
- prod health looking fine while public release posture is stale

## Anti-patterns
- shipping a tag before validating public-facing release surfaces
- assuming “build passed” means the release lane is truthful

## Rule
If the public surfaces disagree, it is not shipped.
