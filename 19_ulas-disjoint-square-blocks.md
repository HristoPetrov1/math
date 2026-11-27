# 19. Ulas 不相交块平方积猜想

- **英文原名**: Ulas’s disjoint-block square-product conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证 🟡）
- **Directory**: `results/ulas-disjoint-square-blocks/`
- **Matched Lean Files**: `lean/Conjectures/UlasDisjointSquareBlocks.lean`

---

## 文字说明与证明

### `README.md`

# Ulas’s disjoint-block square-product conjecture

Lean formalization is **incomplete**. The checked [general construction and reduction](../../lean/Conjectures/UlasDisjointSquareBlocks.lean) proves infinitely many collections at every positive multiple of a constructed count, for every positive block length. Prime-avoiding tail counts remain unformalized. See [exact scope and remaining work](FORMALIZATION.md) and the [verification receipt](../../docs/verification/lean-ulas-20261124-162051/verification.json).

**Proved.** For every fixed common block length, proves infinitely many disjoint square-product collections at every sufficiently large fixed number of blocks. An affine-polynomial family gives one repeatable block count; multiplicative signs and binary codes fill the remaining residues.

- [Complete proof](PROOF.md)
- [Stronger bounded mixed-length theorem](MIXED-LENGTHS.md)
- [Independent audit and earlier work](AUDIT.md)
- [Discovery issue #474](https://github.com/1337isnot1337/solved-conjectures/issues/474)

### `PROOF.md`

# Ulas’s conjecture on products of disjoint blocks

**Theorem.** For every fixed integer \(\ell\ge2\), there is an integer \(R_\ell\) such that for every integer \(r\ge R_\ell\), there are infinitely many collections of exactly \(r\) pairwise disjoint intervals of positive integers, each of length \(\ell\), whose product is a square.

This proves Ulas’s Conjecture 4 (p. 333), which asks for a common block length \(\ell\ge5\) and for every fixed sufficiently large block count, where the threshold can depend on \(\ell\). The proof gives infinitely many distinct collections; it does not require that the least integer used tend to infinity along this family. It does not claim a uniform threshold as the block length grows (Erdős #930), nor does the theorem cover an arbitrary prescribed mixed-length list.

Write \(P_\ell(x)=\prod_{i=1}^{\ell}(x+i)\). The structure of the proof is to construct an infinite family at one fixed cardinality \(r_0\), then fill out all residue classes modulo \(r_0\) using finite square products far away from any fixed initial segment.

## 1. Infinitely many solutions at a fixed cardinality

Choose a positive integer \(A\) with
\[
\sum_{d\mid A}\frac1d>\ell.
\]
This is possible by taking a primorial and using \(\prod_{p\le z}(1+1/p)\to\infty\), which follows from the divergence of the prime reciprocal sum.

For each divisor \(d\) of \(A\), and each \(b=\ell j\) with \(j\ge0\) and \(d(b+\ell)\le N\), consider the vector over \(\mathbb F_2\) whose first \(N\) coordinates indicate the points
\[
\{d(b+1),d(b+2),\ldots,d(b+\ell)\}\subseteq\{1,\ldots,N\}.
\]
Append one coordinate for each prime \(p\mid A\), with entry \(\ell v_p(A/d)\bmod2\). The number of vectors is
\[
\sum_{d\mid A}\left\lfloor\frac{N}{\ell d}\right\rfloor
=\frac N\ell\sum_{d\mid A}\frac1d+O_A(1)>N+\omega(A)
\]
for large \(N\). Therefore a nonempty subset \(\mathcal F\) of the indexed vectors sums to zero. Its cardinality \(r_0\) is fixed.

For each chosen pair \((d,b)\), use the interval of integers
\[
[(A/d)t+b+1,\ (A/d)t+b+\ell].
\]
The corresponding polynomial \(P_\ell((A/d)t+b)\) has roots \(-d(b+i)/A\) for \(1\le i\le\ell\). Every root in the product over \(\mathcal F\) has even multiplicity by the first \(N\) coordinates. The product has positive square leading coefficient, by the appended prime coordinates. Thus it is a square in \(\mathbb Q[t]\). At integer \(t\) its value is an integer and a rational square, hence an integer square.

For different \(d\) the slopes \(A/d\) differ, so the corresponding intervals are disjoint for all sufficiently large \(t\). For equal \(d\), the chosen distinct \(b\)'s differ by at least \(\ell\), so their intervals are always disjoint. All intervals move to infinity as \(t\to\infty\). This supplies infinitely many solutions with exactly \(r_0\) blocks, beyond any prescribed lower endpoint.

## 2. An odd block count is always possible beyond any lower endpoint

We claim that for fixed \(\ell\) there is \(c_\ell>0\) such that every completely multiplicative function \(\chi:\mathbb Z_{>0}\to\{-1,1\}\) satisfies
\[
\#\{0\le n\le X-\ell:\chi(P_\ell(n))=1\}\ge c_\ell X
\tag{1}
\]
for all sufficiently large integers \(X\), uniformly in \(\chi\).

Let \(B\) be the left-hand count and \(G(n)=\chi(P_\ell(n))\). If \(\chi(n+1)\ne\chi(n+\ell+1)\), then \(G(n)\ne G(n+1)\), so one of the adjacent block values is \(+1\). There are at most \(2B\) such indices \(0\le n<X-\ell\). Set \(n=\ell m-1\). By complete multiplicativity, \(\chi(\ell m)\ne\chi(\ell(m+1))\) iff \(\chi(m)\ne\chi(m+1)\). Thus at most \(2B\) adjacent sign changes occur among \(1\le m\le Y=\lfloor X/\ell\rfloor-1\).

By [Granville–Soundararajan, *The spectrum of multiplicative functions*, Corollary 1](https://annals.math.princeton.edu/2001/153-2/p04), the mean of every real completely multiplicative function valued in \([-1,1]\) on an initial segment of length \(M\) is bounded below uniformly by \(-0.656999\ldots+o(1)\) as \(M\to\infty\). In particular \(\#\{m\le M:\chi(m)=1\}\ge c M\) for an absolute \(c>0\) and all large \(M\). Apply this to \(M=Y-\ell+1\). Unless one of the \(\ell-1\) following steps is a sign change, a start \(m\) with \(\chi(m)=1\) gives \(G(m-1)=1\). The exceptional starts are at most \(2(\ell-1)B\). Hence \(B\ge c(Y-\ell+1)-2(\ell-1)B\), yielding (1).

Now fix an integer lower endpoint \(T\). Divide the integers in \((T,X]\) into consecutive cells of a fixed length \(L\), dropping the last partial cell. Choose \(L\) large enough depending only on \(\ell\) that \((\ell-1)/L<c_\ell/4\). In each cell, choose independently and uniformly one interval of length \(\ell\) lying entirely within that cell. They are automatically pairwise disjoint.

By (1), for each fixed sign character \(\chi\) on the primes at most \(X\), extended completely multiplicatively to the positive integers, at least \((c_\ell/2)X\) of the available choices are \(\chi\)-positive for all sufficiently large \(X\) depending on \(T\). Indeed, the discarded initial and terminal parts cost \(O(T+L)\), and the start positions crossing cell boundaries cost at most \((\ell-1)X/L\). All cells have \(L-\ell+1\) equally likely choices. Thus the probability that \(\chi\) is \(-1\) on all chosen block products is at most
\[
\exp\!\left(-\frac{c_\ell X}{2(L-\ell+1)}\right).
\]
There are \(2^{\pi(X)}=\exp(o(X))\) characters on the primes at most \(X\). The union bound shows that for large \(X\), some selected collection admits no \(\chi\) equal to \(-1\) on each block product.

Let \(V\) be the matrix over \(\mathbb F_2\) with one column per selected interval, recording its prime-exponent parities. The all-ones vector does not lie in the row space of \(V\), since such a row functional is exactly a character equal to \(-1\) on every block. As the row space is the orthogonal complement of \(\ker V\), there is an odd-weight vector in \(\ker V\). Its chosen subset is a square product of an odd number of disjoint length-\(\ell\) intervals entirely above \(T\).

## 3. No odd prime divides all available block counts

For completeness, fix an odd prime \(q\) and lower endpoint \(T\). Choose as many disjoint consecutive length-\(\ell\) blocks as possible inside \((T,X]\), so their number \(M=\lfloor(X-T)/\ell\rfloor\). Their exponent parity matrix has at most \(\pi(X)=o(M)\) rows. Its kernel \(C\subseteq\mathbb F_2^M\) therefore has dimension \(k>M/2\) for large \(X\).

A binary linear code of dimension \(k>M/2\) cannot have every weight divisible by \(q\). To see this, select a generator matrix and write its columns as \(c_j\in\mathbb F_2^k\). Let \(N_a\) denote the multiplicity of a column \(a\). If all weights were divisible by \(q\), then for every \(x\in\mathbb F_2^k\),
\[
\sum_{j=1}^M(-1)^{x\cdot c_j}\equiv M\pmod q.
\]
Multiply by \((-1)^{x\cdot a}\) and sum over \(x\). For each \(a\ne0\), character orthogonality yields \(2^k N_a\equiv0\pmod q\). Since \(q\) is odd, each present nonzero column type has multiplicity at least \(q\). There must be at least \(k\) such types because the generator matrix has rank \(k\). Thus \(M\ge qk\), contrary to \(k>M/2\). A square product of disjoint intervals above \(T\) with a number of blocks not divisible by \(q\) follows.

## 4. Fill out all sufficiently large cardinalities

For every integer \(T\ge0\), let \(S_T\subseteq\mathbb Z/r_0\mathbb Z\) consist of the residues of the numbers of blocks of square-product collections above \(T\). The \(S_T\) are nested decreasing subsets of a finite group and all contain zero by §1. Thus they stabilize to a set \(S\).

The stabilized set is closed under addition: realize one residue above the stabilization threshold, then realize the second with every interval above the maximum integer used by the first. The collections are disjoint, and their square products multiply to a square. Since \(S\) is a nonempty subsemigroup of a finite group, it is a subgroup. For each prime \(q\mid r_0\), §§2–3 give a residue in \(S\) not divisible by \(q\), so \(S\) is not contained in any proper subgroup of the cyclic group. Consequently \(S=\mathbb Z/r_0\mathbb Z\).

Choose one fixed finite collection for each residue class, with cardinality \(r_a\) in class \(a\). For any sufficiently large \(r\equiv a\pmod{r_0}\), write \(r=r_a+jr_0\) with \(j\ge1\). Append \(j\) disjoint copies of the polynomial family of §1 to that fixed collection, using parameters \(t,t^2,\ldots,t^j\). For sufficiently large integer \(t\), the polynomial copies are mutually disjoint by their distinct scales and lie above the fixed intervals. Each copy contributes a square product. All solutions are distinct as \(t\) increases, since the largest endpoint tends to infinity. This proves the theorem.

## 5. Attribution and priority boundary

- [Ulas, *On products of disjoint blocks of consecutive integers* (2005), pp. 331–334](https://www.e-periodica.ch/view/ens-001/2005/51/417) gave infinite equal-length solutions at length four for several cardinalities. His [Conjecture 4, p. 333 (publisher OCR)](https://www.e-periodica.ch/download/ens-001:2005:51/ocr-fulltext) fixes a common length at least five and asks for infinitely many solutions at every sufficiently large fixed cardinality. [Bauer–Bennett, *On a question of Erdős and Graham*](https://www.math.ubc.ca/~bennett/Erdos-Graham.pdf), Introduction, records the latter proposed sufficiency and their Theorem 2.2 handles length four. Their Theorem 2.1 gives certain mixed-length cases with blocks of length two or three. [Bennett–van Luijk](https://personal.math.ubc.ca/~bennett/BeVL-Oct18-2011b.pdf), Theorem 1.1, treats length five and every \(r\ge5\); their introduction records a stronger version with prescribed mixed lengths and a threshold depending only on their maximum.
- [Skałba, *Products of disjoint blocks of consecutive integers which are powers* (2003)](https://doi.org/10.4064/cm98-1-1), Theorem 2, proves many numerical solutions when the number of blocks is allowed to vary. It does not supply a fixed cardinality supporting infinitely many solutions at every length, much less all sufficiently large cardinalities. Our first step is its numerical parity idea applied instead to rational affine factors as well as the leading coefficients, and §§2–4 supply the exact-cardinality upgrade.
- [Yıldız–Gürel, *On a Problem of Erdős and Graham* (2020)](https://doi.org/10.1007/s00574-019-00158-9) extends the polynomial-parametrization techniques of Bennett–van Luijk and gives examples at lengths six and seven. These prior results are not a theorem at every fixed length and all sufficiently large fixed cardinalities.
- The recent [literature assessment for Erdős #363](https://erdosproblems.ai/wiki/problems/diophantine_problems/E0363) explicitly distinguishes Skałba's variable-count theorem from the still-open sufficiently-large fixed-count Ulas conjecture. This theorem concerns the latter only. The Erdős–Graham finiteness assertion was already refuted, and the separate problem #930 with \(r\) fixed before the lengths grow is not resolved.
- Independent audit and primary-source comparison inform this draft; further review is welcome. No Lean verification or exhaustive priority claim.

### `FORMALIZATION.md`

# Ulas's conjecture

## Verified partial result

For every positive block length `length`, the Lean development proves that
there is a positive count `r` such that every positive multiple `k * r`
admits infinitely many collections of exactly that many disjoint consecutive
blocks with square product. The construction actually places all starts
beyond any prescribed lower endpoint.

This does not prove the all-sufficiently-large-count conclusion. The campaign
completion count for this entry remains zero.

The exact finite-collection model uses positive natural starts `a`; its block
is `a+1, ..., a+length`. A solution is a finite set of starts with
`a + length ≤ b` whenever `a < b`, and the product of all block entries is a
natural square. Infinitude refers to infinitely many distinct collections.
It does not assert that every pair of different collections is disjoint.

The unconditional endpoint is
`UlasDisjointSquareBlocks.infinite_solutions_at_all_positive_multiples`.
The underlying stronger placement endpoint is
`UlasDisjointSquareBlocks.exists_positive_repeatable_count`.

## Source, argument, and attribution

Maciej Ulas posed Conjecture 4 on p. 333 of *On products of disjoint blocks of
consecutive integers*, Enseignement Mathématique 51 (2005), 331–334. The
statement fixes the length before the eventual block-count threshold.
The original range begins at length five; the repository proves a stronger
range beginning at length two. The checked partial theorem applies at every
positive length but does not settle the missing counts at any general length.

Primary source: <https://www.e-periodica.ch/view/ens-001/2005/51/417>;
publisher text: <https://www.e-periodica.ch/download/ens-001:2005:51/ocr-fulltext>.

This work formalizes sections 1 and 4 of the existing repository argument in
`results/ulas-disjoint-square-blocks/PROOF.md`, inspected on main commit
`23af608da3c74e58e894f793f62ee93e56450221`. The recorded proof was contributed
by Cinna Davis in commit `7103d0816dd50269109df21fb7f8370cd582c470`.
The repository credits earlier work of Ulas, Skałba, Bauer–Bennett,
Bennett–van Luijk, and Yıldız–Gürel. Its bounded literature search did not find
an earlier all-count result; this is not an absolute priority claim.

The affine proof uses the same parity mechanism with a different finite
encoding. Choose `n` whose harmonic sum exceeds `length`, and set `A = n!`.
Every `d` from one through `n` divides `A`. Candidate starts are
`(A / d) * t + length * j`, with `j < (A / d) * (n + 1)`.
After scaling a factor by `d`, all roots belong to one interval of length
`length * A * (n + 1)`. One extra coordinate for each denominator `d`
replaces the prime-factor coordinates in the written argument. The harmonic
surplus makes the number of candidate blocks exceed the number of binary
coordinates. A nonzero dependence over `ZMod 2` selects one fixed nonempty
subset in which every factor multiplicity is even. Evaluation gives a square
in the rationals; Mathlib's `Rat.isSquare_natCast_iff` returns the natural
square. Positive slopes and separated equal-slope offsets give disjoint
positive blocks for every sufficiently large parameter.

The residue reduction formalizes the source's stabilization argument.
Decreasing finite sets of available residues eventually stabilize. Persistent
residues form an additive monoid. Prime avoidance forces its set-gcd to one,
and Mathlib's proved numerical-semigroup conductor theorem supplies every
residue. Appending repeatable collections to one representative of each
residue then yields every sufficiently large count, with infinitely many
collections. This proof replaces the source's finite-group classification
with the equivalent numerical-semigroup argument.

## Explicit remaining obligations

`UlasDisjointSquareBlocks.eventual_infinite_of_prime_avoiding_tails` proves
the full eventual conclusion under the explicit hypothesis that, for every
prime `q` and every tail endpoint `T`, there is a valid collection beyond `T`
whose count is not divisible by `q`.

For `q = 2`, the written proof uses the uniform mean bound in Corollary 1 of
Andrew Granville and Kannan Soundararajan, *The spectrum of multiplicative
functions*, Annals of Mathematics 153 (2001), 407–470, followed by disjoint
probabilistic sampling and binary orthogonality. The relevant primary sources
are <https://annals.math.princeton.edu/2001/153-2/p04> and
<https://arxiv.org/pdf/math/9909190>. These analytic and probabilistic inputs
remain unformalized here.

For odd primes, the written proof uses a large binary-code kernel and a Walsh
inversion argument excluding prime divisibility of all nonzero weights.
That component also remains unformalized here. No custom axiom stands in
for any of these missing results.

## Verification

All six source modules were freshly compiled with Lean 4.35.0 and
`-DwarningAsError=true`. The repository's unchanged all-owned audit generator
checked every owned declaration, including private serialized declarations,
allowing only `propext`, `Classical.choice`, and `Quot.sound` transitively.
The unchanged repository replay helper ran the pinned stock `leanchecker`
over the exact six-module local import closure. All three scoped gates passed.

The [receipt](../../docs/verification/lean-ulas-20261124-162051/verification.json) contains exact source hashes and checked endpoints. The same directory holds the complete strict-build, all-owned axiom-audit, and kernel-replay logs, together with the generated audit source. All six modules and the six endpoint requirements are registered in the repository roots. The repository-wide build and website checks are separate gates and are not claimed by this scoped receipt.

From the `lean` directory, compile each listed module with `lake build`, run the generated `Audit.lean` through `lake env lean -DwarningAsError=true`, then run `lake env python3 ../scripts/replay_lean.py --root Conjectures.UlasDisjointSquareBlocks`. The default `scripts/verify_lean.sh` additionally checks the complete accepted repository package.

### `MIXED-LENGTHS.md`

# Squares from blocks of bounded mixed lengths

**Theorem.** For every integer \(L\ge2\) there exists \(R(L)\) such that for every prescribed finite list \(\ell_1,\ldots,\ell_r\in[2,L]\cap\mathbb Z\) with \(r\ge R(L)\), infinitely many collections of \(r\) pairwise disjoint intervals of positive integers with these lengths (with multiplicity) have square product. The claim prescribes the multiset, not the spatial order of lengths. With the notation in [Bennett–van Luijk](https://personal.math.ubc.ca/~bennett/BeVL-Oct18-2011b.pdf), if their ordered inequalities also require the \(k_i\) to occur in prescribed order, this stronger ordering is not claimed.

This extends the common-length [Ulas Conjecture 4](PROOF.md) and establishes the bounded-mixed sufficiency statement for multisets. The introduction of Bennett–van Luijk explicitly discusses a block-count threshold depending only on the maximum length. The proof below takes the elementary polynomial square families and stable residue result from the common-length proof as input.

## 1. A fixed squareclass can be represented late

Fix \(d\ge2\) and a positive squarefree integer \(D>1\). For each completely multiplicative \(\chi:\mathbb N\to\{\pm1\}\) with \(\chi(D)=-1\), there is a prime \(p\mid D\) with \(\chi(p)=-1\). Write \(P\) for the largest prime factor of \(D\), and let \(q\le P\) be the least prime with \(\chi(q)=-1\).

We first show that \(\chi\) has \(\gg_D X\) adjacent changes by \(X\), with a threshold uniform in such \(\chi\). Choose coprime integers \(a>b\ge2\) with \(a/b<2\) and \(\chi(a)=-\chi(b)\) as follows. For \(q\ge3\), take \((a,b)=(q,q-1)\); the prime factors of \(q-1\) are smaller than \(q\) and have sign \(+1\). For \(q=2\), take \((a,b)=(3,2)\) if \(\chi(3)=+1\), and \((4,3)\) otherwise. Thus \(a,b\le\max(P,4)\).

For \(m\in[Y/b,2Y/a]\cap\mathbb N\) coprime to \(ab\), both \(am,bm\) are in \([Y,2Y]\) and their signs are opposite. Each number appears in at most one of these pairs: collisions across the two coordinates require \(a\mid m'\) or \(b\mid m\). The interval for \(m\) has length \((2/a-1/b)Y>0\), so among it there are \(\gg_D Y\) admissible \(m\), uniformly over the finitely many choices for \((a,b)\). Therefore the dyadic mean of \(\chi\) has absolute value at most \(1-c_D\) for all large \(Y\), with \(c_D>0\).

Apply [Matomäki–Radziwiłł, *Multiplicative functions in short intervals*, Theorem 1](https://annals.math.princeton.edu/wp-content/uploads/annals-v183-n3-p06-p.pdf). Choose their parameter \(\delta<c_D/4\), and then a fixed integer \(h\) sufficiently large in terms of \(D\), so that for all large \(Y\) at least half the integer starts \(y\in[Y,2Y]\) have short-interval mean within \(c_D/2\) of the dyadic mean. The constants in their theorem are uniform in the function. For each such start, \([y,y+h]\) contains both signs, hence an adjacent change. Each adjacent change is counted by at most \(h\) starts. Taking \(Y=\lfloor X/3\rfloor\) proves the uniform \(\gg_D X\) assertion.

Set \(G(n)=\prod_{i=1}^d\chi(n+i)\). If \(\chi(m)\ne\chi(m+1)\), then for \(n=dm-1\),
\[
G(n)G(n+1)=\chi(dm)\chi(d(m+1))=\chi(m)\chi(m+1)=-1.
\]
At least one of \(G(n),G(n+1)\) is then negative, and any negative start corresponds to at most two adjacent pairs. The sign-change lower bound applied through \(m=\lfloor X/d\rfloor-1\) gives \(\gg_{D,d}X\) negative block starts with all entries at most \(X\).

Fix any lower endpoint \(T\). As in the common-length proof, partition \((T,X]\) into successive full cells of fixed size \(H\) (discard an incomplete cell) and choose independently one random length-\(d\) block per cell. Choose \(H\) large enough in terms of \(D,d\) that the loss from discarding starts crossing cells is smaller than half the uniform lower bound for negative starts. Then for every \(\chi(D)=-1\), the probability that all chosen blocks have positive \(\chi\)-sign is exponentially small in \(X\). Take \(X\) larger than all prime factors of \(D\). A union bound over the \(2^{\pi(X)}=\exp(o(X))\) possible characters gives a selected disjoint family admitting no such character. In prime-exponent parity coordinates this says that the vector of \(D\) belongs to the span of the columns of the selected blocks; otherwise a linear functional would vanish on the columns and take value one on the vector of \(D\). Take the subset specified by an expression of that vector as a sum of columns. Its product has squareclass \(D\), as asserted. For \(D=1\) the empty collection suffices.

## 2. Extend the squareclass to every large count

For each common length \(d\), let \(r_{0,d}>0\) denote the cardinality of the corresponding moving polynomial square family. The common-length result proves a stronger intermediate fact: the residues modulo \(r_{0,d}\) of counts of finite length-\(d\) square products beyond any fixed lower endpoint exhaust all residue classes.

Fix \(D\) and \(T\). Obtain one squareclass-\(D\) collection above \(T\) by §1, with a fixed count \(b\). Above this collection append one fixed square-product collection for each residue class modulo \(r_{0,d}\) as needed to adjust the residue of \(b\). From each adjusted collection append a positive prescribed number of mutually disjoint moving polynomial copies, all later still. Exactly as for the common-length result, this proves that every sufficiently large fixed count \(r\) supports infinitely many collections of disjoint length-\(d\) blocks beyond \(T\) with squareclass \(D\). The threshold may depend on \((D,T,d)\).

## 3. Mixed lengths

For \(d=2,\ldots,L\), let \(n_d\) be the number of blocks of length \(d\) requested. Choose a dominant length \(d_*\) realizing \(\max_d n_d\). For each other length \(d\), write
\[
n_d=s_d+t_d r_{0,d},\qquad 0\le s_d<r_{0,d}.
\]
Choose \(s_d\) fixed disjoint length-\(d\) blocks for each minority length, placing all these fixed blocks consecutively beginning at 1, using increasing order of lengths as a convention. Let the product of these fixed blocks have squareclass \(D\), and their maximum entry be \(T\) (take \(T=0\) if none).

There are finitely many possibilities for \(d_*\) and the residual tuple, so there is a bound \(B(L)\) for all thresholds in §2 used with the resulting triples \((D,T,d_*)\). If \(r\ge (L-1) B(L)\), then \(n_{d_*}\ge B(L)\); thus the dominant blocks can have squareclass \(D\) and lie beyond the fixed minority blocks, in infinitely many ways. For each such collection choose the remaining \(t_d\) polynomial square families of each minority length, placing all their entries past the preceding intervals and each other. Their products are squares. The total product has squareclass \(D^2=1\). The full collections are distinct because precisely the dominant blocks have length \(d_*\), and these vary over infinitely many distinct collections. This proves the theorem.

## Prior scope

This argument uses the same polynomial family and residue mechanism as the proof of Ulas’s Conjecture 4, now with the squareclass reachability supplied by the short-interval theorem. Earlier small-length results include [Bauer–Bennett, Theorem 2.1](https://www.math.ubc.ca/~bennett/Erdos-Graham.pdf), with arbitrary remaining lengths when the shortest is two or the two shortest are three, and [Bennett–van Luijk, Theorem 1.1](https://personal.math.ubc.ca/~bennett/BeVL-Oct18-2011b.pdf), with all lengths five and \(r\ge5\). [Yıldız–Gürel](https://doi.org/10.1007/s00574-019-00158-9) extended polynomial methods and gave examples at six and seven. The theorem here does not control a fixed number of blocks while the maximum length grows.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/UlasDisjointSquareBlocks.lean` (2.0 KB)

```lean
import Conjectures.UlasDisjointSquareBlocksConstruction
import Conjectures.UlasDisjointSquareBlocksReduction

/-!
# Ulas's conjecture: verified partial formalization

The affine construction is unconditional and produces infinitely many
solutions at every positive multiple of one fixed positive count, for each
positive block length. The conjecture asks for every sufficiently large
count. Its remaining input is the existence, in every tail, of square-product
collections with count not divisible by any prescribed prime.

The source argument obtains the prime-two input using the uniform
Granville--Soundararajan sign-density estimate and a probabilistic selection;
odd primes use a binary-code weight-divisibility argument. Those inputs are
not proved in this development. No result here asserts the full conjecture.
-/

namespace UlasDisjointSquareBlocks

/-- Infinitely many actual collections for every positive multiple of a
single positive count, uniformly for every positive block length. -/
theorem infinite_solutions_at_all_positive_multiples (length : ℕ) (hlength : 0 < length) :
    ∃ count : ℕ, 0 < count ∧
      ∀ k : ℕ, 0 < k → (solutions length (k * count)).Infinite := by
  obtain ⟨count, hcount, hrep⟩ := exists_positive_repeatable_count length hlength
  exact ⟨count, hcount, fun k hk => (hrep.mul k).infinite (Nat.mul_pos hk hcount)⟩

/-- With the affine construction discharged, only prime avoidance in tails
remains as a hypothesis of the all-sufficiently-large-count conclusion. -/
theorem eventual_infinite_of_prime_avoiding_tails {length : ℕ} (hlength : 0 < length)
    (havoid : ∀ q : ℕ, q.Prime → ∀ T : ℕ,
      ∃ count : ℕ, CountAbove length T count ∧ ¬q ∣ count) :
    EventuallyInfinite length := by
  obtain ⟨modulus, hmodulus, hrep⟩ := exists_positive_repeatable_count length hlength
  exact eventual_infinite_of_repeatable_and_prime_avoidance hmodulus hrep
    (fun q hq _ T => havoid q hq T)

end UlasDisjointSquareBlocks
```

