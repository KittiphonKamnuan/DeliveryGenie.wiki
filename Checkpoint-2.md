# 🗺️ DeliveryGenie – Map & 7-Eleven Feature

## DDP (Dynamic Delivery Planner)
### Step 1 — สร้าง DynamoDB Table
Key: OrderID (string)
รองรับฟิลด์เพิ่มเติมเช่น status, latitude, longitude, lastUpdated, items, ddpAmount

### Step 2 — สร้าง IAM Role และ Lambda Functions
สร้าง Lambda 3 ตัว:
* create_order — สำหรับสร้างคำสั่งซื้อ (POST)
```typescript
import json
from datetime import datetime

def lambda_handler(event, context):
order = {
"OrderID": "ORDER001",
"status": "pending",
"latitude": 13.7563,
"longitude": 100.5018,
"lastUpdated": datetime.utcnow().isoformat() + "Z",
"items": [
{"sku": "SKU1", "qty": 1, "price": 100}
],
"totalAmount": 100,
"tax": 7,
"shippingFee": 20,
"ddpAmount": 127
}
return {
'statusCode': 200,
'body': json.dumps(order)
}
```
* mock_location_update — สำหรับจำลองการอัปเดตตำแหน่ง
```typescript
import json
import random
from datetime import datetime


def lambda_handler(event, context):
lat = 13.7563 + random.uniform(-0.001, 0.001)
lon = 100.5018 + random.uniform(-0.001, 0.001)


order = {
"OrderID": "ORDER001",
"status": "in_transit",
"latitude": lat,
"longitude": lon,
"lastUpdated": datetime.utcnow().isoformat() + "Z"
}


return {
'statusCode': 200,
'body': json.dumps(order)
}
```
* get_location — สำหรับดึงตำแหน่งล่าสุด
```typescript
import json
from datetime import datetime


def lambda_handler(event, context):
# จำลองว่า order เคลื่อนไหวแล้วมีตำแหน่งล่าสุด
order = {
"OrderID": "ORDER001",
"status": "in_transit",
"latitude": 13.7569,
"longitude": 100.5022,
"lastUpdated": datetime.utcnow().isoformat() + "Z"
}


return {
'statusCode': 200,
'body': json.dumps(order)
}
```

### Step 3 — สร้าง Amazon API Gateway
* POST /orders → Lambda create_order (create new order)
* POST /location/mock → Lambda mock_location_update (trigger a movement)
* GET /location → Lambda get_location



## 🎯 ฟีเจอร์ Map & 7-Eleven ดูร้าน 7-Eleven รอบมหาวิทยาลัยธรรมศาสตร์บนแผนที่

1.ตั้งค่าโปรเจกต์และติดตั้งเครื่องมือ
- สร้างโปรเจกต์ Next.js เบื้องต้นเป็นการทดลองให้เห็นว่าสมารถดึงตำแหน่งมาได้จริง
- ติดตั้ง leaflet และ leaflet-routing-machine เพื่อใช้ทำแผนที่และเส้นทาง

---

2.สร้าง MapComponent เบื้องต้น
- ทำให้แผนที่ปรากฏบนหน้าเว็บ
- สามารถตั้งค่า center และ zoom level เริ่มต้นได้
- จัดการ marker และ map instance ด้วย useRef / useEffect

---

3.ดึงข้อมูลร้าน 7-Eleven รอบมหาวิทยาลัย
- เชื่อมต่อกับ OpenStreetMap Overpass API(ข้อมูลเก่า)
- สร้าง API endpoint /api/stores เพื่อดึงข้อมูลร้าน
- แปลงข้อมูลให้ง่ายต่อการใช้งาน เช่น name, lat, lon, opening_hours, address

---

4.แสดงร้านบนแผนที่
- วาง marker ของร้านทั้งหมดบน map
- คลิก marker เพื่อดูข้อมูลร้าน เช่น ชื่อ, ที่อยู่, เวลาเปิด-ปิด

---

5.เพิ่มฟีเจอร์วางเส้นทาง (Routing)
- ใช้ leaflet-routing-machine วางเส้นทางจากจุด A → B
- แสดงระยะทางและเวลาโดยประมาณบนแผนที่

---

6.สร้าง API สำหรับค้นหาร้านใกล้ที่สุด
- รับพิกัดจากผู้ใช้
- คำนวณ bounding box รอบจุดที่เลือก
- คืนค่า 5 ร้านที่ใกล้ที่สุด พร้อมระยะทาง
- จัดการ response ด้วย NextResponse และรองรับ error/fallback

---

<img width="1440" height="500" alt="ภาพถ่ายหน้าจอ 2568-10-13 เวลา 20 02 10" src="https://github.com/user-attachments/assets/e8540ab3-0f05-4add-acf3-a057f19c7ca3" />

---

<img width="1440" height="500" alt="ภาพถ่ายหน้าจอ 2568-10-13 เวลา 20 01 37" src="https://github.com/user-attachments/assets/8bd238d2-c34a-455d-b85f-612a9309394e" />

---

# 📊 Priority Algorithm - ระบบจัดลำดับความสำคัญการจัดส่ง

## 🎯 ภาพรวม

ระบบ **DeliveryGenie Priority System** ใช้ algorithm ที่ซับซ้อนในการคำนวณคะแนนความสำคัญของแต่ละออเดอร์ โดยพิจารณาจากหลายปัจจัยพร้อมกันเพื่อให้ได้ลำดับการจัดส่งที่เหมาะสมที่สุด

## 🔢 สูตรการคำนวณ

```
Priority Score = (Temperature × 0.30) +
                 (Expiration × 0.25) +
                 (Customer Priority × 0.15) +
                 (Order Value × 0.10) +
                 (Delivery Window × 0.15) +
                 (Fragility × 0.05)
```

คะแนนสูงสุด: **100 คะแนน**

---

## 📋 ปัจจัยที่ใช้ในการคำนวณ

### 1. 🌡️ Temperature Requirement (น้ำหนัก 30%)

ความต้องการด้านอุณหภูมิเป็นปัจจัยสำคัญที่สุด เนื่องจากมีผลโดยตรงต่อคุณภาพและความปลอดภัยของสินค้า

| ประเภทสินค้า | อุณหภูมิ | คะแนน | ตัวอย่าง |
|-------------|---------|-------|----------|
| **Hot Food** | 60-70°C | 100 | ข้าวกล่อง, อาหารร้อน |
| **Frozen** | -18°C | 90 | ไอศกรีม, อาหารแช่แข็ง |
| **Chilled** | 0-4°C | 75 | แซนด์วิช, นม, โยเกิร์ต |
| **Beverage** | 15-20°C | 40 | น้ำอัดลม, น้ำดื่ม |
| **Snack** | ปกติ | 20 | ขนม, ลูกอม |
| **Daily Goods** | ปกติ | 20 | สินค้าทั่วไป |
| **Medicine** | ปกติ (ควบคุม) | 60 | ยา |

**หมายเหตุ:** ระบบจะเลือกสินค้าที่ต้องการอุณหภูมิสูงสุดในออเดอร์เป็นตัวกำหนด

#### ตัวอย่าง:
```typescript
// ออเดอร์มีทั้ง ข้าวกล่อง (Hot Food=100) และ น้ำดื่ม (Beverage=40)
// ระบบจะใช้ Hot Food (100) เป็นตัวกำหนด
Temperature Score = 100 × 0.30 = 30 คะแนน
```

---

### 2. ⏰ Expiration Time (น้ำหนัก 25%)

อายุสินค้าที่เหลือก่อนหมดอายุ มีผลต่อความเร่งด่วนในการจัดส่ง

| อายุคงเหลือ | คะแนน | ความหมาย |
|------------|-------|----------|
| ≤ 3 ชั่วโมง | 100 | เร่งด่วนมาก (อาหารร้อน) |
| ≤ 8 ชั่วโมง | 90 | เร่งด่วน (แซนด์วิช) |
| ≤ 24 ชั่วโมง | 70 | ต้องรีบ |
| ≤ 168 ชั่วโมง (1 สัปดาห์) | 50 | ปกติ |
| > 168 ชั่วโมง | 30 | ไม่เร่งด่วน |

**หมายเหตุ:** ระบบจะเลือกสินค้าที่มีอายุสั้นที่สุดในออเดอร์เป็นตัวกำหนด

#### ตัวอย่าง:
```typescript
// สินค้า: ข้าวกล่อง (3 ชม.) และ น้ำดื่ม (1 ปี)
// ระบบจะใช้ 3 ชั่วโมง (100) เป็นตัวกำหนด
Expiration Score = 100 × 0.25 = 25 คะแนน
```

---

### 3. 👤 Customer Priority (น้ำหนัก 15%)

ระดับความสำคัญของลูกค้า ขึ้นอยู่กับประเภทของบริการ

| ระดับ | คะแนน | คำอธิบาย |
|------|-------|----------|
| **Urgent** | 100 | VIP / ฉุกเฉิน / โรงพยาบาล |
| **High** | 75 | ลูกค้าสำคัญ / สมาชิกพิเศษ |
| **Standard** | 50 | ลูกค้าทั่วไป |
| **Economy** | 25 | ไม่เร่งด่วน / ประหยัด |

#### ตัวอย่าง:
```typescript
// ลูกค้าระดับ Urgent
Customer Score = 100 × 0.15 = 15 คะแนน
```

---

### 4. 💰 Order Value (น้ำหนัก 10%)

มูลค่ารวมของออเดอร์ สะท้อนความสำคัญทางธุรกิจ

| มูลค่าออเดอร์ | คะแนน |
|-------------|-------|
| ≥ ฿500 | 100 |
| ≥ ฿200 | 80 |
| ≥ ฿100 | 60 |
| ≥ ฿50 | 40 |
| < ฿50 | 20 |

#### ตัวอย่าง:
```typescript
// ออเดอร์มูลค่า ฿250
Value Score = 80 × 0.10 = 8 คะแนน
```

---

### 5. 🕐 Delivery Window (น้ำหนัก 15%)

เวลาที่เหลือก่อนถึงเวลาส่งที่กำหนด

| เวลาคงเหลือ | คะแนน | ความหมาย |
|-----------|-------|----------|
| ≤ 15 นาที | 100 | ฉุกเฉินมาก |
| ≤ 30 นาที | 90 | เร่งด่วน |
| ≤ 60 นาที | 70 | ค่อนข้างเร่ง |
| ≤ 120 นาที | 50 | ปกติ |
| > 120 นาที | 30 | ไม่เร่ง |

#### ตัวอย่าง:
```typescript
// เหลือเวลา 25 นาทีก่อนถึงเวลาส่ง
Window Score = 90 × 0.15 = 13.5 คะแนน
```

---

### 6. 🔸 Fragility (น้ำหนัก 5%)

ความเปราะบางของสินค้า ต้องการการดูแลพิเศษ

| ประเภท | คะแนน | ตัวอย่าง |
|--------|-------|----------|
| **Fragile** (ยา, ของแตก) | 100 | ยา, แก้ว |
| **Normal** | 30 | สินค้าทั่วไป |

#### ตัวอย่าง:
```typescript
// ออเดอร์มียา
Fragility Score = 100 × 0.05 = 5 คะแนน
```

---

## 🎯 การจำแนก Priority Class

หลังจากคำนวณคะแนนรวมแล้ว ระบบจะจัดออเดอร์เข้าสู่ 4 ระดับ:

| Priority Class | คะแนน | สี | ความหมาย | การดำเนินการ |
|---------------|-------|-----|----------|-------------|
| 🔴 **CRITICAL** | ≥ 75 | แดง | เร่งด่วนมาก | ส่งทันที / ไม่ควรรอ |
| 🟠 **HIGH** | 60-74 | ส้ม | เร่งด่วน | ส่งเร็วที่สุด |
| 🔵 **MEDIUM** | 40-59 | น้ำเงิน | ปกติ | ส่งตามลำดับ |
| 🟢 **LOW** | < 40 | เขียว | ไม่เร่ง | สามารถรอได้ |

---

## 📊 ตัวอย่างการคำนวณจริง

### ตัวอย่างที่ 1: ออเดอร์อาหารร้อนเร่งด่วน

**ข้อมูลออเดอร์:**
- สินค้า: ข้าวกล่องหมูกระเพรา (Hot Food, 3 ชั่วโมงหมดอายุ)
- ลูกค้า: Urgent
- มูลค่า: ฿65
- เวลาส่งคงเหลือ: 25 นาที
- ไม่มียา (Fragility = 30)

**การคำนวณ:**
```
Temperature:        100 × 0.30 = 30.00
Expiration:         100 × 0.25 = 25.00
Customer Priority:  100 × 0.15 = 15.00
Order Value:         60 × 0.10 =  6.00
Delivery Window:     90 × 0.15 = 13.50
Fragility:           30 × 0.05 =  1.50
                              --------
Total Score:                    91.00  🔴 CRITICAL
```

**ผลลัพธ์:** ออเดอร์นี้จะได้ลำดับที่ 1 (ส่งก่อนสุด)

---

### ตัวอย่างที่ 2: ออเดอร์ไอศกรีม

**ข้อมูลออเดอร์:**
- สินค้า: ไอศกรีมวานิลลา (Frozen, 30 วันหมดอายุ)
- ลูกค้า: Urgent
- มูลค่า: ฿178
- เวลาส่งคงเหลือ: 30 นาที
- ไม่มียา

**การคำนวณ:**
```
Temperature:        90 × 0.30 = 27.00
Expiration:         50 × 0.25 = 12.50
Customer Priority: 100 × 0.15 = 15.00
Order Value:        80 × 0.10 =  8.00
Delivery Window:    90 × 0.15 = 13.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total Score:                   77.50  🔴 CRITICAL
```

**ผลลัพธ์:** ลำดับที่ 2

---

### ตัวอย่างที่ 3: ออเดอร์แซนด์วิช

**ข้อมูลออเดอร์:**
- สินค้า: แซนด์วิชไข่ทูน่า (Chilled, 8 ชั่วโมงหมดอายุ)
- ลูกค้า: High
- มูลค่า: ฿90
- เวลาส่งคงเหลือ: 45 นาที
- ไม่มียา

**การคำนวณ:**
```
Temperature:        75 × 0.30 = 22.50
Expiration:         90 × 0.25 = 22.50
Customer Priority:  75 × 0.15 = 11.25
Order Value:        60 × 0.10 =  6.00
Delivery Window:    70 × 0.15 = 10.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total Score:                   74.25  🟠 HIGH
```

**ผลลัพธ์:** ลำดับที่ 3

---

### ตัวอย่างที่ 4: ออเดอร์ยา

**ข้อมูลออเดอร์:**
- สินค้า: ยาพาราเซตามอล (Medicine, 2 ปีหมดอายุ)
- ลูกค้า: High (โรงพยาบาล)
- มูลค่า: ฿165
- เวลาส่งคงเหลือ: 60 นาที
- มียา (Fragility = 100)

**การคำนวณ:**
```
Temperature:        60 × 0.30 = 18.00
Expiration:         30 × 0.25 =  7.50
Customer Priority:  75 × 0.15 = 11.25
Order Value:        80 × 0.10 =  8.00
Delivery Window:    70 × 0.15 = 10.50
Fragility:         100 × 0.05 =  5.00
                             --------
Total Score:                   60.25  🟠 HIGH
```

**ผลลัพธ์:** ลำดับที่ 4

---

### ตัวอย่างที่ 5: ออเดอร์มาม่า (ไม่เร่ง)

**ข้อมูลออเดอร์:**
- สินค้า: มาม่า 5 ห่อ (Snack, 6 เดือนหมดอายุ)
- ลูกค้า: Standard
- มูลค่า: ฿125
- เวลาส่งคงเหลือ: 120 นาที
- ไม่มียา

**การคำนวณ:**
```
Temperature:        20 × 0.30 =  6.00
Expiration:         50 × 0.25 = 12.50
Customer Priority:  50 × 0.15 =  7.50
Order Value:        60 × 0.10 =  6.00
Delivery Window:    50 × 0.15 =  7.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total Score:                   41.00  🔵 MEDIUM
```

**ผลลัพธ์:** ลำดับที่ 5 (ส่งหลังสุด)

---

## 📈 สรุปตารางเปรียบเทียบ

| ลำดับ | ออเดอร์ | Priority Score | Class | เวลาส่งคงเหลือ |
|------|---------|---------------|-------|---------------|
| **#1** | ข้าวกล่องหมูกระเพรา | 91.00 | 🔴 CRITICAL | 25 นาที |
| **#2** | ไอศกรีมวานิลลา | 77.50 | 🔴 CRITICAL | 30 นาที |
| **#3** | แซนด์วิชไข่ทูน่า | 74.25 | 🟠 HIGH | 45 นาที |
| **#4** | ยาพาราเซตามอล | 60.25 | 🟠 HIGH | 60 นาที |
| **#5** | มาม่า 5 ห่อ | 41.00 | 🔵 MEDIUM | 120 นาที |

---

## 🔧 การปรับแต่ง Algorithm

### การปรับน้ำหนัก (Weights)

สามารถปรับน้ำหนักของแต่ละปัจจัยได้ตามความต้องการ:

```typescript
const weights = {
  temperature: 0.30,      // 30%
  expiration: 0.25,       // 25%
  customer_priority: 0.15, // 15%
  value: 0.10,            // 10%
  delivery_window: 0.15,  // 15%
  fragility: 0.05         // 5%
};
```

**หมายเหตุ:** ผลรวมของน้ำหนักทั้งหมดต้องเท่ากับ 1.00 (100%)

### การเพิ่มปัจจัยใหม่

สามารถเพิ่มปัจจัยใหม่ได้ เช่น:
- **ระยะทาง** (Distance): เพิ่มน้ำหนักสำหรับออเดอร์ที่ไกล
- **Traffic Condition**: พิจารณาสภาพการจราจร
- **Driver Rating**: คะแนนของคนขับ
- **Weather**: สภาพอากาศ

---

## 📱 การใช้งาน API

### Endpoint: POST `/api/orders/calculate-priority`

**Request Body:**
```json
{
  "orders": [
    {
      "order_id": "ORD001",
      "customer_name": "คุณสมชาย",
      "customer_address": "หอพัก Eton ชั้น 5",
      "customer_priority": "urgent",
      "order_time": "2025-01-15T10:00:00Z",
      "delivery_window_end": "2025-01-15T10:25:00Z",
      "products": [
        {
          "product_id": "P001",
          "name": "ข้าวกล่องหมูกระเพรา",
          "category": "hot_food",
          "price": 65,
          "quantity": 1,
          "expiration_hours": 3
        }
      ]
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "total_orders": 1,
  "orders": [
    {
      "order_id": "ORD001",
      "priority_score": 91.00,
      "priority_class": "critical",
      "suggested_delivery_order": 1,
      "breakdown": {
        "temperature": 30.00,
        "expiration": 25.00,
        "customer_priority": 15.00,
        "value": 6.00,
        "delivery_window": 13.50,
        "fragility": 1.50
      },
      "highest_temp_requirement": "ร้อน 60-70°C",
      "total_value": 65,
      "earliest_expiration": 3,
      "minutes_until_deadline": 25
    }
  ],
  "summary": {
    "critical": 1,
    "high": 0,
    "medium": 0,
    "low": 0,
    "avg_score": 91.00
  }
}
```

---

## ⚠️ ข้อควรระวังและข้อจำกัด

### 1. Multiple Products
เมื่อออเดอร์มีหลายสินค้า:
- **Temperature**: ใช้อุณหภูมิสูงสุด
- **Expiration**: ใช้อายุสั้นที่สุด
- **Fragility**: มียาหรือไม่

### 2. Real-time Updates
คะแนนความสำคัญเปลี่ยนแปลงตามเวลา:
- เวลาที่เหลือก่อนหมดอายุลดลง
- เวลาที่เหลือก่อนถึง delivery window ลดลง

### 3. Manual Override
พนักงานสามารถปรับลำดับได้ตามสถานการณ์จริง เช่น:
- การจราจรติดขัด
- สภาพอากาศไม่ดี
- เส้นทางที่อยู่ใกล้กัน

---

## 🎓 Best Practices

### สำหรับพนักงานขับรถ

1. **ตรวจสอบ Priority Score เสมอ** ก่อนออกจัดส่ง
2. **จัดเรียงสินค้าในรถ** ตาม delivery order
3. **แจ้งเตือนทันที** หากมีปัญหาที่อาจทำให้ล่าช้า
4. **อัพเดทสถานะ** ให้ทันสมัยตลอดเวลา

### สำหรับผู้จัดการ

1. **ติดตามออเดอร์ Critical** เป็นพิเศษ
2. **วิเคราะห์ Performance** ของแต่ละคนขับ
3. **ปรับ Weights** ตามข้อมูล feedback
4. **วางแผนเส้นทาง** ให้มีประสิทธิภาพ


<img width="2940" height="3946" alt="image" src="https://github.com/user-attachments/assets/c38c39af-eb6c-466f-badd-53b0b170fac4" />



***


### User interface
* ได้ทำ mockup data สำหรับจำลองการเข้าใช้งานแอพพลิเคชั่น 7-11 delivery และได้ design หน้า user interface เมื่อ user ได้สั่งสินค้าและใมีสถานะการจัดส่ง

<img width="483" height="752" alt="Screenshot 2025-10-13 183314" src="https://github.com/user-attachments/assets/3f2e83a4-e3ae-4152-9ec3-abed3000009a" />




<html><head></head><body><h1>📚 REFERENCES</h1>
<p>สำหรับ <strong>DeliveryGenie Priority System</strong> - Checkpoint 2</p>
<hr>
<h2>🏪 7-Eleven Operations (น้ำหนัก Temperature 30% + Expiration 25%)</h2>
<p><strong>[1] 7-Eleven Supply Chain Management</strong></p>
<ul>
<li><strong>Link:</strong> https://scw-mag.com/news/733-7-eleven/</li>
<li><strong>ใช้ทำอะไร:</strong> Daily delivery system, 24-hour product cycle, temperature management strategy</li>
<li><strong>Key Point:</strong> อาหารสดผลิตและส่งภายในวันเดียว, โดนัทหมดอายุใน 24 ชม.</li>
</ul>
<p><strong>[2] Japan 7-Eleven Distribution Strategy</strong></p>
<ul>
<li><strong>Link:</strong> https://www.matec-conferences.org/articles/matecconf/pdf/2017/14/matecconf_gcmm2017_05045.pdf</li>
<li><strong>ใช้ทำอะไร:</strong> Temperature categorization by product type</li>
<li><strong>Key Point:</strong> สินค้าแต่ละประเภทต้องการอุณหภูมิต่างกัน</li>
</ul>
<hr>
<h2>🌡️ Cold Chain Research (Temperature Priority 30%)</h2>
<p><strong>[3] Time–Temperature Management in Food Cold Chain</strong></p>
<ul>
<li>Mercier et al. (2017), Comprehensive Reviews in Food Science</li>
<li><strong>Link:</strong> https://ift.onlinelibrary.wiley.com/doi/10.1111/1541-4337.12269</li>
<li><strong>ใช้ทำอะไร:</strong> เหตุผลว่าทำไม Temperature เป็นปัจจัยสำคัญที่สุด</li>
<li><strong>Key Point:</strong> Temperature abuse เกิดบ่อย, มีผลต่อคุณภาพและความปลอดภัยมากที่สุด</li>
</ul>
<p><strong>[4] Machine Learning Temperature Management</strong></p>
<ul>
<li>Scientific Reports (2024)</li>
<li><strong>Link:</strong> https://www.nature.com/articles/s41598-024-70638-6</li>
<li><strong>ใช้ทำอะไร:</strong> อ้างอิงว่า Temperature = most vital factor for shelf-life</li>
<li><strong>Key Point:</strong> อุณหภูมิมีผลโดยตรงต่อการเสื่อมสภาพของอาหาร</li>
</ul>
<hr>
<h2>⏰ FEFO Strategy (Expiration Priority 25%)</h2>
<p><strong>[5] Intelligent Food Logistics</strong></p>
<ul>
<li>Jedermann et al. (2017), PMC</li>
<li><strong>Link:</strong> https://pmc.ncbi.nlm.nih.gov/articles/PMC4006167/</li>
<li><strong>ใช้ทำอะไร:</strong> FEFO (First-Expired-First-Out) strategy</li>
<li><strong>Key Point:</strong> จัดส่งสินค้าที่หมดอายุเร็วก่อน เพื่อลดของเสีย</li>
</ul>
<p><strong>[6] Economic Impact of Temperature Control</strong></p>
<ul>
<li><strong>Link:</strong> https://pmc.ncbi.nlm.nih.gov/articles/PMC8834265/</li>
<li><strong>ใช้ทำอะไร:</strong> ผลกระทบทางเศรษฐกิจจากการควบคุมอุณหภูมิไม่ดี</li>
<li><strong>Key Point:</strong> Food losses $750B/year จาก temperature abuse</li>
</ul>
<hr>
<h2>🚚 Last-Mile Delivery (Delivery Window 15% + Customer Priority 15%)</h2>
<p><strong>[7] Last-Mile Delivery Optimization Review</strong></p>
<ul>
<li>MDPI (2025)</li>
<li><strong>Link:</strong> https://www.mdpi.com/2504-446X/9/3/158</li>
<li><strong>ใช้ทำอะไร:</strong> AI-driven routing, priority-based optimization</li>
<li><strong>Key Point:</strong> Same-day delivery จะเติบโตเป็น 35% ภายในปี 2027</li>
</ul>
<p><strong>[8] Convenience in Last-Mile Delivery</strong></p>
<ul>
<li>PwC Strategy+Business (2018)</li>
<li><strong>Link:</strong> https://www.strategy-business.com/article/Convenience-Is-Key-in-Last-Mile-Delivery-around-the-World</li>
<li><strong>ใช้ทำอะไร:</strong> Customer priority และ delivery time windows</li>
<li><strong>Key Point:</strong> ลูกค้ายอมจ่ายเพิ่มสำหรับ fast delivery</li>
</ul>
<hr>
<h2>📍 Bangkok Context (Problem Statement)</h2>
<p><strong>[9] Bangkok Traffic Congestion Report</strong></p>
<ul>
<li>Traffic Index (2025)</li>
<li><strong>Link:</strong> https://trafficindex.org/bangkok/</li>
<li><strong>ใช้ทำอะไร:</strong> Context ของปัญหาการจราจรในกรุงเทพฯ</li>
<li><strong>Key Point:</strong> กทม. อันดับ 4 โลก, Traffic Index 40.63</li>
</ul>
<hr>
<h2>📖 APA Citation Format</h2>
<pre><code>[1] O'Connor, T. (2024). 7-Eleven Supply Chain Management. 
    Supply Chain World Magazine. 
    https://scw-mag.com/news/733-7-eleven/

[2] MATEC Web of Conferences. (2017). Distribution Strategies 
    of Convenience Stores in Japan. 
    https://www.matec-conferences.org/...

[3] Mercier, S., et al. (2017). Time–temperature management 
    along the food cold chain. Comprehensive Reviews in Food 
    Science and Food Safety, 16(4), 647-667.

[4] Scientific Reports. (2024). Machine learning-based optimal 
    temperature management. 
    https://www.nature.com/articles/s41598-024-70638-6

[5] Jedermann, R., et al. (2017). Reducing food losses by 
    intelligent food logistics. PMC. 
    https://pmc.ncbi.nlm.nih.gov/articles/PMC4006167/

[6] PMC. (2022). Economic Impact of Temperature Control. 
    https://pmc.ncbi.nlm.nih.gov/articles/PMC8834265/

[7] MDPI. (2025). Last-Mile Delivery Optimization Review. 
    https://www.mdpi.com/2504-446X/9/3/158

[8] PwC. (2018). Convenience Is Key in Last-Mile Delivery. 
    Strategy+Business.

[9] Traffic Index. (2025). Bangkok Traffic Report. 
    https://trafficindex.org/bangkok/
</code></pre>
<hr>
<h2>🎯 Summary Table</h2>

Research | Used For | Impact on System
-- | -- | --
7-Eleven Operations | Temperature categories | 30% weight
Cold Chain Management | Temperature priority | 30% weight
FEFO Strategy | Expiration handling | 25% weight
Last-Mile Optimization | Delivery urgency | 15% weight
Customer Convenience | Priority levels | 15% weight


<p>**Total Coverage: 100% of algorithm weights based on research</p></body></html>
