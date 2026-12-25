# Work Areas and Repository Visibility

Snapshot date: 2026-12-25

## วัตถุประสงค์

จัด repository เป็น workstream ของ ZeaZDev และมีขอบเขตข้อมูลที่สอดคล้องกัน. เอกสารนี้ครอบคลุมเฉพาะ portfolio สาธารณะ; inventory และ evidence ที่ไม่เป็นสาธารณะต้องแยกเก็บใน private control plane. รายชื่อ public repository ตาม workstream อยู่ใน [portfolio.md](portfolio.md) และ `config/github-portfolio.yaml`; ใช้ full owner/name เสมอ

Visibility recommendation ไม่ใช่ authorization ให้เปลี่ยน visibility; ต้องอนุมัติราย repository และทำ security/license/dependency review ก่อน

## Visibility classes (นโยบายเดิม)

| Class | Decision rule |
|---|---|
| public-by-design | Reusable, inspectable, community-facing เมื่อ license, security และ documentation ครบ |
| public-after-review | Public เฉพาะเมื่อ clearance เรื่อง secrets, topology, licensing, proprietary assets ครบ |
| private-by-default | Commercial product, internal workflows, unfinished product; public เฉพาะเมื่อมี release decision |
| private-required | Production infrastructure, payment/auth, account automation, sensitive data, confidential operations; ต้องแยก internal logic และ review ก่อน public |
| reference-public | Fork/sample/research dependency พร้อม upstream, revision, license, divergence policy |
| archive-or-quarantine-review | Historical/duplicate/unsupported/unsafe/unclear — preserve-first review, ไม่ archive/delete อัตโนมัติ |

## Workstream model

| Workstream | Expected boundary | Default recommendation |
|---|---|---|
| governance | Portfolio, architecture, decision records, organization standards; ไม่เผยข้อมูลที่ไม่เป็นสาธารณะ | public-by-design |
| platform | Shared gateway, identity/tenant contract, audit/observability, API, reusable infrastructure modules | public-after-review |
| ai-runtime | Orchestration, model adapters, workload/policy integration; internal configuration แยกต่างหาก | public-after-review |
| developer-tooling | CLI, agent tooling, installers, scaffolding, API utilities; no embedded provider secrets | public-after-review |
| commerce | Product apps and marketplace integrations; customer/account/merchant data แยกต่างหาก | private-by-default |
| payments | Wallet/ledger/payment and identity boundaries; key material and commercial signing/settlement logic ไม่ public | private-required |
| communication | Messaging/automation integrations; least-privilege tokens, signed webhooks, explicit account authorization | private-required |
| automation | Account and UI automation tools; policy, terms, rate limit, safety, authorization review | private-by-default |
| media | Media/product tools; rights, assets, customer info review | private-by-default |
| security-operations | Generic tooling may be public after security/legitimate-purpose review; deployment overlays/inventory private | public-after-review |
| upstream-* | Fork/reference/sample; attribution and divergence; no live account config | reference-public |
| historical-* / archive-review | Preserve history, inspect licenses and unique commits before any proposal | archive-or-quarantine-review |
| unclassified | Purpose/owner/legitimate scope/visibility yet to be established | archive-or-quarantine-review |

## Separation checklist

Public may hold reusable source, open API contracts, synthetic examples, generic deployment modules, and reviewed public documentation. Private must hold production configuration, tenant data, state/inventory, account identifiers and secrets, confidential business rules, personal or customer data, operational evidence and nonpublic repository metadata.

- License and third-party rights checked for all code/assets; dependency and secret history scan.
- No production topology, sensitive data, private prompts/datasets, account credentials, or customer config.
- Reusable SDK and public code separated from deployed integration logic.
- Validate webhook signatures, replay prevention, tenant/account isolation, audit trail and rate limits when relevant.
- Payment/identity key management and ledger controls require independent security/compliance review.
- Safe CI permissions, protected changes, security contact, support status, owner and rollback plan.
- Reference/legacy branches, tags, releases, packages, unique patches and consumers verified before archive review.

## Execution order

1. Protect governance and platform, refresh public catalog and private inventory independently.
2. Review production infrastructure and sensitive/payment/account workstreams privately.
3. Separate reusable SDKs from product logic and agree on source-of-truth boundaries.
4. Document upstream/reference sources and licenses; verify migration and duplicate evidence.
5. Propose changes through reviewed PRs, and request separate owner approval for any settings or destructive change.

Machine-readable recommendations: `config/github-visibility-review.yaml`. This is a proposal-only mapping keyed by the current public catalog and does not assert that these visibility classes have been applied.
