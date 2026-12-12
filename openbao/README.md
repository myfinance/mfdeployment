# OpenBao — Architecture Decision & Rationale

OpenBao (`v2.7.2`, single-node Raft) paired with the **External Secrets Operator (ESO)** serves as the central secret store for all ArgoCD-managed workloads in `mfdeployment` (23 `ExternalSecret` resources across 12 namespaces).

See [../specs/secrets-and-backups.md](../specs/secrets-and-backups.md) for the technical specification and verification contract.

---

## Why OpenBao + ESO Instead of Plain Kubernetes Secrets?

1. **ArgoCD Deployments Are Not Executed via Semaphore (Pure GitOps):**
   - Cluster workloads in `mfdeployment` are deployed and reconciled directly by **ArgoCD from Git**, not through Semaphore/Ansible runs.
   - Plain Kubernetes `Secret` manifests are only base64-encoded and cannot be committed to Git.
   - Without OpenBao + ESO, keeping passwords out of Git would require **pre-installing all 23 Kubernetes `Secret`s across 12 namespaces via Ansible** and storing every application password inside the **Semaphore database** — tightly coupling every new app or password change to Semaphore/Ansible instead of self-contained GitOps charts.
   - With OpenBao + ESO, Helm charts commit only safe `ExternalSecret` references in Git, and ArgoCD can deploy any app independently.

2. **Single Source of Truth & Multi-Namespace Fan-Out:**
   - Several credentials are shared across multiple namespaces:
     - `backup/` fans out `kopia`, `gdrive`, and `synology` rclone credentials into **4 namespaces** (`default`, `immich`, `nextcloud`, `paperless`).
     - `storage/minio` is shared by both `minio-system` and `monitoring` (`mimir` + `loki`).
     - `myfinance` secrets are shared between `mfprod` and `mftest`.
     - `mfpipeline/tekton-sonar-token` uses `creationPolicy: Merge` to inject `SONAR_TOKEN` into an existing Tekton secret without overwriting other keys.
   - Updating a credential once in the OpenBao Web UI (`openbao.<master_ip>.nip.io`) automatically propagates it to every target namespace.

3. **1-Volume Disaster Recovery (Cluster A ↔ Cluster B):**
   - All 23 secrets live inside a single Raft PVC (`openbao-pvc` on Cluster A → replicated as `dr-openbao-pvc` on Cluster B via Longhorn DR) and are snapshotted nightly to Nextcloud (`backup/openbao`) by `infrastructure/batchjobs/backup_openbao.sh`.
   - On Cluster B failover, promoting that single volume restores secrets for every application automatically.

4. **Encrypted Off-Cluster Backups & Secret Versioning (`KV v2`):**
   - Raft snapshots uploaded to Nextcloud remain AES-256 encrypted at rest and unreadable without the unseal key.
   - KV v2 keeps version history, allowing rollback of accidental secret edits.

---

## Trade-Off Summary (With `seal "static"` Auto-Unseal)

Using OpenBao's native `seal "static"` with a single Kubernetes `Secret` (`openbao-static-seal`) eliminates manual unsealing after power or network outages while preserving all GitOps and DR benefits:

| Dimension | OpenBao (`seal "static"`) + ESO | Plain K8s Secrets (via Ansible / Semaphore) |
| :--- | :--- | :--- |
| **ArgoCD GitOps independence** | **High** — charts declare `ExternalSecret`s; no Semaphore run needed per app | **Low** — requires pre-creating Secrets via Ansible & storing passwords in Semaphore DB |
| **Recovery after outage** | **Automatic** (self-unseals on pod start) | **Automatic** |
| **Manual K8s Secrets to bootstrap** | **1 Secret** per cluster (`openbao-static-seal`) | **23 Secrets** across 12 namespaces |
| **Shared secret rotation** | Edit once in OpenBao UI → syncs across namespaces | Update Semaphore DB & re-run Ansible across namespaces |
| **Cluster B DR failover** | Automatic via `dr-openbao-pvc` + 1 static key | Must re-run Ansible / sync all 23 Secrets to Cluster B |
| **Off-cluster backup encryption** | Raft snapshots in Nextcloud are AES-256 encrypted | Relies on Semaphore DB backup encryption |
| **In-cluster security boundary** | Same cluster-admin blast radius as K8s Secrets | Cluster-admin can read all Secrets directly |
| **Runtime footprint** | `openbao` + `external-secrets` pods | Zero extra pods |
