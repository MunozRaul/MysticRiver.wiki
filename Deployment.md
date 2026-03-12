# Deployment

## Deployment Strategy
Mystic River uses a container-first approach and Kubernetes manifests for environment-specific deployment.

## Current Assets
- `Dockerfile`
- `k8s/base/deployment.yaml`
- `k8s/base/service.yaml`
- `k8s/staging/ingress-staging.yaml`
- `k8s/prod/ingress-prod.yaml`

## Container Build
```bash
docker build -t mysticriver-api .
```

## Kubernetes Notes
- Keep base manifests environment-agnostic.
- Keep staging and production ingress definitions separate.
- Document namespace, secrets, and config assumptions here as they are finalized.

## Operational Readiness Checklist
- Health endpoint reachable
- Logs available for combat/event traceability
- Resource limits and requests defined
- Rollback strategy documented
