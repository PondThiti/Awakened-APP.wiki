<html>
<body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">Welcome to the Awakened Wiki ⚔️</h1><blockquote><p><strong>"Your life is the game. Every day is a level up."</strong></p></blockquote><p>ยินดีต้อนรับสู่หน้าเอกสาร <strong>GitHub Wiki</strong> ของโปรเจกต์ <strong>Awakened — Life RPG</strong> แอปพลิเคชันดูแลสุขภาพและพัฒนาตัวเองแบบ Offline-first ที่เปลี่ยนกิจวัตรประจำวันของคุณให้เป็นการผจญภัยและอัปเลเวลในรูปแบบเกม RPG</p><h2>🧭 สารบัญเอกสาร (Wiki Navigation)</h2><p>เอกสารของโปรเจกต์ถูกแบ่งออกเป็น 5 หมวดหลัก เพื่อให้ค้นหาและอ้างอิงได้ง่าย:</p><ol><li><p><a href="Features-and-UX" title="null"><strong>ฟีเจอร์และแนวทางการออกแบบ (Features &amp; UX)</strong></a></p><ul><li><p>โครงสร้างหน้าจอ 5 แท็บหลัก</p></li><li><p>รายละเอียดระบบบันทึกน้ำ อาหาร การออกกำลังกาย Pomodoro และไดอารี่</p></li><li><p>แนวทาง UI/UX (ธีม System Window) และความเป็นส่วนตัวของข้อมูล</p></li></ul></li><li><p><a href="RPG-Mechanics-and-Formulas" title="null"><strong>ระบบเกม สูตรคำนวณ XP เลเวล และแรงค์ (RPG Mechanics &amp; Formulas)</strong></a></p><ul><li><p>ตาราง XP รายกิจกรรม และระบบป้องกันการปั๊มแต้ม (Daily Soft Cap)</p></li><li><p>สูตรคำนวณเลเวล ลำดับขั้น Rank ทั้ง 8 ระดับ (<code>E – Dormant</code> ถึง <code>Monarch</code>)</p></li><li><p>ค่าสถานะตัวละคร (<code>STR</code>, <code>VIT</code>, <code>INT</code>, <code>WIL</code>) ระบบ Quest และ Streak Freeze</p></li></ul></li><li><p><a href="Onboarding-and-Quest-Generation" title="null"><strong>แบบสอบถามเริ่มต้นและระบบสร้างเควสต์ (Onboarding &amp; Quest Generation)</strong></a></p><ul><li><p>โครงสร้างแบบสอบถาม 4 ช่วง (21 คำถาม) และการปลุกไฟด้วย Interstitial Screen</p></li><li><p>การเลือกสายหลัก 3 สาย และกลยุทธ์รับมือ "บอสใหญ่" 5 รูปแบบ</p></li><li><p>ตรรกะการสุ่มเควสต์รายวัน, Progressive Overload, Comeback Quest และกฎความปลอดภัยตามช่วงวัย</p></li></ul></li><li><p><a href="Architecture-and-Database" title="null"><strong>สถาปัตยกรรมโค้ดและฐานข้อมูล (Architecture &amp; Database)</strong></a></p><ul><li><p>Tech Stack ฟรีและโอเพนซอร์ส (Flutter, Drift, Riverpod)</p></li><li><p>โครงสร้างโฟลเดอร์และการแยก Pure Dart Engines ออกจาก UI</p></li><li><p>โครงสร้างตารางฐานข้อมูล SQLite ฉบับเต็ม</p></li></ul></li><li><p><a href="Roadmap-Build-and-Testing" title="null"><strong>แผนการพัฒนา การสร้าง APK และการทดสอบ (Roadmap, Build &amp; Testing)</strong></a></p><ul><li><p>แผนงานตั้งแต่ Phase 0 ถึง Phase 3</p></li><li><p>วิธีตั้งค่าเครื่องมือ สร้างไฟล์ APK และติดตั้งลงมือถือ Android</p></li><li><p>แผนการทำ Unit Test, การจัดการความเสี่ยง และตารางไลเซนส์</p></li></ul></li></ol><h2>🛡️ หลักการออกแบบ 8 ข้อ (ห้ามละเมิด)</h2><p>ในการพัฒนาและปรับแก้ระบบทุกส่วนของ <strong>Awakened</strong> ต้องยึดหลักการต่อไปนี้เสมอ:</p>
รหัส | หลักการ | ความหมายเชิงระบบ
-- | -- | --
P1 | ไม่ลงโทษ (Non-Punitive) | ห้ามมีฟังก์ชันที่ลดหรือหัก XP, Level หรือ Stats ของผู้ใช้ไม่ว่ากรณีใด
P2 | ยืดหยุ่น (Flexible) | เป้าหมาย ตารางฝึก และเควสต์ทุกอย่างสามารถปรับเปลี่ยนหรือข้ามได้
P3 | โปร่งใส (Transparent) | ค่าประมาณ (เช่น แคลอรีจากภาพถ่าย) ต้องระบุชัดเจนว่าเป็นค่าประมาณและแก้ไขได้
P4 | ส่วนตัว (Private & Local) | ข้อมูลทั้งหมดอยู่ในเครื่องผู้ใช้เป็นหลัก ส่งออก (Export) และลบได้ครบถ้วน
P5 | ปลอดภัย (Safe Habits) | ไม่ให้รางวัลกับการอดอาหาร กินน้อยที่สุด หรือหักโหมออกกำลังกายเกินขีดจำกัด
P6 | แยก Logic ออกจาก UI | สูตร XP และคลังเควสต์อยู่ในไฟล์ JSON config และโมดูล Pure Dart เพื่อปรับสมดุลได้ภายหลัง
P7 | เริ่มง่ายก่อน (Simple First) | ทำระบบพื้นฐานใน Phase 1 ให้เสถียรและใช้งานได้จริงก่อนเพิ่มฟีเจอร์ซับซ้อน
P8 | Rank ไม่ใช่การวัดคุณค่าสุขภาพ | แรงค์แสดงถึงความสม่ำเสมอในการใช้แอป ไม่ใช้เปรียบเทียบว่าใครร่างกายดีกว่าใคร

<h2>🚫 สิ่งที่โปรเจกต์นี้ "ไม่ทำ" (Non-Goals)</h2><ul><li><p>ไม่ทำระบบลีดเดอร์บอร์ดแข่งขันด้านสุขภาพหรือรูปร่างระหว่างผู้ใช้</p></li><li><p>ไม่วินิจฉัยโรค ไม่วิเคราะห์สภาพจิตใจหรือสรุปสาเหตุของอารมณ์แทนผู้เชี่ยวชาญ</p></li><li><p>ไม่ตั้งเป้าแคลอรีต่ำสุดเป็นเงื่อนไขการรับรางวัลในเกม</p></li><li><p>ไม่มีโฆษณา ไม่ฝังตัวติดตาม (Trackers) และไม่ขายข้อมูลผู้ใช้</p></li><li><p>ไม่บังคับสมัครบัญชีออนไลน์เพื่อใช้งานระบบหลัก</p></li></ul><!--EndFragment-->
</body>
</html>Welcome to the Awakened Wiki ⚔️

"Your life is the game. Every day is a level up."

ยินดีต้อนรับสู่หน้าเอกสาร GitHub Wiki ของโปรเจกต์ Awakened — Life RPG แอปพลิเคชันดูแลสุขภาพและพัฒนาตัวเองแบบ Offline-first ที่เปลี่ยนกิจวัตรประจำวันของคุณให้เป็นการผจญภัยและอัปเลเวลในรูปแบบเกม RPG

🧭 สารบัญเอกสาร (Wiki Navigation)

เอกสารของโปรเจกต์ถูกแบ่งออกเป็น 5 หมวดหลัก เพื่อให้ค้นหาและอ้างอิงได้ง่าย:

[ฟีเจอร์และแนวทางการออกแบบ (Features & UX)](https://github.com/PondThiti/Awakened-APP/wiki/Features-and-UX)

โครงสร้างหน้าจอ 5 แท็บหลัก

รายละเอียดระบบบันทึกน้ำ อาหาร การออกกำลังกาย Pomodoro และไดอารี่

แนวทาง UI/UX (ธีม System Window) และความเป็นส่วนตัวของข้อมูล

[ระบบเกม สูตรคำนวณ XP เลเวล และแรงค์ (RPG Mechanics & Formulas)](https://github.com/PondThiti/Awakened-APP/wiki/RPG-Mechanics-and-Formulas)

ตาราง XP รายกิจกรรม และระบบป้องกันการปั๊มแต้ม (Daily Soft Cap)

สูตรคำนวณเลเวล ลำดับขั้น Rank ทั้ง 8 ระดับ (E – Dormant ถึง Monarch)

ค่าสถานะตัวละคร (STR, VIT, INT, WIL) ระบบ Quest และ Streak Freeze

[แบบสอบถามเริ่มต้นและระบบสร้างเควสต์ (Onboarding & Quest Generation)](https://github.com/PondThiti/Awakened-APP/wiki/Onboarding-and-Quest-Generation)

โครงสร้างแบบสอบถาม 4 ช่วง (21 คำถาม) และการปลุกไฟด้วย Interstitial Screen

การเลือกสายหลัก 3 สาย และกลยุทธ์รับมือ "บอสใหญ่" 5 รูปแบบ

ตรรกะการสุ่มเควสต์รายวัน, Progressive Overload, Comeback Quest และกฎความปลอดภัยตามช่วงวัย

[สถาปัตยกรรมโค้ดและฐานข้อมูล (Architecture & Database)](https://github.com/PondThiti/Awakened-APP/wiki/Architecture-and-Database)

Tech Stack ฟรีและโอเพนซอร์ส (Flutter, Drift, Riverpod)

โครงสร้างโฟลเดอร์และการแยก Pure Dart Engines ออกจาก UI

โครงสร้างตารางฐานข้อมูล SQLite ฉบับเต็ม

[แผนการพัฒนา การสร้าง APK และการทดสอบ (Roadmap, Build & Testing)](https://github.com/PondThiti/Awakened-APP/wiki/Roadmap-Build-and-Testing)

แผนงานตั้งแต่ Phase 0 ถึง Phase 3

วิธีตั้งค่าเครื่องมือ สร้างไฟล์ APK และติดตั้งลงมือถือ Android

แผนการทำ Unit Test, การจัดการความเสี่ยง และตารางไลเซนส์

🛡️ หลักการออกแบบ 8 ข้อ (ห้ามละเมิด)

ในการพัฒนาและปรับแก้ระบบทุกส่วนของ Awakened ต้องยึดหลักการต่อไปนี้เสมอ:

รหัส

หลักการ

ความหมายเชิงระบบ

P1

ไม่ลงโทษ (Non-Punitive)

ห้ามมีฟังก์ชันที่ลดหรือหัก XP, Level หรือ Stats ของผู้ใช้ไม่ว่ากรณีใด

P2

ยืดหยุ่น (Flexible)

เป้าหมาย ตารางฝึก และเควสต์ทุกอย่างสามารถปรับเปลี่ยนหรือข้ามได้

P3

โปร่งใส (Transparent)

ค่าประมาณ (เช่น แคลอรีจากภาพถ่าย) ต้องระบุชัดเจนว่าเป็นค่าประมาณและแก้ไขได้

P4

ส่วนตัว (Private & Local)

ข้อมูลทั้งหมดอยู่ในเครื่องผู้ใช้เป็นหลัก ส่งออก (Export) และลบได้ครบถ้วน

P5

ปลอดภัย (Safe Habits)

ไม่ให้รางวัลกับการอดอาหาร กินน้อยที่สุด หรือหักโหมออกกำลังกายเกินขีดจำกัด

P6

แยก Logic ออกจาก UI

สูตร XP และคลังเควสต์อยู่ในไฟล์ JSON config และโมดูล Pure Dart เพื่อปรับสมดุลได้ภายหลัง

P7

เริ่มง่ายก่อน (Simple First)

ทำระบบพื้นฐานใน Phase 1 ให้เสถียรและใช้งานได้จริงก่อนเพิ่มฟีเจอร์ซับซ้อน

P8

Rank ไม่ใช่การวัดคุณค่าสุขภาพ

แรงค์แสดงถึงความสม่ำเสมอในการใช้แอป ไม่ใช้เปรียบเทียบว่าใครร่างกายดีกว่าใคร

🚫 สิ่งที่โปรเจกต์นี้ "ไม่ทำ" (Non-Goals)

ไม่ทำระบบลีดเดอร์บอร์ดแข่งขันด้านสุขภาพหรือรูปร่างระหว่างผู้ใช้

ไม่วินิจฉัยโรค ไม่วิเคราะห์สภาพจิตใจหรือสรุปสาเหตุของอารมณ์แทนผู้เชี่ยวชาญ

ไม่ตั้งเป้าแคลอรีต่ำสุดเป็นเงื่อนไขการรับรางวัลในเกม

ไม่มีโฆษณา ไม่ฝังตัวติดตาม (Trackers) และไม่ขายข้อมูลผู้ใช้

ไม่บังคับสมัครบัญชีออนไลน์เพื่อใช้งานระบบหลัก