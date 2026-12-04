# Assignment 2: LangGraph (35 คะแนน)

## เป้าหมาย
เข้าใจ State, Node, Edge, Conditional Edge และ tool-calling loop

## โจทย์

```
START -> analyst --(มี tool call)--> tools --> analyst
              \--(ไม่มี)--> writer -> END
```
(ทำ `pricing.py` ให้เสร็จก่อน)

| TODO | สิ่งที่ต้องทำ | คะแนน |
|---|---|---|
| 2.1 | `get_exchange_rate`: คืนข้อความเมื่อไม่พบคู่เงิน | 5 |
| 2.2 | `calculate_import_tax`: จัดการยอดติดลบ | 5 |
| 2.3 | `analyst_node`: system prompt + `llm.bind_tools(...)` | 5 |
| 2.4 | `writer_node`: ไม่มี tool และข้อความสุดท้ายที่ส่งให้ LLM ต้องเป็น `HumanMessage` ที่สรุปผลจาก tools | 10 |
| 2.5 | ประกอบ graph ด้วย `ToolNode` และ `tools_condition` | 8 |
| 2.6 | อธิบายว่า `recursion_limit` ใน `main()` ป้องกันอะไร (เขียนเป็น comment) | 2 |

## เกณฑ์ผ่าน
- `pytest tests/test_langgraph_lab.py` ผ่านทั้งหมด
- รันจริงแล้วเห็นลำดับ analyst, tools, analyst, ..., writer
- ต้องใช้โมเดลที่รองรับ native tool calling

## โบนัส (+5)
- เพิ่ม tool `get_today` แล้วลองถาม "วันนี้วันอะไร" เทียบกับตอนไม่มี tool
- เพิ่ม `MemorySaver` เพื่อให้ถามต่อเนื่องได้

## คำถามท้ายบท
1. `add_messages` ต่างจากการเขียนทับ list อย่างไร
2. ทำไมต้องมี edge จาก `tools` กลับไป `analyst`
