# Test Strategy · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 6 — Quality & Roadmap (Deliverable ของ Blueprint Package) |
| **ผู้จัดทำ** | ถ่านจัง - ทดสอบ (QA) |
| **วันที่** | 2026-12-24 |
| **Item** | #99 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/acceptance-criteria.md` (AC-* + Gates G-S/G-D/G-A/G-M), `02-requirements/business-rules.md` (BR-ST/CS/RPA/ACC/SEC/DATA, DR-01..05), `02-requirements/prd.md` (§3 บทบาท, §4 FR-*, §6 Data Model, §5 NFR), `02-requirements/brd.md` (§6 C-1..C7, §8 R-1..R8, §9 OQ, §10 Unknown), `05-architecture/system-architecture.md` (Pipeline 5 ขั้น + Spike S1–S4 + §11), `05-architecture/security-requirements.md` (BR-SEC controls + G-A1..A4), `05-architecture/database-erd.md` (11 ตาราง + §5 Transactional per-run), `05-architecture/api-spec.md` (Endpoint + §4 RBAC), `03-ux/screen-inventory.md` (§1.3 มาตรฐานสถานะ/คะแนน, §2 S01–S11), `04-ui/design-system.md` (§7 มาตรฐานบังคับ) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** (ขั้นตอนการทดสอบ = ข้อความ ไม่ใช่โค้ด/สคริปต์) · ทุกข้อสรุปมีหลักฐานอ้างอิง (AC/FR/BR/DR/C/R/SC) · จุดที่ไม่ชัด → **Open Questions** พร้อมทางเลือก · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **การตัดสินใจที่คอนเฟิร์มแล้ว (ใช้ต่อ — ไม่เปิดซ้ำ):** DR-01 = ข้อมูลองค์กรเดียว (ไม่มี Multi-tenant) · DR-02 = 2 สถานะแยกกัน · DR-03 = เก็บทั้ง 6 Pathways · DR-04 = Alias ต้องมี · DR-05 = RPA route · OQ-UX-10 = (ข) Display-only (ไม่ออกแบบ Push Alert Center) · OQ-UI-1..5 = ทุกข้อ (ก) · OQ-UX-1..8 = Lead ตัดสินแล้ว · **OQ-4/OQ-UX-3 = SSO Entra ID (OIDC)** · **OQ-R5 = รายสัปดาห์ · OQ-D4 = เก็บรายหมวด · OQ-D5 = Requirements ใน DB · OQ-D6 = Snapshot รายวัน · OQ-UX-1 = Operator รันได้ (เปิด)** (เจ้าของ 2026-12-24, Item #98)
>
> **FR-MON-06 (ช่องทาง Alert ภายนอก) = รอเจ้าของ (เจ้าของ+IT)** — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6, `prd.md`)
>
> **หมายเหตุความไม่ตรงกันกับ Handoff (ตรวจกับไฟล์จริงแล้ว):** Handoff ระบุ "G-D1..D6" แต่ `acceptance-criteria.md` §3.2 นิยามเพียง **G-D1..G-D4** (4 ข้อ) · Handoff ระบุ "R-1..R9" แต่ `brd.md` §8 มี **R-1..R8** (8 ข้อ — R9 ถูกMERGE จาก Credential R1–R9 แล้ว) → เอกสารนี้ยึดตามไฟล์จริง และบันทึกความไม่ตรงกันไว้ใน §10 (OQ-QA-1)

---

## 1. จุดประสงค์ + วิธีอ่าน

**Test Strategy ฉบับนี้** = แผนภาพรวมของการทดสอบระบบ ez-mpcs ทั้ง Blueprint: ขอบเขต · ระดับการทดสอบ · วิธีทดสอบแต่ละ Gate · สภาพแวดล้อม/ข้อมูลที่ต้องเตรียม · ลำดับความสำคัญตามความเสี่ยง · เกณฑ์เข้า/ออก · ความรุนแรงของข้อบกพร่อง · และ **การแยกชัดเจนว่าอะไร "รันได้ทันที" vs "รอ OQ/Spike/IT"** เพื่อให้ทีม Implement เริ่มส่วนที่พร้อมได้ก่อน

**อ่านคู่กับ** `test-scenarios.md` (Scenario รายข้อสอบ + Traceability) — เอกสารนี้ระบุ "จะทดสอบอะไร/อย่างไร/เมื่อไร" ส่วน `test-scenarios.md` ระบุ "ทดสอบรายเคสเป็นขั้นตอน"

**โครงสร้างเอกสาร:** §2 ขอบเขต · §3 ระดับการทดสอบ · §4 วิธีทดสอบแต่ละ Gate · §5 สภาพแวดล้อม + ข้อมูล · §6 ความเสี่ยง (ลำดับความสำคัญ) · §7 รันได้ทันที vs รอ · §8 Entry/Exit · §9 Defect Severity · §10 OQ/Unknown · §11 Traceability

---

## 2. ขอบเขตการทดสอบ (Test Scope)

### 2.1 ในขอบเขต (In Scope) — 4 ด้านหลัก

| # | ด้าน | สิ่งที่ทดสอบ | หลักฐาน |
|---|---|---|---|
| **1** | **RPA Pipeline** | Scrape Engine (Playwright + Persistent Profile) · Session Reuse · Schema Validation · Retry/Backoff/Idempotent · Last-good-data · Alias Mapping · Run Metadata · Read-only (ไม่เขียนกลับ) · Spike S1–S4 | FR-RPA-01..10, BR-RPA-01..11, `system-architecture.md` §2 |
| **2** | **Web App (Viewer)** | 11 หน้า S01–S11 · Role-based viewing (Admin/Operator/Viewer) · RBAC 403 ฝั่ง Server · Open Redirect Guard · Deep-link/URL state · Error handling · Display-only Alert | FR-VIEW-01..08, AC-VIEW-01..08, `api-spec.md`, `screen-inventory.md` |
| **3** | **Data** | 6 Pathways + ~27 Specializations · 2 สถานะแยก (DR-02) · Alias (DR-04) · Prerequisite 1..n · Score ≥70 + Metrics >0 · History/Snapshot · Freshness · ไม่มี Credentials ใน DB · Transactional per-run | FR-DATA-01..08, BR-DATA-01..06, `database-erd.md` |
| **4** | **Security** | "ห้ามทำ" 6 ข้อ (BR-SEC-01..06) · Credential Vault · Least Privilege (บัญชี RPA) · Audit · Encryption at Rest · G-A1..A4 | `security-requirements.md`, AC-SEC-01..06 |
| **5** | **Monitoring (ข้ามด้าน)** | Alert 4 เงื่อนไข (Session/Failure/Stale/Validation) · Run Log/Health · Freshness Display · Stale detection | FR-MON-01..06, BR-RPA-03, `system-architecture.md` §4.4 |

### 2.2 นอกขอบเขต (Out of Scope — เวอร์ชันแรก)

| # | สิ่งที่ตัดออก | เหตุผล | หลักฐาน |
|---|---|---|---|
| 1 | **การเขียนกลับ (write-back)** ไปยัง Partner Center | อ่านอย่างเดียว | C-5, BR-RPA-09, FR-RPA-09 |
| 2 | **ข้อมูลโปรแกรมอื่น** (CSP, billing, customers, analytics) | มุ่งเฉพาะ Specialization topic | brief §4 |
| 3 | **Multi-tenant / ข้อมูล Partner อื่น** | DR-01 คอนเฟิร์มแล้ว (องค์กรเดียว) | DR-01, BR-DATA-06, C-7 |
| 4 | **Push Alert Center / Alert ภายนอก (Email/Teams)** | OQ-UX-10 = (ข) Display-only · **FR-MON-06 = รอเจ้าของ (เจ้าของ+IT)** — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) | OQ-UX-10, FR-MON-06 (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6) |
| 5 | **การ Automate การ Login/MFA เอง** | Microsoft บล็อก Automation ใต้ MFA → ใช้ Session Reuse | C-1, BR-SEC-02 |
| 6 | **AADInternals ใน Production** | ห้ามใช้ (MITRE S0677) — ใช้เป็นหลักฐานการมีอยู่ของ API เท่านั้น | C-6, BR-SEC-06 |
| 7 | **Dark Theme** | OQ-UI-5 = (ก) Light อย่างเดียว | OQ-UI-5 |

---

## 3. ระดับการทดสอบ (Test Levels)

> เรียงจาก "พิสูจน์แนวคิดก่อนตัดสินใจ" → "ยอมรับทั้งระบบ" · แต่ละระดับมีเกณฑ์ผ่านของตัวเอง (Gate)

### 3.1 Level 0 — Spike Validation (S1–S4) · **เงื่อนไขก่อน Implement (A-2)**

**วัตถุประสงค์:** พิสูจน์สมมติฐานทางเทคนิคหลัก (A-2: Playwright + Persistent Profile + Scheduled Run) ด้วยบัญชีทดสอบจริงกับ Dashboard จริงก่อนเริ่ม Implement เต็มรูปแบบ

| Spike | คำถาม | เกณฑ์ผ่าน (Gate) | ผลกระทบถ้าไม่ผ่าน |
|---|---|---|---|
| **S1** | อายุ Session จริงนานแค่ไหน? หมดอายุตามคาดไหม? | **G-S1** — Session อยู่ได้นานพอตามความถี่ที่คาดหวัง + หมดอายุตามคาด (ได้ข้อมูล U-R2/C1) | ความถี่ Scrape + เกณฑ์ Stale เปลี่ยน · อาจต้อง Re-auth บ่อยขึ้น |
| **S2** | หน้า Specializations โหลดข้อมูลผ่าน Endpoint ไหน (v3/api หรือ DOM)? | **G-S2** — ระบุ Endpoint/โครงสร้าง JSON ได้ (U-D2/U-D3) → ตัดสิน A-4 (DOM vs API vs ผสม) | แนวทาง Scrape เปลี่ยน · A-4 ยังไม่ถูกตัดสิน |
| **S3** | Playwright หรือ Selenium เหนือกว่าบนหน้าจริง? | **G-S3** — ยืนยันคำแนะนำ Playwright (หรือเปลี่ยนถ้าผลตรงข้าม) | เครื่องมือเปลี่ยน · แผนทดสอบปรับตาม |
| **S4** | Microsoft บล็อก Bot Detection/Rate Limit หรือไม่? | **G-S4** — ไม่ถูกบล็อก หรือทราบขอบเขตที่ถูกล็อก (U-R1/U-D7/U-C2) | ความเสี่ยงถูกบล็อก (R-1/R-4) → อาจต้องขอความชัดเจนจาก Microsoft (OQ-C6) |

**วิธีทดสอบ:** รันด้วย **บัญชีทดสอบจริง** (Dedicated + Partner Admin — รอ IT สร้างตาม OQ-C2) บนเครื่องที่จะรัน RPA จริง (รอ OQ-C1) · บันทึกผล (อายุ Session, Endpoint, ความเร็ว, ผล Bot Detection) เป็นหลักฐานก่อนตัดสินใจ Implement

**สถานะ:** 🔬 **รอ Spike + บัญชีทดสอบจริง (IT)** — ยังรันไม่ได้จนกว่าจะมีบัญชี + สภาพแวดล้อม (ดู §5)

### 3.2 Level 1 — Integration (RPA → DB → API)

**วัตถุประสงค์:** ทดสอบการไหลของข้อมูลข้ามส่วนประกอบ — RPA Worker เขียนเข้า DB ถูกต้อง · Validation ทำงาน · Last-good-data คงอยู่ · Snapshot บันทึกเมื่อสถานะเปลี่ยน · Run Metadata ครบ · Internal API ทำงาน

**สิ่งที่ครอบคลุม:**
- Pipeline 5 ขั้น (`system-architecture.md` §2.2): Acquire Session → Scrape → Parse+Alias Map → Validate → Store → Report
- Transactional per-run (`database-erd.md` §5): รอบล้มเหลว/Validation ไม่ผ่าน → **ไม่แตะ** `designation`/`specialization` (Rollback ทั้งรอบ) · `run` + `alert` ยังถูกบันทึก
- Idempotent (BR-RPA-11): รันซ้ำไม่เกิดข้อมูลซ้ำ/เสีย
- Internal API (`api-spec.md` §7): `POST /api/internal/runs` / `snapshot` / `alerts`

**สถานะ:** ✅ **รันได้ทันที** (เมื่อมี Source Code) — ไม่ต้องรอ OQ/Spike สำหรับกลไก (Last-good-data, Transactional, Idempotent นิยามในสเปคแล้ว) · แต่การทดสอบกับ **ข้อมูลจริงจาก Dashboard** ต้องรอ Spike S2 + บัญชีจริง

### 3.3 Level 2 — System (S01–S11 End-to-End)

**วัตถุประสงค์:** ทดสอบทั้งระบบผ่าน UI จริง — ผู้ใช้ Login → ดูข้อมูล → ค้นหา → ดูประวัติ · Admin/Operator ดู Run Log/Health · RBAC บังคับจริง

**สิ่งที่ครอบคลุม:**
- 11 หน้า S01–S11 (`screen-inventory.md` §2) + Deep-link/URL state (`api-spec.md` §5)
- **OIDC Login Flow (S01 = ปุ่ม "Login ด้วย Microsoft" → redirect Entra ID → callback → session)** — OQ-4 ปิดแล้ว (SSO Entra ID OIDC, 2026-12-24) · `api-spec.md` §2
- Permission Matrix (PRD §3) — Admin/Operator/Viewer · 403 ฝั่ง Server จริง (AC-VIEW-05, G-A2)
- Freshness Bar ทุกหน้าข้อมูล (FR-VIEW-07, AC-VIEW-07)
- Display-only Alert Banner (OQ-UX-10=(ข)) · Viewer ไม่รับ Alert
- มาตรฐานสถานะ/คะแนน (§1.3 `screen-inventory.md` + §7 `design-system.md` — **บังคับ**)

**สถานะ:** ✅ **รันได้ทันที** (เมื่อมี Source Code + ข้อมูล Seed + App Registration ใน Entra) — ยกเว้นการรับข้อมูลจริงจาก Dashboard (Spike) · กลไก Auth คอนเฟิร์มแล้ว (SSO Entra ID OIDC — OQ-4 ปิด)

### 3.4 Level 3 — Acceptance (Gates G-S/G-D/G-A/G-M)

**วัตถุประสงค์:** เกณฑ์ยอมรับบังคับผ่านก่อน Implement/Release — เป็นของทั้งระบบ ไม่ใช่รายฟีเจอร์

| กลุ่ม Gate | ข้อ | แหล่ง |
|---|---|---|
| **Spike Gates** | G-S1..S4 | `acceptance-criteria.md` §3.1 |
| **Data Accuracy Gates** | G-D1..D4 | `acceptance-criteria.md` §3.2 |
| **Access & Security Gates** | G-A1..A4 | `acceptance-criteria.md` §3.3 |
| **Monitoring Gates** | G-M1..M3 | `acceptance-criteria.md` §3.4 |

**รายละเอียดวิธีทดสอบแต่ละ Gate → §4**

---

## 4. วิธีทดสอบแต่ละ Gate (Gate-by-Gate Testing Method)

> แต่ละ Gate ระบุ: **เกณฑ์ · วิธีทดสอบ · ประเภท · สถานะ (รันได้ทันที/รอ) · Scenario ที่เกี่ยวข้อง** (ดู `test-scenarios.md`)

### 4.1 Spike Gates (G-S1..S4) — 🔬 รอ Spike + บัญชีจริง

| Gate | เกณฑ์ผ่าน | วิธีทดสอบ | ประเภท | Scenario |
|---|---|---|---|---|
| **G-S1** | Session อยู่ได้นานพอตามความถี่ที่คาดหวัง + หมดอายุตามคาด | Login+MFA ครั้งเดียวด้วยคน (Headed) → บันทึก `storageState` → รัน Scrape ซ้ำ **7 วัน** → วัดอายุ Session จริง + จุดที่หมดอายุ | PoC | TS-RPA-01, TS-RPA-F01 |
| **G-S2** | ระบุ Endpoint/โครงสร้าง JSON ได้ → ตัดสิน A-4 | เปิด DevTools → Network → เปิดหน้า Specializations → ดูว่าโหลดผ่าน Endpoint ไหน (v3/api หรือ DOM) → บันทึก Path/Method/Response shape | PoC | TS-RPA-07 |
| **G-S3** | ยืนยัน Playwright (หรือเปลี่ยนถ้าผลตรงข้าม) | เทียบความเร็ว/ความเสถียร Playwright vs Selenium บนหน้าจริง (Scrape ซ้ำหลายรอบ) | PoC | — (เครื่องมือ) |
| **G-S4** | ไม่ถูกบล็อก หรือทราบขอบเขตที่ถูกล็อก | ทดสอบ User-Agent/Bot Detection ของ Microsoft Entra + Dashboard → รันด้วย User-Agent ต่าง ๆ + ความถี่ต่าง ๆ → ดูว่าถูกบล็อกไหม | PoC | TS-RPA-F02 |

**หมายเหตุ:** G-S1..S4 ต้องผ่านก่อน Implement (A-2) · ผล Spike ใช้ตัดสินใจ A-4 (แนวทาง Scrape — DOM vs Network Interception vs ผสม)

### 4.2 Data Accuracy Gates (G-D1..D4) — ผสม (รอข้อมูลจริงบางส่วน)

> **หมายเหตุ:** Handoff ระบุ "G-D1..D6" แต่ `acceptance-criteria.md` §3.2 นิยามเพียง **G-D1..G-D4** → ยึดตามไฟล์จริง (ดู §10 OQ-QA-1)

| Gate | เกณฑ์ | วิธีทดสอบ | ประเภท | สถานะ | Scenario |
|---|---|---|---|---|---|
| **G-D1** | ข้อมูลที่เก็บ (6 Pathways + Specializations) เทียบกับ Dashboard จริง — ไม่มีฟิลด์ขาด/ผิด (ตาม Schema Validation) | เทียบข้อมูลที่ RPA เก็บกับ Dashboard จริง (บัญชีจริง) · ตรวจ Schema Validation ไม่ผ่าน = ไม่เก็บ | Integration + Manual | 🔬 รอข้อมูลจริง (Spike S2 + บัญชี) | TS-DATA-02, TS-DATA-03 |
| **G-D2** | จำนวน/ชื่อ Specializations ตรงกับตารางทางการ (27 รายการ) หรือมีเหตุผลที่ต่าง (U-D1 ยืนยันแล้ว) | Login บัญชีจริง → นับ Specializations → เทียบกับตาราง PRD §6.3 (27 แถว รวม 1 Retired + FY27) | Manual | 🔬 รอ U-D1 (บัญชีจริง) | TS-DATA-01 |
| **G-D3** | Alias Mapping ครบ (ชื่อเก่า-ใหม่ทุกคู่ใน PRD §6.4) | ตรวจตาราง `alias` — ต้องมี 4 คู่: AI and ML→AI Platform · Analytics merger · Teamwork Deployment→Secure AI Productivity · Information Protection and Governance→Data Security | Integration | ✅ รันได้ทันที (โครงสร้างนิยามแล้ว) | TS-DATA-05 |
| **G-D4** | Capability Score สะท้อนเกณฑ์ ≥70/100 + ทุก Metric >0 (BR-CS-01/02) | เทียบคะแนนที่เก็บกับเกณฑ์ · ถ้ามีหมวด=0 แม้รวม ≥70 → ต้องแสดง "ไม่ผ่าน" | Integration | ✅ รันได้ทันที (กลไกนิยามแล้ว) · 🔬 รอ U-D5 (รายหมวดจริง) | TS-DATA-09 |

### 4.3 Access & Security Gates (G-A1..A4) — ✅ รันได้ทันที (เมื่อมี Source Code)

| Gate | เกณฑ์ | วิธีทดสอบ | ประเภท | Scenario |
|---|---|---|---|---|
| **G-A1** | Viewer ใช้ระบบได้โดยไม่ต้องมีสิทธิ Partner Center (AC-VIEW-01) | E2E: ผู้ใช้ไม่มีบัญชี Partner Center → Login ez-mpcs → เข้าใช้งานสำเร็จ (ไม่ต้องผ่าน Partner Center/MFA) | E2E | TS-VIEW-01 |
| **G-A2** | Permission Matrix ถูกบังคับจริง (AC-VIEW-05) — Viewer เข้าหน้าจำกัดไม่ได้ | Security + E2E: Viewer เรียก `/api/ops/*`, `/api/alerts*`, `/api/admin/*` → ต้องได้ **403 จริง** (ไม่แค่ซ่อน) → นำไป S11 `/403?from=` | Security + E2E | TS-VIEW-05, TS-SEC-07 |
| **G-A3** | "ห้ามทำ" 6 ข้อ (AC-SEC-01..06) ผ่านทั้งหมด | Code/Config Review + Secret Scan + Log/Network Inspection + Account Inspection + CA Policy Review + File/Repo Inspection + Dependency Review | Security + Manual | TS-SEC-01..06 |
| **G-A4** | ไม่มีการเก็บ Credentials ใน DB (AC-DATA-07) | DB Inspection: ตรวจ 11 ตาราง — ไม่มีการเก็บ Credentials/Session/รหัสผ่าน/TOTP Seed → เก็บใน Secret Store แยก | Security + Manual | TS-DATA-13, TS-SEC-09 |

### 4.4 Monitoring Gates (G-M1..M3) — ✅ รันได้ทันที (กลไกนิยามแล้ว)

| Gate | เกณฑ์ | วิธีทดสอบ | ประเภท | สถานะ | Scenario |
|---|---|---|---|---|---|
| **G-M1** | Alert ครบ 4 เงื่อนไข (Session หมด / โครงสร้างเปลี่ยน / Scrape ล้มเหลว / ข้อมูลไม่สด) — AC-MON-01..04 | Integration: จำลองแต่ละเงื่อนไข → ตรวจว่า Alert ถูกสร้าง + แสดงใน Banner (Admin/Operator) + Health | Integration | ✅ รันได้ทันที | TS-MON-01..04 |
| **G-M2** | Run Log + Health View ทำงาน (AC-MON-05) | E2E: Admin/Operator เปิด `/ops/runs` + `/ops/health` → เห็นประวัติการรัน, ผลลัพธ์, ความผิดพลาด · Viewer → 403 | E2E | ✅ รันได้ทันที | TS-MON-05 |
| **G-M3** | เมื่อ RPA ล้มเหลว → ข้อมูลดีล่าสุดยังอยู่ + Viewer ยังเห็นข้อมูล (ไม่พังทั้งระบบ) | Integration: จำลอง RPA ล้มเหลว → ตรวจว่า `designation`/`specialization` ไม่ถูกแตะ · Viewer ยังเห็นข้อมูล + Freshness บอก "ล้มเหลว" | Integration | ✅ รันได้ทันที | TS-RPA-F04, TS-RPA-F07 |

---

## 5. สภาพแวดล้อม + ข้อมูลที่ต้องเตรียม (Test Environment & Data Prerequisites)

### 5.1 บัญชีทดสอบ (Test Accounts)

| บัญชี | บทบาท | ใช้ทำอะไร | สถานะ |
|---|---|---|---|
| **บัญชี RPA (Dedicated)** | Partner Admin | รัน RPA Worker + Spike S1–S4 · **ห้ามใช้บัญชีส่วนบุคคล** (BR-RPA-07/SEC-03) | 🔒 รอ IT สร้าง (OQ-C2 — เจ้าของ+IT) |
| **บัญชี Entra ID ทดสอบ (Admin)** | Admin | ทดสอบ S09/S10 + ทุกสิทธิ์ · Login ผ่าน OIDC | 🟡 สร้างใน Entra Test Tenant ได้ (รอ IT จัดเตรียม App Registration + กลุ่ม/Claim บทบาท — OQ-QA-5) |
| **บัญชี Entra ID ทดสอบ (Operator)** | Operator | ทดสอบ S07/S08 + Alert + (ถ้าอนุญาต) Manual Run | 🟡 เช่นเดียวกัน |
| **บัญชี Entra ID ทดสอบ (Viewer)** | Viewer | ทดสอบ S02–S06 + RBAC 403 | 🟡 เช่นเดียวกัน |
| **บัญชีทดสอบ MFA** | — | ทดสอบ Session Reuse + Re-auth (Human-in-the-loop) | 🔒 รอ IT (OQ-C3 — MFA method) |

> **หมายเหตุ (อัปเดต 2026-12-24):** OQ-4 ปิดแล้ว — **Auth ของ ez-mpcs = SSO Entra ID (OIDC)** (เจ้าของ, Item #98) · ผู้ใช้ทดสอบ = **บัญชี Entra ID ใน Test Tenant** (Provision ผ่าน Entra — ไม่มี Invite/สร้างรหัสในแอป) · IT ต้องจัดเตรียม **App Registration** (Client ID/Secret, Redirect URI/Callback, Scope — Single Tenant) ก่อนทดสอบ OIDC · **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer)** = OQ ใหม่ (Security Group/Claim ใน Entra vs ตาราง mapping ในแอป — `api-spec.md` §8 ข้อ 10, OQ-QA-5) — เลื่อนทีม Implement/IT ไม่กระทบขอบเขตธุรกิจ

### 5.2 Dashboard จริง (Microsoft Partner Center)

| สิ่งที่ต้องมี | รายละเอียด | สถานะ |
|---|---|---|
| **บัญชี Partner Admin จริง** | สำหรับ Spike S1–S4 + ยืนยัน U-D1 (จำนวน Specializations จริง) + U-D5 (Score breakdown) | 🔒 รอ IT สร้างบัญชี Dedicated (OQ-C2) |
| **เครื่องที่จะรัน RPA** | On-prem Windows หรือ Azure VM (OQ-C1 — เจ้าของ+IT) | 🔒 รอ OQ-C1 |
| **IP คงที่** | ลดความเสี่ยงถูกบล็อก (R-1) + Entra Identity Protection (U-C4) | 🔒 รอ IT |
| **Locale ของ Dashboard** | U-D8 — Scrape ต้องใช้ภาษาไหน (en-us vs หน้าอื่น) | 🔬 รอ Spike (เทียบ 2 Locale) |

### 5.3 ข้อมูลทดสอบ / Seed (Test Data)

| ข้อมูล | รายละเอียด | แหล่ง |
|---|---|---|
| **ตาราง Specializations ทางการ (27 แถว)** | รวม 1 Retired (Adoption and Change Management) + FY27 (Agentic Business Solutions — 3 Designation prerequisites) | PRD §6.3 |
| **6 Designation Pathways** | Data & AI (Azure) · Digital & App Innovation (Azure) · Infrastructure (Azure) · Business Applications · Modern Work · Security | PRD §6.2, DR-03 |
| **4 คู่ Alias** | AI and ML→AI Platform · Analytics merger · Teamwork Deployment→Secure AI Productivity · Information Protection and Governance→Data Security | PRD §6.4, DR-04 |
| **เพดาน Benefits** | Azure=5 · BAp=3 · MW=3 · Security=3 | PRD §6.5, BR-ST-07 |
| **Seed Data สำหรับทดสอบ** | ข้อมูลจำลองตามตารางทางการ (เพื่อทดสอบ UI/RBAC/Alert โดยไม่รอ Dashboard จริง) | สร้างจาก PRD §6 |

### 5.4 เครื่องมือ (Tools)

| เครื่องมือ | ใช้ทำอะไร | สถานะ |
|---|---|---|
| **Playwright Trace Viewer/Video** | ดีบักเมื่อ UI เปลี่ยน (MAINT-02) | ✅ พร้อม (ตาม A-2) |
| **DevTools (Network)** | Spike S2 — ดู Endpoint จริง | ✅ พร้อม |
| **Secret Scan (CI)** | AC-SEC-01 — สแกนหา Secret ในโค้ด/Config | 🔒 ต้องตั้งค่าใน CI (ทีม Implement) |
| **DB Inspection tool** | AC-DATA-07/G-A4 — ตรวจว่าไม่มี Credentials ใน DB | ✅ พร้อม |
| **Screen Reader (NVDA/JAWS/VoiceOver)** | ทดสอบ A11y (หลักการทั่วไป — `design-system.md` §8) | ✅ พร้อม (Manual) |

### 5.5 สภาพแวดล้อมทดสอบ (Test Environments)

| สภาพแวดล้อม | ใช้ทำอะไร | สถานะ |
|---|---|---|
| **Local Dev** | ทดสอบ Unit/Integration + UI (Seed data) | ✅ พร้อม (ทีม Implement ตั้ง) |
| **Staging** | ทดสอบ System (E2E) + RBAC + Alert | 🔒 รอ OQ-C1 (ที่รัน) + hosting |
| **Production-like** | Spike S1–S4 (บัญชีจริง + Dashboard จริง) | 🔒 รอ IT (บัญชี + เครื่อง + IP) |

---

## 6. ลำดับความสำคัญตามความเสี่ยง (Risk-based Priority — BRD §8)

> **หมายเหตุ:** Handoff ระบุ "R-1..R9" แต่ `brd.md` §8 มี **R-1..R8** (8 ข้อ — R9 ถูกMERGE จาก Credential R1–R9 แล้ว) → ยึดตามไฟล์จริง (ดู §10 OQ-QA-1)
>
> **โฟกัสการทดสอบ (ตาม Handoff):** RPA failure / Bot Detection / Blocked → **R-1, R-2, R-4, R-5 เป็นลำดับสูงสุด**

| # | ความเสี่ยง | ผลกระทบ | Mitigation | **ลำดับทดสอบ** | Scenario ที่ครอบคลุม |
|---|---|---|---|---|---|
| **R-1** | บัญชีถูกบล็อก (พฤติกรรมผิดปกติ/IP แยก) | RPA พัง + ไม่มีข้อมูล | บัญชี Dedicated + IP คงที่ + Session Reuse + Monitor Sign-in Logs | **P0 (สูงสุด)** | TS-RPA-F02, TS-RPA-01 |
| **R-2** | Session หมดอายุ | RPA ล้มเหลวกลางคัน | Monitor + Alert + Runbook Re-auth + Spike S1 | **P0** | TS-RPA-F01, TS-MON-02 |
| **R-4** | Microsoft ตรวจพบ Bot / บล็อก | RPA พังถาวร + อาจถูกจำกัดบัญชี | Spike S4 + อ่าน MAICPP Terms + ถามกฎหมาย | **P0** | TS-RPA-F02, G-S4 |
| **R-5** | Dashboard UI/Internal API เปลี่ยน | Skript พังทันที | Monitoring + Alert + Schema Validation + Trace Viewer + Adapter Layer | **P0** | TS-RPA-F03, TS-RPA-F04 |
| **R-3** | Session File / Secret หลุด | ใครได้ = เข้าบัญชี Partner ได้ | Encryption at Rest + ACL + ห้าม Commit Git + Audit | **P1** | TS-SEC-05, TS-SEC-09 |
| **R-7** | DB กลางรั่ว | ข้อมูล Partner รั่ว | Encryption at Rest ของ DB + Access Control + ไม่เก็บ Credentials ใน DB | **P1** | TS-DATA-13, TS-SEC-09 |
| **R-8** | MFA เปลี่ยน (Reset/เปลี่ยนวิธี) | Login ใหม่ทำไม่ได้ → งานพัง | Runbook ระบุวิธี MFA ปัจจุบัน + Human-in-the-loop | **P1** | TS-RPA-F01 (Runbook), TS-MON-02 |
| **R-6** | Operator ลาออก/เปลี่ยนงาน | ไม่มีใคร Re-auth | Operator 2 คน (แนะนำ — OQ-C5) + Runbook ในที่ที่ทีมเข้าถึงได้ | **P2** | (กระบวนการ — ไม่ใช่ Technical Test) |

**สรุปลำดับ:** P0 = R-1/R-2/R-4/R-5 (RPA failure/bot/blocked — โฟกัสหลัก) · P1 = R-3/R-7/R-8 (Security/Data) · P2 = R-6 (Process)

---

## 7. รันได้ทันที vs รอ OQ/Spike/IT (Runnable Now vs Waiting)

> **จุดประสงค์ของส่วนนี้ (ตาม Handoff):** เพื่อให้ทีม Implement เริ่มส่วนที่พร้อมได้ก่อน — แยกชัดเจนว่า Scenario ไหน "รันได้ทันที" (รอเพียง Source Code) vs "รอ OQ/Spike/IT"

### 7.1 สัญลักษณ์สถานะ

| สัญลักษณ์ | ความหมาย |
|---|---|
| ✅ **รันได้ทันที** | ไม่ต้องรอการตัดสินใจ/Spike — รันได้เมื่อมี Source Code + Seed data (กลไก/กฎ นิยามในสเปคแล้ว) |
| 🔬 **รอ Spike** | ต้องรอผล Spike S1–S4 + บัญชีทดสอบจริงก่อน (ข้อมูลจริงจาก Dashboard) |
| 🟡 **รอการตัดสินใจเจ้าของ** | ต้องรอ OQ ที่ส่งเจ้าของแล้ว (Item #98 = Needs you) — ออกแบบ Scenario รองรับทั้งสองทางเลือก |
| 🔒 **รอ IT/Security** | ต้องรอการยืนยันจาก IT/Security (บัญชี, MFA, Audit level, Runbook) |

### 7.2 สรุปภาพรวม (ตามกลุ่ม)

| กลุ่ม | ✅ รันได้ทันที | 🔬 รอ Spike | 🟡 รอเจ้าของ | 🔒 รอ IT/Security |
|---|---|---|---|---|
| **RPA Failure (TS-RPA-F01..F08)** | F04 (Validation), F05 (Retry), F06 (Idempotent), F07 (Partial), F08 (Network timeout) | F01 (Session expired), F02 (Bot Detection), F03 (DOM changed) | — | — |
| **RPA Normal (TS-RPA-01..09)** | RPA-04 (Alias map), RPA-05 (Run metadata), RPA-06 (Read-only), RPA-08 (Manual Run — **OQ-UX-1 ปิด: Operator รันได้**), RPA-09 (Stale = **รายสัปดาห์ — OQ-R5 ปิด**) | RPA-01 (Session reuse), RPA-02 (6 Pathways), RPA-03 (Specializations), RPA-07 (Scrape approach) | — | — |
| **Data (TS-DATA-01..17)** | DATA-03 (2 สถานะ), DATA-04 (Not applicable), DATA-05 (Alias), DATA-06 (Retired), DATA-07 (Renewal Window), DATA-08 (Prerequisite), DATA-09 (Score), DATA-10 (Score breakdown = **รายหมวด — OQ-D4 ปิด**), DATA-11 (History), DATA-12 (Freshness), DATA-13 (No creds), DATA-14 (FY27), DATA-15 (Benefits), DATA-16 (Retention = **Snapshot รายวัน — OQ-D6 ปิด**), DATA-17 (No multi-tenant) | DATA-01 (27 rows), DATA-02 (6 Pathways vs จริง) | — | — |
| **Viewer (TS-VIEW-01..12)** | VIEW-01..12 (ทั้งหมด — OIDC flow นิยามแล้ว: Login สำเร็จ/ผิดพลาด-ยกเลิก/Session หมดอายุ → Re-login) | — | — | VIEW-01 (การจับคู่บทบาท Entra ID → แอป = OQ-QA-5 — รายละเอียด Implement ไม่บล็อกการทดสอบ) |
| **Monitoring (TS-MON-01..07)** | MON-01..07 (ทั้งหมด — MON-03 Stale = **รายสัปดาห์ (OQ-R5 ปิด)** · MON-06 **ค่าปัจจุบัน = Display-only (Alert แสดงในแอป)** — FR-MON-06 ยังเปิด (เจ้าของ+IT) · External channels (Email/Teams) = ทางเลือกอนาคต — ไม่บล็อกการ Implement) | — | — | — |
| **Security (TS-SEC-01..13)** | SEC-01, SEC-02, SEC-05..08, SEC-11, SEC-12 | SEC-03 (บัญชี Dedicated — รอ IT สร้าง) | — | SEC-03 (OQ-C2), SEC-04 (OQ-C3), SEC-10 (Least privilege — OQ-C2), SEC-13 (Audit level — OQ-C7) |
| **UI/UX (TS-UI-01..12)** | ทั้งหมด (UI-01..12) — มาตรฐาน §1.3/§7 บังคับ นิยามแล้ว | — | — | — |
| **Cross-cutting (TS-X-01..06)** | X-01..03, X-05, X-06 | X-04 (Performance — ต้องมีข้อมูลจริง) | — | — |

### 7.3 คำแนะนำสำหรับทีม Implement (เริ่มส่วนที่พร้อมก่อน)

1. **เริ่มได้ทันที (ไม่ต้องรออะไร):** **OIDC Login Flow (S01 → redirect Entra → callback → session — OQ-4 ปิดแล้ว)** · RBAC 403 · มาตรฐานสถานะ/คะแนน (§1.3/§7) · Display-only Alert · Last-good-data (Transactional per-run) · Retry/Backoff/Idempotent · Open Redirect Guard (บน `?next=` ของ OIDC callback) · Data Model (2 สถานะ, Alias, Prerequisite) · Error handling · Deep-link/URL state · **Stale Detection (รายสัปดาห์ — OQ-R5 ปิด)** · **คะแนนรายหมวด (`capability_score_breakdown` — OQ-D4 ปิด)** · **Requirements ใน DB (OQ-D5 ปิด)** · **Snapshot รายวัน (`snapshot` + `setting.retention_days` — OQ-D6 ปิด)** · **Operator Manual Run (`operatorCanRun` = เปิด — OQ-UX-1 ปิด)**
2. **~~เริ่มได้แต่ต้องยืนยันก่อน~~ → เจ้าของตอบ OQ ทั้ง 5 แล้ว (2026-12-24, Item #98):** ไม่เหลือ 🟡 (รอเจ้าของ) — OQ-R5/D4/D5/D6/UX-1 ปิดทั้งหมด · **FR-MON-06 ยังเปิด (เจ้าของ+IT)** แต่ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน)
3. **รอ Spike + บัญชีจริง:** Session Reuse · การรับข้อมูลจริงจาก Dashboard · Bot Detection · Endpoint จริง
4. **รอ IT/Security:** บัญชี Dedicated (OQ-C2) · MFA method (OQ-C3) · Audit level (OQ-C7) · Runbook (OQ-UX-9) · **App Registration ใน Entra + การจับคู่บทบาท (OQ-QA-5 — Implement/IT)**

---

## 8. เกณฑ์เข้า/ออก (Entry / Exit Criteria)

### 8.1 Entry Criteria (ก่อนเริ่มทดสอบ)

| # | เกณฑ์ | สถานะ |
|---|---|---|
| E-1 | Blueprint Package ครบ 6 เฟส (Phase 1–5 รีวิวผ่าน) | ✅ ครบแล้ว |
| E-2 | Spike S1–S4 มีแผน + เกณฑ์ผ่านชัดเจน (G-S1..S4) | ✅ นิยามแล้ว (`acceptance-criteria.md` §3.1) |
| E-3 | บัญชีทดสอบพร้อม (บัญชี Entra ID ทดสอบ Admin/Operator/Viewer + บัญชี RPA Dedicated) | 🟡 บัญชี Entra สร้างใน Test Tenant ได้ (รอ App Registration + กลุ่ม/Claim บทบาท — OQ-QA-5) · 🔒 บัญชี RPA รอ IT (OQ-C2) |
| E-4 | สภาพแวดล้อมทดสอบพร้อม (Local/Staging/Production-like) | 🟡 Local พร้อม · 🔒 Staging/Prod-like รอ OQ-C1 + IT |
| E-5 | Seed data พร้อม (ตารางทางการ 27 แถว + 6 Pathways + 4 Alias) | ✅ สร้างจาก PRD §6 ได้ทันที |
| E-6 | OQ ที่กระทบการทดสอบถูกส่งเจ้าของแล้ว (Item #98 = Needs you) | ✅ ส่งแล้ว |

### 8.2 Exit Criteria (ก่อนปิดการทดสอบ/Release)

| # | เกณฑ์ | เป้าหมาย |
|---|---|---|
| X-1 | Spike Gates G-S1..S4 ผ่านทั้งหมด (ก่อน Implement — A-2) | 4/4 ผ่าน |
| X-2 | Data Accuracy Gates G-D1..D4 ผ่าน | 4/4 ผ่าน |
| X-3 | Access & Security Gates G-A1..A4 ผ่าน | 4/4 ผ่าน |
| X-4 | Monitoring Gates G-M1..M3 ผ่าน | 3/3 ผ่าน |
| X-5 | ไม่มี Defect ระดับ S1 (Critical) เปิดค้าง | 0 เปิด |
| X-6 | Defect ระดับ S2 (Major) ผ่านการแก้ไขหรือมีแผนแก้ไขที่ตกลงแล้ว | 0 เปิด (หรือมีแผน) |
| X-7 | Success Criteria (SC-1..SC-5) วัดผลได้ | วัดแล้ว (`brd.md` §7) |
| X-8 | OQ ที่บล็อกการทดสอบถูกปิดแล้ว (หรือยอมรับความเสี่ยงโดยเจ้าของ) | ปิด/รับความเสี่ยง |

---

## 9. ความรุนแรงของข้อบกพร่อง (Defect Severity)

| ระดับ | ชื่อ | คำจำกัดความ | ตัวอย่าง | การตอบสนอง |
|---|---|---|---|---|
| **S1** | Critical / Blocker | ข้อมูลหาย/รั่ว · ระบบพังทั้งระบบ · ความปลอดภัยหลุด | Last-good-data ถูกทับด้วยข้อมูลเสีย · Credentials รั่วใน DB/Repo · RBAC bypass (Viewer เข้าหน้า Admin ได้) · RPA ถูกบล็อกถาวรและไม่มีแผนสำรอง | หยุดงาน → แก้ทันที |
| **S2** | Major | ฟังก์ชันหลักพังแต่มีทางเลี่ยง · ข้อมูลผิดแต่ไม่หาย | Alert ไม่ถูกส่งเมื่อเกิดเหตุ · Stale ไม่ถูกตรวจจับ · สถานะแสดงผิด (รวม 2 สถานะเป็นเดียว) · Alias mapping พัง (ค้นหาชื่อเก่าไม่พบ) | แก้ใน Sprint ปัจจุบัน |
| **S3** | Minor | ฟังก์ชันรองพัง · UI ไม่ตรงมาตรฐานแต่ความหมายถูก | สี/สัญลักษณ์ไม่ตรง §7 (แต่ข้อความถูก) · Empty state ไม่มีคำแนะนำ · Freshness Bar แสดงเวลาไม่ตรง | แก้ใน Sprint ถัดไป |
| **S4** | Trivial | ความสวยงาม · ข้อความ | ข้อความสะกดผิด · ช่องว่างไม่ตรง | แก้ตามโอกาส |

**เกณฑ์ Acceptance ของ Defect:** S1 = 0 เปิด · S2 = 0 เปิด (หรือมีแผน) · S3/S4 = ยอมรับได้ถ้าเจ้าของตกลง

---

## 10. Open Questions (QA) + Unknown / Requires Validation

### 10.1 Open Questions (QA-level — ส่ง Lead/เจ้าของ)

| # | ประเด็น | ทางเลือก | ข้อดี/เสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| **OQ-QA-1** | ความไม่ตรงกัน Handoff vs ไฟล์จริง: "G-D1..D6" (ไฟล์จริงมี G-D1..D4) · "R-1..R9" (ไฟล์จริงมี R-1..R8) | (ก) ยึดตามไฟล์จริง (แนะนำ — เอกสารนี้ทำแล้ว) · (ข) เพิ่ม G-D5/D6 + R9 ถ้ามีแหล่งอ้างอิง | (ก) สอดคล้องสเปคที่รีวิวผ่านแล้ว · (ข) ต้องระบุแหล่งที่มาของ G-D5/D6/R9 | Lead | เสนอ (ก) — รอ Lead ยืนยัน |
| **OQ-QA-2** | การทดสอบกับ Dashboard จริง (Spike S1–S4) ใช้บัญชีทดสอบจริงหรือบัญชี Production? | (ก) บัญชีทดสอบ Dedicated (แนะนำ — ไม่กระทบข้อมูล Production) · (ข) บัญชีที่มีอยู่ | (ก) ปลอดภัยแต่ต้องให้ IT สร้าง · (ข) เร็วแต่เสี่ยง | เจ้าของ + IT | รอ (ตาม OQ-C2) |
| **OQ-QA-3** | ขอบเขตการทดสอบ Performance (PERF-01) — เป้าหมายยังไม่กำหนด | (ก) กำหนดใน Phase 5/Implement · (ข) ทดสอบเชิงคุณภาพก่อน (ไม่ผูกตัวเลข) | (ก) วัดได้ชัดเจน · (ข) ไม่บล็อก | ทีม Implement | Unknown — เลื่อน |
| **OQ-QA-4** การทดสอบ A11y — มาตรฐานเฉพาะ (WCAG level) ยังไม่กำหนด | (ก) หลักการทั่วไป (`design-system.md` §8) · (ข) กำหนด WCAG level | (ก) พอใช้ · (ข) ชัดเจนกว่า | เจ้าของ/Lead | Unknown — เลื่อน |
| **OQ-QA-5** การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer) — OQ ใหม่จาก OQ-4 = SSO | (ก) Security Group/Claim ใน Entra ID (รวมศูนย์ที่ IdP) · (ข) ตาราง mapping ในแอป (`user.role`) | (ก) รวมศูนย์ + Onboard ผ่านกลุ่ม · (ข) ยืดหยุ่น แต่ต้องดูแลในแอป · กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์ | ทีม Implement/IT | เปิด — เลื่อนทีม Implement/IT (ไม่กระทบขอบเขตธุรกิจ — `api-spec.md` §8 ข้อ 10) |

### 10.2 Unknown / Requires Validation (จากสเปค — กระทบการทดสอบ)

| # | ประเด็น | วิธีตรวจสอบ | กระทบ Gate/Scenario |
|---|---|---|---|
| **U-D1** | จำนวน/ชื่อ Specializations จริง (~27) | Login บัญชีจริง → นับ | G-D2, TS-DATA-01 |
| **U-D2/U-D3** | Endpoint JSON / โครงสร้าง DOM จริง | Spike S2 (G-S2) + DevTools | G-S2, TS-RPA-07 |
| **U-D5** | Capability Score แสดงรายหมวดใน Dashboard จริงไหม | บัญชีจริง | G-D4, TS-DATA-10 |
| **U-R2/C1** | อายุ Session จริง | Spike S1 (G-S1) | G-S1, TS-RPA-01, TS-RPA-F01 |
| **U-C2/U-D7** | Bot Detection / Rate Limit | Spike S4 (G-S4) | G-S4, TS-RPA-F02 |
| **U-C6** | "Persistent browser session" policy เปิดไหม | ถาม IT | อายุ Session |
| **U-D8** | Locale ของ Dashboard (Scrape ภาษาไหน) | เทียบ 2 Locale | TS-RPA-02/03 |
| **U-UI-1** | ค่า `renewal_status` จริง | ยืนยันกับ Dashboard จริง | TS-DATA-03, TS-UI-06 |
| **U-C5** | บทบาท "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full | ตรวจใน Entra / Partner Center | TS-SEC-10 |

### 10.3 OQ ที่รอการตัดสินใจ (จาก Phase 1–5 ที่เลื่อนมา — อย่าตัดสินใจแทนเจ้าของ)

**รอเจ้าของ (Item #98 = Needs you):**
- **OQ-C5/C6** (Operator สำรอง / ความเสี่ยง R-4) → กระทบ R-6, แผนสำรอง
- **OQ-R4** (AI Browser Agent fallback) → ไม่บล็อกการทดสอบ
- **FR-MON-06** (ช่องทาง Alert ภายนอก — เจ้าของ+IT) → กระทบ TS-MON-06 — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — **ไม่บล็อกการ Implement** (ทีม Implement สร้าง Display-only ตามโครงสร้างปัจจุบัน) (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6, `prd.md`)

**รอทีม Implement/IT (ไม่กระทบขอบเขตธุรกิจ):**
- **OQ-QA-5** (การจับคู่ Entra ID → บทบาทแอป — Security Group/Claim vs ตาราง mapping) → วิธีจัดสิทธิ์ผู้ใช้ทดสอบ, ตาราง `user`/`role` (`api-spec.md` §8 ข้อ 10)
- **App Registration ใน Entra ID** (Client ID/Secret, Redirect URI/Callback, Scope — Single Tenant) → เงื่อนไขก่อนทดสอบ OIDC (`api-spec.md` §2.2)

**รอ Security/IT:**
- **OQ-C7** (ระดับ Audit) → กระทบ TS-SEC-13
- **OQ-UX-9** (Runbook = Wiki — สมมติฐานทำงาน) → กระทบ TS-MON-02 (ลิงก์ Runbook)

**คอนเฟิร์มแล้ว ใช้ต่อ (ไม่เปิดซ้ำ):** **OQ-4/OQ-UX-3 = SSO Entra ID (OIDC)** (เจ้าของ 2026-12-24, Item #98 — SEC-08 ตรงตามตัวอักษร) · **OQ-R5 = ความถี่ Scrape รายสัปดาห์** (เจ้าของ 2026-12-24, Item #98) · **OQ-D4 = เก็บรายหมวด** (เจ้าของ 2026-12-24, Item #98) · **OQ-D5 = Requirements ใน DB** (เจ้าของ 2026-12-24, Item #98) · **OQ-D6 = Snapshot รายวัน** (เจ้าของ 2026-12-24, Item #98) · **OQ-UX-1 = Operator รันได้ (เปิด)** (เจ้าของ 2026-12-24, Item #98) · **OQ-C1 = Azure VM · OQ-C2 = Dedicated Service Account · OQ-C3 = Push + Human-in-the-loop · OQ-C4 = Azure Key Vault** (เจ้าของ 2026-12-25, Item #98 — ตามข้อเสนอ; เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี + บทบาท Partner Admin · นโยบาย MFA) · OQ-UX-10=(ข) Display-only · DR-01 org-only · DR-05 RPA route · OQ-UI-1..5 (ทุกข้อ (ก)) · OQ-UX-1..8

---

## 11. สรุปการแมป (Traceability Summary)

> รายละเอียดเต็ม → `test-scenarios.md` §9 (Traceability Matrix: Scenario → AC → FR/BR/DR)

| Gate | ข้อกำหนดที่กระทบหลัก | Scenario |
|---|---|---|
| **Spike (G-S1..S4)** | FR-RPA-01/10 (A-2/A-4), AC-RPA-01/05/10 | TS-RPA-01, TS-RPA-07, TS-RPA-F01, TS-RPA-F02 |
| **Data Accuracy (G-D1..D4)** | FR-RPA-02/03, FR-DATA-01..05, AC-RPA-02/03/07, AC-DATA-01..05 | TS-DATA-01..09 |
| **Access & Security (G-A1..A4)** | FR-VIEW-01/05, FR-DATA-07, BR-SEC-01..06, AC-VIEW-01/05, AC-SEC-01..06, SEC-08 (OIDC) | TS-VIEW-01/05/11/12, TS-SEC-01..13 |
| **Monitoring (G-M1..M3)** | FR-MON-01..05, AC-MON-01..05, AC-RPA-04/05/06 | TS-MON-01..07, TS-RPA-F04/F07 |

---

## 12. สรุป

- **ขอบเขต:** 5 ด้าน (RPA Pipeline · Web App · Data · Security · Monitoring) — นอกขอบเขต 7 ข้อ (C-5..C7, OQ-UX-10, OQ-UI-5)
- **ระดับการทดสอบ:** 4 ระดับ (Spike → Integration → System → Acceptance Gates)
- **Gates:** G-S1..S4 (Spike) · G-D1..D4 (Data) · G-A1..A4 (Security) · G-M1..M3 (Monitoring) = 15 Gates
- **ลำดับความสำคัญ:** P0 = R-1/R-2/R-4/R-5 (RPA failure/bot/blocked) · P1 = R-3/R-7/R-8 · P2 = R-6
- **รันได้ทันที:** ส่วนใหญ่ (OIDC Login Flow · RBAC · UI standard · Last-good-data · Alert · Data Model · Stale รายสัปดาห์ · คะแนนรายหมวด · Requirements ใน DB · Snapshot รายวัน · Operator Manual Run) — รอเพียง Source Code + App Registration ใน Entra
- **รอ:** Spike S1–S4 (ข้อมูลจริง) · IT/Security (บัญชี, MFA, Audit, การจับคู่บทบาท — OQ-QA-5) · **OQ เจ้าของที่เหลือ: C5/C6, R4** (R5/D4/D5/D6/UX-1 ปิดแล้ว 2026-12-24 · C1/C2/C3/C4 ปิดแล้ว 2026-12-25 — รอดำเนินการโดย IT) · **FR-MON-06 ยังเปิด (เจ้าของ+IT)** — ค่าปัจจุบัน = Display-only (Alert แสดงในแอป) · External channels (Email/Teams) = ทางเลือกอนาคต — ไม่บล็อกการ Implement
- **Auth = SSO Entra ID (OIDC)** — คอนเฟิร์มแล้ว (OQ-4 ปิด, 2026-12-24) · SEC-08 ตรงตามตัวอักษร (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB)
- **Defect:** S1 (Critical) = 0 เปิด · S2 (Major) = 0 เปิด (หรือมีแผน)

---

## 13. Lead Review Decisions (ลีด - หอยคุง · 2026-12-24)

> รีวิวโดย Lead เทียบกับไฟล์จริงทุกเฟส (02-requirements, 03-ux, 04-ui, 05-architecture) — **ผลรีวิว: ผ่าน (Pass)**

| # | ประเด็น | คำตัดสิน Lead | เหตุผล |
|---|---|---|---|
| 1 | **OQ-QA-1** (Handoff ระบุ "G-D1..D6" / "R-1..R9" แต่ไฟล์จริงมี G-D1..D4 / R-1..R8) | **(ก) ยึดตามไฟล์จริง** — G-D1..D4 + R-1..R8 | ตรวจแล้ว: `acceptance-criteria.md` §Gate มี G-D1..D4 จริง · `brd.md` §8 มี R-1..R8 จริง — Handoff ของ Lead มีพิมพ์ผิด QA จับได้และยึดไฟล์จริง ถูกต้อง |
| 2 | **OQ-QA-2** (บัญชีทดสอบ Spike S1–S4) | เลื่อนไปพร้อม **OQ-C2** (เจ้าของ + IT) | ขึ้นกับคำตัดสินใจบัญชี RPA — ยังไม่ตอบ |
| 3 | **OQ-QA-3 / OQ-QA-4** (Performance targets / WCAG level) | เลื่อนทีม Implement | ไม่บล็อกการทดสอบ — มี Unknown flags ครบ |
| 4 | **OQ-QA-5** (Entra ID → บทบาทแอป) | รับเป็น OQ ใหม่ — เลื่อนทีม Implement/IT | OQ ที่ถูกต้องจาก OQ-4 = SSO · กระทบตาราง `user`/`role` — ไม่บล็อก Scope ธุรกิจ (ตรงกับ `api-spec.md` §8 ข้อ 10 + `database-erd.md` §7 ข้อ 7) |
| 5 | จำนวน Scenario | **84** (ตามไฟล์ §12.1) | ข้อความส่งมอบระบุ 82 — ไฟล์เพิ่ม TS-VIEW-11/12 หลัง OQ-4 ปิด · ยึดตามไฟล์ |
| 6 | **การตัดสินใจเจ้าของล่าสุด (Item #98, 2026-12-24)** — OQ-R5 = **รายสัปดาห์** · OQ-D4 = **เก็บรายหมวด** · OQ-D5 = **Requirements ใน DB** · OQ-D6 = **Snapshot รายวัน** · OQ-UX-1 = **Operator รันได้ (เปิด)** | บันทึกแล้ว — **OQ ทั้ง 5 ปิด** | Scenario ที่ติด 🟡 (TS-DATA-10/11/16, TS-RPA-08/09, TS-MON-03/06) ให้ตีความว่า OQ ตอบแล้ว — QA อัปเดตสถานะในไฟล์ |
| 7 | OQ ที่ยังเปิด (ไม่บล็อก Blueprint) | OQ-C1/C2/C3 (ที่รัน/บัญชี/MFA — เจ้าของ+IT) · OQ-C5/C6 · OQ-R4 · OQ-C7 · OQ-UX-9 · OQ-QA-5 | ตามตาราง §10.3 — ส่งทีม Implement/IT + เจ้าของเมื่อพร้อม |

> **Addendum (2026-12-25 — เจ้าของคอนเฟิร์มตามข้อเสนอ, Item #98):** OQ-C1/C2/C3 (+C4) ที่ข้อ 7 ข้างบน **ปิดแล้ว** — C1 = Azure VM · C2 = Dedicated Service Account · C3 = Push + Human-in-the-loop · C4 = Azure Key Vault · §10.3 อัปเดตแล้ว (ย้ายไป "คอนเฟิร์มแล้ว") · TS-SEC-03/04/10 ยัง 🔒 (รอดำเนินการโดย IT) · เหลือ OQ เจ้าของ: C5/C6 · R4 · FR-MON-06

**สรุป:** Test Strategy + Test Scenarios ครบถ้วน — Traceability ต่อ AC/FR/BR/DR ครบ (AC-RPA-01..10, AC-DATA-01..08, AC-VIEW-01..08, AC-MON-01..06, AC-SEC-01..06) · Gates 15 (G-S1..S4, G-D1..D4, G-A1..A4, G-M1..M3) · RPA Failure Scenarios 8 ข้อครบตามสเปค · OIDC flow ถูกต้อง (TS-VIEW-01/11/12) · **ผ่าน — ปิด Phase 6 / Blueprint Package**

---

*จบเอกสาร Test Strategy · Phase 6 — Quality & Roadmap · ผู้จัดทำ: ถ่านจัง - ทดสอบ (QA) · 2026-12-24 · Item #99*
