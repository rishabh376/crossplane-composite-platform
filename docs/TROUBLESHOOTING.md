# Troubleshooting - crossplane-composite-platform

**CrashLoopBackOff**  
`kubectl logs deploy/crossplane-composite-platform -n crossplane-composite-platform --previous`  
Usually missing env var. Check the ConfigMap.

**ImagePullBackOff**  
GHCR auth secret expired. `kubectl create secret docker-registry ...`

**500s spiking**  
Check `/metrics`, then Prometheus alerts. Usually downstream timeout.

**Latency p95 high**  
`kubectl get hpa -n crossplane-composite-platform` - is it scaling? Check metrics-server.

**OOMKilled**  
Bump memory limit in `helm/crossplane-composite-platform/values.yaml`. Then find the leak.

**Flux won't sync**  
`flux get kustomizations` - usually git repo URL rotated.
