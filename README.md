# ez-mpcs — Microsoft Partner Center Specialization Data Hub (Blueprint Package)

Web app ดึงข้อมูล Microsoft Partner Center (Specialization topic) ผ่าน **RPA** → พักลง DB → ผู้มีส่วนได้ส่วนเสียดูรายละเอียดได้โดยไม่ต้องมีสิทธิ Partner Center ของตัวเอง
(โครงการใหม่ — ยังไม่มี Source Code · Blueprint ชุดนี้คือการ **ระบุสเปคทั้งหมด** ก่อนส่งต่อทีม Implement)

- **ProductLead (ผู้ประสานงาน/รีวิว):** ลีด - หอยคุง
- **สถานะ:** **Blueprint Package ครบ 6/6 เฟส — รีวิวผ่านทั้งหมด · พร้อมส่งต่อทีม Implement** · OQ ที่ยังเปิด (ไม่บล็อกการส่งมอบสเปค): OQ-C5/C6 · OQ-R4 · OQ-C7 · OQ-UX-9 · FR-MON-06 (ช่องทาง Alert ภายนอก — เจ้าของ+IT, ค่าปัจจุบัน = Display-only) · **OQ-C1/C2/C3/C4 ปิดแล้ว (2026-12-25 — Azure VM / Dedicated Account / Push+HITL / Key Vault) — เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี Dedicated + บทบาท Partner Admin · ยืนยันนโยบาย MFA**
- **เอกสารต้นฉบับ:** `00-brief/project-brief.md` (ห้ามแก้ไข) + `00-feasibility/feasibility-report.md` (ผลวิจัย)
- **การตัดสินใจของเจ้าของ (2026-12-22):** **RPA route directly** — ยอมรับความเสี่ยงทางไม่ทางการ · เริ่ม Blueprint ทันที (Item #73)

## โครงสร้างโฟลเดอร์

| โฟลเดอร์ | Phase | Deliverables | ผู้รับผิดชอบ |
|---|---|---|---|
| `00-brief/` | — | Original brief จากเจ้าของ — **ห้ามแก้ไข** | ProductLead (บันทึก) |
| `00-feasibility/` | — | รายงานวิจัยความเป็นไปได้ (API vs RPA) — **ห้ามแก้ไข** | ProductLead |
| `01-research/` | Phase 1: Research | RPA Tooling Research, Dashboard Structure Research, Credential Management Research | หา - ช้างคุง (ProductResearcher) |
| `02-requirements/` | Phase 2: Requirements | BRD, PRD, Business Rules, Acceptance Criteria | คิด - กาจัง (BusinessAnalyst) |
| `03-ux/` | Phase 3: UX Design | Sitemap, User Journey & User Flow, Screen Inventory | เส้น - หมึกจัง (UX) |
| `04-ui/` | Phase 4: UI Design | Wireframes, UI Design System, Component Specifications | วาด - ห่านจัง (UI) |
| `05-architecture/` | Phase 5: Solution Architecture | System Architecture (รวม RPA Pipeline), API Specification, Database ERD, Security Requirements | เข็น - ตุ่นคุง (SolutionArchitect) |
| `06-quality-roadmap/` | Phase 6: Quality & Roadmap | Test Strategy, Test Scenarios | ถ่านจัง - ทดสอบ (QA) |

Specialist เขียนได้เฉพาะในโฟลเดอร์เฟสของตัวเอง — ห้ามแตะไฟล์ของเฟสอื่นหรือ `00-brief/`, `00-feasibility/`

## ลำดับเฟส (รีวิวผ่านก่อนเปิดเฟสถัดไปทุกครั้ง)

1. **Phase 1 — Research:** RPA Tooling (Playwright/Selenium/Power Automate/UiPath ฯลฯ), Dashboard Structure (หน้า Membership → Specializations มีข้อมูลอะไร), Credential Management (Service Account + MFA), Data Model ยืนยันจากเอกสาร
2. **Phase 2 — Requirements:** BRD, PRD (elaborated จาก brief), Business Rules, Acceptance Criteria
3. **Phase 3 — UX:** Sitemap, User Journey & User Flow, Screen Inventory
4. **Phase 4 — UI:** Wireframes, UI Design System, Component Specifications
5. **Phase 5 — Architecture:** System Architecture (RPA Pipeline + Scheduler + DB + Web App), API Specification, Database ERD, Security Requirements (รวม Credential Vault)
6. **Phase 6 — Quality & Roadmap:** Test Strategy, Test Scenarios (รวม RPA Failure Scenarios)

## กติกาทำงาน

1. ทำงานตามลำดับ Phase 1 → 6; ProductLead รีวิวงานทุกชิ้นกับ **ไฟล์จริง** ก่อนเปิด Phase ถัดไป (อย่าเชื่อรายงานอย่างเดียว)
2. เอกสารทั้งหมดเป็น Markdown ภาษาไทยเป็นหลัก (ศัพท์เทคนิคภาษาอังกฤษใช้ได้)
3. **ห้ามเขียน Source Code** ในขั้นนี้ — มุ่งเน้น Research, Requirements, UX/UI และ Technical Specification
4. ข้อมูลที่ไม่ชัดเจน/ต้องยืนยัน: ระบุเป็น **Open Questions** พร้อมทางเลือก + ข้อดีข้อเสีย — ห้ามตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ
5. ทุกข้อสรุปทางเทคนิคต้องมี **หลักฐานอ้างอิง** (เอกสารทางการที่ระบุได้ หรือแหล่งภายนอก) — ข้อมูลที่ระบุไม่ได้ให้แสดงเป็น **Unknown / Requires Validation**
6. ติดตามความคืบหน้าผ่าน Orca Items (เจ้าของ: ลีด - หอยคุง)

## สถานะ

- 2026-12-22: สร้างโครงการ · วิจัยความเป็นไปได้เสร็จ (`00-feasibility/feasibility-report.md`) · เจ้าของคอนเฟิร์ม **RPA route** (Item #73) · สร้าง `00-brief/project-brief.md` · เปิด Phase 1 (หา - ช้างคุง)
- 2026-12-22: **Phase 1 รีวิวผ่าน** (3 ไฟล์ใน `01-research/` ตรวจกับไฟล์จริงแล้ว — RPA Tooling 259 / Dashboard Structure 213 / Credential Management 204 บรรทัด) · **Lead Review Decisions** บันทึกในแต่ละไฟล์: OQ-D2=แยก Qualification/Renewal Status · OQ-R2=TypeScript/Node (สมมติฐาน) · OQ-D3/R6=เลื่อนไป Spike S2 · **OQ ที่กระทบขอบเขตธุรกิจส่งเจ้าของแล้ว (Item #75 = Needs you):** OQ-D1 (ขอบเขตข้อมูล — สำคัญสุด), OQ-C1/C2/C3 (บัญชี+MFA+ที่รัน), OQ-D4/D5/D6 (ข้อมูล), OQ-R5 (ความถี่) · Item #74 = Done · **เปิด Phase 2** (คิด - กาจัง, Item #76 = In progress)
- 2026-12-22: **OQ-D1 ปิดแล้ว** — เจ้าของคอนเฟิร์ม **"ข้อมูลขององค์กรเราเท่านั้น"** (Item #75 = Done) · Assumption A-1 ใน Phase 2 กลายเป็น **คอนเฟิร์มแล้ว** · แจ้งคิด - กาจังบน Item #76 แล้ว · OQ ที่เหลือ (C1/C2/C3, D4/D5/D6, R5, C5, C6) **ไม่บล็อก Phase 2** — เลื่อนไป Phase 5 (Architecture) + Spike/IT
- 2026-12-24: **Phase 2 รีวิวผ่าน** (4 ไฟล์ใน `02-requirements/` ตรวจกับไฟล์จริงแล้ว — BRD 211 / PRD 358 / Business Rules 133 / Acceptance Criteria 163 บรรทัด) · A-1/DR-01 คอนเฟิร์มถูกต้อง · OQ เลื่อน Phase 5 พร้อมทางเลือก · แก้ความขัดแย้งจำนวน Specializations (26→27 แถว, ผูก U-D1) · Item #76 = Done · **เปิด Phase 3** (เส้น - หมึกจัง, UX — Sitemap, User Journey & User Flow, Screen Inventory)
- 2026-12-24: **Phase 3 รีวิวผ่าน** (3 ไฟล์ใน `03-ux/` ตรวจกับไฟล์จริงแล้ว — Sitemap 186 / User Journey & Flow 384 / Screen Inventory 285 บรรทัด) · **Lead Review Decisions** บันทึกใน `03-ux/sitemap.md` §8 + `03-ux/user-journey-flow.md` §10: OQ-UX-1/2/4/5/6/7/8 = ตัดสินแล้ว (UX-level) · OQ-UX-3 = เลื่อนตาม OQ-4 (Phase 5) · OQ-UX-9 = สมมติฐาน Wiki (ยืนยัน Phase 5) · **OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (2026-12-24): (ข) แสดงเตือนบน UI (BR-ST-03) เพียงพอ — ไม่เพิ่ม Push Alert รอบนี้, ทบทวนใน Phase 5** (Item #93 = Done) · Item #92 = Done · **เปิด Phase 4** (วาด - ห่านจัง, UI — Wireframes, UI Design System, Component Specifications)
- 2026-12-24: **Phase 4 รีวิวผ่าน** (3 ไฟล์ใน `04-ui/` ตรวจกับไฟล์จริงแล้ว — Wireframes 823 / Design System 289 / Component Specs 396 บรรทัด) · S01–S11 + App Shell + K01–K12 ครบ · มาตรฐานสถานะ/คะแนนแยก "ข้อเสนอ" (§2–§6) vs "บังคับ" (§7 ตาม §1.3 + BR-ST/BR-CS) ชัดเจน · **OQ-UI-1..5 = ตัดสินแล้ว (ทุกข้อ (ก) — UI-level ไม่กระทบขอบเขตธุรกิจ)** · K08–K12 รับทั้งหมด · **Lead Review Decisions** บันทึกใน `04-ui/wireframes.md` §18 + `design-system.md` §12 + `component-specs.md` §14 · Item #94 = Done · **เปิด Phase 5** (เข็น - ตุ่นคุง, Architecture — System Architecture, API Spec, Database ERD, Security Requirements)
- 2026-12-24: **Phase 5 รีวิวผ่าน** (4 ไฟล์ใน `05-architecture/` ตรวจกับไฟล์จริงแล้ว — System Architecture 279 / API Spec 236 / Database ERD 309 / Security Requirements 250 บรรทัด) · ส่วนประกอบ 5 ส่วน + Pipeline 5 ขั้น + BR-SEC-01..06 แมปการควบคุมจริง + Gate G-A1..A4 · 11 ตารางครอบคลุม Data Model + DR-01..04 · **Lead Review Decisions** บันทึกใน `05-architecture/system-architecture.md` §11 + `api-spec.md` §10 + `database-erd.md` §9 + `security-requirements.md` §11 · Item #96 = Done · **OQ ที่กระทบขอบเขตธุรกิจส่งเจ้าของแล้ว** (Needs-you item — แกนกลาง: OQ-4/OQ-UX-3 Auth) · **เปิด Phase 6** (ถ่านจัง - ทดสอบ, Quality & Roadmap)
- 2026-12-24: **เจ้าของตัดสินใจ Auth = SSO Entra ID (OIDC)** (Item #98) — OQ-4/OQ-UX-3 ปิด · SEC-08 ตรงตามตัวอักษร (ไม่มีรหัสผ่านผู้ใช้ในแอป/DB) · Architect อัปเดต 4 ไฟล์ `05-architecture/` เป็น OIDC flow แล้ว · QA แจ้งเขียน Auth scenarios เป็น OIDC flow (redirect → callback → session)
- 2026-12-24: **Phase 6 รีวิวผ่าน** (2 ไฟล์ใน `06-quality-roadmap/` ตรวจกับไฟล์จริงแล้ว — Test Strategy 12 หมวด / Test Scenarios **84 scenarios** 8 กลุ่ม) · Traceability Matrix ครบทุกเส้น (AC-RPA-01..10, AC-DATA-01..08, AC-VIEW-01..08, AC-MON-01..06, AC-SEC-01..06 + Gates 15 + Risks R-1..R8) · RPA Failure Scenarios (TS-RPA-F01..08) ครอบคลุมตามสเปค · OIDC flow ถูกต้อง (TS-VIEW-01/11/12) · **Lead Review Decisions** บันทึกใน `06-quality-roadmap/test-strategy.md` §13 + `test-scenarios.md` §13 · OQ-QA-1 = (ก) ยึดไฟล์จริง (G-D1..D4 + R-1..R8) · Item #99 = Done
- 2026-12-24: **เจ้าของตอบ OQ ขอบเขต 5 ข้อ** (Item #98) — OQ-R5 = **รายสัปดาห์** · OQ-D4 = **เก็บรายหมวด** · OQ-D5 = **Requirements ใน DB** · OQ-D6 = **Snapshot รายวัน** · OQ-UX-1 = **Operator รันได้ (เปิด)** · ส่งต่อ Architect (อัปเดต `05-architecture/`) + QA (อัปเดตสถานะ Scenario ใน `06-quality-roadmap/`) แล้ว · **ยังเหลือ OQ-C1/C2/C3** (ที่รัน RPA / บัญชี / MFA — เจ้าของ + IT)
- 2026-12-24: **Blueprint Package ครบ 6/6 เฟส — รีวิวผ่านทั้งหมด** · กำลังส่งต่อทีม Implement (รอการอัปเดตไฟล์ตามการตัดสินใจเจ้าของ + OQ-C1/C2/C3)
- 2026-12-24: **FR-MON-06 fix + Item #102 = Done** — QA ย้าย FR-MON-06 กลับเป็น "รอเจ้าของ (เจ้าของ+IT)" ทั้ง 2 ไฟล์ (`test-scenarios.md` + `test-strategy.md`) ให้สอดคล้องไฟล์ Architecture (`system-architecture.md` §8 ข้อ 6, `api-spec.md` §8 ข้อ 6) · TS-MON-06 ยัง ✅ (Display-only เป็นเป้าหมายที่ Build จริง) · ตัวเลขไม่เปลี่ยน (✅70/🔬10/🟡0/🔒4=84) · Lead รีวิวผ่าน · **Blueprint Package พร้อมส่งทีม Implement** · OQ ที่ยังเปิด (ไม่บล็อกสเปค): OQ-C1/C2/C3 + FR-MON-06 (เจ้าของ+IT)
- 2026-12-25: **เจ้าของคอนเฟิร์ม OQ-C1/C2/C3 ตามข้อเสนอ (Item #98)** — C1 = **Azure VM** · C2 = **Dedicated Service Account** · C3 = **Push + Human-in-the-loop** · C4 = **Azure Key Vault** · อัปเดตไฟล์แล้ว: `05-architecture/` (`system-architecture.md` §3.2/§8 ข้อ 3/4 + §11 addendum · `security-requirements.md` §2/§3.2/§8 ข้อ 2/3 + §11 addendum) + `06-quality-roadmap/` (`test-scenarios.md` §11.3/§13 addendum + สถานะ TS-SEC-03/04/10 · `test-strategy.md` §10.3/§12/§13 addendum) · เหลืองาน IT: ยืนยัน Azure infra · สร้างบัญชี Dedicated + บทบาท Partner Admin · ยืนยันนโยบาย MFA · **Item #98 = Done**