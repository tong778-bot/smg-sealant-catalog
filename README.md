# smg-sealant-catalog

Catalog online สำหรับซิลิโคน DOWSIL™ 4 ตัวที่ SMG Glass & Metals จำหน่าย
(Sanitary, GP, Glass, Glass & Metal) — สร้างเป็น static HTML ล้วน ไม่ต้อง build tool

## โครงสร้างไฟล์
```
index.html                          → หน้ารวม catalog
products/glass-metal.html           → DOWSIL Glass & Metal
products/sanitary.html              → DOWSIL Sanitary
products/gp.html                    → DOWSIL GP
products/glass.html                 → DOWSIL Glass
assets/css/style.css                → ดีไซน์ทั้งเว็บ (ไฟล์เดียว)
assets/pdf/                         → TDS + VOC Statement ต้นฉบับสำหรับดาวน์โหลด
sitemap.xml, robots.txt             → สำหรับ SEO/AEO
CNAME                                → โดเมนที่ผูกกับ GitHub Pages (ต้องแก้ก่อนใช้จริง)
```

## ขั้นตอน Deploy

### 1. สร้าง repo บน GitHub
- ไปที่ `github.com/tong778-bot` → New repository
- ชื่อ: `smg-sealant-catalog`
- ตั้งเป็น **Public** (จำเป็นสำหรับ GitHub Pages แบบฟรี)
- ไม่ต้องติ๊ก "Add README" เพราะมีให้แล้ว

### 2. Push ไฟล์ขึ้น repo
```bash
cd smg-sealant-catalog
git init
git add .
git commit -m "Initial catalog: 4 DOWSIL sealant pages"
git branch -M main
git remote add origin https://github.com/tong778-bot/smg-sealant-catalog.git
git push -u origin main
```

### 3. เปิดใช้งาน GitHub Pages
- ไปที่ repo → Settings → Pages
- Source: `Deploy from a branch`
- Branch: `main` / folder: `/ (root)`
- กด Save — จะได้ URL ชั่วคราวที่ `https://tong778-bot.github.io/smg-sealant-catalog/`

### 4. ผูกโดเมนของ SMG (ทำเมื่อพร้อม)
**⚠️ ไฟล์ `CNAME` ตอนนี้ใส่ `catalog.smg-con.co.th` เป็นตัวอย่างไว้ — เปลี่ยนเป็นโดเมนจริงที่ต้องการก่อน**

ที่ผู้ดูแล DNS ของ `smg-con.co.th` ให้เพิ่ม:
```
Type: CNAME
Name: catalog  (หรือชื่อ subdomain ที่เลือก)
Value: tong778-bot.github.io
```
รอ DNS propagate (ปกติไม่เกิน 24 ชม.) แล้วกลับไปที่ repo → Settings → Pages → ใส่ Custom domain แล้ว Save
แนะนำติ๊ก "Enforce HTTPS" ด้วย

### 5. ให้ AI Search / Google เห็นเร็วขึ้น
- ไปที่ [Google Search Console](https://search.google.com/search-console) → เพิ่มโดเมน → submit `sitemap.xml`
- ตรวจสอบว่า `robots.txt` เข้าถึงได้จริงที่ `https://catalog.smg-con.co.th/robots.txt`

## สิ่งที่ยังไม่ครบ (รอเติมภายหลัง)
- [ ] เอกสาร VOC Statement ทางการของ **GP Sealant** และ **Glass Sealant** (ตอนนี้หน้าเว็บระบุว่า "รอเอกสาร" ไว้ตรงๆ)
- [ ] หัวข้อ Limitations แยกของ Glass Sealant (ปัจจุบันอ้างอิงจาก GP เพราะเป็นตระกูล Acetoxy เดียวกัน — ควรขอยืนยันจาก Dow)
- [ ] รูปภาพประกอบ (วางแผนใช้ภาพจากคลังฟรี เช่น Unsplash/Pexels — ยังไม่ได้ใส่ในต้นแบบนี้)

เมื่อมีเอกสารเพิ่ม ให้วางไฟล์ PDF ใหม่ใน `assets/pdf/` แล้วแก้ลิงก์ปุ่มดาวน์โหลดในหน้าสินค้าที่เกี่ยวข้อง
