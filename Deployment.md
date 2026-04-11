# Deployment

MUTX supports several deployment lanes:

- local Docker-backed developer/control-plane setup
- hosted operator setup via CLI
- Terraform + Ansible cloud automation
- Kubernetes via Helm chart
- Railway assets exist for some runtime/deploy workflows

Canonical local developer lane:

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

Infra validation commands:

```bash
make -C infrastructure tf-fmt
make -C infrastructure tf-validate
make -C infrastructure tf-plan-staging
make -C infrastructure ansible-lint
make -C infrastructure monitor-validate
```

Key source docs:
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/quickstart.md
- https://github.com/mutx-dev/mutx-dev/blob/main/docs/deployment/local-developer-bootstrap.md
- https://github.com/mutx-dev/mutx-dev/tree/main/infrastructure
