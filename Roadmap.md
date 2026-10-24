# Roadmap

[← กลับ Home](Home)

> ระยะเวลาเป็นค่าประมาณสำหรับผู้พัฒนาคนเดียวแบบไม่เต็มเวลา ปรับตามความสะดวกได้ **แต่ละระยะต้องผ่านการทดสอบก่อนเริ่มระยะถัดไป**

## Phase 0 — เตรียมการ (สัปดาห์ที่ 1)
- [ ] ติดตั้ง Flutter, Android Studio, Git
- [ ] สร้าง repo, ตั้งโครงสร้างโฟลเดอร์ ([Tech Stack](Tech-Stack))
- [ ] เขียน `xp_config.json`, `ranks`, `quests` ฉบับแรก
- [ ] วาด wireframe 5 หน้าหลักใน Penpot
- [ ] ตั้งค่า Drift + สร้าง Schema ([Database Schema](Database-Schema))

**ผลลัพธ์:** แอปเปล่าที่รันบนมือถือได้ + Schema พร้อม

## Phase 1 — Core System (สัปดาห์ที่ 2–7)

| สัปดาห์ | งาน | ผลลัพธ์ที่ตรวจสอบได้ |
|---|---|---|
| 2 | XpEngine + LevelEngine + Unit Test | Test ผ่านครบ (เคสเพดาน/ข้ามเลเวล) |
| 2–3 | Activity Log + **ดื่มน้ำ** + Dashboard พื้นฐาน | กดน้ำ → XP ขึ้น → แถบ XP ขยับ ✅ **(Vertical Slice แรก)** |
| 3 | Daily Quest + QuestEngine | เควสต์สำเร็จอัตโนมัติเมื่อทำครบ |
| 4 | บันทึกอาหาร (Manual) + Journal ข้อความ | เพิ่ม/แก้/ลบได้ |
| 5 | Workout (Rep Counter + Timer) + Training Plan พื้นฐาน | จับเวลาต่อเมื่อพับหน้าจอได้ |
| 6 | Pomodoro (เบื้องหลัง + แจ้งเตือน) | จบรอบแล้วได้ XP, ปิดแอปแล้วยังนับต่อ |
| 6 | Rank + Streak + Weekly Consistency | เลื่อน Rank ถูกต้อง, Freeze ทำงาน |
| 7 | Profile, Settings, Export/Import, Celebration ระดับ 1–3 | สำรอง-กู้คืนข้อมูลสำเร็จ |

**Exit Criteria:** ใช้งานเองต่อเนื่อง 7 วันโดยไม่เจอบั๊กร้ายแรง, ข้อมูลไม่หาย, XP ตรงตามสูตร

## Phase 1.5 — ใช้งานจริงและปรับสมดุล (สัปดาห์ที่ 8–9)
- [ ] ใช้เองทุกวัน จดว่ารู้สึกอย่างไร
- [ ] ปรับตัวเลข XP/เพดานจากข้อมูลจริง (แก้ที่ config เท่านั้น)
- [ ] เก็บ Feedback จากเพื่อน 3–5 คน

## Phase 2 — Smart Features (สัปดาห์ที่ 10–16)
1. กราฟประวัติ (fl_chart)
2. Weekly Quest + Milestone Quest + Achievements
3. Mood Tracker + Calendar + Journey Recap
4. Adaptive Personal Plan (Rule-based)
5. ระบบแจ้งเตือนเต็มรูปแบบ
6. Celebration ครบ 4 ระดับ + Lottie
7. อาหาร: ค้นหาฐานข้อมูล → บาร์โค้ด → AI Food Scanner ([Food Scanner](Food-Scanner))
8. App Lock + เข้ารหัสฐานข้อมูล

## Phase 3 — Advanced (สัปดาห์ที่ 17+)
1. Home Screen Widget (4 แบบ)
2. ตรวจจับท่าทางด้วยกล้อง (MediaPipe)
3. วิเคราะห์แนวโน้มพฤติกรรม (เชิงสถิติ ไม่วินิจฉัย)
4. แนบสื่อใน Journal
5. ระบบปลดล็อก Monarch
6. ปรับ Quest ให้เข้ากับผู้ใช้มากขึ้น
7. (ตัวเลือก) ซิงก์ข้ามอุปกรณ์แบบ self-host (PocketBase/Syncthing)

## Checklist เริ่มงาน

### วันนี้ (30–60 นาที)
- [ ] ติดตั้ง Flutter + Android Studio, รัน `flutter doctor`
- [ ] สร้างโปรเจกต์ `awakened` และรันบนมือถือได้ (หน้า Hello World)
- [ ] สร้าง Git repo

### สัปดาห์นี้
- [ ] สร้างไฟล์ `xp_config.json` ([XP, Level, Rank](XP-Level-Rank))
- [ ] สร้าง Drift schema (อย่างน้อย `user_profile`, `activity`, `xp_event`)
- [ ] เขียน `LevelEngine` + Unit Test
- [ ] ทำหน้า Home มีแถบ XP + ปุ่ม "ดื่มน้ำ +250 มล."
- [ ] **ได้ Vertical Slice แรก:** กดปุ่ม → บันทึก → ได้ XP → แถบขยับ → ปิดเปิดแอปข้อมูลยังอยู่

### ก่อนปล่อยให้คนอื่นลอง
- [ ] Export/Import ทำงาน
- [ ] ตรวจไลเซนส์ครบ + หน้าเครดิต
- [ ] ทดสอบบนมือถืออย่างน้อย 2 เครื่อง
- [ ] เขียนข้อความ Disclaimer สุขภาพ + Privacy Policy
