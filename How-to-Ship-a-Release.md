# How to Ship a Release

This is the narrative companion to the release checklist.

## Core flow
1. align versions and changelog
2. make docs-backed release notes real
3. validate build + release lane
4. publish GitHub release and assets
5. verify mutx.dev / app.mutx.dev / api.mutx.dev truth

## What questions this page should answer
- what release choreography actually matters
- how public truth is proven across surfaces
- where release drift usually enters the system

## Use these pages
- [[Release Operator Checklist]]
- [[Release History]]
- [[Desktop and Downloads]]
- [[Surface Validation Matrix]]

## What can drift
- docs-backed release note versus GitHub release body
- public release summary versus actual artifact set
- current-version claims across website, docs, and app surfaces

## Anti-patterns
- treating tagging as shipping
- validating only one surface instead of the release lane as a system

## Rule
Do not ship a release whose public surfaces disagree about what version exists.
