# Sitemap & Information Architecture · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 3 — UX Design (Deliverable #6 ของ Blueprint Package) |
| **ผู้จัดทำ** | เส้น - หมึกจัง (UX) |
| **วันที่** | 2026-12-24 |
| **Item** | #92 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `02-requirements/prd.md` §3 (Roles + Permission Matrix), §4 (FR-VIEW-*, FR-MON-*), §7 (User Stories) · `02-requirements/brd.md` §2 (BO), §4 (Scope), §5–§6 (DR/C) · `02-requirements/business-rules.md` (BR-ST/CS/RPA/ACC/SEC/DATA) · `02-requirements/acceptance-criteria.md` (AC-VIEW-*, AC-MON-*, G-A1/G-A2) · `README.md` (กติกา + โครงสร้างเฟส) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · ไม่มี Source Code · ทุกข้อสรุปมีหลักฐานอ้างอิง (FR/BR/DR/AC/SC) · จุดที่ไม่ชัด → **Open Questions** (§6) พร้อมทางเลือก + ข้อดี/ข้อเสีย · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation**
>
> **หมายเหตุสำคัญ (OQ-4):** การแยกบทบาทตาม OQ-4 (ผู้ใช้คือใคร + Login ยังไง) **ยังเปิดอยู่ — เลื่อนไป Phase 5** — กรอบบทบาท **Admin / Operator / Viewer** ใน PRD §3 เป็น "กรอบเริ่มต้น" ที่ UX ยืนยัน/ปรับได้ แต่ **ห้ามตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ** (ดู Open Questions §6)

---

## 1. ภาพรวมโครงสร้าง (Information Architecture)

**หลักการออกแบบ (จากสเปค):**

1. ** Viewer คือผู้ใช้หลัก** — ระบบทำให้ Stakeholders ดูข้อมูล Partner Center ได้โดยไม่ต้องมีสิทธิเอง (BO-1, C-4, FR-VIEW-01) → โครงสร้างเมนูหลักจึงออกแบบให้ Viewer ใช้ได้ทันทีหลัง Login
2. **Role-based viewing** — สิทธิ์ถูกจำกัดตาม Permission Matrix (PRD §3, FR-VIEW-05, BR-ACC-02) → หน้าที่จำกัด (Run Log, Settings, Users) ซ่อนจาก Viewer และปฏิเสธเมื่อเข้าถึงตรง (AC-VIEW-05: 403/ซ่อน)
3. **ข้อมูลเล็กและรวมศูนย์** — 1 องค์กร, 6 Pathways + ~27 Specializations (PRD §5.3 PERF-03) → ไม่จำเป็นต้องมี Search ข้ามโมดูล; ใช้ **ค้นหา/กรองในรายการ** (FR-VIEW-08) เพียงพอ
4. **Data Freshness ต้องมองเห็นได้ทุกหน้า** — "อัปเดตล่าสุดเมื่อ" + สถานะ RPA (FR-VIEW-07, BR-DATA-04, SC-5, AC-VIEW-07) → เป็น **องค์ประกอบร่วม (Freshness Bar)** บนทุกหน้าข้อมูล ไม่ใช่หน้าแยก

**โครงสร้างเมนู 2 กลุ่ม:**

| กลุ่ม | สำหรับ | หน้า |
|---|---|---|
| **A. Data Hub (ข้อมูลหลัก)** | ทุกบทบาท (Viewer ขึ้นไป) | Overview Dashboard, Designation Detail, Specialization List/Detail, History |
| **B. Admin & Ops Console** | Admin + Operator (บางหน้าเฉพาะ Admin) | Run Log, Health, RPA Settings, User Management |

> **เหตุผลที่แยก 2 กลุ่ม:** Permission Matrix (PRD §3) แยกสิทธิ์ชัด — Viewer เข้าได้เฉพาะกลุ่ม A; หน้ากลุ่ม B มีเฉพาะ Admin/Operator (Run Log: Admin+Operator; Settings/Users: Admin เท่านั้น) → การแยกกลุ่มทำให้การบังคับสิทธิ์ (AC-VIEW-05, G-A2) ทำได้ง่ายและผู้ใช้เข้าใจขอบเขตตั้งแต่เห็นเมนู

---

## 2. โครงสร้างหน้าทั้งหมด (Site Tree)

```
ez-mpcs Web App
│
├── (ไม่ต้อง Login)
│   └── S01  Login  /login
│
├── กลุ่ม A — Data Hub (ทุกบทบาท)
│   ├── S02  Overview Dashboard  /
│   │        (6 Pathways + 3 Badges + สถานะ + สรุปคะแนน — FR-VIEW-02)
│   ├── S03  Designation Detail  /designations/:pathwayId
│   │        (คะแนน/Metrics/Anniversary/Renewal Window/2 สถานะ — FR-VIEW-03)
│   ├── S04  Specialization List  /specializations
│   │        (~27 รายการ + Filter — FR-VIEW-04/08)
│   │   └── S05  Specialization Detail  /specializations/:specId
│   │        (สถานะ/ความคืบหน้า/Requirements/หมดอายุ/Prerequisite — FR-VIEW-04)
│   └── S06  History View  /history
│            (ประวัติการเปลี่ยนสถานะ — FR-VIEW-06)
│
├── กลุ่ม B — Admin & Ops Console (Admin + Operator)
│   ├── S07  Run Log  /ops/runs
│   │        (ประวัติการรัน + ผลลัพธ์ + ข้อผิดพลาด — FR-MON-05)
│   └── S08  Health  /ops/health
│            (สถานะ RPA ปัจจุบัน: Session/รอบล่าสุด/ข้อมูลสดหรือไม่ — FR-MON-05)
│
├── กลุ่ม B — เฉพาะ Admin
│   ├── S09  RPA Settings  /admin/settings
│   │        (ความถี่ Scrape + ช่องทาง Alert — US-07, FR-RPA-01, FR-MON-06)
│   └── S10  User Management  /admin/users
│            (ผู้ใช้ + บทบาท — US-08, FR-VIEW-05)
│
└── (ระบบ — ทุกบทบาท)
    └── S11  Access Denied  /403
             (Viewer พยายามเข้าหน้าจำกัด — AC-VIEW-05)
```

**องค์ประกอบร่วม (ไม่ใช่หน้า):** Freshness Bar (FR-VIEW-07) · Status Badge (BR-ST-01/02) · Score Card (BR-CS-01/02) · Filter Bar (FR-VIEW-08) · Alert Banner (FR-MON-02 — สำหรับ Operator/Admin เมื่อ Session หมดอายุ) — ดู `screen-inventory.md` §3

---

## 3. ตาราง Route เต็ม + URL State

> Deep-link ทุกหน้าต้องเข้าถึงได้ตรง (ไม่บังคับทางเมนู) — ผู้ใช้ Viewer มักได้รับลิงก์จากคนอื่น (BO-1/BO-5)

| # | หน้า | Route (Deep-link) | URL Query State | สิทธิ์ (PRD §3) |
|---|---|---|---|---|
| S01 | Login | `/login` | `?next=` (เป้าหมายหลัง Login — ต้องเป็น Route ภายในที่ผู้ใช้มีสิทธิ์กัน Open Redirect) | ไม่ต้อง Login (ทุกบทบาท) |
| S02 | Overview Dashboard | `/` | `?pathway=&badge=` (ไฮไลต์ Pathway/Badge จากลิงก์) | Admin ✓ · Operator ✓ · Viewer ✓ |
| S03 | Designation Detail | `/designations/:pathwayId` | `?tab=score|requirements|history` (แท็บย่อยในหน้า) | Admin ✓ · Operator ✓ · Viewer ✓ |
| S04 | Specialization List | `/specializations` | `?area=azure|bap|modernwork|security&status=&designation=&q=&retired=0|1` (FR-VIEW-08) | Admin ✓ · Operator ✓ · Viewer ✓ |
| S05 | Specialization Detail | `/specializations/:specId` | — (ข้อมูลคงที่ต่อรายการ) | Admin ✓ · Operator ✓ · Viewer ✓ |
| S06 | History View | `/history` | `?entity=designation|specialization&entityId=&from=&to=` (กรองตามรายการ/ช่วง) | Admin ✓ · Operator ✓ · Viewer ✓ |
| S07 | Run Log | `/ops/runs` | `?result=success|failure|partial&from=&to=&runId=` | Admin ✓ · Operator ✓ · Viewer ✗ |
| S08 | Health | `/ops/health` | — | Admin ✓ · Operator ✓ · Viewer ✗ |
| S09 | RPA Settings | `/admin/settings` | `?tab=schedule|alerts` | Admin ✓ · Operator ✗ · Viewer ✗ |
| S10 | User Management | `/admin/users` | `?q=&role=&cursor=` | Admin ✓ · Operator ✗ · Viewer ✗ |
| S11 | Access Denied | `/403` | `?from=` (หน้าที่ถูกปฏิเสธ — แสดงให้รู้ว่าพยายามเข้าอะไร) | ทุกบทบาท (เมื่อถูกปฏิเสธ) |

**หมายเหตุ Route:**
- `:pathwayId` / `:specId` = ตัวระบุจาก Data Model (`pathway_id`, `spec_id` — PRD §6.1) — รูปแบบค่าจริง (slug vs UUID) **Unknown / Requires Validation** (ขึ้นกับ Phase 5 API Spec)
- หน้ากลุ่ม B ทั้งหมดต้อง **บังคับสิทธิ์ทั้งฝั่ง UI (ซ่อนเมนู/ลิงก์) และฝั่ง Server (403)** — AC-VIEW-05 + G-A2 ("Permission Matrix ถูกบังคับจริง")
- **Manual Run** (PRD §3: Admin ✓ · Operator ✓* · Viewer ✗) — ยังไม่มีหน้า/ปุ่มที่ระบุในสเปค → ดู **OQ-UX-1** (§6)

---

## 4. Menu × Role Matrix

> อ่านจาก Permission Matrix (PRD §3) + AC-VIEW-05 (Viewer ถูกปฏิเสธ/ซ่อน) + FR-VIEW-05/FR-MON-05

| หน้า / ฟังก์ชัน | Admin | Operator | Viewer | หลักฐาน |
|---|:---:|:---:|:---:|---|
| Login | ✓ | ✓ | ✓ | FR-VIEW-01 |
| Overview Dashboard | ✓ | ✓ | ✓ | PRD §3 · AC-VIEW-02 |
| Designation Detail | ✓ | ✓ | ✓ | PRD §3 · AC-VIEW-03 |
| Specialization List/Detail | ✓ | ✓ | ✓ | PRD §3 · AC-VIEW-04 |
| History View | ✓ | ✓ | ✓ | PRD §3 · AC-VIEW-06 |
| Run Log | ✓ | ✓ | ✗ (ซ่อน+403) | FR-MON-05 · AC-MON-05 |
| Health | ✓ | ✓ | ✗ (ซ่อน+403) | FR-MON-05 |
| Manual Run (กดรันเอง) | ✓ | ✓* (เมื่อ Admin เปิด) | ✗ | PRD §3 · **OQ-UX-1** |
| รับ Alert (Session/Failure/Stale) | ✓ | ✓ | ✗ | FR-MON-01..04 · AC-MON-02 |
| RPA Settings (ความถี่/Alert channels) | ✓ | ✗ | ✗ | US-07 · PRD §3 |
| User Management (ผู้ใช้/บทบาท) | ✓ | ✗ | ✗ | US-08 · PRD §3 |
| Re-auth Session (MFA ตาม Runbook) | ✓ | ✓ | ✗ | PRD §3 · FR-MON-02 · REL-04 |
| Freshness Bar (ทุกหน้าข้อมูล) | ✓ | ✓ | ✓ | FR-VIEW-07 · AC-VIEW-07 |

\* Operator กดรันได้เมื่อ Admin เปิดให้ — ค่าเริ่มต้นขึ้นกับ Phase 5 (PRD §3 หมายเหตุ) → **OQ-UX-1**

**พฤติกรรมเมื่อ Viewer เข้าหน้าจำกัด (AC-VIEW-05):**
- **ซ่อนจากเมนู** (ไม่แสดง S07–S10 ในเมนูของ Viewer) — ลดการสับสน
- **ปฏิเสธเมื่อเข้าถึงตรง** → `/403` (S11) พร้อมข้อความ "คุณไม่มีสิทธิ์เข้าถึงหน้านี้" + ปุ่มกลับ Overview + `?from=` บอกหน้าเดิม (ไม่เปิดเผยข้อมูลว่าในหน้านั้นมีอะไร — หลักการเดียวกับ Dummy Hash ในสเปค ez-hotseat ไม่ใช่ของโปรเจกต์นี้ — ใช้หลัก Security ทั่วไป: ไม่ยืนยันการมีอยู่ของข้อมูล)
- **Server ต้อง 403 จริง** ไม่ใช่แค่ซ่อน UI — G-A2 บังคับ "Permission Matrix ถูกบังคับจริง" (Security + E2E)

---

## 5. Navigation Patterns

### 5.1 Header (ทุกหน้า)

| องค์ประกอบ | รายละเอียด | หลักฐาน |
|---|---|---|
| Logo + ชื่อแอป "ez-mpcs" | คลิก → `/` (Overview) | — |
| เมนูหลัก (กลุ่ม A) | Overview · Specializations · History | §2 |
| เมนู Admin & Ops (กลุ่ม B — แสดงตามสิทธิ์) | Run Log · Health (Admin+Operator) · Settings · Users (Admin) | §4 |
| **Freshness Bar** | "อัปเดตล่าสุดเมื่อ ... · สถานะ RPA: สำเร็จ/ล้มเหลว/ค้าง" — **แสดงทุกหน้าข้อมูล** | FR-VIEW-07 · BR-DATA-04 · SC-5 · AC-VIEW-07 |
| ชื่อผู้ใช้ + บทบาท (Badge) + Logout | บทบาทช่วยยืนยันสิทธิ์ที่เห็น | FR-VIEW-05 |
| (Operator/Admin) Alert Banner | เมื่อมี Alert ค้าง (Session หมดอายุ ฯลฯ) — ลิงก์ไป Runbook/Run Log | FR-MON-02 · AC-MON-02 · **OQ-UX-4** |

### 5.2 Breadcrumbs

- S03: `Overview / Designation / {Pathway Name}`
- S05: `Overview / Specializations / {Spec Name}`
- S07/S08: `Admin & Ops / Run Log` · `Admin & Ops / Health`
- S09/S10: `Admin & Ops / Settings` · `Admin & Ops / Users`

### 5.3 Mobile / Responsive

- สเปคไม่ได้ระบุเป้าหมายอุปกรณ์ → **Unknown / Requires Validation** (สมมติฐาน: ผู้ใช้องค์กรเปิดจากทั้ง Desktop และมือถือ — ต้องยืนยันใน Phase 4)
- ข้อเสนอ UX (ไม่มีข้อผูกพันจากสเปค): Menu ย่อเป็น Hamburger บนจอเล็ก · ตาราง Specialization/List แปลงเป็น Cards · Freshness Bar ย่อเป็นไอคอน+Tooltip

---

## 6. Open Questions (Sitemap)

> ตามกติกา: พร้อมทางเลือก + ข้อดี/ข้อเสีย · **ห้ามตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ** · OQ ที่กระทบ OQ-4 (ผู้ใช้+Login) ถูกเลื่อนไป Phase 5 ตาม README/PRD §8 — ข้อเหล่านี้เป็น UX-level ที่ Lead ตัดสินได้

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | คำแนะนำ UX |
|---|---|---|---|---|
| **OQ-UX-1** | **Manual Run — ตำแหน่ง UI + ค่าเริ่มต้นสำหรับ Operator** (PRD §3: Operator ✓* "เมื่อ Admin เปิดให้ — ค่าเริ่มต้นขึ้นกับ Phase 5") | (ก) ปุ่ม "Run Now" บนหน้า Health (S08) + สลับเปิด/ปิดใน RPA Settings (Admin กำหนดว่า Operator กดได้ไหม) · (ข) ปุ่มบน Run Log (S07) · (ค) ไม่มีปุ่ม — รันผ่าน Scheduler เท่านั้นในเวอร์ชันแรก | (ก) รวมการกระทำกับบริบทสถานะระบบ + Admin คุมสิทธิ์ได้ชัด · (ข) ใกล้ประวัติการรัน แต่คนอาจสับสนกับ "ดูผล" · (ค) ง่ายสุด แต่ US-05/06 (Operator ต้องตอบสนองAlert เร็ว) จะช้าลงเมื่อต้องรอรอบถัดไป | **(ก)** — Health คือหน้าที่แสดงสถานะ Session/รอบล่าสุด การกดรันซ้ำจึงมีบริบทครบ และสลับใน Settings ทำให้ Admin คุมสิทธิ์ Operator ได้ตาม "✓*" ของสเปค · **ต้องยืนยันกับเจ้าของก่อน Implement** เพราะกระทบสิทธิ์ (PRD §3 หมายเหตุ) |
| **OQ-UX-2** | **History View — หน้าเดียวรวมทุกเอ็นทิตี้ หรือแยกต่อ Designation/Specialization** | (ก) หน้า `/history` เดียว + Filter (Entity/Entity ID/ช่วง) · (ข) แท็บ "ประวัติ" ในหน้า Detail ของแต่ละเอ็นทิตี้ (S03/S05) + หน้ารวมสำหรับ Admin/Operator | (ก) ตรง FR-VIEW-06 (History View เป็นฟีเจอร์เดียว) + ดูแนวโน้มข้ามเอ็นทิตี้ได้ (US-04 "รายงานแนวโน้ม") · (ข) บริบทชัดกว่าเมื่อดูทีละรายการ แต่ผู้ใช้ต้องรู้ว่าจะดูที่ไหน | **(ก) เป็นหลัก + (ข) เป็นทางลัด** — หน้า `/history` เดียว (ตรงสเปค) และใน S03/S05 มีลิงก์ "ดูประวัติของรายการนี้" ที่ Deep-link ไป `/history?entityId=...` · ไม่มีข้อขัดแย้งกับสเปค (FR-VIEW-06 ระบุเพียง "History View") |
| **OQ-UX-3** | **Login — กลไก Auth ของ ez-mpcs เอง** (OQ-4 เลื่อน Phase 5; FR-VIEW-01 ระบุแค่ "Auth ของ ez-mpcs เอง ไม่ใช่ Partner Center") | (ก) Username/Password ของระบบ (Admin สร้างให้) · (ข) SSO ผ่าน Entra ID ขององค์กร · (ค) ยังไม่ตัดสินใจ — UX ออกแบบหน้า Login แบบกลาง (ฟอร์มUsername/Password + ข้อความสถานะ) ไว้ก่อน | (ก) คุมเองได้ + ไม่ขึ้นกับโครงสร้างองค์กร · (ข) ผู้ใช้ไม่ต้องจำรหัสใหม่ + ตรงนโยบายองค์กร แต่ต้องยืนยันว่า OpenID Connect ใช้ได้กับข้อมูลระดับนี้ · (ค) ไม่บล็อกงาน UX ปัจจุบัน | **Unknown / Requires Validation — เลื่อนตาม OQ-4 (Phase 5)** · UX ออกแบบหน้า Login แบบกลางไปก่อน (ฟอร์มพื้นฐาน + Error states) และระบุใน Wireframe ว่า "กลไก Auth รอ OQ-4" · **ห้ามตัดสินใจแทนเจ้าของ** (กระทบขอบเขตธุรกิจ/ความปลอดภัย — SEC-08) |
| **OQ-UX-4** | **Alert Banner ในแอป — แสดงใคร/เมื่อไร + ลิงก์ไปไหน** (FR-MON-02 ระบุ "Alert พร้อมลิงก์ Runbook" แต่ไม่ได้ระบุว่าในแอปแสดงที่ไหน; ช่องทาง Alert ภายนอก Email/Teams ยืนยัน Phase 5 — FR-MON-06) | (ก) Banner ค้างบน Header (ทุกหน้า) เมื่อมี Alert ที่ยังไม่ปิด + ลิงก์ไป Runbook (เอกสารภายนอก/หน้าในแอป) · (ข) เฉพาะหน้า Health/Run Log (ไม่มี Banner) · (ค) Toast ชั่วคราวเมื่อเปิดแอป | (ก) Operator ไม่พลาดAlert แม้ไม่เปิดหน้า Ops · (ข) เรียบง่าย แต่ Operator ต้องเปิด Health เองจึงจะเห็น · (ค) พลาดง่าย (Toast หาย) | **(ก)** — US-05/06 ต้องการให้ Operator "รับ Alert ... ทำตาม Runbook ได้ทันที" (FR-MON-02, REL-04) Banner ค้างตรงเป้าที่สุด · Runbook เป็นเอกสารหรือหน้าในแอป → **Unknown** (ขึ้นกับทีมดูแล — R-6 ระบุ "Runbook ในที่ที่ทีมเข้าถึงได้") |
| **OQ-UX-5** | **หน้า Profile/Personal Settings ของผู้ใช้เอง** (สเปคไม่มี — มีเฉพาะ Admin User Management) | (ก) ไม่มี (Logout จากเมนูพื่อ) · (ข) หน้าเล็ก: ชื่อ/อีเมล + Logout + (ถ้ามี) เปลี่ยนรหัสผ่านเอง | (ก) ตรงขอบเขตสเปค (Out of Scope ไม่ระบุ) · (ข) สะดวก แต่เพิ่มขอบเขตโดยที่สเปคไม่ได้ขอ | **(ก) ตามสเปค** — ไม่เพิ่มหน้าที่ไม่ได้ระบุใน FR/US · ถ้าเจ้าของต้องการใน Phase 4/5 ค่อยเพิ่ม (ไม่บล็อก) |
| **OQ-UX-6** | **การแสดงผลรายการ "Retired"** (BR-ST-08: เก็บในประวัติ + ธง `is_retired` แต่ "ไม่แสดงในการรับข้อมูลใหม่เป็นรายการที่ใช้งาน") | (ก) ซ่อนถาวรจาก Specialization List · (ข) แสดงพร้อมป้าย "Retired" + Filter `retired=1` (ค่าเริ่มต้นซ่อน) | (ก) เรียบง่าย · (ข) ผู้ที่จำชื่อเก่า (ก่อนเปลี่ยนชื่อ — DR-04) ยังค้นหาพบ + ไม่ทำให้ข้อมูลเก่า "หาย" | **(ข)** — สอดคล้อง DR-04 (ไม่ให้อ้างอิงข้อมูลเก่าขาด) + FR-VIEW-08 (Filter) · ค่าเริ่มต้นซ่อนเพื่อไม่ให้รก แต่เปิดแสดงได้ |

---

## 7. สรุปการแมป → เฟสถัดไป

| เอกสารนี้ | ใช้ต่อใน |
|---|---|
| โครงสร้างหน้า + Route (§2–§3) | **Phase 4 (UI — Wireframes)**: วาดทุกหน้าตาม Route · **Phase 5 (API Spec)**: Endpoints ต่อหน้า |
| Menu × Role Matrix (§4) | **Phase 4** (แสดง/ซ่อนเมนู) · **Phase 5** (RBAC ฝั่ง Server) · **Phase 6** (AC-VIEW-05, G-A2) |
| Open Questions (§6) | **Lead รีวิว** → OQ-UX-1/3/4 กระทบ Phase 5 (สิทธิ์/Auth/Alert) — ส่งต่อเจ้าของตามกติกา |
| Freshness Bar + Alert Banner (§5.1) | **Phase 4** (Component Spec) · **Phase 5** (API สำหรับสถานะ RPA) |

---

## 8. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว (3 ไฟล์: sitemap 186 / user-journey-flow 384 / screen-inventory 285 บรรทัด — ตรวจ 11 หน้า S01–S11, Menu×Role Matrix, Deep-link/URL state, 10 Journeys J1–J10, ฟิลด์ตาม Data Model PRD §6.1, มาตรฐานการแสดงผลสถานะ/คะแนน) — **ผ่าน**

**ProductLead ตัดสิน (OQ-UX-1..6 — UX-level):**

| OQ | คำตัดสิน | หมายเหตุ |
|---|---|---|
| **OQ-UX-1** | **(ก)** ปุ่ม "Run Now" บน Health (S08) + สลับเปิด/ปิดใน RPA Settings (S09) | **ค่าเริ่มต้นสิทธิ์ Operator = เลื่อน Phase 5** (PRD §3 "✓*") — ยืนยันกับเจ้าของก่อน Implement |
| **OQ-UX-2** | **(ก) เป็นหลัก + (ข) เป็นทางลัด** — หน้า `/history` เดียว + ลิงก์ "ดูประวัติ" จาก S03/S05 → `/history?entityId=...` | ตรง FR-VIEW-06 (History View ฟีเจอร์เดียว) |
| **OQ-UX-3** | **เลื่อนตาม OQ-4 (Phase 5)** — UX ออกแบบหน้า Login แบบกลาง (ฟอร์ม + Error states) ไปก่อน | ห้ามตัดสินใจแทนเจ้าของ (SEC-08) |
| **OQ-UX-4** | **(ก)** Alert Banner ค้างบน Header (ทุกหน้า, Admin/Operator) เมื่อมี Alert ยังไม่ปิด + ลิงก์ Runbook | US-05/06 ต้องรับ Alert ทันที |
| **OQ-UX-5** | **(ก)** ไม่เพิ่มหน้า Profile — ตามสเปค (ไม่มีใน FR/US) | ถ้าเจ้าของต้องการใน Phase 4/5 ค่อยเพิ่ม |
| **OQ-UX-6** | **(ข)** Filter `retired=1` + ป้าย "Retired" (ซ่อนค่าเริ่มต้น) | ตรง DR-04 (ไม่ให้อ้างอิงข้อมูลเก่าขาด) |

**OQ-UX-7..10** → ดู `user-journey-flow.md` §10 (Lead Review Decisions) — โดยเฉพาะ **OQ-UX-10 = เจ้าของคอนเฟิร์มแล้ว (2026-12-24): (ข) แสดงเตือนบน UI (BR-ST-03) เพียงพอ, ไม่เพิ่ม Push Alert รอบนี้, ทบทวนใน Phase 5** (Item #93 = Done)

**รับเข้า Blueprint:** 11 หน้า + Route + Menu×Role Matrix = กรอบ Phase 4 (Wireframes) · มาตรฐานการแสดงผลสถานะ/คะแนน (screen-inventory §1.3) + คอมโพเนนต์ K01–K07 = Phase 4 (Component Spec) · Freshness Bar = องค์ประกอบร่วมทุกหน้าข้อมูล

---

*จบเอกสาร Sitemap & IA · Phase 3 — UX Design · ผู้จัดทำ: เส้น - หมึกจัง (UX) · 2026-12-24 · Item #92*