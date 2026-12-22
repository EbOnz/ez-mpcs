# Dashboard Structure Research — ez-mpcs (Partner Center Membership / Specializations)

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Web app ดึงข้อมูล Partner Center (Specialization) ผ่าน RPA → DB → แสดงให้ผู้มีส่วนได้ส่วนเสีย |
| **Phase** | Phase 1 — Research (Deliverable #2 ของ 3) |
| **ผู้จัดทำ** | หา - ช้างคุง (ProductResearcher) |
| **วันที่** | 2026-12-22 |
| **Item** | #74 · ProductLead: ลีด - หอยคุง |
| **เอกสารอ้างอิง** | `00-brief/project-brief.md`, `00-feasibility/feasibility-report.md`, `README.md` |
| **สถานะ** | ✅ **รีวิวผ่านโดย ProductLead (2026-12-22)** — ดู §6 "Lead Review Decisions" |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกข้อสรุปมีหลักฐานอ้างอิง [n] (§6) · สิ่งที่ระบุไม่ได้ → **Unknown / Requires Validation** · จุดที่ไม่ชัด → **Open Questions (OQ-Dn)** พร้อมทางเลือก + ข้อดี/ข้อเสีย
>
> **การแบ่งชั้นข้อมูลในเอกสารนี้:**
> - **Known** = มีเอกสารทางการ (Microsoft Learn / AADInternals) รองรับ
> - **Unknown / Requires Validation** = ต้องทดสอบกับ Dashboard จริงก่อน

---

## 1. Executive Summary

| ข้อสรุป | ชั้น | รายละเอียด |
|---|---|---|
| ข้อมูลที่ต้องการอยู่ 2 กลุ่ม: **Solutions Partner Designations** (6 pathways → 3 badges) และ **Specializations** (ผูกกับ Designation เป็นเงื่อนไขก่อน) | Known | [1][2] |
| เกณฑ์ได้ Designation: **Partner Capability Score ≥70/100** + ต้องได้คะแนนใน**ทุกหมวด/หมวดหลักร้อยละศูนย์** | Known | [2][3] |
| สถานะหลัก: **In progress → Qualified → Enrolled** (+ Renewal window 30 วัน) | Known | [1] |
| Specializations ต้องมี Designation ที่ตรงกันเป็น **prerequisite** ก่อนเสมอ | Known | [1][2] |
| Dashboard มี **Internal JSON API** (หลักฐาน AADInternals `MSPartner.ps1` เรียก `partner.microsoft.com/en-us/dashboard/account/v3/api/...` ด้วย Bearer Token) — **ไม่ทางการ เปลี่ยนได้เสมอ** | Known (การมีอยู่) / Unknown (Endpoint ของหน้า Specializations) | [4][5] |
| **Dashboard แสดงเฉพาะข้อมูลของ Partner Organization ของผู้ใช้ที่ Login** — ez-mpcs ดึงได้เฉพาะข้อมูลของบัญชีเจ้าของ (ผู้ถือ Partner Admin) ไม่สามารถดึงของ Partner อื่นได้ | Known (จากโครงสร้าง) | [1][4] → **OQ-D1** |
| โครงสร้าง DOM / JSON ของหน้า Membership จริง — ต้องทดสอบกับของจริง | Unknown / Requires Validation | §4 |

---

## 2. Known — โครงสร้างโปรแกรมจากเอกสารทางการ Microsoft

### 2.1 Solutions Partner Designations: 6 Pathways → 3 Badges [1]

Microsoft AI Cloud Partner Program มี **3 Designation Badges** ครอบคลุม **6 Designation Pathways**:

| Designation Pathway (ที่เห็นใน Partner Center) | Badge (ภายนอก) |
|---|---|
| Data & AI (Azure) | Solutions Partner for Cloud & AI Platforms |
| Digital & App Innovation (Azure) | Solutions Partner for Cloud & AI Platforms |
| Infrastructure (Azure) | Solutions Partner for Cloud & AI Platforms |
| Modern Work | Solutions Partner for AI Business Solutions |
| Business Applications | Solutions Partner for AI Business Solutions |
| Security | Solutions Partner for Security |

**หมายเหตุสำคัญ:** Microsoft ระบุว่า "You continue to see and work with the **six individual designations** in Partner Center" — Badge เป็นการรวมระดับภายนอก ส่วน Partner Center ยังแสดง 6 Designations เดิม [1] → **ez-mpcs ควรเก็บทั้ง 6 Pathways (ไม่เก็บแค่ 3 Badges)** เพราะข้อมูลใน Dashboard เป็นราย Pathway

### 2.2 เกณฑ์ผ่าน Designation (Partner Capability Score) [2][3]

- **Partner Capability Score** = คะแนนผสม (Performance + Skilling + Customer Success) จากข้อมูลที่เก็บใน Partner Center อยู่แล้ว
- ต้องได้ **≥70 จาก 100 คะแนน** และ**ทุก Metric ต้องมีคะแนนมากกว่า 0** (ทุกหมวด/หมวดหลักร้อยละศูนย์) [2][3]
- คะแนนคำนวณจากข้อมูลที่มีอยู่แล้วใน Partner Center (Performance, Skilling: Intermediate/Advanced Certifications, Customer Success: Usage Growth/Deployments) [3]
- มี **Qualification Eligibility Window** — ต้องมีเกณฑ์ครบในวันใดวันหนึ่งในหน้าต่างนั้น [2]

### 2.3 สถานะ (Statuses) ที่เห็นได้ใน Dashboard [1]

| สถานะ | ความหมาย (จากเอกสาร) |
|---|---|
| **In progress** | กำลังทำงานตามเกณฑ์ (ยัง Qualified ไม่) |
| **Qualified** | เกณฑ์ครบแล้ว — รอชำระเงินเพื่อ Enroll |
| **Enrolled** | ชำระเงินแล้ว — ได้ Benefits |
| **Renewal** | มี Anniversary/Renewal Date + **Open Renewal Window 30 วัน** — ถ้าไม่ต่อในหน้าต่างต้องเริ่มใหม่ |

**ข้อควรระวัง:** เอกสารระบุชัดว่า "Current qualification and renewal availability are different" — สถานะ "Not applicable" หรือปุ่ม Renewal ปิด **ไม่ได้แปลว่าคะแนนไม่ผ่าน**เสมอไป [1] → Data Model ของ ez-mpcs ต้องแยก **Qualification Status** ออกจาก **Renewal Status** (ดู **OQ-D2**)

### 2.4 Specializations: โครงสร้าง + เงื่อนไข [1][2][6]

**โครงสร้าง:**
- Specializations ผูกกับ Solution Area: **Azure** (Data & AI / Digital & App Innovation / Infrastructure), **Business Applications**, **Modern Work**, **Security** [1][6]
- **Designation เป็น Prerequisite** — จะ Enroll Specialization ต้อง Enroll Designation ที่ตรงกันก่อน [1][2]
- เพดาน Specializations ที่ได้รับ Benefits ต่อ Solution Area: **Azure = 5, Business Applications = 3, Modern Work = 3, Security = 3** [1]

**รายการ Specializations จากตาราง Map ทางการ (Introduction to the Solutions Partner Program) [1]:**

| Solution Area | Specializations (ตามตารางทางการ) | Designation ที่ต้องเป็นก่อน |
|---|---|---|
| **Azure** | AI and Machine Learning on Microsoft Azure | Data & AI **หรือ** Digital & App Innovation |
| | Analytics on Microsoft Azure | Data & AI |
| | App Modernization on Microsoft Azure | Data & AI **หรือ** Digital & App Innovation |
| | Build and Modernize AI Apps with Microsoft Azure | Data & AI **หรือ** Business Applications |
| | DevOps with GitHub on Microsoft Azure | Digital & App Innovation |
| | Hybrid Cloud Infrastructure with Microsoft Azure Stack HCI | Infrastructure **หรือ** Data & AI **หรือ** Digital & App Innovation |
| | Infra and Database Migration to Microsoft Azure | Data & AI **หรือ** Infrastructure |
| | Microsoft Azure VMware Solution | Infrastructure |
| | Microsoft Azure Virtual Desktop | Infrastructure |
| | Networking Services in Microsoft Azure | Infrastructure |
| | SAP on Microsoft Azure | Infrastructure |
| **Modern Work** | Adoption and Change Management *(retired)* | Modern Work |
| | Calling for Microsoft Teams | Modern Work |
| | Customer Solutions for Microsoft Teams | Modern Work |
| | Meetings and Meeting Rooms for Microsoft Teams | Modern Work |
| | Secure AI Productivity *(เดิม Teamwork Deployment)* | Modern Work, Security |
| | Modernize Endpoints | Modern Work |
| **Security** | Cloud Security | Security |
| | Identity and Access Management | Security |
| | Data Security *(เดิม Information Protection and Governance)* | Security |
| | Threat Protection | Security |
| **Business Applications** | Agentic Business Solutions | Business Applications **หรือ** Digital & App Innovation **หรือ** Modern Work |
| | Finance | Business Applications |
| | Sales | Business Applications |
| | Service | Business Applications |
| | Small and Midsize Business Management | Business Applications |
| | Supply Chain | Business Applications |

**รวม 26 รายการ (รวม 1 ที่ Retired)** — ตีความกับตัวเลข "~27" ใน Project Brief: ตัวเลขใน Brief น่าจะนับจากหน้า Dashboard จริง (ซึ่งอาจมีรายการใหม่/ชื่อที่ต่างจากเอกสาร) → **จำนวนและชื่อที่แน่นอนต้องยืนยันกับ Dashboard จริง (Unknown / Requires Validation — U-D1)**

**การเปลี่ยนชื่อ/ควบรวมที่พบในเอกสาร (ต้องระบุใน Data Model ว่าชื่อเก่า-ใหม่คือรายการเดียวกัน):**
- "AI and Machine Learning on Microsoft Azure" → **AI Platform on Microsoft Azure** (ชื่อใหม่ในหน้า Specializations Overview [6])
- "Analytics on Microsoft Azure" = ควบรวมจาก Analytics + Data Warehouse Migration + Business Intelligence [6]
- "Secure AI Productivity" เดิมชื่อ "Teamwork Deployment" [1]
- "Data Security" เดิมชื่อ "Information Protection and Governance" [1]

**ขั้นตอน Enroll Specialization [6]:**
1. มี Designation ที่ตรงกัน (Active)
2. ผ่าน **Qualification Requirements** (Performance + Skilling — ตัวอย่างเช่น AI Platform on Microsoft Azure: ACR ≥ $15,000 จาก Strategic Pillars ที่เข้าเกณฑ์ + ลูกค้าไม่ซ้ำ ≥3 ราย ใน 3 เดือนล่าสุด [7])
3. **Schedule Audit + ผ่าน Audit** (ตารางเวลาได้หลังผ่านเกณฑ์เท่านั้น) [6]

### 2.5 บทบาทที่ต้องใช้ (จากเอกสารทางการ) [1][3]

- **Microsoft AI Cloud Partner Program partner admin** — บทบาทที่เห็นหน้า Solutions Partner/Specializations และติดตามความคืบหน้าได้ [1][3]
- URL ที่เอกสารอ้างถึง: `https://partner.microsoft.com/dashboard/v2/membership/program/solutionspartner/solutionareas/overview` [1] และ `https://partner.microsoft.com/dashboard/v2/membership/workspace/overview` (จาก Feasibility Report — หน้า Membership)

### 2.6 API ทางการ — ยืนยันว่าไม่ครอบคลุม (จาก Feasibility Report)

- Core REST API `api.partnercenter.microsoft.com/v1` (~180 operations ใน `PartnerService.json` ของ Java SDK) + Insights API — **ไม่มี Endpoint ของ Designation/Specialization** [8]
- .NET SDK ถูก Archive ตั้งแต่ v3.4.0 (พ.ค. 2023) [8]
- → เป็นเหตุผลที่โครงการนี้เลือก RPA (การตัดสินใจของเจ้าของ 2026-12-22, Item #73)

---

## 3. Known — หลักฐาน Internal JSON API ของ Dashboard (AADInternals)

### 3.1 หลักฐานการมีอยู่

AADInternals (`MSPartner.ps1`, MIT License, ผู้พัฒนา Nestori Syynimaa) มีฟังก์ชันที่เรียก **Internal API ของ Partner Center Dashboard** โดยตรง [4][5]:

| ฟังก์ชัน | Endpoint ที่เรียก | หมายเหตุ |
|---|---|---|
| `Get-MSPartnerOrganizations` | `POST https://partner.microsoft.com/en-us/dashboard/account/v3/api/accounts/search` | Body: `{"aadTenantId":"...","isBasicAccount":true,"program":"Azure"}` + Header `Authorization: Bearer <AccessToken>` [4] |
| `Get-MSPartnerOffers` | (เดียวกัน — รายชื่อ Offers ของ Partner Org) | [4] |
| `Get-MSPartnerRoleMembers` | (รายชื่อบทบาทของ Partner Org) | [5] |
| `Invoke-MSPartnerAPI` (ทั่วไป) | `accountenrollments/v1/partnerorganizations`, `accountenrollments/v1/accounts` | [5] |

**Token ที่ใช้:** AADInternals ขอ Access Token สำหรับ Resource `fa3d9a0c-3fb0-42cc-9193-47c7ecd2edbd` ด้วย Client ID `d3590ed6-52b3-4102-aeff-aad2292ab01c` [4] — คือ Bearer Token ของผู้ใช้ที่ Login Entra ID สำเร็จแล้ว (ไม่ใช่ App-only Token)

**ข้อสังเกตสำคัญ:** `Get-MSPartnerOrganizations` ระบุว่า "Does not require permissions to MS Partner Center" [4] — แต่ฟังก์ชันอื่น (เช่น Role Members) ต้องมีสิทธิ์ใน Partner Center → **การมี Endpoint ไม่การการันตีว่าทุก Endpoint ใช้ได้ด้วย Token เดียวกัน** — ต้องทดสอบกับของจริง

### 3.2 ข้อจำกัด (ต้องระบุในเอกสารสเปค)

1. **ไม่ทางการ (Unofficial)** — Microsoft ไม่ได้รับรอง Endpoint เหล่านี้; เปลี่ยนชื่อ/ปิด/เปลี่ยนรูปแบบได้เสมอ [4][5]
2. **AADInternals เป็นเครื่องมือด้าน Security Research** — ถูกจัดอยู่ใน MITRE ATT&CK Software S0677 [9] — การอ้างเป็น "หลักฐานการมีอยู่ของ API" ทำได้ แต่ **ไม่แนะนำให้นำโมดูลมาใช้ตรง ๆ ใน Production** (มีความเสี่ยงด้านความปลอดภัย/นโยบายองค์กร) — ใช้เป็นหลักฐานว่า "Dashboard เรียก JSON API ในตัว" ก็พอ
3. **ไม่พบบันทึกว่า AADInternals เรียก Endpoint ของหน้า Specializations/Designation** — ที่พบคือ `accounts/search`, `accountenrollments/*` เท่านั้น → **Endpoint ของข้อมูล Specializations ยังเป็น Unknown / Requires Validation (U-D2)** — ต้องเปิด DevTools ตอนเข้าหน้าจริงเพื่อหา
4. **เอกสาร AADInternals ปี 2021** [4][5] — Endpoint เก่าอาจเปลี่ยนไปแล้ว (เวอร์ชัน AADInternals ล่าสุด 0.9.8, Copyright 2018–2025 [10])

### 3.3 ผลต่อการออกแบบ (2 ทางเลือก — ดู OQ-D3)

| ทางเลือก | คำอธิบาย | ข้อดี | ข้อเสีย |
|---|---|---|---|
| **(ก) Scrape DOM** | Playwright เปิดหน้าจริง → อ่านตาราง/ Element | มั่นคงกว่าในเชิงเครื่องมือ (เห็นสิ่งที่คนเห็น); ไม่พึ่ง Endpoint ที่อาจเปลี่ยนเงียบ ๆ | ช้ากว่า; เปราะต่อ Class/Selector ที่เปลี่ยน |
| **(ข) เรียก Internal JSON API ในตัว Browser** | ใช้ Session Cookie/Token เดียวกับที่ Browser ใช้ → `fetch()` ในหน้า | เร็ว + เบา + ได้ข้อมูลครบ (บางที DOM แสดงไม่ครบ) | พึ่ง Endpoint ไม่ทางการมากกว่า; ถ้า Microsoft เพิ่ม Token Binding/Checksum จะพังทันที |
| **(ค) ผสม (แนะนำสำหรับเริ่ม)** | Scrape DOM เป็นหลัก + บันทึก Response JSON ที่ Browser ดักได้ (Network Interception) เป็นข้อมูลสำรอง | ได้ทั้งความมั่นคงและข้อมูลดิบ | ต้องเขียนมากกว่า |

---

## 4. Unknown / Requires Validation — ต้องทดสอบกับ Dashboard จริง

| # | ประเด็น | วิธีตรวจสอบ |
|---|---|---|
| U-D1 | จำนวน/ชื่อ Specializations ที่แสดงใน Dashboard จริง (เทียบ "~27" ใน Brief กับ 26 ในเอกสาร) + มีรายการใหม่/ชื่อเปลี่ยนหรือไม่ | Login ด้วยบัญชี Partner Admin จริง → นับรายการในหน้า Membership → Specializations |
| U-D2 | Endpoint JSON ที่หน้า Solutions Partner / Specializations เรียกใช้ (Path, Method, Request/Response shape, Pagination) | เปิด DevTools → Network → กรอง `v3/api` / `membership` → บันทึก |
| U-D3 | โครงสร้าง DOM ของหน้า (ตาราง? การ์ด? สถานะแสดงที่ไหน, Capability Score แสดงตรงไหน) | Inspect Element + บันทึก HTML |
| U-D4 | ข้อมูลที่แสดงต่อ Specialization มีอะไรครบ: สถานะ (In progress/Qualified/Enrolled), คะแนน, Requirements, วันที่, Audit status หรือแค่ชื่อ+สถานะ | เทียบกับเอกสาร + บัญชีจริง |
| U-D5 | Capability Score แสดงใน Dashboard แบบไร (ตัวเลข/แถบ/แยกหมวด) + ความถี่อัปเดต | บัญชีจริง |
| U-D6 | Dashboard แสดงข้อมูลของ Partner อื่นได้หรือไม่ (เช่น Partner Portfolio / Indirect Resellers) — ถ้าได้ ขอบเขตโครงการเปลี่ยน | ทดสอบบทบาท/หน้า |
| U-D7 | Rate Limit / Bot Detection บนหน้าเหล่านี้ | Spike (ดู `rpa-tooling-research.md` S4) |
| U-D8 | ภาษาของ Dashboard (en-us vs หน้าอื่น) — Scrape ต้องใช้ Locale ไหน | เทียบ 2 Locale |

---

## 5. Open Questions (OQ-D) — รอเจ้าของ/ProductLead ตัดสิน

| # | คำถาม | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ |
|---|---|---|---|---|
| **OQ-D1** | **ขอบเขตข้อมูล: ดึงของใคร?** Dashboard แสดงได้เฉพาะ Partner Org ของบัญชีที่ Login — ez-mpcs จึงดึงได้เฉพาะข้อมูลของ **บัญชีเจ้าของโครงการ** เท่านั้น ไม่ใช่ข้อมูล Partner ทั่วไป | (ก) ยอมรับขอบเขต: "ข้อมูลขององค์กรเรา" (แนะนำ — ตรงความจำเป็นจริง) · (ข) ถ้าอยากได้ข้อมูล Partner อื่น → ต้องให้แต่ละ Partner ให้สิทธิ์/ใช้บัญชีตัวเอง → ขอบเขตเปลี่ยนใหญ่ | (ก) ทำได้จริงใน 1 บัญชี · (ข) เปลี่ยนโครงการเป็น Multi-tenant + ต้องมีบัญชีของหลาย Partner | **เจ้าของ (สำคัญมาก)** |
| **OQ-D2** | Data Model จะแยก **Qualification Status** ออกจาก **Renewal Status** หรือไม่ (เอกสารยืนยันว่า 2 อย่างนี้ต่างกัน) | (ก) แยก 2 ฟิลด์ (แนะนำ — ตรงเอกสาร [1]) · (ข) รวมเป็น Status เดียว | (ก) ถูกต้องตามจริง แต่ต้องเข้าใจ 2 มิติ · (ข) ง่ายแต่อาจทำให้เข้าใจผิด | ProductLead (หลังเห็นของจริง) |
| **OQ-D3** | Scrape DOM หรือเรียก Internal JSON API (หรือผสม) | (ก) ผสม (แนะนำ §3.3) · (ข) DOM อย่างเดียว · (ค) API อย่างเดียว | ดูตาราง §3.3 | ProductLead (หลัง Spike S2) |
| **OQ-D4** | จะเก็บ **Capability Score แบบรายหมวด** (Performance/Skilling/Customer Success + Subcategories) หรือแค่คะแนนรวม | (ก) รายหมวด (แนะนำ — เอกสารระบุว่าต้องมีคะแนนทุกหมวด >0 [2][3] — ข้อมูลนี้ตอบ "ทำไมยังไม่ Qualified") · (ข) แค่รวม | (ก) มีคุณค่าต่อการตัดสินใจของ Stakeholder แต่ต้องยืนยันว่า Dashboard แสดงรายหมวด (U-D5) | เจ้าของ |
| **OQ-D5** | จะเก็บ **Requirements/เงื่อนไข** ของแต่ละ Specialization (เช่น ACR $15,000, ลูกค้า 3 ราย) ไว้ใน DB หรือแสดงเป็นข้อมูลอ้างอิงจากเอกสารทางการเท่านั้น | (ก) เก็บใน DB (Stakeholder ดูได้โดยไม่ต้องเปิด Learn) · (ข) ลิงก์ไปเอกสาร Learn | (ก) ครบกว่า แต่เงื่อนไขเปลี่ยนตามปี — ต้องมีกระบวนการอัปเดต · (ข) เสมอแต่ Stakeholder ต้องออกไปนอกแอป | เจ้าของ |
| **OQ-D6** | Retention/ประวัติ: เก็บ Snapshot รายวัน (เห็นแนวโน้มคะแนน) หรือแค่สถานะปัจจุบัน | (ก) Snapshot (แนะนำ — คะแนนเปลี่ยนตามไตรมาส/ปี) · (ข) ปัจจุบันเท่านั้น | (ก) มีคุณค่าการวิเคราะห์ แต่เพิ่ม Storage | เจ้าของ |

---

## 6. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-22)

รีวิวกับไฟล์จริงแล้ว (213 บรรทัด — ตรวจตาราง 6 Pathways→3 Badges, ตาราง Specializations 26 รายการ, หลักฐาน AADInternals, Known/Unknown separation, OQ, References ครบ) — **ผ่าน**

| OQ | คำตัดสิน | เหตุผล |
|---|---|---|
| **OQ-D1** (ขอบเขตข้อมูล: ดึงของใคร) | **ส่งเจ้าของ (สำคัญมาก — Escalate)** | กระทบขอบเขตโครงการโดยตรง — คำแนะนำ (ก) "ข้อมูลขององค์กรเรา" สอดคล้องคอนเซ็ปต์เจ้าของเดิม ("stakeholders ดูได้โดยไม่ต้องมีสิทธิเอง") แต่ **ห้ามตัดสินใจแทนเจ้าของ** |
| **OQ-D2** (แยก Qualification vs Renewal Status) | **ตัดสินใจ: (ก) แยก 2 ฟิลด์** | หลักฐานเอกสาร [1] ระบุชัด "Current qualification and renewal availability are different" — แยกถูกต้องตามจริง; เป็นประเด็น Data Model ไม่ใช่ขอบเขตธุรกิจ |
| **OQ-D3** (DOM vs Internal API) | **เลื่อนไปหลัง Spike S2** (เดียวกับ OQ-R6) | ต้องเห็น Endpoint จริงก่อน — สมมติฐานเริ่ม: ผสม (DOM + Network Interception) |
| **OQ-D4** (เก็บคะแนนรายหมวด) | **ส่งเจ้าของ** (Escalate) | กระทบคุณค่าข้อมูลต่อ Stakeholder — คำแนะนำ (ก) รายหมวด มีเหตุผลดี (ตอบ "ทำไมยังไม่ Qualified") แต่เป็นประเด็นขอบเขตข้อมูล |
| **OQ-D5** (เก็บ Requirements ใน DB) | **ส่งเจ้าของ** (Escalate) | กระทบขอบเขตข้อมูล + กระบวนการอัปเดต |
| **OQ-D6** (Retention/Snapshot) | **ส่งเจ้าของ** (Escalate) | กระทบ Storage + คุณค่าการวิเคราะห์ |

**ข้อค้นพบสำคัญที่รับเข้า Blueprint:**
1. **เก็บทั้ง 6 Pathways** (ไม่เก็บแค่ 3 Badges) — §2.1 — สอดคล้องที่ Dashboard แสดงราย Pathway
2. **ชื่อเก่า-ใหม่ต้อง Mapping** (§2.4 — เช่น "AI and Machine Learning" → "AI Platform on Microsoft Azure") — Data Model ต้องมี Alias
3. **U-D1–U-D8 (20 ข้อ)** = เงื่อนไข Spike ก่อน Implement — especially U-D2 (Endpoint จริง)

---

## 7. แหล่งอ้างอิง (References)

[1] Microsoft Learn — Introduction to the Solutions Partner Program (6 pathways → 3 badges, Specializations map table, statuses, renewal window, specialization benefit caps, partner admin role, dashboard URL): https://learn.microsoft.com/en-us/partner-center/membership/introduction-to-pcs
[2] Microsoft Learn — Solutions Partner FAQs (Capability Score ≥70/100, contribution indicator retired, designation เป็น prerequisite ของ Specialization): https://learn.microsoft.com/en-us/partner-center/membership/solutions-partner-faq
[3] Microsoft Learn — Solutions Partner Program Partner Capability Score (เกณฑ์: ≥70 คะแนน + ทุก Metric >0 + Qualification Eligibility Window): https://learn.microsoft.com/en-us/partner-center/membership/partner-capability-score
[4] AADInternals — MSPartner.ps1 (Get-MSPartnerOrganizations เรียก `partner.microsoft.com/en-us/dashboard/account/v3/api/accounts/search` ด้วย Bearer Token; Resource `fa3d9a0c-...`, Client ID `d3590ed6-...`): https://github.com/Gerenios/AADInternals/blob/master/MSPartner.ps1
[5] AADInternals — Microsoft partners: The Good, The Bad, or The Ugly? (2021-12-11 — การวิเคราะห์ Internal Partner API): https://aadinternals.com/post/partners
[6] Microsoft Learn — Specializations Overview (รายการ Specializations ตาม Solution Area, เงื่อนไข Enroll + Audit): https://learn.microsoft.com/en-us/partner-center/membership/specializations
[7] Microsoft Learn — Apply for specializations (ตัวอย่างเงื่อนไข: AI Platform on Microsoft Azure — ACR $15,000 + 3 ลูกค้าไม่ซ้ำ; Analytics on Microsoft Azure): https://learn.microsoft.com/en-us/partner-center/membership/specializations-apply
[8] Feasibility Report (`00-feasibility/feasibility-report.md`, Item #73) — API ทางการ (~180 ops ใน `PartnerService.json`) ไม่ครอบคลุม; .NET SDK Archive ตั้งแต่ v3.4.0; Java SDK: https://github.com/microsoft/Partner-Center-Java
[9] MITRE ATT&CK — AADInternals (Software S0677): https://attack.mitre.org/software/S0677/
[10] AADInternals — PSD1 Manifest (เวอร์ชัน 0.9.8, MIT License, Copyright 2018–2025): https://github.com/Gerenios/AADInternals/blob/master/AADInternals.psd1
[11] Microsoft Learn — Solution Partner Designation qualification criteria (รายละเอียด Metric ต่อ Solution Area): https://learn.microsoft.com/en-us/partner-center/insights/solution-partner-designation-qualification-criteria
[12] Microsoft Learn — Solutions Partner for Data & AI, Infrastructure, and Digital & App Innovation (5 Metrics: Performance, Skilling Intermediate/Advanced, Customer Success Usage Growth/Deployments): https://learn.microsoft.com/en-us/partner-center/membership/solutions-partner-azure

---

*จบเอกสาร — 2 ของ 3 · เอกสารคู่กัน: `01-research/rpa-tooling-research.md`, `01-research/credential-management-research.md`*