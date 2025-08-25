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

# Problem Statement: AI-based Route Optimization for Last-Mile Delivery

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

## Market Opportunity and Growth Potential

### Industry Growth Projections

**การเติบโตของตลาด**
- ตลาด **logistics ของไทยคาดว่าจะเติบโต 18.89 พันล้านดอลลาร์สหรัฐ** ระหว่างปี 2021-2026 (TechWire Asia, 2022)
- ตลาด **last-mile delivery ในเอเชียแปซิฟิกคาดว่าจะเติบโต** จาก 500.3 ล้านดอลลาร์สหรัฐในปี 2018 เป็น **2,292.6 ล้านดอลลาร์สหรัฐในปี 2027** พร้อมกับ CAGR 19.0% (Megatech Thailand, 2020)

### Business Impact Potential

**ผลกระทบทางธุรกิจที่คาดการณ์ได้**
- การปรับปรุงการจัดการขนส่งสามารถให้**การประหยัดต้นทุนสูงสุด 25%** และปรับปรุงประสิทธิภาพการจัดส่ง (Factory Logistics Improvement Study, 2024)
- การยกระดับการจัดการคลังสินค้าและสินค้าคงคลังนำไปสู่**การลดต้นทุนสินค้าคงคลังสูงสุด 55%**
- การปรับปรุงการบริหารโลจิสติกส์ส่งผลให้**ประหยัดต้นทุนสูงสุด 20%** และเพิ่มความสามารถในการวางแผน

## Problem Validation Through Industry Evidence

การศึกษาวิจัยและสถิติเหล่านี้ยืนยันว่าปัญหาที่ DeliveryGenie ต้องการแก้ไขมีความสำคัญทางเศรษฐกิจสูง และมีโอกาสในการสร้างผลกระทบเชิงบวกอย่างมีนัยสำคัญต่อภาคการขนส่งและโลจิสติกส์ของไทย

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