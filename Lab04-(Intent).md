## Intent
Intent คือการส่งค่าในหน้า activity หนึ่ง ไปยังอีก activity โดยสามารถแนบ data ไปพร้อมกันเพื่อแสดงผล

### 2 type of intent
- Explicit Intent - เป็นการเรียก activity ที่อยู่ภายในแอพเดียวกัน
- Implicit Intent - เป็นการเรียก activity ที่อยู่ภายนอกแอพ โดยการเรียกผ่าน android system ให้ไปหาแอพตามเงื่อนไขที่กำหนด

ในการส่งผ่านข้อมูลไปยังอีก activity (putExtra) จะมีด้วยกัน 2 แบบ
- Serializable เป็นการส่งต่อ data แบบ key:value
- Parcelable เป็นการส่งต่อ data แค่ value ตามลำดับกัน แบบนี้จะเหมาะกับการเขียนบน android มากกว่า (มี plug in ให้ใช้)

**comment for lab03**
- ในการเก็บข้อมูล สร้างลิส จะต้องทำงานใน model เพราะ model เป็นที่เก็บข้อมูลของแอพ เมื่อมีการเปลี่ยนแปลงข้อมูล (onChange) จึงจะส่ง action ไปที่  view ให้แสดงผลขึ้นมาใหม่
- overload constructor คือมีชื่อเหมือนกัน แต่มี argument เพิ่มขึ้นมาไม่เหมือนกัน เพื่อให้โค้ดเก่ายังสามารถรันผ่าน