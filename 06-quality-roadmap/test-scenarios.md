# Test Scenarios · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 6 — Quality & Roadmap (Deliverable ของ Blueprint Package) |
| **ผู้จัดทำ** | ถ่านจัง - ทดสอบ (QA) |
| **วันที่** | 2026-12-24 |
| **Item** | #99 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/acceptance-criteria.md` (AC-VIEW/AC-MON/AC-RPA/AC-DATA/AC-SEC + Gates G-S/G-D/G-A/G-M), `02-requirements/business-rules.md` (BR-ST/CS/RPA/ACC/SEC/DATA, DR-01..05), `02-requirements/prd.md` (§3 บทบาท, §4 FR-*, §6 Data Model), `02-requirements/brd.md` (§6 C-1..C7, §8 R-1..R8, §9 OQ), `05-architecture/system-architecture.md` (Pipeline 5 ขั้น), `05-architecture/security-requirements.md` (BR-SEC controls), `05-architecture/database-erd.md` (11 ตาราง + §5), `05-architecture/api-spec.md` (Endpoint + §4 RBAC), `03-ux/screen-inventory.md` (§1.3 มาตรฐานสถานะ/คะแนน, §2 S01–S11, §3 K01–K07), `04-ui/design-system.md` (§7 มาตรฐานบังคับ) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** (ขั้นตอน = ข้อความ ไม่ใช่โค้ด/สคริปต์) · ทุก Scenario มี **Precondition · ขั้นตอน (ข้อความ) · Expected Result · อ้างอิง (AC/FR/BR/DR)** · จุดที่ไม่ชัด → **Open Questions** (§11) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **การตัดสินใจที่คอนเฟิร์มแล้ว (ใช้ต่อ — ไม่เปิดซ้ำ):** DR-01 = ข้อมูลองค์กรเดียว (ไม่มี Multi-tenant) · DR-02 = 2 สถานะแยกกัน · DR-03 = เก็บทั้ง 6 Pathways · DR-04 = Alias ต้องมี · DR-05 = RPA route · OQ-UX-10 = (ข) Display-only (ไม่ออกแบบ Push Alert Center) · OQ-UI-1..5 = ทุกข้อ (ก) · OQ-UX-1..8 = Lead ตัดสินแล้ว · **OQ-4/OQ-UX-3 = SSO Entra ID (OIDC)** (เจ้าของ 2026-12-24, Item #98) · **OQ-R5 = รายสัปดาห์ · OQ-D4 = เก็บรายหมวด · OQ-D5 = Requirements ใน DB · OQ-D6 = Snapshot รายวัน · OQ-UX-1 = Operator รันได้ (เปิด)** (เจ้าของ 2026-12-24, Item #98)
>
> **FR-MON-06 (ช่องทาง Alert ภายนอก) = รอเจ้าของ (เจ้าของ+IT)** — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6, `prd.md`)

---

## 1. วิธีอ่าน

### 1.1 โครงสร้าง Scenario

แต่ละ Scenario มี:

- **ID + ชื่อ** — รหัสเฉพาะ (ดู §1.2)
- **หมวด/ระดับ** — ประเภทการทดสอบ (Integration / E2E / Security / Manual / PoC)
- **สถานะ** — ✅ รันได้ทันที · 🔬 รอ Spike · 🟡 รอการตัดสินใจเจ้าของ · 🔒 รอ IT/Security (ดู `test-strategy.md` §7)
- **Precondition** — เงื่อนไขก่อนเริ่ม
- **ขั้นตอน** — ข้อความ (ไม่ใช่โค้ด)
- **Expected Result** — ผลที่คาดหวัง (วัดได้)
- **อ้างอิง** — AC / FR / BR / DR / C / R / SC

### 1.2 สคีมา ID

| คำนำหน้า | กลุ่ม | จำนวน |
|---|---|---|
| **TS-RPA-F** | RPA Failure Scenarios (สำคัญ — ตาม Handoff) | 8 |
| **TS-RPA** | RPA Normal Operation | 9 |
| **TS-DATA** | Data Scenarios | 17 |
| **TS-VIEW** | Viewer Scenarios (ต่อ AC-VIEW-01..08) | 12 |
| **TS-MON** | Monitoring Scenarios (ต่อ AC-MON-01..06) | 7 |
| **TS-SEC** | Security Scenarios (ต่อ AC-SEC-01..06 + G-A) | 13 |
| **TS-UI** | UI/UX Scenarios (มาตรฐาน §1.3/§7) | 12 |
| **TS-X** | Cross-cutting | 6 |

**รวม 84 Scenarios**

### 1.3 สถานะ (Runnable Now vs Waiting)

| สัญลักษณ์ | ความหมาย |
|---|---|
| ✅ **รันได้ทันที** | ไม่ต้องรอการตัดสินใจ/Spike — รันได้เมื่อมี Source Code + Seed data |
| 🔬 **รอ Spike** | ต้องรอผล Spike S1–S4 + บัญชีทดสอบจริง (IT) ก่อน |
| 🟡 **รอการตัดสินใจเจ้าของ** | ต้องรอ OQ ที่ส่งเจ้าของแล้ว (Item #98 = Needs you) — Scenario รองรับทั้งสองทางเลือก |
| 🔒 **รอ IT/Security** | ต้องรอการยืนยันจาก IT/Security (บัญชี, MFA, Audit level, Runbook) |

---

## 2. RPA Failure Scenarios (TS-RPA-F01..F08) — สำคัญ

> **ตาม Handoff:** Session หมดอายุกลางทาง · Bot Detection/Rate Limit · DOM เปลี่ยน (Selector พัง) · Validation ไม่ผ่าน (ข้อมูลเสีย → ไม่ทับ last-good) · Retry/Backoff · Idempotent (รันซ้ำไม่สร้างซ้ำ) · Partial scrape · Network timeout
>
> These are the **P0 risks** (R-1/R-2/R-4/R-5 — `test-strategy.md` §6) — RPA เป็นส่วนเปราะบางที่สุดของระบบ (C-2: Dashboard ไม่ทางการ)

### TS-RPA-F01 — Session หมดอายุกลางทางรัน

- **หมวด/ระดับ:** RPA Failure · Integration + E2E
- **สถานะ:** 🔬 รอ Spike S1 (อายุ Session จริง — U-R2/C1) · กลไกตรวจจับรันได้ทันทีเมื่อมี Source Code
- **Precondition:** RPA Worker กำลังรันด้วย Session ที่บันทึกแล้ว (Persistent Profile / `storageState`) · มีข้อมูลดีล่าสุด (last-good-data) ใน DB · Session หมดอายุระหว่างรัน (หรือตรวจพบตอนเริ่ม)
- **ขั้นตอน:**
  1. จำลอง/รอให้ Session หมดอายุระหว่างที่ RPA กำลัง Scrape (หรือตรวจพบตอนเริ่มรัน)
  2. RPA พยายามใช้ Session → ตรวจพบว่าหมดอายุ
  3. RPA **ไม่ลอง Login ใหม่เอง** (ไม่ Automate การ Login — C-1/BR-SEC-02)
  4. RPA หยุดรันอย่างปลอดภัย · **ไม่ทับข้อมูลดีล่าสุด** (BR-RPA-05)
  5. RPA สร้าง Alert ประเภท `session` + ลิงก์ Runbook (FR-MON-02, OQ-UX-9 = สมมติฐาน Wiki)
  6. Run Metadata ถูกบันทึก (result = ล้มเหลว, error = session expired)
  7. Operator receives Alert + ทำตาม Runbook Re-auth (Login+MFA ใหม่ 1 ครั้งด้วยคน) → Session ใหม่ถูกบันทึก
- **Expected Result:**
  - Alert ประเภท `session` ถูกสร้าง + แสดงใน Alert Banner (Admin/Operator) + Health (S08)
  - last-good-data คงอยู่ (ไม่ถูกทับ) — Viewer ยังเห็นข้อมูล
  - Run Log บันทึกผลล้มเหลว + เหตุการณ์
  - ไม่มี MFA prompt / Credentials ถูกส่งในรอบนั้น (BR-SEC-02)
  - หลัง Re-auth → รอบถัดไปรันสำเร็จด้วย Session ใหม่
- **อ้างอิง:** AC-RPA-05, FR-RPA-05, BR-RPA-02, FR-MON-02, R-2, G-M1, `system-architecture.md` §2.3

### TS-RPA-F02 — Bot Detection / Rate Limit

- **หมวด/ระดับ:** RPA Failure · PoC (Spike S4)
- **สถานะ:** 🔬 รอ Spike S4 (G-S4 — U-C2/U-D7)
- **Precondition:** RPA Worker รันตามตาราง · Microsoft Entra + Dashboard มี Bot Detection/Rate Limit ที่อาจตรวจพบ
- **ขั้นตอน:**
  1. รัน RPA ด้วย User-Agent / ความถี่ / รูปแบบการเข้าถึงต่าง ๆ (ตามแผน Spike S4)
  2. สังเกตว่าถูกบล็อกไหม (HTTP 403/429, CAPTCHA, บัญชีถูกล็อก)
  3. ถ้าถูกบล็อก → ตรวจว่า RPA ตรวจจับได้ + สร้าง Alert + ไม่ลองซ้ำแบบไม่หยุด (ไม่เพิ่มความเสี่ยง)
  4. บันทึกขอบเขตที่ถูกล็อก (ความถี่สูงสุดที่ปลอดภัย, User-Agent ที่ใช้ได้)
  5. ตรวจว่าบัญชี Dedicated ไม่ถูกล็อกถาวร (R-1/R-4)
- **Expected Result:**
  - ไม่ถูกบล็อก **หรือ** ทราบขอบเขตที่ถูกล็อกอย่างชัดเจน (เกณฑ์ผ่าน G-S4)
  - ถ้าถูกบล็อก → RPA ตรวจจับ + Alert + หยุดอย่างปลอดภัย (ไม่ทับข้อมูล, ไม่ลองซ้ำจนบัญชีถูกล็อก)
  - บันทึกผลเป็นหลักฐานก่อนตัดสินใจ Implement (A-2) + ยืนยันความเสี่ยง R-4 (OQ-C6)
- **อ้างอิง:** G-S4, R-1, R-4, U-C2/U-D7/U-C3, OQ-C6, `brd.md` §8

### TS-RPA-F03 — DOM เปลี่ยน (Selector พัง)

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที (จำลอง DOM เปลี่ยน) · 🔬 โครงสร้าง DOM จริงรอ Spike S2 (U-D3)
- **Precondition:** RPA Worker ใช้ Selector/Config แยกจากตรรกะ (MAINT-01) · Dashboard เปลี่ยนโครงสร้างหน้า (Selector พัง หรือ `page_version` เปลี่ยน)
- **ขั้นตอน:**
  1. จำลอง Dashboard เปลี่ยนโครงสร้าง (เช่น เปลี่ยนชื่อ CSS class / โครงสร้างตาราง / `page_version` เปลี่ยน)
  2. RPA Scrape → ได้ข้อมูลไม่ตรงที่คาด (ฟิลด์ขาด / รูปแบบเปลี่ยน) หรือ Selector พัง
  3. Schema Validation ทำงาน (ขั้น 3 ของ Pipeline) → ตรวจไม่ผ่าน
  4. RPA **ไม่เก็บข้อมูลนั้นลง DB** (BR-RPA-04) + คงข้อมูลดีล่าสุด
  5. RPA สร้าง Alert (ประเภท `validation` หรือ `failure`) + บันทึก `page_version` ที่เปลี่ยนใน Run Metadata
  6. ทีมดูแลดู Trace Viewer/Video (MAINT-02) → แก้ Selector ที่ Config (ไม่ต้องแก้โค้ด — MAINT-01)
- **Expected Result:**
  - Schema Validation จับการเปลี่ยนโครงสร้างได้ (MAINT-03)
  - ข้อมูลเสียไม่ถูกเก็บลง DB · last-good-data คงอยู่
  - Alert ถูกสร้าง + Run Log บันทึก `page_version` ที่เปลี่ยน
  - แก้ไขได้โดยแก้ที่ Config (ไม่แตะโค้ดหลัก)
- **อ้างอิง:** AC-RPA-04, FR-RPA-04, BR-RPA-04, FR-MON-01/04, R-5, MAINT-01/02/03, G-M1, `system-architecture.md` §2.2

### TS-RPA-F04 — Validation ไม่ผ่าน (ข้อมูลเสีย → ไม่ทับ last-good)

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไก Transactional per-run นิยามใน `database-erd.md` §5 แล้ว)
- **Precondition:** มีข้อมูลดีล่าสุด (last-good-data) ใน `designation`/`specialization` · RPA รับข้อมูลที่ไม่ผ่าน Schema Validation (ฟิลด์ขาด / คะแนนนอกช่วง 0–100 / สถานะไม่น่าอยู่ในค่าที่กำหนด BR-ST-01)
- **ขั้นตอน:**
  1. ป้อนข้อมูลเสีย (เช่น คะแนน = 150, สถานะ = "Unknown Status", ฟิลด์บังคับขาด)
  2. Schema Validation ตรวจไม่ผ่าน (ขั้น 3 ของ Pipeline)
  3. RPA **ไม่เก็บข้อมูลนั้น** — การเขียนลง DB เป็นแบบ Transactional per-run → Rollback ทั้งรอบ ไม่แตะ `designation`/`specialization`
  4. RPA สร้าง Alert ประเภท `validation` (FR-MON-04)
  5. Run Metadata ถูกบันทึก (result = ล้มเหลว/บางส่วน, error = validation failed)
  6. Viewer ยังเห็นข้อมูลดีล่าสุด + Freshness บอกสถานะ
- **Expected Result:**
  - ตาราง `designation`/`specialization` **ไม่ถูกแตะเลย** (ข้อมูลดีล่าสุดคงอยู่)
  - `run` + `alert` ยังถูกบันทึก (เพื่อ Run Log/Health)
  - Alert ประเภท `validation` ถูกสร้าง + แสดงใน Banner
  - G-M3 ผ่าน: RPA ล้มเหลว → ข้อมูลดีล่าสุดยังอยู่ + Viewer ยังเห็นข้อมูล
- **อ้างอิง:** AC-RPA-04, AC-RPA-06, FR-RPA-04/06, BR-RPA-04/05, REL-01, G-M3, `database-erd.md` §5

### TS-RPA-F05 — Retry พร้อม Backoff

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA ล้มเหลวเพราะข้อผิดพลาดชั่วคราว (เช่น Network ชั่วคราว, หน้าโหลดไม่เสร็จ) · Retry + Backoff ถูกกำหนดค่าไว้ (BR-RPA-11, REL-02)
- **ขั้นตอน:**
  1. จำลองข้อผิดพลาดชั่วคราวระหว่าง Scrape
  2. RPA ลองใหม่ (Retry) พร้อมระยะห่างเพิ่มขึ้น (Backoff) ตามที่กำหนด
  3. ถ้า Retry สำเร็จ → เก็บข้อมูลตามปกติ + Run Metadata (result = สำเร็จ)
  4. ถ้า Retry หมดแล้ว (ยังล้มเหลว) → สร้าง Alert (ประเภท `failure`) + คงข้อมูลดีล่าสุด
  5. ตรวจว่า Retry ไม่เกิดวนซ้ำไม่หยุด (มีจำกัดจำนวนครั้ง/ระยะเวลารวม)
- **Expected Result:**
  - Retry + Backoff ทำงานตามที่กำหนด (ไม่ลองซ้ำไม่หยุด)
  - Retry สำเร็จ → ข้อมูลถูกเก็บ · Retry หมด → Alert + last-good คงอยู่
  - Run Metadata บันทึกจำนวน Retry + ผลลัพธ์สุดท้าย
- **อ้างอิง:** FR-RPA-06, BR-RPA-11, REL-02, G-M3

### TS-RPA-F06 — Idempotent (รันซ้ำไม่สร้างซ้ำ)

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA รันสำเร็จ 1 รอบแล้ว (มีข้อมูลใน `designation`/`specialization`) · จะรันซ้ำ (Retry หรือ Manual Run) ด้วยข้อมูลเดิม
- **ขั้นตอน:**
  1. บันทึกข้อมูลรอบที่ 1 (สำเร็จ)
  2. รันซ้ำ (Retry/Manual) ด้วยข้อมูลเดิม
  3. ตรวจว่า **ไม่เกิดแถวซ้ำ** ใน `designation`/`specialization` (เช็ครอบเดิมก่อนเขียน)
  4. ตรวจว่า `snapshot` ถูกบันทึกเฉพาะเมื่อสถานะเปลี่ยน (ไม่ใช่ทุกครั้งที่รัน)
  5. Run Metadata บันทึกทั้งสองรอบ (รอบเดิม + รอบซ้ำ)
- **Expected Result:**
  - ไม่มีแถวซ้ำในตารางข้อมูลหลัก (Idempotent — BR-RPA-11/REL-02)
  - Snapshot บันทึกเฉพาะการเปลี่ยนแปลง
  - Run Log แสดงทั้งสองรอบ (ไม่ทับกัน)
  - รันซ้ำแล้วแก้แล้วรันใหม่ → ได้ผลลัพธ์ถูกต้อง
- **อ้างอิง:** BR-RPA-11, REL-02, `database-erd.md` §5

### TS-RPA-F07 — Partial Scrape (เก็บบางส่วน)

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA ดึงข้อมูลได้บางส่วนเท่านั้น (เช่น Some Pathways สำเร็จ, บางส่วนล้มเหลว / Some Specializations ได้, บางส่วนไม่ได้)
- **ขั้นตอน:**
  1. จำลองการ Scrape ได้บางส่วน (เช่น 6 Pathways ได้ 4, 2 ล้มเหลว)
  2. RPA ตรวจว่าข้อมูลส่วนไหนสมบูรณ์/ผ่าน Validation
  3. เก็บเฉพาะส่วนที่สมบูรณ์+ผ่าน → ส่วนที่ไม่สมบูรณ์ **ไม่ทับ** last-good ของเอ็นทิตี้ นั้น ๆ
  4. Run Metadata บันทึกผล = `partial` (สำเร็จบางส่วน)
  5. สร้าง Alert ถ้าจำเป็น (ข้อมูลไม่ครบ)
  6. Viewer เห็นข้อมูลส่วนที่อัปเดต + ส่วนที่ยังเป็นข้อมูลดีล่าสุด
- **Expected Result:**
  - Run result = `partial` (มีใน `api-spec.md` §3.2)
  - เอ็นทิตี้ที่สำเร็จ → อัปเดต · เอ็นทิตี้ที่ไม่สำเร็จ → คง last-good
  - ไม่เกิดข้อมูลเสีย/ไม่สมบูรณ์ใน DB
  - G-M3: ข้อมูลดีล่าสุดยังอยู่
- **อ้างอิง:** FR-RPA-06, BR-RPA-05, `database-erd.md` §3.1 (result: partial), G-M3

### TS-RPA-F08 — Network Timeout

- **หมวด/ระดับ:** RPA Failure · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** เครือข่ายหยุดทำงาน/ช้าระหว่าง Scrape (Timeout) · RPA Worker ต้องเข้า Partner Center ได้ (IP คงที่ — R-1)
- **ขั้นตอน:**
  1. จำลอง Network Timeout ระหว่าง Scrape (เช่น หน้าโหลดไม่เสร็จภายในเวลา)
  2. RPA จัดการอย่างปลอดภัย — ลองใหม่ (Retry/Backoff — TS-RPA-F05) หรือล้มเหลวอย่างสุภาพ
  3. **ไม่เก็บข้อมูลส่วนที่โหลดไม่ครบ** (ไม่ทับ last-good)
  4. Run Metadata บันทึกข้อผิดพลาด (timeout)
  5. สร้าง Alert ถ้าล้มเหลวถาวร
- **Expected Result:**
  - ไม่มีข้อมูลเสีย/ไม่สมบูรณ์ใน DB
  - Run Log บันทึกข้อผิดพลาด (timeout)
  - last-good คงอยู่ · Viewer ยังเห็นข้อมูล
  - Retry ทำงานก่อนล้มเหลวถาวร
- **อ้างอิง:** FR-RPA-06, BR-RPA-05, REL-01/02, R-1

---

## 3. RPA Normal Operation Scenarios (TS-RPA-01..09)

### TS-RPA-01 — Session Reuse (ไม่ Login ใหม่ทุกครั้งที่รัน)

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** 🔬 รอ Spike S1 (อายุ Session จริง) + บัญชีทดสอบจริง (IT — OQ-C2)
- **Precondition:** Login + MFA สำเร็จ 1 ครั้งด้วยคน (Operator, Headed) → บันทึก Session (Persistent Profile / `storageState`) · RPA จะรันตามตาราง
- **ขั้นตอน:**
  1. รัน RPA ตามตาราง (หลายรอบ)
  2. ตรวจว่า **ไม่มีการ Login ใหม่** ในรอบนั้น (ไม่มีการส่ง Credentials / MFA prompt)
  3. ใช้ Session เดิมเปิดหน้า Membership → Solutions Partner / Specializations
  4. ตรวจว่าข้อมูลถูกดึงได้ครบ
- **Expected Result:**
  - ไม่มี MFA prompt / Credentials ถูกส่งในรอบนั้น (AC-SEC-02)
  - Session เดิมถูกใช้ซ้ำ (BR-RPA-01/BR-SEC-02)
  - ข้อมูลถูกดึงได้ครบ
- **อ้างอิง:** AC-RPA-01, FR-RPA-01, BR-RPA-01, BR-SEC-02, C-1, G-S1

### TS-RPA-02 — เก็บครบทั้ง 6 Designation Pathways

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** 🔬 รอข้อมูลจริงจาก Dashboard (Spike S2 + บัญชีจริง — U-D1)
- **Precondition:** RPA รันสำเร็จ · Dashboard มี 6 Pathways (Data & AI, Digital & App Innovation, Infrastructure, Business Applications, Modern Work, Security)
- **ขั้นตอน:**
  1. RPA Scrape หน้า Solutions Partner
  2. ตรวจข้อมูลที่เก็บ: ครบทั้ง 6 Pathways พร้อม Qualification Status, Renewal Status, Capability Score, Anniversary, Eligibility Window
  3. เทียบกับ Dashboard จริง (บัญชีจริง)
- **Expected Result:**
  - `designation` มี 6 แถว (1 แถวต่อ Pathway) — ครบทั้ง 6 (DR-03, ไม่เก็บแค่ 3 Badges)
  - ฟิลด์ครบ: Qualification Status, Renewal Status (แยกกัน), Capability Score, Anniversary, Eligibility Window
  - เทียบกับ Dashboard จริง — ไม่มีฟิลด์ขาด/ผิด (G-D1)
- **อ้างอิง:** AC-RPA-02, FR-RPA-02, BR-ST-01/02/05, DR-03, G-D1

### TS-RPA-03 — เก็บ Specializations ครบ (สถานะ + ความคืบหน้า + Requirements + หมดอายุ + Prerequisite)

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** 🔬 รอข้อมูลจริง (U-D1 — จำนวน/ชื่อจริงต้องยืนยันกับ Dashboard)
- **Precondition:** RPA รันสำเร็จ · Dashboard มี Specializations (~27 — U-D1)
- **ขั้นตอน:**
  1. RPA Scrape หน้า Specializations
  2. ตรวจข้อมูลที่เก็บ: สถานะ + ความคืบหน้า Requirements + Requirements + วันหมดอายุ + การผูก Prerequisite Designation
  3. เทียบจำนวน/ชื่อกับตารางทางการ 27 รายการ (PRD §6.3 — ยืนยัน U-D1)
- **Expected Result:**
  - `specialization` มีข้อมูลครบต่อรายการ (สถานะ, ความคืบหน้า, Requirements, หมดอายุ, Prerequisite)
  - จำนวน/ชื่อตรงกับตารางทางการ (27 แถว รวม 1 Retired + FY27) หรือมีเหตุผลที่ต่าง (U-D1 ยืนยันแล้ว — G-D2)
  - การผูก Prerequisite ครบ (BR-ST-06)
- **อ้างอิง:** AC-RPA-03, FR-RPA-03, BR-ST-06, G-D2, U-D1

### TS-RPA-04 — Alias Mapping ตอนรับข้อมูล (เก็บทั้งสองชื่อ)

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** ✅ รันได้ทันที (โครงสร้าง Alias นิยามใน ERD §2.4 แล้ว)
- **Precondition:** Dashboard แสดงชื่อเก่า (เช่น "AI and Machine Learning on Microsoft Azure") · มีตาราง `alias` ใน Data Model (DR-04)
- **ขั้นตอน:**
  1. RPA รับข้อมูลที่แสดงชื่อเก่า
  2. Map เป็นชื่อใหม่ ("AI Platform on Microsoft Azure")
  3. เก็บทั้งสองชื่อในตาราง `alias` (ชื่อปัจจุบัน + ชื่อเก่า + วันที่เปลี่ยนชื่อ)
  4. ตรวจว่า 4 คู่ Alias ถูก Map ครบ (PRD §6.4)
- **Expected Result:**
  - ชื่อเก่าถูก Map เป็นชื่อใหม่ + เก็บทั้งสองชื่อ (FR-RPA-07, BR-RPA-06)
  - ตาราง `alias` มี 4 คู่ครบ (G-D3): AI and ML→AI Platform · Analytics merger · Teamwork Deployment→Secure AI Productivity · Information Protection and Governance→Data Security
  - ค้นหาด้วยชื่อเก่าพบรายการ (FR-VIEW-08)
- **อ้างอิง:** AC-RPA-07, FR-RPA-07, BR-RPA-06, DR-04, BR-DATA-02, G-D3

### TS-RPA-05 — Run Metadata ครบทุกครั้งที่รัน

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA รันจบ (สำเร็จหรือล้มเหลว)
- **ขั้นตอน:**
  1. รัน RPA (สำเร็จ + ล้มเหลว)
  2. ตรวจ Run Metadata: เวลาเริ่ม/จบ, ผลลัพธ์, เวอร์ชันหน้า, ระยะเวลา, ข้อผิดพลาด (ถ้ามี)
  3. ตรวจว่าบันทึก **ทุกครั้งที่รัน** (ไม่ข้ามรอบล้มเหลว)
- **Expected Result:**
  - `run` มีฟิลด์ครบ: started_at, finished_at, result, page_version, duration_ms, error (ถ้ามี)
  - บันทึกรอบล้มเหลวด้วย (ไม่ข้าม)
  - ใช้ใน Run Log (S07) + Health (S08) + คำนวณ Stale (FR-MON-03)
- **อ้างอิง:** AC-RPA-08, FR-RPA-08, BR-RPA-10, `database-erd.md` §3.1

### TS-RPA-06 — อ่านอย่างเดียว (ไม่เขียนกลับ)

- **หมวด/ระดับ:** RPA · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (Code/Config Review + Network Inspection)
- **Precondition:** RPA Worker รัน Scrape
- **ขั้นตอน:**
  1. Random API Probe / Code Review: ตรวจว่าไม่มีการเรียก Endpoint ที่เขียนข้อมูลกลับ (write-back) ไปยัง Partner Center
  2. Network Inspection: ดูว่ามีการส่งคำขอที่เปลี่ยนข้อมูล (POST/PUT/PATCH/DELETE) ไปยัง Partner Center ไหม
  3. ตรวจว่ามีการอ่านอย่างเดียว (GET/Scrape)
- **Expected Result:**
  - ไม่มีการเขียนกลับ (write-back) ไปยัง Partner Center (C-5, BR-RPA-09)
  - RPA อ่านอย่างเดียว
- **อ้างอิง:** AC-RPA-09, FR-RPA-09, BR-RPA-09, C-5

### TS-RPA-07 — แนวทาง Scrape ตาม Spike S2 (A-4)

- **หมวด/ระดับ:** RPA · PoC
- **สถานะ:** 🔬 รอ Spike S2 (G-S2 — U-D2/U-D3)
- **Precondition:** Spike S2 แสดง Endpoint จริง (DevTools → Network)
- **ขั้นตอน:**
  1. Spike S2: เปิด DevTools ดูว่าหน้า Specializations โหลดข้อมูลผ่าน Endpoint ไหน (v3/api หรือ DOM)
  2. ตัดสินแนวทาง Scrape (DOM vs Network Interception vs ผสม) — A-4
  3. บันทึกการตัดสินใจ
  4. RPA รันตามแนวทางนั้นได้
- **Expected Result:**
  - ระบุ Endpoint/โครงสร้าง JSON ได้ (G-S2)
  - ตัดสิน A-4 ได้ (DOM เป็นหลัก + Network Interception สำรอง — หรือเปลี่ยนตามผล)
  - RPA รันตามแนวทางนั้นได้ (FR-RPA-10)
- **อ้างอิง:** AC-RPA-10, FR-RPA-10, A-4, G-S2, U-D2/U-D3

### TS-RPA-08 — Manual Run (กดรันเอง)

- **หมวด/ระดับ:** RPA · E2E
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-UX-1 = Operator รันได้ (เปิด)**)
- **Precondition:** Admin/Operator Login · มีปุ่ม "Run Now" บน Health (S08) + สลับใน RPA Settings (S09) · `operatorCanRun` = เปิด (ค่าเริ่มต้น — เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. Admin กด "Run Now" (S08) → RPA รันทันที
  2. Operator กด "Run Now" (`operatorCanRun` = เปิด — เจ้าของตอบแล้ว 2026-12-24)
  3. ตรวจว่าตอบกลับ 202 (รับงาน) + runId
  4. ถ้ามีรอบกำลังรันอยู่ → ตอบกลับ 409 (ชนกัน)
  5. Viewer กด → 403
- **Expected Result:**
  - Manual Run ทำงาน (Admin ✓ · Operator ✓ · Viewer 403)
  - ตอบกลับ 202 + runId · 409 ถ้ามีรอบกำลังรัน
  - Run Metadata บันทึก trigger_type = manual
  - **ค่าเริ่มต้น `operatorCanRun` = เปิด** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-UX-1 = Operator รันได้)
- **อ้างอิง:** OQ-UX-1 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98), `api-spec.md` §3.2 (POST /api/ops/runs), PRD §3, FR-RPA-01

### TS-RPA-09 — Stale Detection (ข้อมูลไม่สด)

- **หมวด/ระดับ:** RPA · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-R5 = ความถี่ Scrape รายสัปดาห์**)
- **Precondition:** ความถี่ Scrape = **รายสัปดาห์** (เจ้าของตอบแล้ว — `setting.scrape_frequency`, A-6) · ไม่มีรอบการรันสำเร็จภายในช่วงที่คาดหวัง
- **ขั้นตอน:**
  1. กำหนดความถี่ Scrape = **รายสัปดาห์** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-R5)
  2. จำลองไม่มีรอบสำเร็จภายในช่วงที่คาดหวัง (เช่น RPA ล้มเหลวต่อเนื่อง)
  3. ตัวตรวจ Stale เทียบรอบสำเร็จล่าสุด vs ความถี่ที่กำหนด (รายสัปดาห์)
  4. ถ้าเกินเกณฑ์ → สร้าง Alert ประเภท `stale` (FR-MON-03)
  5. ตรวจว่าเกณฑ์ Stale คำนวณจากค่าที่กำหนด (ไม่ใช่ค่าคงที่) — เปลี่ยนความถี่ → เปลี่ยนเกณฑ์ตามด้วย
- **Expected Result:**
  - Alert ประเภท `stale` ถูกสร้างเมื่อข้อมูลไม่สด (AC-MON-03)
  - เกณฑ์ Stale ผูกกับความถี่ที่กำหนด (BR-RPA-03 ง) — **รายสัปดาห์** (เจ้าของตอบแล้ว)
  - Freshness Bar แสดงสถานะ "ค้าง"
  - **ความถี่ค่าเริ่มต้น = รายสัปดาห์** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-R5)
- **อ้างอิง:** FR-MON-03, BR-RPA-03 (ง), AC-MON-03, A-6, OQ-R5 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98)

---

## 4. Data Scenarios (TS-DATA-01..17)

### TS-DATA-01 — จำนวน Specializations = 27 แถว (U-D1)

- **หมวด/ระดับ:** Data · Manual
- **สถานะ:** 🔬 รอ U-D1 (ยืนยันกับ Dashboard จริง — บัญชีจริง)
- **Precondition:** Login บัญชี Partner Admin จริง · ตารางทางการ 27 รายการ (PRD §6.3)
- **ขั้นตอน:**
  1. Login บัญชีจริง → เปิดหน้า Specializations
  2. นับจำนวน Specializations จริง
  3. เทียบกับตารางทางการ (27 แถว — รวม 1 Retired: Adoption and Change Management + FY27: Agentic Business Solutions)
  4. บันทึกจำนวน/ชื่อจริง (มีรายการใหม่/ชื่อเปลี่ยนไหม)
- **Expected Result:**
  - จำนวน/ชื่อตรงกับตารางทางการ (27 แถว) หรือมีเหตุผลที่ต่าง (U-D1 ยืนยันแล้ว — G-D2)
  - `specialization` เก็บได้ครบตามจำนวนจริง
- **อ้างอิง:** AC-RPA-03, G-D2, U-D1, PRD §6.3

### TS-DATA-02 — เก็บทั้ง 6 Pathways (ไม่เก็บแค่ 3 Badges)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (โครงสร้าง — Seed data) · 🔬 เทียบกับ Dashboard จริงรอข้อมูลจริง
- **Precondition:** Data Model มี `designation` (6 แถว — 1 แถวต่อ Pathway)
- **ขั้นตอน:**
  1. ตรวจว่า `designation` มี 6 แถว (Data & AI, Digital & App Innovation, Infrastructure, Business Applications, Modern Work, Security)
  2. ตรวจว่าแต่ละแถวมี `badge` ผูก (3 Badges: Cloud & AI Platforms / AI Business Solutions / Security)
  3. ตรวจว่า Overview แสดงครบ 6 (ไม่แสดงแค่ 3 Badges)
- **Expected Result:**
  - `designation` มี 6 แถว ครบ (DR-03, BR-ST-05)
  - Badge ผูกถูกต้อง (PRD §6.2): Data & AI/Digital & App Innovation/Infrastructure → Cloud & AI Platforms · Modern Work/Business Applications → AI Business Solutions · Security → Security
  - Overview แสดงครบ 6 Pathways + 3 Badges
- **อ้างอิง:** AC-RPA-02, FR-DATA-01, BR-ST-05, DR-03, G-D1

### TS-DATA-03 — 2 ฟิลด์สถานะแยกกัน (Qualification + Renewal)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (DR-02 คอนเฟิร์มแล้ว) · 🔬 ค่า `renewal_status` จริงรอ U-UI-1
- **Precondition:** Data Model มี `designation` พร้อม `qualification_status` + `renewal_status` (แยกกัน)
- **ขั้นตอน:**
  1. ตรวจ Schema: `designation` มี **2 ฟิลด์แยกกัน** (`qualification_status`, `renewal_status`) — ไม่ใช่ฟิลด์เดียว
  2. ตรวจว่า `qualification_status` มีค่าตาม BR-ST-01 (In progress / Qualified / Enrolled)
  3. ตรวจว่า `renewal_status` เก็บแยก (ค่าจริง Unknown — U-UI-1)
  4. ตรวจว่า UI แสดงเป็น 2 ป้ายแยกกัน (ห้ามรวม)
- **Expected Result:**
  - มี 2 ฟิลด์แยกกัน (AC-DATA-01, DR-02, BR-ST-02/BR-DATA-01)
  - `qualification_status` = In progress / Qualified / Enrolled (BR-ST-01)
  - UI แสดง 2 ป้ายแยกกัน (ไม่รวมเป็นสถานะเดียว)
  - **ค่า `renewal_status` จริง = Unknown (U-UI-1)** — ต้องยืนยันกับ Dashboard จริง
- **อ้างอิง:** AC-DATA-01, FR-DATA-01, BR-DATA-01, BR-ST-02, DR-02, U-UI-1

### TS-DATA-04 — "Not applicable" ไม่ตีความว่าคะแนนไม่ผ่าน

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** มี Specialization/Designation ที่สถานะ "Not applicable" หรือปุ่ม Renewal ปิด
- **ขั้นตอน:**
  1. สร้างข้อมูลที่มีสถานะ "Not applicable" / ปุ่มปิด
  2. ตรวจว่า UI/Data **ไม่ตีความ** ว่าคะแนนไม่ผ่านเสมอไป
  3. ตรวจว่า 2 สถานะ (Qualification vs Renewal) ไม่ปนกัน
- **Expected Result:**
  - "Not applicable" / ปุ่มปิด ≠ คะแนนไม่ผ่าน (BR-ST-04)
  - UI ไม่แสดงว่า "ไม่ผ่าน" เพียงเพราะสถานะ "Not applicable"
  - 2 สถานะแยกกันชัด (BR-ST-02)
- **อ้างอิง:** BR-ST-04, BR-ST-02, DR-02

### TS-DATA-05 — Alias Mapping ครบ 4 คู่ (DR-04)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (โครงสร้างนิยามแล้ว)
- **Precondition:** ตาราง `alias` มีอยู่ใน Data Model (FR-DATA-05, BR-DATA-02)
- **ขั้นตอน:**
  1. ตรวจตาราง `alias` — ต้องมี 4 คู่ (PRD §6.4):
     - AI and Machine Learning on Microsoft Azure → **AI Platform on Microsoft Azure**
     - Analytics on Microsoft Azure = ควบรวมจาก Analytics + Data Warehouse Migration + Business Intelligence
     - Teamwork Deployment → **Secure AI Productivity**
     - Information Protection and Governance → **Data Security**
  2. ตรวจว่าเก็บทั้งสองชื่อ + วันที่เปลี่ยนชื่อ (`renamed_date`)
  3. ตรวจว่าค้นหาด้วยชื่อเก่าพบรายการ (FR-VIEW-08)
- **Expected Result:**
  - ตาราง `alias` มี 4 คู่ครบ (G-D3)
  - เก็บชื่อปัจจุบัน + ชื่อเก่า + วันที่เปลี่ยนชื่อ
  - ค้นหาด้วยชื่อเก่าพบรายการ
- **อ้างอิง:** AC-DATA-05, FR-DATA-05, DR-04, BR-DATA-02, G-D3, PRD §6.4

### TS-DATA-06 — Retired Badge (Adoption and Change Management)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** มี Specialization ที่เลิกใช้แล้ว (Retired) — เช่น "Adoption and Change Management"
- **ขั้นตอน:**
  1. ตรวจว่า `specialization` มีธง `is_retired` (boolean)
  2. ตรวจว่ารายการ Retired ถูกเก็บในประวัติ (พร้อมธง) แต่ไม่แสดงในการรับข้อมูลใหม่เป็นรายการที่ใช้งาน
  3. ตรวจว่า UI ซ่อนค่าเริ่มต้นจาก List + Filter แสดงได้พร้อมป้าย "Retired"
- **Expected Result:**
  - `is_retired` ถูกเก็บ (BR-ST-08)
  - List ซ่อน Retired ค่าเริ่มต้น · Filter `retired=1` แสดงได้พร้อมป้าย "Retired" (OQ-UX-6=(ข))
  - Detail แสดงป้าย "Retired"
- **อ้างอิง:** BR-ST-08, OQ-UX-6=(ข), PRD §6.1

### TS-DATA-07 — Renewal Window 30 วัน + เตือน 2 ระดับ

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (OQ-UI-4=(ก) Lead ตัดสินแล้ว) · 🔬 ค่า `renewal_status` จริงรอ U-UI-1
- **Precondition:** `designation` มี `eligibility_window_start` / `eligibility_window_end` (30 วัน)
- **ขั้นตอน:**
  1. ตรวจว่า `eligibility_window` = 30 วัน (BR-ST-03)
  2. ตรวจว่า UI แสดงหน้าต่างต่ออายุ + เตือนเมื่อใกล้ครบรอบ
  3. ตรวจเตือน 2 ระดับ (OQ-UI-4=(ก)):
     - ภายในหน้าต่าง 30 วัน → ป้ายเหลือง "ใกล้ครบรอบ"
     - ≤7 วัน → ป้ายแดง "เร่งด่วน"
  4. ตรวจว่าเตือนบน UI เท่านั้น (OQ-UX-10=(ข) — ไม่ออกแบบ Push Alert)
- **Expected Result:**
  - Renewal Window = 30 วัน (BR-ST-03)
  - เตือน 2 ระดับ: 30 วัน = เหลือง · ≤7 วัน = แดง (OQ-UI-4=(ก))
  - แสดงเตือนบน UI เท่านั้น (ไม่ Push — OQ-UX-10=(ข))
- **อ้างอิง:** BR-ST-03, BO-3, OQ-UI-4=(ก), OQ-UX-10=(ข), U-UI-1

### TS-DATA-08 — Prerequisite 1..n (ยืดหยุ่น)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (Join Table นิยามใน ERD §2.3 แล้ว)
- **Precondition:** ตาราง `specialization_prerequisite` (Join Table — ผูกยืดหยุ่น 1..n)
- **ขั้นตอน:**
  1. ตรวจว่า Specialization ผูก Prerequisite Designation ได้ 1..n ตัว
  2. ตัวอย่าง: "AI and Machine Learning on Microsoft Azure" = Data & AI **หรือ** Digital & App Innovation (2 ตัว — `logic=or`)
  3. ตัวอย่าง: "Hybrid Cloud Infrastructure" = 3 ตัว (`logic=or`)
  4. ตัวอย่าง: "Agentic Business Solutions" (FY27) = 3 Designations (`logic=or`)
  5. ตรวจว่า `logic` = `or` / `and` ตามความหมาย
  6. ตรวจว่า BR-ST-06: Specialization ต้องมี Designation ตรงกันเป็น Prerequisite ก่อนเสมอ
- **Expected Result:**
  - ผูก Prerequisite ได้ 1..n ตัว (Join Table — ยืดหยุ่น)
  - `logic` = `or` / `and` ทำงานถูกต้อง
  - BR-ST-06: Enroll Specialization ต้อง Enroll Designation ที่ตรงกันก่อน
- **อ้างอิง:** AC-DATA-02, FR-DATA-02, BR-ST-06, BR-ST-09, `database-erd.md` §2.3

### TS-DATA-09 — Capability Score ≥70 + ทุก Metric >0

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว) · 🔬 รายหมวดจริงรอ U-D5
- **Precondition:** `designation` มี `capability_score` (0–100) · เกณฑ์ผ่าน ≥70 (BR-CS-01) + ทุก Metric >0 (BR-CS-02)
- **ขั้นตอน:**
  1. ตรวจว่า `capability_score` เก็บคะแนนรวม 0–100
  2. ตรวจเกณฑ์ผ่าน: คะแนน ≥70 **และ** ทุก Metric >0
  3. ถ้ามีหมวดใด = 0 แม้คะแนนรวม ≥70 → ต้องแสดง "ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70" + ระบุหมวด
  4. ตรวจว่า Score Card แสดงคะแนนรวม + เกณฑ์ 70 + สถานะผ่าน/ไม่ผ่าน
- **Expected Result:**
  - คะแนนรวม 0–100 เก็บถูกต้อง (BR-CS-01)
  - ผ่าน = ≥70 **และ** ทุก Metric >0 (BR-CS-02)
  - หมวด=0 → แสดง "ไม่ผ่าน แม้คะแนนรวม ≥70" + ระบุหมวด (ห้ามแสดงว่าผ่านเพราะคะแนนรวม)
  - G-D4 ผ่าน
- **อ้างอิง:** AC-DATA-03, FR-DATA-03, BR-CS-01/02, G-D4

### TS-DATA-10 — โครงสร้างรองรับคะแนนรายหมวด (OQ-D4 = เก็บรายหมวด)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D4 = เก็บรายหมวด**) · 🔬 U-D5 (Dashboard แสดงรายหมวดจริงไหม)
- **Precondition:** ตาราง `capability_score_breakdown` ถูกสร้าง/เขียน (FR-DATA-03, BR-CS-05 — เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. ตรวจว่าตาราง `capability_score_breakdown` ถูกสร้าง/เขียน (เจ้าของตอบแล้ว 2026-12-24 — OQ-D4 = เก็บรายหมวด)
  2. ตรวจว่าเก็บรายหมวด: Performance/Skilling/Customer Success + Subcategories
  3. ตรวจว่าเพิ่ม/ถอดได้โดยไม่แก้ Schema หลัก (FR-DATA-03)
  4. ตรวจว่าคะแนนรายหมวดสอดคล้องกับคะแนนรวม (`designation.capability_score`)
- **Expected Result:**
  - ตาราง `capability_score_breakdown` ถูกสร้าง/เขียน — **เก็บรายหมวด** (AC-DATA-03 · เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D4)
  - Data Model รองรับคะแนนรายหมวด (FR-DATA-03, BR-CS-03/05)
  - U-D5 ต้องยืนยันว่า Dashboard แสดงรายหมวดจริงไหม (ยัง 🔬)
- **อ้างอิง:** AC-DATA-03, FR-DATA-03, BR-CS-03/05, OQ-D4 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98), U-D5

### TS-DATA-11 — History Snapshot เมื่อสถานะเปลี่ยน

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D6 = Snapshot รายวัน**)
- **Precondition:** ตาราง `snapshot` (ประวัติการเปลี่ยนสถานะ — ต่อรอบ) · `setting.retention_days` กำหนดได้ (เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. RPA รันรอบใหม่ → สถานะเปลี่ยน (เช่น In progress → Qualified)
  2. ตรวจว่าประวัติการเปลี่ยนสถานะถูกบันทึก (Snapshot + เวลา)
  3. ตรวจว่า `snapshot` มี: run_id, entity_type, entity_id, field, old_value, new_value, captured_at
  4. ตรวจว่า **Snapshot รายวัน** (เจ้าของตอบแล้ว 2026-12-24 — OQ-D6) — บันทึกต่อวัน/ต่อรอบตาม `setting.retention_days`
  5. ดูย้อนหลังได้ผ่าน History View (S06)
- **Expected Result:**
  - สถานะเปลี่ยน → Snapshot ถูกบันทึก (AC-DATA-04, FR-DATA-04, BR-DATA-03)
  - ดูย้อนหลังได้ (BO-4)
  - **Retention = Snapshot รายวัน** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D6) — กำหนดได้ผ่าน `setting.retention_days`
- **อ้างอิง:** AC-DATA-04, FR-DATA-04, BR-DATA-03, BO-4, OQ-D6 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98)

### TS-DATA-12 — Data Freshness (เวลาอัปเดตล่าสุด)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA รันสำเร็จ · `designation`/`specialization` มี `last_updated`
- **ขั้นตอน:**
  1. RPA รันสำเร็จ → ตรวจว่าเวลา "อัปเดตล่าสุด" ถูกบันทึก (`last_updated`)
  2. ตรวจว่า Viewer แสดงได้ (FR-VIEW-07, SC-5)
  3. ตรวจว่าเวลา Scrape สำเร็จล่าสุดของระบบถูกเก็บ (จาก Run Metadata)
- **Expected Result:**
  - `last_updated` ถูกบันทึกทุกเอ็นทิตี้ (AC-DATA-06, FR-DATA-06)
  - Viewer แสดง "อัปเดตล่าสุดเมื่อ" (FR-VIEW-07, SC-5)
  - Freshness Bar แสดงได้ (K01/K07)
- **อ้างอิง:** AC-DATA-06, FR-DATA-06, FR-VIEW-07, SC-5, BR-DATA-04

### TS-DATA-13 — ไม่มีการเก็บ Credentials ใน DB

- **หมวด/ระดับ:** Data · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (DB Inspection)
- **Precondition:** 11 ตารางใน DB (ERD) · Credentials/Session ของ Partner Center ต้องอยู่ใน Secret Store แยก
- **ขั้นตอน:**
  1. DB Inspection: ตรวจ 11 ตาราง — ไม่มีการเก็บ Credentials/Session/รหัสผ่าน/TOTP Seed
  2. ตรวจว่า `user` table ไม่มี Credentials ของ Partner Center (มีเฉพาะผู้ใช้ ez-mpcs)
  3. ตรวจว่า Session File อยู่ใน Credential Vault (แยก) ไม่ใช่ DB
  4. Code Review: ยืนยันไม่มีการเขียน Credentials ลง DB
- **Expected Result:**
  - ไม่มีการเก็บ Credentials/Session ใน DB (AC-DATA-07, FR-DATA-07, BR-DATA-05)
  - Credentials → Secret Store แยก (G-A4)
  - R-7 ลดลง (DB รั่ว → ไม่รั่ว Credentials)
- **อ้างอิง:** AC-DATA-07, FR-DATA-07, BR-DATA-05, G-A4, R-7

### TS-DATA-14 — เพิ่ม Specialization ใหม่ (FY27) โดยไม่เปลี่ยน Schema

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** Data Model ต้องรองรับ Specialization ใหม่ (FY27: Frontier Partner, Agentic Business Solutions)
- **ขั้นตอน:**
  1. เพิ่มแถวใหม่ใน `specialization` (เช่น "Agentic Business Solutions")
  2. เพิ่มแถวใน `specialization_prerequisite` (Agentic Business Solutions ผูกได้ 3 Designations)
  3. ตรวจว่า **ไม่ต้องเปลี่ยน Schema** (เพิ่มแถวได้ · Prerequisite ยืดหยุ่นได้)
  4. ตรวจว่ารายการใหม่แสดงใน UI ได้
- **Expected Result:**
  - เพิ่ม Specialization ใหม่ได้โดยไม่เปลี่ยน Schema (AC-DATA-08, FR-DATA-08, BR-ST-09)
  - Prerequisite ยืดหยุ่น (1..n — Agentic Business Solutions = 3 Designations)
  - รายการใหม่แสดงใน UI
- **อ้างอิง:** AC-DATA-08, FR-DATA-08, BR-ST-09, PRD §6.6

### TS-DATA-15 — เพดาน Benefits ต่อ Solution Area

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** เพดาน Benefits: Azure=5 · BAp=3 · MW=3 · Security=3 (BR-ST-07, PRD §6.5)
- **ขั้นตอน:**
  1. ตรวจว่าเพดาน Benefits ถูกเก็บ (ใน `setting` หรือคำนวณ — ไม่กระทบ Schema)
  2. ตรวจว่า UI แสดงบริบทบน Specialization List/Detail (เช่น "ได้รับ Benefits แล้ว x/5")
  3. ตรวจว่าแต่ละ Solution Area ใช้เพดานถูกต้อง
- **Expected Result:**
  - เพดาน Benefits ถูกต้อง: Azure=5 · BAp=3 · MW=3 · Security=3 (BR-ST-07)
  - UI แสดงบริบท "ได้รับ Benefits แล้ว x/5"
- **อ้างอิง:** BR-ST-07, PRD §6.5

### TS-DATA-16 — Retention / ประวัติ (OQ-D6 = Snapshot รายวัน)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D6 = Snapshot รายวัน**)
- **Precondition:** ตาราง `snapshot` + `setting.retention_days` (เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. ตรวจว่า Data Model ใช้ **Snapshot รายวัน** (เจ้าของตอบแล้ว 2026-12-24 — OQ-D6): ตาราง `snapshot` ถูกใช้/เขียนต่อวัน
  2. ตรวจว่า `setting.retention_days` กำหนดได้ (ลบ/เก็บข้อมูลเก่าตามนโยบาย)
  3. History View (S06) แสดงตามข้อมูลที่มี + ข้อความ "ประวัติย้อนหลังตามการเก็บของระบบ"
- **Expected Result:**
  - Data Model ใช้ Snapshot รายวัน (FR-DATA-04 · เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D6)
  - **Retention = Snapshot รายวัน** — กำหนดได้ผ่าน `setting.retention_days`
- **อ้างอิง:** FR-DATA-04, BR-DATA-03, OQ-D6 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98), AC-VIEW-06

### TS-DATA-17 — ไม่มี Multi-tenant (ข้อมูลองค์กรเดียว)

- **หมวด/ระดับ:** Data · Integration
- **สถานะ:** ✅ รันได้ทันที (DR-01 คอนเฟิร์มแล้ว)
- **Precondition:** DR-01 = ข้อมูลขององค์กรเราเท่านั้น (ไม่มี Multi-tenant)
- **ขั้นตอน:**
  1. ตรวจว่าไม่มีคอลัมน์ `org_id`/`tenant_id` ในตารางใด ๆ
  2. ตรวจว่าไม่มีข้อมูลของ Partner อื่น
  3. ตรวจว่า Dashboard แสดงได้เฉพาะ Partner Org ของบัญชีที่ Login (โครงสร้าง)
- **Expected Result:**
  - ไม่มี Multi-tenant (DR-01, BR-DATA-06, C-7)
  - ข้อมูลองค์กรเดียว
  - ถ้าต้องการข้อมูล Partner อื่น → โครงการใหม่ (ไม่ใช่การขยายระบบนี้)
- **อ้างอิง:** DR-01, BR-DATA-06, C-7, A-1

---

## 5. Viewer Scenarios (TS-VIEW-01..12) — ต่อ AC-VIEW-01..08

> **Auth = SSO Entra ID (OIDC)** — เจ้าของคอนเฟิร์มแล้ว (OQ-4/OQ-UX-3 ปิด, 2026-12-24, Item #98) · S01 = ปุ่ม "Login ด้วย Microsoft" (redirect) ไม่ใช่ฟอร์ม Username/Password · Flow: S01 → redirect ไป Entra ID → Login+MFA ที่ Entra → callback (`/api/auth/callback`) → สร้าง Session → redirect ไป `?next=` (`api-spec.md` §2, `security-requirements.md` §5.1/§5.3)

### TS-VIEW-01 — Login โดยไม่ต้องมีสิทธิ Partner Center (OIDC)

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (OIDC flow นิยามแล้ว — `api-spec.md` §2.3) · 🟡 การจับคู่ Entra ID → บทบาทแอป = OQ ใหม่ (ทีม Implement/IT — `api-spec.md` §8 ข้อ 10)
- **Precondition:** ผู้ใช้ **ไม่มีบัญชี/สิทธิ Partner Center เลย** แต่มีบัญชีองค์กร (Entra ID) · ez-mpcs ใช้ **SSO Entra ID (OIDC)** (OQ-4 ปิดแล้ว) · IT จัดเตรียม App Registration แล้ว (Client ID/Secret, Redirect URI, Scope — Single Tenant)
- **ขั้นตอน:**
  1. ผู้ใช้เปิด `/login` (S01) → เห็นปุ่ม **"Login ด้วย Microsoft"** (ไม่มีฟอร์ม Username/Password)
  2. กดปุ่ม → redirect ไปหน้า Login ของ **Microsoft Entra ID** (authorize endpoint + `?next=` เก็บเป้าหมายหลัง Login)
  3. Login + MFA ที่ Entra ID (ของ Microsoft — ไม่เกี่ยวกับ Partner Center)
  4. Entra redirect กลับมาที่ callback (`/api/auth/callback`) → แลก `code` เป็น Token → ตรวจ Claim/Group → **สร้าง Session (cookie)**
  5. redirect ไป `?next=` (ผ่าน Open Redirect Guard) หรือ `/` ถ้าไม่มี `?next=`
  6. เข้าใช้งานสำเร็จ (ดู Overview, Designation, Specialization)
  7. ตรวจว่า **ไม่มีข้อความ/ลิงก์ที่บอกให้ผู้ใช้ไป Login Partner Center** (BO-1/C-4)
  8. ตรวจว่า ez-mpcs **ไม่จัดการรหัสผ่านผู้ใช้เอง** — ไม่มีฟอร์ม Login ของระบบ, ไม่มี Password Reset/Invite ในแอป (ผู้ใช้ Provision ผ่าน Entra ID)
- **Expected Result:**
  - ผู้ใช้เข้าใช้งานสำเร็จโดยไม่ต้องมีสิทธิ Partner Center (AC-VIEW-01, G-A1, BO-1/C-4)
  - Auth = SSO Entra ID (OIDC) — Authorization Code Flow (FR-VIEW-01, SEC-08)
  - S01 = ปุ่ม redirect "Login ด้วย Microsoft" ไม่ใช่ฟอร์ม · ไม่มีลิงก์ Partner Center
  - Session สร้างจาก OIDC Callback (Token จาก Entra → Session cookie)
  - **ไม่มีรหัสผ่าน/TOTP ของผู้ใช้ในแอป/DB** (SEC-08 ตรงตามตัวอักษร — G-A4)
- **อ้างอิง:** AC-VIEW-01, FR-VIEW-01, BR-ACC-01, C-4, BO-1, G-A1, SEC-08, `api-spec.md` §2.3, `security-requirements.md` §5.1/§5.3, OQ-4 (ปิด — SSO Entra ID OIDC)

### TS-VIEW-11 — Login ผิดพลาด/ยกเลิกที่ Microsoft (OIDC)

- **หมวด/ระดับ:** Viewer · E2E + Security
- **สถานะ:** ✅ รันได้ทันที (OIDC flow นิยามแล้ว — `api-spec.md` §2.3)
- **Precondition:** ผู้ใช้กด "Login ด้วย Microsoft" แล้วถูก redirect ไป Entra ID · ผู้ใช้ยกเลิก/Login ไม่สำเร็จที่ Microsoft
- **ขั้นตอน:**
  1. ผู้ใช้เปิด S01 → กด "Login ด้วย Microsoft" → redirect ไป Entra ID
  2. **กรณี A — ผู้ใช้ยกเลิก (Cancel/ปิดหน้าต่างที่ Microsoft):** Entra redirect กลับมาพร้อม `error=access_denied` (หรือผู้ใช้ไม่กลับ) → ez-mpcs แสดงข้อความเข้าใจได้ที่ S01 + ปุ่มลองใหม่ · **ไม่สร้าง Session**
  3. **กรณี B — บัญชีไม่มีสิทธิ์/ถูกปฏิเสธที่ Entra (Conditional Access บล็อก, บัญชีถูกปิด):** Entra ตอบกลับ `error` → ez-mpcs แสดงข้อความไม่ระบุสาเหตุละเอียด · ไม่สร้าง Session
  4. **กรณี C — callback ล้มเหลว (state ไม่ตรง, แลก Token ไม่สำเร็จ):** ez-mpcs แสดง Error ที่ไม่เปิดเผยรายละเอียดภายใน (`api-spec.md` §1) · ไม่สร้าง Session
  5. ตรวจว่าผู้ใช้ลอง Login ซ้ำได้ (ไม่ถูกล็อกบัญชีจากข้อผิดพลาด)
  6. ตรวจว่า **ไม่มี Session ค้าง** — ผู้ใช้ที่ยังไม่ Login เข้าหน้าข้อมูลไม่ได้ (401 → S01)
- **Expected Result:**
  - Login ผิดพลาด/ยกเลิกที่ Microsoft → ไม่สร้าง Session · ข้อความเข้าใจได้ · ไม่เปิดเผยสาเหตุละเอียด (SEC — `security-requirements.md` §5.2)
  - ผู้ใช้ลองใหม่ได้ · ไม่ล็อกบัญชีจาก Error
  - Error ที่ callback ล้มเหลว = format ตาม `api-spec.md` §1 (ไม่เปิดเผยรายละเอียดภายใน)
- **อ้างอิง:** AC-VIEW-01, `api-spec.md` §2.3/§1, `security-requirements.md` §5.2, FR-VIEW-01, G-A1

### TS-VIEW-12 — Session หมดอายุ (ผู้ใช้ ez-mpcs) → Re-login ผ่าน OIDC

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (กลไก Session นิยามแล้ว — `security-requirements.md` §5.3)
- **Precondition:** ผู้ใช้ Login สำเร็จแล้ว (มี Session cookie) · Session หมดอายุตามนโยบาย (ข้อเสนอลดอายุ + Refresh ตาม Entra — `security-requirements.md` §5.3)
- **ขั้นตอน:**
  1. ผู้ใช้ Login สำเร็จ → ใช้หน้าข้อมูลได้ตามปกติ (`GET /api/auth/session` ส่งกลับ {userId, email, name, role, sessionExpiry})
  2. จำลอง Session หมดอายุ (รอตามนโยบาย / ลบ Session ฝั่ง Server)
  3. ผู้ใช้คลิกทำรายการต่อ → ระบบตรวจ Session → หมดอายุ → **redirect ไป S01** (ไม่พังทั้งหน้า, ไม่ Loss ข้อมูลที่กรอก — ถ้ามีฟอร์ม)
  4. ผู้ใช้กด "Login ด้วย Microsoft" → redirect ไป Entra → (ถ้า Entra Session ยังอยู่ → ผ่านได้เร็ว, ถ้าไม่อยู่ → Login+MFA ใหม่) → callback → **Session ใหม่** → กลับไปหน้าที่เดิม (`?next=`)
  5. ตรวจว่า **Logout จากเมนูโปรไฟล์** ทำงาน (OQ-UX-5=(ก) — ไม่มีหน้า Profile · `POST /api/auth/logout` — ลบ Session + (ถ้าต้องการ) End Session ที่ Entra)
  6. ตรวจว่า **บทบาทมา Server-side** — หลัง Re-login บทบาทจาก Claim/Group ของ Entra ไม่เปลี่ยน (ไม่เชื่อบทบาทจาก Client)
- **Expected Result:**
  - Session หมดอายุ → redirect S01 → Re-login ผ่าน OIDC → กลับหน้าเดิม (`?next=`)
  - ไม่พังทั้งหน้า · ไม่ Loss ข้อมูล
  - Logout ทำงาน (ลบ Session + End Session ที่ Entra ถ้าต้องการ)
  - บทบาทมาจาก Claim/Group ของ Entra ที่ผ่านชั้น OIDC ฝั่ง Server (FR-VIEW-05 — ไม่เชื่อบทบาทจาก Client)
- **อ้างอิง:** `security-requirements.md` §5.3, `api-spec.md` §2.3, FR-VIEW-01/05, OQ-UX-5=(ก), G-A2

### TS-VIEW-02 — Overview Dashboard: 6 Pathways + 3 Badges

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (Seed data)
- **Precondition:** Viewer Login สำเร็จ · มีข้อมูล 6 Pathways + 3 Badges
- **ขั้นตอน:**
  1. Viewer เปิด Overview Dashboard (`/` — S02)
  2. ตรวจว่าแสดง 6 Pathways (การ์ด 6 ใบ) + 3 Badges
  3. ตรวจว่าแต่ละ Pathway มี: ชื่อ, Badge, สถานะ 2 ฟิลด์ (แยกกัน), คะแนนรวม+ผ่านเกณฑ์ ≥70, Anniversary, Eligibility Window
  4. ตรวจว่า Deep-link `/?pathway=&badge=` ไฮไลต์จากลิงก์ได้
- **Expected Result:**
  - แสดง 6 Pathways + 3 Badges + สถานะ + สรุปคะแนน ครบ (AC-VIEW-02, BO-2)
  - สถานะ 2 ฟิลด์แยกกัน (DR-02)
  - คะแนน + เกณฑ์ ≥70 แสดงถูกต้อง (BR-CS-01)
- **อ้างอิง:** AC-VIEW-02, FR-VIEW-02, BO-2, DR-02/03, BR-ST-01/02/03/05, BR-CS-01

### TS-VIEW-03 — Designation Detail

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (Seed data — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D4 = เก็บรายหมวด**)
- **Precondition:** ผู้ใช้เลือก Designation · เปิด Detail (`/designations/:pathwayId` — S03) · ตาราง `capability_score_breakdown` ถูกสร้าง/เขียน (เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. ผู้ใช้คลิก Pathway จาก Overview → เปิด S03
  2. ตรวจว่าแสดง: คะแนน (รวม/รายหมวด), Metrics, Anniversary, Renewal Window, สถานะ Qualification/Renewal (แยกกัน)
  3. ตรวจว่าคะแนนรายหมวด (Performance/Skilling/Customer Success) แสดง (เจ้าของตอบแล้ว 2026-12-24 — OQ-D4 = เก็บรายหมวด)
  4. ตรวจว่าถ้ามีหมวด=0 → แสดงเตือน "ไม่ผ่าน แม้คะแนนรวม ≥70" (BR-CS-02)
  5. ตรวจ Deep-link `?tab=score|requirements|history`
- **Expected Result:**
  - แสดงคะแนน (รวม/รายหมวด), Metrics, Anniversary, Renewal Window, สถานะ 2 ฟิลด์แยกกัน (AC-VIEW-03, DR-02, BR-ST-02)
  - รายหมวดแสดง (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D4 = เก็บรายหมวด)
  - เตือนเมื่อหมวด=0 (BR-CS-02)
- **อ้างอิง:** AC-VIEW-03, FR-VIEW-03, DR-02/03, BR-ST-01..04, BR-CS-01..05, OQ-D4 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98)

### TS-VIEW-04 — Specialization List/Detail

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (Seed data — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D5 = Requirements ใน DB**)
- **Precondition:** ผู้ใช้เปิด Specialization List (`/specializations` — S04) / Detail (`/specializations/:specId` — S05) · ตาราง requirements ถูกสร้าง (เจ้าของตอบแล้ว)
- **ขั้นตอน:**
  1. ผู้ใช้เปิด Specialization List → เห็นรายการ (ชื่อ+Alias, Solution Area, สถานะ, ความคืบหน้า, Prerequisite, หมดอายุ, is_retired)
  2. ผู้ใช้เลือก Specialization → เปิด Detail
  3. ตรวจว่าแสดง: สถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ, Designation ที่เป็น Prerequisite
  4. ตรวจว่า Prerequisite: ถ้ายังไม่ผ่าน → "ต้อง Enroll Designation ที่ตรงกันก่อน" (BR-ST-06) · ถ้าผ่านแล้ว → 3 ขั้นตอน Enroll (BR-ST-10)
  5. ตรวจว่า Requirements แสดงใน **DB** (เจ้าของตอบแล้ว 2026-12-24 — OQ-D5 = Requirements ใน DB · ตาราง requirements ถูกสร้าง)
- **Expected Result:**
  - List/Detail แสดงครบ (AC-VIEW-04, FR-VIEW-04)
  - Prerequisite + เงื่อนไข Enroll แสดงถูกต้อง (BR-ST-06/10)
  - Requirements แสดงใน **DB** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D5)
- **อ้างอิง:** AC-VIEW-04, FR-VIEW-04, BR-ST-01/06/07/08/10, DR-04, OQ-D5 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98)

### TS-VIEW-05 — RBAC: Viewer ถูกปฏิเสธ (403 จริง)

- **หมวด/ระดับ:** Viewer · Security + E2E
- **สถานะ:** ✅ รันได้ทันที (Permission Matrix นิยามแล้ว — PRD §3)
- **Precondition:** ผู้ใช้บทบาท Viewer · พยายามเข้าถึงหน้า/ฟังก์ชันที่จำกัด (จัดการผู้ใช้ S10, ตั้งค่า RPA S09, Run Log S07, Health S08)
- **ขั้นตอน:**
  1. Viewer พยายามเปิด `/admin/users` (S10) → ถูกปฏิเสธ
  2. Viewer พยายามเปิด `/admin/settings` (S09) → ถูกปฏิเสธ
  3. Viewer พยายามเปิด `/ops/runs` (S07) / `/ops/health` (S08) → ถูกปฏิเสธ
  4. Viewer เรียก API: `/api/ops/*`, `/api/alerts*`, `/api/admin/*` → ได้ **403 จริง** (ไม่แค่ซ่อน)
  5. Client นำไป S11 `/403?from=...`
  6. ตรวจว่า **ไม่ Logout / ไม่บล็อกทั้งระบบ** — ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้
  7. ตรวจว่าเมนู S07–S10 ถูกซ่อนจาก Viewer (UX)
- **Expected Result:**
  - Viewer ถูกปฏิเสธ (403/ซ่อน) ตาม Permission Matrix (AC-VIEW-05, G-A2, FR-VIEW-05, BR-ACC-02)
  - **403 จริงฝั่ง Server** (ไม่แค่ซ่อน) — `api-spec.md` §4
  - นำไป S11 `/403?from=` · ไม่ Logout/ไม่บล็อกทั้งระบบ
  - เมนูถูกซ่อน (UX)
- **อ้างอิง:** AC-VIEW-05, FR-VIEW-05, BR-ACC-02, G-A2, `api-spec.md` §4, PRD §3

### TS-VIEW-06 — History View

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที (กลไก — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-D6 = Snapshot รายวัน**)
- **Precondition:** มีประวัติการเปลี่ยนสถานะ (Snapshot รายวัน — เจ้าของตอบแล้ว) · ผู้ใช้เปิด History View (`/history` — S06)
- **ขั้นตอน:**
  1. ผู้ใช้เปิด `/history` → เห็นตาราง: เวลา, เอ็นทิตี้, สถานะเดิม→ใหม่, รอบการรัน, page_version
  2. Filter: Entity (Designation/Specialization) · Entity ID (จากลิงก์ใน S03/S05) · ช่วงเวลา (`from`/`to`)
  3. ตรวจว่าดูย้อนหลังได้ (ตาม **Snapshot รายวัน** — เจ้าของตอบแล้ว 2026-12-24, OQ-D6 · `setting.retention_days`)
  4. ตรวจ Deep-link `/history?entity=&entityId=&from=&to=`
- **Expected Result:**
  - แสดงประวัติการเปลี่ยนสถานะย้อนหลังได้ (AC-VIEW-06, FR-VIEW-06, BO-4)
  - Filter ทำงาน · Deep-link จาก S03/S05 ได้ (OQ-UX-2=(ก))
  - **Retention = Snapshot รายวัน** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-D6) — แสดงตามข้อมูลที่มี
- **อ้างอิง:** AC-VIEW-06, FR-VIEW-06, BO-4, FR-DATA-04, OQ-D6 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98), OQ-UX-2=(ก)

### TS-VIEW-07 — Freshness Display (ทุกหน้าข้อมูล)

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ข้อมูลถูกอัปเดต/ค้าง · ผู้ใช้ดูหน้าใดก็ได้ (S02–S06)
- **ขั้นตอน:**
  1. ผู้ใช้เปิดหน้าข้อมูลใดก็ได้ (S02–S06)
  2. ตรวจว่า มี "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) แสดงชัดเจน
  3. ตรวจว่า Freshness Bar (K01/K07) แสดงทุกหน้าข้อมูล
  4. ตรวจว่า เด่นขึ้นเมื่อสถานะล้มเหลว/ค้าง (OQ-UX-8=(ข))
- **Expected Result:**
  - "อัปเดตล่าสุดเมื่อ" + สถานะ RPA แสดงชัดเจน (AC-VIEW-07, FR-VIEW-07, SC-5)
  - Freshness Bar ทุกหน้าข้อมูล (K01/K07)
  - เด่นเมื่อล้มเหลว/ค้าง (OQ-UX-8=(ข))
- **อ้างอิง:** AC-VIEW-07, FR-VIEW-07, SC-5, BR-DATA-04, OQ-UX-8=(ข)

### TS-VIEW-08 — ค้นหา/กรอง (รวม Alias)

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ข้อมูลหลายรายการ · ผู้ใช้ค้นหา/กรองตาม Solution Area / สถานะ / Designation
- **ขั้นตอน:**
  1. ผู้ใช้เปิด S04 → Filter: Solution Area (Azure/BAp/MW/Security) · สถานะ · Designation (Prerequisite) · ค้นหาชื่อ · Retired
  2. ตรวจว่าผลตรงตัวกรอง
  3. ตรวจว่า **ค้นหาด้วยชื่อเก่าพบรายการ** (Alias — DR-04/BR-RPA-06)
  4. ตรวจ Deep-link `/specializations?area=&status=&designation=&q=&retired=0|1`
- **Expected Result:**
  - ผลค้น/กรองตรงตัวกรอง (AC-VIEW-08, FR-VIEW-08)
  - ค้นหาด้วยชื่อเก่าพบ (Alias — DR-04)
  - Retired ซ่อนค่าเริ่มต้น · Filter แสดงได้ (OQ-UX-6=(ข))
- **อ้างอิง:** AC-VIEW-08, FR-VIEW-08, DR-04, BR-RPA-06, OQ-UX-6=(ข)

### TS-VIEW-09 — Deep-link / URL State

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ทุกหน้ามี URL Query State (API Spec §5)
- **ขั้นตอน:**
  1. ทดสอบ Deep-link ทุกหน้า: S01 `?next=` · S02 `?pathway=&badge=` · S03 `?tab=` · S04 `?area=&status=&designation=&q=&retired=` · S06 `?entity=&entityId=&from=&to=` · S07 `?result=&from=&to=&runId=` · S09 `?tab=` · S10 `?q=&role=&cursor=` · S11 `?from=`
  2. ตรวจว่า Deep-link เข้าถึงได้ตรง (ไม่บังคับทางเมนู)
  3. ตรวจว่า Server ตรวจสิทธิ์ทุก Deep-link (403 จริง)
- **Expected Result:**
  - Deep-link ทุกหน้าเข้าถึงได้ตรง (BO-1/BO-5)
  - URL state ทำงาน (ไฮไลต์/แท็บ/Filter)
  - Server ตรวจสิทธิ์ทุก Deep-link
- **อ้างอิง:** `api-spec.md` §5, `sitemap.md` §3, BO-1/BO-5

### TS-VIEW-10 — 404 Handling (ไม่พบรายการ)

- **หมวด/ระดับ:** Viewer · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ผู้ใช้เปิด Deep-link ที่ไม่พบ (เช่น `/designations/unknown-pathway`)
- **ขั้นตอน:**
  1. ผู้ใช้เปิด `/designations/:pathwayId` ที่ไม่พบ → ได้ 404
  2. ผู้ใช้เปิด `/specializations/:specId` ที่ไม่พบ → ได้ 404
  3. ตรวจว่าแสดงข้อความเข้าใจได้ + ไม่พังทั้งหน้า
- **Expected Result:**
  - 404 เมื่อไม่พบ (`api-spec.md` §3.1 — 404 ถ้าไม่พบ)
  - ข้อความเข้าใจได้ + ไม่พังทั้งหน้า
- **อ้างอิง:** `api-spec.md` §3.1, `screen-inventory.md` §2 (S03/S05 — 404)

---

## 6. Monitoring Scenarios (TS-MON-01..07) — ต่อ AC-MON-01..06

### TS-MON-01 — Alert เมื่อ RPA ล้มเหลว (ภายใน 1 รอบ)

- **หมวด/ระดับ:** Monitoring · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** RPA ล้มเหลว (Scrape error / โครงสร้างหน้าเปลี่ยน)
- **ขั้นตอน:**
  1. จำลอง RPA ล้มเหลว (Scrape error)
  2. ตรวจว่า Alert ถูกส่ง **ภายใน 1 รอบการรัน** (ไม่พังเงียบ)
  3. ตรวจว่า Alert แสดงใน Alert Banner (Admin/Operator) + Run Log (S07) + Health (S08)
- **Expected Result:**
  - Alert ถูกส่งภายใน 1 รอบการรันหลังล้มเหลว (AC-MON-01, FR-MON-01, BR-RPA-03, C-2, SC-2)
  - ไม่พังเงียบ (Monitoring จาก Day 1 — REL-03)
  - Alert แสดงใน Banner + Run Log + Health
- **อ้างอิง:** AC-MON-01, FR-MON-01, BR-RPA-03, C-2, SC-2, REL-03, G-M1

### TS-MON-02 — Alert เมื่อ Session หมดอายุ (พร้อม Runbook)

- **หมวด/ระดับ:** Monitoring · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไก) · 🔒 ลิงก์ Runbook รอ OQ-UX-9 (สมมติฐาน Wiki)
- **Precondition:** Session หมดอายุ · RPA ตรวจพบ
- **ขั้นตอน:**
  1. จำลอง Session หมดอายุ
  2. RPA ตรวจพบ → สร้าง Alert ประเภท `session`
  3. ตรวจว่า Alert พร้อม **ลิงก์ Runbook** (FR-MON-02, OQ-UX-9 = สมมติฐาน Wiki)
  4. ตรวจว่าผู้ใช้บทบาท Operator/Admin รับได้ (Viewer ไม่รับ)
  5. Operator ทำตาม Runbook Re-auth (Login+MFA ใหม่ 1 ครั้งด้วยคน)
- **Expected Result:**
  - Alert ประเภท `session` ถูกส่งพร้อมลิงก์ Runbook (AC-MON-02, FR-MON-02, BR-RPA-02)
  - Operator/Admin รับได้ · Viewer ไม่รับ (PRD §3)
  - Runbook ชัดเจน (ใคร/ทำอย่างไร/ภายในกี่ชั่วโมง — REL-04)
  - **Runbook = ลิงก์ Wiki (สมมติฐานทำงาน — OQ-UX-9)**
- **อ้างอิง:** AC-MON-02, FR-MON-02, BR-RPA-02, REL-04, OQ-UX-9, G-M1

### TS-MON-03 — Alert เมื่อข้อมูลไม่สด (Stale)

- **หมวด/ระดับ:** Monitoring · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไกนิยามแล้ว — **เจ้าของตอบแล้ว 2026-12-24 (Item #98): OQ-R5 = ความถี่ Scrape รายสัปดาห์**)
- **Precondition:** ความถี่ Scrape = **รายสัปดาห์** (เจ้าของตอบแล้ว — A-6) · ไม่มีรอบการรันสำเร็จภายในช่วงที่คาดหวัง
- **ขั้นตอน:**
  1. จำลองไม่มีรอบสำเร็จภายในช่วงที่คาดหวัง (ตามความถี่ **รายสัปดาห์** — เจ้าของตอบแล้ว 2026-12-24)
  2. ตัวตรวจ Stale เทียบรอบสำเร็จล่าสุด vs ความถี่ที่กำหนด (รายสัปดาห์)
  3. ถ้าเกินเกณฑ์ → สร้าง Alert ประเภท `stale`
  4. ตรวจว่า Alert แสดงใน Banner + Freshness Bar + Health
- **Expected Result:**
  - Alert "ข้อมูลไม่สด" ถูกส่ง (AC-MON-03, FR-MON-03, BR-RPA-03 ง, BO-3)
  - เกณฑ์ Stale ผูกกับความถี่ที่กำหนด (เปลี่ยนความถี่ → เปลี่ยนเกณฑ์ตามด้วย) — **รายสัปดาห์** (เจ้าของตอบแล้ว)
  - **ความถี่ค่าเริ่มต้น = รายสัปดาห์** (เจ้าของตอบแล้ว 2026-12-24, Item #98 — OQ-R5)
- **อ้างอิง:** AC-MON-03, FR-MON-03, BR-RPA-03 (ง), BO-3, A-6, OQ-R5 (ปิด — เจ้าของตอบแล้ว 2026-12-24, Item #98), G-M1

### TS-MON-04 — Alert เมื่อ Data Validation ล้มเหลว

- **หมวด/ระดับ:** Monitoring · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** Data Validation ล้มเหลว (ฟิลด์ขาด/โครงสร้างไม่ตรง)
- **ขั้นตอน:**
  1. จำลอง RPA รับข้อมูลไม่ผ่าน Schema Validation
  2. ตรวจว่า Alert ถูกส่ง (ประเภท `validation`)
  3. ตรวจว่า **ไม่เก็บข้อมูลเสีย** (คงข้อมูลดีล่าสุด)
  4. ตรวจว่า Alert แสดงใน Banner + Run Log + Health
- **Expected Result:**
  - Alert ถูกส่ง + ไม่เก็บข้อมูลเสีย (AC-MON-04, FR-MON-04, BR-RPA-04)
  - last-good-data คงอยู่
  - Alert แสดงใน Banner + Run Log + Health
- **อ้างอิง:** AC-MON-04, FR-MON-04, BR-RPA-04, G-M1

### TS-MON-05 — Run Log + Health View

- **หมวด/ระดับ:** Monitoring · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** Admin/Operator Login · มีประวัติการรัน
- **ขั้นตอน:**
  1. Admin/Operator เปิด Run Log (`/ops/runs` — S07) → เห็นประวัติการรัน, ผลลัพธ์, ความผิดพลาด
  2. Admin/Operator เปิด Health (`/ops/health` — S08) → เห็นสถานะ Session / รอบล่าสุด / ความสดของข้อมูล / Alert ค้าง
  3. Filter: `result` (success/failure/partial) · ช่วงเวลา · `runId`
  4. ตรวจว่า Viewer ถูกซ่อน (403)
- **Expected Result:**
  - Run Log + Health View ทำงาน (AC-MON-05, FR-MON-05)
  - Admin/Operator เห็นประวัติการรัน, ผลลัพธ์, ความผิดพลาด
  - Viewer ถูกซ่อน (403) — FR-VIEW-05
  - G-M2 ผ่าน
- **อ้างอิง:** AC-MON-05, FR-MON-05, FR-VIEW-05, G-M2

### TS-MON-06 — ช่องทาง Alert (ค่าปัจจุบัน = Display-only)

- **หมวด/ระดับ:** Monitoring · Integration
- **สถานะ:** ✅ รันได้ทันที (Display-only เป็นเป้าหมายที่ Build จริงและทดสอบได้ — **FR-MON-06 ยังเปิด (เจ้าของ+IT)**: ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน))
- **Precondition:** มี Alert เกิด · OQ-UX-10 = (ข) Display-only (คอนเฟิร์มแล้ว — Renewal Warnings) · **ค่าปัจจุบันของช่องทาง Alert = Display-only** — Alert แสดงในแอปเท่านั้น (FR-MON-06 ยังเปิด (เจ้าของ+IT) — `system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6)
- **ขั้นตอน:**
  1. เมื่อ Alert เกิด → ตรวจว่าแสดงใน **Alert Banner (K05 — Header)** + Run Log (S07) + Health (S08) เท่านั้น
  2. ตรวจว่า **ค่าปัจจุบันไม่มีช่องทางภายนอก (Email/Teams)** — External channels = ทางเลือกอนาคต (FR-MON-06 ยังเปิด (เจ้าของ+IT) — ไม่บล็อกการ Implement)
  3. ตรวจว่าโครงสร้าง Display ไม่เปลี่ยน (เพิ่มช่องทางได้ในอนาคตได้ — `system-architecture.md` §4.4)
  4. ตรวจว่า Admin/Operator รับ Alert · Viewer ไม่รับ (PRD §3)
- **Expected Result:**
  - Alert แสดงในแอป (Banner + Run Log + Health) — **ค่าปัจจุบัน = Display-only** (Alert แสดงในแอป)
  - **External channels (Email/Teams) = ทางเลือกอนาคต** — FR-MON-06 ยังเปิด (เจ้าของ+IT) แต่ **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน)
  - ออกแบบให้เพิ่มช่องทางได้ในอนาคตได้โดยโครงสร้าง Display ไม่เปลี่ยน (`system-architecture.md` §4.4)
- **อ้างอิง:** AC-MON-06, FR-MON-06 (เปิด — เจ้าของ+IT · ค่าปัจจุบัน = Display-only), OQ-UX-10=(ข), `system-architecture.md` §8 ข้อ 6 + §4.4, `api-spec.md` §8 ข้อ 6

### TS-MON-07 — Display-only Alert (Viewer ไม่รับ)

- **หมวด/ระดับ:** Monitoring · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UX-10=(ข) เจ้าของคอนเฟิร์มแล้ว)
- **Precondition:** มี Alert ค้าง · OQ-UX-10 = (ข) Display-only
- **ขั้นตอน:**
  1. Admin/Operator เห็น Alert Banner (K05 — Header ทุกหน้า)
  2. Viewer **ไม่รับ Alert** — เห็นเฉพาะความสดของข้อมูล (Freshness Bar)
  3. ตรวจว่า **ไม่ออกแบบ Push Alert Center** (OQ-UX-10=(ข))
  4. ตรวจว่า เตือน "ใกล้ครบรอบ/คะแนนตกเกณฑ์" = UI warning ตาม BR-ST-03 (2 ระดับ) ไม่ใช่ Push Alert
- **Expected Result:**
  - Alert เป็น Display-only (OQ-UX-10=(ข) — เจ้าของคอนเฟิร์มแล้ว, Item #93 = Done)
  - Viewer ไม่รับ Alert (PRD §3) — เห็นเฉพาะ Freshness Bar
  - ไม่ออกแบบ Push Alert Center
  - เตือนใกล้ครบรอบ = UI warning (BR-ST-03 — 2 ระดับ OQ-UI-4=(ก))
- **อ้างอิง:** OQ-UX-10=(ข), PRD §3, FR-MON-02, BR-ST-03, OQ-UI-4=(ก)

---

## 7. Security Scenarios (TS-SEC-01..13) — ต่อ AC-SEC-01..06 + G-A1..A4

### TS-SEC-01 — ไม่ Hardcode รหัสผ่าน/TOTP Seed

- **หมวด/ระดับ:** Security · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (Code/Config Review + Secret Scan)
- **Precondition:** มี Source Code + Config ที่ Commit
- **ขั้นตอน:**
  1. Code/Config Review: ตรวจไม่มีการ Hardcode รหัสผ่าน/TOTP Seed ในโค้ดหรือ Config ที่ Commit
  2. Secret Scan ใน CI: สแกนโค้ด/Config ที่ Commit หา Secret (รหัสผ่าน/Token/Seed) ก่อน Merge
  3. ตรวจว่า Config แยก Environment — ค่าที่ไม่ลับอยู่ใน Config, ค่าลับอยู่ใน Vault เท่านั้น
- **Expected Result:**
  - ไม่มีการ Hardcode Secret (AC-SEC-01, BR-SEC-01, SEC-02)
  - Secret Scan ผ่านใน CI
  - G-A3 ผ่าน
- **อ้างอิง:** AC-SEC-01, BR-SEC-01, SEC-02, G-A3

### TS-SEC-02 — ไม่ Login ใหม่ทุกครั้งที่รัน

- **หมวด/ระดับ:** Security · Integration
- **สถานะ:** ✅ รันได้ทันที (กลไก) · 🔬 Session จริงรอ Spike S1
- **Precondition:** RPA รันตามตาราง · ใช้ Session เดิม (Persistent Profile / `storageState`)
- **ขั้นตอน:**
  1. Log/Network Inspection: การรัน RPA ไม่มีการ Login ใหม่ (ไม่มีการส่ง Credentials/MFA prompt)
  2. ตรวจว่าใช้ Session เดิม (BR-RPA-01/BR-SEC-02)
  3. ตรวจว่า RPA ตรวจ Session ตอนเริ่มรัน → ถ้าหมด = Alert + Runbook (ไม่ลอง Login ซ้ำเอง)
- **Expected Result:**
  - ไม่มีการ Login ใหม่ทุกครั้งที่รัน (AC-SEC-02, BR-SEC-02, C-1)
  - ใช้ Session เดิม
  - G-A3 ผ่าน
- **อ้างอิง:** AC-SEC-02, BR-SEC-02, BR-RPA-01, C-1, G-A3

### TS-SEC-03 — บัญชี Dedicated + บทบาท Partner Admin เท่านั้น

- **หมวด/ระดับ:** Security · Manual + Security
- **สถานะ:** 🔒 OQ-C2 ปิดแล้ว (2026-12-25 — Dedicated Account) — รอดำเนินการโดย IT สร้างบัญชี
- **Precondition:** บัญชีที่ RPA ใช้ = บัญชี Dedicated (ไม่ใช่บัญชีส่วนบุคคลของ Staff)
- **ขั้นตอน:**
  1. Account Inspection: ตรวจว่าบัญชี RPA = Dedicated (ไม่ผูกบุคคล)
  2. ตรวจว่าบทบาท = Partner Admin เท่านั้น (Least Privilege)
  3. ตรวจว่าระดับย่อยของบทบาท (Read-only?) = Unknown (U-C5) — ตรวจใน Entra/Partner Center
  4. ตรวจว่าผู้ใช้ ez-mpcs (Admin/Operator/Viewer) ไม่ผูกกับบัญชี Partner Center
- **Expected Result:**
  - บัญชี Dedicated + บทบาท Partner Admin เท่านั้น (AC-SEC-03, BR-SEC-03, BR-RPA-07, SEC-03)
  - ไม่ใช้บัญชีส่วนบุคคล (R-6/R-8 ลดลง)
  - **รอ IT สร้างบัญชี (OQ-C2 ปิดแล้ว 2026-12-25 — รอดำเนินการโดย IT)**
- **อ้างอิง:** AC-SEC-03, BR-SEC-03, BR-RPA-07, SEC-03, BR-ACC-03, OQ-C2, U-C5, G-A3

### TS-SEC-04 — ไม่ปิด MFA / ยกเว้น Conditional Access

- **หมวด/ระดับ:** Security · Manual + Security
- **สถานะ:** 🔒 OQ-C3 ปิดแล้ว (2026-12-25 — Push + Human-in-the-loop) — รอดำเนินการโดย IT/Security (นโยบาย MFA)
- **Precondition:** บัญชี RPA มี MFA · Conditional Access Policy
- **ขั้นตอน:**
  1. CA Policy Review: ตรวจไม่มีการปิด MFA / ยกเว้น Conditional Access สำหรับบัญชี RPA โดยไม่มีการอนุมัติจากทีม Security
  2. ตรวจว่าไม่ Automate การ Login (ใช้ Session Reuse → ไม่มีความจำเป็นต้องปิด MFA)
  3. ตรวจว่า MFA stays with the person (Operator ทำ MFA เมื่อ Session ตาย)
- **Expected Result:**
  - ไม่มีการปิด MFA/ยกเว้น CA โดยไม่อนุมัติ (AC-SEC-04, BR-SEC-04, SEC-04)
  - MFA stays with the person (Human-in-the-loop)
  - G-A3 ผ่าน
- **อ้างอิง:** AC-SEC-04, BR-SEC-04, SEC-04, OQ-C3, G-A3

### TS-SEC-05 — Session File ไม่เป็น Plain Text / ไม่อยู่ใน Repo

- **หมวด/ระดับ:** Security · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (File/Repo Inspection)
- **Precondition:** Session File ถูกเก็บ (Persistent Profile / `storageState`)
- **ขั้นตอน:**
  1. File/Repo Inspection: ตรวจว่า Session File ไม่ถูกเก็บเป็น Plain Text / ไม่อยู่ใน Repo
  2. ตรวจว่า Encryption at Rest + ACL (เฉพาะ Process ที่รัน RPA เข้าถึงได้)
  3. ตรวจว่า `.gitignore` + Secret Scan ป้องกันการ Commit
- **Expected Result:**
  - Session File ไม่เป็น Plain Text / ไม่อยู่ใน Repo (AC-SEC-05, BR-SEC-05, SEC-01)
  - Encryption at Rest + ACL (BR-ACC-05)
  - G-A3 ผ่าน
- **อ้างอิง:** AC-SEC-05, BR-SEC-05, SEC-01, BR-ACC-05, G-A3

### TS-SEC-06 — ไม่ใช้ AADInternals ใน Production

- **หมวด/ระดับ:** Security · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (Dependency/Code Review)
- **Precondition:** มี Source Code + Dependencies
- **ขั้นตอน:**
  1. Dependency/Code Review: ตรวจไม่มีการนำ AADInternals (หรือโมดูลคล้ายกัน) มาใช้ใน Production
  2. ตรวจว่า AADInternals ใช้เป็นหลักฐานการมีอยู่ของ Internal API เท่านั้น (ไม่ใช่เครื่องมือ Production)
- **Expected Result:**
  - ไม่มีการใช้ AADInternals ใน Production (AC-SEC-06, BR-SEC-06, SEC-05, C-6)
  - G-A3 ผ่าน
- **อ้างอิง:** AC-SEC-06, BR-SEC-06, SEC-05, C-6, G-A3

### TS-SEC-07 — RBAC 403 ฝั่ง Server (บังคับจริง)

- **หมวด/ระดับ:** Security · Security + E2E
- **สถานะ:** ✅ รันได้ทันที (Permission Matrix นิยามแล้ว)
- **Precondition:** ทุก Endpoint ตรวจบทบาทฝั่ง Server
- **ขั้นตอน:**
  1. ทดสอบทุก Endpoint กลุ่ม B (Admin & Ops): `/api/ops/*`, `/api/alerts*`, `/api/admin/*`
  2. Viewer → **403 จริง** (ไม่แค่ซ่อน)
  3. Operator → `/api/admin/*` = 403 · `/api/ops/*` = ✓
  4. ตรวจว่า Client นำไป S11 `/403?from=`
  5. ตรวจว่า **ไม่ Logout / ไม่บล็อกทั้งระบบ**
- **Expected Result:**
  - RBAC 403 ฝั่ง Server บังคับจริง (G-A2, AC-VIEW-05, `api-spec.md` §4)
  - ซ่อนเมนูเป็นเพียง UX ไม่ใช่การควบคุมสิทธิ์
  - ไม่ Logout/ไม่บล็อกทั้งระบบ
- **อ้างอิง:** AC-VIEW-05, FR-VIEW-05, BR-ACC-02, G-A2, `api-spec.md` §4

### TS-SEC-08 — Open Redirect Guard (`?next=` ของ OIDC Callback)

- **หมวด/ระดับ:** Security · Security + E2E
- **สถานะ:** ✅ รันได้ทันที (นิยามใน `security-requirements.md` §5.2 + `api-spec.md` §2.3 แล้ว)
- **Precondition:** S01 = ปุ่ม "Login ด้วย Microsoft" (OIDC) · `?next=` ถูกเก็บก่อน redirect ออกไป Entra แล้วใช้ตอน callback กลับ (`api-spec.md` §2.3)
- **ขั้นตอน:**
  1. ทดสอบ `?next=` กับ **Relative Path ภายในโดเมน** (เช่น `/ops/runs`) → เริ่ม OIDC Flow → หลัง callback กลับ Entra → **Redirect ไปหน้านั้นได้** (ถ้าผู้ใช้มีสิทธิ์จาก Claim/Group)
  2. ทดสอบ `?next=` กับ **Absolute URL / External Domain** (เช่น `https://evil.com`) → **ไม่รับ** (ปฏิเสธ — ไม่เก็บเป็นเป้าหมาย)
  3. ทดสอบ `?next=` กับหน้าที่ผู้ใช้ **ไม่มีสิทธิ์** → หลัง callback ไป `/` หรือ `/403` (ไม่เปิดเผยว่าในหน้านั้นมีอะไร)
  4. ทดสอบ `?next=` ที่ถูก **แก้ไข/Inject ระหว่าง OIDC Flow** (เช่น เปลี่ยนค่าใน state/URL ก่อน callback) → callback ตรวจซ้ำ · ไม่ Redirect ออกนอกโดเมน
  5. ตรวจว่า `/403` ไม่เปิดเผยว่าในหน้านั้นมีอะไร
  6. ตรวจว่า **ไม่มี Session สร้าง** ถ้า `?next=` ไม่ผ่าน Guard (ผู้ใช้ยังต้อง Login ใหม่)
- **Expected Result:**
  - `next` ต้องเป็น Route ภายในที่ผู้ใช้มีสิทธิ์จริงเท่านั้น (SEC — `security-requirements.md` §5.2)
  - **ยังใช้ได้กับ `?next=` ของ OIDC callback** — เก็บเป้าหมายก่อน redirect ออกไป Entra แล้วใช้ตอน callback กลับ
  - ไม่รับ Absolute URL/External Domain · ตรวจซ้ำตอน callback
  - ไม่เปิดเผยการมีอยู่ของข้อมูล
- **อ้างอิง:** `security-requirements.md` §5.2, `api-spec.md` §2.3, `screen-inventory.md` S01/S11, `sitemap.md` §3–§4

### TS-SEC-09 — ไม่มีการเก็บ Credentials ใน DB (G-A4 · SEC-08 ตรงตามตัวอักษร)

- **หมวด/ระดับ:** Security · Security + Manual
- **สถานะ:** ✅ รันได้ทันที (DB Inspection) · **OQ-4 = SSO Entra ID → SEC-08 ตรงตามตัวอักษร** (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB เลย — `security-requirements.md` §5.1)
- **Precondition:** 11 ตารางใน DB · Credentials/Session ของ RPA → Credential Vault (แยก) · Auth = SSO Entra ID (OIDC)
- **ขั้นตอน:**
  1. DB Inspection: ตรวจ 11 ตาราง — ไม่มีการเก็บ Credentials/Session/รหัสผ่าน/TOTP Seed ใด ๆ
  2. ตรวจว่า `user` table **ไม่มีรหัสผ่าน/TOTP ของผู้ใช้เลย** (OIDC — Credentials ทั้งหมดอยู่ที่คุณ Entra ID) และไม่มี Credentials ของ Partner Center
  3. ตรวจว่าไม่มีตาราง/คอลัมน์ `password`, `password_hash`, `totp_seed`, `secret` ที่เก็บค่าจริง (ตรวจ Schema + ตัวอย่างข้อมูล)
  4. ตรวจว่า Session File ของ RPA อยู่ใน Credential Vault (แยก) ไม่ใช่ DB
  5. ตรวจว่า Internal API ไม่เก็บ Credentials ใน DB
  6. ตรวจว่า `GET /api/auth/session` / Claim ที่เก็บใน Session มีแต่ **Identifier** (oid/object id, email, name, role) — ไม่มีการเก็บ Token/d รหัสผ่าน
- **Expected Result:**
  - ไม่มีการเก็บ Credentials ใน DB (AC-DATA-07, FR-DATA-07, BR-DATA-05, G-A4)
  - **ไม่มีรหัสผ่าน/TOTP ของผู้ใช้ในแอป/DB เลย** (SEC-08 ตรงตามตัวอักษร — OQ-4 = SSO Entra ID · ไม่ต้องการตีความเพิ่มเติม)
  - Credentials ของ RPA → Secret Store แยก
  - R-7 ลดลง
- **อ้างอิง:** AC-DATA-07, FR-DATA-07, BR-DATA-05, G-A4, SEC-08, `security-requirements.md` §5.1, R-7

### TS-SEC-10 — Least Privilege: บัญชี RPA

- **หมวด/ระดับ:** Security · Manual + Security
- **สถานะ:** 🔒 OQ-C2 ปิดแล้ว (2026-12-25 — บัญชี Dedicated) — รอดำเนินการโดย IT · U-C5 (ระดับย่อยของบทบาท)
- **Precondition:** บัญชี RPA = Dedicated Service Account
- **ขั้นตอน:**
  1. ตรวจว่าบัญชี RPA = Dedicated (ไม่ผูกบุคคล — ลด R-6/R-8)
  2. ตรวจว่าบทบาท = Partner Admin เท่านั้น (ไม่ให้อีกบทบาท)
  3. ตรวจว่าระดับย่อยของบทบาท (Read-only?) = Unknown (U-C5)
  4. ตรวจว่า IP คงที่ (ลดความเสี่ยงถูกบล็อก — R-1)
  5. ตรวจว่าไม่ Automate Login + Read-only
- **Expected Result:**
  - Least Privilege: บัญชี RPA = สิทธิ์เท่าที่จำเป็น (BR-ACC-03, SEC-03)
  - Dedicated + Partner Admin เท่านั้น
  - IP คงที่ + ไม่ Automate Login + Read-only
- **อ้างอิง:** BR-ACC-03, SEC-03, BR-RPA-07, OQ-C2, U-C5, R-1

### TS-SEC-11 — Error Message ไม่เปิดเผยข้อมูลภายใน

- **หมวด/ระดับ:** Security · Security + E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** S01 (ปุ่ม "Login ด้วย Microsoft" — OIDC) + S11 `/403` + API Error + OIDC Callback
- **ขั้นตอน:**
  1. **OIDC Callback ล้มเหลว** (state ไม่ตรง / แลก Token ไม่สำเร็จ / `error` จาก Entra เช่น `access_denied`) → ข้อความไม่ระบุสาเหตุละเอียด (ไม่เปิดเผยว่าบัญชีถูก/ผิด, ไม่เปิดเผยเหตุผลที่ Microsoft ปฏิเสธ)
  2. S11 `/403` → ไม่เปิดเผยว่าในหน้านั้นมีอะไร
  3. API Error → ข้อความไม่เปิดเผยรายละเอียดภายใน (`api-spec.md` §1 — Error format)
  4. ตรวจว่า **ไม่มี Stack Trace / รายละเอียดภายใน** ปรากฏในหน้า Error ที่ผู้ใช้เห็น
- **Expected Result:**
  - Error message ไม่เปิดเผยข้อมูลภายใน (SEC — `security-requirements.md` §5.2)
  - S01/S11/Callback ไม่เปิดเผยสาเหตุ/ข้อมูล
- **อ้างอิง:** `security-requirements.md` §5.2, `screen-inventory.md` S01/S11, `api-spec.md` §1/§2.3, TS-VIEW-11

### TS-SEC-12 — Internal API Access Control

- **หมวด/ระดับ:** Security · Security
- **สถานะ:** ✅ รันได้ทันที (กลไก) · 🔒 ระดับการยืนยันตาม OQ-C7 (ทีม Security)
- **Precondition:** Internal API (`POST /api/internal/runs` / `snapshot` / `alerts`) — RPA Worker เขียนข้อมูล
- **ขั้นตอน:**
  1. ตรวจว่า Internal API เข้าถึงได้เฉพาะจากเครื่อง RPA (Network ACL / Service Token)
  2. ตรวจว่า Public API (Viewer) เรียก Internal API ไม่ได้
  3. ตรวจว่าระดับการยืนยันตาม OQ-C7/ทีม Security
- **Expected Result:**
  - Internal API แยกจาก Public API (ความลับ/สิทธิ์)
  - เข้าถึงได้เฉพาะจากเครื่อง RPA
  - **ระดับการยืนยัน = รอทีม Security (OQ-C7)**
- **อ้างอิง:** `api-spec.md` §7, OQ-C7, SEC-07

### TS-SEC-13 — Audit Log การเข้าถึงข้อมูลละเอียดอ่อน

- **หมวด/ระดับ:** Security · Security + Manual
- **สถานะ:** 🔒 รอทีม Security (OQ-C7 — ระดับ Audit)
- **Precondition:** ตาราง `audit_log` (SEC-07, BR-ACC-04)
- **ขั้นตอน:**
  1. ตรวจว่ามีการบันทึกการเข้าถึงข้อมูลละเอียดอ่อน (ใคร/เมื่อไร/งานอะไร)
  2. ตรวจว่า `audit_log` มี: actor, action, target, timestamp, run_id
  3. ตรวจว่ารองรับ **ทั้งสองระดับ** (OQ-C7):
     - (ก) เบา (Log การใช้งาน Secret)
     - (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ)
  4. **ระดับ = รอทีม Security (OQ-C7)**
- **Expected Result:**
  - Audit Log บันทึกการเข้าถึงข้อมูลละเอียดอ่อน (SEC-07, BR-ACC-04)
  - ตาราง `audit_log` รองรับทั้งสองระดับ
  - **ระดับ Audit = รอทีม Security (OQ-C7)**
- **อ้างอิง:** SEC-07, BR-ACC-04, OQ-C7, `database-erd.md` §4.3

---

## 8. UI/UX Scenarios (TS-UI-01..12) — มาตรฐาน §1.3/§7 (บังคับ)

> **หมายเหตุ:** มาตรฐานการแสดงผลสถานะ/คะแนน (`screen-inventory.md` §1.3 + `design-system.md` §7) เป็น **ข้อกำหนดจากสเปค (บังคับ)** ไม่ใช่ข้อเสนอ — ทุกหน้าที่แสดงสถานะ/คะแนนต้องทำตาม (G-D4 + Phase 6 QA)

### TS-UI-01 — Freshness Bar ทุกหน้าข้อมูล

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ทุกหน้าข้อมูล (S02–S06) มี Freshness Bar (K01/K07)
- **ขั้นตอน:**
  1. เปิดทุกหน้าข้อมูล (S02–S06) → ตรวจว่า Freshness Bar แสดง
  2. ตรวจว่าแสดง "อัปเดตล่าสุดเมื่อ {เวลา}" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง)
  3. ตรวจว่า เด่นขึ้นเมื่อสถานะล้มเหลว/ค้าง (OQ-UX-8=(ข))
  4. ตรวจว่า ยังไม่มีการอัปเดต → แสดง "ยังไม่มีการอัปเดต" (OQ-UX-7=(ก))
- **Expected Result:**
  - Freshness Bar ทุกหน้าข้อมูล (FR-VIEW-07, BR-DATA-04, AC-VIEW-07, SC-5)
  - "อัปเดตล่าสุดเมื่อ" + สถานะ RPA ชัดเจน
  - เด่นเมื่อล้มเหลว/ค้าง · ยังไม่มีการอัปเดต =เทา
- **อ้างอิง:** FR-VIEW-07, BR-DATA-04, AC-VIEW-07, SC-5, OQ-UX-7=(ก), OQ-UX-8=(ข), K01/K07

### TS-UI-02 — Alert Banner (Display-only)

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UX-10=(ข) + OQ-UX-4=(ก))
- **Precondition:** มี Alert ค้าง · OQ-UX-10 = (ข) Display-only · OQ-UX-4 = (ก) Banner ค้างบน Header
- **ขั้นตอน:**
  1. Admin/Operator เห็น Alert Banner (K05 — Header ทุกหน้า) เมื่อมี Alert ค้าง
  2. ตรวจว่า Alert Banner แสดงประเภท (Session/Failure/Stale/Validation) + ลิงก์ Runbook (ถ้ามี)
  3. ตรวจว่า **ไม่ออกแบบ Push Alert Center** (OQ-UX-10=(ข))
  4. ตรวจว่า Viewer ไม่เห็น Alert Banner (ไม่รับ Alert)
  5. ตรวจว่า Alert ปิด/รับทราบได้ (`POST /api/alerts/:alertId/ack`)
- **Expected Result:**
  - Alert Banner ค้างบน Header (Admin/Operator) — Display-only (OQ-UX-10=(ข), OQ-UX-4=(ก))
  - ไม่ออกแบบ Push Alert Center
  - Viewer ไม่เห็น Alert
  - Alert ปิดได้ (ถ้าไม่ปิด จะค้างบน Banner)
- **อ้างอิง:** OQ-UX-10=(ข), OQ-UX-4=(ก), K05, FR-MON-01..04, PRD §3

### TS-UI-03 — Empty State

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UX-7=(ก))
- **Precondition:** ระบบใหม่ยังไม่เคย Scrape (ตารางว่าง) หรือ RPA ล้มเหลวแล้วไม่มีข้อมูลเลย
- **ขั้นตอน:**
  1. เปิดหน้าข้อมูลที่ยังไม่มีข้อมูล (S02–S06)
  2. ตรวจว่าแสดง Empty State (K06) + ข้อความ + คำแนะนำ (เช่น "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล")
  3. ตรวจว่า Freshness แสดง "ยังไม่มีการอัปเดต" (OQ-UX-7=(ก))
  4. ตรวจว่า S04 (ไม่พบรายการตรงเงื่อนไข) → Empty + ปุ่มล้าง Filter
- **Expected Result:**
  - Empty State + ข้อความ + คำแนะนำ (K06, OQ-UX-7=(ก))
  - Freshness "ยังไม่มีการอัปเดต"
  - S04 Empty + ปุ่มล้าง Filter
- **อ้างอิง:** OQ-UX-7=(ก), K06, `screen-inventory.md` §1.2 (Empty)

### TS-UI-04 — Stale Banner (เด่นเมื่อข้อมูลไม่สด)

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UX-8=(ข))
- **Precondition:** ข้อมูลไม่สด (RPA ล้มเหลว/ค้าง) · OQ-UX-8 = (ข) Banner เมื่อล้มเหลว/ค้าง
- **ขั้นตอน:**
  1. จำลอง RPA ล้มเหลว/ค้าง (ข้อมูลไม่สด)
  2. ตรวจว่า Freshness Bar เด่นขึ้น (สี/สัญลักษณ์)
  3. ตรวจว่า Alert Banner แสดง (Admin/Operator) ประเภท `stale`
  4. ตรวจว่า Viewer เห็น Freshness Bar เด่น (ไม่รับ Alert แต่เห็นความสด)
- **Expected Result:**
  - Freshness Bar เด่นเมื่อล้มเหลว/ค้าง (OQ-UX-8=(ข))
  - Alert Banner แสดง (Admin/Operator)
  - Viewer เห็น Freshness Bar เด่น
- **อ้างอิง:** OQ-UX-8=(ข), FR-VIEW-07, FR-MON-03, K01/K05

### TS-UI-05 — มาตรฐานสถานะ/คะแนน (§1.3/§7 — บังคับ)

- **หมวด/ระดับ:** UI/UX · E2E + Manual
- **สถานะ:** ✅ รันได้ทันที (มาตรฐานบังคับ นิยามแล้ว)
- **Precondition:** มาตรฐานการแสดงผลสถานะ/คะแนน (`screen-inventory.md` §1.3 + `design-system.md` §7 — บังคับ)
- **ขั้นตอน:**
  1. ตรวจว่า **2 ป้ายสถานะแยกกัน** — Qualification Status + Renewal Status (ห้ามรวมเป็นสถานะเดียว)
  2. ตรวจว่า Qualification Status มีค่า In progress / Qualified / Enrolled → ป้ายสีตามค่า (เทา/เหลือง/เขียว) + ข้อความ + สัญลักษณ์
  3. ตรวจว่า Score Card แสดงคะแนนรวม + เกณฑ์ 70 + สถานะผ่าน/ไม่ผ่าน
  4. ตรวจว่า ถ้ามี Metric = 0 → แสดง "ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70" + ระบุหมวด (ห้ามแสดงว่าผ่านเพราะคะแนนรวม)
  5. ตรวจว่า **ไม่พึ่งสีอย่างเดียว** — ทุกสถานะมี สี + สัญลักษณ์ + ข้อความ
- **Expected Result:**
  - 2 ป้ายแยกกัน (DR-02, BR-ST-02) · Qualification Status ตามค่า (BR-ST-01)
  - Score Card + เกณฑ์ 70 (BR-CS-01) · เตือน Metric=0 (BR-CS-02)
  - ไม่พึ่งสีอย่างเดียว (Accessibility)
  - G-D4 ผ่าน
- **อ้างอิง:** `screen-inventory.md` §1.3, `design-system.md` §7, BR-ST-01/02/04, BR-CS-01/02, DR-02, G-D4, K02/K03

### TS-UI-06 — เตือนใกล้ครบรอบ 2 ระดับ

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UI-4=(ก)) · 🔬 ค่า `renewal_status` จริงรอ U-UI-1
- **Precondition:** Renewal Window = 30 วัน · OQ-UI-4 = (ก) เตือน 2 ระดับ
- **ขั้นตอน:**
  1. ตรวจว่าแสดงหน้าต่างต่ออายุ (Renewal Window 30 วัน)
  2. ตรวจเตือน 2 ระดับ:
     - ภายในหน้าต่าง 30 วัน → ป้ายเหลือง "ใกล้ครบรอบ" (!)
     - ≤7 วัน → ป้ายแดง "เร่งด่วน" (!!)
  3. ตรวจว่า "Not applicable"/ปุ่มปิด → ป้ายเทา **ไม่ตีความว่าคะแนนไม่ผ่าน** (BR-ST-04)
  4. ตรวจว่าเตือนบน UI เท่านั้น (OQ-UX-10=(ข) — ไม่ Push)
- **Expected Result:**
  - Renewal Window 30 วัน แสดง (BR-ST-03)
  - เตือน 2 ระดับ: 30 วัน = เหลือง · ≤7 วัน = แดง (OQ-UI-4=(ก))
  - "Not applicable" ≠ คะแนนไม่ผ่าน (BR-ST-04)
  - เตือนบน UI เท่านั้น (ไม่ Push)
- **อ้างอิง:** BR-ST-03, BR-ST-04, OQ-UI-4=(ก), OQ-UX-10=(ข), U-UI-1, BO-3

### TS-UI-07 — Alias Display (ชื่อปัจจุบัน + ชื่อเก่า)

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** มี Specialization ที่มีชื่อเก่า-ใหม่ (Alias — DR-04)
- **ขั้นตอน:**
  1. เปิด Detail ของ Specialization ที่มี Alias → ตรวจว่าแสดงชื่อปัจจุบัน (+ ชื่อเก่าถ้ามี)
  2. ตรวจว่า List แสดงชื่อปัจจุบัน
  3. ตรวจว่าค้นหาด้วยชื่อเก่าพบรายการ (TS-VIEW-08)
- **Expected Result:**
  - Detail แสดงชื่อปัจจุบัน + ชื่อเก่าถ้ามี (DR-04, BR-RPA-06, FR-DATA-05)
  - List แสดงชื่อปัจจุบัน
  - ค้นหาด้วยชื่อเก่าพบ
- **อ้างอิง:** DR-04, BR-RPA-06, FR-DATA-05, `screen-inventory.md` §1.3

### TS-UI-08 — Retired Badge

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที (OQ-UX-6=(ข))
- **Precondition:** มี Specialization ที่ Retired (เช่น "Adoption and Change Management")
- **ขั้นตอน:**
  1. เปิด Specialization List → ตรวจว่า Retired ถูกซ่อนค่าเริ่มต้น
  2. Filter `retired=1` → ตรวจว่าแสดงพร้อมป้าย "Retired" (เทา + สัญลักษณ์ ⊘)
  3. เปิด Detail ของรายการ Retired → ตรวจว่าแสดงป้าย "Retired"
- **Expected Result:**
  - Retired ซ่อนค่าเริ่มต้น · Filter แสดงได้พร้อมป้าย "Retired" (BR-ST-08, OQ-UX-6=(ข))
  - ป้าย "Retired" (เทา + ⊘)
- **อ้างอิง:** BR-ST-08, OQ-UX-6=(ข), `screen-inventory.md` §1.3

### TS-UI-09 — เพดาน Benefits (บริบท x/5)

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** เพดาน Benefits: Azure=5 · BAp=3 · MW=3 · Security=3 (BR-ST-07)
- **ขั้นตอน:**
  1. เปิด Specialization List/Detail → ตรวจว่าแสดงบริบทเพดาน Benefits (เช่น "ได้รับ Benefits แล้ว x/5")
  2. ตรวจว่าแต่ละ Solution Area ใช้เพดานถูกต้อง
- **Expected Result:**
  - แสดงบริบทเพดาน Benefits (BR-ST-07)
  - Azure=5 · BAp=3 · MW=3 · Security=3
- **อ้างอิง:** BR-ST-07, PRD §6.5, `screen-inventory.md` §1.3

### TS-UI-10 — Accessibility (ไม่พึ่งสีอย่างเดียว)

- **หมวด/ระดับ:** UI/UX · Manual
- **สถานะ:** ✅ รันได้ทันที (หลักการทั่วไป — `design-system.md` §8)
- **Precondition:** มาตรฐาน A11y (`design-system.md` §8 — หลักการทั่วไป)
- **ขั้นตอน:**
  1. ตรวจว่าทุกสถานะมี สี + สัญลักษณ์ + ข้อความ (ไม่พึ่งสีอย่างเดียว)
  2. ตรวจว่า Screen reader อ่านป้ายสถานะได้ (`aria-label`)
  3. ตรวจว่า Freshness Bar อ่านได้ · Banner มี `role="alert"`/`status`
  4. ตรวจว่าตารางมี `scope`/`header` ที่อ่านได้ (S04/S06/S07/S10)
  5. ตรวจว่าความตรงข้าม ≥4.5:1 · Focus-visible ชัดเจน · เคารพ `prefers-reduced-motion`
- **Expected Result:**
  - ไม่พึ่งสีอย่างเดียว (สี + สัญลักษณ์ + ข้อความ)
  - Screen reader อ่านได้ · ตารางอ่านได้
  - ความตรงข้าม ≥4.5:1 · Focus-visible · prefers-reduced-motion
  - **มาตรฐานเฉพาะ (WCAG level) = Unknown (U-UI-8)** — หลักการทั่วไป
- **อ้างอิง:** `design-system.md` §8, U-UI-8, U-UI-9

### TS-UI-11 — ภาษา UI (ไทย + ศัพท์ทางการอังกฤษ)

- **หมวด/ระดับ:** UI/UX · Manual
- **สถานะ:** ✅ รันได้ทันที (OQ-UI-3=(ก))
- **Precondition:** OQ-UI-3 = (ก) UI ไทย + คงศัพท์ทางการ Partner Center เป็นอังกฤษ
- **ขั้นตอน:**
  1. ตรวจว่าข้อความ UI เป็นภาษาไทย
  2. ตรวจว่าศัพท์ทางการ Partner Center (เช่น "In progress", "Qualified", "Enrolled", "Solutions Partner") คงเป็นอังกฤษ
  3. ตรวจว่า Alert message = ไทย + ศัพท์ทางการอังกฤษ (ERD §3.3)
- **Expected Result:**
  - UI ไทย + ศัพท์ทางการ Partner Center อังกฤษ (OQ-UI-3=(ก))
  - สอดคล้อง `api-spec.md` §1 (ภาษา)
- **อ้างอิง:** OQ-UI-3=(ก), `api-spec.md` §1, `design-system.md` §3

### TS-UI-12 — Loading / Error States

- **หมวด/ระดับ:** UI/UX · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** มาตรฐาน UX States (`screen-inventory.md` §1.2)
- **ขั้นตอน:**
  1. **Loading:** ตรวจว่า Skeleton/Spinner สั้น ๆ + ห้ามแสดงข้อมูลเก่าปนระหว่างโหลด
  2. **Error:** ตรวจว่า ข้อความเข้าใจได้ + ปุ่มลองใหม่ · **ห้ามพังทั้งหน้า** (G-M3)
  3. **Stale:** ตรวจว่า Freshness Bar แสดงสถานะ RPA ทุกหน้าข้อมูล
  4. ตรวจว่า `aria-busy` ระหว่างโหลด
- **Expected Result:**
  - Loading: Skeleton + ไม่ปนข้อมูลเก่า
  - Error: ข้อความ + ปุ่มลองใหม่ · ไม่พังทั้งหน้า
  - Stale: Freshness Bar แสดงสถานะ
- **อ้างอิง:** `screen-inventory.md` §1.2, G-M3, `design-system.md` §6

---

## 9. Cross-cutting Scenarios (TS-X-01..06)

### TS-X-01 — URL State / Deep-link (ทุกหน้า)

- **หมวด/ระดับ:** Cross-cutting · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ทุกหน้ามี URL Query State (`api-spec.md` §5)
- **ขั้นตอน:**
  1. ทดสอบ Deep-link + URL state ทุกหน้า (S01–S11)
  2. ตรวจว่า URL state สะท้อนสถานะ (Filter/แท็บ/ไฮไลต์)
  3. ตรวจว่า Deep-link เข้าถึงได้ตรง (ไม่บังคับทางเมนู)
  4. ตรวจว่า Server ตรวจสิทธิ์ทุก Deep-link (403 จริง)
- **Expected Result:**
  - URL state + Deep-link ทำงานทุกหน้า
  - เข้าถึงได้ตรง · Server ตรวจสิทธิ์
- **อ้างอิง:** `api-spec.md` §5, `sitemap.md` §3, BO-1/BO-5

### TS-X-02 — Error Format + HTTP Status

- **หมวด/ระดับ:** Cross-cutting · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** Error format + HTTP Status ตาม `api-spec.md` §1
- **ขั้นตอน:**
  1. ตรวจว่า Error format = `{ "error": { "code": "...", "message": "..." } }` — ข้อความไม่เปิดเผยรายละเอียดภายใน
  2. ตรวจ HTTP Status: 200 สำเร็จ · 400 ขอบเขตผิด · 401 ยังไม่ Login · 403 มีสิทธิ์แต่ไม่ได้รับ (RBAC) · 404 ไม่พบ · 409 ชนกัน (เช่น รันซ้ำ) · 422 Validation ไม่ผ่าน · 5xx ผิดปกติ
  3. ตรวจว่า 403 = RBAC (ไม่ใช่ 401)
- **Expected Result:**
  - Error format ถูกต้อง · ไม่เปิดเผยรายละเอียดภายใน
  - HTTP Status ตรงกับสถานการณ์
  - 403 = RBAC
- **อ้างอิง:** `api-spec.md` §1, AC-VIEW-05

### TS-X-03 — 403 Behavior (ไม่ Logout / ไม่บล็อกทั้งระบบ)

- **หมวด/ระดับ:** Cross-cutting · E2E
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** ผู้ใช้ถูกปฏิเสธ (403) จากหน้า/ฟังก์ชันที่จำกัด
- **ขั้นตอน:**
  1. ผู้ใช้ถูก 403 → นำไป S11 `/403?from=...`
  2. ตรวจว่า **ไม่ Logout / ไม่บล็อกทั้งระบบ** — ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้
  3. ตรวจว่า `/403` แสดงข้อความ "คุณไม่มีสิทธิ์เข้าถึงหน้านี้" + ปุ่มกลับ Overview
  4. ตรวจว่า `?from=` บอกหน้าเดิมที่พยายามเข้า (ไม่เปิดเผยว่าในหน้านั้นมีอะไร)
- **Expected Result:**
  - ไม่ Logout/ไม่บล็อกทั้งระบบ (FR-VIEW-05, `sitemap.md` §4, J9)
  - S11 แสดงข้อความ + ปุ่มกลับ · `?from=` ไม่เปิดเผยข้อมูล
- **อ้างอิง:** FR-VIEW-05, `sitemap.md` §4, J9, AC-VIEW-05

### TS-X-04 — Performance (PERF-01/02/03)

- **หมวด/ระดับ:** Cross-cutting · Integration
- **สถานะ:** 🔬 รอข้อมูลจริง (ต้องมีการรันจริง) · 🟡 เป้าหมายยังไม่กำหนด (OQ-QA-3)
- **Precondition:** ปริมาณข้อมูลเล็ก (1 องค์กร, ~32 เอ็นทิตี้ — PERF-01/03)
- **ขั้นตอน:**
  1. วัดเวลาโหลดหน้า Viewer (PERF-01 — เป้าหมายยังไม่กำหนด)
  2. วัดเวลา Scrape เสร็จภายใน 1 รอบการรัน (PERF-02)
  3. ตรวจขนาด DB เล็ก (6 Pathways + ~27 Specializations + ประวัติ — PERF-03)
- **Expected Result:**
  - เวลาโหลดหน้า + เวลา Scrape วัดได้
  - ขนาด DB เล็ก
  - **เป้าหมาย Performance = Unknown (OQ-QA-3)** — กำหนดกับทีม Implement
- **อ้างอิง:** PERF-01/02/03, OQ-QA-3

### TS-X-05 — Timezone (UTC)

- **หมวด/ระดับ:** Cross-cutting · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** เวลาเก็บ/ส่งเป็น UTC (ISO 8601) · UI แสดงตาม Zone ผู้ใช้
- **ขั้นตอน:**
  1. ตรวจว่าเวลาใน DB/API เป็น UTC (ISO 8601)
  2. ตรวจว่า UI แสดงเวลาตาม Zone ผู้ใช้
  3. ตรวจว่า Freshness Bar + Run Log แสดงเวลาถูกต้อง
- **Expected Result:**
  - เก็บ/ส่งเป็น UTC · UI แสดงตาม Zone ผู้ใช้
  - เวลาแสดงถูกต้อง
- **อ้างอิง:** `api-spec.md` §1 (เวลา)

### TS-X-06 — Concurrent Run (409)

- **หมวด/ระดับ:** Cross-cutting · Integration
- **สถานะ:** ✅ รันได้ทันที
- **Precondition:** มีรอบการรันกำลังรันอยู่ · ผู้ใช้กด Manual Run ซ้ำ
- **ขั้นตอน:**
  1. กด Manual Run ตอนมีรอบกำลังรัน → ตอบกลับ **409** (ชนกัน)
  2. ตรวจว่าไม่เกิดรอบซ้ำ (Idempotent)
  3. ตรวจว่า RPA ไม่รันซ้อนกัน
- **Expected Result:**
  - 409 เมื่อมีรอบกำลังรัน (`api-spec.md` §3.2)
  - ไม่เกิดรอบซ้ำ · ไม่รันซ้อน
- **อ้างอิง:** `api-spec.md` §3.2, BR-RPA-11, REL-02

---

## 10. Traceability Matrix (Scenario → AC → FR/BR/DR)

### 10.1 RPA (AC-RPA-01..10)

| AC | Scenario | FR | BR/DR |
|---|---|---|---|
| AC-RPA-01 (Session reuse) | TS-RPA-01, TS-RPA-F01 | FR-RPA-01 | BR-RPA-01, BR-SEC-02, C-1 |
| AC-RPA-02 (6 Pathways) | TS-RPA-02, TS-DATA-02 | FR-RPA-02 | BR-ST-01/02/05, DR-03 |
| AC-RPA-03 (Specializations) | TS-RPA-03, TS-DATA-01 | FR-RPA-03 | BR-ST-06 |
| AC-RPA-04 (Schema Validation) | TS-RPA-F03, TS-RPA-F04, TS-MON-04 | FR-RPA-04 | BR-RPA-04, FR-MON-04 |
| AC-RPA-05 (Session expired) | TS-RPA-F01, TS-MON-02 | FR-RPA-05 | BR-RPA-02, FR-MON-02 |
| AC-RPA-06 (Retry + last-good) | TS-RPA-F05, TS-RPA-F07 | FR-RPA-06 | BR-RPA-05, REL-01 |
| AC-RPA-07 (Alias mapping) | TS-RPA-04, TS-DATA-05 | FR-RPA-07 | BR-RPA-06, DR-04, BR-DATA-02 |
| AC-RPA-08 (Run metadata) | TS-RPA-05 | FR-RPA-08 | BR-RPA-10 |
| AC-RPA-09 (Read-only) | TS-RPA-06 | FR-RPA-09 | BR-RPA-09, C-5 |
| AC-RPA-10 (Scrape approach) | TS-RPA-07 | FR-RPA-10 | A-4, OQ-D3/R6 |

### 10.2 Data (AC-DATA-01..08)

| AC | Scenario | FR | BR/DR |
|---|---|---|---|
| AC-DATA-01 (2 status fields) | TS-DATA-03, TS-UI-05 | FR-DATA-01 | BR-DATA-01, DR-02, BR-ST-02 |
| AC-DATA-02 (Prerequisite + Solution Area) | TS-DATA-08 | FR-DATA-02 | BR-ST-06 |
| AC-DATA-03 (Score + breakdown) | TS-DATA-09, TS-DATA-10 | FR-DATA-03 | BR-CS-05, OQ-D4 |
| AC-DATA-04 (History snapshot) | TS-DATA-11, TS-VIEW-06 | FR-DATA-04 | BR-DATA-03, BO-4 |
| AC-DATA-05 (Alias table) | TS-DATA-05 | FR-DATA-05 | DR-04, BR-DATA-02 |
| AC-DATA-06 (Freshness timestamp) | TS-DATA-12, TS-VIEW-07 | FR-DATA-06 | SC-5 |
| AC-DATA-07 (No credentials in DB) | TS-DATA-13, TS-SEC-09 | FR-DATA-07 | BR-DATA-05, R-7 |
| AC-DATA-08 (New specialization, no schema change) | TS-DATA-14 | FR-DATA-08 | BR-ST-09 |

### 10.3 Viewer (AC-VIEW-01..08)

| AC | Scenario | FR | BR/DR |
|---|---|---|---|
| AC-VIEW-01 (Login without Partner Center) | TS-VIEW-01, TS-VIEW-11, TS-VIEW-12 | FR-VIEW-01 | BR-ACC-01, C-4, BO-1, SEC-08 |
| AC-VIEW-02 (Overview 6+3) | TS-VIEW-02 | FR-VIEW-02 | BO-2 |
| AC-VIEW-03 (Designation detail) | TS-VIEW-03 | FR-VIEW-03 | DR-02, BR-ST-02 |
| AC-VIEW-04 (Specialization list/detail) | TS-VIEW-04 | FR-VIEW-04 | BR-ST-01/06/07/08/10 |
| AC-VIEW-05 (RBAC 403) | TS-VIEW-05, TS-SEC-07 | FR-VIEW-05 | BR-ACC-02 |
| AC-VIEW-06 (History view) | TS-VIEW-06 | FR-VIEW-06 | BO-4, OQ-D6 |
| AC-VIEW-07 (Freshness display) | TS-VIEW-07, TS-UI-01 | FR-VIEW-07 | SC-5, BR-DATA-04 |
| AC-VIEW-08 (Search/filter) | TS-VIEW-08 | FR-VIEW-08 | DR-04 |

### 10.4 Monitoring (AC-MON-01..06)

| AC | Scenario | FR | BR/DR |
|---|---|---|---|
| AC-MON-01 (Alert on failure) | TS-MON-01 | FR-MON-01 | BR-RPA-03, C-2 |
| AC-MON-02 (Session alert + Runbook) | TS-MON-02 | FR-MON-02 | BR-RPA-02 |
| AC-MON-03 (Stale alert) | TS-MON-03, TS-RPA-09 | FR-MON-03 | BR-RPA-03, BO-3 |
| AC-MON-04 (Validation alert) | TS-MON-04 | FR-MON-04 | BR-RPA-04 |
| AC-MON-05 (Run Log + Health) | TS-MON-05 | FR-MON-05 | FR-VIEW-05 |
| AC-MON-06 (Alert channels) | TS-MON-06 | FR-MON-06 | OQ-UX-10=(ข) |

### 10.5 Security (AC-SEC-01..06)

| AC | Scenario | BR/DR |
|---|---|---|
| AC-SEC-01 (No hardcode) | TS-SEC-01 | BR-SEC-01, SEC-02 |
| AC-SEC-02 (No re-login) | TS-SEC-02 | BR-SEC-02, BR-RPA-01 |
| AC-SEC-03 (Dedicated account) | TS-SEC-03, TS-SEC-10 | BR-SEC-03, BR-RPA-07 |
| AC-SEC-04 (No MFA/CA disable) | TS-SEC-04 | BR-SEC-04 |
| AC-SEC-05 (Session file encrypted) | TS-SEC-05 | BR-SEC-05, SEC-01 |
| AC-SEC-06 (No AADInternals) | TS-SEC-06 | BR-SEC-06, C-6 |

### 10.6 Gates (G-S/G-D/G-A/G-M)

| Gate | Scenario |
|---|---|
| G-S1 (Session age) | TS-RPA-01, TS-RPA-F01 |
| G-S2 (Endpoint/DOM) | TS-RPA-07 |
| G-S3 (Playwright vs Selenium) | — (เครื่องมือ) |
| G-S4 (Bot Detection) | TS-RPA-F02 |
| G-D1 (Data vs Dashboard) | TS-DATA-02, TS-DATA-03 |
| G-D2 (27 rows) | TS-DATA-01 |
| G-D3 (Alias complete) | TS-DATA-05 |
| G-D4 (Score ≥70 + Metrics >0) | TS-DATA-09, TS-UI-05 |
| G-A1 (Viewer without Partner Center) | TS-VIEW-01, TS-VIEW-11, TS-VIEW-12 |
| G-A2 (RBAC 403) | TS-VIEW-05, TS-SEC-07 |
| G-A3 ("ห้ามทำ" 6 ข้อ) | TS-SEC-01..06 |
| G-A4 (No credentials in DB) | TS-DATA-13, TS-SEC-09 |
| G-M1 (Alert 4 conditions) | TS-MON-01..04 |
| G-M2 (Run Log + Health) | TS-MON-05 |
| G-M3 (Last-good-data) | TS-RPA-F04, TS-RPA-F07 |

### 10.7 Risks (R-1..R8 — BRD §8)

| Risk | Scenario |
|---|---|
| R-1 (Account blocked) | TS-RPA-F02, TS-RPA-01 |
| R-2 (Session expired) | TS-RPA-F01, TS-MON-02 |
| R-3 (Secret leaked) | TS-SEC-05, TS-SEC-09 |
| R-4 (Bot detection/block) | TS-RPA-F02 |
| R-5 (Dashboard changed) | TS-RPA-F03, TS-RPA-F04 |
| R-6 (Operator left) | (กระบวนการ — ไม่ใช่ Technical Test) |
| R-7 (DB leaked) | TS-DATA-13, TS-SEC-09 |
| R-8 (MFA changed) | TS-RPA-F01 (Runbook), TS-MON-02 |

---

## 11. Open Questions (QA) + Unknown / Requires Validation

### 11.1 Open Questions (QA-level — ส่ง Lead/เจ้าของ)

| # | ประเด็น | ทางเลือก | ข้อดี/เสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| **OQ-QA-1** | ความไม่ตรงกัน Handoff vs ไฟล์จริง: "G-D1..D6" (ไฟล์จริงมี G-D1..D4) · "R-1..R9" (ไฟล์จริงมี R-1..R8) | (ก) ยึดตามไฟล์จริง (แนะนำ — เอกสารนี้ทำแล้ว) · (ข) เพิ่ม G-D5/D6 + R9 ถ้ามีแหล่งอ้างอิง | (ก) สอดคล้องสเปคที่รีวิวผ่านแล้ว · (ข) ต้องระบุแหล่งที่มาของ G-D5/D6/R9 | Lead | เสนอ (ก) — รอ Lead ยืนยัน |
| **OQ-QA-2** | การทดสอบกับ Dashboard จริง (Spike S1–S4) ใช้บัญชีทดสอบจริงหรือบัญชีที่มีอยู่? | (ก) บัญชีทดสอบ Dedicated (แนะนำ — ไม่กระทบข้อมูล Production) · (ข) บัญชีที่มีอยู่ | (ก) ปลอดภัยแต่ต้องให้ IT สร้าง · (ข) เร็วแต่เสี่ยง | เจ้าของ + IT | รอ (ตาม OQ-C2) |
| **OQ-QA-3** | ขอบเขตการทดสอบ Performance (PERF-01) — เป้าหมายยังไม่กำหนด | (ก) กำหนดใน Phase 5/Implement · (ข) ทดสอบเชิงคุณภาพก่อน (ไม่ผูกตัวเลข) | (ก) วัดได้ชัดเจน · (ข) ไม่บล็อก | ทีม Implement | Unknown — เลื่อน |
| **OQ-QA-4** | การทดสอบ A11y — มาตรฐานเฉพาะ (WCAG level) ยังไม่กำหนด | (ก) หลักการทั่วไป (`design-system.md` §8) · (ข) กำหนด WCAG level | (ก) พอใช้ · (ข) ชัดเจนกว่า | เจ้าของ/Lead | Unknown — เลื่อน |
| **OQ-QA-5** | การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer) — Security Group/Claim ใน Entra หรือตาราง mapping ในแอป (OQ ใหม่จาก OQ-4 = SSO) | (ก) Security Group/Claim ใน Entra ID (รวมศูนย์ที่ IdP — Onboard ผ่านกลุ่ม) · (ข) ตาราง mapping ในแอป (`user.role` — ยืดหยุ่น แต่ต้องดูแลในแอป) | (ก) รวมศูนย์ + ลดความซ้ำซ้อน · (ข) ไม่ขึ้นกับ Entra แต่แบ่งการดูแล · **กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์** | ทีม Implement/IT | เปิด — เลื่อนทีม Implement/IT (ไม่กระทบขอบเขตธุรกิจ — `api-spec.md` §8 ข้อ 10) |

### 11.2 Unknown / Requires Validation (จากสเปค — กระทบการทดสอบ)

| # | ประเด็น | วิธีตรวจสอบ | กระทบ Scenario |
|---|---|---|---|
| **U-D1** | จำนวน/ชื่อ Specializations จริง (~27) | Login บัญชีจริง → นับ | TS-DATA-01 |
| **U-D2/U-D3** | Endpoint JSON / โครงสร้าง DOM จริง | Spike S2 (G-S2) + DevTools | TS-RPA-07, TS-RPA-F03 |
| **U-D5** | Capability Score แสดงรายหมวดใน Dashboard จริงไหม | บัญชีจริง | TS-DATA-10 |
| **U-R2/C1** | อายุ Session จริง | Spike S1 (G-S1) | TS-RPA-01, TS-RPA-F01 |
| **U-C2/U-D7** | Bot Detection / Rate Limit | Spike S4 (G-S4) | TS-RPA-F02 |
| **U-C6** | "Persistent browser session" policy เปิดไหม | ถาม IT | อายุ Session |
| **U-D8** | Locale ของ Dashboard (Scrape ภาษาไหน) | เทียบ 2 Locale | TS-RPA-02/03 |
| **U-UI-1** | ค่า `renewal_status` จริง | ยืนยันกับ Dashboard จริง | TS-DATA-03, TS-UI-06 |
| **U-C5** | บทบาท "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full | ตรวจใน Entra / Partner Center | TS-SEC-03, TS-SEC-10 |
| **U-UI-8** | มาตรฐาน A11y เฉพาะ (WCAG level) | กำหนดกับเจ้าของ/Lead | TS-UI-10 |

### 11.3 OQ ที่รอการตัดสินใจ (จาก Phase 1–5 — อย่าตัดสินใจแทนเจ้าของ)

**รอเจ้าของ (Item #98 = Needs you):**
- **OQ-C5/C6** (Operator สำรอง / ความเสี่ยง R-4) → แผนสำรอง
- **OQ-R4** (AI Browser Agent) → ไม่บล็อกการทดสอบ
- **FR-MON-06** (ช่องทาง Alert ภายนอก — เจ้าของ+IT) → TS-MON-06 — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6, `prd.md`)

**รอทีม Implement/IT (ไม่กระทบขอบเขตธุรกิจ — อย่าตัดสินใจแทน):**
- **OQ-QA-5** (การจับคู่ Entra ID → บทบาทแอป — Security Group/Claim vs ตาราง mapping) → วิธีจัดสิทธิ์ผู้ใช้ทดสอบ, ตาราง `user`/`role` (`api-spec.md` §8 ข้อ 10)
- **เงื่อนไข App Registration/Permissions ใน Entra ID** (Client ID/Secret, Redirect URI, Scope — Single Tenant) → IT/Entra จัดเตรียมก่อนทดสอบ OIDC (`api-spec.md` §2.2)

**รอ Security/IT:**
- **OQ-C7** (ระดับ Audit) → TS-SEC-12/13
- **OQ-UX-9** (Runbook = Wiki — สมมติฐานทำงาน) → TS-MON-02

**คอนเฟิร์มแล้ว ใช้ต่อ (ไม่เปิดซ้ำ):** **OQ-4/OQ-UX-3 = SSO Entra ID (OIDC)** (เจ้าของ 2026-12-24, Item #98 — SEC-08 ตรงตามตัวอักษร) · **OQ-R5 = ความถี่ Scrape รายสัปดาห์** (เจ้าของ 2026-12-24, Item #98) · **OQ-D4 = เก็บรายหมวด** (เจ้าของ 2026-12-24, Item #98) · **OQ-D5 = Requirements ใน DB** (เจ้าของ 2026-12-24, Item #98) · **OQ-D6 = Snapshot รายวัน** (เจ้าของ 2026-12-24, Item #98) · **OQ-UX-1 = Operator รันได้ (เปิด)** (เจ้าของ 2026-12-24, Item #98) · **OQ-C1 = Azure VM · OQ-C2 = Dedicated Service Account · OQ-C3 = Push + Human-in-the-loop · OQ-C4 = Azure Key Vault** (เจ้าของ 2026-12-25, Item #98 — ตามข้อเสนอ; เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี + บทบาท Partner Admin · นโยบาย MFA) · OQ-UX-10=(ข) Display-only · DR-01 org-only · DR-05 RPA route · OQ-UI-1..5 (ทุกข้อ (ก)) · OQ-UX-1..8

---

## 12. สรุป

### 12.1 จำนวน Scenario ตามกลุ่ม

| กลุ่ม | จำนวน | รันได้ทันที | รอ Spike | รอเจ้าของ | รอ IT/Security |
|---|---|---|---|---|---|
| RPA Failure (TS-RPA-F) | 8 | 5 | 3 | 0 | 0 |
| RPA Normal (TS-RPA) | 9 | 5 | 4 | 0 | 0 |
| Data (TS-DATA) | 17 | 15 | 2 | 0 | 0 |
| Viewer (TS-VIEW) | 12 | 12 | 0 | 0 | 0 |
| Monitoring (TS-MON) | 7 | 7 | 0 | 0 | 0 |
| Security (TS-SEC) | 13 | 9 | 0 | 0 | 4 |
| UI/UX (TS-UI) | 12 | 12 | 0 | 0 | 0 |
| Cross-cutting (TS-X) | 6 | 5 | 1 | 0 | 0 |
| **รวม** | **84** | **70** | **10** | **0** | **4** |

> **หมายเหตุ:** บาง Scenario มีสถานะผสม (เช่น ✅+🔬) — นับในคอลัมน์ "รันได้ทันที" เมื่อกลไกหลักรันได้ทันที · **อัปเดต 2026-12-24 (รอบ 2):** เจ้าของตอบ OQ ทั้ง 5 แล้ว (Item #98) — OQ-R5 = รายสัปดาห์ · OQ-D4 = เก็บรายหมวด · OQ-D5 = Requirements ใน DB · OQ-D6 = Snapshot รายวัน · OQ-UX-1 = Operator รันได้ (เปิด) → **🟡 (รอเจ้าของ) = 0 ทุกกลุ่ม** · TS-RPA-08/09, TS-DATA-10/11/16, TS-VIEW-03/04/06, TS-MON-03/06 → ✅ · 🟡 ที่เหลือ (TS-VIEW-01 role mapping = OQ-QA-5, TS-X-04 perf target = OQ-QA-3) เป็นของทีม Implement/IT ไม่ใช่มุมมองเจ้าของ · **FR-MON-06 ยังเปิด (เจ้าของ+IT)** — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) → TS-MON-06 ยังนับ ✅ (Display-only เป็นเป้าหมายที่ Build จริงและทดสอบได้) ตัวเลขในตารางนี้ไม่เปลี่ยน

### 12.2 คำแนะนำสำหรับทีม Implement (เริ่มส่วนที่พร้อมก่อน)

1. **เริ่มได้ทันที (70 Scenario):** **OIDC Login Flow (S01 → redirect Entra → callback → session)** · RBAC 403 · มาตรฐานสถานะ/คะแนน (§1.3/§7) · Display-only Alert · Last-good-data (Transactional per-run) · Retry/Backoff/Idempotent · Open Redirect Guard (บน `?next=` ของ OIDC callback) · Data Model (2 สถานะ, Alias, Prerequisite) · Error handling · Deep-link/URL state · Freshness Bar · Empty State · **Stale Detection (รายสัปดาห์ — OQ-R5)** · **คะแนนรายหมวด (`capability_score_breakdown` — OQ-D4)** · **Requirements ใน DB (OQ-D5)** · **Snapshot รายวัน (`snapshot` + `setting.retention_days` — OQ-D6)** · **Operator Manual Run (`operatorCanRun` = เปิด — OQ-UX-1)**
2. **~~เริ่มได้แต่ต้องยืนยันก่อน~~ → เจ้าของตอบ OQ ทั้ง 5 แล้ว (2026-12-24, Item #98):** ไม่เหลือ 🟡 (รอเจ้าของ) — OQ-R5/D4/D5/D6/UX-1 ปิดทั้งหมด · **FR-MON-06 ยังเปิด (เจ้าของ+IT)** แต่ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน)
3. **รอ Spike + บัญชีจริง (10 Scenario):** Session Reuse · การรับข้อมูลจริงจาก Dashboard · Bot Detection · Endpoint จริง
4. **รอ IT/Security (4 Scenario):** บัญชี Dedicated (OQ-C2) · MFA method (OQ-C3) · Audit level (OQ-C7) · Runbook (OQ-UX-9)
5. **เงื่อนไขที่ต้องจัดเตรียมก่อนทดสอบ OIDC (IT/Entra):** App Registration (Client ID/Secret, Redirect URI/Callback, Scope — Single Tenant) · ผู้ใช้ทดสอบ = บัญชี Entra ID ใน Test Tenant (Provision ผ่าน Entra — ไม่มี Invite ในแอป) · การจับคู่ Entra ID → บทบาทแอป (OQ-QA-5 — Implement/IT นิยาม; กระทบตาราง `user`/`role`)

### 12.3 ความเชื่อมโยงกับ `test-strategy.md`

- **ระดับการทดสอบ:** Spike (G-S1..S4) → Integration (RPA→DB→API) → System (S01–S11) → Acceptance (Gates)
- **ลำดับความสำคัญ:** P0 = R-1/R-2/R-4/R-5 (RPA failure/bot/blocked) → TS-RPA-F01..F04, TS-RPA-F02
- **Entry/Exit Criteria + Defect Severity** → `test-strategy.md` §8–§9
- **สภาพแวดล้อม + ข้อมูลทดสอบ** → `test-strategy.md` §5

---

## 13. Lead Review Decisions (ลีด - หอยคุง · 2026-12-24)

> รีวิวโดย Lead เทียบกับไฟล์จริงทุกเฟส + Traceability Matrix (§10) — **ผลรีวิว: ผ่าน (Pass)**

| # | ประเด็น | คำตัดสิน Lead | เหตุผล |
|---|---|---|---|
| 1 | **OQ-QA-1** (Handoff ระบุ "G-D1..D6" / "R-1..R9" แต่ไฟล์จริงมี G-D1..D4 / R-1..R8) | **(ก) ยึดตามไฟล์จริง** | ตรวจแล้ว: `acceptance-criteria.md` มี G-D1..D4 · `brd.md` §8 มี R-1..R8 — Handoff มีพิมพ์ผิด QA ยึดไฟล์จริงถูกต้อง |
| 2 | จำนวน Scenario = **84** (ไฟล์ §12.1) | ยึดตามไฟล์ | ข้อความส่งมอบระบุ 82 — ไฟล์เพิ่ม TS-VIEW-11/12 หลัง OQ-4 ปิด ( OIDC) |
| 3 | **OQ ที่เจ้าของตอบแล้ว (Item #98, 2026-12-24):** OQ-R5 = **รายสัปดาห์** · OQ-D4 = **เก็บรายหมวด** · OQ-D5 = **Requirements ใน DB** · OQ-D6 = **Snapshot รายวัน** · OQ-UX-1 = **Operator รันได้ (เปิด)** | **OQ ทั้ง 5 ปิด** — Scenario ที่ติด 🟡 ให้อัปเดตสถานะเป็น ✅ (กลไกนิยามแล้ว) | TS-DATA-10 (คะแนนรายหมวด → สร้างตาราง `capability_score_breakdown`) · TS-DATA-11/16 (Snapshot รายวัน → ตาราง `snapshot` + `setting.retention_days`) · TS-RPA-08 (Operator รันได้) · TS-RPA-09/TS-MON-03 (Stale = รายสัปดาห์) · TS-MON-06 (Alert = display-only ตาม OQ-UX-10=(ข) — ไม่มีช่องทางภายนอก) |
| 4 | **OQ-QA-5** (Entra ID → บทบาทแอป) | รับเป็น OQ ใหม่ — เลื่อนทีม Implement/IT | ตรงกับ `api-spec.md` §8 ข้อ 10 + `database-erd.md` §7 ข้อ 7 — ไม่บล็อก Scope ธุรกิจ |
| 5 | OQ ที่ยังเปิด (ไม่บล็อก Blueprint) | OQ-C1/C2/C3 (ที่รัน/บัญชี/MFA — เจ้าของ+IT) · OQ-C5/C6 · OQ-R4 · OQ-C7 · OQ-UX-9 | ตาม §11.3 — ส่งทีม Implement/IT + เจ้าของเมื่อพร้อม |

> **Addendum (2026-12-24 — FR-MON-06 fix, หลังรีวิวปิด Item #102):** เหตุผลของ TS-MON-06 ในข้อ 3 ข้างบน ("Alert = display-only ตาม OQ-UX-10=(ข) — ไม่มีช่องทางภายนอก") เป็น**บันทึกการรีวิวเดิม** — **ขอชี้แจง:** FR-MON-06 (ช่องทาง Alert ภายนอก Email/Teams) **ยังเปิด (เจ้าของ+IT)** ไม่ใช่เรื่องถูกปิดโดย OQ-UX-10=(ข) (ซึ่งเป็นเรื่อง Renewal Warnings คนละเรื่อง) · ค่าปัจจุบัน = **Display-only** (Alert แสดงในแอป) เป็นเป้าหมายที่ Build จริง · External channels = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) · สถานะ TS-MON-06 ยัง ✅ — ดูการแก้ที่ §11.3/§12.1/§12.2 + หัวข้อ TS-MON-06

> **Addendum (2026-12-25 — เจ้าของคอนเฟิร์มตามข้อเสนอ, Item #98):** OQ-C1/C2/C3 (+C4) ที่ข้อ 5 ข้างบน **ปิดแล้ว** — C1 = Azure VM · C2 = Dedicated Service Account · C3 = Push + Human-in-the-loop · C4 = Azure Key Vault · §11.3 อัปเดตแล้ว (ย้ายไป "คอนเฟิร์มแล้ว") · สถานะ TS-SEC-03/04/10 ยัง 🔒 (รอดำเนินการโดย IT: สร้างบัญชี + บทบาท Partner Admin + นโยบาย MFA) · เหลือ OQ เจ้าของ: C5/C6 · R4 · FR-MON-06

**สรุป:** 84 Scenario ครบ 8 กลุ่ม · Traceability Matrix (§10) ต่อ AC/FR/BR/DR ครบทุกเส้น · RPA Failure Scenarios (TS-RPA-F01..08) ครอบคลุมตามสเปค · OIDC flow ถูกต้อง (TS-VIEW-01/11/12 — redirect → callback → session) · **ผ่าน — ปิด Phase 6 / Blueprint Package**

---

*จบเอกสาร Test Scenarios · Phase 6 — Quality & Roadmap · ผู้จัดทำ: ถ่านจัง - ทดสอบ (QA) · 2026-12-24 · Item #99*

