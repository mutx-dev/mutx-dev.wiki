# Docs Platform Internals

MUTX has both canonical docs content and a self-hosted docs rendering layer.

## What this area covers
- `SUMMARY.md` as sidebar truth
- `README.md` as docs homepage truth
- self-hosted `/docs` rendering
- GitBook sync rules
- docs search and sync helpers

## What questions this page should answer
- where docs navigation truth lives
- how self-hosted docs are wired
- where GitBook is downstream versus canonical
- how docs drift sneaks in

## Main truth locations
- `SUMMARY.md`
- `.gitbook.yaml`
- `lib/docs.ts`
- `lib/docs-sync.ts`
- `app/docs/layout.tsx`
- `app/docs/[[...slug]]/page.tsx`
- `tests/unit/lib_docs.test.ts`

## Operator questions
- is the bug in source content, sidebar truth, render layer, or sync layer
- is GitBook stale or is the repo stale
- which file actually owns this docs change

## What can drift
- sidebar ordering versus actual content routing
- GitBook-rendered docs versus repo-owned truth
- docs search/sync helpers falling behind content reality

## Failure modes
- docs page exists but sidebar/ref route is wrong
- rendered docs hide source drift
- GitBook and self-hosted docs subtly disagree

## Why this matters
Docs drift is one of the easiest ways for MUTX to lie without noticing.

## Rule
GitHub repo truth first. GitBook is downstream.

## Related pages
- [[Runbook - Docs Drift]]
- [[Workflow---Validate-Docs-Truth]]
- [[Where to Edit What]]
