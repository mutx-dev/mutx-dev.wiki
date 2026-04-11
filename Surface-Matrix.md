# Surface Matrix

Supported surfaces:
- `mutx.dev` - public marketing and release/download narrative
- `mutx.dev/releases` - release summary
- `mutx.dev/download/macos` - signed desktop handoff
- `docs.mutx.dev` - canonical docs
- `/docs` - self-hosted docs alternative
- `app.mutx.dev/dashboard` - supported operator shell

Preview surfaces:
- `pico.mutx.dev` - PicoMUTX beta
- `app.mutx.dev/control/*` - browser control-plane demo

Status definitions:
- Supported = production-hosted, maintained, canonical for its lane
- Preview = real code path, public enough to use, but still shifting and not fully complete

Important truth rules:
- Keep supported vs preview explicit
- Keep demo surfaces out of primary stable claims unless their contracts are real
- Trust code over copy

Source doc:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/surfaces.md
