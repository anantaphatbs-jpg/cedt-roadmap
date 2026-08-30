# Chapter 4: Number Theory and Cryptography — Study Notes
*(Rosen, Discrete Mathematics and Its Applications, 7th ed., book pp. 237–306)*

---

## 4.1 Divisibility and Modular Arithmetic

**Definition 1 (divides).** For integers $a \neq 0$ and $b$: $a \mid b$ ("a divides b") means there exists an integer $c$ with $b = ac$. Then $a$ is a **factor**/**divisor** of $b$, and $b$ is a **multiple** of $a$.

**Theorem 1.** Let $a, b, c$ be integers, $a\neq 0$.
(i) If $a\mid b$ and $a\mid c$, then $a \mid (b+c)$.
(ii) If $a\mid b$, then $a \mid bc$ for any integer $c$.
(iii) If $a\mid b$ and $b\mid c$, then $a\mid c$ (transitivity).

**Corollary 1.** If $a\mid b$ and $a\mid c$, then $a \mid (mb+nc)$ for any integers $m,n$ (linear combinations preserve divisibility).

**Theorem 2 (Division Algorithm).** For integer $a$ and positive integer $d$, there exist *unique* integers $q,r$ with $0\le r<d$ such that $a = dq+r$.
- $d$ = divisor, $a$ = dividend, $q = a\ \text{div}\ d$ (quotient), $r = a\ \text{mod}\ d$ (remainder).
- Remainder is always non-negative, even if $a<0$ (e.g., $-11 = 3(-4)+1$, so $-11\ \text{div}\ 3=-4$, $-11\ \text{mod}\ 3=1$, **not** $-2$).

**Definition 3 (Congruence).** For positive integer $m$: $a \equiv b \pmod m$ iff $m \mid (a-b)$. $m$ is the **modulus**.

**Theorem 3.** $a\equiv b\pmod m \iff a\bmod m = b\bmod m$ (same remainder).

**Theorem 4.** $a \equiv b \pmod m \iff \exists k\in\mathbb{Z}: a = b+km$.

**Theorem 5.** If $a\equiv b\pmod m$ and $c\equiv d\pmod m$, then
$$a+c \equiv b+d \pmod m \qquad\text{and}\qquad ac\equiv bd \pmod m.$$
(Congruences can be added and multiplied like equations — but **not divided** freely: e.g. $ac\equiv bc\pmod m$ does *not* imply $a\equiv b\pmod m$ in general.)

**Corollary 2.**
$$(a+b)\bmod m = ((a\bmod m)+(b\bmod m))\bmod m,\qquad ab\bmod m = ((a\bmod m)(b\bmod m))\bmod m.$$

**Arithmetic mod $m$ ($\mathbb{Z}_m$).** On $\{0,1,\dots,m-1\}$, define $a+_m b=(a+b)\bmod m$, $a\cdot_m b = (ab)\bmod m$. These satisfy closure, associativity, commutativity, identities ($0$ for $+$, $1$ for $\cdot$), additive inverses ($m-a$ inverts $a$), and distributivity — i.e. $\mathbb{Z}_m$ is a **commutative ring**. Not every nonzero element has a multiplicative inverse (e.g. $2$ has none mod $6$).

**Worked example (paraphrase):** Is $19$ congruent to $9$ mod $5$? $19-9=10$, and $5\mid10$, so yes, $19\equiv9\pmod5$. Also $19\bmod5 = 4 = 9\bmod5$, confirming Theorem 3.

---

## 4.2 Integer Representations and Algorithms

**Theorem 1 (base-$b$ expansion).** For integer base $b>1$, every positive integer $n$ has a *unique* representation
$$n = a_kb^k + a_{k-1}b^{k-1}+\cdots+a_1b+a_0,\quad 0\le a_i<b,\ a_k\neq0,$$
written $(a_k a_{k-1}\dots a_1 a_0)_b$. Special cases: binary ($b=2$), octal ($b=8$), hexadecimal ($b=16$, digits 0–9, A–F for 10–15).

**Base conversion algorithm.** Repeatedly divide $n$ by $b$; the sequence of remainders (least significant first) gives the digits. Formally (Algorithm 1): set $q=n$; while $q\neq0$: next digit $= q\bmod b$, then $q := q\ \text{div}\ b$.

**Binary ↔ octal/hex shortcut:** group binary digits into blocks of 3 (octal) or 4 (hex) from the right, pad with leading zeros; each block maps to one octal/hex digit directly (from Table 1 of the book).

**Worked example (paraphrase):** Convert $500_{10}$ to hex. $500 = 16\cdot31+4$; $31=16\cdot1+15$; $1=16\cdot0+1$. Remainders bottom-to-top: $1,15(\text{F}),4$ → $(1F4)_{16}$.

### Integer arithmetic algorithms (bit-complexity)

- **Addition (Algorithm 2):** ripple-carry addition of two $n$-bit numbers, bit by bit with carry. Complexity: $O(n)$ bit operations.
- **Multiplication (Algorithm 3):** for each bit $b_j$ of $b$, form partial product $c_j = a$ shifted $j$ places if $b_j=1$ (else 0); sum all $c_j$. Complexity: $O(n^2)$ bit operations (shifts $O(n^2)$, additions $O(n^2)$). A faster algorithm exists using $O(n^{1.585})$ operations (Section 8.3, not detailed here).
- **div/mod (Algorithm 4):** brute-force repeated subtraction of $d$ from $|a|$, counting subtractions as quotient; adjusts sign at the end. Not efficient ($O(q\log a)$); a smarter algorithm achieves $O(n^2)$ bit operations for $n$-bit numbers.

**Modular exponentiation (Algorithm 5, "fast/repeated squaring").** To compute $b^n \bmod m$ efficiently without computing the huge number $b^n$ first:
- Write $n$ in binary: $n=(a_{k-1}\dots a_1a_0)_2$.
- Maintain `power` $= b^{2^i}\bmod m$ by repeated squaring; multiply it into the running result `x` whenever bit $a_i=1$, reducing mod $m$ after every multiplication.
```
x := 1; power := b mod m
for i := 0 to k-1:
    if a_i == 1: x := (x * power) mod m
    power := (power * power) mod m
return x   # = b^n mod m
```
Complexity: $O((\log m)^2 \log n)$ bit operations — dramatically better than naive exponentiation.

**Worked example (paraphrase):** Compute $5^{13} \bmod 7$. Binary of $13$ is $1101$. Squaring chain mod 7: $5^1=5$, $5^2=25\equiv4$, $5^4\equiv4^2=16\equiv2$, $5^8\equiv2^2=4$. Since $13=8+4+1$, multiply the terms for bits set: $5^8\cdot5^4\cdot5^1 \equiv 4\cdot2\cdot5=40\equiv5\pmod7$ (reducing mod 7 at each multiplication step as in the algorithm).

---

## 4.3 Primes and Greatest Common Divisors

**Definition 1.** An integer $p>1$ is **prime** if its only positive divisors are $1$ and $p$; otherwise (for integers $>1$) it is **composite**.

**Theorem 1 (Fundamental Theorem of Arithmetic).** Every integer $>1$ can be written *uniquely* as a prime, or a product of primes in nondecreasing order (existence proved via induction in Ch.5; uniqueness proved later in this section using Bézout's theorem).

**Theorem 2.** If $n$ is composite, it has a prime divisor $\le \sqrt n$. → basis of **trial division**: to test primality of $n$, try dividing by all primes up to $\sqrt n$.

**Sieve of Eratosthenes:** to list all primes $\le N$, start with all integers $2..N$; repeatedly take the smallest unmarked number $p$, mark all multiples of $p$ (other than $p$) as composite, move to the next unmarked number; stop once $p>\sqrt N$. Remaining unmarked numbers are prime.

**Theorem 3.** There are infinitely many primes. **Proof (Euclid, by contradiction):** assume finite list $p_1,\dots,p_n$; let $Q=p_1p_2\cdots p_n+1$. No $p_i$ divides $Q$ (each divides $Q - p_1\cdots p_n = 1$'s complement — contradiction), so $Q$ has a prime factor not in the list (or is itself prime) — contradiction.

**Mersenne primes:** primes of the form $2^p-1$ where $p$ is also prime (necessary, not sufficient — e.g. $2^{11}-1=2047=23\cdot89$ is *not* prime).

**Theorem 4 (Prime Number Theorem, stated without proof).** The ratio (number of primes $\le x$) / ($x/\ln x$) $\to 1$ as $x\to\infty$. Consequence: the "density" of primes near $n$ is about $1/\ln n$.

**Open conjectures (mentioned, not proved):** Goldbach's conjecture (every even $n>2$ is a sum of two primes), infinitude of primes $n^2+1$, the twin prime conjecture (infinitely many $p, p+2$ both prime).

**Definition 2 (gcd).** For $a,b$ not both zero, $\gcd(a,b)$ = largest integer dividing both.
**Definition 3.** $a,b$ are **relatively prime** if $\gcd(a,b)=1$.
**Definition 4.** $a_1,\dots,a_n$ are **pairwise relatively prime** if $\gcd(a_i,a_j)=1$ for every $i\neq j$.

**gcd/lcm via prime factorization.** If $a=\prod p_i^{a_i}$, $b=\prod p_i^{b_i}$ (union of primes, zero exponents allowed), then
$$\gcd(a,b)=\prod p_i^{\min(a_i,b_i)}, \qquad \text{lcm}(a,b)=\prod p_i^{\max(a_i,b_i)}.$$
**Theorem 5.** $ab = \gcd(a,b)\cdot\text{lcm}(a,b)$.

**Euclidean Algorithm.** Based on **Lemma 1**: if $a=bq+r$, then $\gcd(a,b)=\gcd(b,r)$. Repeatedly replace $(a,b)$ with $(b, a\bmod b)$ until remainder is 0; the last nonzero remainder is the gcd. Pseudocode:
```
x := a; y := b
while y != 0: r := x mod y; x := y; y := r
return x   # gcd(a,b)
```
Much faster than factoring both numbers ($O(\log b)$ divisions, proven in Ch. 5).

**Worked example (paraphrase):** $\gcd(48,18)$: $48=18\cdot2+12$; $18=12\cdot1+6$; $12=6\cdot2+0$ → gcd $=6$.

**Theorem 6 (Bézout's Theorem).** For positive integers $a,b$, there exist integers $s,t$ (**Bézout coefficients**) such that $\gcd(a,b)=sa+tb$ (**Bézout's identity**). Found by running the Euclidean algorithm forward, then substituting backward through each equation to express the gcd as a combination of $a$ and $b$ (or in one pass via the *extended* Euclidean algorithm).

**Worked example (paraphrase):** For $a=40,b=15$: $40=15\cdot2+10$; $15=10\cdot1+5$; $10=5\cdot2+0$ → $\gcd=5$. Back-substitute: $5=15-10$, and $10=40-2\cdot15$, so $5=15-(40-2\cdot15)=3\cdot15-1\cdot40$. So $s=-1,t=3$: $-1(40)+3(15)=5$. ✓

**Lemma 2.** If $\gcd(a,b)=1$ and $a\mid bc$, then $a\mid c$. (Proved via Bézout: $sa+tb=1$; multiply by $c$.)
**Lemma 3.** If prime $p \mid a_1a_2\cdots a_n$, then $p\mid a_i$ for some $i$. (Used to prove uniqueness of prime factorization.)

**Theorem 7.** If $ac\equiv bc\pmod m$ and $\gcd(c,m)=1$, then $a\equiv b\pmod m$ (you *can* cancel a factor from a congruence, but only if that factor is coprime to the modulus).

---

## 4.4 Solving Congruences

**Inverse of $a$ modulo $m$:** an integer $\bar a$ with $a\bar a \equiv 1 \pmod m$.

**Theorem 1.** If $\gcd(a,m)=1$ ($m>1$), an inverse of $a$ mod $m$ exists and is unique mod $m$. (Proof: from Bézout, $sa+tm=1 \Rightarrow sa\equiv1\pmod m$, so $s$ is the inverse.)

**Method:** run the Euclidean algorithm on $(a,m)$, then back-substitute (as in §4.3) to get $sa+tm=1$; $s\bmod m$ is the inverse.

**Worked example (paraphrase):** Find the inverse of $3\bmod11$. $11=3\cdot3+2$; $3=2\cdot1+1$; back-sub: $1=3-2=3-(11-3\cdot3)=4\cdot3-11$. So $s=4$: inverse of $3$ mod $11$ is $4$ (check: $3\cdot4=12\equiv1\pmod{11}$ ✓).

**Solving linear congruences $ax\equiv b\pmod m$:** if $\gcd(a,m)=1$, multiply both sides by the inverse $\bar a$ of $a$: $x\equiv \bar a b \pmod m$.

**Chinese Remainder Theorem (Theorem 2).** If $m_1,\dots,m_n$ are pairwise relatively prime (each $>1$) and $a_1,\dots,a_n$ arbitrary integers, the system
$$x\equiv a_1\pmod{m_1},\ \dots,\ x\equiv a_n\pmod{m_n}$$
has a *unique* solution modulo $m=m_1m_2\cdots m_n$.

**Construction (proof method):** let $M_k = m/m_k$; since $\gcd(m_k,M_k)=1$, find $y_k$ = inverse of $M_k$ mod $m_k$. Then $x = \sum_k a_k M_k y_k \pmod m$ is the solution (each term vanishes mod every modulus except its own, where it equals $a_k$).

**Worked example (paraphrase, "remainder puzzle"):** Find $x$ with $x\equiv1\pmod3,\ x\equiv2\pmod4,\ x\equiv3\pmod5$. Here $m=60$. $M_1=20$: inverse of $20$ mod $3$ (i.e. $2\bmod3$) is $2$. $M_2=15$: inverse of $15$ mod $4$ (i.e. $3\bmod4$) is $3$. $M_3=12$: inverse of $12$ mod $5$ (i.e. $2\bmod5$) is $3$. $x \equiv 1\cdot20\cdot2 + 2\cdot15\cdot3+3\cdot12\cdot3 = 40+90+108=238\equiv 238-3\cdot60=58\pmod{60}$. Check: $58\bmod3=1$✓, $58\bmod4=2$✓, $58\bmod5=3$✓.

**Alternative: back-substitution method** — solve congruences one at a time, converting each solved congruence $x\equiv a\pmod m$ into $x=mt+a$ and substituting into the next congruence, solving for $t$, and repeating.

**Application — computer arithmetic with large integers:** represent a large integer $a<m=m_1\cdots m_n$ (pairwise coprime moduli) as the tuple $(a\bmod m_1,\dots,a\bmod m_n)$; do arithmetic (e.g. addition) componentwise on small numbers, then use CRT to recover the actual large-integer result. Enables parallel computation with small-integer hardware.

**Fermat's Little Theorem (Theorem 3).** If $p$ is prime and $p\nmid a$, then $a^{p-1}\equiv1\pmod p$. Equivalently, for *every* integer $a$: $a^p\equiv a\pmod p$.

**Worked example (paraphrase):** Find $5^{403}\bmod 11$. By Fermat, $5^{10}\equiv1\pmod{11}$. $403 = 40\cdot10+3$, so $5^{403}=(5^{10})^{40}\cdot5^3\equiv1\cdot125\equiv125-11\cdot11=4\pmod{11}$.

**Pseudoprimes.** $n$ is a **pseudoprime to base $b$** if $n$ is composite but $b^{n-1}\equiv1\pmod n$ (it "fools" the Fermat test). E.g., $341=11\cdot31$ is a pseudoprime to base 2, since $2^{340}\equiv1\pmod{341}$ despite $341$ being composite.

**Carmichael numbers (Definition 2):** composite $n$ that is a pseudoprime to *every* base $b$ coprime to $n$ — these fool the Fermat test no matter what base is tried. Example: $561=3\cdot11\cdot17$ is a Carmichael number (shown by checking $b^{560}\equiv1$ mod each of $3,11,17$ via Fermat, then combining via CRT-style reasoning).

**Primitive roots & discrete logarithms.**
- **Definition 3.** $r$ is a **primitive root modulo prime $p$** if every nonzero element of $\mathbb{Z}_p$ is some power of $r$ (i.e. the powers of $r$ generate the whole multiplicative group).
- **Definition 4.** If $r$ is a primitive root mod $p$ and $r^e \equiv a \pmod p$ ($0\le e\le p-1$), then $e$ is the **discrete logarithm** of $a$ to base $r$, written $\log_r a = e$.
- Every prime $p$ has at least one primitive root (stated without proof).
- The **discrete logarithm problem** (given $p, r, a$, find $e$) has no known efficient (polynomial-time) algorithm — this hardness underlies several cryptographic protocols (Diffie–Hellman, in §4.6).

**Worked example (paraphrase):** Is $2$ a primitive root mod $7$? Powers of 2 mod 7: $2^1=2,2^2=4,2^3=1$ — cycle length 3, doesn't hit $3,5,6$, so **not** a primitive root. Try $3$: $3^1=3,3^2=2,3^3=6,3^4=4,3^5=5,3^6=1$ — hits all of $\{1,...,6\}$, so $3$ **is** a primitive root mod 7.

---

## 4.5 Applications of Congruences

**Hashing.** A hash function $h(k) = k \bmod m$ maps a large key (e.g. a 10-digit ID) to one of $m$ memory slots. Collisions (two keys mapping to the same slot) are common since keys usually outnumber slots; resolved e.g. by **linear probing**: if slot $h(k)$ is occupied, try $h(k)+1, h(k)+2,\dots \pmod m$ until a free slot is found.

**Pseudorandom numbers — Linear Congruential Method.** Choose modulus $m$, multiplier $a$ ($2\le a<m$), increment $c$ ($0\le c<m$), seed $x_0$. Generate
$$x_{n+1} = (ax_n + c) \bmod m.$$
Numbers repeat once a value recurs (period at most $m$). A **pure multiplicative generator** uses $c=0$.

**Worked example (paraphrase):** With $m=9, a=4, c=3, x_0=1$: $x_1=(4\cdot1+3)\bmod9=7$; $x_2=(4\cdot7+3)\bmod9=31\bmod9=4$; $x_3=(4\cdot4+3)\bmod9=19\bmod9=1=x_0$ — the sequence $1,7,4,1,7,4,\dots$ repeats with period 3.

**Check digits.** An extra digit, computed from the others via a congruence, catches transmission/printing errors.
- **Parity bit:** for bits $x_1\dots x_n$, append $x_{n+1} = (x_1+\cdots+x_n)\bmod2$. Detects any *odd* number of bit-flip errors, but not an even number.
- **UPC (12 digits):** check digit chosen so $3x_1+x_2+3x_3+x_4+\cdots+3x_{11}+x_{12}\equiv0\pmod{10}$ (alternating weights 3,1).
- **ISBN-10 (10 digits, last may be the letter X = 10):** chosen so $\sum_{i=1}^{10} i\,x_i \equiv 0 \pmod{11}$.
- These weighted check-digit schemes are specifically designed (using the modulus and coprimality of weight-differences to it) to catch **every single-digit error** and **every adjacent-transposition error** — proved algebraically in the text using the same congruence manipulation as Theorem 5/7 of earlier sections.

**Worked example (paraphrase, ISBN check digit):** First 9 digits $013490518$. Weighted sum: $1(0)+2(1)+3(3)+4(4)+5(9)+6(0)+7(5)+8(1)+9(8) = 0+2+9+16+45+0+35+8+72=187$. Need $x_{10}$ such that $187+10x_{10}\equiv0\pmod{11}$; $187\bmod11=1$, so $10x_{10}\equiv-1\equiv10\pmod{11}\Rightarrow x_{10}\equiv1\pmod{11}$ (since $10\equiv-1$, $-1\cdot x_{10}\equiv-1\Rightarrow x_{10}\equiv1$). Check digit is $1$.

---

## 4.6 Cryptography

**Vocabulary.** *Plaintext* = original message; *ciphertext* = encoded message; *encryption*/*decryption* = the transforms between them; *key* = parameter controlling a family of encryption functions; *cryptanalysis* = breaking a cipher without the key.

### Classical (private-key) ciphers

**Shift cipher (Caesar cipher generalized).** Map each letter to $\mathbb{Z}_{26}$ ($A=0,\dots,Z=25$). Encrypt: $f(p) = (p+k)\bmod26$. Decrypt: $f^{-1}(c)=(c-k)\bmod26$. Caesar's original used $k=3$.

**Affine cipher.** $f(p) = (ap+b)\bmod26$, requires $\gcd(a,26)=1$ for $f$ to be a bijection (invertible). Decryption: $p = \bar a(c-b)\bmod26$, where $\bar a$ is the inverse of $a$ mod 26.

**Worked example (paraphrase, shift cipher):** Encrypt "HELLO" with $k=5$. Numeric: $7,4,11,11,14$. Add 5, mod 26: $12,9,16,16,19$ → letters $M,J,Q,Q,T$ → "MJQQT".

**Cryptanalysis of shift ciphers — frequency analysis.** English letter frequencies are uneven (E≈13%, T≈9%, A/O≈8%, ...). Find the most frequent ciphertext letter, hypothesize it maps from the most frequent plaintext letter (E), compute the implied shift $k$, and check if the decrypted text makes sense; if not, try the next most common plaintext letter (T), etc.

**Block ciphers.** Instead of encrypting single characters (**character**/**monoalphabetic** ciphers, vulnerable to frequency analysis), encrypt fixed-size blocks of letters together. A simple example is the **transposition cipher**: pick a permutation $\sigma$ of $\{1,\dots,m\}$; split plaintext into blocks of $m$ letters; block $p_1\dots p_m$ becomes $p_{\sigma(1)}\dots p_{\sigma(m)}$. Decrypt with $\sigma^{-1}$.

**Definition (Cryptosystem).** A 5-tuple $(P,C,K,E,D)$: sets of plaintexts, ciphertexts, keys, encryption functions, decryption functions, with $D_k(E_k(p))=p$ for every key $k$ and plaintext $p$.

**Private vs. public key.** In a **private-key** system, knowing the encryption key quickly gives the decryption key (e.g. shift cipher: knowing $+k$ gives you $-k$) — so both parties must share a secret. AES is the modern standard. In a **public-key** system (introduced 1970s), the encryption key is public but does not reveal the decryption key in practical time.

### RSA Cryptosystem

Each user's key is $(n,e)$ where $n=pq$ (product of two large distinct primes) and $e$ is coprime to $(p-1)(q-1)$.

- **Encrypt:** split the numerically-encoded message into blocks $M$ (each $< n$); ciphertext $C = M^e \bmod n$ (computed via fast modular exponentiation, §4.2 Algorithm 5).
- **Decrypt:** need $d$, the inverse of $e$ modulo $(p-1)(q-1)$ (found via Extended Euclid, requires knowing $p,q$). Then $M = C^d \bmod n$.
- **Why it works:** since $de \equiv 1 \pmod{(p-1)(q-1)}$, write $de = 1+k(p-1)(q-1)$. By Fermat's Little Theorem, $M^{p-1}\equiv1\pmod p$ and $M^{q-1}\equiv1\pmod q$ (assuming $\gcd(M,pq)=1$), so $C^d = M^{de} \equiv M \pmod p$ and $\equiv M\pmod q$; by the Chinese Remainder Theorem, $C^d \equiv M \pmod{pq}=\pmod n$.
- **Security:** anyone can encrypt using public $(n,e)$; decrypting (finding $d$) without knowing $p,q$ requires factoring $n$ — believed computationally infeasible for large (200+ digit) primes, though no proof of hardness exists. Finding large primes is fast (probabilistic primality tests); factoring their product is (believed) slow.

**Worked example (paraphrase, small numbers for illustration only — NOT secure at this size):** $p=5,q=11 \Rightarrow n=55$, $(p-1)(q-1)=40$. Pick $e=7$ (coprime to 40). To encrypt $M=2$: $C = 2^7 \bmod 55 = 128 \bmod 55 = 18$. To decrypt, find $d$ = inverse of $7$ mod $40$: $7\cdot23=161=4\cdot40+1$, so $d=23$. Check: $C^d = 18^{23}\bmod55$ should equal $2$ (verifiable by repeated-squaring, matching the modular exponentiation algorithm from §4.2).

### Cryptographic protocols

**Diffie–Hellman key exchange.** Lets two parties agree on a shared secret over a public channel, without ever transmitting the secret itself.
1. Agree publicly on a prime $p$ and a primitive root $\alpha$ of $p$.
2. Alice picks secret $k_1$, sends $\alpha^{k_1}\bmod p$.
3. Bob picks secret $k_2$, sends $\alpha^{k_2}\bmod p$.
4. Alice computes $(\alpha^{k_2})^{k_1}\bmod p$; Bob computes $(\alpha^{k_1})^{k_2}\bmod p$ — both equal $\alpha^{k_1k_2}\bmod p$, the shared key.
- Security rests on the hardness of the **discrete logarithm problem**: an eavesdropper sees $p,\alpha,\alpha^{k_1}\bmod p,\alpha^{k_2}\bmod p$ but (as far as known) cannot efficiently recover $k_1$ or $k_2$ from these.

**Worked example (paraphrase):** $p=23$, primitive root $\alpha=5$. Alice picks $k_1=6$, sends $5^6\bmod23=8$. Bob picks $k_2=15$, sends $5^{15}\bmod23=19$. Alice computes $19^6\bmod23$; Bob computes $8^{15}\bmod23$ — both equal the shared secret (same value by the identity $\alpha^{k_1k_2}\bmod p$).

**Digital signatures (via RSA).** Alice has public key $(n,e)$, private key $d$. To "sign" message $M$ so recipients know it's from her, she computes $S = M^d \bmod n$ (applying her *decryption* function) and sends $S$. Anyone can verify by computing $S^e \bmod n$ using her *public* key — since $E(D(M))=M$, this recovers $M$, and only someone who knew Alice's private $d$ could have produced an $S$ that inverts correctly under her public $e$.

---

## Key Terms Recap (for quick review)

| Term | Meaning |
|---|---|
| $a\mid b$ | $\exists c: b=ac$ |
| $\gcd(a,b)$ | largest common divisor |
| lcm$(a,b)$ | smallest common multiple |
| relatively prime | $\gcd=1$ |
| $a\equiv b \pmod m$ | $m\mid(a-b)$ |
| Bézout coefficients | $s,t$ with $sa+tb=\gcd(a,b)$ |
| inverse of $a$ mod $m$ | $\bar a$ with $a\bar a\equiv1\pmod m$ |
| pseudoprime (base $b$) | composite $n$ with $b^{n-1}\equiv1\pmod n$ |
| Carmichael number | pseudoprime to *every* coprime base |
| primitive root mod $p$ | generator of all of $\mathbb{Z}_p^*$ by powers |
| discrete log | exponent $e$ with $r^e\equiv a\pmod p$ |
| shift/affine cipher | $f(p)=(p+k)$ / $(ap+b)\bmod26$ |
| RSA key | $(n,e)$, $n=pq$; decrypt with $d=e^{-1}\bmod(p-1)(q-1)$ |
