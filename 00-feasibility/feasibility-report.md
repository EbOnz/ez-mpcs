# ez-mpcs — รายงานวิจัยความเป็นไปได้ (Feasibility Study)

> **สถานะ:** เสร็จสมบูรณ์ — รอเจ้าของตัดสินใจทิศทาง (API / RPA / Hybrid)
> **วันที่วิจัย:** 2026-12-22 · **ผู้วิจัย:** ลีด - หอยคุง (Lead)
> **Item:** #73 · **แหล่งข้อมูล:** เอกสารทางการ Microsoft Learn, Java/.NET SDK registry, AADInternals

---

## 1. วัตถุประสงค์

วิจัยความเป็นไปได้ของ **ez-mpcs**: Web app ที่ดึงข้อมูล **Microsoft Partner Center หัวข้อ Specialization** (ผ่าน API หรือ RPA) → พักลง DB → ผู้มีส่วนได้ส่วนเสียดูรายละเอียดได้ **โดยไม่ต้องมีสิทธิ Partner Center ของตัวเอง**

คำถามหลัก: **ข้อมูล Specialization/Designation เข้าถึงได้ทาง API ทางการหรือไม่? ถ้าไม่ ต้องใช้ RPA หรือทางอื่น?**

---

## 2. สรุปผล (Executive Summary)

| คำถาม | คำตอบ |
|---|---|
| มี Partner Center API ทางการไหม? | **มี** — REST API ที่ `https://api.partnercenter.microsoft.com/v1` + Insights Analytics API |
| API ทางการครอบคลุมข้อมูล Specialization/Designation ไหม? | **ไม่ครอบคลุม** — ตรวจแล้วทั้ง 2 API Surface ไม่มี endpoint ของ Solutions Partner designations / specializations |
| ข้อมูลอยู่จริงที่ไหน? | **Partner Center Dashboard → Membership → Specializations** ((role: Microsoft AI Cloud Partner Program partner admin เท่านั้น) |
| มีทางอื่นไหม? | **มี** — Dashboard มี JSON API ภายใน (ไม่ทางการ) ที่พิสูจน์แล้วว่าเรียกได้ (ตัวอย่างจากโปรเจกต์ AADInternals) |
| คำแนะนำ | **Spike ทดสอบจริงก่อน** (ข้อ 6) แล้วตัดสินใจ **Hybrid: API ทางการสำหรับโปรไฟล์ + RPA/Internal-API สำหรับ Specialization** หรือ **RPA ล้วน** ตามความยอมรับความเสี่ยงของเจ้าของ |

**ข้อสรุปสำคัญ:** การสร้าง ez-mpcs **ทำได้** แต่**ไม่ใช่ทาง API ทางการเพียงอย่างเดียว** — ต้องรับความเสี่ยงเรื่อง RPA/ไม่ทางการ หรือรอ Microsoft เปิด API (ไม่มีกำหนด)

---

## 3. สิ่งที่พบ — API ทางการ

### 3.1 Core REST API (`api.partnercenter.microsoft.com/v1`)

- **Auth:** Microsoft Entra ID (OAuth) — ต้องมี **App ID + Key** จาก Partner Center → Settings → Partner settings → **App management** (หรือ App+User พร้อม MFA)
- **Scenarios ที่ประกาศใช้:** Analytics, Audit operations, Accounts & profiles, Insights, Utilities, CSP (ลูกค้า/คำสั่งซื้อ/Subscription/Support/Billing), Agreements, Invoices, Relationships, Device deployments
- **ผลการตรวจ Endpoint ครบทุกตัว:** ดูจาก **Java SDK `PartnerService.json` (v1.15.4)** — registry รวม ~180 operations — **ไม่มี** `designations`, `specializations`, `competencies` ใดๆ
  - ที่ใกล้ที่สุด:
    - `GET /v1/profiles/mpn?mpnId={mpn-id}` — MPN Profile (ข้อมูลพื้นฐานพาร์ทเนอร์: ID, ชื่อบริษัท ฯลฯ)
    - `GET /v1/enrolledprograms/{programType}` — **มีใน registry แต่ไม่มี SDK wrapper, ไม่มีเอกสาร** — น่าจะเป็นของเก่า ต้องทดสอบจริงถึงจะรู้ว่าจะได้ข้อมูลอะไร
- **.NET SDK:** ** Archived แล้วตั้งแต่ v3.4.0 (พ.ค. 2023)** — ตรวจโมเดลแล้วไม่มีคลาส `Designation`/`Specialization` ยืนยันว่าทาง .NET ก็ไม่ครอบคลุม

### 3.2 Insights Analytics API (`api.partnercenter.microsoft.com/insights/v1/mpn/`)

- เป็นระบบ **Dataset + Scheduled Report** (ดึงรายงาน Analytics แบบตั้งเวลาได้)
- ตรวจ **Data Definitions ครบทุกหน้า** แล้ว: มีรายงาน Usage/Revenue/Training/Propensity ต่างๆ — **ไม่มี Dataset ของ Designation/Specialization ของพาร์ทเนอร์เอง**
- ยกเว้นเดียวที่เกี่ยวกับ: **"Reseller Solutions Partner report"** — แต่เป็นของ **Distributor เท่านั้น** (ดูคะแนน Capability ของ Reseller ในเครือข่ายตัวเอง ไม่ใช่ของพาร์ทเนอร์เอง)

### 3.3 บทสรุปทาง API

> **API ทางการให้แค่ "โปรไฟล์พาร์ทเนอร์" (MPN Profile) — ไม่ให้สถานะ Designation/Specialization**
> ข้อมูลที่ ez-mpcs ต้องการ (สถานะ, คะแนน, ความคืบหน้า, ความครบถ้วนของ Requirements) **ไม่มีทางออกมาทาง API ทางการ ณ ปัจจุบัน**

---

## 4. สิ่งที่พบ — ข้อมูลอยู่จริงที่ไหน + ทางเลือกไม่ทางการ

### 4.1 ที่เก็บข้อมูลจริง: Partner Center Dashboard

- หน้า **Membership → Specializations / Solutions Partner**: `https://partner.microsoft.com/dashboard/v2/membership/workspace/overview`
- สิทธิ์เข้า: ต้องเป็น **Microsoft AI Cloud Partner Program partner admin** ขององค์กร
- โครงสร้างข้อมูล (จากเอกสารทางการ):
  - **6 Solutions Partner Designations** (ต่อ Solution Area): Data & AI (Azure), Digital & App Innovation (Azure), Infrastructure (Azure), Business Applications, Modern Work, Security
  - สถานะต่อ Designation: **In progress / Qualified / Enrolled** + **Partner Capability Score** (ต้อง ≥70/100, ทุก Metric ต้อง >0) + วันครบรอบ (Anniversary) + หน้าต่างต่ออายุ
  - **~27 Specializations** ผูกกับ Designation (ตารางเต็มในเอกสาร `introduction-to-pcs`) เช่น Calling for Microsoft Teams, Cloud Security, Finance, SAP on Azure ฯลฯ
  - FY27 เพิ่ม: **Frontier Partner specialization**, **Agentic Business Solutions specialization**
  - Requirements ของ Specialization: Certifications, Customer References, Audit (บางตัว)

### 4.2 Dashboard มี JSON API ภายใน (พิสูจน์แล้ว)

- โปรเจกต์เปิด **AADInternals (Gerenios/AADInternals — MSPartner.ps1)** เรียก `https://partner.microsoft.com/en-us/dashboard/account/v3/api/...` ด้วย **User Bearer Token** ได้ผล
- → พิสูจน์ว่า Dashboard มี API ภายในที่คืน JSON จริง (ไม่ใช่แค่ HTML) — แต่ **ไม่ทางการ ไม่มีเอกสาร เปลี่ยนได้ตลอด และต้องผ่าน User Login + MFA**

### 4.3 ทางเลือกทั้งหมด

| ทาง | รายละเอียด | ข้อดี | ข้อเสีย |
|---|---|---|---|
| **A. API ทางการอย่างเดียว** | ใช้ Core API + Insights API | ทางการ มั่นคง | **ไม่ได้ข้อมูล Specialization** — ทำไม่ได้จริง |
| **B. RPA (Browser Automation)** | Playwright/Selenium login เข้า Dashboard แล้วอ่านหน้า Membership | ครอบคลุมข้อมูลทั้งหมด | เปราะบาง (UI เปลี่ยน = พัง), ต้องจัดการ Credentials + MFA, ความเสี่ยงเรื่องข้อตกลงการใช้งาน |
| **C. Internal Dashboard API** | Reverse-engineer endpoint ภายในของ Dashboard แล้วเรียกตรง | ได้ JSON สะอาดกว่า RPA, เบากว่า | ไม่ทางการ — พังเมื่อ Microsoft เปลี่ยน, ต้องมี User Token (MFA), เหมือน B เรื่องข้อตกลง |
| **D. Hybrid (แนะนำ)** | API ทางการสำหรับโปรไฟล์/ข้อมูลพื้นฐาน + B หรือ C สำหรับ Specialization | ได้ข้อมูลครบที่สุด, แยกความเสี่ยง | ต้องดูแล 2 ระบบ |

> **หมายเหตุข้อตกลงการใช้งาน:** การ Automate Dashboard ด้วยบัญชีขององค์กรตัวเองเพื่ออ่านข้อมูลขององค์กรตัวเอง โดยทั่วไปยอมรับในทางปฏิบัติ แต่ **ควรเช็ค Microsoft Partner Agreement / ถาม TPAM** ก่อนตัดสินใจ — นี่คือคำถามที่เจ้าของควรตอบร่วมกับการเลือกทาง

---

## 5. ความเสี่ยงหลัก

1. **Microsoft เปลี่ยน UI/API ภายใน** → RPA/Internal API พัง ต้องดูแลต่อเนื่อง (มี Monitoring + Alert จาก Day 1)
2. **MFA/Credentials** → ต้องมีบัญชีเฉพาะ (Service Account) ที่ Role = Partner Admin + กลไกจัดการ MFA/Token ที่ปลอดภัย
3. **ไม่มี SLA** → ข้อมูลอาจช้า/ขาด ถ้าทางไม่ทางการพัง — ต้องมี Fallback (แจ้งเตือนให้คนเข้าไปดูเอง)
4. **ขอบเขตข้อมูล** → ถ้า Microsoft เปิด API ทางการในอนาคต (มีความเป็นไปได้ เพราะ Demand มี) ระบบต้องเปลี่ยนทางได้ — ออกแบบ Adapter Layer ตั้งแต่ต้น

---

## 6. แผน Spike ที่แนะนำ (ก่อนตัดสินใจใหญ่)

1. **เจ้าของสร้าง Entra App** (Partner Center → Partner settings → App management) ได้ไหม? → ถ้าได้ ให้ App ID/Key
2. **ทดสอบ API ทางการจริง:** `GET /v1/profiles/mpn` + `GET /v1/enrolledprograms/{programType}` (ลองทุก programType) — ดูว่า `enrolledprograms` ได้ข้อมูล Designation ไหม (เป็นคำถามสุดท้ายที่ยังไม่ปิด)
3. **ถ้าไม่พอ:** Login Dashboard ด้วยบัญชี Partner Admin → เปิด DevTools → เข้าหน้า Membership → Specializations → ดู Network Calls → ระบุ Internal Endpoint + โครงสร้าง JSON
4. **ประเมินผล:** ข้อมูลพอใช้ไหม? เปลี่ยนบ่อยแค่ไหน? → เลือก B/C/D
5. **ตัดสินใจ** แล้วเริ่ม Blueprint เต็ม (โครงสร้างแบบ ez-hotseat ได้เลย)

---

## 7. คำถามที่รอสั่งเจ้าของ (Open Questions)

| # | คำถาม | ทำไมสำคัญ |
|---|---|---|
| OQ-1 | **ต้องการข้อมูลอะไรแน่นอน?** (สถานะ Designation + คะแนน + วันครบรอบ? สถานะ Specialization + ความคืบหน้า Requirements? Customer References? Audit?) | กำหนดขอบเขต Data Model + ทางเลือก B/C |
| OQ-2 | **มีสิทธิ์ Partner Center ไหม?** ใครเป็น Partner Admin? มีทางสร้าง **บัญชีเฉพาะสำหรับระบบ** ได้ไหม? มีทางเข้า **App management** สร้าง Entra App ไหม? | เป็น Prerequisite ของทุกทาง (A/C/D ต้องใช้ App+Secret) |
| OQ-3 | **ข้อมูลต้องสดแค่ไหน?** (Sync รายวัน/รายสัปดาห์ หรือดูตามต้องการ?) | ออกแบบ Scheduler + ขนาด RPA |
| OQ-4 | **ผู้ใช้งานคือใคร + Login ยังไง?** (แบบ ez-hotseat: ผู้ใช้ภายใน + Role?) | ออกแบบ AuthN/AuthZ ของ ez-mpcs เอง |
| OQ-5 | **Deploy ที่ไหน?** (On-prem แบบ ez-hotseat หรือ Cloud?) | โครงสร้าง Deploy + ที่เก็บ Credentials |
| OQ-6 | **ยอมรับความเสี่ยงทางไม่ทางการ (RPA/Internal API) ได้ไหม?** หรืออยากให้ถาม TPAM/Microsoft เรื่อง API ทางการก่อน? | เป็นหัวใจของทาง B/C/D |

---

## 8. แหล่งอ้างอิง

- Partner Center API scenarios: `learn.microsoft.com/en-us/partner-center/developer/scenarios`
- Partner Center REST URLs: `learn.microsoft.com/en-us/partner-center/developer/partner-center-rest-urls`
- Java SDK endpoint registry: `github.com/microsoft/Partner-Center-Java` → `src/main/resources/PartnerService.json` (v1.15.4)
- .NET SDK ( Archived): `github.com/microsoft/partner-center-sdk-for-dotNET` + `learn.microsoft.com/en-us/partner-center/developer/dotnet-release-notes`
- Insights API + Data Definitions: `learn.microsoft.com/en-us/partner-center/insights/insights-programmatic-analytics-available-api` + `insights-data-definitions`
- Solutions Partner Program: `learn.microsoft.com/en-us/partner-center/membership/introduction-to-pcs`
- Specializations: `learn.microsoft.com/en-us/partner-center/membership/specializations` + `specializations-apply`
- Partner Capability Score: `learn.microsoft.com/en-us/partner-center/membership/partner-capability-score`
- Dashboard internal API proof: `github.com/Gerenios/AADInternals` → `MSPartner.ps1`

---

*รายงานนี้เป็นการวิจัยจากเอกสาร + SDK Registry เท่านั้น — ยังไม่ได้ทดสอบกับข้อมูลจริง (ต้องมี Credentials จากเจ้าของ ตามข้อ 6)*