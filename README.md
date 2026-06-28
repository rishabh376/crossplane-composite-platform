# crossplane-composite-platform

> Platform API for RDS/Redis/S3

**Domain:** platform | **Complexity:** expert | **Stack:** Backstage, Crossplane, ArgoCD, Kubernetes Operators, Vault

| | |
|---|---|
| Use case | Platform API for RDS/Redis/S3 |
| Pain point | Devs don't know Terraform, still need databases |
| Success metric | Declare `CompositeDatabase`, get real AWS RDS |
| Cost | $0/mo on Oracle Cloud Always Free |

## Why this exists

Devs don't know Terraform, still need databases. Platform API for RDS/Redis/S3

## Quick start

```bash
docker build -t crossplane-composite-platform:local .
docker run -p 8080:8080 crossplane-composite-platform:local
curl http://localhost:8080/healthz
```

## Architecture

```
GitHub CI -> GHCR -> K8s -> Prometheus -> Grafana
     ^                         |
   FluxCD <--------------------+
```

See `docs/ARCHITECTURE.md`

## Infrastructure

Full spec: `terraform/INFRA_REQUIREMENTS.md`

TL;DR: K8s cluster, 2-10 pods HPA, $0 on Oracle Cloud Always Free

## Docs

- `docs/ARCHITECTURE.md` - components, tradeoffs
- `docs/DESIGN_DISCUSSION.md` - how we decided to build this
- `docs/DEPLOYMENT.md` - GitOps, rollback
- `docs/SECURITY.md` - threat model
- `docs/TROUBLESHOOTING.md` - 3am runbook
- `terraform/INFRA_REQUIREMENTS.md` - **infra: CPU/RAM/storage/cost**

Interview prep: `interview/`
