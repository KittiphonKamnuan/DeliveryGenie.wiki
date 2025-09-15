# การออกแบบ Workflow ของ Ingestion → Storage พร้อมเหตุผล
## 1. Data Source Analysis & Ingestion Strategy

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

```mermaid
graph LR
    subgraph "AWS Implementation"
        A[GPS Devices] --> B[API Gateway WebSocket]
        B --> C[Amazon SQS/MSK]
        C --> D[RDS PostgreSQL/Aurora]
        
        E[Orders] --> F[DMS CDC]
        F --> G[Amazon MSK]
        G --> H[Lambda Processing]
        H --> I[RDS PostgreSQL]
        
        J[EventBridge] --> K[Lambda Function]
        K --> L[Google Maps API]
        K --> M[ElastiCache Redis]
        M --> N[RDS PostgreSQL]
        
        O[EventBridge] --> P[Lambda Function]
        P --> Q[Weather API]
        P --> R[RDS PostgreSQL]
        
        S[RDS Historical] --> T[AWS Glue ETL]
        T --> U[Redshift/S3 Data Lake]
    end

    classDef aws fill:#ff9900,color:#fff
    class B,C,D,F,G,H,I,J,K,M,N,O,P,R,T,U aws

## Challenges & Solutions ที่พบและวิธีแก้ไข

### 1. Data Volume Challenge
**ปัญหา:** GPS tracking data 22M points/day เกินขีดจำกัดการประมวลผล
**วิธีแก้:** 
- ใช้ Amazon SQS สำหรับ message queuing
- Implement batch processing (1000 records/batch)
- Auto-scaling Lambda functions

### 2. API Rate Limiting  
**ปัญหา:** Google Maps API จำกัด 2,500 requests/day
**วิธีแก้:**
- Redis caching (5-minute TTL)
- Batch coordinate requests
- Fallback ใช้ historical traffic patterns

### 3. Data Quality Issues
**ปัญหา:** GPS coordinates มี outliers นอกประเทศไทย
**วิธีแก้:**
- Validation rules (lat: 13-19, lng: 97-106)
- Quarantine invalid data to S3
- Speed validation (<120 km/h)
