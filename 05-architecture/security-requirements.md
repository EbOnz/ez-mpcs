# Security Requirements · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 5 — Solution Architecture |
| **ผู้จัดทำ** | เข็น - ตุ่นคุง (SolutionArchitect) |
| **วันที่** | 2026-12-24 |
| **Item** | #96 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/business-rules.md` (BR-SEC-01..06, BR-ACC-01..05, BR-DATA-05), `02-requirements/prd.md` (§5.1 SEC-01..08), `02-requirements/acceptance-criteria.md` (AC-SEC-01..06, AC-DATA-07, AC-VIEW-05, Gates G-A1..A4), `01-research/credential-management-research.md` (§3–§5/§8), `02-requirements/brd.md` (§6 C-1..C7, §8 R-1..R9), `03-ux/screen-inventory.md` (S01), `03-ux/sitemap.md` (§3–§4) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · **ไม่มี Source Code** (การควบคุม/นโยบาย = สเปค ไม่ใช่โค้ด) · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** (§8) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** (§9)
>
> **โครงเอกสาร:** §2 = "ห้ามทำ" 6 ข้อ (BR-SEC-01..06) เป็นข้อจำกัดทางออกแบบพร้อมการควบคุมจริง · §3 = Credential Vault · §4 = Least Privilege (บัญชี RPA) · §5 = Viewer Auth (SEC-08/OQ-4) + Open Redirect · §6 = RBAC + Data Protection + Audit · §7 = แมป Gate

---

## 1. หลักการความปลอดภัย (Security Principles)

| # | หลักการ | รายละเอียด | หลักฐาน |
|---|---|---|---|
| 1 | **Least Privilege** | บทบาทและบัญชีมีสิทธิ์เท่าที่จำเป็น — บัญชี RPA = Partner Admin เท่านั้น · ผู้ใช้ = ตามบทบาท | BR-ACC-03, SEC-03 |
| 2 | **Separation of Secrets** | Credentials/Session ของ Partner Center ไม่อยู่ใน DB/โค้ด/Repo — แยกใน Credential Vault | FR-DATA-07, BR-DATA-05, SEC-01 |
| 3 | **Session Reuse** | ถือ Session ที่ Login+MFA สำเร็จแล้ว — ไม่ Automate การ Login เอง (Microsoft บล็อก Automation ใต้ MFA) | C-1, BR-RPA-01, BR-SEC-02 |
| 4 | **Human-in-the-loop MFA** | MFA stays with the person — Operator ทำ MFA เมื่อ Session ตาย (ไม่เก็บ TOTP Seed ถ้าเลือกทางนี้) | Credential §3.3, BR-RPA-02 |
| 5 | **Read-only** | ไม่เขียนกลับ (write-back) ไปยัง Partner Center | FR-RPA-09, BR-RPA-09, C-5 |
| 6 | **Defense in Depth** | บังคับสิทธิ์ทั้ง UI (ซ่อน) + Server (403 จริง) · Encryption at Rest + ACL + Audit | AC-VIEW-05, G-A2, SEC-01/06/07 |
| 7 | **Monitoring from Day 1** | Alert ครบ 4 เงื่อนไข + Run Log/Health + Runbook (ไม่ใช่ Option) | C-2, REL-03, BR-RPA-03 |

---

## 2. "ห้ามทำ" 6 ข้อ (BR-SEC-01..06) → การควบคุมทางออกแบบ

> แหล่ง: `credential-management-research.md` §5.2 — Lead รับเป็นข้อจำกัดทางออกแบบที่ Phase 2 + **Phase 5 ต้องปฏิบัติตาม** (Credential §8) · ทดสอบได้ผ่าน AC-SEC-01..06 + G-A3

### BR-SEC-01 — ❌ ห้าม Hardcode รหัสผ่าน/TOTP Seed ในโค้ด/Config ที่ Commit

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Secret Provider Abstraction** | RPA Worker ไม่แตะ Secret ตรง — ขอ Session ผ่านอินเทอร์เฟซกลาง (Vault/DPAPI) → ไม่มีค่าลับในโค้ด/Config | Credential §4.2, SEC-02 |
| **Secret Scan ใน CI** | สแกนโค้ด/Config ที่ Commit หา Secret (รหัสผ่าน/Token/Seed) ก่อน Merge | AC-SEC-01 |
| **Config แยก Environment** | ค่าที่ไม่ลับ (ความถี่, Endpoint) อยู่ใน Config; ค่าลับอยู่ใน Vault เท่านั้น | MAINT-01 |
| **ตรวจสอบ** | AC-SEC-01 (Code/Config Review + Secret Scan) | G-A3 |

### BR-SEC-02 — ❌ ห้าม Login ใหม่ทุกครั้งที่รัน (เพิ่มความเสี่ยงถูกบล็อก + MFA prompts ซ้ำ)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Persistent Profile / `storageState` Reuse** | Login + MFA ครั้งเดียวด้วยคน (Headed) → บันทึก Session → RPA ใช้ซ้ำตามตาราง | C-1, BR-RPA-01, Credential §3.1, AC-RPA-01 |
| **ตรวจจับ Session หมดอายุ** | RPA ตรวจตอนเริ่มรัน → ถ้าหมด = Alert + Runbook (ไม่ลอง Login ซ้ำเอง) | FR-RPA-05, BR-RPA-02, AC-RPA-05 |
| **ตรวจสอบ** | AC-SEC-02 (Log/Network Inspection — ไม่มีการส่ง Credentials/MFA prompt ในรอบนั้น) | G-A3 |

### BR-SEC-03 — ❌ ห้ามใช้บัญชีส่วนบุคคลของ Staff แทน Dedicated Account

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Dedicated Service Account** | บัญชีเฉพาะของระบบ + บทบาท **Partner Admin เท่านั้น** (Least Privilege) | SEC-03, BR-RPA-07, BR-ACC-03, AC-SEC-03 |
| **ห้ามบัญชี Admin อื่น** | ผู้ใช้ ez-mpcs (Admin/Operator/Viewer) ไม่ผูกกับบัญชี Partner Center | BR-ACC-01, C-4 |
| **ตรวจสอบ** | AC-SEC-03 (Account Inspection — บัญชี Dedicated + บทบาท Partner Admin เท่านั้น) | G-A3 · **OQ-C2 ส่งเจ้าของ+IT** (A-5) |

### BR-SEC-04 — ❌ ห้ามปิด MFA / ยกเว้น Conditional Access โดยไม่คุยกับทีม Security

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **ไม่ Automate การ Login** | ใช้ Session Reuse (BR-SEC-02) → ไม่มีความจำเป็นต้องปิด MFA | C-1, Credential §3.4 (ไม่แนะนำ) |
| **MFA stays with the person** | Operator ทำ MFA เมื่อ Session ตาย (Human-in-the-loop) | BR-RPA-02, Credential §3.3 |
| **ตรวจสอบ** | AC-SEC-04 (CA Policy Review — ไม่มีการปิด MFA/ยกเว้น CA โดยไม่อนุมัติจากทีม Security) | G-A3 |

### BR-SEC-05 — ❌ ห้ามเก็บ Session File เป็น Plain Text / ใน Repo

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Encryption at Rest + ACL** | Session File ถูกเข้ารหัส + จำกัดสิทธิ์เฉพาะ Process ที่รัน RPA | SEC-01, BR-ACC-05, Credential §4.2 |
| **ห้าม Commit Git** | Session File ไม่อยู่ใน Repo (`.gitignore` + Secret Scan) | AC-SEC-05 |
| **ตัวเก็บ (OQ-C1/C4 ปิดแล้ว 2026-12-25)** | **Azure Key Vault** (Azure VM — ตัดสินแล้ว) · ทางเลือกเดิมที่ประเมินไว้: Windows DPAPI + ACL (On-prem) / HashiCorp Vault | Credential §4.1/§4.2 |
| **ตรวจสอบ** | AC-SEC-05 (File/Repo Inspection — ไม่เป็น Plain Text / ไม่อยู่ใน Repo) | G-A3 |

### BR-SEC-06 — ❌ ห้ามใช้ AADInternals ใน Production (MITRE ATT&CK S0677)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **ใช้เป็นการวิจัยเท่านั้น** | AADInternals ใช้เป็นหลักฐานการมีอยู่ของ Internal API เท่านั้น — ไม่อยู่ใน Production | C-6, SEC-05, BR-RPA-08 |
| **ตรวจสอบ** | AC-SEC-06 (Dependency/Code Review — ไม่มีการนำ AADInternals หรือโมดูลคล้ายกันมาใช้ใน Production) | G-A3 |

---

## 3. Credential Vault (Secret Store) — การออกแบบ

### 3.1 สิ่งที่ต้องเก็บ

| รายการ | ประเภท | หมายเหตุ |
|---|---|---|
| **Session File** (Persistent Profile / `storageState`) | Credentials | **Session File = Credentials** — ใครได้ = เข้าบัญชี Partner ได้ (Credential §4.2, R-3/R4) |
| (ถ้าเลือกทางเลือก TOTP) TOTP Seed | Long-lived Secret | เก็บใน Vault ที่เครื่อง RPA แตะไม่ได้ (Credential §3.2, NHS [17]) — **ไม่แนะนำ** ถ้าเลือกทาง (ก)/(ค) |

### 3.2 ตัวเก็บ (OQ-C1/C4 — ตัดสินแล้ว 2026-12-25: Azure VM + Azure Key Vault)

| ที่รัน RPA (OQ-C1) | ตัวเก็บ | การควบคุม | หลักฐาน |
|---|---|---|---|
| Azure VM / AKS | **Azure Key Vault** | Managed + Entra RBAC + Soft Delete/Purge Protection (7–90 วัน) | Credential §4.1 [4][5] |
| Windows On-prem เครื่องเดียว | **Windows DPAPI + ACL เครื่อง** | `CryptProtectData` ผูกเครื่อง/ผู้ใช้ — คนอื่นบนเครื่องเข้าไม่ได้ | Credential §4.1 [6] |
| องค์กรมี HashiCorp Vault อยู่แล้ว | **Vault KV v2** | Cloud-agnostic + Audit ในตัว (แต่หนักเกินสำหรับ Scrape 1 บัญชี + BSL 2023) | Credential §4.1 [7] |

> **OQ-C4 = เลื่อนตาม OQ-C1** — ออกแบบด้วย **Secret Provider Abstraction** (RPA Worker ขอ Session ผ่านอินเทอร์เฟซกลาง) → เปลี่ยนตัวเก็บได้โดยไม่แตะตรรกะ RPA (`system-architecture.md` §3.2/§6) · **อัปเดต (2026-12-25 — Item #98):** เจ้าของคอนเฟิร์มตามข้อเสนอ — **OQ-C1 = Azure VM · OQ-C4 = Azure Key Vault** (ตารางข้างบน = หลักฐานทางเลือกที่ประเมินไว้ — ตัวเก็บที่เลือก = Azure Key Vault) · Secret Provider Abstraction ยังคงใช้ได้ (เปลี่ยนตัวเก็บได้โดยไม่แตะตรรกะ RPA)

### 3.3 การเข้าถึง + Audit

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **เฉพาะ Process RPA** | ACL/สิทธิ์จำกัดเฉพาะ Process ที่รัน RPA — ผู้ใช้อื่น/เครื่องอื่น/Process อื่นเข้าไม่ได้ | SEC-01, BR-ACC-05 |
| **Audit ทุกครั้งที่ใช้** | บันทึกใคร/เมื่อไร/งานอะไร (`audit_log` — `database-erd.md` §4.3) | SEC-07, BR-ACC-04 · **ระดับ = OQ-C7 ส่งทีม Security** |
| **Rotation/Revoke** | ถ้าใช้ TOTP Seed → Rotation ตามรอบองค์กร · เมื่อสงสัยหลุด → Revoke + ทำใหม่ | Credential §4.2, R-4 |
| **ห้ามใน DB/Repo** | ไม่เก็บใน DB (FR-DATA-07/G-A4) · ไม่ Commit Git (BR-SEC-05) | AC-DATA-07, AC-SEC-05 |

---

## 4. Least Privilege — บัญชี RPA (BR-ACC-03 / SEC-03 / BR-RPA-07)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Dedicated Service Account** | บัญชีเฉพาะของระบบ — ไม่ผูกบุคคล (ลด R-6/R-8: คนลาออก/เปลี่ยน MFA = งานพัง) | SEC-03, BR-RPA-07, A-5, OQ-C2 |
| **บทบาท Partner Admin เท่านั้น** | ไม่ให้บทบาทอื่น (Least Privilege) | BR-ACC-03, AC-SEC-03 |
| **ระดับย่อยของบทบาท = Unknown (U-C5)** | "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full — ตรวจใน Entra/Partner Center | U-C5 |
| **IP คงที่** | ลดความเสี่ยงถูกบล็อก (Entra Identity Protection จับ Risky Sign-in จาก Datacenter IP) | R-1, U-C4 |
| **ไม่ Automate Login** | ถือ Session ที่ Login+MFA สำเร็จแล้ว (C-1) | BR-SEC-02 |
| **Read-only** | ไม่เขียนกลับ (C-5) | BR-RPA-09 |

---

## 5. Viewer Auth (SEC-08 — SSO Entra ID) + Open Redirect

### 5.1 SEC-08 — Viewer Auth = SSO Entra ID (OQ-4 ตอบแล้ว 2026-12-24, Item #98)

| ข้อกำหนด | รายละเอียด | หลักฐาน |
|---|---|---|
| **Auth ของ ez-mpcs เอง (ไม่ใช้ Partner Center)** | ผู้ใช้ไม่ต้องมีสิทธิ/บัญชี Partner Center (คุณค่าหลัก — BO-1/C-4) | FR-VIEW-01, AC-VIEW-01, G-A1 |
| **กลไก = SSO Entra ID (OIDC) — คอนเฟิร์มแล้ว** | ผู้ใช้ Login ด้วยบัญชีองค์กรผ่าน **Microsoft Entra ID (Authorization Code Flow)** — ez-mpcs ไม่จัดการรหัสผ่านผู้ใช้เอง · ดู `api-spec.md` §2 | OQ-4/OQ-UX-3 (Item #98), SEC-08 |
| **SEC-08 ตรงตามตัวอักษรแล้ว** | **ไม่มีรหัสผ่าน/TOTP ของผู้ใช้ในแอป/DB** — Credentials ทั้งหมดอยู่ที่คุณ Entra ID · "ไม่เก็บ Credentials ใน DB" (FR-DATA-07/BR-DATA-05) เป็นจริงแบบตัวอักษร (ไม่ต้องการตีความเพิ่มเติม) | SEC-08, FR-DATA-07, BR-DATA-05, G-A4 |
| **ไม่เก็บ Credentials ของ Partner Center ใน DB** | Credentials/Session ของ RPA → Credential Vault (แยก) | FR-DATA-07, BR-DATA-05, G-A4 |

**สิ่งที่ OQ-4 = SSO แก้ให้ (เทียบทางเลือก (ก) เดิม):**
- ~~ต้องเก็บ Password Hash ของผู้ใช้ใน DB~~ → **ไม่มีการเก็บรหัสผ่านผู้ใช้เลย** (ตรง SEC-08 แบบตัวอักษร)
- ~~ขอบเขต Password Reset/Invite เพิ่ม~~ → **ไม่มี Reset/Invite ในแอป** — ผู้ใช้ Provision ผ่าน Entra ID (ลดขอบเขต)
- **เงื่อนไขที่ต้องจัดเตรียม (IT/Entra):** Single Tenant · App Registration (Client ID/Secret, Redirect URI/Callback, Scope/Permissions) · **การจับคู่ Entra ID → บทบาทแอป** (Security Group/Claim vs ตาราง mapping — **OQ ใหม่** `api-spec.md` §8 ข้อ 10)

### 5.2 Open Redirect Guard (`?next=` — ใช้กับ OIDC Callback)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Route ภายในเท่านั้น** | `next` ต้องเป็น Relative Path ภายในโดเมน — ไม่รับ Absolute URL/External Domain · **ยังใช้ได้กับ `?next=` ของ OIDC callback** (เก็บเป้าหมายก่อน redirect ออกไป Entra แล้วใช้ตอน callback กลับ) | `screen-inventory.md` S01, `sitemap.md` §3, `api-spec.md` §2.3 |
| **ตรวจสิทธิ์ก่อน Redirect** | ผู้ใช้ (จาก Claim/Group ที่ยืนยันแล้ว) ต้องมีสิทธิ์เข้าถึงหน้านั้น → ไม่มี → ไป `/` หรือ `/403` (ไม่เปิดเผยว่าในหน้านั้นมีอะไร) | `sitemap.md` §4 |
| **ไม่ยืนยันการมีอยู่ของข้อมูล** | ข้อความ Error (เช่น callback ล้มเหลว) ไม่เปิดเผยรายละเอียด · `/403` ไม่เปิดเผยว่าในหน้านั้นมีอะไร | `screen-inventory.md` S01/S11 |

### 5.3 Session Management ของผู้ใช้ ez-mpcs

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **Session ของผู้ใช้** | สร้างจาก OIDC Callback (Token จาก Entra → Session cookie) · หมดอายุตามนโยบาย (ข้อเสนอลดอายุ + Refresh ตาม Entra) · Logout จากเมนูโปรไฟล์ (OQ-UX-5=(ก) — ไม่มีหน้า Profile) + (ถ้าต้องการ) End Session ที่ Entra | `api-spec.md` §2.3 |
| **บทบาทจาก Server (Claim/Group)** | บทบาท (Admin/Operator/Viewer) มาจาก **Claim/Group ของ Entra ID ที่ผ่านชั้น OIDC ฝั่ง Server** — ไม่เชื่อนี้จาก Client · การจับคู่ = OQ ใหม่ (`api-spec.md` §8 ข้อ 10) | FR-VIEW-05, G-A2 |
| **กันปิดบัญชี Adminสุดท้าย** | (ข้อเสนอ UX — `user-journey-flow.md` J8) — เมื่อ OQ-4 = SSO การปิดบัญชีอาจจัดการที่ Entra → นิยามกับทีม Implement | — |

---

## 6. RBAC + Data Protection + Audit

### 6.1 RBAC ฝั่ง Server (บังคับจริง — AC-VIEW-05 / G-A2)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **403 จริง ไม่ใช่แค่ซ่อน UI** | ทุก Endpoint ตรวจบทบาทฝั่ง Server — ซ่อนเมนูเป็นเพียง UX (ลดการสับสน) | FR-VIEW-05, BR-ACC-02, AC-VIEW-05, G-A2 |
| **Permission Matrix** | Admin = ทุกสิทธิ์ · Operator = ดูข้อมูล+Run Log/Health+Alert+Re-auth+**Manual Run (ค่าเริ่มต้นเปิด — OQ-UX-1 คอนเฟิร์มแล้ว Item #98)** · Viewer = อ่านอย่างเดียว | PRD §3, `api-spec.md` §4 |
| **Viewer ไม่รับ Alert** | Alert (Session/Failure/Stale/Validation) = Admin/Operator เท่านั้น | PRD §3, FR-MON-02 |
| **ไม่ Logout/ไม่บล็อกทั้งระบบ** | ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้ (S11 `/403?from=`) | `sitemap.md` §4, J9 |

### 6.2 Data Protection

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **DB Encryption at Rest** | ข้อมูล Partner ต้อง Encryption at Rest + Access Control ระดับบทบาท | SEC-06, R-7 |
| **ไม่มี Credentials ใน DB** | Credentials/Session → Credential Vault (แยก) | FR-DATA-07, BR-DATA-05, G-A4, AC-DATA-07 |
| **ไม่มี Multi-tenant** | ข้อมูลองค์กรเดียว (DR-01) — ไม่มีคอลัมน์ `org_id`/`tenant_id` | DR-01, BR-DATA-06, C-7 |
| **Transport Security** | (ข้อเสนอ — TLS/HTTPS ทั้งเว็บและ Internal API) | — |
| **Last-good-data** | RPA ล้มเหลว → ไม่ทับข้อมูลดีล่าสุด (ไม่ทำให้ข้อมูล "หาย") | BR-RPA-05, REL-01, G-M3 |

### 6.3 Audit Log (SEC-07 / BR-ACC-04)

| การควบคุม | รายละเอียด | หลักฐาน |
|---|---|---|
| **บันทึกการเข้าถึงข้อมูลละเอียดอ่อน** | ใคร/เมื่อไร/งานอะไร — สำหรับข้อมูล Partner + Secret | SEC-07, BR-ACC-04 |
| **ระดับ = OQ-C7 ส่งทีม Security** | (ก) เบา (Log การใช้งาน Secret) · (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ) | OQ-C7, Credential §6 |
| **ตาราง `audit_log`** | รองรับทั้งสองระดับ (เพิ่มคอลัมน์/ตารางได้) | `database-erd.md` §4.3 |

---

## 7. แมป Gate (G-A1..A4) — บังคับผ่านก่อน Implement

| Gate | เกณฑ์ | การควบคุมในเอกสารนี้ |
|---|---|---|
| **G-A1** | Viewer ใช้ระบบได้โดยไม่ต้องมีสิทธิ Partner Center (AC-VIEW-01) | §5.1 (Auth ของ ez-mpcs เอง) · BR-ACC-01 · C-4 |
| **G-A2** | Permission Matrix ถูกบังคับจริง (AC-VIEW-05) — Viewer เข้าหน้าจำกัดไม่ได้ | §6.1 (RBAC ฝั่ง Server, 403 จริง) · `api-spec.md` §4 |
| **G-A3** | "ห้ามทำ" 6 ข้อ (AC-SEC-01..06) ผ่านทั้งหมด | §2 (BR-SEC-01..06 → การควบคุม) |
| **G-A4** | ไม่มีการเก็บ Credentials ใน DB (AC-DATA-07) | §3 (Credential Vault) · §6.2 · `database-erd.md` §6 |

**AC ที่ทดสอบการควบคุมเหล่านี้:** AC-SEC-01..06 (Code/Config Review, Log/Network Inspection, Account Inspection, CA Policy Review, File/Repo Inspection, Dependency/Code Review) · AC-DATA-07 (DB Inspection) · AC-VIEW-01/05 (E2E/Security)

---

## 8. Open Questions (พร้อมทางเลือก + ข้อดี/เสีย)

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| 1 | ~~**OQ-4 / OQ-UX-3 — กลไก Auth**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **SSO Entra ID (OIDC)** — (ข) | **SEC-08 ตรงตามตัวอักษร** (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB) · ลดขอบเขต (ไม่มี Reset/Invite เอง) · แต่ต้องนิยามการจับคู่บทบาท (ข้อ 9) + IT จัดเตรียม App Registration | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — SSO Entra ID (OIDC)** |
| 2 | ~~**OQ-C1/C4 — ที่รัน RPA + Secret Store**~~ | ✅ **ตอบแล้ว (2026-12-25 — Item #98):** **(ก) Azure VM** → **OQ-C4 = Azure Key Vault** | ตรงบริบทองค์กรที่ใช้ Entra ID อยู่แล้ว · Key Vault = Managed + Entra RBAC + Soft Delete/Purge Protection · **เหลือ IT ยืนยันโครงสร้างพื้นฐาน Azure** | **เจ้าของ (คอนเฟิร์มแล้ว — ตามข้อเสนอ)** | **ปิด — Azure VM + Azure Key Vault** |
| 3 | ~~**OQ-C2/C3 — บัญชี RPA + MFA method**~~ | ✅ **ตอบแล้ว (2026-12-25 — Item #98):** **C2 = (ก) Dedicated Service Account** · **C3 = (ข) Push Notification + Human-in-the-loop** | Least Privilege + ไม่ผูกบุคคล (เลี่ยง R-7/R-8) · ไม่เก็บ MFA Secret (ตรง BR-RPA-02) · **เหลือ IT สร้างบัญชี + บทบาท Partner Admin + ยืนยันนโยบาย MFA** | **เจ้าของ (คอนเฟิร์มแล้ว — ตามข้อเสนอ)** | **ปิด — Dedicated Account + Push+HITL** |
| 4 | **OQ-C5 — Operator + สำรอง** | (ก) 1 คน + Runbook · (ข) 2 คน (แนะนำ — ลด R-6) | (ข) ปลอดภัยกว่าแต่ต้องมีคน 2 คน | **เจ้าของ** | **เปิด — ส่งเจ้าของ** |
| 5 | **OQ-C6 — ยอมรับความเสี่ยง R-4 (ถูกบล็อก/Terms)** | (ก) ยอมรับ + แผนสำรอง (แนะนำ — ตรง #73) · (ข) ขอความชัดเจนจาก Microsoft ก่อน | (ก) ไปต่อได้เร็ว · (ข) ปลอดภัยกว่าแต่รอ | **เจ้าของ (ยืนยันซ้ำ)** | **เปิด — ส่งเจ้าของ** |
| 6 | **OQ-C7 — ระดับ Audit/Logging** | (ก) เบา (Log การใช้งาน Secret) · (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ) | (ข) ปลอดภัยกว่าแต่เพิ่มงาน | **ทีม Security** | **เปิด — ส่งทีม Security** |
| 7 | **FR-MON-06 — ช่องทาง Alert ภายนอก** | (ก) Display-only ในแอป (OQ-UX-10=(ข)) · (ข) เพิ่ม Email/Teams | (ก) ตรงการคอนเฟิร์มเจ้าของ · (ข) Operator รู้ทันทีแต่เพิ่มการดูแล | **เจ้าของ + IT** (ยืนยันใน Phase 5) | **เปิด** |
| 8 | **OQ-UX-9 — Runbook ลิงก์ Wiki/SharePoint** | (ก) ลิงก์ภายนอก (สมมติฐานทำงาน) · (ข) หน้าในแอป | (ก) คงที่เดียว + ทีมอัปเดตตาม MFA (R-8) · (ข) เข้าถึงได้แม้ Wiki ล่ม | **ทีมดูแล/IT** (ยืนยัน) | **เปิด — สมมติฐานทำงาน** |
| 9 | **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer)** (OQ ใหม่ — จาก OQ-4 = SSO) | (ก) Security Group/Claim ใน Entra ID (รวมศูนย์ที่ IdP) · (ข) ตาราง mapping ในแอป (`user.role`) | (ก) รวมศูนย์ที่ Entra + Onboard ผ่านกลุ่ม · (ข) ยืดหยุ่น+ไม่ขึ้นกับ Entra แต่ต้องดูแลในแอป · **กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์ + Least Privilege (BR-ACC-03)** | **ทีม Implement/IT** (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement/IT** |

---

## 9. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ | กระทบ |
|---|---|---|---|
| U-C1/U-R2 | อายุ Session ของ Partner Center Dashboard | Spike S1 (G-S1) — รันซ้ำ 7 วัน | BR-SEC-02, ความถี่, Stale |
| U-C2/U-D7 | Bot Detection / Rate Limit บล็อก RPA หรือไม่ | Spike S4 (G-S4) | R-1, OQ-C6 |
| U-C3/U-R6 | MAICPP Terms of Use อนุญาต/ห้าม Automation อย่างไร | อ่านเอกสาร + ถามฝ่ายกฎหมาย | R-4, OQ-C6 |
| U-C4 | Entra Identity Protection Flag การ Login จาก IP เครื่อง RPA หรือไม่ | ทดสอบกับ IT + ดู Sign-in Logs | R-1 |
| U-C5 | บทบาท "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full | ตรวจบทบาทใน Entra / Partner Center | §4 (Least Privilege) |
| U-C6 | "Persistent browser session" policy เปิดอยู่ในองค์กรหรือไม่ | ถาม IT | อายุ Session (BR-SEC-02) |
| U-UI-1 | ค่า `renewal_status` จริง | ยืนยันกับ Dashboard จริง | `database-erd.md` §2.1 |
| — | TLS/HTTPS นโยบายองค์กร | ถามทีม IT/Security | §6.2 |
| — | **เงื่อนไข App Registration/Permissions ใน Entra ID** (Client ID/Secret, Redirect URI/Callback, Scope) — Single Tenant (คอนเฟิร์มแล้ว) | ทีม IT/Entra จัดเตรียม | §5.1, `api-spec.md` §2.2 |
| — | **การจับคู่ Entra ID → บทบาทแอป** (Security Group/Claim vs ตาราง mapping) | ทีม Implement/IT นิยาม (§8 ข้อ 9) | §5.3, `database-erd.md` §4.1 |

---

## 10. สรุปการแมป → เอกสารคู่กัน

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| BR-SEC-01..06 → การควบคุม (§2) | `system-architecture.md` (§2–§3), Phase 6 (G-A3, AC-SEC-*) |
| Credential Vault (§3) | `system-architecture.md` (§3), OQ-C1..C7 |
| Least Privilege — บัญชี RPA (§4) | `database-erd.md` (§6), OQ-C2 |
| Viewer Auth + Open Redirect (§5) | `api-spec.md` (§2), OQ-4 |
| RBAC + Data Protection + Audit (§6) | `api-spec.md` (§4), `database-erd.md` (§4.3/§6), G-A2/G-A4 |
| แมป Gate (§7) | Phase 6 (Quality & Roadmap) |

---

## 11. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว — **ผ่าน** · BR-SEC-01..06 แมปเป็นการควบคุมจริงทุกข้อ + AC-SEC-01..06 · Credential Vault (Secret Provider Abstraction) · Least Privilege (บัญชี RPA = Partner Admin เท่านั้น) · ป้องกัน Open Redirect · แมป Gate G-A1..A4 · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead รับ:**
- รับ Security Requirements เป็นฐาน Blueprint (การควบคุม + Gates)
- **การตีความ SEC-08 = ขอบเขตเจ้าของผ่าน OQ-4** — ถ้า (ก) Username/Password เจ้าของต้องคอนเฟิร์มว่า "ไม่เก็บ Credentials ใน DB" ตีความเฉพาะ Partner Center credentials + รับขอบเขต Password Reset ที่เพิ่ม · ถ้า (ข) SSO Entra ID SEC-08 ตรงตามตัวอักษร
- รับ OQ Routing (§8): เจ้าของ+IT = OQ-C1/C2/C3/C5/C6/C7 · ทีม Implement = กลไก Internal API Auth

**รับเข้า Blueprint:** BR-SEC controls + G-A1..A4 = Phase 6 (QA — ทดสอบ AC-SEC-*) · การเลือก Vault = OQ-C1 (เจ้าของ+IT)

> **อัปเดต (2026-12-25 — เจ้าของคอนเฟิร์มตามข้อเสนอ, Item #98):** **OQ-C1 = Azure VM · OQ-C2 = Dedicated Service Account · OQ-C3 = Push + Human-in-the-loop · OQ-C4 = Azure Key Vault** ปิดแล้ว — ดู §3.2 + §8 ข้อ 2/3 · เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี Dedicated + บทบาท Partner Admin · ยืนยันนโยบาย MFA · **ยังเปิด:** OQ-C5/C6/C7 · FR-MON-06 · OQ-UX-9

---

*จบเอกสาร Security Requirements · Phase 5 — Solution Architecture · ผู้จัดทำ: เข็น - ตุ่นคุง (SolutionArchitect) · 2026-12-24 · Item #96*