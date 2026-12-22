# Credential Management Research — ez-mpcs (RPA Service Account + MFA + Secret Storage)

| รายการ | ค่า |
|---|---|
| **โปรเจกต์** | ez-mpcs — Web app ดึงข้อมูล Partner Center (Specialization) ผ่าน RPA → DB → แสดงให้ผู้มีส่วนได้ส่วนเสีย |
| **Phase** | Phase 1 — Research (Deliverable #3 ของ 3) |
| **ผู้จัดทำ** | หา - ช้างคุง (ProductResearcher) |
| **วันที่** | 2026-12-22 |
| **Item** | #74 · ProductLead: ลีด - หอยคุง |
| **เอกสารอ้างอิง** | `00-brief/project-brief.md`, `00-feasibility/feasibility-report.md`, `README.md` |
| **สถานะ** | ✅ **รีวิวผ่านโดย ProductLead (2026-12-22)** — ดู §8 "Lead Review Decisions" |

> **กติกาเอกสารนี้:** ภาษาไทยหลัก (ศัพท์เทคนิคอังกฤษใช้ได้) · **ไม่มี Source Code** · ทุกข้อสรุปมีหลักฐานอ้างอิง [n] (§6) · สิ่งที่ระบุไม่ได้ → **Unknown / Requires Validation** · จุดที่ไม่ชัด → **Open Questions (OQ-Cn)** พร้อมทางเลือก + ข้อดี/ข้อเสีย

---

## 1. Executive Summary

| ข้อสรุป | รายละเอียด |
|---|---|
| **ปัญหาแกนกลาง** | Microsoft **บังคับ MFA สำหรับบัญชีผู้ใช้** และเอกสารทางการยืนยันว่า "MFA requirements prevent you from using Microsoft Entra user identities for authentication in automation scenarios" [1] — แต่ข้อมูล Specialization อยู่หลัง **Dashboard ที่ Login ได้เฉพาะบัญชีผู้ใช้ (Partner Admin)** เท่านั้น [2][3] → **ทางเดียวคือ "Login ครั้งเดียวด้วยคน + ใช้ Session ซ้ำ"** ไม่ใช่การ Automate การ Login เอง |
| **รูปแบบที่แนะนำ** | **Persistent Browser Profile / storageState reuse** + **Secret Vault สำหรับไฟล์ Session** + **Human-in-the-loop เมื่อ Session หมดอายุ** (ดู §3) |
| **Secret Store ที่แนะนำ** | ขึ้นกับที่รัน RPA: **Azure Key Vault** ถ้าองค์กรอยู่บน Azure (Managed + Entra RBAC + Purge Protection) [4][5]; **Windows DPAPI** ถ้ารันบน Windows On-prem (ฟรี + ผูกเครื่อง/ผู้ใช้) [6]; **HashiCorp Vault** เฉพาะเมื่อจำเป็น Cross-cloud/On-prem หลายที่ [7] |
| **ความเสี่ยงใหญ่สุด** | (ก) บัญชีถูกบล็อกจากพฤติกรรม "ผิดปกติ" (Login จาก IP แยก, ความถี่สูง) — Microsoft Entra Identity Protectionจับได้ [8]; (ข) Session File หลุด = ใครได้คือเข้าบัญชี Partner ได้ [9]; (ค) การ Scrape อาจขัด **Terms of Use** ของ MAICPP — ยังไม่ยืนยัน (**Unknown / Requires Validation**) |
| **สิ่งที่ต้องตัดสินใจก่อน Phase 2** | บัญชีใคร + บทบาทใคร, MFA แบบไหน (TOTP/Push/FIDO2), ใครเป็นคน Approve เมื่อ Session หมด, RPA รันที่ไหน (OQ-C1..C7) |

---

## 2. ข้อจำกัดทางเทคนิคที่กำหนดทางออก (สรุปจากงานวิจัย)

1. **Workload Identity ใช้ไม่ได้กับ Dashboard** — Service Principal / Managed Identity เข้า Partner Center Dashboard แบบ Interactive ไม่ได้ (Dashboard ต้องการ User + บทบาท Microsoft AI Cloud Partner Program partner admin) [2][3]; Microsoft แนะนำให้ย้าย Automation ไป Workload Identity [10] แต่ทางนี้ใช้ไม่ได้กับข้อมูลชุดนี้
2. **MFA บล็อก Automation ตรง** — เอกสารทางการ Microsoft ระบุตรงตัวเรื่อง MFA กับ User Identity ใน Automation [1]; NHS ระบุว่า "Integrating unattended RPA with MFA that uses an authenticator app is not feasible" [11]
3. **Session คือทางออกที่อุตสาหกรรมยอมรับ** — แนวทางที่เอกสาร RPA/Security ยอมรับ: **ให้คน (Operator) ทำ MFA ผ่านทางปกติ 1 ครั้ง แล้วให้ Workflow ใช้ Session ที่ออกแล้วจนหมดอายุตามนโยบาย** [9][12]
4. **NIST 800-63B เป็นข้อจำกัด** — Bearer Token ที่ใช้เป็น Session Secret "SHOULD NOT be persistent" และ Cookies/"remember my browser" ใช้แทน Authentication ไม่ได้ (ยกเว้น Re-authentication ที่ AAL2) [13] → **Session Reuse ต้องมีขอบเขต + หมดอายุ + ถูกเฝ้าระวัง** ไม่ใช่การเก็บ Token ถาวร

**ผลข้างทางเทคนิค:** การออกแบบ Credential ของ ez-mpcs = การออกแบบ **"การถือ Session ที่ถูกควบคุม"** + **"ที่เก็บความลับของ Session"** + **"แผนเมื่อ Session ตาย"** — ไม่ใช่การ Automate การ Login

---

## 3. ทางเลือกจัดการ Service Account + MFA (เรียงตามคำแนะนำ)

### 3.1 ทางเลือก (ก) — Persistent Browser Profile / `storageState` Reuse **(แนะนำ)**

**หลักการทำงาน:**
1. สร้าง **บัญชีผู้ใช้เฉพาะ (dedicated service account)** ที่มีบทบาท Partner Admin — ไม่ใช้บัญชีส่วนบุคคล [14]
2. คน (Operator) เปิด Browser แบบ Headed → Login + ทำ MFA ครบ 1 ครั้ง (ผ่าน "Stay signed in?" / Persistent Browser Session policy ของ Entra [15])
3. บันทึก Session:
   - **Persistent Profile** (`launchPersistentContext` / User Data Dir) — Session + Cache ติดในโปรไฟล์ [16]
   - หรือ **`storageState`** — บันทึก Cookies + localStorage + IndexedDB เป็นไฟล์ (ไม่รวม sessionStorage) [16]
4. RPA ใช้ Session เดิมรันตามตาราง — **ไม่ Login ใหม่ทุกครั้งที่รัน** (ลดความเสี่ยงถูกบล็อก + ลด MFA prompts)
5. เมื่อ Session หมดอายุ → Alert → Operator Login ใหม่ (Human-in-the-loop)

**ข้อดี:** ตรงกับที่อุตสาหกรรมยอมรับ [9][12]; ไม่เก็บรหัสผ่าน/TOTP ใน Automation; MFA ทำครั้งเดียว
**ข้อเสีย:** ต้องมีคนประจำเมื่อ Session ตาย; Session File = Credentials ต้อง Encryption at Rest + ACL [9][16]
**หลักฐาน:** Playwright Auth docs [16]; Entra "Stay signed in?" persistent cookie + Persistent browser session policy [15]; Scrapeless "reuse an approved session instead of repeating a login for every job" [9]

### 3.2 ทางเลือก (ข) — TOTP Auto-generation (ถ้า MFA เป็น TOTP)

**หลักการทำงาน:** ถ้าบัญชีใช้ MFA แบบ TOTP (เช่น Microsoft Authenticator / Google Authenticator):
1. เก็บ **TOTP Seed** ใน Secret Vault (ไม่อยู่ในเครื่อง RPA โดยตรง) [17]
2. เครื่องมือแยก (คั่นจาก RPA) คำนวณโค้ด 6 หลักจาก Seed → ส่งให้ RPA ตอน Login
3. NHS Guidelines: "the TOTP key must be stored in encrypted form... in a secure vault that is not accessible to the server running the RPA process — the key must only be accessible to the process generating the OTP" [17]

**ข้อดี:** Unattended เต็มรูปแบบได้ (ถ้า Seed ไม่ขาด)
**ข้อเสีย:** **Seed คือ Long-lived Credential** — หลุด = ใครก็สร้าง OTP ได้ [18]; เพิ่มพื้นผิวการโจมตี; NHS ระบุว่าการใช้ TOTP กับ RPA มีวันหมดอายุการยอมรับ (31 มี.ค. 2024 ในบริบท NHS) [17]; Eased จัดให้ "Service account + TOTP from secrets manager" เป็นทางเลือก **ระดับกลาง (Medium risk)** [18]
**หลักฐาน:** NHS [17]; Eased [18]; Appian RPA MFA handling [19]; ServiceNow RPA Hub MFA Authenticator (TOTP) [20]

### 3.3 ทางเลือก (ค) — Human-in-the-loop (คนกด Approve MFA เมื่อ Session ตาย)

**หลักการทำงาน:** RPA พยายามใช้ Session → ถ้าหมด → ส่ง Alert (Teams/Email) → Operator เปิดหน้า Login + ทำ MFA เอง → Session ใหม่ถูกบันทึก → RPA รันต่อ
**ข้อดี:** ปลอดภัยสุด (MFA stays with the person [9]); ไม่เก็บ Secret เพิ่ม
**ข้อเสีย:** ต้องมีคนประจำ + Runbook ชัด; เวลาตอบสนอง = เวลาที่งานหน่วง
**หลักฐาน:** Eased "A person approves the prompt" — Low risk, ใช้เมื่อ Login เป็นครั้งคราว [18]; Scrapeless "let the operator complete the MFA... then reuse the issued session until its policy-defined expiry" [9]

### 3.4 ทางเลือก (ง) — ยกเว้น MFA / Conditional Access Exclusion สำหรับบัญชี (ไม่แนะนำ)

**หลักการทำงาน:** ให้ IT ยกเว้นบัญชี RPA จาก Conditional Access MFA policy หรือปิด MFA สำหรับบัญชีนั้น
**ข้อเสีย:**
- Microsoft **ไม่แนะนำ** — เอกสาร CA ระบุว่าควรย้ายไป Managed Identity และ "If your organization uses these accounts in scripts or code, replace them with managed identities" [10]
- บัญชีที่ไม่มี MFA + มีสิทธิ์ Partner Admin = **เป้าหมายชั้นดี** — ถ้ารหัสผ่านหลุด = เข้าข้อมูล Partner ได้ทันที
- Appian ระบุว่าทำได้อีกทั้งต้องจำกัดทางอื่น (IP filtering, rotated passwords) + คุยกับทีม Security [19]
**ข้อดี:** Unattended 100% ไม่มี Human-in-the-loop
**หลักฐาน:** Microsoft CA planning [10]; Appian [19]
**คำแนะนำ:** **ไม่แนะนำ** ยกเว้นมีเหตุผลทาง Security ที่ชัดจากทีม Security ขององค์กร

### 3.5 ตารางสรุปทางเลือก

| ทางเลือก | Unattended? | ความเสี่ยง | เหมาะเมื่อ |
|---|---|---|---|
| (ก) Persistent Profile / storageState + Human-in-the-loop | ครึ่งหนึ่ง (รันได้เองจน Session หมด) | ต่ำ–กลาง | **แนะนำสำหรับ ez-mpcs** |
| (ข) TOTP Auto-generation | เต็ม | กลาง (Seed = long-lived secret) [18] | ถ้าองค์กรบังคับ Unattended เต็ม + มี Vault |
| (ค) Human-in-the-loop ล้วน | ไม่ | ต่ำ | ถ้ารับคนประจำได้ |
| (ง) ปิด MFA / CA Exclusion | เต็ม | สูง | ไม่แนะนำ [10] |

---

## 4. Secret Management Options (ที่เก็บ Session File / TOTP Seed / รหัสผ่าน)

### 4.1 ตารางเปรียบเทียบ

| ตัวเก็บ | ประเภท | ข้อดี | ข้อเสีย | เหมาะกับ ez-mpcs เมื่อไหร่ |
|---|---|---|---|---|
| **Azure Key Vault** [4][5] | Cloud (Azure-only) | Managed ไม่ดูแล Infrastructure; Entra ID + RBAC; **Soft Delete + Purge Protection** (7–90 วัน,ค่าเริ่มต้น 90) [5]; Limits: 4,000 transactions/vault/10 วิ [5] | **Azure เท่านั้น**; Restore กลับได้เฉพาะ Subscription/Geography เดิม [5]; มีค่าต่อ Operation | องค์กรอยู่บน Azure + ต้องการ Managed Service |
| **Windows DPAPI** [6] | OS-level (Windows) | **ฟรี**; `CryptProtectData` ผูกกับเครื่อง/ผู้ใช้; เหมาะกับข้อมูลที่ไม่อ่านนอกเครื่อง [6]; ไม่ต้องการ Infrastructure | **ผูกเครื่อง** — ย้ายเครื่อง/Restore ต้องมี Keybackup (AD); ไม่ใช่ Secret Store ระดับองค์กร (ไม่มี Audit/Rotation ระดับ Enterprise) | RPA รันบน Windows On-prem เครื่องเดียว + ต้องการความลับระดับเครื่อง |
| **HashiCorp Vault** [7] | Self-hosted / HCP | Cloud-agnostic; **Dynamic Secrets** (สร้าง Credentials ชั่วคราว) [7]; Audit logging ในตัว; Policy ราย Path | **ต้องดูแล Cluster เอง** (Unseal, Upgrade, HA); เปลี่ยนเป็น **BSL License ปี 2023** (ไม่ Free แบบเดิมแล้วสำหรับ Enterprise features) [7]; หนักเกินสำหรับ Scrape 1 บัญชี | องค์กรมี Vault อยู่แล้ว หรือต้องการ Multi-cloud/Dynamic Secrets |
| **1Password Connect / SOPS / Encrypted File** | เบา | เร็ว, ถูก, ง่าย | ไม่ใช่ Secret Store เต็มรูปแบบ (ไม่มี Audit/Rotation ระดับ Enterprise); SOPS ต้องจัดการ Key เอง | Prototype/POC เท่านั้น — ไม่แนะนำ Production |

### 4.2 คำแนะนำ (ตามสถานการณ์รัน)

| สถานการณ์ | ตัวเก็บที่แนะนำ | เหตุผล |
|---|---|---|
| RPA รันบน **Azure VM / AKS** | **Azure Key Vault** | Managed + Entra RBAC + Purge Protection [4][5]; Session File ถูกเก็บเป็น Secret ใน Vault, RPA ดึงตอนรัน |
| RPA รันบน **Windows On-prem เครื่องเดียว** | **Windows DPAPI** ( Encryption ของไฟล์ Session) + ACL เครื่อง | DPAPI ผูกเครื่อง — คนอื่นบนเครื่องเข้าไม่ได้ [6]; ไม่ต้องมี Infrastructure |
| องค์กรมี **HashiCorp Vault อยู่แล้ว** | **Vault KV v2** | ใช้ของที่มี + Audit ในตัว [7] |
| ยังไม่ชัด (ยังไม่มีข้อมูล OQ-C1) | **ยังไม่ตัดสินใจ** — บันทึกเป็น **OQ-C4** | การตัดสินใจขึ้นกับที่รัน RPA (OQ-C1) |

**หลักสำคัญทุกกรณี:**
1. **Session File = Credentials** — ห้าม Commit ลง Git, ห้ามเก็บเป็น Plain Text [9][16]
2. **Encryption at Rest + ACL** — จำกัดสิทธิ์เป็นเฉพาะ Process ที่รัน RPA
3. **Audit** — บันทึกทุกครั้งที่ใช้ Secret (ใคร/เมื่อไร/งานอะไร) [18]
4. **Rotation** — ถ้าใช้ TOTP Seed ต้อง Rotation ตามรอบที่องค์กรกำหนด

---

## 5. ความเสี่ยง + Mitigations

### 5.1 ตารางความเสี่ยง

| # | ความเสี่ยง | ผลกระทบ | Mitigation | หลักฐาน/หมายเหตุ |
|---|---|---|---|---|
| R1 | **บัญชีถูกบล็อก** — Login จาก IP/สถานที่ผิดปกติ, ความถี่สูง, หรือพฤติกรรมที่ Entra Identity Protection ถือว่า "Risk-based" | RPA พัง + Stakeholder ไม่มีข้อมูล | (ก) ใช้บัญชี Dedicated + IP คงที่ (Static IP ของเครื่อง RPA) · (ข) **ไม่ Login ใหม่ทุกครั้งที่รัน** (Session Reuse ลดจำนวน Login) · (ค) Monitor Sign-in Logs + Alert | [8] — Entra ID Protection จับ Risky Sign-in; การ Login จาก Datacenter IP มักถูก Flag |
| R2 | **MFA เปลี่ยน** — เจ้าของบัญชีเปลี่ยนวิธี MFA (เช่น จาก TOTP เป็น Push, หรือ Reset MFA) | Session เดิมอาจยังอยู่แต่ Login ใหม่ทำไม่ได้ → งานพัง | (ก) Runbook ระบุวิธี MFA ปัจจุบัน · (ข) Human-in-the-loop ทำ MFA ใหม่เมื่อจำเป็น · (ค) เอกสาร MFA method ของบัญชีเก็บไว้กับ IT | [1][11] — MFA เป็น User-centric |
| R3 | **Session หมดอายุ** — Policy ของ Entra / Dashboard กำหนดอายุ Session | RPA ล้มเหลวกลางคัน | (ก) Monitor + Alert เมื่อ Session ตาย · (ข) Runbook Re-auth (ใคร/ทำอย่างไร/ภายในกี่ชั่วโมง) · (ค) ทดสอบอายุ Session จริง (U-C1) | [13][15] — NIST ไม่ให้ Session เป็น Persistent; Entra มี Persistent browser session policy |
| R4 | **Session File / Secret หลุด** — ใครได้ Session File = เข้าบัญชี Partner ได้ | ข้อมูล Partner รั่ว + ผู้ใช้ปลอมตัว | (ก) Encryption at Rest + ACL [9][16] · (ข) ห้าม Commit Git [16] · (ค) Audit การเข้าถึง Secret · (ง) Rotation/Revoke เมื่อสงสัย | [9][16] — "Session files are credentials" |
| R5 | **TOTP Seed หลุด** (ถ้าใช้ทางเลือก ข) | ใครได้ Seed = สร้าง OTP ได้ | (ก) เก็บใน Vault ที่เครื่อง RPA แตะไม่ได้ [17] · (ข) Tool คำนวณ OTP แยกจาก RPA [18] · (ค) Rotation | [17][18] |
| R6 | **Microsoft ตรวจพบ Bot / บล็อก** — Dashboard มี Bot Detection หรือ Terms ที่ห้าม Automation | RPA พังถาวร + อาจถูกจำกัดบัญชี | (ก) ทดสอบใน Spike (U-C2) · (ข) อ่าน MAICPP Terms of Use + ถามกฎหมาย · (ค) ถ้าถูกบล็อก → ย้อนกลับไปพิจารณาทางทางการ (แต่ Feasibility ยืนยันว่าไม่มี API [3]) | **Unknown / Requires Validation** |
| R7 | **คนดูแลลาออก / เปลี่ยนงาน** — Operator ที่ทำ MFA ให้ RPA ไม่มีแล้ว | ไม่มีใคร Re-auth | (ก) มีOperator สำรอง (2 คน) · (ข) เอกสาร Runbook ในที่ที่ทีมเข้าถึงได้ · (ค) พิจารณาทางเลือก (ข) TOTP ถ้ารับความเสี่ยงได้ | — |
| R8 | **บัญชี Personal ที่ใช้ผิด** — ใช้บัญชีส่วนบุคคลแทน Dedicated | ความเสี่ยงผูกบุคคล + สิทธิ์เกินจำเป็น | (ก) บัญชี Dedicated ที่มีเฉพาะบทบาท Partner Admin (Least Privilege) [14] · (ข) ห้ามใช้บัญชี Admin อื่น | [2][3] — บทบาท Partner Admin |
| R9 | **ข้อมูลรั่วจาก DB กลาง** — ez-mpcs เก็บข้อมูล Partner ไว้ให้ Stakeholder ดู | ถ้า DB หลุด = ข้อมูล Partner รั่ว | (ก) Encryption at Rest ของ DB · (ข) Access Control ระดับ Stakeholder · (ค) ไม่เก็บ Credentials ใน DB (แยก Store) | — |

### 5.2 สิ่งที่ **ห้ามทำ** (สรุปจากหลักฐาน)

1. ❌ **Hardcode รหัสผ่าน/TOTP Seed ในโค้ดหรือ Config ที่ Commit** [9][16][18]
2. ❌ **Login ใหม่ทุกครั้งที่รัน** (เพิ่มความเสี่ยงถูกบล็อก + MFA prompts ซ้ำ) [9]
3. ❌ **ใช้บัญชีส่วนบุคคลของ Staff** แทน Dedicated Account [14]
4. ❌ **ปิด MFA / ยกเว้น CA โดยไม่คุยกับทีม Security** [10][19]
5. ❌ **เก็บ Session File เป็น Plain Text / ใน Repo** [9][16]
6. ❌ **ใช้ AADInternals ใน Production** — เป็นเครื่องมือ Security Research (MITRE S0677) [21] — ใช้เป็นหลักฐานการมีอยู่ของ API เท่านั้น

---

## 6. Open Questions (OQ-C) — รอเจ้าของ/ProductLead/IT ตัดสิน

| # | คำถาม | ทางเลือก | ข้อดี/ข้อเสีย | ผู้ตัดสินใจ |
|---|---|---|---|---|
| **OQ-C1** | RPA รันที่ไหน? (กระทบตัวเก็บ Secret โดยตรง) | (ก) Azure VM · (ข) Windows On-prem · (ค) Cloud ภายนอก | (ก) → Key Vault · (ข) → DPAPI · (ค) ต้องประเมินนโยบายข้อมูล | เจ้าของ + IT |
| **OQ-C2** | บัญชี RPA เป็นบัญชีอะไร + บทบาทใคร | (ก) Dedicated Service Account ขององค์กร (แนะนำ) · (ข) บัญชีส่วนบุคคลที่มีบทบาท Partner Admin อยู่แล้ว | (ก) ถูกต้องตามหลัก Least Privilege แต่ต้องให้ IT สร้าง + กำหนด MFA · (ข) เร็วแต่เสี่ยง (R7/R8) | เจ้าของ + IT |
| **OQ-C3** | MFA method ของบัญชี RPA เป็นแบบไหน | (ก) TOTP (Microsoft Authenticator) → ทางเลือก (ข) ได้ · (ข) Push Notification → ต้อง Human-in-the-loop (ทางเลือก ค) · (ค) FIDO2/Passkey → **Automate ไม่ได้** ต้อง Human ล้วน | (ก) ยืดหยุ่นสุด · (ข) ปลอดภัยแต่ต้องมีคน · (ค) Automate ไม่ได้เลย | IT (ขึ้นกับ Policy องค์กร) |
| **OQ-C4** | Secret Store ตัวไหน | (ก) Azure Key Vault (ถ้า Azure) · (ข) Windows DPAPI (ถ้า On-prem) · (ค) HashiCorp Vault (ถ้ามีอยู่) · (ง) ยังไม่ตัดสินใจ | ขึ้นกับ OQ-C1 — ดู §4.2 | เจ้าของ + IT (หลัง OQ-C1) |
| **OQ-C5** | ใครเป็น Operator ทำ MFA เมื่อ Session หมด + สำรองได้ไหม | (ก) 1 คน + Runbook · (ข) 2 คน (แนะนำ — ลด R7) | (ข) ปลอดภัยกว่าแต่ต้องมีคน 2 คน | เจ้าของ |
| **OQ-C6** | จะยอมรับความเสี่ยง R6 (ถูกบล็อก/Terms) หรือไม่ หรือต้องขอความชัดเจนจาก Microsoft ก่อน | (ก) ยอมรับ + มีแผนสำรอง (แนะนำ — ตรงการตัดสินใจเจ้าของ Item #73) · (ข) ขอความชัดเจนจาก Microsoft ก่อน | (ก) ไปต่อได้เร็ว · (ข) ปลอดภัยกว่าแต่รอ | เจ้าของ (ตัดสินใจหลักแล้วใน #73 — ยืนยันซ้ำ) |
| **OQ-C7** | Audit/Logging ระดับไหนที่องค์กรต้องการสำหรับ Secret + Session | (ก) เบา (Log การใช้งาน Secret) · (ข) เต็ม (Audit ทุกการเข้าถึง + Alert ผิดปกติ) | (ข) ปลอดภัยกว่าแต่เพิ่มงาน | ทีม Security |

---

## 7. Unknown / Requires Validation

| # | ประเด็น | วิธีตรวจสอบ |
|---|---|---|
| U-C1 | อายุ Session ของ Partner Center Dashboard (นานแค่ไหนก่อนต้อง Re-auth) | ทดสอบจริง (Spike S1 ใน `rpa-tooling-research.md`) |
| U-C2 | Dashboard/Entra มี Bot Detection ที่บล็อก RPA หรือไม่ | Spike S4 |
| U-C3 | MAICPP Terms of Use อนุญาต/ห้าม Automation อย่างไร | อ่านเอกสาร + ถามฝ่ายกฎหมาย |
| U-C4 | Entra Identity Protection ขององค์กร Flag การ Login จาก IP เครื่อง RPA หรือไม่ | ทดสอบกับ IT + ดู Sign-in Logs |
| U-C5 | บทบาท "Microsoft AI Cloud Partner Program partner admin" มีระดับย่อย (Read-only?) หรือต้องให้ Full | ตรวจ บทบาทใน Entra / Partner Center |
| U-C6 | "Persistent browser session" policy ของ Entra เปิดอยู่ในองค์กรหรือไม่ | ถาม IT (กระทบอายุ Session) [15] |

---

## 8. Lead Review Decisions (ProductLead — ลีด - หอยคุง, 2026-12-22)

รีวิวกับไฟล์จริงแล้ว (204 บรรทัด — ตรวจ 4 ทางเลือก MFA, ตาราง Secret Store, ความเสี่ยง R1–R9, "ห้ามทำ" 6 ข้อ, OQ, References ครบ) — **ผ่าน**

| OQ | คำตัดสิน | เหตุผล |
|---|---|---|
| **OQ-C1** (RPA รันที่ไหน) | **ส่งเจ้าของ + IT** (Escalate — เดียวกับ OQ-R1) | กระทบ Secret Store (OQ-C4) |
| **OQ-C2** (บัญชี RPA คืออะไร) | **ส่งเจ้าของ + IT** (Escalate — เดียวกับ OQ-R3) | Least Privilege + ความต่อเนื่อง |
| **OQ-C3** (MFA method) | **ส่ง IT** (Escalate) | ขึ้นกับ Policy องค์กร — TOTP/Push/FIDO2 กระทบทางเลือกจัดการ โดยตรง |
| **OQ-C4** (Secret Store) | **เลื่อนตาม OQ-C1** | ขึ้นกับที่รัน RPA — ยังไม่ตัดสินใจ |
| **OQ-C5** (Operator + สำรอง) | **ส่งเจ้าของ** (Escalate) | คำแนะนำ (ข) 2 คน ลด R7 — แต่เป็นประเด็นองค์กร |
| **OQ-C6** (ยอมรับความเสี่ยง R6) | **ส่งเจ้าของ (ยืนยันซ้ำ)** | เจ้าของตัดสินใจ RPA ล้วนแล้วใน #73 — ขอการยืนยันซ้ำเพราะ R6 (ถูกบล็อก/Terms) มีผลถาวร |
| **OQ-C7** (Audit/Logging ระดับ) | **ส่งทีม Security** (Escalate) | ขึ้นกับนโยบายองค์กร |

**ข้อสรุปที่รับเข้า Blueprint:**
1. **ทางเลือก (ก) Persistent Profile/storageState + Human-in-the-loop** = สมมติฐานทางเทคนิคหลัก (สอดคล้อง OQ-R2 ในเอกสารคู่กัน)
2. **"ห้ามทำ" 6 ข้อ (§5.2)** = ข้อจำกัดทางออกแบบที่ Phase 2 (Requirements) + Phase 5 (Architecture) ต้องปฏิบัติตาม
3. **U-C1–U-C6** = เงื่อนไข Spike/IT ตรวจสอบก่อน Implement

---

## 9. แหล่งอ้างอิง (References)

[1] Microsoft Learn — The impact of MFA on Azure PowerShell in automation scenarios ("MFA requirements prevent you from using Microsoft Entra user identities for authentication in automation scenarios"): https://learn.microsoft.com/en-us/powershell/azure/authenticate-mfa?view=azps-17.1.0
[2] Microsoft Learn — Introduction to the Solutions Partner Program (บทบาท Microsoft AI Cloud Partner Program partner admin): https://learn.microsoft.com/en-us/partner-center/membership/introduction-to-pcs
[3] Feasibility Report (`00-feasibility/feasibility-report.md`, Item #73) — API ทางการไม่ครอบคลุม; Dashboard ต้องการ User Login
[4] Microsoft Learn — What is Azure Key Vault? (Cloud service for secrets/keys/certificates): https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts
[5] DeployOpen — HashiCorp Vault vs Azure Key Vault (Soft delete + Purge protection 7–90 วัน, Limits 4,000 transactions/vault/10 วิ, Restore จำกัด Subscription/Geography): https://deployopen.com/alternatives/secrets-management/hashicorp-vault/vs-azure-key-vault
[6] Microsoft Learn — Key encryption at rest in Windows and Azure using ASP.NET Core (Windows DPAPI — CryptProtectData, ผูกเครื่อง, เหมาะกับข้อมูลที่ไม่อ่านนอกเครื่อง): https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-encryption-at-rest?view=aspnetcore-10.0
[7] AKeyless — Azure Key Vault vs HashiCorp Vault (Vault: cloud-agnostic, dynamic secrets, self-hosted, BSL 2023): https://www.akeyless.io/blog/blog-azure-key-vault-vs-hashicorp-vault
[8] Microsoft Learn — Plan Conditional Access (Service accounts noninteractive; replace with managed identities): https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access
[9] Scrapeless — Web Authentication in Browser Automation ("Session files are credentials", reuse approved session, operator completes MFA): https://www.scrapeless.com/en/blog/browser-automation-authentication
[10] Microsoft Learn — Plan Your Conditional Access Deployment (Service accounts / Service principals; replace with managed identities): https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access
[11] NHSmail Support — Unattended RPA FAQ ("Integrating unattended RPA with MFA that uses an authenticator app is not feasible"): https://support.nhs.net/knowledge-base/unattended-robotic-process-automation-frequently-asked-questions-faqs
[12] Eased — How should a browser agent handle two-factor authentication? (Ranked options: Official API > person approves > service account + TOTP from secrets manager): https://eased.ai/blog/two-factor-authentication-browser-agents
[13] NIST SP 800-63B — Session Management (Session secrets SHOULD NOT be persistent; cookies SHALL NOT be used instead of authentication except AAL2 reauth): https://pages.nist.gov/800-63-4/sp800-63b/session/
[14] Microsoft Learn — Solutions Partner FAQs (บทบาท + การเข้าถึง): https://learn.microsoft.com/en-us/partner-center/membership/solutions-partner-faq
[15] Microsoft Learn — Entra MFA prompts and session lifetime ("Stay signed in?" persistent cookie; Persistent browser session policy): https://learn.microsoft.com/en-us/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime
[16] Playwright Official — Authentication (storageState = cookies + localStorage + IndexedDB, ไม่รวม sessionStorage; state file = sensitive, อย่า Commit): https://playwright.dev/docs/auth
[17] NHS England Digital — Secure authentication for RPA (TOTP key must be in secure vault, only accessible to OTP-generating process; Windows Hello for Robots): https://digital.nhs.uk/services/care-identity-service/registration-authority-users/registration-authority-help/secure-authentication-for-robotic-process-automation
[18] Eased — Two-factor authentication for browser agents (TOTP seed is a long-lived secret; keep out of model/automation; log every call): https://eased.ai/blog/two-factor-authentication-browser-agents
[19] Appian — Handle Multi-Factor Authentication (RPA): Authy web interface, Google Authenticator extension, API bypass, disable MFA for service accounts (ต้องจำกัดทางอื่น): https://docs.appian.com/suite/help/26.6/rpa-9.24/handling-multi-factor-authentication.html
[20] ServiceNow — Create an MFA authenticator in RPA Hub (TOTP for unattended robots): https://www.servicenow.com/docs/r/integrate-applications/create-mfa-authenticator-rpa.html
[21] MITRE ATT&CK — AADInternals (Software S0677): https://attack.mitre.org/software/S0677/

---

*จบเอกสาร — 3 ของ 3 · เอกสารคู่กัน: `01-research/rpa-tooling-research.md`, `01-research/dashboard-structure-research.md`*