# Stock ใน Tent

เว็บสำหรับพนักงานค้นหาสินค้าใน Tent ด้วย **Item No** หรือ **Barcode** แล้วดูว่าสินค้าอยู่ตำแหน่งไหน
ข้อมูลจะดึงมาจาก **Google Sheet** โดยตรง ทุกเย็นแค่วางไฟล์ ItemLocation ใหม่ลงใน Sheet แล้วเว็บจะอัปเดตเอง ไม่ต้องแก้โค้ด

```
ไฟล์ ItemLocation (.xlsx)  →  Google Sheet (แท็บ ItemLocation)  →  Publish to web (CSV)  →  เว็บบน GitHub Pages
```

---

## ตั้งค่าครั้งแรก (ทำครั้งเดียว)

### 1. สร้าง Google Sheet
1. เข้า Google Sheets แล้วสร้าง Spreadsheet ใหม่ ตั้งชื่อเช่น `Stock Tent`
2. เปลี่ยนชื่อแท็บด้านล่างเป็น `ItemLocation`
3. ไปที่ **File → Import → Upload** แล้วเลือกไฟล์ `ItemLocation_xx_xxx_xxxx.xlsx`
   จากนั้นเลือก **Replace current sheet** และกด **Import data**
4. ตรวจดูว่าแถวแรกเป็นหัวตาราง: `Store, Seq, Loc, Location, Pick flow, Item No, Barcode, Item Desc, Facing, Max Qty, Date, Remark`

### 2. Publish Sheet เป็น CSV
1. ไปที่ **File → Share → Publish to web**
2. ในช่อง Link ให้เลือกแท็บ **ItemLocation** และรูปแบบ **Comma-separated values (.csv)**
3. เปิด **Published content & settings** แล้วติ๊ก **Automatically republish when changes are made**
4. กด **Publish** แล้วคัดลอกลิงก์ที่ได้ ลิงก์จะมีหน้าตาประมาณนี้
   `https://docs.google.com/spreadsheets/d/e/2PACX-.../pub?gid=0&single=true&output=csv`

### 3. ใส่ลิงก์ลงใน `index.html`
เปิด `index.html` ใน GitHub (กดรูปดินสอเพื่อแก้ไข) หาบรรทัดนี้

```js
const SHEET_CSV_URL = '';
```

แล้ววางลิงก์จากข้อ 2 ไว้ระหว่างเครื่องหมาย `'` เช่น

```js
const SHEET_CSV_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-.../pub?gid=0&single=true&output=csv';
```

จากนั้นกด **Commit changes**

### 4. เปิด GitHub Pages
1. ไปที่ repo ของคุณ แล้วเข้า **Settings → Pages**
2. ในส่วน Source ให้เลือก **Deploy from a branch** → Branch **main** → โฟลเดอร์ **/ (root)** แล้วกด **Save**
3. รอประมาณ 1–2 นาที เว็บจะพร้อมใช้งานที่
   `https://<ชื่อผู้ใช้ GitHub>.github.io/<ชื่อ repo>/`
4. ส่งลิงก์นี้ให้พนักงาน หรือ Add to Home Screen ไว้ในมือถือ

---

## อัปเดต Stock ทุกเย็น

1. Export ไฟล์ ItemLocation ล่าสุดออกจากระบบ
2. เปิด Google Sheet → แท็บ **ItemLocation**
3. ไปที่ **File → Import → Upload** แล้วเลือกไฟล์ใหม่ → เลือก **Replace current sheet** → กด **Import data**
   (หรือจะกด Ctrl+A → Delete เพื่อล้างของเดิม แล้ววางข้อมูลใหม่ทั้งหมดพร้อมหัวตารางที่ช่อง A1 ก็ได้)
4. เสร็จแล้ว ข้อมูลบนเว็บจะเปลี่ยนภายในประมาณ 5 นาที
   ระยะนี้ Google ใช้ในการ republish ข้อมูล ถ้าพนักงานเปิดเว็บค้างไว้ ให้กดปุ่ม **↻** เพื่อโหลดใหม่

> ⚠️ อย่าลบแท็บ ItemLocation แล้วสร้างใหม่ และอย่าเลือก "Insert new sheet" ตอน Import
> เพราะลิงก์ Publish ผูกอยู่กับแท็บเดิม ถ้าแท็บเปลี่ยน เว็บจะหาข้อมูลไม่เจอ

---

## การใช้งานสำหรับพนักงาน
- **ค้นหา:** พิมพ์ หรือใช้เครื่องยิงบาร์โค้ดยิงลงช่องค้นหาได้เลย ค้นได้ทั้ง Item No, Barcode, ชื่อสินค้า และรหัสตำแหน่ง เช่น `712-101`
- **บาร์โค้ดชิ้นกับบาร์โค้ดลัง:** ยิงบาร์โค้ด 13 หลักบนตัวสินค้าก็เจอสินค้าที่ในไฟล์บันทึกเป็นบาร์โค้ดลัง 14 หลักได้
- **มุมมอง:** มีแบบ "ตามสินค้า" และ "ตามตำแหน่ง" และกรองตามโซนได้
- **กดที่ตำแหน่ง:** จะเห็นสินค้าทุกรายการในช่องนั้น
- **Max:** คือจำนวนสูงสุดที่วางได้ในตำแหน่งนั้น ไม่ใช่ยอดคงเหลือจริง
- **ใช้ตอนสัญญาณไม่ดี:** เว็บจะจำข้อมูลชุดล่าสุดไว้ในเครื่อง จึงยังค้นหาได้

## ข้อควรรู้
- ข้อมูลที่ Publish to web แล้ว **ใครมีลิงก์ก็เปิดอ่านได้** และ GitHub Pages ของ repo ทั่วไปก็เป็นสาธารณะ
  ข้อมูลชุดนี้มีแค่รายการสินค้ากับตำแหน่ง ถ้าไม่ต้องการให้คนนอกเห็น ให้ใช้ repo แบบ private ร่วมกับแพ็กเกจ GitHub ที่รองรับ Pages แบบ private
- ถ้าเว็บแจ้งว่า "ไม่พบหัวคอลัมน์" ให้ตรวจว่าแถวแรกของ Sheet เป็นหัวตาราง และมีคอลัมน์ `Item No` กับ `Location`
- ถ้าต้องการทดสอบก่อนแก้ไฟล์ ให้กดลิงก์ **ตั้งค่าแหล่งข้อมูล** ท้ายหน้าเว็บ แล้ววางลิงก์ CSV ได้เลย ลิงก์นี้จะใช้ได้เฉพาะเครื่องนั้นเครื่องเดียว
