# Hoose · Backend System

คลังกลางเก็บ blueprint ของระบบหลังบ้านที่ Hoose สร้างไว้ เพื่อหยิบไปใช้ซ้ำตอนสร้างระบบใหม่

สถานะ: **แบบโครง** ยังไม่ลงรายละเอียด · สรุปจากโค้ดบน `main` ของแต่ละ repo ณ 1 ม.ค. 2027

## ระบบที่สร้างไว้แล้ว

| ระบบ | ทำอะไร | Blueprint | โค้ดต้นทาง |
|---|---|---|---|
| QUARK | จัดการงาน ทีม และ AI Agents ใน Workspace | [systems/quark.md](systems/quark.md) | [Hoose-Agentics-Operation-Software](https://github.com/hooseofficial-png/Hoose-Agentics-Operation-Software) |
| GHOLA | สร้าง สอน และให้แอปอื่นเรียก AI Agent | [systems/ghola.md](systems/ghola.md) | [Ghola-Training-Agents-Labs](https://github.com/hooseofficial-png/Ghola-Training-Agents-Labs) |
| Production Platform | วางแผนกองถ่าย รับสมัครทีม และติดตามงานผ่าน LINE | [systems/production-platform.md](systems/production-platform.md) | [Hooseofficialtech](https://github.com/hooseofficial-png/Hooseofficialtech) |

ส่วนที่ใช้ซ้ำได้จากทั้งสามระบบ: [shared/building-blocks.md](shared/building-blocks.md)

## ระบบที่จะสร้างต่อ

| ลำดับ | ระบบ | โครง |
|---|---|---|
| 1 | Agentic Smart Keys · เช็กงานและรายงานอัตโนมัติ | [next/01-agentic-smart-keys.md](next/01-agentic-smart-keys.md) |
| 2 | Training System · สอนและฝึกทีมงานภายใน | [next/02-training-system.md](next/02-training-system.md) |
| 3 | Location Assessment · ประเมินสถานที่และ Traffic | [next/03-location-assessment.md](next/03-location-assessment.md) |

## กติกาของคลังนี้

- เก็บเฉพาะ blueprint ส่วนโค้ดจริงอยู่ใน repo ของแต่ละระบบ
- ไม่เก็บรหัส key หรือข้อมูลลูกค้า ใส่ได้แค่ชื่อตัวแปร
- เพิ่มระบบใหม่โดยคัดลอก [templates/blueprint.md](templates/blueprint.md)
- ระบบใน `next/` ที่สร้างเสร็จแล้ว ให้ย้ายไป `systems/`
