# Data Structures and Algorithms (2110328) — Teaching Prep Notes (COMPLETE)

อ่านจาก Starter Kit จริง. สอนโดย ผศ.ดร.นัททีนิภานันท์ (Nattee) และทีม (วิษณุ, ณัฐพงศ์, สุธี), ภาควิชาวิศวกรรมคอมพิวเตอร์ จุฬาฯ. Syllabus 2025 (2110328, ภาคต้น 2567).

## โครงสร้างวิชา (จาก Syllabus 2025)

- ประเมินแบบอิงเกณฑ์: เข้าเรียน 5% + Quiz 15% + Midterm Grader 30% + Final เขียน 20% + Final Grader 30%
- Grader: http://cedt-grader.nattee.net , LMS: myCourseVille, ช่องทาง: Discord
- วีดีโอบังคับ: YouTube playlist (Data Structure and Algorithm, Nattee)
- หนังสืออ่านเพิ่ม: สมชาย ประสิทธิ์จูตระกูล (ไทย), Weiss "Data Structures and Algorithm Analysis in C"
- ลำดับสอนจริง 16 คาบ (3-27 พ.ย. 2567):
  DS1 Intro/Word Count → DS2 CP::pair,vector (x2 คาบ) → DS3 Complexity → DS4 stack/queue → DS5 Binary Heap/priority_queue → DS6 Linked list → DS7 Binary Tree/BST →
  AL1 Brute Force → AL2 Sorting+Complexity → Problem Session x2 → **Midterm Grader** →
  AL3 Divide&Conquer → AL4 DP → AL5 Graph → AL6 MST+Greedy → AL7 Shortest Path → Problem Session → Final Grader → Final เขียน
- หมายเหตุ: ไฟล์สไลด์ 2 สไตล์ปนกัน — เดคของ Nattee (โค้ด C++ พื้นหลังดำ) vs เดคเก่าของ อ. สมชาย ประสิทธิ์จูตระกูล (พื้นหลังเหลือง ปี 2006/2013/2014, ภาษาไทย). ไฟล์เก่าคือ: 05_Stack (116p), 17_AVL_Tree (25p), 18_Hash_Table (99p), 02_sorting-2 (43p)

## Data Structures folder — ครบทั้ง 10 ไฟล์ (DONE)

### 1. Pair/Vector/Set/Map (35 หน้า)
std::vector (size/empty/push_back/initializer list) → std::set (distinct+sorted, ต้อง comparable) → จบด้วยโจทย์ Grader จริง "Pair Sum"

### 5. Stack (116 หน้า, เดคเก่า)
LIFO → **Call Stack/Stack Frame** (trace การเรียกฟังก์ชันจริงผ่าน Return Address) → balanced parentheses → **postfix expression evaluation**

### 6. Stack & Queue (48 หน้า)
std::queue พื้นฐาน (push/pop/front/back) → ประยุกต์เป็น **Radix Sort ด้วย queue 10 buckets**

### 8. Class (55 หน้า)
สร้าง CP::pair/CP::vector เอง version 0.1→0.2 (operator overload ==, <) → Pointer & Memory (& และ *) → copy constructor/assignment operator

### 12. Complexity (51 หน้า)
Growth rate motivation (wall-clock ไม่น่าเชื่อถือ) → **l'Hôpital's Rule พิสูจน์ log n < √n** → Asymptotic Notation

### 13. Priority Queue (62 หน้า)
std::priority_queue → สร้างเองด้วย sorted-vector (เทียบ O(n log n) vs Θ(n) vs O(n) ของแต่ละ push implementation) → **Binary Heap** insert/heapify (structure rule + value rule)

### 14. Linked List (34 หน้า)
Node/pointer/NULL → **4 แบบ**: Singly, Doubly, Circular Singly, Circular Doubly → insert/erase เต็มโค้ด

### 15. Binary Tree (48 หน้า) — "Practicing Pointer & Recursive"
Traversal recursive (pre/in/postorder) → **Huffman Tree encoding** เป็นแอป → สร้าง **map_bst** เอง (node class + tree_iterator, parent pointer)

### 17. AVL Tree (25 หน้า, เดคเก่า)
Balance factor |hL-hR|≤1 (AVL=Adelson-Velskii-Landis) → rotation ผ่าน node.set_left/set_right (อัพเดต parent pointer) → height field เก็บเป็น unsigned char เพื่อประหยัด memory

### 18. Hash Table (99 หน้า, เดคเก่า — ยาวสุดของ DS)
Hash function key%10 → collision → **Separate Chaining** → **Birthday Paradox** motivate collision probability (366 ช่อง, 23 คนเกินครึ่ง) → สร้าง unordered_map เอง (hashtable_iterator, bucket iterator) → load factor λ

## Algorithms folder — ครบทั้ง 10 ไฟล์ (DONE, ยกเว้น 07 Greedy ที่ไฟล์เสีย)

### 00. Intro (15 หน้า)
Algorithm/Problem instance ทางการ (ผ่าน GCD example) → ที่มาคำว่า "algorithm" จาก al-Khwarizmi (นักคณิตศาสตร์เปอร์เซีย) → เกริ่น 3 วิธีแก้ GCD (brute→efficient)

### 01. Brute Force (37 หน้า)
Problem เป็น CSP (candidate solution + constraints) → linear search example → sliding window max-sum → permutation/combination generation → ปิดท้ายด้วย **sorting-as-CSP** (เชื่อมไป Sorting topic)

### 02. Sorting (25 หน้า) + 02. Sorting-2 (43 หน้า, เดคเก่า)
Selection sort (pseudo code) → **Shell sort** พร้อมตาราง gap sequence (Tokuda, Ciura) + graph เปรียบเทียบ comparison count → เดคเก่าเสริม: ตารางสรุป complexity ทุกวิธี (Bubble/Insertion/Shell all O(n^1-2), Heap/Merge O(n log n)) → Merge sort merge-step โค้ดเต็ม → สรุปเปรียบเทียบท้ายเดค (ห้ามใช้ bubble, insertion ดีถ้าข้อมูลน้อย, quicksort ต้องเขียนดีถึงเร็วจริง)

### 03. Recursive & Analysis (27 หน้า)
**5 Asymptotic notation ทางการครบ**: O, Θ, Ω, o, ω (set-builder def + limit-based intuition) → Recursion Tree method (ตัวอย่าง Binary Counter) → substitution method → **Master Theorem**

### 04. Divide and Conquer (84 หน้า) — DONE
Binary Search → Quicksort (Hoare 1959, motivate จาก merge sort ใช้ space เยอะ) → Maximum Subarray (D&C) → **Closest Pair of Points** (O(n log n), ต้อง sort ทั้ง x และ y ก่อน)

### 05. Dynamic Programming (95 หน้า) — DONE
Fibonacci: memoization → bottom-up → space-optimized (เก็บแค่ f1,f2) → **Matrix Chain Multiplication** (interval DP, ตาราง) → **0/1 Knapsack** O(Wn) เทียบกับ brute force O(2ⁿ)

### 06. Graph (108 หน้า)
ADT operations (adj, has_edge) → Adjacency Matrix/List → **DFS↔BFS ผ่านการสลับ stack↔queue ในโค้ดเดียวกัน** (จุดสอนเด่นมาก) → แนะนำ Minimum Spanning Tree (n-1 edges, connected, min weight, ทำไมต้องเป็น tree/ไม่มี cycle) → **Union-Find (Disjoint Set)**: findset/union O(h) → จบด้วย **Topological Sort ด้วย Kahn's algorithm** O(n+e)

### 07. Greedy — ⚠️ ไฟล์เสีย/ผิดเรื่องใน Starter Kit จริง
เปิด `07_Greedy.pdf` (id: 16wxIeuQtqFKRtfxmlHIIcI-uOhsbhsc8) มาเจอเนื้อหาไม่เกี่ยวกันเลย — เป็นสไลด์วงจร CMOS transistor (X=(A+B)(C+D) logic gate layout) ตามด้วยสไลด์ 数独 (ซูโดกุภาษาญี่ปุ่น) ยาว 996 หน้า ไม่ใช่เนื้อหา Greedy Algorithm ใด ๆ — ไฟล์ถูกอัปโหลดผิดใน Starter Kit จริง ไม่ได้เดา/สร้างเนื้อหาแทน ถ้าจะสอนหัวข้อ Greedy ต้องหาแหล่งอื่น (Rosen/Weiss หรือถามรุ่นพี่) — เนื้อหา MST เบื้องต้นมีให้ดูใน 06_Graph.pdf แล้วบางส่วน (ดูด้านบน)

### 08. Shortest Path (28 หน้า)
**Dijkstra's Algorithm** เต็มโค้ด (priority-queue-based, alarm/relax mechanism) → Analysis: same as Prim's, O((n+e)lg n), ขึ้นกับ data structure เก็บ alarm (Fibonacci Heap ให้ complexity ดีสุด), ใช้กับ directed graph ได้ (ต่าง MST) → **Bellman-Ford** → **Floyd-Warshall** → เปรียบเทียบ: dense graph (e≈n²) ทั้งคู่ O(n³) เลือก Floyd-Warshall, sparse graph Bellman-Ford O(ne) ดีกว่า Floyd-Warshall ที่ยังคง O(n³)

## Resource links

Syllabus 2025: https://drive.google.com/file/d/1D1Ii_QpHBteqpEIPKC3TMSFhQvP6fheK/view

หมายเหตุการอ่าน: PDF พวกนี้ text-layer อ่านไม่ออก (ต้อง screenshot อ่านด้วยตาเท่านั้น) — navigate ไป `https://drive.google.com/file/d/<ID>/view`, ใช้ javascript_exec หา scrollable div แล้ว set scrollTop กระโดดข้ามหน้า, แล้ว screenshot
