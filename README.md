# 🔥 Diesel Fire Pump Weekly Checklist · CP AXTRA

ระบบบันทึกการตรวจสอบเครื่องสูบน้ำดับเพลิงดีเซลประจำสัปดาห์ (OP-R&M-CHECKLIST-015)
รองรับการ sync ข้อมูลแบบ Realtime ระหว่างสาขาทุกอุปกรณ์ผ่าน Firebase

> **Tech Stack:** Single-file HTML + Vanilla JS + Firebase Realtime Database (asia-southeast1) + GitHub Pages

---

## ✨ Features

- 🔐 Login ด้วย SHA-256 hash (ไม่เก็บ password ใน source)
- 🔄 **Realtime Sync** — ข้อมูลกระจายสด ๆ ทุกอุปกรณ์ที่เปิดอยู่
- ⚙️ **Setup Firebase ผ่าน UI** — แค่คลิก sync indicator → วาง config ไม่ต้องแก้โค้ด
- 📴 **Offline-first** — ทำงานต่อได้แม้ไม่มีเน็ต, sync เมื่อกลับมาออนไลน์
- 📊 ตรวจ 23 รายการ (Static 14 + Running 9), 5 สัปดาห์ต่อเดือน
- 📱 **Mobile UI Pro** — Progress bar, sticky header, floating save bar, card check items
- 🎨 4 ธีม (Industrial · Arctic · Forest · **Makro Brand**)
- 📄 **Export PDF 1 หน้า A4 Landscape** ครบทุก 5 สัปดาห์ในแผ่นเดียว
- 💾 Backup / Restore JSON
- 🌐 ทำงานได้บน iOS, Android, PC

---

## 🚀 ติดตั้งง่ายมาก (3 ขั้นตอน)

### 1️⃣ Push ขึ้น GitHub + เปิด GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/firepump-checklist.git
git push -u origin main
```

ใน GitHub: Repo → **Settings → Pages** → Source: **Deploy from a branch** → branch `main` / `/ (root)` → **Save**
รอ 1-2 นาที จะได้ URL: `https://YOUR_USERNAME.github.io/firepump-checklist/`

### 2️⃣ สร้าง Firebase Project

1. เข้า https://console.firebase.google.com → **Add Project**
2. ตั้งชื่อ project เช่น `firepump-cpaxtra` → Continue → Create
3. กดไอคอน `</>` (Web) → ตั้งชื่อ App → Register
4. **Copy ค่า `firebaseConfig` ทั้ง object ไว้** (จะใช้ในขั้น 3)
5. เมนูซ้าย → **Build → Realtime Database** → **Create Database**
   - 🌏 **เลือก Region: `asia-southeast1` (Singapore)** ⚠️ สำคัญ!
   - Start in test mode
6. แท็บ **Rules** → คัดลอกเนื้อหา `database.rules.json` มาวาง → **Publish**

### 3️⃣ ตั้งค่า Firebase ในแอป (ไม่ต้องแก้โค้ด!)

1. เปิดแอปจาก URL GitHub Pages → Login
2. คลิกที่ **sync indicator** มุมขวาบน (ปุ่มที่ขึ้นว่า "OFFLINE")
3. วาง `firebaseConfig` ที่ copy มาจากขั้น 2.4 ลงในช่อง
4. กด **บันทึก & เชื่อมต่อ**
5. ✅ ปุ่มจะเปลี่ยนเป็น "LIVE SYNC" สีเขียว = พร้อมใช้ทุกเครื่อง!

> 💡 **ทดสอบ realtime:** เปิด URL บน 2 อุปกรณ์ → กด Save บนเครื่องหนึ่ง → อีกเครื่องเด้งทันที 🚀

> 🔒 **ความปลอดภัย:** config ถูกเก็บใน localStorage ของ browser แต่ละเครื่อง — เครื่องใหม่ต้อง paste config อีกครั้ง (หรือ pre-fill ใน source โค้ดให้เลย)

---

## 📂 โครงสร้างไฟล์

```
firepump-checklist/
├── index.html              # แอปทั้งหมด (single-file, ~120 KB)
├── database.rules.json     # Firebase Realtime Database security rules
├── .gitignore
└── README.md
```

---

## 📱 Mobile UI — Makro Pro Design

- **Progress Bar** ด้านบนสุด แสดง % คืบหน้า + KPI 3 ตัว (ปกติ/ไม่ปกติ/ค้าง)
- **Card check items** สีสะท้อนสถานะ (เขียว=OK / แดง=NG / เทา=ค้าง)
- **ปุ่มสถานะใหญ่ touch-friendly** (44px+) ครึ่งจอ-ครึ่งจอ
- **Sticky section header** ติดบนสุดตอน scroll
- **Floating action bar** ลอยล่างเสมอ (ใหม่ / PDF / Print / **บันทึก**)
- **เลขข้อในวงกลม** เปลี่ยนสีตามสถานะ + glow effect

---

## 🔒 Default Login

อ่าน hash ใน `index.html` ที่ตัวแปร `AUTH_USER_HASH` / `AUTH_PASS_HASH` (SHA-256)

เปลี่ยน user/pass: ใน DevTools Console
```js
crypto.subtle.digest('SHA-256', new TextEncoder().encode('YOUR_NEW_VALUE'))
  .then(b => console.log(Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('')))
```
เอา hex ที่ได้ไปแทนใน source

---

## 🗄️ Database Schema

```
firepump-checklist/
  records/
    {safeRecordId}/                  # เช่น ST_11__2026-06__W1
      id: "ST.11__2026-06__W1"
      meta: { branch, month, week, date, inspector }
      items: { 
        oil_level: { status: "ok"|"ng", note, repair, value }
        ...
      }
      extra1: ""
      extra2: ""
      savedAt: "ISO timestamp"
```

**Record ID = stable key** = `branch__month__week` — บันทึก W2 จะไม่ทับ W1

---

## ⚙️ Sync Indicator

| 🟢 LIVE SYNC | เชื่อมต่อ Firebase สำเร็จ — ข้อมูลกระจาย realtime |
| 🟠 CONNECTING | กำลังเชื่อมต่อ |
| 🔴 OFFLINE | ออฟไลน์ / ยังไม่ตั้ง config — **คลิกเพื่อ setup** |
| 🔴 ERROR | ผิดพลาด — ดู Console สำหรับรายละเอียด |

**คลิกที่ indicator ได้ทุกเมื่อ** เพื่อเปลี่ยน Firebase config หรือดูสถานะ

---

## 🎨 Themes (4 แบบ)

| Theme | สี | เหมาะกับ |
|-------|----|---------|
| 🟧 **Industrial** | ดำ + ส้ม | ใช้กลางคืน / Default |
| ⬜ **Arctic** | ขาว + ฟ้า | ใช้กลางวัน / Office |
| 🟨 **Forest** | เขียวเข้ม + เหลือง | สบายตา |
| 🟥 **Makro** | ขาวครีม + แดง brand | Makro brand consistency |

---

## 🐛 Troubleshooting

**Sync indicator ยังเป็น OFFLINE**
- คลิก indicator → ตรวจว่า config valid (apiKey + databaseURL ครบ + URL มี `https://`)
- เปิด DevTools → Console ดู error log

**เห็น "Permission denied"**
- Firebase Console → Realtime Database → Rules → ตรวจให้ตรงกับ `database.rules.json`

**Export PDF ขาดบรรทัด/เกิน 1 หน้า**
- Print Dialog → ตั้ง Margin = "Minimum", Scale = "Fit to page", ปิด Header/Footer ของ browser

**Mobile: ปุ่มล่างบัง content**
- Layout มี padding-bottom สำหรับ floating bar แล้ว — ถ้ายังเจอ scroll ลงสุดได้ปกติ

---

## 📝 License

Internal use — CP AXTRA Operations
