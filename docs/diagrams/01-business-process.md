# 01 — Business process (As-Is / To-Be)

Ops Center คือหน้า runbook แบบตัวอย่างที่ทำงานในเบราว์เซอร์ล้วน มี runbook ตัวอย่างสามชุด (release, content handoff, weekly review) ให้เลือก โฟกัสทีละขั้น ติ๊กขั้นตอน และรีเซ็ตพร้อม Undo โดยเก็บผลติ๊กใน localStorage ไม่มี API route และไม่เชื่อมระบบจริงใด ๆ

Last reviewed: 2026-11-28 · commit `937a8e9`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  V["Visitor opens page"] --> LOAD["local store reads localStorage ops-center-checks-v1"]
  LOAD --> OK{"saved checks valid?"}
  OK -->|"no"| NONE["no checks yet"]
  OK -->|yes| CHK["saved checks"]
  NONE --> PAGE["choose 1 of 3 hard-coded runbooks (lib/ops.ts), focus one step"]
  CHK --> PAGE
  PAGE --> STEP["Check and move on: check step, focus next open step; last open step: Check final step, focus stays"]
  STEP --> STATUS["status card: In progress until all steps checked, then Clear to close"]
  STEP --> WRITE["write whole set of checks to localStorage"]
  PAGE --> RESET["Reset runbook"]
  RESET --> WRITE
  RESET --> UNDO["Undo toast 8 s, counts down only while focus is outside it"]
  UNDO --> WRITE
  WRITE -->|"storage full or blocked"| MEM["in memory only, a notice says so"]
  OTHER["another tab saves"] -->|"storage event: in-memory checks replaced by the saved ones (a tick that failed to save here can be lost)"| PAGE
  PAGE -.->|"runtime error"| SENTRY["Sentry: errors only; scrub drops request, user, breadcrumbs, extra, strips URL queries; off when DSN unset"]
  PAGE --> SEO["robots.ts + sitemap.ts: canonical https://ops.bookchaowalit.com"]
```

Sources: `app/page.tsx`, `components/runbook.tsx`, `lib/ops.ts`, `lib/local-store.ts`, `lib/site.ts`, `app/robots.ts`, `app/sitemap.ts`, `lib/sentry.ts`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- ไม่มี API route (ไม่มี `/api/mcp`) และ runbook ไม่เชื่อมกับ monitoring หรือ automation จริง (แอปส่งรายงานข้อผิดพลาดไป Sentry ได้เมื่อมี DSN): owner, cadence และขั้นตอนเป็นข้อความตัวอย่าง
- สองแท็บที่ติ๊กพร้อมกันอาจเขียนทับกัน (last write wins) ตาม `PRODUCT.md` §Known limits
- CI (GitHub Actions บน push/PR) แยกจากการ deploy: ไม่มี workflow ที่ deploy
- การ deploy: Vercel Git ผูก repo นี้ push `main` = deploy ตาม `PRODUCT.md` (ไม่ผ่าน CI); commit L2 ของ 2026-10-23 ค้างเพราะ rate limit ของ Vercel [ต้องยืนยัน: ปัจจุบัน production ตรงกับ `main` หรือยัง]

## To-Be (ไม่มีแหล่งที่เขียนไว้)

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | production อาจตามหลัง `main` (deploy ถูกจำกัดโดย Vercel rate limit เมื่อ 2026-10-23) → production ตรงกับ `main` ล่าสุด | decide | owner | `PRODUCT.md` §Live URL and deploy state [ต้องยืนยัน: เช็กใน Vercel] |
| G2 | ไม่มี To-Be ของกระบวนการเขียนไว้ → owner กำหนดเป้าหมาย (ฟีเจอร์/ขอบเขตถัดไป) หรือยืนยันว่า As-Is คือเป้าหมายสุดท้าย | decide | owner | ไม่มีใน `PRODUCT.md` / `README.md` / `specs/` |
