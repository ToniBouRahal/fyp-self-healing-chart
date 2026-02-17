# healing-operator Helm Chart

Deploys the Kubernetes self-healing operator and installs the `HealingPolicy` CRD.

## Install

```bash
helm upgrade --install healing-operator ./charts/healing-operator -n healing-system --create-namespace
```

The chart performs a preflight check and will fail install/upgrade if these services are missing:
- Prometheus service: `preflight.prometheus.namespace` + `preflight.prometheus.serviceName`
- Loki service: `preflight.loki.namespace` + `preflight.loki.serviceName`

## Key values

- `image.repository`: operator image repository
- `image.tag`: operator image tag
- `operator.prometheusUrl`: Prometheus query endpoint
- `operator.lokiUrl`: Loki query endpoint
- `replicaCount`: deployment replicas
- `preflight.enabled`: enable/disable dependency check for Prometheus/Loki services
- `preflight.prometheus.*`: Prometheus service namespace/name used by preflight
- `preflight.loki.*`: Loki service namespace/name used by preflight

## Example custom install

```bash
helm upgrade --install healing-operator ./charts/healing-operator \
  -n healing-system --create-namespace \
  --set image.repository=healing-operator \
  --set image.tag=0.1.0 \
  --set preflight.prometheus.namespace=monitoring \
  --set preflight.prometheus.serviceName=kube-prometheus-stack-prometheus \
  --set preflight.loki.namespace=monitoring \
  --set preflight.loki.serviceName=loki \
  --set operator.prometheusUrl=http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090 \
  --set operator.lokiUrl=http://loki.monitoring.svc.cluster.local:3100
```
