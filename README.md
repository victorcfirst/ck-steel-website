# 🏭 ร้าน ซี เค (CK Steel) — เว็บไซต์ร้านรับซื้อเศษเหล็ก

เว็บไซต์อย่างเป็นทางการของ **ร้าน ซี เค** รับซื้อเศษเหล็ก ขี้กลึงเหล็ก ทุกชนิด

📍 เลขที่ 238 หมู่ 5 ถ.บางนา-ตราด กม.30 (ฝั่งขาออก) ต.บางบ่อ อ.บางบ่อ จ.สมุทรปราการ
📞 089-679-7979 (คุณเฟิสท์)

---

## 📂 โครงสร้างไฟล์

```
ck-steel-website/
├── index.html       # ไฟล์เว็บหลัก
├── images/          # โฟลเดอร์เก็บรูปแกลเลอรี่
└── README.md        # ไฟล์นี้
```

---

## 🚀 วิธี Deploy ขึ้น Vercel (ครั้งแรก)

### ขั้นตอนที่ 1: Push ขึ้น GitHub

1. ไปที่ [github.com/new](https://github.com/new)
2. ตั้งชื่อ repo เช่น `ck-steel-website` → เลือก **Public** → คลิก **Create repository**
3. ในหน้า repo ใหม่ คลิกลิงก์ **"uploading an existing file"**
4. ลากไฟล์ `index.html`, โฟลเดอร์ `images`, และ `README.md` เข้าไป
5. คลิกปุ่ม **Commit changes** ด้านล่าง

### ขั้นตอนที่ 2: เชื่อมกับ Vercel

1. ไปที่ [vercel.com](https://vercel.com) → Login ด้วย GitHub
2. คลิก **Add New...** → **Project**
3. เลือก repo `ck-steel-website` → คลิก **Import**
4. ไม่ต้องตั้งค่าอะไร คลิก **Deploy** ได้เลย
5. รอ ~30 วินาที จะได้ URL แบบ `ck-steel-website.vercel.app`

🎉 **เสร็จ! เว็บออนไลน์แล้ว**

---

## 🔄 วิธีอัพเดตราคารับซื้อ (หลัง Deploy แล้ว)

### วิธีง่ายที่สุด (แก้ผ่านมือถือ/คอมก็ได้)

1. เข้า GitHub repo ของตัวเอง → คลิกไฟล์ `index.html`
2. คลิกไอคอนดินสอ ✏️ (Edit this file) มุมขวาบน
3. ใช้ `Ctrl + F` (หรือ `Cmd + F` บน Mac) ค้นหาราคาที่ต้องการแก้ เช่น `11.10`
4. แก้ตัวเลขใหม่ → เลื่อนลงล่างสุด
5. คลิก **Commit changes**
6. Vercel จะ **auto-deploy** ใหม่ภายใน 30 วินาที ✨

### ส่วนที่แก้บ่อย: ตารางราคา

หาบรรทัดที่มีคำว่า `<!-- PRICES -->` ในไฟล์ index.html
แต่ละ `<div class="price-card">` คือ 1 รายการ ตัวเลขราคาอยู่ในแท็ก `<div class="price-value">`

ตัวอย่าง — แก้ราคาเหล็กปั๊มจาก 11.10 → 12.50:

```html
<!-- ก่อนแก้ -->
<div class="price-value">11.10 <span class="unit">บาท/กก.</span></div>

<!-- หลังแก้ -->
<div class="price-value">12.50 <span class="unit">บาท/กก.</span></div>
```

### อย่าลืมแก้วันที่อัพเดตด้วย

ค้นหาคำว่า `15 พฤษภาคม 2569` → แก้เป็นวันที่ปัจจุบัน

---

## 📸 วิธีเพิ่มรูปแกลเลอรี่

### ขั้นตอน

1. นำรูปที่ต้องการ ใส่ในโฟลเดอร์ `images/`
2. ตั้งชื่อไฟล์เป็นภาษาอังกฤษ ไม่มีเว้นวรรค เช่น `shop-front.jpg`, `scrap-pile.jpg`
3. ค้นหาบรรทัดที่มี `<!-- GALLERY -->` ในไฟล์ `index.html`
4. แต่ละรูปแก้จาก `<div class="gallery-placeholder">...</div>` เป็น `<img src="..." alt="...">`

### ตัวอย่างก่อน-หลังแก้

```html
<!-- ก่อน (เป็น placeholder) -->
<div class="gallery-item">
  <div class="gallery-placeholder">
    <div class="gallery-placeholder-inner">
      <svg>...</svg>
      <div>รูปหน้าร้าน</div>
    </div>
  </div>
</div>

<!-- หลัง (ใส่รูปจริง) -->
<div class="gallery-item">
  <img src="images/shop-front.jpg" alt="หน้าร้าน CK Steel">
</div>
```

### เคล็ดลับ: ย่อรูปก่อนอัพโหลด

- ขนาดที่เหมาะสม: **กว้าง 800-1200 px**, ไฟล์ไม่เกิน **500 KB**/รูป
- ใช้เว็บย่อรูปฟรี เช่น [tinypng.com](https://tinypng.com) หรือ [squoosh.app](https://squoosh.app)

---

## 🌐 ผูกโดเมนของตัวเอง (Optional)

ถ้าซื้อโดเมน เช่น `cksteel.com`:
1. เข้า Vercel → เลือก project → **Settings** → **Domains**
2. ใส่ชื่อโดเมน → ทำตามคำแนะนำตั้งค่า DNS ที่หน้าจอบอก

---

## 🛠 เทคโนโลยีที่ใช้

- HTML + CSS (ไม่ต้อง compile)
- Google Fonts: Noto Sans Thai, Inter
- Google Maps Embed (แผนที่ฟรี)
- Vercel Hosting (ฟรี + เร็ว + SSL อัตโนมัติ)

---

## 📞 ติดต่อ

**ร้าน ซี เค (CK Steel)**
📞 089-679-7979 (คุณเฟิสท์)
💬 LINE: firstac123
📘 Facebook: [CK Steel รับซื้อเศษเหล็ก ขี้กลึง](https://www.facebook.com/CKsteel30)
