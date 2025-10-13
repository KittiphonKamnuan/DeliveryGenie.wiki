<html><head></head><body><h1>Checkpoint #2 — Transformation &amp; Serving Demo</h1>
<p><strong>DeliveryGenie: AI-based Route Optimization for Last-Mile Delivery</strong></p>

# 1. Data Transformation Pipeline

## 1.1 Overview

ระบบ DeliveryGenie ทำการ transform ข้อมูลดิบ (raw orders) ให้กลายเป็น prioritized delivery sequence โดยใช้ **Order Priority Calculation** เป็นหัวใจหลัก

### Transformation Flow

```
Raw Data (Input) → Transform → Output
────────────────────────────────────────
Orders              Calculate    Prioritized
+ Products     →    Priority  →  Delivery List
+ Customer          Score         (Sorted)
+ Time Window
```

## 1.2 Input Data Sources

| Data Type | Source | Example |
|-----------|--------|---------|
| Order Info | PostgreSQL | order_id, customer_name, address |
| Product Details | Product Master | category, price, expiration_hours |
| Customer Priority | Order System | urgent, high, standard, economy |
| Time Windows | Order System | delivery_window_start, delivery_window_end |

## 1.3 Transformation Logic

### Step 1: Data Extraction
```
Extract from Orders table:
- order_id
- customer_priority
- delivery_window_end
- products[] (with category, expiration)
```

### Step 2: Calculate Priority Score

ใช้ **6 ปัจจัย** คำนวณคะแนน 0-100:

```typescript
Priority Score = 
  (Temperature × 0.30) +
  (Expiration × 0.25) +
  (Customer Priority × 0.15) +
  (Order Value × 0.10) +
  (Delivery Window × 0.15) +
  (Fragility × 0.05)
```

### Step 3: Classify Priority Class

| Score Range | Priority Class | Action |
|------------|---------------|---------|
| 75-100 | 🔴 CRITICAL | ส่งทันที ≤30 นาที |
| 60-74 | 🟠 HIGH | ส่งเร็ว ≤60 นาที |
| 40-59 | 🔵 MEDIUM | ส่งปกติ ≤90 นาที |
| 0-39 | 🟢 LOW | รอได้ ≤120 นาที |

### Step 4: Sort & Rank

```
Sort by priority_score DESC
Assign delivery_order: 1, 2, 3, ...
```

## 1.4 Output Data

**Enriched Order Data:**

```json
{
  "order_id": "ORD001",
  "priority_score": 91.0,
  "priority_class": "critical",
  "suggested_delivery_order": 1,
  "highest_temp_requirement": "ร้อน 60-70°C",
  "earliest_expiration": 3,
  "minutes_until_deadline": 25
}
```

---

# 2. Priority Calculation System

## 2.1 Algorithm Design

### 2.1.1 Temperature Requirement (น้ำหนัก 30%)

**เหตุผล:** อุณหภูมิเป็นปัจจัยสำคัญที่สุดตามงานวิจัย [3,4] - มีผลโดยตรงต่อคุณภาพและความปลอดภัยอาหาร

**วิธีการวัด:** ใช้ **Product Category** แทนการวัดจริง (ไม่มีเซนเซอร์)

| Category | Temperature | Score | Rationale |
|----------|------------|-------|-----------|
| hot_food | 60-70°C | 100 | เย็นเร็ว ต้องส่งทันที |
| frozen | -18°C | 90 | ละลายได้ง่าย |
| chilled | 0-4°C | 75 | เน่าเสียง่าย (แซนด์วิช) |
| beverage | 15-20°C | 40 | ทนได้นาน |
| snack | Ambient | 20 | ไม่เน่าง่าย |
| medicine | Ambient | 60 | ต้องระวังพิเศษ |

**ตัวอย่างการคำนวณ:**

```typescript
// Order มี: ข้าวกล่อง (hot_food=100) + น้ำดื่ม (beverage=40)
// ระบบเลือก max = 100
Temperature Score = 100 × 0.30 = 30.00
```

### 2.1.2 Expiration Time (น้ำหนัก 25%)

**เหตุผล:** FEFO (First-Expired-First-Out) strategy ตามงานวิจัย [5] - ลดของเสีย

| Hours Until Expiry | Score | Use Case |
|-------------------|-------|----------|
| ≤ 3 hours | 100 | อาหารร้อน |
| ≤ 8 hours | 90 | แซนด์วิช |
| ≤ 24 hours | 70 | อาหารสด |
| ≤ 168 hours | 50 | 1 สัปดาห์ |
| > 168 hours | 30 | สินค้าทนทาน |

### 2.1.3 Customer Priority (น้ำหนัก 15%)

**เหตุผล:** Customer convenience ตามงานวิจัย [8]

| Level | Score | Description |
|-------|-------|-------------|
| Urgent | 100 | VIP / โรงพยาบาล |
| High | 75 | สมาชิกพิเศษ |
| Standard | 50 | ลูกค้าทั่วไป |
| Economy | 25 | ไม่เร่งด่วน |

### 2.1.4 Order Value (น้ำหนัก 10%)

| Value Range | Score |
|------------|-------|
| ≥ ฿500 | 100 |
| ≥ ฿200 | 80 |
| ≥ ฿100 | 60 |
| ≥ ฿50 | 40 |
| < ฿50 | 20 |

### 2.1.5 Delivery Window (น้ำหนัก 15%)

**เหตุผล:** Time-sensitive delivery ตามงานวิจัย [7]

| Time Remaining | Score |
|---------------|-------|
| ≤ 15 min | 100 |
| ≤ 30 min | 90 |
| ≤ 60 min | 70 |
| ≤ 120 min | 50 |
| > 120 min | 30 |

### 2.1.6 Fragility (น้ำหนัก 5%)

| Type | Score | Examples |
|------|-------|----------|
| Fragile | 100 | ยา, แก้ว |
| Normal | 30 | สินค้าทั่วไป |

## 2.2 Calculation Examples

### Example 1: Hot Food (Critical)

**Input:**
- ข้าวกล่องหมูกระเพรา (hot_food, 3h exp)
- Customer: Urgent
- Value: ฿65
- Time left: 25 min

**Calculation:**
```
Temperature:        100 × 0.30 = 30.00
Expiration:         100 × 0.25 = 25.00
Customer Priority:  100 × 0.15 = 15.00
Order Value:         60 × 0.10 =  6.00
Delivery Window:     90 × 0.15 = 13.50
Fragility:           30 × 0.05 =  1.50
                              --------
Total:                          91.00 🔴 CRITICAL
Delivery Order: #1
```

### Example 2: Ice Cream (Critical)

**Input:**
- ไอศกรีมวานิลลา (frozen, 30 days exp)
- Customer: Urgent
- Value: ฿178
- Time left: 30 min

**Calculation:**
```
Temperature:        90 × 0.30 = 27.00
Expiration:         50 × 0.25 = 12.50
Customer Priority: 100 × 0.15 = 15.00
Order Value:        80 × 0.10 =  8.00
Delivery Window:    90 × 0.15 = 13.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total:                        77.50 🔴 CRITICAL
Delivery Order: #2
```

### Example 3: Sandwich (High)

**Input:**
- แซนด์วิชไข่ทูน่า (chilled, 8h exp)
- Customer: High
- Value: ฿90
- Time left: 45 min

**Calculation:**
```
Temperature:        75 × 0.30 = 22.50
Expiration:         90 × 0.25 = 22.50
Customer Priority:  75 × 0.15 = 11.25
Order Value:        60 × 0.10 =  6.00
Delivery Window:    70 × 0.15 = 10.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total:                        74.25 🟠 HIGH
Delivery Order: #3
```

### Example 4: Medicine (High)

**Input:**
- ยาพาราเซตามอล (medicine, 2 years exp)
- Customer: High
- Value: ฿165
- Time left: 60 min

**Calculation:**
```
Temperature:        60 × 0.30 = 18.00
Expiration:         30 × 0.25 =  7.50
Customer Priority:  75 × 0.15 = 11.25
Order Value:        80 × 0.10 =  8.00
Delivery Window:    70 × 0.15 = 10.50
Fragility:         100 × 0.05 =  5.00
                             --------
Total:                        60.25 🟠 HIGH
Delivery Order: #4
```

### Example 5: Snacks (Medium)

**Input:**
- มาม่า 5 ห่อ (snack, 6 months exp)
- Customer: Standard
- Value: ฿125
- Time left: 120 min

**Calculation:**
```
Temperature:        20 × 0.30 =  6.00
Expiration:         50 × 0.25 = 12.50
Customer Priority:  50 × 0.15 =  7.50
Order Value:        60 × 0.10 =  6.00
Delivery Window:    50 × 0.15 =  7.50
Fragility:          30 × 0.05 =  1.50
                             --------
Total:                        41.00 🔵 MEDIUM
Delivery Order: #5
```

## 2.3 API Endpoint

### POST `/api/orders/calculate-priority`

**Request:**
```json
{
  "orders": [
    {
      "order_id": "ORD001",
      "customer_priority": "urgent",
      "order_time": "2025-10-12T09:00:00Z",
      "delivery_window_end": "2025-10-12T09:25:00Z",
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
      }
    }
  ],
  "summary": {
    "critical": 1,
    "high": 0,
    "medium": 0,
    "low": 0
  }
}
```

## 2.4 Dashboard Output

![Priority Dashboard Screenshot](https://github.com/user-attachments/assets/c38c39af-eb6c-466f-badd-53b0b170fac4)

**Features:**
- แสดงรายการออเดอร์เรียงตาม priority score
- Color coding: 🔴 Critical, 🟠 High, 🔵 Medium, 🟢 Low
- แสดงเหตุผล (อุณหภูมิ, หมดอายุ, เวลา)
- Real-time countdown timer
- Mobile-responsive design

---

# 3. Map & Location Services

## 3.1 Architecture

### AWS Infrastructure

```
User Request
    ↓
API Gateway
    ↓
Lambda Functions ← DynamoDB
    ↓
Response (JSON)
```

### Components

**DynamoDB Table:**
- Key: OrderID (string)
- Attributes: status, latitude, longitude, lastUpdated, items, ddpAmount

**Lambda Functions:**

#### 1. `create_order` (POST /orders)

```python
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

#### 2. `mock_location_update` (POST /location/mock)

```python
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

#### 3. `get_location` (GET /location)

```python
import json
from datetime import datetime

def lambda_handler(event, context):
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

## 3.2 7-Eleven Store Locator

### Implementation Steps

1. **Setup Project**
   - Next.js project
   - Install: `leaflet`, `leaflet-routing-machine`

2. **Map Component**
   - Display interactive map
   - Center: Thammasat University (13.9650, 100.5950)
   - Zoom level: 15

3. **Fetch Store Data**
   - Source: OpenStreetMap Overpass API
   - Endpoint: `/api/stores`
   - Filter: convenience stores within 5km radius

4. **Display Markers**
   - Place markers for each 7-Eleven branch
   - Show popup: name, address, opening hours

5. **Routing Feature**
   - Use leaflet-routing-machine
   - Calculate route from point A → B
   - Display distance & estimated time

6. **Nearest Store API**
   - Endpoint: `/api/stores/nearest`
   - Input: user coordinates
   - Output: 5 nearest stores with distances

### Screenshots

**Map View:**

![Map Screenshot 1](https://github.com/user-attachments/assets/e8540ab3-0f05-4add-acf3-a057f19c7ca3)

**Store Details:**

![Map Screenshot 2](https://github.com/user-attachments/assets/8bd238d2-c34a-455d-b85f-612a9309394e)

---

# 4. User Interface

## 4.1 Mobile App Design

**Design Principle:** Mobile-first, 7-Eleven brand style

### Features

✅ Order tracking  
✅ Priority badge display  
✅ Real-time status updates  
✅ Product list with images  
✅ Delivery ETA countdown  

### Screenshot

![Mobile UI](https://github.com/user-attachments/assets/3f2e83a4-e3ae-4152-9ec3-abed3000009a)

**UI Elements:**
- Header: Order ID + Status badge
- Map preview with route
- Product cards with quantities
- Driver info with rating
- Real-time countdown timer

---

# 5. References

## Academic Papers

**[1] 7-Eleven Supply Chain Management**
- Link: https://scw-mag.com/news/733-7-eleven/
- Used for: Temperature management strategy, daily delivery operations

**[2] Japan 7-Eleven Distribution Strategy**
- Link: https://www.matec-conferences.org/articles/matecconf/pdf/2017/14/matecconf_gcmm2017_05045.pdf
- Used for: Temperature categorization by product type

**[3] Time–Temperature Management in Food Cold Chain**
- Mercier et al. (2017), Comprehensive Reviews in Food Science
- Link: https://ift.onlinelibrary.wiley.com/doi/10.1111/1541-4337.12269
- Used for: Temperature priority (30% weight) justification

**[4] Machine Learning Temperature Management**
- Scientific Reports (2024)
- Link: https://www.nature.com/articles/s41598-024-70638-6
- Used for: Temperature as most vital factor

**[5] Intelligent Food Logistics**
- Jedermann et al. (2017), PMC
- Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC4006167/
- Used for: FEFO (First-Expired-First-Out) strategy

**[6] Economic Impact of Temperature Control**
- PMC (2022)
- Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC8834265/
- Used for: Economic impact ($750B/year food losses)

**[7] Last-Mile Delivery Optimization**
- MDPI (2025)
- Link: https://www.mdpi.com/2504-446X/9/3/158
- Used for: AI-driven routing, delivery window importance

**[8] Convenience in Last-Mile Delivery**
- PwC Strategy+Business (2018)
- Link: https://www.strategy-business.com/article/Convenience-Is-Key-in-Last-Mile-Delivery-around-the-World
- Used for: Customer priority factors

**[9] Bangkok Traffic Report**
- Traffic Index (2025)
- Link: https://trafficindex.org/bangkok/
- Used for: Problem statement context (Traffic Index 40.63)

## Citation Format (APA)

```
[1] O'Connor, T. (2024). 7-Eleven Supply Chain Management. 
    Supply Chain World Magazine.

[2] MATEC Web of Conferences. (2017). Distribution Strategies 
    of Convenience Stores in Japan.

[3] Mercier, S., et al. (2017). Time–temperature management 
    along the food cold chain. Comprehensive Reviews in Food 
    Science and Food Safety, 16(4), 647-667.

[4] Scientific Reports. (2024). Machine learning-based optimal 
    temperature management.

[5] Jedermann, R., et al. (2017). Reducing food losses by 
    intelligent food logistics. PMC.

[6] PMC. (2022). Economic Impact of Temperature Control.

[7] MDPI. (2025). Last-Mile Delivery Optimization Review.

[8] PwC. (2018). Convenience Is Key in Last-Mile Delivery.

[9] Traffic Index. (2025). Bangkok Traffic Report.
```

---

## Summary

**Checkpoint 2 Deliverables:**

✅ **Transformation Pipeline:** Raw orders → Priority scores → Sorted delivery list  
✅ **Business Logic:** 6-factor priority algorithm with research-backed weights  
✅ **API Endpoints:** Calculate priority, get location, find nearest stores  
✅ **User Interface:** Mobile-first dashboard with real-time updates  
✅ **Documentation:** Complete algorithm explanation with examples  
✅ **References:** 9 academic papers supporting design decisions  

**Key Innovation:** Category-based temperature classification (no sensors needed) based on 7-Eleven research

---

**Team:** กิตติธัช, กิตติภณ, พชร, จุติณัฏฐ์  
**Course:** CS341 Big Data Engineering  
**Year:** 2568