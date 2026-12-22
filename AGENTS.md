# `mfdeployment` — Agent Guide

## Overview
GitOps Helm chart repository (active branch: `dev`) continuously synced by ArgoCD into k3s (Cluster A / Cluster B). Contains all Kubernetes workload definitions for MyFinance and homelab services.

## Values Hierarchy (Merged by ArgoCD)
Every top-level directory is a standalone Helm chart synced by ArgoCD (`automated: { prune: true, selfHeal: true }`) with 3 layered value files:
1. `values.yaml` — Chart defaults
2. `env/values_<cluster_name>[_<env>].yaml` — Cluster/environment config (`cluster_a` / `cluster_b`; `myfinance` adds `_prod` / `_test`)
3. `versions/versions_<cluster_name>[_<env>].yaml` — Image tags (`myfinance-test` shares `myfinance/versions/versions_test.yaml` updated by Tekton; `myfinance-prod` shares `myfinance/versions/versions_prod.yaml` across Cluster A & B so versions never drift)

## Helm Charts (14)
| Chart | Target Namespace | Contents |
| :--- | :--- | :--- |
| `myfinance/` | `mftest` (`myfinance-test`), `mfprod` (`myfinance-prod`) | `mffrontend`, `mfcomposite`, `mflogstream`, `mfinstruments`, `mftransactions`, `mfmarketdata`, `mfvaluation`, `mfsecuritymetrics`, `mfshell` (4 jobs), `mfmongo` (+ dump), `mfrabbitmq`, `external-secret`, Traefik `IngressRoute` (prod) / `Ingress` (test) |
| `keycloak/` | `keycloak` | Keycloak IAM deployment, PVC, service, external-secret |
| `openbao/` | `openbao` | OpenBao secret store, PVC, RBAC, ingress |
| `external-secrets/` | `external-secrets` | `ClusterSecretStore` (OpenBao), `longhorn-external-secret`, & `tekton-external-secret` (`SONAR_TOKEN` merged into `mfpipeline/tekton-pipeline-secrets`) |
| `metallb/` | `metallb` | `IPAddressPool` & `L2Advertisement` (Cluster A `.30`/`.39`, Cluster B `.40`/`.49`) |
| `minio/` | `minio-system` | MinIO object storage (Longhorn backups), bucket job |
| `backup/` | `default` | Automated backup CronJobs (DB, Kopia + UI, Synology, Google Drive) |
| `monitoring/` | `monitoring` | Mimir, Loki (MinIO S3), Grafana Alloy, `kube-state-metrics`, Node Exporter, Grafana (`monitoring.hfischer.org`, Keycloak OIDC + OpenBao break-glass admin, cross-cluster `mimir-peer`, Unified Alerting: Slack + IONOS SMTP, 5 dashboards incl. DR Standby) |
| `nextcloud/` | `nextcloud` | Nextcloud + `setup-configmap.yaml` (OIDC group folder mapping; mounted via `subPath` — requires pod restart after sync) |
| `immich/` | `immich` | Immich server, ML, Postgres, Redis |
| `paperless/` | `paperless` | Paperless-ngx, Postgres, Redis |
| `vaultwarden/` | `vaultwarden` | Vaultwarden, backup CronJob, NetworkPolicy, ingress |
| `wireguard/` | `wireguard` | WireGuard VPN, NetworkPolicy, ingress |
| `smarthome/` | `smarthome` | Home Assistant (`hostNetwork: true`, `home.hfischer.org`), `matterjs-server` sidecar (`127.0.0.1:5580`, `subPath: matter-server`), PostgreSQL recorder DB, NetworkPolicy, OpenBao `ExternalSecret`, nightly backup CronJob |

## Guardrails
- Always use `--kubeconfig ~/.kube/config-k3s` for read-only `kubectl` checks; never run `kubectl apply` directly.
- Adding a new chart requires registering its ArgoCD `Application` in `../infrastructure/roles/argocd/defaults/main.yml`.

## Validation & Testing
- Currently **no CI/CD pipeline or automated tests** in this repo.
- `helm` is **not installed locally** on the MacBook — run it via Docker on OrbStack (`alpine/helm`) before pushing:
  ```bash
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm lint <chart> \
    -f <chart>/values.yaml -f <chart>/env/values_cluster_a.yaml -f <chart>/versions/versions_cluster_a.yaml
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm template <chart> <chart> \
    -f <chart>/values.yaml -f <chart>/env/values_cluster_a.yaml -f <chart>/versions/versions_cluster_a.yaml > /dev/null
  ```
  (For `myfinance`, use `values_cluster_a_test.yaml` / `versions_cluster_a_test.yaml` or `_prod.yaml`.)

## Specs & Maintenance
- **Living Specifications:** See [specs/README.md](./specs/README.md) ([myfinance-chart.md](./specs/myfinance-chart.md), [secrets-and-backups.md](./specs/secrets-and-backups.md), [homelab-charts.md](./specs/homelab-charts.md), [monitoring.md](./specs/monitoring.md)).
- See `myfinance/README.md` for MyFinance routing and OIDC details. Update `specs/*.md` and this `AGENTS.md` whenever charts, namespaces, or value-layer conventions change.
