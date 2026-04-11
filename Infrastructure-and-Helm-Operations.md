# Infrastructure and Helm Operations

This page covers the infra/operator side of MUTX deployment.

## What questions this page should answer
- which infra lane owns what
- how to validate infra changes without pretending app checks are enough
- where Helm, Terraform, Ansible, and monitoring truth lives

## Main infra areas
- Docker Compose
- Terraform
- Ansible
- Helm chart
- monitoring

## Main truth locations
- `infrastructure/`
- `infrastructure/helm/`
- docs/infrastructure.md
- docs/deployment/*

## What can drift
- infra docs versus checked-in configs
- public hosting assumptions versus current deployment reality
- app-level validation being mistaken for infra validation

## Failure modes
- Terraform or Ansible plan differs from prose docs
- Helm values imply deployment readiness the app layer has not validated
- monitoring stack exists but alert routing or scrape assumptions are stale

## Why this matters
Infra claims are easy to overstate. MUTX should only claim what the repo can actually provision and validate.

## Related pages
- [[Deployment]]
- [[Railway Operations]]
- [[Release Operator Checklist]]
- [[Operations and Validation]]
