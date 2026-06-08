# 🔥 Diesel Fire Pump Weekly Checklist · CP AXTRA

ระบบบันทึกการตรวจสอบเครื่องสูบน้ำดับเพลิงดีเซลประจำสัปดาห์ (OP-R&M-CHECKLIST-015)
รองรับการ sync ข้อมูลแบบ Realtime ระหว่างสาขาทุกอุปกรณ์ผ่าน Firebase

> **Tech Stack:** Single-file HTML + Vanilla JS + Firebase Realtime Database (asia-southeast1) + GitHub Pages

---

## ✨ Features

- 🔐 Login ด้วย SHA-256 hash (ไม่เก็บ password ใน source)
- 🔄 **Realtime Sync** — ข้อมูลกระจายสด ๆ ทุกอุปกรณ์ที่เปิดอยู่
- 📴 **Offline-first** — ทำงานต่อได้แม้ไม่มีเน็ต, sync เมื่อกลับมาออนไลน์
- 📊 ตรวจ 23 รายการ (Static 14 + Running 9), 5 สัปดาห์ต่อเดือน
- 🎨 3 ธีม (Industrial / Arctic / Forest)
- 📄 **Export PDF 1 หน้า A4 Landscape** ครบทุก 5 สัปดาห์ในแผ่นเดียว
- 💾 Backup / Restore JSON
- 🌐 ทำงานได้บน iOS, Android, PC

---

## 🚀 ขั้นตอนการติดตั้ง (3 ขั้นตอน)

### 1️⃣ ตั้งค่า Firebase

1. ไปที่ https://console.firebase.google.com → กด **Add Project**
2. ตั้งชื่อ project เช่น `firepump-cpaxtra` → กด Continue → Continue → Create
3. ในหน้า Project Overview → กด ไอคอน **`</>`** (Web) → ตั้งชื่อ App → กด Register
4. Copy ค่าจาก `firebaseConfig` ไว้ จะใช้ในขั้นถัดไป
5. ในเมนูซ้าย → **Build → Realtime Database** → กด **Create Database**
   - **เลือก Region: `asia-southeast1` (Singapore)** ⚠️ สำคัญ!
   - เลือก **Start in test mode** (จะปรับ rules ทีหลัง)
6. เปิดแท็บ **Rules** → คัดลอกเนื้อหาจาก `database.rules.json` ใส่ → กด Publish

### 2️⃣ ใส่ Firebase Config ในโค้ด

เปิดไฟล์ `index.html` → ค้นหาคำว่า `FIREBASE_CONFIG` → แทนค่าที่ copy มาในขั้นที่ 1 ข้อ 4

```javascript
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyA-XXXXXXXXXXXXXXXXXXXXXXXX",       // ของคุณ
  authDomain: "firepump-cpaxtra.firebaseapp.com",    // ของคุณ
  databaseURL: "https://firepump-cpaxtra-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "firepump-cpaxtra",                     // ของคุณ
  storageBucket: "firepump-cpaxtra.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc..."
};
```

### 3️⃣ ติดตั้งบน GitHub Pages

```bash
# สร้าง repo บน GitHub (เช่น ชื่อ firepump-checklist)
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/firepump-checklist.git
git push -u origin main
```

ใน GitHub:
1. ไปที่ Repo → **Settings → Pages**
2. Source: เลือก **Deploy from a branch**
3. Branch: เลือก `main` / Folder: `/ (root)` → กด **Save**
4. รอ 1-2 นาที จะได้ URL เช่น `https://YOUR_USERNAME.github.io/firepump-checklist/`

> 💡 **เปิด URL นั้นจากหลายอุปกรณ์พร้อมกัน** — ลองกด Save บนเครื่องหนึ่ง จะเห็นข้อมูลเด้งขึ้นในอีกเครื่องทันที!

---

## 📂 โครงสร้างไฟล์

```
firepump-checklist/
├── index.html              # แอปทั้งหมด (single-file)
├── database.rules.json     # Firebase Realtime Database security rules
├── .gitignore
└── README.md
```

---

## 🔒 Default Login

อ่าน hash ใน `index.html` ที่ตัวแปร `AUTH_USER_HASH` / `AUTH_PASS_HASH` (SHA-256)

> 🛡️ ถ้าต้องการเปลี่ยน user/pass: รันใน DevTools Console
> ```js
> crypto.subtle.digest('SHA-256', new TextEncoder().encode('YOUR_NEW_VALUE'))
>   .then(b => console.log(Array.from(new Uint8Array(b)).map(x=>x.toString(16).padStart(2,'0')).join('')))
> ```
> แล้วเอา hex string ที่ได้ไปแทนค่าใน source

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
        coolant_level: { ... }
        ...
      }
      extra1: ""                      # ข้อขัดข้อง ขณะเครื่องหยุด
      extra2: ""                      # ข้อขัดข้อง ขณะเครื่องทำงาน
      savedAt: "ISO timestamp"
```

**Record ID = stable key** — สาขาเดียวกัน, เดือนเดียวกัน, สัปดาห์เดียวกัน = บันทึกเดียวกัน
(บันทึก W2 จะไม่ทับ W1 — แยกเป็นคนละ record ตาม `branch__month__week`)

---

## ⚙️ การปรับ Sync Mode

| โหมด | Sync Indicator |
|------|---------------|
| 🟢 LIVE SYNC | เชื่อมต่อ Firebase สำเร็จ |
| 🟠 SYNCING | กำลังเชื่อมต่อ |
| 🔴 OFFLINE | ออฟไลน์ / ยังไม่ตั้ง config — ใช้ localStorage อย่างเดียว |

---

## 🐛 Troubleshooting

**ไม่เห็น sync indicator เปลี่ยนเป็น LIVE SYNC**
- ตรวจสอบว่าใส่ `FIREBASE_CONFIG` ครบทุก field
- ตรวจ region ของ `databaseURL` ต้องตรงกับ region ที่สร้าง database
- เปิด DevTools → Console ดู error

**เห็น "Permission denied"**
- ไปที่ Firebase Console → Realtime Database → Rules → ตรวจให้ตรงกับ `database.rules.json`

**Export PDF ขาดบรรทัด/เกิน 1 หน้า**
- ใน Print Dialog → ตั้ง Margin = "Minimum" และ Scale = 100% (หรือ "Fit to page")
- ปิด Header/Footer ของ browser

---

## 📝 License

Internal use — CP AXTRA Operations
