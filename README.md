# 🎓 My Portfolio — GitHub + Vercel + Google Sheets

เว็บพอร์ตโฟลิโอแสดงเกียรติบัตรและข้อมูลส่วนตัว โดยดึงข้อมูลจาก Google Sheets แบบ real-time

---

## 🗂️ โครงสร้าง Google Sheets

สร้าง Spreadsheet ใหม่ แล้วเพิ่ม **4 Sheet (tab)**:

### 1. `Profile` — ข้อมูลส่วนตัว
| key | value |
|-----|-------|
| name | ชื่อ นามสกุล |
| role | นักพัฒนาซอฟต์แวร์ |
| bio | แนะนำตัวสั้นๆ |
| avatar_url | https://... (URL รูป หรือเว้นว่างแล้วใช้ emoji) |
| avatar_emoji | 🧑‍💻 |
| skills | Python, React, Design, Music (คั่นด้วย ,) |

### 2. `Certificates` — เกียรติบัตร
| name | issuer | year | category | description | link |
|------|--------|------|----------|-------------|------|
| เกียรติบัตรเรียนดี | โรงเรียน | 2567 | Academic | รางวัลนักเรียนดีเด่น | https://... |
| Python for Data Science | Coursera | 2566 | Online Course | หลักสูตร 40 ชม. | https://... |

### 3. `Interests` — สิ่งที่ชอบ
| interest | emoji |
|----------|-------|
| ดนตรี | 🎵 |
| เขียนโค้ด | 💻 |
| ถ่ายภาพ | 📷 |

### 4. `Contacts` — ช่องทางติดต่อ
| type | label | url |
|------|-------|-----|
| email | อีเมล | mailto:you@example.com |
| github | GitHub | https://github.com/username |
| instagram | Instagram | https://instagram.com/username |
| linkedin | LinkedIn | https://linkedin.com/in/username |

> **type ที่รองรับ:** `email`, `github`, `linkedin`, `instagram`, `facebook`, `twitter`, `website`

---

## ⚙️ วิธีตั้งค่า

### Step 1: Google Sheets API

1. ไปที่ [Google Cloud Console](https://console.cloud.google.com)
2. สร้าง Project ใหม่
3. ไปที่ **APIs & Services → Library** ค้นหา "Google Sheets API" แล้วเปิดใช้งาน
4. ไปที่ **APIs & Services → Credentials** → Create Credentials → **API Key**
5. Copy API Key ไว้

### Step 2: แชร์ Sheet

- เปิด Google Spreadsheet
- กด **Share** → เปลี่ยนเป็น **"Anyone with the link"** → Viewer
- Copy URL แล้วเอา Spreadsheet ID (ส่วนที่อยู่ระหว่าง `/d/` กับ `/edit`)

```
https://docs.google.com/spreadsheets/d/[SHEET_ID_อยู่ตรงนี้]/edit
```

### Step 3: ใส่ค่าใน index.html

เปิดไฟล์ `index.html` แล้วแก้บรรทัดนี้:

```javascript
const SHEET_ID = 'YOUR_GOOGLE_SHEET_ID';   // ← ใส่ Spreadsheet ID
const API_KEY  = 'YOUR_GOOGLE_API_KEY';    // ← ใส่ API Key
```

### Step 4: Push ขึ้น GitHub

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/username/portfolio.git
git push -u origin main
```

### Step 5: Deploy บน Vercel

1. ไปที่ [vercel.com](https://vercel.com) → Login ด้วย GitHub
2. กด **New Project** → Import repo ของคุณ
3. ตั้งค่า Framework: **Other**
4. กด **Deploy** ✅

---

## 📁 โครงสร้างไฟล์

```
portfolio/
├── index.html      ← เว็บหลัก (ไฟล์เดียว)
├── vercel.json     ← config สำหรับ Vercel
└── README.md       ← คู่มือนี้
```

---

## 🔒 ความปลอดภัย (Optional)

ถ้าไม่ต้องการให้ API Key โชว์ใน source code สามารถใช้ **Vercel Environment Variables**:

1. ใน Vercel Dashboard → Project Settings → Environment Variables
2. เพิ่ม `VITE_API_KEY` และ `VITE_SHEET_ID`
3. ใช้ Edge Function / Serverless Function เป็น proxy แทน (ขั้นสูงขึ้น)

> สำหรับเว็บส่วนตัวแบบนี้ การใช้ API Key ตรงๆ ที่ Restrict ด้วย domain ก็ปลอดภัยเพียงพอ

---

Made with ❤️ — GitHub · Vercel · Google Sheets
