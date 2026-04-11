# Architecture Diagrams

## Platform shape

```text
mutx.dev ------------ Next.js public site
app.mutx.dev -------- dashboard + control demo
api.mutx.dev -------- FastAPI control plane
cli/ ---------------- operator workflows
sdk/mutx/ ----------- Python SDK
infrastructure/ ----- Docker / Terraform / Ansible / Helm / monitoring
```

## Surface maturity map

```text
SUPPORTED
- mutx.dev
- docs.mutx.dev
- /docs
- app.mutx.dev/dashboard
- mutx.dev/releases
- mutx.dev/download/macos

PREVIEW
- pico.mutx.dev
- app.mutx.dev/control/*
```

## Contract truth order

```text
1. src/api/main.py + src/api/routes/*
2. docs/api/openapi.json
3. prose docs
4. marketing copy last
```

## Why this page exists
Because people understand systems faster from one brutal diagram than five soft paragraphs.
