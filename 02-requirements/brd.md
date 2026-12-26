# BRD — Business Requirements Document · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 2 — Requirements |
| **ผู้จัดทำ** | คิด - กาจัง (BusinessAnalyst) |
| **วันที่** | 2026-12-24 |
| **Item** | #76 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `00-brief/project-brief.md`, `00-feasibility/feasibility-report.md`, `01-research/rpa-tooling-research.md` (§9), `01-research/dashboard-structure-research.md` (§6), `01-research/credential-management-research.md` (§8), `README.md` |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** พร้อมทางเลือก + ข้อดี/ข้อเสีย · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**

---

## 1. บริบทและที่มาของโครงการ

**คำขอต้นฉบับจากเจ้าของ (2026-12-22, brief §1):**
> "Build a web app 'ez-mpcs' that pulls Microsoft Partner Center data (Specialization topic) via API or RPA, stores it in a DB, and lets stakeholders view details without needing individual Microsoft Partner Center access."

**ข้อค้นพบสำคัญจาก Phase 1 (Feasibility Report §2–§3):**
- API ทางการของ Partner Center (Core REST `api.partnercenter.microsoft.com/v1` ~180 operations + Insights API) **ไม่มี** endpoint ของ Designation/Specialization
- ข้อมูลอยู่จริงเฉพาะใน **Partner Center Dashboard → Membership → Specializations** — เข้าได้เฉพาะบทบาท **Microsoft AI Cloud Partner Program partner admin**
- Dashboard มี **Internal JSON API** (พิสูจน์จาก AADInternals `MSPartner.ps1`) — แต่ **ไม่ทางการ เปลี่ยนได้เสมอ**
- .NET SDK ถูก Archive ตั้งแต่ v3.4.0 (พ.ค. 2023) — Microsoft ไม่ลงทุนทาง SDK

**การตัดสินใจของเจ้าของ (2026-12-22, Item #73):**
> "RPA route directly — accept the risk of the unofficial route, start the blueprint immediately"

→ ใช้ **RPA** เป็นทางหลักในการดึงข้อมูล · ยอมรับความเสี่ยงเรื่องไม่ทางการ · เริ่ม Blueprint ทันที

---

## 2. Business Objectives

| # | วัตถุประสงค์ | การวัดผล |
|---|---|---|
| **BO-1** | ผู้มีส่วนได้ส่วนเสีย (Stakeholders) ดูสถานะ Designation + Specialization ได้ **โดยไม่ต้องมีสิทธิ Partner Center ของตัวเอง** | Viewer ใช้ระบบได้โดยไม่มีบัญชี Partner Center (คุณค่าหลักของระบบ) |
| **BO-2** | Single source of truth สำหรับสถานะ Solutions Partner ขององค์กร — ครบทั้ง **6 Designation Pathways** + Specializations | ข้อมูลครอบคลุม 6 Pathways + Specializations ทั้งหมดที่แสดงใน Dashboard ขององค์กร |
| **BO-3** | แจ้งเตือนล่วงหน้าก่อนหน้าต่างต่ออายุ (Renewal Window 30 วัน) ปิด และก่อน Capability Score ตกเกณฑ์ | ระบบแสดง Renewal Window + สถานะคะแนน + แจ้งเตือนเมื่อใกล้ครบรอบ |
| **BO-4** | มีประวัติ/Audit การเปลี่ยนสถานะ เพื่อการวิเคราะห์และรายงาน | การเปลี่ยนสถานะถูกบันทึกพร้อมเวลา (history/audit) |
| **BO-5** | ลดการตรวจสอบ Partner Center ด้วยมือของผู้มีส่วนได้ส่วนเสีย | ผู้ใช้เปิด ez-mpcs แทนการ Login เข้า Partner Center เอง |

---

## 3. Stakeholders

| กลุ่ม | บทบาทในโครงการ | สิ่งที่ต้องการ |
|---|---|---|
| **เจ้าของ (Project Sponsor)** | ผู้ตัดสินใจขอบเขต/ความเสี่ยง/โครงสร้างพื้นฐาน | ข้อมูลถูกต้อง · ยอมรับความเสี่ยงทางไม่ทางการได้ |
| **ProductLead (ลีด - หอยคุง)** | ประสานงาน/รีวิวทุกเฟส | Blueprint ครบถ้วน · รีวิวกับไฟล์จริง |
| **Stakeholders / Viewers** | ดูข้อมูลผ่าน Web App | เข้าใช้งานง่าย · ไม่ต้องมีสิทธิ Partner Center |
| **IT** | สร้างบัญชี RPA · MFA · Secret Store · ที่รัน RPA | ความปลอดภัย · ปฏิบัติตามนโยบายองค์กร |
| **Operator (1–2 คน)** | Re-login เมื่อ Session หมดอายุ (Human-in-the-loop) | Runbook ชัดเจน · ทราบเมื่อ Session ตาย |
| **ทีมดูแล RPA** | แก้ไขเมื่อ Dashboard เปลี่ยน | Monitoring · Trace · Schema Validation |
| **ทีม Security** | อนุมัติระดับ Secret Storage / Audit | ไม่มีการหลุด Secret · ปฏิบัติตามนโยบาย |

---

## 4. Scope

### ในขอบเขต (In Scope — brief §4)

1. **RPA Collection** — ดึงข้อมูล Designation + Specialization จาก Partner Center Dashboard (Membership workspace) ด้วยบัญชีที่ระดับ Partner Admin
2. **Data Storage** — พักข้อมูลลง DB (โครงสร้างตาม Data Model brief §3) + ประวัติการเปลี่ยนสถานะ (history/audit)
3. **Viewer Web App** — ผู้มีส่วนได้ส่วนเสียดูรายละเอียดผ่านเว็บ **ไม่ต้องมีสิทธิ Partner Center** · Role-based viewing
4. **Monitoring** — แจ้งเตือนเมื่อ RPA ล้มเหลว/ข้อมูลไม่อัปเดต (RPA เปราะบาง — ต้องมีตั้งแต่ Day 1)

### นอกขอบเขต (Out of Scope — เวอร์ชันแรก)

- **การเขียนกลับ (write-back)** ไปยัง Partner Center — **อ่านอย่างเดียว** (brief §4)
- **ข้อมูลโปรแกรมอื่น** (CSP, billing, customers, analytics) — มุ่งเฉพาะ **Specialization topic** (brief §4)
- **การจัดการ Credentials/MFA เอง** — ใช้กลไกที่เจ้าของกำหนด (OQ-2/C1–C3 เลื่อนไป Phase 5)
- **ข้อมูลของ Partner Organization อื่น** — ตัดออกแล้วด้วย **A-1/DR-01** (ดู §5) — Dashboard แสดงได้เฉพาะ Partner Org ของบัญชีที่ Login (โครงสร้าง)
- **การเชื่อม API ทางการ** — ณ ปัจจุบันไม่มี endpoint (Feasibility §3); การออกแบบต้องเปลี่ยนทางได้ (Adapter Layer — Feasibility §5)

---

## 5. การตัดสินใจที่คอนเฟิร์มแล้ว + สมมติฐาน

### 5.1 Confirmed Decisions (DR)

| # | การตัดสินใจ | ผู้ตัดสินใจ | หลักฐาน |
|---|---|---|---|
| **DR-01** | **A-1 — ขอบเขตข้อมูล: ข้อมูลขององค์กรเราเท่านั้น** (Dashboard แสดงได้เฉพาะ Partner Org ของบัญชีที่ Login → ez-mpcs แสดงข้อมูลของบัญชีเจ้าของ RPA) | **เจ้าของ (Item #75 = Done, 2026-12-22)** | Dashboard Research §1/§5 (OQ-D1) · README status log |
| **DR-02** | **แยก Qualification Status ออกจาก Renewal Status** (2 ฟิลด์) | ProductLead | Dashboard Research §2.3/§6 — เอกสารทางการ: "Current qualification and renewal availability are different" |
| **DR-03** | **เก็บทั้ง 6 Designation Pathways** (ไม่เก็บแค่ 3 Badges) | ProductLead | Dashboard Research §2.1/§6 — "You continue to see and work with the six individual designations in Partner Center" |
| **DR-04** | **ชื่อเก่า-ใหม่ต้อง Mapping (Alias)** — เช่น "AI and Machine Learning on Microsoft Azure" → "AI Platform on Microsoft Azure" | ProductLead | Dashboard Research §2.4/§6 |
| **DR-05** | **RPA route** — ยอมรับความเสี่ยงทางไม่ทางการ | เจ้าของ (Item #73) | README · brief §2 |

> **A-1 (คอนเฟิร์มแล้ว — ไม่ใช่สมมติฐานอีกต่อไป):**
> - ขอบเขต = **Partner Organization เดียว** (ของบัญชีที่ RPA ใช้ Login)
> - **ไม่มีการออกแบบ Multi-tenant** · ไม่ต้องมีบัญชีของ Partner อื่น
> - ถ้าอนาคตต้องการข้อมูล Partner อื่น → **โครงการใหม่/เฟสใหม่** ไม่ใช่การขยายระบบนี้ (เป็นข้อจำกัดเชิงโครงสร้างของ Dashboard — Dashboard Research §1, U-D6)

### 5.2 Assumptions (A) — ต้องยืนยันก่อน/ระหว่าง Implement

| # | สมมติฐาน | แหล่ง | เงื่อนไขยืนยัน |
|---|---|---|---|
| **A-2** | **Playwright + Persistent Profile + Scheduled Run** = สมมติฐานทางเทคนิคหลัก | RPA Research §6.1/§9 (Lead รับเป็นสมมติฐาน) | **Spike S1–S4 ต้องผ่านก่อน Implement** (RPA Research §6.3) |
| **A-3** | Runtime **TypeScript/Node** | RPA Research §9 (OQ-R2 รับเป็นสมมติฐาน) | ยืนยันอีกครั้งกับทีม Dev ใน Phase 5 |
| **A-4** | แนวทาง Scrape = **ผสม: Scrape DOM เป็นหลัก + Network Interception สำรอง** | RPA Research §9 (OQ-R6) · Dashboard Research §6 (OQ-D3) | ตัดสินหลัง **Spike S2** (เห็น Endpoint จริง) |
| **A-5** | IT สร้าง **บัญชี Dedicated** ที่มีบทบาท Partner Admin ได้ | Credential Research §3.1 (OQ-C2/R3 เลื่อน) | IT ยืนยัน (Phase 5) |
| **A-6** | ความถี่ Scrape **กำหนดค่าได้** — ค่าเริ่มต้นยังไม่ตัดสินใจ | RPA Research §7 (OQ-R5 เลื่อนไป Phase 5) | เจ้าของตัดสินใจใน Phase 5 |

---

## 6. Business Constraints

| # | ข้อจำกัด | หลักฐาน |
|---|---|---|
| **C-1** | Microsoft **บล็อก Automation ด้วย User Identity ใต้ MFA** → ต้องถือ Session ของ Browser ที่ Login สำเร็จแล้ว (Persistent Profile / storageState) — ไม่ใช่การ Automate การ Login เอง | Credential Research §2 [1] · Microsoft Learn (MFA/automation) |
| **C-2** | Dashboard **ไม่ทางการ** → ไม่มีการรับประกันความเสถียร; **Monitoring + Alert + Schema Validation + Runbook ต้องมีตั้งแต่ Day 1** | RPA Research §1/§6.2 · Feasibility §5 |
| **C-3** | **"ห้ามทำ" 6 ข้อ** (Credential Research §5.2) = ข้อจำกัดทางออกแบบ — ดู `business-rules.md` BR-SEC-01..06 | Credential Research §5.2/§8 |
| **C-4** | **Viewer roles ไม่ต้องมีสิทธิ Partner Center** — คุณค่าหลักของระบบ | brief §1/§4 |
| **C-5** | **อ่านอย่างเดียว** — ไม่เขียนกลับไปยัง Partner Center | brief §4 |
| **C-6** | **AADInternals** ใช้เป็นหลักฐานการมีอยู่ของ Internal API เท่านั้น — **ห้าม นำมาใช้ใน Production** (MITRE ATT&CK S0677) | Credential Research §5.2 [6] · Dashboard Research §3.2 |
| **C-7** | ข้อมูลเป็นขององค์กรเอง (A-1/DR-01) — ดึงข้อมูล Partner อื่นไม่ได้ (ข้อจำกัดเชิงโครงสร้างของ Dashboard) | Dashboard Research §1 |

---

## 7. Success Criteria

| # | เกณฑ์ | เป้าหมาย | สถานะ |
|---|---|---|---|
| **SC-1** | Viewer ดูครบทั้ง 6 Designation Pathways + Specializations โดยไม่มีบัญชี Partner Center | 100% ของข้อมูลที่แสดงใน Dashboard ขององค์กร | วัดได้หลัง Implement |
| **SC-2** | RPA ล้มเหลว → ตรวจจับและแจ้งเตือนได้ | Alert ภายใน 1 รอบการรันหลังล้มเหลว | วัดได้ |
| **SC-3** | ความถูกต้องของข้อมูล | เทียบกับ Dashboard — ไม่มีฟิลด์ขาด/ผิด (ตามกฎ Validation) | วัดได้ |
| **SC-4** | Onboarding ผู้ใช้ | ไม่ต้องฝึกอบรม Partner Center | ประเมินด้วยมือ |
| **SC-5** | ความสดของข้อมูล | แสดงเวลา "อัปเดตล่าสุด" ให้ Viewer เห็น | วัดได้ |
| **SC-6** | Availability ของ Viewer | เป้าหมายยังไม่กำหนด (Phase 5) | **Unknown / Requires Validation** |

> **Baseline ตัวชี้วัดธุรกิจ** (เวลาตรวจสอบด้วยมือปัจจุบัน, จำนวน Stakeholders ที่ใช้งาน) — ยังไม่ได้วัด → **Requires Validation** (วัดใน 30–90 วันแรกหลังใช้งาน)

---

## 8. ความเสี่ยงหลัก

(รวมจาก Credential Research §5.1 R1–R9 + Feasibility §5)

| # | ความเสี่ยง | ผลกระทบ | Mitigation |
|---|---|---|---|
| **R-1** | บัญชีถูกบล็อก (พฤติกรรมผิดปกติ/IP แยก) | RPA พัง + ไม่มีข้อมูล | บัญชี Dedicated + IP คงที่ + **Session Reuse (ไม่ Login ใหม่ทุกครั้งที่รัน)** + Monitor Sign-in Logs [8] |
| **R-2** | Session หมดอายุ | RPA ล้มเหลวกลางคัน | Monitor + Alert + Runbook Re-auth + ทดสอบอายุ Session จริง (Spike S1) |
| **R-3** | Session File / Secret หลุด | ใครได้ = เข้าบัญชี Partner ได้ | Encryption at Rest + ACL + ห้าม Commit Git + Audit การเข้าถึง Secret [9][16] |
| **R-4** | Microsoft ตรวจพบ Bot / บล็อก | RPA พังถาวร + อาจถูกจำกัดบัญชี | Spike S4 + อ่าน MAICPP Terms + ถามกฎหมาย (**Unknown — U-C2/U-C3**) |
| **R-5** | Dashboard UI/Internal API เปลี่ยน | Skript พังทันที | Monitoring + Alert + Schema Validation + Trace Viewer + **Adapter Layer** (เปลี่ยนทางได้) |
| **R-6** | Operator ลาออก/เปลี่ยนงาน | ไม่มีใคร Re-auth | Operator 2 คน (แนะนำ — OQ-C5) + Runbook ในที่ที่ทีมเข้าถึงได้ |
| **R-7** | DB กลางรั่ว | ข้อมูล Partner รั่ว | Encryption at Rest ของ DB + Access Control + **ไม่เก็บ Credentials ใน DB** (แยก Store) |
| **R-8** | MFA เปลี่ยน (Reset/เปลี่ยนวิธี) | Login ใหม่ทำไม่ได้ → งานพัง | Runbook ระบุวิธี MFA ปัจจุบัน + Human-in-the-loop ทำ MFA ใหม่ |

---

## 9. Open Questions — เลื่อนไป Phase 5 + Spike/IT (ไม่บล็อก Phase 2)

> ตาม README status log (2026-12-22): OQ ที่เหลือ **ไม่บล็อก Phase 2** — เลื่อนไป Phase 5 (Architecture) + Spike/IT
> เรียงตามกติกาทำงาน: พร้อมทางเลือก + ข้อดี/ข้อเสีย — **ห้ามตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ**

| # | คำถาม | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| **OQ-C1/R1** | RPA รันที่ไหน? | (ก) On-prem Windows · (ข) Azure VM · (ค) Cloud ภายนอก | (ก) คุมข้อมูล 100% แต่ต้องดูแล Machine เอง · (ข) Scale ได้ + ใกล้ Entra ID แต่มีค่า Cloud · (ค) ข้อมูลออกนอก — อาจผิดนโยบาย | เจ้าของ + IT | เลื่อน → Phase 5 |
| **OQ-C2/R3** | บัญชี RPA คืออะไร? | (ก) Dedicated Service Account (แนะนำ) · (ข) บัญชีส่วนบุคคล | (ก) Least Privilege แต่ต้องให้ IT สร้าง · (ข) เร็วแต่เสี่ยง (R-6/R-8) | เจ้าของ + IT | เลื่อน → Phase 5 |
| **OQ-C3** | MFA method ของบัญชี RPA? | (ก) TOTP · (ข) Push · (ค) FIDO2/Passkey | (ก) ยืดหยุ่นสุด · (ข) ปลอดภัยแต่ต้องมีคน · (ค) Automate ไม่ได้เลย | IT | เลื่อน → Phase 5 |
| **OQ-C4** | Secret Store ตัวไหน? | Azure Key Vault / Windows DPAPI / HashiCorp Vault | ขึ้นกับ OQ-C1 (ที่รัน RPA) | เจ้าของ + IT | เลื่อน (ตาม C1) |
| **OQ-C5** | Operator + สำรอง? | (ก) 1 คน + Runbook · (ข) 2 คน (แนะนำ) | (ข) ลด R-6 แต่ต้องมีคน 2 คน | เจ้าของ | เลื่อน → Phase 5 |
| **OQ-C6** | ยอมรับความเสี่ยง R-4 (ถูกบล็อก/Terms)? | (ก) ยอมรับ + แผนสำรอง (แนะนำ — ตรง #73) · (ข) ขอความชัดเจนจาก Microsoft ก่อน | (ก) ไปต่อได้เร็ว · (ข) ปลอดภัยกว่าแต่รอ | เจ้าของ (ยืนยันซ้ำ) | เลื่อน → Phase 5 |
| **OQ-C7** | Audit/Logging ระดับไหน? | (ก) เบา (Log การใช้งาน Secret) · (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ) | (ข) ปลอดภัยกว่าแต่เพิ่มงาน | ทีม Security | เลื่อน → Phase 5 |
| **OQ-D4** | เก็บ Capability Score แบบรายหมวด? | (ก) รายหมวด (แนะนำ) · (ข) แค่คะแนนรวม | (ก) ตอบ "ทำไมยังไม่ Qualified" แต่ต้องยืนยันว่า Dashboard แสดงรายหมวด (U-D5) | เจ้าของ | เลื่อน → Phase 5 |
| **OQ-D5** | เก็บ Requirements ของ Specialization ใน DB? | (ก) เก็บใน DB · (ข) ลิงก์ไปเอกสาร Learn | (ก) ครบกว่า แต่เงื่อนไขเปลี่ยนตามปี · (ข) เสมอแต่ผู้ใช้ต้องออกนอกแอป | เจ้าของ | เลื่อน → Phase 5 |
| **OQ-D6** | Retention/ประวัติ? | (ก) Snapshot รายวัน (แนะนำ) · (ข) แค่สถานะปัจจุบัน | (ก) มีคุณค่าการวิเคราะห์ แต่เพิ่ม Storage | เจ้าของ | เลื่อน → Phase 5 |
| **OQ-R4** | รับ "AI Browser Agent" เป็น Fallback เมื่อ UI เปลี่ยน? | (ก) ไม่ — ใช้ Selector + Alert แล้วแก้เอง (แนะนำ) · (ข) ใช้ (Skyvern/browser-use) | (ก) Deterministic + คุมต้นทุน · (ข) ทนการเปลี่ยน UI แต่ Non-deterministic + ค่า Model + Privacy | เจ้าของ | เลื่อน → Phase 5 |
| **OQ-R5** | ความถี่ Scrape? | (ก) รายวัน · (ข) รายสัปดาห์ · (ค) On-demand | (ก) ข้อมูลสด แต่เพิ่มความเสี่ยงถูกบล็อก · (ข) สมดุล · (ค) ประหยัดสุดแต่ข้อมูลเก่า | เจ้าของ | เลื่อน → Phase 5 |

---

## 10. Unknown / Requires Validation

(รวมจากงานวิจัย — เงื่อนไข Spike/IT ตรวจสอบก่อน Implement)

| # | ประเด็น | วิธีตรวจสอบ |
|---|---|---|
| **U-D1** | จำนวน/ชื่อ Specializations ที่แสดงใน Dashboard จริง — ตารางทางการระบุ 27 แถว (รวม 1 Retired + รายการเพิ่มใหม่ FY27: Agentic Business Solutions) สอดคล้อง "~27" ใน Brief; มีรายการใหม่/ชื่อเปลี่ยนบน Dashboard จริงหรือไม่ | Login ด้วยบัญชี Partner Admin จริง → นับรายการ |
| **U-D2** | Endpoint JSON จริงของหน้า Solutions Partner / Specializations (Path, Method, Request/Response shape) | DevTools → Network (Spike S2) |
| **U-D3** | โครงสร้าง DOM ของหน้า (ตาราง/การ์ด, สถานะ/คะแนนแสดงที่ไหน) | Inspect Element + บันทึก HTML |
| **U-D4** | ข้อมูลที่แสดงต่อ Specialization มีอะไรครบ (สถานะ/คะแนน/Requirements/วันที่/Audit) | เทียบกับเอกสาร + บัญชีจริง |
| **U-D5** | Capability Score แสดงใน Dashboard แบบไร (ตัวเลข/แถบ/แยกหมวด) + ความถี่อัปเดต | บัญชีจริง |
| **U-D6** | Dashboard แสดงข้อมูลของ Partner อื่นได้หรือไม่ | ทดสอบบทบาท/หน้า |
| **U-D7** | Rate Limit / Bot Detection บนหน้าเหล่านี้ | Spike S4 |
| **U-D8** | ภาษาของ Dashboard (en-us vs หน้าอื่น) — Scrape ต้องใช้ Locale ไหน | เทียบ 2 Locale |
| **U-R2/C1** | อายุ Session ของ Partner Center Dashboard (นานแค่ไหนก่อนต้อง Re-auth) | Spike S1 (รันซ้ำ 7 วัน) |
| **U-R6/C3** | MAICPP Terms of Use อนุญาต/ห้าม Automation อย่างไร | อ่านเอกสาร + ถามฝ่ายกฎหมาย |
| **U-C4** | Entra Identity Protection ขององค์กร Flag การ Login จาก IP เครื่อง RPA หรือไม่ | ทดสอบกับ IT + ดู Sign-in Logs |
| **U-C5** | บทบาท "partner admin" มีระดับย่อย (Read-only?) หรือต้อง Full | ตรวจบทบาทใน Entra / Partner Center |
| **U-C6** | "Persistent browser session" policy ของ Entra เปิดอยู่ในองค์กรหรือไม่ | ถาม IT (กระทบอายุ Session) |

---

## 11. แหล่งอ้างอิง

- `00-brief/project-brief.md` §1–§5 (คำขอเจ้าของ, สรุป Feasibility, Data Model, Scope, OQ)
- `00-feasibility/feasibility-report.md` §2–§5 (API gaps, Dashboard, ความเสี่ยง, Spike plan)
- `01-research/rpa-tooling-research.md` §1, §5–§9 (การเลือกเครื่องมือ, Session/MFA, Lead Review Decisions)
- `01-research/dashboard-structure-research.md` §1–§6 (โครงสร้างข้อมูล, 6 Pathways, ตาราง Specializations 27 แถว, Aliases, Lead Review Decisions)
- `01-research/credential-management-research.md` §1–§8 (MFA/Session, Secret Store, "ห้ามทำ" 6 ข้อ, Lead Review Decisions)
- Microsoft Learn: `introduction-to-pcs` · `specializations` · `specializations-apply` · `partner-capability-score` · `solutions-partner-faq` · `authenticate-mfa` (MFA/automation) · Playwright Auth docs
- `README.md` status log (OQ-D1 ปิดแล้ว, Item #75 = Done, OQ ที่เหลือเลื่อนไป Phase 5)

---

*จบเอกสาร BRD · Phase 2 — Requirements · ผู้จัดทำ: คิด - กาจัง (BusinessAnalyst) · 2026-12-24*