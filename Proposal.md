# DeliveryGenie: AI-based Route Optimization for Last-Mile Delivery

## ข้อมูลโครงการ

**ชื่อโครงการ:** DeliveryGenie - AI-based Route Optimization for Last-Mile Delivery  
**รายวิชา:** CS341 Big Data Engineering  
**ปีการศึกษา:** 2568  
**Repository:** [https://github.com/KittiphonKamnuan/DeliveryGenie](https://github.com/KittiphonKamnuan/DeliveryGenie)

## สมาชิกในทีม (4 คน)

| ชื่อ | รหัสนักศึกษา | GitHub | บทบาท |
|------|------------|--------|------|
| กิตติธัช เด่นสกุลประเสริฐ | 6609650079 | [[@Kittithatdensakulprasert](https://github.com/Kittithatdensakulprasert)](https://github.com/Kittithatdensakulprasert) | Backend Developer |
| กิตติภณ คำนวล | 6609650186 | [[@KittiphonKamnuan](https://github.com/KittiphonKamnuan)](https://github.com/KittiphonKamnuan) | Project Manager |
| พชร พรพงศ์ | 6609650509 | [[@Phachara6609650509](https://github.com/Phachara6609650509)](https://github.com/Phachara6609650509) | Frontend Developer |
| จุติณัฏฐ์ รัตนะมงคลกุล | 6609650228 | [[@Jutinut-BBBOMB](https://github.com/Jutinut-BBBOMB)](https://github.com/Jutinut-BBBOMB) | Data Engineer |

---

# Problem Statement

Last-mile delivery ในปัจจุบันประสบปัญหาด้านประสิทธิภาพอย่างรุนแรง โดยเฉพาะในเขตกรุงเทพมหานครและปริมณฑลที่มีการจราจรหนาแน่น ส่งผลกระทบต่อเศรษฐกิจและความพึงพอใจของลูกค้าอย่างมีนัยสำคัญ

## ผลกระทบทางเศรษฐกิจและสถิติอุตสาหกรรม

### วิกฤตต้นทุน Last-Mile Delivery ระดับโลก

**ต้นทุน Last-mile Delivery สูงเป็นประวัติการณ์**
- Last-mile delivery คิดเป็น **53% ของต้นทุนการจัดส่งทั้งหมด** เพิ่มขึ้นจาก 41% ในปี 2018 (Cascadia, 2024)
- คิดเป็นสัดส่วนสูงถึง **30% ของต้นทุน e-commerce orders** ทั้งหมด (McKinsey & Company, 2023)
- Last-mile delivery market มูลค่า **140.48 พันล้านดอลลาร์สหรัฐในปี 2023** และคาดว่าจะถึง 200.42 พันล้านดอลลาร์สหรัฐในปี 2027

### ช่องว่างประสิทธิภาพโลจิสติกส์ของไทย

**ต้นทุนโลจิสติกส์ของไทยสูงกว่าค่าเฉลี่ยโลก**
- ต้นทุนโลจิสติกส์ของไทย **13.7% ของ GDP** สูงกว่าค่าเฉลี่ยโลก 10.8% (Thailand's Logistics Report, 2021)
- ความแตกต่างนี้แสดงถึงโอกาสในการประหยัดได้ **ถึง 500 พันล้านบาทต่อปี** หากไทยสามารถปรับต้นทุนให้สอดคล้องกับมาตรฐานโลก
- การปรับปรุงนี้จะช่วยเพิ่มความสามารถในการแข่งขันของอุตสาหกรรมไทยในตลาดโลกอย่างมีนัยสำคัญ

### วิกฤตการจราจรติดขัดในกรุงเทพฯ

**ปัญหาการจราจรในกรุงเทพฯ**
- กรุงเทพฯ อยู่**อันดับ 4 ของเมืองที่มีการจราจรติดขัดมากที่สุดในโลก** ด้วย Traffic Congestion Index 40.63 (Traffic Index, 2025)
- การจราจรติดขัดสร้างความสูญเสีย**น้ำมันมูลค่า 97 ล้านบาทต่อวัน** (Fun Events Asia, 2024)
- **ต้นทุนการจราจรติดขัดต่อรถยนต์** ในกรุงเทพฯ อยู่ที่ 77,021-76,155 บาทต่อปี (2,567-2,538 ดอลลาร์สหรัฐ) (Beerkaew et al., 2024)

## ความท้าทายในการดำเนินงานปัจจุบัน

### ข้อจำกัดด้านโครงสร้างพื้นฐาน

**ปัญหาโครงสร้างพื้นฐาน**
- กรุงเทพฯ มี**รถยนต์และรถจักรยานยนต์ 9.7 ล้านคัน** ซึ่งมากกว่าที่ถนนสามารถรองรับได้ถึง **8 เท่า** (Transport in Bangkok, Wikipedia, 2024)
- มีพื้นที่ผิวถนน**เพียง 8%** เปรียบเทียบกับ **20-30% ในเมืองตะวันตก** (Transport in Bangkok, Wikipedia, 2024)
- รถและรถจักรยานยนต์เพิ่มขึ้น**ทุกวันละ 700 และ 400 คัน** ตามลำดับ

### ปัญหาความยั่งยืนทางธุรกิจ

**ความไม่มีประสิทธิภาพของระบบปัจจุบัน**
- **ไม่มีบริษัทจัดส่งใดในไทยสามารถทำกำไรได้** จากการสนทนากับบริษัทต่าง ๆ (TechWire Asia, 2022)
- มีปัญหา**การสูญเสียประสิทธิภาพในการจัดการจัดส่ง** โดยเฉพาะในเส้นทางชานเมือง
- **ราคาในปัจจุบันไม่สามารถรักษาอยู่ได้** และจะเห็นการรวมตัวของอุตสาหกรรมเพื่อให้เกิดผลกระทบที่เป็นประโยชน์ต่อราคา

### ความไม่มีประสิทธิภาพในการดำเนินงาน

**ความท้าทายใน Last-mile Operations**
- ปัญหา**ความผิดปกติของเส้นทางใน last-mile delivery** พร้อมกับอัตราการหมุนเวียนของคนขับสูง
- ต้องการ**คนขับที่มีทักษะและความเป็นมืออาชีพ** ในการจัดการกับลูกค้าที่แตกต่างกัน
- การจัดส่ง B2B ไปยังเส้นทางที่จัดตั้งขึ้นแล้วมีความแตกต่างจากการจัดส่งด่วน
- **เวลาการจัดส่งเป็นความท้าทายอีกประการหนึ่ง** มีการสูญเสียประสิทธิภาพในการจัดการการจัดส่ง

## โอกาสทางตลาดและศักยภาพการเติบโต

### การคาดการณ์การเติบโตของอุตสาหกรรม

**การเติบโตของตลาด**
- ตลาร **logistics ของไทยคาดว่าจะเติบโต 18.89 พันล้านดอลลาร์สหรัฐ** ระหว่างปี 2021-2026 (TechWire Asia, 2022)
- ตลาด **last-mile delivery ในเอเชียแปซิฟิกคาดว่าจะเติบโต** จาก 500.3 ล้านดอลลาร์สหรัฐในปี 2018 เป็น **2,292.6 ล้านดอลลาร์สหรัฐในปี 2027** พร้อมกับ CAGR 19.0% (Megatech Thailand, 2020)

### ศักยภาพผลกระทบทางธุรกิจ

**ผลกระทบทางธุรกิจที่คาดการณ์ได้**
- การปรับปรุงการจัดการขนส่งสามารถให้**การประหยัดต้นทุนสูงสุด 25%** และปรับปรุงประสิทธิภาพการจัดส่ง (Factory Logistics Improvement Study, 2024)
- การยกระดับการจัดการคลังสินค้าและสินค้าคงคลังนำไปสู่**การลดต้นทุนสินค้าคงคลังสูงสุด 55%**
- การปรับปรุงการบริหารโลจิสติกส์ส่งผลให้**ประหยัดต้นทุนสูงสุด 20%** และเพิ่มความสามารถในการวางแผน

---

# Objectives

## วัตถุประสงค์ทางธุรกิจ (เชิงปริมาณ)

**การปรับปรุงประสิทธิภาพการดำเนินงาน**
- **ลดเวลาจัดส่งเฉลี่ย 30%** จาก 45 นาที เป็น 31 นาที ต่อออเดอร์
- **ลดค่าใช้จ่ายน้ำมัน 25%** ผ่านการเลือกเส้นทางที่เหมาะสมและการลดระยะทางรวม
- **เพิ่มความพึงพอใจลูกค้า** จาก 3.2/5 เป็น 4.5/5 ผ่านการจัดส่งที่ตรงเวลา
- **เพิ่มจำนวนการจัดส่งต่อวัน 20%** ด้วยประสิทธิภาพที่ดีขึ้นของแต่ละคันรถ
- **เพิ่มการใช้ประโยชน์ของยานพาหนะ** จาก 65% เป็น 85%

## ผลกระทบทางธุรกิจ

**ผลประโยชน์ทางเศรษฐกิจ**
- **ลดต้นทุนดำเนินงาน** ประมาณ 2.5-3 ล้านบาทต่อปี สำหรับบริษัทขนาดกลาง
- **เพิ่มรายได้** จากการรับออเดอร์ได้มากขึ้นในเวลาเดียวกัน
- **เสริมสร้างภาพลักษณ์** ในการให้บริการที่รวดเร็วและเชื่อถือได้
- **ลดการปล่อยมลพิษ** จากการใช้น้ำมันที่มีประสิทธิภาพและเส้นทางที่สั้นลง

---

# Data Sources

## แหล่งข้อมูลหลัก

### ระบบจัดการคำสั่งซื้อ (Structured Data)
- **ฐานข้อมูล:** PostgreSQL (AWS RDS)
- **ข้อมูล:** order_id, customer_address, delivery_time_window, package_details, priority_level
- **ปริมาณ:** 3,000-5,000 orders ต่อวัน
- **ความถี่การอัปเดต:** Real-time

### ข้อมูล GPS Tracking (Semi-structured Data)
- **รูปแบบ:** JSON streams จากแอปพลิเคชันติดตามมือถือ
- **ข้อมูล:** vehicle_id, latitude, longitude, timestamp, speed, direction
- **ความถี่การอัปเดต:** ทุก 10-15 วินาที ระหว่างการจัดส่ง
- **ปริมาณ:** 50 vehicles × 240 data points/hour = 288,000 data points/day (จำลองข้อมูล)

### ข้อมูลการจราจรและเส้นทาง (Semi-structured Data)
- **แหล่งข้อมูล:** Google Maps API, HERE Maps API
- **ข้อมูล:** real-time traffic conditions, estimated travel time, route alternatives
- **ความถี่การอัปเดต:** ทุก 2-5 นาที
- **ปริมาณ:** 15,000-25,000 API calls ต่อวัน (ประมาณการ)

## แหล่งข้อมูลสนับสนุน

### ประวัติผลงานการจัดส่ง (Structured Data)
- **ฐานข้อมูล:** PostgreSQL historical tables
- **ข้อมูล:** 3 ปีที่ผ่านมาของรูปแบบการจัดส่ง, เวลาที่ใช้, ปัญหาที่เกิดขึ้น
- **ปริมาณ:** 2.5 ล้าน historical records (จำลองข้อมูล)

### ข้อมูลสภาพอากาศ (Semi-structured Data)
- **แหล่งข้อมูล:** OpenWeatherMap API
- **ข้อมูล:** temperature, rainfall, visibility, wind speed
- **ผลกระทบ:** ส่งผลต่อความเร็วในการขับขี่และเวลาการจัดส่ง

### ข้อมูลการใช้งานแอปพลิเคชันของคนขับ (Semi-structured Data)
- **รูปแบบ:** Application logs และ user behavior data
- **ข้อมูล:** delivery status updates, navigation usage, break times, exceptions

---

# 5Vs Snapshot Analysis

## ปริมาณ (Volume)
**การสร้างข้อมูลรายวัน:**
- **คำสั่งซื้อ:** 3,000-5,000 records/day
- **การติดตาม GPS:** 288,000 data points/day จากรถ 50 คัน
- **การเรียก API:** 20,000 map/traffic requests/day
- **Application Logs:** ~500MB/day
- **ปริมาณรวมต่อวัน: 2-3 GB/day, 800GB-1TB ต่อปี**

## ความเร็ว (Velocity)
**ข้อกำหนดการประมวลผลแบบ Real-time:**
- การอัปเดต GPS tracking ทุก 10-15 วินาที
- การคำนวณเส้นทางใหม่ต้องเสร็จภายใน 30 วินาที
- การอัปเดตข้อมูลการจราจรทุก 2-5 นาที
- การอัปเดตสถานะออเดอร์แบบ live สำหรับการติดตามลูกค้า
- การรีเฟรช dashboard ทุก 30 วินาที

## ความหลากหลาย (Variety)
**Structured Data:** PostgreSQL tables (orders, vehicles, routes, performance metrics)

**Semi-structured Data:** JSON จาก GPS devices, API responses (maps, weather), mobile app logs

**Unstructured Data:** ภาพการจัดส่ง, ข้อความ feedback จากลูกค้า, บันทึกคนขับ, รายงานปัญหา

## ความน่าเชื่อถือ (Veracity)
**ความท้าทายด้านคุณภาพข้อมูล:**
- การสูญหายสัญญาณ GPS ในอุโมงค์และพื้นที่อาคารสูง (การสูญเสียข้อมูล 5-8%)
- ความล่าช้าของ Traffic API ในชั่วโมงเร่งด่วน (ล่าช้า 2-5 นาที)
- ข้อผิดพลาดจากการใส่ข้อมูลด้วยตนเองของคนขับ (อัตราข้อผิดพลาด 3-5%)
- ปัญหาการเชื่อมต่อเครือข่ายที่ส่งผลต่อการอัปเดต real-time
- **การแก้ไข:** Data validation pipelines, anomaly detection, interpolation algorithms

## คุณค่า (Value)
**การสร้างคุณค่าทางธุรกิจ:**
- การลดต้นทุนผ่านการประหยัดเชื้อเพลิงและการปรับปรุงเส้นทาง
- การเพิ่มประสิทธิภาพการดำเนินงานและความสามารถในการจัดส่ง
- การเพิ่มความพึงพอใจและการรักษาลูกค้า
- ความได้เปรียบในการแข่งขันผ่านความเป็นผู้นำด้านเทคโนโลยี
- การลดผลกระทบต่อสิ่งแวดล้อม

---

# Initial Planning

## เฟส 1: การรับและเก็บข้อมูล (สัปดาห์ที่ 1-4)
**Checkpoint #1 (17 กันยายน 2568)**

### งานหลักที่ต้องดำเนินการ

#### การจัดเตรียมฐานข้อมูล
- **ออกแบบ PostgreSQL schema** และการดำเนินการ
- โครงสร้างตารางสำหรับ orders, vehicles, routes, GPS logs
- การปรับปรุง indexes เพื่อประสิทธิภาพ query
- การตั้งค่า connection pooling

#### การรวม API
- **การรวม Google Maps API** สำหรับข้อมูลการกำหนดเส้นทางและการจราจร
- เครื่องมือสร้างข้อมูล GPS จำลองสำหรับการจำลองการติดตามยานพาหนะ
- การตั้งค่า real-time data ingestion pipeline
- การดำเนินการจัดการ rate limiting และ error handling

#### กรอบการทำงานด้านคุณภาพข้อมูล
- การตรวจสอบและทำความสะอาดข้อมูลนำเข้า
- การตรวจจับและจัดการข้อมูลซ้ำ
- การติดตามความสมบูรณ์ของข้อมูล
- การตรวจจับความผิดปกติสำหรับพิกัด GPS

### ผู้รับผิดชอบและการแบ่งงาน
- **จุติณัฏฐ์ (Data Engineer):** Database design, Data pipeline setup
- **กิตติธัช (Backend Developer):** API integration, WebSocket implementation
- **กิตติภณ (Project Manager):** Project coordination, Documentation
- **พชร (Frontend Developer):** Initial UI mockups, Design system

---

## เฟส 2: การแปลงและประมวลผลข้อมูล (สัปดาห์ที่ 5-8)
**Checkpoint #2 (8 ตุลาคม 2568)**

### การพัฒนา ETL Pipeline
- **Background job processing** ด้วย Bull Queue
- การย้ายและแปลงข้อมูลในอดีต
- การรวมข้อมูลสำหรับการวิเคราะห์และรายงาน
- การปรับปรุงประสิทธิภาพสำหรับ dataset ขนาดใหญ่

### การดำเนินการตรรกะทางธุรกิจ
- **อัลกอริธึมการคำนวณเส้นทาง** (การดำเนินการเบื้องต้น)
- โมเดลการประมาณเวลาการจัดส่ง
- ตรรกะการกำหนดยานพาหนะ
- ระบบการจัดลำดับความสำคัญของคำสั่งซื้อ

### การพัฒนา API
- **Core REST APIs** สำหรับการจัดการคำสั่งซื้อ
- APIs การติดตามยานพาหนะ
- Route optimization endpoints
- การเชื่อมต่อ WebSocket แบบ real-time

### ผู้รับผิดชอบและการแบ่งงาน
- **จุติณัฏฐ์ (Data Engineer):** ETL pipeline, Data processing
- **กิตติธัช (Backend Developer):** API development, Route optimization
- **พชร (Frontend Developer):** Dashboard components development
- **กิตติภณ (Project Manager):** Integration coordination, Testing

---

## เฟส 3: AI/ML และการวิเคราะห์ (สัปดาห์ที่ 9-12)
**Checkpoint #3 (22 ตุลาคม 2568)**

### เครื่องมือปรับปรุงเส้นทาง
- **การดำเนินการอัลกอริธึมการปรับปรุงเส้นทาง**
- การรวมข้อมูลการจราจรแบบ real-time
- การปรับปรุงหลายวัตถุประสงค์ (เวลา, ระยะทาง, เชื้อเพลิง)
- กรอบการทดสอบ A/B สำหรับการเปรียบเทียบอัลกอริธึม

### Dashboard การวิเคราะห์
- **การติดตามประสิทธิภาพแบบ real-time**
- การวิเคราะห์แนวโน้มในอดีต
- การคำนวณการประหยัดต้นทุน
- เมตริกซ์ประสิทธิภาพคนขับ

### องค์ประกอบ Machine Learning
- โมเดลการคาดการณ์รูปแบบการจราจร
- การปรับปรุงการประมาณเวลาการจัดส่ง
- การวิเคราะห์พฤติกรรมลูกค้า
- ความสามารถการคาดการณ์ความต้องการ

### ผู้รับผิดชอบและการแบ่งงาน
- **กิตติธัช (Backend Developer):** Route optimization algorithm
- **พชร (Frontend Developer):** Analytics dashboard, User interface
- **จุติณัฏฐ์ (Data Engineer):** ML models, Data analytics
- **กิตติภณ (Project Manager):** User testing coordination

---

## เฟส 4: การรวมและการปรับใช้ (สัปดาห์ที่ 13-16)
**Final Deliverable (26 พฤศจิกายน 2568)**

### การปรับใช้ Production
- **การปรับใช้ AWS ECS** ด้วย auto-scaling
- กลยุทธ์การปรับปรุงฐานข้อมูลและการสำรองข้อมูล
- การดำเนินการและการทดสอบความปลอดภัย
- การทดสอบและการปรับปรุงประสิทธิภาพ

### การดำเนินการ User Interface ให้เสร็จสิ้น
- **Admin dashboard** สำหรับการจัดการการดำเนินงาน
- Driver mobile interface (responsive web app)
- Customer tracking interface
- เอกสารที่ครบถ้วน

### การทดสอบและการตรวจสอบ
- สถานการณ์การทดสอบแบบ end-to-end
- การประเมินประสิทธิภาพ
- การทดสอบการแทรกซึมด้านความปลอดภัย
- การทดสอบการยอมรับของผู้ใช้

### ผู้รับผิดชอบและการแบ่งงาน
- **ทีมทั้งหมด:** Integration testing, Documentation
- **กิตติภณ (Project Manager):** Final presentation, Project documentation
- **จุติณัฏฐ์ (Data Engineer):** AWS deployment, Performance optimization
- **พชร (Frontend Developer):** Final UI polish, User testing

---

# Success Criteria

## เมตริกซ์เชิงปริมาณ

### การปรับปรุงประสิทธิภาพ
- **การปรับปรุงเส้นทางลดระยะทางรวม 25%** เมื่อเปรียบเทียบกับพื้นฐาน
- **เวลาการจัดส่งเฉลี่ยต่อออเดอร์ลดลง 30%**
- **เวลาตอบสนองระบบ < 3 วินาทีสำหรับการคำนวณเส้นทาง**
- **ความพร้อมใช้งาน API > 99.5% ในระหว่างระยะเวลาการทดสอบ**

### ความสามารถในการประมวลผลข้อมูล
- **จัดการ 5,000+ orders ต่อวันโดยไม่มีการลดประสิทธิภาพ**
- **ประมวลผล GPS updates แบบ real-time จากรถ 50+ คันพร้อมกัน**
- **ดำเนินการ ETL processes ภายในกรอบเวลาที่กำหนด**
- **รักษาความถูกต้องของข้อมูล > 95% ในทุกแหล่งข้อมูล**

## เมตริกซ์เชิงคุณภาพ

### ประสบการณ์ผู้ใช้
- **คะแนนความพึงพอใจของผู้จัดการการดำเนินงาน > 4.0/5.0**
- **คะแนนการใช้งานระบบ > 80%**
- **การดำเนินการสถานการณ์การทดสอบการยอมรับของผู้ใช้ทั้งหมดสำเร็จ**
- **ความคิดเห็นเชิงบวกเกี่ยวกับฟังก์ชันการทำงานของ dashboard และความง่ายในการใช้งาน**

### ความเป็นเลิศทางเทคนิค
- **โค้ดที่สะอาด, บำรุงรักษาได้ด้วยการทดสอบครอบคลุม > 80%**
- **เอกสาร API ที่ครบถ้วนพร้อมตัวอย่าง**
- **สถาปัตยกรรมที่ปรับขนาดได้รองรับการพัฒนาในอนาคต**
- **การดำเนินการแนวปฏิบัติที่ดีที่สุดด้านความปลอดภัยที่ได้รับการตรวจสอบ**

## การสาธิตผลกระทบทางธุรกิจ

### การวิเคราะห์การประหยัดต้นทุน
- **การลดต้นทุนเชื้อเพลิงที่บันทึกไว้ผ่านการปรับปรุงเส้นทาง**
- **การคำนวณการประหยัดเวลาสำหรับคนขับและทีมการดำเนินงาน**
- **รายงานการเปรียบเทียบแสดงเมตริกซ์ประสิทธิภาพก่อน/หลัง**
- **การคาดการณ์ ROI สำหรับลูกค้าที่มีศักยภาพ**

### ความสมบูรณ์ของ Prototype
- **สภาพแวดล้อม demo ที่ทำงานได้อย่างสมบูรณ์**
- **การจำลองข้อมูลที่มีความเป็นจริงสำหรับการนำเสนอ**
- **การรวมกับบริการแผนที่จริง**
- **วัสดุการนำเสนอและเอกสารระดับมืออาชีพ**

## อ้างอิง

1. Cascadia. (2024). Share of last-mile delivery costs out of total shipping costs in 2018 and 2023. *Statista*. Retrieved from https://www.statista.com/statistics/1434298/last-mile-share-of-total-shipping-costs/

2. McKinsey & Company study cited in LinkedIn article "Delivering the Goods: The Last-Mile Logistics Revolution in the Philippines and Thailand" (October 26, 2023)

3. Contimod. (2025). 20+ Last-Mile Delivery Statistics & Data Must Know in 2025. Retrieved from https://www.contimod.com/last-mile-statistics/

4. Factory Logistics Improvement: A Case Study Analysis of Companies in Northern Thailand, 2022–2024. (September 9, 2024). *MDPI*. Retrieved from https://www.mdpi.com/2305-6290/8/3/88

5. Traffic Index. (2025). Bangkok Traffic Congestion Report - Monthly Traffic Congestion in Bangkok (2017-2025). Retrieved from https://trafficindex.org/bangkok/

6. Fun Events Asia. (March 11, 2024). Why is Bangkok Traffic So Bad During Rush Hour? Retrieved from https://funeventsasia.com/why-bangkok-traffic-bad/

7. Beerkaew, A., Jarungrattanapong, R., Nabangchang, O., & Tambunlertchai, K. (2024). The Cost of Traffic Congestion and Marginal Cost of Delay in Bangkok Metropolis. *Asian Journal of Applied Economics*, 31(2), 50–64.

8. Transport in Bangkok. (2024). *Wikipedia*. Retrieved from https://en.wikipedia.org/wiki/Transport_in_Bangkok

9. TechWire Asia. (April 12, 2022). Thailand's last-mile delivery market facing an oversupply. Retrieved from https://techwireasia.com/2022/04/thailands-last-mile-delivery-market-facing-an-oversupuly/

10. Megatech Thailand. (September 22, 2020). THE LAST-MILE SHOWDOWN. Retrieved from https://megatechthailand.com/en/logistics-suppy-chain/the-last-mile-showdown/