# Docs Platform Internals

MUTX has both canonical docs content and a self-hosted docs rendering layer.

## What this area covers
- `SUMMARY.md` as sidebar truth
- `README.md` as docs homepage truth
- self-hosted `/docs` rendering
- GitBook sync rules
- docs search and sync helpers

## Main truth locations
- `SUMMARY.md`
- `.gitbook.yaml`
- `lib/docs.ts`
- `lib/docs-sync.ts`
- `app/docs/layout.tsx`
- `app/docs/[[...slug]]/page.tsx`
- `tests/unit/lib_docs.test.ts`

## Why this matters
Docs drift is one of the easiest ways for MUTX to lie without noticing.

## Rule
GitHub repo truth first. GitBook is downstream.

## Related pages
- [[Runbook - Docs Drift]]
- [[Repository Map]]
- [[Contributing and Truth Rules]]
