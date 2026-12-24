# Production Deployment Guide

## 1. Promotion gates

1. Merge only signed commits that pass Go tests, container builds, dependency review, CodeQL, secret scanning, and image vulnerability scans.
2. Build one immutable image per service: `wallet-service`, `payment-service`, `swap-engine`, `bot-service`, `affiliate-service`, `notification-service`, `auth-service`, `audit-service`, and `tss-signer`.
3. Sign every image with keyless Sigstore and publish provenance before ArgoCD is allowed to sync production.
4. Apply database migrations through a single migration job that uses Vault-issued credentials with a 15-minute lease.

### Manual GitHub Actions release gate

การ push หรือ merge เข้า main และ pull request จะรัน Go test/vet/build, Trivy, SBOM และ Docker build เท่านั้น ไม่ publish image และไม่เริ่ม ArgoCD sync

ผู้ปฏิบัติงานที่ได้รับอนุญาตต้องเลือก Run workflow ของ platform-ci จาก main ปัจจุบัน และระบุ target อย่างชัดเจน:

| Target | การทำงาน |
| --- | --- |
| validate (ค่าเริ่มต้น) | ตรวจสอบเท่านั้น ไม่มี publish หรือ deploy |
| publish | ตรวจสอบและ publish image เท่านั้น |
| staging | ตรวจสอบ, publish และ deploy staging ผ่าน environment protection |
| prod | ตรวจสอบ, publish, deploy staging สำเร็จ แล้วจึงขอ deploy prod ผ่าน environment protection |

Manual run จาก branch อื่นจะตรวจสอบเท่านั้น งาน release บน main ทำงานทีละ run และตรวจว่า SHA ที่เลือกยังเป็น main ปัจจุบันก่อน publish/deploy; หาก main เปลี่ยนให้หยุดและตรวจสอบใหม่ ผู้ปฏิบัติงานยังต้องยืนยัน image provenance, GitOps revision และ promotion gates ข้างต้นก่อนการ deploy จริง การ merge หรือการที่ CI ผ่านไม่ได้รับรอง production readiness
## 2. Infrastructure rollout

```bash
cd platform/deploy/terraform/envs/prod
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

The production Terraform stack creates isolated primary and failover EKS clusters, optional GKE hybrid capacity, encrypted data planes, Cloudflare wildcard DNS/WAF/rate limits, private control-plane endpoints, regional node pools, KMS keys, Aurora PostgreSQL, and Redis multi-AZ replication.

## 3. Cluster security bootstrap

```bash
kubectl apply -f platform/deploy/spire/server.conf
kubectl apply -k platform/deploy/kubernetes/overlays/prod
vault policy write zeaz-platform platform/deploy/vault/policies.hcl
```

SPIRE issues workload identities under `spiffe://zeaz.dev`, Vault maps Kubernetes service accounts to short-lived secret leases, and Kubernetes NetworkPolicies deny all traffic except mesh, Vault, NATS, data, and observability egress. Provider webhook secrets are synchronized by External Secrets from Vault KV paths `zeaz/providers/line` and `zeaz/providers/tiktok`, mounted only into `bot-service`, and webhook handlers fail closed when those leases are absent.

## 4. GitOps release

```bash
kubectl apply -f platform/deploy/argocd/app-of-apps.yaml
argocd app sync zeaz-platform
argocd app wait zeaz-platform --health
```

Rollback is performed by reverting the Git commit that changed image tags or manifests and re-syncing ArgoCD. Emergency rollback can pin `targetRevision` to a known healthy commit.

## 5. TSS signer operating model

`tss-signer` runs five pods across at least three zones on the dedicated signer pool. A signing operation is accepted only when tenant scope, nonce freshness, policy ID, chain allow-list, risk decision, FROST/tss-lib aggregate proof, participant SPIFFE transcripts, and quorum approval are present. The coordinator fails closed without a quorum proof; cryptographic participants load shares from Vault and wrap local material with HSM/PKCS#11 handles.

## 6. Failure and recovery procedures

| Failure | Detection | Recovery |
|---|---|---|
| Primary region outage | Cloudflare health checks and ArgoCD cluster health fail. | Promote failover ingress in Cloudflare, unpause failover consumers, verify Postgres recovery point, run smoke tests. |
| Vault sealed | Service secret lease errors and signer denials increase. | Unseal or fail over Vault, revoke partially issued leases, restart affected pods after leases are healthy. |
| NATS JetStream leader loss | Publish latency and consumer lag alerts. | Allow cluster election, verify stream replicas, replay durable consumers from last acknowledged sequence. |
| Webhook replay attack | SIEM `webhook-replay` alert. | Rotate provider secret in Vault, block source at Cloudflare WAF, replay accepted events from audit log to verify no double spend. |
| Signer participant loss | TSS quorum alert. | Drain failed node, reschedule signer pod on signer pool, verify quorum freshness before resuming high-value signing. |

## 7. Load and chaos validation

- Load test tenant-authenticated API flows at the gateway: token exchange, wallet transfer, payment intent, swap order, LINE webhook burst, TikTok webhook burst, and audit read.
- Chaos test AZ loss, signer pod loss, Redis primary failover, Aurora writer promotion, NATS stream replica loss, and Cloudflare origin failover.
- Recovery is accepted only when idempotency prevents duplicate ledger entries, audit hashes remain continuous, and tenant-scoped SLO dashboards return to green.

## 8. Clean bootstrap and no-persistence rule

Before reusing any host that previously ran legacy repositories, execute `scripts/clean-os.sh` as root, then deploy only through Terraform/Packer/ArgoCD. Runtime services must not install cron entries, systemd units, PM2 processes, self-heal loops, or generated `.env` secret files.

## 8.1 Disposable build-host preparation

Use `scripts/prepare-all-repos.sh` before installer validation when a fresh builder must be prepared for repository intake and platform builds. It is dry-run by default (`APPLY=0`), reports missing tools, prefers GitHub CLI for clone/metadata inspection, falls back to anonymous public git only when `gh` is unauthenticated, and never writes credentials. Set `APPLY=1` only on a disposable builder where package installation is acceptable.

```bash
./scripts/prepare-all-repos.sh
APPLY=1 SOURCE_ROOT=/tmp/zeaz-sources ./scripts/prepare-all-repos.sh
```

## 9. Enterprise automated installer

`./scripts/meta-installer.sh` is the normalized installer for the refactored meta platform. It is idempotent and defaults to `MODE=validate`, which only regenerates repository inventories and runs Go tests. It does not create cron jobs, systemd units, PM2 processes, local `.env` files, kube contexts, or persisted credentials. Production mutation requires explicit `MODE=deploy` plus environment-supplied credentials.

```bash
./scripts/meta-installer.sh
CLEAN_OS=1 sudo -E ./scripts/meta-installer.sh
MODE=deploy \
  CLOUDFLARE_API_TOKEN=... \
  CLOUDFLARE_ZONE_ID=... \
  PRIMARY_ORIGIN=primary-ingress.example.net \
  FAILOVER_ORIGIN=failover-ingress.example.net \
  ./scripts/deploy-unified-stack.sh
```

Cloudflare provisioning is environment-driven and idempotent. `platform/deploy/cloudflare/provision-zone.sh` upserts `*.zeaz.dev`, `failover.zeaz.dev`, and the service subdomains from `SERVICES_CSV` (default: `api,auth,wallet,payment,swap,bot,affiliate,notification,audit,signer,grafana,prometheus,tracing,argocd,vault`). Runtime service onboarding should call `platform/deploy/cloudflare/dns-record.sh` with `SUBDOMAIN`, `TARGET`, and `DOMAIN` instead of hand-editing DNS.

## 10. Deterministic reproducibility contract

- Source intake is reproducible through `scripts/full-spectrum-audit.py`, which uses `gh repo clone` first and falls back to anonymous shallow `git clone` for public repositories when GitHub CLI authentication is unavailable.
- Golden nodes are built by Packer, mutable infrastructure is created by Terraform, and application state is reconciled by ArgoCD. The installer never becomes a long-running agent.
- Secrets are delivered only through Vault/External Secrets leases or the calling process environment. No bootstrap step writes durable secret material into the repository or host filesystem.
- Canary and rollback are controlled by Argo Rollouts and Prometheus analysis; rollback is a Git revert or image tag pin followed by ArgoCD sync.
