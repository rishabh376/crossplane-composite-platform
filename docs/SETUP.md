# Setup - crossplane-composite-platform

Platform API for RDS/Redis/S3

1. **Infra first**: `cd terraform && terraform init && terraform apply`
   Full spec in `terraform/INFRA_REQUIREMENTS.md`
2. `kubectl apply -k k8s/ -n crossplane-composite-platform`
3. `kubectl port-forward svc/crossplane-composite-platform 8080:80 -n crossplane-composite-platform`
4. `curl localhost:8080/healthz`

Env vars: `PORT=8080`, `LOG_LEVEL=info`
