<html><head></head><body><h1>DeliveryGenie: AI-based Route Optimization for Last-Mile Delivery</h1>
<h2>Project Information</h2>
<p><strong>Project Title:</strong> DeliveryGenie - AI-based Route Optimization for Last-Mile Delivery<br>
<strong>Course:</strong> CS341 Big Data Engineering<br>
<strong>Academic Year:</strong> 2568<br>
<strong>Repository:</strong> <a href="https://github.com/KittiphonKamnuan/DeliveryGenie">https://github.com/KittiphonKamnuan/DeliveryGenie</a></p>
<h2>Team Members</h2>

Name | Student ID | GitHub | Role
-- | -- | -- | --
กิตติธัช เด่นสกุลประเสริฐ | 6609650079 | @Kittithatdensakulprasert | Backend Developer
กิตติภณ คำนวล | 6609650186 | @KittiphonKamnuan | Project Manager
พชร พรพงศ์ | 6609650509 | @Phachara6609650509 | Frontend Developer
จุติณัฏฐ์ รัตนะมงคลกุล | 6609650228 | @Jutinut-BBBOMB | Data Engineer

<h2>Problem Statement</h2>
<p>Last-mile delivery ในปัจจุบันประสบปัญหาด้านประสิทธิภาพอย่างมาก โดยเฉพาะในเขตกรุงเทพมหานครและปริมณฑลที่มีการจราจรหนาแน่น ส่งผลให้เกิดต้นทุนสูงและความพึงพอใจของลูกค้าลดลง</p>
<h3>Current Pain Points</h3>
<p><strong>เวลาจัดส่งเกินเป้าหมาย 35%</strong> จากเป้าหมาย 31 นาที เป็น 45 นาที ต่อออเดอร์</p>
<p><strong>ค่าน้ำมันเพิ่มขึ้น 28%</strong> จากการเลือกเส้นทางที่ไม่เหมาะสม</p>
<p><strong>ความพึงพอใจลูกค้าต่ำ 3.2/5</strong> เนื่องจากการจัดส่งล่าช้าและไม่แน่นอน</p>
<p><strong>อัตราการจัดส่งล้มเหลว 15%</strong> เพิ่มขึ้นจากข้อจำกัดเวลาและการวางแผนที่ไม่เหมาะสม</p>
<p><strong>การใช้ประโยชน์ของยานพาหนะต่ำ</strong> เพียง 65% ของศักยภาพเต็ม</p>
<h3>Target Market (B2B)</h3>
<p><strong>บริษัทขนส่งและโลจิสติกส์</strong> เช่น Kerry Express, Flash Express, J&amp;T Express</p>
<p><strong>ร้านค้าออนไลน์ขนาดใหญ่</strong> เช่น Shopee, Lazada merchants ที่มีระบบจัดส่งเป็นของตัวเอง</p>
<p><strong>Chain stores และ retail outlets</strong> เช่น 7-Eleven, CP Fresh Mart, Central Food Hall</p>
<p><strong>Service Area:</strong> กรุงเทพมหานครและปริมณฑล (62 เขต)</p>
<h2>Stakeholders</h2>
<h3>Primary Stakeholders</h3>
<p><strong>บริษัทขนส่งและโลจิสติกส์</strong> - ลูกค้าหลักที่จะใช้ระบบ
<strong>Operations Managers</strong> - ผู้ใช้งานระบบในการวางแผนเส้นทาง
<strong>Delivery Drivers</strong> - ผู้ใช้แอปพลิเคชันในการนำทางและจัดส่ง
<strong>End Customers</strong> - ผู้รับสินค้าที่ได้รับประโยชน์จากการจัดส่งที่รวดเร็วและแม่นยำ</p>
<h3>Secondary Stakeholders</h3>
<p><strong>ร้านค้าพันธมิตร</strong> - แหล่งสินค้าและจุดรับสินค้า
<strong>IT และ Data Analytics Teams</strong> - ผู้ดูแลระบบและวิเคราะห์ข้อมูล
<strong>Fleet Management Teams</strong> - ผู้จัดการยานพาหนะและทรัพยากร</p>
<h3>Supporting Stakeholders</h3>
<p><strong>Map API Providers</strong> - Google Maps, HERE Maps สำหรับข้อมูลเส้นทางและจราจร
<strong>Cloud Infrastructure Providers</strong> - AWS สำหรับการให้บริการ cloud computing
<strong>Government Traffic Authorities</strong> - แหล่งข้อมูลจราจรและข้อมูลถนน</p>

### Objectives

***

## Business Objectives (Quantitative)
ลดเวลาจัดส่งเฉลี่ย 30% จาก 45 นาที เป็น 31 นาที ต่อออเดอร์
ลดค่าใช้จ่ายน้ำมัน 25% ผ่านการเลือกเส้นทางที่เหมาะสมและการลดระยะทางรวม
เพิ่มความพึงพอใจลูกค้า จาก 3.2/5 เป็น 4.5/5 ผ่านการจัดส่งที่ตรงเวลา
เพิ่มจำนวนการจัดส่งต่อวัน 20% ด้วยประสิทธิภาพที่ดีขึ้นของแต่ละคันรถ
เพิ่มการใช้ประโยชน์ของยานพาหนะ จาก 65% เป็น 85%

## Business Impact
ลดต้นทุนดำเนินงาน ประมาณ 2.5-3 ล้านบาทต่อปี สำหรับบริษัทขนาดกลาง
เพิ่มรายได้ จากการรับออเดอร์ได้มากขึ้นในเวลาเดียวกัน
เสริมสร้างภาพลักษณ์ ในการให้บริการที่รวดเร็วและเชื่อถือได้
ลดการปล่อยมลพิษ จากการใช้น้ำมันที่มีประสิทธิภาพและเส้นทางที่สั้นลง