# healing-operator-helm

Helm chart for deploying the self-healing operator and its CRD.

## Install
```bash
helm upgrade --install healing-operator ./healing-operator \
  -n healing-system --create-namespace
```

## Notes
- Includes preflight checks for Prometheus/Loki services.
- Configure service names/namespaces through `values.yaml`.
