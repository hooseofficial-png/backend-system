# ส่วนประกอบที่ใช้ซ้ำได้

ก่อนสร้างของใหม่ ให้ดูที่นี่ก่อน · ที่อยู่ไฟล์นับจากรากของ repo นั้น

| ส่วนประกอบ | ใช้ทำอะไร | ต้นแบบ |
|---|---|---|
| บัญชีและ session | สมัคร เข้าสู่ระบบ ลืมรหัส | QUARK `lib/auth.ts` · หรือ Supabase Auth แบบ Production |
| Workspace และสิทธิ์ | แบ่งทีม กำหนดว่าใครเห็นอะไร | QUARK `server/src/members.ts` |
| เรียก AI แบบคุมงบ | จอง credits เรียก Claude คืนเมื่อไม่สำเร็จ | QUARK `server/src/brain.ts` |
| Agent Key | ให้ซอฟต์แวร์อื่นเรียก Agent ด้วย key | GHOLA `server/src/api.ts` · QUARK `server/src/agentkeys.ts` |
| Webhook เข้า | รับเหตุการณ์และกันข้อมูลซ้ำ | QUARK `app/api/hook/[token]`, `server/src/hookkey.ts` |
| ตรวจลายเซ็น Webhook | ยืนยันว่าผู้ส่งเป็นตัวจริง | Production `lib/line.ts`, `app/api/clickup/webhook` |
| เชื่อมแอปภายนอก | OAuth และ MCP พร้อมเข้ารหัส token | QUARK `lib/oauth.ts`, `mcp.ts`, `seal.ts` |
| คนอนุมัติก่อนทำ | AI เสนอ คนกดยืนยัน | QUARK `server/src/pilot.ts` · [เจ้าชมพู](../systems/quark-assistant.md) |
| ตัวตั้งเวลา | งานที่ต้องเดินเองแม้ไม่มีคนเปิดเว็บ | Production `app/api/line/followups` |
| แจ้งเตือนและรายงาน | ส่ง LINE รายคนหรือรายกลุ่ม | Production `lib/line.ts`, `line-groups.ts` |
| บอต AI ใน LINE | คุยกับทีม ทำตามขั้นตอน ส่งต่อให้คน | Production `lib/line-agent.ts` · [blueprint](../systems/line-oa-ai-bot.md) |
| รหัสเข้าร่วม | เข้าห้องหรือโปรเจกต์ด้วยรหัส | Production `lib/party.ts` · QUARK `app/api/party/join` |
| สอบและให้คะแนน | ออกข้อสอบ ตรวจ เก็บผล | GHOLA `server/src/train.ts` |
| อ่านเว็บอย่างปลอดภัย | ดึงหน้าเว็บสาธารณะ กันที่อยู่ภายใน | QUARK `lib/fetchsafe.ts` |
| ส่งออกไฟล์ | PDF และ PowerPoint | QUARK `server/src/export/` |

## กติกาที่ทุกระบบควรใช้ร่วมกัน

1. AI เสนอ คนอนุมัติ
2. สิทธิ์และเงินตรวจที่ server หรือฐานข้อมูล ไม่เชื่อหน้าจอ
3. แต่ละระบบมีฐานของตัวเอง คุยกันผ่าน API
4. ความลับอยู่ใน environment ของ server เท่านั้น
5. ปิดบังข้อมูลส่วนตัวก่อนส่งให้ AI
