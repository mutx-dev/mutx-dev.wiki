# Leads, Newsletter, and Contact Flows

The public site has lead capture lanes. They need to stay honest too.

## What this area covers
- contact form handling
- newsletter / waitlist handling
- lead ingestion endpoints
- public-site-to-backend handoff

## What questions this page should answer
- where lead capture truth lives
- whether public forms really land in the backend path claimed
- how marketing/ops drift can break trust quietly

## Main truth locations
- `app/api/contact/route.ts`
- `app/api/newsletter/route.ts`
- `app/api/leads/route.ts`
- `src/api/routes/leads.py`
- docs/api/leads.md

## Operator questions
- is the failure in the form, proxy route, or backend route
- is the newsletter lane live or legacy-shaped
- which endpoint is canonical today versus leftover shape from older flows

## What can drift
- public copy and form labels versus actual backend route behavior
- newsletter/waitlist semantics versus leads/contact semantics
- browser success messaging masking backend failure/fallback behavior

## Failure modes
- form submits but backend path is degraded or fallback-only
- multiple lead lanes exist and people assume they are equivalent
- marketing flow changes faster than backend/operator truth

## Reality note
This is a subtle drift zone because marketing copy, public forms, and backend handling can diverge quietly.

## Related pages
- [[Surface Matrix]]
- [[Webhooks and Integrations]]
- [[Runbook - Dashboard and API Drift]]
