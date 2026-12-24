# GitHub Portfolio Cleanup Backlog

Tracking epic: [#16](https://github.com/cvsz/zeaz-meta/issues/16)

Snapshot date: 2026-12-25

## Guardrails

- ไม่ทำ archive, rename, transfer, delete หรือ visibility change จาก backlog โดยอัตโนมัติ; separate repository-specific owner approval, verified backup และ post-action evidence.
- ไม่เปิดเผย repository ที่ไม่เป็นสาธารณะหรือ operational metadata ใน public inventory.
- ดำเนินการเป็น signed PR ทีละ vertical slice พร้อม independent review, exact-head CI และ rollback notes.
- Lifecycle เป็น proposal ไม่ใช่สถานะ readiness/authorization และไม่ใช้ fork/size 0 เป็นหลักฐาน deletion.

## สถานะงานเดิมที่ตรวจพบ

| Workstream | Status ณ snapshot | Next acceptance gate |
|---|---|---|
| Epic [#16](https://github.com/cvsz/zeaz-meta/issues/16) | Open; governance baseline และ initial catalog เคยทำแล้ว | Review catalog ที่ refresh นี้และ private evidence; ปิดเมื่อ child tasks ผ่านจริง |
| [#19](https://github.com/cvsz/zeaz-meta/issues/19) preserve-first cleanup | Open; last recorded audit 2026-08-06 completed-with-blockers, package inventory unavailable; ไม่พบหลักฐาน deletion จาก run นั้น | Read-only audit ที่ครบ scope/repository/package inventory, mirror backup และ SHA-256; separate approval |
| [#20](https://github.com/cvsz/zeaz-meta/issues/20) AI coding capability consolidation | Open | Feature/runtime/package compatibility matrix; declared source-of-truth, migration PR, native tests |
| [#21](https://github.com/cvsz/zeaz-meta/issues/21) social/automation boundaries | Open | Private feature inventory, credentials/tenant/webhook boundaries, maintainers, end-to-end validation |
| [#22](https://github.com/cvsz/zeaz-meta/issues/22) platform migration | Open | Compare remaining capabilities, consumers, rollback; preserve historical source |
| [#23](https://github.com/cvsz/zeaz-meta/issues/23) wallet/payment/identity | Open | Security threat model, signing/ledger, consumer compatibility, synthetic tests only |
| [#24](https://github.com/cvsz/zeaz-meta/issues/24) validation-gated upgrades | Open | Independent exact-head CI for supported upgrades; unchanged/blocked outcome evidence for all others |

## Phase 0 — Inventory and governance

- [x] Existing `cvsz/zeaz-meta` governance and `ZeaZDev/.github` organization standards identified.
- [x] Existing public lifecycle/policy and cleanup epic identified.
- [ ] Review/merge refreshed snapshot of 86 public repositories in `docs/github/portfolio.md` and schema-v2 `config/github-portfolio.yaml`. Scope is only visible public inventory.
- [ ] Confirm independent private inventory evidence is kept privately; no publication of nonpublic metadata.
- [ ] Add automated inventory refresh as PR (never mutate repos) and schema/uniqueness/privacy checks.
- [ ] Review existing public documentation/history for legacy disclosure without rewriting history; coordinate owner-approved remediation.

## Phase 1 — Strategic product baseline

Priority: `cvsz/z-platform`, `cvsz/zdash`, `cvsz/zworkforce`, `cvsz/zcoder`, `cvsz/zeaz-meta`, `ZeaZDev/.github`.

- [ ] Confirm owner/lifecycle/roadmap, protected branch, CI/security/license/release metadata.
- [ ] Verify current API/CLI/runtime interfaces, compatibility, versioned contracts and deployment boundaries.
- [ ] Compare coding/agent toolchain (`cvsz/zc`, `cvsz/zai-coder`, `cvsz/aicoder`, `cvsz/zcodex`, `cvsz/zagents-generator`, `cvsz/zcoder`) before any consolidation.
- [ ] Confirm pinned dashboard integration; propose versioned coding and workforce adapters instead of copying entire repositories.

## Phase 2 — Product-family decisions

- [ ] Commerce, media and communication: capability matrix; maintain separate product contracts, generic SDKs and sensitive configuration.
- [ ] Wallet/payment: declared ownership and data/key-management boundaries, provider requirements and independent security evidence.
- [ ] Historical platform: migration inventory, source commit references, unique code/doc/release preservation and rollback; avoid disrupting active consumers.
- [ ] One complete vertical slice per signed PR with repository-native tests and platform contract validation; no unreviewed production changes.

## Phase 3 — Fork/reference and historical preservation

- [ ] For each fork in catalog document upstream URL, revision, attribution/license, local divergence, update cadence and workflow safety.
- [ ] Same-upstream default-branch comparisons in [portfolio](portfolio.md) are preliminary; verify all refs, releases, packages, open PRs/issues, unique patches and downstream references.
- [ ] Review empty metadata candidates through full audit; size 0 does not establish deletability.
- [ ] Archive candidates receive preserve-first proposals with verified backups and explicit separate owner approvals; no mutation from this catalog.

## Phase 4 — Upgrade and hygiene

- [ ] Triage open PRs, stale branches, issues, releases and dependency updates; preserve unique history.
- [ ] Audit supported dependency manifests; no unreviewed major upgrade or failing branch push.
- [ ] Each eligible repository: green reviewed upgrade PR, unchanged result or documented blocker.
- [ ] Verify postmerge CI and maintain private execution evidence.

## Definition of done

Public catalog current and public-only; private evidence separate; strategic owner/lifecycle/product contracts and CI verified; forks documented; unique capabilities and consumers accounted for; migration/cleanup approved separately with backups; no unchecked destructive action; no claim production-ready solely from catalog/CI.
