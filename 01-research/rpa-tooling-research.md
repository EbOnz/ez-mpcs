# RPA Tooling Research — ez-mpcs (Microsoft Partner Center Specialization Scraping)

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Web app ดึงข้อมูล Partner Center (Specialization) ผ่าน RPA → DB → แสดงให้ผู้มีส่วนได้ส่วนเสีย |
| **Phase** | Phase 1 — Research (Deliverable #1 ของ 3) |
| **ผู้จัดทำ** | หา - ช้างคุง (ProductResearcher) |
| **วันที่** | 2026-12-22 |
| **Item** | #74 · ProductLead: ลีด - หอยคุง |
| **เอกสารอ้างอิง** | `00-brief/project-brief.md`, `00-feasibility/feasibility-report.md`, `README.md` |
| **สถานะ** | ✅ **รีวิวผ่านโดย ProductLead (2026-12-22)** — ดู §10 "Lead Review Decisions" |

> **กติกาเอกสารนี้:** ภาษาไทยเป็นหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกข้อสรุปมีหลักฐานอ้างอิง [n] (§7) · สิ่งที่ระบุไม่ได้ → **Unknown / Requires Validation** · จุดที่ไม่ชัด → **Open Questions (OQ-Rn)** พร้อมทางเลือก + ข้อดี/ข้อเสีย — ห้ามตัดสินใจแทนเจ้าของในประเด็นที่กระทบขอบเขตธุรกิจ

---

## 1. Executive Summary

| ข้อสรุป | รายละเอียด |
|---|---|
| **คำแนะนำหลัก** | **Playwright** (TypeScript/Node หรือ Python) สำหรับตัว Scrape ตัวจริง — เหตุผล: auto-waiting ลดความเปราะจากการโหลดหน้า [1], `storageState`/persistent context สำหรับจัดการ Login/MFA ครั้งเดียวแล้วใช้ซ้ำ [4][5], headless ในตัว, ฟรี (Apache-2.0) [12], trace viewer ช่วยดีบักเมื่อ UI เปลี่ยน |
| **ทางเลือกที่ 1** | **Selenium** — เหมาะถ้าทีมมีทักษะ Python/Java อยู่แล้วและอยากได้ Community ใหญ่สุด/เอกสารเยอะสุด [1][2]; แต่ต้องเขียน Wait เอง → เปราะกว่ากับหน้า Dashboard ที่โหลดแบบ JavaScript หนัก |
| **ทางเลือกที่ 2** | **Power Automate (Desktop/Cloud Flows)** — เหมาะถ้าองค์กรลงทุน Microsoft Stack อยู่แล้วและมีคนดูแล Flow; แต่ License แพง (Premium $15/user/mo, Unattended $150/bot/mo) [6] และการ Scraping DOM ละเอียด ๆ ทำได้ยากกว่า Code-first |
| **ทางเลือกที่ 3** | **UiPath** — เครื่องมือ RPA ระดับ Enterprise ดีที่สุดเรื่อง Orchestration/Audit แต่ Community License ใช้เชิงพาณิชย์ไม่ได้ [7] และราคา Enterprise สูง — ไม่คุ้มสำหรับ Scrape 1 หน้า |
| **ประเด็นสำคัญที่สุด** | เครื่องมือใดก็จัดการ **Login + MFA ของ Microsoft Entra ID** ไม่ได้เอง — ต้องออกแบบ Session Reuse (ดู `credential-management-research.md`) — เครื่องมือที่ "จัดการ Session ดี" คือตัวตัดสินจริง ไม่ใช่ชื่อเครื่องมือ |
| **ความเสี่ยงร่วมทุกเครื่องมือ** | Dashboard เป็น **ไม่ทางการต่อการ Scraping** — ไม่มีสัญญา Stability; UI/โครงสร้างหน้าเปลี่ยนเมื่อไร Skripte พังทันที → ต้องมี **Monitoring + Alert เมื่อ Scrape ล้มเหลว** ตั้งแต่ Phase 2 |

---

## 2. บริบททางเทคนิคที่จำกัดทางเลือก (จาก Feasibility Report)

จาก `00-feasibility/feasibility-report.md` (Item #73):

1. **ข้อมูลอยู่เฉพาะใน Partner Center Dashboard** (หน้า Membership → Solutions Partner / Specializations) — API ทางการ (`api.partnercenter.microsoft.com/v1`, ~180 operations) ไม่มี Endpoint ของ Designation/Specialization
2. **ต้อง Login ด้วย บัญชีผู้ใช้ (User Account) ที่มีบทบาท "Microsoft AI Cloud Partner Program partner admin"** — Workload Identity / Service Principal **เข้า Dashboard แบบ Interactive ไม่ได้** [13]
3. **Microsoft บังคับ MFA สำหรับผู้ใช้** และแนะนำให้องค์กรย้ายไป Workload Identity สำหรับงาน Automation — แต่ทางนี้ใช้ไม่ได้เพราะข้อมูลอยู่หลัง Dashboard ของผู้ใช้ [13][14]
4. **Dashboard มี Internal JSON API** (หลักฐานจาก AADInternals `MSPartner.ps1`) — ดูรายละเอียดใน `dashboard-structure-research.md`; ทางเลือกคือ Scrape DOM หรือเรียก API ในตัว (ทั้ง 2 ทางต้องการ Session เดียวกัน)

**ผลข้างทางเทคนิค:** เครื่องมือต้องมี (ก) Browser Automation จริง (ไม่ใช่แค่ HTTP client) หรืออย่างน้อยรองรับการถือ Session Cookie ของ Browser, (ข) รัน Unattended ได้ (Scheduled), (ค) Deploy บน On-prem ขององค์กรได้ (ข้อมูลเป็นข้อมูลองค์กร — ยังไม่ชัดว่าอนุญาต Cloud หรือไม่ → **OQ-R1**)

---

## 3. เกณฑ์ประเมิน (ตามโจทย์)

| เกณฑ์ | น้ำหนักที่แนะนำ | เหตุผล |
|---|---|---|
| ความเสถียรต่อ UI เปลี่ยน (UI-change resilience) | สูง | Dashboard ไม่ทางการ เปลี่ยนได้เสมอ [15] |
| การจัดการ Login/MFA/Session | สูงมาก | ตัวตัดสินความอยู่รอดของงาน (ดู §5) |
| Deployment (On-prem/Cloud) | สูง | องค์กรอาจห้ามข้อมูลออกนอก |
| License/Cost | ปานกลาง | Scrape หน้าเดียว — ไม่ต้องเสียเงินรายเดือนถ้าเลือกได้ |
| Community / เอกสาร | ปานกลาง | ต้องหาทางแก้เมื่อพัง |
| ความยากง่ายในการดูแล (Maintainability) | สูง | ทีมจะดูแลระยะยาว |

---

## 4. เปรียบเทียบเครื่องมือ

### 4.1 ตารางสรุป

| เกณฑ์ | **Playwright** | **Selenium** | **Power Automate** | **UiPath** | **Robot Framework** (Browser lib) | **Puppeteer** | **TagUI** |
|---|---|---|---|---|---|---|---|
| ประเภท | Browser automation framework (Microsoft) | Browser automation (มาตรฐานอุตสาหกรรม) | Low-code RPA + Cloud Flows (Microsoft) | Enterprise RPA platform | Keyword-driven framework (Python) | Browser automation (Chromium, Google) | Natural-language RPA (AI Singapore) |
| License | ฟรี (Apache-2.0) [12] | ฟรี (Apache-2.0) | **เสียเงิน** — Premium $15/user/mo; Unattended $150/bot/mo; Hosted $215/bot/mo [6] | Community ฟรี (ไม่เชิงพาณิชย์) [7]; Pro ~$420/mo; Enterprise ~$9–9.8K/yr/robot [7] | ฟรี (Apache-2.0) [16] | ฟรี (Apache-2.0) | ฟรี (MIT) [17] |
| Auto-waiting | ✅ ในตัว (ลด Flaky จาก Timing) [1] | ❌ ต้องเขียน Wait เอง [1][2] | ✅ (ใน Flow) | ✅ | ✅ (สืบทอดจาก Playwright/Selenium) [16] | บางส่วน | ✅ (ในตัว) |
| ความเร็ว/ประสิทธิภาพ | สูง (~290ms vs ~536ms ใน Benchmark เดียว) [1] | ปานกลาง [1] | ปานกลาง (มี Overhead Flow) | ปานกลาง | ขึ้นกับ Library ใต้ตัว [16] | สูง (Chromium-only) [18] | ปานกลาง |
| Cross-browser | Chromium + Firefox + WebKit [12] | ทุก Browser [2] | Chromium/Edge เป็นหลัก | Chromium/Edge/Firefox | ตาม Library [16] | Chromium-only [18] | Chrome ผ่าน Extension [17] |
| จัดการ Session/MFA | ✅ `storageState` + persistent context + headed manual login [4][5] | ✅ (ต้องทำเอง — cookie export/import) | ✅ (Windows Credential + Flow) | ✅ (Credential Manager + Orchestrator) | ✅ (ตาม Library) | ✅ (User Data Dir) | ✅ (ใน Flow) |
| รัน Unattended/Scheduled | ✅ (Node/Python + Task Scheduler/cron) | ✅ | ✅ (แต่ต้อง License Process/Hosted) [6] | ✅ (แต่ต้อง License) [7] | ✅ | ✅ | ✅ |
| Deploy On-prem | ✅ (Node/Python รันที่ไหนก็ได้) | ✅ | ✅ (On-prem Data Gateway + Machine) | ✅ (On-prem Robot) | ✅ | ✅ | ✅ |
| Deploy Cloud | ✅ | ✅ | ✅ (Cloud Flows ในตัว) | ✅ (Automation Cloud) | ✅ | ✅ | ✅ |
| Community/เอกสาร | ใหญ่และโตเร็ว (Microsoft รองรับ) [12] | **ใหญ่ที่สุด** [2] | ใหญ่ในวง Microsoft [6] | ใหญ่ในวง RPA [7] | ใหญ่ในวง QA [16] | ใหญ่ (Chromium) [18] | เล็ก + **รายงานหยุดพัฒนาโดยผู้พัฒนาหลัก** [17] |
| Debug เมื่อ UI เปลี่ยน | Trace Viewer + Video + Snapshot [12] | Snapshot/Log (ต้องทำเอง) | Log ใน Flow | Log + Screen Recording | Log/Report ในตัว | Log | Log |
| ความยากดูแล (ทีม Dev) | ต่ำ–ปานกลาง (ต้องเขียนโค้ด) | ปานกลาง–สูง (Wait เอง) | ต่ำ (Low-code) แต่ License/Orchestrator หนัก | ต่ำ (Studio) แต่ราคา/โครงสร้างหนัก | ปานกลาง (ต้องเข้าใจ Keyword + Library) | ต่ำ (Chromium-only) | ต่ำ (อ่านง่าย) แต่ Community เล็ก |

### 4.2 Playwright — รายละเอียด

**จุดแข็งสำหรับงานนี้:**
- **Auto-waiting ในตัว** — Playwright รอ Element พร้อมใช้งานก่อนทำ Action โดยอัตโนมัติ ลดปัญหา "คลิกก่อนหน้าโหลดเสร็จ" ซึ่งเป็นสาเหตุความล้มเหลวอันดับ 1 ของ Scrape ที่พึ่ง Wait เอง [1]
- **Authentication patterns สำเร็จรูป** — เอกสารทางการมี 3 รูปแบบ: (ก) `storageState` (บันทึก Cookies + localStorage + IndexedDB เป็นไฟล์ แล้วโหลดเข้า Context ใหม่ — **ไม่รวม sessionStorage**), (ข) Setup Project (Login ครั้งเดียวใน Setup แล้วทุก Test ใช้ State เดียวกัน), (ค) Headed manual login สำหรับ MFA แล้วบันทึก State [4][5] — ตรงกับเคส "Login MFA ครั้งเดียว ใช้ซ้ำ" พอดี
- **Persistent Context** — `launchPersistentContext` ใช้ User Data Dir จริงของ Browser (เหมือนโปรไฟล์ Chrome) → Session + Service Worker + Cache ติดมาด้วย [4]
- **Headless ในตัว + Trace Viewer** — รันหลังมื่อได้ทันที และเมื่อพังดู Trace ว่าหน้าเว็บทำอะไรบ้าง [12]
- **ฟรี + Microsoft เป็นผู้พัฒนา** — ไม่มีค่า License [12]

**จุดอ่อน:**
- ต้องมีทักษะเขียนโค้ด (TypeScript/JavaScript หรือ Python/Java/.NET)
- WebKit ของ Playwright ไม่ใช่ Safari จริง — ถ้า Dashboard มีพฤติกรรมพิเศษบน Safari จะไม่ถูกจับ (ไม่สำคัญเพราะ RPA ใช้ Chromium/Edge)
- ถ้า Microsoft เปลี่ยน Dashboard เป็น SPA ที่หนักขึ้นมาก — ต้องดู Performance จริง (**Unknown / Requires Validation** — ต้องทำ Spike)

### 4.3 Selenium — รายละเอียด

**จุดแข็ง:**
- มาตรฐานอุตสาหกรรม — เอกสาร/คำตอบ Community ใหญ่ที่สุด [2]
- รองรับทุก Browser รวม Safari (WebDriver)
- WebDriver Protocol มาตรฐาน — ย้ายเครื่องมือ/ทีมง่าย

**จุดอ่อน:**
- **ไม่มี Auto-waiting** — ต้องเขียน Explicit Wait เองทุกจุด → Flaky สูงขึ้นบนหน้า Dashboard ที่โหลดข้อมูลแบบ Async [1][2]
- จัดการ Session/MFA ต้องทำเอง (Export Cookie จาก Browser จริง → Inject) — ไม่มีเครื่องมือช่วยแบบ `storageState`
- Selenium Manager ช่วยเรื่อง Driver แล้ว [1] แต่การตั้งค่ายังมากกว่า Playwright

**เมื่อไหร่ควรเลือก:** ทีมมีทีม QA ที่ดูแล Selenium อยู่แล้ว หรือองค์กรมีนโยบายบังคับมาตรฐาน WebDriver

### 4.4 Power Automate — รายละเอียด

**จุดแข็ง:**
- Low-code — คนไม่เขียนโค้ดดูแล Flow ได้
- เป็นของ Microsoft — เข้ากับ Entra ID/Windows/Azure Domain ขององค์กรได้เนียน
- Cloud Flows + Desktop Flows + Virtual Machine Scale Sets สำหรับ Unattended

**จุดอ่อน:**
- **ราคา** [6]: Power Automate Premium **$15/user/mo** (Attended RPA), **Power Automate Process $150/bot/mo** (Unattended ต่อ Bots), **Hosted Process $215/bot/mo**, ราย Flow $100/flow/mo (ขั้นต่ำ 5 Flows), Pay-as-you-go $3.00/run (Unattended) — สำหรับ Scrape 1–2 หน้าต่อวัน แต่ต้องจ่ายต่อ Bots
- การ Scraping DOM แบบละเอียด (อ่านตาราง/ดึงค่าจาก Element ที่เปลี่ยนบ่อย) ทำได้ยากกว่า Code-first — Power Automate มี Web Recording/AI Builder แต่ไม่ออกแบบมาเพื่อ "ดึงข้อมูลจากหน้าเว็บที่เปลี่ยนบ่อย"
- ถ้าใช้ Windows 11 + Chrome/Edge ในเครื่อง — Desktop Flows มีใน Windows อยู่แล้ว แต่ **Unattended ต้องซื้อเพิ่ม** [6]

**เมื่อไหร่ควรเลือก:** องค์กรมี Power Platform อยู่แล้ว + ต้องการให้คนธุรกิจดูแล + ยอมจ่ายรายเดือน

### 4.5 UiPath — รายละเอียด

**จุดแข็ง:**
- Enterprise RPA ครบสุด: Orchestrator, Audit, Queue, Screen Recording, Computer Vision สำหรับ Element ที่ไม่มี ID
- Community Edition ฟรี [7] — แต่ **ใช้เชิงพาณิชย์ไม่ได้** (Non-commercial only) [7]

**จุดอ่อน:**
- ราคาเชิงพาณิชย์สูง: Pro ~$420/mo, Enterprise ~$9,000–9,800/yr ต่อ Unattended Robot [7]
- Overkill สำหรับ Scrape หน้าเดียว — ค่า Orchestration/Robot ไม่คุ้ม
- Computer Vision ช่วยเรื่อง UI เปลี่ยนจริง แต่เพิ่มความซับซ้อน + ค่า License

**เมื่อไหร่ควรเลือก:** องค์กรมี UiPath อยู่แล้ว หรือมี Portfolio ของ Bot หลายสิบตัว

### 4.6 Robot Framework (Browser Library) — รายละเอียด

- Keyword-driven (อ่านง่ายแบบตาราง) + Browser Library สร้างบน Playwright → ได้ Auto-waiting/ความเร็วแบบ Playwright [16]
- เหมาะถ้าอยากได้ "Scrape แบบอ่านง่ายสำหรับคนไม่เขียนโค้ดมาก" โดยไม่เสียเงิน
- ข้อเสีย: ต้องเพิ่มชั้น Framework + Library เข้าไป — ทีม Dev เล็กอาจไม่จำเป็น
- Community ใหญ่ในวง QA [16]

### 4.7 Puppeteer / TagUI / OpenRPA / อื่น ๆ — เหตุผลที่ตัดออก

| เครื่องมือ | เหตุผลที่ตัด |
|---|---|
| **Puppeteer** | Chromium-only [18] — ไม่จำเป็นเมื่อ Playwright รองรับหลาย Browser ใน API เดียวกัน; ถ้าต้องการแค่ Chromium Playwright ก็ครอบคลุมกว่า (Auto-wait + Test Runner ในตัว) |
| **TagUI** | รายงานว่า **ผู้พัฒนาหลักหยุดพัฒนา** (First-party maintenance discontinued) [17] — ความเสี่ยงระยะยาว; Community เล็ก |
| **OpenRPA / OpenFlow** | มุ่ง Windows Desktop RPA + Visual Designer — หนักเกินสำหรับ Web Scraping; AGPL-3.0 [17] อาจเป็นข้อผูกพันทางกฎหมายสำหรับ On-prem |
| **Ui.Vision RPA** | Browser Extension-based — Free ส่วนตัว แต่ Pro/Enterprise เสียเงิน [17]; ไม่เหมาะรันเป็น Service ในเครื่อง Server |
| **AI Browser Agents (browser-use, Skyvern ฯลฯ)** | ยังใหม่ + Non-deterministic + ค่า Model + ความเสี่ยง Privacy [17] — **เก็บเป็นทางเลือกสำรอง** ถ้า Dashboard เปลี่ยนบ่อยจน Selector พังซ้ำ ๆ (ดู **OQ-R4**) |
| **HTTP-only Scrape (fetch + Cookie)** | ไม่ใช่ RPA แต่ควรพิจารณา — ถ้า Internal JSON API ของ Dashboard เรียกได้ตรงด้วย Session Cookie จะเบา กว่า Scrape DOM มาก (**Unknown / Requires Validation** — ต้องทดสอบใน Spike; ดู `dashboard-structure-research.md` §4) |

---

## 5. การจัดการ Login/MFA — ตัวตัดสินจริง (สรุปจากงานวิจัย Credential)

ทุกเครื่องมือต้องเจอปัญหาเดียวกัน: **Login Entra ID + MFA + บทบาท Partner Admin** — รายละเอียดเต็มอยู่ใน `credential-management-research.md`; สรุปผลที่กระทบการเลือกเครื่องมือ:

1. **Microsoft ปิดทาง Automation ตรง ๆ** — Bearer Token ของผู้ใช้ถูกบล็อกด้วย MFA ใน Automation Scenarios (เอกสารทางการ: "MFA requirements prevent you from using Microsoft Entra user identities for authentication in automation scenarios") [14] → **ทางเดียวคือถือ Session ของ Browser ที่ Login สำเร็จแล้ว**
2. **รูปแบบที่อุตสาหกรรมใช้กับเคสนี้** (เรียงตามความแนะนำ):
   - (ก) **Persistent Browser Profile / `launchPersistentContext`** — Login + MFA ครั้งเดียวด้วยคน (Headed), Session ติดในโปรไฟล์, RPA ใช้ซ้ำ; Microsoft Entra มี "Persistent browser session" policy ที่ทำให้ Session อยู่หลังปิด Browser [19][4]
   - (ข) **`storageState` File** — บันทึก Cookies + localStorage แล้วโหลดเข้า Context ใหม่ทุกครั้งที่รัน [4][5] — เบากว่าแต่ต้องรักษาความลับไฟล์ (Session File = Credentials [5])
   - (ค) **TOTP Auto-generation** — ถ้า MFA เป็น TOTP: เก็บ TOTP Seed ใน Vault + คำนวณโค้ดด้วยเครื่องมือแยกที่ Automation แตะไม่ได้ [20][21] — **เสี่ยงกว่า (ก)/(ข)** เพราะ Seed คือ Long-lived Credential [21] และ NHS แนะนำให้เก็บ Seed ใน Vault ที่เครื่อง RPA แตะไม่ได้ [20]
   - (ง) **Human-in-the-loop** — คนกด Approve MFA เมื่อ Session หมดอายุ — ปลอดภัยสุดแต่ต้องมีคนประจำ
3. **ผลต่อเครื่องมือ:** Playwright/Robot Framework รองรับ (ก)+(ข)+(ค) ดีที่สุดเพราะมี API ตรง; Power Automate/UiPath ทำได้แต่ต้องสร้าง Custom Activity/Code — ไม่ต่างอะไรกับเขียนโค้ดเลย

---

## 6. ข้อเสนอแนะ (Recommendation)

### 6.1 คำแนะนำหลัก: **Playwright (TypeScript/Node) + Persistent Browser Profile + Scheduled Run**

**เหตุผล:**
1. ฟรี + Open Source [12] — ไม่มีค่า License รายเดือนที่ Power Automate/UiPath ต้องจ่าย [6][7]
2. Auto-waiting ลดความเปราะจากหน้า Dashboard ที่โหลด Async [1]
3. `storageState`/Persistent Context คือรูปแบบมาตรฐานที่เอกสารทางการรองรับสำหรับ "Login ครั้งเดียว ใช้ซ้ำ" [4][5] — ตรงกับเคส MFA ของเรามากที่สุด
4. Deploy On-prem ได้ทุกที่ที่มี Node (Windows/Linux) — ไม่ผูก Cloud
5. Trace Viewer + Video ช่วยดีบักเมื่อ UI เปลี่ยน [12] — สำคัญมากเพราะ Dashboard ไม่ทางการ
6. Microsoft เป็นผู้พัฒนา — ความสอดคล้องกับ Entra ID/Dashboard ของ Microsoft เองสูง (Playwright ถูกพัฒนาโดยทีมเดิมของ Puppeteer ที่ Microsoft [18])

**ทางเลือกถ้าทีมไม่ถนัด TypeScript:** Playwright Python (API เดียวกัน) หรือ Robot Framework + Browser Library (ถ้าอยากได้ Keyword-driven) [16]

### 6.2 โครงสร้างที่แนะนำ (ระดับ Blueprint — ยังไม่เขียนโค้ด)

```
[Scheduler (Task Scheduler/cron)]
        ↓
[Runner: Playwright + Persistent Profile]
        ↓ (Session ยังอยู่ → ไม่ต้อง Login)
[เปิดหน้า Membership/Solutions Partner + Specializations]
        ↓
[Scrape DOM หรือ เรียก Internal JSON API ในตัว Browser]
        ↓
[Validate ข้อมูล (โครงสร้างเปลี่ยน? ฟิลด์ขาด?)]
        ↓
[เก็บลง DB + บันทึก Metadata (เวลา Scrape, เวอร์ชันหน้า)]
        ↓
[Alert เมื่อ: Login หมดอายุ / โครงสร้างเปลี่ยน / Scrape ล้มเหลว]
```

**จุดที่ต้องมีตั้งแต่แรก (ไม่ใช่ออปชัน):**
- **Health Check + Alert** — เพราะ Dashboard เปลี่ยนได้เสมอ [15]
- **Schema Validation** — ตรวจว่าข้อมูลที่ได้มีโครงสร้างตรงที่คาด ก่อนเก็บลง DB
- **Runbook สำหรับ Session หมดอายุ** — ใครเป็นคน Login ใหม่, ทำอย่างไร (ดู `credential-management-research.md` §4)

### 6.3 สิ่งที่ควรทำก่อนตัดสินใจสุดท้าย (Spike — Phase ถัดไป)

| # | การทดสอบ | ตอบคำถาม |
|---|---|---|
| S1 | Login จริงด้วยบัญชีทดสอบ + MFA → บันทึก `storageState` → รัน Scrape ซ้ำ 7 วัน | Session อยู่ได้นานแค่ไหน, หมดอายุบ่อยแค่ไหน |
| S2 | เปิด DevTools ดูว่าหน้า Specializations โหลดข้อมูลผ่าน Endpoint ไหน (v3/api หรือ DOM) | Scrape DOM หรือเรียก API ในตัว |
| S3 | เทียบความเร็ว/ความเสถียร Playwright vs Selenium บนหน้าจริง | ยืนยันคำแนะนำ §6.1 |
| S4 | ทดสอบ User-Agent/Bot Detection ของ Microsoft Entra + Dashboard | RPA จะถูกบล็อกหรือไม่ (Unknown / Requires Validation) |

---

## 7. Open Questions (OQ-R) — รอเจ้าของ/ProductLead ตัดสิน

| # | คำถาม | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ |
|---|---|---|---|---|
| **OQ-R1** | RPA รันที่ไหน? | (ก) On-prem Windows Server ขององค์กร · (ข) VM ใน Azure · (ค) Cloud ภายนอก | (ก) คุมข้อมูล 100% แต่ต้องดูแล Machine เอง · (ข) Scale ได้ + ใกล้ Entra ID แต่มีค่า Cloud · (ค) เร็วแต่ข้อมูลองค์กรออกนอก — อาจผิดนโยบาย | เจ้าของ |
| **OQ-R2** | ภาษา/Runtime ของ Scrape | (ก) TypeScript/Node (แนะนำ — Playwright ต้นฉบับ) · (ข) Python (Playwright Python) · (ค) C# | (ก) เอกสาร/Community มากสุด · (ข) ถ้าทีมถนัด Python · (ค) ถ้าองค์กรเป็น .NET ล้วน | ProductLead + ทีม Dev |
| **OQ-R3** | ใครเป็นผู้ใช้บัญชี RPA (บัญชีของใคร, บทบาทใคร) | (ก) บัญชี Service ขององค์กรที่มีบทบาท Partner Admin · (ข) บัญชีส่วนบุคคล | (ก) ถูกต้องตามหลัก (ไม่ผูกบุคคล) แต่ต้องให้ IT สร้าง · (ข) เร็วแต่ความเสี่ยงสูง (คนลาออก/เปลี่ยน MFA = งานพัง) | เจ้าของ + IT |
| **OQ-R4** | จะรับ "AI Browser Agent" เป็น Fallback เมื่อ UI เปลี่ยนหรือไม่ | (ก) ไม่ — ใช้ Selector + Alert แล้วแก้เอง (แนะนำ) · (ข) ใช้ (เช่น Skyvern/browser-use) | (ก) Deterministic + คุมต้นทุน · (ข) ทนการเปลี่ยน UI ได้ดีกว่า แต่ Non-deterministic + ค่า Model + Privacy [17] | เจ้าของ |
| **OQ-R5** | ความถี่ Scrape | (ก) รายวัน · (ข) รายสัปดาห์ · (ค) On-demand | (ก) ข้อมูลสด แต่เพิ่มความเสี่ยงถูกบล็อก + ค่า Machine · (ข) สมดุล · (ค) ประหยัดสุดแต่ข้อมูลเก่า | เจ้าของ (กระทบ UX) |
| **OQ-R6** | จะพิจารณา "เรียก Internal JSON API ในตัว Browser" (เบา กว่าการ Scrape DOM) หรือไม่ | (ก) Scrape DOM (แนะนำสำหรับเริ่ม — มั่นคงกว่าในเชิงเครื่องมือ) · (ข) เรียก API ในตัว (เร็ว+เบา แต่พึ่ง Endpoint ไม่ทางการมากกว่า) | ดู `dashboard-structure-research.md` §4–5 | ProductLead (หลัง Spike S2) |

---

## 8. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ |
|---|---|---|
| U-R1 | Dashboard มี Bot Detection / Rate Limit ที่บล็อก RPA หรือไม่ | Spike S4 |
| U-R2 | อายุ Session ของ Partner Center Dashboard (นานแค่ไหนก่อนต้อง Login ใหม่) | Spike S1 |
| U-R3 | หน้า Specializations โหลดผ่าน Internal API Endpoint ไหนบ้าง + รูปแบบ JSON | Spike S2 + DevTools |
| U-R4 | Playwright บน Windows Server ที่องค์กรใช้ (เวอร์ชันไหน) ทำงานได้ครบ | ทดสอบในสภาพจริง |
| U-R5 | Power Automate Desktop Flows มีใน Windows 11 ที่องค์กรใช้หรือไม่ (ถ้าจะพิจารณาทางเลือก) | ตรวจ Licence Windows ขององค์กร |
| U-R6 | นโยบายองค์กรอนุญาตการ Scraping Dashboard ของ Microsoft หรือไม่ (Terms of Use) | อ่าน MAICPP Terms + ถามกฎหมาย |

---

## 9. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-22)

รีวิวกับไฟล์จริงแล้ว (259 บรรทัด — ตรวจตารางเปรียบเทียบ, ข้อเสนอแนะ, Spike plan, OQ, References ครบ) — **ผ่าน**

| OQ | คำตัดสิน | เหตุผล |
|---|---|---|
| **OQ-R1** (RPA รันที่ไหน) | **ส่งเจ้าของ + IT** (Escalate) | กระทบ Secret Store โดยตรง (OQ-C4) — เป็นประเด็นโครงสร้างพื้นฐานขององค์กร |
| **OQ-R2** (ภาษา/Runtime) | **รับสมมติฐาน (ก) TypeScript/Node** — ยืนยันอีกครั้งใน Phase 5 (Architecture) | Playwright ต้นฉบับ + เอกสาร/Community มากสุด; ไม่ใช่ประเด็นขอบเขตธุรกิจ — Architecture phase ยืนยันกับทีม Dev ได้ |
| **OQ-R3** (บัญชีใคร) | **ส่งเจ้าของ + IT** (Escalate) | กระทบความปลอดภัย + ความต่อเนื่อง (R7/R8) — ต้องให้ IT สร้าง Dedicated Account |
| **OQ-R4** (AI Browser Agent fallback) | **ส่งเจ้าของ** (Escalate) | ประเด็นรับความเสี่ยง/ต้นทุน — แต่คำแนะนำ (ก) ไม่ใช้ = สอดคล้องการตัดสินใจ RPA ล้วนใน #73 |
| **OQ-R5** (ความถี่ Scrape) | **ส่งเจ้าของ** (Escalate) | กระทบ UX + ความเสี่ยงถูกบล็อก |
| **OQ-R6** (DOM vs Internal API) | **เลื่อนไปหลัง Spike S2** — ยังไม่ตัดสินใจ | ต้องเห็น Endpoint จริงก่อน (U-D2) — บันทึกเป็นสมมติฐานเริ่ม: **Scrape DOM + Network Interception สำรอง** (ทางเลือก ผสม §3.3 ในเอกสารคู่กัน) |

**ข้อเสนอแนะ §6.1 (Playwright + Persistent Profile + Scheduled Run):** รับเป็น **สมมติฐานทางเทคนิคหลัก** ของ Blueprint — Spike S1–S4 (§6.3) เป็นเงื่อนไขยืนยันก่อน Implement

---

## 10. แหล่งอ้างอิง (References)

[1] DEV Community — Playwright vs Selenium in 2025 (Auto-waiting, ~290ms vs ~536ms benchmark, Headless default): https://dev.to/dmitrybaraishuk/playwright-vs-selenium-in-2025-key-differences-for-test-automation-8ji
[2] Selenium Official documentation (WebDriver, Selenium Manager): https://www.selenium.dev/documentation/
[3] Microsoft Learn — Introduction to the Solutions Partner Program (บทบาท Microsoft AI Cloud Partner Program partner admin): https://learn.microsoft.com/en-us/partner-center/membership/introduction-to-pcs
[4] Playwright Official — Authentication (storageState, setup project, persistent context, headed manual login): https://playwright.dev/docs/auth
[5] Scrapeless — Web Authentication in Browser Automation (Session files are credentials, reuse approved session): https://www.scrapeless.com/en/blog/browser-automation-authentication
[6] Microsoft — Power Platform Licensing Guide (March 2025): Premium $15/user/mo, Process $150/bot/mo, Hosted Process $215/bot/mo, PAYG $3.00/run: https://www.microsoft.com/content/dam/microsoft/final/en-us/microsoft-brand/documents/Power-Platform-Licensing-Guide-March-2025.pdf
[7] UiPath — Automation Cloud Unified Pricing / Licensing plan framework (Community free non-commercial, Pro/Enterprise tiers): https://docs.uipath.com/automation-cloud/automation-cloud/latest/admIN-guide/unified-pricing-licensing-plan-framework
[12] Playwright GitHub (Apache-2.0, Chromium/Firefox/WebKit, Trace Viewer): https://github.com/microsoft/playwright
[13] Microsoft Learn — Plan Conditional Access (Service accounts noninteractive; calls by service principals not blocked by user-scoped CA; replace with managed identities): https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access
[14] Microsoft Learn — The impact of MFA on Azure PowerShell in automation scenarios ("MFA requirements prevent you from using Microsoft Entra user identities for authentication in automation scenarios"): https://learn.microsoft.com/en-us/powershell/azure/authenticate-mfa?view=azps-17.1.0
[15] AADInternals — Microsoft partners: The Good, The Bad, or The Ugly? (Internal Partner Center API ที่ไม่ทางการ): https://aadinternals.com/post/partners
[16] BrowserStack — Playwright vs Robot Framework (Robot Browser Library สร้างบน Playwright, auto-waiting สืบทอด): https://www.browserstack.com/guide/playwright-vs-robot-framework ; Testsmith — Robot Framework vs Playwright: https://www.testsmith.io/blog/robot-framework-vs-playwright
[17] Pi Stack — Self-Hosted RPA Platforms: OpenRPA vs TagUI vs Robot Framework (TagUI first-party maintenance discontinued, OpenRPA AGPL-3.0): https://www.pistack.xyz/posts/2026-05-17-self-hosted-rpa-automation-platforms-openrpa-tagui-robot-framework-guide ; sekin.in — 6 Best Free Open-Source RPA Tools 2026 (Skyvern AI-assisted, Ui.Vision): https://sekin.in/6-best-free-and-open-source-rpa-tools-how-to-choose
[18] TestDriver — Top 24 Open Source Alternatives to Playwright (Puppeteer Chromium-focused, Playwright origins from Microsoft team): https://testdriver.ai/articles/top-24-open-source-alternatives-to-playwright
[19] Microsoft Learn — Entra MFA prompts and session lifetime ("Stay signed in?" persistent cookie, Persistent browser session policy): https://learn.microsoft.com/en-us/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime
[20] NHS England Digital — Secure authentication for RPA (TOTP key must be in secure vault, only accessible to OTP-generating process; Windows Hello for Robots): https://digital.nhs.uk/services/care-identity-service/registration-authority-users/registration-authority-help/secure-authentication-for-robotic-process-automation
[21] Eased — How should a browser agent handle two-factor authentication? (TOTP seed is a long-lived secret; keep it out of the model/automation; ranked options): https://eased.ai/blog/two-factor-authentication-browser-agents

---

*จบเอกสาร — 1 ของ 3 · เอกสารคู่กัน: `01-research/dashboard-structure-research.md`, `01-research/credential-management-research.md`*