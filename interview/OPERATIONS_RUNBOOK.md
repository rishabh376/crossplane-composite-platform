# Operations Runbook - crossplane-composite-platform

Platform API for RDS/Redis/S3

**On-call? Read this first.**

## Deploy
```
kubectl apply -k k8s/ -n crossplane-composite-platform
kubectl rollout status deploy/crossplane-composite-platform -n crossplane-composite-platform
```

## Rollback (when things go red)
```
./scripts/rollback.sh
# usually < 30sec
```

## Scale up NOW
```
kubectl scale deploy/crossplane-composite-platform --replicas=10 -n crossplane-composite-platform
```

## Logs
```
kubectl logs -l app=crossplane-composite-platform -n crossplane-composite-platform -f --tail=200
```

## Crashloop?
```
kubectl describe pod -l app=crossplane-composite-platform -n crossplane-composite-platform
kubectl logs <pod> --previous -n crossplane-composite-platform
```
90% of the time: missing env var in ConfigMap.

## Metrics
`curl localhost:8080/metrics` or Grafana dashboard in `monitoring/`

## DR / Failover
See `docs/DISASTER_RECOVERY.md` - RTO 15m

We actually tested this. 11 min.
