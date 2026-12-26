# Screen Inventory · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 3 — UX Design (Deliverable #8 ของ Blueprint Package) |
| **ผู้จัดทำ** | เส้น - หมึกจัง (UX) |
| **วันที่** | 2026-12-24 |
| **Item** | #92 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` §3 (Roles/Permission Matrix), §4 (FR-VIEW-01..08, FR-MON-05/06), §6 (Data Model), §7 (US) · `02-requirements/brd.md` §2 (BO), §5–§6 (DR/C), §7 (SC-5) · `02-requirements/business-rules.md` (BR-ST-01..10, BR-CS-01..05, BR-RPA-*, BR-DATA-*) · `02-requirements/acceptance-criteria.md` (AC-VIEW-01..08, AC-MON-05, G-A1/G-A2) · `03-ux/sitemap.md` (Route/Role Matrix) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · ไม่มี Source Code · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** (§5) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **หมายเหตุ:** โปรเจกต์ยังไม่มี Source Code (Blueprint stage) → รายการหน้าจอทั้งหมดมาจากการออกแบบตามสเปค (FR-VIEW-*/FR-MON-*) ไม่ใช่การตรวจโค้ดจริง · ฟิลด์ทุกฟิลด์อ้างอิง Data Model (PRD §6.1)

---

## 1. วิธีอ่าน + มาตรฐานข้ามหน้า

### 1.1 เทมเพลตต่อหน้าจอ

แต่ละหน้ามี: **จุดประสงค์ / RBAC / เนื้อหาและฟิลด์ที่ต้องแสดง / Deep-link / UX States / อ้างอิง**

### 1.2 มาตรฐาน UX States (ทุกหน้าข้อมูล)

> สเปคไม่ได้กำหนดมาตรฐาน 4 สถานะไว้แบบ ez-hotseat (ไม่มี Constraint C-38 ในโปรเจกต์นี้) — ข้อเสนอด้านล่างเป็น **ข้อเสนอ UX** (ไม่ใช่ข้อกำหนดจากสเปค) ให้ Phase 4 ใช้ต่อ:

| สถานะ | มาตรฐาน (ข้อเสนอ UX) | เหตุผลจากสเปค |
|---|---|---|
| **Loading** | Skeleton/Spinner สั้น ๆ + ห้ามแสดงข้อมูลเก่าปนระหว่างโหลด | ข้อมูลมาจาก DB (ไม่ใช่ Live) — โหลดเร็ว (PRD §5.3 PERF-01: ปริมาณข้อมูลเล็ก ~32 เอ็นทิตี้) |
| **Empty** | ข้อความ + คำแนะนำ (เช่น "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล") | ระบบใหม่อาจยังไม่มีข้อมูล (OQ-UX-7) · RPA ล้มเหลวแล้วไม่มีข้อมูลเลย (กรณีขอบเขต) |
| **Error** | ข้อความเข้าใจได้ + ปุ่มลองใหม่ · **ห้ามพังทั้งหน้า** | G-M3: เมื่อ RPA ล้มเหลว Viewer ต้องยังเห็นข้อมูลดีล่าสุด |
| **Stale (เฉพาะของระบบนี้)** | Freshness Bar แสดง "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) **ทุกหน้าข้อมูล** | FR-VIEW-07 · BR-DATA-04 · SC-5 · AC-VIEW-07 — **ข้อกำหนดจากสเปค (ไม่ใช่ข้อเสนอ)** |

### 1.3 มาตรฐานการแสดงผลสถานะ/คะแนน (จากกฎธุรกิจ — บังคับทุกหน้าที่แสดง)

| กฎ | การแสดงผล | หลักฐาน |
|---|---|---|
| **2 ฟิลด์สถานะแยกกัน** — Qualification Status และ Renewal Status | แสดงเป็น 2 ป้ายแยกกัน **ห้ามรวมเป็นสถานะเดียว** · สถานะ "Not applicable"/ปุ่มปิด **ไม่ตีความว่าคะแนนไม่ผ่านเสมอไป** | BR-ST-02/04 · DR-02 · FR-DATA-01 |
| **Qualification Status** มีค่า: `In progress` / `Qualified` / `Enrolled` | ป้ายสีตามค่า (เช่น เทา/เหลือง/เขียว — สีจริง Phase 4) | BR-ST-01 |
| **เกณฑ์ผ่าน Designation: คะแนน ≥70/100** | Score Card แสดงคะแนนรวม + เกณฑ์ 70 + สถานะผ่าน/ไม่ผ่าน | BR-CS-01 |
| **ทุก Metric ต้อง >0** | ถ้ามีหมวดใด = 0 → แสดง "ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70" + ระบุหมวด | BR-CS-02 · G-D4 |
| **เพดาน Benefits ต่อ Solution Area**: Azure=5 · BAp=3 · MW=3 · Security=3 | แสดงเป็นบริบทบน Specialization List/Detail (เช่น "ได้รับ Benefits แล้ว x/5") | BR-ST-07 |
| **Renewal Window = 30 วัน** | แสดงหน้าต่างต่ออายุ + เตือนเมื่อใกล้ครบรอบ (ป้าย/สี) | BR-ST-03 · BO-3 |
| **เก็บทั้ง 6 Pathways** | Overview แสดงครบ 6 (ไม่แสดงแค่ 3 Badges) | BR-ST-05 · DR-03 |
| **Alias (ชื่อเก่า-ใหม่)** | ค้นหาด้วยชื่อเก่าพบรายการ · Detail แสดงชื่อปัจจุบัน (+ ชื่อเก่าถ้ามี) | DR-04 · BR-RPA-06 · FR-DATA-05 |
| **Retired** | ซ่อนค่าเริ่มต้นจาก List + Filter แสดงได้พร้อมป้าย "Retired" | BR-ST-08 · OQ-UX-6 (sitemap) |

### 1.4 ตารางสรุปหน้าจอทั้งหมด

| # | หน้า | Route | RBAC | สถานะ |
|---|---|---|---|---|
| S01 | Login | `/login` | (ไม่ต้อง Login) | 🆕 ออกแบบใหม่ |
| S02 | Overview Dashboard | `/` | ทุกบทบาท | 🆕 |
| S03 | Designation Detail | `/designations/:pathwayId` | ทุกบทบาท | 🆕 |
| S04 | Specialization List | `/specializations` | ทุกบทบาท | 🆕 |
| S05 | Specialization Detail | `/specializations/:specId` | ทุกบทบาท | 🆕 |
| S06 | History View | `/history` | ทุกบทบาท | 🆕 |
| S07 | Run Log | `/ops/runs` | Admin + Operator | 🆕 |
| S08 | Health | `/ops/health` | Admin + Operator | 🆕 |
| S09 | RPA Settings | `/admin/settings` | Admin | 🆕 |
| S10 | User Management | `/admin/users` | Admin | 🆕 |
| S11 | Access Denied | `/403` | ทุกบทบาท (เมื่อถูกปฏิเสธ) | 🆕 |

**คอมโพเนนต์ร่วม (Cross-cutting):** K01 Freshness Bar · K02 Status Badge (Qualification/Renewal) · K03 Score Card · K04 Filter Bar · K05 Alert Banner · K06 Empty State · K07 Data Freshness ("อัปเดตล่าสุดเมื่อ") — ดู §3

---

## 2. รายละเอียดหน้าจอ

### S01 — Login (`/login`)

- **จุดประสงค์:** เข้าใช้งานด้วย **Auth ของ ez-mpcs เอง** — ผู้ใช้ไม่ต้องมีสิทธิ/บัญชี Partner Center (คุณค่าหลักของระบบ)
- **RBAC:** ไม่ต้อง Login (ทุกบทบาทเข้าได้)
- **เนื้อหาและฟิลด์:**
  - ฟอร์ม: ชื่อผู้ใช้ + รหัสผ่าน (หรือกลไกตาม OQ-4 — **Unknown / Requires Validation**, เลื่อน Phase 5)
  - ปุ่ม Submit (Busy state) + Error alert (`role="alert"`)
  - **ห้ามมีข้อความ/ลิงก์ที่บอกให้ผู้ใช้ไป Login Partner Center** (BO-1/C-4 — ผู้ใช้ไม่ต้องมีสิทธิ Partner Center)
  - ลิงก์ "ลืมรหัสผ่าน" — **Unknown** (ขึ้นกับกลไก Auth — OQ-4)
- **Deep-link:** `/login?next=` (เป้าหมายหลัง Login — ต้องเป็น Route ภายในที่ผู้ใช้มีสิทธิ์กัน Open Redirect)
- **UX States:** Error — ข้อความไม่ระบุสาเหตุละเอียด (ไม่เปิดเผยว่าชื่อผู้ใช้ถูกหรือผิด); Success — Redirect ไป `next` หรือ `/`
- **อ้างอิง:** FR-VIEW-01 · BO-1 · C-4 · AC-VIEW-01 · SEC-08 · OQ-UX-3 (sitemap §6)

### S02 — Overview Dashboard (`/`)

- **จุดประสงค์:** ภาพรวมสถานะ Solutions Partner ขององค์กร — 6 Pathways + 3 Badges + สถานะ + สรุปคะแนน (Single source of truth — BO-2)
- **RBAC:** ทุกบทบาท (Admin/Operator/Viewer)
- **เนื้อหาและฟิลด์ (ต่อ Pathway — 6 การ์ด, BR-ST-05/DR-03):**
  - `pathway_name` — Data & AI (Azure) · Digital & App Innovation (Azure) · Infrastructure (Azure) · Business Applications · Modern Work · Security (PRD §6.1/§6.2)
  - `badge` — Badge ที่ผูก (Cloud & AI Platforms / AI Business Solutions / Security — DR-03, PRD §6.2) — **แสดง 3 Badges ด้วย** (FR-VIEW-02: "6 Pathways + 3 Badges")
  - `qualification_status` — ป้ายแยก (BR-ST-01/02)
  - `renewal_status` — ป้ายแยก (BR-ST-02 — ห้ามรวมกับ Qualification)
  - `capability_score` — คะแนนรวม + สถานะผ่านเกณฑ์ ≥70 (BR-CS-01)
  - `anniversary_date` + `eligibility_window` — เตือนเมื่อใกล้ครบรอบ (BR-ST-03 · BO-3)
  - คลิก → S03 Detail
- **องค์ประกอบร่วม:** Freshness Bar (K01/K07) · Alert Banner (K05 — Admin/Operator เมื่อมี Alert ค้าง)
- **Deep-link:** `/?pathway=&badge=` (ไฮไลต์จากลิงก์)
- **UX States:** Loading — Skeleton 6 การ์ด; Empty — "ยังไม่มีข้อมูล" (OQ-UX-7); Error — ข้อความ+ลองใหม่ (ห้ามพังทั้งหน้า — G-M3); **Stale — Freshness Bar แสดงสถานะ RPA** (AC-VIEW-07)
- **อ้างอิง:** FR-VIEW-02 · AC-VIEW-02 · BO-2 · DR-02/03 · BR-ST-01/02/03/05 · BR-CS-01

### S03 — Designation Detail (`/designations/:pathwayId`)

- **จุดประสงค์:** รายละเอียด Pathway — คะแนน (รวม/รายหมวดถ้ามี), Metrics, Anniversary, Renewal Window, สถานะ Qualification/Renewal (FR-VIEW-03)
- **RBAC:** ทุกบทบาท
- **เนื้อหาและฟิลด์ (จาก Data Model `Designation Entity` — PRD §6.1):**
  - `pathway_name` + `badge` (หัวหน้า)
  - **คะแนน:** `capability_score` (รวม 0–100) + **เกณฑ์ ≥70** (BR-CS-01) + สถานะผ่าน/ไม่ผ่าน · `capability_score_breakdown` (รายหมวด Performance/Skilling/Customer Success — BR-CS-03) **ถ้าข้อมูลมี** (OQ-D4 เลื่อน Phase 5 — Data Model รองรับทั้งสองแบบ, FR-DATA-03) · **ทุก Metric ต้อง >0** → ถ้ามีหมวด = 0 แสดงเตือน "ไม่ผ่าน แม้คะแนนรวม ≥70" (BR-CS-02)
  - **สถานะ 2 ฟิลด์แยกกัน:** `qualification_status` (In progress/Qualified/Enrolled — BR-ST-01) + `renewal_status` (BR-ST-02/DR-02) — **ห้ามรวมเป็นฟิลด์เดียว** · "Not applicable"/ปุ่มปิดไม่ตีความว่าคะแนนไม่ผ่าน (BR-ST-04)
  - `anniversary_date` — วันครบรอบ
  - `eligibility_window` — หน้าต่างต่ออายุ 30 วัน (BR-ST-03) + เตือนใกล้ครบรอบ (BO-3)
  - `last_updated` — เวลาอัปเดตล่าสุด (FR-DATA-06)
  - (ถ้ามี) ลิงก์ "ดูประวัติของรายการนี้" → `/history?entity=designation&entityId=...` (OQ-UX-2, sitemap §6)
- **Deep-link:** `/designations/:pathwayId?tab=score|requirements|history`
- **UX States:** Loading — Skeleton; Empty — ไม่จำเป็น (มี `pathwayId` ต้องมีข้อมูล — ถ้าไม่มี → 404); Error — ข้อความ+ลองใหม่; Stale — Freshness Bar
- **อ้างอิง:** FR-VIEW-03 · AC-VIEW-03 · DR-02/03 · BR-ST-01..04 · BR-CS-01..05 · FR-DATA-03/06 · OQ-D4

### S04 — Specialization List (`/specializations`)

- **จุดประสงค์:** รายการ Specializations ทั้งหมด (~27 — จำนวนจริงต้องยืนยัน U-D1) + ค้นหา/กรอง (FR-VIEW-04/08)
- **RBAC:** ทุกบทบาท
- **เนื้อหาและฟิลด์ (ต่อรายการ — จาก `Specialization Entity`, PRD §6.1):**
  - `name` (+ `alias` ชื่อเก่า — แสดงเมื่อค้นหาด้วยชื่อเก่า, DR-04/BR-RPA-06)
  - `solution_area` — Azure / Business Applications / Modern Work / Security
  - `status` — สถานะ (In progress/Qualified/Enrolled ฯลฯ — BR-ST-01)
  - `requirements_progress` — ความคืบหน้า Requirements (เช่น x/y)
  - `prerequisite_designation(s)` — Designation ที่ต้องเป็นก่อน (BR-ST-06)
  - `expiry_date` — วันหมดอายุ
  - `is_retired` — ซ่อนค่าเริ่มต้น; Filter แสดงได้พร้อมป้าย "Retired" (BR-ST-08 · OQ-UX-6)
  - **บริบทเพดาน Benefits ต่อ Solution Area:** Azure=5 · BAp=3 · MW=3 · Security=3 (BR-ST-07) — เช่น "ได้รับ Benefits แล้ว x/5"
  - `last_updated` (FR-DATA-06)
- **Filter/ค้นหา (FR-VIEW-08 · AC-VIEW-08):** Solution Area · สถานะ · Designation (Prerequisite) · ค้นหาชื่อ (รวมชื่อเก่า — Alias) · Retired
- **Deep-link:** `/specializations?area=&status=&designation=&q=&retired=0|1`
- **UX States:** Loading — Skeleton; Empty — "ไม่พบรายการตรงเงื่อนไข" + ปุ่มล้าง Filter; Error — ข้อความ+ลองใหม่; Stale — Freshness Bar
- **อ้างอิง:** FR-VIEW-04/08 · AC-VIEW-04/08 · BR-ST-01/06/07/08 · DR-04 · U-D1

### S05 — Specialization Detail (`/specializations/:specId`)

- **จุดประสงค์:** รายละเอียด Specialization — สถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ, Prerequisite (FR-VIEW-04)
- **RBAC:** ทุกบทบาท
- **เนื้อหาและฟิลด์:**
  - `name` + `alias` (ถ้ามี — DR-04)
  - `solution_area` + เพดาน Benefits ของ Solution นั้น (BR-ST-07)
  - `status` (BR-ST-01) + `requirements_progress` (ความคืบหน้า)
  - `requirements` — เงื่อนไข (Certifications, Customer References, Audit) — **แสดงใน DB หรือลิงก์เอกสาร Learn: Unknown — OQ-D5 เลื่อน Phase 5** → UX รองรับทั้งสองแบบ (ฟิลด์ข้อความ + ลิงก์ถ้ามี)
  - `expiry_date` — วันหมดอายุ
  - `prerequisite_designation(s)` — + **เงื่อนไขการ Enroll:** ถ้า Prerequisite ยังไม่ผ่าน → "ต้อง Enroll Designation ที่ตรงกันก่อน" (BR-ST-06) · ถ้าผ่านแล้ว → 3 ขั้นตอน Enroll (BR-ST-10: 1) Designation Active → 2) ผ่าน Qualification Requirements (Performance+Skilling) → 3) Schedule Audit + ผ่าน Audit)
  - `is_retired` — ป้าย "Retired" ถ้าจริง (BR-ST-08)
  - `last_updated` (FR-DATA-06)
- **Deep-link:** `/specializations/:specId`
- **UX States:** Loading — Skeleton; Empty — ไม่จำเป็น (มี `specId` ต้องมีข้อมูล — ถ้าไม่มี → 404); Error — ข้อความ+ลองใหม่; Stale — Freshness Bar
- **อ้างอิง:** FR-VIEW-04 · AC-VIEW-04 · BR-ST-01/06/07/08/10 · DR-04 · OQ-D5

### S06 — History View (`/history`)

- **จุดประสงค์:** ประวัติการเปลี่ยนสถานะย้อนหลัง — การวิเคราะห์/รายงาน (BO-4, US-04)
- **RBAC:** ทุกบทบาท
- **เนื้อหาและฟิลด์ (จาก `Run/History Entity`, PRD §6.1):**
  - ตาราง: เวลา (`timestamp`) · เอ็นทิตี้ (Designation/Specialization + ชื่อ) · สถานะเดิม → ใหม่ (`status_changes` Snapshot) · รอบการรัน (`run_id`) · `page_version` (ถ้าเปลี่ยน — บ่งชี้การเปลี่ยนบน Dashboard)
  - Filter: Entity (Designation/Specialization) · Entity ID (จากลิงก์ใน S03/S05 — OQ-UX-2) · ช่วงเวลา (`from`/`to`)
  - **ระยะเวลาเก็บประวัติ: Unknown — OQ-D6 เลื่อน Phase 5** (Snapshot รายวัน vs แค่สถานะปัจจุบัน) → แสดงตามข้อมูลที่มี + ข้อความ "ประวัติย้อนหลังตามการเก็บของระบบ"
- **Deep-link:** `/history?entity=&entityId=&from=&to=`
- **UX States:** Loading — Skeleton; Empty — "ยังไม่มีการเปลี่ยนสถานะที่บันทึก"; Error — ข้อความ+ลองใหม่
- **อ้างอิง:** FR-VIEW-06 · AC-VIEW-06 · BO-4 · FR-DATA-04 · BR-DATA-03 · AC-DATA-04 · OQ-D6

### S07 — Run Log (`/ops/runs`)

- **จุดประสงค์:** ประวัติการรัน RPA + ผลลัพธ์ + ความผิดพลาด (สำหรับ Admin/Operator — US-06)
- **RBAC:** Admin ✓ · Operator ✓ · **Viewer ✗ (ซ่อน+403 — AC-MON-05/AC-VIEW-05)**
- **เนื้อหาและฟิลด์ (จาก Run Metadata — FR-RPA-08/BR-RPA-10):**
  - ตารางต่อรอบ: `run_id` · เวลาเริ่ม/จบ (`timestamp`) · ผลลัพธ์ (สำเร็จ/ล้มเหลว/บางส่วน) · เวอร์ชันหน้า (`page_version`) · ระยะเวลา (`duration`) · ข้อผิดพลาด (`error`)
  - Filter: `result` (success/failure/partial) · ช่วงเวลา · `runId`
  - (ถ้ามี Manual Run — OQ-UX-1) ปุ่ม "Run Now" + สถานะการรัน
  - ลิงก์/ ป้าย สาเหตุล้มเหลว: Session หมด (→J5) / Schema เปลี่ยน (→ทีมดูแล) / Scrape error
- **Deep-link:** `/ops/runs?result=&from=&to=&runId=`
- **UX States:** Loading — Skeleton; Empty — "ยังไม่มีการรัน"; Error — ข้อความ+ลองใหม่; **Viewer เข้าตรง → S11 `/403`** (AC-VIEW-05)
- **อ้างอิง:** FR-MON-05 · AC-MON-05 · FR-RPA-08 · BR-RPA-10 · US-06 · AC-VIEW-05 · G-A2

### S08 — Health (`/ops/health`)

- **จุดประสงค์:** สถานะ RPA ปัจจุบัน — Session / รอบล่าสุด / ข้อมูลสดหรือไม่ (Admin/Operator) + จุดตรวจสอบหลัง Re-auth (J5 ขั้น 6)
- **RBAC:** Admin ✓ · Operator ✓ · **Viewer ✗**
- **เนื้อหาและฟิลด์:**
  - **สถานะ Session** — ใช้ได้อยู่/หมดอายุ (FR-RPA-05 · BR-RPA-02) + เวลาที่ตรวจล่าสุด
  - **รอบล่าสุด** — เวลา/ผลลัพธ์/ระยะเวลา (จาก Run Metadata)
  - **ความสดของข้อมูล** — รอบสำเร็จล่าสุด vs ความถี่ที่คาดหวัง (A-6 · FR-MON-03 "ข้อมูลไม่สด") + สถานะ (สำเร็จ/ล้มเหลว/ค้าง — FR-VIEW-07)
  - **Alert ค้าง** — รายการ Alert ที่ยังไม่ปิด (Session/Failure/Stale/Validation — FR-MON-01..04, BR-RPA-03) + ลิงก์ Runbook (FR-MON-02)
  - (ถ้ามี Manual Run — OQ-UX-1) ปุ่ม "Run Now"
  - ข้อมูลดีล่าสุด — ยืนยันว่าข้อมูลยังอยู่แม้รอบล่าสุดล้มเหลว (BR-RPA-05/G-M3)
- **Deep-link:** `/ops/health`
- **UX States:** Loading — Skeleton; Empty — ไม่จำเป็น (ต้องมีการรันอย่างน้อย 1 รอบ — ถ้าไม่มี → Empty "ยังไม่มีการรัน"); Error — ข้อความ+ลองใหม่; **Viewer → `/403`**
- **อ้างอิง:** FR-MON-05 · FR-MON-02/03 · AC-MON-02/03/05 · BR-RPA-02/03/05 · REL-04 · US-05/06

### S09 — RPA Settings (`/admin/settings`)

- **จุดประสงค์:** ตั้งค่า RPA — ความถี่ Scrape + ช่องทาง Alert (US-07)
- **RBAC:** **Admin เท่านั้น** (Operator/Viewer ✗ — PRD §3)
- **เนื้อหาและฟิลด์:**
  - **แท็บ Schedule:** ความถี่ Scrape (FR-RPA-01 · A-6 — **ค่าเริ่มต้นยังไม่ตัดสินใจ: OQ-R5 เลื่อน Phase 5** — รายวัน/รายสัปดาห์/On-demand) + คำอธิบายผลข้างเคียง (ข้อมูลสด vs ความเสี่ยงถูกบล็อก R-1) + ผลต่อเงื่อนไข Alert "ข้อมูลไม่สด" (BR-RPA-03 ง · FR-MON-03)
  - **แท็บ Alerts:** ช่องทาง Alert (Email/Teams — **ยืนยันช่องทางใน Phase 5** — FR-MON-06 · AC-MON-06) + (ถ้ามี) ผู้รับต่อช่องทาง
  - (ถ้า OQ-UX-1 = ก) สลับ "อนุญาตให้ Operator กดรันเอง" (PRD §3 หมายเหตุ "✓*")
  - ปุ่มบันทึก + สถานะบันทึกสำเร็จ
- **Deep-link:** `/admin/settings?tab=schedule|alerts`
- **UX States:** Loading — Skeleton; Error — ข้อความ+ลองใหม่; Success — Toast/ข้อความบันทึกสำเร็จ; **Operator/Viewer → `/403`**
- **อ้างอิง:** US-07 · FR-RPA-01 · FR-MON-06 · AC-MON-06 · A-6 · OQ-R5 · PRD §3

### S10 — User Management (`/admin/users`)

- **จุดประสงค์:** จัดการผู้ใช้และบทบาท (US-08) — คุมการเข้าถึงข้อมูล (FR-VIEW-05)
- **RBAC:** **Admin เท่านั้น** (Operator/Viewer ✗ — PRD §3)
- **เนื้อหาและฟิลด์ (จาก `User/Role Entity`, PRD §6.1):**
  - รายการผู้ใช้: ชื่อผู้ใช้ · บทบาท (Admin/Operator/Viewer — กรอบเริ่มต้น, OQ-4 ยังเปิด) · สถานะ (ใช้งาน/ปิดใช้งาน)
  - ฟอร์มเพิ่มผู้ใช้ + กำหนดบทบาท · แก้บทบาท · ปิดใช้งาน
  - **Least Privilege** (BR-ACC-03) — บทบาทเท่าที่จำเป็น
  - (UX เสนอ — ไม่ใช่ข้อกำหนดจากสเปค) กันปิดบัญชี Admin สุดท้าย
  - **กลไกสร้างผู้ใช้/Invite: Unknown — ขึ้นกับ OQ-4 (Login ยังไง) เลื่อน Phase 5**
- **Deep-link:** `/admin/users?q=&role=&cursor=`
- **UX States:** Loading — Skeleton; Empty — "ยังไม่มีผู้ใช้"; Error — ข้อความ+ลองใหม่; **Operator/Viewer → `/403`**
- **อ้างอิง:** US-08 · FR-VIEW-05 · AC-VIEW-05 · BR-ACC-02/03 · OQ-4

### S11 — Access Denied (`/403`)

- **จุดประสงค์:** ปฏิเสธเมื่อผู้ใช้เข้าหน้าเกินสิทธิ์ (AC-VIEW-05 · G-A2)
- **RBAC:** ทุกบทบาท (เมื่อถูกปฏิเสธ)
- **เนื้อหาและฟิลด์:**
  - ข้อความ "คุณไม่มีสิทธิ์เข้าถึงหน้านี้"
  - ปุ่มกลับ Overview (`/`)
  - `?from=` — บอกหน้าเดิมที่พยายามเข้า (ไม่เปิดเผยว่าในหน้านั้นมีอะไร)
  - **ไม่ Logout / ไม่บล็อกทั้งระบบ** — ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้ (FR-VIEW-05)
- **Deep-link:** `/403?from=`
- **UX States:** ไม่จำเป็น (หน้าคงที่)
- **อ้างอิง:** AC-VIEW-05 · G-A2 · FR-VIEW-05 · BR-ACC-02

---

## 3. คอมโพเนนต์ร่วม (Cross-cutting Components)

| # | คอมโพเนนต์ | เนื้อหา/พฤติกรรม | ปรากฏบน | อ้างอิง |
|---|---|---|---|---|
| **K01** | **Freshness Bar** | "อัปเดตล่าสุดเมื่อ {เวลา}" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) — **แสดงทุกหน้าข้อมูล** · เด่นขึ้นเมื่อสถานะล้มเหลว/ค้าง (OQ-UX-8) | S02–S06 | FR-VIEW-07 · BR-DATA-04 · SC-5 · AC-VIEW-07 |
| **K02** | **Status Badge** | ป้าย Qualification Status (In progress/Qualified/Enrolled) + ป้าย Renewal Status — **แยกกัน 2 ป้าย** (BR-ST-02) · "Not applicable" ไม่ตีความว่าคะแนนไม่ผ่าน (BR-ST-04) | S02/S03/S04/S05 | BR-ST-01/02/04 · DR-02 |
| **K03** | **Score Card** | คะแนนรวม 0–100 + เกณฑ์ ≥70 (BR-CS-01) + สถานะผ่าน/ไม่ผ่าน · เตือนเมื่อมี Metric = 0 (BR-CS-02) · รายหมวดถ้ามี (OQ-D4) | S02/S03 | BR-CS-01/02/03 · FR-VIEW-03 |
| **K04** | **Filter Bar** | Solution Area / สถานะ / Designation / ค้นหาชื่อ (รวมชื่อเก่า — Alias) / Retired | S04 (และ S06/S07/S10 ตามหน้า) | FR-VIEW-08 · AC-VIEW-08 · DR-04 |
| **K05** | **Alert Banner** | Alert ค้าง (Session หมดอายุ/Failure/Stale/Validation) + ลิงก์ Runbook — **Admin/Operator เท่านั้น** (Viewer ไม่รับ Alert) · ตำแหน่ง/พฤติกรรม: OQ-UX-4 (sitemap §6) | Header ทุกหน้า (Admin/Operator) | FR-MON-01..04 · AC-MON-02 · BR-RPA-03 |
| **K06** | **Empty State** | ข้อความ + คำแนะนำ (เช่น "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" — OQ-UX-7) | ทุกหน้าข้อมูล | OQ-UX-7 (journeys §8) |
| **K07** | **Data Freshness (ฟิลด์)** | `last_updated` ต่อเอ็นทิตี้ + เวลา Scrape สำเร็จล่าสุด (ระบบ) | S02–S06 | FR-DATA-06 · SC-5 |

---

## 4. สรุปการแมป → เฟสถัดไป

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| ฟิลด์ต่อหน้า (§2) | **Phase 4 (UI — Wireframes + Component Spec)**: วาดฟิลด์ตาม Data Model (PRD §6.1) · **Phase 5 (API Spec + ERD)**: Endpoint/ฟิลด์ต่อหน้า |
| มาตรฐานการแสดงผลสถานะ/คะแนน (§1.3) | **Phase 4** (Component Spec K02/K03) · **Phase 6** (ตรวจตาม BR-ST/BR-CS) |
| คอมโพเนนต์ร่วม (§3) | **Phase 4** (Component Spec) · **Phase 5** (API สถานะ RPA/Alert) |
| Unknown/OQ (§5) | **Lead รีวิว** → OQ ที่กระทบขอบเขตธุรกิจส่งเจ้าของ · ที่เหลือ Lead ตัดสินได้ |

---

## 5. Open Questions / Unknown (Screen Inventory)

> สรุปจากทั้ง 3 เอกสาร Phase 3 — ดูรายละเอียดทางเลือก+ข้อดี/ข้อเสียที่ `sitemap.md` §6 (OQ-UX-1..6) และ `user-journey-flow.md` §8 (OQ-UX-7..10)

| # | ประเด็น | สถานะ | กระทบ |
|---|---|---|---|
| OQ-UX-1 | Manual Run — ตำแหน่ง UI + สิทธิ์ Operator (PRD §3 "✓*") | Lead ตัดสินได้ (แต่กระทบสิทธิ์ → ยืนยันเจ้าของก่อน Implement) | S07/S08/S09 |
| OQ-UX-2 | History — หน้าเดียวรวม vs แท็บใน Detail | Lead ตัดสินได้ (แนะนำ: หน้าเดียว+ทางลัด) | S03/S05/S06 |
| OQ-UX-3 | กลไก Auth ของ ez-mpcs (OQ-4 เลื่อน) | **ส่งเจ้าของ — เลื่อน Phase 5** | S01/S10 |
| OQ-UX-4 | Alert Banner ในแอป — ตำแหน่ง/ลิงก์ Runbook | Lead ตัดสินได้ (แนะนำ: Banner ค้าง) | Header ทั้งหมด |
| OQ-UX-5 | หน้า Profile ของผู้ใช้เอง | Lead ตัดสินได้ (แนะนำ: ไม่เพิ่ม — ตามสเปค) | — |
| OQ-UX-6 | การแสดงรายการ Retired | Lead ตัดสินได้ (แนะนำ: Filter + ป้าย) | S04/S05 |
| OQ-UX-7 | Empty state ระบบใหม่ (ยังไม่เคย Scrape) | Lead ตัดสินได้ (แนะนำ: Empty + Freshness "ยังไม่มีการอัปเดต") | S02–S06 |
| OQ-UX-8 | ระดับความเด่นเตือน "ข้อมูลไม่สด" ให้ Viewer | Lead ตัดสินได้ (แนะนำ: Banner เมื่อล้มเหลว/ค้าง) | K01 |
| OQ-UX-9 | Runbook — เอกสารภายนอก vs หน้าในแอป | **Unknown — ยืนยันทีมดูแล/IT** (แนะนำ: ลิงก์ Wiki) | S08/K05 |
| OQ-UX-10 | Alert ถึง Viewer เมื่อใกล้ครบรอบ/คะแนนตกเกณฑ์ (BO-3 vs FR-MON) | **ส่งเจ้าของ — กระทบขอบเขตธุรกิจ** | S02/S03/K05 |
| OQ-D4 | เก็บ Capability Score รายหมวด? | เลื่อน Phase 5 (Data Model รองรับทั้งสองแบบ) | S03/K03 |
| OQ-D5 | เก็บ Requirements ใน DB หรือลิงก์? | เลื่อน Phase 5 | S05 |
| OQ-D6 | Retention/ประวัติ | เลื่อน Phase 5 | S06 |
| OQ-R5 | ความถี่ Scrape | เลื่อน Phase 5 | S09 |
| U-D1 | จำนวน/ชื่อ Specializations จริงใน Dashboard (~27) | ยืนยันด้วยบัญชีจริง (Spike/IT) | S04/S05 |
| U-D5 | Capability Score แสดงรายหมวดใน Dashboard จริงหรือไม่ | ยืนยันด้วยบัญชีจริง | S03/K03 |

---

*จบเอกสาร Screen Inventory · Phase 3 — UX Design · ผู้จัดทำ: เส้น - หมึกจัง (UX) · 2026-12-24 · Item #92*