# ZeaZDev GitHub Ecosystem Portfolio

Snapshot date: 2026-12-25 (Asia/Bangkok)

## ขอบเขตและความหมาย

สำรวจ repository สาธารณะที่บัญชีเชื่อมต่อมองเห็นใน `cvsz` และ `ZeaZDev` โดยใช้ GitHub repository metadata และตรวจ README ของผลิตภัณฑ์หลัก จำนวน **86 repositories** (fork 46, archived 15); ไม่ซ้ำ GitHub repository ID. ตัวเลขเป็น snapshot ไม่ใช่การรับรองว่าเข้าถึงทุก repo ทั้งองค์กรหรือ production-ready; ข้อมูล repository ที่ไม่เป็นสาธารณะไม่รวมในเอกสารนี้

`config/github-portfolio.yaml` เป็น machine-readable catalog schema v2 ใช้ชื่อเต็ม `owner/name` เพื่อแยกชื่อที่ซ้ำข้าม owner. Lifecycle เป็นข้อเสนอเพื่อจัดลำดับงาน ไม่ใช่สถานะความพร้อม production และไม่อนุมัติการเปลี่ยนชื่อ โอนย้าย เปลี่ยน visibility เก็บถาวร หรือลบ repo; ต้องมีการอนุมัติรายรายการและหลักฐานตามนโยบายเดิม

| Lifecycle | จำนวน |
|---|---|
| `active` | 16 |
| `archive-review` | 16 |
| `core` | 3 |
| `governance` | 2 |
| `incubating` | 17 |
| `reference` | 32 |

## โมเดล ecosystem

```mermaid
flowchart TD
  Org["ZeaZDev organization profile (.github)"] --> Gov["cvsz/zeaz-meta — portfolio governance"]
  Gov --> Platform["cvsz/z-platform — integration contracts"]
  Platform --> Dash["cvsz/zdash — pinned submodule"]
  Platform -. "proposed service contract" .-> Workforce["cvsz/zworkforce — orchestration"]
  Platform -. "proposed versioned API / CLI adapter" .-> Coder["cvsz/zcoder — coding product"]
  Platform -. "proposed integration" .-> Products["Commerce / communication / media / payments products"]
  Gov --> References["Forks / references / historical preservation"]
```

**ข้อเสนอ:** ทำ ecosystem ผ่าน governance, API contracts และ product boundaries ไม่ควรย้ายทุก source tree เข้า monorepo. `cvsz/z-platform` README ระบุว่าเป็น integration platform; `.gitmodules` ยืนยัน `apps/zdash` อ้างถึง `cvsz/zdash`. `cvsz/zcoder` เป็นผลิตภัณฑ์ coding agent แยกต่างหาก ปัจจุบันมี CLI/API, releases และ CI ของตัวเอง; ไม่ได้ยืนยันว่ารวมเข้ากับ platform แล้ว. `cvsz/zworkforce` เป็น runtime orchestration ตาม README; integration กับ platform ยังเป็นข้อเสนอ. `ZeaZDev/.github` ดูแล profile และ standards, ไม่ใช่ product runtime

### ขอบเขตที่ต้องตรวจสอบก่อน consolidation

| กลุ่ม | ข้อเสนอ source of truth / ขอบเขต | ข้อพิสูจน์ที่ต้องมี |
|---|---|---|
| AI coding | `cvsz/zcoder` ผลิตภัณฑ์ coding หลักที่เสนอ; `cvsz/zc` มี API และ compatibility เดิม, `cvsz/zai-coder` มี local-first operation, `cvsz/aicoder` มี provider-oriented CLI, `cvsz/zcodex` เป็น installer, `cvsz/zagents-generator` เป็น scaffold | Capability matrix, package/CLI/API compatibility, unique commits, consumers, licenses, contract tests; ไม่ทับ source |
| Platform | `cvsz/z-platform` integration boundary, dashboard pinned submodule; runtime coordination ผ่าน versioned API | ตรวจ interfaces/dependencies และ staged migration, rollback, CI |
| Commerce/media | แยก marketplace SDK/reference, creator workflows, standalone commerce apps, media tools; เชื่อม platform ผ่าน audited API | Product scope, ownership, API terms, synthetic tests และ data boundaries |
| Wallet/payment | เสนอ `cvsz/zwallet` เป็นจุด review wallet capabilities; `cvsz/zpay` README ยัง generic | Ledger / settlement / identity / key management contract, provider eligibility, security review; ไม่ดำเนินธุรกรรมหรือเผยแพร่ production data |
| Communication | `cvsz/zchat` (Camfrog standalone/control server) และ `cvsz/cfc-bot-manager` (manager); compare responsibilities | บันทึก unique feature และ deployment dependencies; privacy/authorization audit |
| Reference/legacy | แยก shared upstream ออกจาก owned product; เก็บประวัติเดิม | Git history, non-default branches/tags/releases, license attribution, consumers |

## ข้อค้นพบเรื่อง duplicate ที่ตรวจสอบแล้ว

ตรวจ default-branch tree และ GitHub compare API ณ snapshot; ไม่ได้ตรวจทุก branch/tag/release จึง **ไม่ถือว่าลบได้**:

| Repository pair | ผลตรวจ | ข้อเสนอ |
|---|---|---|
| `cvsz/vscode` / `ZeaZDev/vscode` | upstream `microsoft/vscode`; default branch tree ต่างกัน, org branch behind 18,320 commits เทียบกับ cvsz | ให้ตรวจ unique non-default history และ downstream dependencies ก่อนกำหนด keeper |
| `cvsz/opencode` / `ZeaZDev/opencode` | upstream `anomalyco/opencode`; default branch diverged (org +7,277 / -4 เทียบ cvsz) | เก็บทั้งคู่ก่อน; ตรวจ commits ที่เป็นของเรา ไม่สรุปว่า latest = keeper |
| `cvsz/z-platform` / `ZeaZDev/z-platform` | org fork ของ cvsz; org default branch behind 21 commits; tree ต่างกัน | ใช้ cvsz เป็น canonical integration target ตามแผนเดิม; ตรวจ branches และ consumers ก่อนเสนอ sync |
| `cvsz/traccar-web` / `cvsz/traccar-web-1` | ต่าง upstream และ historical generations; ทั้งคู่ archived | เก็บเป็น reference แตกต่างกัน ไม่ overwrite |
| `cvsz/clipbucket` / `cvsz/clipbucketv3` | คนละ upstream project/version; ทั้งคู่ archived | เก็บ reference และ attribution |
| `ZeaZDev/zeaztools` | repository size 0 ตาม metadata ไม่ใช่การยืนยันว่าไม่มี refs, releases, packages หรือ dependencies | review เท่านั้น; ไม่ลบ |

Public inventory cross-owner duplicate summary deliberately includes only pairs whose repositories are both public.

## Public inventory (86 repositories)

มีทุก repository สาธารณะที่สำรวจหนึ่งครั้งเท่านั้น; role เป็นข้อเสนอ/README evidence ไม่ใช่ product readiness. สำหรับรายละเอียด default branch และ upstream ใช้ YAML catalog

### ai-runtime

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/zgpu](https://github.com/cvsz/zgpu) | `incubating` | ยังไม่เก็บถาวร | owned | GPU architecture research/prototype; verify maturity |
| [cvsz/zworkforce](https://github.com/cvsz/zworkforce) | `core` | ยังไม่เก็บถาวร | owned | Enterprise workforce control plane and workflow orchestration (proposed core) |

### automation

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [ZeaZDev/ZeaClicker](https://github.com/ZeaZDev/ZeaClicker) | `incubating` | ยังไม่เก็บถาวร | owned | Android automation candidate; confirm purpose |

### commerce

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/zbugs](https://github.com/cvsz/zbugs) | `incubating` | ยังไม่เก็บถาวร | owned | Commerce discovery/documentation foundation; no functioning production storefront verified |
| [cvsz/zeaz](https://github.com/cvsz/zeaz) | `active` | ยังไม่เก็บถาวร | owned | MooPiew restaurant commerce per README; reconcile repository description |
| [cvsz/zsp-aitool](https://github.com/cvsz/zsp-aitool) | `active` | ยังไม่เก็บถาวร | owned | Shopee Affiliate content and commerce application |
| [cvsz/ztsaff](https://github.com/cvsz/ztsaff) | `incubating` | ยังไม่เก็บถาวร | owned | Affiliate advertising tool; review account boundaries |
| [cvsz/zttato-platform](https://github.com/cvsz/zttato-platform) | `active` | ยังไม่เก็บถาวร | owned | Creator platform |

### communication

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/cfc-bot-manager](https://github.com/cvsz/cfc-bot-manager) | `active` | ยังไม่เก็บถาวร | owned | Camfrog bot manager; separate control responsibilities |
| [cvsz/zchat](https://github.com/cvsz/zchat) | `active` | ยังไม่เก็บถาวร | owned | Camfrog standalone applications and control server |
| [ZeaZDev/qwendbc](https://github.com/ZeaZDev/qwendbc) | `incubating` | ยังไม่เก็บถาวร | owned | Secure AI chatbot candidate; privacy and security review |

### developer-tooling

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/aicoder](https://github.com/cvsz/aicoder) | `active` | ยังไม่เก็บถาวร | owned | Provider-specific AI CLI and SDK integration; compare overlaps |
| [cvsz/GPTxCODEX-CONFIG](https://github.com/cvsz/GPTxCODEX-CONFIG) | `incubating` | ยังไม่เก็บถาวร | owned | Configuration bundle; review scope and licensing |
| [cvsz/openapi-builder](https://github.com/cvsz/openapi-builder) | `incubating` | ยังไม่เก็บถาวร | owned | OpenAPI builder; confirm supported contract |
| [cvsz/SECGenerator](https://github.com/cvsz/SECGenerator) | `active` | ยังไม่เก็บถาวร | owned | Developer utility toolkit; review security boundaries |
| [cvsz/zagents-generator](https://github.com/cvsz/zagents-generator) | `active` | ยังไม่เก็บถาวร | owned | Agent scaffolding CLI, library, and Studio |
| [cvsz/zai-coder](https://github.com/cvsz/zai-coder) | `active` | ยังไม่เก็บถาวร | owned | Local-first enterprise agent operations plane; compare overlaps |
| [cvsz/zc](https://github.com/cvsz/zc) | `active` | ยังไม่เก็บถาวร | owned | Earlier zcoder API/distribution and legacy route compatibility; migration review |
| [cvsz/zcoder](https://github.com/cvsz/zcoder) | `active` | ยังไม่เก็บถาวร | owned | Standalone AI coding product; integrate over versioned contracts, not wholesale merge |
| [cvsz/zcodex](https://github.com/cvsz/zcodex) | `active` | ยังไม่เก็บถาวร | owned | Codex CLI Ubuntu bootstrapper |
| [cvsz/zgitcp](https://github.com/cvsz/zgitcp) | `active` | ยังไม่เก็บถาวร | owned | Git control panel |
| [cvsz/zpilot](https://github.com/cvsz/zpilot) | `incubating` | ยังไม่เก็บถาวร | owned | README describes template foundation, metadata suggests orchestration; reconcile |

### governance

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/zeaz-meta](https://github.com/cvsz/zeaz-meta) | `governance` | ยังไม่เก็บถาวร | owned | Portfolio policy, audit, and lifecycle control plane |
| [cvsz/zeazdev](https://github.com/cvsz/zeazdev) | `incubating` | ยังไม่เก็บถาวร | owned | Repository purpose/profile review; avoid duplicate governance |
| [ZeaZDev/.github](https://github.com/ZeaZDev/.github) | `governance` | ยังไม่เก็บถาวร | owned | Organization profile and repository standards |
| [ZeaZDev/zeazdev-repo](https://github.com/ZeaZDev/zeazdev-repo) | `incubating` | ยังไม่เก็บถาวร | owned | Blueprint candidate; compare governance scope |
| [ZeaZDev/zeaztools](https://github.com/ZeaZDev/zeaztools) | `archive-review` | ยังไม่เก็บถาวร | owned | Empty metadata candidate; no deletion authorization |

### historical-game

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/CORA](https://github.com/cvsz/CORA) | `archive-review` | เก็บถาวรแล้ว | fork ของ `takari1994/CORA` | Historical archived repository; preserve history and attribution |
| [cvsz/FluxCP](https://github.com/cvsz/FluxCP) | `archive-review` | เก็บถาวรแล้ว | fork ของ `rathena/FluxCP` | Historical archived repository; preserve history and attribution |
| [cvsz/NEMO](https://github.com/cvsz/NEMO) | `archive-review` | เก็บถาวรแล้ว | fork ของ `Neo-Mind/NEMO` | Historical archived repository; preserve history and attribution |
| [cvsz/openkore](https://github.com/cvsz/openkore) | `archive-review` | เก็บถาวรแล้ว | fork ของ `OpenKore/openkore` | Historical archived repository; preserve history and attribution |
| [cvsz/rathena](https://github.com/cvsz/rathena) | `archive-review` | เก็บถาวรแล้ว | fork ของ `rathena/rathena` | Historical archived repository; preserve history and attribution |

### historical-media

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/clipbucket](https://github.com/cvsz/clipbucket) | `archive-review` | เก็บถาวรแล้ว | fork ของ `arslancb/clipbucket` | Historical archived repository; preserve history and attribution |
| [cvsz/clipbucketv3](https://github.com/cvsz/clipbucketv3) | `archive-review` | เก็บถาวรแล้ว | fork ของ `arslancb/clipbucketv3` | Historical archived repository; preserve history and attribution |

### historical-traccar

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/traccar](https://github.com/cvsz/traccar) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-client-android](https://github.com/cvsz/traccar-client-android) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar-client-android` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-client-ios](https://github.com/cvsz/traccar-client-ios) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar-client-ios` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-manager-android](https://github.com/cvsz/traccar-manager-android) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar-manager-android` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-manager-ios](https://github.com/cvsz/traccar-manager-ios) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar-manager-ios` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-web](https://github.com/cvsz/traccar-web) | `archive-review` | เก็บถาวรแล้ว | fork ของ `traccar/traccar-web` | Historical archived repository; preserve history and attribution |
| [cvsz/traccar-web-1](https://github.com/cvsz/traccar-web-1) | `archive-review` | เก็บถาวรแล้ว | fork ของ `vitalidze/traccar-web` | Historical archived repository; preserve history and attribution |
| [cvsz/TraccarInstaller](https://github.com/cvsz/TraccarInstaller) | `archive-review` | เก็บถาวรแล้ว | owned | Historical archived repository; preserve history and attribution |

### media

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/autodj](https://github.com/cvsz/autodj) | `active` | ยังไม่เก็บถาวร | owned | DJ automation application |

### payments

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/ABTPi18n](https://github.com/cvsz/ABTPi18n) | `incubating` | ยังไม่เก็บถาวร | owned | Trading-oriented localization/tooling; clarify scope |
| [cvsz/zeazchain](https://github.com/cvsz/zeazchain) | `incubating` | ยังไม่เก็บถาวร | owned | Multi-platform fintech concept; review boundaries |
| [cvsz/zpay](https://github.com/cvsz/zpay) | `incubating` | ยังไม่เก็บถาวร | owned | Wallet-branded application; README is generic, clarify contract before integration |
| [cvsz/zwallet](https://github.com/cvsz/zwallet) | `active` | ยังไม่เก็บถาวร | owned | Wallet/payment product, security and visibility review required |
| [ZeaZDev/ZeaZDev-Omega](https://github.com/ZeaZDev/ZeaZDev-Omega) | `incubating` | ยังไม่เก็บถาวร | owned | Omega product candidate; review actual capabilities |

### platform

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/z-platform](https://github.com/cvsz/z-platform) | `core` | ยังไม่เก็บถาวร | owned | Primary integration platform; shared contracts and application boundaries |
| [cvsz/zdash](https://github.com/cvsz/zdash) | `core` | ยังไม่เก็บถาวร | owned | Governed AI operations dashboard; pinned submodule in z-platform |

### security-operations

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/zos](https://github.com/cvsz/zos) | `active` | ยังไม่เก็บถาวร | owned | MikroTik installer tooling |
| [cvsz/zSafeGuard](https://github.com/cvsz/zSafeGuard) | `incubating` | ยังไม่เก็บถาวร | owned | Mobile security concept; clarify support |

### unclassified

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/livescan](https://github.com/cvsz/livescan) | `incubating` | ยังไม่เก็บถาวร | owned | Purpose and legitimate scope review required |
| [cvsz/zspin](https://github.com/cvsz/zspin) | `incubating` | ยังไม่เก็บถาวร | owned | Purpose unconfirmed |

### upstream-ai-tooling

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/adk-python](https://github.com/cvsz/adk-python) | `reference` | ยังไม่เก็บถาวร | fork ของ `google/adk-python` | External/organization fork; validate local divergence and upstream license |
| [cvsz/agent-harness-generator](https://github.com/cvsz/agent-harness-generator) | `reference` | ยังไม่เก็บถาวร | fork ของ `ruvnet/metaharness` | External/organization fork; validate local divergence and upstream license |
| [cvsz/awesome-copilot](https://github.com/cvsz/awesome-copilot) | `reference` | ยังไม่เก็บถาวร | fork ของ `github/awesome-copilot` | External/organization fork; validate local divergence and upstream license |
| [cvsz/build-hours](https://github.com/cvsz/build-hours) | `reference` | ยังไม่เก็บถาวร | fork ของ `openai/build-hours` | External/organization fork; validate local divergence and upstream license |
| [cvsz/codex-universal](https://github.com/cvsz/codex-universal) | `reference` | ยังไม่เก็บถาวร | fork ของ `openai/codex-universal` | External/organization fork; validate local divergence and upstream license |
| [cvsz/ComfyUI](https://github.com/cvsz/ComfyUI) | `reference` | ยังไม่เก็บถาวร | fork ของ `Comfy-Org/ComfyUI` | External/organization fork; validate local divergence and upstream license |
| [cvsz/everything-claude-code](https://github.com/cvsz/everything-claude-code) | `reference` | ยังไม่เก็บถาวร | fork ของ `affaan-m/ECC` | External/organization fork; validate local divergence and upstream license |
| [cvsz/everything-gemini-code](https://github.com/cvsz/everything-gemini-code) | `reference` | ยังไม่เก็บถาวร | fork ของ `Jamkris/everything-gemini-code` | External/organization fork; validate local divergence and upstream license |
| [cvsz/free-claude-code](https://github.com/cvsz/free-claude-code) | `reference` | ยังไม่เก็บถาวร | fork ของ `Alishahryar1/free-claude-code` | External/organization fork; validate local divergence and upstream license |
| [cvsz/git-env-manager](https://github.com/cvsz/git-env-manager) | `reference` | ยังไม่เก็บถาวร | fork ของ `Jamkris/git-env-manager` | External/organization fork; validate local divergence and upstream license |
| [cvsz/one-api](https://github.com/cvsz/one-api) | `reference` | ยังไม่เก็บถาวร | fork ของ `shenald-dev/one-api` | External/organization fork; validate local divergence and upstream license |
| [cvsz/open-webui](https://github.com/cvsz/open-webui) | `reference` | ยังไม่เก็บถาวร | fork ของ `open-webui/open-webui` | External/organization fork; validate local divergence and upstream license |
| [cvsz/opencode](https://github.com/cvsz/opencode) | `reference` | ยังไม่เก็บถาวร | fork ของ `anomalyco/opencode` | External/organization fork; validate local divergence and upstream license |
| [cvsz/vscode](https://github.com/cvsz/vscode) | `reference` | ยังไม่เก็บถาวร | fork ของ `microsoft/vscode` | External/organization fork; validate local divergence and upstream license |
| [ZeaZDev/opencode](https://github.com/ZeaZDev/opencode) | `reference` | ยังไม่เก็บถาวร | fork ของ `anomalyco/opencode` | External/organization fork; validate local divergence and upstream license |
| [ZeaZDev/vscode](https://github.com/ZeaZDev/vscode) | `reference` | ยังไม่เก็บถาวร | fork ของ `microsoft/vscode` | External/organization fork; validate local divergence and upstream license |

### upstream-commerce

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/tiktok-shop-sdk](https://github.com/cvsz/tiktok-shop-sdk) | `reference` | ยังไม่เก็บถาวร | fork ของ `hsib19/tiktok-shop-sdk` | External/organization fork; validate local divergence and upstream license |
| [cvsz/tiktokshop-php](https://github.com/cvsz/tiktokshop-php) | `reference` | ยังไม่เก็บถาวร | fork ของ `EcomPHP/tiktokshop-php` | External/organization fork; validate local divergence and upstream license |

### upstream-examples

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/aioci-content-summary](https://github.com/cvsz/aioci-content-summary) | `reference` | ยังไม่เก็บถาวร | fork ของ `oracle-devrel/oci-content-summary` | External/organization fork; validate local divergence and upstream license |
| [cvsz/cloud-code-custom-samples-example](https://github.com/cvsz/cloud-code-custom-samples-example) | `reference` | ยังไม่เก็บถาวร | fork ของ `GoogleCloudPlatform/cloud-code-custom-samples-example` | External/organization fork; validate local divergence and upstream license |
| [cvsz/golang-samples](https://github.com/cvsz/golang-samples) | `reference` | ยังไม่เก็บถาวร | fork ของ `GoogleCloudPlatform/golang-samples` | External/organization fork; validate local divergence and upstream license |
| [cvsz/nodejs-docs-samples](https://github.com/cvsz/nodejs-docs-samples) | `reference` | ยังไม่เก็บถาวร | fork ของ `GoogleCloudPlatform/nodejs-docs-samples` | External/organization fork; validate local divergence and upstream license |
| [cvsz/python-docs-samples](https://github.com/cvsz/python-docs-samples) | `reference` | ยังไม่เก็บถาวร | fork ของ `GoogleCloudPlatform/python-docs-samples` | External/organization fork; validate local divergence and upstream license |

### upstream-other

| Repository | Lifecycle (ข้อเสนอ) | สถานะ GitHub | ที่มา | ขอบเขต/ข้อสังเกต |
|---|---|---|---|---|
| [cvsz/adminer](https://github.com/cvsz/adminer) | `reference` | ยังไม่เก็บถาวร | fork ของ `vrana/adminer` | External/organization fork; validate local divergence and upstream license |
| [cvsz/cars-for-sale-php-website](https://github.com/cvsz/cars-for-sale-php-website) | `reference` | ยังไม่เก็บถาวร | fork ของ `saku-xyz/cars-for-sale-php-website` | External/organization fork; validate local divergence and upstream license |
| [cvsz/mssql-jdbc](https://github.com/cvsz/mssql-jdbc) | `reference` | ยังไม่เก็บถาวร | fork ของ `microsoft/mssql-jdbc` | External/organization fork; validate local divergence and upstream license |
| [cvsz/phonegap-plugins](https://github.com/cvsz/phonegap-plugins) | `reference` | ยังไม่เก็บถาวร | fork ของ `purplecabbage/phonegap-plugins` | External/organization fork; validate local divergence and upstream license |
| [cvsz/rs-csv-importer](https://github.com/cvsz/rs-csv-importer) | `reference` | ยังไม่เก็บถาวร | fork ของ `hissy/rs-csv-importer` | External/organization fork; validate local divergence and upstream license |
| [cvsz/vesta](https://github.com/cvsz/vesta) | `reference` | ยังไม่เก็บถาวร | fork ของ `outroll/vesta` | External/organization fork; validate local divergence and upstream license |
| [ZeaZDev/iOS-Reverse-Tools](https://github.com/ZeaZDev/iOS-Reverse-Tools) | `reference` | ยังไม่เก็บถาวร | fork ของ `wilddylan/iOS-Reverse-Tools` | External/organization fork; validate local divergence and upstream license |
| [ZeaZDev/Microsoft-Activation-Scripts](https://github.com/ZeaZDev/Microsoft-Activation-Scripts) | `reference` | ยังไม่เก็บถาวร | fork ของ `massgravel/Microsoft-Activation-Scripts` | External/organization fork; validate local divergence and upstream license |
| [ZeaZDev/z-platform](https://github.com/ZeaZDev/z-platform) | `reference` | ยังไม่เก็บถาวร | fork ของ `cvsz/z-platform` | External/organization fork; validate local divergence and upstream license |

## ขั้นตอนถัดไป

1. Review/merge catalog refresh ผ่าน PR และ CI ตาม governance.
2. ตรวจ capability matrix, active refs, issues / PRs, consumers และ build contracts ของกลุ่ม strategic; ระบุ keeper และ migration boundaries.
3. เพิ่ม upstream declarations และ update policy สำหรับ forks พร้อมรักษาประวัติ.
4. ดำเนินการทีละ vertical slice ผ่าน signed PR, independent review, exact-head CI และ rollback.
5. การเปลี่ยน settings, visibility, archive, rename, transfer หรือ delete ต้องมีการอนุมัติแยกราย repo และสำรอง/ตรวจ evidence ก่อนดำเนินการ. ไม่ใช้ catalog เป็นคำสั่ง mutation.

See [cleanup backlog](cleanup-backlog.md), [visibility policy](work-areas-and-visibility.md), [repository policy](repository-policy.md), [Epic #16](https://github.com/cvsz/zeaz-meta/issues/16).
