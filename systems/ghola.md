# GHOLA

ห้องฝึก AI Agent: สร้าง สอน สอบ แล้วเปิดให้แอปอื่นเรียกผ่าน Agent API

- **โค้ด:** [Ghola-Training-Agents-Labs](https://github.com/hooseofficial-png/Ghola-Training-Agents-Labs)
- **สถานะ:** กำลังพัฒนา README ระบุว่ายังไม่เปิดใช้จริง และเจ้าของสั่งพักไว้ให้ QUARK ไปก่อน (23 ธ.ค. 2026)
- **สรุปจาก:** `1925cc1` · 26 ธ.ค. 2026

## ภาพรวม

```mermaid
flowchart LR
  P[ผู้สร้าง Agent] --> W[เว็บ GHOLA]
  O[แอปอื่น เช่น QUARK] -->|Agent API + key| W
  W --> DB[(Postgres ของ GHOLA)]
  W --> C[Claude API]
  W --> S[Sandbox รันโค้ด]
```

## เทคโนโลยี
Next.js 16 · TypeScript · Postgres (Neon) แยกจาก QUARK · Vercel · Claude API · QuickJS (WASM) · Resend

## โมดูลหลัก

| โมดูล | หน้าที่ | ที่อยู่ในโค้ด |
|---|---|---|
| บัญชี | สมัคร เข้าสู่ระบบ Google session | `server/src/account.ts` |
| เริ่มใช้งาน | เก็บข้อมูลตั้งต้นของผู้ใช้ | `server/src/setup.ts` |
| คลัง Agent | Agent ความรู้ และชุดข้อมูล | `server/src/store.ts` |
| เทรน | ออกข้อสอบ ให้คะแนน ปรับคำสอนเมื่อคะแนนดีขึ้นจริง | `server/src/train.ts` |
| เรียก AI | จอง credits เรียก Claude เก็บต้นทุนจริง | `server/src/claude.ts` |
| Sandbox | รันโค้ดของผู้ใช้แยกจากระบบ | `server/src/sandbox.ts`, `net.ts` |
| Agent API | ให้แอปอื่นเรียกด้วย key | `server/src/api.ts` |

## กลุ่มข้อมูล
ตารางขึ้นต้น `qs_` · โครงสร้างอยู่ใน `server/sql/`

- **บัญชี:** `users` `accounts` `sessions` `profiles` `setup`
- **Agent:** `agents` `knowledge` `codes` `datasets` `dataset_rows`
- **เทรน:** `train_runs`
- **key:** `agent_keys` `key_places`
- **ชุมชน:** `public_agents` `public_datasets` `reactions`
- **AI และ credits:** `plans` `ai_actions` `ai_calls`

## API
- `GET` และ `POST /api/ghola/v1/agent` สำหรับแอปอื่น · [สัญญา API](https://github.com/hooseofficial-png/Ghola-Training-Agents-Labs/blob/main/docs/agent-api.md)
- `/api/ghola/auth` และ `/api/ghola/[...path]` สำหรับหน้าเว็บ

## สิทธิ์และความปลอดภัย
- เปิด RLS ทุกตาราง และเว็บใช้ role ที่แก้โครงสร้างฐานไม่ได้
- key `hoose_ag_` ใช้ฝั่ง server · key `hoose_pk_` ใช้บนเว็บที่กำหนด
- แอปอื่นเข้าได้ทาง Agent API ทางเดียว

## งานเบื้องหลัง
ไม่มีตัวตั้งเวลา การเทรนเดินทีละขั้นตามที่หน้าเว็บสั่ง

## ส่วนที่หยิบไปใช้ซ้ำได้
ระบบ key · วงจรสอบและให้คะแนน · Sandbox · ความรู้และชุดข้อมูล

## ยังขาด
- ยังไม่เปิดใช้จริง
- ฝึก **AI Agent** ไม่ได้ออกแบบมาสอนคน
