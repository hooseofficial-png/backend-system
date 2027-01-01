# QUARK

แพลตฟอร์มที่ AI Agents หลายตัวทำงานร่วมกันใน Workspace โดยคนเป็นผู้ควบคุมและอนุมัติ

- **โค้ด:** [Hoose-Agentics-Operation-Software](https://github.com/hooseofficial-png/Hoose-Agentics-Operation-Software)
- **สถานะ:** กำลังพัฒนา มีบางส่วนขึ้น production แล้ว ดู [TASKS.md](https://github.com/hooseofficial-png/Hoose-Agentics-Operation-Software/blob/main/TASKS.md)
- **สรุปจาก:** `ecdf7f1` · 26 ธ.ค. 2026

## ภาพรวม

```mermaid
flowchart LR
  U[ผู้ใช้] --> API[API · ตรวจ session และสิทธิ์ Workspace]
  API --> BR[Brain · จอง credits และเรียก AI]
  BR --> C[Claude API]
  API --> DB[(Postgres)]
  API --> CON[แอปที่เชื่อม · OAuth / MCP]
  EXT[ระบบภายนอก] -->|Webhook| API
```

## เทคโนโลยี
Next.js 16 · TypeScript · Postgres (Neon) · Vercel · Claude API · Resend

## โมดูลหลัก

| โมดูล | หน้าที่ | ที่อยู่ในโค้ด |
|---|---|---|
| บัญชี | สมัคร เข้าสู่ระบบ ยืนยันอีเมล ลืมรหัส | `lib/auth.ts`, `server/src/account.ts` |
| Workspace และสมาชิก | สิทธิ์ ลิงก์เชิญ Party Code | `server/src/members.ts`, `space.ts` |
| Brain | ทางหลักที่เรียก Claude พร้อมจองและคืน credits | `server/src/brain.ts` |
| Office | สั่งงาน Agents ทีละห้อง ประชุมทีม | `server/src/office.ts`, `batch.ts` |
| ผู้ช่วยกลาง | อ่าน Workspace แล้วเสนอการแก้ให้คนอนุมัติ | `server/src/pilot.ts` · [รายละเอียด](quark-assistant.md) |
| ผลงาน | เก็บทุกรอบถาวร ส่งออก PDF และ PowerPoint | `server/src/outcomes.ts`, `export/` |
| ไฟล์ | ตรวจชนิดและเข้ารหัสก่อนเก็บ | `server/src/files.ts` |
| การเชื่อมต่อ | OAuth, MCP และ Webhook เข้า | `lib/oauth.ts`, `mcp.ts`, `connect.ts` |
| Agent Keys | นำ Agent จาก GHOLA เข้ามาใช้ด้วย key | `server/src/agentkeys.ts` |
| ยามและปัญหา | Passcode และรายการสิ่งที่ล้มเหลว | `server/src/guard.ts`, `problems.ts` |
| ค่าระบบรายเดือน | อ่านใบเสร็จจาก Gmail และ Webhook | `server/src/subs.ts`, `receipts.ts` |

## กลุ่มข้อมูล
ตารางขึ้นต้น `eco_` · โครงสร้างอยู่ใน `server/sql/`

- **บัญชี:** `users` `accounts` `user_sessions` `auth_tokens` `profiles`
- **Workspace:** `workspaces` `members` `party` `presence` `app_state`
- **AI และ credits:** `plans` `ai_actions` `ai_calls` `ai_batches` `ai_settings`
- **งานและผลงาน:** `office_jobs` `asset_jobs` `outcomes` `outcome_rounds` `files`
- **การเชื่อมต่อ:** `sources` `source_items` `oauth_tokens` `agent_keys`
- **การอนุมัติ:** `pilot_access` `pilot_actions`

ไฟล์ `002_rnd_draft.sql` เป็นร่าง R&D ที่ระบุในไฟล์เองว่ายังไม่ใช้จริง

## API
`/api/auth` · `/api/members` · `/api/ai` · `/api/office` · `/api/outcomes` · `/api/files` · `/api/sources` · `/api/connectors` · `/api/hook/[token]` · `/api/agent-keys` · `/api/pilot` · `/api/problems` · `/api/subs`

## การเชื่อมต่อภายนอก
- **OAuth:** GitHub, Google, Gmail, Notion, ClickUp, Calendly, Canva, Supabase, Vercel
- **MCP:** Notion, Linear, Supabase, Neon, Sentry, Stripe, Canva, ClickUp

รายชื่อนี้มาจากโค้ด แต่ละเจ้าต้องลงทะเบียนแอปหรืออนุญาตก่อนใช้ ยังไม่ได้ทดสอบครบทุกเจ้า

## สิทธิ์และความปลอดภัย
- ตรวจผู้ใช้และสิทธิ์ Workspace ที่ server
- token ภายนอกเข้ารหัส AES-256-GCM · รหัสผ่านเก็บเป็น scrypt
- ผู้ช่วยกลางเขียนข้อมูลได้เมื่อคนอนุมัติ

## งานเบื้องหลัง
ส่งงานใหญ่ผ่าน Claude Batch API · ยังไม่มีตัวตั้งเวลา งานเดินต่อเมื่อมีคนเปิดหน้า ตาม [เอกสารร่าง Phase C](https://github.com/hooseofficial-png/Hoose-Agentics-Operation-Software/blob/main/docs/agent-tools-automation.md)

## ส่วนที่หยิบไปใช้ซ้ำได้
Brain และ credits · Agent Keys · OAuth/MCP · Webhook กันซ้ำ · การอนุมัติ · ส่งออกไฟล์

## ยังขาด
- ตัวรันเบื้องหลัง และสิทธิ์ราย Agent (เป็นแบบร่าง)
- ระบบชำระเงิน
- ยังมีโค้ดและตาราง GHOLA รุ่นเดิมอยู่ใน repo นี้
