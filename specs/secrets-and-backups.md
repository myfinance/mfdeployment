# Spec: Secrets (OpenBao + ESO) & Automated Backups

## Scope
Secret storage (`openbao/`), secret sync (`external-secrets/`), and 5-tier automated backup CronJobs (`backup/`).

## Requirements

### REQ-SEC-01: OpenBao & External Secrets Operator
- `openbao` runs single-node Raft (`/openbao/file`, `1Gi` `longhorn-ssd` PVC, `ui: true`, `tls_disable: 1`, port `8200`, ingress `openbao.<master_ip>.nip.io`) with `ClusterRoleBinding: openbao-auth-delegator` for K8s TokenReview and native `seal "static"` auto-unseal (`current_key_id: static-key-v1`, `env://STATIC_CURRENT_KEY` from `openbao/openbao-static-seal` Secret bootstrapped by `infrastructure/roles/argocd` via Semaphore).
- On Cluster B, `openbao` stays in DR standby (`replicaCount: 0`, `volumeName: dr-openbao-pvc`) until promoted by `dr_switch.sh`.
- `external-secrets` installs ESO CRDs and `ClusterSecretStore/openbao-backend` (`sync-wave: "1"`) pointing to `http://openbao.openbao.svc.cluster.local:8200` (KV `v2`, mount `secret`, K8s auth role `external-secrets`).
- Cross-namespace ESO secrets: `longhorn-system/longhorn-backup-secret` (`storage/longhorn`) and `mfpipeline/tekton-sonar-token` (`creationPolicy: Merge` into `tekton-pipeline-secrets` from `apps/tekton`).

### REQ-BKP-01: Backup Schedules & RWO PVC Colocation (`backup/`)
- All 5 backup jobs are **enabled on Cluster A only** and disabled on Cluster B.
- **RWO Colocation Invariant:** PVC-mounting CronJobs run inside each target app's namespace (`nextcloud`, `immich`, `paperless`) with `podAffinity` matching `app: <target>` (`required` for USB/Kopia, `preferred` for DB/GDrive/Synology) to prevent Longhorn RWO Multi-Attach deadlocks.
- **Schedules (UTC):**
  1. `db-backup-immich` (`30 0 * * *`): `pg_dump | gzip` → Nextcloud WebDAV `backup/immich` (retain 5).
  2. `usb-backup-{nextcloud,immich,paperless}` (`10 1 * * *`): mounts `//192.168.100.81/external-backup` via CIFS (`SYS_ADMIN`, `DAC_READ_SEARCH`), `rsync -av -m --delete`.
  3. `kopia-backup-{nextcloud,immich,paperless}` (`0 */2 * * *`): S3 repo on Cluster A MinIO (`kopia-backups`), retention `24 latest / 24h / 7d / 4w / 6m`, plus `kopia-ui` (`kopia.192.168.100.81.nip.io:51515`).
  4. `gdrive-sync-{nextcloud,immich,paperless}` (`30 3 * * *`, `Forbid`): `rclone sync --fast-list` (using `--filter` rules) to `gdrive`.
  5. `synology-sync-{nextcloud,immich,paperless}` (`0 4 * * *`, `Forbid`): `rclone sync` (using `--filter` rules) to `synology:data/backups/<app>`.
- **Cluster B MinIO Secret Fallback:** Because OpenBao on Cluster B stays in DR standby (`replicaCount: 0`), `minio/env/values_cluster_b.yaml` sets `minio.externalSecret.enabled: false` so `minio-creds` is rendered as a local Kubernetes `Secret` and Cluster A Longhorn backups to Cluster B MinIO remain available.

## Verification
- `alpine/helm lint` + `template` for `openbao`, `external-secrets`, and `backup` (Cluster A & B).
