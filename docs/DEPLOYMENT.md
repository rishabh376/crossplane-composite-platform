# Deployment - crossplane-composite-platform

**Use case:** Platform API for RDS/Redis/S3

## Infra requirements
→ `terraform/INFRA_REQUIREMENTS.md` - CPU/RAM/storage/network/cost breakdown

## GitOps
Flux watches `main`:
```
flux bootstrap github --owner=you --repository=crossplane-composite-platform
```

## Rollback
```
./scripts/rollback.sh
# or
kubectl rollout undo deploy/crossplane-composite-platform -n crossplane-composite-platform
```
Usually < 30sec.

## Cost
Oracle Cloud Always Free - $0/mo
