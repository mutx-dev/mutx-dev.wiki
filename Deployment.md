# Deployment

MUTX supports multiple deployment lanes.

## What questions this page should answer
- which deployment path fits this operator
- what commands actually bring the system up
- what infra validation is trusted
- where hosting truth lives in the repo

## Main deployment modes
- hosted operator setup via CLI
- local Docker-backed setup
- Terraform + Ansible cloud automation
- Kubernetes via Helm chart
- supporting infra assets for monitoring and runtime operations

## Canonical developer bootstrap
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e ".[dev]"
npm install
cp .env.example .env
./dev.sh
```

Backend only:
```bash
uvicorn src.api.main:app --reload --port 8000
```

Frontend only:
```bash
npm run dev
```

## Hosted operator path
```bash
brew tap mutx-dev/homebrew-tap && brew install mutx
mutx setup hosted
```

## Local operator path
```bash
mutx setup local
mutx doctor
```

## Source of truth in code and config
- `infrastructure/`
- `infrastructure/helm/`
- `docs/deployment/`
- release/download app routes when deployment posture affects public claims

## Infra validation
```bash
make -C infrastructure tf-fmt
make -C infrastructure tf-validate
make -C infrastructure tf-plan-staging
make -C infrastructure ansible-lint
make -C infrastructure monitor-validate
```

## What can drift
- hosted setup prose versus actual CLI behavior
- local bootstrap docs versus current runtime requirements
- infra docs versus checked-in Terraform/Ansible/Helm config
- public domain assumptions versus Railway or current production reality

## Failure modes
- app boots but DB/readiness is not actually healthy
- docs claim a deploy path that no longer matches scripts/config
- hosted/public surface URLs differ from build-time env assumptions

## Related pages
- [[Infrastructure and Helm Operations]]
- [[Railway Operations]]
- [[Local-Developer-Bootstrap]]
- [[Release Operator Checklist]]

## References
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/quickstart.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/local-developer-bootstrap.md
