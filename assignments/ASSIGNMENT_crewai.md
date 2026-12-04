# Assignment 1: CrewAI (35 คะแนน)

## เป้าหมาย
เข้าใจ Agent, Task, Tool, Crew และการส่ง context ระหว่าง Task

## โจทย์
ลูกค้าสั่งสินค้าราคา `{amount} {currency}` ให้ทีม 2 agent คำนวณต้นทุนและเขียนสรุป
(ทำ `pricing.py` ให้เสร็จก่อน)

| TODO | สิ่งที่ต้องทำ | คะแนน |
|---|---|---|
| 1.1 | `exchange_rate_tool`: เรียก `get_rate` และคืนข้อความเมื่อไม่พบคู่เงิน (ห้ามปล่อย exception) | 5 |
| 1.2 | `import_tax_tool`: เรียก `calculate_tax` + `format_breakdown` และจัดการยอดติดลบ | 5 |
| 1.3 | Agent สองตัว: analyst (มี 2 tools) และ writer (ไม่มี tool) | 10 |
| 1.4 | Task สองงาน ใช้ `{amount}` `{currency}` และกำหนด `context` ให้งานเขียน | 10 |
| 1.5 | `Crew` แบบ `Process.sequential` | 5 |

## เกณฑ์ผ่าน
- `pytest tests/test_crewai_lab.py` ผ่านทั้งหมด
- รันจริงแล้วยอดรวมของ 500 USD เป็น 20,303.25 บาท

## โบนัส (+5)
เพิ่ม agent ผู้ตรวจทานที่เช็กว่าตัวเลขในอีเมลตรงกับผลคำนวณ (test ที่นับ 2 agent จะไม่ผ่าน ให้ทำในไฟล์แยก)

## คำถามท้ายบท
1. `role`, `goal`, `backstory` มีผลต่อ prompt อย่างไร (ดูจาก log ตอน `verbose=True`)
2. ถ้าไม่กำหนด `context` ใน sequential process จะเกิดอะไรขึ้น
