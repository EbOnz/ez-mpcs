# ez-mpcs — Project Brief

> **เอกสารต้นฉบับจากเจ้าของ + สรุปการวิจัย — ห้ามแก้ไข** (ถ้าจะเพิ่มข้อมูลให้สร้างไฟล์แยกในโฟลเดอร์เฟส)
> **บันทึกโดย:** ลีด - หอยคุง (ProductLead) · **วันที่:** 2026-12-22

---

## 1. ภาพรวมโครงการ

**ez-mpcs** — Web app ที่ดึงข้อมูล **Microsoft Partner Center หัวข้อ Specialization** (Solutions Partner designations + specializations) ผ่าน **RPA** → พักข้อมูลลง **DB** → ผู้มีส่วนได้ส่วนเสียเข้ามาดูรายละเอียดได้ **โดยไม่ต้องมีสิทธิ Microsoft Partner Center ของตัวเอง** (ระบบกลางถือสิทธิแทนแล้วแสดงข้อมูลให้)

**ที่มา (จากเจ้าของ, 2026-12-22):**
> "Build a web app 'ez-mpcs' that pulls Microsoft Partner Center data (Specialization topic) via API or RPA, stores it in a DB, and lets stakeholders view details without needing individual Microsoft Partner Center access."

---

## 2. สรุปการวิจัยความเป็นไปได้ (Feasibility)

> เอกสารเต็ม: `00-feasibility/feasibility-report.md` · Item #73

| ข้อค้นพบ | รายละเอียด |
|---|---|
| **API ทางการไม่ครอบคลุม** | Core REST API (`api.partnercenter.microsoft.com/v1`, ~180 operations) + Insights API — **ไม่มี** endpoint ของ Designation/Specialization (ตรวจจาก Java SDK registry + Insights Data Definitions ครบทุกหน้าแล้ว) |
| **ข้อมูลอยู่ใน Dashboard** | `partner.microsoft.com/dashboard/v2/membership/workspace/overview` → Membership → Specializations · สิทธิ์: **Microsoft AI Cloud Partner Program partner admin** เท่านั้น |
| **Internal API มีจริง (ไม่ทางการ)** | พิสูจน์จาก AADInternals (`MSPartner.ps1`) — Dashboard มี JSON API ภายในที่เรียกด้วย User Bearer Token ได้ |
| **.NET SDK Archived** | ตั้งแต่ v3.4.0 (พ.ค. 2023) — Microsoft ไม่ลงทุนทาง SDK |

**การตัดสินใจของเจ้าของ (2026-12-22, Item #73):**
> **"RPA route directly — accept the risk of the unofficial route, start the blueprint immediately"**

→ ใช้ **RPA** เป็นทางหลักในการดึงข้อมูล · ยอมรับความเสี่ยงเรื่องไม่ทางการ · เริ่ม Blueprint ทันที

---

## 3. Data Model (จากเอกสารทางการ Microsoft)

### 3.1 Solutions Partner Designations (6 ตัว, ต่อ Solution Area)

| Solution Area | Designation |
|---|---|
| Data & AI (Azure) | Solutions Partner for Cloud & AI Platforms |
| Digital & App Innovation (Azure) | Solutions Partner for Cloud & AI Platforms |
| Infrastructure (Azure) | Solutions Partner for Cloud & AI Platforms |
| Business Applications | Solutions Partner for AI Business Solutions |
| Modern Work | Solutions Partner for AI Business Solutions |
| Security | Solutions Partner for Security |

**ข้อมูลต่อ Designation:** สถานะ (**In progress / Qualified / Enrolled**) · **Partner Capability Score** (ต้อง ≥70/100, ทุก Metric >0) · วันครบรอบ (Anniversary) · หน้าต่างต่ออายุ (Qualification Eligibility Window)

### 3.2 Specializations (~27 ตัว, ผูกกับ Designation)

- แต่ละ Specialization ผูกกับ Solution Area/Designation อย่างน้อย 1 ตัว (เป็นเงื่อนไขก่อน — prerequisite)
- ตัวอย่าง: Calling for Microsoft Teams (Modern Work), Cloud Security (Security), Finance (Business Applications), SAP on Azure (Infrastructure), AI and Machine Learning on Microsoft Azure (Data & AI OR Digital & App Innovation)
- **FY27 เพิ่ม:** Frontier Partner specialization, Agentic Business Solutions specialization
- **ข้อมูลต่อ Specialization:** สถานะ · ความคืบหน้า Requirements · **Requirements** (Certifications, Customer References, Audit — ต่างกันตามตัว) · วันหมดอายุ

### 3.3 แหล่งข้อมูลทางการ (ใช้อ้างอิงในเอกสาร Blueprint)

- `learn.microsoft.com/en-us/partner-center/membership/introduction-to-pcs` (ตาราง Specialization → Designation mapping)
- `learn.microsoft.com/en-us/partner-center/membership/specializations` + `specializations-apply`
- `learn.microsoft.com/en-us/partner-center/membership/partner-capability-score`
- `learn.microsoft.com/en-us/partner-center/membership/solutions-partner-faq`

---

## 4. ขอบเขตโครงการ (Scope)

### ในขอบเขต (In Scope)
1. **RPA Collection** — ดึงข้อมูล Designation + Specialization จาก Partner Center Dashboard (Membership workspace) ด้วยบัญชีที่ระดับ Partner Admin
2. **Data Storage** — พักข้อมูลลง DB (โครงสร้างตาม Data Model §3) + ประวัติการเปลี่ยนสถานะ (history/audit)
3. **Viewer Web App** — ผู้มีส่วนได้ส่วนเสียดูรายละเอียดผ่านเว็บ **ไม่ต้องมีสิทธิ Partner Center** · Role-based viewing
4. **Monitoring** — แจ้งเตือนเมื่อ RPA ล้มเหลว/ข้อมูลไม่อัปเดต (RPA เปราะบาง — ต้องมี)

### นอกขอบเขต (Out of Scope — เวอร์ชันแรก)
- การเขียนกลับ (write-back) ไปยัง Partner Center — **อ่านอย่างเดียว**
- ข้อมูลโปรแกรมอื่น (CSP, billing, customers, analytics) — มุ่งเฉพาะ **Specialization topic**
- การจัดการ Credentials/MFA เอง (ใช้กลไกที่เจ้าของกำหนด — ดู OQ-2)

---

## 5. Open Questions (รอสั่งเจ้าของ / แก้ในเฟส)

| # | คำถาม | สถานะ | ผู้ตอบ |
|---|---|---|---|
| OQ-1 | **ต้องการข้อมูลอะไรแน่นอน?** (สถานะ Designation + คะแนน + วันครบรอบ? สถานะ Specialization + ความคืบหน้า Requirements? Customer References? Audit?) | เปิด | เจ้าของ |
| OQ-2 | **มีสิทธิ์ Partner Center ไหม?** ใครเป็น Partner Admin? สร้าง **บัญชีเฉพาะสำหรับระบบ** ได้ไหม? (RPA ต้องใช้ Login + MFA) | เปิด | เจ้าของ |
| OQ-3 | **ข้อมูลต้องสดแค่ไหน?** (Sync รายวัน/รายสัปดาห์ หรือดูตามต้องการ?) | เปิด | เจ้าของ |
| OQ-4 | **ผู้ใช้งานคือใคร + Login ยังไง?** (แบบ ez-hotseat: ผู้ใช้ภายใน + Role?) | เปิด | เจ้าของ |
| OQ-5 | **Deploy ที่ไหน?** (On-prem แบบ ez-hotseat หรือ Cloud?) | เปิด | เจ้าของ |
| OQ-6 | ~~ยอมรับความเสี่ยงทางไม่ทางการได้ไหม?~~ | **ปิด** — เจ้าของเลือก RPA ล้วน (2026-12-22) | เจ้าของ |

---

## 6. โครงสร้าง Blueprint (6 เฟส)

| Phase | โฟลเดอร์ | Deliverables | ผู้รับผิดชอบ |
|---|---|---|---|
| 1 | `01-research/` | RPA Tooling Research, Dashboard Structure Research, Credential Management Research | หา - ช้างคุง |
| 2 | `02-requirements/` | BRD, PRD, Business Rules, Acceptance Criteria | คิด - กาจัง |
| 3 | `03-ux/` | Sitemap, User Journey & User Flow, Screen Inventory | เส้น - หมึกจัง |
| 4 | `04-ui/` | Wireframes, UI Design System, Component Specifications | วาด - ห่านจัง |
| 5 | `05-architecture/` | System Architecture (รวม RPA Pipeline), API Specification, Database ERD, Security Requirements | เข็น - ตุ่นคุง |
| 6 | `06-quality-roadmap/` | Test Strategy, Test Scenarios | ถ่านจัง - ทดสอบ |

กติกาทำงาน: ดู `README.md` (โฟลเดอร์โครงการ)

---

## 7. เอกสารอ้างอิง

- **รายงานวิจัยความเป็นไปได้:** `00-feasibility/feasibility-report.md` (2026-12-22)
- **Microsoft Learn:** ดู §3.3 ข้างบน
- **Java SDK endpoint registry:** `github.com/microsoft/Partner-Center-Java` → `src/main/resources/PartnerService.json`
- **AADInternals (Internal API proof):** `github.com/Gerenios/AADInternals` → `MSPartner.ps1`