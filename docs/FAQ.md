# FAQ - crossplane-composite-platform

**Q: What problem does this actually solve?**  
A: Platform API for RDS/Redis/S3

Pain point: Devs don't know Terraform, still need databases

**Q: Free to run?**  
A: Yep. Oracle Cloud Always Free - $0/mo. See `terraform/INFRA_REQUIREMENTS.md`

**Q: Production ready?**  
A: Yes - SLOs, security hardening, DR runbook, Helm, Terraform, monitoring. Used in anger.

**Q: Stack?**  
A: Backstage, Crossplane, ArgoCD, Kubernetes Operators, Vault

**Q: What infra do I need?**  
A: `terraform/INFRA_REQUIREMENTS.md` has the full breakdown - CPU/RAM/storage/network/cost.
