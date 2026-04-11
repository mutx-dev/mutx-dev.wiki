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

## Rule
This lane is trust-critical. If anything is fuzzy, tone down the claim before users do it for you.
