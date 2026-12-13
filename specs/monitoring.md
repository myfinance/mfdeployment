# Spec: Monitoring, Observability & Alerting (`monitoring/`)

## Scope
Desired-state contract for the `monitoring/` Helm chart deployed by ArgoCD into the `monitoring` namespace on both Cluster A and Cluster B, providing the Grafana LGTM + Alloy observability stack (**Mimir**, **Loki**, **Grafana Alloy**, **`kube-state-metrics`**, **Node Exporter**, and **Grafana** with Unified Alerting).

---

## Requirements

### REQ-MON-01: OpenBao Secret Provisioning & MinIO Bucket Initialization
- **Given** OpenBao (`ClusterSecretStore: openbao-backend`) and MinIO (`minio.minio-system.svc.cluster.local:9000`) are running in the cluster,
- **When** ArgoCD syncs the `monitoring` chart,
- **Then**:
  1. `ExternalSecret`s (`sync-wave: "-1"`) create `monitoring-minio-creds` from OpenBao `storage/minio` (`MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`) and `monitoring-alerting-creds` from OpenBao `apps/monitoring` (`SLACK_WEBHOOK_URL`, `SMTP_USER`, `SMTP_PASSWORD`, `ALERT_EMAIL_TO`).
  2. The `monitoring-minio-buckets` Job (`sync-wave: "0"`, `amazon/aws-cli`) idempotently ensures the 5 S3 buckets exist in MinIO (`mimir-blocks`, `mimir-ruler`, `mimir-alertmanager`, `loki-chunks`, `loki-ruler`) before Mimir and Loki start (`sync-wave: "1"`).
  3. No S3, Slack, or SMTP credentials are hardcoded in Git or ConfigMaps.

### REQ-MON-02: Metrics & Log Storage (Mimir & Loki on MinIO)
- **Given** Mimir replaces the legacy standalone Prometheus deployment,
- **When** telemetry is ingested,
- **Then**:
  1. **Mimir** runs as a SingleBinary `StatefulSet` (`multitenancy_enabled: false`, port `9009`, non-root UID `10001`) storing TSDB blocks in MinIO (`mimir-blocks`) with a `5Gi` `longhorn-ssd` PVC mounted at `/data` (including `activity_tracker.filepath`, `alertmanager.data_dir`, and `ruler.rule_path`) and `30d` retention (`compactor_blocks_retention_period`).
  2. **Loki** runs as a SingleBinary `StatefulSet` (`auth_enabled: false`, port `3100`) storing TSDB v13 chunks/indices in MinIO (`loki-chunks`) with a `5Gi` `longhorn-ssd` PVC and `720h` (30d) retention.
  3. Both workloads define `resources.requests` and `resources.limits` sized for Raspberry Pi 5 (16 GB) nodes (`mimir`: `384Mi`–`1536Mi`; `loki`: `192Mi`–`640Mi`).

### REQ-MON-03: Telemetry Collection (Grafana Alloy & `kube-state-metrics`)
- **Given** cluster nodes and workloads are running across all 4 Raspberry Pi nodes,
- **When** `alloy-cluster` (1-replica `Deployment`), `alloy-logs` (`DaemonSet`), `node-exporter` (`DaemonSet`), and `kube-state-metrics` (`Deployment`) are running,
- **Then**:
  1. `alloy-cluster` scrapes `node-exporter`, `kube-state-metrics`, `kubelet` (`/metrics` for `kubelet_volume_stats_*` PVC capacity/free space), `cAdvisor` (`/metrics/cadvisor` for per-app/pod CPU & RAM), and `longhorn-backend`, forwarding metrics to Mimir via `prometheus.remote_write` without duplicate scrapes.
  2. `alloy-logs` discovers pods local to its `NODE_NAME` (`spec.nodeName`), tails container logs via `loki.source.kubernetes` labeled with `namespace`, `pod`, `container`, `node`, and `app`, and pushes them to Loki.

### REQ-MON-04: Grafana Unified Alerting & Dual-Channel Routing (Slack + IONOS SMTP)
- **Given** Grafana (`grafana.<master_ip>.nip.io`, `512Mi` memory limit) deletes any stale `Prometheus` datasource (`deleteDatasources`) and is provisioned with Mimir (`uid: mimir`, default) and Loki (`uid: Loki`) datasources,
- **When** alert rules in folder `Homelab Alerts` evaluate every `1m`,
- **Then**:
  1. Grafana configures IONOS SMTP (`smtp.ionos.de:587`, `MandatoryStartTLS`, basic auth from `monitoring-alerting-creds`) and Slack Webhook (`SLACK_WEBHOOK_URL`).
  2. **Critical alerts** route to **both Slack and Email** (`slack-and-email`):
     - `Backup or Batch Job Failed`: `(kube_job_status_failed > 0) and on(namespace, job_name) ((time() - kube_job_status_start_time) < 86400)` for `1m` (scoped to failures within the last 24h so old `failedJobsHistoryLimit` objects do not alert indefinitely)
     - `Longhorn Recurring Backup Failed`: Loki `sum by (pod) (count_over_time({namespace="longhorn-system"} |= "Failed to run volume job" [15m])) > 0` for `1m` (catches silent exit-0 Longhorn backup target errors)
     - `PVC Disk Space Exhaustion (< 15% free)`: `100 * (kubelet_volume_stats_available_bytes / kubelet_volume_stats_capacity_bytes) < 15` for `5m`
  3. **Warning alerts** route to **Slack** (`slack-primary`):
     - `Container OOMKilled`: `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1` for `1m`
     - `Pod CrashLoopBackOff`: `kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} == 1` for `2m`
     - `Pod Stuck Not Ready`: `kube_pod_status_ready{condition="false"} == 1` (excluding `Succeeded` and `Failed` Job/Tekton pods) for `5m`
     - `MyFinance Prod Log Error Spike`: Loki `sum by (app) (count_over_time({namespace="mfprod"} |= "ERROR" [5m])) > 5` for `1m`

### REQ-MON-05: Provisioned Dashboards
- **Given** Grafana mounts ConfigMap `grafana-dashboards` at `/var/lib/grafana/dashboards`,
- **When** a user opens Grafana folder `Homelab`,
- **Then** 4 valid JSON dashboards are provisioned:
  1. `node-metrics.json` — **Raspberry Pi Cluster Monitoring** (CPU %, RAM %, Disk %, Network Rx/Tx, Pi CPU Temperature °C).
  2. `apps-resources.json` — **Apps CPU & RAM Consumption** (sortable live table of all apps/pods with RAM Used, CPU mCores, RAM Limit + namespace & top-15 RAM trends).
  3. `k8s-health.json` — **Kubernetes Health, Jobs & PVCs** (Failed Jobs, OOMKilled, CrashLoopBackOff, NotReady stats, PVC usage % bar gauge, unhealthy pods table, unified **CronJobs — Last Run & Status** table with formatted `Last Run` / `Last Success` timestamps and color-coded status, plus **Failed Jobs (Last 24h)** table).
  4. `myfinance-logs.json` — **MyFinance Logs & Errors** (ERROR/WARN rates per MyFinance service + live filterable error/exception stream for `mfprod` and `mftest`).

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
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm template monitoring monitoring \
    -f monitoring/values.yaml -f monitoring/env/values_cluster_a.yaml -f monitoring/versions/versions_cluster_a.yaml > /dev/null
  ```
- **Dashboard JSON Syntax Check:** Render `templates/monitoring_grafana_dashboards.yaml` and validate all 4 `.json` payloads with Python `json.loads`.
- **Live Cluster Verification (post-ArgoCD sync):**
  - `kubectl --kubeconfig ~/.kube/config-k3s get pods,externalsecret -n monitoring` (all Ready / SecretSynced).
  - Trigger **Test** on `slack-primary` and `email-backup` in Grafana → Alerting → Contact points.

---

## Known Gaps / Planned Next Phases
- **Phase 2 (Network & Platform Observability):** Sophos XG Syslog → Alloy → Loki (`stage.logfmt`), SNMP exporter for Sophos XG / Synology NAS / Aruba 1930 switch, OpenBao sealed-status alert, ArgoCD sync health, and Blackbox Exporter SSL/HTTP checks for `*.hfischer.org`.
- **Phase 3 (Tracing & Profiling):** Grafana Tempo (SingleBinary + MinIO) with OpenTelemetry Java Agent on MyFinance services, and optional Grafana Pyroscope.
