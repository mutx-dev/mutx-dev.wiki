# Railway Operations

Railway is one of the managed hosting lanes for MUTX.

## Main areas
- Railway CLI setup
- service linking
- env vars
- deploy / logs / verification
- production promotion

## What questions this page should answer
- how to operate MUTX on Railway without guessing
- where Railway-specific truth lives
- how production verification is supposed to work

## Source of truth
- docs/deployment/railway.md
- release and production verification scripts

## What can drift
- domain/env assumptions versus current Railway service setup
- frontend/public API URL assumptions versus private backend routing
- docs saying Railway is the lane while actual deploy scripts/config drift

## Failure modes
- deploy succeeds but public domains still point at stale truth
- env vars differ between expected and actual service layout
- health looks green while readiness or public surface truth is broken

## Anti-pattern
Confusing “deployed” with “publicly coherent”.

## Related pages
- [[Deployment]]
- [[Infrastructure and Helm Operations]]
- [[Release Operator Checklist]]
