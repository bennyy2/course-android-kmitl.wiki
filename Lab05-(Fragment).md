Fragment ใช้เพื่อช่วยให้ ui ยืดหยุ่นขึ้น เมื่อต้องการใช้งานบน tablet
Add fragment มี 2 แบบ
- ใส่ในไฟล์ xml
- ใส่โค้ดใน mainActivity

Fragment
- สามารถจัดการได้บน activity เดียวกันได้ตามแต่ design เพราะหลาย fragment สามารถวางซ้อนกันได้ใน 1 activity(stack) 
- fragment เมื่อมี view อื่นขึ้นมาบังมันจะตาย ทำให้ไม่กินแรม
- สามารถนำไป reuse ได้
- attach จะจอง memory 
- create เริ่มสร้าง fragment
- replace ลบตัวบนสุดละเอาไปแทนที่
- ถ้าอยากให้ซ้อนทับกันใช้ add เพื่อให้ซ้อนทับกันไปเรื่อยๆ
