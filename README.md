# learn-git14

ภาพรวมการทำงานของ Git

Git คือระบบควบคุมเวอร์ชัน (Version Control) ใช้เก็บประวัติการแก้ไขโค้ด และทำงานร่วมกับคนอื่นได้

โครงสร้างหลักมี 3 ส่วน:

Working Directory – ไฟล์ที่เรากำลังแก้ไข

Staging Area – พื้นที่เตรียมไฟล์ก่อนบันทึก

Repository (Repo) – ที่เก็บประวัติการเปลี่ยนแปลง

คำสั่งและความหมายที่สำคัญ
1. git init

ความหมาย:
เริ่มต้นโปรเจกต์ให้เป็น Git Repository

ใช้เมื่อ:
สร้าง repo ใหม่ในโฟลเดอร์นั้น

git init


📌 ผลลัพธ์:

จะมีโฟลเดอร์ .git ถูกสร้างขึ้น

Git เริ่มติดตามไฟล์ในโปรเจกต์นี้

2. git status

ความหมาย:
ตรวจสอบสถานะไฟล์ในโปรเจกต์

บอกได้ว่า

ไฟล์ไหนถูกแก้ไข

ไฟล์ไหนยังไม่ถูก add

ไฟล์ไหนพร้อม commit แล้ว

git status

3. git add

ความหมาย:
นำไฟล์จาก Working Directory เข้า Staging Area

git add filename
git add .


git add filename → เพิ่มไฟล์เดียว

git add . → เพิ่มทุกไฟล์

4. git commit

ความหมาย:
บันทึกการเปลี่ยนแปลงจาก Staging Area ลง Repository

git commit -m "ข้อความอธิบายการเปลี่ยนแปลง"


📌 เปรียบเหมือน:

ถ่ายรูปเก็บสภาพโค้ด ณ เวลานั้นไว้

5. git log

ความหมาย:
ดูประวัติ commit ทั้งหมด

git log

Branch และการทำงานร่วมกัน
6. git branch

ความหมาย:
สร้างหรือดู branch

Branch คือเส้นทางการพัฒนาแยกจาก main

ใช้ทดลองหรือพัฒนาฟีเจอร์ใหม่โดยไม่กระทบโค้ดหลัก

git branch
git branch feature-login

7. git checkout

ความหมาย:
สลับไปยัง branch ที่ต้องการ

git checkout feature-login


หรือแบบใหม่:

git switch feature-login

8. git merge

ความหมาย:
นำโค้ดจาก branch หนึ่ง มารวมกับอีก branch หนึ่ง

git merge feature-login


📌 ปกติจะ:

checkout ไปที่ branch หลัก (เช่น main)

merge branch อื่นเข้ามา

9. Merge Conflict

คืออะไร:
เกิดเมื่อ Git รวมโค้ดไม่ได้อัตโนมัติ (แก้ไฟล์เดียวกันคนละแบบ)

วิธีแก้:

แก้ไฟล์ด้วยตัวเอง

git add

git commit

ลำดับขั้นตอนการใช้งาน Git แบบพื้นฐาน
git init
↓
แก้ไขไฟล์
↓
git add
↓
git commit
↓
สร้าง branch
↓
พัฒนา feature
↓
git merge
