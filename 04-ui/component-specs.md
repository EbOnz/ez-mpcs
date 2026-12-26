# Component Specifications · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 4 — UI Design (Deliverable #11 ของ Blueprint Package) |
| **ผู้จัดทำ** | วาด - ห่านจัง (UI) |
| **วันที่** | 2026-12-24 |
| **Item** | #94 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `03-ux/screen-inventory.md` (§1.2 UX States, §1.3 มาตรฐานสถานะ/คะแนน, §2 S01–S11, §3 K01–K07) · `03-ux/sitemap.md` (§5 Navigation, §8 Lead Decisions) · `03-ux/user-journey-flow.md` (J1–J10, §10 Lead Decisions) · `02-requirements/prd.md` (§3 Permission Matrix, §4 FR-VIEW/FR-MON/FR-RPA/FR-DATA, §6 Data Model) · `02-requirements/business-rules.md` (BR-ST/BR-CS/BR-RPA/BR-DATA/BR-ACC) · `02-requirements/acceptance-criteria.md` (AC-VIEW/AC-MON, G-A/G-M/G-D) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · **ไม่มี Source Code** — Props/States อธิบายเป็นข้อความ (ไม่ใช่โค้ด) · ทุกข้อสรุปมีหลักฐานอ้างอิง · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** · จุดที่ไม่ชัดเจน → **Open Questions** (§12) · **ทำตาม Lead Review Decisions ใน `03-ux/` — ไม่ย้อนกลับ**

---

## 1. วิธีอ่าน + มาตรฐานข้ามคอมโพเนนต์

### 1.1 เทมเพลตต่อคอมโพเนนต์

แต่ละคอมโพเนนต์มี: **วัตถุประสงค์ · ปรากฏบนหน้าใด · States (Loading/Empty/Error/Stale) · Accessibility · อ้างอิง** (ตาม Handoff) · เพิ่ม **พฤติกรรม/ฟิลด์** เมื่อจำเป็น

### 1.2 มาตรฐานข้ามคอมโพเนนต์

- **UX States (`screen-inventory.md` §1.2 — ข้อเสนอ UX):** ทุกหน้าข้อมูลมี **Loading (Skeleton + `aria-busy`) / Empty (ข้อความ+คำแนะนำ+CTA) / Error (รายส่วน + ลองใหม่ — ห้ามพังทั้งหน้า) / Stale (Freshness Bar)**
- **Stale = ข้อกำหนดจากสเปค** (ไม่ใช่ข้อเสนอ): Freshness Bar ทุกหน้าข้อมูล (FR-VIEW-07/BR-DATA-04/AC-VIEW-07) + **Banner เด่นเมื่อล้มเหลว/ค้าง** (OQ-UX-8 = ข)
- **มาตรฐานสถานะ/คะแนน (§1.3 — บังคับ):** 2 ป้ายแยก · เกณฑ์ ≥70 · เตือน Metric=0 · เพดาน Benefits · Renewal Window 30 วัน · 6 Pathways · Alias · Retired → ดู `design-system.md` §7
- **ไม่พึ่งสีอย่างเดียว:** ทุกสถานะมี สี + สัญลักษณ์ + ข้อความ
- **RBAC:** แสดง/ซ่อนตาม Permission Matrix (PRD §3) — บังคับทั้ง UI (ซ่อนเมนู) และ Server (403) — AC-VIEW-05/G-A2

### 1.3 รายชื่อคอมโพเนนต์

| # | คอมโพเนนต์ | สถานะ | ที่มา |
|---|---|---|---|
| K01 | Freshness Bar | กำหนดแล้ว | `screen-inventory.md` §3 |
| K02 | Status Badge (2 ป้ายแยก) | กำหนดแล้ว | §3 · BR-ST-01/02/04 |
| K03 | Score Card | กำหนดแล้ว | §3 · BR-CS-01/02/03 |
| K04 | Filter Bar | กำหนดแล้ว | §3 · FR-VIEW-08 |
| K05 | Alert Banner | กำหนดแล้ว | §3 · FR-MON-01..04 |
| K06 | Empty State | กำหนดแล้ว | §3 · OQ-UX-7 |
| K07 | Data Freshness (ฟิลด์) | กำหนดแล้ว | §3 · FR-DATA-06 |
| **K08** | `AppShell` (Header + Menu + Banner/Freshness placement) | **Phase 4 เสนอ** | `sitemap.md` §5 (ต้องจัดโครงสร้างร่วม) |
| **K09** | `DataTable` | **Phase 4 เสนอ** | S04/S06/S07/S10 (ตารางร่วม 4 หน้า) |
| **K10** | `RoleBadge` | **Phase 4 เสนอ** | S10 + Header (แสดงบทบาท) |
| **K11** | `ConfirmDialog` | **Phase 4 เสนอ** | S10 (ปิดใช้งานผู้ใช้ — การกระทำที่ไม่ย้อนกลับง่าย) |
| **K12** | `Toast` | **Phase 4 เสนอ** | S09/S10 (บันทึกสำเร็จ) |

> K08–K12 **ไม่อยู่ใน `screen-inventory.md` §3** — เสนอเป็นคอมโพเนนต์ร่วมใหม่ (เหมือนที่ ez-hotseat เสนอ C13–C18) · Lead รับ/ปฏิเสธได้

---

## 2. K01 — Freshness Bar

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | แสดง "อัปเดตล่าสุดเมื่อ {เวลา}" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) — **ทำให้ความสดของข้อมูลมองเห็นได้เสมอ** |
| **ปรากฏบน** | **ทุกหน้าข้อมูลหลัง Login (S02–S10)** — K01 ระบุ S02–S06; AC-VIEW-07 ระบุ "หน้าใดก็ได้" → แสดงทุกหน้าเพื่อรองรับทั้งสอง (S01/S11 ไม่มีบริบทข้อมูล) |
| **อ้างอิง** | FR-VIEW-07 · BR-DATA-04 · SC-5 · AC-VIEW-07 · `screen-inventory.md` §3/K01 · OQ-UX-7/8 |

**พฤติกรรม/ฟิลด์:**
- ข้อความ "อัปเดตล่าสุดเมื่อ {เวลา}" (เวลา = รอบ Scrape สำเร็จล่าสุด — K07)
- สถานะ RPA: **สำเร็จ / ล้มเหลว / ค้าง** (FR-VIEW-07) + ไอคอน/สีตามสถานะ (`design-system.md` §2.2)
- **ยังไม่เคยอัปเดต** (ระบบใหม่) → "ยังไม่มีการอัปเดต" (OQ-UX-7 = ก)
- **เด่นขึ้นเมื่อล้มเหลว/ค้าง** (OQ-UX-8 = ข): สี/ไอคอนเปลี่ยน + มี **Banner เด่น** (§6/K05) — ไม่แสดงเมื่อ "สำเร็จ"
- บนจอเล็ก: ย่อเป็นไอคอน+Tooltip (`sitemap.md` §5.3)

**States:**
- **Loading** — Skeleton แถบบาง ๆ (หรือค่าเดิมระหว่างรีเฟรช — ห้ามแสดงข้อมูลปน)
- **Stale** — นี่คือตัวแสดง Stale เอง (สถานะ RPA + เวลา)
- **Error** — ถ้าโหลดสถานะ RPA ไม่สำเร็จ → แสดง "—", + ข้อความ (ไม่พังทั้งหน้า)

**Accessibility:**
- อ่านด้วย Screen Reader ได้ (ข้อความ + สถานะ) · สถานะไม่พึ่งสีอย่างเดียว (มีไอคอน/ข้อความ)
- เมื่อสถานะเปลี่ยนเป็น ล้มเหลว/ค้าง → `aria-live="polite"` (ประกาศการเปลี่ยน — ไม่รบกวน)
- `role="status"` (ไม่ใช่ `alert` — ไม่ใช่เหตุการณ์เร่งด่วนตัวเดียว)

---

## 3. K02 — Status Badge (2 ป้ายแยก)

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | แสดงสถานะเป็น **ป้ายแยก 2 ป้าย** — Qualification Status และ Renewal Status (**ห้ามรวมเป็นสถานะเดียว**) |
| **ปรากฏบน** | S02 (Overview — ต่อ Pathway) · S03 (Designation Detail) · S04 (List — คอลัมน์สถานะ) · S05 (Specialization Detail) |
| **อ้างอิง** | BR-ST-01/02/04 · DR-02 · FR-DATA-01 · `screen-inventory.md` §1.3/§3/K02 |

**พฤติกรรม/ฟิลด์ (บังคับตาม §1.3):**
- **ป้ายที่ 1 — Qualification Status** (BR-ST-01): `In progress` (เทา "กำลังดำเนินการ" ◐) / `Qualified` (เหลือง "เกณฑ์ครบ" ✓) / `Enrolled` (เขียว "ได้รับ Benefits แล้ว" ✓✓)
- **ป้ายที่ 2 — Renewal Status** (BR-ST-02 — **แยกกัน**): ค่าจริง **Unknown/U-UI-1** · ภายใน Renewal Window 30 วัน → เหลือง "ใกล้ครบรอบ" (!) · ≤7 วัน (ข้อเสนอ OQ-UI-4) → แดง "เร่งด่วน" (!!)
- **"Not applicable" / ปุ่มปิด** (BR-ST-04): ป้ายเทา **"ไม่ตีความว่าคะแนนไม่ผ่านเสมอไป"** — ห้ามแสดงปนกับคะแนน
- **ห้ามรวม 2 ป้ายเป็นสถานะเดียว** (BR-ST-02/DR-02 — เอกสารทางการยืนยันว่า 2 อย่างต่างกัน)

**States:** แสดงสถานะเดียว (ไม่มีการโหลด) — แต่ต้องรองรับการอัปเดตเมื่อข้อมูลเปลี่ยน (SSE/รีเฟรช)

**Accessibility:**
- **ไม่พึ่งสีอย่างเดียว** — สี + สัญลักษณ์ + ข้อความ (`design-system.md` §5/§7)
- `aria-label` อธิบาย (เช่น "สถานะ Qualification: เกณฑ์ครบ" / "สถานะ Renewal: ใกล้ครบรอบ")
- 2 ป้ายอ่านแยกกัน (Screen Reader ไม่สับสนว่าเป็นสถานะเดียว)

---

## 4. K03 — Score Card

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | แสดง Capability Score (0–100) + **เกณฑ์ ≥70** + สถานะผ่าน/ไม่ผ่าน + **เตือนเมื่อมี Metric = 0** |
| **ปรากฏบน** | S02 (สรุปคะแนนต่อ Pathway) · S03 (Designation Detail — แท็บ Score) |
| **อ้างอิง** | BR-CS-01/02/03 · FR-VIEW-03 · `screen-inventory.md` §1.3/§3/K03 · G-D4 |

**พฤติกรรม/ฟิลด์ (บังคับตาม §1.3):**
- คะแนนรวม 0–100 (ตัวเลขใหญ่) + **เส้น/ป้ายเกณฑ์ 70** (BR-CS-01)
- สถานะ: **ผ่าน** (เขียว — คะแนน ≥70 **และ** ทุก Metric >0) / **ไม่ผ่าน** (แดง)
- **ทุก Metric ต้อง >0** (BR-CS-02): ถ้ามีหมวด = 0 → แถบเตือน **"ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70"** + **ระบุหมวด** (ห้ามแสดงว่าผ่านเพราะคะแนนรวม — G-D4)
- **รายหมวด** (Performance/Skilling/Customer Success — BR-CS-03): แสดง **ถ้าข้อมูลมี** (OQ-D4 — Data Model รองรับทั้งสองแบบ) · ถ้าไม่มี → "รายละเอียดรายหมวด — รอการยืนยันข้อมูล" (**ไม่เดา/ไม่คำนวณแทน** — U-D5)
- คะแนน <70 → แสดง "ไม่ผ่านเกณฑ์" + คะแนนขาด (70 − คะแนน) (J2 Branch)

**States:**
- **Loading** — Skeleton รูปการ์ดคะแนน
- **Empty** — ไม่มีข้อมูลคะแนน → "ยังไม่มีการอัปเดตคะแนน" (ไม่จำเป็น — มี `pathwayId` ต้องมีข้อมูล)
- **Error** — ErrorBoundary รายส่วน + ลองใหม่ (ไม่พังทั้งหน้า)
- **Stale** — Freshness Bar (K01) บอกว่าคะแนนอาจไม่สด

**Accessibility:**
- คะแนนมีข้อความประกอบ (ไม่พึ่งสี — เขียว/แดงมีข้อความ "ผ่าน/ไม่ผ่าน")
- แถบเตือน Metric=0 มี `role="alert"` หรือข้อความชัดเจน
- เส้นเกณฑ์ 70 มี `aria-label` (เช่น "เกณฑ์ผ่าน: 70 จาก 100")

---

## 5. K04 — Filter Bar

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | ค้นหา/กรองรายการ — **แชร์ตัวกรองกับ URL** (Deep-link) |
| **ปรากฏบน** | S04 (Specialization List — Solution Area/Status/Designation/ค้นหา/Alias/Retired) · S06 (History — Entity/EntityId/ช่วงเวลา) · S07 (Run Log — result/ช่วงเวลา/runId) · S10 (Users — ค้นหา/Role) |
| **อ้างอิง** | FR-VIEW-08 · AC-VIEW-08 · DR-04 · `screen-inventory.md` §3/K04 · `sitemap.md` §3 (URL State) |

**พฤติกรรม/ฟิลด์:**
- **S04:** Solution Area · สถานะ · Designation (Prerequisite) · ค้นหาชื่อ (**รวมชื่อเก่า — Alias** — DR-04/BR-RPA-06) · Retired (`retired=1` — ซ่อนค่าเริ่มต้น, OQ-UX-6)
- **S06:** Entity (Designation/Specialization) · Entity ID (จากลิงก์ S03/S05 — OQ-UX-2) · ช่วงเวลา `from`/`to`
- **S07:** `result` (success/failure/partial) · ช่วงเวลา · `runId`
- **S10:** ค้นหาชื่อ · Role (Admin/Operator/Viewer)
- **แชร์ตัวกรองกับ URL** (`?area=&status=&designation=&q=&retired=` ฯลฯ) — Deep-link เข้าถึงได้ตรง (FR-VIEW-08/AC-VIEW-08)
- Empty (ไม่มีรายการตรง) → K06 + ปุ่มล้าง Filter

**States:**
- **Loading** — Skeleton รูปช่องกรอง
- **Empty** — (ตัวกรองเองไม่ Empty — แต่ผลกรองอาจ Empty → K06)
- **Error** — ErrorBoundary รายส่วน + ลองใหม่

**Accessibility:**
- ช่องกรอกมี `label` · ปุ่มกรองมี `aria-pressed` (เลือก/ไม่เลือก)
- ผลกรองประกาศผ่าน `aria-live="polite"` (จำนวนรายการ)
- ค้นหาด้วยชื่อเก่า (Alias) → พบรายการ (DR-04)

---

## 6. K05 — Alert Banner

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | แสดง Alert ค้าง (Session หมดอายุ/Failure/Stale/Validation) + ลิงก์ Runbook — **Admin/Operator เท่านั้น** |
| **ปรากฏบน** | **Header ทุกหน้า** (Admin/Operator) — ค้างเมื่อมี Alert ยังไม่ปิด (OQ-UX-4 = ก) · **ไม่แสดงให้ Viewer** (FR-MON: Viewer ไม่รับ Alert) |
| **อ้างอิง** | FR-MON-01..04 · AC-MON-02 · BR-RPA-03 · `screen-inventory.md` §3/K05 · OQ-UX-4/8/9 |

**พฤติกรรม/ฟิลด์:**
- **ประเภท Alert** (FR-MON-01..04): Session หมดอายุ (แดง) · Failure/Scrape error (แดง) · Schema Validation ล้มเหลว (แดง) · Stale/ข้อมูลไม่สด (เหลือง)
- **ค้างบน Header ทุกหน้า** เมื่อมี Alert ยังไม่ปิด (OQ-UX-4 = ก) — **ไม่ปิดเงียบ** (Alert ซ้ำตามรอบ — J5/C-2)
- **ลิงก์ Runbook** → เอกสารภายนอก Wiki/SharePoint (OQ-UX-9 = ก — **สมมติฐานทำงาน**, ยืนยัน Phase 5 — R-6/R-8)
- **เด่นเมื่อล้มเหลว/ค้าง** (OQ-UX-8 = ข) — Banner เด่นบนสุด + Freshness Bar เด่นขึ้น
- **Viewer ไม่เห็น** — Viewer เห็นเฉพาะ "ข้อมูลอาจไม่สด" (Stale Banner §2.4 ใน `wireframes.md`) ไม่เห็นรายละเอียด Alert ภายใน

**States:**
- **Loading** — ไม่แสดงระหว่างโหลด (แสดงเมื่อได้ข้อมูล Alert แล้ว)
- **Empty** — ไม่มี Alert ค้าง → ไม่แสดง (Header ปกติ)
- **Error** — ถ้าโหลด Alert ไม่สำเร็จ → ไม่แสดง (ไม่พังทั้งหน้า)

**Accessibility:**
- `role="alert"` (เหตุการณ์สำคัญ) หรือ `role="status"` (Stale) — ตามความเร่งด่วน
- ปุ่ม/ลิงก์ (Runbook, ดู Run Log) โฟกัสได้ · ข้อความมี `aria-label`
- ไม่กลบเนื้อหาสำคัญ (ตำแหน่งบน Header — เลื่อนเนื้อหาลง)

---

## 7. K06 — Empty State

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | สถานะไม่มีข้อมูล — ข้อความ + คำแนะนำ + (ถ้ามี) CTA |
| **ปรากฏบน** | ทุกหน้าข้อมูล (S02–S10) |
| **อ้างอิง** | OQ-UX-7 (Lead = ก) · `screen-inventory.md` §1.2/§3/K06 |

**พฤติกรรม/ฟิลด์ (ต่อหน้า — OQ-UX-7 = ก):**

| หน้า | ข้อความ | CTA |
|---|---|---|
| S02 Overview | "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" + Freshness "ยังไม่มีการอัปเดต" | (ติดต่อผู้ดูแล) |
| S04 List | "ไม่พบรายการตรงเงื่อนไข" | [ล้าง Filter] |
| S06 History | "ยังไม่มีการเปลี่ยนสถานะที่บันทึก" | — |
| S07 Run Log | "ยังไม่มีการรัน" | — |
| S10 Users | "ยังไม่มีผู้ใช้" | [ + เพิ่มผู้ใช้ ] |

**States:** K06 เป็นตัวสถานะ **Empty** เอง — มีข้อความ + คำแนะนำ (ไม่ใช่แค่ข้อความเปล่า)

**Accessibility:**
- ข้อความอ่านด้วย Screen Reader ได้ · ไอคอนประกอบ `aria-hidden="true"` (มีข้อความ)
- CTA โฟกัสได้

---

## 8. K07 — Data Freshness (ฟิลด์)

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | ฟิลด์ `last_updated` ต่อเอ็นทิตี้ + เวลา Scrape สำเร็จล่าสุด (ระบบ) — แสดงให้ Viewer เห็น |
| **ปรากฏบน** | S02–S06 (ต่อเอ็นทิตี้) + Freshness Bar (ระดับระบบ) |
| **อ้างอิง** | FR-DATA-06 · SC-5 · BR-DATA-04 · `screen-inventory.md` §3/K07 |

**พฤติกรรม/ฟิลด์:**
- `last_updated` ต่อเอ็นทิตี้ (Designation/Specialization) — แสดงใน Detail (S03/S05) และ List (S04)
- เวลา Scrape สำเร็จล่าสุด (ระดับระบบ) → Freshness Bar (K01)
- **แสดงให้ Viewer เห็น** (BR-DATA-04 — ไม่ใช่แค่ Admin)

**States:**
- **Loading** — "—" ระหว่างโหลด
- **Empty** — ยังไม่เคยอัปเดต → "ยังไม่มีการอัปเดต" (OQ-UX-7)
- **Error** — "—" + ข้อความ (ไม่พัง)

**Accessibility:** อ่านได้ (ข้อความ + เวลา) · ไม่พึ่งสี

---

## 9. คอมโพเนนต์ใหม่ (Phase 4 เสนอ — K08–K12)

> ไม่อยู่ใน `screen-inventory.md` §3 — เสนอเพราะจำเป็นต่อหน้า/ฟีเจอร์ · Lead รับ/ปฏิเสธได้

### K08 — `AppShell` 🆕

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | โครงรวมของแอป — Header (Logo + เมนู 2 กลุ่ม + โปรไฟล์) + Alert Banner (K05) + Freshness Bar (K01) + Breadcrumbs + เนื้อหา |
| **ปรากฏบน** | ทุกหน้าหลัง Login (S02–S10) |
| **อ้างอิง** | `sitemap.md` §2/§4/§5 · K01/K05/K07 · PRD §3 (RBAC) |

**พฤติกรรม/ฟิลด์:**
- **Header:** Logo (→ `/`) · เมนูกลุ่ม A (Overview/Specializations/History — ทุกบทบาท) · เมนูกลุ่ม B (Run Log/Health — Admin+Operator; Settings/Users — Admin) · ชื่อผู้ใช้+บทบาท (K10)+Logout (ไม่มีหน้า Profile — OQ-UX-5)
- **แสดง/ซ่อนเมนูตาม RBAC** (PRD §3) — Viewer ไม่เห็นกลุ่ม B · บังคับทั้ง UI + Server (AC-VIEW-05/G-A2)
- **Alert Banner (K05)** ใต้ Header (Admin/Operator) · **Freshness Bar (K01)** · **Breadcrumbs** (§5.2)
- **Mobile:** เมนูย่อเป็น Hamburger (`sitemap.md` §5.3 — OQ-UI-2)

**States:** Loading — Skeleton รูป Shell · Error — ErrorBoundary รายส่วน (ไม่พังทั้ง Shell)

**Accessibility:**
- เมนูเป็น `<nav>` + `aria-current="page"` (หน้าปัจจุบัน)
- Hamburger มี `aria-label` + เปิด/ปิดด้วยคีย์บอร์ด
- โฟกัสไม่หายเมื่อเปลี่ยนหน้า

### K09 — `DataTable` 🆕

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | ตารางร่วมสำหรับรายการข้อมูล (S04/S06/S07/S10) — Header sticky, แถว, Filter, Pagination |
| **ปรากฏบน** | S04 (Specialization List) · S06 (History) · S07 (Run Log) · S10 (Users) |
| **อ้างอิง** | FR-VIEW-04/06 · FR-MON-05 · `screen-inventory.md` §2 |

**พฤติกรรม/ฟิลด์:**
- คอลัมน์ตามหน้า (S04: ชื่อ+Alias/Area/สถานะ/ความคืบหน้า/หมดอายุ · S06: เวลา/เอ็นทิตี้/สถานะเดิม→ใหม่/run · S07: run_id/เวลา/ผลลัพธ์/version/ระยะเวลา/error · S10: ชื่อ/บทบาท/สถานะ/การกระทำ)
- **บนจอเล็ก → Cards** (`sitemap.md` §5.3 — OQ-UI-2)
- Pagination (S10 ใช้ `cursor` — `sitemap.md` §3)
- แถวคลิกได้ → Detail (S04→S05, S06→Detail)

**States:** Loading — Skeleton แถว · Empty — K06 · Error — ErrorBoundary + ลองใหม่

**Accessibility:**
- `scope`/`header` ที่อ่านได้ · แถวมี `aria-label`
- คีย์บอร์ด: เดินแถวด้วยลูกศร, Enter → Detail
-บนจอเล็ก (Cards) อ่านได้เหมือนตาราง

### K10 — `RoleBadge` 🆕

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | ป้ายแสดงบทบาท (Admin/Operator/Viewer) — ช่วยยืนยันสิทธิ์ที่เห็น |
| **ปรากฏบน** | S10 (คอลัมน์บทบาท) · Header (ชื่อผู้ใช้) |
| **อ้างอิง** | PRD §3 · FR-VIEW-05 · `sitemap.md` §5.1 |

**พฤติกรรม/ฟิลด์:**
- 3 บทบาท: Admin / Operator / Viewer (กรอบเริ่มต้น — OQ-4 ยังเปิด, เลื่อน Phase 5)
- สี/ป้ายตามบทบาท (ข้อเสนอ — ไม่ผูกสีเฉพาะ, มีข้อความ)

**States:** แสดงค่าเดียว (ไม่มีการโหลด)

**Accessibility:** `aria-label` (เช่น "บทบาท: Admin") · ไม่พึ่งสีอย่างเดียว

### K11 — `ConfirmDialog` 🆕

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | ยืนยันการกระทำที่ไม่ย้อนกลับง่าย (ปิดใช้งานผู้ใช้ — S10) |
| **ปรากฏบน** | S10 (ปิดใช้งาน/เปิดใช้งานผู้ใช้) · (ถ้ามี) การกระทำเสี่ยงอื่น |
| **อ้างอิง** | US-08 · `screen-inventory.md` S10 · (ข้อเสนอ — สเปคไม่ได้ระบุ Modal เฉพาะ) |

**พฤติกรรม/ฟิลด์:**
- ข้อความยืนยัน + ชื่อรายการ + ปุ่ม [ยกเลิก] [ยืนยัน]
- **Initial Focus ที่ปุ่ม "ยกเลิก"** (กันกระทำผิด)
- Esc ปิด · โฟกัสกลับจุดเริ่มต้นเมื่อปิด

**States:** Open — Focus Trap · Confirming — Busy บนปุ่ม · Error — Inline (ไม่กลบ Modal)

**Accessibility:**
- `role="dialog"` + `aria-modal="true"` + `aria-labelledby`
- **Focus Trap** (Tab/Shift+Tab วนใน Dialog) + Esc + Initial Focus + โฟกัสกลับ
- `prefers-reduced-motion` (ปิด Animation)

### K12 — `Toast` 🆕

| รายการ | รายละเอียด |
|---|---|
| **วัตถุประสงค์** | Feedback สำเร็จ (บันทึก/สร้าง/อัปเดต) — ชั่วคราว ไม่กลบเนื้อหา |
| **ปรากฏบน** | S09 (บันทึก Settings สำเร็จ) · S10 (เพิ่ม/แก้ผู้ใช้สำเร็จ) |
| **อ้างอิง** | `screen-inventory.md` S09 ("Success — Toast/ข้อความบันทึกสำเร็จ") · (ข้อเสนอ — สเปคไม่ได้ระบุ Toast เฉพาะ) |

**พฤติกรรม/ฟิลด์:**
- ข้อความสำเร็จ + (ถ้ามี) ปุ่มปิด · แสดง ~4–5 วินาที
- **ไม่ใช้สำหรับ Error** — Error ใช้ Inline/Boundary (ไม่กลบ Context)

**States:** Success — แสดง + หายเอง · (Error — ไม่ใช้ Toast)

**Accessibility:**
- `role="status"` + `aria-live="polite"` (ไม่รบกวน — ไม่ใช้ `assertive`)
- ปุ่มปิดโฟกัสได้ · ไม่กลบปุ่มสำคัญ

---

## 10. สรุปตาราง (Component × Pages × States × A11y)

| # | คอมโพเนนต์ | ปรากฏบน | Loading | Empty | Error | Stale | A11y หลัก |
|---|---|---|---|---|---|---|---|
| K01 | Freshness Bar | S02–S10 | Skeleton | "ยังไม่มีการอัปเดต" | "—" | ✓ (ตัวแสดง) | `role="status"` + `aria-live` |
| K02 | Status Badge | S02/S03/S04/S05 | — | — | — | — | สี+สัญลักษณ์+ข้อความ + `aria-label` |
| K03 | Score Card | S02/S03 | Skeleton | — | ErrorBoundary | Freshness | ข้อความ + `role="alert"` (Metric=0) |
| K04 | Filter Bar | S04/S06/S07/S10 | Skeleton | — | ErrorBoundary | — | `label` + `aria-pressed` + `aria-live` |
| K05 | Alert Banner | Header (Admin/Op) | ไม่แสดง | ไม่แสดง | ไม่แสดง | ✓ (เด่น) | `role="alert"`/`status` |
| K06 | Empty State | ทุกหน้าข้อมูล | — | ✓ (ข้อความ+CTA) | — | — | ข้อความ + CTA โฟกัสได้ |
| K07 | Data Freshness | S02–S06 | "—" | "ยังไม่มีการอัปเดต" | "—" | ✓ | อ่านได้ |
| K08 | AppShell 🆕 | S02–S10 | Skeleton Shell | — | ErrorBoundary | — | `<nav>` + `aria-current` |
| K09 | DataTable 🆕 | S04/S06/S07/S10 | Skeleton แถว | K06 | ErrorBoundary | — | `scope` + คีย์บอร์ด |
| K10 | RoleBadge 🆕 | S10/Header | — | — | — | — | `aria-label` |
| K11 | ConfirmDialog 🆕 | S10 | Busy | — | Inline | — | Focus Trap + Esc + Initial Focus |
| K12 | Toast 🆕 | S09/S10 | — | — | (ไม่ใช้) | — | `role="status"` + `aria-live` |

---

## 11. Unknown / Requires Validation

| # | ประเด็น | สถานะ | กระทบ |
|---|---|---|---|
| U-UI-1 | ค่า `renewal_status` จริง | Unknown — Phase 5 | K02/S02/S03 |
| U-UI-2 | เนื้อหาแท็บ Requirements ของ Designation | Unknown — Phase 5 | S03 |
| U-UI-3 | ฟิลด์ Aggregate ระดับ Badge | Unknown — ข้อเสนอ UI | S02/K08 |
| U-UI-5 | Icon set / ไลบรารี | Unknown — Phase 5 | ทั้งแอป |
| U-UI-7 | มาตรฐาน A11y เฉพาะ (WCAG level) | Unknown — สเปคไม่ได้กำหนด | ทั้งแอป |
| OQ-D4 | Collect คะแนนรายหมวด? | เลื่อน Phase 5 | K03/S03 |
| OQ-D5 | Requirements ใน DB หรือลิงก์? | เลื่อน Phase 5 | S05/K09 |
| OQ-4 | กลไก Auth / บทบาท | เลื่อน Phase 5 | S01/S10/K10 |

---

## 12. Open Questions (OQ-UI — ส่งต่อ Lead)

> ดูรายละเอียดเต็มใน `wireframes.md` §16 + `design-system.md` §9 — สรุปที่นี่:

| OQ | ประเด็น | คำแนะนำ | ระดับ |
|---|---|---|---|
| **OQ-UI-1** | Palette สี (สเปคไม่ได้กำหนด) — K02/K03/K05 ใช้สีตาม `design-system.md` §2 | (ก) รับข้อเสนอ | **Lead** |
| **OQ-UI-2** | เป้าหมายอุปกรณ์ (Desktop-first vs Mobile-first) — K09 DataTable แปลง Cards | (ก) Desktop-first + Responsive | **Lead** |
| **OQ-UI-3** | ภาษา UI / i18n — K02 คงศัพท์ทางการอังกฤษ | (ก) ไทย + ศัพท์ทางการอังกฤษ | **Lead** |
| **OQ-UI-4** | ระดับเตือน "ใกล้ครบรอบ" — K02/K03 ใช้ 2 ระดับ (30 วัน/≤7 วัน) | (ก) รับข้อเสนอ 2 ระดับ | **Lead** |
| **OQ-UI-5** | ขอบเขต Dark/Light Theme | (ก) Light อย่างเดียว | **Lead** |

> **หมายเหตุ:** OQ-UX-10 (Push Alert ถึง Viewer) = **เจ้าของคอนเฟิร์มแล้ว (2026-12-24, Item #93 = Done): "ตามแนะนำได้" = (ข) แสดงเตือนบน UI (BR-ST-03) เพียงพอ** · **ไม่ออกแบบ Push Alert Center (ยืนยันแล้ว)** · ทบทวนใน Phase 5 ถ้าเจ้าของต้องการ

---

## 13. สรุปการแมป → เฟสถัดไป

| คอมโพเนนต์ | ใช้ต่อใน |
|---|---|
| K01–K07 (§2–§8) | **Phase 5 (Architecture)** — API สถานะ RPA/Alert/Freshness · **Phase 6 (QA)** — ตรวจตาม BR-ST/BR-CS/AC-VIEW/AC-MON |
| K08–K12 (§9 — ข้อเสนอ) | **Phase 5** — Layout/Shell, DataTable, Dialog · Lead รับ/ปฏิเสธ |
| มาตรฐาน §1.2/§1.3 | **Phase 6 (QA)** — UX States + สถานะ/คะแนน (G-D4) |
| OQ-UI-1..5 (§12) | **Lead รีวิว** → ตอบกลับก่อนเปิด Phase 5 |

---

## 14. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว — **ผ่าน** · K01–K07 ครบตาม `screen-inventory.md` §3 · K08–K12 (ข้อเสนอใหม่) มีวัตถุประสงค์/หน้า/States/Accessibility/อ้างอิงครบ · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead รับ K08–K12 (ข้อเสนอใหม่): รับทั้งหมด** — AppShell (K08), DataTable (K09), RoleBadge (K10), ConfirmDialog (K11), Toast (K12) จำเป็นต่อหน้า/ฟีเจอร์จริง (S04/S06/S07/S10 ใช้ DataTable ร่วม · S10 ใช้ ConfirmDialog/RoleBadge · S09/S10 ใช้ Toast) · เป็นคอมโพเนนต์ร่วมระดับ Layout/UI ไม่ใช่ขอบเขตธุรกิจ

**ProductLead ตัดสิน (OQ-UI-1..5):** ดู `wireframes.md` §18 — สรุป: OQ-UI-1..5 = รับข้อเสนอทั้งหมด (ก) · OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (Item #93 = Done, (ข) display-only, ไม่ออกแบบ Push Alert Center)

**รับเข้า Blueprint:** K01–K12 = Phase 5 (API สถานะ RPA/Alert/Freshness + Layout/Shell/DataTable/Dialog) · มาตรฐาน §1.2/§1.3 = Phase 6 (QA — ตรวจตาม BR-ST/BR-CS/AC-VIEW/AC-MON)

---

*จบเอกสาร Component Specifications · Phase 4 — UI Design · ผู้จัดทำ: วาด - ห่านจัง (UI) · 2026-12-24 · Item #94*
