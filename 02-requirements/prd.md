# PRD — Product Requirements Document · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 2 — Requirements |
| **ผู้จัดทำ** | คิด - กาจัง (BusinessAnalyst) |
| **วันที่** | 2026-12-24 |
| **Item** | #76 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `00-brief/project-brief.md` §3–§4, `02-requirements/brd.md` (BO/DR/A/C/SC), `01-research/dashboard-structure-research.md` §2/§6, `01-research/rpa-tooling-research.md` §6/§9, `01-research/credential-management-research.md` §3–§5/§8 |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → Open Questions (ดู `brd.md` §9 — เลื่อนไป Phase 5) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **รหัสข้อกำหนด:** `FR-RPA-*` (Collection) · `FR-DATA-*` (Storage) · `FR-VIEW-*` (Viewer) · `FR-MON-*` (Monitoring) · `SEC-*` / `REL-*` / `PERF-*` / `MAINT-*` (Non-Functional) · การตัดสินใจที่คอนเฟิร์มแล้ว: `DR-*` · สมมติฐาน: `A-*` (ดู `brd.md` §5)

---

## 1. ภาพรวมผลิตภัณฑ์

**ez-mpcs** = Web app ที่ทำให้ผู้มีส่วนได้ส่วนเสียขององค์กรดูข้อมูล **Microsoft Partner Center หัวข้อ Specialization** (Solutions Partner Designations + Specializations) ของ **Partner Organization ขององค์กรเราเท่านั้น** (A-1/DR-01 คอนเฟิร์มแล้ว) ได้ **โดยไม่ต้องมีสิทธิ Partner Center ของตัวเอง**

**เส้นทางการไหลของข้อมูล (Data Flow):**

```
[Scheduler (กำหนดความถี่ — A-6)]
        ↓
[RPA Runner: Playwright + Persistent Profile/Session Reuse]
        ↓ (Session ยังอยู่ → ไม่ต้อง Login ใหม่)
[เปิดหน้า Membership → Solutions Partner / Specializations]
        ↓
[Scrape DOM + Network Interception สำรอง (A-4 — ตัดสินหลัง Spike S2)]
        ↓
[Schema Validation (โครงสร้างเปลี่ยน? ฟิลด์ขาด?)]
        ↓
[DB + Metadata (เวลา Scrape, เวอร์ชันหน้า, ผลลัพธ์)]
        ↓
[Viewer Web App (Role-based) + Monitoring/Alert]
```

**คุณค่าหลัก (BO-1):** ระบบกลางถือ Session ของบัญชี Partner Admin แทน → Stakeholders ดูได้โดยไม่ต้องมีสิทธิ Partner Center และไม่ต้องผ่าน MFA เอง

---

## 2. ความเชื่อมโยงกับ Business Objectives

| BO (จาก BRD §2) | ข้อกำหนดที่รองรับ |
|---|---|
| BO-1 — ดูได้ไม่ต้องมีสิทธิ Partner Center | FR-VIEW-01/05, SEC-08, C-4 |
| BO-2 — Single source of truth ครบ 6 Pathways | FR-RPA-02/03, FR-DATA-01/02, DR-03 |
| BO-3 — แจ้งเตือนก่อนหน้าต่างต่ออายุ/คะแนนตกเกณฑ์ | FR-RPA-02 (Anniversary/Window), FR-MON-03, BR-ST-03 |
| BO-4 — ประวัติ/Audit การเปลี่ยนสถานะ | FR-DATA-04, FR-VIEW-06 |
| BO-5 — ลดการตรวจสอบด้วยมือ | ทั้งระบบ (Viewer แทน Partner Center) |

---

## 3. User Roles + Permissions

> **กฎแกนกลาง (C-4/BO-1):** ทุกบทบาทใน ez-mpcs **ไม่ต้องมีสิทธิ Partner Center** — ระบบถือ Session ของบัญชี RPA แทนแล้วแสดงข้อมูลให้ (FR-VIEW-01)

| บทบาท | คำอธิบาย | สิทธิ์หลัก |
|---|---|---|
| **Admin** | ผู้ดูแลระบบ | ทุกสิทธิ์ของ Viewer + จัดการผู้ใช้/บทบาท + ตั้งค่า RPA (ความถี่, Alert channels) + ดู Run Log/Health |
| **Operator** | ผู้ดูแล Session/ข้อมูล | ทุกสิทธิ์ของ Viewer + ดู Run Log + รับ Alert Session หมดอายุ + ทำตาม Runbook Re-auth + (ถ้าอนุญาต) กดรันเอง |
| **Viewer** | ผู้มีส่วนได้ส่วนเสีย | อ่านอย่างเดียว — Dashboard, Designation, Specialization, ประวัติ (ตามสิทธิ์) |

### Permission Matrix

| สิทธิ์ | Admin | Operator | Viewer |
|---|:---:|:---:|:---:|
| ดู Overview Dashboard | ✓ | ✓ | ✓ |
| ดู Designation Detail (คะแนน/หน้าต่าง/สถานะ) | ✓ | ✓ | ✓ |
| ดู Specialization List/Detail | ✓ | ✓ | ✓ |
| ดู ประวัติการเปลี่ยนสถานะ (History) | ✓ | ✓ | ✓ |
| ดู Run Log / Health | ✓ | ✓ | ✗ |
| กดรัน RPA เอง (Manual Run) | ✓ | ✓* | ✗ |
| รับ Alert (Session/Failure/Stale) | ✓ | ✓ | ✗ |
| จัดการผู้ใช้/บทบาท | ✓ | ✗ | ✗ |
| ตั้งค่า RPA (ความถี่, Alert channels) | ✓ | ✗ | ✗ |
| Re-auth Session (ทำ MFA ตาม Runbook) | ✓ | ✓ | ✗ |

\* Operator กดรันได้เมื่อ Admin เปิดให้ — ค่าเริ่มต้นขึ้นกับ Phase 5

**หมายเหตุ:** การแยกบทบาทตาม OQ-4 (ผู้ใช้คือใคร + Login ยังไง) ยังเปิดอยู่ (เลื่อนไป Phase 5) — โครงสร้างบทบาทข้างบนเป็น **กรอบเริ่มต้น** ที่ Phase 5/UX ยืนยันกับเจ้าของได้

---

## 4. Functional Requirements

### 4.1 RPA Collection (FR-RPA)

| ID | ข้อกำหนด | Priority | หลักฐาน |
|---|---|---|---|
| **FR-RPA-01** | รันตามตาราง (ความถี่กำหนดค่าได้ — A-6) โดยใช้ **Session ที่มีอยู่** (Persistent Profile / `storageState`) — **ห้าม Login ใหม่ทุกครั้งที่รัน** | Must | Credential §3.1 · "ห้ามทำ" #2 · C-1 |
| **FR-RPA-02** | เก็บข้อมูล **6 Designation Pathways**: Qualification Status, Renewal Status, Capability Score, Anniversary, Qualification Eligibility Window | Must | brief §3.1 · Dashboard §2.1–2.3 · DR-02/03 |
| **FR-RPA-03** | เก็บข้อมูล **Specializations**: สถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ + การผูกกับ Designation ที่เป็น Prerequisite | Must | brief §3.2 · Dashboard §2.4 |
| **FR-RPA-04** | **Schema Validation** ก่อนเก็บ — ตรวจโครงสร้าง/ฟิลด์บังคับ/ช่วงค่า; ถ้าไม่ผ่าน → ไม่เก็บ + Alert | Must | RPA §6.2 · C-2 · BR-RPA-04 |
| **FR-RPA-05** | ตรวจจับ **Session หมดอายุ** → Alert + ทริกเกอร์ Runbook (Human-in-the-loop Re-auth) | Must | Credential §3.1/§3.3 · R-2 |
| **FR-RPA-06** | **Failure handling**: Retry พร้อม Backoff; เมื่อล้มเหลว → **คงข้อมูลดีล่าสุด (last-good-data)** — ห้ามทับด้วยข้อมูลไม่สมบูรณ์ | Must | RPA §6.2 · Feasibility §5 · BR-RPA-05 |
| **FR-RPA-07** | **Name Alias Mapping** ตอนรับข้อมูล (ชื่อเก่า → ชื่อใหม่; เก็บทั้งสองชื่อ) | Must | DR-04 · Dashboard §2.4 · BR-DATA-02 |
| **FR-RPA-08** | บันทึก **Run Metadata** ทุกครั้งที่รัน (เวลาเริ่ม/จบ, ผลลัพธ์, เวอร์ชันหน้า, ระยะเวลา, ข้อผิดพลาด) | Must | RPA §6.2 · FR-MON-05 |
| **FR-RPA-09** | **อ่านอย่างเดียว** — ไม่มีการเขียนกลับ (write-back) ไปยัง Partner Center | Must | brief §4 · C-5 |
| **FR-RPA-10** | แนวทาง Scrape ตาม **A-4** (DOM เป็นหลัก + Network Interception สำรอง) — ตัดสินทางสุดท้ายหลัง **Spike S2** | Should | RPA §9 · Dashboard §3.3 |

### 4.2 Data Storage (FR-DATA)

| ID | ข้อกำหนด | Priority | หลักฐาน |
|---|---|---|---|
| **FR-DATA-01** | เก็บ Designation พร้อม **2 ฟิลด์สถานะแยกกัน** (Qualification Status, Renewal Status) | Must | DR-02 · Dashboard §2.3 |
| **FR-DATA-02** | เก็บ Specialization พร้อมการผูก **Prerequisite Designation** + Solution Area | Must | brief §3.2 · Dashboard §2.4 |
| **FR-DATA-03** | เก็บ Capability Score — ออกแบบรองรับ **คะแนนรวม + รายหมวด** (การตัดสินใจเก็บรายหมวด = OQ-D4 เลื่อนไป Phase 5) | Must | Dashboard §2.2 · OQ-D4 |
| **FR-DATA-04** | **History/Audit** การเปลี่ยนสถานะ (Snapshot ต่อรอบการรัน — ระยะเวลาเก็บ = OQ-D6 เลื่อน) | Must | brief §4 · BO-4 · OQ-D6 |
| **FR-DATA-05** | **ตาราง Alias** สำหรับ Mapping ชื่อเก่า-ใหม่ (เก็บทั้งสองชื่อ + วันที่เปลี่ยนชื่อ) | Must | DR-04 · Dashboard §2.4 |
| **FR-DATA-06** | **Data Freshness** — เก็บเวลา Scrape สำเร็จล่าสุด + แสดงให้ Viewer เห็น | Must | SC-5 · BO-3 |
| **FR-DATA-07** | **ห้ามเก็บ Credentials/Session ใน DB** — เก็บใน Secret Store แยก (ตาม OQ-C4) | Must | Credential §4.2 · R-7 |
| **FR-DATA-08** | Data Model ต้องรองรับ **Specialization ใหม่** (FY27: Frontier Partner, Agentic Business Solutions) โดยไม่เปลี่ยน Schema | Should | brief §3.2 · Dashboard §2.4 |

### 4.3 Viewer Web App (FR-VIEW)

| ID | ข้อกำหนด | Priority | หลักฐาน |
|---|---|---|---|
| **FR-VIEW-01** | Login ด้วย **Auth ของ ez-mpcs เอง** (ไม่ใช่ Partner Center) — ผู้ใช้ไม่ต้องมีสิทธิ Partner Center | Must | C-4 · BO-1 |
| **FR-VIEW-02** | **Overview Dashboard** — แสดง 6 Pathways + 3 Badges, สถานะ, สรุปคะแนน | Must | BO-2 · Dashboard §2.1 |
| **FR-VIEW-03** | **Designation Detail** — คะแนน (รวม/รายหมวด), Metrics, Anniversary, Renewal Window, สถานะ Qualification/Renewal | Must | brief §3.1 · DR-02 |
| **FR-VIEW-04** | **Specialization List/Detail** — สถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ, Designation ที่เป็น Prerequisite | Must | brief §3.2 |
| **FR-VIEW-05** | **Role-based viewing** ตาม Permission Matrix (§3) | Must | BO-1 · C-4 |
| **FR-VIEW-06** | **History View** — การเปลี่ยนสถานะย้อนหลัง (ตามการเก็บของ OQ-D6) | Should | BO-4 · OQ-D6 |
| **FR-VIEW-07** | **Data Freshness Display** — "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) | Must | SC-5 |
| **FR-VIEW-08** | **ค้นหา/กรอง** ตาม Solution Area / สถานะ / Designation | Should | คุณค่า UX |

### 4.4 Monitoring / Alert (FR-MON)

| ID | ข้อกำหนด | Priority | หลักฐาน |
|---|---|---|---|
| **FR-MON-01** | Alert เมื่อ **RPA ล้มเหลว** (Scrape error, โครงสร้างหน้าเปลี่ยน) | Must | C-2 · BR-RPA-03 |
| **FR-MON-02** | Alert เมื่อ **Session หมดอายุ** (พร้อมลิงก์ Runbook) | Must | Credential §3.3 · R-2 |
| **FR-MON-03** | Alert เมื่อ **ข้อมูลไม่สด** (ไม่มีรอบสำเร็จภายในช่วงที่คาดหวัง — ตามความถี่ A-6) | Must | brief §4 (Monitoring) · BO-3 |
| **FR-MON-04** | Alert เมื่อ **Data Validation ล้มเหลว** (ฟิลด์ขาด, โครงสร้างไม่ตรง) | Must | RPA §6.2 · FR-RPA-04 |
| **FR-MON-05** | **Run Log + Health View** (สำหรับ Admin/Operator) — ดูประวัติการรัน, ผลลัพธ์, ความผิดพลาด | Must | RPA §6.2 · FR-RPA-08 |
| **FR-MON-06** | ช่องทาง Alert ตามนโยบายองค์กร (Email/Teams — ยืนยันใน Phase 5) | Should | — |

---

## 5. Non-Functional Requirements

### 5.1 Security (SEC)

| ID | ข้อกำหนด | หลักฐาน |
|---|---|---|
| **SEC-01** | Session File = Credentials → **Encryption at Rest + ACL** (เฉพาะ Process ที่รัน RPA) | "ห้ามทำ" #5 · Credential §4.2 |
| **SEC-02** | **ห้าม Hardcode** รหัสผ่าน/TOTP Seed ในโค้ด/Config ที่ Commit | "ห้ามทำ" #1 · Credential §5.2 |
| **SEC-03** | ใช้ **บัญชี Dedicated เท่านั้น** — ห้ามใช้บัญชีส่วนบุคคล · Least Privilege | "ห้ามทำ" #3 · Credential §3.1 |
| **SEC-04** | **ห้ามปิด MFA / ยกเว้น Conditional Access** โดยไม่คุยกับทีม Security | "ห้ามทำ" #4 · Credential §5.2 |
| **SEC-05** | **ห้ามใช้ AADInternals ใน Production** (MITRE ATT&CK S0677) — ใช้เป็นหลักฐานการมีอยู่ของ API เท่านั้น | "ห้ามทำ" #6 · C-6 |
| **SEC-06** | DB **Encryption at Rest** + Access Control ระดับบทบาท | R-7 · Credential §5.1 |
| **SEC-07** | **Audit Log** การเข้าถึง Secret + ข้อมูลละเอียดอ่อน (ใคร/เมื่อไร/งานอะไร) | Credential §4.2 |
| **SEC-08** | Viewer Auth ของ ez-mpcs เอง — ไม่ต้องการสิทธิ Partner Center · ไม่เก็บ Credentials ใน DB | C-4 · FR-DATA-07 |

### 5.2 Reliability (REL)

| ID | ข้อกำหนด | หลักฐาน |
|---|---|---|
| **REL-01** | **คงข้อมูลดีล่าสุดเมื่อล้มเหลว** — ไม่ข้อมูลหาย/ไม่ทับด้วยข้อมูลไม่สมบูรณ์ | FR-RPA-06 · Feasibility §5 |
| **REL-02** | Retry พร้อม Backoff + การรันแบบ **Idempotent** (รันซ้ำไม่เกิดข้อมูลซ้ำ/เสีย) | RPA §6.2 |
| **REL-03** | **Monitoring + Alert ตั้งแต่ Day 1** (ไม่ใช่ Option) | C-2 · RPA §6.2 |
| **REL-04** | **Runbook สำหรับ Session หมดอายุ** — ใคร/ทำอย่างไร/ภายในกี่ชั่วโมง | Credential §3.3 · R-2 |
| **REL-05** | **Adapter Layer** — ออกแบบให้เปลี่ยนทางเป็น API ทางการได้ถ้า Microsoft เปิดในอนาคต | Feasibility §5 (ความเสี่ยง #4) |

### 5.3 Performance (PERF)

| ID | ข้อกำหนด | หลักฐาน |
|---|---|---|
| **PERF-01** | เวลาโหลดหน้า Viewer — เป้าหมายยังไม่กำหนด (Phase 5); ปริมาณข้อมูลเล็ก (1 องค์กร, ~32 เอ็นทิตี้) → คาดว่าเร็ว · **Unknown / Requires Validation** | — |
| **PERF-02** | Scrape เสร็จภายใน 1 รอบการรัน; ความถี่กำหนดค่าได้ (A-6) | FR-RPA-01 |
| **PERF-03** | ขนาด DB เล็ก (6 Pathways + ~27 Specializations + ประวัติ); Retention ตาม OQ-D6 | FR-DATA-04 |

### 5.4 Maintainability (MAINT)

| ID | ข้อกำหนด | หลักฐาน |
|---|---|---|
| **MAINT-01** | **แยก Selector/Config ออกจากตรรกะ** (Dashboard เปลี่ยนบ่อย — แก้ที่ Config ไม่ต้องแก้โค้ด) | R-5 · C-2 |
| **MAINT-02** | ใช้ **Trace Viewer/Video** ช่วยดีบักเมื่อ UI เปลี่ยน (Playwright) | RPA §4.2 |
| **MAINT-03** | **Schema Validation** จับการเปลี่ยนโครงสร้างได้เร็ว (ก่อนเก็บลง DB) | FR-RPA-04 |

---

## 6. Data Requirements

### 6.1 Data Model (จาก brief §3 + ผล Research)

**Designation Entity** (1 แถวต่อ Pathway — 6 แถว):

| ฟิลด์ | คำอธิบาย | หลักฐาน |
|---|---|---|
| `pathway_id` / `pathway_name` | Data & AI (Azure), Digital & App Innovation (Azure), Infrastructure (Azure), Business Applications, Modern Work, Security | brief §3.1 · Dashboard §2.1 |
| `badge` | 3 Badges ภายนอก (Cloud & AI Platforms / AI Business Solutions / Security) | Dashboard §2.1 · DR-03 |
| `qualification_status` | In progress / Qualified / Enrolled | Dashboard §2.3 · DR-02 |
| `renewal_status` | สถานะการต่ออายุ (แยกจาก Qualification) | DR-02 · Dashboard §2.3 |
| `capability_score` | คะแนนรวม (0–100) | Dashboard §2.2 |
| `capability_score_breakdown` | คะแนนรายหมวด (Performance/Skilling/Customer Success) — เก็บหรือไม่ต้องตาม OQ-D4 | Dashboard §2.2 · OQ-D4 |
| `anniversary_date` | วันครบรอบ | brief §3.1 |
| `eligibility_window` | หน้าต่างต่ออายุ (Qualification Eligibility Window — 30 วัน) | brief §3.1 · Dashboard §2.3 |
| `last_updated` | เวลาอัปเดตล่าสุด | FR-DATA-06 |

**Specialization Entity** (~27 แถว):

| ฟิลด์ | คำอธิบาย | หลักฐาน |
|---|---|---|
| `spec_id` / `name` | ชื่อปัจจุบัน (ตามตารางทางการ) | Dashboard §2.4 |
| `alias` | ชื่อเก่า (ถ้ามี) — Mapping ตาม DR-04 | DR-04 · Dashboard §2.4 |
| `solution_area` | Azure / Business Applications / Modern Work / Security | Dashboard §2.4 |
| `prerequisite_designation(s)` | Designation ที่ต้องเป็นก่อน (1 หรือหลายตัว) | Dashboard §2.4 |
| `status` | สถานะ (In progress/Qualified/Enrolled ฯลฯ) | brief §3.2 |
| `requirements_progress` | ความคืบหน้า Requirements | brief §3.2 |
| `requirements` | เงื่อนไข (Certifications, Customer References, Audit) — เก็บใน DB หรือลิงก์ตาม OQ-D5 | brief §3.2 · OQ-D5 |
| `expiry_date` | วันหมดอายุ | brief §3.2 |
| `is_retired` | ธงรายการที่เลิกใช้แล้ว (เช่น Adoption and Change Management) | Dashboard §2.4 |
| `last_updated` | เวลาอัปเดตล่าสุด | FR-DATA-06 |

**Entity อื่น ๆ:**
- **Capability Score** — คะแนนรวม + Metrics (Performance, Skilling, Customer Success) · รายละเอียดรายหมวดตาม OQ-D4
- **Alias Table** — `old_name` ↔ `new_name` + วันที่เปลี่ยนชื่อ (DR-04)
- **Run/History Entity** — `run_id`, `timestamp`, `result`, `status_changes` (Snapshot), `page_version`, `duration`, `error` (FR-RPA-08, FR-DATA-04)
- **User/Role Entity** — สำหรับ Auth ของ ez-mpcs เอง (ไม่ใช่ Partner Center) (FR-VIEW-01)

### 6.2 ข้อมูลอ้างอิง — 6 Designation Pathways → 3 Badges (DR-03)

| Designation Pathway (ที่เห็นใน Partner Center) | Badge (ภายนอก) |
|---|---|
| Data & AI (Azure) | Solutions Partner for Cloud & AI Platforms |
| Digital & App Innovation (Azure) | Solutions Partner for Cloud & AI Platforms |
| Infrastructure (Azure) | Solutions Partner for Cloud & AI Platforms |
| Modern Work | Solutions Partner for AI Business Solutions |
| Business Applications | Solutions Partner for AI Business Solutions |
| Security | Solutions Partner for Security |

> **เก็บทั้ง 6 Pathways** (ไม่เก็บแค่ 3 Badges) — เพราะข้อมูลใน Dashboard เป็นราย Pathway (Dashboard §2.1 · DR-03)

### 6.3 ข้อมูลอ้างอิง — ตาราง Specializations ทางการ (27 รายการ รวม 1 Retired)

> แหล่ง: Microsoft Learn `introduction-to-pcs` (Dashboard Research §2.4 [1]) · จำนวน/ชื่อที่แน่นอนต้องยืนยันกับ Dashboard จริง (**U-D1**)

| Solution Area | Specialization | Designation ที่ต้องเป็นก่อน (Prerequisite) |
|---|---|---|
| **Azure** | AI and Machine Learning on Microsoft Azure* | Data & AI **หรือ** Digital & App Innovation |
| | Analytics on Microsoft Azure* | Data & AI |
| | App Modernization on Microsoft Azure | Data & AI **หรือ** Digital & App Innovation |
| | Build and Modernize AI Apps with Microsoft Azure | Data & AI **หรือ** Business Applications |
| | DevOps with GitHub on Microsoft Azure | Digital & App Innovation |
| | Hybrid Cloud Infrastructure with Microsoft Azure Stack HCI | Infrastructure **หรือ** Data & AI **หรือ** Digital & App Innovation |
| | Infra and Database Migration to Microsoft Azure | Data & AI **หรือ** Infrastructure |
| | Microsoft Azure VMware Solution | Infrastructure |
| | Microsoft Azure Virtual Desktop | Infrastructure |
| | Networking Services in Microsoft Azure | Infrastructure |
| | SAP on Microsoft Azure | Infrastructure |
| **Modern Work** | Adoption and Change Management *(retired)* | Modern Work |
| | Calling for Microsoft Teams | Modern Work |
| | Customer Solutions for Microsoft Teams | Modern Work |
| | Meetings and Meeting Rooms for Microsoft Teams | Modern Work |
| | Secure AI Productivity* | Modern Work, Security |
| | Modernize Endpoints | Modern Work |
| **Security** | Cloud Security | Security |
| | Identity and Access Management | Security |
| | Data Security* | Security |
| | Threat Protection | Security |
| **Business Applications** | Agentic Business Solutions | Business Applications **หรือ** Digital & App Innovation **หรือ** Modern Work |
| | Finance | Business Applications |
| | Sales | Business Applications |
| | Service | Business Applications |
| | Small and Midsize Business Management | Business Applications |
| | Supply Chain | Business Applications |

\* มีชื่อเก่า-ใหม่ที่ต้อง Mapping (ดู §6.4) · **ตารางนี้แสดง 27 แถว** (รวม 1 Retired: Adoption and Change Management และรายการเพิ่มใหม่ FY27: Agentic Business Solutions — ดู §6.6) — ตัวเลขนี้สอดคล้องกับ "~27" ใน Brief · **จำนวน/ชื่อที่แน่นอนต้องยืนยันกับ Dashboard จริง (U-D1)**

### 6.4 Name Alias Mapping (DR-04 — ต้องมีใน Data Model)

| ชื่อเก่า | ชื่อใหม่ / หมายเหตุ |
|---|---|
| AI and Machine Learning on Microsoft Azure | **AI Platform on Microsoft Azure** (ชื่อใหม่ในหน้า Specializations Overview) |
| Analytics on Microsoft Azure | = ควบรวมจาก Analytics + Data Warehouse Migration + Business Intelligence |
| Teamwork Deployment | **Secure AI Productivity** (เปลี่ยนชื่อ) |
| Information Protection and Governance | **Data Security** (เปลี่ยนชื่อ) |

> Data Model ต้องเก็บ **ทั้งสองชื่อ** (ชื่อปัจจุบัน + Alias) เพื่อไม่ให้อ้างอิงข้อมูลเก่าขาด (FR-DATA-05, FR-RPA-07)

### 6.5 เพดาน Specializations ที่ได้รับ Benefits ต่อ Solution Area

| Solution Area | เพดาน Specializations |
|---|---|
| Azure | 5 |
| Business Applications | 3 |
| Modern Work | 3 |
| Security | 3 |

(แหล่ง: Dashboard Research §2.4 [1])

### 6.6 การเพิ่มใหม่ FY27 (FR-DATA-08)

- **Frontier Partner specialization**
- **Agentic Business Solutions specialization**

→ Data Model ต้องรองรับรายการใหม่ **โดยไม่เปลี่ยน Schema** (เพิ่มแถวได้ · Prerequisite ยืดหยุ่นได้ — เช่น Agentic Business Solutions ผูกได้ 3 Designations)

### 6.7 ขั้นตอน Enroll Specialization (บริบท — สำหรับแสดงใน Viewer)

1. มี Designation ที่ตรงกัน (Active)
2. ผ่าน **Qualification Requirements** (Performance + Skilling — ตัวอย่าง: AI Platform on Microsoft Azure → ACR ≥ $15,000 จาก Strategic Pillars ที่เข้าเกณฑ์ + ลูกค้าไม่ซ้ำ ≥3 ราย ใน 3 เดือนล่าสุด)
3. **Schedule Audit + ผ่าน Audit** (ตารางเวลาได้หลังผ่านเกณฑ์เท่านั้น)

(แหล่ง: Dashboard Research §2.4 [6][7])

---

## 7. User Stories (ตัวอย่าง)

### Viewer (Stakeholder)
- **US-01:** ในฐานะผู้มีส่วนได้ส่วนเสีย ฉันต้องการดูว่าองค์กรเรามี Designation ไหนบ้าง และสถานะเป็นอย่างไร โดยไม่ต้อง Login เข้า Partner Center → เพื่อประเมินสถานะ Programs ขององค์กรได้เร็ว (BO-1/BO-2)
- **US-02:** ในฐานะผู้มีส่วนได้ส่วนเสีย ฉันต้องการเห็น Capability Score และรู้ว่าหมวดไหนยังขาดคะแนน → เพื่อวางแผนปรับคะแนนก่อนถึงหน้าต่างต่ออายุ (BO-3)
- **US-03:** ในฐานะผู้มีส่วนได้ส่วนเสีย ฉันต้องการเห็น Specialization ที่ยังไม่ได้ Enroll และเงื่อนไข (Requirements) → เพื่อเตรียมความคืบหน้า (FR-VIEW-04)
- **US-04:** ในฐานะผู้มีส่วนได้ส่วนเสีย ฉันต้องการดูประวัติการเปลี่ยนสถานะย้อนหลัง → เพื่อรายงานแนวโน้ม (BO-4)

### Operator
- **US-05:** ในฐานะ Operator ฉันต้องการรับ Alert เมื่อ Session หมดอายุ พร้อม Runbook → เพื่อ Re-auth ได้ทันทีไม่ให้งานค้าง (FR-MON-02, REL-04)
- **US-06:** ในฐานะ Operator ฉันต้องการดู Run Log เพื่อกำหนดว่ารอบไหนล้มเหลวและทำไม → เพื่อแจ้งทีมดูแล (FR-MON-05)

### Admin
- **US-07:** ในฐานะ Admin ฉันต้องการตั้งความถี่ Scrape และช่องทาง Alert → เพื่อควบคุมการรันให้เหมาะกับองค์กร (FR-RPA-01, FR-MON-06)
- **US-08:** ในฐานะ Admin ฉันต้องการจัดการผู้ใช้และบทบาท → เพื่อคุมการเข้าถึงข้อมูล (FR-VIEW-05)

---

## 8. Open Questions (เลื่อนไป Phase 5 — ไม่บล็อก Phase 2)

> ดูตารางเต็ม + ทางเลือก + ข้อดี/ข้อเสีย ที่ `brd.md` §9 — สรุปเฉพาะที่กระทบ PRD โดยตรง:

| # | กระทบ PRD ที่ | สถานะ |
|---|---|---|
| OQ-D4 (เก็บคะแนนรายหมวด) | FR-DATA-03, §6.1 (capability_score_breakdown) | เลื่อน → Phase 5 (ออกแบบรองรับทั้งสองแบบ) |
| OQ-D5 (เก็บ Requirements ใน DB) | FR-VIEW-04, §6.1 (requirements) | เลื่อน → Phase 5 |
| OQ-D6 (Retention/Snapshot) | FR-DATA-04, FR-VIEW-06 | เลื่อน → Phase 5 |
| OQ-R5 (ความถี่ Scrape) | FR-RPA-01, FR-MON-03, A-6 | เลื่อน → Phase 5 |
| OQ-4 (ผู้ใช้ + Login) | §3 (บทบาท), FR-VIEW-01 | เลื่อน → Phase 5 (กรอบบทบาทเป็นเริ่มต้น) |
| OQ-C1/C2/C3/C4 (ที่รัน/บัญชี/MFA/Secret) | SEC-01..05, FR-DATA-07 | เลื่อน → Phase 5 + IT |

---

## 9. แหล่งอ้างอิง

- `00-brief/project-brief.md` §3 (Data Model), §4 (Scope), §5 (OQ)
- `02-requirements/brd.md` §2 (BO), §5 (DR/A), §6 (C), §7 (SC), §9 (OQ), §10 (Unknown)
- `01-research/dashboard-structure-research.md` §2.1–2.6 (โครงสร้างข้อมูล, 6 Pathways, ตาราง Specializations 27 แถว, Aliases, Enroll steps), §6 (Lead Review Decisions)
- `01-research/rpa-tooling-research.md` §6.1–6.3 (ข้อเสนอแนะ + Spike), §9 (Lead Review Decisions)
- `01-research/credential-management-research.md` §3–§5 (Session/Secret/ห้ามทำ), §8 (Lead Review Decisions)
- Microsoft Learn: `introduction-to-pcs` · `specializations` · `specializations-apply` · `partner-capability-score` · `solutions-partner-faq`

---

*จบเอกสาร PRD · Phase 2 — Requirements · ผู้จัดทำ: คิด - กาจัง (BusinessAnalyst) · 2026-12-24*