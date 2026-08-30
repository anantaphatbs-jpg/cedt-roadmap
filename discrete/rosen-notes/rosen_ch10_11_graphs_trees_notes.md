# Discrete Structures Study Notes — Graphs & Trees
### Rosen, *Discrete Mathematics and Its Applications*, 7th ed., Chapters 10–11 (book pp. 641–803)

---

## Chapter 10: Graphs

### 10.1 Graphs and Graph Models

**Core definitions**

- **Simple graph** `G = (V, E)`: `V` a nonempty set of vertices, `E` a set of unordered pairs of *distinct* vertices (edges). No loops, no multiple edges.
- **Multigraph**: undirected, multiple edges between the same pair allowed, no loops. When `m` edges join the same pair, that pair is an edge of **multiplicity m**.
- **Pseudograph**: undirected, loops allowed (an edge from a vertex to itself), plus multiple edges allowed.
- **Directed graph (digraph)** `(V, E)`: edges are *ordered* pairs `(u, v)`, drawn as an arrow from `u` (start) to `v` (end). Loops and repeated directed edges may occur unless "simple."
- **Simple directed graph**: no loops, no multiple directed edges (at most one arc for each ordered pair).
- **Directed multigraph**: directed edges may repeat (edge of multiplicity `m`).
- **Mixed graph**: contains both directed and undirected edges (e.g., a road network with one-way and two-way streets).

Three questions that classify any graph: (1) directed or undirected edges (or both)? (2) multiple edges allowed? (3) loops allowed?

**Graph models (representative applications, each defines what vertices/edges mean and whether the graph is simple/multi/directed):**
- **Social networks**: acquaintanceship/friendship graphs (undirected, simple), influence graphs (directed, simple — edge a→b means a can influence b), collaboration graphs (undirected, simple, e.g. the "Hollywood graph" linking actors who costarred).
- **Communication networks**: call graphs (directed multigraph — vertex = phone number, edge = a call, direction and multiplicity both matter).
- **Information networks**: the Web graph (directed — page a → page b if a links to b), citation graphs (directed, simple — document cites document).
- **Software design**: module dependency graphs (directed — edge from module to the module that depends on it) and precedence graphs (directed — edge from statement to a later statement that depends on it; used to find which statements can run concurrently).
- **Transportation networks**: airline route graphs (directed multigraph, multiple flights/day), road networks (mixed graph if some streets are one-way).
- **Biological networks**: niche overlap graphs (undirected, simple — edge if two species compete for resources), protein interaction graphs (undirected — edge if two proteins bind).
- **Tournaments**: round-robin tournament graphs (directed, simple — edge a→b if a beat b, no loops/multi-edges since each pair meets once); single-elimination tournament graphs (directed — vertex = a game, edge to the next game the winner advances to).

*Worked-example flavor*: given a description like "3 calls made A→B, 2 calls B→A," you build a directed multigraph with the phone numbers as vertices and one directed edge per call — multiplicity of the edge (A,B) is 3, of (B,A) is 2.

---

### 10.2 Graph Terminology and Special Types of Graphs

**Adjacency / degree**
- `u`, `v` are **adjacent (neighbors)** if joined by an edge `e`; `e` is **incident with** `u` and `v`.
- **Neighborhood** `N(v)`: set of all neighbors of `v`. For a vertex-set `A`, `N(A) = ⋃_{v∈A} N(v)`.
- **Degree** `deg(v)`: number of edges incident to `v`; a loop counts **twice**.
- **Isolated vertex**: `deg(v) = 0`. **Pendant vertex**: `deg(v) = 1`.

**Handshaking Theorem (Thm 1)**: for undirected `G=(V,E)` with `m` edges,
```
2m = Σ_{v∈V} deg(v)
```
(holds even with loops/multi-edges). Consequence: the degree sum is always even.

**Theorem 2**: every undirected graph has an *even* number of odd-degree vertices. *Proof idea*: split `V` into even-degree set `V₁` and odd-degree set `V₂`; `2m = Σ_{V₁} deg + Σ_{V₂} deg`; the `V₁` sum is even, and the total is even, so the `V₂` sum must be even — a sum of odd numbers is even only if there's an even count of them.

*Worked example*: a graph where every one of 10 vertices has degree 6 → `2m = 60 → m = 30` edges.

**Directed-graph degree terminology**
- `(u,v)` is an edge: `u` is *adjacent to* `v`, `v` is *adjacent from* `u`; `u` = initial vertex, `v` = terminal vertex (loop: same vertex is both).
- **In-degree** `deg⁻(v)`: # edges ending at `v`. **Out-degree** `deg⁺(v)`: # edges starting at `v`. A loop adds 1 to both.
- **Theorem 3**: `Σ deg⁻(v) = Σ deg⁺(v) = |E|`.
- **Underlying undirected graph**: drop all directions; same vertex/edge count.

**Named families of simple graphs**
- **Complete graph `Kₙ`**: every pair of the `n` vertices joined by exactly one edge. `Kₙ` has `n(n−1)/2` edges (Ch. 6/counting connection). A simple graph missing at least one such edge is **noncomplete**.
- **Cycle `Cₙ`, n≥3**: vertices `v₁,…,vₙ` in a ring, edges `{v₁v₂},{v₂v₃},…,{vₙv₁}`.
- **Wheel `Wₙ`**: `Cₙ` plus one hub vertex joined to every rim vertex.
- **n-cube `Qₙ`**: `2ⁿ` vertices = length-`n` bit strings; edge iff strings differ in exactly one bit. Recursive build: `Q_{n+1}` = two copies of `Qₙ` (prefixed with 0 and with 1) with edges joining corresponding vertices whose prefixes differ.

**Bipartite graphs**
- **Def**: simple graph `G` is **bipartite** if `V` splits into disjoint `V₁, V₂` with every edge joining a vertex of `V₁` to one of `V₂` (**bipartition** `(V₁,V₂)`).
- **Theorem 4 (2-coloring criterion)**: `G` is bipartite ⇔ its vertices can be 2-colored so no edge joins same-colored vertices. *Proof*: forward direction — color `V₁` one color, `V�2` the other. Reverse — the two color classes are exactly a valid bipartition.
- *Worked example*: `C₆` is bipartite (alternate around the ring, odd-indexed vs even-indexed vertices); `K₃` is **not** (any 2 of its 3 mutually-adjacent vertices would need different colors, but with only 2 colors and 3 mutually adjacent vertices, some pair repeats a color — pigeonhole). General fact (stated, proof deferred to 10.4): a graph is bipartite iff it has no circuit of odd length.
- **Complete bipartite graph `K_{m,n}`**: bipartition of sizes `m` and `n`, every cross-pair joined (so `m·n` edges).

**Matchings**
- **Matching** `M ⊆ E` in simple `G`: no two edges of `M` share an endpoint. A vertex touched by an `M`-edge is **matched**, else **unmatched**.
- **Maximum matching**: largest possible `|M|`.
- **Complete matching from `V₁` to `V₂`** (bipartite `G`, bipartition `(V₁,V₂)`): every vertex of `V₁` is matched (`|M| = |V₁|`).
- *Worked example*: employees↔jobs bipartite graph (edge = "trained for"); assigning every job to a distinct qualified employee = finding a complete matching from jobs to employees. One instance succeeds (e.g., 4 employees each uniquely coverable); another fails because too few employees are qualified across a needed subset of jobs.

**Theorem 5 — Hall's Marriage Theorem**: bipartite `G=(V,E)`, bipartition `(V₁,V₂)`, has a complete matching from `V₁` to `V₂` **iff** `|N(A)| ≥ |A|` for every subset `A ⊆ V₁`. (Necessity is immediate — each vertex of `A` needs a distinct partner in `N(A)`. Sufficiency is proved by strong induction on `|V₁|`, case-splitting on whether every proper subset has *strictly* more neighbors than its size, or some subset achieves equality and can be peeled off and recursed on separately.) Named for Philip Hall (1935); the "marriage" framing models pairing `m` men to `n` women by mutual acceptability lists.

**Building new graphs from old**
- **Subgraph** `H=(W,F)` of `G=(V,E)`: `W⊆V`, `F⊆E` (edges' endpoints still in `W`). **Proper subgraph**: `H≠G`.
- **Induced subgraph** on `W⊆V`: keep *all* edges of `G` whose both endpoints lie in `W`.
- `G − e` = remove edge `e` (same vertex set). `G + e` = add edge `e` between two existing, previously nonadjacent vertices.
- **Edge contraction** of edge `{u,v}`: delete `u,v`, merge into one new vertex `w`, and reroute every edge that touched `u` or `v` to touch `w` instead (not a subgraph — a different graph).
- `G − v`: delete vertex `v` and every edge touching it.
- **Union** `G₁ ∪ G₂ = (V₁∪V₂, E₁∪E₂)`.

**Applications**: LAN topologies mapped to special graphs — star network ↔ `K_{1,n}`, ring network ↔ `Cₙ`, hybrid (redundant) network ↔ `Wₙ`. Parallel-processor interconnects: full interconnect ↔ `Kₙ` (expensive: `C(n,2)` links), linear array (chain, ≤2 links/processor, may need many "hops"), mesh/2-D array (grid, `O(√n)` hops), hypercube network ↔ `Qₘ` for `n = 2ᵐ` processors (balances link count vs. hop count).

---

### 10.3 Representing Graphs and Graph Isomorphism

**List-based representations**
- **Edge list**: literally list all the edges (fine only for simple graphs).
- **Adjacency list**: for each vertex, list its neighbors (undirected) or the terminal vertices of edges starting there (directed).

**Adjacency matrix**
- For simple graph `G` with vertices ordered `v₁,…,vₙ`: `n×n` zero-one matrix `A=[aᵢⱼ]`, `aᵢⱼ=1` iff `{vᵢ,vⱼ}` is an edge, else 0.
- Depends on vertex ordering — up to `n!` different matrices represent the same graph.
- **Symmetric** for undirected simple graphs (`aᵢⱼ=aⱼᵢ`); diagonal is all 0 (no loops in a simple graph).
- Loops → nonzero diagonal entry. Multiple edges / pseudographs → entries can exceed 1, equal to the edge multiplicity between that pair (matrix no longer 0-1, but still symmetric for undirected graphs).
- Directed graph: `aᵢⱼ=1` iff `(vᵢ,vⱼ)` is an edge — **need not be symmetric**. Directed multigraph: `aᵢⱼ` = number of edges from `vᵢ` to `vⱼ`.
- **Trade-off**: sparse graphs (few edges, e.g. degree bounded by constant `c ≪ n`) favor adjacency lists (`O(cn)` total storage vs. `O(n²)` for the matrix); dense graphs (many edges) favor the matrix, since edge-lookup is `O(1)` (check one entry) vs. `O(|V|)` for scanning an adjacency list.

**Incidence matrix**
- Undirected `G` with vertices `v₁,…,vₙ` and edges `e₁,…,eₘ`: `n×m` matrix `M=[mᵢⱼ]`, `mᵢⱼ=1` iff `eⱼ` is incident with `vᵢ`, else 0.
- Multiple edges show up as **duplicate columns** (same pair of 1-entries repeated); a loop shows up as a column with **exactly one** 1-entry.

**Graph isomorphism**
- **Definition**: simple graphs `G₁=(V₁,E₁)`, `G₂=(V₂,E₂)` are **isomorphic** if there's a bijection `f: V₁→V₂` such that `a,b` adjacent in `G₁` ⟺ `f(a),f(b)` adjacent in `G₂`. Such `f` is an **isomorphism**. Isomorphism of simple graphs is an equivalence relation.
- **Graph invariant**: any property preserved by isomorphism — e.g. number of vertices, number of edges, the multiset of vertex degrees, and (more strongly) whether the subgraph induced by same-degree vertices matches up. If two graphs disagree on any invariant, they are **not** isomorphic. Matching invariants does **not** prove isomorphism — you still need an explicit bijection (or a mismatch to rule it out); no known invariant set is sufficient in general.
- **Practical test via adjacency matrices**: propose a candidate bijection `f` (guided by matching degrees and adjacency patterns), relabel `H`'s adjacency matrix rows/columns by the images under `f`, and check it equals `G`'s adjacency matrix exactly — if it matches, `f` is confirmed an isomorphism; if not, that particular `f` fails (but doesn't rule out some other `f`).
- *Worked example* (paraphrased): two 8-vertex, 10-edge graphs both have four degree-2 and four degree-3 vertices (same invariants so far) — yet they're not isomorphic, because in one graph a specific degree-2 vertex is adjacent to another degree-2 vertex, while in the other graph no degree-2 vertex is adjacent to another degree-2 vertex; equivalently, the sub-graphs induced on just the degree-3 vertices turn out non-isomorphic between the two graphs.
- **Complexity**: no known polynomial-time algorithm for general graph isomorphism (nor proof it's NP-complete) — it's a classic problem of unresolved complexity status; exponential worst case in practice, but fast average-case/software (e.g. NAUTY) handles graphs up to ~100 vertices quickly.
- **Applications**: cheminformatics (are two molecular structure graphs the same compound?), circuit design, bioinformatics, computer vision.

---

### 10.4 Connectivity

**Paths and circuits**
- **Path of length `n` from `u` to `v`** (undirected `G`): a sequence of `n` edges `e₁,…,eₙ` with an associated vertex sequence `x₀=u, x₁,…,xₙ=v` where `eᵢ` joins `x_{i-1}` and `xᵢ`. In a simple graph the vertex sequence alone specifies the path.
- **Circuit**: a path with `u = v` and length `> 0`.
- **Simple path/circuit**: no edge repeated.
- (Alternative terminology some texts use: *walk* = path, *closed walk* = circuit, *trail* = simple path, and reserve "path" for a trail with no repeated vertex — be aware of which convention a given source uses.)
- Directed graphs: same definitions but edges must be traversed in their direction; a length->0 path that returns to start is a **circuit/cycle**.
- *Worked example*: in a small graph, checking whether a given vertex list is a path means checking that each consecutive pair is actually an edge; a path is simple if it never reuses an edge (even if it revisits a vertex, unlike the stricter "no repeated vertex" convention).
- **Applications**: acquaintanceship-graph path length ↔ "degrees of separation"; **Erdős number** = shortest-path length in the mathematics collaboration graph from a mathematician to Paul Erdős; **Bacon number** = analogous shortest-path length to Kevin Bacon in the Hollywood (co-acting) graph.

**Connectedness (undirected)**
- **Connected graph**: a path exists between every pair of distinct vertices. Otherwise **disconnected**.
- **Theorem 1**: if `G` is connected, every pair of distinct vertices is joined by a *simple* path. *Proof idea*: take a shortest path between them; if it repeated a vertex, you could snip out the loop between the repeats to get a strictly shorter path — contradicting minimality — so the shortest path must already be simple.
- **Connected component**: a maximal connected subgraph. A disconnected graph is the disjoint union of its (≥2) components.
- *Worked example*: a real AT&T call graph with tens of millions of vertices had one giant component holding >80% of vertices, and ~3.7 million total components (mostly tiny, size-2 "called only each other" pairs).

**Cut vertices / cut edges**
- **Cut vertex (articulation point)**: removing it (with incident edges) increases the number of components.
- **Cut edge (bridge)**: removing it increases the number of components.
- These represent single points of failure in a network model (essential router / essential link).

**Vertex & edge connectivity**
- **Vertex cut (separating set)** `V'`: `G − V'` is disconnected. **Vertex connectivity** `κ(G)` = minimum size of a vertex cut, for noncomplete `G`; by convention `κ(Kₙ) = n−1` (since `Kₙ` has no vertex cut — removing any proper subset still leaves a complete graph). `κ(G)=0` iff `G` disconnected or `G=K₁`.
- **Edge cut** `E'`: `G − E'` is disconnected. **Edge connectivity** `λ(G)` = minimum size of an edge cut; `λ(G)=0` if `G` disconnected or a single vertex; `λ(G)=n−1` iff `G=Kₙ`.
- **k-connected (k-vertex-connected)**: `κ(G) ≥ k`. **1-connected** = connected (not a single vertex); **2-connected (biconnected)** = nonseparable (no cut vertex) with ≥3 vertices.
- **Bounding inequality**: for any graph, `κ(G) ≤ λ(G) ≤ min_{v} deg(v)` — you can always disconnect a graph by isolating its minimum-degree vertex (remove either all its neighbors, or all its incident edges), so connectivity numbers can never exceed the smallest degree present.
- *Worked example (paraphrased)*: for a graph where removing 2 non-adjacent "bridge" vertices splits it apart but no single vertex does, `κ(G)=2`; if additionally the smallest edge set that disconnects it has size 3, then `λ(G)=3`, consistent with `κ≤λ`.
- **Applications**: router/link failure tolerance in data networks — `κ` = min routers whose failure disconnects the network, `λ` = min links; same idea for road-closure planning on highway networks.

**Connectedness (directed)**
- **Strongly connected**: for every pair `a,b`, there's a directed path `a→b` *and* `b→a`.
- **Weakly connected**: the underlying undirected graph is connected (directions ignored). Strongly connected ⟹ weakly connected (not conversely).
- **Strongly connected components (strong components)**: maximal strongly-connected subgraphs; any two vertices' strong components are identical or disjoint.
- *Worked example*: the Web graph's giant strongly connected component (GSCC) — pages mutually reachable by following links — is one large strong component, surrounded by three roughly-equal-sized "IN"/"OUT"/"tendril" regions that can reach it, be reached from it, or neither, but not both.

**Paths and isomorphism**
- The existence of a simple circuit of a specific length `k` (`k>2`) is a graph invariant — useful for proving graphs are *not* isomorphic (find a circuit length present in one graph but absent in the other) even when vertex/edge counts and degree sequences all match.
- Conversely, once several invariants match, tracing a path that visits every vertex in a consistent degree pattern in both graphs can suggest a candidate bijection to test as an isomorphism (check it against the adjacency matrices).

**Counting paths via the adjacency matrix — Theorem 2**: for adjacency matrix `A` (any graph — directed/undirected, multi-edges/loops allowed) with vertex order `v₁,…,vₙ`, the number of distinct paths of length `r` from `vᵢ` to `vⱼ` equals the `(i,j)` entry of `Aʳ`. *Proof by induction*: base case `r=1` is just the matrix entry itself; inductive step uses `Aʳ⁺¹ = Aʳ·A` and decomposes any length-`(r+1)` path into a length-`r` path to an intermediate vertex `v_k` followed by one edge `v_k→v_j`, summed (product rule × sum rule) over all `k`.
- *Worked example*: 4-vertex graph `a-b, a-c, b-d, c-d` (a 4-cycle); computing `A⁴` gives entry `(a,d)=8`, meaning there are exactly 8 distinct length-4 walks from `a` to `d` (enumerable by hand as the 8 back-and-forth zigzag routes through the cycle).
- This technique also gives the shortest-path length between two vertices (smallest `r` with a nonzero `(i,j)` entry in `Aʳ`) and can test connectivity (whether some power of `A` up through `A^{n-1}` has all-nonzero entries, ignoring the diagonal appropriately).

---

### 10.5 Euler and Hamilton Paths

**Euler circuits/paths**
- **Euler circuit**: a simple circuit containing *every edge* of `G`. **Euler path**: a simple path containing every edge of `G`.
- Origin: the Königsberg bridge problem (Euler, 1736) — 4 land regions, 7 bridges, modeled as a multigraph; question was whether you could cross every bridge exactly once and return to start.
- **Theorem 1**: A connected multigraph with ≥2 vertices has an Euler circuit **iff** every vertex has even degree. *Proof sketch*: (⟹) each time the circuit passes through a vertex it uses 2 incident edges (in, out), and the start/end vertex also gets a final +1/+1 pairing from its first and last edge, so every degree count is even. (⟸, constructive) start building a simple path greedily from any vertex `a`; because every degree is even, whenever you enter a vertex (other than `a`) there's always an unused edge to leave by, so the path can only get stuck back at `a`, forming a circuit. If it didn't cover all edges, the leftover edges still form a subgraph with all-even degrees sharing a vertex `w` with the circuit already built (since `G` connected) — recursively build a circuit there and splice it in at `w`; repeat until no edges remain. This constructive proof is **Algorithm 1** (build-circuit-and-splice), running in `O(m)` for `m` edges.
- Because the Königsberg multigraph has 4 odd-degree vertices, it has *no* Euler circuit — the walk is impossible.
- **Theorem 2**: A connected multigraph has an Euler path (but not a circuit) **iff** it has *exactly two* odd-degree vertices (the path's endpoints). *Proof idea*: add a phantom edge joining the two odd vertices — now everything is even degree, giving an Euler circuit by Theorem 1; delete the phantom edge to recover an Euler path between them.
- *Worked example (paraphrased)*: a "draw without lifting the pencil, no retracing" puzzle picture is solvable exactly when its edge-graph is all-even-degree (find the circuit by chaining sub-circuits per the algorithm) or has exactly two odd vertices (then the drawing must start/end at those two points).
- **Applications**: postal/street-sweeping routes (Chinese postman problem = find the minimum-length circuit covering every edge at least once, when no true Euler circuit exists), circuit-board/network layout, DNA sequencing (Euler paths over overlapping DNA fragment graphs).

**Hamilton paths/circuits**
- **Hamilton path**: a simple path visiting *every vertex* exactly once. **Hamilton circuit**: a simple circuit visiting every vertex exactly once (and returning to start).
- Origin: Hamilton's 1857 "Icosian Game" / dodecahedron puzzle — visit all 20 "cities" (vertices) once and return.
- Unlike Euler circuits, there is **no known simple necessary-and-sufficient test** for Hamilton circuits — determining existence is NP-complete.
- Necessary-condition heuristics used to *rule out* a Hamilton circuit: a degree-1 vertex kills it (can't both enter and leave); a degree-2 vertex forces both its incident edges into the circuit; once forced edges saturate a vertex's two circuit-slots, all its other edges can be discarded; a Hamilton circuit can never contain a smaller sub-circuit.
- *Worked example*: `Kₙ` (n≥3) always has a Hamilton circuit — trivially, since every pair of vertices is adjacent, any ordering of all vertices as a cycle works.
- **Dirac's Theorem** (Thm 3, sufficient condition): simple graph `G`, `n≥3` vertices, if every vertex has degree ≥ `n/2`, then `G` has a Hamilton circuit.
- **Ore's Theorem** (Thm 4, sufficient, more general): simple graph `G`, `n≥3`, if `deg(u)+deg(v) ≥ n` for **every** pair of nonadjacent vertices `u,v`, then `G` has a Hamilton circuit. (Dirac's theorem follows as a special case: if every single vertex has degree ≥ n/2, then any nonadjacent pair automatically sums to ≥ n.)
- These are sufficient, **not** necessary — e.g. `C₅` (the 5-cycle) has a Hamilton circuit but every vertex has degree only 2 (< 5/2), so it satisfies neither theorem's hypothesis.
- **Applications**: the **Traveling Salesperson Problem (TSP)** — find the minimum-total-weight Hamilton circuit in a weighted complete graph (visit every city once, return home, minimize distance) — covered further in 10.6. **Gray codes**: assign length-`n` bit strings to `2ⁿ` positions on a dial so adjacent positions' codes differ in exactly one bit (limits the damage from a boundary-reading error) — equivalent to finding a Hamilton circuit in the hypercube `Qₙ`, since edges of `Qₙ` connect bit strings differing in exactly one bit.

---

### 10.6 Shortest-Path Problems

**Weighted graphs**
- A **weighted graph** assigns a number (weight) to each edge — distance, time, cost, etc.
- **Length of a path** in a weighted graph = *sum of the weights* of its edges (not the edge-count, which is the unweighted notion of length used elsewhere in the chapter).
- **Shortest path**: a path of minimum total length between two given vertices.

**Dijkstra's Algorithm** (Edsger Dijkstra, 1959) — greedy, single-source shortest path, requires **all weights positive**, works on connected weighted (simple, here undirected) graphs.
- Maintain labels `L(v)` = current best-known shortest-path length from source `a`; init `L(a)=0`, `L(v)=∞` for all others; maintain a "settled" set `S`, initially empty.
- Repeat: pick the vertex `u ∉ S` with smallest label, add it to `S`; **relax** every neighbor `v ∉ S`: `L(v) := min(L(v), L(u) + w(u,v))`.
- Stop once the target `z` is added to `S` — `L(z)` is then the shortest-path length. (Running until all vertices are settled gives single-source shortest paths to everything.)
- **Theorem 1**: Dijkstra's algorithm correctly computes shortest-path length. *Proof idea (induction on iterations)*: maintain the invariant that every vertex already in `S` holds its true shortest-path length, and every vertex not yet in `S` holds the shortest length achievable using only intermediate vertices from `S`. When a new vertex `v` (smallest label outside `S`) is added, if there were a shorter true path to it, it would have to leave `S` at some point through a vertex `u` with an even smaller label — contradicting `v`'s minimality — so `v`'s label is already optimal.
- **Theorem 2 (complexity)**: `O(n²)` additions/comparisons for `n` vertices — at most `n−1` iterations, each doing at most `n−1` comparisons to pick the min-label vertex plus up to `n−1` update operations.
- *Worked example (paraphrased)*: a small weighted graph `a–b–c–d–e–z` with cross-edges; tracing the algorithm settles vertices in increasing distance order from `a`, ultimately finding the shortest `a→z` path by relaxing through intermediate settled vertices — arriving at a specific minimal total weight and its realizing path.

**Traveling Salesperson Problem (TSP)**
- **Definition**: in a weighted complete graph, find the minimum-total-weight Hamilton circuit — visit every vertex exactly once and return to start, minimizing summed edge weight.
- **Brute force**: fixing a start vertex, there are `(n−1)!` possible circuits, or `(n−1)!/2` once you discount each circuit's reverse (same total weight) — factorial growth makes exhaustive search infeasible past a few dozen cities (e.g. 25 cities → ~3.1×10²³ circuits, ~10 million years at 1 ns/circuit).
- No known polynomial-time exact algorithm exists; TSP is (like Hamilton-circuit existence) tied to **NP-completeness** — a poly-time TSP algorithm would imply poly-time algorithms for a huge class of hard problems.
- **Approximation algorithms**: trade exactness for speed — produce a circuit with weight `W'` where `W ≤ W' ≤ cW` for some constant `c` (`W` = true optimum). E.g., for graphs satisfying the triangle inequality, a poly-time algorithm achieving `c = 3/2` exists. For general weighted graphs, no such guaranteed-ratio poly-time algorithm is known for any constant `k` — proving one would resolve P vs NP.
- In practice, near-optimal (within ~2%) TSP solutions are found for instances with up to ~1000 cities using modest computer time via heuristic/approximation methods.
- *Worked example (paraphrased)*: 5-city TSP instance (Detroit + 4 others) — with the start city fixed, only `4!/2 = 12` distinct circuits need checking by hand; comparing all 12 route totals identifies the minimum-distance circuit directly.

---

### 10.7 Planar Graphs

**Definitions**
- **Planar graph**: can be drawn in the plane with no two edges crossing (crossing = intersection at a point other than a shared endpoint). Such a drawing is a **planar representation**. A graph can be planar even if its "obvious" drawing has crossings — need only *some* crossing-free drawing to exist.
- Motivating puzzle: the "three houses, three utilities" problem = is `K_{3,3}` planar? (Answer: no.)
- *Worked examples*: `K₄` is planar (redrawable with no crossings, e.g. as a triangle with center point). The 3-cube `Q₃` is planar (draw as nested squares — same idea as the standard cube "net" projection).

**Proving non-planarity (ad hoc / direct argument)**
- `K_{3,3}` is **not** planar: any attempted drawing of the two 3-vertex sides forces a closed curve dividing the plane into regions, and the sixth vertex, wherever placed, is stranded from at least one vertex it must connect to without crossing — a case-by-case argument (paraphrase of the proof) shows every placement fails.
- Similar reasoning shows **`K₅` is not planar**.
- **Applications**: printed-circuit-board design (planar circuit graph ⟹ single-layer board possible; non-planar needs extra layers or insulated crossovers — related concepts: *thickness* = min planar layers needed, *crossing number* = min unavoidable crossings), and road-network design (planar road graph ⟹ no needed overpasses/underpasses).

**Euler's Formula**
- A planar representation divides the plane into **regions** (faces), including one unbounded region; this region count `r` is the same for *every* planar representation of a given graph.
- **Theorem 1 (Euler's Formula)**: for connected planar simple `G` with `e` edges, `v` vertices, `r` regions:
```
r = e − v + 2
```
- *Proof idea (induction, building the graph edge by edge)*: base case is a single edge (`e=1,v=2,r=1`, formula checks). Inductive step adds one edge at a time: (a) if both endpoints are already present, the new edge must cut through an existing region, splitting it in two — `r,e` both go up by 1, formula preserved; (b) if one endpoint is new, no region is split (the new leaf vertex just sits inside an existing region) — `e,v` both go up by 1, `r` unchanged, formula preserved.
- *Worked example*: a connected planar simple graph with 20 vertices, every one of degree 3 → handshaking gives `2e = 3·20 = 60 → e=30` → Euler's formula gives `r = 30 − 20 + 2 = 12` regions.

**Corollaries (inequalities bounding edges of planar graphs)**
- **Corollary 1**: connected planar simple `G`, `v ≥ 3` ⟹ `e ≤ 3v − 6`. *Proof idea*: define the **degree of a region** = number of edge-sides on its boundary (an edge touching the same region twice, e.g. a bridge, counts twice); since `G` is simple, every region has degree ≥3; summing region degrees counts each edge exactly twice (`Σ deg(R) = 2e`), so `2e ≥ 3r`; combine with Euler's formula to eliminate `r` and get `e ≤ 3v−6`.
- **Corollary 2**: every connected planar simple graph has some vertex of degree ≤ 5. *Proof*: if all degrees were ≥6, handshaking would give `2e ≥ 6v`, contradicting `e ≤ 3v−6` (which implies `2e ≤ 6v−12`).
- *Worked example*: `K₅` has `v=5, e=10`; but `3v−6 = 9 < 10`, violating Corollary 1 — so `K₅` is nonplanar (this is a cleaner proof than the direct/ad hoc argument).
- Corollary 1 alone is not sufficient to detect all nonplanar graphs: `K_{3,3}` has `v=6,e=9`, and `3v−6=12 ≥ 9` — the inequality is satisfied even though `K_{3,3}` is nonplanar.
- **Corollary 3** (sharper, for triangle-free graphs): connected planar simple `G`, `v≥3`, with **no 3-length circuits** ⟹ `e ≤ 2v − 4` (same proof style, but region degree is now ≥4 since no triangular faces are possible). *Worked example*: `K_{3,3}` is bipartite so has no odd circuits (in particular none of length 3); `v=6,e=9`, and `2v−4=8 < 9` — violates Corollary 3, proving `K_{3,3}` nonplanar.

**Kuratowski's Theorem**
- **Elementary subdivision**: replace an edge `{u,v}` with a new vertex `w` and two edges `{u,w},{w,v}` (i.e., add a degree-2 vertex splitting an edge in two). Doesn't affect planarity.
- **Homeomorphic graphs**: `G₁, G₂` are homeomorphic if both can be produced from some common graph by a sequence of elementary subdivisions (informally: same "topological shape," differing only in how many degree-2 vertices subdivide the edges).
- **Theorem 2 (Kuratowski, 1930)**: a graph is nonplanar **iff** it contains a subgraph homeomorphic to `K_{3,3}` or `K₅`. (The "if" direction is easy — such a subgraph forces non-planarity; the "only if" direction, that every nonplanar graph must contain one, is a deep result stated without proof here.)
- *Worked example (paraphrased)*: given a larger graph, deleting a few vertices/edges can reveal a leftover subgraph that is exactly a subdivided copy of `K₅` (i.e., `K₅` with some edges replaced by paths through extra degree-2 vertices) — finding this certifies the whole graph nonplanar without needing a direct crossing argument.

---

### 10.8 Graph Coloring

**Motivation: map coloring**
- Classic problem: color regions of a map so adjacent (shared-border) regions never share a color, using as few colors as possible.
- **Dual graph** of a map: one vertex per region, edge between two vertices iff their regions share a border (touching at a single point doesn't count as adjacent). Any planar map's dual graph is itself planar. Map-coloring reduces to graph-coloring the dual graph.

**Core definitions**
- **Coloring** of a simple graph: assign a color to every vertex so no two adjacent vertices share a color.
- **Chromatic number** `χ(G)`: minimum number of colors needed for a valid coloring.
- To pin down `χ(G) = k` you must show *both* that a `k`-coloring exists (construct one) *and* that no `(k−1)`-coloring is possible (usually via some structural obstruction, e.g. a clique of size `k`, or a direct case exhaustion).

**The Four Color Theorem** (Thm 1): the chromatic number of any planar graph is **at most 4**. Originally conjectured in the 1850s (Francis Guthrie, county-map observation); many false proofs (notably Kempe, 1879, exposed as flawed by Heawood in 1890) before Appel & Haken's 1976 proof — a computer-assisted case analysis over ~2000 configurations (later simplified to 633 by Robertson–Sanders–Seymour–Thomas, 1996); no non-computer-assisted proof is known. Applies **only** to planar graphs — nonplanar graphs can need arbitrarily many colors.

**Worked examples of chromatic number**
- A graph forcing exactly 3 colors (e.g. containing a triangle) versus a modified version with one extra edge forcing a 4th color once every neighbor of one vertex already uses 3 distinct colors — illustrates how local adjacency constraints propagate to determine `χ`.
- `χ(Kₙ) = n`: every pair of vertices is adjacent, so all `n` vertices need distinct colors — no way to reuse any color. (Note `Kₙ` for `n≥5` is nonplanar, so this large chromatic number doesn't contradict the Four Color Theorem.)
- `χ(K_{m,n}) = 2`: directly by the bipartite 2-coloring criterion (10.2, Theorem 4) — color one side entirely one color, the other side the other color.
- `χ(Cₙ)`: **2** if `n` is even (alternate two colors around the cycle — consistent because you return to start after an even number of steps), **3** if `n` is odd (alternating runs out of room — the last vertex closing the cycle ends up adjacent to two differently-colored vertices, forcing a third color). So `χ(Cₙ) = 2` for even `n≥4`, `χ(Cₙ)=3` for odd `n≥3`.

**Computational note**: finding the exact chromatic number is computationally hard — best known algorithms are exponential worst-case; even *approximating* the chromatic number within a factor of 2 in polynomial time is known to be as hard as solving it exactly (would imply a polynomial algorithm for the exact problem).

**Applications**
- **Exam scheduling**: vertex = course, edge = a shared student between two courses' finals; each color = a time slot; a valid coloring = a conflict-free exam schedule using `χ(G)` slots. *Worked example (paraphrased)*: a 7-course conflict graph needing exactly 4 time slots, giving a schedule that groups non-conflicting courses together per slot.
- **Frequency/channel assignment**: vertex = broadcast station, edge = stations close enough to interfere (e.g. within some mile radius); colors = channels; a valid coloring assigns non-interfering channels.
- **Compiler register allocation**: vertex = variable, edge = two variables that must be live (held in a register) simultaneously at some point in a loop; `χ(G)` = minimum number of index registers needed.

---

## Chapter 11: Trees

### 11.1 Introduction to Trees

**Core definitions**
- **Tree**: a connected undirected graph with **no simple circuits**. (Consequence: no loops, no multiple edges — a tree is automatically simple.)
- **Forest**: an undirected graph with no simple circuits that need not be connected — every connected component of a forest is itself a tree.
- **Theorem 1 (equivalent characterization)**: an undirected graph is a tree **iff** there is a **unique** simple path between every pair of vertices. *Proof idea*: (⟹) connectivity gives at least one simple path; if two different simple paths existed between the same pair, splicing one path with the reverse of the other would create a circuit, contradicting "no simple circuits." (⟸) uniqueness of paths gives connectivity trivially; and if a circuit existed through two vertices, that circuit would itself decompose into two distinct simple paths between them, contradicting uniqueness.

**Rooted trees**
- **Rooted tree**: pick one vertex as the **root**; direct every edge away from the root (well-defined because Theorem 1 gives a unique path from root to every vertex). Different root choices give different rooted trees from the same underlying tree.
- Genealogical/botanical vocabulary: **parent** of `v` = the unique vertex `u` with edge `u→v`; **child** = reverse relation; **siblings** = same parent; **ancestors** of `v` = every vertex on the root→v path except `v` itself (including the root); **descendants** = vertices having `v` as an ancestor; **leaf** = vertex with no children; **internal vertex** = vertex with ≥1 child (root counts as internal unless it's the tree's only vertex).
- **Subtree rooted at `a`**: the subgraph consisting of `a`, all its descendants, and the edges among them.

**m-ary trees**
- **m-ary tree**: rooted tree where every internal vertex has **at most** `m` children. **Full m-ary tree**: every internal vertex has **exactly** `m` children. `m=2` → **binary tree**.
- **Ordered rooted tree**: the children of each internal vertex have a specified left-to-right order. In an **ordered binary tree**, a 2-child internal vertex's first child is the **left child**, second is the **right child**; the subtree rooted there is the **left/right subtree**.

**Trees as models** (representative applications)
- **Saturated hydrocarbons `CₙH₂ₙ₊₂`** (Cayley, 1857, the historical origin of tree theory): carbon = degree-4 vertex, hydrogen = degree-1 vertex; total vertices `3n+2`, total edges `3n+1` (one less than vertex count, and the graph is connected ⟹ it's a tree by the edge-count criterion below). Distinct **isomers** correspond to distinct non-isomorphic trees of this vertex-degree profile — e.g. `n=4` (butane) has exactly 2 non-isomorphic such trees, giving the two known isomers (butane, isobutane).
- **Organizational charts**: vertex = position, edge = direct-boss relationship (rooted at the top position).
- **File systems**: root = root directory, internal vertices = subdirectories, leaves = files/empty directories.
- **Tree-connected parallel processors**: a complete binary tree of `n = 2^k − 1` processors; each non-root/non-leaf processor has 3 links (to parent + 2 children). *Worked example*: summing 8 numbers takes only 3 parallel steps via a 7-processor binary tree (pairwise-sum at the leaves' parents, then combine upward), versus 7 sequential steps added one at a time.

**Counting theorems**
- **Theorem 2**: a tree with `n` vertices has exactly `n−1` edges. *Proof by induction*: base case `n=1` (0 edges); inductive step removes a leaf (always exists in a finite tree) and its one incident edge, reducing to a smaller tree with one fewer vertex and one fewer edge, by the inductive hypothesis.
- Corollary observation: for an undirected graph `G` with `n` vertices, any **two** of the three properties — (i) connected, (ii) no simple circuits, (iii) exactly `n−1` edges — together imply the third, and any two together mean `G` is a tree.
- **Theorem 3**: a full m-ary tree with `i` internal vertices has `n = mi + 1` total vertices. *Proof*: every non-root vertex is exactly one internal vertex's child, and there are `i` internal vertices each contributing `m` children, giving `mi` non-root vertices, `+1` for the root.
- **Theorem 4** (relating vertex count `n`, internal count `i`, leaf count `l` in a full m-ary tree, via `n = mi+1` and `n = l + i`):
 - given `n`: `i = (n−1)/m`, `l = [(m−1)n + 1]/m`
 - given `i`: `n = mi+1`, `l = (m−1)i + 1`
 - given `l`: `n = (ml−1)/(m−1)`, `i = (l−1)/(m−1)`
- *Worked example (paraphrased)*: a 4-ary chain-letter tree (each sender forwards to 4 people) where exactly 100 people never forward (100 leaves) → total people who saw it `n = (4·100−1)/3 = 133`, of whom `133−100 = 33` forwarded it.

**Balanced trees & height**
- **Level of a vertex** = length of the unique root→vertex path (root is level 0). **Height of a rooted tree** = maximum vertex level = length of the longest root-to-leaf path.
- **Balanced m-ary tree of height `h`**: every leaf sits at level `h` or `h−1` (only the two deepest levels hold leaves).
- **Theorem 5**: an m-ary tree of height `h` has **at most `mʰ` leaves**. *Proof by induction on height*: height-1 case trivially ≤ `m` leaves (root's direct children); inductive step splits the tree into ≤`m` subtrees hanging off the root, each of height ≤`h−1` and (by hypothesis) ≤`m^{h-1}` leaves, so total ≤ `m·m^{h-1} = m^h`.
- **Corollary 1**: if an m-ary tree of height `h` has `l` leaves, then `h ≥ ⌈log_m l⌉`; if it's additionally full **and** balanced, equality holds: `h = ⌈log_m l⌉`. This is the theoretical basis for why balanced binary search/decision trees achieve logarithmic height — a key fact used throughout searching/sorting complexity analysis.

---

### 11.2 Applications of Trees

**Binary search trees (BST)**
- **Definition**: a binary tree where each vertex holds a **key**, keys are totally ordered, and for every vertex, its key is greater than every key in its left subtree and less than every key in its right subtree.
- **Construction**: insert items one at a time; starting at the root, walk left/right by comparing the new item to each visited vertex's key, until you fall off the tree (no child on the needed side), then attach the new item there as a leaf.
- *Worked example (paraphrased)*: building a BST by alphabetically inserting a sequence of words one at a time (e.g. "mathematics" as root, then each subsequent word walks left/right by alphabetical comparison until it finds its empty slot) — traces exactly the comparison logic in Algorithm 1 below.
- **Algorithm 1 (search/insert)**: from the root, if the target equals the current key, stop (found); if less, move left (or insert as new left child if no left child exists); if greater, move right (or insert as new right child). Search and insertion are the same walk.
- **Complexity**: pad the BST with dummy children to make it a *full* binary tree `U` with `n` internal vertices (the real keys) — by 11.1 Theorem 4(ii), `U` then has `n+1` leaves, and by 11.1 Corollary 1, `U`'s height is ≥ `⌈log(n+1)⌉`, with equality when `U` is balanced. So searching/inserting takes **at least `⌈log(n+1)⌉` comparisons** in general, and **exactly** that many (worst case) when the tree is kept balanced — motivating self-balancing BST variants.

**Decision trees**
- **Decision tree**: rooted tree where each internal vertex represents a decision/comparison and each of its children represents one possible outcome; leaves represent final answers/outcomes. The tree's **height** = worst-case number of decisions needed.
- *Worked example*: the classic "find 1 lighter counterfeit coin among 8 using a balance scale" puzzle — each weighing has 3 outcomes (left-heavier / balanced / right-heavier), so the decision tree is 3-ary; with 8 possible outcomes (which coin is counterfeit) needing 8 leaves, `height ≥ ⌈log₃ 8⌉ = 2`, and indeed 2 weighings suffice with a cleverly designed decision tree.
- **Sorting lower bound**: any comparison-based sort on `n` elements can be modeled as a binary decision tree whose leaves are the `n!` possible orderings (each comparison splits into exactly 2 outcomes: `<` or `>`).
- **Theorem 1**: any comparison-based sorting algorithm requires **at least `⌈log(n!)⌉`** comparisons in the worst case (directly from 11.1 Corollary 1, since the binary decision tree needs `n!` leaves).
- **Corollary 1**: since `log(n!)` is `Θ(n log n)` (Stirling-type bound), worst-case comparison-sort complexity is **`Θ(n log n)`** — meaning any `Θ(n log n)`-worst-case comparison sort (e.g. merge sort) is asymptotically optimal; no comparison-based algorithm can beat this asymptotically.
- **Theorem 2**: the *average*-case number of comparisons for comparison-based sorting is also **`Θ(n log n)`** (using the fact that average leaf depth in a binary tree with `N` vertices is `Θ(log N)`, applied with `N=n!`).

**Prefix codes and Huffman coding**
- **Problem**: encode characters as bit strings efficiently — assigning shorter codes to more frequent characters saves space, but you then need a way to know where one code ends and the next starts.
- **Prefix code**: no character's code is a prefix of another's — this guarantees any concatenated bit string decodes back uniquely, without needing separators.
- **Binary-tree representation**: a prefix code corresponds to a binary tree with characters as leaf labels; left edges get bit `0`, right edges get bit `1`; a character's code = the sequence of edge-labels on the root-to-leaf path to it. Decoding a bit string = walk the tree bit by bit from the root, emit the character whenever a leaf is reached, then restart at the root.
- **Huffman coding** (David Huffman, 1951): given symbol frequencies, builds the prefix code tree that minimizes the *expected* (frequency-weighted) code length — provably optimal among all binary prefix codes for the given frequencies.
- **Algorithm 2 (Huffman's algorithm, greedy)**: start with a forest of single-vertex trees, one per symbol, each weighted by its frequency. Repeatedly take the **two lowest-weight trees** in the forest and merge them under a new root (higher-weight one as left subtree/edge-0, lower-weight as right subtree/edge-1; new tree's weight = sum of the two). Stop when only one tree remains — that's the code tree.
- *Worked example (paraphrased)*: six symbols with frequencies 0.08, 0.10, 0.12, 0.15, 0.20, 0.35 — repeatedly merging the two smallest weights builds a tree yielding codes of length 3,3,3,3,2,2 respectively; expected code length = `Σ (length × frequency) = 2.45` bits/symbol, beating a naive fixed-length code.
- Huffman coding underlies real compression formats (e.g. as a component of JPEG); variants exist for block-symbol encoding, non-binary alphabets, and adaptive (frequency-unknown-in-advance) settings.

---

### 11.3 Tree Traversal

**Universal address system**
- A way to totally order the vertices of an **ordered rooted tree**: label the root `0`; label its `k` children left-to-right `1,2,…,k`; recursively, a vertex labeled `A` gets its children labeled `A.1, A.2, …, A.kᵥ` left to right. A vertex's label `x₁.x₂.…xₙ` traces the exact left-to-right child index at each level along the root-to-vertex path.
- Vertices are totally ordered by **lexicographic comparison** of these dotted labels (compare component by component; a shorter label that's a prefix of a longer one comes first). This lexicographic order turns out to coincide with **preorder traversal** (see below).

**The three traversal orders** (all defined recursively on subtrees `T₁,…,Tₙ` of the root `r`, left to right)
- **Preorder**: visit `r` **first**, then traverse `T₁` in preorder, then `T₂`, …, then `Tₙ`. (Root, then subtrees left-to-right.)
- **Inorder**: traverse `T₁` in inorder, **then visit `r`**, then traverse `T₂,…,Tₙ` in inorder. (Leftmost subtree, then root, then remaining subtrees.)
- **Postorder**: traverse `T₁,…,Tₙ` in postorder (left to right), **then visit `r` last**. (All subtrees left-to-right, then root.)
- Each has a direct recursive algorithm (Algorithms 1–3): recurse into children in left-to-right order, inserting the "visit r" step in the appropriate position (before/interleaved/after).
- **Visual shortcut**: trace a curve around the tree starting at the root; preorder = list a vertex the *first* time the curve passes it; inorder = list a leaf on first pass but an internal vertex on its *second* pass; postorder = list a vertex the *last* time (heading back up to its parent).
- *Worked example (paraphrased)*: for a given ordered tree, applying the three traversal definitions produces three different vertex sequences — same vertex set, different orders reflecting when the root is "visited" relative to its subtrees.
- Both **preorder and postorder listings, together with each vertex's child-count, uniquely reconstruct the tree's shape** (this is what makes prefix/postfix notation parseable, below); inorder listing alone does not.

**Expression trees & notations**
- Arithmetic/logical expressions can be represented as ordered rooted (usually binary) trees: internal vertices = operators, leaves = operands (numbers/variables); each operator's left/right subtree = its left/right operand.
- **Infix notation** = inorder traversal (with parentheses reinserted at every operator, since inorder alone is ambiguous without them) — the conventional "operand operator operand" form.
- **Prefix (Polish) notation** = preorder traversal — operator precedes its operands; unambiguous **without any parentheses** needed, since the tree shape (operator arities) is fully recoverable from the listing order alone.
- **Postfix (Reverse Polish) notation** = postorder traversal — operator follows its operands; also parenthesis-free and unambiguous; historically used in 1970s–80s calculators (RPN).
- **Evaluating prefix**: scan **right to left**; when an operator is found, apply it to the two operands immediately to its right, replacing them with the result (a new operand), repeat.
- **Evaluating postfix**: scan **left to right**; when an operator is found, apply it to the two operands immediately preceding it, replacing them with the result, repeat.
- *Worked example (paraphrased)*: expression `((x+y)↑2) + ((x−4)/3)` → prefix `+ ↑ + x y 2 / − x 4 3`; postfix `x y + 2 ↑ x 4 − 3 / +`. Evaluating a numeric prefix expression like `+ − ∗2 3 5 / ↑2 3 4` right-to-left step by step yields a single final value (illustrating the right-to-left collapse rule); similarly a postfix numeric expression evaluated left-to-right collapses to a final value.
- **Unary operators** (e.g. logical negation `¬`): represented as a vertex with a single child (its operand); traversal rules apply unchanged, though in infix form a unary operator conventionally attaches immediately to its operand rather than being separated by the usual left/right positioning.
- *Worked example*: a compound proposition like `(¬(p∧q)) ↔ (¬p∨¬q)` builds bottom-up from small subtrees (`¬p`, `¬q`, `p∧q`, etc.) combined into the full expression tree; reading it out in preorder/postorder/inorder gives the prefix/postfix/fully-parenthesized-infix forms respectively.
- **Practical relevance**: prefix/postfix forms are unambiguous and easy to evaluate mechanically (no backtracking/scanning needed), which is why compilers commonly translate source expressions into such forms internally.

---

### 11.4 Spanning Trees

**Core definitions**
- **Spanning tree** of a simple graph `G`: a subgraph that (a) is a tree, and (b) contains **every vertex** of `G`.
- **Theorem 1**: a simple graph is connected **iff** it has a spanning tree. *Proof*: (⟸) a spanning tree already provides paths between all vertex pairs, and it's a subgraph of `G`, so `G` inherits connectivity. (⟹) if `G` is connected but not itself a tree, it has a simple circuit; removing one edge from that circuit keeps the graph connected (any path that used the removed edge can be rerouted around the rest of the circuit) while eliminating one circuit — repeat until no circuits remain; termination is guaranteed by finitely many edges, and the result is a connected, circuit-free subgraph containing all vertices = a spanning tree.
- *Worked example (paraphrased)*: a road network graph — the highway department wants the fewest roads to keep plowed so every town stays reachable; the minimal connected sub-network is exactly a spanning tree (with `v−1` edges for `v` towns). Removing edges one at a time from each remaining circuit of a graph converges to one of possibly many different valid spanning trees (spanning trees are not unique).
- **Application**: IP multicasting — build a spanning tree rooted at the data source, with routers as internal vertices and receiving subnetworks as leaves, to avoid routing loops/duplicated transmissions while reaching every recipient.

**Depth-First Search (DFS)** — build a spanning tree top-down/edge-adding rather than removing.
- Procedure: pick an arbitrary root; walk forward extending a path via edges to unvisited vertices as far as possible; when stuck, **backtrack** to the most recent vertex that still has an unexplored edge to an unvisited vertex, and resume extending from there; repeat until every vertex has been added.
- Also called **backtracking**, because of this "return to the last decision point and try another branch" behavior.
- **Tree edges** = the edges actually used/added by DFS. **Back edges** = all other edges of `G` — each necessarily connects a vertex to one of its ancestors/descendants in the resulting tree (never a "cross" connection between unrelated branches).
- **Algorithm 1 (recursive DFS)**: `visit(v)` adds every not-yet-visited neighbor `w` of `v` (with its edge) to the tree, then recursively calls `visit(w)` — naturally captures the "go deep, then backtrack" structure.
- **Complexity**: `O(e)` (equivalently `O(n²)` since `e ≤ n(n−1)/2` for simple graphs) — each edge is examined at most twice.
- **Uses**: finding paths/circuits, connected components, cut vertices; foundation for backtracking search algorithms generally.

**Breadth-First Search (BFS)** — build a spanning tree level by level.
- Procedure: pick an arbitrary root (level 0); add all its neighbors as level-1 children; then, processing level-1 vertices in order, add each of *their* unvisited neighbors as level-2 children (skipping any edge that would create a circuit); continue level by level until all vertices are added.
- **Algorithm 2**: maintain a queue `L` of vertices to process; repeatedly dequeue a vertex `v`, and for each unvisited neighbor `w`, enqueue `w` and add edge `{v,w}` to the tree.
- **Complexity**: also `O(e)` / `O(n²)`, same reasoning as DFS.
- **Uses**: connected components, bipartiteness testing, and — notably — finding the **fewest-edges path** between two vertices (BFS explores strictly in order of distance from the root, unlike DFS).

**Backtracking applications (using decision trees)**
- General pattern: represent a sequence of choices as a decision tree; descend making choices as long as progress toward a solution remains possible; when a dead end is hit, backtrack to the most recent choice point with an untried alternative and resume.
- *Worked example — graph coloring*: try coloring vertices one at a time with the lowest-numbered still-valid color; if a vertex has no valid color left, backtrack and change the previous vertex's color to its next option, repeating until a full valid coloring is found (or exhaustion proves none exists with that many colors).
- *Worked example — n-Queens problem*: place queens column by column, choosing the first row in the next column that avoids all row/diagonal conflicts with already-placed queens; when a column has no valid row, backtrack to the previous column and advance its queen to the next valid row. *Worked trace*: the 4-queens problem — an initial attempt (queen in row 1, column 1) dead-ends at column 4, forcing backtracking all the way to column 1 and trying row 2 there, which succeeds.
- *Worked example — subset sum*: build up a running sum by adding candidate numbers in sequence, skipping/backtracking (dropping the last added term) whenever the running sum would exceed the target `M`, until a subset summing exactly to `M` is found.

**Directed-graph variant**
- DFS/BFS adapt to directed graphs by only following edges in their forward direction; the output is generally a **spanning forest** rather than a single spanning tree (unreachable vertices start new trees rooted at themselves once the current tree is exhausted).
- **Applications**: directed-graph DFS detects circuits, computes topological sorts, and finds strongly connected components. **Web spiders/crawlers** (search engine indexing) use DFS and BFS over the Web graph (pages = vertices, links = directed edges) to systematically discover and index pages.

---

### 11.5 Minimum Spanning Trees

**Definition**
- **Minimum spanning tree (MST)**: in a connected weighted graph, a spanning tree whose edge-weight sum is as small as possible.
- Motivating example: connect `n` computer centers with leased lines at minimum total monthly cost — model as a weighted graph (vertices = centers, edge weights = line costs) and find its MST.
- An MST need not be unique for a given graph — ties in edge weight can yield multiple distinct minimum-weight spanning trees.

**Prim's Algorithm** (Jarník 1930 / rediscovered by Prim 1957 — "Prim–Jarník algorithm")
- **Greedy, vertex-growing**: start with any minimum-weight edge. Repeatedly add the minimum-weight edge that (a) is incident to a vertex **already in the tree**, and (b) doesn't create a simple circuit. Stop after `n−1` edges (n = vertex count).
- **Algorithm 1** (pseudocode): initialize `T` with one min-weight edge; loop `n−2` times adding the cheapest legal edge incident to `T`.
- *Worked example (paraphrased)*: a 5-city network with lease costs on each possible link — Prim's algorithm greedily grows one connected cluster, at each step picking the cheapest link that extends the current cluster to a new city, terminating with total cost summed across the 4 chosen links (for 5 vertices).

**Kruskal's Algorithm** (Joseph Kruskal, 1956)
- **Greedy, edge-sorted**: repeatedly add the globally minimum-weight edge remaining in the whole graph, **skipping** any edge that would create a simple circuit (regardless of whether it touches the current tree-in-progress) — so it can grow several disconnected tree fragments simultaneously before they merge. Stop after `n−1` edges added.
- **Algorithm 2** (pseudocode): same stopping condition as Prim's, but the edge-choice criterion drops the "incident to a vertex already in T" restriction — the only requirement is "doesn't form a circuit."
- **Key contrast with Prim's**: Prim's tree is always a single growing connected blob; Kruskal's can have multiple separate tree fragments mid-algorithm that later merge into one.
- *Worked example (paraphrased)*: running Kruskal's on the same weighted graph as a Prim's example picks edges purely by ascending global weight (skipping any that would close a cycle), landing on an MST with the same total weight as Prim's would find (though possibly a different specific tree if there are weight ties) — confirming both algorithms are correct for the same instance.

**Correctness proof for Prim's algorithm** (given in text): by contradiction/exchange argument — suppose the edges Prim's algorithm picks, `e₁,…,e_{n-1}`, don't form an actual MST `T`; let `k` be the largest index such that some MST agrees with Prim's choices on the first `k` edges. If `k < n−1`, adding Prim's next edge `e_{k+1}` to that MST `T` creates a circuit (too many edges for a tree); that circuit must contain an edge `e` not among Prim's first `k+1` choices but touching the existing partial tree. Swapping `e` out of `T` for `e_{k+1}` gives another spanning tree `T'` whose weight is no larger (since Prim's algorithm would only have picked `e_{k+1}` over `e` if its weight was ≤ `e`'s) — so `T'` is also an MST, but now it agrees with Prim's algorithm on `k+1` edges, contradicting the maximality of `k`. Hence `k = n−1`, meaning Prim's output **is** an MST.

**Complexity**
- Kruskal's algorithm: `O(m log m)` operations (dominated by sorting the `m` edges).
- Prim's algorithm: `O(m log n)` operations.
- **Rule of thumb**: Kruskal's is preferable for **sparse** graphs (`m` much smaller than `C(n,2) = n(n−1)/2`); otherwise the two algorithms perform comparably.

