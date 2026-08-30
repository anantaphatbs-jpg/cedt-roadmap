# Discrete Structures (2110204) — Teaching Prep Notes

อ่านจาก Starter Kit จริงทั้ง 11 ไฟล์สไลด์ + Syllabus (2024). สอนโดย Athasit Surarerks, ภาควิชาวิศวกรรมคอมพิวเตอร์ จุฬาฯ. อิง textbook **Rosen, Discrete Mathematics and Its Applications** ตรง ๆ (มีอ้าง section/page number ในสไลด์เป็นระยะ).

## โครงสร้างวิชา (จาก Syllabus)

- เกรด Pass/Fail (S/U), Criterion-referenced, MPL = 70
- 4 modules เท่ากันหมด 25% : **Foundations / Graphs & Trees / Counting / Number Theory**
- Quiz 4 ครั้ง คู่กับ module: Quiz1→Module1-3, Quiz2→Module4-6, Quiz3→Module7-9, Quiz4→Module10-12
- ลำดับการสอนจริง (16 สัปดาห์): Orientation → Prop/Predicate Logic → Sets/Relations/Functions → Methods of Proof (x2 สัปดาห์) → Quiz1+Graphs&Trees (x3) → Quiz2+Counting (x3) → Quiz3+Number Theory (x3) → Quiz4
- หมายเหตุ: `index.html` ในโปรเจกต์นี้ mark ไว้ว่าเกณฑ์คนละรุ่นอาจต่างจาก syllabus 2024 ที่ดึงมา (S70/S*90, 40/60) — ยึด syllabus ฉบับนี้เป็นหลักถ้าต้องอ้างอิงตัวเลขที่แน่นอน

## 1. Logic (106 หน้า)

- Operators มาตรฐาน: ¬ (not) ∧ (and) ∨ (or) ⊕ (xor) → (implication) ↔ (biconditional) พร้อม truth table เต็มทุกตัว
- Tautology / Contradiction / Contingency — นิยามชัดเจน
- Logical Equivalence: p≡q ก็ต่อเมื่อ p↔q เป็น tautology (De Morgan's Laws อยู่ในหมวดนี้)
- Exercise สไตล์ครู: paradox แบบ self-reference ("the nth of 99 statements is: at least n statements are false") ใช้สอน proof by contradiction ไปในตัว
- Predicate Logic: quantifiers, ตามด้วย **Rules of Inference** ครบ 8 ชื่อ — Disjunctive addition, Conjunctive simplification, Conjunction addition, Modus ponens, Modus tollens, Hypothetical syllogism, Disjunctive syllogism, Resolution, Dilemma

## 2. Sets, Functions & Relations (54 หน้า)

- Part 1 (หน้า 1-24): Set theory — set-builder notation, Russell's Paradox (S = {x | x∉x}) ใช้เป็น exercise เปิดเรื่อง subset/element
- Part 2 (หน้า 25-54): Relations & Functions — Binary Relation definition, Function formal notation F⊆A×B พร้อมเงื่อนไข "ทุกสมาชิกใน domain ต้องมี image, แต่ละสมาชิกมี image แค่ตัวเดียว", ปิดท้ายด้วย **Bijection** (injective+surjective)

## 3. Methods of Proof (41 หน้า)

- Direct proof, Contrapositive (¬q→¬p), Vacuous proof, Trivial proof, **Proof by Contradiction**
- ตัวอย่างอ้าง Rosen โดยตรง (เช่น "Rosen Ex.1 p.83")
- สไตล์การเขียน proof ของอาจารย์ใช้ predicate-logic notation เป๊ะ: ∀n∈Odd, ∀n∈ℤ(P(n)→Q(n)) ฯลฯ — ถ้าจะสอนตามสไตล์นี้ควรเขียน proof เป็น formal notation ไม่ใช่ prose ล้วน
- Proof by Contradiction สอนคู่ภาษาไทย: "การบอกว่า ¬S เป็นเท็จเสมอ ก็คือการบอกว่า S เป็นจริงเสมอ"

## 4. Mathematical Induction (17 หน้า)

- Weak induction มาตรฐาน Rosen: Basis Step P(1) จริง, Inductive Step P(k)→P(k+1) จริงทุก k≥1
- ตัวอย่างเปิด: พิสูจน์ n < 2ⁿ
- **Strong Induction** สอนต่อด้วยตัวอย่างคลาสสิกเดียวกับ Rosen: postage stamp problem (แสตมป์ 4¢/5¢ ทำเงินได้ทุกจำนวน ≥12¢) — สอนเทียบ weak vs strong ตรง ๆ ในตัวอย่างเดียวกัน

## 5-7. Graphs & Trees I, II, III (82 + 49 + 57 หน้า)

**GT-I**: intro ผ่านตัวอย่างจริง (แผนที่ BTS เป็นกราฟ, merge-sort tree) → terminology → G=(V,E) formal def → Simple/Multi/Pseudo graph → Directed graphs → **Degree of vertex + Handshaking (In-degree=Out-degree)** → special graphs: Complete Kₙ, Cycles Cₙ, Wheels Wₙ (|V|=n+1, |E|=2n) → Adjacency Matrix / Incidence Matrix

**GT-II** (หัวข้อ "Graph Connectivity"): Walk/Trail/Path (simple path นิยามชัด) → Connectivity → **Euler Path/Circuit** (Königsberg bridges classic) → **Hamilton Path/Circuit** (Traveling-salesman-style puzzle)

**GT-III**: Planar graphs (Is K₅ planar? — non-planar classic) → **Graph Coloring** + Chromatic Number χ(G) → **Rooted Trees**: parent/child/sibling/ancestor/descendant/leaf/subtree → Decision Trees → Prefix Codes (Huffman-style) → **Tree Traversal** pre/in/post-order (อ้าง Rosen Section 11.3 ตรง ๆ)

## 8-9. Counting Techniques I, II (36 + 31 หน้า)

**Counting I**: Product Rule/Sum Rule (พิสูจน์ |P(S)|=2^|S|) → Permutations P(n,r) → Combinations C(n,r) → Permutations/Combinations with Repetition (stars-and-bars ใช้ diagram ลูกบอล+ช่อง A-E ชัดเจนมาก, สูตร C(n+r-1,r))

**Counting II**: **Binomial Theorem** (x+y)ⁿ=ΣC(n,k)xⁿ⁻ᵏyᵏ + พิสูจน์ identity Σ(-1)ᵏC(n,k)=0 → **Inclusion-Exclusion Principle** (สอนแบบ build-up Venn diagram 3 เซตทีละเทอม) → The Number of Onto Functions → Derangements
⚠️ ไม่พบ Pigeonhole Principle ในเดคนี้ — อาจสอนแทรกที่อื่นหรือข้าม ควรเช็คกับซิลลาบัส/ไฟล์ Book เพิ่มถ้าจะสอนหัวข้อนี้

## 10. Recurrence Relations (36 หน้า, อ้าง Rosen Section 7.1-7.2)

- Modeling with Recurrence Relations (ตัวอย่างเปิด: Tower of Hanoi)
- Solving Linear Homogeneous Recurrence Relations ด้วย Characteristic Equation (distinct roots + **repeated roots** แยกสอนชัด)
- Solving Linear **Non-homogeneous** Recurrence Relations: หา (1) homogeneous solution (2) particular solution (3) รวมกัน — เน้นว่าไม่มีสูตรตายตัวสำหรับ F(n) ทุกแบบ มีเทคนิคเฉพาะสำหรับ polynomial และ powers of constant เท่านั้น

## 11. Number Theory (133 หน้า รวม Module 10-12, ลึกกว่ามาตรฐาน)

เนื้อหาเยอะและลึกกว่า 3 หัวข้ออื่นมาก ครอบคลุม:
- Floor/Ceiling functions (นิยามคู่)
- Parity
- **GCD/LCM** → "Fundamental problem: หา GCD โดย factoring เป็นเรื่องยาก" → นำเข้าสู่ **Euclidean Algorithm**
- **Simple Continued Fraction** และ **Bilinear Diophantine Equation** (ax+by=c) แก้ด้วย continued fraction — ลึกกว่า intro Discrete Math ทั่วไป ควรเตรียมเนื้อหาส่วนนี้เพิ่มเป็นพิเศษถ้าจะสอน
- Theory of Congruence → **Chinese Remainder Theorem** (พิสูจน์เต็มรูปแบบ + ตัวอย่างตัวเลขจริง x≡2(mod3), x≡3(mod5), x≡2(mod7) → x=23)
- ปิดท้ายด้วย **Public-Key Cryptography: RSA** (Sender/Receiver, Encrypt function, Generate Key)

## ข้อสังเกตรวมสำหรับการสอน

1. อาจารย์เขียน proof ทุกอย่างด้วย **formal predicate-logic notation** ไม่ใช่ prose — ถ้าจะสอนสไตล์เดียวกันต้องคุ้นกับสัญลักษณ์ ∀∃≡→ ให้คล่อง
2. ตัวอย่างเปิดหัวข้อมักใช้ปัญหาคลาสสิกที่มีชื่อ (Russell's Paradox, Königsberg Bridges, Tower of Hanoi, Postage Stamp Problem, K₅ non-planar) — เตรียมเล่าที่มา/ประวัติควบคู่ได้
3. Slide อ้างอิง Rosen section/page ตรง ๆ หลายจุด — ถ้ามีหนังสือ Rosen เปิดคู่กันจะ map ได้ตรง
4. Number Theory ไฟล์เดียวยาวและลึกกว่าหัวข้ออื่นชัดเจน (continued fraction, Diophantine eq, RSA) — ควรกันเวลาเตรียมมากกว่าหัวข้ออื่นตามสัดส่วนนี้
5. Counting II ไม่มี Pigeonhole Principle ให้เห็น — เป็นจุดที่ต้องเช็คเพิ่มก่อนสอนถ้าอยากครอบคลุมเหมือน Rosen เต็มบท
