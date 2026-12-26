# Acceptance Criteria — เกณฑ์การยอมรับ · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 2 — Requirements (ใช้ต่อใน **Phase 6 — Quality & Roadmap**) |
| **ผู้จัดทำ** | คิด - กาจัง (BusinessAnalyst) |
| **วันที่** | 2026-12-24 |
| **Item** | #76 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` §4–§6 (FR-*), `02-requirements/business-rules.md` (BR-*, DR-*), `02-requirements/brd.md` §5–§7 (DR/A/C/SC), `01-research/rpa-tooling-research.md` §6.3 (Spike) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · **ไม่มี Source Code** · ทุกเกณฑ์ทดสอบได้ (วัดผลได้จริง) · รูปแบบ **Given / When / Then** · อ้างอิงข้อกำหนด FR-* และกฎธุรกิจ BR-* · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** (§5)
>
> **การแมป:** AC ใช้หมายเลขเดียวกับ FR ที่ทดสอบ (เช่น `AC-RPA-01` ↔ `FR-RPA-01`) เพื่อติดตามได้ · ประเภทการทดสอบ: `Integration` (หลายส่วนร่วมกัน) · `E2E` (ผ่าน UI จริง) · `Manual` (ตรวจด้วยตา/ขั้นตอน) · `Security` · `PoC` (พิสูจน์แนวคิดก่อนตัดสินใจ — Spike)

---

## 1. วิธีอ่าน

- แต่ละข้อสอบมี: **เงื่อนไข (Given/When/Then)** · **ประเภทการทดสอบ** · **อ้างอิง** (FR/BR/DR)
- **Gates (§4)** = เกณฑ์บังคับผ่านก่อน Implement (Spike S1–S4 + เงื่อนไขทางเทคนิค) — เป็นของทั้งระบบ ไม่ใช่รายฟีเจอร์
- **Unknown/Requires Validation (§5)** = ข้อที่ยังทดสอบไม่ได้จนกว่าจะยืนยันกับ Dashboard จริง / Spike

---

## 2. Acceptance Criteria ราย Functional Requirement

### 2.1 RPA Collection (FR-RPA-01..10)

| AC | เงื่อนไขทดสอบ (Given/When/Then) | ประเภท | อ้างอิง |
|---|---|---|---|
| **AC-RPA-01** | **Given** Session ที่ Login+MFA สำเร็จแล้วถูกบันทึก (Persistent Profile/storageState) **When** RPA รันตามตาราง **Then** ใช้ Session เดิม **โดยไม่ Login ใหม่** (ไม่มีการส่งCredentials/MFA prompt ในรอบนั้น) | Integration | FR-RPA-01, BR-RPA-01, BR-SEC-02 |
| **AC-RPA-02** | **Given** RPA รันสำเร็จ **When** ตรวจข้อมูลที่เก็บ **Then** มีครบทั้ง **6 Designation Pathways** (Data & AI, Digital & App Innovation, Infrastructure, Business Applications, Modern Work, Security) พร้อม Qualification Status, Renewal Status, Capability Score, Anniversary, Eligibility Window | Integration | FR-RPA-02, BR-ST-01/02/05, DR-03 |
| **AC-RPA-03** | **Given** RPA รันสำเร็จ **When** ตรวจ Specializations ที่เก็บ **Then** มีสถานะ + ความคืบหน้า Requirements + Requirements + วันหมดอายุ + การผูก Prerequisite Designation ครบ (เทียบจำนวน/ชื่อกับตารางทางการ 27 รายการ — ยืนยัน U-D1) | Integration | FR-RPA-03, BR-ST-06 |
| **AC-RPA-04** | **Given** ข้อมูลที่ได้มีโครงสร้างไม่ตรงที่คาด (ฟิลด์ขาด/รูปแบบเปลี่ยน) **When** Schema Validation ทำงาน **Then** **ไม่เก็บข้อมูลนั้นลง DB** + ส่ง Alert (FR-MON-04) + คงข้อมูลดีล่าสุดไว้ | Integration | FR-RPA-04, BR-RPA-04, FR-MON-04 |
| **AC-RPA-05** | **Given** Session หมดอายุ **When** RPA พยายามใช้ Session **Then** ตรวจจับได้ + ส่ง Alert พร้อมลิงก์ Runbook (ไม่พังเงียบ ๆ) + ไม่ทับข้อมูลดีล่าสุด | Integration | FR-RPA-05, BR-RPA-02, FR-MON-02 |
| **AC-RPA-06** | **Given** RPA ล้มเหลว (Scrape error) **When** Retry พร้อม Backoff ทำงาน **Then** ยังคง **ข้อมูลดีล่าสุด (last-good-data)** ใน DB — ไม่ทับด้วยข้อมูลไม่สมบูรณ์ | Integration | FR-RPA-06, BR-RPA-05, REL-01 |
| **AC-RPA-07** | **Given** Dashboard แสดงชื่อเก่า (เช่น "AI and Machine Learning on Microsoft Azure") **When** RPA รับข้อมูล **Then** Map เป็นชื่อใหม่ ("AI Platform on Microsoft Azure") และเก็บทั้งสองชื่อใน Alias Table | Integration | FR-RPA-07, BR-RPA-06, DR-04, BR-DATA-02 |
| **AC-RPA-08** | **Given** RPA รันจบ (สำเร็จหรือล้มเหลว) **When** ตรวจ Run Metadata **Then** มีเวลาเริ่ม/จบ, ผลลัพธ์, เวอร์ชันหน้า, ระยะเวลา, ข้อผิดพลาด (ถ้ามี) ครบ | Integration | FR-RPA-08, BR-RPA-10 |
| **AC-RPA-09** | **Random API Probe / Code Review:** ไม่มีการเรียก Endpoint ที่เขียนข้อมูลกลับ (write-back) ไปยัง Partner Center ในโค้ด RPA — อ่านอย่างเดียว | Security + Manual | FR-RPA-09, BR-RPA-09, C-5 |
| **AC-RPA-10** | **Given** Spike S2 แสดง Endpoint จริง **When** ตัดสินแนวทาง Scrape (DOM vs Network Interception vs ผสม) **Then** บันทึกการตัดสินใจ + RPA รันตามแนวทางนั้นได้ (A-4) | PoC | FR-RPA-10, A-4, OQ-D3/R6 |

### 2.2 Data Storage (FR-DATA-01..08)

| AC | เงื่อนไขทดสอบ (Given/When/Then) | ประเภท | อ้างอิง |
|---|---|---|---|
| **AC-DATA-01** | **Given** ข้อมูล Designation ถูกเก็บ **When** ตรวจ Schema **Then** มี **2 ฟิลด์สถานะแยกกัน** (`qualification_status`, `renewal_status`) — ไม่ใช่ฟิลด์เดียว | Integration | FR-DATA-01, BR-DATA-01, DR-02 |
| **AC-DATA-02** | **Given** Specialization ถูกเก็บ **When** ตรวจความผูก **Then** มี Prerequisite Designation + Solution Area ครบ (เช่น "SAP on Microsoft Azure" → Infrastructure) | Integration | FR-DATA-02, BR-ST-06 |
| **AC-DATA-03** | **Given** Capability Score ถูกเก็บ **When** ตรวจ **Then** มีคะแนนรวม (`capability_score`) และโครงสร้างรองรับรายหมวด (`capability_score_breakdown`) — พร้อมใช้เมื่อ OQ-D4 ตัดสินให้เก็บรายหมวด | Integration | FR-DATA-03, BR-CS-05, OQ-D4 |
| **AC-DATA-04** | **Given** สถานะเปลี่ยนระหว่างรอบการรัน (เช่น In progress → Qualified) **When** RPA รันรอบใหม่ **Then** ประวัติการเปลี่ยนสถานะถูกบันทึก (Snapshot + เวลา) — ดูย้อนหลังได้ | Integration | FR-DATA-04, BR-DATA-03, BO-4 |
| **AC-DATA-05** | **Given** มีชื่อเก่า-ใหม่ (เช่น "Teamwork Deployment" → "Secure AI Productivity") **When** ตรวจ Alias Table **Then** เก็บทั้งสองชื่อ + วันที่เปลี่ยนชื่อ | Integration | FR-DATA-05, DR-04, BR-DATA-02 |
| **AC-DATA-06** | **Given** RPA รันสำเร็จ **When** ตรวจ **Then** เวลา "อัปเดตล่าสุด" ถูกบันทึก และ Viewer แสดงได้ (FR-VIEW-07) | Integration | FR-DATA-06, SC-5 |
| **AC-DATA-07** | **DB Inspection / Code Review:** ไม่มีการเก็บ Credentials/Session/รหัสผ่าน/TOTP Seed ใน DB — เก็บใน Secret Store แยก | Security + Manual | FR-DATA-07, BR-DATA-05, R-7 |
| **AC-DATA-08** | **Given** มี Specialization ใหม่ (เช่น "Agentic Business Solutions" FY27) **When** เพิ่มรายการ **Then** ไม่ต้องเปลี่ยน Schema (เพิ่มแถวได้ · Prerequisite ยืดหยุ่นได้) | Integration | FR-DATA-08, BR-ST-09 |

### 2.3 Viewer Web App (FR-VIEW-01..08)

| AC | เงื่อนไขทดสอบ (Given/When/Then) | ประเภท | อ้างอิง |
|---|---|---|---|
| **AC-VIEW-01** | **Given** ผู้ใช้ไม่มีบัญชี/สิทธิ Partner Center เลย **When** Login เข้า ez-mpcs ด้วย Auth ของระบบ **Then** เข้าใช้งานสำเร็จ (ไม่ต้องผ่าน Partner Center/MFA ของ Microsoft) | E2E | FR-VIEW-01, BR-ACC-01, C-4, BO-1 |
| **AC-VIEW-02** | **Given** Viewer Login สำเร็จ **When** เปิด Overview Dashboard **Then** แสดง 6 Pathways + 3 Badges + สถานะ + สรุปคะแนน ครบ | E2E | FR-VIEW-02, BO-2 |
| **AC-VIEW-03** | **Given** ผู้ใช้เลือก Designation **When** เปิด Detail **Then** แสดงคะแนน (รวม/รายหมวดถ้ามี), Metrics, Anniversary, Renewal Window, สถานะ Qualification/Renewal (แยกกัน) | E2E | FR-VIEW-03, DR-02, BR-ST-02 |
| **AC-VIEW-04** | **Given** ผู้ใช้เปิด Specialization List/Detail **When** เลือกSpecialization **Then** แสดงสถานะ, ความคืบหน้า Requirements, Requirements, วันหมดอายุ, Designation ที่เป็น Prerequisite | E2E | FR-VIEW-04 |
| **AC-VIEW-05** | **Given** ผู้ใช้บทบาท Viewer **When** พยายามเข้าถึงหน้า/ฟังก์ชันที่จำกัด (จัดการผู้ใช้, ตั้งค่า RPA, Run Log) **Then** ถูกปฏิเสธ (403/ซ่อน) — ตาม Permission Matrix | Security + E2E | FR-VIEW-05, BR-ACC-02 |
| **AC-VIEW-06** | **Given** มีประวัติการเปลี่ยนสถานะ **When** ผู้ใช้เปิด History View **Then** แสดงย้อนหลังได้ (ตามการเก็บของ OQ-D6) | E2E | FR-VIEW-06, BO-4 |
| **AC-VIEW-07** | **Given** ข้อมูลถูกอัปเดต/ค้าง **When** ผู้ใช้ดูหน้าใดก็ได้ **Then** มี "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) แสดงชัดเจน | E2E | FR-VIEW-07, SC-5 |
| **AC-VIEW-08** | **Given** ข้อมูลหลายรายการ **When** ผู้ใช้ค้นหา/กรองตาม Solution Area / สถานะ / Designation **Then** ผลตรงตัวกรอง | E2E | FR-VIEW-08 |

### 2.4 Monitoring / Alert (FR-MON-01..06)

| AC | เงื่อนไขทดสอบ (Given/When/Then) | ประเภท | อ้างอิง |
|---|---|---|---|
| **AC-MON-01** | **Given** RPA ล้มเหลว (Scrape error / โครงสร้างเปลี่ยน) **When** เหตุการณ์เกิด **Then** Alert ถูกส่งภายใน 1 รอบการรัน (ไม่พังเงียบ) | Integration | FR-MON-01, BR-RPA-03, C-2 |
| **AC-MON-02** | **Given** Session หมดอายุ **When** RPA ตรวจพบ **Then** Alert ส่งพร้อมลิงก์ Runbook + ผู้ใช้บทบาท Operator/Admin รับได้ | Integration | FR-MON-02, BR-RPA-02 |
| **AC-MON-03** | **Given** ไม่มีรอบการรันสำเร็จภายในช่วงที่คาดหวัง (ตามความถี่ A-6) **When** เกินเกณฑ์ **Then** Alert "ข้อมูลไม่สด" ถูกส่ง | Integration | FR-MON-03, BR-RPA-03, BO-3 |
| **AC-MON-04** | **Given** Data Validation ล้มเหลว (ฟิลด์ขาด/โครงสร้างไม่ตรง) **When** RPA รัน **Then** Alert ถูกส่ง + ไม่เก็บข้อมูลเสีย | Integration | FR-MON-04, BR-RPA-04 |
| **AC-MON-05** | **Given** Admin/Operator Login **When** เปิด Run Log / Health View **Then** เห็นประวัติการรัน, ผลลัพธ์, ความผิดพลาด (สำหรับ Viewer ถูกซ่อน) | E2E | FR-MON-05, FR-VIEW-05 |
| **AC-MON-06** | **Given** กำหนดช่องทาง Alert (Email/Teams — ตามนโยบายองค์กร) **When** Alert เกิด **Then** ส่งถึงช่องทางที่กำหนด (ยืนยันช่องทางใน Phase 5) | Integration | FR-MON-06 |

### 2.5 Security Constraints — "ห้ามทำ" 6 ข้อ (BR-SEC-01..06)

| AC | เงื่อนไขทดสอบ (Given/When/Then) | ประเภท | อ้างอิง |
|---|---|---|---|
| **AC-SEC-01** | **Code/Config Review + Secret Scan:** ไม่มีการ Hardcode รหัสผ่าน/TOTP Seed ในโค้ดหรือ Config ที่ Commit | Security + Manual | BR-SEC-01 |
| **AC-SEC-02** | **Log/Network Inspection:** การรัน RPA ไม่มีการ Login ใหม่ (ไม่มีการส่ง Credentials/MFA prompt) — ใช้ Session เดิม | Integration | BR-SEC-02, BR-RPA-01 |
| **AC-SEC-03** | **Account Inspection:** บัญชีที่ RPA ใช้ = บัญชี Dedicated (ไม่ใช่บัญชีส่วนบุคคลของ Staff) + บทบาท = Partner Admin เท่านั้น | Manual + Security | BR-SEC-03, BR-RPA-07 |
| **AC-SEC-04** | **CA Policy Review:** ไม่มีการปิด MFA / ยกเว้น Conditional Access สำหรับบัญชี RPA โดยไม่มีการอนุมัติจากทีม Security | Manual + Security | BR-SEC-04 |
| **AC-SEC-05** | **File/Repo Inspection:** Session File ไม่ถูกเก็บเป็น Plain Text / ไม่อยู่ใน Repo (Encryption at Rest + ACL) | Security + Manual | BR-SEC-05, SEC-01 |
| **AC-SEC-06** | **Dependency/Code Review:** ไม่มีการนำ AADInternals (หรือโมดูลคล้ายกัน) มาใช้ใน Production — ใช้เป็นหลักฐานการมีอยู่ของ API เท่านั้น | Security + Manual | BR-SEC-06, C-6 |

---

## 3. Cross-Cutting Gates (บังคับผ่านก่อน Implement/Release)

### 3.1 Spike Gates (A-2 — ต้องผ่านก่อน Implement)

> แหล่ง: `rpa-tooling-research.md` §6.3 — Playwright + Persistent Profile + Scheduled Run เป็นสมมติฐานทางเทคนิคหลัก (A-2) ที่ต้องยืนยันด้วย Spike

| # | Spike | เกณฑ์ผ่าน | ตอบคำถาม |
|---|---|---|---|
| **G-S1** | Login จริงด้วยบัญชีทดสอบ + MFA → บันทึก `storageState` → รัน Scrape ซ้ำ 7 วัน | Session อยู่ได้นานพอตามความถี่ที่คาดหวัง + หมดอายุตามคาด (มีข้อมูล U-R2/C1) | อายุ Session จริง |
| **G-S2** | เปิด DevTools ดูว่าหน้า Specializations โหลดข้อมูลผ่าน Endpoint ไหน (v3/api หรือ DOM) | ระบุ Endpoint/โครงสร้าง JSON ได้ (U-D2/U-D3) → ตัดสิน A-4 (DOM vs API vs ผสม) | แนวทาง Scrape |
| **G-S3** | เทียบความเร็ว/ความเสถียร Playwright vs Selenium บนหน้าจริง | ยืนยันคำแนะนำ Playwright (หรือเปลี่ยนถ้าผลตรงข้าม) | เครื่องมือ |
| **G-S4** | ทดสอบ User-Agent/Bot Detection ของ Microsoft Entra + Dashboard | ไม่ถูกบล็อก หรือทราบขอบเขตที่ถูกล็อก (U-R1/U-D7/U-C2) | ความเสี่ยงถูกบล็อก |

### 3.2 Data Accuracy Gate

| # | เกณฑ์ | ประเภท |
|---|---|---|
| **G-D1** | ข้อมูลที่เก็บ (6 Pathways + Specializations) เทียบกับ Dashboard จริง — ไม่มีฟิลด์ขาด/ผิด (ตาม Schema Validation) | Integration + Manual |
| **G-D2** | จำนวน/ชื่อ Specializations ตรงกับตารางทางการ (27 รายการ) หรือมีเหตุผลที่ต่าง (U-D1 ยืนยันแล้ว) | Manual |
| **G-D3** | Alias Mapping ครบ (ชื่อเก่า-ใหม่ทุกคู่ใน §6.4 ของ PRD) | Integration |
| **G-D4** | Capability Score สะท้อนเกณฑ์ ≥70/100 + ทุก Metric >0 (BR-CS-01/02) | Integration |

### 3.3 Access & Security Gate

| # | เกณฑ์ | ประเภท |
|---|---|---|
| **G-A1** | Viewer ใช้ระบบได้โดยไม่ต้องมีสิทธิ Partner Center (AC-VIEW-01) | E2E |
| **G-A2** | Permission Matrix ถูกบังคับจริง (AC-VIEW-05) — Viewer เข้าหน้าจำกัดไม่ได้ | Security + E2E |
| **G-A3** | "ห้ามทำ" 6 ข้อ (AC-SEC-01..06) ผ่านทั้งหมด | Security + Manual |
| **G-A4** | ไม่มีการเก็บ Credentials ใน DB (AC-DATA-07) | Security + Manual |

### 3.4 Monitoring Gate

| # | เกณฑ์ | ประเภท |
|---|---|---|
| **G-M1** | Alert ครบ 4 เงื่อนไข (Session หมด / โครงสร้างเปลี่ยน / Scrape ล้มเหลว / ข้อมูลไม่สด) — AC-MON-01..04 | Integration |
| **G-M2** | Run Log + Health View ทำงาน (AC-MON-05) | E2E |
| **G-M3** | เมื่อ RPA ล้มเหลว → ข้อมูลดีล่าสุดยังอยู่ + Viewer ยังเห็นข้อมูล (ไม่พังทั้งระบบ) | Integration |

---

## 4. Unknown / Requires Validation (สำหรับ QA)

> ข้อที่ยังทดสอบไม่ได้จนกว่าจะยืนยันกับ Dashboard จริง / Spike / IT — ดู `brd.md` §10 สำหรับรายละเอียดวิธีตรวจสอบ

| # | ประเด็น | วิธีตรวจสอบ | กระทบ AC |
|---|---|---|---|
| **U-D1** | จำนวน/ชื่อ Specializations ใน Dashboard จริง (ตารางทางการระบุ 27 แถว สอดคล้อง "~27" ใน Brief — ยืนยันจำนวนจริง) | Login บัญชีจริง → นับ | AC-RPA-03, G-D2 |
| **U-D2** | Endpoint JSON จริงของหน้า Specializations | DevTools (Spike S2) | AC-RPA-10, G-S2 |
| **U-D4** | ข้อมูลที่แสดงต่อ Specialization มีอะไรครบ | เทียบเอกสาร + บัญชีจริง | AC-RPA-03 |
| **U-D5** | Capability Score แสดงแบบไร (รายหมวด?) + ความถี่อัปเดต | บัญชีจริง | AC-DATA-03, G-D4 |
| **U-R2/C1** | อายุ Session จริง | Spike S1 (G-S1) | AC-RPA-01/05 |
| **U-C2** | Bot Detection บล็อก RPA หรือไม่ | Spike S4 (G-S4) | AC-RPA-01, G-S4 |
| **U-C6** | "Persistent browser session" policy เปิดหรือไม่ | ถาม IT | AC-RPA-01 |
| **U-D8** | Locale ของ Dashboard (Scrape ต้องใช้ภาษาไหน) | เทียบ 2 Locale | AC-RPA-02/03 |

---

## 5. สรุปการแมป Gate → ข้อกำหนดที่กระทบมากที่สุด

| Gate | ข้อกำหนดที่กระทบหลัก |
|---|---|
| Spike (G-S1..S4) | FR-RPA-01/10 (A-2/A-4), AC-RPA-01/05/10 |
| Data Accuracy (G-D1..D4) | FR-RPA-02/03, FR-DATA-01..05, AC-RPA-02/03/07, AC-DATA-01..05 |
| Access & Security (G-A1..A4) | FR-VIEW-01/05, FR-DATA-07, BR-SEC-01..06, AC-VIEW-01/05, AC-SEC-01..06 |
| Monitoring (G-M1..M3) | FR-MON-01..05, AC-MON-01..05, AC-RPA-04/05/06 |

---

*จบเอกสาร Acceptance Criteria · Phase 2 — Requirements · ผู้จัดทำ: คิด - กาจัง (BusinessAnalyst) · 2026-12-24*