# Spec: Homelab Application & Platform Charts

## Scope
Desired-state contracts for `nextcloud`, `immich`, `paperless`, `keycloak`, `vaultwarden`, `wireguard`, `metallb`, `minio`, and `monitoring`.

## Requirements

### REQ-HL-01: Cluster B DR Standby Pattern
- Stateful apps (`nextcloud`, `immich`, `paperless`, `keycloak`, `vaultwarden`, `wireguard`) run `replicaCount: 0` on Cluster B and bind static Longhorn DR PVs (`dr-*` `volumeName`s, except `vaultwarden` which currently omits a `dr-*` `volumeName` override).
- `metallb`, `minio`, and `monitoring` remain active on both clusters.

### REQ-HL-02: Nextcloud OIDC Group Folders & `subPath` Restart Rule (`nextcloud/`)
- Serves `nextcloud.hfischer.org` (HSTS) + Collabora `office.hfischer.org` (`SYS_ADMIN`), with `400Gi` app PVC and `5Gi` Postgres PVC.
- `setup-configmap.yaml` mounts `/docker-entrypoint-hooks.d/before-starting/setup-nextcloud.sh` via `subPath` — **Kubernetes does not hot-reload `subPath` mounts**, so every ConfigMap change requires `kubectl --kubeconfig ~/.kube/config-k3s rollout restart deployment/nextcloud -n nextcloud`.
- Maps Keycloak `home` groups via `sha256("1_0_" + group)` to 6 group folders (`familyshare`, `data`, `backup`, `doerteholgershare`, `jonasshare`, `paulshare`).

### REQ-HL-03: Zero-Trust Network Isolation (`vaultwarden/`, `wireguard/`)
- **`vaultwarden` (`pass.hfischer.org`, `signupsAllowed: false`):** Traefik `ipAllowList` (`192.168.0.0/16`, `10.10.0.0/24` WG VPN, k3s CIDRs) + `NetworkPolicy` (`default-deny-ingress`, allow TCP/80 only from `kube-system` and `app: vaultwarden-backup`). Built-in SQLite backup CronJob (`0 3 * * *`) → Nextcloud `backup/vaultwarden` (keeps 14).
- **`wireguard` (`wg.<ip>.nip.io` LAN-only UI):** Static MetalLB LoadBalancer UDP/51820 (`192.168.100.39` A / `.49` B) + `NetworkPolicy` (`default-deny-ingress`, allow UDP/51820 all & TCP/51821 from `kube-system` only).

### REQ-HL-04: Platform Infrastructure (`metallb/`, `minio/`, `monitoring/`, `keycloak/`, `immich/`, `paperless/`)
- **`metallb`:** Two `IPAddressPool`s (`sync-wave: "1"`): `ingress-pool` (`autoAssign: false`, `.30/32` A / `.40/32` B) and `default-pool` (`autoAssign: true`, `.31-.39` A / `.41-.49` B) + `L2Advertisement`.
- **`minio`:** Distinct per-cluster roles — Cluster A (`1200Gi`) holds `kopia-backups`; Cluster B (`600Gi`) holds `longhorn-backups`. Default bucket init Job (`bucket-job.yaml`) uses `amazon/aws-cli` (`s3api`) with `before-hook-creation,hook-succeeded`.
- **`monitoring`:** See dedicated spec [monitoring.md](./monitoring.md) (Mimir + Loki on MinIO, Grafana Alloy, `kube-state-metrics`, Unified Alerting via Slack + IONOS SMTP, 4 dashboards).
- **`keycloak`:** `keycloak.hfischer.org`, `port_ext: 30124`, internal `keycloak.keycloak:8080`.
- **`immich` (`pics.hfischer.org`, `500Gi` + `10Gi` DB)** and **`paperless` (`dms.hfischer.org`, `5Gi` × 3 PVCs)**: Server + Postgres + Redis.

## Known Gaps
- `vaultwarden/env/values_cluster_b.yaml` sets `replicaCount: 0` without a `dr-*` `volumeName` (vaultwarden relies on SQLite dumps in Nextcloud rather than Longhorn DR).
