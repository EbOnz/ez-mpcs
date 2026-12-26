# API Specification · ez-mpcs

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Microsoft Partner Center Specialization Data Hub (RPA → DB → Viewer Web App) |
| **Phase** | Phase 5 — Solution Architecture |
| **ผู้จัดทำ** | เข็น - ตุ่นคุง (SolutionArchitect) |
| **วันที่** | 2026-12-24 |
| **Item** | #96 · ProductLead: ลีด - หอยคุง |
| **แหล่งอ้างอิง** | `03-ux/sitemap.md` (§3 Route/URL state, §4 Menu×Role), `03-ux/screen-inventory.md` (§2 S01–S11), `04-ui/wireframes.md` (S01–S11), `02-requirements/prd.md` (§3 Permission Matrix, §4 FR-VIEW/FR-MON/FR-RPA), `02-requirements/business-rules.md` (BR-ACC, BR-ST), `02-requirements/acceptance-criteria.md` (AC-VIEW-05, G-A2), `02-requirements/brd.md` (§9 OQ) |
| **สถานะ** | เสร็จสิ้น — รอ ProductLead รีวิวกับไฟล์จริง |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก · **ไม่มี Source Code** (Endpoint/ฟิลด์/สถานะ HTTP = สเปค ไม่ใช่โค้ด) · ทุกข้อสรุปมีหลักฐานอ้างอิง · จุดที่ไม่ชัด → **Open Questions** (§8) · ข้อมูลที่ระบุไม่ได้ → **Unknown / Requires Validation** (§9)
>
> **หมายเหตุสำคัญ (OQ-4 — ตอบแล้ว 2026-12-24, Item #98):** เจ้าของตัดสินใจ **Auth ของผู้ใช้ดูข้อมูล = SSO Entra ID (Microsoft Entra ID / OIDC)** — แทน Username/Password ในระบบ → SEC-08 ("ไม่เก็บ Credentials ใน DB") ตรงตามตัวอักษร (ไม่มีรหัสผ่านผู้ใช้ในแอป) · เอกสารนี้ออกแบบ Auth เป็น **กลาง (OIDC/Entra ID)** — Endpoint ทั้งหมดขึ้นกับ "Identity + บทบาท" ที่ผ่านชั้น OIDC (§2) · **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer) ยังต้องนิยาม** (Security Group/Claim ใน Entra หรือตาราง mapping — §8 ข้อ 10)
>
> **หมายเหตุสำคัญ (OQ-R5/D4/D5/D6/UX-1 — ตอบแล้ว 2026-12-24, Item #98):** เจ้าของคอนเฟิร์มแล้ว: **ความถี่ Scrape ค่าเริ่มต้น = รายสัปดาห์** (S09) · **คะแนนรายหมวดเก็บใน DB** (S03/K03 — ส่งกลับรายหมวดเสมอ) · **Requirements เก็บใน DB** (S05) · **Snapshot รายวัน + `retention_days`** (S06) · **Operator กดรันเองได้ — ค่าเริ่มต้นเปิด** (S08 `POST /api/ops/runs` — `operatorCanRun` = เปิด) — กระทบตาราง/Endpoint: `database-erd.md` §2.5/§2.6/§3.2/§4.2

---

## 1. ข้อตกลงทั่วไป (Conventions)

| ข้อ | ค่า | หลักฐาน |
|---|---|---|
| รูปแบบ | REST + JSON (Response) · ชื่อ Endpoint ตาม Ressource (เอกพจน์/พหูพจน์) | — (ข้อเสนอ Architecture) |
| การระบุตัว | `:pathwayId` / `:specId` / `:runId` / `:alertId` / `:userId` — รูปแบบค่าจริง (slug vs UUID) **Unknown** (ขึ้นกับทีม Implement — `sitemap.md` §3 หมายเหตุ) | PRD §6.1 |
| การแบ่งหน้า (Pagination) | `cursor` + `limit` (เช่น S10 `?cursor=` ตาม `sitemap.md` §3) | Sitemap §3 |
| Error format | `{ "error": { "code": "...", "message": "..." } }` — ข้อความไม่เปิดเผยรายละเอียดภายใน (เช่น Login ไม่ระบุชื่อผู้ใช้ถูก/ผิด — `screen-inventory.md` S01) | S01 UX States |
| HTTP Status | 200 สำเร็จ · 400 ขอบเขตผิด · 401 ยังไม่ Login · **403 มีสิทธิ์แต่ไม่ได้รับ (RBAC)** · 404 ไม่พบ · 409 ชนกัน (เช่น รันซ้ำ) · 422 Validation ไม่ผ่าน · 5xx ผิดปกติของระบบ | AC-VIEW-05, G-A2 |
| เวลา | เก็บ/ส่งเป็น UTC (ISO 8601) · UI แสดงตาม Zone ผู้ใช้ (ข้อเสนอ) | — |
| ภาษา | ข้อความ Error/สถานะ = ศัพท์ทางการ Partner Center คงอังกฤษ (OQ-UI-3=(ก)) · อธิบายไทย | Wireframes §18 |

---

## 2. Auth Layer (SSO Entra ID — OIDC)

### 2.1 หลักการออกแบบ (OIDC / Entra ID)

- **กลไกที่คอนเฟิร์มแล้ว (OQ-4 = (ข), Item #98):** ผู้ใช้ดูข้อมูล Login ด้วย **SSO ผ่าน Microsoft Entra ID ขององค์กร (OIDC)** — ez-mpcs ไม่จัดจัดการรหัสผ่านผู้ใช้เอง
- ทุก Endpoint (ยกเว้นเริ่ม Login + Callback + Health-check) ต้องมี **Identity ที่ยืนยันแล้ว + บทบาท (Admin/Operator/Viewer)** — บทบาทมาจาก **Claim/Group ของ Entra ID ที่ผ่านชั้น OIDC** ไม่ใช่จาก Client
- **Permission Matrix (PRD §3) + บังคับ 403 ฝั่ง Server** — ไม่ขึ้นกับกลไก Auth (AC-VIEW-05, G-A2) · ชั้น Auth-agnostic คงไว้เพื่อรองรับการเปลี่ยน IdP ในอนาคต (Auth Abstraction — `system-architecture.md` §6)
- **SEC-08 ตรงตามตัวอักษรแล้ว:** ไม่มีรหัสผ่าน/TOTP ของผู้ใช้ในแอป/DB — Credentials ทั้งหมดอยู่ที่คุณ Entra ID (FR-VIEW-01, BR-DATA-05)

### 2.2 การตัดสินใจ (OQ-4 / OQ-UX-3 — เจ้าของตอบแล้ว 2026-12-24, Item #98)

| ทางเลือก | คำอธิบาย | ผล | สถานะ |
|---|---|---|---|
| ~~(ก) Username/Password ของระบบ~~ | ez-mpcs จัดการบัญชีเอง | ต้องเก็บ Password Hash ใน DB + ขอบเขต Password Reset/Invite เพิ่ม | **ไม่เลือก** |
| **(ข) SSO ผ่าน Entra ID ขององค์กร (OIDC)** | ผู้ใช้ Login ด้วยบัญชีองค์กร — ez-mpcs รับ Token (Authorization Code Flow) + จับคู่บทบาทจาก Claim/Group | **ไม่มี Credentials ของผู้ใช้ใน DB เลย** (ตรง SEC-08 แบบตัวอักษร) · ลดขอบเขต (ไม่มี Reset/Invite เอง) · ตรงนโยบายองค์กร | ✅ **เลือกแล้ว (เจ้าของ — Item #98)** |

> **ข้อจำกัด/เงื่อนไขที่ต้องจัดเตรียม (IT/Entra):**
> - **Tenant:** องค์กรใช้ **Single Tenant** (ไม่ Multi-tenant — สอดคล้อง DR-01)
> - **App Registration:** ต้องลงทะเบียนแอปใน Entra ID (Client ID/Secret หรือ Managed Identity) + กำหนด Redirect URI (Callback) + Scope/Permissions
> - **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer):** ยังต้องนิยาม — ใช้ **Security Group/Claim ใน Entra** หรือ **ตาราง mapping ในแอป** → **OQ ใหม่ (§8 ข้อ 10)** — กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์
> - **User Provisioning/Onboarding:** ผู้ใช้ใหม่ต้องถูกเพิ่มใน Entra ID + กลุ่ม/Claim ที่กำหนดบทบาท (ไม่มีInvite ในแอปเอง)

### 2.3 Endpoint Auth (OIDC Flow — Entra ID)

> **S01 Login = เริ่ม OIDC Redirect** (ไม่ใช่ฟอร์มส่ง Credentials) — ผู้ใช้กด Login → redirect ไปหน้า Login ของ Microsoft Entra ID → Login+MFA ที่ Entra → callback กลับมาที่ ez-mpcs → สร้าง Session

| Endpoint | ใช้ที่ | หมายเหตุ |
|---|---|---|
| `GET /api/auth/login` | S01 (ปุ่ม Login) | **เริ่ม OIDC Authorization Code Flow** — redirect ไป Microsoft Entra ID (authorize endpoint + `?next=` เก็บเป้าหมายหลัง Login) · ไม่รับ Credentials ในแอป |
| `GET /api/auth/callback` | Microsoft redirect กลับมา | รับ `code` → แลกเป็น Token ที่ Entra → ตรวจ Claim/Group → สร้าง Session (cookie) → redirect ไป `?next=` (ผ่าน Open Redirect Guard) |
| `POST /api/auth/logout` | เมนูโปรไฟล์ (OQ-UX-5=(ก) — ไม่มีหน้า Profile) | ลบ Session + (ถ้าต้องการ) End Session ที่ Entra ID (OIDC RP-Initiated Logout) |
| `GET /api/auth/session` | ทุกหน้า (ตรวจสอบสถานะ Login + บทบาท) | ส่งกลับ: {userId (oid/object id), email, name, role, sessionExpiry} — บทบาทมาจาก Claim/Group ของ Entra · Frontend ใช้แสดงชื่อ/บทบาท (Header) + ซ่อนเมนูตามสิทธิ์ |
| `GET /api/auth/me/permissions` | (ทางเลือก) | ส่งกลับ Permission Matrix ที่บังคับใช้จริง — ช่วย Frontend ซ่อนเมนู (แต่ **Server ยังต้อง 403 จริง** — G-A2) |

**S01 Login Page:** แสดงปุ่ม "Login ด้วย Microsoft" (หรือข้อความสถานะเมื่อมี Session ค้าง) — **ไม่มีฟอร์ม Username/Password** · Error (เช่น callback ล้มเหลว) ไม่ระบุสาเหตุละเอียด · **ห้ามมีข้อความ/ลิงก์ที่บอกให้ผู้ใช้ไป Login Partner Center** (BO-1/C-4)

**Open Redirect Guard (`?next=` — ใช้กับ OIDC Callback):** `next` ต้องเป็น **Route ภายในที่ผู้ใช้มีสิทธิ์จริงเท่านั้น** — ตรวจ (1) เป็น Relative Path ภายในโดเมน, (2) ผู้ใช้ (จาก Claim/Group ที่ยืนยันแล้ว) มีสิทธิ์เข้าถึงหน้านั้น (ถ้าไม่มี → ไป `/` หรือ `/403`), (3) ไม่รับ Absolute URL/External Domain · **ยังใช้ได้กับ `?next=` ของ OIDC callback** — เก็บเป้าหมายก่อน redirect ออกไป Entra แล้วใช้ตอน callback กลับ (SEC — `screen-inventory.md` S01, `sitemap.md` §3)

---

## 3. Endpoint รายหน้า (S01–S11)

### 3.1 กลุ่ม A — Data Hub (ทุกบทบาท)

**S02 — Overview Dashboard (`/`)** — FR-VIEW-02, AC-VIEW-02

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/overview` | 6 Pathways (ชื่อ, Badge, สถานะ 2 ฟิลด์, คะแนนรวม+ผ่านเกณฑ์ ≥70, Anniversary, Eligibility Window, last_updated) + **สรุป 3 Badges** (คำนวณจาก Pathway — U-UI-3: ไม่เก็บเพิ่ม) | Query: `?pathway=&badge=` (ไฮไลต์จากลิงก์ — URL state) |
| `GET /api/freshness` | สถานะ RPA ปัจจุบัน: {lastSuccessfulRun, status: success/failed/stale, lastUpdatedAt} | **ทุกหน้าข้อมูลเรียก** (Freshness Bar K01/K07 — FR-VIEW-07/AC-VIEW-07) |

**S03 — Designation Detail (`/designations/:pathwayId`)** — FR-VIEW-03, AC-VIEW-03

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/designations/:pathwayId` | ข้อมูล Pathway ครบ: สถานะ 2 ฟิลด์แยกกัน (BR-ST-02/DR-02), คะแนนรวม+เกณฑ์ 70 (BR-CS-01), Anniversary, Eligibility Window (30 วัน — BR-ST-03), last_updated | 404 ถ้าไม่พบ |
| `GET /api/designations/:pathwayId/score` | คะแนนรวม + **รายหมวด (Performance/Skilling/Customer Success) + เตือนเมื่อหมวด=0** (BR-CS-02) | **OQ-D4 = เก็บรายหมวด (คอนเฟิร์มแล้ว — Item #98)** — ส่งกลับคะแนนรวม + รายหมวดเสมอ (`database-erd.md` §2.5) |
| `GET /api/designations/:pathwayId/specializations` | Specializations ที่ผูกเป็น Prerequisite ของ Pathway นี้ | บริบท S03 |

**S04 — Specialization List (`/specializations`)** — FR-VIEW-04/08, AC-VIEW-04/08

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/specializations` | รายการ + ฟิลด์ต่อรายการ (ชื่อ+Alias, Solution Area, สถานะ, ความคืบหน้า, Prerequisite, หมดอายุ, is_retired, last_updated) + **บริบทเพดาน Benefits ต่อ Solution Area** (BR-ST-07: Azure=5/BAp=3/MW=3/Security=3 — เช่น "ได้รับ Benefits แล้ว x/5") | Query: `?area=azure|bap|modernwork|security&status=&designation=&q=&retired=0|1` · **`q` ค้นหาด้วยชื่อเก่าพบ (Alias — DR-04/BR-RPA-06)** · `retired` ค่าเริ่มต้น 0 (ซ่อน — OQ-UX-6=(ข)) |

**S05 — Specialization Detail (`/specializations/:specId`)** — FR-VIEW-04, AC-VIEW-04

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/specializations/:specId` | รายละเอียดครบ: สถานะ, ความคืบหน้า, **Requirements**, หมดอายุ, Prerequisite (+ เงื่อนไข Enroll: ถ้า Prerequisite ยังไม่ผ่าน → "ต้อง Enroll Designation ที่ตรงกันก่อน" — BR-ST-06; ผ่านแล้ว → 3 ขั้นตอน BR-ST-10), is_retired | **OQ-D5 = เก็บใน DB (คอนเฟิร์มแล้ว — Item #98)** — Requirements ส่งจาก `specialization_requirement` + `doc_url` เสริมลิงก์เอกสาร (`database-erd.md` §2.6) |

**S06 — History View (`/history`)** — FR-VIEW-06, AC-VIEW-06

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/history` | ประวัติการเปลี่ยนสถานะ: {timestamp, entityType, entityId, entityName, oldValue→newValue, runId, pageVersion} | Query: `?entity=designation|specialization&entityId=&from=&to=` · ลิงก์ลัดจาก S03/S05 → `?entityId=...` (OQ-UX-2=(ก)) · **OQ-D6 = Snapshot รายวัน (คอนเฟิร์มแล้ว — Item #98)** — แสดงตาม `snapshot` + `retention_days` |

### 3.2 กลุ่ม B — Admin & Ops Console (Admin + Operator)

**S07 — Run Log (`/ops/runs`)** — FR-MON-05, AC-MON-05 · **Viewer: 403**

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/ops/runs` | ประวัติการรัน: {runId, startedAt, finishedAt, result: success/failure/partial, pageVersion, durationMs, error, triggerType: scheduled/manual} | Query: `?result=&from=&to=&runId=` · FR-RPA-08/BR-RPA-10 |
| `GET /api/ops/runs/:runId` | รายละเอียดรอบเดียว (รวม Snapshot ที่สร้างในรอบนั้น) | สำหรับดีบัก (US-06) |

**S08 — Health (`/ops/health`)** — FR-MON-05 · **Viewer: 403**

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/ops/health` | {sessionStatus: valid/expired + lastCheckedAt, lastRun, dataFreshness, pendingAlerts[], lastGoodDataConfirmed} | FR-MON-02/03, FR-RPA-05 · J5 ขั้น 6 |
| `POST /api/ops/runs` | **Manual Run** (กดรันเอง) | **OQ-UX-1=(ก)** (Lead ตัดสิน) · สิทธิ์: Admin ✓ · **Operator ✓ (ค่าเริ่มต้น = เปิด — คอนเฟิร์มแล้ว Item #98; `operatorCanRun` สลับได้โดย Admin ใน S09)** · Viewer 403 · ตอบกลับ 202 (รับงาน) + runId · 409 ถ้ามีรอบกำลังรันอยู่ |

**Alerts (K05 Alert Banner — Header ทุกหน้า, Admin/Operator)** — FR-MON-01..04, OQ-UX-4=(ก)

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/alerts` | Alert ค้างที่ยังไม่ปิด: {alertId, type: session/failure/stale/validation, severity, createdAt, runId, runbookUrl} | **Display-only** (OQ-UX-10=(ข) — ไม่ออกแบบ Push Alert Center) · Viewer ไม่เรียก (PRD §3) |
| `POST /api/alerts/:alertId/ack` | ปิด/รับทราบ Alert | (ข้อเสนอ — ถ้าไม่ปิด Alert จะค้างบน Banner ตาม OQ-UX-4=(ก)) |

### 3.3 กลุ่ม B — เฉพาะ Admin

**S09 — RPA Settings (`/admin/settings`)** — US-07 · **Operator/Viewer: 403**

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/admin/settings` | {schedule: {frequency, ...}, alerts: {channels[]}, operatorCanRun: bool} | `?tab=schedule|alerts` (URL state) |
| `PUT /api/admin/settings` | บันทึกการตั้งค่า | **ความถี่ ค่าเริ่มต้น = รายสัปดาห์ (OQ-R5 คอนเฟิร์มแล้ว Item #98)** — ค่ากำหนดได้ (A-6) · ช่องทาง Alert = FR-MON-06 (ยืนยัน Phase 5) · `operatorCanRun` = สลับ OQ-UX-1 (**ค่าเริ่มต้น = เปิด, Item #98**) |

**S10 — User Management (`/admin/users`)** — US-08 · **Operator/Viewer: 403**

| Endpoint | คำอธิบาย | หมายเหตุ |
|---|---|---|
| `GET /api/admin/users` | รายการผู้ใช้: {userId, username, role, status} | Query: `?q=&role=&cursor=` |
| `POST /api/admin/users` | เพิ่มผู้ใช้ + กำหนดบทบาท | **ไม่มี Invite/สร้างรหัสในแอป** — ผู้ใช้ถูก Provision ผ่าน Entra ID (OQ-4 = SSO) · แอปจัดเฉพาะ **บทบาท** (Admin/Operator/Viewer) — การจับคู่บทบาท = §8 ข้อ 10 |
| `PATCH /api/admin/users/:userId` | แก้บทบาท / ปิดใช้งาน | **กันปิดบัญชี Admin สุดท้าย** (ข้อเสนอ UX — `user-journey-flow.md` J8) |

**S11 — Access Denied (`/403`)** — ไม่มี Endpoint (หน้า Client) — `?from=` บอกหน้าเดิมที่พยายามเข้า (ไม่เปิดเผยว่าในหน้านั้นมีอะไร — `sitemap.md` §4)

---

## 4. RBAC ฝั่ง Server (บังคับจริง — AC-VIEW-05, G-A2)

**กติกา:** ทุก Endpoint ตรวจบทบาท **ฝั่ง Server** — ซ่อนเมนูฝั่ง UI เป็นเพียง UX (ลดการสับสน) ไม่ใช่การควบคุมสิทธิ์ (FR-VIEW-05, BR-ACC-02)

| Endpoint กลุ่ม | Admin | Operator | Viewer | หลักฐาน |
|---|:---:|:---:|:---:|---|
| `/api/overview`, `/api/designations/*`, `/api/specializations/*`, `/api/history`, `/api/freshness` | ✓ | ✓ | ✓ | PRD §3 |
| `/api/ops/*` (Run Log, Health, Manual Run) | ✓ | ✓ (Manual Run = ถ้า `operatorCanRun` — **ค่าเริ่มต้นเปิด, Item #98**) | **403** | PRD §3, AC-MON-05 |
| `/api/alerts*` | ✓ | ✓ | **403** (ไม่รับ Alert) | PRD §3, FR-MON-02 |
| `/api/admin/settings`, `/api/admin/users` | ✓ | **403** | **403** | PRD §3, US-07/08 |

**พฤติกรรมเมื่อถูกปฏิเสธ:** Server ตอบ **403 จริง** (ไม่แค่ซ่อน) → Client นำไป S11 `/403?from=...` · ไม่ Logout/ไม่บล็อกทั้งระบบ (ผู้ใช้ยังใช้หน้าอื่นตามสิทธิ์ — `sitemap.md` §4, J9)

---

## 5. URL State / Deep-link (ตาม `sitemap.md` §3)

| หน้า | URL Query State | หมายเหตุ |
|---|---|---|
| S01 | `?next=` | **Open Redirect Guard** (§2.3) |
| S02 | `?pathway=&badge=` | ไฮไลต์จากลิงก์ |
| S03 | `?tab=score|requirements|history` | แท็บย่อยในหน้า |
| S04 | `?area=&status=&designation=&q=&retired=` | FR-VIEW-08 + Alias search |
| S05 | — | ข้อมูลคงที่ต่อรายการ |
| S06 | `?entity=&entityId=&from=&to=` | ลิงก์ลัดจาก S03/S05 (OQ-UX-2) |
| S07 | `?result=&from=&to=&runId=` | — |
| S08 | — | — |
| S09 | `?tab=schedule|alerts` | — |
| S10 | `?q=&role=&cursor=` | — |
| S11 | `?from=` | — |

**Deep-link ทุกหน้าต้องเข้าถึงได้ตรง** (ไม่บังคับทางเมนู — ผู้ใช้ Viewer มักได้รับลิงก์จากคนอื่น — BO-1/BO-5) · Server ตรวจสิทธิ์ทุก Deep-link (403 จริง)

---

## 6. Monitoring/Alert Endpoints (สรุป — FR-MON-05/06, FR-RPA-08)

| Endpoint | หน้าที่ | หลักฐาน |
|---|---|---|
| `GET /api/ops/runs` + `GET /api/ops/runs/:runId` | Run Log (FR-MON-05, FR-RPA-08) | AC-MON-05 |
| `GET /api/ops/health` | สถานะ Session/รอบล่าสุด/ความสด (FR-MON-02/03/05) | AC-MON-02/03/05 |
| `GET /api/alerts` + `POST /api/alerts/:alertId/ack` | Alert ค้าง (FR-MON-01..04) — Display-only | AC-MON-01..04, OQ-UX-10=(ข) |
| `GET /api/freshness` | ความสดข้อมูลทุกหน้า (FR-VIEW-07/BR-DATA-04) | AC-VIEW-07 |
| `PUT /api/admin/settings` (แท็บ Alerts) | ช่องทาง Alert (FR-MON-06 — Email/Teams ยืนยัน Phase 5) | AC-MON-06 |

---

## 7. การเขียนข้อมูลจาก RPA Worker (Internal API)

> RPA Worker เขียนข้อมูล+Run Metadata เข้าระบบ — ต้องแยกจาก Public API (ความลับ/สิทธิ์)

| Endpoint (Internal) | หน้าที่ | หลักฐาน |
|---|---|---|
| `POST /api/internal/runs` | บันทึก Run Metadata (เริ่ม/จบ, ผลลัพธ์, pageVersion, duration, error) | FR-RPA-08/BR-RPA-10 |
| `POST /api/internal/snapshot` | บันทึกข้อมูล Designation/Specialization + Snapshot เมื่อสถานะเปลี่ยน (Transactional per run — ไม่ทับข้อมูลดีล่าสุดเมื่อไม่ผ่าน Validation) | FR-DATA-01..06, BR-RPA-04/05 |
| `POST /api/internal/alerts` | สร้าง Alert (session/failure/stale/validation) | FR-MON-01..04 |

**ความปลอดภัย:** Internal API เข้าถึงได้เฉพาะจากเครื่อง RPA (Network ACL / Service Token — ระดับการยืนยันตาม OQ-C7/ทีม Security) · **ไม่เก็บ Credentials ใน DB** (FR-DATA-07/G-A4) · การเข้าถึง Secret/Audit = SEC-07/BR-ACC-04

---

## 8. Open Questions (พร้อมทางเลือก + ข้อดี/เสีย)

| # | ประเด็น | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ | สถานะ |
|---|---|---|---|---|---|
| 1 | ~~**OQ-4 / OQ-UX-3 — กลไก Auth**~~ | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **SSO Entra ID (OIDC)** — (ข) | ไม่มี Credentials ของผู้ใช้ใน DB (ตรง SEC-08 แบบตัวอักษร) · ลดขอบเขต (ไม่มี Reset/Invite เอง) · แต่ต้องนิยามการจับคู่บทบาท (§8 ข้อ 10) + IT จัดเตรียม App Registration | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — SSO Entra ID (OIDC)** |
| 2 | ~~**OQ-D4 — คะแนนรายหมวด**~~ (S03/K03) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เก็บรายหมวด** — (ก) | Endpoint ส่งกลับคะแนนรวม + รายหมวดเสมอ · U-D5 ยังต้องยืนยันแหล่งข้อมูลรายหมวดใน Dashboard จริง | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เก็บรายหมวด** |
| 3 | ~~**OQ-D5 — Requirements ใน DB หรือลิงก์**~~ (S05) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เก็บใน DB** — (ก) | `specialization_requirement` ถูกสร้าง/เขียนจริง · `doc_url` เสริมลิงก์เอกสารได้ | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เก็บใน DB** |
| 4 | ~~**OQ-D6 — Retention/ประวัติ**~~ (S06) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **Snapshot รายวัน** — (ก) | `snapshot` ถูกใช้จริง + `retention_days` ใน `setting` | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — Snapshot รายวัน** |
| 5 | ~~**OQ-R5 — ความถี่ Scrape ค่าเริ่มต้น**~~ (S09) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **รายสัปดาห์** — (ข) | `setting.scrape_frequency` ค่าเริ่มต้น = รายสัปดาห์ · เกณฑ์ Stale คำนวณจากความถี่ | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — รายสัปดาห์** |
| 6 | **FR-MON-06 — ช่องทาง Alert ภายนอก** | (ก) Display-only ในแอป (OQ-UX-10) · (ข) เพิ่ม Email/Teams สำหรับ Alert การทำงาน | (ก) ตรงการคอนเฟิร์มเจ้าของ · (ข) Operator รู้ทันทีแต่เพิ่มการดูแล | **เจ้าของ + IT** (ยืนยันใน Phase 5) | **เปิด** |
| 7 | ~~**OQ-UX-1 — ค่าเริ่มต้น `operatorCanRun`**~~ (S08/S09) | ✅ **ตอบแล้ว (2026-12-24 — Item #98):** **เปิด (Operator รันได้)** — (ก) | `operatorCanRun` ค่าเริ่มต้น = เปิด · PRD §3 "✓*" → ✓ · Admin สลับได้ใน S09 | **เจ้าของ (คอนเฟิร์มแล้ว)** | **ปิด — เปิด (ค่าเริ่มต้น)** |
| 8 | **OQ-UX-9 — Runbook ลิงก์ Wiki/SharePoint** (S08/K05) | (ก) ลิงก์ภายนอก (สมมติฐานทำงาน) · (ข) หน้าในแอป | (ก) คงที่เดียว · (ข) เข้าถึงได้แม้ Wiki ล่ม | **ทีมดูแล/IT** (ยืนยัน) | **เปิด — สมมติฐานทำงาน** |
| 9 | **รูปแบบ `:pathwayId`/`:specId`** (slug vs UUID) | (ก) Slug (อ่านง่าย/Deep-link สวย) · (ข) UUID (ไม่เปลี่ยนเมื่อชื่อเปลี่ยน) | (ก) ตรงกับชื่อ Pathway คงที่ · (ข) ปลอดภัยกว่าเมื่อชื่อเปลี่ยน (Alias — DR-04) | ทีม Implement (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement** |
| 10 | **การจับคู่ Entra ID → บทบาทแอป (Admin/Operator/Viewer)** (OQ ใหม่ — จาก OQ-4 = SSO) | (ก) Security Group/Claim ใน Entra ID (จัดสิทธิ์ที่ IdP — รวมศูนย์ที่ Entra) · (ข) ตาราง mapping ในแอป (`user.role` — คุมใน ez-mpcs) | (ก) รวมศูนย์ที่ Entra + Onboard ผ่านกลุ่ม · (ข) ยืดหยุ่น+ไม่ขึ้นกับ Entra แต่ต้องดูแลในแอป · **กระทบตาราง `user`/`role` + วิธีจัดสิทธิ์** | **ทีม Implement/IT** (ไม่กระทบขอบเขตธุรกิจ) | **เปิด — เลื่อนทีม Implement/IT** |

---

## 9. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ | กระทบ |
|---|---|---|---|
| U-UI-1 | ค่า `renewal_status` จริง (สเปคระบุเพียง "สถานะการต่ออายุ") | ยืนยันกับ Dashboard จริง | S02/S03, ERD (ค่าควบคุม) |
| U-UI-2 | เนื้อหาแท็บ "Requirements" ของ Designation (Data Model ไม่มีฟิลด์ระดับ Designation) | ยืนยัน Phase 5 | S03 (`?tab=requirements`) |
| U-UI-3 | Aggregate ระดับ Badge (3 Badge Cards) | คำนวณจาก Pathway (ข้อเสนอ UI) | S02 (`GET /api/overview`) |
| U-D1 | จำนวน/ชื่อ Specializations จริง (~27) | บัญชีจริง (Spike/IT) | S04/S05 |
| U-D5 | Capability Score แสดงรายหมวดใน Dashboard จริงไหม | บัญชีจริง | S03 (`/score`) |
| — | เป้าหมาย Performance (PERF-01) / Availability (SC-6) | กำหนดกับทีม Implement | ทั้ง API |
| — | กลไก Internal API Auth (Network ACL vs Service Token) | ทีม Security/IT (OQ-C7) | §7 |
| — | **เงื่อนไข App Registration/Permissions ใน Entra ID** (Client ID/Secret, Redirect URI, Scope) — องค์กรใช้ **Single Tenant** (คอนเฟิร์มแล้ว) | ทีม IT/Entra จัดเตรียม | §2.2, §2.3 |
| — | **การจับคู่ Entra ID → บทบาทแอป** (Security Group/Claim vs ตาราง mapping) | ทีม Implement/IT นิยาม (§8 ข้อ 10) | `user`/`role` (`database-erd.md` §4.1) |

---

## 10. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-24)

รีวิวกับไฟล์จริงแล้ว — **ผ่าน** · Endpoint ครบ S01–S11 + URL state/deep-link ตาม `sitemap.md` §3 · Open Redirect Guard · RBAC 403 ฝั่ง Server (AC-VIEW-05/G-A2) · Internal API สำหรับ RPA Worker · ไม่มี Source Code · ภาษาไทย · อ้างอิงครบ

**ProductLead รับ:**
- **แนวทาง Auth-agnostic ถูกต้อง** — คง §2.2 เป็นกลางจนเจ้าของตัดสินใจ OQ-4; การออกแบบ Endpoint ใช้ได้ทั้งสองทางเลือก
- รับชุด Endpoint (S01–S11 + `POST /api/ops/runs` + Alert/Freshness/Run Log) เป็นฐาน Blueprint
- รับ OQ Routing ใน §8 (เจ้าของ / Security-IT / ทีม Implement)

**OQ-4 (Auth) = แกนกลางการตัดสินใจเจ้าของ** — ส่งเจ้าของแล้ว (Needs-you): (ก) Username/Password ต้องตีความ SEC-08 ("ไม่เก็บ Credentials ใน DB" = เฉพาะ Partner Center credentials?) + เพิ่มขอบเขต Password Reset · (ข) SSO Entra ID ตรง SEC-08 ตามตัวอักษร + ลดขอบเขต (ข้อเสนอของ SolutionArchitect ถ้าองค์กรมี Entra ID)

**รับเข้า Blueprint:** ชุด Endpoint + กฎ RBAC = Phase 6 (QA — ทดสอบ AC-VIEW-05/G-A2) · กลไก Auth = รอการตัดสินใจเจ้าของก่อน Implement

> **อัปเดต (2026-12-24 — เจ้าของตอบแล้ว, Item #98):** **OQ-4 (Auth) = SSO Entra ID (OIDC)** ปิดแล้ว — S01 = OIDC redirect (ไม่ใช่ฟอร์ม) · ไม่มี Password Hash ใน DB · SEC-08 ตรงตามตัวอักษร · OQ-R5/D4/D5/D6/UX-1 ก็ปิดแล้ว (ดู §8 ข้อ 2/3/4/5/7) · **ยังเปิด:** OQ-C1/C2/C3 (เจ้าของ+IT) · การจับคู่ Entra ID → บทบาทแอป (ทีม Implement/IT — §8 ข้อ 10)

---

*จบเอกสาร API Specification · Phase 5 — Solution Architecture · ผู้จัดทำ: เข็น - ตุ่นคุง (SolutionArchitect) · 2026-12-24 · Item #96*