## cycle ของ MVC 
ผู้ใช้งานสร้าง action controller จะเป็นตัวดักจับ แล้วดูว่าต้องไปทำอะไร แล้วให้ view รีเฟรชตัวเองแล้วทำงานตามคำสั่ง (ต่อเมื่อมีการเปลี่ยนแปลงข้อมูล) โครงสร้างของ view จะเป็นแบบ tree ใน view จะมองเป็นแบบ tree (ลำดับชั้น) ลงมา จึงไม่ควรสร้าง layout ซ้อนกัน 3-5 ชั้น
จึงต้องมีอย่างน้อย 3 ไฟล์

แอนดรอยเป็น single thread ทำทีละงาน งานที่เข้ามาใหม่จะอยู่ในคิว first in first out แต่ละการใช้งานจะถูกเข้าคิว แล้วดึงออกมาใช้
ตัวแอนดรอยจะรีเฟรช 60ครั้งต่อวินาที ดูใน setting -> develop option  -> show screen updates
ในหมวด drawing จะมีโชว์หลายๆแบบ

Main thread อย่างเดียวไม่พอ ต้องใช้ background thread หรือ asynchronous process เพื่อช่วยในการการ blocking operation 
แต่ในตัวใหม่ oreo จะรันได้ไม่นานเพราะจะถูก terminate ตัดทิ้ง จะได้ไม่กินแบต

**view** มี 2 กลุ่มใหญ่
1.widgets - ส่วนที่เราเห็น ซึ่ง extend มาจาก view
2.container view - user จะไม่สามารถมองเห็นได้ ซึ่ง extend มาจาก view group เช่น layout ต่างๆ

**การ coding**
- อย่า hard code เช่นการใส่ text ใน layout เพราะจะได้สามารถทำเป็น multi language ได้
*option+enter ที่ text จะสร้างตัวแปรขึ้นมาในไฟล์ string.xml
- ถ้าสร้างปุ่มเดียวไม่มีเงื่อนไข สามารถใส่ onclick ที่ layout ปุ่ม แล้วกด option+enter เพื่อสร้าง method
- ใน package model คือการเก็บ state ข้อมูล ส่วนใน view คือการแสดงผลโดยนำข้อมูลจาก model มาแสดง แต่ไม่มีหน้าที่ในการตัดสินใจได้ การจะแสดงข้อมูล ต้องกำหนด action และ controller (mainactivity) จะเป็นตัวดักจับข้อมูลจาก action นั้นที่ user ส่งเข้ามา 



**เครื่องมือที่มีประโยชน์ใน android studio**
- android sdk คือ android home copy path ไปใส่ที่ terminal แล้วเข้าไป tools -> bin -> ./uiautomatorviewer
  กดปุ่มที่ 2 จากทางซ้าย โปรแกรมจะก๊อปไฟล์ที่รันอยู่บน emulator แล้วเราสามารถดู hierarchy ของ layout ได้ ถ้า ui แสดงผลไม่ดีจะกิน 
  resource เยอะ คนจะไม่ใช้
- android monitor -> กดที่รูปกล้อง จะเป็นการ screenshot
- toos -> android -> layout inspector เลือกไฟล์ จะเป็นการ copy hierarchy มา แต่ inspect ได้เฉพาะแอปของเรา *ใช้บ่อย

