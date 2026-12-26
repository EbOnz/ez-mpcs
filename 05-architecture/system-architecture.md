# System Architecture · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 5 — Solution Architecture |
| **ผู้จัดทำ** | เข็น - ตุ่นคุง (SolutionArchitect) |
| **วันที่** | 2026-12-24 |
| **Item** | #96 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` (§1–§6), `02-requirements/business-rules.md` (BR-ST/CS/RPA/ACC/SEC/DATA, DR-01..05), `02-requirements/acceptance-criteria.md` (AC-*, Gates G-S/G-D/G-A/G-M), `02-requirements/brd.md` (§4–§10), `01-research/rpa-tooling-research.md` (§6/§9), `01-research/credential-management-research.md` (§3–§5/§8), `01-research/dashboard-structure-research.md`, `03-ux/sitemap.md`, `03-ux/screen-inventory.md`, `04-ui/wireframes.md`, `04-ui/component-specs.md` |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** (แผนภาพ/สคีมา/โครงสร้าง = สเปค ไม่ใช่โค้ด) · ทุกข้อสรุปทางเทคนิคมีหลักฐานอ้างอิง (FR/BR/DR/AC/SC/Research) · จุดที่ไม่ชัด → **Open Questions** (§8) พร้อมทางเลือก + ข้อดี/ข้อเสีย · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** (§9)
>
> **การตัดสินใจที่คอนเฟิร์มแล้ว (ใช้ต่อ — ไม่เปิดซ้ำ):** DR-01/A-1 = ข้อมูลขององค์กรเราเท่านั้น (ไม่มี Multi-tenant) · DR-05 = RPA route directly · **OQ-4/OQ-UX-3 = เจ้าของตัดสินใจแล้ว (2026-12-24, Item #98): Auth ผู้ใช้ดูข้อมูล = SSO Entra ID (OIDC)** — SEC-08 ตรงตามตัวอักษร (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB) · OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (ข) แสดงเตือนบน UI (BR-ST-03) — **ไม่ออกแบบ Push Alert Center** (Item #93 = Done) · OQ-UI-1..5 = Lead ตัดสินแล้ว (ทุกข้อ (ก)) · OQ-UX-1..8 = Lead ตัดสินแล้ว (ดู `sitemap.md` §8, `user-journey-flow.md` §10) · **OQ-R5 = รายสัปดาห์ · OQ-D4 = เก็บรายหมวด · OQ-D5 = เก็บใน DB · OQ-D6 = Snapshot รายวัน · OQ-UX-1 = เปิด (เจ้าของ 2026-12-24, Item #98)** · **OQ ใหม่จาก OQ-4:** การจับคู่ Entra ID → บทบาทแอป (Security Group/Claim vs ตาราง mapping) — เลื่อนทีม Implement/IT (§8 ข้อ 11)

---

## 1. ภาพรวมระบบ (System Overview)

**ez-mpcs** = ระบบกลางที่ถือ Session ของบัญชี Partner Admin ขององค์กร → ดึงข้อมูล Microsoft Partner Center (Specialization topic) ผ่าน RPA → พักลง DB → ผู้มีส่วนได้ส่วนเสียดูได้ผ่านเว็บ **โดยไม่ต้องมีสิทธิ Partner Center** (BO-1/C-4 — คุณค่าหลักของระบบ)

**ขอบเขตข้อมูล:** Partner Organization เดียวเท่านั้น (DR-01/A-1 คอนเฟิร์มแล้ว — ไม่มี Multi-tenant; BR-DATA-06/C-7)

### 1.1 ส่วนประกอบหลัก (5 ส่วน)

| # | ส่วนประกอบ | หน้าที่ | หลักฐาน |
|---|---|---|---|
| 1 | **RPA Worker** (Scrape Engine) | Playwright + Persistent Profile → เปิด Partner Center → Scrape/รับข้อมูล 6 Pathways + ~27 Specializations | A-2 (RPA Research §6.1/§9), FR-RPA-01..10 |
| 2 | **Scheduler** | กำหนดเวลา/ความถี่การรัน (กำหนดค่าได้ — A-6; **ค่าเริ่มต้น = รายสัปดาห์ — OQ-R5 คอนเฟิร์มแล้ว Item #98**) + Manual Run (OQ-UX-1 = (ก) — Operator รันได้ ค่าเริ่มต้นเปิด, Item #98) | FR-RPA-01, PRD §3 |
| 3 | **Credential Vault** | เก็บ/ให้ Session File ( = Credentials) แยกจาก DB และเครื่องอื่น — ตัวเก็บตาม OQ-C1 | FR-DATA-07, Credential §4.2, BR-SEC-01..06 |
| 4 | **Web App** (Frontend + Backend API + DB) | Viewer ตามบทบาท (Admin/Operator/Viewer) — 11 หน้า S01–S11 + RBAC ฝั่ง Server · **Auth = SSO Entra ID (OIDC)** — Entra ID เป็น **IdP** ของผู้ใช้ (OQ-4 = Item #98) | FR-VIEW-01..08, PRD §3, `sitemap.md`, `wireframes.md`, OQ-4 (Item #98) |
| 5 | **Monitoring/Alert** (ใน Web App + RPA Worker) | ตรวจ 4 เงื่อนไข Alert (Session/Failure/Stale/Validation) + Run Log/Health + Freshness | FR-MON-01..06, BR-RPA-03, C-2/REL-03 |

### 1.2 Data Flow (ระดับสูง)

**การไหลของข้อมูล RPA (Scrape → Store → View):**

```
[Scheduler (ความถี่กำหนดค่าได้ — A-6; ค่าเริ่มต้น = รายสัปดาห์, Item #98)]  [Manual Run — S08 "Run Now" (OQ-UX-1=(ก) — Operator รันได้)]
        ↓                                              ↓
[RPA Worker: Playwright + Persistent Profile] ← [Credential Vault: Session File (Encryption at Rest + ACL)]
        ↓ (Session ยังอยู่ → ไม่ Login ใหม่ — BR-RPA-01/BR-SEC-02)
[เปิดหน้า Membership → Solutions Partner / Specializations]
        ↓
[Scrape DOM + Network Interception สำรอง (A-4 — ตัดสินหลัง Spike S2/G-S2)]
        ↓
[Schema Validation (FR-RPA-04/BR-RPA-04 — ไม่ผ่าน = ไม่เก็บ + Alert FR-MON-04)]
        ↓ (ผ่าน)                                          ↓ (ไม่ผ่าน)
[Store ลง DB + Snapshot เปลี่ยนแปลง (FR-DATA-04)]     [คง Last-good-data (BR-RPA-05/REL-01/G-M3)]
        ↓                                              ↓
[Run Metadata ทุกครั้ง (FR-RPA-08/BR-RPA-10)]         [Alert (FR-MON-01..04) → Display-only ใน UI (OQ-UX-10=(ข))]
        ↓
[Viewer Web App (Role-based) + Freshness Bar (FR-VIEW-07/BR-DATA-04)]
```

**การ Login ของผู้ใช้ดูข้อมูล (OIDC — OQ-4 = SSO Entra ID, Item #98):**

```
[ผู้ใช้เปิด S01] → [กด "Login ด้วย Microsoft"] → [Redirect ไป Microsoft Entra ID (Authorize)]
        ↓
[ผู้ใช้ Login + MFA ที่ Entra ID (IdP)] → [Entra callback กลับมาที่ /api/auth/callback (code)]
        ↓
[ez-mpcs แลก code เป็น Token → ตรวจ Claim/Group → จับคู่บทบาท (Admin/Operator/Viewer)]
        ↓
[สร้าง Session (cookie) → redirect ไป ?next= (ผ่าน Open Redirect Guard)] → [ดูข้อมูลตามสิทธิ์ (RBAC 403 ฝั่ง Server)]
```

> **IdP = Microsoft Entra ID ขององค์กร** (Single Tenant — คอนเฟิร์มแล้ว) · ez-mpcs **ไม่เก็บรหัสผ่าน/TOTP ของผู้ใช้** (SEC-08 ตรงตามตัวอักษร) · **การจับคู่ Entra ID → บทบาทแอปยังต้องนิยาม** (Security Group/Claim ใน Entra หรือตาราง mapping — §8 ข้อ 11) · เงื่อนไข App Registration/Permissions ที่ IT ต้องจัดเตรียม = §8 ข้อ 11

**หลักการแกนกลาง:** RPA Worker เป็น **ส่วนประกอบแยก Deploy ได้ (separate deployable)** — รันบนเครื่อง/VM ใดก็ได้ที่ OQ-C1 ตัดสิน (On-prem Windows หรือ Azure VM) โดยคุยกับ (ก) Credential Vault (ดึง Session ตอนรัน) และ (ข) Backend API/DB (เขียนข้อมูล+Run Metadata) — Web App ไม่ต้องรู้รายละเอียดการ Scrape ( Adapter Layer — REL-05: อนาคตเปลี่ยนเป็น API ทางการได้โดยไม่แตะส่วนอื่น) · ชั้น Auth เป็น **OIDC/Entra ID** แต่คง **Auth Abstraction** ไว้ (เปลี่ยน IdP ได้โดยไม่แตะ Endpoint/Permission Matrix — `api-spec.md` §2)

---

## 2. RPA Worker (Scrape Engine)

### 2.1 เครื่องมือ + Runtime (สมมติฐานหลัก A-2/A-3)

| รายการ | ค่า | หลักฐาน |
|---|---|---|
| Framework | **Playwright** (Auto-waiting, `storageState`/Persistent Context, Trace Viewer) | RPA Research §6.1 (Lead รับเป็นสมมติฐาน A-2) |
| Runtime | **TypeScript/Node** (สมมติฐาน A-3 — ยืนยันกับทีม Dev ใน Phase 5) | RPA Research §9 (OQ-R2) |
| แนวทางรับข้อมูล | **Scrape DOM เป็นหลัก + Network Interception สำรอง** (A-4) — ตัดสินทางสุดท้ายหลัง **Spike S2 (G-S2)** เห็น Endpoint จริง | RPA Research §9 (OQ-R6), FR-RPA-10, U-D2/U-D3 |
| เงื่อนไขผ่านก่อน Implement | **Spike S1–S4 (G-S1..S4)** ต้องผ่านก่อน — อายุ Session, Endpoint จริง, Playwright vs Selenium, Bot Detection | AC §3.1, A-2 |

### 2.2 Pipeline ต่อ 1 รอบการรัน (Scrape → Parse → Validate → Store)

| ขั้น | การทำงาน | กติกา/หลักฐาน |
|---|---|---|
| 0. **Acquire Session** | ดึง Session File จาก Credential Vault → โหลดเข้า Persistent Context | FR-DATA-07, SEC-01, BR-ACC-05 (เฉพาะ Process RPA เข้าถึงได้) |
| 1. **Scrape** | เปิดหน้า Membership → Solutions Partner (6 Pathways) + Specializations (~27) — ใช้ Session เดิม **ไม่ Login ใหม่** | FR-RPA-01/02/03, BR-RPA-01/BR-SEC-02, AC-RPA-01/02/03 |
| 2. **Parse + Alias Map** | แปลงข้อมูลดิบ → โครงสร้างมาตรฐาน + Map ชื่อเก่า-ใหม่ (เก็บทั้งสองชื่อ) | FR-RPA-07, BR-RPA-06, DR-04, AC-RPA-07 |
| 3. **Validate** | Schema Validation: โครงสร้าง/ฟิลด์บังคับ/ช่วงค่า (เช่น คะแนน 0–100, สถานะตามค่าที่กำหนด BR-ST-01) | FR-RPA-04, BR-RPA-04, MAINT-03, AC-RPA-04 |
| 4. **Store** | ผ่าน → เขียน Designation/Specialization + **Snapshot เมื่อสถานะเปลี่ยน** + Run Metadata; ไม่ผ่าน → **ไม่เก็บ** + Alert + คงข้อมูลดีล่าสุด | FR-DATA-01..06, FR-RPA-06/08, BR-RPA-04/05, AC-DATA-01..06, AC-RPA-04/08 |
| 5. **Report** | ส่งผลลัพธ์รอบ (สำเร็จ/ล้มเหลว/บางส่วน) + เหตุการณ์ Alert เข้าระบบ Monitoring | FR-MON-01..04, BR-RPA-03, AC-MON-01..04 |

**กติกาข้ามขั้น:**
- **Retry + Backoff + Idempotent** — รันซ้ำไม่เกิดข้อมูลซ้ำ/เสีย (REL-02, BR-RPA-11)
- **Read-only** — ไม่มีการเขียนกลับ (write-back) ไปยัง Partner Center (FR-RPA-09, BR-RPA-09, C-5, AC-RPA-09)
- **Last-good-data** — ล้มเหลว/Validation ไม่ผ่าน → **ห้ามทับข้อมูลดีล่าสุด** (FR-RPA-06, BR-RPA-05, REL-01, G-M3)
- **แยก Selector/Config ออกจากตรรกะ** — Dashboard เปลี่ยนบ่อย → แก้ที่ Config ไม่ต้องแก้โค้ด (MAINT-01, R-5)
- **Trace Viewer/Video** ช่วยดีบักเมื่อ UI เปลี่ยน (MAINT-02)
- **บัญชี Dedicated เท่านั้น** — ห้ามบัญชีส่วนบุคคล (BR-RPA-07, SEC-03, AC-SEC-03; OQ-C2 ส่งเจ้าของ+IT)
- **ห้าม AADInternals ใน Production** (SEC-05, BR-SEC-06, C-6, AC-SEC-06)

### 2.3 Session Management (แกนกลางความเสถียร)

1. **Login + MFA ครั้งเดียวด้วยคน (Operator, Headed)** → บันทึก Session (Persistent Profile หรือ `storageState`) → RPA ใช้ซ้ำตามตาราง — **ห้าม Login ใหม่ทุกครั้งที่รัน** (BR-RPA-01/BR-SEC-02, Credential §3.1, C-1)
2. **Session หมดอายุ → ตรวจจับ + Alert + Runbook Re-auth (Human-in-the-loop)** — Operator Login+MFA ใหม่ 1 ครั้ง → Session ใหม่ถูกบันทึก (BR-RPA-02, FR-RPA-05, Credential §3.3, AC-RPA-05)
3. **Runbook** = เอกสารภายนอก (Wiki/SharePoint) — **สมมติฐานทำงาน (OQ-UX-9=(ก)) — ยืนยันกับทีมดูแล/IT ใน Phase 5** (R-6/R-8)
4. **อายุ Session จริง = Unknown (U-R2/C1)** → Spike S1 (G-S1) ต้องวัดก่อน — กระทบความถี่ที่ปลอดภัย (R-1/R-2)

### 2.4 Scheduler + Manual Run

- **ตามตาราง:** ความถี่ **กำหนดค่าได้ (A-6)** — **ค่าเริ่มต้น = รายสัปดาห์ (OQ-R5 คอนเฟิร์มแล้ว — เจ้าของ 2026-12-24, Item #98; สมดุลความสด vs ความเสี่ยงถูกบล็อก R-1)** → ออกแบบเป็นค่ากำหนดใน Settings (S09) ไม่ Hardcode
- **Manual Run:** ปุ่ม "Run Now" บน Health (S08) + สลับใน RPA Settings (S09) — OQ-UX-1 = (ก) (Lead ตัดสินแล้ว) · **ค่าเริ่มต้นสิทธิ์ Operator = เปิด (คอนเฟิร์มแล้ว — เจ้าของ 2026-12-24, Item #98)** (PRD §3 "✓*" → ✓)
- **เงื่อนไข Alert "ข้อมูลไม่สด" (FR-MON-03)** ผูกกับความถี่ที่กำหนด (BR-RPA-03 ง) — เปลี่ยนความถี่ → เปลี่ยนเกณฑ์ Stale ตามด้วย (ออกแบบให้คำนวณจากค่าที่กำหนด ไม่ใช่ค่าคงที่) · **ค่าเริ่มต้นปัจจุบัน = รายสัปดาห์ (Item #98)** → เกณฑ์ Stale คำนวณจากกรอบรายสัปดาห์

---

## 3. Credential Vault (Secret Store)

### 3.1 หลักการ

| ข้อ | รายละเอียด | หลักฐาน |
|---|---|---|
| **Session File = Credentials** | ใครได้ Session File = เข้าบัญชี Partner ได้ → ต้องEncryption at Rest + ACL | Credential §4.2, SEC-01, BR-SEC-05, R-3/R4 |
| **ห้ามเก็บใน DB** | Credentials/Session (Partner Center) ไม่เข้า DB — แยก Store | FR-DATA-07, BR-DATA-05, G-A4, AC-DATA-07 |
| **ห้าม Hardcode** | รหัสผ่าน/TOTP Seed ไม่อยู่ในโค้ด/Config ที่ Commit | SEC-02, BR-SEC-01, AC-SEC-01 |
| **ห้าม Plain Text / ใน Repo** | Session File ไม่ถูก Commit, ไม่เก็บ Plain Text | BR-SEC-05, AC-SEC-05 |
| **Audit** | บันทึกทุกครั้งที่ใช้ Secret (ใคร/เมื่อไร/งานอะไร) | SEC-07, BR-ACC-04 (ระดับ = OQ-C7 ส่งทีม Security) |

### 3.2 ตัวเก็บ (OQ-C1/C4 — ตัดสินแล้ว 2026-12-25: Azure VM + Azure Key Vault)

> **การตัดสินใจ (2026-12-25 — เจ้าของคอนเฟิร์มตามข้อเสนอ, Item #98):** **OQ-C1 = (ก) Azure VM** · **OQ-C4 = Azure Key Vault** — องค์กรใช้ Entra ID อยู่แล้ว → Key Vault เชื่อมต่อ Entra RBAC ได้ตามธรรมชาติ · **เหลืองาน IT:** ยืนยันว่าองค์กรมี Azure/Microsoft 365 สำหรับ Infrastructure · ตารางด้านล่าง = หลักฐานทางเลือกที่ประเมินไว้

| ที่รัน RPA (OQ-C1) | ตัวเก็บที่แนะนำ | เหตุผล | หลักฐาน |
|---|---|---|---|
| Azure VM / AKS | **Azure Key Vault** | Managed + Entra RBAC + Soft Delete/Purge Protection | Credential §4.1/§4.2 [4][5] |
| Windows On-prem เครื่องเดียว | **Windows DPAPI + ACL เครื่อง** | ผูกเครื่อง — คนอื่นเข้าไม่ได้, ไม่ต้องมี Infrastructure | Credential §4.1/§4.2 [6] |
| องค์กรมี HashiCorp Vault อยู่แล้ว | **Vault KV v2** | ใช้ของที่มี + Audit ในตัว (แต่หนักเกินสำหรับ Scrape 1 บัญชี) | Credential §4.1 [7] |

> **OQ-C4 (Secret Store) = เลื่อนตาม OQ-C1** — ออกแบบโดยมี **Secret Provider Abstraction** (RPA Worker ขอ Session ผ่านอินเทอร์เฟซกลาง) → เปลี่ยนตัวเก็บได้โดยไม่แตะตรรกะ RPA (หลักเดียวกับ Adapter Layer — REL-05)

### 3.3 การเข้าถึง (Least Privilege)

- เฉพาะ **Process ที่รัน RPA** เข้าถึง Session File ได้ (SEC-01, BR-ACC-05) — ผู้ใช้อื่น/เครื่องอื่น/Process อื่นเข้าไม่ได้
- บัญชี RPA = **Dedicated Service Account + บทบาท Partner Admin เท่านั้น** (SEC-03, BR-RPA-07, BR-ACC-03, AC-SEC-03) — OQ-C2 ปิดแล้ว (2026-12-25 — Dedicated Account คอนเฟิร์ม) รอดำเนินการโดย IT สร้างบัญชี; ระดับย่อยของบทบาท (Read-only?) = **Unknown (U-C5)**
- **ห้ามปิด MFA / ยกเว้น Conditional Access** โดยไม่คุยกับทีม Security (SEC-04, BR-SEC-04, AC-SEC-04)

---

## 4. Web App (Frontend + Backend API + DB)

### 4.1 โครงสร้าง (ตาม Phase 3–4 ที่รีวิวผ่านแล้ว)

| ชั้น | เนื้อหา | อ้างอิง |
|---|---|---|
| **Frontend** | 11 หน้า S01–S11 + App Shell (Header/เมนู/Freshness Bar/Alert Banner) + คอมโพเนนต์ K01–K12 · Desktop-first + Responsive (OQ-UI-2=(ก)) · UI ไทย + ศัพท์ทางการ Partner Center เป็นอังกฤษ (OQ-UI-3=(ก)) · Light only (OQ-UI-5=(ก)) | `sitemap.md` §2–§3, `screen-inventory.md` §2, `wireframes.md`, `component-specs.md` |
| **Backend API** | REST/JSON — Endpoint ต่อหน้า (ดู `api-spec.md`) · **RBAC ฝั่ง Server (403 จริง)** · Auth = SSO Entra ID (OIDC — OQ-4 Item #98) | `api-spec.md`, FR-VIEW-05, AC-VIEW-05, G-A2, OQ-4 (Item #98) |
| **DB** | Data Model ตาม `database-erd.md` — Designation/Specialization/Alias/Run/Snapshot/Alert/User/Settings/Audit · **ไม่มี Credentials ใน DB** (FR-DATA-07) | `database-erd.md`, PRD §6.1 |

### 4.2 บทบาท + สิทธิ์ (กรอบเริ่มต้น — PRD §3)

| บทบาท | สิทธิ์หลัก | หน้า |
|---|---|---|
| **Admin** | ทุกสิทธิ์ + จัดการผู้ใช้/บทบาท + ตั้งค่า RPA + Run Log/Health | S01–S10 |
| **Operator** | ดูข้อมูล + Run Log/Health + รับ Alert + Re-auth + **Manual Run (ค่าเริ่มต้นเปิด — Item #98)** | S01–S08 |
| **Viewer** | อ่านอย่างเดียว (Data Hub) | S01–S06 |

- **บังคับทั้ง UI (ซ่อนเมนู/ลิงก์) และ Server (403 จริง → S11 `/403?from=`)** — AC-VIEW-05, G-A2, `sitemap.md` §4
- **OQ-4 = SSO Entra ID (ตอบแล้ว — Item #98):** ผู้ใช้ Login ด้วยบัญชีองค์กรผ่าน Entra ID (OIDC) — บทบาท (Admin/Operator/Viewer) มาจาก **Claim/Group ของ Entra ที่ผ่านชั้น OIDC ฝั่ง Server** · **การจับคู่ Entra ID → บทบาทแอปยังต้องนิยาม** (Security Group/Claim ใน Entra หรือตาราง mapping — §8 ข้อ 11) · โครงสร้างบทบาท 3 ระดับเป็นกรอบเริ่มต้นตาม PRD §3 (ไม่เปลี่ยน) — ดู `api-spec.md` §2

### 4.3 Data Freshness Pipeline (FR-VIEW-07 / BR-DATA-04 / SC-5)

1. **เก็บ:** `last_updated` ต่อเอ็นทิตี้ (Designation/Specialization) + เวลา Scrape สำเร็จล่าสุดของระบบ (จาก Run Metadata)
2. **คำนวณ:** สถานะ RPA = **สำเร็จ / ล้มเหลว / ค้าง** (ค้าง = ไม่มีรอบสำเร็จภายในช่วงที่คาดหวังตามความถี่ที่กำหนด — FR-MON-03)
3. **แสดง:** **Freshness Bar (K01/K07) ทุกหน้าข้อมูล** — "อัปเดตล่าสุดเมื่อ ... · สถานะ RPA: ..." · Banner เด่นเมื่อล้มเหลว/ค้าง (OQ-UX-8=(ข))
4. **เมื่อ RPA ล้มเหลว:** Viewer ยังเห็นข้อมูลดีล่าสุด + Freshness บอกสถานะชัด (G-M3, J10) — **ไม่พังทั้งระบบ**

### 4.4 Alert/Monitoring (FR-MON-01..06) — Display-only ตาม OQ-UX-10

**เงื่อนไข Alert บังคับ 4 ข้อ (BR-RPA-03, FR-MON-01..04, AC-MON-01..04, G-M1):**

| # | เงื่อนไข | ตรวจจับโดย | แสดงที่ |
|---|---|---|---|
| 1 | **Session หมดอายุ** (FR-MON-02) | RPA Worker (ขั้นตรวจ Session) | Alert Banner (K05 — Admin/Operator, Header ทุกหน้า — OQ-UX-4=(ก)) + Health (S08) + ลิงก์ Runbook |
| 2 | **Scrape ล้มเหลว / โครงสร้างหน้าเปลี่ยน** (FR-MON-01) | RPA Worker (Retry หมดแล้ว / Schema Validation ไม่ผ่าน) | Alert Banner + Run Log (S07) + Health |
| 3 | **ข้อมูลไม่สด** (FR-MON-03) | ตัวตรวจ Stale (เทียบรอบสำเร็จล่าสุด vs ความถี่ที่กำหนด) | Alert Banner + Freshness Bar + Health |
| 4 | **Data Validation ล้มเหลว** (FR-MON-04) | Schema Validation (ขั้น 3 ของ Pipeline) | Alert Banner + Run Log + Health |

**การแสดงผล (ยืนยันแล้ว):**
- **Display-only ใน UI** — Alert Banner ค้างบน Header (Admin/Operator) + หน้า Health/Run Log · **ไม่ออกแบบ Push Alert Center** (OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (ข), Item #93 = Done) · เตือน "ใกล้ครบรอบ/คะแนนตกเกณฑ์" ให้ผู้ใช้เห็น = **UI warning ตาม BR-ST-03** (2 ระดับ: ในหน้าต่าง 30 วัน = เหลือง · ≤7 วัน = แดง — OQ-UI-4=(ก)) ไม่ใช่ Push Alert
- **ช่องทางภายนอก (Email/Teams — FR-MON-06/AC-MON-06):** ยังไม่ได้ยืนยัน → **OQ ในเอกสารนี้ (§8 ข้อ 6)** — ออกแบบให้เพิ่มช่องทางได้โดยโครงสร้าง Display ไม่เปลี่ยน
- **Viewer ไม่รับ Alert** (PRD §3) — เห็นเฉพาะความสดของข้อมูล (Freshness Bar)

---

## 5. Last-good-data Retention (BR-RPA-05 / REL-01 / G-M3)

| สถานการณ์ | พฤติกรรมระบบ | หลักฐาน |
|---|---|---|
| RPA ล้มเหลว (Scrape error) | **ไม่ทับข้อมูล** — คงข้อมูลดีล่าสุดใน DB · Viewer ยังเห็น + Freshness บอก "ล้มเหลว" | FR-RPA-06, BR-RPA-05, AC-RPA-06, G-M3 |
| Schema Validation ไม่ผ่าน | **ไม่เก็บข้อมูลนั้น** + Alert (FR-MON-04) + คงข้อมูลดีล่าสุด | BR-RPA-04, AC-RPA-04 |
| Session หมดอายุ | ตรวจจับ + Alert + Runbook · **ไม่ทับข้อมูลดีล่าสุด** | FR-RPA-05, AC-RPA-05 |
| รันซ้ำ (Retry/Manual) | **Idempotent** — ไม่เกิดข้อมูลซ้ำ/เสีย | REL-02, BR-RPA-11 |
| ระบบใหม่ยังไม่เคยรันสำเร็จ | Empty state + Freshness "ยังไม่มีการอัปเดต" (OQ-UX-7=(ก)) | AC §2.3, `wireframes.md` |

**กลไก:** การเขียนลง DB ทำแบบ **Transactional per run** — รอบที่ไม่ผ่าน Validation/ล้มเหลวจะไม่แตะตารางข้อมูลหลัก (Designation/Specialization) เลย; Snapshot บันทึกเฉพาะรอบที่สำเร็จ (หรือบันทึกเฉพาะการเปลี่ยนแปลง — ดู `database-erd.md` §5)

---

## 6. Adapter Layer + การเปลี่ยนทางในอนาคต (REL-05)

- **Adapter Layer** = ชั้นแยก "แหล่งข้อมูล" ออกจาก "การเก็บ/แสดง" — ปัจจุบัน: RPA Adapter (Scrape DOM + Network Interception); อนาคต: **Official API Adapter** ถ้า Microsoft เปิด Endpoint ทางการ (Feasibility §5 ความเสี่ยง #4) → สลับแหล่งข้อมูลได้โดยไม่แตะ DB/Viewer
- **Secret Provider Abstraction** (§3.2) — เปลี่ยนตัวเก็บ Secret ได้ตาม OQ-C1
- **Auth Abstraction** — กลไก Auth ของ Viewer = **SSO Entra ID (OIDC — OQ-4 Item #98)** · คงชั้น Abstraction ไว้เพื่อรองรับการเปลี่ยน IdP ในอนาคตได้โดยไม่แตะ Endpoint/Permission Matrix (ดู `api-spec.md` §2)
- **AI Browser Agent fallback (OQ-R4)** — ยังไม่ตัดสินใจ (เจ้าของ) — ออกแบบไม่ผูก: ถ้าเลือก (ข) ในอนาคต เพิ่มเป็น Adapter อีกตัวใต้เงื่อนไข "UI เปลี่ยนซ้ำ ๆ" (Skyvern/browser-use — Non-deterministic + Privacy — RPA Research §4.7)

---

## 7. Deployment Topology (ระดับ Blueprint)

```
┌─────────────────────────────────────────────────────────────┐
│  เครื่อง/VM ที่ OQ-C1 ตัดสิน (On-prem Windows หรือ Azure VM)  │
│  ┌───────────────┐   ┌──────────────────┐                   │
│  │ Scheduler     │──▶│ RPA Worker       │──▶ Credential Vault│
│  │ (ความถี่ A-6)  │   │ (Playwright +    │    (Session File)  │
│  └───────────────┘   │  Persistent Prof)│                   │
│                      └───────┬──────────┘                   │
└──────────────────────────────┼──────────────────────────────┘
                               │ (เขียนข้อมูล + Run Metadata)
                               ▼
                      ┌─────────────────┐     ┌──────────────────┐
                      │ Backend API + DB │◀───▶│ Web Frontend     │
                      │ (RBAC 403)       │     │ (S01–S11)        │
                      └─────────────────┘     └──────────────────┘
```

- **RPA Worker แยก Deploy** — ไม่จำเป็นต้องอยู่บนเครื่องเดียวกับ Web App (คุยผ่าน API/DB) → ยืดหยุ่นตาม OQ-C1
- **Web App** — Host ตามนโยบายองค์กร (Azure App Service / On-prem IIS / Container) — **Unknown / Requires Validation** (ยังไม่ระบุในสเปค — ขึ้นกับ OQ-C1 + ทีม IT)
- **DB** — Relational เล็ก (6 Pathways + ~27 Specializations + ประวัติ — PERF-03) · Encryption at Rest (SEC-06)
- **เครือข่าย:** RPA Worker ต้องเข้า Partner Center ได้ (IP คงที่แนะนำ — R-1) · Web App เข้าถึงได้เฉพาะผู้ใช้ที่ Login (Auth = SSO Entra ID OIDC — OQ-4 Item #98) · RPA Worker ต้องเข้า Microsoft Entra ID (IdP) ได้ด้วย

---

## 8. Open Questions (Phase 5 — พร้อมทางเลือก + ข้อดี/เสีย)

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| 1 | ~~**OQ-4 / OQ-UX-3 — กลไก Auth ของ ez-mpcs**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **SSO Entra ID (OIDC)** — (ข) | **SEC-08 ตรงตามตัวอักษร** (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB) · ลดขอบเขต (ไม่มี Reset/Invite เอง) · แต่ต้องนิยามการจับคู่บทบาท (§8 ข้อ 11) + IT จัดเตรียม App Registration | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — SSO Entra ID (OIDC)** |
| 2 | ~~**OQ-R5 — ความถี่ Scrape ค่าเริ่มต้น**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **รายสัปดาห์** — (ข) | สมดุลความสด vs ความเสี่ยงถูกบล็อก (R-1) · `setting.scrape_frequency` ค่าเริ่มต้น = รายสัปดาห์ · เกณฑ์ Stale คำนวณจากความถี่ | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — รายสัปดาห์** |
| 3 | ~~**OQ-C1/C4 — ที่รัน RPA + Secret Store**~~ | ✅ **ตอบแล้ว (2026-12-25 — Item #98):** **(ก) Azure VM** → **OQ-C4 = Azure Key Vault** | ตรงบริบทองค์กรที่ใช้ Entra ID อยู่แล้ว · Key Vault = Managed + Entra RBAC + Soft Delete · **เหลือ IT ยืนยันโครงสร้างพื้นฐาน Azure** | **เจ้าของ (คอนเฟิร์มแล้ว — ตามข้อเสนอ)** | **ปิด — Azure VM + Azure Key Vault** |
| 4 | ~~**OQ-C2/C3 — บัญชี RPA + MFA method**~~ | ✅ **ตอบแล้ว (2026-12-25 — Item #98):** **C2 = (ก) Dedicated Service Account** · **C3 = (ข) Push Notification + Human-in-the-loop** | Least Privilege + ไม่ผูกบุคคล (เลี่ยง R-7/R-8) · ไม่เก็บ MFA Secret (ตรง BR-RPA-02) · **เหลือ IT สร้างบัญชี + บทบาท Partner Admin + ยืนยันนโยบาย MFA** | **เจ้าของ (คอนเฟิร์มแล้ว — ตามข้อเสนอ)** | **ปิด — Dedicated Account + Push+HITL** |
| 5 | **OQ-C5/C6/C7 — Operator สำรอง / ยืนยันความเสี่ยง R-4 / ระดับ Audit** | (ก) 1 คน+Runbook / (ข) 2 คน · (ก) ยอมรับ+แผนสำรอง / (ข) ขอชัดจาก MS · (ก) Audit เบา / (ข) เต็ม | ดู BRD §9 + Credential §6 | **เจ้าของ / ทีม Security** | **เปิด — ส่งเจ้าของ+Security** |
| 6 | **FR-MON-06 — ช่องทาง Alert ภายนอก (Email/Teams)** | (ก) Display-only ในแอป (ตาม OQ-UX-10) · (ข) เพิ่ม Email/Teams สำหรับ Alert การทำงาน (Session/Failure/Stale/Validation) | (ก) ตรงการคอนเฟิร์มเจ้าของสุด · (ข) Operator ไม่ต้องเปิดแอปก็รู้ แต่เพิ่มการดูแล | **เจ้าของ + IT** (ยืนยันใน Phase 5 ตาม FR-MON-06) | **เปิด** — โครงสร้าง Display ไม่เปลี่ยน เพิ่มช่องทางได้ |
| 7 | **OQ-UX-9 — Runbook = ลิงก์ Wiki/SharePoint** | (ก) ลิงก์ภายนอก (สมมติฐานทำงาน) · (ข) หน้าในแอป | (ก) คงที่เดียว + ทีมอัปเดตตาม MFA (R-8) · (ข) เข้าถึงได้แม้ Wiki ล่ม | **ทีมดูแล/IT** (ยืนยัน) | **เปิด — สมมติฐานทำงาน** |
| 8 | ~~**OQ-UX-1 — ค่าเริ่มต้นสิทธิ์ Operator กดรันเอง**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เปิด (Operator รันได้)** — (ก) | `operatorCanRun` ค่าเริ่มต้น = เปิด · PRD §3 "✓*" → ✓ · ยังสลับได้โดย Admin ใน Settings (S09) | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เปิด (ค่าเริ่มต้น)** |
| 9 | ~~**OQ-D4/D5/D6 — คะแนนรายหมวด / Requirements ใน DB / Retention**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** D4 = **เก็บรายหมวด** · D5 = **เก็บใน DB** · D6 = **Snapshot รายวัน** | ตาราง `capability_score_breakdown`/`specialization_requirement`/`snapshot` ถูกสร้าง/เขียนจริง (คอนเฟิร์มแล้ว ไม่ใช่ทางเลือก) — ดู `database-erd.md` §7 | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — ดู `database-erd.md` §7** |
| 10 | **OQ-R4 — AI Browser Agent fallback** | (ก) ไม่ (แนะนำ — Selector+Alert+แก้เอง) · (ข) ใช้ | (ก) Deterministic+คุมต้นทุน · (ข) ทน UI เปลี่ยนแต่ Non-deterministic+Privacy | **เจ้าของ** | **เปิด — ส่งเจ้าของ** |
| 11 | **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer)** + เงื่อนไข App Registration (OQ ใหม่ — จาก OQ-4 = SSO) | (ก) Security Group/Claim ใน Entra ID (รวมศูนย์ที่ IdP — `user.role` อ่านจาก Claim) · (ข) ตาราง mapping ในแอป (คุมใน ez-mpcs) | (ก) รวมศูนย์ที่ Entra + Onboard ผ่านกลุ่ม · (ข) ยืดหยุ่น+ไม่ขึ้นกับ Entra แต่ต้องดูแลในแอป · **กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์ + Least Privilege (BR-ACC-03)** · เงื่อนไข IT: Single Tenant (คอนเฟิร์มแล้ว) + App Registration (Client ID/Secret, Redirect URI/Callback, Scope/Permissions) | **ทีม Implement/IT** (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement/IT** |

---

## 9. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ | กระทบ |
|---|---|---|---|
| U-D1 | จำนวน/ชื่อ Specializations จริง (~27) | Login บัญชีจริง (Spike/IT) | ERD, S04/S05 |
| U-D2/U-D3 | Endpoint JSON / โครงสร้าง DOM จริง | Spike S2 (G-S2) + DevTools | A-4, Pipeline ขั้น 1 |
| U-D5 | Capability Score แสดงรายหมวดใน Dashboard จริงไหม (แหล่งข้อมูล — OQ-D4 คอนเฟิร์มแล้วว่าจะเก็บรายหมวด) | บัญชีจริง | ERD (Breakdown table — ต้องยืนยัน Scrape ได้รายหมวดจริง) |
| U-R2/C1 | อายุ Session จริง | Spike S1 (G-S1) | ความถี่, Stale threshold |
| U-C2/U-D7 | Bot Detection / Rate Limit | Spike S4 (G-S4) | R-1, OQ-C6 |
| U-C5 | บทบาท "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full | ตรวจใน Entra / Partner Center | SEC-03, OQ-C2 |
| U-C6 | "Persistent browser session" policy เปิดไหม | ถาม IT | อายุ Session |
| U-D8 | Locale ของ Dashboard (Scrape ภาษาไหน) | เทียบ 2 Locale | Pipeline ขั้น 1 |
| U-UI-1 | ค่า `renewal_status` จริง | ยืนยันกับ Dashboard จริง | ERD (ค่าควบคุม), S02/S03 |
| U-UI-3 | Aggregate ระดับ Badge (3 Badge Cards) | คำนวณจาก Pathway (ข้อเสนอ UI) | S02, ERD (ไม่ต้องเก็บเพิ่ม) |
| — | เป้าหมาย Performance (PERF-01) / Availability (SC-6) | กำหนดกับทีม Implement | NFR |
| — | Web App hosting / DB platform | ขึ้นกับ OQ-C1 + ทีม IT | §7 |
| — | **เงื่อนไข App Registration/Permissions ใน Entra ID** (Client ID/Secret, Redirect URI/Callback, Scope) — Single Tenant (คอนเฟิร์มแล้ว) | ทีม IT/Entra จัดเตรียม | §1.2, §8 ข้อ 11, `api-spec.md` §2.2 |
| — | **การจับคู่ Entra ID → บทบาทแอป** (Security Group/Claim vs ตาราง mapping) | ทีม Implement/IT นิยาม (§8 ข้อ 11) | `user`/`role` (`database-erd.md` §4.1) |

---

## 10. สรุปการแมป → เอกสารคู่กัน

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| ส่วนประกอบ + Data Flow (§1) | `api-spec.md` (Endpoint), `database-erd.md` (จัดเก็บ), `security-requirements.md` (ข้อจำกัด) |
| RPA Worker + Session (§2) | `security-requirements.md` (§3–§4), Phase 6 (Spike/S4, AC-RPA-*) |
| Credential Vault (§3) | `security-requirements.md` (§3), OQ-C1..C7 |
| Web App + Freshness + Alert (§4) | `api-spec.md` (§3–§5), `database-erd.md` |
| Last-good-data (§5) | `database-erd.md` (Transactional write), Phase 6 (G-M3) |
| Adapter Layer (§6) | Phase 6 (Roadmap — Official API readiness) |

---

## 11. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว (4 ไฟล์: system-architecture 279 / api-spec 236 / database-erd 309 / security-requirements 250 บรรทัด) — **ผ่าน** · ส่วนประกอบ 5 ส่วน + Pipeline 5 ขั้น + กติกาข้ามขั้น (Retry/Backoff/Idempotent · Read-only · Last-good-data · แยก Selector/Config) ถูกต้อง · Alert = Display-only ตาม OQ-UX-10=(ข) ยืนยันเจ้าของแล้ว · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead รับ (ระดับ Architecture — ไม่กระทบขอบเขตธุรกิจ):**
- รับสถาปัตยกรรมรวมเป็นฐาน Blueprint (RPA Worker + Scheduler + Credential Vault + Web App + Monitoring)
- **Auth-agnostic design ถูกต้อง** — คงชั้นกลางไว้จนเจ้าของตัดสินใจ OQ-4 (`api-spec.md` §2.2)
- รับแผน Spike S1–S4 เป็นเงื่อนไขก่อน Implement (G-S1..G-S4)
- รับ Secret Provider Abstraction (เปลี่ยนตัวเก็บได้ — รอ OQ-C1) + Adapter Layer (REL-05 — Official API readiness)

**OQ Routing (คอนเฟิร์มตามข้อเสนอของ SolutionArchitect):**
- **เจ้าของ (กระทบขอบเขตธุรกิจ/ความปลอดภัย — ส่ง Needs-you):** OQ-4/OQ-UX-3 (Auth — กระทบ SEC-08 + ขอบเขตสร้างผู้ใช้/Reset) · OQ-R5 (ความถี่ Scrape) · OQ-C1/C2/C3 (ที่รัน/บัญชี/MFA — เจ้าของ+IT) · OQ-C5/C6 (Operator สำรอง/ความเสี่ยง R-4) · OQ-D4/D5/D6 (คะแนนรายหมวด/Requirements/Retention) · OQ-R4 (AI Browser Agent) · OQ-UX-1 (ค่าเริ่มต้น Operator) · FR-MON-06 (ช่องทาง Alert ภายนอก — เจ้าของ+IT)
- **Security/IT:** OQ-C7 (ระดับ Audit) · OQ-UX-9 (Runbook = Wiki — สมมติฐานทำงาน)
- **ทีม Implement (เลื่อน):** รูปแบบ `pathway_id`/`:specId` (slug vs UUID)
- **คอนเฟิร์มแล้ว ไม่เปิดซ้ำ:** OQ-UX-10=(ข) · DR-01 org-only · DR-05 RPA route · OQ-UI-1..5 · OQ-UX-1..8

> **อัปเดต (2026-12-24 — เจ้าของตอบแล้ว, Item #98):** ในรายการ "เจ้าของ" ข้างบน — **OQ-4/OQ-UX-3 (Auth = SSO Entra ID/OIDC) · OQ-R5 (รายสัปดาห์) · OQ-D4/D5/D6 (รายหมวด/ใน DB/Snapshot รายวัน) · OQ-UX-1 (เปิด)** ปิดแล้ว — ดู §1.1/§2.4/§4.2 + §8 (OQ ปิดแล้ว) · **ยังเปิด:** OQ-C1/C2/C3 (ที่รัน/บัญชี/MFA — เจ้าของ+IT) · OQ-C5/C6 · OQ-R4 · FR-MON-06

> **อัปเดต (2026-12-25 — เจ้าของคอนเฟิร์มตามข้อเสนอ, Item #98):** **OQ-C1 = Azure VM · OQ-C2 = Dedicated Service Account · OQ-C3 = Push + Human-in-the-loop · OQ-C4 = Azure Key Vault** ปิดแล้ว — ดู §3.2 + §8 ข้อ 3/4 · เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี Dedicated + บทบาท Partner Admin · ยืนยันนโยบาย MFA · **ยังเปิด:** OQ-C5/C6 · OQ-R4 · FR-MON-06

**รับเข้า Blueprint:** เอกสาร 4 ไฟล์นี้ = ฐาน Phase 6 (Quality & Roadmap — QA ตาม Gates G-S/G-D/G-A/G-M + Spike plan + OQ backlog)

---

*จบเอกสาร System Architecture · Phase 5 — Solution Architecture · ผู้จัดทำ: เข็น - ตุ่นคุง (SolutionArchitect) · 2026-12-24 · Item #96*