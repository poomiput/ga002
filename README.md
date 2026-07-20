# GA002 — Genetic Algorithm

โปรเจกต์นี้จัดทำขึ้นเพื่อศึกษาและทดลองใช้งาน **Genetic Algorithm (GA)** ซึ่งเป็นอัลกอริทึมสำหรับค้นหาคำตอบที่เหมาะสม โดยประยุกต์แนวคิดจากกระบวนการคัดเลือกตามธรรมชาติ

GA เป็นชื่อของวิธีการทางอัลกอริทึม เช่นเดียวกับ DFS, BFS หรือ Dijkstra แต่มีแนวทางการทำงานต่างกัน โดย GA จะค้นหาคำตอบจากประชากรหลายคำตอบพร้อมกัน และค่อย ๆ ปรับปรุงคำตอบผ่านกระบวนการวิวัฒนาการ

## Genetic Algorithm คืออะไร

Genetic Algorithm เป็นอัลกอริทึมประเภท **metaheuristic** เหมาะสำหรับปัญหาที่มีพื้นที่คำตอบขนาดใหญ่ ซับซ้อน หรือไม่สามารถค้นหาคำตอบที่ดีที่สุดด้วยวิธีตรงไปตรงมาได้ในเวลาที่เหมาะสม

GA ไม่รับประกันว่าจะพบคำตอบที่ดีที่สุดเสมอ แต่สามารถค้นหาคำตอบที่มีคุณภาพดีได้ภายในเวลาที่กำหนด

## แนวคิดหลัก

คำศัพท์สำคัญของ Genetic Algorithm มีดังนี้:

| คำศัพท์ | ความหมาย |
| --- | --- |
| Population | กลุ่มคำตอบทั้งหมดในแต่ละรอบ |
| Individual | คำตอบหนึ่งชุดใน population |
| Chromosome | รูปแบบข้อมูลที่ใช้แทน individual |
| Gene | ส่วนย่อยของ chromosome |
| Fitness | คะแนนที่ใช้วัดคุณภาพของคำตอบ |
| Generation | รอบของการสร้างและปรับปรุง population |
| Selection | การเลือก parent สำหรับสร้างคำตอบรุ่นใหม่ |
| Crossover | การผสมข้อมูลจาก parent ตั้งแต่สองคำตอบขึ้นไป |
| Mutation | การสุ่มเปลี่ยนข้อมูลบางส่วนของคำตอบ |
| Elitism | การเก็บคำตอบที่ดีที่สุดไว้ใน generation ถัดไป |

## ขั้นตอนการทำงาน

1. กำหนดรูปแบบ chromosome สำหรับแทนคำตอบ
2. สร้าง initial population แบบสุ่ม
3. คำนวณ fitness ของ individual แต่ละตัว
4. เลือก parent จาก population
5. สร้าง offspring ด้วย crossover
6. เปลี่ยนแปลง offspring บางส่วนด้วย mutation
7. สร้าง population สำหรับ generation ถัดไป
8. ทำซ้ำจนถึงเงื่อนไขหยุด
9. คืนค่า individual ที่มี fitness ดีที่สุด

```text
Initial Population
        |
        v
Evaluate Fitness
        |
        v
     Selection
        |
        v
     Crossover
        |
        v
      Mutation
        |
        v
  New Generation
        |
        +----> ทำซ้ำจนถึงเงื่อนไขหยุด
```

## Pseudocode

```text
population = initialize_population()

while not stop_condition:
    fitness_scores = evaluate(population)
    parents = select(population, fitness_scores)
    offspring = crossover(parents)
    offspring = mutate(offspring)
    population = replace(population, offspring)

return best_individual(population)
```

## ตัวอย่าง Chromosome

รูปแบบ chromosome ขึ้นอยู่กับปัญหาที่ต้องการแก้

### Binary Encoding

```text
[1, 0, 1, 1, 0, 0, 1]
```

เหมาะกับปัญหาที่แต่ละตัวเลือกมีสถานะเปิด/ปิด หรือเลือก/ไม่เลือก

### Integer Encoding

```text
[3, 1, 4, 2, 5]
```

เหมาะกับปัญหาการเรียงลำดับหรือการเลือกค่าจำนวนเต็ม

### Real-valued Encoding

```text
[0.25, -1.40, 3.75, 2.10]
```

เหมาะกับปัญหาที่ต้องค้นหาค่าพารามิเตอร์แบบต่อเนื่อง

## Fitness Function

Fitness function เป็นส่วนที่กำหนดว่า individual ใดเป็นคำตอบที่ดี การออกแบบ fitness function จึงต้องสอดคล้องกับเป้าหมายของปัญหา

ตัวอย่างปัญหาแบบ maximize:

```text
fitness(x) = objective_value(x)
```

ตัวอย่างการแปลงปัญหา minimize ให้เป็นค่า fitness ที่มากขึ้นเมื่อคำตอบดีขึ้น:

```text
fitness(x) = 1 / (1 + cost(x))
```

หากปัญหามีข้อจำกัด สามารถหักคะแนนคำตอบที่ผิดข้อจำกัดด้วย penalty:

```text
fitness(x) = objective_value(x) - penalty(x)
```

## Genetic Operators

### Selection

วิธีเลือก parent ที่ใช้บ่อย:

- Roulette Wheel Selection
- Tournament Selection
- Rank Selection

### Crossover

วิธีผสม chromosome ที่ใช้บ่อย:

- One-point Crossover
- Two-point Crossover
- Uniform Crossover
- Order Crossover

### Mutation

วิธี mutation ที่ใช้บ่อย:

- Bit Flip
- Swap
- Insertion
- Inversion
- Random Resetting

การเลือก operator ต้องเหมาะกับรูปแบบ chromosome และต้องไม่ทำให้คำตอบเสียรูปแบบที่ปัญหากำหนด

## เงื่อนไขหยุด

การทำงานของ GA สามารถหยุดเมื่อเกิดเงื่อนไขใดเงื่อนไขหนึ่ง เช่น:

- ทำงานครบจำนวน generation ที่กำหนด
- พบคำตอบที่มี fitness ถึงเป้าหมาย
- fitness ไม่ดีขึ้นติดต่อกันหลาย generation
- ใช้เวลาประมวลผลครบตามกำหนด

## Parameters

| Parameter | ความหมาย |
| --- | --- |
| `population_size` | จำนวน individual ใน population |
| `generations` | จำนวน generation สูงสุด |
| `crossover_rate` | ความน่าจะเป็นที่จะเกิด crossover |
| `mutation_rate` | ความน่าจะเป็นที่จะเกิด mutation |
| `elite_size` | จำนวนคำตอบที่ดีที่สุดที่เก็บไว้ |
| `tournament_size` | จำนวนผู้เข้าแข่งขันใน Tournament Selection |
| `random_seed` | seed สำหรับทำให้ผลการทดลองซ้ำได้ |

## จุดเด่น

- ใช้ได้กับปัญหาหลากหลายรูปแบบ
- ไม่จำเป็นต้องทราบอนุพันธ์ของ objective function
- ค้นหาคำตอบหลายตำแหน่งพร้อมกัน
- ปรับใช้กับปัญหาที่มีข้อจำกัดซับซ้อนได้
- สามารถทำงานแบบขนานได้

## ข้อจำกัด

- ไม่รับประกันคำตอบที่ดีที่สุด
- ผลลัพธ์อาจแตกต่างกันในแต่ละครั้งเนื่องจากมีการสุ่ม
- ต้องออกแบบ chromosome และ fitness function ให้เหมาะสม
- การตั้งค่าพารามิเตอร์มีผลต่อคุณภาพคำตอบ
- อาจใช้เวลาประมวลผลมากเมื่อ population หรือจำนวน generation สูง

## GA ต่างจาก DFS และ Dijkstra อย่างไร

| Algorithm | ลักษณะการทำงาน | ผลลัพธ์ |
| --- | --- | --- |
| DFS | สำรวจโหนดในกราฟแบบลงลึก | ค้นหาหรือเยี่ยมชมโหนดตามโครงสร้างกราฟ |
| Dijkstra | คำนวณระยะทางสั้นที่สุดบนกราฟที่ไม่มีน้ำหนักติดลบ | ให้ shortest path ที่แน่นอนภายใต้เงื่อนไขของอัลกอริทึม |
| Genetic Algorithm | สุ่มและวิวัฒนาการกลุ่มคำตอบตามค่า fitness | ให้คำตอบที่ดีโดยประมาณ แต่ไม่รับประกัน optimum |

DFS และ Dijkstra มีขั้นตอนที่กำหนดแน่นอนสำหรับปัญหากราฟ ส่วน GA เป็นกรอบวิธีค้นหาคำตอบที่ต้องออกแบบ chromosome, fitness และ operator ให้เหมาะกับแต่ละปัญหา

## ตัวอย่างปัญหาที่ประยุกต์ใช้ได้

- Function Optimization
- Feature Selection
- Scheduling
- Traveling Salesman Problem
- Knapsack Problem
- Parameter Tuning
- Rule Generation
- Engineering Design Optimization

## การประเมินผล

เนื่องจาก GA มีองค์ประกอบแบบสุ่ม การทดลองควร:

- กำหนด `random_seed` เพื่อให้ทำซ้ำผลได้
- รันแต่ละ configuration หลายครั้ง
- รายงานคำตอบที่ดีที่สุด ค่าเฉลี่ย และส่วนเบี่ยงเบนมาตรฐาน
- บันทึก best fitness และ average fitness ในแต่ละ generation
- เปรียบเทียบผลกับ baseline หรืออัลกอริทึมอื่น

## Roadmap

- [ ] เลือกภาษาและเครื่องมือสำหรับพัฒนา
- [ ] สร้างโครงสร้าง chromosome
- [ ] พัฒนา fitness function
- [ ] พัฒนา selection, crossover และ mutation
- [ ] เพิ่ม elitism และเงื่อนไขหยุด
- [ ] เพิ่มตัวอย่างปัญหาสำหรับทดสอบ
- [ ] เพิ่ม automated tests
- [ ] บันทึกและแสดงกราฟ convergence
- [ ] เพิ่มเอกสารการติดตั้งและวิธีใช้งาน

## License

ยังไม่ได้กำหนด license สำหรับโปรเจกต์นี้
