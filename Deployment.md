# Deployment

MUTX supports multiple deployment lanes.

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

## Infra validation
```bash
make -C infrastructure tf-fmt
make -C infrastructure tf-validate
make -C infrastructure tf-plan-staging
make -C infrastructure ansible-lint
make -C infrastructure monitor-validate
```

## Deployment truth
Use repo config and infra code as the real source, not marketing copy.

Primary locations:
- `infrastructure/`
- `infrastructure/helm/`
- `docs/deployment/`

References:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/quickstart.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/local-developer-bootstrap.md
