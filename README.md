## วิธีเปิดใช้งานโปรเจกต์

**สิ่งที่ต้องมี:** Node.js 18+ และ VS Code

### เปิดใช้งานครั้งแรก
1. เปิดโฟลเดอร์โปรเจกต์ใน VS Code
2. ติดตั้ง Dependencies:
   ```bash
   npm install
   ```
3. ตั้งค่าไฟล์ `.env` โดยใช้ข้อมูล Supabase ของโปรเจกต์
4. หากใช้ Supabase โปรเจกต์ใหม่ ให้รัน `supabase/schema.sql` และ `supabase/seed.sql` ใน SQL Editor ตามลำดับ

### เปิดใช้งานครั้งต่อไป
เปิด Terminal ใน VS Code แล้วรัน:

```bash
npm run dev
```

จากนั้นเปิดเว็บไซต์ที่ `http://localhost:5173`

> หมายเหตุ: ต้องตั้งค่า Supabase และไฟล์ `.env` ให้เรียบร้อยก่อนใช้งานระบบ
