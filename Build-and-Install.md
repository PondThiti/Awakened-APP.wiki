# สร้างและติดตั้งลงมือถือ

[← กลับ Home](Home)

## ติดตั้งเครื่องมือ (Windows/macOS/Linux)
1. ติดตั้ง **Flutter SDK** จาก flutter.dev
2. ติดตั้ง **Android Studio** (เพื่อให้ได้ Android SDK) แล้วรัน `flutter doctor` ให้ผ่านทุกข้อ
3. เปิดโหมดนักพัฒนาบนมือถือ: ตั้งค่า → เกี่ยวกับโทรศัพท์ → แตะ "หมายเลขรุ่น/Build number" 7 ครั้ง → เปิด **USB debugging** (หรือ **Wireless debugging**)

## สร้างโปรเจกต์
```bash
flutter create --org com.yourname --project-name awakened awakened
cd awakened
flutter pub add drift sqlite3_flutter_libs path_provider path flutter_riverpod go_router \
  fl_chart flutter_local_notifications workmanager intl lottie just_audio image_picker \
  share_plus file_picker local_auth
flutter pub add --dev drift_dev build_runner flutter_test mocktail
```
> ชื่อแพ็กเกจ/เวอร์ชันอาจเปลี่ยน ให้ตรวจที่ pub.dev ก่อนใช้งานจริง

## รันบนมือถือ (ระหว่างพัฒนา)
```bash
flutter devices          # ตรวจว่าเห็นมือถือ
flutter run              # รันแบบ debug (Hot Reload)
```

## สร้างไฟล์ APK สำหรับติดตั้งจริง
```bash
# 1) สร้าง keystore สำหรับเซ็นแอป (ทำครั้งเดียว เก็บไฟล์และรหัสผ่านไว้ให้ดี ห้ามหาย)
keytool -genkey -v -keystore ~/awakened-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias awakened

# 2) ตั้งค่า android/key.properties (อย่า commit ลง Git)
#    storePassword=...
#    keyPassword=...
#    keyAlias=awakened
#    storeFile=/path/to/awakened-release.jks

# 3) แก้ android/app/build.gradle ให้อ่าน key.properties (ดูเอกสาร Flutter: Build and release an Android app)

# 4) สร้าง APK (แยกตามสถาปัตยกรรม ไฟล์เล็กกว่า)
flutter build apk --release --split-per-abi
# ผลลัพธ์อยู่ที่ build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

## ติดตั้ง APK ลงมือถือ

**วิธี A: ผ่านสาย (ADB)**
```bash
adb install -r build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

**วิธี B: ส่งไฟล์เข้ามือถือ** (สาย USB / Google Drive / Syncthing / แชร์ใกล้ตัว) แล้วเปิดไฟล์ในมือถือ → อนุญาต "ติดตั้งแอปจากแหล่งที่ไม่รู้จัก" ให้แอปที่ใช้เปิดไฟล์ → ติดตั้ง

## ช่องทางเผยแพร่ (ถ้าต้องการแจกจ่าย)

| ช่องทาง | ค่าใช้จ่าย | หมายเหตุ |
|---|---|---|
| ส่งไฟล์ APK เอง | ฟรี | อัปเดตเองด้วยมือ |
| **F-Droid** | ฟรี | ต้องเป็นโอเพนซอร์ส และไม่ใช้ไลบรารีปิด (ตรวจ dependencies) |
| GitHub Releases | ฟรี | แจก APK + Changelog |
| Google Play | ค่าสมัครครั้งเดียว 25 USD | ต้องมี Privacy Policy |
| Apple App Store | 99 USD/ปี + ต้องใช้ macOS | ทำทีหลังได้ |

## Build อัตโนมัติด้วย GitHub Actions (ตัวเลือก)

สร้างไฟล์ `.github/workflows/build.yml` ให้รัน `flutter test` และ `flutter build apk` ทุกครั้งที่ push แล้วอัปโหลด APK เป็น Artifact (ฟรีสำหรับ repo สาธารณะ)

## เอกสารอ้างอิงที่ควรอ่านเพิ่ม
- เอกสาร Flutter: *Build and release an Android app*
- เอกสาร Drift (drift.simonbinder.eu)
- เอกสาร Android: *Foreground services*, *Notification runtime permission*
- Open Food Facts: *Data & API* และเงื่อนไข ODbL
- PDPA ประเทศไทย (สำหรับการเผยแพร่จริง)
