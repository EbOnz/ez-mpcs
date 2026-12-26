# Database ERD · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 5 — Solution Architecture |
| **ผู้จัดทำ** | เข็น - ตุ่นคุง (SolutionArchitect) |
| **วันที่** | 2026-12-24 |
| **Item** | #96 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` (§6 Data Model), `02-requirements/business-rules.md` (BR-ST/CS/DATA, DR-02/03/04), `02-requirements/acceptance-criteria.md` (AC-DATA-*, G-D*), `01-research/dashboard-structure-research.md` (§2), `03-ux/screen-inventory.md` (§2), `04-ui/wireframes.md` (§15) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · **ไม่มี Source Code** (ERD/ตาราง/ฟิลด์ = สเปค ไม่ใช่โค้ด — เขียนเป็นตาราง + แผนภาพ) · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** (§7) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** (§8)
>
> **ข้อจำกัดที่คอนเฟิร์มแล้ว (ใช้ต่อ):** DR-01 = ข้อมูลองค์กรเดียว (ไม่มี Multi-tenant) · DR-02 = 2 สถานะแยกกัน · DR-03 = เก็บทั้ง 6 Pathways · DR-04 = Alias ต้องมี · FR-DATA-07/BR-DATA-05/G-A4 = **ห้ามเก็บ Credentials/Session ใน DB** · OQ-UX-10 = (ข) Display-only (ไม่กระทบ ERD) · **OQ-D4 = เก็บรายหมวด · OQ-D5 = เก็บใน DB · OQ-D6 = Snapshot รายวัน · OQ-R5 = รายสัปดาห์ · OQ-UX-1 = เปิด (เจ้าของ 2026-12-24, Item #98)** — ตาราง `capability_score_breakdown`/`specialization_requirement`/`snapshot` ถูกสร้าง/เขียนจริง (คอนเฟิร์มแล้ว ไม่ใช่ทางเลือก)

---

## 1. ภาพรวม (ERD — ระดับ Entity)

```mermaid
erDiagram
    DESIGNATION ||--o{ SPECIALIZATION_PREREQUISITE : "เป็นเงื่อนไขของ"
    SPECIALIZATION ||--o{ SPECIALIZATION_PREREQUISITE : "มีเงื่อนไข"
    DESIGNATION ||--o{ CAPABILITY_SCORE_BREAKDOWN : "มีคะแนนรายหมวด (คอนเฟิร์มแล้ว — Item #98)"
    SPECIALIZATION ||--o{ SPECIALIZATION_REQUIREMENT : "มีเงื่อนไข (คอนเฟิร์มแล้ว — Item #98)"
    DESIGNATION ||--o{ SNAPSHOT : "ประวัติ (FR-DATA-04)"
    SPECIALIZATION ||--o{ SNAPSHOT : "ประวัติ (FR-DATA-04)"
    RUN ||--o{ SNAPSHOT : "สร้างโดยรอบ (FR-RPA-08)"
    RUN ||--o{ ALERT : "สร้างโดยรอบ (FR-MON)"
    USER }o--|| ROLE : "มีบทบาท (FR-VIEW-05)"
    USER ||--o{ AUDIT_LOG : "กระทำ (SEC-07)"
```

**ตารางทั้งหมด (11 ตาราง):**

| # | ตาราง | หน้าที่ | หลักฐาน |
|---|---|---|---|
| 1 | `designation` | 6 Pathways + สถานะ 2 ฟิลด์ + คะแนน | PRD §6.1, FR-DATA-01/02 |
| 2 | `capability_score_breakdown` | คะแนนรายหมวด (**คอนเฟิร์มแล้ว — OQ-D4 = เก็บรายหมวด**, Item #98) | FR-DATA-03, BR-CS-03/05, OQ-D4 |
| 3 | `specialization` | ~27 รายการ + สถานะ + ความคืบหน้า | PRD §6.1, FR-DATA-02 |
| 4 | `specialization_prerequisite` | ผูก Specialization ↔ Designation (ยืดหยุ่น 1..n) | FR-DATA-02, BR-ST-06/09, FR-DATA-08 |
| 5 | `specialization_requirement` | เงื่อนไข (**คอนเฟิร์มแล้ว — OQ-D5 = เก็บใน DB**, Item #98) | FR-VIEW-04, OQ-D5 |
| 6 | `alias` | ชื่อเก่า-ใหม่ + วันที่เปลี่ยน | FR-DATA-05, DR-04, BR-DATA-02 |
| 7 | `run` | Run Metadata ทุกครั้งที่รัน | FR-RPA-08, BR-RPA-10 |
| 8 | `snapshot` | ประวัติการเปลี่ยนสถานะ (ต่อรอบ) | FR-DATA-04, BR-DATA-03 |
| 9 | `alert` | Alert ค้าง (Session/Failure/Stale/Validation) | FR-MON-01..04, BR-RPA-03 |
| 10 | `user` + `role` | ผู้ใช้ ez-mpcs + บทบาท (ไม่ใช่ Partner Center) | FR-VIEW-01, PRD §3 |
| 11 | `setting` + `audit_log` | ตั้งค่าระบบ (ความถี่/ช่องทาง/สิทธิ์รัน) + Audit การเข้าถึงข้อมูลละเอียดอ่อน | FR-RPA-01, FR-MON-06, SEC-07, BR-ACC-04 |

**สิ่งที่ไม่อยู่ใน DB (โดยเจตนา):**
- **Credentials/Session ของ Partner Center** → Credential Vault (FR-DATA-07, BR-DATA-05, G-A4, AC-DATA-07)
- **Aggregate ระดับ Badge (3 Badges)** → คำนวณจาก `designation` ตอนอ่าน (U-UI-3 — ข้อเสนอ UI: นับจาก Pathway) — ไม่ต้องเก็บเพิ่ม
- **ข้อมูล Multi-tenant/Partner อื่น** → ไม่มี (DR-01/BR-DATA-06/C-7)

---

## 2. ตารางหลัก — Data Model (ตาม PRD §6.1)

### 2.1 `designation` (6 แถว — 1 แถวต่อ Pathway)

| ฟิลด์ | ประเภท | คำอธิบาย | ค่า/ข้อจำกัด | หลักฐาน |
|---|---|---|---|---|
| `pathway_id` (PK) | string | ตัวระบุ Pathway (รูปแบบ: slug vs UUID = Unknown — `api-spec.md` §8 ข้อ 9) | 6 ค่าคงที่: Data & AI (Azure) · Digital & App Innovation (Azure) · Infrastructure (Azure) · Business Applications · Modern Work · Security | PRD §6.1, BR-ST-05, DR-03 |
| `pathway_name` | string | ชื่อ Pathway (อังกฤษทางการ) | — | PRD §6.2 |
| `badge` | string | Badge ภายนอกที่ผูก | 3 ค่า: Cloud & AI Platforms / AI Business Solutions / Security | DR-03, PRD §6.2 |
| `qualification_status` | string | สถานะ Qualification (ฟิลด์ 1) | In progress / Qualified / Enrolled (BR-ST-01) | FR-DATA-01, DR-02, BR-ST-01 |
| `renewal_status` | string | สถานะ Renewal (ฟิลด์ 2 — **แยกกัน ห้ามรวม** — BR-ST-02) | **ค่าจริง Unknown (U-UI-1)** — ต้องยืนยันกับ Dashboard จริง | FR-DATA-01, DR-02, BR-ST-02 |
| `capability_score` | number | คะแนนรวม 0–100 | 0–100 · เกณฑ์ผ่าน ≥70 (BR-CS-01) | FR-DATA-03, BR-CS-01 |
| `anniversary_date` | date | วันครบรอบ | — | PRD §6.1, brief §3.1 |
| `eligibility_window_start` / `eligibility_window_end` | date | หน้าต่างต่ออายุ (Qualification Eligibility Window — 30 วัน) | เตือนเมื่อใกล้ครบ (BR-ST-03; 2 ระดับ: 30 วัน เหลือง / ≤7 วัน แดง — OQ-UI-4=(ก)) | PRD §6.1, BR-ST-03 |
| `last_updated` | datetime | เวลาอัปเดตล่าสุด (รอบสำเร็จล่าสุด) | FR-DATA-06 | FR-DATA-06, SC-5 |
| `last_run_id` (FK → `run`) | string | รอบที่อัปเดตล่าสุดนี้ | — | (ข้อเสนอ — ผูก Freshness) |

**กติกา:**
- **2 สถานะแยกกัน** — ห้ามรวมเป็นฟิลด์เดียว (BR-ST-02/DR-02, AC-DATA-01) · "Not applicable"/ปุ่มปิดไม่ตีความว่าคะแนนไม่ผ่าน (BR-ST-04)
- **เก็บทั้ง 6 Pathways** แม้มี 3 Badges (BR-ST-05/DR-03, AC-RPA-02)
- **เพดาน Benefits** (BR-ST-07: Azure=5/BAp=3/MW=3/Security=3) — เป็นค่าคงที่ของ Solution Area (เก็บใน `setting` หรือคำนวณ — ไม่กระทบ Schema)

### 2.2 `specialization` (~27 แถว — จำนวนจริง U-D1)

| ฟิลด์ | ประเภท | คำอธิบาย | ค่า/ข้อจำกัด | หลักฐาน |
|---|---|---|---|---|
| `spec_id` (PK) | string | ตัวระบุ Specialization (รูปแบบ: Unknown — `api-spec.md` §8) | — | PRD §6.1 |
| `name` | string | ชื่อปัจจุบัน (ตามตารางทางการ) | — | PRD §6.1, Dashboard §2.4 |
| `solution_area` | string | Solution Area | Azure / Business Applications / Modern Work / Security | PRD §6.1, FR-DATA-02 |
| `status` | string | สถานะ | In progress / Qualified / Enrolled ฯลฯ (BR-ST-01) | PRD §6.1, FR-DATA-02 |
| `requirements_progress` | string/number | ความคืบหน้า Requirements (เช่น x/y) | — | PRD §6.1, FR-VIEW-04 |
| `expiry_date` | date | วันหมดอายุ | — | PRD §6.1, FR-VIEW-04 |
| `is_retired` | boolean | ธงรายการที่เลิกใช้แล้ว (เช่น Adoption and Change Management) | ซ่อนค่าเริ่มต้นจาก List + Filter `retired=1` แสดงได้พร้อมป้าย "Retired" (OQ-UX-6=(ข), BR-ST-08) | PRD §6.1, BR-ST-08 |
| `last_updated` | datetime | เวลาอัปเดตล่าสุด | FR-DATA-06 | FR-DATA-06 |
| `last_run_id` (FK → `run`) | string | รอบที่อัปเดตล่าสุดนี้ | — | (ข้อเสนอ — ผูก Freshness) |

### 2.3 `specialization_prerequisite` (Join Table — ผูกยืดหยุ่น)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `spec_id` (FK → `specialization`) | string | Specialization | FR-DATA-02 |
| `designation_id` (FK → `designation`) | string | Designation ที่ต้องเป็นก่อน | FR-DATA-02, BR-ST-06 |
| `logic` | string | เงื่อนไขการผูก: `or` (ต้องเป็นหนึ่งใด) / `and` (ต้องเป็นทุกตัว) | FR-DATA-08, BR-ST-09 |

**เหตุผลที่ Separ Table (ไม่ใช่คอลัมน์ใน `specialization`):**
- **Prerequisite ยืดหยุ่นได้ 1..n** — ตัวอย่าง: "AI and Machine Learning on Microsoft Azure" = Data & AI **หรือ** Digital & App Innovation (2 ตัว) · "Hybrid Cloud Infrastructure" = 3 ตัว · **Agentic Business Solutions (FY27) = 3 Designations** (FR-DATA-08/BR-ST-09, AC-DATA-08)
- **เพิ่ม Specialization ใหม่โดยไม่เปลี่ยน Schema** — เพิ่มแถวใน `specialization` + แถวใน Join ได้เลย (FR-DATA-08, BR-ST-09)
- **BR-ST-06** — Specialization ต้องมี Designation ตรงกันเป็น Prerequisite ก่อนเสมอ (Enroll Designation ก่อน)

### 2.4 `alias` (ชื่อเก่า-ใหม่ — DR-04/FR-DATA-05)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `alias_id` (PK) | string | ตัวระบุ | FR-DATA-05 |
| `old_name` | string | ชื่อเก่า (เช่น "AI and Machine Learning on Microsoft Azure") | DR-04, PRD §6.4 |
| `entity_type` | string | `specialization` / `designation` | (ข้อเสนอ — ยืดหยุ่น) |
| `entity_id` (FK) | string | ชี้ไปยังเอ็นทิตี้ปัจจุบัน | FR-DATA-05 |
| `renamed_date` | date | วันที่เปลี่ยนชื่อ | FR-DATA-05, AC-DATA-05 |
| `note` | string | หมายเหตุ (เช่น "ควบรวมจาก Analytics + Data Warehouse Migration + Business Intelligence") | PRD §6.4 |

**คู่ Alias ที่ต้องรองรับ (PRD §6.4 — G-D3):**
1. AI and Machine Learning on Microsoft Azure → **AI Platform on Microsoft Azure**
2. Analytics on Microsoft Azure = ควบรวมจาก Analytics + Data Warehouse Migration + Business Intelligence
3. Teamwork Deployment → **Secure AI Productivity**
4. Information Protection and Governance → **Data Security**

**การแสดงผล/ค้นหา:**
- **ค้นหาด้วยชื่อเก่าพบรายการ** (FR-VIEW-08, DR-04, BR-RPA-06, AC-RPA-07) — `q` ใน `GET /api/specializations` ค้นหาทั้ง `name` + `alias.old_name`
- **Detail แสดงชื่อปัจจุบัน (+ ชื่อเก่าถ้ามี)** (screen-inventory §1.3)
- **RPA Map ชื่อเก่า-ใหม่ตอนรับข้อมูล** — เก็บทั้งสองชื่อ (FR-RPA-07, BR-RPA-06)

### 2.5 `capability_score_breakdown` (คะแนนรายหมวด — OQ-D4 คอนเฟิร์มแล้ว: เก็บรายหมวด)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `breakdown_id` (PK) | string | ตัวระบุ | FR-DATA-03 |
| `designation_id` (FK → `designation`) | string | Pathway | FR-DATA-03 |
| `category` | string | Performance / Skilling / Customer Success | BR-CS-03, Dashboard §2.2 |
| `score` | number | คะแนนหมวด | BR-CS-02 (**ทุก Metric ต้อง >0** — ถ้า=0 แม้รวม ≥70 ก็ไม่ผ่าน) |
| `subcategory` | string (nullable) | หมวดย่อย (ถ้ามี — U-D5) | Dashboard §2.2, OQ-D4 |
| `run_id` (FK → `run`) | string | รอบที่บันทึก | FR-DATA-04 |

**OQ-D4 = คอนเฟิร์มแล้ว (เจ้าของ 2026-12-24, Item #98): (ก) เก็บรายหมวด** — ตารางนี้**ถูกสร้างและเขียนทุก.Run** (พร้อม `designation.capability_score`) · ตอบ "ทำไมยังไม่ Qualified" ได้ (BR-CS-02/05, AC-DATA-03) · **U-D5 ยังต้องยืนยัน**ว่า Dashboard จริงแสดงรายหมวด (แหล่งข้อมูล Scrape — §8)

### 2.6 `specialization_requirement` (เงื่อนไข — OQ-D5 คอนเฟิร์มแล้ว: เก็บใน DB)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `requirement_id` (PK) | string | ตัวระบุ | FR-VIEW-04 |
| `spec_id` (FK → `specialization`) | string | Specialization | FR-VIEW-04 |
| `type` | string | Certification / Customer References / Audit | PRD §6.7, Dashboard §2.4 [6] |
| `description` | string | เงื่อนไขที่เก็บในแอป (คอนเฟิร์มแล้ว — OQ-D5 = เก็บใน DB) | OQ-D5 (Item #98) |
| `doc_url` | string | ลิงก์เอกสาร Learn (เสริมต่อเงื่อนไข — ไม่ใช่ทางเลือกแทน) | OQ-D5 (Item #98) |
| `is_met` | boolean | ผ่านแล้วหรือยัง (ถ้าเก็บ) | (ข้อเสนอ — ความคืบหน้า) |

**OQ-D5 = คอนเฟิร์มแล้ว (เจ้าของ 2026-12-24, Item #98): (ก) เก็บใน DB** — ตารางนี้**ถูกสร้างและเขียนจริง** (ไม่ใช่แค่ลิงก์ Learn) · `description` = เงื่อนไขที่เก็บในแอป · `doc_url` เสริมลิงก์เอกสาร Learn ต่อเงื่อนไขได้ (ไม่ใช่ทางเลือกแทน) · UX = screen-inventory S05

---

## 3. ตารางปฏิบัติการ — Run / Snapshot / Alert

### 3.1 `run` (Run Metadata — ทุกครั้งที่รัน)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `run_id` (PK) | string | ตัวระบุรอบ | FR-RPA-08 |
| `started_at` / `finished_at` | datetime | เวลาเริ่ม/จบ | FR-RPA-08, BR-RPA-10 |
| `result` | string | สำเร็จ / ล้มเหลว / บางส่วน | FR-MON-05, `api-spec.md` §3.2 |
| `trigger_type` | string | scheduled / manual | OQ-UX-1=(ก) + ค่าเริ่มต้น Operator รันได้ = เปิด (Item #98) |
| `page_version` | string | เวอร์ชันหน้า (บ่งชี้การเปลี่ยนบน Dashboard) | FR-RPA-08, FR-DATA-04 |
| `duration_ms` | number | ระยะเวลา | FR-RPA-08 |
| `error` | text (nullable) | ข้อผิดพลาด (ถ้ามี) | FR-RPA-08, BR-RPA-10 |
| `runbook_url` | string (nullable) | ลิงก์ Runbook (ถ้า Session หมด) | FR-MON-02, OQ-UX-9 |

**กติกา:** บันทึก **ทุกครั้งที่รัน** (สำเร็จหรือล้มเหลว — FR-RPA-08/BR-RPA-10, AC-RPA-08) · ใช้ใน Run Log (S07) + Health (S08) + คำนวณ Stale (FR-MON-03)

### 3.2 `snapshot` (ประวัติการเปลี่ยนสถานะ — FR-DATA-04)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `snapshot_id` (PK) | string | ตัวระบุ | FR-DATA-04 |
| `run_id` (FK → `run`) | string | รอบที่สร้าง Snapshot | FR-DATA-04, BR-DATA-03 |
| `entity_type` | string | designation / specialization | FR-DATA-04 |
| `entity_id` (FK) | string | เอ็นทิตี้ที่เปลี่ยน | FR-DATA-04 |
| `field` | string | ฟิลด์ที่เปลี่ยน (เช่น `qualification_status`) | FR-DATA-04 |
| `old_value` / `new_value` | string | ค่าเดิม → ใหม่ | FR-DATA-04, AC-DATA-04 |
| `captured_at` | datetime | เวลาที่บันทึก | FR-DATA-04 |

**กติกา:**
- **Snapshot เมื่อสถานะเปลี่ยน** ระหว่างรอบ (AC-DATA-04: In progress → Qualified ต้องดูย้อนหลังได้)
- **Retention = OQ-D6 คอนเฟิร์มแล้ว (เจ้าของ 2026-12-24, Item #98): (ก) Snapshot รายวัน** — ตารางนี้**ถูกใช้จริง** · ลบ/เก็บข้อมูลเก่าตามนโยบาย `retention_days` ใน `setting` (§4.2)
- **History View (S06)** อ่านจากตารางนี้ + Filter (`api-spec.md` §3.1)

### 3.3 `alert` (Alert ค้าง — FR-MON-01..04)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `alert_id` (PK) | string | ตัวระบุ | FR-MON-01..04 |
| `type` | string | session / failure / stale / validation | FR-MON-01..04, BR-RPA-03 |
| `severity` | string | (ข้อเสนอ — info/warning/critical) | — |
| `message` | string | ข้อความ (ไทย + ศัพท์ทางการอังกฤษ — OQ-UI-3) | — |
| `run_id` (FK → `run`, nullable) | string | รอบที่สร้าง Alert | FR-MON-01..04 |
| `created_at` | datetime | เวลาที่เกิด | FR-MON-01..04 |
| `acknowledged_by` / `acknowledged_at` | string/datetime (nullable) | ผู้ที่รับทราบ (ถ้ามี) | (ข้อเสนอ — `api-spec.md` §3.2) |
| `runbook_url` | string (nullable) | ลิงก์ Runbook (ถ้า Session หมด) | FR-MON-02, OQ-UX-9 |

**กติกา:** **Display-only** — แสดงใน Alert Banner (K05 — Header ทุกหน้า, Admin/Operator — OQ-UX-4=(ก)) + Health (S08) · **ไม่ออกแบบ Push Alert Center** (OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (ข), Item #93 = Done) · **Viewer ไม่รับ Alert** (PRD §3) · ช่องทางภายนอก (Email/Teams) = FR-MON-06 ยังไม่ยืนยัน (`api-spec.md` §8 ข้อ 6)

---

## 4. ตารางผู้ใช้ + ตั้งค่า + Audit

### 4.1 `user` + `role` (SSO Entra ID — OQ-4 ตอบแล้ว 2026-12-24, Item #98)

> **Auth = SSO Entra ID (OIDC)** — ez-mpcs **ไม่เก็บรหัสผ่าน/TOTP ของผู้ใช้** (SEC-08 ตรงตามตัวอักษร) · ตาราง `user` เก็บเฉพาะ **Claim จาก Entra ID + บทบาทแอป** · **BOUNDARY: การจับคู่ Entra ID → บทบาท (Admin/Operator/Viewer) ยังต้องนิยาม** (Security Group/Claim ใน Entra หรือตาราง mapping — §7 ข้อ 7)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `user_id` (PK) | string | ตัวระบุผู้ใช้ (ภายในแอป) | FR-VIEW-01 |
| `entra_oid` | string | **Object ID (oid) จาก Entra ID** — ตัวระบุผู้ใช้จริงที่ IdP (ไม่ซ้ำ) | OQ-4 (Item #98), `api-spec.md` §2.3 |
| `email` | string | อีเมลจาก Claim (ใช้แสดง/ติดต่อ — ไม่ใช่ช่อง Login) | OQ-4 |
| `display_name` | string | ชื่อจาก Claim (แสดงใน Header) | OQ-4 |
| `role` | string | Admin / Operator / Viewer — **บทบาทแอป** (มาจาก Claim/Group หรือตาราง mapping — §7 ข้อ 7) | PRD §3, FR-VIEW-05, BR-ACC-02 |
| `status` | string | ใช้งาน / ปิดใช้งาน | S10 |
| `created_at` | datetime | เวลาสร้าง (ครั้งแรกที่ Login/Provision) | — |

**กติกา:**
- **ไม่มี Credentials ของ Partner Center ในตารางนี้** (FR-DATA-07/BR-DATA-05/G-A4)
- **ไม่มี Password Hash / TOTP / รหัสผ่านผู้ใช้** — OQ-4 = SSO Entra ID → Credentials ทั้งหมดอยู่ที่คุณ Entra ID (SEC-08 ตรงตามตัวอักษร — ไม่ต้องการตีความเพิ่มเติม) · ~~ถ้า OQ-4 = (ก) ต้องเก็บ Password Hash~~ → **ไม่เลือก (ก)**
- **การจับคู่ Entra ID → บทบาทแอป = BOUNDARY (ต้องนิยาม):** ใช้ **Security Group/Claim ใน Entra ID** (รวมศูนย์ที่ IdP) หรือ **ตาราง mapping ในแอป** → **OQ ใหม่ (§7 ข้อ 7)** — กระทบตารางนี้ + วิธีจัดสิทธิ์ + Least Privilege (BR-ACC-03)
- **Least Privilege** (BR-ACC-03) — บทบาทเท่าที่จำเป็น · **กันปิดบัญชี Admin สุดท้าย** (ข้อเสนอ UX — `user-journey-flow.md` J8) — เมื่อ OQ-4 = SSO การปิดบัญชีอาจจัดการที่ Entra → นิยามกับทีม Implement
- **ไม่มี Invite/สร้างรหัสในแอป** — ผู้ใช้ Provision ผ่าน Entra ID (เพิ่มกลุ่ม/Claim ที่กำหนดบทบาท) · แอปจัดเฉพาะ `role`

### 4.2 `setting` (ค่ากำหนดระบบ)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `key` (PK) | string | ชื่อค่า | — |
| `value` | string | ค่า | — |
| `updated_at` / `updated_by` | datetime/string | เวลา/ผู้แก้ | — |

**ค่าที่ต้องมี (จากสเปค):**
- `scrape_frequency` — ความถี่ Scrape (A-6 — **ค่าเริ่มต้น = รายสัปดาห์, OQ-R5 คอนเฟิร์มแล้ว Item #98**) · FR-RPA-01
- `alert_channels` — ช่องทาง Alert (FR-MON-06 — Email/Teams ยืนยัน Phase 5)
- `operator_can_run` — สลับสิทธิ์ Operator กดรันเอง (OQ-UX-1 — **ค่าเริ่มต้น = เปิด, คอนเฟิร์มแล้ว Item #98**)
- `retention_days` — Retention ของ Snapshot (OQ-D6 = Snapshot รายวัน คอนเฟิร์มแล้ว Item #98 — ค่าตัวเลขกำหนดกับทีม Implement)
- (ทางเลือก) `benefit_caps` — เพดาน Benefits ต่อ Solution Area (BR-ST-07: Azure=5/BAp=3/MW=3/Security=3)

### 4.3 `audit_log` (SEC-07 / BR-ACC-04)

| ฟิลด์ | ประเภท | คำอธิบาย | หลักฐาน |
|---|---|---|---|
| `audit_id` (PK) | string | ตัวระบุ | SEC-07 |
| `actor` | string | ใคร (ผู้ใช้/Process) | SEC-07, BR-ACC-04 |
| `action` | string | ทำอะไร (เข้าถึง Secret / ดูข้อมูลละเอียดอ่อน / แก้ Settings) | SEC-07, BR-ACC-04 |
| `target` | string | เข้าถึงอะไร | SEC-07 |
| `timestamp` | datetime | เมื่อไร | SEC-07 |
| `run_id` (nullable) | string | รอบที่เกี่ยวข้อง (ถ้าเป็นงาน RPA) | FR-RPA-08 |

**ระดับ Audit = OQ-C7 ยังเปิด (ทีม Security):** (ก) เบา (Log การใช้งาน Secret) · (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ) → ออกแบบตารางให้รองรับทั้งสองระดับ (เพิ่มคอลัมน์/ตารางได้)

---

## 5. กติกาการเขียนข้อมูล (Transactional per run — Last-good-data)

| สถานการณ์ | การเขียน DB | หลักฐาน |
|---|---|---|
| รอบสำเร็จ + Validation ผ่าน | เขียน `designation`/`specialization` + `snapshot` (เฉพาะการเปลี่ยน) + `run` (result=success) | FR-DATA-01..06, FR-RPA-08, AC-DATA-04 |
| รอบล้มเหลว / Validation ไม่ผ่าน | **ไม่แตะ** `designation`/`specialization` (คงข้อมูลดีล่าสุด) + `run` (result=failure) + `alert` | FR-RPA-04/06, BR-RPA-04/05, AC-RPA-04/06, G-M3 |
| รันซ้ำ (Retry/Manual) | **Idempotent** — ไม่เกิดข้อมูลซ้ำ/เสีย (เช็ครอบเดิมก่อนเขียน) | REL-02, BR-RPA-11 |
| ระบบใหม่ยังไม่เคยรัน | ตารางว่าง — Viewer เห็น Empty state + Freshness "ยังไม่มีการอัปเดต" (OQ-UX-7=(ก)) | AC §2.3 |

**กลไก:** การเขียนลง `designation`/`specialization` ทำแบบ **Transactional per run** — ถ้ารอบใดไม่ผ่าน Validation/ล้มเหลว → **Rollback ทั้งรอบ** ไม่แตะข้อมูลหลัก (BR-RPA-05/REL-01/G-M3) · `run` + `alert` ยังถูกบันทึก (เพื่อ Run Log/Health)

---

## 6. ความปลอดภัยของข้อมูล (Security Constraints)

| ข้อ | รายละเอียด | หลักฐาน |
|---|---|---|
| **ไม่มี Credentials/Session ใน DB** | Credentials/Session ของ Partner Center → Credential Vault (แยก) | FR-DATA-07, BR-DATA-05, G-A4, AC-DATA-07 |
| **DB Encryption at Rest** | ข้อมูล Partner ต้อง Encryption at Rest + Access Control ระดับบทบาท | SEC-06, R-7 |
| **ไม่มี Multi-tenant** | ข้อมูลองค์กรเดียว (DR-01) — ไม่มีคอลัมน์ `org_id`/`tenant_id` | DR-01, BR-DATA-06, C-7 |
| **ค่าควบคุม (Controlled Vocabulary)** | สถานะ/ค่า = ค่าที่กำหนด (BR-ST-01: In progress/Qualified/Enrolled) — `renewal_status` = **Unknown (U-UI-1)** ต้องยืนยัน | BR-ST-01/02, U-UI-1 |
| **Audit การเข้าถึงข้อมูลละเอียดอ่อน** | `audit_log` (SEC-07/BR-ACC-04) — ระดับตาม OQ-C7 | SEC-07, OQ-C7 |

---

## 7. Open Questions (พร้อมทางเลือก + ข้อดี/เสีย)

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| 1 | ~~**OQ-D4 — เก็บ Capability Score รายหมวด?**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เก็บรายหมวด** — (ก) | ตาราง `capability_score_breakdown` **ถูกสร้าง/เขียนทุก.Run** (คอนเฟิร์มแล้ว ไม่ใช่ทางเลือก) · U-D5 ยังต้องยืนยันแหล่งข้อมูลรายหมวดใน Dashboard จริง | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เก็บรายหมวด** |
| 2 | ~~**OQ-D5 — เก็บ Requirements ใน DB หรือลิงก์?**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เก็บใน DB** — (ก) | ตาราง `specialization_requirement` **ถูกสร้าง/เขียนจริง** (ไม่ใช่แค่ลิงก์ Learn) · `doc_url` เสริมลิงก์เอกสารได้ | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เก็บใน DB** |
| 3 | ~~**OQ-D6 — Retention/ประวัติ**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **Snapshot รายวัน** — (ก) | ตาราง `snapshot` **ถูกใช้จริง** + `setting.retention_days` · ค่าตัวเลขกำหนดกับทีม Implement | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — Snapshot รายวัน** |
| 4 | ~~**OQ-4 — กลไก Auth (กระทบตาราง `user`)**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **SSO Entra ID (OIDC)** — (ข) | **ไม่เก็บ Password Hash/รหัสผ่านผู้ใช้** (ตาราง `user` เก็บเฉพาะ Claim จาก Entra + บทบาท) · SEC-08 ตรงตามตัวอักษร | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — SSO Entra ID (OIDC)** |
| 5 | **รูปแบบ `pathway_id`/`spec_id`** | (ก) Slug (อ่านง่าย/Deep-link สวย) · (ข) UUID (ไม่เปลี่ยนเมื่อชื่อเปลี่ยน — ปลอดภัยกว่าเมื่อมี Alias) | (ก) ตรงกับชื่อ Pathway คงที่ · (ข) ยืดหยุ่นกว่าเมื่อชื่อเปลี่ยน (DR-04) | ทีม Implement (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement** |
| 6 | ~~**OQ-R5 — ความถี่ Scrape ค่าเริ่มต้น**~~ (กระทบ `setting.scrape_frequency` + เกณฑ์ Stale) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **รายสัปดาห์** — (ข) | `setting.scrape_frequency` ค่าเริ่มต้น = รายสัปดาห์ · เกณฑ์ Stale คำนวณจากความถี่ที่กำหนด (รายสัปดาห์) | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — รายสัปดาห์** |
| 7 | **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer)** (OQ ใหม่ — จาก OQ-4 = SSO · BOUNDARY ของตาราง `user`) | (ก) Security Group/Claim ใน Entra ID (รวมศูนย์ที่ IdP — `user.role` อ่านจาก Claim) · (ข) ตาราง mapping ในแอป (แยกตาราง `role_mapping` — คุมใน ez-mpcs) | (ก) รวมศูนย์ที่ Entra + Onboard ผ่านกลุ่ม · (ข) ยืดหยุ่น+ไม่ขึ้นกับ Entra แต่ต้องดูแลในแอป · **กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์ + Least Privilege (BR-ACC-03)** | **ทีม Implement/IT** (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement/IT** |

---

## 8. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ | กระทบ |
|---|---|---|---|
| U-D1 | จำนวน/ชื่อ Specializations จริง (~27 — ตารางทางการ 27 แถว รวม 1 Retired + FY27: Agentic Business Solutions) | Login บัญชีจริง (Spike/IT) | `specialization` (แถว), G-D2 |
| U-D5 | Capability Score แสดงรายหมวดใน Dashboard จริงไหม (แหล่งข้อมูล — OQ-D4 คอนเฟิร์มแล้วว่าจะเก็บรายหมวด) + ความถี่อัปเดต | บัญชีจริง | `capability_score_breakdown` (ต้องยืนยัน Scrape ได้รายหมวดจริง) |
| U-UI-1 | ค่า `renewal_status` จริง (สเปคระบุเพียง "สถานะการต่ออายุ") | ยืนยันกับ Dashboard จริง | `designation.renewal_status` (ค่าควบคุม) |
| U-UI-2 | เนื้อหาแท็บ "Requirements" ของ Designation (Data Model ไม่มีฟิลด์ระดับ Designation) | ยืนยัน Phase 5 | S03 (`?tab=requirements`) — ต้องเพิ่มฟิลด์/ตารางถ้ามี |
| U-UI-3 | Aggregate ระดับ Badge (3 Badge Cards) | คำนวณจาก Pathway (ข้อเสนอ UI) | S02 — ไม่ต้องเก็บเพิ่ม |
| U-D8 | Locale ของ Dashboard (Scrape ภาษาไหน) | เทียบ 2 Locale | ค่าที่เก็บ (ชื่อ/สถานะ) |
| — | DB Platform (PostgreSQL/SQL Server/อื่น) | ขึ้นกับ OQ-C1 + ทีม IT | Implementation |
| — | **เงื่อนไข App Registration/Permissions ใน Entra ID** (Client ID/Secret, Redirect URI/Callback, Scope) — Single Tenant (คอนเฟิร์มแล้ว) | ทีม IT/Entra จัดเตรียม | `user` (§4.1), `api-spec.md` §2.2 |
| — | **การจับคู่ Entra ID → บทบาทแอป** (Security Group/Claim vs ตาราง mapping) | ทีม Implement/IT นิยาม (§7 ข้อ 7) | `user.role` (§4.1) |

---

## 9. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว — **ผ่าน** · 11 ตารางครอบคลุม Data Model (PRD §6) + ข้อจำกัด DR-01..04 · ไม่มี Credentials ใน DB (FR-DATA-07/G-A4) · Transactional per-run (Last-good-data — BR-RPA-05/G-M3) · ไม่มี Multi-tenant (DR-01) · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead รับ:**
- รับ ERD 11 ตารางเป็นฐาน Blueprint
- **ตาราง D4/D5/D6 ออกแบบให้เพิ่ม/ถอดได้** (`capability_score_breakdown` · `specialization_requirement` · `setting.retention_days`) — วิธีที่ถูกต้องระหว่างรอการตัดสินใจเจ้าของ (Schema ไม่เปลี่ยนตาม OQ)
- รับตาราง `alias` (DR-04 — ค้นหาชื่อเก่าพบ) + Join Table `specialization_prerequisite` (ยืดหยุ่น 1..n — FR-DATA-08/BR-ST-09)
- รับ OQ Routing ใน §7 (เจ้าของ: D4/D5/D6/OQ-4/R5 · ทีม Implement: slug vs UUID)

**รับเข้า Blueprint:** Schema = Phase 6 (QA — AC-DATA-*, G-D*) · OQ-D4/D5/D6 = รอการตัดสินใจเจ้าของ (ตารางพร้อมทั้งสองทาง)

> **อัปเดต (2026-12-24 — เจ้าของตอบแล้ว, Item #98):** OQ-D4 = **เก็บรายหมวด** · OQ-D5 = **เก็บใน DB** · OQ-D6 = **Snapshot รายวัน** · OQ-R5 = **รายสัปดาห์** · OQ-UX-1 = **เปิด** — ตาราง `capability_score_breakdown`/`specialization_requirement`/`snapshot` **ถูกสร้าง/เขียนจริง (คอนเฟิร์มแล้ว ไม่ใช่ทางเลือก)** — ดู §2.5/§2.6/§3.2/§4.2 + §7 (OQ ปิดแล้ว)

---

*จบเอกสาร Database ERD · Phase 5 — Solution Architecture · ผู้จัดทำ: เข็น - ตุ่นคุง (SolutionArchitect) · 2026-12-24 · Item #96*