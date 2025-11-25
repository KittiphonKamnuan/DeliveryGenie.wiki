# Final: ระบบทั้งหมดที่ทำสำเร็จ

โปรเจคนี้พัฒนาระบบครบวงจรสำหรับแพลตฟอร์ม Delivery Genie ซึ่งครอบคลุมทั้งฝั่ง Backend (Lambda Functions), Routing Optimization, Real-time System และ Frontend 3 บทบาท (ลูกค้า / ไรเดอร์ / แอดมิน)

---

<img width="1184" height="909" alt="Screenshot 2568-11-25 at 19 58 52" src="https://github.com/user-attachments/assets/daa070a2-c828-4322-a301-be7ce11b015e" />


## 1. Overall Pipeline Lifecycle

### 1.1 บทนำ

ระบบ Delivery Genie ถูกออกแบบเป็นแพลตฟอร์มแบบ End-to-End ที่ผสานกันระหว่าง Frontend (Customer / Rider / Admin), Backend (Lambda microservices), Routing & Optimization Layer, และ Real-time Infrastructure เพื่อให้การสั่งสินค้า การจัดคิวงานให้ไรเดอร์ การคำนวณเส้นทางหลายจุด (multi-stop) และการติดตามตำแหน่ง (real-time tracking) ทำงานร่วมกันได้อย่างราบรื่นและขยายตัวได้

### ภาพรวมระบบ (Pipeline แบบเข้าใจง่าย)

ระบบของเราแบ่งออกเป็น 4 ส่วนหลัก ๆ คือ

1.Frontend – หน้าเว็บ/แอปของลูกค้า ไรเดอร์ และแอดมิน

2.Backend (Serverless) – กลุ่ม Lambda ที่แยกตามงาน เช่น ร้านค้า เส้นทาง ออเดอร์ ฯลฯ

3.Routing & Optimization – ส่วนคำนวณเส้นทางจริง ใช้ข้อมูลจราจร และหาเส้นทางที่ดีที่สุด

4.Realtime – ส่งตำแหน่งไรเดอร์ให้ลูกค้าเห็นแบบสด ๆ และแจ้งเตือนสถานะออเดอร์

### Data Flow
<img width="1159" height="848" alt="Screenshot 2568-11-25 at 20 26 24" src="https://github.com/user-attachments/assets/b31ea8e3-f188-4f1e-a20c-ff2bfcba2dda" />
<img width="1162" height="916" alt="Screenshot 2568-11-25 at 20 26 42" src="https://github.com/user-attachments/assets/0adbdcde-071d-488c-8971-42cda7c0aa6e" />


1.ลูกค้าสั่งออเดอร์
- ลูกค้าเปิดแอป → เลือกสินค้า → กดสั่ง
- ข้อมูลถูกส่งไป API Gateway เพื่อตรวจสอบตัวตน
- Orders Lambda บันทึกออเดอร์ลงฐานข้อมูล 
  - สถานะออเดอร์: pending
  - รายการสินค้า (order_items)
- ข้อมูลการจัดส่ง (deliveries)
- Event ถูกส่งไปยัง Event Bus แจ้งระบบอื่น ๆ

2.หาร้านและคำนวณเส้นทาง
- findNearby Lambda
  - Query ข้อมูลร้าน 7‑Eleven (OpenStreetMap)
  - คำนวณระยะทาง (Haversine)
  - ขอเส้นทางที่สั้นที่สุด (OSRM API)
  - คืนร้านที่ใกล้ที่สุดให้ลูกค้า
- Core Route API
  - คำนวณเส้นทาง multi-stop จริง
  - ประเมิน ETA
  - เก็บผลลัพธ์ในฐานข้อมูล

3.ประเมินลำดับความสำคัญและมอบงาน
- priority Lambda
  - วิเคราะห์สินค้า (temp, expiry, weight, fragile)
  - วิเคราะห์ลูกค้า (tier, delivery window)
  - คำนวณคะแนนความสำคัญ (0–100)
- Assignment Lambda
  - เลือกไรเดอร์ที่เหมาะสม
  - อัปเดตสถานะออเดอร์เป็น assigned
  - แจ้งไรเดอร์ผ่าน Realtime Gateway / WebSocket

4.ไรเดอร์รับงานและติดตามตำแหน่ง
- ไรเดอร์กด “Accept Job” → ระบบเริ่มติดตามตำแหน่ง
- realtimeTracking Lambda
  - บันทึก GPS ทุก 10 วินาที
  - ส่งต่อข้อมูลแบบเรียลไทม์ให้ลูกค้าและแอดมิน
- etaCalculation Lambda (ทุก 30 วินาที)
  - นำตำแหน่งปัจจุบัน + ปลายทาง + สภาพอากาศ + ข้อมูลจราจร
  - คำนวณ ETA ใหม่และส่งให้ลูกค้า

5.จัดส่งเสร็จ
- ไรเดอร์กด “Delivered”
- deliveryCompletion Lambda
  - ตรวจสอบความถูกต้องของการส่ง
  - อัปเดตสถานะออเดอร์และการส่ง
  - Upload proof ขึ้น S3
  - คำนวณระยะทางจริงจาก GPS logs
  - ส่งข้อมูลไปใช้ฝึกโมเดล ML
  - แจ้งลูกค้าผ่าน SMS / Email

6.แอดมินดูภาพรวม
- แอดมินเข้าดู Dashboard / Analytics
- Analytics API
  - แสดงออเดอร์ pending
  - แสดง distribution ของ priority
  - รายงานประสิทธิภาพของไรเดอร์
  - เปรียบเทียบ ETA vs เวลาจริง

7.ปรับปรุงโมเดล ML 
- ข้อมูลจริงจาก RDS และ S3 ถูกนำไปฝึกโมเดลใหม่ทุกสัปดาห์
  - Priority Model – ปรับสูตรการจัดลำดับความสำคัญให้แม่นยำขึ้นตามสถานการณ์จริง
  - ได้โมเดลเวอร์ชันใหม่บันทึกลง S3 พร้อม Deploy เพื่อใช้งานในรอบถัดไป

### 1.2 สถาปัตยกรรมภาพรวม (Diagram)
<img width="1689" height="534" alt="Screenshot 2568-11-25 at 19 55 49" src="https://github.com/user-attachments/assets/a5873b26-0965-42ae-b2f3-23222821baab" />
<img width="1401" height="694" alt="Screenshot 2568-11-25 at 19 56 36" src="https://github.com/user-attachments/assets/1cfe9623-b553-478b-b7a0-277803f3deb6" />
<img width="1670" height="718" alt="Screenshot 2568-11-25 at 19 58 07" src="https://github.com/user-attachments/assets/e78a627b-73f5-4686-8a66-6fb2b7135e1f" />


### 1.3 Flow Step-by-step
- User action (Customer): เปิดแอป → ขอหา 7‑Eleven ใกล้เคียง → เลือกสินค้า → สร้าง Order
- Order Intake (BFF / API Gateway): รับคำสั่ง ตรวจ auth → ส่ง event ไปยัง Orders Lambda (persist to DB) และ publish ไปยัง event bus
- Find Nearby & Route: Stores Lambda ใช้ตำแหน่ง → คืนร้าน 10 แห่ง → Core Route API คำนวณเส้นทางจริงและ ETA → บันทึกใน Order metadata
- Assignment: Assignment service (Lambda) คำนวณ Priority Score และเรียก Rider Assignment → ส่ง Notif ไปยัง Rider ผ่าน Realtime Gateway
- Rider Execution: Rider รับงาน → เริ่ม Navigation (OpenRoute/OpenAPI) → ส่งพิกัดทุก 1–3 วินาทีผ่าน WebSocket → Realtime Gateway ส่งต่อไปยัง Customer & Admin
- Delivery Completion: Rider กด Delivered → Order status อัปเดต → Event ถูกส่งไป Analytics & Data Lake
- Postprocessing/ML: ข้อมูล Telemetry & Delivery ถูกเก็บใน S3 → ใช้สำหรับ training (SageMaker) เพื่อปรับ priority, ETA model, routing improvements

### 1.4 เหตุผลการออกแบบ (Design Rationale)

- Microservices Lambda-first: ลดค่าโฮสต์ระยะสั้น, scale ตามความต้องการ, ทำให้ deploy เป็นส่วน ๆ ได้ง่าย
- Event-driven + Realtime gateway: ต้องการ latency ต่ำระหว่าง Rider ↔ Customer ↔ Admin (WebSocket/SSE)
- Routing Engine แยกออกจาก BFF: ให้ความยืดหยุ่นในการสลับ algorithm (Dijkstra, A*, TSP solver) และนำ traffic data มาปรับ
- Open Data/OpenRoute: ลดค่าใช้จ่ายลิขสิทธิ์ แก้ dependency กับ vendor
- Caching (Redis): ลด latency สำหรับ traffic snapshots และ Rider availability
- Data Lake (S3) + Event Bus: เก็บข้อมูลดิบสำหรับ audit, ML และ reporting

### 1.5 Governance ของข้อมูล (Data Governance)
Policy & Roles
- Owner: ทีม Platform (รับผิดชอบ data schema / retention / access)
- Steward: ทีม Analytics (ประกันคุณภาพข้อมูลสำหรับ ML)
- Consumers: Admin dashboards, Reporting, ML pipelines

Data Lineage & Provenance
- ทุก Order / Route calculation จะมี metadata: request_id, timestamp, input_coords, algorithm_version, traffic_snapshot_id
- Event bus ระบุ partition key → traceable ผ่าน logs / tracing ID

Access Control
- RBAC สำหรับ API (Admin vs Rider vs Customer)
- ทุก query ที่เข้าถึง PII ต้องผ่าน API Gateway และถูก logged
- Secrets stored in Vault / Secrets Manager; NEXTAUTH_SECRET, DB credentials ไม่ถูกเก็บใน repo

Compliance & Retention
- Delivery proof (photo, pings) เก็บ 90 วัน (configurable)
- Aggregated analytics metrics เก็บระยะยาว (1–3 ปี)
- PII retention ตามนโยบายสถาบัน / course guideline

Data Quality & Monitoring
- Data quality checks (schema validation) บน ingest pipeline
- Alert เมื่อ event loss > threshold หรือ traffic snapshots stale > 2 intervals
- SLOs: Order assignment latency < 2s, Rider ping latency < 1s, Route calc < 500ms (target)

## 2. Lessons Learned

### 2.1 Technical Lessons
- Start with contract-first API design: การกำหนด contract (request/response) ระหว่าง Frontend ↔ Lambda ก่อนพัฒนา ช่วยลด rework ได้มาก
- Design for eventual consistency: Event-driven architecture นำมาซึ่งสถานะชั่วคราว — ต้องออกแบบ UX เพื่อให้ user เข้าใจ (optimistic UI, loading states)
- Traffic-aware routing matters: การนำ real-time traffic มาปรับ ETA ลดความคลาดเคลื่อนอย่างมีนัยสำคัญ — แต่ต้อง balance กับ cost ของการ fetch
- Use caching aggressively: Redis cache สำหรับ nearby-stores, traffic snapshots, และ rider availability ช่วยลด latency และค่าเรียก API
- Mock external dependencies early: การ mock API ตั้งแต่ต้นช่วยให้ frontend ทำงานได้แม้ backend ยังไม่เสร็จ
- TSP complexity: สำหรับ >20 จุด ต้องใช้ heuristics เพื่อให้ performance ใช้ได้จริงใน production
- Testing: Integration tests ส่วน realtime ต้องทดสอบแบบ end-to-end เพราะปัญหามักเกิดจากหลายจุดมาพร้อมกัน

### 2.2 Process & Team Lessons
- ได้ฝึกการสื่อสารให้ตรงประเด็นมากขึ้น เพราะถ้าสื่อสารไม่ชัด ขั้นตอนต่อ ๆ ไปจะติดขัดทันที
- การแบ่งหน้าที่ให้ชัดเจนว่าให้แต่ทำงานอะไรละโฟกัสงานของตัวเองได้เต็มที่
- ได้ฝึกการรับฟังความคิดเห็นของเพื่อนร่วมทีม แล้วปรับแนวทางให้ไปในทิศทางเดียวกัน
- รู้ว่าการอัปเดตงานเป็นระยะสำคัญมาก เพราะช่วยให้จับปัญหาได้เร็วและแก้ได้ทัน
- เข้าใจความสำคัญของการช่วยเหลือกัน แม้บางงานจะไม่ใช่หน้าที่ตัวเอง แต่การช่วยกันเล็ก ๆ น้อย ๆ ทำให้โปรเจกต์เดินได้ลื่นขึ้น
- เรียนรู้ว่าบางครั้งความเห็นไม่ตรงกันเป็นเรื่องปกติ แต่สิ่งสำคัญคือหาวิธีสรุปที่ทุกคนโอเค
- ได้ฝึกความรับผิดชอบในงานตัวเองและได้เรียนรู้การจัดการเวลา เพราะหน้าที่แต่ล่ะคนมีผลต่อเพื่อนร่วมทีมโดยตรง

### 2.3 ปัญหาที่พบระหว่างโครงการและการแก้ไข
- ปัญหา: Lambda stores API คืนข้อมูลเป็น body เป็น string JSON → แก้: ตรวจเช็ค type แล้ว parse ก่อนนำไปใช้
- ปัญหา: Frontend โหลดสินค้าก่อนหาร้าน → ผู้ใช้เห็นข้อมูลผิดร้าน → แก้: เปลี่ยน flow: หา Nearby store ให้เสร็จก่อน แล้วค่อยโหลดสินค้า
- ปัญหา: การคำนวณ route ช้าเมื่อมีหลายจุด → แก้: ตัดสินใจใช้ heuristics แล้วปรับอัลกอริทึมให้ใช้เวลาน้อยลงและเพิ่ม job queue / time budget
- ปัญหา: Latency ใน realtime pings ที่เกิดจาก network fluctuation → แก้: ทำ exponential backoff + local smoothing + predictive interpolation บน frontend เพื่อให้ตำแหน่งไม่กระโดด
- ปัญหา: ข้อมูล traffic stale → แก้: cache expiry policy (TTL 60s) และ fallback เป็น historical avg ถ้าไม่มี snapshot

## 3. Impact & Next Steps

### 3.1 Impact (What value delivered)
Value ที่ระบบสร้างได้
- เวลาเฉลี่ยของการส่งลดลงเพราะระบบจัดเส้นทางได้ใกล้ความจริงมากขึ้น
- ไรเดอร์ทำงานได้มีประสิทธิภาพขึ้นเพราะระบบช่วยเลือกงานให้แบบอัตโนมัติ
- ลูกค้าเห็นตำแหน่งแบบเรียลไทม์ → ทำให้ลดการถามสถานะและเพิ่มความมั่นใจ
- ข้อมูลทั้งหมดถูกเก็บเพื่อนำไปใช้วิเคราะห์หรือพัฒนาระบบ ML ในอนาคต

สิ่งที่ระบบช่วยตอบโจทย์
- แสดง ETA แม่นขึ้นจากการใช้ข้อมูลจราจรจริง
- ทำให้ลูกค้าติดตามสถานะได้ง่ายและโปร่งใส
- ช่วยให้ทีมบริหารประเมินได้ว่าเส้นทางไหนควรปรับปรุงหรือเพิ่มคน

ตัวชี้วัดที่สำคัญ
- เวลาตั้งแต่สร้างออเดอร์จนถึงไรเดอร์รับงาน
- ความแม่นของ ETA เทียบกับเวลาจริง
- อัตราการส่งตรงเวลา
- ระยะเวลาทำงานจริงของไรเดอร์เทียบกับเวลาว่าง
- ความเสถียรของระบบ realtime

### ขั้นตอนถัดไป (Next Steps)

ระยะสั้น
- ทดสอบภาคสนามเพื่อวัดประสิทธิภาพเส้นทางและ ETA
- เพิ่มการทดสอบอัตโนมัติในส่วน realtime

ระยะกลาง
- นำข้อมูลที่เก็บไว้มา train โมเดล ETA
- ปรับระบบ assign งานให้คำนึงถึงความคุ้มค่าของแต่ละงาน

ระยะยาว
- เสริมระบบ ML ให้ประเมินสถานการณ์แบบอัตโนมัติ
- รองรับการขยายไปหลายพื้นที่
- เพิ่มระบบทำนายความต้องการล่วงหน้า เช่น demand heatmap