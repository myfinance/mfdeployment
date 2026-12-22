# Spec: Homelab Application & Platform Charts

## Scope
Desired-state contracts for `nextcloud`, `immich`, `paperless`, `keycloak`, `vaultwarden`, `wireguard`, `smarthome`, `metallb`, `minio`, and `monitoring`.

## Requirements

### REQ-HL-01: Cluster B DR Standby Pattern
- Stateful apps (`nextcloud`, `immich`, `paperless`, `keycloak`, `vaultwarden`, `wireguard`, `smarthome`) run `replicaCount: 0` on Cluster B and bind static Longhorn DR PVs (`dr-*` `volumeName`s).
- `metallb`, `minio`, and `monitoring` remain active on both clusters.

### REQ-HL-02: Nextcloud OIDC Group Folders & `subPath` Restart Rule (`nextcloud/`)
- Serves `nextcloud.hfischer.org` (HSTS) + Collabora `office.hfischer.org` (`SYS_ADMIN`), with `400Gi` app PVC and `5Gi` Postgres PVC.
- `setup-configmap.yaml` mounts `/docker-entrypoint-hooks.d/before-starting/setup-nextcloud.sh` via `subPath` — **Kubernetes does not hot-reload `subPath` mounts**, so every ConfigMap change requires `kubectl --kubeconfig ~/.kube/config-k3s rollout restart deployment/nextcloud -n nextcloud`.
- Maps Keycloak `home` groups via `sha256("1_0_" + group)` to 6 group folders (`familyshare`, `data`, `backup`, `doerteholgershare`, `jonasshare`, `paulshare`).

### REQ-HL-03: Zero-Trust Network Isolation (`vaultwarden/`, `wireguard/`)
- **`vaultwarden` (`pass.hfischer.org` HTTPS via Traefik `certResolver: default` + `pass.<ip>.nip.io` HTTP, `5Gi` `longhorn-ssd`):**
  - Hardened env (`SIGNUPS_ALLOWED=false`, `INVITATIONS_ALLOWED=true`, `SHOW_PASSWORD_HINT=false`, `ROCKET_PORT=80`, `IP_HEADER=X-Forwarded-For`) with OpenBao `ExternalSecret` (`apps/vaultwarden` → `ADMIN_TOKEN`, `SMTP_PASSWORD`, `NC_PASSWORD`).
  - Traefik `Middleware` `internal-only-allowlist` (`192.168.100.0/24` trusted LAN VLAN 1, `10.10.0.0/24` WG VPN, `10.42.0.0/16` & `10.43.0.0/16` k3s CIDRs, loopback, local IPv6 — excludes `VLAN 40` IoT & `VLAN 50` Guest) + `NetworkPolicy` (`default-deny-ingress` and `allow-traefik-and-backup` permitting TCP/80 only from `namespaceSelector: kube-system` and `podSelector: app=vaultwarden-backup`).
  - Nightly `vaultwarden-backup` CronJob (`0 3 * * *`, `Forbid`, `podAffinity` to `app: vaultwarden`, read-only PVC mount): online `sqlite3 "file:/data/db.sqlite3?mode=ro" ".backup ..."` + `gzip` → Nextcloud WebDAV `backup/vaultwarden` (retains 14; disabled on Cluster B).
- **`wireguard` (`ghcr.io/wg-easy/wg-easy:14`, `vpn.hfischer.org:51820`, `1Gi` `longhorn-ssd`):**
  - Static MetalLB LoadBalancer UDP/51820 (`192.168.100.39` A / `.49` B), OpenBao `ExternalSecret` (`apps/wireguard` → `PASSWORD_HASH`), split-tunnel `WG_ALLOWED_IPS: "192.168.100.0/24, 10.10.0.0/24"`, DNS `192.168.100.1`, keepalive `25s`, MTU `1420` (for iOS/macOS On-Demand VPN).
  - In-pod `iptables-nft` `WG_POST_UP` micro-segmentation (`FORWARD` chain on `wg0`): NAT-masquerades `10.10.0.0/24` and strictly restricts VPN clients to DNS (`192.168.100.1:53` TCP/UDP), Traefik HTTPS (`.30:443` A / `.40:443` B), and Minecraft (`.33:25565` on A), dropping all other LAN traffic (`-i wg0 -j DROP`).
  - Admin Web UI (`TCP 51821`, `wg.<ip>.nip.io`) is restricted to LAN only (`internal-only-allowlist` excludes `10.10.0.0/24` VPN) + `NetworkPolicy` (`default-deny-ingress` and `allow-wireguard-and-traefik` permitting UDP/51820 and TCP/51821 from `kube-system` only).

### REQ-HL-04: Platform Infrastructure (`metallb/`, `minio/`, `monitoring/`, `keycloak/`, `immich/`, `paperless/`)
- **`metallb`:** Two `IPAddressPool`s (`sync-wave: "1"`): `ingress-pool` (`autoAssign: false`, `.30/32` A / `.40/32` B) and `default-pool` (`autoAssign: true`, `.31-.39` A / `.41-.49` B) + `L2Advertisement`.
- **`minio`:** Uses community drop-in image `pgsty/silo` (`quay.io/minio/minio` revoked public pulls). Distinct per-cluster roles — Cluster A (`1200Gi`) holds `kopia-backups` + Mimir/Loki buckets; Cluster B (`600Gi`) holds `longhorn-backups`. Default bucket init Job (`bucket-job.yaml`) uses `amazon/aws-cli` (`s3api`) with `before-hook-creation,hook-succeeded`.
- **`monitoring`:** See dedicated spec [monitoring.md](./monitoring.md) (Mimir + Loki on MinIO, Grafana Alloy, `kube-state-metrics`, Unified Alerting via Slack + IONOS SMTP, 4 dashboards).
- **`keycloak`:** `keycloak.hfischer.org`, `port_ext: 30124`, internal `keycloak.keycloak:8080`.
- **`immich` (`pics.hfischer.org`, `500Gi` + `10Gi` DB)** and **`paperless` (`dms.hfischer.org`, `5Gi` × 3 PVCs)**: Server + Postgres + Redis.

### REQ-HL-05: Smart Home (`smarthome/`)
- **`home-assistant` (`home.hfischer.org` HTTPS via Traefik `certResolver: default` + `home.<ip>.nip.io` HTTP, `5Gi` `longhorn-ssd` `/config`):**
  - Runs with `hostNetwork: true` and `dnsPolicy: ClusterFirstWithHostNet` on `VLAN 1` for native Layer-2 mDNS/Bonjour discovery (HomeKit Bridge for the 4 HomePod minis and EG Apple TV) and Matter-over-Thread ULA IPv6 reachability (`fd83:...` / `fd92:...`).
  - Runs a `matter-server` sidecar (`ghcr.io/matter-js/matterjs-server:stable`, `runAsNonRoot: true`, `UID/GID 1000`, `allowPrivilegeEscalation: false`) sharing `hostNetwork: true` with `--storage-path /data --primary-interface eth0 --listen-address 127.0.0.1 --port 5580` and loopback-only `tcpSocket` probes (`host: "127.0.0.1"`). Persists Matter fabric keys and node state on `smarthome-config-pvc` via `subPath: matter-server` (initialized as `1000:1000`, mode `0750` by `init-config`), automatically included in `smarthome-backup` and `dr-smarthome-config-pvc`.
  - `init-config` `initContainer` installs pinned `christiaangoossens/hass-oidc-auth` (`v1.4.0`) into `/config/custom_components/auth_oidc/`, declaratively renders `/config/configuration.yaml` (Traefik `trusted_proxies`, `recorder.db_url: !env_var RECORDER_DB_URL`, `auth_oidc` pointing to Keycloak `home` realm with `OIDC_CLIENT_SECRET` via `!env_var`, `ha_admin` → Admin, `ha_user` → Standard User, `automatic_user_linking: true`, `include_groups_scope: false`), preserves UI-editable `automations.yaml`/`scripts.yaml`/`scenes.yaml`/`packages/`, ensures `/config/matter-server` ownership (`1000:1000`), and pre-seeds `/config/.storage/http` (`stable` reverse-proxy config with `pending: null` to avoid the HA 2026.x 5-minute auto-revert).
  - Protected by Traefik `Middleware` `internal-only-allowlist` (`192.168.100.0/24` LAN + `10.10.0.0/24` WireGuard VPN; excludes `VLAN 40` IoT & `VLAN 50` Guest).
- **`smarthome-postgres` (`postgres:16-alpine`, `5Gi` `longhorn-ssd`):** Dedicated Recorder DB (`ClusterIP:5432`) with OpenBao `ExternalSecret` (`apps/smarthome` → `POSTGRES_PASSWORD`, `OIDC_CLIENT_SECRET`; `apps/nextcloud` → `NC_PASSWORD`) and `NetworkPolicy` permitting TCP `5432` strictly from `smarthome` pods and k3s node/CNI CIDRs.
- **Nightly `smarthome-backup` CronJob (`15 3 * * *`, `Forbid`, `podAffinity` to `home-assistant`, disabled on Cluster B):** Runs `pg_dump` + `/config` archive (preserving `.storage/` HomeKit pairing keys) → Nextcloud WebDAV `backup/smarthome` (retains 14).
