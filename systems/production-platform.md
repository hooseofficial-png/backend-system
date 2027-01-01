# Production Platform

ระบบวางแผนงานโปรดักชันของ HOOSE พร้อมรับสมัครทีมและติดตามงานผ่าน LINE OA

- **โค้ด:** [Hooseofficialtech](https://github.com/hooseofficial-png/Hooseofficialtech)
- **สถานะ:** มีโค้ดครบทั้งเว็บ LINE และหลังบ้าน · ยังไม่ได้ตรวจตัวที่ใช้งานจริง
- **สรุปจาก:** `aed16e9` · 20 ธ.ค. 2026

ส่วนบอต LINE แยกไว้ที่ [LINE OA AI Bot](line-oa-ai-bot.md)

## ภาพรวม

```mermaid
flowchart LR
  PM[Producer และแอดมิน] --> WEB[เว็บ]
  CREW[ทีมงานและผู้สมัคร] --> LINE[LINE OA]
  WEB --> API[API]
  LINE -->|Webhook| API
  CU[ClickUp] -->|Webhook| API
  CRON[pg_cron] --> API
  API --> DB[(Supabase)]
  API --> C[Claude API]
  API --> G[Google Calendar และ Calendly]
```

## เทคโนโลยี
Next.js 14 · TypeScript · Supabase (Postgres, Auth, Storage) · Vercel · LINE Messaging API และ LIFF · Claude API · SMTP

## โมดูลหลัก

| โมดูล | หน้าที่ | ที่อยู่ในโค้ด |
|---|---|---|
| โปรเจกต์ | รายละเอียด ทีม เอกสาร ปฏิทิน งบ สรุปผล | `app/p/[id]/`, `lib/domain.ts` |
| สมาชิก | Owner, Editor, Viewer และ Party Code | `lib/party.ts` |
| LINE OA | รับข้อความ ส่งการ์ด ตรวจลายเซ็น | `lib/line.ts`, `line-cards.ts` |
| ผู้ช่วย AI ใน LINE | ตอบและทำงานแทนผู้ใช้ทีละคนด้วย Claude | `lib/line-agent.ts` |
| รับสมัคร | สมัคร สัมภาษณ์ ทดลองงาน ข้อเสนอ เริ่มงาน | `lib/recruit.ts`, `recruit-server.ts` |
| งานตัดต่อ | อ่านงานจาก ClickUp เตือนกำหนดส่ง ประกาศงาน | `lib/editing-engine.ts`, `clickup.ts` |
| สรุปรายวัน | ส่งสรุปงานเข้ากลุ่ม LINE 09:00 | `lib/line-groups.ts` |
| ลาป่วยและลางาน | หางานที่กระทบและจัดการต่อ | `lib/leave.ts` |
| เอกสาร | สรุปโปรเจกต์และหนังสือข้อเสนอเป็น PDF | `lib/pdf.ts`, `letter-pdf.ts` |

## กลุ่มข้อมูล
โครงสร้างอยู่ใน `supabase/migrations/`

- **คน:** `profiles` `hoose_admins` `line_users` และรายชื่อทีมรวม `crew_directory`
- **โปรเจกต์:** `projects` `project_members` `crew_positions` `events` `budgets` `doc_files`
- **LINE:** `line_messages` `line_events` `line_groups` `line_reminders` `line_leaves` `line_documents`
- **หางานและประกาศ:** `open_call_responses` `editing_calls` `announcements`
- **ตั้งค่า:** `app_settings` `google_connections`

## API
`/api/line` · `/api/clickup/webhook` · `/api/admin` · `/api/editor/work` · `/api/google` · `/api/gform/hook` · `/api/offer/[token]` · `/api/calendar/[token]`

## การเชื่อมต่อภายนอก
LINE · ClickUp · Google Calendar · Google Form · Calendly

## สิทธิ์และความปลอดภัย
- สิทธิ์ต่อโปรเจกต์บังคับที่ฐานข้อมูลด้วย RLS
- ตรวจลายเซ็น Webhook ของ LINE และ ClickUp
- ไฟล์อยู่ในพื้นที่ส่วนตัว เปิดผ่านลิงก์ที่หมดอายุ

## งานเบื้องหลัง
Supabase `pg_cron` เรียก `/api/line/followups` ทุกนาที สำหรับติดตามผู้สมัคร เตือนสัมภาษณ์ และส่งสรุปรายวัน

## ส่วนที่หยิบไปใช้ซ้ำได้
LINE OA · ตัวตั้งเวลา · การเตือนงานจาก ClickUp · สรุปรายวัน · ขั้นตอนรับคนเข้าทีม

## ยังขาด
- ไม่มีชุดทดสอบอัตโนมัติใน repo
