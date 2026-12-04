# Assignment: AI Agents ด้วย CrewAI และ LangGraph

โจทย์เดียวกัน (คำนวณต้นทุนสินค้านำเข้าแล้วเขียนสรุปแจ้งลูกค้า) ทำสองวิธีเพื่อเปรียบเทียบ

| ลำดับ | งาน | ไฟล์ที่แก้ | คะแนน |
|---|---|---|---|
| 0 | Business logic | `pricing.py` | 20 |
| 1 | [CrewAI](ASSIGNMENT_crewai.md) | `crewai_lab.py` | 35 |
| 2 | [LangGraph](ASSIGNMENT_langgraph.md) | `langgraph_lab.py` | 35 |
| 3 | รายงานเปรียบเทียบ (ครึ่งหน้า) | `REPORT.md` | 10 |

## ติดตั้ง

```bash
cd assignments
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env   # ใส่ค่าของตัวเอง ห้าม commit
```

## ตรวจงาน (ไม่ต้องมี API key)

```bash
pytest tests/test_pricing.py
pytest tests/test_crewai_lab.py
pytest tests/test_langgraph_lab.py
```

## รันกับ LLM จริง

```bash
python crewai_lab.py
python langgraph_lab.py
```

## กติกา
- ห้ามเขียน API key ลงในโค้ด
- ห้ามแก้ไฟล์ใน `tests/`
- ใส่ type hint ทุก function

## รายงาน (Assignment 3)
เปรียบเทียบสองแบบในหัวข้อ: การควบคุมลำดับการทำงาน, การส่งข้อมูลระหว่าง agent, ความง่ายในการ test และ debug, และจะเลือกอะไรเมื่อไร

## สำหรับผู้สอน
เฉลยอยู่ใน `solutions/` (ลบออกก่อนแจกผู้เรียน) ตรวจเฉลยด้วย `LAB_TARGET=solution pytest tests`
