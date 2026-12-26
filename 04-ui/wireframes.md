# Wireframes · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 4 — UI Design (Deliverable #9 ของ Blueprint Package) |
| **ผู้จัดทำ** | วาด - ห่านจัง (UI) |
| **วันที่** | 2026-12-24 |
| **Item** | #94 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `03-ux/sitemap.md` (§2 Site Tree, §3 Route+URL State, §4 Menu×Role, §5 Navigation, §8 Lead Decisions) · `03-ux/screen-inventory.md` (§1.2 UX States, §1.3 มาตรฐานสถานะ/คะแนน, §2 S01–S11, §3 K01–K07) · `03-ux/user-journey-flow.md` (J1–J10, §10 Lead Decisions) · `02-requirements/prd.md` (§3 Permission Matrix, §4 FR-VIEW/FR-MON/FR-RPA/FR-DATA, §6 Data Model) · `02-requirements/business-rules.md` (BR-ST/BR-CS/BR-RPA/BR-DATA/BR-ACC) · `02-requirements/acceptance-criteria.md` (AC-VIEW/AC-MON/AC-RPA, G-A/G-M/G-D) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** — Wireframe เป็นภาพโครงร่าง (ASCII) ไม่ใช่โค้ด · ทุกข้อสรุปมีหลักฐานอ้างอิง (FR/BR/DR/AC/UX/Lead decision) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** · จุดที่ไม่ชัดเจน → **Open Questions** (§16) พร้อมทางเลือก + ข้อดี/ข้อเสีย — **ไม่ตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ** · **ทำตาม Lead Review Decisions ใน `03-ux/` — ไม่ย้อนกลับ**

---

## 1. วิธีอ่าน + มาตรฐานข้ามหน้า

### 1.1 กติกาการวาด

- **Desktop-first** (ข้อเสนอ — สเปคไม่ได้กำหนดเป้าหมายอุปกรณ์, `sitemap.md` §5.3 = **Unknown** → ดู **OQ-UI-2**): กรอบกว้าง ~1200px, เมนูบน (Header), ตารางเป็นแถว
- **Responsive (ข้อเสนอ ตาม `sitemap.md` §5.3):** จอเล็ก → เมนูย่อเป็น Hamburger · ตาราง Specialization/List แปลงเป็น Cards · Freshness Bar ย่อเป็นไอคอน+Tooltip
- ใช้ **ASCII box** แสดงโครงร่าง · ข้อความ `[...]` = ปุ่ม/ลิงก์ · `{...}` = ตัวแปรข้อมูล · `(K01)` = รหัสคอมโพเนนต์ร่วม (`screen-inventory.md` §3)
- สถานะ/คะแนน ทุกหน้าเป็นไปตาม **มาตรฐานบังคับ §1.3** (`screen-inventory.md`) — 2 ป้ายสถานะแยกกัน · เกณฑ์ ≥70 · เตือน Metric=0 · เพดาน Benefits · Renewal Window 30 วัน · 6 Pathways · Alias · Retired

### 1.2 มาตรฐาน UX States (ตาม `screen-inventory.md` §1.2 — ข้อเสนอ UX ให้ Phase 4 ใช้ต่อ)

| สถานะ | มาตรฐาน | เหตุผลจากสเปค |
|---|---|---|
| **Loading** | Skeleton/rูปทรงหน้าจริง + `aria-busy` — ห้ามแสดงข้อมูลเก่าปนระหว่างโหลด | ข้อมูลจาก DB (ไม่ใช่ Live) — ปริมาณเล็ก ~32 เอ็นทิตี้ (PERF-01/PERF-03) → โหลดเร็ว |
| **Empty** | ข้อความ + คำแนะนำ + (ถ้ามี) CTA — "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" | ระบบใหม่อาจยังไม่มีข้อมูล (OQ-UX-7) · RPA ล้มเหลวแล้วไม่มีข้อมูล |
| **Error** | ข้อความเข้าใจได้ + ปุ่มลองใหม่ · **ห้ามพังทั้งหน้า** (รายส่วน) | G-M3: เมื่อ RPA ล้มเหลว Viewer ต้องยังเห็นข้อมูลดีล่าสุด |
| **Stale** | **Freshness Bar (K01/K07)** แสดง "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) **ทุกหน้าข้อมูล** + **Banner เด่นเมื่อล้มเหลว/ค้าง (OQ-UX-8)** | FR-VIEW-07 · BR-DATA-04 · SC-5 · AC-VIEW-07 — **ข้อกำหนดจากสเปค (ไม่ใช่ข้อเสนอ)** |

### 1.3 Lead Review Decisions ที่ใช้ต่อ (ไม่ย้อนกลับ)

| OQ | คำตัดสิน | ผลต่อ Wireframe |
|---|---|---|
| **OQ-UX-1** | (ก) ปุ่ม "Run Now" บน Health (S08) + สลับใน RPA Settings (S09) · ค่าเริ่มต้นสิทธิ์ Operator = เลื่อน Phase 5 | S08 มี [Run Now] · S09 มีสลับ "อนุญาตให้ Operator กดรันเอง" · S07 ไม่ใส่ปุ่ม (ดูผลเท่านั้น) |
| **OQ-UX-2** | (ก) หน้า `/history` เดียว + (ข) ลิงก์ลัดจาก S03/S05 | S06 = `/history` เดียว + Filter · S03/S05 มีลิงก์ "ดูประวัติของรายการนี้" → `/history?entityId=...` |
| **OQ-UX-3** | เลื่อนตาม OQ-4 (Phase 5) — Login ออกแบบแบบกลาง | S01 = ฟอร์ม Username/Password + Error states · ระบุ "กลไก Auth รอ OQ-4" |
| **OQ-UX-4** | (ก) Alert Banner ค้างบน Header (ทุกหน้า, Admin/Operator) + ลิงก์ Runbook | K05 อยู่บน Header ทุกหน้า (ไม่แสดงให้ Viewer) |
| **OQ-UX-5** | (ก) ไม่เพิ่มหน้า Profile — ตามสเปค | ไม่มีหน้า Profile · Logout จากเมนูโปรไฟล์ |
| **OQ-UX-6** | (ข) Filter `retired=1` + ป้าย "Retired" (ซ่อนค่าเริ่มต้น) | S04/S05 มีป้าย Retired + Filter |
| **OQ-UX-7** | (ก) Empty state + "ยังไม่มีข้อมูล" + Freshness "ยังไม่มีการอัปเดต" | ทุกหน้าข้อมูลมี Empty state (K06) |
| **OQ-UX-8** | (ข) Banner เด่นเมื่อสถานะ = ล้มเหลว/ค้าง · "สำเร็จ" → แค่ Freshness Bar | K05/K01 เด่นขึ้นเมื่อ RPA ล้มเหลว/ค้าง |
| **OQ-UX-9** | (ก) ลิงก์ Runbook = เอกสารภายนอก (Wiki/SharePoint) = **สมมติฐานทำงาน** | ลิงก์ Runbook ใน K05/S08 ชี้ไป Wiki (ยืนยัน Phase 5 — R-6/R-8) |
| **OQ-UX-10** | **เจ้าของคอนเฟิร์มแล้ว (2026-12-24, Item #93 = Done)** — **(ข) แสดงเตือนบน UI (BR-ST-03)** เพียงพอ · ไม่มี Push Alert FR ในรอบนี้ | S02/S03 มีป้ายเตือนใกล้ครบรอบบน UI · **ไม่ออกแบบ Push Alert Center** (อาจเปิดใหม่ใน Phase 5 เฉพาะเมื่อเจ้าของเสนอ) |

---

## 2. App Shell (โครงสร้างร่วมทุกหน้า)

> อ้างอิง: `sitemap.md` §5.1 (Header), §5.2 (Breadcrumbs), §4 (Menu×Role) · K01/K05/K07 (`screen-inventory.md` §3)

### 2.1 โครงสร้าง Header (ทุกหน้าหลัง Login)

```
+--------------------------------------------------------------------------------+
| [ez-mpcs]   Overview · Specializations · History    Run Log · Health   [U ▾]  |
+--------------------------------------------------------------------------------+
```

| ส่วน | รายละเอียด | หลักฐาน |
|---|---|---|
| Logo + ชื่อ "ez-mpcs" | คลิก → `/` (Overview) | `sitemap.md` §5.1 |
| เมนูหลัก (กลุ่ม A — Data Hub) | Overview · Specializations · History — **ทุกบทบาท** | §2/§4 |
| เมนู Admin & Ops (กลุ่ม B — แสดงตามสิทธิ์) | Run Log · Health (Admin+Operator) · Settings · Users (Admin) — **ซ่อนจาก Viewer** | §4 · AC-VIEW-05 |
| ชื่อผู้ใช้ + บทบาท (Badge) + Logout | บทบาทช่วยยืนยันสิทธิ์ที่เห็น · Logout (ไม่มีหน้า Profile — OQ-UX-5) | FR-VIEW-05 · OQ-UX-5 |

### 2.2 Alert Banner (K05 — Admin/Operator เท่านั้น)

```
+--------------------------------------------------------------------------------+
| (!) [Session หมดอายุ] RPA ใช้ Session ไม่ได้แล้ว — ทำตาม Runbook  [เปิด Runbook] |
+--------------------------------------------------------------------------------+
```

- **ค้างบน Header ทุกหน้า** เมื่อมี Alert ที่ยังไม่ปิด (OQ-UX-4 = ก) · **ไม่แสดงให้ Viewer** (FR-MON: Viewer ไม่รับ Alert)
- ลิงก์ Runbook → เอกสารภายนอก Wiki/SharePoint (OQ-UX-9 = สมมติฐาน) · **ไม่ปิดเงียบ** — Alert ซ้ำตามรอบ (J5)
- รายละเอียดคอมโพเนนต์ → `component-specs.md` K05

### 2.3 Freshness Bar (K01/K07 — ทุกหน้าข้อมูล)

```
+--------------------------------------------------------------------------------+
| (v) Data: อัปเดตล่าสุด 24 ธ.ค. 2026 08:00 · สถานะ RPA: สำเร็จ                 |
+--------------------------------------------------------------------------------+
```

- "อัปเดตล่าสุดเมื่อ {เวลา}" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) — **ข้อกำหนดจากสเปค** (FR-VIEW-07 · BR-DATA-04 · AC-VIEW-07)
- **เด่นขึ้นเมื่อล้มเหลว/ค้าง** (OQ-UX-8 = ข): สี/ไอคอนเปลี่ยน + (ถ้าล้มเหลว/ค้าง) มี Banner เด่น (§2.4)
- **ยังไม่เคยอัปเดต** (ระบบใหม่) → "ยังไม่มีการอัปเดต" (OQ-UX-7)
- K01 ระบุ S02–S06; AC-VIEW-07 ระบุ "หน้าใดก็ได้" → **แสดงบนทุกหน้าหลัง Login (S02–S10)** เพื่อรองรับทั้งสอง (S01/S11 ไม่มีบริบทข้อมูล)

### 2.4 Stale/Failure Banner เด่น (OQ-UX-8 = ข)

```
+--------------------------------------------------------------------------------+
| (!) ข้อมูลล่าสุดอาจไม่สด — RPA รอบล่าสุดล้มเหลว/ค้าง · อัปเดตครั้งล่าสุด 20 ธ.ค. |
+--------------------------------------------------------------------------------+
```

- แสดงเมื่อสถานะ RPA = **ล้มเหลว/ค้าง** (ไม่แสดงเมื่อ "สำเร็จ") ·Viewer ยังเห็นข้อมูลดีล่าสุด (G-M3/BR-RPA-05)
- Viewer เห็นเฉพาะข้อเท็จจริง (ข้อมูลอาจไม่สด + เวลา) — ไม่เห็นรายละเอียด Alert ภายใน (FR-MON: Viewer ไม่รับ Alert)

### 2.5 Breadcrumbs (§5.2)

- S03: `Overview / Designation / {Pathway Name}` · S05: `Overview / Specializations / {Spec Name}`
- S07/S08: `Admin & Ops / Run Log` · `Admin & Ops / Health` · S09/S10: `Admin & Ops / Settings` · `Admin & Ops / Users`

### 2.6 Mobile / Responsive (ข้อเสนอ — `sitemap.md` §5.3, ดู OQ-UI-2)

```
+--------------------------------+        +--------------------------------+
| [≡] [ez-mpcs]        [v] [U]  |        | (v) Data: 24 ธ.ค. 08:00 [i]    |
+--------------------------------+        +--------------------------------+
|  (Hamburger เปิด → เมนู 2 กลุ่ม)     |   |  (Freshness ย่อเป็นไอคอน+Tooltip)|
|  เนื้อหา (Cards แทนตาราง)         |    |  เนื้อหา                        |
+--------------------------------+        +--------------------------------+
```

- Menu ย่อเป็น Hamburger · ตาราง → Cards · Freshness Bar ย่อเป็นไอคอน+Tooltip

---

## 3. S01 — Login (`/login`)

- **จุดประสงค์:** เข้าใช้งานด้วย **Auth ของ ez-mpcs เอง** — ผู้ใช้ไม่ต้องมีสิทธิ/บัญชี Partner Center (คุณค่าหลัก BO-1/C-4)
- **RBAC:** ไม่ต้อง Login (ทุกบทบาทเข้าได้) · **Deep-link:** `/login?next=` (เป้าหมายหลัง Login — ต้องเป็น Route ภายในที่ผู้ใช้มีสิทธิ์ กัน Open Redirect)
- **หมายเหตุ (OQ-UX-3/OQ-4):** กลไก Auth **Unknown — เลื่อน Phase 5** → ออกแบบแบบกลาง (ฟอร์ม + Error states) · **ห้ามมีข้อความ/ลิงก์ที่บอกให้ผู้ใช้ไป Login Partner Center** (BO-1/C-4)

```
+--------------------------------------------------------------------------------+
|                                                                                  |
|                          +------------------------------+                      |
|                          |         [ez-mpcs]            |                      |
|                          |   Specialization Data Hub    |                      |
|                          |                              |                      |
|                          |  ชื่อผู้ใช้                   |                      |
|                          |  +------------------------+  |                      |
|                          |  |                        |  |                      |
|                          |  +------------------------+  |                      |
|                          |  รหัสผ่าน                  |                      |
|                          |  +------------------------+  |                      |
|                          |  |                        |  |                      |
|                          |  +------------------------+  |                      |
|                          |                              |                      |
|                          |  (!) ชื่อผู้ใช้หรือรหัสผ่าน  |                      |
|                          |      ไม่ถูกต้อง              |                      |
|                          |                              |                      |
|                          |  [        เข้าสู่ระบบ        ] |                     |
|                          |                              |                      |
|                          |  (ลืมรหัสผ่าน? — Unknown,     |                      |
|                          |   รอ OQ-4/Phase 5)           |                      |
|                          +------------------------------+                      |
|                                                                                  |
+--------------------------------------------------------------------------------+
```

| ฟิลด์/องค์ประกอบ | การแสดง | หลักฐาน |
|---|---|---|
| ชื่อผู้ใช้ + รหัสผ่าน | ฟอร์มพื้นฐาน (แบบกลาง — กลไก Auth รอ OQ-4) | FR-VIEW-01 · OQ-UX-3 |
| ปุ่ม Submit | Busy state ระหว่างส่ง | `screen-inventory.md` S01 |
| Error alert | `role="alert"` · ข้อความ**ไม่ระบุสาเหตุละเอียด** (ไม่เปิดเผยว่าชื่อผู้ใช้ถูกหรือผิด) | `screen-inventory.md` S01 · J1 Branch |
| ลิงก์ "ลืมรหัสผ่าน?" | **Unknown** (ขึ้นกับกลไก Auth — OQ-4) | `screen-inventory.md` S01 |
| **ห้ามมี** | ข้อความ/ลิงก์บอกให้ไป Login Partner Center | BO-1 · C-4 · AC-VIEW-01 |

**UX States:** Error — ข้อความทั่วไปบนฟอร์ม (ไม่เปิดเผยสาเหตุ) · Success — Redirect ไป `next` หรือ `/` · ยังไม่ได้ Login เข้า Deep-link ตรง → Redirect `/login?next=<เดิม>` → กลับหน้าเดิมหลัง Login (J1)

**อ้างอิง:** FR-VIEW-01 · BO-1 · C-4 · AC-VIEW-01 · SEC-08 · OQ-UX-3

---

## 4. S02 — Overview Dashboard (`/`)

- **จุดประสงค์:** ภาพรวมสถานะ Solutions Partner ขององค์กร — **6 Pathways + 3 Badges** + สถานะ + สรุปคะแนน (Single source of truth — BO-2)
- **RBAC:** ทุกบทบาท · **Deep-link:** `/?pathway=&badge=` (ไฮไลต์ Pathway/Badge จากลิงก์)
- **บังคับ:** เก็บ/แสดง**ครบ 6 Pathways** (BR-ST-05/DR-03 — ไม่แสดงแค่ 3 Badges) · 2 ป้ายสถานะแยกกัน (BR-ST-02) · เกณฑ์ ≥70 (BR-CS-01)

```
+--------------------------------------------------------------------------------+
| (K05) [Admin/Op] (!) Session หมดอายุ — ทำตาม Runbook        [เปิด Runbook]    |
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Overview                                                           |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Solutions Partner Badges (3)  — DR-03 · FR-VIEW-02                            |
|  +------------------------+  +------------------------+  +-------------------+ |
|  | Cloud & AI Platforms   |  | AI Business Solutions  |  | Security          | |
|  | 3 Pathways             |  | 2 Pathways             |  | 1 Pathway         | |
|  | {x} Enrolled · {y} Qual|  | {x} Enrolled · {y} Qual|  | {x} Enrolled      | |
|  +------------------------+  +------------------------+  +-------------------+ |
|                                                                                |
|  Designation Pathways (6)  — BR-ST-05/DR-03 · คลิก → S03                       |
|  +--------------------------+  +--------------------------+  +----------------+|
|  | Data & AI (Azure)        |  | Digital & App Innovation |  | Infrastructure | |
|  | Badge: Cloud & AI Platforms| | Badge: Cloud & AI Platforms| | Badge: Cloud & AI|
|  | [In progress] [Renewal:—] |  | [Qualified] [Renewal:Active]| | [Enrolled] [Renewal:—]|
|  | Score: 64/100 (ไม่ผ่าน)   |  | Score: 82/100 (ผ่าน ≥70)  |  | Score: 91/100  | |
|  | Anniversary: 15 ม.ค. 2027 |  | Anniversary: 20 ก.พ. 2027|  | Anniversary: 3 ม.ค.|
|  |                          |  | (!) Renewal Window 28 วัน |  |                | |
|  +--------------------------+  +--------------------------+  +----------------+|
|  +--------------------------+  +--------------------------+  +----------------+|
|  | Business Applications    |  | Modern Work              |  | Security       | |
|  | Badge: AI Business Solutions| | Badge: AI Business Solutions| | Badge: Security|
|  | [In progress] [Renewal:—] |  | [Qualified] [Renewal:—]  |  | [Enrolled]     | |
|  | Score: 58/100 (ไม่ผ่าน)   |  | Score: 77/100 (ผ่าน ≥70) |  | Score: 88/100  | |
|  | Anniversary: 10 มี.ค. 2027|  | Anniversary: 22 ม.ค. 2027|  | Anniversary: 5 ก.พ.|
|  |                          |  | (!) Renewal Window 12 วัน |  |                | |
|  +--------------------------+  +--------------------------+  +----------------+|
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ (ต่อ Pathway) | การแสดง | หลักฐาน |
|---|---|---|
| `pathway_name` | ชื่อ Pathway (6 รายการ — PRD §6.1) | FR-VIEW-02 · BR-ST-05 |
| `badge` | Badge ที่ผูก (Cloud & AI Platforms / AI Business Solutions / Security) | DR-03 · PRD §6.2 |
| `qualification_status` | **ป้ายแยกที่ 1** (In progress/Qualified/Enrolled — K02) | BR-ST-01/02 |
| `renewal_status` | **ป้ายแยกที่ 2** (ห้ามรวมกับ Qualification — K02) | BR-ST-02/DR-02 |
| `capability_score` | คะแนนรวม + สถานะผ่านเกณฑ์ ≥70 (K03) | BR-CS-01 |
| `anniversary_date` + `eligibility_window` | เตือนเมื่อใกล้ครบรอบ (ป้าย/สี — OQ-UX-10 = ข แสดงเตือนบน UI) | BR-ST-03 · BO-3 |
| คลิก → S03 | Detail ของ Pathway | `screen-inventory.md` S02 |

**หมายเหตุ Badge Cards:** 3 Badge Cards ด้านบนเป็น **กลุ่มตาม Badge** (DR-03) — ตัวเลขสรุป (x Enrolled / y Qualified) เป็น **ข้อเสนอ UI** (Data Model มีเฉพาะฟิลด์ระดับ Pathway — การ Aggregate ระดับ Badge ยังไม่ได้กำหนด → **Unknown**, ดู §15) · คลิก → ไฮไลต์/กรอง Pathway ของ Badge นั้น (`?badge=`)

**UX States:** Loading — Skeleton 6 การ์ด (+3 Badge Cards) · Empty — "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" (K06, OQ-UX-7) + Freshness "ยังไม่มีการอัปเดต" · Error — ข้อความ+ลองใหม่ (รายส่วน — ห้ามพังทั้งหน้า, G-M3) · **Stale — Freshness Bar + Banner เด่นเมื่อล้มเหลว/ค้าง** (K01/K05, OQ-UX-8, AC-VIEW-07)

**อ้างอิง:** FR-VIEW-02 · AC-VIEW-02 · BO-2 · DR-02/03 · BR-ST-01/02/03/05 · BR-CS-01 · OQ-UX-7/8/10

---

## 5. S03 — Designation Detail (`/designations/:pathwayId`)

- **จุดประสงค์:** รายละเอียด Pathway — คะแนน (รวม/รายหมวดถ้ามี), Metrics, Anniversary, Renewal Window, สถานะ Qualification/Renewal (FR-VIEW-03)
- **RBAC:** ทุกบทบาท · **Deep-link:** `/designations/:pathwayId?tab=score|requirements|history`
- **บังคับ:** 2 ป้ายสถานะแยกกัน (BR-ST-02/DR-02) · "Not applicable"/ปุ่มปิด **ไม่ตีความว่าคะแนนไม่ผ่าน** (BR-ST-04) · ทุก Metric >0 (BR-CS-02) · รายหมวดถ้ามี (OQ-D4 — Data Model รองรับทั้งสองแบบ)

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Overview / Designation / Data & AI (Azure)                         |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Data & AI (Azure)                          Badge: Cloud & AI Platforms        |
|  [In progress]  [Renewal: Active]        <- 2 ป้ายแยก (BR-ST-02, K02)          |
|                                                                                |
|  (แท็บ)  [Score]  [Requirements]  [History]     <- ?tab=score|requirements|history
|                                                                                |
|  === แท็บ Score (ค่าเริ่มต้น) ===                                              |
|  +------------------------------------------------------------------------+   |
|  |  Capability Score                                              (K03)   |   |
|  |  +--------------------------------------------------------------+     |   |
|  |  |   64 / 100        เกณฑ์ผ่าน: >= 70 (BR-CS-01)                  |     |   |
|  |  |   [================------------]  (เส้นเกณฑ์ที่ 70)           |     |   |
|  |  |   สถานะ: ไม่ผ่านเกณฑ์                                       |     |   |
|  |  |   (!) หมวด "Customer Success" = 0 — ไม่ผ่าน แม้คะแนนรวม <70   |     |   |
|  |  |       (BR-CS-02 — ทุก Metric ต้อง >0)                          |     |   |
|  |  +--------------------------------------------------------------+     |   |
|  |  |  รายหมวด (ถ้ามีข้อมูล — OQ-D4/U-D5):                            |     |   |
|  |  |  Performance: 40/40 · Skilling: 24/30 · Customer Success: 0/30  |     |   |
|  |  |  (ถ้าไม่มีข้อมูล → "รายละเอียดรายหมวด — รอการยืนยันข้อมูล")    |     |   |
|  |  +--------------------------------------------------------------+     |   |
|  +------------------------------------------------------------------------+   |
|                                                                                |
|  Anniversary: 15 ม.ค. 2027        Renewal Window (30 วัน — BR-ST-03):          |
|  Eligibility Window: 16 ธ.ค.–15 ม.ค.   (!) เหลือ 28 วัน — เตือนใกล้ครบรอบ      |
|                                                                                |
|  last_updated: 24 ธ.ค. 2026 08:00 (K07)                                        |
|  [ ดูประวัติของรายการนี้ -> /history?entity=designation&entityId=... ] (OQ-UX-2)|
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| `pathway_name` + `badge` | หัวหน้า | FR-VIEW-03 · DR-03 |
| `capability_score` (รวม 0–100) | K03: คะแนนรวม + เส้น/ป้ายเกณฑ์ 70 + สถานะผ่าน/ไม่ผ่าน | BR-CS-01 · FR-VIEW-03 |
| `capability_score_breakdown` | รายหมวด (Performance/Skilling/Customer Success) **ถ้าข้อมูลมี** (OQ-D4) · ถ้าไม่มี → ข้อความ "รอการยืนยันข้อมูล" (ไม่เดา/ไม่คำนวณแทน) | BR-CS-03/05 · FR-DATA-03 · OQ-D4 · U-D5 |
| **ทุก Metric >0** | ถ้ามีหมวด = 0 → เตือน "ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70" + ระบุหมวด (ห้ามแสดงว่าผ่านเพราะคะแนนรวม) | BR-CS-02 · G-D4 |
| `qualification_status` | **ป้ายแยกที่ 1** (K02) | BR-ST-01/02 |
| `renewal_status` | **ป้ายแยกที่ 2** (K02) — "Not applicable"/ปุ่มปิดไม่ตีความว่าคะแนนไม่ผ่าน | BR-ST-02/04 · DR-02 |
| `anniversary_date` | วันครบรอบ | FR-VIEW-03 |
| `eligibility_window` | หน้าต่างต่ออายุ 30 วัน + เตือนใกล้ครบรอบ (ป้าย/สี — OQ-UX-10 = ข) | BR-ST-03 · BO-3 |
| `last_updated` | เวลาอัปเดตล่าสุด (K07) | FR-DATA-06 |
| ลิงก์ "ดูประวัติ" | → `/history?entity=designation&entityId=...` (OQ-UX-2 = ข) | OQ-UX-2 |

**แท็บ:** `?tab=score` (ค่าเริ่มต้น — Score Card) · `?tab=requirements` (Metrics/เงื่อนไข Qualification — **เนื้อหาไม่ได้กำหนดใน Data Model → Unknown**, ดู §15) · `?tab=history` (ลิงก์/สรุป → `/history?entity=designation&entityId=...` ตาม OQ-UX-2)

**UX States:** Loading — Skeleton · Empty — ไม่จำเป็น (มี `pathwayId` ต้องมีข้อมูล — ถ้าไม่มี → 404) · Error — ข้อความ+ลองใหม่ (รายส่วน) · Stale — Freshness Bar (+Banner เด่นเมื่อล้มเหลว/ค้าง)

**อ้างอิง:** FR-VIEW-03 · AC-VIEW-03 · DR-02/03 · BR-ST-01..04 · BR-CS-01..05 · FR-DATA-03/06 · OQ-D4 · OQ-UX-2/10

---

## 6. S04 — Specialization List (`/specializations`)

- **จุดประสงค์:** รายการ Specializations ทั้งหมด (~27 — จำนวนจริงต้องยืนยัน U-D1) + ค้นหา/กรอง (FR-VIEW-04/08)
- **RBAC:** ทุกบทบาท · **Deep-link:** `/specializations?area=&status=&designation=&q=&retired=0|1`
- **บังคับ:** Retired ซ่อนค่าเริ่มต้น + Filter แสดงได้พร้อมป้าย (BR-ST-08 · OQ-UX-6) · ค้นหาด้วยชื่อเก่าพบรายการ (Alias — DR-04/BR-RPA-06) · บริบทเพดาน Benefits (BR-ST-07)

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Overview / Specializations                                         |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Specializations  (~27 — U-D1)        Benefits: Azure {x}/5 · BAp {x}/3 · ...  |
|                                                                                |
|  (K04) Filter Bar:                                                              |
|  [Solution Area ▾] [Status ▾] [Designation ▾] [🔍 ค้นหาชื่อ (รวมชื่อเก่า)]      |
|  [ ] แสดงรายการ Retired (retired=1 — ซ่อนค่าเริ่มต้น, OQ-UX-6)                |
|                                                                                |
|  +--------------------------------------------------------------------------+  |
|  | ชื่อ (+ชื่อเก่าถ้ามี)      | Area | สถานะ        | ความคืบหน้า | หมดอายุ  |  |
|  +--------------------------------------------------------------------------+  |
|  | AI Platform on Microsoft Azure| Azure| [Qualified]  | 8/10      | 30 มิ.ย.|  |
|  |   (เดิม: AI and Machine Learning...) |    |              |           |         |  |
|  | Analytics on Microsoft Azure | Azure| [In progress] | 5/10      | 30 มิ.ย.|  |
|  |   (เดิม: ควบรวมจาก Analytics + ...) |    |              |           |         |  |
|  | Cloud Security               |Security|[Enrolled]  | 10/10     | 30 มิ.ย.|  |
|  | Secure AI Productivity       | MW   | [In progress] | 3/10      | 30 มิ.ย.|  |
|  |   (เดิม: Teamwork Deployment)|    |              |           |         |  |
|  | Adoption and Change Management| MW  | [Retired] ⊘    | —         | —       |  |
|  |   (รายการเลิกใช้ — แสดงเมื่อเปิด Filter Retired)                          |  |
|  +--------------------------------------------------------------------------+  |
|  [ก่อนหน้า] 1 2 3 [ถัดไป]        (หรือ Infinite/Load more — Phase 5)            |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ (ต่อรายการ) | การแสดง | หลักฐาน |
|---|---|---|
| `name` (+ `alias`) | ชื่อปัจจุบัน · **แสดงชื่อเก่าเมื่อค้นหาด้วยชื่อเก่า** (Alias — DR-04/BR-RPA-06/AC-RPA-07) | FR-VIEW-04 · DR-04 |
| `solution_area` | Azure / Business Applications / Modern Work / Security | PRD §6.1 |
| `status` | ป้ายสถานะ (K02 — In progress/Qualified/Enrolled) | BR-ST-01 |
| `requirements_progress` | ความคืบหน้า (เช่น x/y) | FR-VIEW-04 |
| `prerequisite_designation(s)` | Designation ที่ต้องเป็นก่อน (BR-ST-06) + ใช้เป็น Filter | FR-VIEW-04 · BR-ST-06 |
| `expiry_date` | วันหมดอายุ | FR-VIEW-04 |
| `is_retired` | **ซ่อนค่าเริ่มต้น**; Filter `retired=1` แสดงพร้อมป้าย "Retired" (OQ-UX-6) | BR-ST-08 · OQ-UX-6 |
| บริบทเพดาน Benefits | "ได้รับ Benefits แล้ว x/5" ต่อ Solution Area (Azure=5 · BAp=3 · MW=3 · Security=3) | BR-ST-07 |
| `last_updated` | (K07) | FR-DATA-06 |

**Filter/ค้นหา (K04):** Solution Area · สถานะ · Designation (Prerequisite) · ค้นหาชื่อ (รวมชื่อเก่า — Alias) · Retired · **แชร์ตัวกรองกับ URL** (`?area=&status=&designation=&q=&retired=` — FR-VIEW-08/AC-VIEW-08)

**UX States:** Loading — Skeleton แถวตาราง · Empty — "ไม่พบรายการตรงเงื่อนไข" + ปุ่มล้าง Filter (K06) · Error — ข้อความ+ลองใหม่ · Stale — Freshness Bar (+Banner เด่นเมื่อล้มเหลว/ค้าง)

**อ้างอิง:** FR-VIEW-04/08 · AC-VIEW-04/08 · BR-ST-01/06/07/08 · DR-04 · OQ-UX-6/7/8 · U-D1

---

## 7. S05 — Specialization Detail (`/specializations/:specId`)

- **จุดประสงค์:** รายละเอียด Specialization — สถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ, Prerequisite (FR-VIEW-04)
- **RBAC:** ทุกบทบาท · **Deep-link:** `/specializations/:specId`
- **บังคับ:** เงื่อนไขการ Enroll (BR-ST-06/10) · Requirements แสดงใน DB หรือลิงก์ (OQ-D5 — UX รองรับทั้งสองแบบ) · Retired (BR-ST-08)

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Overview / Specializations / AI Platform on Microsoft Azure        |
+--------------------------------------------------------------------------------+
|                                                                                |
|  AI Platform on Microsoft Azure        [Qualified]  (เดิม: AI and Machine       |
|  Solution Area: Azure · Benefits: {x}/5    Learning on Microsoft Azure)        |
|                                                                                |
|  สถานะ: [Qualified]        ความคืบหน้า Requirements: [========--] 8/10          |
|  วันหมดอายุ: 30 มิ.ย. 2027                                                     |
|                                                                                |
|  Requirements (OQ-D5 — แสดงใน DB หรือลิงก์; UX รองรับทั้งสองแบบ):               |
|   - Certifications: {รายการ/สถานะ}                                             |
|   - Customer References: {รายการ/สถานะ}                                        |
|   - Audit: {รายการ/สถานะ}                                                      |
|   (ถ้ามีลิงก์เอกสาร Learn → แสดงเป็นลิงก์)                                      |
|                                                                                |
|  Prerequisite Designation: Data & AI หรือ Digital & App Innovation (BR-ST-06)   |
|   (!) ยังไม่Qualified/Enrolled → "ต้อง Enroll Designation ที่ตรงกันก่อน"        |
|   หรือ ถ้าผ่านแล้ว → ขั้นตอน Enroll (BR-ST-10):                                 |
|     1) Designation Active  2) ผ่าน Qualification Requirements (Perf+Skill)      |
|     3) Schedule Audit + ผ่าน Audit                                              |
|                                                                                |
|  last_updated: 24 ธ.ค. 2026 08:00 (K07)                                        |
|  [ ดูประวัติของรายการนี้ -> /history?entity=specialization&entityId=... ]       |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| `name` + `alias` | ชื่อปัจจุบัน (+ ชื่อเก่าถ้ามี — DR-04) | FR-VIEW-04 · DR-04 |
| `solution_area` + เพดาน Benefits | Solution + "ได้รับ Benefits แล้ว x/5" | BR-ST-07 |
| `status` | ป้ายสถานะ (K02) | BR-ST-01 |
| `requirements_progress` | ความคืบหน้า (x/y) | FR-VIEW-04 |
| `requirements` | เงื่อนไข (Certifications/Customer References/Audit) — **ฟิลด์ข้อความ + ลิงก์ถ้ามี** (รองรับทั้ง DB/lิงก์ — OQ-D5) | FR-VIEW-04 · OQ-D5 |
| `expiry_date` | วันหมดอายุ | FR-VIEW-04 |
| `prerequisite_designation(s)` | + เงื่อนไข Enroll: ยังไม่ผ่าน → "ต้อง Enroll Designation ที่ตรงกันก่อน" (BR-ST-06) · ผ่านแล้ว → 3 ขั้นตอน (BR-ST-10) | BR-ST-06/10 |
| `is_retired` | ป้าย "Retired" ถ้าจริง | BR-ST-08 |
| `last_updated` | (K07) | FR-DATA-06 |
| ลิงก์ "ดูประวัติ" | → `/history?entity=specialization&entityId=...` (OQ-UX-2) | OQ-UX-2 |

**UX States:** Loading — Skeleton · Empty — ไม่จำเป็น (มี `specId` ต้องมีข้อมูล — ถ้าไม่มี → 404) · Error — ข้อความ+ลองใหม่ · Stale — Freshness Bar (+Banner เด่นเมื่อล้มเหลว/ค้าง)

**อ้างอิง:** FR-VIEW-04 · AC-VIEW-04 · BR-ST-01/06/07/08/10 · DR-04 · OQ-D5 · OQ-UX-2

---

## 8. S06 — History View (`/history`)

- **จุดประสงค์:** ประวัติการเปลี่ยนสถานะย้อนหลัง — การวิเคราะห์/รายงาน (BO-4, US-04)
- **RBAC:** ทุกบทบาท · **Deep-link:** `/history?entity=&entityId=&from=&to=`
- **บังคับ:** หน้าเดียวรวมทุกเอ็นทิตี้ (OQ-UX-2 = ก) · ระยะเวลาเก็บประวัติ Unknown (OQ-D6) → แสดงตามข้อมูลที่มี

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Overview / History                                                 |
+--------------------------------------------------------------------------------+
|                                                                                |
|  History — ประวัติการเปลี่ยนสถานะ        (ประวัติย้อนหลังตามการเก็บของระบบ)      |
|                                                                                |
|  (K04) Filter: [Entity ▾ Designation/Specialization] [Entity ID]                |
|                [จาก: date] [ถึง: date]  (จากลิงก์ S03/S05 → entityId มาแล้ว)     |
|                                                                                |
|  +--------------------------------------------------------------------------+  |
|  | เวลา              | เอ็นทิตี้            | สถานะเดิม → ใหม่ | รอบ (run) |  |
|  +--------------------------------------------------------------------------+  |
|  | 24 ธ.ค. 08:00     | Data & AI (Azure)   | In progress → Qualified | #142 |  |
|  | 20 ธ.ค. 08:00     | Cloud Security      | Qualified → Enrolled | #140 |   |
|  | 15 ธ.ค. 08:00     | AI Platform (...)   | (เปลี่ยนชื่อ) Alias | #139 |       |
|  +--------------------------------------------------------------------------+  |
|  (ถ้า `page_version` เปลี่ยน → บ่งชี้การเปลี่ยนบน Dashboard — FR-DATA-04)       |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| `timestamp` | เวลาที่บันทึก Snapshot | FR-DATA-04 · FR-RPA-08 |
| เอ็นทิตี้ (Designation/Specialization + ชื่อ) | ชื่อเอ็นทิตี้ (รวม Alias ถ้าเปลี่ยนชื่อ) | FR-VIEW-06 · DR-04 |
| `status_changes` (Snapshot) | สถานะเดิม → ใหม่ | FR-DATA-04 · BR-DATA-03 |
| `run_id` | รอบการรันที่บันทึก | FR-RPA-08 |
| `page_version` | (ถ้าเปลี่ยน — บ่งชี้การเปลี่ยนบน Dashboard) | FR-DATA-04 |
| Filter | Entity · Entity ID (จากลิงก์ S03/S05 — OQ-UX-2) · ช่วงเวลา `from`/`to` | FR-VIEW-06 · OQ-UX-2 |

**หมายเหตุ:** ระยะเวลาเก็บประวัติ **Unknown — OQ-D6 เลื่อน Phase 5** (Snapshot รายวัน vs แค่สถานะปัจจุบัน) → แสดงตามข้อมูลที่มี + ข้อความ "ประวัติย้อนหลังตามการเก็บของระบบ"

**UX States:** Loading — Skeleton · Empty — "ยังไม่มีการเปลี่ยนสถานะที่บันทึก" (K06) · Error — ข้อความ+ลองใหม่

**อ้างอิง:** FR-VIEW-06 · AC-VIEW-06 · BO-4 · FR-DATA-04 · BR-DATA-03 · OQ-D6 · OQ-UX-2

---

## 9. S07 — Run Log (`/ops/runs`)

- **จุดประสงค์:** ประวัติการรัน RPA + ผลลัพธ์ + ความผิดพลาด (Admin/Operator — US-06)
- **RBAC:** Admin ✓ · Operator ✓ · **Viewer ✗ (ซ่อน+403 — AC-VIEW-05/AC-MON-05)** · **Deep-link:** `/ops/runs?result=&from=&to=&runId=`
- **หมายเหตุ (OQ-UX-1 = ก):** ปุ่ม "Run Now" อยู่บน **Health (S08)** ไม่ใช่หน้านี้ → S07 แสดงผล/สถานะการรันเท่านั้น

```
+--------------------------------------------------------------------------------+
| (K05) [Admin/Op] (!) Session หมดอายุ — ทำตาม Runbook        [เปิด Runbook]    |
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: ล้มเหลว               |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Admin & Ops / Run Log                                              |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Run Log — ประวัติการรัน RPA                                                     |
|                                                                                |
|  (K04) Filter: [Result ▾ success/failure/partial] [จาก: date] [ถึง: date]       |
|                [runId]                                                         |
|                                                                                |
|  +--------------------------------------------------------------------------+  |
|  | run_id | เริ่ม/จบ          | ผลลัพธ์ | page_version | ระยะเวลา | ข้อผิดพลาด |
|  +--------------------------------------------------------------------------+  |
|  | #142   | 24 ธ.ค. 08:00–08:04| สำเร็จ | v2.3         | 4m 12s   | —         |
|  | #141   | 23 ธ.ค. 08:00–08:09| ล้มเหลว | v2.3         | 9m 01s   | (!) Session หมด |
|  | #140   | 22 ธ.ค. 08:00–08:05| บางส่วน | v2.2         | 5m 30s   | Schema เปลี่ยน  |
|  +--------------------------------------------------------------------------+  |
|  สาเหตุล้มเหลว (ลิงก์/ป้าย): Session หมด (→J5 Re-auth) · Schema เปลี่ยน (→ทีมดูแล)|
|  · Scrape error (Retry/Backoff แล้ว — BR-RPA-05)                                |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ (ต่อรอบ) | การแสดง | หลักฐาน |
|---|---|---|
| `run_id` | รหัสรอบ | FR-RPA-08 · BR-RPA-10 |
| เวลาเริ่ม/จบ (`timestamp`) | ช่วงเวลา | FR-RPA-08 |
| ผลลัพธ์ | สำเร็จ/ล้มเหลว/บางส่วน (ป้ายสี) | FR-MON-05 |
| `page_version` | เวอร์ชันหน้า | FR-RPA-08 |
| `duration` | ระยะเวลา | FR-RPA-08 |
| `error` | ข้อผิดพลาด + สาเหตุ (Session/Schema/Scrape) | FR-RPA-08 · BR-RPA-03/04 |
| Filter | `result` · ช่วงเวลา · `runId` | FR-MON-05 · `sitemap.md` §3 |

**UX States:** Loading — Skeleton · Empty — "ยังไม่มีการรัน" (K06) · Error — ข้อความ+ลองใหม่ · **Viewer เข้าตรง → S11 `/403`** (AC-VIEW-05)

**อ้างอิง:** FR-MON-05 · AC-MON-05 · FR-RPA-08 · BR-RPA-10 · US-06 · AC-VIEW-05 · G-A2 · OQ-UX-1

---

## 10. S08 — Health (`/ops/health`)

- **จุดประสงค์:** สถานะ RPA ปัจจุบัน — Session / รอบล่าสุด / ข้อมูลสดหรือไม่ (Admin/Operator) + จุดตรวจสอบหลัง Re-auth (J5 ขั้น 6)
- **RBAC:** Admin ✓ · Operator ✓ · **Viewer ✗** · **Deep-link:** `/ops/health`
- **บังคับ (OQ-UX-1 = ก):** ปุ่ม "Run Now" บนหน้านี้ · สิทธิ์ Operator = เลื่อน Phase 5 (ยืนยันเจ้าของก่อน Implement)

```
+--------------------------------------------------------------------------------+
| (K05) [Admin/Op] (!) Session หมดอายุ — ทำตาม Runbook        [เปิด Runbook]    |
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: ล้มเหลว               |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Admin & Ops / Health                                               |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Health — สถานะ RPA                              [ Run Now ]  (OQ-UX-1 = ก)    |
|                                                                                |
|  +-------------------------------+  +-------------------------------+          |
|  | สถานะ Session                 |  | รอบล่าสุด                     |          |
|  | (!) หมดอายุ                  |  | #141 · ล้มเหลว · 9m 01s       |          |
|  | ตรวจล่าสุด: 24 ธ.ค. 08:09    |  | (23 ธ.ค. 08:00–08:09)         |          |
|  | [ทำตาม Runbook → J5]         |  | [ดูใน Run Log →]              |          |
|  +-------------------------------+  +-------------------------------+          |
|                                                                                |
|  +-------------------------------+  +-------------------------------+          |
|  | ความสดของข้อมูล               |  | ข้อมูลดีล่าสุด (last-good)    |          |
|  | รอบสำเร็จล่าสุด: 22 ธ.ค.      |  | ยังอยู่ — ไม่ทับด้วยข้อมูลเสีย|          |
|  | ความถี่ที่คาดหวัง: {A-6}       |  | (BR-RPA-05 · G-M3)            |          |
|  | สถานะ: (!) ล้มเหลว/ค้าง       |  |                               |          |
|  +-------------------------------+  +-------------------------------+          |
|                                                                                |
|  Alert ค้าง (ยังไม่ปิด) — FR-MON-01..04:                                       |
|   - (!) Session หมดอายุ (24 ธ.ค. 08:09)  [เปิด Runbook]  [ดู Run Log]         |
|   - (!) ข้อมูลไม่สด (ไม่มีรอบสำเร็จภายในช่วง)  [เปิด Runbook]                  |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| สถานะ Session | ใช้ได้อยู่/หมดอายุ (FR-RPA-05 · BR-RPA-02) + เวลาที่ตรวจล่าสุด | FR-MON-05 · FR-RPA-05 |
| รอบล่าสุด | เวลา/ผลลัพธ์/ระยะเวลา (จาก Run Metadata) | FR-RPA-08 |
| ความสดของข้อมูล | รอบสำเร็จล่าสุด vs ความถี่ที่คาดหวัง (A-6 · FR-MON-03) + สถานะ (สำเร็จ/ล้มเหลว/ค้าง — FR-VIEW-07) | FR-MON-03 · FR-VIEW-07 |
| Alert ค้าง | รายการ Alert ที่ยังไม่ปิด (Session/Failure/Stale/Validation) + ลิงก์ Runbook | FR-MON-01..04 · BR-RPA-03 |
| **[Run Now]** | ปุ่มรันเอง (OQ-UX-1 = ก) — Admin ✓ · Operator ✓* (เมื่อ Admin เปิด — ค่าเริ่มต้น Phase 5) · รันซ้ำ Idempotent (BR-RPA-11) | PRD §3 · OQ-UX-1 |
| ข้อมูลดีล่าสุด | ยืนยันว่าข้อมูลยังอยู่แม้รอบล่าสุดล้มเหลว | BR-RPA-05 · G-M3 |

**UX States:** Loading — Skeleton · Empty — ไม่จำเป็น (ต้องมีการรันอย่างน้อย 1 รอบ — ถ้าไม่มี → Empty "ยังไม่มีการรัน") · Error — ข้อความ+ลองใหม่ · **Viewer → `/403`**

**อ้างอิง:** FR-MON-05 · FR-MON-02/03 · AC-MON-02/03/05 · BR-RPA-02/03/05 · REL-04 · US-05/06 · OQ-UX-1

---

## 11. S09 — RPA Settings (`/admin/settings`)

- **จุดประสงค์:** ตั้งค่า RPA — ความถี่ Scrape + ช่องทาง Alert (US-07)
- **RBAC:** **Admin เท่านั้น** (Operator/Viewer ✗ — PRD §3) · **Deep-link:** `/admin/settings?tab=schedule|alerts`
- **บังคับ (OQ-UX-1 = ก):** สลับ "อนุญาตให้ Operator กดรันเอง" · ความถี่ Scrape ค่าเริ่มต้น Unknown (OQ-R5) → แสดงเป็นตัวเลือกพร้อมคำอธิบาย

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Admin & Ops / Settings                                             |
+--------------------------------------------------------------------------------+
|                                                                                |
|  RPA Settings                                                                   |
|  (แท็บ)  [Schedule]  [Alerts]            <- ?tab=schedule|alerts                |
|                                                                                |
|  === แท็บ Schedule ===                                                         |
|  +------------------------------------------------------------------------+   |
|  | ความถี่ Scrape (FR-RPA-01 · A-6 — ค่าเริ่มต้น Unknown, OQ-R5):            |   |
|  |   ( ) รายวัน   ( ) รายสัปดาห์   ( ) On-demand                            |   |
|  |   (!) ผลข้างเคียง: ข้อมูลสดขึ้น แต่ความเสี่ยงถูกบล็อก RPA สูงขึ้น (R-1)    |   |
|  |   ผลต่อเงื่อนไข Alert "ข้อมูลไม่สด" (BR-RPA-03 ง · FR-MON-03):             |   |
|  |   {คำเตือนเมื่อค่าที่เลือกทำให้ Alert เร็ว/ช้า — UX เสนอ}                   |   |
|  +------------------------------------------------------------------------+   |
|                                                                                |
|  === แท็บ Alerts ===                                                           |
|  +------------------------------------------------------------------------+   |
|  | ช่องทาง Alert (FR-MON-06 · AC-MON-06 — ยืนยันช่องทาง Phase 5):              |   |
|  |   [ ] Email   [ ] Teams   (ผู้รับต่อช่องทาง — ถ้ามี)                        |   |
|  +------------------------------------------------------------------------+   |
|                                                                                |
|  === สลับสิทธิ์ (OQ-UX-1 = ก) ===                                              |
|  [ON/OFF] อนุญาตให้ Operator กดรันเอง (Run Now บน Health)                       |
|          (PRD §3 "✓*" — ค่าเริ่มต้นสิทธิ์ Operator = เลื่อน Phase 5)            |
|                                                                                |
|  [บันทึก]   (Success → Toast/ข้อความบันทึกสำเร็จ)                                 |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| ความถี่ Scrape | ตัวเลือก (รายวัน/รายสัปดาห์/On-demand) + คำอธิบายผลข้างเคียง (ข้อมูลสด vs ความเสี่ยงถูกบล็อก R-1) — **ค่าเริ่มต้น Unknown (OQ-R5)** | FR-RPA-01 · A-6 · OQ-R5 |
| ผลต่อ Alert "ข้อมูลไม่สด" | คำเตือนเมื่อค่าที่เลือกทำให้ Alert เร็ว/ช้า (UX เสนอ — ไม่ใช่บังคับจากสเปค) | BR-RPA-03 ง · FR-MON-03 |
| ช่องทาง Alert | Email/Teams ตามนโยบายองค์กร — **ยืนยันช่องทาง Phase 5** | FR-MON-06 · AC-MON-06 |
| สลับ "อนุญาตให้ Operator กดรันเอง" | ON/OFF (OQ-UX-1 = ก) — คุมสิทธิ์ Manual Run ของ Operator | PRD §3 · OQ-UX-1 |
| ปุ่มบันทึก | Success → Toast/ข้อความ | `screen-inventory.md` S09 |

**UX States:** Loading — Skeleton · Error — ข้อความ+ลองใหม่ · Success — Toast/ข้อความบันทึกสำเร็จ · **Operator/Viewer → `/403`**

**อ้างอิง:** US-07 · FR-RPA-01 · FR-MON-06 · AC-MON-06 · A-6 · OQ-R5 · OQ-UX-1 · PRD §3

---

## 12. S10 — User Management (`/admin/users`)

- **จุดประสงค์:** จัดการผู้ใช้และบทบาท (US-08) — คุมการเข้าถึงข้อมูล (FR-VIEW-05)
- **RBAC:** **Admin เท่านั้น** (Operator/Viewer ✗ — PRD §3) · **Deep-link:** `/admin/users?q=&role=&cursor=`
- **บังคับ:** Least Privilege (BR-ACC-03) · กลไกสร้างผู้ใช้/Invite Unknown (OQ-4) → ออกแบบแบบกลาง

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
| Breadcrumbs: Admin & Ops / Users                                                |
+--------------------------------------------------------------------------------+
|                                                                                |
|  User Management                                     [ + เพิ่มผู้ใช้ ]          |
|                                                                                |
|  (K04) Filter: [🔍 ค้นหา] [Role ▾ Admin/Operator/Viewer]                        |
|                                                                                |
|  +--------------------------------------------------------------------------+  |
|  | ชื่อผู้ใช้        | บทบาท (K10)  | สถานะ        | การกระทำ               |  |
|  +--------------------------------------------------------------------------+  |
|  | admin@org       | [Admin]      | ใช้งาน        | (ตัวเอง)                     |  |
|  | operator1@org   | [Operator]   | ใช้งาน        | [แก้บทบาท] [ปิดใช้งาน]      |  |
|  | viewer1@org     | [Viewer]     | ปิดใช้งาน     | [เปิดใช้งาน] [แก้บทบาท]     |  |
|  +--------------------------------------------------------------------------+  |
|  [ก่อนหน้า] 1 2 [ถัดไป]  (cursor — `sitemap.md` §3)                             |
|                                                                                |
|  ฟอร์มเพิ่มผู้ใช้ (กลาง — กลไก Invite Unknown, OQ-4):                            |
|   ชื่อผู้ใช้ [............]  บทบาท [▾ Admin/Operator/Viewer]  [สร้าง]            |
|                                                                                |
|  (!) Least Privilege (BR-ACC-03) — บทบาทเท่าที่จำเป็น                           |
|  (UX เสนอ — ไม่ใช่ข้อกำหนดจากสเปค) กันปิดบัญชี Admin สุดท้าย                   |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| ฟิลด์ | การแสดง | หลักฐาน |
|---|---|---|
| รายการผู้ใช้ | ชื่อผู้ใช้ · บทบาท (K10) · สถานะ (ใช้งาน/ปิดใช้งาน) | US-08 · FR-VIEW-05 |
| ฟอร์มเพิ่มผู้ใช้ + กำหนดบทบาท | แบบกลาง (กลไก Invite Unknown — OQ-4) | US-08 · OQ-4 |
| แก้บทบาท / ปิดใช้งาน | การกระทำต่อแถว · ปิดใช้งาน → ConfirmDialog (K11) | US-08 |
| Least Privilege | คำเตือน/หมายเหตุ (BR-ACC-03) | BR-ACC-03 |
| กันปิด Admin สุดท้าย | **UX เสนอ** (สเปคไม่ได้ระบุ — ไม่ใช่ประเด็นขอบเขตธุรกิจ) | `user-journey-flow.md` J8 |

**UX States:** Loading — Skeleton · Empty — "ยังไม่มีผู้ใช้" (K06) · Error — ข้อความ+ลองใหม่ · **Operator/Viewer → `/403`**

**อ้างอิง:** US-08 · FR-VIEW-05 · AC-VIEW-05 · BR-ACC-02/03 · OQ-4

---

## 13. S11 — Access Denied (`/403`)

- **จุดประสงค์:** ปฏิเสธเมื่อผู้ใช้เข้าหน้าเกินสิทธิ์ (AC-VIEW-05 · G-A2)
- **RBAC:** ทุกบทบาท (เมื่อถูกปฏิเสธ) · **Deep-link:** `/403?from=`

```
+--------------------------------------------------------------------------------+
| (K01) (v) Data: อัปเดตล่าสุด 24 ธ.ค. 08:00 · สถานะ RPA: สำเร็จ                |
+--------------------------------------------------------------------------------+
|                                                                                |
|                        +----------------------------------------------+        |
|                        |              (!)                             |        |
|                        |        คุณไม่มีสิทธิ์เข้าถึงหน้านี้             |        |
|                        |                                              |        |
|                        |   หน้าที่พยายามเข้า: /ops/runs (?from=)        |        |
|                        |   (ไม่เปิดเผยว่าในหน้านั้นมีอะไร)              |        |
|                        |                                              |        |
|                        |        [ กลับ Overview ]                    |        |
|                        +----------------------------------------------+        |
|                                                                                |
|   ไม่ Logout / ไม่บล็อกทั้งระบบ — ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้ (FR-VIEW-05)     |
|                                                                                |
+--------------------------------------------------------------------------------+
```

| องค์ประกอบ | การแสดง | หลักฐาน |
|---|---|---|
| ข้อความปฏิเสธ | "คุณไม่มีสิทธิ์เข้าถึงหน้านี้" | AC-VIEW-05 · G-A2 |
| `?from=` | บอกหน้าเดิมที่พยายามเข้า (**ไม่เปิดเผยว่าในหน้านั้นมีอะไร**) | `sitemap.md` §3 |
| ปุ่มกลับ Overview | → `/` | `screen-inventory.md` S11 |
| ไม่ Logout/ไม่บล็อก | ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้ | FR-VIEW-05 |

**UX States:** ไม่จำเป็น (หน้าคงที่)

**อ้างอิง:** AC-VIEW-05 · G-A2 · FR-VIEW-05 · BR-ACC-02

---

## 14. แพตเทิร์นข้ามหน้า (Cross-screen Patterns)

### 14.1 Empty State (K06 — OQ-UX-7 = ก)

| หน้า | ข้อความ Empty | CTA |
|---|---|---|
| S02 Overview | "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" + Freshness "ยังไม่มีการอัปเดต" | (ติดต่อผู้ดูแล) |
| S04 List | "ไม่พบรายการตรงเงื่อนไข" | [ล้าง Filter] |
| S06 History | "ยังไม่มีการเปลี่ยนสถานะที่บันทึก" | — |
| S07 Run Log | "ยังไม่มีการรัน" | — |
| S10 Users | "ยังไม่มีผู้ใช้" | [ + เพิ่มผู้ใช้ ] |

### 14.2 Stale/Failure (OQ-UX-8 = ข)

- สถานะ RPA = **สำเร็จ** → แค่ Freshness Bar (K01) ปกติ
- สถานะ RPA = **ล้มเหลว/ค้าง** → Freshness Bar เด่นขึ้น + **Banner เด่นบนสุด** (§2.4) · Viewer ยังเห็นข้อมูลดีล่าสุด (G-M3/BR-RPA-05)

### 14.3 Alias ค้นหาชื่อเก่า (DR-04/BR-RPA-06)

- ค้นหาด้วยชื่อเก่า (เช่น "AI and Machine Learning on Microsoft Azure") → พบรายการชื่อใหม่ ("AI Platform on Microsoft Azure") + แสดงชื่อเก่าในวงเล็บ
- Detail (S05) แสดงชื่อปัจจุบัน (+ ชื่อเก่าถ้ามี)

### 14.4 Retired (BR-ST-08 · OQ-UX-6 = ข)

- ซ่อนค่าเริ่มต้นจาก S04 List · เปิด Filter `retired=1` → แสดงพร้อมป้าย "Retired" ( ⊘ )
- S05 Detail ของรายการ Retired → แสดงป้าย "Retired"

### 14.5 Renewal Window เตือน (BR-ST-03 · OQ-UX-10 = ข — เจ้าของคอนเฟิร์มแล้ว)

- S02/S03: ป้ายเตือนเมื่อใกล้ครบรอบ (ภายในหน้าต่าง 30 วัน) · **แสดงเตือนบน UI เท่านั้น — ไม่ออกแบบ Push Alert Center** (เจ้าของคอนเฟิร์ม (ข) แล้ว, Item #93 = Done)
- ระดับความเด่น (ข้อเสนอ — ดู OQ-UI-4): ภายในหน้าต่าง = เหลือง · ≤7 วัน = แดง

---

## 15. Unknown / Requires Validation

| # | ประเด็น | สถานะ | กระทบ |
|---|---|---|---|
| U-UI-1 | ค่าของ `renewal_status` (สเปคไม่ได้ระบุค่า — ระบุเพียง "สถานะการต่ออายุ") | Unknown — ยืนยัน Phase 5 (Data Model/API) | S02/S03/K02 |
| U-UI-2 | เนื้อหาแท็บ "Requirements" ของ Designation (Data Model ไม่มีฟิลด์ Requirements ระดับ Designation — มีเฉพาะ Specialization) | Unknown — ยืนยัน Phase 5 | S03 |
| U-UI-3 | ฟิลด์ Aggregate ระดับ Badge (3 Badge Cards — Data Model มีเฉพาะระดับ Pathway) | Unknown — ข้อเสนอ UI (นับจาก Pathway) | S02 |
| U-UI-4 | เป้าหมายอุปกรณ์ (Desktop/Mobile) | Unknown — `sitemap.md` §5.3 (ดู OQ-UI-2) | ทั้งแอป |
| U-UI-5 | Icon set / ไลบรารี | Unknown — ยังไม่มี Source Code (เลื่อน Phase 5) | ทั้งแอป |
| U-UI-6 | ฟอนต์ | Unknown — สเปคไม่ได้กำหนด (ข้อเสนอใน `design-system.md` §3) | ทั้งแอป |
| U-D1 | จำนวน/ชื่อ Specializations จริง (~27) | ยืนยันด้วยบัญชีจริง (Spike/IT) | S04/S05 |
| U-D5 | Capability Score แสดงรายหมวดใน Dashboard จริงหรือไม่ | ยืนยันด้วยบัญชีจริง | S03/K03 |
| OQ-D4 | เก็บ Capability Score รายหมวด? | เลื่อน Phase 5 (Data Model รองรับทั้งสองแบบ) | S03/K03 |
| OQ-D5 | เก็บ Requirements ใน DB หรือลิงก์? | เลื่อน Phase 5 | S05 |
| OQ-D6 | Retention/ประวัติ | เลื่อน Phase 5 | S06 |
| OQ-R5 | ความถี่ Scrape (ค่าเริ่มต้น) | เลื่อน Phase 5 | S09 |
| OQ-4 | กลไก Auth / การแยกบทบาท | เลื่อน Phase 5 | S01/S10 |

---

## 16. Open Questions (OQ-UI — ส่งต่อ Lead)

> กติกา: จุดที่ไม่ชัด → OQ พร้อมทางเลือก + ข้อดีข้อเสีย — **ไม่ตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ** · ระดับการตัดสินใจระบุแต่ละข้อ

### OQ-UI-1 — Palette สี (สเปคไม่ได้กำหนดสีไว้เลย)

| รายการ | รายละเอียด |
|---|---|
| **ประเด็น** | สเปค (PRD/BR/UX) ไม่ได้กำหนดสี/โทเคนไว้เลย (ต่างจาก ez-hotseat ที่มี §11.2 คอนเฟิร์มโดยเจ้าของ) — `design-system.md` §2 จึงเป็น **ข้อเสนอ UI** ทั้งชุด |
| **ทางเลือก** | **(ก)** รับข้อเสนอใน `design-system.md` §2 เป็นค่าเริ่มต้นของ Blueprint (Neutral + Semantic status colors) ✅ **(ข)** เจ้าของ/ทีม Branding กำหนด Palette (เช่น ตาม Microsoft Fluent) **(ค)** เลื่อนไป Phase 5 (ทีม Implement เลือก) |
| **ข้อดี/เสีย** | (ก) มีค่าใช้ต่อได้ทันที, ไม่บล็อก · (ข) ตรงแบรนด์องค์กรสุด แต่ต้องรอ · (ค) ง่ายแต่ต้องตัดสินใจทีหลัง |
| **คำแนะนำ** | **(ก)** — เป็นเรื่อง Visual (ไม่กระทบขอบเขตธุรกิจ) · Lead ปรับค่าได้ · ถ้าเจ้าของมีPaletteองค์กรให้มาที่ (ข) |
| **ระดับการตัดสินใจ** | **Lead** (Visual — ไม่กระทบขอบเขตธุรกิจ) · เจ้าของแทนที่ได้ |

### OQ-UI-2 — เป้าหมายอุปกรณ์ / ลำดับความสำคัญ Responsive

| รายการ | รายละเอียด |
|---|---|
| **ประเด็น** | `sitemap.md` §5.3 ระบุเป้าหมายอุปกรณ์เป็น **Unknown** — Wireframe นี้ใช้ Desktop-first + Responsive (ข้อเสนอ) |
| **ทางเลือก** | **(ก)** Desktop-first + Responsive fallback (เมนู Hamburger, ตาราง→Cards) ✅ **(ข)** Mobile-first **(ค)** Desktop-only (ไม่รองรับมือถือ) |
| **ข้อดี/เสีย** | (ก) ตรงบริบท "ดูรายงาน/ตัดสินใจ" (มักทำบน Desktop) + ยังรองรับมือถือ · (ข) เหมาะถ้าผู้ใช้หลักบนมือถือ แต่ตารางข้อมูลจะแคบ · (ค) ง่ายสุด แต่ตัดผู้ใช้มือถือ |
| **คำแนะนำ** | **(ก)** — ผู้ใช้องค์กรเปิดจากทั้ง Desktop และมือถือ (สมมติฐานใน `sitemap.md` §5.3) |
| **ระดับการตัดสินใจ** | **Lead** (UX-level — ไม่กระทบขอบเขตธุรกิจ) · ยืนยันกับเจ้าของได้ถ้าต้องการ |

### OQ-UI-3 — ภาษาของ UI / i18n

| รายการ | รายละเอียด |
|---|---|
| **ประเด็น** | สเปคไม่ได้กำหนดภาษา UI — ข้อมูลต้นทาง (ชื่อ Specialization, ค่าสถานะ) เป็นภาษาอังกฤษทางการของ Partner Center |
| **ทางเลือก** | **(ก)** UI ภาษาไทย + **คงศัพท์ทางการ Partner Center เป็นอังกฤษ** (เช่น "In progress/Qualified/Enrolled", ชื่อ Specialization) ✅ **(ข)** แปลไทยทั้งหมด (รวมค่าสถานะ) **(ค)** สลับภาษา (th/en) |
| **ข้อดี/เสีย** | (ก) ผู้ใช้ไทยเข้าใจง่าย + ไม่ทำให้ศัพท์ทางการผิดเพี้ยน · (ข) อ่านง่ายแต่ศัพท์อาจไม่ตรงเอกสารทางการ (สับสน) · (ค) ครอบคลุมแต่เพิ่มขอบเขต i18n ที่สเปคไม่ได้ขอ |
| **คำแนะนำ** | **(ก)** — ศัพท์ สถานะ/ชื่อ เป็นค่าทางการจาก Partner Center (BR-ST-01, DR-04) ควรคงเดิม · ข้อความ UI อธิบายเป็นไทย |
| **ระดับการตัดสินใจ** | **Lead** (ถ้าเลือก (ค) = เพิ่มขอบเขต i18n → กระทบขอบเขต → ส่งเจ้าของ) |

### OQ-UI-4 — ระดับความเด่นเตือน "ใกล้ครบรอบ" (Renewal Window)

| รายการ | รายละเอียด |
|---|---|
| **ประเด็น** | BR-ST-03 ระบุ "เตือนเมื่อใกล้ครบรอบ" แต่ไม่ได้กำหนดค่า "ใกล้" — Wireframe เสนอ 2 ระดับ (ภายในหน้าต่าง 30 วัน = เหลือง · ≤7 วัน = แดง) |
| **ทางเลือก** | **(ก)** รับข้อเสนอ 2 ระดับ (30 วัน = เหลือง · ≤7 วัน = แดง) ✅ **(ข)** ระดับเดียว (เตือนเมื่อภายในหน้าต่าง 30 วัน เท่านั้น) **(ค)** กำหนดค่าอื่น |
| **ข้อดี/เสีย** | (ก) ชัดเจนขึ้นเมื่อใกล้ปิดมาก · (ข) เรียบง่าย ตรงสเปคแบบตัวอักษร · (ค) ยืดหยุ่นแต่ต้องนิยาม |
| **คำแนะนำ** | **(ก)** — ช่วยผู้ใช้วางแผนก่อนหน้าต่างปิด (BO-3) · ค่า 7 วันเป็นข้อเสนอ ปรับได้ |
| **ระดับการตัดสินใจ** | **Lead** (ไม่กระทบขอบเขตธุรกิจ — OQ-UX-10 ที่กระทบขอบเขต = เจ้าของคอนเฟิร์มแล้ว (ข), Item #93 = Done) |

### OQ-UI-5 — ขอบเขต Dark/Light Theme

| รายการ | รายละเอียด |
|---|---|
| **ประเด็น** | Handoff ระบุ "Dark/Light theme (ถ้ามี) — ข้อเสนอ UI" — สเปคไม่ได้กำหนด |
| **ทางเลือก** | **(ก)** Light อย่างเดียวใน Blueprint (ง่ายสุด — Data Hub ไม่จำเป็นต้อง Dark) ✅ **(ข)** Light + Dark (ผู้ใช้เลือกได้) |
| **ข้อดี/เสีย** | (ก) ลดขอบเขต Implement, ไม่ต้องดูแล 2 ชุดโทเคน · (ข) สบายตาขึ้นแต่เพิ่มงาน (ต้องนิยาม Dark tokens + สลับ) |
| **คำแนะนำ** | **(ก)** — ตามขอบเขตสเปค (ไม่มี FR/USขอ Theme) · ถ้าเจ้าของต้องการใน Phase 5 ค่อยเพิ่ม |
| **ระดับการตัดสินใจ** | **Lead** (ไม่กระทบขอบเขตธุรกิจ) |

---

## 17. สรุปการแมป → เฟสถัดไป

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| Wireframe S01–S11 (§3–§13) | **Phase 5 (Architecture)** — Endpoint/ฟิลด์ต่อหน้า · **Phase 6 (QA)** — Test Scenario ต่อ Journey |
| App Shell + Navigation (§2) | **Phase 5** — RBAC ฝั่ง Server (AC-VIEW-05, G-A2) · **Phase 6** — E2E menus |
| มาตรฐาน UX States (§1.2) + Cross-screen patterns (§14) | **Phase 6 (QA)** — ตรวจ Loading/Empty/Error/Stale ต่อหน้า |
| OQ-UI-1..5 (§16) | **Lead รีวิว** → ตอบกลับก่อนเปิด Phase 5 |
| Unknown (§15) | **Phase 5** — ยืนยัน Data Model/API/Auth |

---

## 18. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว (3 ไฟล์: wireframes 823 / design-system 289 / component-specs 396 บรรทัด — ตรวจ S01–S11 ครบ, App Shell, Mobile/Responsive, cross-screen patterns, K01–K12, มาตรฐานสถานะ/คะแนน §1.3/§7) — **ผ่าน** · ทำตาม Lead Review Decisions (OQ-UX-1..10) ครบไม่ย้อนกลับ · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead ตัดสิน (OQ-UI-1..5 — UI-level, ไม่กระทบขอบเขตธุรกิจ):**

| OQ | คำตัดสิน | หมายเหตุ |
|---|---|---|
| **OQ-UI-1** | **(ก)** รับข้อเสนอ `design-system.md` §2 (Neutral + Semantic) เป็นค่าเริ่มต้น Blueprint | Visual — เจ้าของแทนที่ได้ด้วย Palette องค์กรภายหลัง (ไม่กระทบกฎ §7/§1.3 ที่ไม่ผูกสี) |
| **OQ-UI-2** | **(ก)** Desktop-first + Responsive | ตรงบริบท "ดูรายงาน/ตัดสินใจ" (มักทำบน Desktop) + ยังรองรับมือถือ |
| **OQ-UI-3** | **(ก)** UI ไทย + คงศัพท์ทางการ Partner Center เป็นอังกฤษ | ไม่เลือก (ค) — ไม่เพิ่มขอบเขต i18n ที่สเปคไม่ได้ขอ |
| **OQ-UI-4** | **(ก)** รับ 2 ระดับ (ในหน้าต่าง 30 วัน = เหลือง · ≤7 วัน = แดง) | ค่า 7 วันเป็นข้อเสนอ ปรับได้ |
| **OQ-UI-5** | **(ก)** Light อย่างเดียวใน Blueprint | Dark tokens (§2.3) พร้อมใช้ถ้าเจ้าของต้องการใน Phase 5 |

**OQ-UX-10 (อัปเดต):** เจ้าของคอนเฟิร์มแล้ว (2026-12-24, Item #93 = Done) — "ตามแนะนำได้" = (ข) แสดงเตือนบน UI (BR-ST-03) เพียงพอ · **ไม่ออกแบบ Push Alert Center (ยืนยันแล้ว)** · ทบทวน Push Alert ใน Phase 5 ถ้าเจ้าของเสนอ

**รับเข้า Blueprint:** Wireframe S01–S11 + App Shell + Cross-screen patterns = กรอบ Phase 5 (Endpoint/ฟิลด์ต่อหน้า) · มาตรฐาน UX States (§1.2) + Cross-screen patterns (§14) = Phase 6 (QA) · Unknown (§15) = Phase 5 (ยืนยัน Data Model/API/Auth)

---

*จบเอกสาร Wireframes · Phase 4 — UI Design · ผู้จัดทำ: วาด - ห่านจัง (UI) · 2026-12-24 · Item #94*
