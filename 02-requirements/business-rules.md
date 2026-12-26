# Business Rules — กฎทางธุรกิจ · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 2 — Requirements |
| **ผู้จัดทำ** | คิด - กาจัง (BusinessAnalyst) |
| **วันที่** | 2026-12-24 |
| **Item** | #76 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `00-brief/project-brief.md` §3, `01-research/dashboard-structure-research.md` §2/§6, `01-research/credential-management-research.md` §5.2/§8, `02-requirements/brd.md` §5–§6, `02-requirements/prd.md` §4–§6 |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกกฎมีหลักฐานอ้างอิง · การตัดสินใจที่คอนเฟิร์มแล้วใช้รหัส `DR-*` · ข้อจำกัดทางออกแบบใช้รหัส `BR-SEC-*` (จาก "ห้ามทำ" 6 ข้อ) · กฎธุรกิจใช้รหัส `BR-*` · จุดที่ไม่ชัด → Open Questions (ดู `brd.md` §9 — เลื่อนไป Phase 5)

---

## 1. กฎเกี่ยวกับ Designation / Specialization Status (BR-ST)

| ID | กฎ | หลักฐาน |
|---|---|---|
| **BR-ST-01** | สถานะ **Qualification** ของแต่ละ Designation Pathway มีค่าได้: `In progress` (กำลังทำงานตามเกณฑ์) / `Qualified` (เกณฑ์ครบ — รอชำระเงินเพื่อ Enroll) / `Enrolled` (ชำระเงินแล้ว — ได้ Benefits) | Dashboard §2.3 [1] |
| **BR-ST-02** | **Qualification Status และ Renewal Status ต้องเป็น 2 ฟิลด์แยกกัน** — ห้ามรวมเป็นสถานะเดียว (เอกสารทางการยืนยันว่า 2 อย่างนี้ต่างกัน) | DR-02 · Dashboard §2.3 ("Current qualification and renewal availability are different") |
| **BR-ST-03** | **Renewal Window = 30 วัน** — ถ้าไม่ต่ออายุภายในหน้าต่าง ต้องเริ่มใหม่; ระบบต้องแสดงหน้าต่างต่ออายุ (Qualification Eligibility Window) และเตือนเมื่อใกล้ครบรอบ | Dashboard §2.3 [1] · BO-3 |
| **BR-ST-04** | สถานะ "Not applicable" หรือปุ่ม Renewal ปิด **ไม่ได้แปลว่าคะแนนไม่ผ่านเสมอไป** — UI/Data ต้องไม่ตีความ 2 อย่างนี้ปนกัน (จึงต้องมี BR-ST-02) | Dashboard §2.3 [1] |
| **BR-ST-05** | **เก็บทั้ง 6 Designation Pathways** (Data & AI, Digital & App Innovation, Infrastructure, Business Applications, Modern Work, Security) — ไม่เก็บแค่ 3 Badges เพราะข้อมูลใน Dashboard เป็นราย Pathway | DR-03 · Dashboard §2.1 |
| **BR-ST-06** | **Specialization ต้องมี Designation ที่ตรงกันเป็น Prerequisite ก่อนเสมอ** — จะ Enroll Specialization ต้อง Enroll Designation ที่ตรงกันก่อน | Dashboard §2.4 [1][2] · brief §3.2 |
| **BR-ST-07** | **เพดาน Specializations ที่ได้รับ Benefits ต่อ Solution Area:** Azure = 5, Business Applications = 3, Modern Work = 3, Security = 3 | Dashboard §2.4 [1] |
| **BR-ST-08** | **Specialization ที่เลิกใช้แล้ว (Retired)** เช่น "Adoption and Change Management" — ต้องเก็บในประวัติ (พร้อมธง `is_retired`) แต่ไม่แสดงในการรับข้อมูลใหม่เป็นรายการที่ใช้งาน | Dashboard §2.4 |
| **BR-ST-09** | **Specialization ใหม่ (FY27)** เช่น Frontier Partner, Agentic Business Solutions — Data Model ต้องรองรับการเพิ่มรายการใหม่โดยไม่เปลี่ยน Schema (Prerequisite ยืดหยุ่นได้ — Agentic Business Solutions ผูกได้ 3 Designations) | brief §3.2 · Dashboard §2.4 · FR-DATA-08 |
| **BR-ST-10** | ขั้นตอน Enroll Specialization (บริบทการแสดงผล): (1) มี Designation ตรงกัน (Active) → (2) ผ่าน Qualification Requirements (Performance + Skilling) → (3) Schedule Audit + ผ่าน Audit | Dashboard §2.4 [6] |

---

## 2. กฎเกี่ยวกับ Capability Score (BR-CS)

| ID | กฎ | หลักฐาน |
|---|---|---|
| **BR-CS-01** | **เกณฑ์ผ่าน Designation: Partner Capability Score ≥ 70 จาก 100** | Dashboard §2.2 [2][3] · brief §3.1 |
| **BR-CS-02** | **ทุก Metric ต้องมีคะแนนมากกว่า 0** (ทุกหมวด/หมวดหลักร้อยละศูนย์) — ถ้ามีหมวดใดเป็น 0 แม้คะแนนรวม ≥70 ก็ไม่ผ่าน | Dashboard §2.2 [2][3] |
| **BR-CS-03** | Capability Score = คะแนนผสมจาก **Performance + Skilling + Customer Success** (คำนวณจากข้อมูลที่มีอยู่แล้วใน Partner Center) | Dashboard §2.2 [3] |
| **BR-CS-04** | **Qualification Eligibility Window** — ต้องมีเกณฑ์ครบในวันใดวันหนึ่งในหน้าต่างนั้น (ไม่ใช่ทุกเวลา) | Dashboard §2.2 [2] |
| **BR-CS-05** | การเก็บคะแนน **รายหมวด** (Performance/Skilling/Customer Success + Subcategories) หรือแค่ **คะแนนรวม** — ยังไม่ตัดสินใจ (OQ-D4 เลื่อนไป Phase 5); Data Model ต้องรองรับทั้งสองแบบ (`capability_score` + `capability_score_breakdown`) | OQ-D4 · Dashboard §5 · FR-DATA-03 |

---

## 3. กฎเกี่ยวกับ RPA (BR-RPA)

| ID | กฎ | หลักฐาน |
|---|---|---|
| **BR-RPA-01** | **Session Reuse — ห้าม Login ใหม่ทุกครั้งที่รัน** (ลดความเสี่ยงถูกบล็อก + ลด MFA prompts) — ใช้ Persistent Profile / `storageState` ที่ Login+MFA ครั้งเดียวด้วยคนแล้ว | "ห้ามทำ" #2 · Credential §3.1/§5.2 [9] |
| **BR-RPA-02** | **Session หมดอายุ → ตรวจจับ + Alert + Runbook Re-auth (Human-in-the-loop)** — คน (Operator) Login+MFA ใหม่ 1 ครั้ง แล้ว Session ใหม่ถูกบันทึก | Credential §3.1/§3.3 · R-2 |
| **BR-RPA-03** | **เงื่อนไข Alert (บังคับ):** (ก) Login/Session หมดอายุ · (ข) โครงสร้างหน้าเปลี่ยน (Schema Validation ไม่ผ่าน) · (ค) Scrape ล้มเหลว · (ง) ข้อมูลไม่สด (ไม่มีรอบสำเร็จภายในช่วงที่คาดหวังตามความถี่ A-6) | C-2 · RPA §6.2 · FR-MON-01..04 |
| **BR-RPA-04** | **Data Validation ก่อนเก็บ** — ตรวจโครงสร้าง/ฟิลด์บังคับ/ช่วงค่า; ถ้าไม่ผ่าน → **ไม่เก็บข้อมูลนั้น** + Alert (ไม่ทับข้อมูลดีล่าสุด) | RPA §6.2 · FR-RPA-04/06 |
| **BR-RPA-05** | **เมื่อล้มเหลว → คงข้อมูลดีล่าสุด (last-good-data)** — ห้ามทับด้วยข้อมูลไม่สมบูรณ์/บางส่วน | FR-RPA-06 · REL-01 |
| **BR-RPA-06** | **Alias Mapping ตอนรับข้อมูล** — ชื่อเก่า-ใหม่ต้องถูก Map (เก็บทั้งสองชื่อ) เพื่อไม่ให้อ้างอิงข้อมูลเก่าขาด | DR-04 · FR-RPA-07 · BR-DATA-02 |
| **BR-RPA-07** | **บัญชี Dedicated เท่านั้น** — ห้ามใช้บัญชีส่วนบุคคลของ Staff สำหรับ RPA (Least Privilege) | "ห้ามทำ" #3 · Credential §3.1/§5.2 [14] |
| **BR-RPA-08** | **ห้ามใช้ AADInternals ใน Production** — เป็นเครื่องมือ Security Research (MITRE ATT&CK S0677); ใช้เป็นหลักฐานการมีอยู่ของ Internal API เท่านั้น | "ห้ามทำ" #6 · Credential §5.2 [21] · C-6 |
| **BR-RPA-09** | **อ่านอย่างเดียว** — ไม่มีการเขียนกลับ (write-back) ไปยัง Partner Center | brief §4 · C-5 |
| **BR-RPA-10** | **บันทึก Run Metadata ทุกครั้งที่รัน** (เวลาเริ่ม/จบ, ผลลัพธ์, เวอร์ชันหน้า, ระยะเวลา, ข้อผิดพลาด) — เพื่อ Monitoring/Audit/ดีบัก | RPA §6.2 · FR-RPA-08 |
| **BR-RPA-11** | **Retry พร้อม Backoff + Idempotent** — รันซ้ำไม่เกิดข้อมูลซ้ำ/เสีย; เมื่อพังแล้วแก้แล้วรันใหม่ ต้องได้ผลลัพธ์ถูกต้อง | REL-02 |

---

## 4. กฎเกี่ยวกับ Access (BR-ACC)

| ID | กฎ | หลักฐาน |
|---|---|---|
| **BR-ACC-01** | **Viewer/Operator/Admin ไม่ต้องมีสิทธิ Partner Center** — ระบบถือ Session ของบัญชี RPA แทนแล้วแสดงข้อมูลให้ (คุณค่าหลัก) | C-4 · BO-1 · FR-VIEW-01 |
| **BR-ACC-02** | **Role-based viewing** — สิทธิ์การดูข้อมูลถูกจำกัดตามบทบาท (Admin/Operator/Viewer) ตาม Permission Matrix ใน `prd.md` §3 | FR-VIEW-05 |
| **BR-ACC-03** | **Least Privilege** — บทบาทและบัญชีมีสิทธิ์เท่าที่จำเป็นเท่านั้น (บัญชี RPA = บทบาท Partner Admin เท่านั้น; ผู้ใช้ = ตามบทบาท) | Credential §3.1 [14] |
| **BR-ACC-04** | **Audit Log การเข้าถึงข้อมูลละเอียดอ่อน** — บันทึกว่าใครเข้าถึงอะไร เมื่อไร (สำหรับข้อมูล Partner + Secret) | SEC-07 · Credential §4.2 |
| **BR-ACC-05** | **การเข้าถึง Session File ถูกจำกัด** — เฉพาะ Process ที่รัน RPA เท่านั้น (Encryption at Rest + ACL) | SEC-01 · "ห้ามทำ" #5 |

---

## 5. ข้อจำกัดทางออกแบบ — "ห้ามทำ" 6 ข้อ (BR-SEC)

> แหล่ง: `credential-management-research.md` §5.2 — Lead รับเป็นข้อจำกัดทางออกแบบที่ Phase 2 (Requirements) + Phase 5 (Architecture) ต้องปฏิบัติตาม (Credential §8)

| ID | ข้อห้าม | หลักฐาน |
|---|---|---|
| **BR-SEC-01** | ❌ **ห้าม Hardcode รหัสผ่าน/TOTP Seed ในโค้ดหรือ Config ที่ Commit** | Credential §5.2 [9][16][18] |
| **BR-SEC-02** | ❌ **ห้าม Login ใหม่ทุกครั้งที่รัน** (เพิ่มความเสี่ยงถูกบล็อก + MFA prompts ซ้ำ) | Credential §5.2 [9] |
| **BR-SEC-03** | ❌ **ห้ามใช้บัญชีส่วนบุคคลของ Staff แทน Dedicated Account** | Credential §5.2 [14] |
| **BR-SEC-04** | ❌ **ห้ามปิด MFA / ยกเว้น Conditional Access โดยไม่คุยกับทีม Security** | Credential §5.2 [10][19] |
| **BR-SEC-05** | ❌ **ห้ามเก็บ Session File เป็น Plain Text / ใน Repo** | Credential §5.2 [9][16] |
| **BR-SEC-06** | ❌ **ห้ามใช้ AADInternals ใน Production** (MITRE S0677) — ใช้เป็นหลักฐานการมีอยู่ของ API เท่านั้น | Credential §5.2 [21] |

---

## 6. กฎเกี่ยวกับข้อมูล (BR-DATA)

| ID | กฎ | หลักฐาน |
|---|---|---|
| **BR-DATA-01** | **แยก Qualification Status ออกจาก Renewal Status** (2 ฟิลด์) ใน Data Model | DR-02 · BR-ST-02 |
| **BR-DATA-02** | **ตาราง Alias ต้องมีใน Data Model** — เก็บชื่อปัจจุบัน + ชื่อเก่า (Alias) + วันที่เปลี่ยนชื่อ | DR-04 · FR-DATA-05 |
| **BR-DATA-03** | **History/Audit การเปลี่ยนสถานะ** ต้องถูกบันทึก (Snapshot ต่อรอบการรัน — ระยะเวลาเก็บตาม OQ-D6) | brief §4 · BO-4 · FR-DATA-04 |
| **BR-DATA-04** | **Data Freshness ต้องแสดงให้ Viewer เห็น** — "อัปเดตล่าสุดเมื่อ" + สถานะ RPA | SC-5 · FR-DATA-06 · FR-VIEW-07 |
| **BR-DATA-05** | **ห้ามเก็บ Credentials/Session ใน DB** — เก็บใน Secret Store แยก (ตาม OQ-C4) | FR-DATA-07 · R-7 |
| **BR-DATA-06** | **ขอบเขตข้อมูล = องค์กรเราเท่านั้น** (A-1/DR-01 คอนเฟิร์มแล้ว) — ไม่มีการออกแบบ Multi-tenant; ถ้าต้องการข้อมูล Partner อื่น → โครงการใหม่ | DR-01 · C-7 |

---

## 7. Decision Records (DR) — การตัดสินใจที่คอนเฟิร์มแล้ว

> สรุปจาก `brd.md` §5.1 — บันทึกเป็นคำตัดสินพร้อมเหตุผล (ไม่ใช่ Open Questions)

| # | การตัดสินใจ | ผู้ตัดสินใจ | เหตุผล/หลักฐาน |
|---|---|---|---|
| **DR-01** | **A-1 — ขอบเขตข้อมูล: ข้อมูลขององค์กรเราเท่านั้น** (คอนเฟิร์มแล้ว — ไม่ใช่สมมติฐาน) | เจ้าของ (Item #75 = Done, 2026-12-22) | Dashboard แสดงได้เฉพาะ Partner Org ของบัญชีที่ Login (โครงสร้าง) · สอดคล้องคอนเซ็ปต์เจ้าของเดิม · README status log |
| **DR-02** | **แยก Qualification Status ออกจาก Renewal Status** (2 ฟิลด์) | ProductLead | เอกสารทางการ: "Current qualification and renewal availability are different" (Dashboard §2.3) |
| **DR-03** | **เก็บทั้ง 6 Designation Pathways** (ไม่เก็บแค่ 3 Badges) | ProductLead | "You continue to see and work with the six individual designations in Partner Center" (Dashboard §2.1) |
| **DR-04** | **ชื่อเก่า-ใหม่ต้อง Mapping (Alias)** | ProductLead | มีรายการเปลี่ยนชื่อ/ควบรวมในเอกสารทางการ (Dashboard §2.4) |
| **DR-05** | **RPA route** — ยอมรับความเสี่ยงทางไม่ทางการ | เจ้าของ (Item #73) | API ทางการไม่ครอบคลุมข้อมูล (Feasibility §3) · เจ้าของตัดสินใจแล้ว |

---

## 8. Open Questions ที่กระทบกฎ (เลื่อนไป Phase 5 — ไม่บล็อก Phase 2)

> ดูตารางเต็ม + ทางเลือก + ข้อดี/ข้อเสีย ที่ `brd.md` §9 — สรุปเฉพาะที่กระทบกฎในเอกสารนี้:

| # | กระทบกฎที่ | สถานะ |
|---|---|---|
| OQ-D4 (เก็บคะแนนรายหมวด) | BR-CS-05 | เลื่อน → Phase 5 (Data Model รองรับทั้งสองแบบ) |
| OQ-D5 (เก็บ Requirements ใน DB) | BR-ST-10 (การแสดงผล) | เลื่อน → Phase 5 |
| OQ-D6 (Retention/Snapshot) | BR-DATA-03 | เลื่อน → Phase 5 |
| OQ-R5 (ความถี่ Scrape) | BR-RPA-03 (เงื่อนไข Alert "ข้อมูลไม่สด") | เลื่อน → Phase 5 |
| OQ-C2/C3 (บัญชี/MFA) | BR-RPA-07, BR-SEC-03/04 | เลื่อน → Phase 5 + IT |
| OQ-4 (ผู้ใช้ + Login) | BR-ACC-01/02 (บทบาท) | เลื่อน → Phase 5 (กรอบบทบาทเป็นเริ่มต้น) |

---

*จบเอกสาร Business Rules · Phase 2 — Requirements · ผู้จัดทำ: คิด - กาจัง (BusinessAnalyst) · 2026-12-24*