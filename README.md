# Zen Sanctuary 3D Room (Vercel-Ready)

ห้องพักใจ 3 มิติสไตล์ **Zen Voxel (`128×44×128`)** พร้อม Octopath-style Tilt-Shift Depth of Field, น้ำสะท้อนคลื่น + Caustics, ระบบเพิ่มเพลง YouTube Playlist, เสียงน้ำตก Zen (Web Audio API) และระบบแชท Real-time พร้อมกรอบแชทเปลี่ยนตาม 4 ฤดู

---

## 1. ทดลองเปิดบนเครื่องตัวเอง

```bash
python3 -m http.server 8081 --directory /Users/ned2s/.gemini/antigravity/scratch/zen-sanctuary-vercel
```

เปิด **`http://localhost:8081`** ในเบราว์เซอร์:
- **เพลง & Playlist:** เปิด `เพลง & เสียงน้ำ` มุมขวาบน เพื่อวางลิงก์ YouTube เพิ่มเพลงเข้า Playlist เองได้ทันที (บันทึกใน `localStorage` และซิงก์เพลงใหม่ให้เพื่อนในห้องเห็นด้วย) + กด `เปิดเสียงน้ำตก` ฟังคลอได้
- **แชท:** เปิด 2 แท็บเพื่อลองคุยกันในโหมด `Local Multi-Tab` (กรอบแชทเปลี่ยนเป็นหยดน้ำฝน / หิมะเกาะ / ดอกไม้บาน / ซากุระตามฤดู)

---

## 2. วิธี Push ขึ้น GitHub & Deploy บน Vercel (เพื่อเปิดเล่นบนมือถือ)

โฟลเดอร์นี้ถูก `git init` และ commit ไว้เรียบร้อยแล้ว แค่สร้าง Repository ว่างบน GitHub แล้วรัน:

```bash
cd /Users/ned2s/.gemini/antigravity/scratch/zen-sanctuary-vercel
git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
git push -u origin main
```

จากนั้นเข้า [vercel.com](https://vercel.com) → **Add New Project** → เลือก Repository ที่เพิ่ง Push → กด **Deploy**
คุณจะได้ลิงก์ `https://....vercel.app` สำหรับส่งเปิดเทสบนมือถือ (iOS Safari / Android Chrome) ได้ทันที!

---

## 3. เปิดแชทออนไลน์ข้ามเครื่อง (ฟรี ด้วย Supabase Realtime)

ถ้าต้องการให้คนที่เปิดลิงก์ Vercel จากคนละเครื่องคุยกันได้จริง:
1. สร้างโปรเจกต์ฟรีที่ [supabase.com](https://supabase.com)
2. คัดลอก **Project URL** และ **anon public key** จาก **Project Settings → API**
3. นำมาใส่ในไฟล์ `index.html` (ส่วนที่ 16):
   ```js
   const SUPABASE_URL = 'https://xxxx.supabase.co';
   const SUPABASE_ANON_KEY = 'eyJhbGciOi...';
   ```
4. Commit & Push ขึ้น GitHub (`git add index.html && git commit -m "Enable Supabase" && git push`) — Vercel จะอัปเดตให้อัตโนมัติ
