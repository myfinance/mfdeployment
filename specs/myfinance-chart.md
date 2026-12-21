# Spec: `myfinance` Helm Chart

## Scope
Deployment of the full MyFinance stack (`mffrontend`, `mfcomposite`, `mflogstream`, 5 domain microservices, `mfmongo`, `mfrabbitmq`, `mfshell` CronJobs, `mfdump` CronJob) across `mfprod` (`myfinance-prod`) and `mftest` (`myfinance-test`) on Cluster A and Cluster B.

## Requirements

### REQ-MFD-01: Values Layering & Shared Prod Versions
- **Given** ArgoCD syncs `myfinance-prod` or `myfinance-test`
- **Then**:
  - `myfinance-prod` merges `values.yaml` → `env/values_<cluster>_prod.yaml` → **shared** `versions/versions_prod.yaml` so Cluster A and Cluster B always run identical prod image tags.
  - `myfinance-test` merges `values.yaml` → `env/values_<cluster>_test.yaml` → **shared** `versions/versions_test.yaml` (updated automatically by Tekton so Cluster A & B test stay in sync). Cluster A test enables `mfmarketdata.mockEnabled: true` (`marketdata.mock.enabled=true`, `retry-delay-ms=0`) to mock Alpha Vantage imports for UAT.
  - Cluster B prod runs in DR standby (`replicaCount: 0`, `mfshell.enabled: false`, `mfmongo.backupenabled: false`, `mfmongo.volumeName: dr-prod-mfmongopvc`). Cluster B test also stays scaled to `replicaCount: 0` while Cluster B's Nexus is in DR standby to avoid `ImagePullBackOff` when Tekton updates `versions_test.yaml`.

### REQ-MFD-02: Traefik Routing & Split-Horizon OIDC
- **Prod (`ingressRoute.enabled: true`):** Single Traefik `IngressRoute` (`mffrontend-secure`, `websecure`, Let's Encrypt `default`) on `myfinance.hfischer.org`:
  - `PathPrefix('/mf')` → `mfcomposite:7009`
  - `PathPrefix('/ws')` → `mflogstream:30036`
  - `PathPrefix('/')` → `mffrontend:80`
- **HTTP `Ingress` (`web`):** `myfinance<stage>.<master_ip>.nip.io`, `mfcomposite<stage>.<master_ip>.nip.io`, `mflogstream<stage>.<master_ip>.nip.io`.
- **OIDC Split-Horizon:** `mfcomposite` validates token `iss` against external `jwt.issuer-uri` (`https://keycloak.hfischer.org/realms/home` in prod, driven by `keycloak.realm` / `keycloak.issuerUri`) while fetching keys from internal `http://keycloak.keycloak:8080/realms/<realm>/protocol/openid-connect/certs` to avoid hairpin NAT. `mffrontend` receives `realm` and `clientId` via runtime `config.json` (`mffrontend.config`).

### REQ-MFD-03: Internal Service Wiring, MongoDB & Scheduled Jobs
- `mfcomposite:7009` calls `mfinstruments:7001`, `mftransactions:7002`, `mfmarketdata:7003`, `mfvaluation:7004`, `mfsecuritymetrics:7005`, and `mfrabbitmq:5672`.
- `mfmongo` uses `strategy: Recreate`, `--wiredTigerCacheSizeGB 0.25`, `1Gi` RAM limit, `5Gi` `longhorn-ssd` PVC, and root password from `ExternalSecret` `myfinance-secrets` (OpenBao `apps/myfinance`, which also provides `NEXTCLOUD_PASSWORD`, `POLYGON_API_KEY`, and `ALPHAVANTAGE_API_KEY` for `mfmarketdata`). Internally exposed via `ClusterIP:27017` (`mfmongo`); externally exposed for Studio 3T via `mfmongo-external` (`LoadBalancer`): `mfprod` on port `27017` (pinned to `192.168.100.33` on Cluster A / `192.168.100.42` on Cluster B) and `mftest` on port `27018 -> 27017` (pinned to `192.168.100.31` on Cluster A / `192.168.100.41` on Cluster B) to avoid Klipper `servicelb` hostPort `27017` conflicts.
- **Prod Cluster A CronJobs:**
  - `mfpriceimport` (`importTimeseriesWeekly`): `1 22 * * 1-5`
  - `mfmetricsimport` (`importSecurityMetrics`): `1 22 * * 6,0`
  - `mfprevcloseimport` (`importPrevClose`): `1 10 * * *`
  - `mfprocesstransactions` (`processTransactions`): `1 23 * * *`
  - `mfdump`: `1 22 * * 0` (`mongodump --gzip --archive` → Nextcloud WebDAV `backup/prodclustera`)

## Verification
```bash
docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm:latest lint myfinance \
  -f myfinance/values.yaml -f myfinance/env/values_cluster_a_prod.yaml -f myfinance/versions/versions_prod.yaml
```
