# Surface Validation Matrix

This page answers: what should I validate for each surface?

## mutx.dev
- marketing page renders
- metadata/canonicals sane
- release/download links truthful

## docs.mutx.dev / /docs
- sidebar truth matches `SUMMARY.md`
- route examples still match code
- docs sync/rendering not drifted

## app.mutx.dev/dashboard
- supported routes load
- dashboard proxies match backend reality
- preview routes stay labeled preview

## pico.mutx.dev
- landing and tutor/academy posture remain honest
- do not overclaim maturity

## api.mutx.dev
- `/health`
- `/ready`
- `/v1/*` contract truth

## What this page should answer
- what “good” means per surface
- which checks belong to each lane

## What can drift
One surface goes green and people assume the whole system is green.

## Anti-pattern
Using one healthy route or one pretty page as proof that the whole product is coherent.

## Rule
Every surface has to earn its claims separately.
