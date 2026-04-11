# macOS App Internals

The macOS app is a real operator surface, not just a wrapper screenshot.

## What this area covers
- desktop operator posture
- download and release relationship
- browser/dashboard versus desktop responsibilities
- trust implications of signed/notarized distribution

## Main truth locations
- desktop-related app surfaces
- `app/download/`
- `app/releases/`
- release notes under `docs/releases/`
- desktop helpers in `lib/`

## Why this matters
The desktop lane is a promise surface. If it drifts, people feel it immediately.

## Related pages
- [[Desktop and Downloads]]
- [[Release History]]
- [[Runbook - Release or Download Lane Broken]]
