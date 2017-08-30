### การใช้ layout
**1.Linear Layout**  จัด group view ให้อยู่ในแถวเดียวกัน <horizontal, vertical>
-wrap_content = set width fix to the content.
-match parent = set width fix to device.
-weight = split view with the same size and fix to the screen.

**2.Relative Layout** ตั้งค่าให้ textview ตัวที่สองมีความสัมพัธ์กันตัวที่หนึ่ง หรือเกี่ยวข้องกับ parent
เช่น ToRightOf = ... ให้อยู่ทางขวาของ... หรือ alignParentBottom ให้ชิดลงขอบล่างของ parent

**3.Constraint Layout** จัดวาง layout โดยการลากวาง ควรเปิดโหมด blueprint ในการลากวางจะต้องเชื่อม view กับตัวอื่นๆก่อน หรือขอบของ layout