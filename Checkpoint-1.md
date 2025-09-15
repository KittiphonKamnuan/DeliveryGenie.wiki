## 1. Data Source Analysis & Ingestion Strategy

<img width="1602" height="501" alt="Screenshot 2025-09-15 171113" src="https://github.com/user-attachments/assets/e5906404-0717-49fb-98fd-a4e0937d24ff" />

# การออกแบบ Workflow ของ Ingestion → Storage พร้อมเหตุผล

### 1.1 GPS Tracking Data

Pattern: Streaming + Unbounded

Way: Message Queues (Redis Bull Queue)

Frequency: Real-time (10-15 seconds)

Volume: ~22M datapoints/day

เหตุผล: ต้องการ real-time processing สำหรับ route optimization, asynchronous เพื่อรองรับ high volume

### 1.2 Order Management System

Pattern: Differential + Pull

Way: Change Data Capture (CDC)

Frequency: Near real-time

Volume: 120,000-300,000 orders/day

เหตุผล: จับการเปลี่ยนแปลงสถานะ order แบบ incremental, ประหยัดทรัพยากรกว่า full snapshot

### 1.3 Traffic Data

Pattern: Micro-batch + Pull

Way: APIs (Google Maps)

Frequency: ทุก 2-5 นาที

Volume: API rate limit 2,500 requests/day

เหตุผล: ปฏิบัติตาม API limitations, ข้อมูลการจราจรเปลี่ยนแปลงไม่บ่อยมาก

### 1.4 Weather Data

Pattern: Snapshot + Pull

Way: APIs (กรมอุตุนิยมวิทยา)

Frequency: ทุก 10-15 นาที

Volume: เล็ก (~MB/day)

เหตุผล: ข้อมูลไม่ critical, full snapshot เพียงพอและง่ายต่อการจัดการ

### 1.5 Historical Delivery Data

Pattern: Snapshot + Pull

Way: Direct Database Connection

Frequency: One-time/Daily batch

Volume: 3 ปีของข้อมูล

เหตุผล: Bulk load สำหรับ ML training, direct connection มีประสิทธิภาพสูง

## 2. Exploratory Data Analysis (EDA)


### 2.1. สถิติเบื้องต้นของข้อมูล

* คำสั่งซื้อ: จำนวนระเบียนต่อวันอยู่ระหว่าง 120,000–300,000 รายการ แสดงถึงปริมาณข้อมูลสูงและต้องการการจัดการอย่างมีประสิทธิภาพ

* GPS Tracking: มีจุดข้อมูลประมาณ 22 ล้านจุด/วัน ข้อมูลละเอียดสูง ต้องประมวลผลแบบเรียลไทม์

* Google Maps Traffic: ข้อมูล API ประมาณ 2,500 คำขอ/วัน เป็นข้อมูล semi-structured สำหรับคำนวณ ETA และวิเคราะห์เส้นทาง

* Weather Data: ปริมาณเล็ก (~MB/วัน) ใช้สำหรับวิเคราะห์ผลกระทบของสภาพอากาศต่อเวลาจัดส่ง

* Historical Delivery Data: 3 ปีของข้อมูล ใช้สำหรับวิเคราะห์รูปแบบการจัดส่งและปรับปรุงโมเดล

### 2.2. การจัดการค่าที่หายไป (Missing Values)

* คำสั่งซื้อ: ตรวจสอบฟิลด์ delivery_time_window และ priority_level พบค่าหายไปบางส่วน จัดการโดยเติมค่าเฉลี่ยหรือเว้นระเบียนที่หายมากเกินไป

* GPS Tracking: จุดข้อมูลบางจุดอาจขาด speed หรือ direction เกิดจากสัญญาณ GPS ไม่เสถียร

* Traffic & Weather: ค่าที่หายไปน้อย เนื่องจากเป็นข้อมูลอัปเดตอัตโนมัติจาก API

### 2.3. การกระจายของข้อมูล (Data Distribution)

* Delivery Time Window: การจัดส่งมีความหนาแน่นสูงช่วงเช้าและเย็น สอดคล้องกับชั่วโมงเร่งด่วนของการจราจร

* Priority Level: ส่วนใหญ่เป็น High priority ส่งผลต่อการวางแผนเส้นทางและทรัพยากรที่ใช้ในการจัดส่ง

* Distance / Duration: มีการกระจายกว้างขึ้นตามพื้นที่จัดส่งและการจราจร

### 2.4. การตรวจสอบค่าผิดปกติ (Outliers)

* GPS Tracking: พบค่าความเร็วสูงเกินจริง (>120 km/h) หรือพิกัดอยู่นอกประเทศไทย

* Historical Delivery Data: บางระเบียนเวลาจัดส่งผิดปกติ (เช่น ใช้เวลามากเกินไป)

### 2.5. ข้อเสนอแนะสำหรับการปรับปรุงคุณภาพข้อมูล

* จัดการค่าที่หายไป: กำหนดนโยบายชัดเจน เช่น เติมค่าด้วยค่าเฉลี่ยหรือเว้นระเบียนที่หายมากเกินไป

* ตรวจสอบค่าผิดปกติ: ตรวจสอบและลบ/แก้ไข outliers เพื่อให้การวิเคราะห์และโมเดลมีความแม่นยำ

## EDA : Routes API Attributes
### Overview 
วิเคราะห์เฉพาะ Attributes ของ ComputeRoutes API ที่เลือกใช้จริง เพื่อดูความสัมพันธ์ของข้อมูลและนำไปใช้ปรับปรุงในการ Tracking

| Attribute | Type | Description | Use in Tracking |
|------|------------|--------|------|
| origin | Waypoint | จุดเริ่มต้นของเส้นทาง | ใช้เป็นตำแหน่งเริ่มต้นของ vehicle tracking |
| destination | Waypoint | จุดปลายทาง | ใช้เป็นตำแหน่งสิ้นสุดเพื่อประเมิน ETA |
| travelMode | Enum | DRIVE, WALK, TRANSIT | เลือก mode ให้ตรงกับยานพาหนะที่ tracking |
| routingPreference | Enum | TRAFFIC_AWARE, TRAFFIC_AWARE_OPTIMAL | ให้ ETA ใกล้เคียงกับ real-time traffic |
| optimizeWaypointOrder | Boolean | จัดลำดับจุดแวะให้ดีที่สุด | ลดเวลาส่งของรวมทั้ง route |
| polyline / encodedPolyline| Object| พิกัดเส้นทางทั้งหมด|ตรวจสอบว่ารถวิ่งตามเส้นทางจริง|
| polylineDetails| Object| ข้อมูล segment-level เช่น traffic, closure | วิเคราะห์ความล่าช้าหรือเหตุขัดข้อง |
| routeLabels| Enum| DEFAULT, ALTERNATIVE, FUEL\_EFFICIENT| ใช้เลือกเส้นทางที่เหมาะสมที่สุด |
| distanceMeters| Integer| ระยะทางทั้งหมด| ใช้วิเคราะห์ performance เช่น km/day |
| duration| Duration| เวลาเดินทางรวม (พร้อม traffic)| วัด ETA ความแม่นยำ |
| staticDuration| Duration  | เวลาไม่คำนวณ traffic                  | ใช้เปรียบเทียบผลกระทบของ traffic |
| legs[]| Array| Segment ระหว่าง waypoints| วิเคราะห์ per-leg ETA และ completion |
| steps[]| Array| Maneuvers ละเอียด | ใช้ตรวจสอบ real-time progress |
| warnings[]| String[]| แจ้งเตือนพิเศษ| แจ้งทีม logistics ให้ reroute ถ้าจำเป็น |
| viewport| Bounds| Bounding box ของ route| ใช้แสดงใน map visualization |
| routeToken| String| สำหรับ Navigation SDK | ใช้ reconstruct route หรือ reroute |

### Type Analysis
* Waypoint: จุดบนแผนที่ มักระบุด้วย latitude และ longitude  ใช้คำนวณระยะทาง, แสดงเส้นทาง, ติดตามตำแหน่งเริ่มต้น/ปลายทาง/จุดแวะ Ex. { "lat": 13.7563, "lng": 100.5018 }
* Enum:  ค่าเลือกจากชุดค่าที่กำหนดไว้ล่วงหน้า ใช้วิเคราะห์การกระจายของ travelMode, routingPreference, routeLabels
* Boolean:  ตรวจสอบว่ามีการเปิด optimizeWaypointOrder หรือไม่, ใช้กรองเส้นทางที่ optimize / ไม่ optimize Object:  เก็บ polylineDetails, ข้อมูล traffic segment, ใช้ตัดสินใจ reroute 
* Integer: แทนค่า distanceMeters, จำนวน, หรือ metric อื่น ๆ 
* Duration:  เปรียบเทียบ ETA กับ staticDuration, วิเคราะห์ผลกระทบของ traffic, รวมเวลาเดินทางทั้งหมด Array: เก็บ legs[], steps[], warnings[] ใช้ทำ per-leg / per-step analysis 
* String: เก็บ routeToken, warnings, label สำหรับ lookup, mapping หรือ alert 
* Bounds: ขอบเขตพื้นที่แผนที่ (lat/lng rectangle) ใช้แสดง route บนแผนที่, วิเคราะห์พื้นที่ coverage, กำหนด zoom level



## 3. Challenges & Solutions ที่พบและวิธีแก้ไข

### 3.1. Data Volume Challenge
**ปัญหา:** GPS tracking data 22M points/day เกินขีดจำกัดการประมวลผล
**วิธีแก้:** 
- ใช้ Amazon SQS สำหรับ message queuing
- Implement batch processing (1000 records/batch)
- Auto-scaling Lambda functions

### 3.2. API Rate Limiting  
**ปัญหา:** Google Maps API จำกัด 2,500 requests/day
**วิธีแก้:**
- Redis caching (5-minute TTL)
- Batch coordinate requests
- Fallback ใช้ historical traffic patterns

### 3.3. Data Quality Issues
**ปัญหา:** GPS coordinates มี outliers นอกประเทศไทย
**วิธีแก้:**
- Validation rules (lat: 13-19, lng: 97-106)
- Quarantine invalid data to S3
- Speed validation (<120 km/h)

## 4. แผนดำเนินการขั้นต่อไปใน Transformation Phase
Phase 2: Data Transformation & Processing
### 4.1 ETL Pipeline Development
yamlPriority Tasks:
  - Background job processing ด้วย Bull Queue
  - Data cleaning & standardization
  - GPS coordinate normalization 
  - Order status aggregation
  - Performance metric calculations
### 4.2 Route Optimization Algorithm (Initial)
yamlCore Features:
  - Basic shortest path calculation
  - Traffic-aware routing (Google Maps integration)
  - Multi-stop delivery optimization
  - Time window constraints
  - Vehicle capacity constraints
### 4.3 Real-time Data Processing
yamlStream Processing:
  - GPS position updates → Current vehicle locations
  - Order status changes → Real-time tracking
  - Traffic condition updates → Route adjustments
  - Weather impact calculations → Delivery time estimates
### 4.4 Data Enrichment & Business Logic
yamlTransformation Rules:
  - Address geocoding & standardization
  - Distance/duration calculations
  - Delivery zone assignments
  - Customer preference mapping
  - Historical performance metrics
### 4.5 API Development
yamlCore REST APIs:
  - Order management endpoints
  - Vehicle tracking endpoints  
  - Route optimization endpoints
  - Real-time status WebSocket connections

