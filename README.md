# ez-mpcs — Microsoft Partner Center Specialization Data Hub (Blueprint Package)

Web app ดึงข้อมูล Microsoft Partner Center (Specialization topic) ผ่าน **RPA** → พักลง DB → ผู้มีส่วนได้ส่วนเสียดูรายละเอียดได้โดยไม่ต้องมีสิทธิ Partner Center ของตัวเอง
(โครงการใหม่ — ยังไม่มี Source Code · Blueprint ชุดนี้คือการ **ระบุสเปคทั้งหมด** ก่อนส่งต่อทีม Implement)

- **ProductLead (ผู้ประสานงาน/รีวิว):** ลีด - หอยคุง
- **สถานะ:** Phase 1 — RPA & Technical Research (กำลังดำเนินการ)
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