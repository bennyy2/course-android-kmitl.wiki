ชุดTesting มีให้ใช้ในแอนดรอยอยู่แล้ว
- instrumentation test แอนดรอยทำไว้ให้ เป้นการทำงานภายในไม่เปิด ui
- mockito จำลองการทำงานตามที่ต้องการ

### Junit
มีให้มาอยู่แล้วตอนเปิดโปรเจค

test ในแต่ละโฟลเดอร์ไม่เหมือนกัน ใน folder androidTesting ต้องใช้ device
ใน scr/test ไม่จำเป็นต้องเปิด device หรือ emulator
-jacoco เป้นเครื่องมือที่ใช้ดูว่า code coverage มากน้อยกี่เปอร์เซ็นต์ การใช้งานต้องระบุเวอร์ชั่นด้วย
-ใน debug testCoverageEnabled true คือการเปิดการบันทึกผลการ coverage 
-ต้งแต่บรรทัดที่ 42 ลงมา จะทำการรวม test ทั้ง2อย่างมา (fullcoverage)

Test จะขึ้นต้นว่า @test import มาจาก of.junit

คำสั่งในการรัน test case 
./gradlew fullCoverageReport
./gradlew traks
./gradlew testDebugUnitTest report อยู่ใน app->report->test