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

# Problem Statement

## Executive Summary

Last-mile delivery ในปัจจุบันประสบปัญหาด้านประสิทธิภาพอย่างรุนแรง โดยเฉพาะในเขตกรุงเทพมหานครและปริมณฑลที่มีการจราจรหนาแน่น ส่งผลกระทบต่อเศรษฐกิจและความพึงพอใจของลูกค้าอย่างมีนัยสำคัญ

## Economic Impact and Industry Statistics

### Global Last-Mile Delivery Cost Crisis

**ต้นทุน Last-mile Delivery สูงเป็นประวัติการณ์**
- Last-mile delivery คิดเป็น **53% ของต้นทุนการจัดส่งทั้งหมด** เพิ่มขึ้นจาก 41% ในปี 2018 (Cascadia, 2024)
- คิดเป็นสัดส่วนสูงถึง **30% ของต้นทุน e-commerce orders** ทั้งหมด (McKinsey & Company, 2023)
- Last-mile delivery market มูลค่า **140.48 พันล้านดอลลาร์สหรัฐในปี 2023** และคาดว่าจะถึง 200.42 พันล้านดอลลาร์สหรัฐในปี 2027

### Thailand's Logistics Performance Gap

**ต้นทุนโลจิสติกส์ของไทยสูงกว่าค่าเฉลี่ยโลก**
- ต้นทุนโลจิสติกส์ของไทย **13.7% ของ GDP** สูงกว่าค่าเฉลี่ยโลก 10.8% (Thailand's Logistics Report, 2021)
- ความแตกต่างนี้แสดงถึงโอกาสในการประหยัดได้ **ถึง 500 พันล้านบาทต่อปี** หากไทยสามารถปรับต้นทุนให้สอดคล้องกับมาตรฐานโลก
- การปรับปรุงนี้จะช่วยเพิ่มความสามารถในการแข่งขันของอุตสาหกรรมไทยในตลาดโลกอย่างมีนัยสำคัญ

### Bangkok Traffic Congestion Crisis

**ปัญหาการจราจรในกรุงเทพฯ**
- กรุงเทพฯ อยู่**อันดับ 4 ของเมืองที่มีการจราจรติดขัดมากที่สุดในโลก** ด้วย Traffic Congestion Index 40.63 (Traffic Index, 2025)
- การจราจรติดขัดสร้างความสูญเสีย**น้ำมันมูลค่า 97 ล้านบาทต่อวัน** (Fun Events Asia, 2024)
- **ต้นทุนการจราจรติดขัดต่อรถยนต์** ในกรุงเทพฯ อยู่ที่ 77,021-76,155 บาทต่อปี (2,567-2,538 ดอลลาร์สหรัฐ) (Beerkaew et al., 2024)

## Current Operational Challenges

### Infrastructure Limitations

**ปัญหาโครงสร้างพื้นฐาน**
- กรุงเทพฯ มี**รถยนต์และรถจักรยานยนต์ 9.7 ล้านคัน** ซึ่งมากกว่าที่ถนนสามารถรองรับได้ถึง **8 เท่า** (Transport in Bangkok, Wikipedia, 2024)
- มีพื้นที่ผิวถนน**เพียง 8%** เปรียบเทียบกับ **20-30% ในเมืองตะวันตก** (Transport in Bangkok, Wikipedia, 2024)
- รถและรถจักรยานยนต์เพิ่มขึ้น**ทุกวันละ 700 และ 400 คัน** ตามลำดับ

### Business Sustainability Issues

**ความไม่มีประสิทธิภาพของระบบปัจจุบัน**
- **ไม่มีบริษัทจัดส่งใดในไทยสามารถทำกำไรได้** จากการสนทนากับบริษัทต่าง ๆ (TechWire Asia, 2022)
- มีปัญหา**การสูญเสียประสิทธิภาพในการจัดการจัดส่ง** โดยเฉพาะในเส้นทางชานเมือง
- **ราคาในปัจจุบันไม่สามารถรักษาอยู่ได้** และจะเห็นการรวมตัวของอุตสาหกรรมเพื่อให้เกิดผลกระทบที่เป็นประโยชน์ต่อราคา

### Operational Inefficiencies

**ความท้าทายใน Last-mile Operations**
- ปัญหา**ความผิดปกติของเส้นทางใน last-mile delivery** พร้อมกับอัตราการหมุนเวียนของคนขับสูง
- ต้องการ**คนขับที่มีทักษะและความเป็นมืออาชีพ** ในการจัดการกับลูกค้าที่แตกต่างกัน
- การจัดส่ง B2B ไปยังเส้นทางที่จัดตั้งขึ้นแล้วมีความแตกต่างจากการจัดส่งด่วน
- **เวลาการจัดส่งเป็นความท้าทายอีกประการหนึ่ง** มีการสูญเสียประสิทธิภาพในการจัดการการจัดส่ง

---

## References

1. Cascadia. (2024). Share of last-mile delivery costs out of total shipping costs in 2018 and 2023. *Statista*. Retrieved from https://www.statista.com/statistics/1434298/last-mile-share-of-total-shipping-costs/

2. McKinsey & Company study cited in LinkedIn article "Delivering the Goods: The Last-Mile Logistics Revolution in the Philippines and Thailand" (October 26, 2023)

3. Contimod. (2025). 20+ Last-Mile Delivery Statistics & Data Must Know in 2025. Retrieved from https://www.contimod.com/last-mile-statistics/

4. Factory Logistics Improvement: A Case Study Analysis of Companies in Northern Thailand, 2022–2024. (September 9, 2024). *MDPI*. Retrieved from https://www.mdpi.com/2305-6290/8/3/88

5. Traffic Index. (2025). Bangkok Traffic Congestion Report - Monthly Traffic Congestion in Bangkok (2017-2025). Retrieved from https://trafficindex.org/bangkok/

6. Fun Events Asia. (March 11, 2024). Why is Bangkok Traffic So Bad During Rush Hour? Retrieved from https://funeventsasia.com/why-bangkok-traffic-bad/

7. Beerkaew, A., Jarungrattanapong, R., Nabangchang, O., & Tambunlertchai, K. (2024). The Cost of Traffic Congestion and Marginal Cost of Delay in Bangkok Metropolis. *Asian Journal of Applied Economics*, 31(2), 50–64.

8. Transport in Bangkok. (2024). *Wikipedia*. Retrieved from https://en.wikipedia.org/wiki/Transport_in_Bangkok

9. TechWire Asia. (April 12, 2022). Thailand's last-mile delivery market facing an oversupply. Retrieved from https://techwireasia.com/2022/04/thailands-last-mile-delivery-market-facing-an-oversupply/

10. Megatech Thailand. (September 22, 2020). THE LAST-MILE SHOWDOWN. Retrieved from https://megatechthailand.com/en/logistics-suppy-chain/the-last-mile-showdown

***

## Objectives

Business Objectives (Quantitative)
- ลดเวลาจัดส่งเฉลี่ย 30% จาก 45 นาที เป็น 31 นาที ต่อออเดอร์
- ลดค่าใช้จ่ายน้ำมัน 25% ผ่านการเลือกเส้นทางที่เหมาะสมและการลดระยะทางรวม
- เพิ่มความพึงพอใจลูกค้า จาก 3.2/5 เป็น 4.5/5 ผ่านการจัดส่งที่ตรงเวลา
- เพิ่มจำนวนการจัดส่งต่อวัน 20% ด้วยประสิทธิภาพที่ดีขึ้นของแต่ละคันรถ
- เพิ่มการใช้ประโยชน์ของยานพาหนะ จาก 65% เป็น 85%

Business Impact
- ลดต้นทุนดำเนินงาน ประมาณ 2.5-3 ล้านบาทต่อปี สำหรับบริษัทขนาดกลาง
- เพิ่มรายได้ จากการรับออเดอร์ได้มากขึ้นในเวลาเดียวกัน
- เสริมสร้างภาพลักษณ์ ในการให้บริการที่รวดเร็วและเชื่อถือได้
- ลดการปล่อยมลพิษ จากการใช้น้ำมันที่มีประสิทธิภาพและเส้นทางที่สั้นลง


## **Data Sources**

### Primary Data Sources
**Order Management System (Structured)**
* Database: PostgreSQL (AWS RDS)
* ข้อมูล: order_id, customer_address, delivery_time_window, package_details, priority_level
* Volume: 3,000-5,000 orders ต่อวัน
* Update frequency: Real-time

**GPS Tracking Data (Semi-structured)**
*Format: JSON streams from mobile tracking applications
*ข้อมูล: vehicle_id, latitude, longitude, timestamp, speed, direction
*Update frequency: ทุก 10-15 วินาที ระหว่างการจัดส่ง
*Volume: 50 vehicles × 240 data points/hour = 288,000 data points/day

**Traffic and Route Data (Semi-structured)**
*Source: Google Maps API, HERE Maps API
*ข้อมูล: real-time traffic conditions, estimated travel time, route alternatives
*Update frequency: ทุก 2-5 นาที
*Volume: 15,000-25,000 API calls ต่อวัน

### Supporting Data Sources
**Historical Delivery Performance (Structured)**
*Database: PostgreSQL historical tables
*ข้อมูล: 3 ปีที่ผ่านมาของรูปแบบการจัดส่ง, เวลาที่ใช้, ปัญหาที่เกิดขึ้น
*Volume: 2.5 million historical records

**Weather Data (Semi-structured)**
*Source: OpenWeatherMap API
*ข้อมูล: temperature, rainfall, visibility, wind speed
*Impact: ส่งผลต่อความเร็วในการขับขี่และเวลาการจัดส่ง

**Driver Application Usage Data (Semi-structured)**
*Format: Application logs and user behavior data
*ข้อมูล: delivery status updates, navigation usage, break times, exceptions

## **5Vs Snapshot Analysis**
### Volume
* คำสั่งซื้อ: 3,000–5,000 รายการ/วัน
* การติดตาม GPS: 288,000 จุดข้อมูล/วัน จากรถ 50 คัน
* การเรียกใช้งาน API: 20,000 ครั้ง/วัน สำหรับแผนที่/การจราจร
* บันทึกการทำงานของแอปพลิเคชัน (Application Logs): ประมาณ 500MB/วัน
* ปริมาณรวมต่อวัน: 2–3 GB/วัน หรือประมาณ 800GB–1TB ต่อปี
### Velocity
* การอัปเดตการติดตาม GPS ทุก ๆ 10–15 วินาที
* การคำนวณเส้นทางใหม่ต้องเสร็จสิ้นภายใน 30 วินาที
* การอัปเดตข้อมูลการจราจรทุก ๆ 2–5 นาที
* การอัปเดตสถานะคำสั่งซื้อแบบเรียลไทม์สำหรับการติดตามของลูกค้า
* การรีเฟรชแดชบอร์ดทุก ๆ 30 วินาที
### Variety
* Structured Data: PostgreSQL tables (orders, vehicles, routes, performance metrics)
* Semi-structured Data: JSON from GPS devices, API responses (maps, weather), mobile app logs
* Unstructured Data: Delivery photos, customer feedback text, driver notes, exception reports
### Veracity
* การสูญหายของสัญญาณ GPS ในอุโมงค์และพื้นที่อาคารสูง (ข้อมูลสูญหาย 5–8%)
* ความล่าช้าของ API ข้อมูลจราจรในชั่วโมงเร่งด่วน (ล่าช้า 1 นาที)
* ความผิดพลาดจากการกรอกข้อมูลด้วยตนเองของคนขับ (อัตราความผิดพลาด 3–5%)
* ปัญหาการเชื่อมต่อเครือข่ายที่ส่งผลกระทบต่อการอัปเดตแบบเรียลไทม์
### Value
* การลดต้นทุนด้วยการประหยัดเชื้อเพลิงและการวางแผนเส้นทางที่เหมาะสม
* การเพิ่มประสิทธิภาพการดำเนินงานและความสามารถในการจัดส่ง
* การยกระดับความพึงพอใจและการรักษาลูกค้า
* การสร้างความได้เปรียบในการแข่งขันผ่านความเป็นผู้นำด้านเทคโนโลยี
* การลดผลกระทบต่อสิ่งแวดล้อม