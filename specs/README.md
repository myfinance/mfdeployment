# `mfdeployment` Living Specifications

Desired-state contracts for all 13 ArgoCD-managed Helm charts (`dev` branch). Validate every change with Dockerized `alpine/helm lint` / `helm template` (see `../AGENTS.md`).

## Spec Index & Verification Matrix

| Spec | Scope | Primary Charts | Verification (via OrbStack Docker) |
| :--- | :--- | :--- | :--- |
| [myfinance-chart.md](./myfinance-chart.md) | MyFinance microservices, Traefik routing, split-horizon OIDC, CronJobs, shared `versions_prod.yaml` | `myfinance/` | `alpine/helm lint myfinance` + `template` (Cluster A/B, prod/test) |
| [secrets-and-backups.md](./secrets-and-backups.md) | OpenBao Raft, External Secrets `ClusterSecretStore`, 5-tier backup CronJobs & RWO colocation | `openbao/`, `external-secrets/`, `backup/` | `alpine/helm lint` + `template` on `openbao`, `external-secrets`, `backup` |
| [homelab-charts.md](./homelab-charts.md) | Nextcloud OIDC `subPath`, Vaultwarden/WireGuard `NetworkPolicy` & `ipAllowList`, MetalLB, MinIO, Immich, Paperless, Keycloak, Monitoring | `nextcloud/`, `vaultwarden/`, `wireguard/`, `metallb/`, `minio/`, `immich/`, `paperless/`, `keycloak/`, `monitoring/` | `alpine/helm lint` + `template` per chart |
