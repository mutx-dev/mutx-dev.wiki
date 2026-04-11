# Release Operator Checklist

This page is the operator-facing release checklist for shipping MUTX without lying to users.

## Before tagging
- version numbers aligned where needed
- changelog updated
- docs-backed release note page exists
- release/download lane matches the intended version

## Validate
```bash
npm run release:check
npm run build
npm run desktop:release:validate
```

## Publish
- create GitHub release
- attach desktop artifacts and checksums
- keep docs release note aligned
- keep `mutx.dev/releases` aligned
- keep `mutx.dev/download/macos/release-notes` aligned

## Promote
- run the production promotion workflow or equivalent script
- verify `mutx.dev`
- verify `app.mutx.dev/dashboard`
- verify `api.mutx.dev/health`
- verify `api.mutx.dev/ready`

## Operator questions
- do all public-facing release surfaces agree
- are artifacts, docs, and health checks telling one story
- is this release actually ready or just tagged

## What can drift
- GitHub release versus docs-backed release note
- release summary versus actual artifact set
- health green while public release posture remains stale

## Failure modes
- release tagged before the public lane is coherent
- docs and website disagree about the shipped version
- artifacts exist but validation lane was weak or skipped

## Source of truth
- `docs/changelog-status.md`
- `docs/releases/`
- release/download app routes
