# Runbook - Release or Download Lane Broken

## Symptoms
- bad release link
- wrong version on public page
- missing checksum or notarization claim drift
- release summary and artifact reality disagree

## Check in this order
1. `app/releases/`
2. `app/download/`
3. desktop helpers in `lib/`
4. release docs in `docs/releases/`
5. public copy last

## Commands
```bash
npm run build
pytest tests/unit/desktopRelease.test.ts -q
```

## Operator questions
- does the public site match the actual shipped artifact set
- do release docs, release page, and download page agree
- is the desktop trust surface still earned

## Common failure modes
- docs-backed release note and public release summary disagree
- download route points to stale artifact/version
- checksum/signature/notarization claims get ahead of actual validation

## Rule
This lane is trust-critical. If anything is fuzzy, tone down the claim before users do it for you.

## Related pages
- [[Release Operator Checklist]]
- [[Desktop and Downloads]]
- [[Release History]]
