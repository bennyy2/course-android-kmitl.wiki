Android Network Library
-retrofit
-volley
-httpUrlConnection

background process 
เช่นการใช้แอพนาฬิกาปลุก ไม่ต้องเปิดแอพทิ้งไว้แต่จะทำงานอยู่เบื้องหลัง
ข้อเสีย เปลืองแบตตาม process 
แต่แอนดรอยตัวใหม่ (oreo) จะตัด background process ทิ้ง

การแลกเปลื่อยนข้อมูลกับ server 
เวลาแอพต่อกับ server ข้อมูลที่ได้กลับมาคือ json/xml
-json เป็นแบบ key-value แนะนำให้ใช้เพราะอ่านง่ายกว่า
-xml Hierarchy tag

Lab
- ใส่ internet permission ใน manifest
- ใส่ complie เพื่อเรียกใช้ api ผ่าน internet (syn ด้วย)
- สร้าง package api สร้าง interface
- ประกาศ link api ใน interface
- สร้าง class เพื่อไว้ดึง object json ที่ต้องการใช้
- สร้าง method ใน main

Recycler view
สำหรับแสดงข้อมูลเป็น list ประกอบด้วย
-RecyclerView การแสดงผล
-ItemView แต่ละ itemย่อย 
-Adapterตัวจัดการวิวหน้าทั้งหมด

**Rertofit RecyclerView Glide gson
