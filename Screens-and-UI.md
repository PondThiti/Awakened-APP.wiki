# หน้าจอและ UI/UX

[← กลับ Home](Home)

## โครงสร้างหน้าจอ (Navigation)

แถบนำทางด้านล่าง 5 แท็บ:

| แท็บ | ชื่อ | เนื้อหา |
|---|---|---|
| 1 | **Home** | Dashboard, Rank/Level/XP, Daily Quest, ปุ่มเพิ่มกิจกรรมด่วน |
| 2 | **Track** | บันทึกอาหาร น้ำ กิจกรรมอื่น ๆ, Timeline |
| 3 | **Train** | Rep Counter, Workout Timer, Training Plan, History, Pomodoro |
| 4 | **Journey** | Journal, Mood, Calendar, Recap |
| 5 | **Profile** | Rank, เหรียญตรา, แผนส่วนตัว, ตั้งค่า |

### แผนผังหน้าจอย่อย
```
Home
 ├─ Dashboard (การ์ดปรับแต่งได้)
 ├─ Daily Quest list
 └─ Quick Add (FAB): น้ำ / อาหาร / ออกกำลังกาย / Pomodoro / Journal

Track
 ├─ Water (ปุ่มปริมาณ + กราฟวัน)
 ├─ Food (มื้อเช้า/กลางวัน/เย็น/ของว่าง) ──> Add Food (manual / scan)
 ├─ Other Activity (กิจกรรมกำหนดเอง)
 └─ Timeline (ตัวกรอง/แก้ไข/ลบ)

Train
 ├─ Rep Counter
 ├─ Workout Timer
 ├─ Training Plan (ตารางสัปดาห์)
 ├─ Training History (กราฟ)
 └─ Pomodoro (Focus/Break/History)

Journey
 ├─ Daily Journal (เขียน/ค้นหา/หมวดหมู่)
 ├─ Mood Tracker
 ├─ Calendar View
 └─ Journey Recap (สัปดาห์/เดือน)

Profile
 ├─ Rank & Level card
 ├─ Achievements / Badges
 ├─ Personal Plan
 ├─ Quest Manager (Personal Quest)
 └─ Settings (ภาษา ธีม เสียง การแจ้งเตือน ข้อมูล/ความเป็นส่วนตัว)
```

## UI/UX Guideline

### Design Principles
1. **เร็ว:** บันทึกกิจกรรมที่พบบ่อย (น้ำ) ให้ได้ใน ≤ 2 แตะ
2. **ใช้มือเดียวได้:** ปุ่มหลักอยู่โซนล่างหน้าจอ
3. **ให้กำลังใจ ไม่กดดัน:** สีและถ้อยคำเชิงบวก
4. **อ่านง่าย:** ขนาดตัวอักษรขั้นต่ำ 14sp, คอนทราสต์ผ่าน WCAG AA
5. **ปรับได้:** Dark/Light, ขนาดตัวอักษร, ลดแอนิเมชัน

### ธีมและสไตล์
- แนวทาง: โทนสีเข้มพร้อมสีเน้นเรืองแสง (ฟีล RPG/System Window) แต่ต้องไม่ลดความอ่านง่าย
- สีหลัก (ตัวอย่าง): พื้นหลัง `#0E1220`, การ์ด `#171C2E`, สีเน้น `#5B8CFF` (น้ำเงิน), สำเร็จ `#3DDC97`, เตือน `#FFB84D`
- สีประจำ Rank (ไล่จากเทา → ฟ้า → เขียว → ม่วง → ทอง → แดง → ขาวเรืองแสง)
- ฟอนต์: **Sarabun** หรือ **Noto Sans Thai** (เนื้อหา) + ฟอนต์หัวข้อสไตล์เกมที่รองรับไทย/อังกฤษ (ตรวจไลเซนส์ SIL OFL)

### Component หลัก
- `XpBar` (แถบ XP แบบเคลื่อนไหวนุ่ม)
- `RankBadge` (ตราตาม Rank)
- `QuestCard` (ชื่อ, ความคืบหน้า, XP รางวัล)
- `QuickAddFab` (ปุ่มลอย → เมนูวงกลม/แผ่นล่าง)
- `ActivityTile` (แสดงใน Timeline)
- `StatCard` (การ์ดตัวเลขใน Dashboard)
- `CelebrationOverlay`

### Accessibility
- รองรับ TalkBack (Semantics label ครบ)
- ไม่ใช้สีอย่างเดียวสื่อความหมาย
- ปุ่มสัมผัสขนาด ≥ 48×48 dp
- เคารพ "Remove animations" ของระบบ

### ตัวอย่าง Wireframe (Home)
```
┌──────────────────────────────┐
│  Awakened              ⚙️    │
├──────────────────────────────┤
│  [RankBadge]  E – Dormant    │
│  Lv 7                         │
│  XP ▓▓▓▓▓▓▓░░░  180/220      │
├──────────────────────────────┤
│  Daily Quest        2 / 4 ✓  │
│  ☑ ดื่มน้ำตามเป้า      +20   │
│  ☑ Pomodoro 1 รอบ     +15   │
│  ☐ เขียนไดอารี่        +15   │
│  ☐ ออกกำลังกายตามแผน  +30   │
├──────────────────────────────┤
│  🔥 Streak 5 วัน | สัปดาห์ 3/4│
├───────────┬──────────────────┤
│ 💧 1,250ml │ ⏱ Focus 25 นาที │
│ 🏋 25 นาที │ 🍚 2 มื้อ        │
├───────────┴──────────────────┤
│                         (＋)  │
├──────────────────────────────┤
│ Home Track Train Journey Me  │
└──────────────────────────────┘
```

ดูรายละเอียดฟีเจอร์ของแต่ละหน้า: [ฟีเจอร์](Features)
