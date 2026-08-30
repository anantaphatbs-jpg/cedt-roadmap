# Chapter 9 — Relations (Rosen, 7th ed.) — Study Notes

Sections 9.1, 9.4, and most of 9.5 are kept **brief/reference-only** since already covered in class. Sections 9.2, 9.3, and 9.6 are the genuine gaps and are covered in full depth.

---

## 9.1 Relations and Their Properties — *quick reference*

- A **relation from A to B** is a subset of A×B. A **relation on A** is a subset of A×A.
- Number of relations on an n-element set: 2^(n²).
- **Reflexive**: ∀a∈A, (a,a)∈R. **Symmetric**: (a,b)∈R → (b,a)∈R. **Antisymmetric**: (a,b)∈R ∧ (b,a)∈R → a=b. **Transitive**: (a,b)∈R ∧ (b,c)∈R → (a,c)∈R.
  - Symmetric and antisymmetric are *not* opposites — a relation can be both (only diagonal pairs) or neither.
- Number of reflexive relations on an n-set: 2^(n(n−1)) (diagonal forced in, off-diagonal free).
- **Combining relations**: ordinary set ops (∪, ∩, −, ⊕) since relations are sets of pairs.
- **Composition**: S∘R = {(a,c) | ∃b: (a,b)∈R ∧ (b,c)∈S}. Note the right-to-left naming convention (same as function composition).
- **Powers**: R¹=R, Rⁿ⁺¹ = Rⁿ∘R.
- **Theorem 1**: R is transitive ⟺ Rⁿ ⊆ R for all n=1,2,3,…
- (Also worth remembering from the exercises: **inverse** R⁻¹={(b,a)|(a,b)∈R}; **complement** R̄ = (A×B)−R; R symmetric ⟺ R=R⁻¹; R antisymmetric ⟺ R∩R⁻¹ ⊆ diagonal Δ.)

---

## 9.2 n-ary Relations and Their Applications

### Definitions

- **n-ary relation** on sets A₁,A₂,…,Aₙ: a subset of A₁×A₂×⋯×Aₙ. The Aᵢ are the **domains**, and n is the **degree** of the relation.
  - *Worked example (paraphrased):* the relation of triples (a,b,c) of naturals with a<b<c is 3-ary (degree 3); (1,2,3) belongs to it but (2,4,3) doesn't since 4 is not < 3.

### Relational databases

- A **database** is a collection of **records** (= n-tuples), each made of **fields** (= entries of the tuple). Representing a database as an n-ary relation is the **relational data model**. These relations are usually drawn as **tables**: each row is a tuple/record, each column is an **attribute**.
- **Primary key**: a domain (attribute) whose value alone determines the whole tuple — i.e., no two tuples in the relation agree on that domain. (Analogous to a database "unique, non-null" column.)
  - *Worked example (paraphrased):* in a student table (Name, ID, Major, GPA), if every ID is distinct, ID is a primary key; Major is not (several students can share a major).
  - Because tables change over time, a key should be chosen so it stays a key under any future insertion — not just for the current snapshot.
  - **Extension** of a relation = its current set of tuples (changes over time). **Intension** = the fixed schema/structure (name + attributes) — you need to reason about the intension to be sure a chosen key will hold up for all future extensions.
- **Composite key**: when no single domain is a primary key, a **Cartesian product of several domains** together may uniquely determine each tuple. (e.g., (Major, GPA) together might have no duplicate combination even though neither alone is unique.)

### Operations on n-ary relations (the algebra behind SQL)

1. **Selection operator** σ_C(R) (book writes it "sC"): keeps only the tuples of R that satisfy condition C. (Filters *rows*.)
   - *Example (paraphrased):* from a student table, σ(Major="CS") pulls out just the CS majors; conditions can be conjunctions, e.g. σ(Major="CS" ∧ GPA>3.5).
2. **Projection** P_{i1,i2,…,im}(R), with i1<i2<⋯<im ≤ n: maps each n-tuple to the m-tuple keeping only components i1,…,im — i.e. it **deletes columns**.
   - Can produce **fewer rows** than the original if two tuples become identical after dropping the deleted columns (duplicates are collapsed away).
   - *Example (paraphrased):* projecting a (Student, Major, Course) enrollment table down to just (Student, Major) may merge several enrollment rows for the same student into one row.
3. **Join** J_p(R,S): combines a relation R of degree m and S of degree n on their last p / first p matching components respectively, producing a relation of degree m+n−p. Concretely: take every tuple of R and every tuple of S whose "shared" p fields agree, and glue them into one longer tuple (shared fields counted once).
   - *Example (paraphrased):* a (Professor, Department) table joined on Department with a (Department, Course, Room, Time) table produces (Professor, Department, Course, Room, Time) rows — i.e. it's how you combine two tables that share a foreign key.

### Connection to SQL

- SQL's `SELECT` clause is actually doing a **projection** (which attributes to keep in the output) — not a selection! `WHERE` is doing the actual **selection** (row filter). `FROM` (with multiple tables) performs a **join**.
  - This is flagged in the book itself as confusingly backwards naming: SQL's `SELECT` ≠ math's "selection operator."
  - *Worked example (paraphrased):* `SELECT Departure_time FROM Flights WHERE Destination='Detroit'` = project onto Departure_time, of the selection of Flights rows where Destination=Detroit. A query pulling from two tables in `FROM` with a shared column condition realizes a join.

---

## 9.3 Representing Relations

Restricting to **binary** relations from here through the rest of the chapter.

### Zero–one (adjacency) matrices

- If R is a relation from A={a₁,…,aₘ} to B={b₁,…,bₙ} (with a fixed ordering of each set), the **matrix representation** M_R = [m_ij] is the m×n 0/1 matrix with
  - m_ij = 1 if (aᵢ,bⱼ)∈R, else 0.
  - *Worked example (paraphrased):* for A={1,2,3}, B={1,2}, R={(a,b): a>b}, R={(2,1),(3,1),(3,2)}, giving M_R = rows [0 0; 1 0; 1 1] (row i, col j = 1 iff aᵢ>bⱼ).
- For a relation **on a set** (A=B, same ordering used both ways), M_R is square, and properties become simple matrix patterns:
  - **Reflexive** ⟺ every diagonal entry m_ii = 1 (off-diagonal entries free).
  - **Symmetric** ⟺ M_R = M_R^T (matrix equals its transpose).
  - **Antisymmetric** ⟺ for every i≠j, not both m_ij=1 and m_ji=1 (i.e., off-diagonal 1's never come in a mirrored pair).
  - *Worked example (paraphrased):* a 3×3 matrix with all-1 diagonal and M_R=M_R^T is reflexive+symmetric but (since it also has a symmetric off-diagonal 1-pair) not antisymmetric.
- **Boolean matrix operations** give the matrices for combined relations (∨ = boolean OR/join, ∧ = boolean AND/meet, entrywise):
  - M_{R1∪R2} = M_{R1} ∨ M_{R2}
  - M_{R1∩R2} = M_{R1} ∧ M_{R2}
- **Composition via Boolean product** ⊙: if R:A→B (m×n matrix M_R) and S:B→C (n×p matrix M_S), then
  - **M_{S∘R} = M_R ⊙ M_S**, where the Boolean/matrix product replaces ordinary +,× with ∨,∧: entry (i,j) = OR over k of (rik AND skj).
  - *Worked example (paraphrased):* multiplying a 3×3 M_R by a 3×2 M_S with Boolean rules (1∧1=1, anything ORed with a 1 is 1) gives the 3×2 matrix representing S∘R directly — matches computing S∘R pair by pair.
- **Powers**: M_{Rⁿ} = M_R^{[n]} (the n-th Boolean power of M_R, i.e. M_R⊙M_R⊙⋯⊙M_R, n times) — mirrors Rⁿ = R∘R∘⋯∘R.

### Directed graphs (digraphs)

- A **digraph** = (V,E): V a set of vertices/nodes, E a set of ordered pairs (edges/arcs). For edge (a,b), a is the **initial vertex**, b the **terminal vertex**. An edge (a,a) is a **loop**.
- Every relation R on a set A corresponds *exactly* to a digraph: vertices = A, edges = the pairs in R. This is a bijection between relations-on-A and digraphs-on-vertex-set-A.
- **Reading off properties visually**:
  - **Reflexive** ⟺ a loop at every vertex.
  - **Symmetric** ⟺ every edge between two distinct vertices comes paired with its reverse edge.
  - **Antisymmetric** ⟺ no pair of distinct vertices has edges running both ways between them.
  - **Transitive** ⟺ whenever there's an edge x→y and y→z, there's also a direct edge x→z (every length-2 path is "shortcut" by a direct edge).
  - *Worked example (paraphrased):* a digraph with a loop at every node, an edge a→b with no return edge, but a mutual edge pair between b and c, is reflexive, neither symmetric nor antisymmetric (mixed), and not transitive if some a→b→c path lacks the direct a→c edge.
- A **symmetric** relation's digraph can be drawn as an ordinary **undirected graph** (edges without direction), since every directed edge is automatically double-headed.

---

## 9.4 Closures of Relations — *quick reference*

- The **closure of R with respect to property P** is the smallest relation S ⊇ R that has property P (S is a subset of every relation with property P that contains R). It might not exist for arbitrary P, but always does for reflexive/symmetric/transitive.
- **Reflexive closure** = R ∪ Δ, where Δ={(a,a)|a∈A} is the diagonal relation. (Just add missing (a,a) pairs.)
- **Symmetric closure** = R ∪ R⁻¹. (Add the missing reverse pairs.)
- **Transitive closure** is harder — can't just do one pass of adding (a,c) whenever (a,b),(b,c)∈R, because that new relation might itself not be transitive; you must repeat till stable.
- **Path** of length n in a digraph/relation: a sequence x₀,x₁,…,xₙ with each (xᵢ,xᵢ₊₁) an edge/in R. A **circuit/cycle** is a path of length ≥1 starting and ending at the same vertex.
- **Theorem 1**: There is a path of length n from a to b in R ⟺ (a,b) ∈ Rⁿ.
- **Connectivity relation** R\* = {(a,b) : there's a path of length ≥1 from a to b} = ⋃ₙ₌₁^∞ Rⁿ. **The transitive closure of R equals R\*.**
- **Warshall's Algorithm**: computes M_{R*} in O(n³) bit operations (vs. the naive O(n⁴) from computing R,R²,…,Rⁿ⁻¹ and unioning) by iteratively allowing each vertex k=1..n in turn as an allowed "interior" waypoint of a path — same idea as Floyd–Warshall for shortest paths, but boolean reachability instead of weights.

---

## 9.5 Equivalence Relations — *quick reference*

- **Equivalence relation**: reflexive + symmetric + transitive.
- Two elements a,b are **equivalent** (written a~b) if (a,b)∈R.
- **Equivalence class** [a]_R = {b∈A | a~b} — all elements related to a. Any element of a class is a **representative** of it.
- Key facts (Theorem-level, already drilled): for an equivalence relation R on A,
  - a~b ⟺ [a]=[b] ⟺ [a]∩[b]≠∅.
  - The equivalence classes **partition** A (they're nonempty, pairwise disjoint, and cover A).
- **Theorem 2 (relation ↔ partition correspondence)**: given a partition {Aᵢ} of A, the relation "x~y iff x and y are in the same block Aᵢ" is an equivalence relation whose equivalence classes are exactly the Aᵢ. This is the two-way bridge between equivalence relations and partitions used constantly for counting/construction problems.
- (Not covered here in depth per instructions — see slide deck for congruence-mod-m worked examples, string-equivalence examples, etc.)

---

## 9.6 Partial Orderings

### Basic definitions

- **DEFINITION 1 — Partial ordering / partial order**: a relation R on S that is reflexive, antisymmetric, and transitive. The pair (S,R) is called a **poset** (partially ordered set).
  - *Worked example (paraphrased):* "≥" on the integers is a poset: a≥a (reflexive); a≥b∧b≥a→a=b (antisymmetric); a≥b∧b≥c→a≥c (transitive). Similarly the divisibility relation "|" on positive integers is a poset, and so is "⊆" on the power set of any set S.
  - Counter-example: "x is older than y" on people is antisymmetric and transitive but **not reflexive** (nobody is older than themselves) — so it fails to be a partial order.
- **Generic notation**: write a⪯b for (a,b)∈R in an arbitrary poset (mnemonic: looks like ≤). Write a≺b to mean a⪯b **and** a≠b ("a is less than b" / "b is greater than a").
- **DEFINITION 2 — Comparable / incomparable**: a,b∈S are **comparable** if a⪯b or b⪯a; otherwise **incomparable**. Unlike total orders, a poset can have incomparable pairs — that's the "partial" in partial order.
  - *Worked example (paraphrased):* in (ℤ⁺, |), 3 and 9 are comparable (3|9), but 5 and 7 are incomparable (neither divides the other).
- **DEFINITION 3 — Total/linear order**: if *every* pair in S is comparable, (S,⪯) is **totally ordered** (or **linearly ordered**), and S is also called a **chain**.
  - (ℤ,≤) is totally ordered. (ℤ⁺,|) is NOT (5,7 incomparable, as above).
- **DEFINITION 4 — Well-ordered set**: (S,⪯) is well-ordered if it's a poset, ⪯ is a total order, AND every nonempty subset of S has a **least element**.
  - *Worked example (paraphrased):* ℤ⁺×ℤ⁺ under lexicographic order (compare first coordinates; if tied, compare second) is well-ordered. Plain ℤ under ≤ is **not** well-ordered — the subset of negative integers has no least element even though ℤ itself is totally ordered.
- **Theorem 1 — Principle of well-ordered induction**: for a well-ordered set S, if [for every y∈S: (P(x) true for all x≺y) ⟹ P(y)], then P(x) holds for all x∈S.
  - No separate "base case" is needed: for the very smallest element x₀, the hypothesis "P(x) holds for all x≺x₀" is vacuously true (nothing is smaller), so the inductive step alone forces P(x₀).
  - Proof idea: if some element failed P, look at the set of failures; it has a least element a (well-ordering); everything below a satisfies P by minimality of a; but then the inductive step forces P(a) too — contradiction.

### Lexicographic ordering

- On a product of two posets (A₁,⪯₁),(A₂,⪯₂): (a₁,a₂) ≺ (b₁,b₂) iff **a₁≺₁b₁**, OR (**a₁=b₁ AND a₂≺₂b₂**) — compare first coordinate first, break ties with the second. (Add equality back in to get the full ⪯.) This is exactly how dictionary order generalizes.
  - *Worked example (paraphrased):* using ordinary ≤ on ℤ: (3,5)≺(4,8) since 3<4; (3,8)≺(4,5) since 3<4 (second coordinates irrelevant since firsts differ); (4,9)≺(4,11) since first coords tie and 9<11.
- Generalizes to n-tuples: compare coordinate by coordinate, going by the **first position where the tuples differ**.
  - *Worked example (paraphrased):* (1,2,3,5) ≺ (1,2,4,3) because the first two entries match, and at the third position 3<4 already decides it (the 4th entries don't even need to be compared).
- Generalizes further to **strings of unequal length** over an ordered alphabet: truncate the longer string to the shorter one's length t, compare the first t symbols lexicographically as a t-tuple; if those tie completely, the **shorter string is considered smaller**.
  - *Worked example (paraphrased):* "discreet" ≺ "discrete" (differ at position 7: 'e' < 't'); "discreet" ≺ "discreetness" (all of "discreet" matches, but the second string continues, so it's the larger/longer one) — exactly ordinary dictionary order.

### Hasse diagrams

- Motivation: a poset's full digraph is redundant — reflexivity forces a loop at every vertex, and transitivity forces many "shortcut" edges. Strip both away and you keep only the essential structure.
- **Construction procedure**:
  1. Start from the digraph of (S,⪯).
  2. Remove all loops (reflexivity implies they're there).
  3. Remove every edge (x,y) that's implied by transitivity — i.e. drop (x,y) whenever some z exists with x≺z≺y (there's already an indirect path).
  4. Redraw so every remaining edge points "upward" on the page, then drop the arrowheads (direction is implicit from vertical position).
- **DEFINITION (covering relation)**: y **covers** x if x≺y and there is no z with x≺z≺y (i.e., y is an immediate successor of x, nothing in between). The Hasse diagram's edges are exactly the covering-relation pairs, drawn upward. You can always **recover the full poset** from its Hasse diagram by taking the reflexive-transitive closure of the covering relation.
  - *Worked example (paraphrased):* for divisibility on {1,2,3,4,6,8,12}, the Hasse diagram omits e.g. the edge 1→4 (since 1≺2≺4 already implies it) and 2→12 (since 2≺4≺12 or 2≺6≺12), keeping only immediate "cover" jumps like 1→2, 2→4, 2→6, 4→8, 4→12, 6→12, 8's and 12's position above those.
  - *Worked example (paraphrased):* for (𝒫({a,b,c}),⊆), the Hasse diagram has ∅ at the bottom, the three singletons above it, the three 2-element subsets above those, and {a,b,c} at top — each level connected only to the level directly above/below it (skipping ∅→{a,b} etc., since that's implied by ∅→{a}→{a,b}).

### Extremal elements

- **Maximal element**: a is maximal if no b∈S has a≺b (nothing above it — but there can be several incomparable maximal elements!).
- **Minimal element**: a is minimal if no b∈S has b≺a (nothing below it — again, possibly several).
  - *Worked example (paraphrased):* in ({2,4,5,10,12,20,25}, |), the maximal elements are 12, 20, 25 (none divides another among these, and nothing else in the set is a multiple of them); the minimal elements are 2 and 5.
- **Greatest element**: a single element a with b⪯a for *all* b∈S (unique when it exists — stronger than "maximal": it must beat literally everyone, not just have nothing directly above it).
- **Least element**: a single element a with a⪯b for *all* b∈S (unique when it exists).
  - *Worked example (paraphrased):* (𝒫(S),⊆) has least element ∅ and greatest element S itself. (ℤ⁺,|) has least element 1 but **no greatest element** (nothing is divisible by every positive integer).
  - A poset can have multiple maximal elements yet no greatest element (maximal ≠ greatest in general — greatest implies unique maximal, but not conversely).

### Bounds

- **Upper bound** of a subset A⊆S: u∈S with a⪯u for every a∈A. **Lower bound**: l∈S with l⪯a for every a∈A. (Bounds need not be *in* A itself, and need not be unique.)
  - *Worked example (paraphrased):* in a given Hasse diagram, the subset {a,b,c} (all near the bottom) might have several nodes above all three as upper bounds, but only a single node below all three as its (unique) lower bound.
- **Least upper bound**, lub(A) (a.k.a. **supremum**): an upper bound that is ⪯ every other upper bound. **Greatest lower bound**, glb(A) (a.k.a. **infimum**): a lower bound that is ⪰ every other lower bound. Both are unique when they exist.
  - *Worked example (paraphrased):* in (ℤ⁺,|), for the set {3,9,12}: lower bounds are exactly {1,3} (divisors common to all three), so glb=3 (the largest of those); upper bounds are exactly the multiples of lcm(3,9,12)=36, so lub=36. **glb and lub in (ℤ⁺,|) are literally gcd and lcm.**

### Lattices

- **DEFINITION — Lattice**: a poset in which *every pair* of elements has both a least upper bound and a greatest lower bound.
  - *Worked example (paraphrased):* a Hasse diagram where two elements b,c both sit below three mutually-incomparable elements d,e,f (and nothing sits below all three of d,e,f uniquely) is **not** a lattice — b,c have upper bounds but no *least* one, since d,e,f don't compare to each other.
- **Key lattice examples**:
  - (ℤ⁺,|) is a lattice: lub(a,b)=lcm(a,b), glb(a,b)=gcd(a,b).
  - (𝒫(S),⊆) is a lattice: lub(A,B)=A∪B, glb(A,B)=A∩B.
  - ({1,2,3,4,5},|) is **not** a lattice (2 and 3 share no common multiple within the set, so no lub exists inside it), but ({1,2,4,8,16},|) **is** a lattice (a total order/chain — lub is just the larger element, glb the smaller).
  - Application: multilevel security "lattice model of information flow" — security classes are pairs (authority level, category-set), ordered by (A1,C1)⪯(A2,C2) iff A1≤A2 and C1⊆C2; information may flow from a lower class to a higher (in this order) class. This ordering forms a lattice.

### Topological sorting

- **Motivation**: a partial order only tells you some tasks must precede others; scheduling needs a single linear sequence consistent with all those constraints.
- **DEFINITION**: a total ordering ⪯t is **compatible** with partial ordering R if a⪯t b whenever aRb. Building such a compatible total order from a partial order is **topological sorting** (called "linearization" in pure math).
- **Lemma 1**: every finite nonempty poset has at least one minimal element.
  - Proof idea: start anywhere; if not minimal, step down to something smaller; since the poset is finite this descent can't go forever, so it must terminate at a minimal element.
- **Algorithm 1 (Topological Sort)**: repeatedly pick *any* minimal element of what's left, output it, remove it from the poset, and repeat until nothing remains.
  ```
  procedure topological_sort(S, ⪯: finite poset)
      k := 1
      while S ≠ ∅:
          a_k := a minimal element of S      # exists by Lemma 1
          S := S − {a_k}
          k := k + 1
      return a_1, a_2, ..., a_n              # a compatible total order
  ```
  - Why it's correct: if b≺c in the original order, c can't be chosen before b is removed (otherwise c would incorrectly be "minimal" while something below it, b, still remains) — so the output always lists causes before effects.
  - *Worked example (paraphrased):* for ({1,2,4,5,12,20}, |): only minimal element at start is 1 → remove it; among {2,4,5,12,20} both 2 and 5 are minimal, arbitrarily pick 5 → remove; then 2 is the only minimal one left → remove; then 4 is forced next; then between 12 and 20 (both minimal, incomparable) pick either, say 20, then 12 last. One valid output: 1,5,2,4,20,12 (other valid orders exist wherever there was a tie).
  - *Application (paraphrased):* scheduling seven project tasks under a "must finish X before starting Y" partial order — running the same removal process on the Hasse diagram of tasks produces one valid execution order, e.g. A,C,B,E,F,D,G for a particular task-dependency diagram.

---

## Summary cross-reference table

| Concept | Section | One-line takeaway |
|---|---|---|
| n-ary relation, degree, domains | 9.2 | subset of A₁×⋯×Aₙ |
| primary / composite key | 9.2 | attribute(s) that uniquely determine a tuple |
| selection σ_C, projection P, join J_p | 9.2 | row-filter, column-drop, table-merge — the SQL trio (WHERE, SELECT, FROM) |
| 0-1 matrix M_R | 9.3 | reflexive=diagonal 1's, symmetric=M=Mᵀ, antisymmetric=no mirrored off-diag 1's |
| Boolean matrix ops ∨,∧,⊙ | 9.3 | union/intersection/composition of relations as matrix ops |
| digraph representation | 9.3 | vertices=set, edges=pairs; loops↔reflexive, mirrored edges↔symmetric |
| poset, ⪯, comparable | 9.6 | reflexive+antisymmetric+transitive; not all pairs need compare |
| total/linear order, chain | 9.6 | every pair comparable |
| well-ordered set | 9.6 | total order + every nonempty subset has a least element |
| lexicographic order | 9.6 | dictionary-style tuple/string comparison |
| Hasse diagram, covering relation | 9.6 | strip loops + transitive-implied edges, draw upward |
| maximal/minimal vs greatest/least | 9.6 | maximal=nothing above it locally; greatest=beats everyone (unique) |
| upper/lower bound, lub/glb | 9.6 | bounds on a subset; lub/glb are the tightest such bounds |
| lattice | 9.6 | poset where every pair has both a lub and a glb |
| topological sort | 9.6 | linear order compatible with a partial order; repeatedly strip a minimal element |
