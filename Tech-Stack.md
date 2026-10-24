# Tech Stack

[← กลับ Home](Home)

## ข้อกำหนดขั้นต่ำ
- Android 8.0 (API 26) ขึ้นไป
- ทำงานได้ **ออฟไลน์ 100%** ใน Phase 1
- ขนาดแอปเป้าหมาย < 50 MB (ไม่รวมโมเดล AI)
- รองรับภาษาไทยและอังกฤษ (i18n ตั้งแต่เริ่ม)
- รองรับ Dark/Light mode

## เครื่องมือ (ฟรี/โอเพนซอร์สทั้งหมด)

| ส่วน | เครื่องมือ | ไลเซนส์ | หน้าที่ |
|---|---|---|---|
| Framework | **Flutter** + Dart | BSD-3 | แอปข้ามแพลตฟอร์ม |
| ฐานข้อมูล | **SQLite** + **Drift** | MIT | เก็บข้อมูลในเครื่อง |
| State | **Riverpod** | MIT | จัดการสถานะ |
| Routing | **go_router** | BSD-3 | นำทางหน้าจอ |
| กราฟ | **fl_chart** | MIT | กราฟประวัติ |
| แจ้งเตือน | **flutter_local_notifications** | BSD-3 | เตือนในเครื่อง |
| งานเบื้องหลัง | **workmanager** | MIT | รีเซ็ตเควสต์/เตือน |
| Widget | **home_widget** | BSD-3 | Home Screen Widget |
| แอนิเมชัน | **lottie** / **rive** | MIT | Celebration |
| เสียง | **just_audio** | MIT | เอฟเฟกต์เสียง |
| กล้อง/รูป | **image_picker**, **camera** | BSD-3 | ถ่ายรูปอาหาร/แนบรูป |
| ไฟล์ | **path_provider**, **file_picker**, **share_plus** | BSD/MIT | Export/Import |
| i18n | **intl** + ARB files | BSD-3 | หลายภาษา |
| Test | **flutter_test**, **mocktail** | BSD/MIT | ทดสอบ |

**ทางเลือกอื่น:** React Native + Expo (MIT) ถ้าถนัด JavaScript/TypeScript โครงสร้างฐานข้อมูลและสูตรใช้ได้เหมือนกัน

## เครื่องมือพัฒนา
- **VS Code / VSCodium**, **Android Studio** (ฟรี)
- **Git** + GitHub/Forgejo/GitLab
- **GitHub Actions** (ฟรีสำหรับ repo สาธารณะ) สำหรับ build APK อัตโนมัติ
- **Penpot** (MPL) ออกแบบ wireframe, **Inkscape/Krita** ทำกราฟิก

## โครงสร้างโฟลเดอร์โปรเจกต์

```
awakened/
├── lib/
│   ├── main.dart
│   ├── app/                  # theme, router, constants
│   ├── core/
│   │   ├── engine/           # XP engine, quest engine, streak engine (Pure Dart)
│   │   ├── config/           # xp_config.json, ranks.json, quests.json
│   │   └── utils/
│   ├── data/
│   │   ├── database/         # Drift tables, DAOs
│   │   └── repositories/
│   ├── features/
│   │   ├── home/
│   │   ├── track/            # น้ำ, อาหาร, กิจกรรม
│   │   ├── train/            # workout, pomodoro
│   │   ├── journey/          # journal, mood, calendar, recap
│   │   ├── quests/
│   │   └── profile/
│   ├── services/             # notifications, widget, audio, export
│   └── l10n/                 # th.arb, en.arb
├── assets/
│   ├── config/
│   ├── lottie/
│   ├── sounds/
│   └── fonts/
├── test/
└── docs/
```

ดูต่อ: [Architecture](Architecture) · [Build & Install](Build-and-Install)
