# Rosen, Discrete Mathematics and Its Applications (7th ed.)
## Study Notes: Chapter 6 (Counting) & Chapter 8 (Advanced Counting Techniques)

Prepared for Discrete Structures (2110204), modules "Counting Techniques I and II."

**Priority legend** (my assessment, not the book's):
- 🟢 **HIGH** — core intro-discrete-math material, almost certainly tested
- 🟡 **MEDIUM** — commonly tested but sometimes skipped depending on course depth
- 🔴 **LOW** — CS-algorithms/advanced-math flavored; likely lower priority for an intro two-lecture "Counting I/II" module, but worth skimming

---

## Chapter 6: Counting

### 6.1 The Basics of Counting 🟢 HIGH

**Product rule.** If a procedure consists of doing a first task in `n1` ways and a second task in `n2` ways (independently of the first), the whole procedure can be done in `n1 · n2` ways. Generalizes to `m` tasks: `n1 · n2 · ··· · nm`. In set language: `|A1 × A2 × ··· × Am| = |A1|·|A2|···|Am|`.

**Sum rule.** If a task can be done in one of `n1` ways *or* one of `n2` ways, and no way in the first group coincides with a way in the second, the task can be done in `n1 + n2` ways. Generalizes to `m` disjoint alternatives. In set language: `|A1 ∪ A2 ∪ ··· ∪ Am| = |A1| + |A2| + ··· + |Am|` when the `Ai` are pairwise disjoint.

**Subtraction rule (inclusion–exclusion for two sets).** If a task can be done `n1` ways or `n2` ways, but some ways are common to both, then the count is `n1 + n2` minus the ways counted twice. Set form:
`|A1 ∪ A2| = |A1| + |A2| − |A1 ∩ A2|`.
This is a preview of the general inclusion–exclusion principle covered fully in §8.5.

**Division rule.** If a procedure can be done in `n` ways total, and for every "outcome" exactly `d` of those `n` ways produce it, then there are `n/d` distinct outcomes. Function form: if `f: A → B` is `d`-to-one, then `|B| = |A|/d`.

**Tree diagrams** are a visual/organizational aid for counting problems where the number of choices varies at each step (e.g., counting bit strings with no two consecutive 1s, or the ways a best-of-5 playoff series can unfold).

**Worked-example patterns to internalize** (paraphrased, not the book's numbers):
- Counting license plates / passwords / variable names: multiply choices per position (product rule), then use sum/subtraction rules when there are exceptions (e.g., forbidden strings) or when lengths vary (e.g., a password between 6 and 8 characters — sum over each fixed length, and for each fixed length use "all strings minus strings with no digit" to force "at least one digit").
- Counting one-to-one functions from an `m`-set to an `n`-set: `n(n−1)(n−2)···(n−m+1)` — same idea as permutations, since no repeats allowed.
- Counting subsets of an `n`-set: `2ⁿ` — via bijection with bit strings of length `n`, product rule.
- The subtraction rule generalizing "how many bit strings satisfy property A or property B" — build A, build B, subtract A∩B once.

---

### 6.2 The Pigeonhole Principle 🟢 HIGH

**Pigeonhole Principle (Theorem 1).** If `k+1` or more objects are placed into `k` boxes, some box contains ≥ 2 objects. (Proof: contrapositive — if every box had ≤1, total ≤ k, contradiction.)

**Corollary.** A function from a set of size `k+1` (or more) to a set of size `k` cannot be one-to-one.

**Generalized Pigeonhole Principle (Theorem 2).** If `N` objects are placed into `k` boxes, some box contains at least `⌈N/k⌉` objects.
- Consequence used constantly in problems: the smallest `N` guaranteeing some box has ≥ `r` objects is `N = k(r−1) + 1`.

**How to think about it:** imagine adversarially filling boxes to *avoid* the outcome — you can stuff `r−1` into each of `k` boxes (that's `k(r−1)` objects) without triggering it; one more object forces the `r`-th into some box.

**Worked-example pattern (paraphrase):** "How many cards must you draw from a standard deck to guarantee 3 of the same suit?" — 4 boxes (suits), want ⌈N/4⌉ ≥ 3, smallest such N is `4·2+1 = 9`.

**Elegant/advanced applications** (🔴 lower priority for an intro course but conceptually nice, may appear as a bonus/proof question):
- Every integer `n` has a multiple whose decimal digits are only 0s and 1s (pigeonhole on remainders of `1, 11, 111, ...` mod `n`).
- **Theorem 3 (monotone subsequence):** any sequence of `n²+1` distinct reals contains a strictly increasing or strictly decreasing subsequence of length `n+1`. Proof pairs each term with (longest increasing run starting there, longest decreasing run starting there) and pigeonholes on the `n²` possible pairs.
- **Ramsey numbers:** `R(m,n)` = minimum party size guaranteeing `m` mutual friends or `n` mutual enemies. Worked example: `R(3,3) = 6` (in a 6-person group there are always 3 mutual friends or 3 mutual enemies; 5 people is not always enough). Exact Ramsey numbers are known for very few `(m,n)`.

---

### 6.3 Permutations and Combinations 🟢 HIGH (core of the whole chapter)

**Permutation**: an ordered arrangement of distinct objects. An **r-permutation** of a set: an ordered arrangement of `r` of its elements.

**Theorem 1 (r-permutations).** For `1 ≤ r ≤ n`:
`P(n,r) = n(n−1)(n−2)···(n−r+1)`

**Corollary 1.**
`P(n,r) = n! / (n−r)!` (and `P(n,0) = 1`; `P(n,n) = n!`)

**Combination**: an unordered selection — i.e., a subset. An **r-combination** is a subset of size `r`. `C(n,r)` (also written `(n choose r)`, the **binomial coefficient**) counts these.

**Theorem 2 (r-combinations).**
`C(n,r) = n! / (r!(n−r)!)`
Proof idea: every r-permutation = choose an r-combination, then order it (`P(r,r)` ways), so `P(n,r) = C(n,r)·P(r,r)`, solve for `C(n,r)`.

**Corollary 2 (symmetry).** `C(n,r) = C(n, n−r)`.

**Combinatorial proof (Definition 1)** — an important *technique*, not just a fact: prove an identity by (a) *double counting* — showing both sides count the same set of objects two different ways, or (b) a *bijective proof* — exhibiting a bijection between the two sets being counted. Example: `C(n,r) = C(n,n−r)` via the bijection "subset A ↦ its complement."

**Worked-example patterns (paraphrase):**
- Poker hands: `C(52,5) = 2,598,960` — cancel the larger factorial, simplify by hand.
- Bit strings of length `n` with exactly `r` ones: `C(n,r)` (positions of the 1s form an r-combination of the position-index set).
- Mixed committee counting: multiply combination counts from disjoint pools via the product rule, e.g. choosing 3 from a math faculty and 4 from a CS faculty separately then multiplying.

---

### 6.4 Binomial Coefficients and Identities 🟡 MEDIUM (binomial theorem itself is HIGH; deeper identities are lower-stakes but good for bonus/proof questions)

**Binomial Theorem (Theorem 1).** For a nonnegative integer `n`:
`(x + y)ⁿ = Σ_{j=0}^{n} C(n,j) x^{n−j} y^j`
Combinatorial proof: expanding the product of `n` copies of `(x+y)`, a term `x^{n−j}y^j` arises once for every way to choose which `j` of the `n` factors contribute a `y` — that's `C(n,j)` ways.

**Corollaries from plugging in values of x, y:**
- `x=y=1`: `Σ_{k=0}^n C(n,k) = 2ⁿ` — total number of subsets of an n-set (also provable by direct combinatorial argument: sum subsets by size).
- `x=−1, y=1`: `Σ_{k=0}^n (−1)^k C(n,k) = 0` — implies the sum of "even-index" binomial coefficients equals the sum of "odd-index" ones.
- `x=1, y=2` (i.e., `(1+2)ⁿ`): `Σ_{k=0}^n C(n,k) 2^k = 3ⁿ`.

**Pascal's Identity (Theorem 2).**
`C(n+1, k) = C(n, k−1) + C(n, k)`
Combinatorial proof: fix an element `a` in an `(n+1)`-set; subsets of size `k` either contain `a` (choose `k−1` more from the other `n`) or don't (choose all `k` from the other `n`). This identity, plus base cases `C(n,0)=C(n,n)=1`, generates **Pascal's Triangle**.

**Vandermonde's Identity (Theorem 3).** For nonnegative integers `m,n,r` with `r ≤ m,n`:
`C(m+n, r) = Σ_{k=0}^{r} C(m, r−k)·C(n, k)`
Proof: pick `r` elements from a union of an `m`-set and an `n`-set two ways — directly, or by choosing `k` from the second set and `r−k` from the first, summed over `k`.

**Corollary 4 (special case m=n=r):**
`C(2n, n) = Σ_{k=0}^n C(n,k)²`

**Theorem 4 (hockey-stick-style identity).**
`Σ_{j=r}^{n} C(j, r) = C(n+1, r+1)`
Proved by a clever bit-string double-count (bit strings of length n+1 with r+1 ones, grouped by position of the last 1).

---

### 6.5 Generalized Permutations and Combinations 🟢 HIGH (repetition/indistinguishable-object problems are very common exam material)

**Permutations with repetition (Theorem 1).** The number of r-permutations of an n-set *with repetition allowed* is `nʳ` (product rule, n choices at each of r positions).

**Combinations with repetition (Theorem 2, "stars and bars").** The number of r-combinations of an n-set with repetition allowed is:
`C(n + r − 1, r) = C(n + r − 1, n − 1)`
Derivation: represent a selection as a string of `r` stars and `n−1` bars (bars divide the n "bins," stars mark how many of each item chosen); count the ways to arrange this string.
- Useful reformulation: the number of nonnegative-integer solutions to `x1 + x2 + ··· + xn = r` is `C(n+r−1, r)`. With lower-bound constraints `xi ≥ ci`, substitute `xi' = xi − ci ≥ 0` and reduce to the same formula on the leftover total.

**Summary table (memorize this):**

| Type | Repetition? | Formula |
|---|---|---|
| r-permutations | No | `n!/(n−r)!` |
| r-combinations | No | `n!/(r!(n−r)!)` |
| r-permutations | Yes | `nʳ` |
| r-combinations | Yes | `(n+r−1)!/(r!(n−1)!)` |

**Permutations with indistinguishable objects (Theorem 3).** The number of distinct orderings of `n` objects with `n1` of type 1, `n2` of type 2, ..., `nk` of type k (Σnᵢ = n) is:
`n! / (n1! n2! ··· nk!)`
(This is the "multinomial coefficient.") Worked example: rearrangements of the letters of a word with repeated letters — place each letter type into its slots via successive combination choices, multiply.

**Distributing objects into boxes** — four cases, only the first two have clean closed forms:
1. **Distinguishable objects → distinguishable boxes**, `ni` into box i (Theorem 4): `n! / (n1!n2!···nk!)` — same formula as Theorem 3 (dealing card hands to distinct players is the classic example).
2. **Indistinguishable objects → distinguishable boxes**: equivalent to r-combinations with repetition from an n-set: `C(n+r−1, r)`.
3. **Distinguishable objects → indistinguishable boxes** (🔴 LOW priority — no closed formula): counted via **Stirling numbers of the second kind** `S(n,j)` = ways to put n distinguishable objects into j indistinguishable *nonempty* boxes; total into ≤k boxes is `Σ_{j=1}^k S(n,j)`. (Formula for S(n,j) itself uses inclusion–exclusion, covered in §8.6.)
4. **Indistinguishable objects → indistinguishable boxes** (🔴 LOW priority): equivalent to counting **partitions** of the integer n into at most k parts; no closed formula, must enumerate for small cases.

---

### 6.6 Generating Permutations and Combinations 🔴 LOW (algorithmic — likely out of scope for an intro-theory course; skim only)

- **Lexicographic order** on permutations: standard "dictionary" ordering used to generate all n! permutations systematically.
- **Algorithm 1**: given a permutation not equal to the largest (`n,n−1,...,1`), produces the *next* permutation in lex order — find the rightmost ascent `aⱼ < aⱼ₊₁`, swap in the smallest larger tail element, then sort the remaining tail ascending.
- **Algorithm 2**: generates the next larger bit string (≡ next subset) by treating bit strings as binary counters (flip trailing 1s to 0s, flip the first 0 encountered to 1).
- **Algorithm 3**: generates the next r-combination in lex order, analogous idea applied to a sorted index list.

These are useful for programming assignments (e.g., implementing `next_permutation`) but are unlikely to be central to a Discrete Structures written exam.

---

## Chapter 8: Advanced Counting Techniques

### 8.1 Applications of Recurrence Relations 🟡 MEDIUM (setting up recurrences is a classic exam skill; some classic examples like Fibonacci/Tower of Hanoi are must-know, the dynamic-programming algorithm content is 🔴 LOW/CS-specific)

A **recurrence relation** for `{aₙ}` expresses `aₙ` in terms of earlier terms, plus initial condition(s) that pin down a unique sequence.

**Classic setups to know (paraphrased):**
- **Fibonacci / rabbit population**: `fₙ = fₙ₋₁ + fₙ₋₂`, `f₁=f₂=1` — pairs of rabbits next month = pairs alive last month + newborn pairs (from pairs ≥2 months old).
- **Tower of Hanoi**: `Hₙ = 2Hₙ₋₁ + 1`, `H₁=1` — move top n−1 disks out of the way, move the biggest disk, move the n−1 disks back on top. Solved by iteration (repeated substitution) to the closed form `Hₙ = 2ⁿ − 1`.
- **Bit strings of length n with no two consecutive 0s**: `aₙ = aₙ₋₁ + aₙ₋₂` (split on whether the string ends in 1, or ends in "10"), same recurrence as Fibonacci shifted by index.
- **Codeword validity (even number of 0-digits)**: `aₙ = 8aₙ₋₁ + 10ⁿ⁻¹` — split on whether the new digit is nonzero (keeps validity, 9 choices) or the new digit is 0 appended to a previously-*invalid* (odd zero count) string.
- **Catalan numbers** (`Cₙ` = ways to fully parenthesize a product of n+1 factors): `Cₙ = Σ_{k=0}^{n−1} Cₖ Cₙ₋₁₋ₖ`, `C₀=C₁=1`. (Closed form `Cₙ = C(2n,n)/(n+1)` comes later via generating functions, §8.4.) Recognize this recurrence pattern — it shows up any time a problem "splits at the last/outermost operation."

**Dynamic programming** (🔴 LOW — CS-algorithms topic): an algorithmic paradigm for problems with *overlapping* subproblems, where you store (memoize) each subproblem's solution once computed rather than recomputing it. Book's extended example: scheduling weighted, possibly-overlapping talks to maximize total attendance, via recurrence `T(j) = max(wⱼ + T(p(j)), T(j−1))` where `p(j)` is the latest earlier talk compatible with talk j. Useful to know the *name and idea* (recursion + memoization on overlapping subproblems); the full scheduling algorithm is unlikely to be tested in an intro course.

---

### 8.2 Solving Linear Recurrence Relations 🟡 MEDIUM (characteristic-equation method is a natural, teachable technique — likely tested if the course covers recurrences at all; multiplicity/nonhomogeneous cases are more advanced, treat as stretch material)

**Definition.** A **linear homogeneous recurrence relation of degree k with constant coefficients**:
`aₙ = c₁aₙ₋₁ + c₂aₙ₋₂ + ··· + cₖaₙ₋ₖ`, with `cₖ ≠ 0`.
("Linear" = each term is a constant times a previous aⱼ; "homogeneous" = no extra standalone function of n; "constant coefficients" = the cᵢ don't depend on n.)

**Method: characteristic equation.** Try `aₙ = rⁿ`. Substituting and dividing through gives the **characteristic equation**:
`rᵏ − c₁r^{k−1} − c₂r^{k−2} − ··· − cₖ = 0`
Its roots ("characteristic roots") determine the general solution.

**Degree-2 case, distinct roots (Theorem 1).** If `r² − c₁r − c₂ = 0` has distinct roots `r₁ ≠ r₂`, the general solution is `aₙ = α₁r₁ⁿ + α₂r₂ⁿ`, with α₁, α₂ fixed by the initial conditions (solve a 2×2 linear system).
- **Worked example — closed form for Fibonacci:** roots of `r²−r−1=0` are `(1±√5)/2` (the golden ratio and its conjugate); solving for α₁,α₂ from f₀=0, f₁=1 gives Binet's formula `fₙ = (φⁿ − ψⁿ)/√5`.

**Degree-2, repeated root (Theorem 2).** If `r²−c₁r−c₂=0` has a single root `r₀` (multiplicity 2), general solution: `aₙ = α₁r₀ⁿ + α₂n·r₀ⁿ` — note the extra factor of `n` on the second term.

**General degree-k, distinct roots (Theorem 3).** `aₙ = α₁r₁ⁿ + α₂r₂ⁿ + ··· + αₖrₖⁿ`.

**General degree-k, with multiplicities (Theorem 4).** For each distinct root `rᵢ` with multiplicity `mᵢ`, contribute a term `(αᵢ,₀ + αᵢ,₁n + ··· + αᵢ,mᵢ₋₁n^{mᵢ−1})·rᵢⁿ` — i.e., a degree-`(mᵢ−1)` polynomial in n times `rᵢⁿ`. Sum over all distinct roots.

**Nonhomogeneous case.** `aₙ = c₁aₙ₋₁+···+cₖaₙ₋ₖ + F(n)` where `F(n) ≠ 0`.
**Theorem 5**: every solution = (any one particular solution `aₙ^(p)`) + (general solution of the *associated homogeneous* recurrence, i.e. same equation with `F(n)` dropped).
**Theorem 6 (form of the particular solution):** if `F(n) = (bₜnᵗ+···+b₀)·sⁿ`:
- if `s` is **not** a root of the associated homogeneous characteristic equation → try a particular solution `(pₜnᵗ+···+p₀)sⁿ` (same degree polynomial times sⁿ).
- if `s` **is** a root with multiplicity `m` → try `nᵐ(pₜnᵗ+···+p₀)sⁿ` (bump by `nᵐ` so the guess isn't already a homogeneous solution).
- Special/common case `s=1` (i.e. F(n) is just a polynomial in n, no exponential factor): still apply the same rule — check whether `1` is a characteristic root. Worked example: solving `aₙ = aₙ₋₁ + n` (sum of first n integers) recovers the familiar `n(n+1)/2` via this method, since `s=1` is a root of the trivial associated recurrence `aₙ=aₙ₋₁`, forcing a solution of the bumped form `n(p₁n+p₀)`.

---

### 8.3 Divide-and-Conquer Algorithms and Recurrence Relations 🔴 LOW (this is a CS/algorithm-analysis topic — deprioritize unless your course explicitly links Discrete Math to algorithm complexity)

**Divide-and-conquer recurrence.** If an algorithm splits a size-n problem into `a` subproblems of size `n/b` and does `g(n)` extra work to combine them:
`f(n) = a·f(n/b) + g(n)`
Examples the book sets up this way: binary search (`f(n)=f(n/2)+2`), finding max&min (`f(n)=2f(n/2)+2`), merge sort (`M(n)=2M(n/2)+n`), fast integer multiplication (`f(n)=3f(n/2)+Cn`, i.e. Karatsuba-style), Strassen's fast matrix multiplication (`f(n)=7f(n/2)+15n²/4`).

**Theorem 1** (special case, `g(n)=c` constant): if `f` is increasing and `f(n)=af(n/b)+c` (a≥1, b>1 integer, c>0):
`f(n)` is `O(n^{log_b a})` if `a>1`, or `O(log n)` if `a=1`.

**Master Theorem (Theorem 2).** If `f(n) = a·f(n/b) + c·n^d` (a≥1, b>1 integer, c>0, d≥0):
- `O(n^d)` if `a < b^d`
- `O(n^d log n)` if `a = b^d`
- `O(n^{log_b a})` if `a > b^d`

Applications: merge sort is `O(n log n)`; fast multiplication is `O(n^{log 3}) ≈ O(n^1.6)`, beating the naive `O(n²)`; Strassen's algorithm is `O(n^{log 7}) ≈ O(n^2.8)`, beating naive `O(n³)`.

**Closest-pair problem** (computational geometry example, further 🔴 LOW): recursively split points into left/right halves by x-coordinate, recurse, then check a thin strip near the dividing line for cross-region closest pairs — achieves `O(n log n)` vs. the brute-force `O(n²)`. Mechanism detail beyond the recurrence itself is unlikely to be tested in an intro course.

---

### 8.4 Generating Functions 🔴 LOW (elegant but typically a "second course" technique; flag as lowest priority of the whole set unless your syllabus explicitly names it)

**Definition 1.** The (ordinary) **generating function** for a sequence `a₀,a₁,a₂,...` is the formal power series
`G(x) = Σ_{k=0}^∞ aₖ xᵁ` (aₖ is literally read off as the coefficient of xᵏ).
A finite sequence's generating function is just a polynomial (pad with zeros).

**Key building-block series (memorize the "core" ones the book flags):**
- `1/(1−x) = Σ xᵏ` (sequence: all 1s)
- `1/(1−ax) = Σ aᵏxᵏ`
- `1/(1−x)² = Σ (k+1)xᵏ`
- `1/(1−x)ⁿ = Σ C(n+k−1,k) xᵏ` — the combinations-with-repetition generating function
- `(1+x)ⁿ = Σ C(n,k) xᵏ` — binomial theorem as a GF statement

**Extended binomial coefficient (Definition 2)**, for real `u`, integer `k≥0`:
`C(u,k) = u(u−1)···(u−k+1)/k!` (and `=1` for k=0) — lets you raise `(1+x)` to *any* real power as a formal series.

**Extended Binomial Theorem (Theorem 2):** `(1+x)ᵘ = Σ_{k=0}^∞ C(u,k) xᵏ` for `|x|<1`.
Useful identity for negative integer top: `C(−n,r) = (−1)ʳC(n+r−1,r)`, which is exactly how `(1−x)⁻ⁿ = Σ C(n+k−1,k)xᵏ` gets derived from the extended theorem.

**Two main uses:**
1. **Counting via coefficient extraction.** Model a constrained counting problem (e.g., "how many ways to distribute cookies to children with a min/max per child") as a product of polynomial/series factors (one factor per "slot," with allowed exponents = allowed quantities), then the answer is the coefficient of `xᵗᵒᵗᵃˡ` in the expanded product. Recovers the r-combination formula and the stars-and-bars formula from §6.5 as special cases (and gives a slick GF-based proof of the binomial theorem itself, and of `C(n,k)`'s formula).
2. **Solving recurrence relations.** Define `G(x) = Σaₖxᵏ`, translate the recurrence relation into an algebraic equation for `G(x)` (using shifting tricks like `xG(x) = Σaₖ₋₁xᵏ`), solve algebraically for a closed form of `G(x)`, then read off `aₙ` as the coefficient — often by matching against the "core" series list above.

Sample worked pattern (paraphrased): solving `aₖ = 3aₖ₋₁`, `a₀=2` by GF gives `(1−3x)G(x)=2`, so `G(x)=2/(1−3x) = Σ 2·3ᵏxᵏ`, i.e. `aₖ=2·3ᵏ` — same answer iteration would give directly, but the GF machinery generalizes to messier recurrences (e.g. with an extra `10ⁿ⁻¹` term) where guessing a particular-solution form is more work.

---

### 8.5 Inclusion–Exclusion 🟢 HIGH (the two-set and three-set cases are core; the general n-set theorem is very likely tested)

**Two-set case** (already seen in §6.1 as the "subtraction rule"): `|A∪B| = |A|+|B|−|A∩B|`.

**Three-set case** (derived by "overcount, then correct" reasoning — sum singles, subtract pairwise intersections, add back the triple intersection since it got subtracted out too many times):
`|A∪B∪C| = |A|+|B|+|C| − |A∩B|−|A∩C|−|B∩C| + |A∩B∩C|`

**General Principle of Inclusion–Exclusion (Theorem 1).** For finite sets `A₁,...,Aₙ`:
`|A₁∪···∪Aₙ| = Σ|Aᵢ| − Σ|Aᵢ∩Aⱼ| + Σ|Aᵢ∩Aⱼ∩Aₖ| − ··· + (−1)ⁿ⁺¹|A₁∩···∩Aₙ|`
(sum over all single sets, then all pairs, then all triples, alternating sign; total of `2ⁿ−1` terms).
**Proof idea**: an element in exactly `r` of the sets is counted `C(r,1)−C(r,2)+C(r,3)−···` times by the RHS, and this alternating sum telescopes to exactly 1 (via the binomial-coefficient alternating-sum identity from §6.4, Corollary 2). So every element of the union gets counted exactly once.

**Worked-example pattern (paraphrase):** "students majoring in CS or math or both" style problems (2-set case, solve for one unknown quantity like `|A∩B|` if `|A∪B|` is given); "students taking Spanish/French/Russian" (3-set case, solve for the triple intersection given the union and all pairwise/singles).

---

### 8.6 Applications of Inclusion–Exclusion 🟢 HIGH (derangements and the onto-functions count are classic, very testable results; sieve-of-Eratosthenes application is a nice illustration but more of a number-theory tie-in)

**General setup**: given `n` "properties" `P₁,...,Pₙ` a general element of a universe of size `N` may or may not satisfy, let `N(Pᵢ)` = count having property i, `N(PᵢPⱼ)` = count having both, etc. Then the count having **none** of the properties is:
`N(P̄₁P̄₂···P̄ₙ) = N − ΣN(Pᵢ) + ΣN(PᵢPⱼ) − ΣN(PᵢPⱼPₖ) + ··· + (−1)ⁿN(P₁P₂···Pₙ)`
— a direct restatement of Theorem 1 in "property" language, and the natural way inclusion–exclusion gets *applied* to real counting problems.

**Worked-example pattern — bounded integer solutions (paraphrase):** count solutions to `x₁+x₂+x₃=11` with each `xᵢ` capped above (e.g. `x₁≤3`). Let `Pᵢ` = "`xᵢ` exceeds its cap." Compute the unconstrained total via stars-and-bars (§6.5), then subtract/add the over-cap cases (each itself a stars-and-bars count on a reduced total, since "at least cap+1" can be pre-allocated and the remainder redistributed freely).

**Sieve of Eratosthenes via inclusion–exclusion**: count primes ≤ N by inclusion–exclusion on "divisible by 2," "divisible by 3," "divisible by 5," "divisible by 7" (the primes ≤ √N), since a composite ≤ N must have a prime factor ≤ √N.

**Number of onto (surjective) functions (Theorem 1).** From an m-set to an n-set (m≥n):
`nᵐ − C(n,1)(n−1)ᵐ + C(n,2)(n−2)ᵐ − ··· + (−1)ⁿ⁻¹C(n,n−1)·1ᵐ`
Derivation: let `Pᵢ` = "element i of the codomain is missed"; onto = none of the `Pᵢ` hold; apply inclusion–exclusion, noting `N(any m of the Pᵢ together) = (n−m)ᵐ` (functions avoiding those m target elements).
- **Connection to Stirling numbers**: number of onto functions `= n!·S(m,n)` (from §6.5), giving a formula for Stirling numbers of the second kind via this theorem.

**Derangements.** A **derangement** is a permutation leaving no element in its original position (i.e., a permutation with no fixed points).
**Theorem 2.** The number of derangements of n objects:
`Dₙ = n!·(1 − 1/1! + 1/2! − 1/3! + ··· + (−1)ⁿ/n!)`
Derivation: let `Pᵢ` = "element i is fixed"; derangement = none of the `Pᵢ` hold; apply inclusion–exclusion with `N(any m of the Pᵢ together) = (n−m)!` (fix those m positions, permute the rest freely), and simplify using `C(n,m)(n−m)! = n!/m!`.
- **Hatcheck problem** (classic application): probability a random permutation is a derangement (nobody gets their own hat back) is `Dₙ/n! = 1 − 1/1! + 1/2! − ··· + (−1)ⁿ/n!`, which converges quickly to `1/e ≈ 0.368` as n grows — a nice "surprising constant" result worth remembering conceptually even if the derivation isn't reproduced on an exam.

---

## Quick-reference formula sheet

**Chapter 6**
- Product rule: `n1·n2·…`; Sum rule: `n1+n2+…` (disjoint); Subtraction: `n1+n2−overlap`; Division: `n/d`
- Pigeonhole: `⌈N/k⌉` in some box when N objects, k boxes
- `P(n,r) = n!/(n−r)!`
- `C(n,r) = n!/(r!(n−r)!) = C(n,n−r)`
- Binomial theorem: `(x+y)ⁿ = Σ C(n,j) x^{n−j}y^j`
- Pascal: `C(n+1,k) = C(n,k−1)+C(n,k)`
- r-permutations w/ repetition: `nʳ`
- r-combinations w/ repetition (stars & bars): `C(n+r−1,r)`
- Multinomial / indistinguishable-object permutations: `n!/(n1!n2!···nk!)`

**Chapter 8**
- Linear homogeneous recurrence, distinct roots: `aₙ = α1r1ⁿ+α2r2ⁿ+…`
- Repeated root (mult. m): polynomial-in-n of degree m−1, times `rⁿ`
- Nonhomogeneous: particular + homogeneous solution; guess `P(n)sⁿ` (or `nᵐP(n)sⁿ` if s is a root of multiplicity m)
- Master theorem: `f(n)=af(n/b)+cnᵈ` → `O(n^d)`, `O(n^d log n)`, or `O(n^{log_b a})` depending on how a compares to `b^d`
- Generating function: `G(x) = Σaₖxᵏ`; `1/(1−x)ⁿ = Σ C(n+k−1,k)xᵏ`
- Inclusion–exclusion (n sets): alternating sum over all 2ⁿ−1 nonempty intersections
- Onto functions: `Σ_{i=0}^{n} (−1)^i C(n,i)(n−i)ᵐ` (m≥n; the theorem's form written as an alternating sum)
- Derangements: `Dₙ = n!·Σ_{i=0}^n (−1)^i/i!`

---

## Suggested study focus for "Counting Techniques I & II"

Based on how a typical two-lecture intro module splits this material:

**Counting Techniques I** (likely): §6.1 (product/sum/subtraction/division rules), §6.2 (pigeonhole), §6.3 (permutations & combinations) — these are the bread-and-butter of any first counting unit.

**Counting Techniques II** (likely): §6.4 (binomial theorem/Pascal — at least the theorem and Pascal's identity), §6.5 (repetition & indistinguishable objects — very commonly tested, stars-and-bars is a must-know), and possibly §8.5/§8.6 (inclusion–exclusion, derangements) if the course extends into it.

**Lower priority / possibly out of scope**: §6.6 (algorithm generation — programming-flavored), §8.1's dynamic-programming portion, §8.3 (divide-and-conquer/master theorem — this is really an algorithms-course topic), §8.4 (generating functions — a "second pass" technique, elegant but not typically core to a first discrete-math course unless the syllabus explicitly lists it). §8.2 (solving linear recurrences via characteristic equations) is a toss-up — include if your course's syllabus mentions "recurrence relations" as a named topic, since Fibonacci-style problems are popular exam fodder; otherwise deprioritize the nonhomogeneous/multiplicity edge cases specifically.
