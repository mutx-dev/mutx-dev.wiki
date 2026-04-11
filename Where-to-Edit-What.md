# Where to Edit What

This page answers the practical contributor question: where should a change actually go?

## If it is backend contract behavior
- `src/api/`

## If it is browser-facing proxy behavior
- `app/api/`

## If it is public site or dashboard UI
- `app/`
- `components/`
- `lib/`

## If it is CLI or TUI behavior
- `cli/`

## If it is SDK behavior
- `sdk/mutx/`

## If it is deploy/runtime substrate
- `infrastructure/`

## If it is docs navigation or rendering
- `SUMMARY.md`
- `docs/`
- `lib/docs.ts`
- `app/docs/`

## Rule
Put behavior where the real owner of that surface lives. Do not patch symptoms in the wrong layer.
