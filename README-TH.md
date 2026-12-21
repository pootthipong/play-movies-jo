# Play movies JO

เว็บไซต์ค้นหาภาพยนตร์สไตล์ Mixed (ขาวสะอาด + Hero สีเข้ม) ใช้ Next.js, TMDB และ Supabase

## ฟังก์ชัน
- หน้าแรก: กำลังมาแรง, ยอดนิยม, กำลังฉาย, เร็ว ๆ นี้, คะแนนสูง
- ค้นหาหนังจาก TMDB และหน้ารายละเอียด เรื่องย่อ คะแนน ประเภท นักแสดง
- สมัคร/เข้าสู่ระบบด้วยอีเมลและรหัสผ่านผ่าน Supabase
- รายการโปรดแยกตามบัญชี พร้อม Row Level Security
- ปุ่มดูตัวอย่างจาก YouTube เมื่อ TMDB มี trailer\n- เครื่องเล่น HTML5 สำหรับวิดีโอที่มีสิทธิ์เผยแพร่ โดยอ่าน URL จากตาราง `movie_streams`
- เมนูสลับภาษาไทย/อังกฤษ ทั้ง UI และคำค้น/รายละเอียดจาก TMDB\n- Responsive สำหรับมือถือและคอมพิวเตอร์

**ข้อจำกัดสำคัญ:** TMDB ให้ข้อมูลและภาพ ไม่ได้ให้สิทธิ์ดูหนังเต็มเรื่อง ระบบนี้เล่น trailer ที่ TMDB ระบุ และเล่นวิดีโอ HTML5 จาก URL ที่คุณมีสิทธิ์เผยแพร่ โดยเพิ่มแถวในตาราง `movie_streams` (movie_id ต้องตรงกับ TMDB movie ID; playback_url ต้องเป็น MP4 หรือ URL ที่ browser รองรับ)

## เตรียมบัญชีและ API
1. สมัคร TMDB ที่ https://www.themoviedb.org/ แล้วไป Account Settings > API เพื่อขอ API Read Access Token
2. สร้างโปรเจกต์ที่ https://supabase.com/ แล้วคัดลอก Project URL และ anon/publishable key จาก Project Settings > API
3. ใน Supabase > SQL Editor รันไฟล์ `supabase/schema.sql`
4. เปิด Authentication > Providers > Email

## รันในเครื่อง
ติดตั้ง Node.js LTS จาก https://nodejs.org/
คัดลอก `.env.example` เป็น `.env.local` และใส่ค่าจริง:
- `TMDB_ACCESS_TOKEN`
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

จากนั้นรัน:
```bash
npm install
npm run dev
```
เปิด http://localhost:3000

Windows PowerShell:
```powershell
Copy-Item .env.example .env.local
npm install
npm run dev
```

## Deploy ด้วย Vercel
1. อัปโหลดโฟลเดอร์นี้ไป GitHub repository
2. เข้า https://vercel.com/ แล้ว Add New > Project เลือก repository
3. เพิ่ม Environment Variables ทั้ง 3 ค่าใน Project Settings
4. กด Deploy
5. กลับไป Supabase > Authentication > URL Configuration เพิ่ม URL ของเว็บ Vercel ใน Site URL และ Redirect URLs
6. ทดสอบสมัครสมาชิก เข้าสู่ระบบ ค้นหา และเพิ่มรายการโปรด

## ความปลอดภัย
- ห้ามใส่ TMDB token ในตัวแปร `NEXT_PUBLIC_`
- ห้าม commit `.env.local` หรือเปิดเผย secret key
- ห้ามใช้ Supabase service_role key ใน browser
- ใช้เฉพาะวิดีโอที่เป็นเจ้าของหรือได้รับอนุญาต
- ตรวจข้อกำหนด TMDB สำหรับการใช้งานและ attribution ก่อนเผยแพร่ โดย footer มีข้อความ attribution เบื้องต้นแล้ว

## โครงสร้าง
- `app/page.tsx` หน้าเว็บและ UI
- `app/api/movies/route.ts` รายการหนังและค้นหา
- `app/api/movies/[id]/route.ts` รายละเอียด เครดิต และ trailer
- `lib/supabase.ts` client สำหรับสมาชิก
- `supabase/schema.sql` ตารางรายการโปรดและ RLS
