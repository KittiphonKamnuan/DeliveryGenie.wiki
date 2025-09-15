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

graph TD
    subgraph "GPS Pipeline (Real-time)"
        A[GPS Devices] --> B[WebSocket API]
        B --> C[Redis Bull Queue]
        C --> D[PostgreSQL Hot]
    end
    
    subgraph "Order Pipeline (Near Real-time)"
        E[Orders DB] --> F[CDC - Debezium]
        F --> G[Kafka Stream]
        G --> H[PostgreSQL Warm]
    end
    
    subgraph "Traffic Pipeline (Micro-batch)"
        I[Google Maps API] --> J[Traffic Service]
        K[Scheduler/Cron] --> J
        J --> L[Redis Cache]
        L --> M[PostgreSQL]
    end
    
    subgraph "Weather Pipeline (Batch)"
        N[Weather API] --> O[Weather Service]
        P[Cron Job] --> O
        O --> Q[PostgreSQL]
    end
    
    subgraph "Historical Pipeline (Batch ETL)"
        R[Historical DB] --> S[ETL Job]
        S --> T[Data Warehouse]
    end
    
    subgraph "Storage Layers"
        D --> U[Hot Data<br/>7 days]
        H --> V[Warm Data<br/>90 days]
        M --> W[Operational Data]
        Q --> W
        T --> X[Cold Data<br/>2+ years]
    end

    classDef streaming fill:#e1f5fe
    classDef batch fill:#f3e5f5
    classDef storage fill:#e8f5e8
    
    class A,B,C,D streaming
    class K,P,R,S batch
    class U,V,W,X storage