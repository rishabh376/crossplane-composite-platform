# Installation - crossplane-composite-platform

You'll need: Docker, kubectl, Helm, Go 1.22+

```bash
git clone <repo>
cd crossplane-composite-platform
go test ./...
docker build -t crossplane-composite-platform:local .
```

Infra prerequisites: see `terraform/INFRA_REQUIREMENTS.md`
