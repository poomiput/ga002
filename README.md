# GA002 — Genetic Algorithm for Logistics

โปรเจกต์นี้ศึกษาและพัฒนา **Genetic Algorithm (GA)** สำหรับแก้ปัญหาในงาน **logistics** เช่น การจัดเส้นทางขนส่ง การจัดลำดับการส่งสินค้า การจัดสรรรถ และการลดต้นทุนการดำเนินงาน

> ในโปรเจกต์นี้คำว่า **GA** หมายถึง Genetic Algorithm ในบริบทของ logistics ไม่ได้หมายถึง Logistic Regression

## เป้าหมายของโปรเจกต์

- ค้นหาแผนการขนส่งที่มีต้นทุนต่ำภายใต้ข้อจำกัดที่กำหนด
- ลดระยะทาง เวลาเดินทาง จำนวนรถ หรือค่าใช้จ่ายรวม
- รองรับปัญหาที่มีพื้นที่คำตอบขนาดใหญ่ ซึ่งการทดลองทุกคำตอบทำได้ยาก
- เปรียบเทียบคุณภาพคำตอบและเวลาในการประมวลผลของ GA ในแต่ละรูปแบบ

## ตัวอย่างปัญหาที่สามารถนำมาศึกษา

- **Traveling Salesman Problem (TSP):** หาเส้นทางที่สั้นที่สุดสำหรับการเดินทางผ่านทุกจุด
- **Vehicle Routing Problem (VRP):** จัดเส้นทางให้รถหลายคันเพื่อส่งสินค้าให้ลูกค้า
- **Capacitated VRP (CVRP):** จัดเส้นทางโดยคำนึงถึงความจุของรถ
- **VRP with Time Windows (VRPTW):** จัดเส้นทางโดยคำนึงถึงช่วงเวลารับหรือส่งสินค้า
- **Fleet Assignment:** จัดสรรรถให้เหมาะกับงานและปริมาณสินค้า
- **Delivery Scheduling:** จัดลำดับและช่วงเวลาการส่งสินค้า

## แนวคิดของ Genetic Algorithm

GA เลียนแบบกระบวนการคัดเลือกตามธรรมชาติ โดยเริ่มจากกลุ่มคำตอบหลายชุด แล้วปรับปรุงคำตอบผ่านหลาย generation

1. สร้างประชากรเริ่มต้น (initial population)
2. ประเมินคุณภาพของแต่ละคำตอบด้วย fitness function
3. คัดเลือกคำตอบที่เหมาะสมเป็น parent
4. ผสมคำตอบด้วย crossover
5. สุ่มเปลี่ยนบางส่วนด้วย mutation
6. สร้างประชากรรุ่นใหม่ และทำซ้ำจนถึงเงื่อนไขหยุด

## การออกแบบคำตอบสำหรับงาน Logistics

### Chromosome

Chromosome ใช้แทนแผนการขนส่งหนึ่งแผน ตัวอย่างเช่น ลำดับจุดส่งสินค้า:

```text
[Depot, C3, C1, C4, C2, Depot]
```

กรณีมีรถหลายคัน สามารถใช้ตัวคั่นเพื่อแบ่งเส้นทาง:

```text
[C3, C1, |, C4, C2]
```

ตัวอย่างนี้หมายถึง:

- รถคันที่ 1: `Depot -> C3 -> C1 -> Depot`
- รถคันที่ 2: `Depot -> C4 -> C2 -> Depot`

### Fitness Function

Fitness function ควรสะท้อนเป้าหมายและข้อจำกัดของปัญหา ตัวอย่างฟังก์ชันต้นทุน:

```text
total_cost = distance_cost
           + vehicle_cost
           + overtime_cost
           + capacity_penalty
           + time_window_penalty
```

หากออกแบบให้ GA ทำการ maximize สามารถแปลงต้นทุนเป็น fitness ได้ เช่น:

```text
fitness = 1 / (1 + total_cost)
```

ค่า penalty ควรสูงพอที่จะลดโอกาสเลือกคำตอบที่ผิดข้อจำกัด แต่ไม่สูงจนประชากรสูญเสียความหลากหลายเร็วเกินไป

### Genetic Operators

- **Selection:** Tournament Selection หรือ Roulette Wheel Selection
- **Crossover:** Order Crossover (OX), Partially Mapped Crossover (PMX) หรือ Route-based Crossover
- **Mutation:** Swap, Inversion, Insertion หรือ Relocation
- **Elitism:** เก็บคำตอบที่ดีที่สุดบางส่วนไว้ใน generation ถัดไป

Operator สำหรับปัญหาเส้นทางควรรักษาเงื่อนไขที่ลูกค้าแต่ละรายต้องปรากฏเพียงครั้งเดียว หรือมีขั้นตอนซ่อมคำตอบ (repair) หลัง crossover และ mutation

## ข้อมูลนำเข้าที่คาดหวัง

ชุดข้อมูลสำหรับทดลองควรมีข้อมูลอย่างน้อยดังนี้:

| ข้อมูล | คำอธิบาย |
| --- | --- |
| Depot | ตำแหน่งศูนย์กระจายสินค้า |
| Customers | ตำแหน่งลูกค้าหรือจุดส่งสินค้า |
| Distance/Time Matrix | ระยะทางหรือเวลาเดินทางระหว่างจุด |
| Demand | ปริมาณสินค้าที่ลูกค้าแต่ละรายต้องการ |
| Vehicle Capacity | ความจุสูงสุดของรถแต่ละคัน |
| Time Windows | ช่วงเวลาที่สามารถรับหรือส่งสินค้าได้ (ถ้ามี) |
| Service Time | เวลาที่ใช้ให้บริการ ณ จุดส่งสินค้า (ถ้ามี) |

## ตัวชี้วัดผลลัพธ์

- ต้นทุนรวม
- ระยะทางรวม
- เวลาเดินทางรวม
- จำนวนรถที่ใช้
- จำนวนหรือขนาดของ constraint violations
- ค่า fitness ที่ดีที่สุดและค่าเฉลี่ยในแต่ละ generation
- เวลาในการประมวลผล

ควรทดสอบแต่ละ configuration หลายรอบ เนื่องจาก GA มีองค์ประกอบแบบสุ่ม และควรรายงานค่าเฉลี่ย ส่วนเบี่ยงเบนมาตรฐาน และคำตอบที่ดีที่สุด

## ค่าพารามิเตอร์หลัก

| Parameter | ความหมาย |
| --- | --- |
| `population_size` | จำนวน chromosome ในประชากร |
| `generations` | จำนวนรอบสูงสุดของการวิวัฒนาการ |
| `crossover_rate` | ความน่าจะเป็นในการ crossover |
| `mutation_rate` | ความน่าจะเป็นในการ mutation |
| `elite_size` | จำนวนคำตอบที่ดีที่สุดที่เก็บไว้ |
| `tournament_size` | จำนวนคำตอบที่ใช้ในการคัดเลือกแบบ tournament |
| `penalty_weight` | น้ำหนักโทษเมื่อคำตอบผิดข้อจำกัด |
| `random_seed` | seed สำหรับทำซ้ำผลการทดลอง |

## Workflow ที่แนะนำ

```text
Load data
   -> Validate input
   -> Generate initial population
   -> Evaluate fitness
   -> Selection
   -> Crossover
   -> Mutation
   -> Repair and validate routes
   -> Replace population
   -> Stop condition
   -> Export best solution and metrics
```

## โครงสร้างโปรเจกต์ที่แนะนำ

```text
ga002/
├── README.md
├── data/              # ชุดข้อมูลสำหรับทดลอง
├── src/
│   ├── chromosome.*   # รูปแบบ chromosome และการ decode
│   ├── fitness.*      # การคำนวณต้นทุนและ penalty
│   ├── operators.*    # selection, crossover และ mutation
│   ├── solver.*       # วงจรหลักของ GA
│   └── validation.*   # ตรวจสอบและซ่อมคำตอบ
├── tests/             # unit tests และ test cases
└── results/           # ผลการทดลอง กราฟ และคำตอบที่ดีที่สุด
```

โครงสร้างจริงและคำสั่งติดตั้ง/ใช้งานจะเพิ่มเติมเมื่อเลือกภาษา เครื่องมือ และชนิดปัญหา logistics ที่จะนำมาพัฒนา

## Roadmap

- [ ] กำหนดชนิดปัญหาและข้อจำกัดที่ต้องรองรับ
- [ ] เตรียม schema และชุดข้อมูลตัวอย่าง
- [ ] สร้าง baseline solution สำหรับเปรียบเทียบ
- [ ] พัฒนา chromosome และ fitness function
- [ ] พัฒนา selection, crossover และ mutation
- [ ] เพิ่มการตรวจสอบและซ่อมคำตอบที่ผิดข้อจำกัด
- [ ] เพิ่มการบันทึกผลและกราฟ convergence
- [ ] ทดลองปรับพารามิเตอร์และเปรียบเทียบผล
- [ ] เพิ่ม automated tests และเอกสารวิธีใช้งาน

## License

ยังไม่ได้กำหนด license สำหรับโปรเจกต์นี้
