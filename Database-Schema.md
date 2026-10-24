# Database Schema

[← กลับ Home](Home)

ใช้ SQLite (ผ่าน Drift) เก็บเวลาเป็น **UTC epoch (มิลลิวินาที)** และเก็บ `tz_offset_min` ไว้ใช้แสดงผลตามวันท้องถิ่น

## ER ภาพรวม
```
user_profile 1──* xp_event
user_profile 1──* activity ──(0..1)── meal_detail / workout_detail / focus_detail
user_profile 1──* quest_instance *──1 quest_template
user_profile 1──* journal_entry ──* mood_entry (optional link)
user_profile 1──* training_plan_day
user_profile 1──* achievement_unlock *──1 achievement
user_profile 1──* streak_log
```

## ตาราง (SQL อ้างอิง)

```sql
-- โปรไฟล์ (มีแถวเดียวใน Phase 1)
CREATE TABLE user_profile (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  display_name TEXT NOT NULL DEFAULT 'Player',
  total_xp INTEGER NOT NULL DEFAULT 0,
  water_goal_ml INTEGER NOT NULL DEFAULT 2000,
  weekly_goal_days INTEGER NOT NULL DEFAULT 4,
  week_start_day INTEGER NOT NULL DEFAULT 1,      -- 1=จันทร์
  longest_streak INTEGER NOT NULL DEFAULT 0,
  freeze_tokens INTEGER NOT NULL DEFAULT 1,
  language TEXT NOT NULL DEFAULT 'th',
  theme TEXT NOT NULL DEFAULT 'system',
  sound_enabled INTEGER NOT NULL DEFAULT 1,
  reduce_effects INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL
);

-- กิจกรรมทุกประเภท (Activity Log)
CREATE TABLE activity (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  type TEXT NOT NULL,            -- water|meal|workout|focus|custom|rest
  title TEXT,
  value REAL,                    -- ml / นาที / ฯลฯ
  unit TEXT,
  note TEXT,
  occurred_at INTEGER NOT NULL,
  tz_offset_min INTEGER NOT NULL DEFAULT 0,
  is_backfilled INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL,
  deleted_at INTEGER             -- soft delete
);
CREATE INDEX idx_activity_time ON activity(occurred_at);
CREATE INDEX idx_activity_type ON activity(type, occurred_at);

CREATE TABLE meal_detail (
  activity_id INTEGER PRIMARY KEY REFERENCES activity(id) ON DELETE CASCADE,
  meal_slot TEXT NOT NULL,       -- breakfast|lunch|dinner|snack
  calories_est REAL,
  calories_min REAL,
  calories_max REAL,
  protein_g REAL, carbs_g REAL, fat_g REAL,
  is_estimate INTEGER NOT NULL DEFAULT 1,
  source TEXT NOT NULL DEFAULT 'manual',   -- manual|scan|database
  confidence REAL,               -- 0..1 (เฉพาะ scan)
  photo_path TEXT
);

CREATE TABLE workout_detail (
  activity_id INTEGER PRIMARY KEY REFERENCES activity(id) ON DELETE CASCADE,
  workout_type TEXT NOT NULL,    -- strength|cardio|stretch|walk|run|bike|other
  duration_sec INTEGER,
  distance_m REAL,
  feeling INTEGER,               -- 1..5
  plan_day_id INTEGER
);

CREATE TABLE workout_set (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  activity_id INTEGER NOT NULL REFERENCES activity(id) ON DELETE CASCADE,
  exercise_name TEXT NOT NULL,
  set_index INTEGER NOT NULL,
  reps INTEGER NOT NULL,
  rest_sec INTEGER
);

CREATE TABLE focus_detail (
  activity_id INTEGER PRIMARY KEY REFERENCES activity(id) ON DELETE CASCADE,
  task_name TEXT,
  focus_sec INTEGER NOT NULL,
  planned_sec INTEGER NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0
);

-- ตัวบันทึก XP (Ledger — ไม่แก้ไข เพิ่มอย่างเดียว)
CREATE TABLE xp_event (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  amount INTEGER NOT NULL,
  source_type TEXT NOT NULL,     -- activity|quest|milestone|bonus
  source_id INTEGER,
  reason_key TEXT NOT NULL,
  config_version INTEGER NOT NULL,
  occurred_at INTEGER NOT NULL
);
CREATE INDEX idx_xp_time ON xp_event(occurred_at);

-- Quest
CREATE TABLE quest_template (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,            -- daily|weekly|milestone|personal
  category TEXT NOT NULL,
  title_th TEXT NOT NULL, title_en TEXT NOT NULL,
  condition_json TEXT NOT NULL,
  reward_xp INTEGER NOT NULL,
  is_custom INTEGER NOT NULL DEFAULT 0,
  is_active INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE quest_instance (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  template_id TEXT NOT NULL REFERENCES quest_template(id),
  period_start INTEGER NOT NULL,
  period_end INTEGER NOT NULL,
  progress REAL NOT NULL DEFAULT 0,
  target REAL NOT NULL,
  status TEXT NOT NULL DEFAULT 'available',
  completed_at INTEGER
);
CREATE INDEX idx_quest_period ON quest_instance(period_start, status);

-- แผนออกกำลังกาย
CREATE TABLE training_plan_day (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  weekday INTEGER NOT NULL,      -- 1..7
  day_type TEXT NOT NULL,        -- upper|lower|full|cardio|stretch|rest
  note TEXT
);

-- Journal / Mood
CREATE TABLE journal_entry (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  entry_date TEXT NOT NULL,      -- 'YYYY-MM-DD' ตามเวลาท้องถิ่น
  title TEXT,
  body TEXT NOT NULL,
  category TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
CREATE INDEX idx_journal_date ON journal_entry(entry_date);

CREATE TABLE mood_entry (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  mood_level INTEGER NOT NULL,   -- 1..7
  note TEXT,
  tags TEXT,                     -- JSON array
  occurred_at INTEGER NOT NULL
);

-- ความสำเร็จ / Streak
CREATE TABLE achievement (
  id TEXT PRIMARY KEY, title_th TEXT, title_en TEXT,
  description TEXT, icon TEXT, category TEXT
);
CREATE TABLE achievement_unlock (
  achievement_id TEXT PRIMARY KEY REFERENCES achievement(id),
  unlocked_at INTEGER NOT NULL
);
CREATE TABLE streak_log (
  day TEXT PRIMARY KEY,          -- 'YYYY-MM-DD'
  status TEXT NOT NULL           -- active|rest|frozen|missed
);
```

## ตารางเพิ่มเติมจากแบบสอบถาม Onboarding

ตาราง `onboarding_profile` และ `player_stat` (ค่าสถานะ STR/VIT/INT/WIL) อยู่ในเอกสาร Onboarding ดู [Onboarding: การสร้าง Daily Quest](Onboarding-Quest-Generation#โครงสร้างข้อมูล)

## หลักการข้อมูล

- **XP Ledger เป็น append-only:** ยอด `total_xp` = ผลรวม `xp_event.amount` (เก็บค่า cache ไว้ใน `user_profile` แล้วตรวจสอบซ้ำได้)
- **Soft delete** สำหรับกิจกรรม เพื่อไม่ให้ประวัติ XP อ้างอิงข้อมูลที่หายไป
- **Migration:** ใช้ Drift schema versioning ทุกครั้งที่เปลี่ยนตาราง ห้ามลบข้อมูลผู้ใช้เมื่ออัปเดตแอป
- **Backup:** Export เป็น JSON + zip รูป ดู [Privacy & Security](Privacy-and-Security)
