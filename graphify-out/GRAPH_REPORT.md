# Graph Report - .  (2026-08-30)

## Corpus Check
- Corpus is ~31,751 words - fits in a single context window. You may not need a graph.

## Summary
- 118 nodes · 168 edges · 10 communities (9 shown, 1 thin omitted)
- Extraction: 84% EXTRACTED · 15% INFERRED · 1% AMBIGUOUS · INFERRED: 26 edges (avg confidence: 0.86)
- Token cost: 206,821 input · 0 output

## Community Hubs (Navigation)
- Project Workflow & Site Architecture
- Counting & Combinatorics
- Graphs & Trees Theory
- DSA Algorithms & Complexity
- Digital Computer Logic
- Number Theory & Cryptography
- Relations & Order Theory
- Graph Algorithms (DSA-Rosen crossover)
- Intro2CEDT Activity - scripts.js

## God Nodes (most connected - your core abstractions)
1. `Rosen Ch10-11 Graphs & Trees Notes` - 17 edges
2. `Data Structures and Algorithms Teaching Notes` - 17 edges
3. `COURSES Object` - 11 edges
4. `Rosen Ch6-8 Counting Notes` - 11 edges
5. `Discrete Structures Teaching Notes` - 10 edges
6. `Rosen Ch4 Number Theory Notes` - 10 edges
7. `Rosen Ch9 Relations Notes` - 8 edges
8. `Per-Course Subfolder Policy` - 7 edges
9. `index.html (CEDT Roadmap Site)` - 7 edges
10. `Graphs & Trees Module (I-III)` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Topological Sorting` --semantically_similar_to--> `Topological Sort (Kahn's Algorithm)`  [INFERRED] [semantically similar]
  discrete/rosen-notes/rosen_ch9_relations_notes.md → dsa/dsa_teaching_notes.md
- `Dijkstra's Algorithm` --semantically_similar_to--> `Dijkstra's Algorithm`  [INFERRED] [semantically similar]
  dsa/dsa_teaching_notes.md → discrete/rosen-notes/rosen_ch10_11_graphs_trees_notes.md
- `Minimum Spanning Tree (intro)` --semantically_similar_to--> `Kruskal's Algorithm`  [INFERRED] [semantically similar]
  dsa/dsa_teaching_notes.md → discrete/rosen-notes/rosen_ch10_11_graphs_trees_notes.md
- `Minimum Spanning Tree (intro)` --semantically_similar_to--> `Prim's Algorithm`  [INFERRED] [semantically similar]
  dsa/dsa_teaching_notes.md → discrete/rosen-notes/rosen_ch10_11_graphs_trees_notes.md
- `Binary Tree` --semantically_similar_to--> `Huffman Coding / Prefix Codes`  [INFERRED] [semantically similar]
  dsa/dsa_teaching_notes.md → discrete/rosen-notes/rosen_ch10_11_graphs_trees_notes.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Discrete Structures Course Material Bundle** — index_course_ds, discrete_discrete_structures_teaching_notes_document, discrete_rosen_notes_rosen_ch4_number_theory_notes_document, discrete_rosen_notes_rosen_ch6_8_counting_notes_document, discrete_rosen_notes_rosen_ch9_relations_notes_document, discrete_rosen_notes_rosen_ch10_11_graphs_trees_notes_document [INFERRED 0.85]
- **Per-Course Subfolder Convention Implementation** — claude_md_per_course_subfolder_policy, discrete_discrete_structures_teaching_notes_document, dcl_digital_computer_logic_teaching_notes_document, dsa_dsa_teaching_notes_document, intro_leopard_modified_document [EXTRACTED 1.00]
- **Shortest-Path Algorithms Taught Across Courses** — dsa_dsa_teaching_notes_dijkstras_algorithm, dsa_dsa_teaching_notes_bellman_ford, dsa_dsa_teaching_notes_floyd_warshall, discrete_rosen_notes_rosen_ch10_11_graphs_trees_notes_dijkstras_algorithm [INFERRED 0.75]

## Communities (10 total, 1 thin omitted)

### Community 0 - "Project Workflow & Site Architecture"
Cohesion: 0.16
Nodes (18): CEDT Starter Kit Drive-Scraping Workflow, Content Storage Channel Policy (site vs memory), defaultDoneCount Sync Convention, Intro2CEDT Filename-Collision Incident (2026-08-30), localStorage Progress Keying (cedt-progress-<courseKey>), Per-Course Subfolder Policy, Study Session Workflow (hardest-problem-first, verify bugs by tracing), TERMS Object (5-term site architecture) (+10 more)

### Community 1 - "Counting & Combinatorics"
Cohesion: 0.17
Nodes (18): Counting Techniques Module (I-II), Discrete Structures Teaching Notes, Logic Module, Mathematical Induction Module, Methods of Proof Module, Pigeonhole Principle Coverage Gap, Recurrence Relations Module, Binomial Theorem (+10 more)

### Community 2 - "Graphs & Trees Theory"
Cohesion: 0.17
Nodes (18): Graphs & Trees Module (I-III), Breadth-First Search, Binary Search Trees, Depth-First Search, Rosen Ch10-11 Graphs & Trees Notes, Euler Path/Circuit, Euler's Formula (Planar Graphs), Graph Coloring / Chromatic Number (+10 more)

### Community 3 - "DSA Algorithms & Complexity"
Cohesion: 0.12
Nodes (17): Dijkstra's Algorithm, Master Theorem, Asymptotic Notation (O,Θ,Ω,o,ω), Bellman-Ford Algorithm, Binary Heap / Priority Queue, Dijkstra's Algorithm, Divide and Conquer, Data Structures and Algorithms Teaching Notes (+9 more)

### Community 4 - "Digital Computer Logic"
Cohesion: 0.14
Nodes (15): Amdahl's Law, Boolean Algebra Laws, Cache & Virtual Memory, Combination-Lock FSM Example, Combinational Logic, Computer Architecture, D Flip-Flop, Digital Computer Logic Teaching Notes (+7 more)

### Community 5 - "Number Theory & Cryptography"
Cohesion: 0.33
Nodes (11): Number Theory Module, Bézout's Theorem, Chinese Remainder Theorem, Diffie–Hellman Key Exchange, Rosen Ch4 Number Theory Notes, Euclidean Algorithm, Fermat's Little Theorem, Fast Modular Exponentiation (+3 more)

### Community 6 - "Relations & Order Theory"
Cohesion: 0.33
Nodes (9): Sets, Functions & Relations Module, Rosen Ch9 Relations Notes, Equivalence Relations, Hasse Diagrams, Lattices, Partial Orderings / Posets, Relational Databases (n-ary Relations), Topological Sorting (+1 more)

### Community 7 - "Graph Algorithms (DSA-Rosen crossover)"
Cohesion: 0.47
Nodes (6): Kruskal's Algorithm, Prim's Algorithm, Graph Algorithms (Adjacency, DFS/BFS), Minimum Spanning Tree (intro), Topological Sort (Kahn's Algorithm), Union-Find (Disjoint Set)

## Ambiguous Edges - Review These
- `leopard_modified.html (ASCII Art Page)` → `main.html (Numeric Data Table)`  [AMBIGUOUS]
  intro/leopard_modified.html · relation: conceptually_related_to

## Knowledge Gaps
- **31 isolated node(s):** `changeColorButton`, `colorText`, `localStorage Progress Keying (cedt-progress-<courseKey>)`, `Computer Programming Course Entry (2110104)`, `Introduction to CEDT Course Entry (2110222)` (+26 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `leopard_modified.html (ASCII Art Page)` and `main.html (Numeric Data Table)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `Discrete Structures Teaching Notes` connect `Counting & Combinatorics` to `Project Workflow & Site Architecture`, `Graphs & Trees Theory`, `Number Theory & Cryptography`, `Relations & Order Theory`?**
  _High betweenness centrality (0.486) - this node is a cross-community bridge._
- **Why does `Per-Course Subfolder Policy` connect `Project Workflow & Site Architecture` to `Counting & Combinatorics`, `DSA Algorithms & Complexity`, `Digital Computer Logic`?**
  _High betweenness centrality (0.373) - this node is a cross-community bridge._
- **Why does `Data Structures and Algorithms Teaching Notes` connect `DSA Algorithms & Complexity` to `Project Workflow & Site Architecture`, `Graphs & Trees Theory`, `Graph Algorithms (DSA-Rosen crossover)`?**
  _High betweenness centrality (0.315) - this node is a cross-community bridge._
- **What connects `changeColorButton`, `colorText`, `localStorage Progress Keying (cedt-progress-<courseKey>)` to the rest of the system?**
  _31 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `DSA Algorithms & Complexity` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._
- **Should `Digital Computer Logic` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._