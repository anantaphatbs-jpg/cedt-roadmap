# Graph Report - rosen-notes  (2026-08-30)

## Corpus Check
- Corpus is ~20,350 words - fits in a single context window. You may not need a graph.

## Summary
- 127 nodes · 133 edges · 15 communities (11 shown, 4 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.86)
- Token cost: 166,637 input · 0 output

## Community Hubs (Navigation)
- Graph Connectivity & Paths
- Modular Arithmetic & RSA
- Trees & Graph Traversal
- Order Theory & Posets
- Matrix/Digraph Representations
- Advanced Counting Identities
- Planar Graphs & Coloring
- Recurrence Relations
- Primes, GCD & Congruences
- Relational Database Operations
- Discrete Log & Key Exchange
- Classical Ciphers
- Division Rule
- Product Rule
- Sum Rule

## God Nodes (most connected - your core abstractions)
1. `Congruence / Modular Arithmetic` - 7 edges
2. `Recurrence Relations` - 7 edges
3. `Partial Ordering / Poset` - 7 edges
4. `Simple Graph / Multigraph / Pseudograph Taxonomy` - 6 edges
5. `Connectivity / Connected Components` - 6 edges
6. `Inclusion-Exclusion Principle` - 5 edges
7. `Adjacency Matrix` - 5 edges
8. `RSA Cryptosystem` - 4 edges
9. `Combinations / r-combinations` - 4 edges
10. `Binomial Theorem` - 4 edges

## Surprising Connections (you probably didn't know these)
- `Zero-One (Adjacency) Matrix of a Relation` --semantically_similar_to--> `Adjacency Matrix`  [INFERRED] [semantically similar]
  rosen_ch9_relations_notes.md → rosen_ch10_11_graphs_trees_notes.md
- `Digraph Representation of a Relation` --semantically_similar_to--> `Directed Graph (Digraph)`  [INFERRED] [semantically similar]
  rosen_ch9_relations_notes.md → rosen_ch10_11_graphs_trees_notes.md
- `Topological Sorting` --semantically_similar_to--> `Depth-First Search (DFS)`  [INFERRED] [semantically similar]
  rosen_ch9_relations_notes.md → rosen_ch10_11_graphs_trees_notes.md
- `Partial Ordering / Poset` --references--> `Divisibility`  [EXTRACTED]
  rosen_ch9_relations_notes.md → rosen_ch4_number_theory_notes.md
- `Equivalence Relations` --references--> `Congruence / Modular Arithmetic`  [INFERRED]
  rosen_ch9_relations_notes.md → rosen_ch4_number_theory_notes.md

## Hyperedges (group relationships)
- **RSA Correctness Mechanism (Fermat + CRT + Modular Exponentiation + Extended Euclid)** — rosen_ch4_number_theory_notes_fermats_little_theorem, rosen_ch4_number_theory_notes_chinese_remainder_theorem, rosen_ch4_number_theory_notes_modular_exponentiation, rosen_ch4_number_theory_notes_bezouts_theorem, rosen_ch4_number_theory_notes_rsa_cryptosystem [EXTRACTED 1.00]
- **SQL Relational Algebra Trio (Selection, Projection, Join map to WHERE/SELECT/FROM)** — rosen_ch9_relations_notes_selection_operator, rosen_ch9_relations_notes_projection_operator, rosen_ch9_relations_notes_join_operator, rosen_ch9_relations_notes_relational_database [EXTRACTED 1.00]
- **Minimum Spanning Tree Algorithms (Prim's and Kruskal's)** — rosen_ch10_11_graphs_trees_notes_spanning_trees, rosen_ch10_11_graphs_trees_notes_minimum_spanning_tree, rosen_ch10_11_graphs_trees_notes_prims_algorithm, rosen_ch10_11_graphs_trees_notes_kruskals_algorithm [EXTRACTED 1.00]

## Communities (15 total, 4 thin omitted)

### Community 0 - "Graph Connectivity & Paths"
Cohesion: 0.13
Nodes (17): Complete Graph Kn / Cycle / Wheel / n-cube, Connectivity / Connected Components, Cut Vertices / Cut Edges, Dijkstra's Algorithm, Dirac's Theorem, Euler Paths and Circuits, Hamilton Paths and Circuits, Ore's Theorem (+9 more)

### Community 1 - "Modular Arithmetic & RSA"
Cohesion: 0.12
Nodes (16): Base-b Expansion, Carmichael Numbers, Check Digits (UPC/ISBN), Congruence / Modular Arithmetic, Digital Signatures (RSA-based), Divisibility, Division Algorithm, Fermat's Little Theorem (+8 more)

### Community 2 - "Trees & Graph Traversal"
Cohesion: 0.15
Nodes (13): Binary Search Trees (BST), Breadth-First Search (BFS), Depth-First Search (DFS), Expression Trees / Prefix-Postfix Notation, Kruskal's Algorithm, m-ary Trees / Balanced Trees / Height, Minimum Spanning Tree (MST), Prim's Algorithm (+5 more)

### Community 3 - "Order Theory & Posets"
Cohesion: 0.17
Nodes (13): Euclidean Algorithm, Greatest Common Divisor (gcd), Least Common Multiple (lcm), Covering Relation, Maximal/Minimal/Greatest/Least Elements, Hasse Diagram, Lattice, Lexicographic Ordering (+5 more)

### Community 4 - "Matrix/Digraph Representations"
Cohesion: 0.20
Nodes (12): Adjacency Matrix, Directed Graph (Digraph), Graph Isomorphism, Handshaking Theorem, Incidence Matrix, Multigraph / Pseudograph, Counting Paths via Adjacency Matrix Powers, Simple Graph / Multigraph / Pseudograph Taxonomy (+4 more)

### Community 5 - "Advanced Counting Identities"
Cohesion: 0.18
Nodes (12): Binomial Theorem, Combinations with Repetition (Stars and Bars), Derangements, Generating Functions, Inclusion-Exclusion Principle, Multinomial Coefficient / Indistinguishable Objects, Counting Onto (Surjective) Functions, Pascal's Identity (+4 more)

### Community 6 - "Planar Graphs & Coloring"
Cohesion: 0.18
Nodes (11): Bipartite Graphs, Chromatic Number, Euler's Formula (Planar Graphs), Four Color Theorem, Graph Coloring, Hall's Marriage Theorem, Kuratowski's Theorem, Planar Graphs (+3 more)

### Community 7 - "Recurrence Relations"
Cohesion: 0.22
Nodes (10): Decision Trees / Sorting Lower Bound, Huffman Coding, Prefix Codes, Catalan Numbers, Characteristic Equation Method, Dynamic Programming, Fibonacci Recurrence, Master Theorem (Divide-and-Conquer Recurrences) (+2 more)

### Community 8 - "Primes, GCD & Congruences"
Cohesion: 0.22
Nodes (9): Bezout's Theorem / Extended Euclidean Algorithm, Chinese Remainder Theorem, Fundamental Theorem of Arithmetic, Infinitude of Primes (Euclid's proof), Inverse of a mod m, Solving Linear Congruences, Primes and Composites, Sieve of Eratosthenes (+1 more)

### Community 9 - "Relational Database Operations"
Cohesion: 0.33
Nodes (6): Join Operator, n-ary Relations, Primary / Composite Key, Projection Operator, Relational Database Model, Selection Operator (sigma)

### Community 10 - "Discrete Log & Key Exchange"
Cohesion: 0.67
Nodes (3): Diffie-Hellman Key Exchange, Discrete Logarithm Problem, Primitive Roots

## Knowledge Gaps
- **45 isolated node(s):** `Arithmetic mod m (Z_m ring)`, `Base-b Expansion`, `Infinitude of Primes (Euclid's proof)`, `Carmichael Numbers`, `Primitive Roots` (+40 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Trees (Definition and Characterization)` connect `Trees & Graph Traversal` to `Graph Connectivity & Paths`?**
  _High betweenness centrality (0.301) - this node is a cross-community bridge._
- **Why does `Partial Ordering / Poset` connect `Order Theory & Posets` to `Modular Arithmetic & RSA`, `Trees & Graph Traversal`?**
  _High betweenness centrality (0.291) - this node is a cross-community bridge._
- **What connects `Arithmetic mod m (Z_m ring)`, `Base-b Expansion`, `Infinitude of Primes (Euclid's proof)` to the rest of the system?**
  _45 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Graph Connectivity & Paths` be split into smaller, more focused modules?**
  _Cohesion score 0.1323529411764706 - nodes in this community are weakly interconnected._
- **Should `Modular Arithmetic & RSA` be split into smaller, more focused modules?**
  _Cohesion score 0.125 - nodes in this community are weakly interconnected._