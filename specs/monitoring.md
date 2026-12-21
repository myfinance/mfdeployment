# Spec: Monitoring, Observability & Alerting (`monitoring/`)

## Scope
Desired-state contract for the `monitoring/` Helm chart deployed by ArgoCD into the `monitoring` namespace on both Cluster A and Cluster B, providing the Grafana LGTM + Alloy observability stack (**Mimir**, **Loki**, **Grafana Alloy**, **`kube-state-metrics`**, **Node Exporter**, and **Grafana** at `https://monitoring.hfischer.org` with Unified Alerting and Cross-Cluster DR Standby Monitoring).

---

## Requirements

### REQ-MON-01: OpenBao Secret Provisioning, Standby Fallback & MinIO Bucket Initialization
- **Given** MinIO (`minio.minio-system.svc.cluster.local:9000`) is running on both clusters and OpenBao (`ClusterSecretStore: openbao-backend`) is active on Cluster A (and in `replicaCount: 0` standby on Cluster B),
- **When** ArgoCD syncs the `monitoring` chart,
- **Then**:
  1. **Cluster A (`externalSecret.minioEnabled: true`, `alertingEnabled: true`, `grafanaAuthEnabled: true`):** `ExternalSecret`s (`sync-wave: "-1"`) create `monitoring-minio-creds` from OpenBao `storage/minio` (`MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`), `monitoring-alerting-creds` from OpenBao `apps/monitoring` (`SLACK_WEBHOOK_URL`, `SMTP_USER`, `SMTP_PASSWORD`, `ALERT_EMAIL_TO`), and `monitoring-grafana-creds` from OpenBao `apps/monitoring` (`GRAFANA_ADMIN_PASSWORD`, `GRAFANA_OAUTH_CLIENT_SECRET`).
  2. **Cluster B Standby (`externalSecret.minioEnabled: false`, `alertingEnabled: false`, `grafanaAuthEnabled: false`, `grafana.oauth.enabled: false`, `grafana.alerting.enabled: false`):** Renders a local Kubernetes `Secret` `monitoring-minio-creds` matching Cluster B's local MinIO (`longhorn`) and disables alerting provisioning and OpenBao-backed Grafana OIDC/admin password sync while OpenBao is at `replicaCount: 0` so ArgoCD syncs `monitoring` cleanly (`Healthy`) 24/7. During failover, `dr_switch.sh failover` toggles `alertingEnabled: true`, `grafanaAuthEnabled: true`, `grafana.oauth.enabled: true`, and `grafana.alerting.enabled: true` once OpenBao is active on Cluster B (and reverts them on failback).
  3. The `monitoring-minio-buckets` Job (`sync-wave: "0"`, `amazon/aws-cli`) idempotently ensures the 5 S3 buckets exist in MinIO (`mimir-blocks`, `mimir-ruler`, `mimir-alertmanager`, `loki-chunks`, `loki-ruler`) before Mimir and Loki start (`sync-wave: "1"`).

### REQ-MON-02: Metrics & Log Storage (Mimir & Loki on MinIO)
- **Given** Mimir replaces the legacy standalone Prometheus deployment,
- **When** telemetry is ingested,
- **Then**:
  1. **Mimir** runs as a SingleBinary `StatefulSet` (`multitenancy_enabled: false`, port `9009`, non-root UID `10001`) storing TSDB blocks in MinIO (`mimir-blocks`) with a `5Gi` `longhorn-ssd` PVC mounted at `/data` and `30d` retention, plus an internal LAN-restricted HTTP `Ingress` (`mimir.<master_ip>.nip.io` with `internal-only-allowlist`) for cross-cluster DR readiness queries.
  2. **Loki** runs as a SingleBinary `StatefulSet` (`auth_enabled: false`, port `3100`) storing TSDB v13 chunks/indices in MinIO (`loki-chunks`) with a `5Gi` `longhorn-ssd` PVC and `720h` (30d) retention.
  3. Both workloads define `resources.requests` and `resources.limits` sized for Raspberry Pi 5 (16 GB) nodes (`mimir`: `384Mi`–`1536Mi`; `loki`: `192Mi`–`640Mi`).

### REQ-MON-03: Telemetry Collection (Grafana Alloy & `kube-state-metrics`)
- **Given** cluster nodes and workloads are running across all 4 Raspberry Pi nodes,
- **When** `alloy-cluster` (1-replica `Deployment`), `alloy-logs` (`DaemonSet`), `node-exporter` (`DaemonSet`), and `kube-state-metrics` (`Deployment`) are running,
- **Then**:
  1. `alloy-cluster` scrapes `node-exporter`, `kube-state-metrics`, `kubelet` (`/metrics` for `kubelet_volume_stats_*`), `cAdvisor` (`/metrics/cadvisor`), and `longhorn-backend`, forwarding metrics to the local Mimir via `prometheus.remote_write`.
  2. `alloy-logs` tails container logs local to its `NODE_NAME` and pushes them to the local Loki.

### REQ-MON-04: `monitoring.hfischer.org` Routing, Keycloak OIDC, Cross-Cluster Datasource & Unified Alerting
- **Given** Grafana (`strategy: Recreate` for Longhorn RWO `grafana-pvc`) is exposed via HTTPS `IngressRoute` `grafana-secure` (`monitoring.hfischer.org`, Let's Encrypt `certResolver: default`, `internal-only-allowlist` permitting LAN `192.168.100.0/24` + WireGuard VPN `10.10.0.0/24` + k3s CIDRs) as well as HTTP `grafana.<master_ip>.nip.io`,
- **When** Sophos DNS points `monitoring.hfischer.org` to `active_ingress_ip` (`.30` Cluster A normal / `.40` Cluster B failover),
- **Then**:
  1. **Authentication:** Grafana uses Keycloak Generic OAuth (`realm: home`, `client_id: grafana`, PKCE + refresh tokens, `GF_SERVER_ROOT_URL=https://monitoring.hfischer.org` when enabled) mapping `familyadmin` → `GrafanaAdmin` and all other authenticated users → `Viewer` (`allowAssignGrafanaAdmin: true`, `allowSignUp: true`, `autoLogin: false`). The local `admin` login form remains enabled (`GF_AUTH_DISABLE_LOGIN_FORM=false`) as a break-glass fallback with its password sourced from OpenBao (`monitoring-grafana-creds/GRAFANA_ADMIN_PASSWORD`) — no plaintext password is stored in Git.
  2. Grafana is provisioned with three datasources: `Mimir` (`uid: mimir`, default — active cluster metrics), `Fallback Cluster (Mimir)` (`uid: mimir-peer` — peer cluster metrics via `http://mimir.<peerMasterIp>.nip.io/prometheus`, resolved locally via `hostAliases` to `<peerIngressIp>` with zero external DNS dependency), and `Loki` (`uid: Loki` — active cluster logs).
  3. **Critical alerts** route to **both Slack and Email** (`slack-and-email`):
     - `Backup or Batch Job Failed`: `(kube_job_status_failed > 0) and on(namespace, job_name) ((time() - kube_job_status_start_time) < 86400)` for `1m`
     - `Longhorn Recurring Backup Failed`: Loki `sum by (pod) (count_over_time({namespace="longhorn-system"} |= "Failed to run volume job" [15m])) > 0` for `1m`
     - `PVC Disk Space Exhaustion (< 15% free)`: `100 * (kubelet_volume_stats_available_bytes / kubelet_volume_stats_capacity_bytes) < 15` for `5m`
     - `Fallback Cluster B DR Standby Not Ready` (`drStandbyAlertEnabled: true` on Cluster A): queries `mimir-peer` (`noDataState: Alerting`, `execErrState: Alerting`, `for: 5m`) verifying all `16` `dr-*` Standby volumes on Cluster B are `healthy`, `minio-system` is Ready, and all 3 Longhorn worker nodes on Cluster B are Ready.
     - `Longhorn DR Backup Missing or Stale (>30h)` (`drStandbyAlertEnabled: true` on Cluster A): alerts (`for: 5m`) if any of the `16` critical primary PVCs has `time() - longhorn_volume_last_backup_at > 108000`.
  4. **Warning alerts** route to **Slack** (`slack-primary`): `Container OOMKilled`, `Pod CrashLoopBackOff`, `Pod Stuck Not Ready`, and `MyFinance Prod Log Error Spike`.

### REQ-MON-05: Provisioned Dashboards (5)
- **Given** Grafana mounts ConfigMap `grafana-dashboards` at `/var/lib/grafana/dashboards`,
- **When** a user opens Grafana folder `Homelab` at `https://monitoring.hfischer.org`,
- **Then** 5 valid JSON dashboards are provisioned (the first 4 always showing purely the active cluster's telemetry, and the 5th showing cross-cluster DR readiness):
  1. `node-metrics.json` — **Raspberry Pi Cluster Monitoring**
  2. `apps-resources.json` — **Apps CPU & RAM Consumption**
  3. `k8s-health.json` — **Kubernetes Health, Jobs & PVCs**
  4. `myfinance-logs.json` — **MyFinance Logs & Errors**
  5. `dr-standby-status.json` — **Disaster Recovery & Longhorn Standby Status** (`READY TO SWITCH` / `NOT READY` banner, healthy/faulted `dr-*` volume counts, fallback MinIO & node health, stale backup counter, side-by-side Fallback `dr-*` Standby Volume table and Active 16-PVC Backup table, plus NVMe storage usage gauges on both clusters).

### REQ-MON-06: Dual-Cluster Parity
- `monitoring/` remains active on both Cluster A (`192.168.100.81`) and Cluster B (`192.168.100.85`) with ARM64-compatible image tags pinned in `versions/versions_cluster_a.yaml` and `versions/versions_cluster_b.yaml`.

---

## Verification
- **Helm Lint & Render (OrbStack Docker):**
  ```bash
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm lint monitoring \
    -f monitoring/values.yaml -f monitoring/env/values_cluster_a.yaml -f monitoring/versions/versions_cluster_a.yaml
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm lint monitoring \
    -f monitoring/values.yaml -f monitoring/env/values_cluster_b.yaml -f monitoring/versions/versions_cluster_b.yaml
  ```
- **Dashboard JSON Syntax Check:** Render `templates/monitoring_grafana_dashboards.yaml` and validate all 5 `.json` payloads with Python `json.loads`.
