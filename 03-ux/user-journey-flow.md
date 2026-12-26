# User Journey & User Flow · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 3 — UX Design (Deliverable #7 ของ Blueprint Package) |
| **ผู้จัดทำ** | เส้น - หมึกจัง (UX) |
| **วันที่** | 2026-12-24 |
| **Item** | #92 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` §3 (Roles/Permission Matrix), §4 (FR-VIEW-*, FR-MON-*), §7 (US-01..08) · `02-requirements/brd.md` §2 (BO-1..5), §5 (DR/A), §6 (C), §7 (SC) · `02-requirements/business-rules.md` (BR-ST-01..10, BR-CS-01..05, BR-RPA-*, BR-ACC-*, BR-DATA-*) · `02-requirements/acceptance-criteria.md` (AC-VIEW-*, AC-MON-*, AC-RPA-*, G-A1/G-A2, G-M1..M3) · `03-ux/sitemap.md` (Route/Role Matrix) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · ไม่มี Source Code · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** (§8) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **หมายเหตุ:** โปรเจกต์นี้ยังไม่มี Source Code (Blueprint stage — README บรรทัด 4) → Journey ทุกข้ออ้างอิงจากสเปค (FR/BR/AC) ไม่ใช่โค้ดจริง · กรอบบทบาท Admin/Operator/Viewer เป็นตาม OQ-4 ที่ยังเปิด (เลื่อน Phase 5)

---

## 1. บทบาทและ Journey ที่ครอบคลุม

| บทบาท | Journey | User Story | หลักฐาน |
|---|---|---|---|
| **Viewer (Stakeholder)** | J1 — ดูสถานะ Designation/Specialization | US-01 | BO-1/BO-2 · FR-VIEW-01/02 |
| | J2 — ดู Capability Score + ช่องขาดคะแนน | US-02 | BO-3 · BR-CS-01/02 · FR-VIEW-03 |
| | J3 — ดู Specialization ที่ยังไม่ได้ Enroll + เงื่อนไข | US-03 | FR-VIEW-04 · BR-ST-06/10 |
| | J4 — ดูประวัติการเปลี่ยนสถานะ | US-04 | BO-4 · FR-VIEW-06 |
| **Operator** | J5 — รับ Alert Session หมดอายุ → Re-auth ตาม Runbook | US-05 | FR-MON-02 · REL-04 · BR-RPA-02 |
| | J6 — ดู Run Log วินิจฉัยรอบที่ล้มเหลว | US-06 | FR-MON-05 · AC-MON-05 |
| **Admin** | J7 — ตั้งความถี่ Scrape + ช่องทาง Alert | US-07 | FR-RPA-01 (A-6) · FR-MON-06 |
| | J8 — จัดการผู้ใช้/บทบาท | US-08 | FR-VIEW-05 · AC-VIEW-05 |
| (ทุกบทบาท) | J9 — ถูกปฏิเสธเมื่อเข้าหน้าจำกัด (Viewer) | — | AC-VIEW-05 · G-A2 |
| (ทุกบทบาท) | J10 — เมื่อ RPA ล้มเหลว: ยังเห็นข้อมูลดีล่าสุด | — | AC-RPA-06 · G-M3 · BR-RPA-05 |

---

## J1 — Viewer: ดูสถานะ Designation/Specialization (ไม่ต้องมีสิทธิ Partner Center)

**User Story:** US-01 · **คุณค่าหลัก:** BO-1 (ดูได้ไม่ต้องมีสิทธิ Partner Center) · **AC:** AC-VIEW-01/02

```mermaid
flowchart TD
    A[เปิด ez-mpcs] --> B{Login สำเร็จแล้ว?}
    B -- ไม่ --> C[S01 Login<br/>Auth ของ ez-mpcs เอง<br/>FR-VIEW-01]
    C --> D{Auth ถูกต้อง?}
    D -- ไม่ --> C2[แสดง Error<br/>ไม่ระบุสาเหตุละเอียด]
    C2 --> C
    D -- ใช่ --> E[S02 Overview Dashboard]
    B -- ใช่ --> E
    E --> F[เห็น 6 Pathways + 3 Badges<br/>+ สถานะ + สรุปคะแนน<br/>FR-VIEW-02 · AC-VIEW-02]
    F --> G{ต้องการรายละเอียด?}
    G -- Designation --> H[S03 Designation Detail]
    G -- Specialization --> I[S04 Specialization List]
    G -- ไม่ --> J[ดู Freshness Bar<br/>อัปเดตล่าสุดเมื่อ + สถานะ RPA<br/>FR-VIEW-07 · AC-VIEW-07]
    H --> K[จบ — รายงาน/ตัดสินใจได้<br/>ไม่ต้อง Login Partner Center]
    I --> K
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด `/` (หรือ `/login` ถ้ายังไม่ได้ Login) | S01 Login — **ไม่มีข้อความ/ลิงก์ใดบอกให้ไป Login Partner Center** (คุณค่าหลัก: ผู้ใช้ไม่ต้องมีสิทธิ Partner Center) | FR-VIEW-01 · BO-1 · C-4 · AC-VIEW-01 |
| 2 | Login ด้วย Auth ของ ez-mpcs | เข้า S02 Overview Dashboard | FR-VIEW-01 · AC-VIEW-01 |
| 3 | เห็น Overview: **6 Pathways** (DR-03/BR-ST-05) + **3 Badges** (DR-03) + สถานะ + สรุปคะแนน | การ์ดต่อ Pathway: ชื่อ Pathway, Badge ที่ผูก (PRD §6.2), Qualification Status, Renewal Status (แยกกัน — BR-ST-02/DR-02), Capability Score, Freshness Bar | FR-VIEW-02 · AC-VIEW-02 |
| 4 | (ถ้าต้องการ) คลิก Pathway → S03 Detail หรือคลิก Specialization → S04 List | ตาม Journey J2/J3 | — |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| Auth ผิด | แสดง Error ทั่วไปบนฟอร์ม (ไม่เปิดเผยว่าชื่อผู้ใช้ถูกหรือผิด) | หลักการ Security ทั่วไป — กระทบ OQ-UX-3 (OQ-4 เลื่อน) |
| ยังไม่ได้ Login เข้า Deep-link ตรง | Redirect ไป `/login?next=<เดิม>` → กลับหน้าเดิมหลัง Login | sitemap.md §3 |
| ข้อมูลยังไม่เคยถูก Scrape (ระบบใหม่) | Empty state: "ยังไม่มีข้อมูล — รอสักครู่หรือติดต่อผู้ดูแล" + Freshness แสดง "ยังไม่มีการอัปเดต" | FR-DATA-06 · **Unknown** (สถานะเริ่มต้นของระบบ — ระบุใน OQ-UX-7) |
| RPA ล้มเหลวล่าสุด | **ยังแสดงข้อมูลดีล่าสุด** + Freshness แสดง "ล้มเหลว/ค้าง" ชัดเจน (ไม่พังทั้งระบบ) | AC-RPA-06 · G-M3 · BR-RPA-05 |

---

## J2 — Viewer: ดู Capability Score + รู้ว่าหมวดไหนยังขาด

**User Story:** US-02 · **หลักฐาน:** BR-CS-01/02/03 · FR-VIEW-03 · AC-VIEW-03

```mermaid
flowchart TD
    A[S02 Overview] --> B[คลิก Pathway]
    B --> C[S03 Designation Detail]
    C --> D[เห็นคะแนนรวม 0-100<br/>+ เกณฑ์ผ่าน ≥70/100<br/>BR-CS-01]
    D --> E{ทุก Metric >0?}
    E -- มีหมวดเป็น 0 --> F[แสดงเตือน: หมวด X = 0<br/>แม้คะแนนรวม ≥70 ก็ไม่ผ่าน<br/>BR-CS-02]
    E -- ครบ --> G[แสดงเกณฑ์ผ่าน)
    F --> H[ดูรายหมวด<br/>Performance/Skilling/Customer Success<br/>BR-CS-03 — ถ้ามีข้อมูล (OQ-D4)]
    G --> H
    H --> I[วางแผนปรับคะแนนก่อน<br/>Renewal Window ปิด (BR-ST-03)]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | จาก Overview คลิก Pathway | S03 `/designations/:pathwayId` | sitemap.md §3 |
| 2 | เห็นคะแนนรวม (0–100) + **เกณฑ์ ≥70** | Score Card: คะแนนรวม + เส้น/ป้ายเกณฑ์ 70 (BR-CS-01) + สถานะผ่าน/ไม่ผ่าน | FR-VIEW-03 · AC-VIEW-03 |
| 3 | เห็น **ทุก Metric ต้อง >0** | ถ้ามีหมวดใด = 0 → แสดงเตือนชัดว่า "ไม่ผ่านเกณฑ์ แม้คะแนนรวม ≥70" (BR-CS-02 — ห้ามตีความปนกัน) | BR-CS-02 · G-D4 |
| 4 | เห็นรายหมวด (Performance / Skilling / Customer Success) | **ถ้าข้อมูลรายหมวดมี** (OQ-D4 เลื่อน Phase 5 — Data Model รองรับทั้งสองแบบ: `capability_score` + `capability_score_breakdown`, FR-DATA-03/BR-CS-05) · ถ้าไม่มี → แสดงแค่คะแนนรวม + ข้อความ "รายละเอียดรายหมวด — รอการยืนยันข้อมูล" | FR-DATA-03 · OQ-D4 · **Unknown/U-D5** (Dashboard แสดงรายหมวดจริงหรือไม่) |
| 5 | เห็น Anniversary + Renewal Window (30 วัน) | Anniversary Date + Eligibility Window + เตือนเมื่อใกล้ครบรอบ (BO-3 · BR-ST-03) + สถานะ Qualification/Renewal **แยกกัน 2 ฟิลด์** (BR-ST-02/DR-02) | FR-VIEW-03 · AC-VIEW-03 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| คะแนน <70 | แสดง "ไม่ผ่านเกณฑ์" + คะแนนขาด (70 − คะแนน) | BR-CS-01 |
| คะแนน ≥70 แต่มีหมวด = 0 | แสดง "ไม่ผ่าน" + ระบุหมวดที่เป็น 0 (BR-CS-02 — ห้ามแสดงว่าผ่านเพราะคะแนนรวม) | BR-CS-02 |
| Renewal Window ใกล้ปิด (<30 วัน — BR-ST-03) | แสดงเตือนสี/ป้ายบน Detail + Overview | BR-ST-03 · BO-3 |
| สถานะ "Not applicable" / ปุ่ม Renewal ปิด | **ไม่ตีความว่าคะแนนไม่ผ่านเสมอไป** — แสดงตามค่าจริงของฟิลด์ (BR-ST-04 — เพราะเหตุนี้จึงมี 2 ฟิลด์แยกกัน) | BR-ST-04 |
| ข้อมูลรายหมวดไม่มี (OQ-D4 ยังไม่ตัดสินใจ) | แสดงแค่คะแนนรวม — **ไม่เดา/ไม่คำนวณแทน** | FR-DATA-03 · Unknown/U-D5 |

---

## J3 — Viewer: ดู Specialization ที่ยังไม่ได้ Enroll + เงื่อนไข (Requirements)

**User Story:** US-03 · **หลักฐาน:** FR-VIEW-04 · BR-ST-06/07/08/10 · AC-VIEW-04/08

```mermaid
flowchart TD
    A[S02 Overview หรือเมนู] --> B[S04 Specialization List<br/>~27 รายการ]
    B --> C{กรอง?}
    C -- Solution Area --> D[Filter: Azure/Business Apps/<br/>Modern Work/Security — FR-VIEW-08]
    C -- สถานะ --> E[Filter: In progress/Qualified/Enrolled]
    C -- Designation --> F[Filter: Prerequisite Designation]
    C -- ชื่อเก่า --> G[ค้นหาด้วยชื่อเก่า<br/>Alias Mapping — DR-04/BR-RPA-06]
    D --> H[รายการ Specialization]
    E --> H
    F --> H
    G --> H
    H --> I[คลิก → S05 Specialization Detail]
    I --> J[สถานะ + ความคืบหน้า Requirements<br/>+ Requirements + วันหมดอายุ<br/>+ Prerequisite Designation]
    J --> K{Prerequisite Designation<br/>ของเราก่อนหน้า?}
    K -- ยังไม่Qualified/Enrolled --> L[แสดงเงื่อนไข: ต้อง Enroll<br/>Designation ที่ตรงกันก่อน<br/>BR-ST-06]
    K -- แล้ว --> M[แสดงขั้นตอน Enroll:<br/>1) Designation Active<br/>2) ผ่าน Qualification Requirements<br/>3) Schedule Audit + ผ่าน Audit<br/>BR-ST-10]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด S04 `/specializations` | รายการ ~27 (จำนวนจริงต้องยืนยัน U-D1) + **Filter: Solution Area / สถานะ / Designation / ค้นหา** (FR-VIEW-08 · AC-VIEW-08) · Retired ซ่อนค่าเริ่มต้น (OQ-UX-6) | FR-VIEW-04/08 |
| 2 | (ถ้าชื่อเปลี่ยน) ค้นหาด้วยชื่อเก่า | Alias Mapping — เก็บทั้งสองชื่อ (DR-04 · BR-RPA-06 · AC-RPA-07) → พบรายการแม้ใช้ชื่อเก่า | DR-04 |
| 3 | คลิก → S05 Detail | สถานะ · ความคืบหน้า Requirements · Requirements (Certifications/Customer References/Audit) · วันหมดอายุ · **Prerequisite Designation** (FR-VIEW-04 · AC-VIEW-04) | FR-VIEW-04 |
| 4 | เห็นเงื่อนไขการ Enroll | ถ้า Prerequisite ยังไม่ผ่าน → แสดง "ต้อง Enroll Designation ที่ตรงกันก่อน" (BR-ST-06) · ถ้าผ่านแล้ว → แสดง 3 ขั้นตอน Enroll (BR-ST-10: Designation Active → ผ่าน Qualification Requirements → Schedule Audit + ผ่าน Audit) | BR-ST-06/10 |
| 5 | เห็นเพดาน Benefits ต่อ Solution Area | Azure = 5 · Business Applications = 3 · Modern Work = 3 · Security = 3 (BR-ST-07) — แสดงเป็นบริบท (เช่น "ได้รับ Benefits แล้ว x/5") | BR-ST-07 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| รายการ Retired (เช่น Adoption and Change Management) | ซ่อนค่าเริ่มต้น; เปิด Filter `retired=1` เห็นพร้อมป้าย "Retired" (OQ-UX-6) | BR-ST-08 |
| Requirements แสดงใน DB หรือลิงก์เอกสาร Learn | **Unknown — OQ-D5 เลื่อน Phase 5** (เก็บใน DB = ครบกว่า; ลิงก์ = เสมอแต่ผู้ใช้ต้องออกนอกแอป) → UX ออกแบบแสดงทั้งสองแบบได้ (ฟิลด์ข้อความ + ลิงก์ถ้ามี) | OQ-D5 · FR-DATA (PRD §6.1 `requirements`) |
| Specialization ใหม่ FY27 (Frontier Partner, Agentic Business Solutions) | แสดงได้ทันทีเมื่อข้อมูลมา — ไม่เปลี่ยน Schema (FR-DATA-08 · BR-ST-09) · Prerequisite ยืดหยุ่นได้ (Agentic ผูกได้ 3 Designations) | FR-DATA-08 · BR-ST-09 |
| ไม่มีรายการตรง Filter | Empty state + ปุ่มล้าง Filter | FR-VIEW-08 |

---

## J4 — Viewer: ดูประวัติการเปลี่ยนสถานะย้อนหลัง

**User Story:** US-04 · **หลักฐาน:** BO-4 · FR-VIEW-06 · AC-VIEW-06 · BR-DATA-03

```mermaid
flowchart TD
    A[S02 หรือลิงก์จาก S03/S05] --> B[S06 History View /history]
    B --> C{กรอง?}
    C -- เอ็นทิตี้ --> D[Entity: Designation/Specialization]
    C -- รายการ --> E[Entity ID — มาจาก<br/>ลิงก์ "ดูประวัติ" ใน S03/S05]
    C -- ช่วงเวลา --> F[จาก–ถึง]
    D --> G[ตารางประวัติ<br/>เวลา + สถานะเดิม→ใหม่ + รอบที่รัน]
    E --> G
    F --> G
    G --> H[รายงานแนวโน้มได้ — BO-4]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด `/history` (หรือลิงก์จาก Detail) | ตาราง: เวลา · เอ็นทิตี้ · สถานะเดิม → ใหม่ · รอบการรัน (Run) ที่บันทึก Snapshot | FR-VIEW-06 · FR-DATA-04 · AC-DATA-04 |
| 2 | กรองตาม Entity/ช่วงเวลา | `?entity=&entityId=&from=&to=` (sitemap.md §3) | FR-VIEW-06 |
| 3 | ดูแนวโน้ม | เช่น Pathway ไหนเปลี่ยนสถานะเมื่อไร บ่อยแค่ไหน — เพื่อรายงาน (US-04) | BO-4 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| ระยะเวลาเก็บประวัติ | **Unknown — OQ-D6 เลื่อน Phase 5** (Snapshot รายวัน vs แค่สถานะปัจจุบัน) → UX แสดงตามข้อมูลที่มี + ข้อความ "ประวัติย้อนหลังตามการเก็บของระบบ" | OQ-D6 · FR-VIEW-06 |
| ยังไม่มีประวัติ (ระบบใหม่/ยังไม่มีการเปลี่ยน) | Empty state: "ยังไม่มีการเปลี่ยนสถานะที่บันทึก" | FR-VIEW-06 |

---

## J5 — Operator: รับ Alert Session หมดอายุ → Re-auth ตาม Runbook

**User Story:** US-05 · **หลักฐาน:** FR-MON-02/05 · REL-04 · BR-RPA-02 · AC-MON-02 · C-2

```mermaid
flowchart TD
    A[RPA ตรวจพบ Session หมดอายุ<br/>FR-RPA-05 · BR-RPA-02] --> B[ส่ง Alert พร้อมลิงก์ Runbook<br/>FR-MON-02 · AC-MON-02]
    B --> C{ช่องทาง?}
    C -- Email/Teams --> D[Operator ได้รับ<br/>ช่องทางตามนโยบายองค์กร<br/>FR-MON-06 — ยืนยัน Phase 5]
    C -- ในแอป --> E[Alert Banner บน Header<br/>ทุกหน้า — OQ-UX-4]
    D --> F[Operator เปิด Runbook<br/>REL-04: ใคร/ทำอย่างไร/ภายในกี่ชั่วโมง]
    E --> F
    F --> G[Human-in-the-loop:<br/>Login + MFA ใหม่ 1 ครั้ง<br/>BR-RPA-02 · C-1]
    G --> H[Session ใหม่ถูกบันทึก<br/>Persistent Profile/storageState]
    H --> I[รอบถัดไปใช้ Session เดิม<br/>ไม่ Login ใหม่ — BR-RPA-01]
    I --> J[ตรวจสอบใน S08 Health:<br/>Session OK + รอบล่าสุดสำเร็จ]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | RPA พยายามใช้ Session ที่หมดอายุ → ตรวจจับได้ | **ไม่พังเงียบ** — Alert ส่งพร้อมลิงก์ Runbook | FR-RPA-05 · AC-RPA-05 · FR-MON-02 |
| 2 | Operator รับ Alert (Email/Teams + Banner ในแอป) | Alert ระบุชัด: Session หมดอายุ + เวลา + ลิงก์ Runbook | FR-MON-02 · AC-MON-02 · **OQ-UX-4** (Banner) |
| 3 | Operator เปิด Runbook | Runbook ระบุ: ใครทำ / ทำอย่างไร / ภายในกี่ชั่วโมง (REL-04) · วิธี MFA ปัจจุบัน (R-8) | REL-04 · R-8 |
| 4 | Login + MFA ใหม่ 1 ครั้ง (Human-in-the-loop) | **ไม่ใช่การ Automate Login** — Microsoft บล็อก Automation ใต้ MFA (C-1) → คนต้องทำเอง | C-1 · BR-RPA-02 |
| 5 | Session ใหม่ถูกบันทึก | RPA รอบถัดไปใช้ Session เดิม ไม่ Login ใหม่ | BR-RPA-01 · AC-RPA-01 |
| 6 | ตรวจสอบผล | S08 Health: สถานะ Session + รอบล่าสุด | FR-MON-05 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| Operator ไม่ตอบสนองภายในกำหนด | **Unknown — ระยะเวลา Runbook (กี่ชั่วโมง) ระบุใน REL-04 แต่ค่าจริงยังไม่ได้กำหนด** → ต้องกำหนดใน Phase 5/ทีมดูแล · R-6 (Operator ลาออก) → แนะนำ 2 คน (OQ-C5) | REL-04 · R-6 · OQ-C5 |
| MFA เปลี่ยนวิธี (Reset) | Runbook ต้องระบุวิธี MFA ปัจจุบัน + คนทำ MFA ใหม่ (R-8) | R-8 |
| Re-auth แล้ว RPA ยังล้มเหลว | ไป J6 (ดู Run Log) — อาจเป็นสาเหตุอื่น (โครงสร้างเปลี่ยน/Scrape error) | FR-MON-01 |
| Alert ซ้ำ (Session ตายซ้ำ) | Banner ค้าง + Alert ซ้ำตามรอบ — **ไม่ปิดเงียบ** | FR-MON-02 · C-2 |

---

## J6 — Operator: ดู Run Log วินิจฉัยรอบที่ล้มเหลว

**User Story:** US-06 · **หลักฐาน:** FR-MON-05 · AC-MON-05 · FR-RPA-08 · BR-RPA-10

```mermaid
flowchart TD
    A[Alert ล้มเหลว / อยากตรวจสอบ] --> B[S07 Run Log /ops/runs]
    B --> C[Filter: result=success/failure/partial<br/>+ ช่วงเวลา]
    C --> D[เห็นรอบ: เวลาเริ่ม/จบ · ผลลัพธ์<br/>· เวอร์ชันหน้า · ระยะเวลา · ข้อผิดพลาด<br/>FR-RPA-08 · BR-RPA-10]
    D --> E{ล้มเหลวเพราะอะไร?}
    E -- Session หมดอายุ --> F[ไป J5 — Re-auth]
    E -- โครงสร้างหน้าเปลี่ยน --> G[Schema Validation ไม่ผ่าน<br/>FR-RPA-04 · FR-MON-04<br/>→ ทีมดูแล RPA แก้ Selector/Config — MAINT-01]
    E -- Scrape error --> H[Retry/Backoff ทำงานแล้ว<br/>คงข้อมูลดีล่าสุด — BR-RPA-05]
    G --> I[รันใหม่หลังแก้ — Idempotent<br/>BR-RPA-11]
    H --> I
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด S07 `/ops/runs` | ประวัติการรัน: เวลาเริ่ม/จบ · ผลลัพธ์ · เวอร์ชันหน้า · ระยะเวลา · ข้อผิดพลาด (Run Metadata ครบ) | FR-RPA-08 · BR-RPA-10 · AC-MON-05 |
| 2 | กรองตามผลลัพธ์/ช่วงเวลา | `?result=&from=&to=` (sitemap.md §3) | FR-MON-05 |
| 3 | วิเคราะห์สาเหตุ | แยกประเภท: Session หมด (→J5) / Schema เปลี่ยน (→ทีมดูแล) / Scrape error (→Retry แล้ว) | FR-MON-01..04 · BR-RPA-03/04 |
| 4 | (ถ้ามีสิทธิ์) รันใหม่ | Manual Run — **OQ-UX-1** (ตำแหน่งปุ่ม + สิทธิ์ Operator ขึ้นกับ Admin เปิด) · รันซ้ำต้อง Idempotent (BR-RPA-11) | PRD §3 · BR-RPA-11 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| Viewer พยายามเข้า S07 | ซ่อนจากเมนู + 403 ถ้าเข้าตรง | AC-VIEW-05 · AC-MON-05 · G-A2 |
| ไม่มีรอบข้อมูล (ระบบใหม่) | Empty state | FR-MON-05 |
| ข้อมูลดีล่าสุดยังอยู่แม้รอบล่าสุดล้มเหลว | S08 Health + Viewer ยังเห็นข้อมูล (ไม่พังทั้งระบบ) | AC-RPA-06 · G-M3 |

---

## J7 — Admin: ตั้งความถี่ Scrape + ช่องทาง Alert

**User Story:** US-07 · **หลักฐาน:** FR-RPA-01 (A-6) · FR-MON-06 · US-07

```mermaid
flowchart TD
    A[Admin → S09 RPA Settings /admin/settings] --> B[แท็บ Schedule<br/>ตั้งความถี่ Scrape — A-6<br/>ค่าเริ่มต้นยังไม่ตัดสินใจ — OQ-R5]
    A --> C[แท็บ Alerts<br/>ตั้งช่องทาง Alert — Email/Teams<br/>FR-MON-06 — ยืนยัน Phase 5]
    B --> D[บันทึก → Scheduler ใช้ค่าใหม่<br/>FR-RPA-01]
    C --> E[บันทึก → Alert ส่งตามช่องทางใหม่<br/>FR-MON-06 · AC-MON-06]
    D --> F[ผลข้างเคียง: เงื่อนไข Alert<br/>ข้อมูลไม่สด ขึ้นกับความถี่ — BR-RPA-03 ง]
    E --> F
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด S09 (Admin เท่านั้น — Operator/Viewer ถูกปฏิเสธ) | ฟอร์ม 2 ส่วน: Schedule + Alerts | US-07 · PRD §3 · AC-VIEW-05 |
| 2 | ตั้งความถี่ Scrape | **ค่าเริ่มต้นยังไม่ตัดสินใจ — OQ-R5 เลื่อน Phase 5** (รายวัน/รายสัปดาห์/On-demand) → UX แสดงเป็นตัวเลือกพร้อมคำอธิบายผลข้างเคียง (ข้อมูลสด vs ความเสี่ยงถูกบล็อก R-1) | FR-RPA-01 · A-6 · OQ-R5 |
| 3 | ตั้งช่องทาง Alert | Email/Teams ตามนโยบายองค์กร — **ยืนยันช่องทางใน Phase 5** (FR-MON-06) · AC-MON-06 | FR-MON-06 |
| 4 | บันทึก | Scheduler ใช้ค่าใหม่ · เงื่อนไข "ข้อมูลไม่สด" (BR-RPA-03 ง) ปรับตามความถี่ | BR-RPA-03 · FR-MON-03 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| Operator พยายามเข้า S09 | 403 (Settings = Admin เท่านั้น) | PRD §3 · AC-VIEW-05 |
| ค่าความถี่ที่ทำให้ข้อมูลเก่าเกินเกณฑ์ Alert | ระบบเตือนเมื่อตั้ง (ถ้าค่าที่เลือกทำให้ "ข้อมูลไม่สด"Alert เร็ว/ช้า) | FR-MON-03 · BR-RPA-03 ง — **UX เสนอ: แสดงคำเตือน** (ไม่บังคับจากสเปค) |

---

## J8 — Admin: จัดการผู้ใช้และบทบาท

**User Story:** US-08 · **หลักฐาน:** FR-VIEW-05 · AC-VIEW-05 · BR-ACC-02/03

```mermaid
flowchart TD
    A[Admin → S10 User Management /admin/users] --> B[รายการผู้ใช้ + บทบาท<br/>Admin/Operator/Viewer]
    B --> C{กระทำ?}
    C -- เพิ่มผู้ใช้ --> D[สร้างผู้ใช้ + กำหนดบทบาท]
    C -- เปลี่ยนบทบาท --> E[แก้บทบาท — Least Privilege<br/>BR-ACC-03]
    C -- ปิดใช้งาน --> F[ปิดการใช้งาน → เข้าระบบไม่ได้]
    D --> G[ผู้ใช้ใหม่ Login ครั้งแรก<br/>ด้วย Auth ของ ez-mpcs เอง]
    E --> G
    G --> H[สิทธิ์ตาม Permission Matrix<br/>PRD §3 — บังคับทั้ง UI + Server]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | เปิด S10 (Admin เท่านั้น) | รายการผู้ใช้ + บทบาท + สถานะ | US-08 · PRD §3 |
| 2 | เพิ่ม/แก้/ปิดผู้ใช้ + บทบาท | บทบาท 3 ระดับตามกรอบเริ่มต้น (OQ-4 ยังเปิด — เลื่อน Phase 5) | BR-ACC-02/03 · OQ-4 |
| 3 | ผู้ใช้ใหม่เข้าระบบ | สิทธิ์ตาม Permission Matrix — บังคับทั้ง UI (ซ่อนเมนู) + Server (403) | FR-VIEW-05 · AC-VIEW-05 · G-A2 |

**Branch / Error:**

| สถานการณ์ | พฤติกรรม | หลักฐาน |
|---|---|---|
| กลไกสร้างผู้ใช้ (Invite vs สร้างรหัสชั่วคราว) | **Unknown — ขึ้นกับ OQ-4 (Login ยังไง) เลื่อน Phase 5** → UX ออกแบบแบบกลาง (ฟอร์มเพิ่มผู้ใช้ + กำหนดบทบาท) และระบุใน Wireframe ว่ารอ OQ-4 | OQ-4 · FR-VIEW-01 |
| Admin ปิดใช้งานตัวเอง | ต้องกัน (ห้ามปิดบัญชี Admin สุดท้าย) — **UX เสนอ** (สเปคไม่ได้ระบุ — ไม่ใช่ประเด็นขอบเขตธุรกิจ) | — (ข้อเสนอ UX) |

---

## J9 — Viewer พยายามเข้าถึงหน้าจำกัด (ปฏิเสธ)

**หลักฐาน:** AC-VIEW-05 · G-A2 · FR-VIEW-05 · BR-ACC-02

```mermaid
flowchart TD
    A[Viewer เปิด Deep-link<br/>/ops/runs หรือ /admin/users] --> B{Server ตรวจสิทธิ์}
    B --> C[403 — S11 Access Denied]
    C --> D[ข้อความ: คุณไม่มีสิทธิ์เข้าถึงหน้านี้<br/>+ ปุ่มกลับ Overview<br/>+ ?from= บอกหน้าเดิม]
    D --> E[ไม่เปิดเผยว่าในหน้านั้นมีอะไร<br/>+ ไม่บังคับ Redirect กลับหน้าเดียว<br/>— ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | Viewer เปิด `/ops/runs` ตรง | **Server ต้อง 403 จริง** (ไม่ใช่แค่ซ่อน UI) | AC-VIEW-05 · G-A2 |
| 2 | เห็น S11 `/403` | ข้อความปฏิเสธ + ปุ่มกลับ `/` + `?from=` | sitemap.md §3 |
| 3 | ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ได้ | ไม่ Logout/ไม่บล็อกทั้งระบบ | FR-VIEW-05 |

---

## J10 — เมื่อ RPA ล้มเหลว: Viewer ยังเห็นข้อมูลดีล่าสุด

**หลักฐาน:** AC-RPA-06 · G-M3 · BR-RPA-05 · FR-RPA-06 · REL-01

```mermaid
flowchart TD
    A[RPA ล้มเหลว / Schema Validation ไม่ผ่าน] --> B[ไม่เก็บข้อมูลเสีย + Alert<br/>FR-RPA-04 · FR-MON-04 · AC-RPA-04]
    B --> C[คงข้อมูลดีล่าสุดใน DB<br/>BR-RPA-05 · FR-RPA-06]
    C --> D[Viewer ยังเปิดดูข้อมูลได้<br/>G-M3 — ไม่พังทั้งระบบ]
    D --> E[Freshness Bar แสดง:<br/>อัปเดตล่าสุดเมื่อ = รอบสำเร็จล่าสุด<br/>+ สถานะ RPA = ล้มเหลว/ค้าง<br/>FR-VIEW-07 · AC-VIEW-07]
    E --> F[Operator/Admin รับ Alert → J5/J6]
```

| ขั้น | การกระทำ | ระบบแสดง | หลักฐาน |
|---|---|---|---|
| 1 | RPA ล้มเหลว | **ไม่ทับข้อมูลดีล่าสุด** — Viewer ยังเห็นข้อมูลเดิม | BR-RPA-05 · AC-RPA-06 · G-M3 |
| 2 | Viewer เปิดหน้าใดก็ได้ | Freshness Bar แสดงเวลาอัปเดตล่าสุด (รอบสำเร็จล่าสุด) + สถานะ RPA (สำเร็จ/ล้มเหลว/ค้าง) ชัดเจน | FR-VIEW-07 · AC-VIEW-07 · SC-5 |
| 3 | ผู้ใช้เข้าใจว่าข้อมูลอาจไม่สด | ข้อความ "ข้อมูลล่าสุดอัปเดตเมื่อ X — สถานะ: ล้มเหลว/ค้าง" (ไม่ซ่อนสถานะ) | BR-DATA-04 · BO-3 |

---

## 8. Open Questions (User Journey & Flow)

> ตามกติกา: ทางเลือก + ข้อดี/ข้อเสีย · OQ ที่กระทบขอบเขตธุรกิจ → ส่งเจ้าของ (ไม่ตัดสินใจแทน) · OQ-4 (ผู้ใช้+Login) เลื่อน Phase 5 ตาม README/PRD §8

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | คำแนะนำ UX |
|---|---|---|---|---|
| **OQ-UX-7** | **สถานะ Empty ของระบบใหม่ (ยังไม่เคย Scrape)** — J1 ขั้น 3: Overview แสดงอะไรเมื่อ DB ว่าง (ระบบเพิ่งติดตั้ง / RPA ยังไม่เคยรันสำเร็จ) | (ก) Empty state + ข้อความ "ยังไม่มีข้อมูล — ติดตั้งระบบใหม่/รอรอบแรก" + Freshness "ยังไม่มีการอัปเดต" · (ข) หน้าจอ "กำลังเตรียมข้อมูล" + ลิงก์สถานะ (ถ้าผู้ใช้มีสิทธิ์ดู Run Log) · (ค) แสดงโครงสร้างว่าง (6 Pathway cards + สถานะ "—") | (ก) ซื่อตรง + ง่าย · (ข) ผู้ใช้รู้สถานะ แต่ต้องแยกตามสิทธิ์ (Viewer ดู Run Log ไม่ได้) · (ค) ดู "พร้อม" แต่อาจเข้าใจผิดว่ามีข้อมูล | **(ก)** + Freshness Bar บอกสถานะชัด — ตรง FR-VIEW-07 (แสดงสถานะ RPA สำเร็จ/ล้มเหลว/ค้าง — "ยังไม่เคยรัน" = ค้าง/ไม่มีข้อมูล) · ไม่บล็อกงาน |
| **OQ-UX-8** | **การเตือน "ข้อมูลไม่สด" ให้ Viewer เห็น** — FR-VIEW-07/AC-VIEW-07 กำหนดให้แสดงสถานะ RPA แล้ว แต่ระดับความเด่น (Banner vs ใน Freshness Bar อย่างเดียว) ยังไม่ระบุ | (ก) ใน Freshness Bar อย่างเดียว (ไอคอน+สี+ข้อความ) · (ข) Banner สีบนสุดเมื่อ "ค้าง/ล้มเหลว" + Freshness Bar · (ค) Toast เมื่อเปิดแอป | (ก) เรียบง่าย ไม่รบกวน · (ข) ชัดเจนที่สุด — ผู้ใช้อาจตัดสินใจจากข้อมูลเก่าโดยไม่รู้ · (ค) พลาดง่าย | **(ข)** เมื่อสถานะ = ล้มเหลว/ค้าง — เพราะข้อมูลอาจเก่าและผู้ใช้ใช้ตัดสินใจธุรกิจ (BO-3/BO-4) · สถานะ "สำเร็จ" → แค่ Freshness Bar (ก) · **ไม่ใช่ประเด็นขอบเขตธุรกิจ** — Lead ตัดสินได้ |
| **OQ-UX-9** | **J5 Runbook — เอกสารภายนอก หรือหน้าในแอป?** (FR-MON-02 ระบุ "Alert พร้อมลิงก์ Runbook" — Runbook เป็นเอกสาร (REL-04: ใคร/ทำอย่างไร/กี่ชั่วโมง) แต่ตำแหน่งลิงก์ยังไม่ระบุ; R-6 ระบุ "Runbook ในที่ที่ทีมเข้าถึงได้") | (ก) ลิงก์ไปเอกสารภายนอก (Wiki/SharePoint ขององค์กร) · (ข) หน้าในแอป (S12 Runbook) — เข้าถึงได้แม้ Wiki ล่ม · (ค) ทั้งสอง (ในแอป = สำเนา, ลิงก์ไปเอกสารหลัก) | (ก) คงที่เดียว · (ข) อยู่ในระบบ แต่ต้องดูแลเนื้อหา · (ค) ครอบคลุมสุดแต่ซ้ำซ้อน | **(ก)** — Runbook เป็นเอกสารปฏิบัติการที่ทีมดูแลต้องอัปเดตตาม MFA ปัจจุบัน (R-8) → คงที่เดียวใน Wiki ขององค์กรดีกว่า · **Unknown — ต้องยืนยันกับทีมดูแล/IT** (ไม่กระทบขอบเขตธุรกิจ) |
| **OQ-UX-10** | **การแจ้งเตือนเมื่อใกล้ครบรอบ/หน้าต่างต่ออายุให้ Viewer** — BO-3 ระบุ "แจ้งเตือนล่วงหน้าก่อนหน้าต่างต่ออายุปิด และก่อน Capability Score ตกเกณฑ์" แต่ FR-MON ระบุ Alert เฉพาะ RPA (Session/Failure/Stale/Validation) — **ยังไม่มี FR สำหรับ Alert ถึง Viewer เมื่อใกล้ครบรอบ** | (ก) เพิ่ม FR ใหม่ (Alert ถึง Viewer/Admin เมื่อ Renewal Window ใกล้ปิด / คะแนนใกล้ตกเกณฑ์) — ขอบเขตเพิ่ม · (ข) ไม่เพิ่ม — แสดงแค่ "เตือนเมื่อใกล้ครบรอบ" บน UI (BR-ST-03 ระบุ "ระบบต้องแสดงหน้าต่างต่ออายุและเตือนเมื่อใกล้ครบรอบ") — เป็น Display ไม่ใช่ Push Alert · (ค) เลื่อนไป Phase 5 ตัดสินกับเจ้าของ | (ก) ตรงเจตนา BO-3 สุด แต่เพิ่มขอบเขต (ต้องยืนยันเจ้าของ) · (ข) ตรง BR-ST-03 แบบตัวอักษร · (ค) ไม่ตัดสินใจแทนเจ้าของ | **(ค) — ส่งเจ้าของ** เพราะ BO-3 ระบุ "แจ้งเตือน" แต่สเปคไม่ได้กำหนดช่องทาง/FR → เป็นประเด็นขอบเขตธุรกิจ (ห้ามตัดสินใจแทน) · UX รองรับทั้งสองแบบ: (ข) ทำได้ทันที (ป้ายเตือนบน S03 + Overview) · (ก) เพิ่มช่องทาง Alert ได้ใน Phase 5 |

---

## 9. สรุปการแมป → เฟสถัดไป

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| Journey J1–J10 (§J) | **Phase 4 (UI — Wireframes)**: วาดหน้าจอตามขั้นตอน · **Phase 6 (QA — Test Scenarios)**: เขียน Test Scenario ต่อ Journey (รวม RPA Failure Scenarios ตาม README) |
| Branch/Error tables | **Phase 5 (API Spec)**: Error responses + สถานะข้อมูล · **Phase 6**: Error-path tests |
| OQ-UX-7..10 (§8) | **Lead รีวิว** → OQ-UX-10 กระทบขอบเขตธุรกิจ (ส่งเจ้าของ) · OQ-UX-7/8/9 เป็น UX-level (Lead ตัดสินได้) |
| J5 (Runbook Re-auth) | **Phase 5 (Security Requirements + Runbook)** · **Phase 6 (RPA Failure Scenarios)** |

---

## 10. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

**ProductLead ตัดสิน (OQ-UX-7..10):**

| OQ | คำตัดสิน | หมายเหตุ |
|---|---|---|
| **OQ-UX-7** | **(ก)** Empty state + ข้อความ "ยังไม่มีข้อมูล" + Freshness Bar "ยังไม่มีการอัปเดต" | ตรง FR-VIEW-07 |
| **OQ-UX-8** | **(ข)** Banner เด่นเมื่อสถานะ = ล้มเหลว/ค้าง · สถานะ "สำเร็จ" → แค่ Freshness Bar | ผู้ใช้อาจตัดสินใจจากข้อมูลเก่า — ต้องชัดเจน (BO-3/BO-4) |
| **OQ-UX-9** | **(ก)** ลิงก์ไปเอกสารภายนอก (Wiki/SharePoint) = **สมมติฐานทำงาน** | **ยืนยันกับทีมดูแล/IT ใน Phase 5** (R-6/R-8) |
| **OQ-UX-10** | **เจ้าของคอนเฟิร์มแล้ว (2026-12-24, Item #93): "ตามแนะนำได้" = (ข) แสดงเตือนบน UI (BR-ST-03) เพียงพอ** — ไม่เพิ่ม FR Push Alert ในรอบนี้ | Phase 4 ใช้ (ข) ตามสมมติฐานทำงาน — ไม่ต้องแก้ · **ทบทวน Push Alert ใน Phase 5** ถ้าเจ้าของต้องการ (OQ ที่เหลือใน Phase 5 backlog) |

**OQ-UX-1..6** → ดู `sitemap.md` §8 (Lead Review Decisions)

---

*จบเอกสาร User Journey & Flow · Phase 3 — UX Design · ผู้จัดทำ: เส้น - หมึกจัง (UX) · 2026-12-24 · Item #92*