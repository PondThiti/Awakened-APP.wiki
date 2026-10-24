# สถาปัตยกรรมโค้ด

[← กลับ Home](Home)

## Layers
```
UI (Widgets)  →  Providers (Riverpod)  →  Repositories  →  DAOs (Drift)  →  SQLite
                                   ↓
                              Engines (Pure Dart, ไม่พึ่ง UI/DB)
                      XpEngine · QuestEngine · StreakEngine · RankEngine
```

## Engines (ทดสอบแยกได้)

| Engine | หน้าที่ | Input → Output |
|---|---|---|
| `XpEngine` | คำนวณ XP จากกิจกรรม + กฎเพดาน | (activity, อดีตของวัน, config) → XpResult |
| `LevelEngine` | แปลง total_xp เป็น level/xpInLevel | total_xp → LevelState |
| `RankEngine` | หา Rank + ตรวจเงื่อนไขพิเศษ Monarch | level, achievements → Rank |
| `QuestEngine` | สร้าง/ประเมินความคืบหน้า Quest | (activities, quest) → Progress |
| `StreakEngine` | คำนวณ Streak/Freeze/Weekly | streak_log, plan → StreakState |

## Flow เมื่อบันทึกกิจกรรม (ตัวอย่าง: ดื่มน้ำ)
```
1. ผู้ใช้กดปุ่ม "+250 มล."
2. Repository เขียนแถวใน activity
3. XpEngine ตรวจ: เพดานต่อวัน / Soft Cap / กฎกันซ้ำ → คืน +2 XP
4. เขียน xp_event + อัปเดต total_xp (ใน transaction เดียวกัน)
5. QuestEngine อัปเดตความคืบหน้า → ถ้าสำเร็จ: สร้าง xp_event ของ Quest
6. LevelEngine/RankEngine เทียบกับเดิม → ตรวจ Level Up / Rank Up
7. StreakEngine บันทึกวันนี้เป็น active
8. UI รับเหตุการณ์ → แสดง Celebration ตามระดับ
9. อัปเดต Widget (ถ้าเปิดใช้)
```
ทุกขั้นตอน 2–7 ต้องอยู่ใน **database transaction เดียว** เพื่อไม่ให้ข้อมูลครึ่ง ๆ กลาง ๆ

## การจัดการเวลาและวัน
- "วัน" = ตามเวลาท้องถิ่นของเครื่อง เก็บ offset ไว้กับข้อมูล
- ผู้ใช้เปลี่ยนเขตเวลา/เดินทาง: ไม่คำนวณ Streak ใหม่ย้อนหลัง
- ป้องกันการแก้นาฬิกาเครื่องเพื่อโกง: ไม่ให้ XP กับกิจกรรมที่มีเวลาในอนาคต

ดูโครงสร้างโฟลเดอร์ที่ [Tech Stack](Tech-Stack) · ตารางข้อมูลที่ [Database Schema](Database-Schema)
