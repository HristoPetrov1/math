# 34. 五速孤独度谱猜想（孤立跑者）

- **英文原名**: Five-speed Loneliness Spectrum Conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证+计算辅助 🟢）
- **Directory**: `results/five-speed-spectrum/`
- **Matched Lean Files**: `lean/Conjectures/LonelinessIntegerDirection.lean`, `lean/Conjectures/LonelinessCoalescence.lean`, `lean/Conjectures/LonelinessCoordinateSubspace.lean`, `lean/Conjectures/LonelinessCoordinateClasses.lean`, `lean/Conjectures/LonelinessRationalSubspace.lean`, `lean/Conjectures/LonelinessCoalescenceValue.lean`, `lean/Conjectures/LonelinessCriticalBase.lean`, `lean/Conjectures/LonelinessCriticalSecond.lean`, `lean/Conjectures/LonelinessCriticalFamilies.lean`, `lean/Conjectures/LonelinessFiveFamily.lean`, `lean/Conjectures/LonelinessFourSpeedGap.lean`, `lean/Conjectures/LonelinessNormalization.lean`, `lean/Conjectures/LonelinessSubspaceDensity.lean`, `lean/Conjectures/LonelinessNormArithmetic.lean`, `lean/Conjectures/LonelinessSmallRunner.lean`, `lean/Conjectures/LonelinessSubspaceExtension.lean`

---

## 文字说明与证明

### `README.md`

# Five-speed Loneliness Spectrum Conjecture

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

The values below 1/5 are exactly s/(5s+1) for positive integers s. Cordella’s twelve sporadic primitive quintuples exhaust the exceptions to the two known families.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/five-speed-spectrum/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

Partial formalization. Lean proves both critical-family reductions, all twelve listed example values, and the realization of every `s/(5s+1)`. It also proves the unconditional four-speed coordinate cutoff 5,832 and the complete finite plane certificate with 122,880 indexed cases.

Lean also proves the complete threshold classification at `1/6`: every positive
primitive five-speed tuple at or below that value is a permutation of
`[1,2,3,4,5]` or `[1,3,4,5,9]`, and both have value exactly `1/6`. Gcd normalization
extends this to all positive five-element lists. The proof includes an
independent unconditional five-speed lower bound and preserves the existing
Renault proof. Its full 250-module closure, 7,070 finite frames, and 7,586
required theorem endpoints passed fresh sources, the complete axiom audit,
and exact stock kernel replay. See the [tight-five checkpoint](../../docs/verification/loneliness-five-runner-exact-44549751944/README.md).
The full spectrum classification below `1/5` remains partial.

The four-speed gap input is now proved. Every positive distinct four-speed
tuple below `2/9` is a positive scaling and permutation of `(1,2,3,4)` or
`(1,3,4,7)`, and its value is exactly `1/5`. The four-speed runner bound follows.
The proof's complete 84-module closure has source, axiom, and independent
kernel component coverage.

The geometric plane classification and five-speed cutoff can use that proved
input. Every positive primitive tuple below `1/5` is then bounded by 279,841
or contains a dilated critical quadruple. The bounded five-speed enumeration
remains open. See the [four-speed proof](FOUR_SPEED_GAP_LEAN.md),
[plane classification](PLANE_REDUCTION_LEAN.md),
[pigeonhole cutoffs](PIGEONHOLE_REDUCTION_LEAN.md), and
[status report](../../docs/lean-status.md).

## Supporting files

- [`CRITICAL_FAMILIES_LEAN.md`](CRITICAL_FAMILIES_LEAN.md)
- [`NORM_REDUCTION_LEAN.md`](NORM_REDUCTION_LEAN.md)
- [Finite critical-plane certificates](PLANE_CERTIFICATES.md)
- [Geometric plane classification](PLANE_REDUCTION_LEAN.md)
- [Pigeonhole cutoffs](PIGEONHOLE_REDUCTION_LEAN.md)
- [`generate_plane_certificates.py`](generate_plane_certificates.py)
- [`generate_lean_examples.py`](generate_lean_examples.py)
- [`cover.json`](cover.json)
- [`sieve.cpp`](sieve.cpp)

### `PROOF.md`

# The five-speed loneliness spectrum below one fifth

For five distinct positive integer speeds $D$, write $`L(D)=\max_{t\in[0,1]}\min_{d\in D}\|dt\|`$, where $`\|x\|`$ denotes distance to the nearest integer. Dividing all speeds by their gcd preserves $L$. Call a set **primitive** if its gcd is one.

**Theorem.** The values of $L(D)$ strictly below $1/5$ are exactly

```math
\left\{\frac{s}{5s+1}:s=1,2,3,\ldots\right\}.
```

This proves the five-speed case of Kravitz's Loneliness Spectrum Conjecture. The result concerns the entire five-speed spectrum below the threshold. The original conjecture has counterexamples at other numbers of speeds. [Kravitz, 2021](https://doi.org/10.5070/C61055383) · [Fan and Sun, 2026](https://www.combinatorics.org/ojs/index.php/eljc/article/view/v33i1p38)

**Classification outside the two known families.** Call a set critical-family if it contains a dilation of $`\{1,2,3,4\}`$ or $`\{1,3,4,7\}`$. Exactly twelve primitive sets outside these families have $`L<1/5`$.

| Value | Primitive sets outside the two families |
|---|---|
| $1/6$ | $(1,3,4,5,9)$ |
| $2/11$ | $(1,2,3,5,8)$, $(1,3,4,5,18)$, $(1,4,5,6,7)$ |
| $3/16$ | $(1,3,4,5,11)$, $(1,7,8,9,15)$, $(2,5,7,8,9)$ |
| $4/21$ | $(2,3,5,8,19)$, $(3,5,8,9,13)$, $(3,5,8,11,13)$ |
| $6/31$ | $(1,3,4,5,27)$, $(1,4,5,6,27)$ |

Cordella found all twelve examples and their values by enumerating speeds through 130. His Theorem 6.4 left finitely many possible exceptions to the spectrum prediction. The new claim is the exhaustiveness of his list over all speeds. This is a computer-assisted, unrefereed proof. [Cordella, §6.2](https://arxiv.org/html/2609.03444v2#S6.SS2)

## The finite problem

Cordella's Lemma 4.1 and Theorem 4.2 give the claimed form on both critical families. In particular $`D=\{1,2,3,4,5s\}`$ realizes $s/(5s+1)$ for every positive integer $s$. Yi, Gill and Bu's Corollary 11.6(ii) proves that every primitive five-speed set with $`L<1/5`$ outside those families has Euclidean norm strictly below $B=33750$. We use these two papers as mathematical inputs. Write $v$ for the ordered positive speed vector under consideration. [Cordella, §4](https://arxiv.org/html/2609.03444v2#S4) · [Yi, Gill and Bu, §11.1](https://arxiv.org/html/2610.40694v1#S11.SS1)

For an odd prime $p$ write $`[x]_p=\min(x\bmod p,(-x)\bmod p)`$. A residue vector has a **witness** if some multiplier $t$ makes $`5[tv_i]_p\ge p`$ for every coordinate. The rational time $t/p$ then gives $L\ge1/5$. Existence of a witness is invariant under nonzero modular scaling, coordinate sign changes and permutations. Thus a vector with $`L<1/5`$ lacks a witness at every prime.

We use the following elementary observation twice. Suppose that for every prime in a finite set, at least one member of a fixed list of nonzero integers is divisible by that prime. Then the product of these distinct primes divides the absolute product of the integers. An upper bound strictly smaller than the prime product gives a contradiction.

## First reduction to three parameters

Call an equation $`v_i+v_j=v_k`$ an additive relation, allowing $i=j$. The first finite check certifies a set of primes $p\ge53$ with product greater than $(5B)^{111}$. At each such prime every set of five distinct nonzero folded residues without a witness has at least two additive relations up to signs, or contains a folded dilation of $`\{1,3,4\}`$. In counting relations, a doubled speed and its target count once, and each unordered triple of distinct entries counts once. For distinct nonzero folded residues and $p\ge53$, there is at most one sign choice up to overall sign on each such triple.

Here is how the check covers every set. Among ordered pairs of distinct entries choose the smallest folded quotient $b$, and scale its denominator to one. The normalized set is $1\lt b\lt c\lt d\lt e$, since any smaller remaining entry would be a smaller quotient by one. The ratios in both directions of every pair must fold to at least $b$. For each admissible $b,c,d$, start with every compatible $e>d$. For each multiplier witnessing the first four entries, remove each $e$ witnessed by the same multiplier. Inspect every surviving set for the asserted additive relations. The program may discard a prime as soon as one counterexample to this modular assertion appears. Only fully checked primes count toward the product.

To lift this assertion, suppose the integer tuple has at most one relation and contains no dilation of $`\{1,3,4\}`$. Form the following list, omitting identically zero values at this tuple.

- The five speeds and the twenty forms $`v_i\pm v_j`$ for $i\lt j$.
- The forty forms $`2v_i\pm v_j`$ for $i\ne j$ and the forty forms $`v_i\pm v_j\pm v_k`$ for $i\lt j\lt k$.
- If the sole relation is $x+y=z$ in distinct speeds, the six forms $y-3x,\ 3y-x,\ y+4x,\ 4y+x,\ 3y+4x,\ 4y+3x$.

The last six are nonzero under the supposition. A prime dividing none of the entries preserves distinct nonzero folded speeds and can create no extra additive relation. If a folded dilation of $`\{1,3,4\}`$ occurs, its three distinct coordinates give an additive relation. This must be the existing relation $x+y=z$. After dividing by $x$, the ratio $y/x$ must be one of $3,1/3,-4,-1/4,-4/3,-3/4$ modulo $p$. Indeed the signed triple $(x,y,-z)$ permutes a multiple of $(1,3,-4)$, up to overall sign, since $p\ge53$. One of the six forms must then vanish modulo $p$. Thus every certified prime divides the product of our list. Each of the at most 111 factors has absolute value at most $5B$ by Cauchy–Schwarz. The certified prime product rules this out.

Consequently there are two additive relations, or there is a dilation of $`\{1,3,4\}`$. Two different additive relations have independent coefficient rows. In the dilation case, after permuting coordinates use $`v_1+v_2=v_3`$ and $`3v_1=v_2`$. There are 50 possible additive rows in five positive coordinates, hence 1,225 unordered pairs, plus this last case.

The verifier identifies their kernels with nine three-dimensional spaces up to signed coordinate permutation, discarding kernels that force a zero or a repeated absolute speed. The certificate gives each space as the column span of a $5\times3$ matrix $A$. For reproducibility, two independent rows $r,s$ define their span by the ten minors $`r_i s_j-r_j s_i`$ up to a common factor. The complementary signed three-row minors of $A$ define its annihilator by the same coordinates. The checker compares these integer vectors after dividing by their gcd and fixing their sign. For discarded cases it checks membership of a coordinate row or a signed pair row in the span of $r,s$ by all three-row minors. Each listed $A$ contains the three signed unit rows. A signed permutation of $v$ in its column span therefore has form $Au$ with $u\in\mathbb Z^3$ and $`\|u\|_2\le\|v\|_2\lt B`$.

## Second reduction to two parameters

For each matrix $A$, the certificate supplies a list $H$ of integer rows of length three. The lists were found by fitting lines through modular points. Their validity follows from the following independent exhaustive test.

For a given prime, visit all projective points $(1,i,j),(0,1,j),(0,0,1)$ over $\mathbb F_p$. At each point $u$ either a coordinate of $Au$ vanishes, the vector has a witness, or $hu=0$ for some $h\in H$. Count the prime only if all points pass. Let $P$ be the resulting product, computed separately for each $A$. The check establishes, in exact integers,

```math
P^2>\prod_{r\in\mathop{\mathrm{rows}}(A)\,\sqcup\,H} B^2\sum_j r_j^2.
```

For an integer parameter with no witnesses, every counted prime must divide some $ru$ in this list. This also holds when $u$ reduces to zero. If all $ru$ were nonzero, Cauchy–Schwarz and the divisibility observation would contradict the displayed inequality. The speed coordinates are nonzero, so $hu=0$ over the integers for some listed $h$.

Choose an index $j$ with $h_j\ne0$. With the other two entries of $u$ as free parameters, a speed row $a$ becomes the pair of coefficients $`a_i h_j-a_jh_i`$ for $i\ne j$, after multiplying all speeds by $h_j$. Only the ratio of the two free parameters matters. Take coprime representatives $x,y$, allowing a common sign change, with $0\lt x\le B$ and $`|y|\le B`$, and also check $(0,1)$. The bound holds because both original parameters were entries of $u$. Drop maps with a forced zero speed, repeated absolute speeds, or a forced critical quadruple. Removing identical maps leaves 164 maps.

## Exhausting the rational directions

At each of the primes 50021 and 50023, for each remaining map, the verifier tests every slope $r$ on $(1,r)$ for a witness. For each surviving slope modulo 50021 it tries each $1\le x\le B$. If $y_0=rx\bmod 50021$, the only lifts in $`[-B,B]`$ can be $y_0$ and $y_0-50021$. Test the second prime using $y/x\bmod 50023$, and retain coprime parameters. Both primes exceed $B$, so $x$ is invertible. Convert every surviving direction to sorted primitive absolute speeds and apply the original distinctness, norm and critical-family restrictions. Exactly 317 different quintuples remain.

For each candidate an exact rational witness suffices to discard it. For the others the maximum can be computed at times $`a/(d_i+d_j)`$ with $i\lt j$. For a maximum strictly between zero and $1/2$, the minimum of the five triangular waves must have active slopes of opposite signs. Their distances agree, so their phases are negatives modulo one. A maximum of $1/2$ occurs only when every phase is $1/2$ and is also covered by a pair sum. Reflection reduces the numerators to $`0\le2a\le d_i+d_j`$. Comparing fractions gives exactly the twelve rows grouped in the table. This proves the classification and the theorem.

## Five-distance consequence of Zhu's conjecture

If a set of five integer distances gives a triangle-free distance graph on $\mathbb Z$, it has no additive relation. Every entry in the table and both critical families have such a relation. Hence some time $t$ satisfies $`\|td\|\ge1/5`$ for every distance. Color the integer $m$ by $`\lfloor 5\{mt\}\rfloor`$. Two phases in the same half-open interval have circular distance strictly less than $1/5$, so this is a proper five-coloring. This proves the five-distance instance of Zhu's triangle conjecture. [Barajas and Serra, 2008](https://doi.org/10.1016/j.disc.2007.07.061)

## Reproduction

Run from the repository root with Python 3.10 or later and a C++20 compiler.

```sh
python3 results/five-speed-spectrum/verify.py
```

The verifier reads the nine maps and their proposed line covers, rebuilds the C++ arithmetic search, and recomputes all finite assertions, including the twelve exact values. All prime-product comparisons use unbounded integers. There is no Lean formalization of this result. [Verifier](verify.py) · [Finite-field enumeration](sieve.cpp) · [Line certificates](cover.json)

### `COALESCENCE_LEAN.md`

# Lean coordinate coalescence

These files prove the linear-algebra construction behind Lemma 11.2 of
Yi, Gill and Bu, [*Four runners that are barely lonely*](https://arxiv.org/abs/2610.40694).
They construct a line with few distinct absolute speeds inside a subspace.
For rational subspaces, the line has an integer direction. No lattice-volume
estimate or finite exhaustion is used in this construction.

## Main statement

Let $`E\subseteq\mathbb Q^n`$ have dimension $`d`$, where $`n\ge1`$.
Assume that no coordinate vanishes identically on $`E`$: for every coordinate
$`i`$, some $`x\in E`$ has $`x_i\ne0`$. Then there is $`w\in\mathbb Z^n`$ with

```math
w\in E,\qquad w_i\ne0\text{ for all }i,\qquad
\#\{|w_i|:1\le i\le n\}\le n-d+1.
```

The integer vector is viewed in $`\mathbb Q^n`$ in the membership assertion.
The theorem is `Loneliness.CoordinateSubspace.exists_integer_direction` in
[`LonelinessIntegerDirection.lean`](../../lean/Conjectures/LonelinessIntegerDirection.lean).

The construction also proves a stronger intermediate statement. There is a
one-dimensional subspace $`F\subseteq E`$, with no identically zero coordinate,
such that its coordinate functions have at most $`n-d+1`$ equivalence classes
under equality up to sign. Every vector in $`F`$ therefore has at most that
many distinct absolute coordinate values.

## One step of the construction

[`LonelinessCoalescence.lean`](../../lean/Conjectures/LonelinessCoalescence.lean)
works with a finite family of nonzero linear forms $`\ell_i`$ on a vector
space over an infinite ordered field. Their span must have dimension at least
two. It finds indices $`a\ne b`$ and $`\varepsilon\in\{1,-1\}`$ such that

```math
H=\ker(\ell_a-\varepsilon\ell_b)
```

has codimension one, the forms $`\ell_a,\ell_b`$ are not proportional, and
no original $`\ell_i`$ vanishes identically on $`H`$.

The proof uses two separating linear functionals. It first finds a functional
$`f`$ that is nonzero on every member of the finite family of forms, viewed
as vectors in the dual space. Normalize those vectors by $`f`$. A second
functional $`g`$ separates every unequal pair of normalized vectors. There
are two adjacent distinct values in the resulting finite ordered set.

Orient the associated vectors so that their $`f`$-values are positive. Their
sum has $`g/f`$-ratio strictly between the adjacent values. Thus the sum is
proportional to none of the original vectors. Its kernel has codimension
one. If any original form vanished on that kernel, it would be proportional
to the sum, a contradiction.

The headline theorem is

**Lean excerpt**

```lean
Loneliness.Coalescence.coalescing_hyperplane
```

This argument works over both $`\mathbb Q`$ and $`\mathbb R`$. It uses finite
ordering and linear algebra; it does not need an angle or a cyclic-order
formalization.

[`LonelinessCoordinateSubspace.lean`](../../lean/Conjectures/LonelinessCoordinateSubspace.lean)
applies the theorem to the coordinate forms on $`E\subseteq K^n`$. It proves
that these forms span the full dual of $`E`$, then obtains

```math
F=E\cap\{x:x_a=\varepsilon x_b\},\qquad \dim F+1=\dim E.
```

The property that no coordinate vanishes identically is called
`CoordinateFree`. The concrete theorem is `coordinate_coalescence`.

## Iteration and the number of speeds

[`LonelinessCoordinateClasses.lean`](../../lean/Conjectures/LonelinessCoordinateClasses.lean)
defines `SameCoordinate E i j` to mean that the two coordinate functions on
$`E`$ agree everywhere, or are negatives everywhere. It proves that this is
an equivalence relation and defines `classCount E` as its number of classes.

Restriction to a smaller subspace gives a surjection on classes. The one-step
construction merges two previously different classes because its two forms
were not proportional. The class count therefore falls strictly at each step.

Strong induction on $`\dim E`$ gives `exists_coordinate_free_line`, with the
more precise bound

```math
\mathop{\mathrm{classCount}}(F)+\dim E
\le \mathop{\mathrm{classCount}}(E)+1.
```

There are at most $`n`$ original classes. The theorem
`exists_coordinate_free_line_card` concludes
$`\mathop{\mathrm{classCount}}(F)\le n-d+1`$.
`absolute_values_card_le_classCount` transfers this class bound to each
vector in $`F`$.

A finite family of nonzero coordinate forms has a point where none vanishes.
Choose such a point in $`F`$. Over $`\mathbb Q`$, the theorem
`clear_rational_denominators` gives a positive integer common multiplier.
Multiplication keeps the vector in $`F`$, preserves nonzero coordinates, and
gives the required integer direction. Distinct integer absolute values embed
into the rational absolute values, so the same counting bound applies.

## Real spans and actual loneliness values

[`LonelinessRationalSubspace.lean`](../../lean/Conjectures/LonelinessRationalSubspace.lean)
defines `realSpan E` by casting the rational vectors of $`E`$ into
$`\mathbb R^n`$ and taking their real linear span. `finrank_realSpan` proves

```math
\dim_{\mathbb R}(\mathop{\mathrm{realSpan}}E)=\dim_{\mathbb Q}E.
```

It maps a rational basis into the real coordinate space, proves that this
family remains linearly independent after extending scalars, and proves that
it spans the real space. The property `CoordinateFree` is equivalent for
the rational subspace and its real span.

The real-span operation preserves sums of subspaces. For every family of
integer vectors, the real span of their rational span is their real span.
These identities keep the rational model available when the density argument
adjoins integer vectors to an existing subspace.

`exists_integer_direction_real` gives an integer vector in `realSpan E`, with
no zero coordinate and at most
$`n-\dim_{\mathbb R}(\mathop{\mathrm{realSpan}}E)+1`$ distinct absolute speeds.

[`LonelinessCoalescenceValue.lean`](../../lean/Conjectures/LonelinessCoalescenceValue.lean)
defines `integerSpeeds w` by listing the distinct natural absolute values of
the integer coordinates. It proves that the value of the real line generated
by $`w`$ equals the actual real-time loneliness value of that list:

```math
M(\mathbb Rw)=\mathop{\mathrm{value}}(\mathop{\mathrm{integerSpeeds}}w).
```

Here `spaceValue` and `value` are the existing supremum definitions used by
the density argument and the exact five-speed examples. Sign changes and
duplicate speeds disappear because they leave distance to the nearest integer
unchanged.

`spaceValue_lower_of_runner_bound` proves the general transfer: if every
nonempty list of at most $`m`$ distinct positive integer speeds has value at
least $`r`$, and $`n-d+1\le m`$, then $`M(\mathop{\mathrm{realSpan}}E)\ge r`$.
`LonelyRunnerBound m` specializes the supplied lower bound to $`1/(m+1)`$.
The resulting theorem `coalescence_value_lower` gives

```math
M(\mathop{\mathrm{realSpan}}E)\ge\frac1{n-d+2}
```

under the explicit hypothesis `LonelyRunnerBound (n-d+1)`. The coalescence
modules do not assert that this lonely-runner hypothesis holds for every
$`m`$.

## Verification

All six Lean files compile with the repository's pinned Lean and Mathlib
versions. Each compiled module also passed a separate `leanchecker` replay.
The fourteen headline declarations were checked with `#print axioms`; their
transitive axiom sets contain only `propext`, `Classical.choice`, and
`Quot.sound`. No placeholder proof, new mathematical axiom, or native-decision
axiom is used.

## Relation to the remaining reduction

An integer direction defines an integer-speed circle modulo $`\mathbb Z^n`$.
The construction provides the circle with at most $`n-d+1`$ distinct absolute
speeds required by the coalescence step. The corresponding loneliness lower
bound still uses the lonely-runner theorem for that number of speeds.

The projected-lattice covolume identity, the successive-minima product bound,
the four-speed gap, and the exhaustive plane classification are separate
inputs to the five-speed norm reduction. The coordinate construction proves
none of these inputs and does not establish full five-speed exhaustion.

### `CRITICAL_FAMILIES_LEAN.md`

# Lean proof of the critical-family classification

The two critical families in [PROOF.md](PROOF.md) now have a direct Lean proof.
The proof does not assume the results of Cordella cited there.

For a finite list of natural-number speeds `ds`, the formal definitions are

```math
\mathop{\mathrm{clearance}}(ds,t)=\min_{d\in ds}\|dt\|,
\qquad
\mathop{\mathrm{value}}(ds)=\sup_{0\le t\le1}\mathop{\mathrm{clearance}}(ds,t).
```

Here $`\|x\|`$ is the distance from the real number $`x`$ to the nearest integer.
The empty-list clearance is defined as $`1/2`$; the classification concerns lists
of length five.

## Statement

`Loneliness.CriticalFamilies.ContainsCriticalQuadruple ds` means that, for some
positive natural number $`d`$, the list contains every speed in at least one of

```math
d\{1,2,3,4\},\qquad d\{1,3,4,7\}.
```

`critical_family_classification` proves the following. Suppose `ds` has length
five, all its entries are positive, its entries have greatest common divisor
one, and it contains a critical quadruple. Then

```math
\mathop{\mathrm{value}}(ds)\ge\frac15
\quad\text{or}\quad
\exists s\ge1,\quad
\mathop{\mathrm{value}}(ds)=\frac{s}{5s+1}.
```

The corollary `critical_family_below_threshold` takes the additional hypothesis
$`\mathop{\mathrm{value}}(ds)<1/5`$ and concludes the displayed exact formula.
Distinctness is not required by these Lean theorems. They therefore apply, in
particular, to the five distinct speeds required by the paper.

The proof has three source files:

| Source | Main contents |
| --- | --- |
| [`LonelinessCriticalBase.lean`](../../lean/Conjectures/LonelinessCriticalBase.lean) | Integer periodicity, permutation invariance, the modular witness, and extraction of the fifth speed |
| [`LonelinessCriticalSecond.lean`](../../lean/Conjectures/LonelinessCriticalSecond.lean) | Exact values for $`\{1,3,4,7,5s\}`$ |
| [`LonelinessCriticalFamilies.lean`](../../lean/Conjectures/LonelinessCriticalFamilies.lean) | The classification of both primitive critical families |

## Nontrivial dilations have value at least one fifth

After permutation, a list containing a critical quadruple has the form

```math
dQ\cup\{a\},\qquad
Q\in\bigl\{\{1,2,3,4\},\{1,3,4,7\}\bigr\}.
```

Primitivity implies $`\gcd(a,d)=1`$. The proof establishes this from divisibility
of the list's iterated greatest common divisor. It does not assume a separate
normal-form theorem.

Suppose $`d\ge2`$. Choose the smallest integer $`n\ge d`$ congruent to $`a`$
modulo five. Then

```math
d\le n\le d+4\le4d.
```

Write $`n=a+5\delta`$. Bézout's identity supplies integers $`j,k`$ such that

```math
aj=\delta+dk.
```

At the real time

```math
t=\frac{5j+1}{5d},
```

the four base speeds satisfy

```math
dm\,t=mj+\frac m5,\qquad m\in Q.
```

Every entry of either quadruple is nonzero modulo five, so these four distances
are at least $`1/5`$. The fifth speed satisfies

```math
at-k=\frac{n}{5d}\in\left[\frac15,\frac45\right],
```

and its distance is also at least $`1/5`$. Integer periodicity moves this witness
into the unit interval. The relevant declarations are `modular_witness`,
`fifth_of_dilation`, and `le_value_any`.

When $`d=1`$ and $`5\nmid a`$, the single time $`t=1/5`$ gives the same bound.
Thus a critical-family list below the threshold must have $`d=1`$ and
$`a=5s`$ for some positive integer $`s`$.

## Exact values in the two remaining families

The first family is proved in
[`LonelinessFiveFamily.lean`](../../lean/Conjectures/LonelinessFiveFamily.lean):

```math
\mathop{\mathrm{value}}([1,2,3,4,5s])=\frac{s}{5s+1}
\qquad(s\ge1).
```

The new theorem `second_family_value` proves

```math
\mathop{\mathrm{value}}([1,3,4,7,5s])=\frac{s}{5s+1}
\qquad(s\ge2).
```

Set $`r=s/(5s+1)`$. Then $`2/11\le r<1/5`$, and the time $`t=r`$ attains
clearance at least $`r`$. For the upper bound, the following successive cases
cover the half-period. Each row identifies an integer $`k`$ within distance
$`r`$ of the indicated speed multiplied by $`t`$.

| Time interval | Speed | Integer $`k`$ |
| --- | ---: | ---: |
| $`0\le t\le r`$ | $`1`$ | $`0`$ |
| $`r\lt t\le(1-r)/4`$ | $`5s`$ | $`s`$ |
| $`(1-r)/4\lt t\le(1+r)/4`$ | $`4`$ | $`1`$ |
| $`(1+r)/4\lt t\le(1+r)/3`$ | $`3`$ | $`1`$ |
| $`(1+r)/3\lt t\le(3-r)/7`$ | $`5s`$ | $`2s`$ |
| $`(3-r)/7\lt t\le(3+r)/7`$ | $`7`$ | $`3`$ |
| $`(3+r)/7\lt t\le1/2`$ | $`4`$ | $`2`$ |

Reflection, $`t\mapsto1-t`$, proves the upper bound on the remaining
half-period. All interval inequalities are proved in Lean from
$`(5s+1)r=s`$ and the stated bounds on $`r`$.

The case $`s=1`$ has a different value:

```math
\mathop{\mathrm{value}}([1,3,4,7,5])=\frac2{11}.
```

`second_family_one_value` proves this with a thirteen-interval exact rational
cover and the attaining time $`5/11`$. The certificate is checked by the generic
real-time certificate theorem, which proves the upper bound for every real
time. Since $`2/11=2/(5\cdot2+1)`$, this case also has the required spectrum form.

## Scope and validation

This proves both critical-family inputs used in the five-speed spectrum
argument. It does not prove the classification outside these families, the
external norm bound, or the exhaustiveness of the twelve sporadic examples.

The files use the repository's pinned Lean 4.35.0 and Mathlib manifest. From the
repository root, the relevant commands are:

```sh
cd lean
lake build Conjectures.LonelinessCriticalFamilies
lake env leanchecker Conjectures.LonelinessCriticalBase
lake env leanchecker Conjectures.LonelinessCriticalSecond
lake env leanchecker Conjectures.LonelinessCriticalFamilies
```

The main declarations depend only on Lean's standard `propext`,
`Classical.choice`, and `Quot.sound` axioms. There are no unfinished proofs,
custom mathematical axioms, or native-computation axioms in these proofs.

### `FOUR_SPEED_GAP_LEAN.md`

# Four-speed gap theorem in Lean

For every list of four distinct positive integer speeds, loneliness below
`2/9` forces a positive scaling and permutation of one of these two lists:

- `[1,2,3,4]`;
- `[1,3,4,7]`.

Both lists have loneliness exactly `1/5`. The statement includes every speed
size and every common divisor. It is not restricted to primitive tuples or
a finite coordinate box.

## Declarations

The accepted module
[`LonelinessFourSpeedGap.lean`](../../lean/Conjectures/LonelinessFourSpeedGap.lean)
proves these endpoints in `Loneliness.CoordinateSubspace`:

| Theorem | Conclusion |
| --- | --- |
| `four_speed_gap` | The complete two-direction classification below `2/9`. |
| `four_speed_below_gap_value` | Every qualifying four-speed list has value exactly `1/5`. |
| `four_speed_lonelyRunnerBound` | Every nonempty distinct positive list of length at most four has value at least `1/5`. |

The last theorem uses the already proved one-, two-, and three-speed cases
for shorter lists. It does not introduce a published runner theorem as an axiom.

## Proof dependencies

The unconditional pigeonhole argument gives the primitive coordinate cutoff
5,832. Ten finite prime covers and their lifting trees classify all primitive
tuples within that cutoff. The scaling adapter then proves the statement for
arbitrary common divisors. The two exact-value proofs identify the resulting
loneliness as `1/5`.

The exact dependency closure has 84 project modules. Its full ownership and
transitive axiom audit checked 1,880 theorem declarations, including private
declarations. Only `propext`, `Classical.choice`, and `Quot.sound` occur.

All ten prime/lift closures passed their source, axiom, and stock kernel gates
in [run 44451283261](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44451283261).
The aggregate modules subsequently passed fresh strict source checks and
independent kernel replay. The separate classification adapter also received
a fresh standalone source check and replay. Every remaining dependency matches
an earlier accepted proof receipt by source hash.
The concurrent proof-only `HaralambisFaces` lint repair has its own fresh
source, 62-theorem axiom audit, and kernel receipt. Its public statements and
definitions are unchanged; the earlier closure audit retains its checked snapshot.

The [integration receipt](../../docs/four-speed-integration-receipt.json)
records the exact modules, source hashes, and validation scopes. Registration
adds 36 modules to the previous accepted package. Its larger combined hosted
run remains separate from these completed component checks.

## Use in the five-speed proof

The existing plane classification and coordinate-cutoff reductions take a
`FourSpeedGap` argument. `four_speed_gap` supplies that argument directly.
The bounded five-speed enumeration remains unfinished. This supporting
four-speed theorem does not establish the complete five-speed classification.

To rebuild and audit the accepted package and independently replay its proofs:

```sh
scripts/verify_lean.sh
```

### `NORM_REDUCTION_LEAN.md`

# Lean normalization and density transfer

These files prove normalization, coefficient-rounding transfer, and the
arithmetic of the original lattice norm reduction. The original sharp lattice
bound is not asserted by these files.

A later, independently checked pigeonhole argument supplies an alternative
finite/infinite reduction. It gives the unconditional four-speed cutoff
`5832` and, under the explicit four-speed gap, the five-speed nonfamily cutoff
`279841`. The finite critical-plane classification is fully checked in that
route. See [Elementary finite/infinite reduction](PIGEONHOLE_REDUCTION_LEAN.md).
The two finite tuple classifications remain separate; the alternative does
not require the lattice-volume theorems listed below.

## Gcd normalization

[`LonelinessNormalization.lean`](../../lean/Conjectures/LonelinessNormalization.lean)
defines the greatest common divisor of a list by an iterated `Nat.gcd`, and
defines `normalize ds` by dividing every speed by that divisor.

`value_scale` proves, for every positive integer $`d`$,

```math
\mathop{\mathrm{value}}(d\,ds)=\mathop{\mathrm{value}}(ds).
```

The upper bound reduces arbitrary real times modulo one. The lower bound uses
the time $`t/d`$ for every $`t\in[0,1]`$.

For a nonempty positive list, normalization preserves its actual value, length,
positivity, and distinctness, and makes its greatest common divisor one.
`primitive_representative` collects these conclusions in a single existence
theorem.

Normalization also preserves containment of either critical quadruple. This
removes the primitivity hypothesis from the previously proved classification:

**Lean excerpt**

```lean
Loneliness.Normalization.critical_family_below_threshold
```

For every positive speed list of length five containing a positive dilation of
`[1,2,3,4]` or `[1,3,4,7]`, a value below $`1/5`$ therefore equals
$`s/(5s+1)`$ for some positive integer $`s`$.

## Density transfer by rounding coefficients

[`LonelinessSubspaceDensity.lean`](../../lean/Conjectures/LonelinessSubspaceDensity.lean)
works directly with a real linear subspace $`E\subseteq\mathbb R^n`$. It defines

```math
G(x)=\min_i\|x_i\|,
\qquad
M(E)=\sup_{x\in E}G(x).
```

The definitions are `pointClearance` and `spaceValue`. The theorem
`spaceValue_speed_line` identifies $`M(\mathbb Rv)`$ with the existing actual
real-time loneliness value of the natural speed list $`v`$.

Let $`w_1,\ldots,w_j\in\mathbb Z^n`$, and choose arbitrary approximating vectors
$`v_i\in E`$. Suppose

```math
|(w_i)_a-(v_i)_a|\le r_i
\quad\text{for every }i,a.
```

`extension_density` proves that every point

```math
x\in E+\mathop{\mathrm{span}}_{\mathbb R}\{w_1,\ldots,w_j\}
```

has a vector $`y\in E`$ and an integer vector $`z\in\mathbb Z^n`$ with

```math
\max_a|x_a-z_a-y_a|\le\frac12\sum_{i=1}^j r_i.
```

The construction is explicit. Express $`x=e+\sum_i b_iw_i`$, and put

```math
z=\sum_i\mathop{\mathrm{round}}(b_i)w_i,
\qquad
y=e+\sum_i\bigl(b_i-\mathop{\mathrm{round}}(b_i)\bigr)v_i.
```

Then

```math
x-z-y=\sum_i\bigl(b_i-\mathop{\mathrm{round}}(b_i)\bigr)(w_i-v_i).
```

Each scalar coefficient has absolute value at most $`1/2`$. The triangle
inequality gives the asserted coordinate bound. This construction does not
require the added vectors to be linearly independent.

`point_transfer` proves the required Lipschitz inequality modulo integer
vectors. `extension_value_bound` and `extension_value_bound_norm` conclude

```math
M\bigl(E+\mathop{\mathrm{span}}\{w_i\}\bigr)
\le M(E)+\frac12\sum_i\|w_i-v_i\|_\infty.
```

Taking $`v_i`$ to be the orthogonal projection of $`w_i`$ onto $`E`$ gives the
coefficient-rounding transfer used by the lattice method. The existence of
short projected lattice vectors is a separate mathematical step.

## Exact arithmetic of the norm thresholds

[`LonelinessNormArithmetic.lean`](../../lean/Conjectures/LonelinessNormArithmetic.lean)
proves the numerical part with all lattice and subspace hypotheses explicit.
It does not assert that those hypotheses have already been established for
every speed tuple.

For ordered nonnegative numbers $`a\le b\le c\le d`$, the inequalities

```math
a+b>\frac1{10},\qquad
a+b+c>\frac4{15},\qquad
a+b+c+d>\frac35
```

imply

```math
b>\frac1{20},\qquad c>\frac4{45},\qquad d>\frac3{20},
\qquad bcd>\frac1{1500}.
```

Given $`abcd\le1/V`$, `first_minimum_bound` proves $`a<1500/V`$.
`five_speed_threshold` combines this with the density inequalities and
$`V\ge33750`$ to prove that the containing two-dimensional space has value
strictly below $`2/9`$.

The analogous three-minimum calculation gives $`A<4374/5`$.
`squared_covolume_integer_bound` proves that an integral squared covolume then
satisfies $`A^2\le765275`$.

## Dependencies of the original lattice route

The source for the external reduction is Yi, Gill and Bu,
[*Four runners that are barely lonely*, arXiv:2610.40694v1](https://arxiv.org/abs/2610.40694),
especially Sections 3, 11, and 12. A readable
[PDF mirror](https://arxiv.cnoctave.top/pdf/2610.40694) contains the same paper.

Corollary 11.6(ii) uses the projected-lattice covolume identity, Vaaler's
cube-section theorem, Minkowski's second theorem, coordinate coalescence, and
Theorem 11.5. The latter uses the four-speed gap and an additional enumeration.
The four-speed proof enumerates 800,816,099 quadruples. The five-coordinate
`g5enum2` enumeration visits 65,989,492,206 vectors, retains 30,485,136,454
normalized vectors, and has sixteen survivors. These searches are separate
from this repository's final 317 five-speed candidates.

The pinned Mathlib contains lattice bases and covolumes in
`Mathlib.Algebra.Module.ZLattice.Basic` and
`Mathlib.Algebra.Module.ZLattice.Covolume`. It also contains Blichfeldt's theorem
and Minkowski's first convex-body theorem in
`Mathlib.MeasureTheory.Group.GeometryOfNumbers`. Searches of this pinned source
did not find Vaaler's theorem, Minkowski's second theorem, successive minima,
or a lonely-runner classification.

These particular files prove normalization, density transfer, and numerical
threshold calculations. They leave the original lattice hypotheses explicit.
The later pigeonhole route replaces those hypotheses with elementary finite
approximation and the checked critical-plane certificate. Completion of the
four-speed finite classification and the final five-speed finite
classification is still needed for the full exhaustion theorem.

### `PIGEONHOLE_REDUCTION_LEAN.md`

# Elementary finite/infinite reduction

The new reduction replaces the lattice-volume inputs by an exact finite
pigeonhole argument. It produces larger coordinate cutoffs and keeps the
remaining finite classifications explicit.

## Approximation theorem

Let `v : Fin (n+1) → ℕ` be primitive, meaning that the gcd of its coordinate
list is `1`. Let `N` be its last coordinate and let `B` be a positive
integer. If `B^n < N`, then there exist an integer vector `w` and a real
number `t` such that

```math
  0\lt t<1,\qquad
  |w_i-t v_i|<1/B\quad\text{for every }i,
```

and `w` is not a real scalar multiple of `v`.

The coordinate `N` need not be the largest coordinate. Permuting coordinates
later makes the same argument apply to every entry.

For `0 ≤ k < N`, consider the `n` exact integer labels

```math
  \left\lfloor \frac{B(kv_i\bmod N)}{N}\right\rfloor,
  \qquad 0\le i\lt n.
```

Each label belongs to `{0,…,B−1}`, so there are at most `B^n` label vectors.
Two indices `k<l<N` have the same label vector. Set

```math
  t=\frac{l-k}{N},\qquad
  w_i=\left\lfloor\frac{lv_i}{N}\right\rfloor
      -\left\lfloor\frac{kv_i}{N}\right\rfloor.
```

The fractional parts for `k` and `l` lie in the same interval of length
`1/B`. Their difference gives the displayed approximation bound. For the
last coordinate, the error is exactly zero and `w_n=l−k`.

If `w=r v`, its last coordinate forces `r=t`. The gcd condition implies
that any real scalar taking all coordinates of `v` to integers is itself
an integer. This follows from the integer Bézout identity, iterated along
the list of coordinates. Since `0<t<1`, parallelism is impossible.

The proof uses natural-number division and remainders. The finite labels
and the error identity are exact.

## The rational plane and its value

The vectors `v` and `w` span a rational plane `F` of dimension two. If
every coordinate of `v` is positive, then `F` is coordinate-free.

The verified coefficient-rounding theorem gives

```math
  \mathop{\mathrm{spaceValue}}(\mathop{\mathrm{realSpan}}F)
  \le \mathop{\mathrm{value}}(v)+\frac{1}{2B}.
```

The estimate applies to the full real plane. It is not restricted to the
sample times used to construct `w`.

## Four-speed cutoff

Every coordinate-free rational plane in four coordinates has value at
least `1/4`. Coordinate coalescence reduces this claim to the verified
bound for at most three distinct positive speeds.

For a primitive positive four-speed tuple with value below `2/9`, take
`B=18`. If its last coordinate exceeded `18^3`, the constructed plane
would satisfy

```math
  \mathop{\mathrm{spaceValue}}(F)
  \le \mathop{\mathrm{value}}(v)+\frac1{36}
  <\frac29+\frac1{36}=\frac14,
```

which contradicts that plane lower bound. Permutation invariance gives

```math
  v_i\le 5832\quad\text{for every coordinate }i.
```

The verified exported interface is:

**Lean excerpt**

```lean
theorem Loneliness.Pigeonhole.four_speed_cutoff
    (v : Fin 4 → ℕ)
    (hpositive : ∀ i, 0 < v i)
    (hprimitive : (List.ofFn v).foldr Nat.gcd 0 = 1)
    (hbelow : Loneliness.value (List.ofFn v) < (2 / 9 : ℝ)) :
    ∀ i, v i ≤ 5832
```

This cutoff does not assume the four-speed gap. The finite classification
of primitive tuples within the cutoff is a separate theorem. Distinctness
and sorting are not assumptions of the cutoff.

## Five-speed cutoff

For five speeds, take `B=23`. The constructed plane then has value
strictly below `2/9` whenever the original line has value below `1/5`,
because

```math
  \frac15+\frac1{46}<\frac29.
```

The finite critical-plane theorem classifies such planes, conditional on
the four-speed gap. Every coordinate-free integer direction in an
accepted plane has value `s/(5s+1)` below `1/5`.

Consequently, a primitive positive five-speed tuple of value below `1/5`
satisfies at least one of the following:

- every coordinate is at most `23^4 = 279841`;
- its value is `s/(5s+1)` for an integer `s≥1`.

The four-speed gap is an explicit hypothesis of this five-speed reduction.
The finite five-speed classification within the cutoff remains separate.

The proof composition is checked separately from the finite critical-plane
evidence. `LonelinessFiveSpeedReduction` takes both `FourSpeedGap` and
`CandidatePairsChecked` as explicit parameters. The latter is the exact
finite Boolean coverage proposition. `LonelinessFiveSpeedCutoff` removes
that parameter by using all 64 certificate blocks. Those blocks and the
final wrappers have passed their gates, so finite coverage is discharged
in the final cutoff theorem.

## Structural five-speed cutoff

The stronger endpoint uses the existing predicate
`CriticalFamilies.ContainsCriticalQuadruple`. It means that the speed list
contains a positive integer dilation of either `{1,2,3,4}` or `{1,3,4,7}`.
Containment concerns membership, so this predicate also applies to lists
with repeated entries.

Every integer direction with nonzero coordinates in a classified critical
product plane has this property. This structural statement does not need a
value bound on the direction. It follows from the critical quadruple in
the product plane, then transfers through the signed coordinate
permutation used by the classification.

The resulting finite/infinite endpoint is:

**Lean excerpt**

```lean
theorem Loneliness.Pigeonhole.five_speed_finite_or_critical_quadruple
    (hgap : Loneliness.CoordinateSubspace.FourSpeedGap)
    (v : Fin 5 → ℕ)
    (hpositive : ∀ i, 0 < v i)
    (hprimitive : (List.ofFn v).foldr Nat.gcd 0 = 1)
    (hbelow : Loneliness.value (List.ofFn v) < (1 / 5 : ℝ)) :
    (∀ i, v i ≤ 279841) ∨
      Loneliness.CriticalFamilies.ContainsCriticalQuadruple (List.ofFn v)
```

Thus every primitive nonfamily tuple below `1/5` lies inside the finite
coordinate box. This is the endpoint required to prove the exact list of
twelve nonfamily tuples. The weaker spectrum endpoint alone cannot prove
that list, since the twelve exceptional tuples also have spectrum values
of the form `s/(5s+1)`.

## Modules and verification

| Module | Statement |
|---|---|
| `LonelinessPigeonhole` | Primitive scaling, exact grid collision, independent integer approximation |
| `LonelinessPigeonholePlane` | Rational plane, dimension two, actual value bound |
| `LonelinessFourSpeedCutoff` | Unconditional cutoff `5832` for primitive four-speed tuples below `2/9` |
| `LonelinessFiveSpeedReduction` | Finite-or-spectrum proof with both mathematical and finite-coverage inputs explicit |
| `LonelinessFiveSpeedCutoff` | Conditional finite-or-spectrum result with cutoff `279841` |
| `LonelinessPlaneProductFamily` | Every nonzero integer direction in a critical product plane contains a critical quadruple |
| `LonelinessFiveSpeedFamilyCutoff` | Conditional finite-or-critical-quadruple result with cutoff `279841` |

`LonelinessPigeonhole`, `LonelinessPigeonholePlane`, and
`LonelinessFourSpeedCutoff` passed source checking and independent replay
with the pinned stock `leanchecker`. Their ten theorem declarations passed
the transitive axiom audit; only `propext`, `Classical.choice`, and
`Quot.sound` occur.

The five-speed proof core and final wrappers also passed source checks,
transitive axiom audits, and independent stock kernel replay. The 64
finite-plane certificate blocks passed their hosted gates, and the full
semantic composition passed against their hash-verified artifacts.

The two structural modules also passed source checks and separate stock
kernel replays. Their six theorem declarations passed the transitive
axiom audit with only the same three standard axioms.

The finite four-speed search and finite five-speed search are not supplied
by these cutoff modules. The stronger structural endpoint reduces the
exact nonfamily classification to the finite box, but does not assert its
enumeration result.

### `PLANE_CERTIFICATES.md`

# Finite critical-plane certificates

The complete finite matrix passed source compilation, separate kernel replay,
and the transitive axiom audit in [run 44446557652](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44446557652).
Every checked source hash matched the local proof sources. The exact receipts
are in [plane-certificate-receipts.json](plane-certificate-receipts.json).
The full finite calculation and its geometric composition are registered in
the accepted root. The plane theorem retains `FourSpeedGap` as an explicit
input; this is not the full five-speed classification. See
[the geometric reduction](PLANE_REDUCTION_LEAN.md).

The finite calculation has 64 blocks. Each block fixes two of the eight
canonical five-coordinate directions obtained by repeating one coordinate
of `[1,2,3,4]` or `[1,3,4,7]`. It checks all 120 permutations and 16 sign
choices for the second direction. The first sign is positive; the later
normalization proof accounts for global sign reversal.

The complete calculation therefore has 122,880 labelled cases. Repeated
coordinates cause duplicates, which are retained in the checked enumeration.

## The proposition being checked

For each pair of canonical indices `i,j`, the generated theorem is:

**Lean excerpt**

```lean
theorem checkedIJ : ∀ (n : Fin 120) (mask : Fin 16),
  pairTest (canonical i) (tableCandidate j (permutationAt n) mask) = true
```

`pairTest` says that the pair either fails an admissibility test or has a
free coordinate with a critical quadruple on the remaining coordinates.
The admissibility test examines the directions obtained by setting two
coordinates equal or opposite. A tested direction with no zero coordinate
must have one of the two critical absolute supports, up to positive scaling.

The support modules define these tests, prove complete permutation coverage,
and prove the logical soundness of the certificate interface. The accepted
geometric normalization connects the finite calculation to every rational
plane under the explicit `FourSpeedGap` hypothesis.

## Reproduction

Generate all candidate modules from the repository root:

```bash
python3 results/five-speed-spectrum/generate_plane_certificates.py
```

The default generator uses `decide +kernel`. Lean checks each Boolean
proposition by kernel reduction. Python writes the source text.

The hosted workflow divides the calculation into eight rows. Each row
generates eight modules, compiles their exact sources, replays their compiled
proofs with the pinned `leanchecker`, and audits their transitive axioms.
The permitted axioms are `propext`, `Classical.choice`, and `Quot.sound`.

Run a row locally after installing the pinned Lean toolchain and Mathlib cache:

```bash
python3 scripts/verify_plane_certificates.py --row 0
```

Each successful row prints a `PLANE_CERTIFICATE_RECEIPT` JSON record. The
record contains the commit, generator hash, support-source hashes, and all
eight generated-source hashes. The workflow fails if any stage fails.

Every row passed, and all generated block modules are now included in the
accepted root imports and kernel replay list. The exhaustive classification
of the original five-speed vectors is a separate remaining obligation.

[Run 44447687031](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44447687031)
repeated the same checks and retained the generated sources, compiled Lean
imports, and row receipts as workflow artifacts. The imported artifacts were
checked against GitHub's ZIP digests and the previously verified source hashes.

### `PLANE_REDUCTION_LEAN.md`

# Finite classification of rational planes

This development reduces the classification of low-value rational planes in
five coordinates to a finite, exact certificate. The mathematical input is
the four-speed gap, stated as an explicit hypothesis. The plane reduction,
normalization, finite tests, and conversion to the five-speed spectrum are
proved separately.

## Statements

For a rational subspace `E` of `ℚ⁵`, let `realSpan E` be its span in `ℝ⁵`.
Its value is the supremum, over all points `x` in that real span, of

```math
  \min_{0\le i<5}\mathop{\mathrm{dist}}(x_i,\mathbb Z).
```

`CoordinateFree E` means that each coordinate is nonzero at some point of
`E`. Different coordinates may use different witnesses.

`FourSpeedGap` states the following. If four distinct positive integer
speeds have value strictly below `2/9`, their list is a permutation of a
positive integer multiple of either

```math
  (1,2,3,4) \qquad\text{or}\qquad (1,3,4,7).
```

This predicate is a hypothesis of the plane theorem. It is neither an axiom
declaration nor a result asserted by the development.

The main plane theorem, `critical_product_of_low_value`, has these inputs:

- `FourSpeedGap`;
- a coordinate-free rational subspace `E` of `ℚ⁵`;
- `dim E = 2`;
- `spaceValue (realSpan E) < 2/9`.

It proves that a signed coordinate permutation sends `E` to

```math
  \mathop{\mathrm{span}}_{\mathbb Q}\{q,e_j\},
```

where `e_j` is the `j`th coordinate axis and the four coordinates of `q`
outside `j` are exactly one of the two critical quadruples. Thus those four
coordinates lie on one critical line, and coordinate `j` is free.

The theorem `spectrum_in_critical_product` supplies the next step. If an
integer vector `w` belongs to such a product plane, every coordinate of
`w` is nonzero, and its speed value is below `1/5`, then

```math
  \mathop{\mathrm{value}}(w)=\frac{s}{5s+1}
  \qquad\text{for some integer }s\ge1.
```

The speed list for an integer vector uses its distinct absolute
coordinates. The proof also uses the full five-entry list, including
repetitions, when applying the verified critical-family theorem.

## Two integer directions in the plane

The starting point is coordinate coalescence. A coordinate-free rational
plane contains an integer direction whose coordinates are all nonzero
and whose absolute coordinates have at most four distinct values.

The strengthened coalescence theorem constructs a second such direction
outside the first direction's line. It does this by choosing a hyperplane
of the exact form

```math
  x_a=\varepsilon x_b,\qquad \varepsilon\in\{-1,1\},
```

whose restriction to the plane remains coordinate-free and which avoids
a prescribed vector with all coordinates nonzero. Clearing denominators
gives the second integer vector. Both vectors lie exactly in the original
rational plane, and they span it over `ℚ`.

The avoiding condition comes from fixing the functional used to normalize
the coordinate forms: evaluate each form at the prescribed vector.
Orient the selected forms so their evaluations are positive. Their signed
sum then has positive evaluation, so its kernel avoids that vector.
An ordering argument selects two forms whose signed sum is not parallel
to any original coordinate form. Its kernel therefore remains
coordinate-free. The resulting coordinate coefficients are exactly
`1` and `-1`; normalization is used to select the pair, not to replace
those coefficients by arbitrary weights.

The verified lower bound for at most three distinct positive speeds is
`1/4`. Each direction in a plane of value below `2/9` therefore has
exactly four distinct absolute speeds. Applying `FourSpeedGap` makes
both directions critical.

## Complete normalization

There are eight positive canonical five-coordinate patterns:

| Critical support | Repeated coordinate | Pattern |
|---|---:|---|
| `1,2,3,4` | 1 | `1,1,2,3,4` |
| `1,2,3,4` | 2 | `1,2,2,3,4` |
| `1,2,3,4` | 3 | `1,2,3,3,4` |
| `1,2,3,4` | 4 | `1,2,3,4,4` |
| `1,3,4,7` | 1 | `1,1,3,4,7` |
| `1,3,4,7` | 3 | `1,3,3,4,7` |
| `1,3,4,7` | 4 | `1,3,4,4,7` |
| `1,3,4,7` | 7 | `1,3,4,7,7` |

`critical_direction_normalization` proves that every critical integer
direction with five nonzero coordinates is a positive integer dilation
of a signed permutation of one of these patterns. The proof derives the
single repeated coordinate from list length and support; it does not
assume that repeated coordinates have been placed in a particular order.

Apply one signed coordinate permutation to make the first direction a
positive canonical pattern, after removing its scalar. Transform the
second direction by the same map. Its absolute speed support is unchanged.
Normalize its positive scalar and its overall sign so its first coordinate
is positive. Its four remaining signs are encoded by a number from `0`
through `15`.

`normalized_low_plane` proves that this procedure covers every plane in
the theorem. The normalized pair spans the transformed plane exactly.
Signed coordinate permutations preserve the actual supremum defining
the plane value.

## The finite test

Write the normalized directions as `q` and `c`. For every pair `a < b`
and every sign `ε = ±1`, form the integer vector

```math
  u_k=(q_a-\varepsilon q_b)c_k
       -(c_a-\varepsilon c_b)q_k.
```

This vector belongs to the plane and satisfies `u_a = ε u_b`. If every
coordinate of `u` is nonzero, its distinct absolute speeds number at
most four. The actual low-value plane hypothesis and `FourSpeedGap`
therefore force its absolute support to be a positive multiple of one
of the two critical quadruples.

The Boolean support test computes the smallest absolute coordinate `m`
and checks equality of supports with `m * [1,2,3,4]` or
`m * [1,3,4,7]`. It checks both inclusions. A line with a zero coordinate
is skipped. `admissibleTest_of_low_plane` proves that every plane under
the theorem's hypotheses passes this precise Boolean test.

The conclusion of each finite test is a free coordinate `j` for which:

1. deleting coordinate `j` from `q` leaves one critical quadruple;
2. every two-coordinate minor outside `j` vanishes:
   `q_i * c_k = q_k * c_i` for `i,k ≠ j`.

The certificate covers eight choices for `q`, eight patterns for `c`,
all 120 coordinate permutations, and all 16 sign masks. This gives
122,880 indexed cases. The repeated coordinate makes each distinct
second direction occur twice, so there are 61,440 distinct ordered
vector pairs.

The 120-entry permutation table is proved equal to Mathlib's complete
permutation enumeration. A separate coverage theorem applies the table
to every coordinate permutation. Sign coverage is also proved in Lean.
The finite check therefore has no unverified normalization or coverage
step.

## From accepted minors to the spectrum

Vanishing minors show that all four coordinates outside `j` are
proportional to the corresponding coordinates of `q`. Hence the plane
lies in `span {q,e_j}`. Both spaces have dimension two, so they are equal.
`canonical_product_structure` proves this equality.

For an integer vector in this product plane, choose the coordinate of the
critical quadruple that equals `1`. Its integer value determines the
common scalar on the other three critical coordinates. Taking absolute
values gives a positive integer dilation of the entire critical
quadruple in the five-entry speed list. The already verified
critical-family classification then gives `s/(5s+1)` below `1/5`.
Signed permutation invariance transfers the result to the original
integer vector.

## Modules

| Module | Role |
|---|---|
| `LonelinessCoalescenceAvoiding` | Coalescence avoiding a prescribed vector |
| `LonelinessTwoDirections` | Concrete coordinate hyperplane with avoidance |
| `LonelinessPlaneDirections` | Two integer directions spanning the plane |
| `LonelinessPlaneGap` | Exact four-speed input and its use on both directions |
| `LonelinessCriticalNormalization` | Eight-pattern classification of directions |
| `LonelinessSignedCoordinates` | Signed permutation and value invariance |
| `LonelinessPlaneNormalization` | Complete normalized input domain |
| `LonelinessPlaneCertificateDefs` | Exact Boolean tests |
| `LonelinessPlanePermutationTable` | Complete permutation table |
| `LonelinessPlaneWitness` | Optional short rejection witnesses |
| `LonelinessPlaneWitnessSoundness` | Test soundness and table coverage |
| `LonelinessPlaneCertificate00` through `77` | The 64 complete finite blocks |
| `LonelinessPlaneCertificate` | Universal finite-pair theorem |
| `LonelinessPlaneAdmissibility` | Actual plane hypothesis implies test acceptance |
| `LonelinessPlaneProduct` | Accepted test implies the product plane structure |
| `LonelinessPlaneClassificationCore` | Classification with exact finite coverage as a parameter |
| `LonelinessPlaneClassification` | Low-value plane classification |
| `LonelinessProductSpectrum` | Spectrum of integer directions in product planes |

`generate_plane_certificates.py` writes the 64 finite blocks. Its default
output asks Lean to reduce each complete block in the kernel. The optional
`--rows` form proposes shorter rejecting-line witnesses and checks each
row separately. Correctness depends on the Lean proofs, including
coverage, rather than on the Python generator.

The semantic composition is separated from the generated evidence.
`CandidatePairsChecked` is the exact proposition that all normalized
candidate pairs pass `pairTest`. The core classification takes this
proposition as an explicit parameter. The final classification supplies
it using the complete 64-block theorem. No assertion of finite coverage
is introduced as an axiom or left implicit.

## Verification status

All four support modules and all 64 finite blocks passed source checking,
stock `leanchecker` replay, and the transitive logical-axiom whitelist in
[hosted run 44446557652](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44446557652)
at commit `bac947b`. All eight row receipts were retrieved. The 64 source
hashes, generator hash, and four support hashes match the local files.

The geometric normalization, admissibility, product semantics, and
explicit-coverage proof cores also passed source checks, the
53-declaration transitive axiom audit, and separate stock kernel replays.
The final aggregate and classification wrappers passed source checking,
their seven-declaration audit, and separate kernel replays against the
imported, hash-verified certificate artifacts. These checks allow only
`propext`, `Classical.choice`, and `Quot.sound`.

`FourSpeedGap` remains an explicit mathematical input. The finite plane
reduction is complete under that hypothesis. The full five-speed result
also requires the four-speed classification and the remaining finite
classification of the original speed vectors.

### `ROOT_INTEGER_LEAN.md`

# Integer lift from modular root covers

## Statement and current verification status

This note describes the generic integer lift in
`Conjectures/LonelinessFiveSpeedRootIntegerLift.lean`.
All six integer-lift modules have passed source checks with warnings
treated as errors, the transitive axiom audit, and separate stock
`leanchecker` replays. The audit checked 181 theorem declarations in the
combined root semantics and integer namespaces. It found only
`propext`, `Classical.choice`, and `Quot.sound`.

The theorem retains its explicit finite-cover and prime-product inputs.
It does not by itself complete the five-speed classification.

Let `v : Fin 5 → ℕ` be positive and injective. Suppose every coordinate is
at most `C`, and

```math
\mathop{\mathrm{value}}(v)<\frac15.
```

Let `ps` be a finite set of primes, each greater than seven. Suppose every
prime in `ps` has a complete modular root cover, and

```math
(4C)^{111}<\prod_{p\in ps}p.
```

The theorem `Loneliness.FiveSpeedRoot.root_integer_relation_lift` concludes
`IntegerRootOutcome v`. This is the following disjunction:

1. Two distinct rows of the literal 50-row integer relation catalogue
   vanish on `v`.
2. A permutation of `v` satisfies the two rows of `special134Relations`.
   Its first three coordinates therefore have ratio `1 : 3 : 4`.

The theorem does not assume primitivity. The coordinate cutoff and the
concrete finite covers are separate inputs. In particular, the number
`279841`, the chosen 230 primes, and their finite root certificates do not
occur as hidden assumptions in this generic theorem.

## Exact factor count

The proof uses a list of 111 signed integer factors.

| Factors | Count | Bound on absolute value |
| --- | ---: | ---: |
| The five speeds | 5 | `C` |
| `vᵢ − vⱼ` and `vᵢ + vⱼ`, for `i < j` | 20 | `2C` |
| The 80 canonical signed short forms | 80 | `3C` |
| Six factors attached to `x + y = z` | 6 | `4C` |

The six factors are

```math
y-3x,\quad 3y-x,\quad y+4x,\quad 4y+x,
\quad 3y+4x,\quad 4y+3x.
```

The same list applies when the two addends are equal. Since
`x + y = z ≤ C`, each factor has absolute value at most `4C`. Bounding
`x` and `y` separately would give an unnecessarily larger estimate.

The module `RootIntegerFactors` proves that, for positive `x` and `y`,
one of these factors is zero exactly when `y = 3x` or `x = 3y`.
Together with `x + y = z`, this gives an actual positive `1 : 3 : 4`
triple.

## Choosing a prime

`RootIntegerAvoidance` proves a general signed-integer lemma. Replace every
zero factor by one. The resulting product is nonzero and has absolute
value at most `B ^ factors.length` when every original absolute value is
at most `B`, with `B ≥ 1`.

If the product of a finite set of distinct primes is larger than that
bound, one prime divides none of the replaced factors. For this prime,
every original factor which is divisible by the prime must equal zero.

This argument uses divisibility of products of distinct primes. It does
not assume that any original factor is nonzero. It therefore applies
without guessing which short integer relations hold.

## From 80 modular forms to 50 integer relations

The modular cover uses all 80 canonical signed forms: 40 doubled forms
and 40 forms supported on three coordinates. Their coefficient absolute
values sum to three. The first nonzero coefficient is positive, fixing
the overall sign.

The integer catalogue consists of the 50 forms containing a negative
coefficient. `RootIntegerForms` proves an explicit injective map from
these 50 rows to the 80-row table. The table equalities, its completeness
for mixed signs, and the converse additive representation are checked
by Lean's kernel.

The other 30 forms cannot vanish on positive integer speeds. This
exclusion is applied only after modular divisibility has become an
actual integer equality. The modular finite checker retains all 80
forms.

Every actual zero form is an additive relation

```math
v_i+v_j=v_k,
```

with `i ≠ k` and `j ≠ k`. The proof allows `i = j`.
Two distinct zero forms give two distinct rows of the 50-row catalogue.

## The folded 1:3:4 branch

The global modular cover can also return a folded `1 : 3 : 4` triple.
Avoiding divisibility of the five speeds ensures that its base is
nonzero modulo the chosen prime. Since the prime is greater than seven,
the folded residues of the multiples `1`, `3`, and `4` are distinct.
They therefore correspond to three distinct coordinates.

Choose signs for these three coordinates. The proof forms a signed
short relation `r` and a phase vector `φ` such that

```math
r\mathbin{\cdot}\varphi=0,
\qquad
v_i\equiv \varphi_i A\pmod p
```

on the support of `r`. Every phase on that support belongs to
`{−4, −3, −1, 1, 3, 4}`. Consequently the associated short form is
divisible by the chosen prime and is an actual integer zero.

If there is a unique actual zero form, compare it with its additive
representation `vᵢ + vⱼ = vₖ`. Their supports agree, including when the
additive relation was initially allowed to repeat a coordinate. The
phase values then satisfy

```math
\varphi_i+\varphi_j=\varphi_k.
```

The module `RootIntegerPhases` checks all 216 triples of the six possible
phase values. Each valid triple has distinct first and second phase
values, and one of the six extra coefficient forms vanishes. The first
fact excludes a repeated coordinate. The second makes one of the six
extra integer factors divisible by the prime. Prime avoidance turns that
divisibility into zero, giving the actual positive `1 : 3 : 4` triple.

The permutation adapter in `LonelinessFiveSpeedTriplePermutation` puts
this triple into the first three coordinates and proves the requested
`special134Relations` matrix equation.

## Final cases

If two actual short forms already vanish, the 50-row mapping gives the
first outcome directly.

If exactly one actual short form vanishes, use its additive relation to
choose the six extra factors. The selected prime's global cover either
gives two short zero forms or gives the folded triple handled above.

If no actual short form vanishes, choose both extra-factor parameters to
be zero. These zero factors are replaced by one. Either structural
branch of the global cover then produces an actual short zero form,
contradicting this case.

The speed and pair factors remove the cover's zero-coordinate and
folded-collision alternatives. A modular witness contradicts
`value(v) < 1/5` through the already verified root semantics.

## Module boundaries

| Module suffix after `LonelinessFiveSpeed` | Responsibility |
| --- | --- |
| `RootIntegerAvoidance` | General prime avoidance with zero-factor replacement |
| `RootIntegerForms` | Exact 80-to-50 mapping, positivity exclusions, additive converse, `3C` bound |
| `RootIntegerFactors` | Six extra factors and their joint `4C` bound |
| `RootIntegerPhases` | Signed phase bookkeeping and the 216-case calculation |
| `RootInteger134` | Folded triple, uniqueness, and actual special relation |
| `RootIntegerLift` | Literal 111-factor list and the final conditional theorem |

The finite computations use `decide +kernel`. They do not use
`native_decide`. The numerical prime product and every modular root cover
must have their own verified receipts before this theorem can supply an
unconditional finite reduction.

## Frozen source receipt

The local gate controller completed with exit code zero. Its receipt is
`five-speed-root-integer-gates.log`. The machine-readable manifest
`five-speed-root-integer-manifest.json` records all 29 project source
dependencies, dependency pins, source-check logs, and emitted artifact
hashes. A separate hosted task checks this full project closure.

| Integer module suffix | Source SHA-256 |
| --- | --- |
| `Avoidance` | `bfa7a42b43eb52f8e803a7f98aef0747214851212f3e9c7433bfd82cb640567d` |
| `Forms` | `fb6985173907a5e7b13a0cc0ef99aba84c745477c05acd217235717590b5c839` |
| `Factors` | `d67bc675cbb2459f2f8c99222644dce6daeea75076586cac988f65dd60d19778` |
| `Phases` | `9873c644108b0b4b3129c77d3c58d7bcf217b42b40a72ecf7fa8187dc39a0a25` |
| `134` | `f30783bc2e3e9b9cba32b537213250d1474273abcf51972341642d0b2a25a2e0` |
| `Lift` | `558540fcef2eb6f0a89c9a1b3f2b028cf8ae2a563e9c5158f59b41f18b057364` |

The draft v1 manifest is retained as historical evidence. The one-line
list-membership repair in `Lift` defines the v2 source shown above; only
this v2 source has the completed lift receipt.

### `ROOT_SEMANTICS_LEAN.md`

# Modular root cover semantics

This document describes the semantic bridge from a finite normalized modular
root certificate to arbitrary five-coordinate natural-number inputs. The
concrete normalized cover is a separate finite certificate. These modules do
not assume that a Python or C++ search proves that certificate.

## Statements and scope

For a modulus `p`, write

```math
\mathop{\mathrm{fold}}_p(a)=\min(a\bmod p,\ p-(a\bmod p)).
```

`NormalizedQuintuple p inv q` means that the five natural-number coordinates
of `q` satisfy all four conditions:

1. `q 0 = 1`.
2. The coordinates are strictly increasing.
3. `2 * q 4 ≤ p`.
4. For every pair of distinct coordinates `i,j`, the folded ratio
   `folded p (inv (q i) * q j)` is at least `q 1`.

The inverse function must satisfy

```math
a\mathop{\mathrm{inv}}(a)\equiv1\pmod p
\qquad(0\lt a,\ 2a\le p).
```

`NormalizedRootCover p inv` states that every such normalized quintuple has
one of three outcomes: a modular loneliness witness at threshold `1/5`, at
least two distinct short zero forms, or a folded dilation of `{1,3,4}`.

`rootCover_of_normalized` turns that hypothesis into `GlobalRootCover p`.
Its other hypotheses are `2 ≤ p` and the displayed inverse property. For
every `v : Fin 5 → ℕ`, the global conclusion is the disjunction

```math
\begin{aligned}
&\text{a modular witness at threshold }1/5,
\\ &p\mid v_i\text{ for some }i,
\\ &p\mid(v_i-v_j)\text{ or }p\mid(v_i+v_j)\text{ for some }i\lt j,
\\ &\text{at least two distinct short forms vanish modulo }p,
\\ &\text{a folded dilation of }\{1,3,4\}\text{ occurs among the coordinates.}
\end{aligned}
```

The input does not need to be sorted, distinct, positive, primitive, or
already reduced modulo `p`. The zero and collision branches cover precisely
the degeneracies excluded by strict normalized quintuples. The subsequent
prime-product argument includes the coordinate and signed-pair factors.

`rootCover_of_scalar_table` obtains the inverse property from the separately
checked scalar table. `rootOutcome_of_value_lt` removes the witness branch
when `Loneliness.value (List.ofFn v) < 1/5`.

## The 80 signed forms

A coefficient vector is a function `Fin 5 → ℤ`. `ShortShape` requires that
the sum of its five absolute coefficients is `3` and that each absolute
coefficient is at most `2`. `CanonicalForm` additionally requires that the
first nonzero coefficient is positive.

These conditions give exactly 80 forms:

- 40 forms of shape `2*v_i ± v_j`, with `i ≠ j`, modulo overall sign.
- 40 forms of shape `v_i ± v_j ± v_k`, with `i < j < k`, modulo overall sign.

`formRows : Fin 80 → Row` lists the vectors in lexicographic order.
`formRows_spec`, `formRows_complete`, `formRows_injective`, and
`formRows_eq_up_to_sign_iff` establish the shape, completeness, and uniqueness
of this list. The finite checks are Lean kernel computations over explicit
finite domains. The source does not use `native_decide`.

The 50 rows with both positive and negative coefficients are the later
positive integer relation catalogue. The other 30 rows cannot vanish on a
strictly positive integer tuple, but they can vanish modulo a prime. They
remain present throughout the modular root argument.

`TwoShortRelations p v` is the assertion that at least two indices in
`Fin 80` satisfy

```math
p\mid\sum_i r_i v_i.
```

`twoShortRelations_iff` exposes two distinct indices. `exists_zero_form_ne`
allows the later prime-product argument to exclude any one designated
relation and retain another zero form.

## Computable structural leaf checker

`rootStructuralCheck p q` counts the zero forms once and tests five possible
bases for the folded `{1,3,4}` pattern. It does not enumerate pairs of the 80
forms. Its result implies

**Lean excerpt**

```lean
TwoShortRelations p q ∨ Folded134 p q
```

by `rootStructuralCheck_sound`. For `0 < p`,
`rootStructuralCheck_complete` proves the converse. The finite root scan can
therefore use this Boolean function as its structural leaf callback.

## Transport to unrestricted coordinates

The construction reuses `Loneliness.Modular.minimum_pair_normalization`.
For five distinct nonzero folded coordinates, that theorem produces a
common modular unit and its inverse. Sorting the resulting support gives
the strictly increasing `q` and a coordinate permutation `π` with

```math
q_i=\mathop{\mathrm{fold}}_p(u\,v_{\pi(i)}).
```

The three normalized outcomes transfer as follows:

| Outcome | Formal transport |
| --- | --- |
| Modular witness | Existing folded-unit witness invariance and list permutation invariance |
| Two short zero forms | Coordinate signs, permutation, unit cancellation, and canonicalization modulo overall sign |
| Folded `{1,3,4}` | Multiplication of the pattern base by the inverse unit |

The short-form transformation is injective modulo overall sign.
`two_distinct_forms_signPerm` proves that two distinct canonical indices stay
distinct. The proof does not replace the two-relation condition by a weaker
single-relation statement.

## Files and verification

The implementation consists of these five modules in the Lean project:

- `Conjectures.LonelinessFiveSpeedRootSemanticsForms`
- `Conjectures.LonelinessFiveSpeedRootSemanticsDefs`
- `Conjectures.LonelinessFiveSpeedRootSemanticsNormalize`
- `Conjectures.LonelinessFiveSpeedRootSemanticsTransport`
- `Conjectures.LonelinessFiveSpeedRootSemantics`

All five source files pass Lean source checking. The transitive namespace
audit passes for 76 theorem declarations, using only `propext`,
`Classical.choice`, and `Quot.sound`. All five modules also pass independent
stock `leanchecker` replay, with one target per checker process.

The Forms and Defs replays were completed locally after the first hosted
root-star run stopped before its replay stage. No verification claim relies
on that failed run. The successful local replay receipts match all five
source hashes below.

| Module suffix | SHA256 |
| --- | --- |
| `Forms` | `da1326f1d3327a3635987873f69751e08593c491cec9185a2773cce9bf0f68ad` |
| `Defs` | `224f3bdc6c694529d359e0f5aadffe1a61d6400d9377897ed0007dd998d4869b` |
| `Normalize` | `6913ef544e631210fa61668287ef90c161e744a549a4325555c9e29864d81db8` |
| `Transport` | `ccd1a686ea3b0b7450aa59423f35b274668de8292c2e17ddee6e089f6ee82d79` |
| Final wrapper | `0f40fd4f4a488d93cd1e4467ad073c4e0f1a883a188b57f7c3815064f2731234` |

These semantic theorems do not assert a concrete normalized root cover or
the full five-speed classification. A concrete cover remains an explicit
finite premise in the root-cover transfer theorem.

### `SMALL_RUNNERS_LEAN.md`

# Lean lower bounds for at most three speeds

[`LonelinessSmallRunner.lean`](../../lean/Conjectures/LonelinessSmallRunner.lean)
proves the lonely-runner lower bounds for one, two, and three speeds, and
transfers them to rational subspaces.

The theorem `value_ge_one_div_length_add_one` states that every nonempty list
$`D`$ of positive integer speeds with $`|D|\le3`$ satisfies

```math
\mathop{\mathrm{value}}(D)\ge\frac1{|D|+1}.
```

Repeated entries are allowed. For a bound in terms of the number of distinct
speeds, apply the theorem to the list of distinct speeds, whose value is the
same.

## Proof dependencies

`Loneliness.Packing.one_div_length_add_one_le_density` proves the lower bound
for the maximal density of a set avoiding the differences in $`D`$. Its proof
uses a finite greedy construction, repeats a finite block with a separating
gap, and passes to arbitrarily large blocks.

`Haralambis.density_eq_value` proves that this maximal density equals the
actual circle loneliness value for every positive triple. Its proof allows
repeated differences.

The new module proves that both density and loneliness value depend only on
the list's support. A one-speed or two-speed list can therefore be padded
with repeated entries when applying Haralambis's equality. The greedy lower
bound is applied to the original list, so the constants remain $`1/2`$,
$`1/3`$, and $`1/4`$, respectively.

`lonelyRunnerBound m hm` discharges the predicate
`Loneliness.CoordinateSubspace.LonelyRunnerBound m` whenever $`m\le3`$.
This predicate says that every nonempty list of at most $`m`$ distinct
positive integer speeds has value at least $`1/(m+1)`$.

## Subspace consequences

Let $`E_{\mathbb Q}\subseteq\mathbb Q^n`$ have real span $`E`$, and assume
that no coordinate vanishes identically on $`E`$. The coordinate-coalescence
construction produces an integer-speed line in $`E`$ with at most
$`n-\dim E+1`$ distinct absolute speeds. Therefore, when that number is at
most three,

```math
M(E)\ge\frac1{n-\dim E+2}.
```

`subspace_value_lower` proves this inequality with no remaining lonely-runner
hypothesis. In five coordinates the following three theorems provide exactly
the larger-subspace bounds used in the norm reduction:

| Theorem | Dimension | Lower bound |
| --- | ---: | ---: |
| `five_coordinate_dimension_three` | 3 | $`1/4`$ |
| `five_coordinate_dimension_four` | 4 | $`1/3`$ |
| `five_coordinate_dimension_five` | 5 | $`1/2`$ |

These are bounds for the existing `Loneliness.SubspaceDensity.spaceValue`,
defined as a supremum of the actual nearest-integer clearance.

## Verification

The module compiles with the pinned toolchain and passed independent
`leanchecker` replay. Seven headline declarations were audited transitively;
their only axioms are `propext`, `Classical.choice`, and `Quot.sound`.

The four-speed gap and the lattice product estimate are not consequences of
these three-speed lower bounds. They remain separate inputs to the full
five-speed classification.

### `SUBSPACE_EXTENSION_LEAN.md`

# Lean dimension and density of subspace extensions

[`LonelinessSubspaceExtension.lean`](../../lean/Conjectures/LonelinessSubspaceExtension.lean)
combines the dimension calculation with the previously proved rounding
construction. It supplies the subspace part of the density lemma used in the
norm reduction.

Let $`E\subseteq\mathbb R^n`$, and let $`P`$ be any real linear map that
vanishes on $`E`$. Suppose the vectors $`P(w_1),\ldots,P(w_j)`$ are linearly
independent. The theorem `Loneliness.SubspaceDensity.extension_finrank` proves

```math
\dim\bigl(E+\mathop{\mathrm{span}}_{\mathbb R}\{w_1,\ldots,w_j\}\bigr)
=\dim E+j.
```

Independence of the images implies independence of the original vectors.
It also makes their span disjoint from $`\ker P`$, and therefore from $`E`$.
The dimension formula for the sum of two subspaces then gives the result.
The map need not be an orthogonal projection; any map with the stated
properties is sufficient.

The theorem `rational_integer_extension` starts with a rational subspace
$`E_{\mathbb Q}\subseteq\mathbb Q^n`$, its real span $`E`$, and integer vectors
$`w_1,\ldots,w_j`$. It constructs

```math
F_{\mathbb Q}=E_{\mathbb Q}
+\mathop{\mathrm{span}}_{\mathbb Q}\{w_1,\ldots,w_j\}.
```

It proves all of the following in one statement:

- The real span of $`F_{\mathbb Q}`$ equals
  $`E+\mathop{\mathrm{span}}_{\mathbb R}\{w_1,\ldots,w_j\}`$.
- Its rational dimension is $`\dim_{\mathbb Q}E_{\mathbb Q}+j`$.
- No coordinate vanishes identically on the extension if this holds for $`E`$.

For arbitrary $`v_i\in E`$, its actual loneliness value satisfies

```math
  M(\mathop{\mathrm{realSpan}}F_{\mathbb Q})
  \le M(E)+\frac12\sum_{i=1}^j\|w_i-v_i\|_\infty.
```

The last inequality is the existing coefficient-rounding theorem, applied to
the explicitly constructed space. With $`v_i`$ chosen as the component of
$`w_i`$ in $`E`$, the errors are the projected vectors used by the lattice
argument.

The module compiles with the pinned toolchain and passed independent
`leanchecker` replay. Both headline declarations have only `propext`,
`Classical.choice`, and `Quot.sound` as transitive axioms.

This theorem accepts the independent images as input. It does not establish
the successive-minima product inequality, the covolume identity, or a
cube-section volume bound. Those inputs are still required to obtain the
specific short projected vectors used by the full norm reduction.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/LonelinessIntegerDirection.lean` (2.7 KB)

```lean
import Conjectures.LonelinessCoordinateClasses
import Mathlib.RingTheory.Localization.Integer
import Mathlib.RingTheory.Localization.FractionRing
import Mathlib.Algebra.Order.Ring.Int
import Mathlib.Algebra.CharZero.Infinite

/-! An integer direction with few distinct absolute speeds inside every
coordinate-free rational subspace. Denominators are cleared with a positive
common integer multiplier. -/

namespace Loneliness.CoordinateSubspace

open scoped nonZeroDivisors

variable {ι : Type*} [Fintype ι]

theorem clear_rational_denominators (v : ι → ℚ) :
    ∃ (d : ℤ) (w : ι → ℤ), 0 < d ∧ ∀ i, (w i : ℚ) = (d : ℚ) * v i := by
  classical
  obtain ⟨d, hd⟩ := IsLocalization.exist_integer_multiples_of_finite (Submonoid.pos ℤ) v
  choose w hw using hd
  refine ⟨d, w, d.property, ?_⟩
  intro i
  simpa only [Algebra.smul_def, algebraMap_int_eq, Int.coe_castRingHom] using hw i

theorem natAbs_values_card_le_rational_abs (w : ι → ℤ) :
    Nat.card (Set.range (fun i => (w i).natAbs)) ≤
      Nat.card (Set.range (fun i => |(w i : ℚ)|)) := by
  let f : Set.range (fun i => (w i).natAbs) → Set.range (fun i => |(w i : ℚ)|) :=
    fun x => ⟨((x : ℕ) : ℚ), by
      obtain ⟨i, hi⟩ := x.property
      refine ⟨i, ?_⟩
      rw [← hi]
      simp [Nat.cast_natAbs, Int.cast_abs]⟩
  have hf : Function.Injective f := by
    intro x y h
    apply Subtype.ext
    have h' : ((x : ℕ) : ℚ) = ((y : ℕ) : ℚ) := congrArg Subtype.val h
    exact_mod_cast h'
  exact Nat.card_le_card_of_injective f hf

theorem exists_integer_direction [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ)) (hfree : CoordinateFree E) :
    ∃ w : ι → ℤ, (fun i => (w i : ℚ)) ∈ E ∧ (∀ i, w i ≠ 0) ∧
      Nat.card (Set.range (fun i => (w i).natAbs)) ≤
        Fintype.card ι - Module.finrank ℚ E + 1 := by
  classical
  obtain ⟨F, hFE, hFdim, hFfree, hcount⟩ := exists_coordinate_free_line_card E hfree
  obtain ⟨v, hv⟩ := Module.Dual.exists_forall_ne_zero_of_forall_exists (coordinateForm F)
    (fun i => by
      obtain ⟨x, hx, hxi⟩ := hFfree i
      exact ⟨⟨x, hx⟩, hxi⟩)
  obtain ⟨d, w, hd, hw⟩ := clear_rational_denominators (v : ι → ℚ)
  have hweq : (fun i => (w i : ℚ)) = (d : ℚ) • (v : ι → ℚ) := by
    funext i
    exact hw i
  have hwF : (fun i => (w i : ℚ)) ∈ F := by
    rw [hweq]
    exact F.smul_mem _ v.property
  have hdne : (d : ℚ) ≠ 0 := by exact_mod_cast (ne_of_gt hd)
  refine ⟨w, hFE hwF, ?_, ?_⟩
  · intro i hzero
    have h := hw i
    rw [hzero, Int.cast_zero] at h
    exact mul_ne_zero hdne (hv i) h.symm
  · exact (natAbs_values_card_le_rational_abs w).trans
      ((absolute_values_card_le_classCount hwF).trans hcount)

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessCoalescence.lean` (7.6 KB)

```lean
import Mathlib.Algebra.Module.Submodule.Union
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dual.Lemmas
import Mathlib.LinearAlgebra.FiniteDimensional.Basic
import Mathlib.Data.Fintype.Lattice
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.NormNum
import Mathlib.Tactic.Positivity
import Mathlib.Tactic.Ring

/-! Coordinate coalescence for finite families of nonzero linear forms.
Two separating functionals replace the cyclic-order argument: two adjacent
normalized scalar values yield a signed sum outside every original line. -/

namespace Loneliness.Coalescence

noncomputable section

variable {K : Type*} [Field K] [LinearOrder K] [IsStrictOrderedRing K]

def orientation (x : K) : K := if 0 < x then 1 else -1

omit [IsStrictOrderedRing K] in
theorem orientation_cases (x : K) : orientation x = 1 ∨ orientation x = -1 := by
  unfold orientation
  split_ifs <;> simp

theorem orientation_mul_pos {x : K} (hx : x ≠ 0) : 0 < orientation x * x := by
  rcases lt_trichotomy x 0 with h | h | h
  · have hn : ¬0 < x := by linarith
    simp only [orientation, ite_eq_right hn, neg_one_mul]
    linarith
  · exact False.elim (hx h)
  · simp [orientation, h]

variable {ι V : Type*} [Fintype ι] [AddCommGroup V] [Module K V]

theorem exists_signed_sum_avoiding_lines [Infinite K] (v : ι → V) (hv : ∀ i, v i ≠ 0)
    (hpair : ∃ p q, v p ∉ Submodule.span K {v q}) :
    ∃ (a b : ι) (σ τ : K), a ≠ b ∧
      (σ = 1 ∨ σ = -1) ∧ (τ = 1 ∨ τ = -1) ∧
      ∀ (k : ι) (c : K), σ • v a + τ • v b ≠ c • v k := by
  classical
  obtain ⟨p, q, hpq⟩ := hpair
  let : Nonempty ι := ⟨p⟩
  obtain ⟨f, hf⟩ := Module.exists_dual_forall_apply_ne_zero (K := K) v hv
  let u : ι → V := fun i => (f (v i))⁻¹ • v i
  have hrecover (i : ι) : f (v i) • u i = v i := by
    simp [u, smul_smul, hf i]
  have hupq : u p ≠ u q := by
    intro heq
    apply hpq
    apply Submodule.mem_span_singleton.mpr
    refine ⟨f (v p) / f (v q), ?_⟩
    calc
      (f (v p) / f (v q)) • v q = f (v p) • u q := by
        simp [u, div_eq_mul_inv, smul_smul]
      _ = f (v p) • u p := by rw [heq]
      _ = v p := hrecover p
  let P := {ij : ι × ι // u ij.1 ≠ u ij.2}
  obtain ⟨g, hg⟩ := Module.exists_dual_forall_apply_ne_zero (K := K)
    (fun ij : P => u ij.1.1 - u ij.1.2) (fun ij => sub_ne_zero.mpr ij.2)
  have hsep (i j : ι) (heq : g (u i) = g (u j)) : u i = u j := by
    by_contra hne
    apply hg ⟨(i, j), hne⟩
    simp only [map_sub, heq, sub_self]
  let r : ι → K := fun i => g (u i)
  have hrpq : r p ≠ r q := fun h => hupq (hsep p q h)
  obtain ⟨a, ha⟩ := Finite.exists_min r
  have hgreater : ∃ b, r a < r b := by
    by_contra hn
    have hle (i : ι) : r i ≤ r a := le_of_not_gt (fun h => hn ⟨i, h⟩)
    apply hrpq
    exact (le_antisymm (hle p) (ha p)).trans (le_antisymm (hle q) (ha q)).symm
  let P' := {i : ι // r a < r i}
  obtain ⟨c, hc⟩ := hgreater
  let : Nonempty P' := ⟨⟨c, hc⟩⟩
  obtain ⟨b, hb⟩ := Finite.exists_min (fun i : P' => r i.1)
  have hab : r a < r b.1 := b.2
  have hgap (i : ι) : r i ≤ r a ∨ r b.1 ≤ r i := by
    by_cases hi : r a < r i
    · exact Or.inr (hb ⟨i, hi⟩)
    · exact Or.inl (le_of_not_gt hi)
  let σ := orientation (f (v a))
  let τ := orientation (f (v b.1))
  let A := σ * f (v a)
  let B := τ * f (v b.1)
  let w := σ • v a + τ • v b.1
  have hA : 0 < A := orientation_mul_pos (hf a)
  have hB : 0 < B := orientation_mul_pos (hf b.1)
  have hgr (i : ι) : g (v i) = f (v i) * r i := by
    have h := congrArg g (hrecover i)
    simpa only [map_smul, smul_eq_mul] using h.symm
  have hfw : f w = A + B := by simp [w, A, B]
  have hgw : g w = A * r a + B * r b.1 := by
    simp only [w, map_add, map_smul, smul_eq_mul, hgr]
    dsimp [A, B]
    ring
  have hfwpos : 0 < f w := by rw [hfw]; positivity
  have hlo : f w * r a < g w := by
    rw [hfw, hgw]
    nlinarith [mul_pos hB (sub_pos.mpr hab)]
  have hhi : g w < f w * r b.1 := by
    rw [hfw, hgw]
    nlinarith [mul_pos hA (sub_pos.mpr hab)]
  have havoid (k : ι) (s : K) : w ≠ s • v k := by
    intro heq
    have hfeq : f w = s * f (v k) := by simp [heq]
    have hgeq : g w = s * g (v k) := by simp [heq]
    have hratio : g w = f w * r k := by rw [hgeq, hfeq, hgr]; ring
    rcases hgap k with hk | hk
    · have h := mul_le_mul_of_nonneg_left hk hfwpos.le
      linarith
    · have h := mul_le_mul_of_nonneg_left hk hfwpos.le
      linarith
  refine ⟨a, b.1, σ, τ, ?_, orientation_cases _, orientation_cases _, havoid⟩
  intro heq
  have h := congrArg r heq
  linarith

omit [LinearOrder K] [IsStrictOrderedRing K] in
theorem exists_nonparallel_pair [Nonempty ι]
    (v : ι → V) (hv : ∀ i, v i ≠ 0)
    (hdim : 2 ≤ Module.finrank K (Submodule.span K (Set.range v))) :
    ∃ p q, v p ∉ Submodule.span K {v q} := by
  classical
  obtain ⟨q⟩ := ‹Nonempty ι›
  by_contra hn
  have hsub : Submodule.span K (Set.range v) ≤ Submodule.span K {v q} := by
    apply Submodule.span_le.mpr
    rintro x ⟨i, rfl⟩
    by_contra h
    exact hn ⟨i, q, h⟩
  have hle := Submodule.finrank_mono hsub
  rw [finrank_span_singleton (hv q)] at hle
  omega

theorem coalescing_hyperplane [Infinite K] [Nonempty ι] [FiniteDimensional K V]
    (f : ι → Module.Dual K V) (hf : ∀ i, f i ≠ 0)
    (hdim : 2 ≤ Module.finrank K (Submodule.span K (Set.range f))) :
    ∃ (a b : ι) (ε : K) (H : Submodule K V), a ≠ b ∧
      f a ∉ Submodule.span K {f b} ∧
      (ε = 1 ∨ ε = -1) ∧
      Module.finrank K H + 1 = Module.finrank K V ∧
      (∀ x ∈ H, f a x = ε * f b x) ∧
      (∀ k, ∃ x ∈ H, f k x ≠ 0) ∧ H = (f a - ε • f b).ker := by
  classical
  obtain ⟨a, b, σ, τ, hab, hσ, hτ, havoid⟩ :=
    exists_signed_sum_avoiding_lines f hf (exists_nonparallel_pair f hf hdim)
  let φ : Module.Dual K V := σ • f a + τ • f b
  have hφ : φ ≠ 0 := by
    intro hz
    apply havoid a 0
    simpa [φ] using hz
  let ε : K := -σ * τ
  have hε : ε = 1 ∨ ε = -1 := by
    rcases hσ with rfl | rfl <;> rcases hτ with rfl | rfl <;> norm_num [ε]
  have hσσ : σ * σ = 1 := by rcases hσ with rfl | rfl <;> norm_num
  have hnonparallel : f a ∉ Submodule.span K {f b} := by
    intro hmem
    obtain ⟨c, hc⟩ := Submodule.mem_span_singleton.mp hmem
    apply havoid b (σ * c + τ)
    rw [← hc]
    simp [smul_smul, add_smul]
  refine ⟨a, b, ε, φ.ker, hab, hnonparallel, hε,
    Module.Dual.finrank_ker_add_one_of_ne_zero hφ, ?_, ?_, ?_⟩
  · intro x hx
    have hzero : σ * f a x + τ * f b x = 0 := by simpa [φ] using hx
    calc
      f a x = (σ * σ) * f a x := by rw [hσσ]; ring
      _ = σ * (σ * f a x + τ * f b x) - σ * τ * f b x := by ring
      _ = ε * f b x := by rw [hzero]; dsimp [ε]; ring
  · intro k
    by_contra hn
    have hker : φ.ker ≤ (f k).ker := by
      intro x hx
      change f k x = 0
      by_contra hzero
      exact hn ⟨x, hx, hzero⟩
    have hmem : f k ∈ Submodule.span K {φ} := by
      have h := mem_span_of_iInf_ker_le_ker (L := fun _ : Unit => φ) (K := f k)
        (by simpa using hker)
      simpa only [Set.range_const] using h
    obtain ⟨c, hc⟩ := Submodule.mem_span_singleton.mp hmem
    have hcne : c ≠ 0 := by
      intro hz
      rw [hz, zero_smul] at hc
      exact hf k hc.symm
    apply havoid k c⁻¹
    change φ = c⁻¹ • f k
    rw [← hc, smul_smul, inv_mul_cancel₀ hcne, one_smul]
  · ext x
    simp only [φ, ε, LinearMap.mem_ker, LinearMap.add_apply,
      LinearMap.sub_apply, LinearMap.smul_apply, smul_eq_mul]
    rcases hσ with rfl | rfl <;> rcases hτ with rfl | rfl <;>
      norm_num <;> constructor <;> intro h <;> linarith

end

end Loneliness.Coalescence
```

### `lean/Conjectures/LonelinessCoordinateSubspace.lean` (3.2 KB)

```lean
import Conjectures.LonelinessCoalescence
import Mathlib.LinearAlgebra.Pi
import Mathlib.Algebra.Module.Submodule.Map

/-! Coordinate coalescence inside an ambient finite coordinate space.
The result applies over both the rationals and the reals, and identifies the
smaller space by an explicit equation with coefficients `1` and `±1`. -/

namespace Loneliness.CoordinateSubspace

variable {K ι : Type*} [Field K] [Fintype ι]

def CoordinateFree (E : Submodule K (ι → K)) : Prop :=
  ∀ i, ∃ x ∈ E, x i ≠ 0

def coordinateForm (E : Submodule K (ι → K)) (i : ι) : Module.Dual K E :=
  (LinearMap.proj i).comp E.subtype

omit [Fintype ι] in
@[simp] theorem coordinateForm_apply (E : Submodule K (ι → K)) (i : ι) (x : E) :
    coordinateForm E i x = (x : ι → K) i := rfl

omit [Fintype ι] in
theorem coordinateForm_ne_zero {E : Submodule K (ι → K)}
    (hfree : CoordinateFree E) (i : ι) : coordinateForm E i ≠ 0 := by
  obtain ⟨x, hx, hxi⟩ := hfree i
  intro hz
  have h := congrArg (fun f : Module.Dual K E => f ⟨x, hx⟩) hz
  exact hxi h

theorem coordinateForm_span_top (E : Submodule K (ι → K)) :
    Submodule.span K (Set.range (coordinateForm E)) = ⊤ := by
  apply top_le_iff.mp
  intro f hf
  apply mem_span_of_iInf_ker_le_ker
  intro x hx
  have hxzero : x = 0 := by
    apply Subtype.ext
    funext i
    have hi := (Submodule.mem_iInf _).mp hx i
    exact hi
  rw [hxzero]
  exact (f.map_zero)

theorem coordinate_coalescence [LinearOrder K] [IsStrictOrderedRing K] [Infinite K]
    [Nonempty ι] (E : Submodule K (ι → K))
    (hfree : CoordinateFree E) (hdim : 2 ≤ Module.finrank K E) :
    ∃ (a b : ι) (ε : K) (F : Submodule K (ι → K)), a ≠ b ∧
      coordinateForm E a ∉ Submodule.span K {coordinateForm E b} ∧
      (ε = 1 ∨ ε = -1) ∧ F ≤ E ∧
      Module.finrank K F + 1 = Module.finrank K E ∧ CoordinateFree F ∧
      F = E ⊓ LinearMap.ker ((LinearMap.proj a : (ι → K) →ₗ[K] K) - ε • LinearMap.proj b) := by
  classical
  have hrank : 2 ≤ Module.finrank K (Submodule.span K (Set.range (coordinateForm E))) := by
    rw [coordinateForm_span_top, finrank_top, Subspace.dual_finrank_eq]
    exact hdim
  obtain ⟨a, b, ε, H, hab, hnonparallel, hε, hHdim, hrel, hHfree, hHeq⟩ :=
    Coalescence.coalescing_hyperplane (coordinateForm E) (coordinateForm_ne_zero hfree) hrank
  let F : Submodule K (ι → K) := H.map E.subtype
  have hFdim : Module.finrank K F = Module.finrank K H :=
    (Submodule.equivMapOfInjective E.subtype E.subtype_injective H).finrank_eq.symm
  refine ⟨a, b, ε, F, hab, hnonparallel, hε, ?_, by omega, ?_, ?_⟩
  · intro x hx
    obtain ⟨y, hy, rfl⟩ := Submodule.mem_map.mp hx
    exact y.property
  · intro i
    obtain ⟨y, hy, hiy⟩ := hHfree i
    exact ⟨y, Submodule.mem_map.mpr ⟨y, hy, rfl⟩, hiy⟩
  · ext x
    constructor
    · intro hx
      obtain ⟨y, hy, rfl⟩ := Submodule.mem_map.mp hx
      refine ⟨y.property, ?_⟩
      change (y : ι → K) a - ε * (y : ι → K) b = 0
      exact sub_eq_zero.mpr (hrel y hy)
    · rintro ⟨hxE, hxrel⟩
      refine Submodule.mem_map.mpr ⟨⟨x, hxE⟩, ?_, rfl⟩
      rw [hHeq]
      exact hxrel

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessCoordinateClasses.lean` (8.2 KB)

```lean
import Conjectures.LonelinessCoordinateSubspace
import Mathlib.SetTheory.Cardinal.Finite
import Mathlib.Data.Quot

/-! Iterated coordinate coalescence. A coordinate-free subspace of dimension
`d` in `K^n` contains a coordinate-free line with at most `n-d+1` distinct
coordinate functions up to sign. The theorem is valid over `ℚ` and `ℝ`. -/

namespace Loneliness.CoordinateSubspace

noncomputable section

variable {K ι : Type*} [Field K] [Fintype ι]

def SameCoordinate (E : Submodule K (ι → K)) (i j : ι) : Prop :=
  (∀ x ∈ E, x i = x j) ∨ (∀ x ∈ E, x i = -x j)

def coordinateSetoid (E : Submodule K (ι → K)) : Setoid ι where
  r := SameCoordinate E
  iseqv := by
    refine ⟨?_, ?_, ?_⟩
    · intro i
      exact Or.inl (fun _ _ => rfl)
    · intro i j h
      rcases h with h | h
      · exact Or.inl (fun x hx => (h x hx).symm)
      · apply Or.inr
        intro x hx
        simpa only [neg_neg] using congrArg Neg.neg (h x hx).symm
    · intro i j k hij hjk
      rcases hij with hij | hij <;> rcases hjk with hjk | hjk
      · exact Or.inl (fun x hx => (hij x hx).trans (hjk x hx))
      · exact Or.inr (fun x hx => (hij x hx).trans (hjk x hx))
      · apply Or.inr
        intro x hx
        simpa only [hjk x hx] using hij x hx
      · apply Or.inl
        intro x hx
        simpa only [hjk x hx, neg_neg] using hij x hx

def classCount (E : Submodule K (ι → K)) : ℕ := Nat.card (Quotient (coordinateSetoid E))

omit [Fintype ι] in
theorem sameCoordinate_mono {E F : Submodule K (ι → K)} (hFE : F ≤ E)
    {i j : ι} (h : SameCoordinate E i j) : SameCoordinate F i j := by
  rcases h with h | h
  · exact Or.inl (fun x hx => h x (hFE hx))
  · exact Or.inr (fun x hx => h x (hFE hx))

def restrictClasses {E F : Submodule K (ι → K)} (hFE : F ≤ E) :
    Quotient (coordinateSetoid E) → Quotient (coordinateSetoid F) :=
  Quotient.map id (fun _ _ h => sameCoordinate_mono hFE h)

omit [Fintype ι] in
theorem restrictClasses_surjective {E F : Submodule K (ι → K)} (hFE : F ≤ E) :
    Function.Surjective (restrictClasses hFE) := by
  intro q
  refine Quotient.inductionOn q ?_
  intro i
  exact ⟨Quotient.mk _ i, rfl⟩

theorem classCount_mono {E F : Submodule K (ι → K)} (hFE : F ≤ E) :
    classCount F ≤ classCount E :=
  Nat.card_le_card_of_surjective _ (restrictClasses_surjective hFE)

theorem classCount_lt_of_merge {E F : Submodule K (ι → K)} (hFE : F ≤ E)
    {i j : ι} (hbefore : ¬SameCoordinate E i j) (hafter : SameCoordinate F i j) :
    classCount F < classCount E := by
  by_contra h
  have hcard : classCount E ≤ classCount F := le_of_not_gt h
  have hinj := (restrictClasses_surjective hFE).bijective_of_nat_card_le hcard
  have heq : restrictClasses hFE (Quotient.mk (coordinateSetoid E) i) =
      restrictClasses hFE (Quotient.mk (coordinateSetoid E) j) :=
    Quotient.sound hafter
  exact hbefore (Quotient.exact (hinj.1 heq))

theorem classCount_le_card (E : Submodule K (ι → K)) : classCount E ≤ Fintype.card ι := by
  have h := Nat.card_le_card_of_surjective (Quotient.mk (coordinateSetoid E))
    Quotient.mk_surjective
  simpa only [classCount, Nat.card_eq_fintype_card] using h

theorem classCount_pos [Nonempty ι] (E : Submodule K (ι → K)) : 0 < classCount E := by
  let : Nonempty (Quotient (coordinateSetoid E)) :=
    ⟨Quotient.mk _ (Classical.choice ‹Nonempty ι›)⟩
  exact Nat.card_pos

omit [Fintype ι] in
theorem sameCoordinate_mem_span {E : Submodule K (ι → K)} {i j : ι}
    (h : SameCoordinate E i j) : coordinateForm E i ∈ Submodule.span K {coordinateForm E j} := by
  rcases h with h | h
  · apply Submodule.mem_span_singleton.mpr
    refine ⟨1, ?_⟩
    ext x
    simpa using (h x x.property).symm
  · apply Submodule.mem_span_singleton.mpr
    refine ⟨-1, ?_⟩
    ext x
    simpa using (h x x.property).symm

theorem coalescence_decreases_classes [LinearOrder K] [IsStrictOrderedRing K]
    [Infinite K] [Nonempty ι] (E : Submodule K (ι → K))
    (hfree : CoordinateFree E) (hdim : 2 ≤ Module.finrank K E) :
    ∃ F : Submodule K (ι → K), F ≤ E ∧
      Module.finrank K F + 1 = Module.finrank K E ∧ CoordinateFree F ∧
      classCount F < classCount E := by
  obtain ⟨a, b, ε, F, hab, hnonparallel, hε, hFE, hdimF, hfreeF, hFeq⟩ :=
    coordinate_coalescence E hfree hdim
  refine ⟨F, hFE, hdimF, hfreeF, classCount_lt_of_merge hFE (i := a) (j := b) ?_ ?_⟩
  · exact fun h => hnonparallel (sameCoordinate_mem_span h)
  · have hrel (x : ι → K) (hx : x ∈ F) : x a = ε * x b := by
      rw [hFeq] at hx
      exact sub_eq_zero.mp hx.2
    rcases hε with rfl | rfl
    · exact Or.inl (by simpa using hrel)
    · exact Or.inr (by simpa using hrel)

theorem coordinateFree_finrank_pos [Nonempty ι] {E : Submodule K (ι → K)}
    (hfree : CoordinateFree E) : 0 < Module.finrank K E := by
  obtain ⟨i⟩ := ‹Nonempty ι›
  obtain ⟨x, hx, hxi⟩ := hfree i
  apply Module.finrank_pos_iff_exists_ne_zero.mpr
  refine ⟨⟨x, hx⟩, ?_⟩
  intro hz
  apply hxi
  exact congrArg (fun y : E => (y : ι → K) i) hz

theorem exists_coordinate_free_line [LinearOrder K] [IsStrictOrderedRing K]
    [Infinite K] [Nonempty ι] (E : Submodule K (ι → K)) (hfree : CoordinateFree E) :
    ∃ F : Submodule K (ι → K), F ≤ E ∧ Module.finrank K F = 1 ∧ CoordinateFree F ∧
      classCount F + Module.finrank K E ≤ classCount E + 1 := by
  have main : ∀ n : ℕ, ∀ E : Submodule K (ι → K), Module.finrank K E = n →
      CoordinateFree E →
      ∃ F : Submodule K (ι → K), F ≤ E ∧ Module.finrank K F = 1 ∧ CoordinateFree F ∧
        classCount F + Module.finrank K E ≤ classCount E + 1 := by
    intro n
    induction n using Nat.strong_induction_on with
    | h n ih =>
      intro E hn hfree
      have hnpos : 0 < n := by rw [← hn]; exact coordinateFree_finrank_pos hfree
      by_cases hn₁ : n = 1
      · exact ⟨E, le_rfl, by omega, hfree, by omega⟩
      · have hn₂ : 2 ≤ Module.finrank K E := by omega
        obtain ⟨F, hFE, hFdim, hFfree, hFcount⟩ := coalescence_decreases_classes E hfree hn₂
        have hlt : Module.finrank K F < n := by omega
        obtain ⟨G, hGF, hGdim, hGfree, hGcount⟩ := ih (Module.finrank K F) hlt F rfl hFfree
        exact ⟨G, hGF.trans hFE, hGdim, hGfree, by omega⟩
  exact main (Module.finrank K E) E rfl hfree

theorem exists_coordinate_free_line_card [LinearOrder K] [IsStrictOrderedRing K]
    [Infinite K] [Nonempty ι] (E : Submodule K (ι → K)) (hfree : CoordinateFree E) :
    ∃ F : Submodule K (ι → K), F ≤ E ∧ Module.finrank K F = 1 ∧ CoordinateFree F ∧
      classCount F ≤ Fintype.card ι - Module.finrank K E + 1 := by
  obtain ⟨F, hFE, hFdim, hFfree, hcount⟩ := exists_coordinate_free_line E hfree
  have hEcount := classCount_le_card E
  have hFpos := classCount_pos F
  exact ⟨F, hFE, hFdim, hFfree, by omega⟩

theorem absolute_values_card_le_classCount [LinearOrder K] [IsStrictOrderedRing K]
    {E : Submodule K (ι → K)} {v : ι → K} (hv : v ∈ E) :
    Nat.card (Set.range (fun i => |v i|)) ≤ classCount E := by
  let f : ι → Set.range (fun i => |v i|) := fun i => ⟨|v i|, ⟨i, rfl⟩⟩
  have hf (i j : ι) (h : SameCoordinate E i j) : f i = f j := by
    apply Subtype.ext
    rcases h with h | h
    · exact congrArg abs (h v hv)
    · simpa only [abs_neg] using congrArg abs (h v hv)
  let qf : Quotient (coordinateSetoid E) → Set.range (fun i => |v i|) := Quotient.lift f hf
  have hsurj : Function.Surjective qf := by
    rintro ⟨a, i, rfl⟩
    exact ⟨Quotient.mk _ i, rfl⟩
  exact Nat.card_le_card_of_surjective qf hsurj

theorem exists_vector_few_absolute_values [LinearOrder K] [IsStrictOrderedRing K]
    [Infinite K] [Nonempty ι] (E : Submodule K (ι → K)) (hfree : CoordinateFree E) :
    ∃ v ∈ E, (∀ i, v i ≠ 0) ∧
      Nat.card (Set.range (fun i => |v i|)) ≤ Fintype.card ι - Module.finrank K E + 1 := by
  obtain ⟨F, hFE, hFdim, hFfree, hcount⟩ := exists_coordinate_free_line_card E hfree
  obtain ⟨v, hv⟩ := Module.Dual.exists_forall_ne_zero_of_forall_exists (coordinateForm F)
    (fun i => by
      obtain ⟨x, hx, hxi⟩ := hFfree i
      exact ⟨⟨x, hx⟩, hxi⟩)
  exact ⟨v, hFE v.property, hv, (absolute_values_card_le_classCount v.property).trans hcount⟩

end

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessRationalSubspace.lean` (6.3 KB)

```lean
import Conjectures.LonelinessIntegerDirection
import Mathlib.LinearAlgebra.LinearIndependent.BaseChange
import Mathlib.LinearAlgebra.Dimension.Free
import Mathlib.Algebra.Algebra.Rat

/-! Rational coordinate subspaces and their real spans. Extending scalars
preserves dimension and coordinate-freeness, so the integer direction from
coordinate coalescence has the expected bound in the real ambient space. -/

namespace Loneliness.CoordinateSubspace

noncomputable section

open scoped BigOperators

variable {ι : Type*} [Fintype ι]

def rationalVector : (ι → ℚ) →ₗ[ℚ] (ι → ℝ) where
  toFun x i := (x i : ℝ)
  map_add' x y := by ext i; simp
  map_smul' a x := by ext i; simp [Algebra.smul_def]

omit [Fintype ι] in
@[simp] theorem rationalVector_apply (v : ι → ℚ) (i : ι) :
    rationalVector v i = (v i : ℝ) := rfl

def realSpan (E : Submodule ℚ (ι → ℚ)) : Submodule ℝ (ι → ℝ) :=
  Submodule.span ℝ (rationalVector '' (E : Set (ι → ℚ)))

omit [Fintype ι] in
theorem rationalVector_mem_realSpan {E : Submodule ℚ (ι → ℚ)} {v : ι → ℚ}
    (hv : v ∈ E) : rationalVector v ∈ realSpan E :=
  Submodule.subset_span ⟨v, hv, rfl⟩

omit [Fintype ι] in
theorem realSpan_eq_span_basis {κ : Type*} [Fintype κ]
    (E : Submodule ℚ (ι → ℚ)) (b : Module.Basis κ ℚ E) :
    realSpan E = Submodule.span ℝ (Set.range (fun i : κ => rationalVector (b i : ι → ℚ))) := by
  classical
  apply le_antisymm
  · apply Submodule.span_le.mpr
    rintro _ ⟨v, hv, rfl⟩
    let u : E := ⟨v, hv⟩
    have hrepr : rationalVector v =
        ∑ i, (b.repr u i : ℝ) • rationalVector (b i : ι → ℚ) := by
      ext j
      have h := congrArg (fun x : E => (x : ι → ℚ) j) (b.sum_repr u)
      simp only [Submodule.coe_sum, Submodule.coe_smul, Finset.sum_apply,
        Pi.smul_apply, smul_eq_mul] at h
      simp only [rationalVector_apply, Finset.sum_apply, Pi.smul_apply, smul_eq_mul]
      exact_mod_cast h.symm
    rw [hrepr]
    apply Submodule.sum_mem
    intro i hi
    exact Submodule.smul_mem _ _ (Submodule.subset_span ⟨i, rfl⟩)
  · apply Submodule.span_le.mpr
    rintro _ ⟨i, rfl⟩
    exact rationalVector_mem_realSpan (b i).property

theorem finrank_realSpan (E : Submodule ℚ (ι → ℚ)) :
    Module.finrank ℝ (realSpan E) = Module.finrank ℚ E := by
  classical
  let b := Module.finBasis ℚ E
  have hQ : LinearIndependent ℚ (fun i => (b i : ι → ℚ)) :=
    b.linearIndependent.map' E.subtype (LinearMap.ker_eq_bot.mpr E.subtype_injective)
  have hR : LinearIndependent ℝ (fun i => rationalVector (b i : ι → ℚ)) := by
    have h := (linearIndependent_algebraMap_comp_iff (R := ℚ) (S := ℝ)).mpr hQ
    convert h using 1
    funext i j
    simp [rationalVector_apply]
  rw [realSpan_eq_span_basis E b, finrank_span_eq_card hR]
  exact Fintype.card_fin _

omit [Fintype ι] in
theorem coordinateFree_realSpan {E : Submodule ℚ (ι → ℚ)}
    (hfree : CoordinateFree E) : CoordinateFree (realSpan E) := by
  intro i
  obtain ⟨x, hx, hxi⟩ := hfree i
  refine ⟨rationalVector x, rationalVector_mem_realSpan hx, ?_⟩
  simpa only [rationalVector_apply, ne_eq, Rat.cast_eq_zero] using hxi

omit [Fintype ι] in
theorem coordinateFree_of_realSpan {E : Submodule ℚ (ι → ℚ)}
    (hfree : CoordinateFree (realSpan E)) : CoordinateFree E := by
  intro i
  by_contra hn
  have hzero : ∀ x ∈ E, x i = 0 := by
    intro x hx
    by_contra hxi
    exact hn ⟨x, hx, hxi⟩
  have hker : realSpan E ≤ (LinearMap.proj i : (ι → ℝ) →ₗ[ℝ] ℝ).ker := by
    apply Submodule.span_le.mpr
    rintro _ ⟨x, hx, rfl⟩
    change (x i : ℝ) = 0
    rw [hzero x hx, Rat.cast_zero]
  obtain ⟨x, hx, hxi⟩ := hfree i
  exact hxi (hker hx)

omit [Fintype ι] in
theorem coordinateFree_realSpan_iff (E : Submodule ℚ (ι → ℚ)) :
    CoordinateFree (realSpan E) ↔ CoordinateFree E :=
  ⟨coordinateFree_of_realSpan, coordinateFree_realSpan⟩

omit [Fintype ι] in
theorem realSpan_mono {E F : Submodule ℚ (ι → ℚ)} (hEF : E ≤ F) :
    realSpan E ≤ realSpan F := by
  apply Submodule.span_le.mpr
  rintro _ ⟨x, hx, rfl⟩
  exact rationalVector_mem_realSpan (hEF hx)

omit [Fintype ι] in
theorem realSpan_sup (E F : Submodule ℚ (ι → ℚ)) :
    realSpan (E ⊔ F) = realSpan E ⊔ realSpan F := by
  apply le_antisymm
  · apply Submodule.span_le.mpr
    rintro _ ⟨v, hv, rfl⟩
    obtain ⟨x, hx, y, hy, rfl⟩ := Submodule.mem_sup.mp hv
    rw [map_add]
    exact Submodule.add_mem _
      ((le_sup_left : realSpan E ≤ realSpan E ⊔ realSpan F) (rationalVector_mem_realSpan hx))
      ((le_sup_right : realSpan F ≤ realSpan E ⊔ realSpan F) (rationalVector_mem_realSpan hy))
  · exact sup_le (realSpan_mono le_sup_left) (realSpan_mono le_sup_right)

omit [Fintype ι] in
theorem realSpan_span (s : Set (ι → ℚ)) :
    realSpan (Submodule.span ℚ s) = Submodule.span ℝ (rationalVector '' s) := by
  apply le_antisymm
  · apply Submodule.span_le.mpr
    rintro _ ⟨x, hx, rfl⟩
    have hsub : Submodule.span ℚ s ≤
        ((Submodule.span ℝ (rationalVector '' s)).restrictScalars ℚ).comap rationalVector := by
      apply Submodule.span_le.mpr
      intro v hv
      exact Submodule.subset_span ⟨v, hv, rfl⟩
    exact hsub hx
  · apply Submodule.span_le.mpr
    rintro _ ⟨x, hx, rfl⟩
    exact rationalVector_mem_realSpan (Submodule.subset_span hx)

omit [Fintype ι] in
theorem realSpan_span_integer {κ : Type*} (w : κ → ι → ℤ) :
    realSpan (Submodule.span ℚ (Set.range (fun k i => (w k i : ℚ)))) =
      Submodule.span ℝ (Set.range (fun k i => (w k i : ℝ))) := by
  rw [realSpan_span, ← Set.range_comp]
  congr 2

theorem exists_integer_direction_real [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ)) (hfree : CoordinateFree (realSpan E)) :
    ∃ w : ι → ℤ, (fun i => (w i : ℝ)) ∈ realSpan E ∧ (∀ i, w i ≠ 0) ∧
      Nat.card (Set.range (fun i => (w i).natAbs)) ≤
        Fintype.card ι - Module.finrank ℝ (realSpan E) + 1 := by
  obtain ⟨w, hw, hwzero, hwcard⟩ := exists_integer_direction E (coordinateFree_of_realSpan hfree)
  refine ⟨w, ?_, hwzero, ?_⟩
  · have heq : rationalVector (fun i => (w i : ℚ)) = fun i => (w i : ℝ) := by
      ext i
      simp only [rationalVector_apply, Rat.cast_intCast]
    rw [← heq]
    exact rationalVector_mem_realSpan hw
  · rwa [finrank_realSpan]

end

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessCoalescenceValue.lean` (4.4 KB)

```lean
import Conjectures.LonelinessRationalSubspace
import Conjectures.LonelinessSubspaceDensity

/-! The value consequence of coordinate coalescence. The input lower bound
for lists of at most `m` distinct positive integer speeds stays explicit. -/

namespace Loneliness.CoordinateSubspace

noncomputable section

open SubspaceDensity

variable {ι : Type*} [Fintype ι]

def integerSpeeds (w : ι → ℤ) : List ℕ := by
  classical
  exact (Finset.univ.image (fun i => (w i).natAbs)).toList

theorem mem_integerSpeeds (w : ι → ℤ) (a : ℕ) :
    a ∈ integerSpeeds w ↔ ∃ i, (w i).natAbs = a := by
  classical
  simp [integerSpeeds]

theorem integerSpeeds_nodup (w : ι → ℤ) : (integerSpeeds w).Nodup := by
  classical
  exact Finset.nodup_toList _

theorem integerSpeeds_length (w : ι → ℤ) :
    (integerSpeeds w).length = Nat.card (Set.range (fun i => (w i).natAbs)) := by
  classical
  simp only [integerSpeeds, Finset.length_toList]
  exact (Nat.subtype_card _ (by simp)).symm

theorem integerSpeeds_nonempty [Nonempty ι] (w : ι → ℤ) : integerSpeeds w ≠ [] := by
  obtain ⟨i⟩ := ‹Nonempty ι›
  intro h
  have hi := (mem_integerSpeeds w ((w i).natAbs)).mpr ⟨i, rfl⟩
  rw [h] at hi
  exact List.not_mem_nil hi

theorem integerSpeeds_positive (w : ι → ℤ) (hw : ∀ i, w i ≠ 0) :
    ∀ a ∈ integerSpeeds w, 0 < a := by
  intro a ha
  obtain ⟨i, rfl⟩ := (mem_integerSpeeds w a).mp ha
  exact Int.natAbs_pos.mpr (hw i)

theorem distance_natAbs_mul (w : ℤ) (t : ℝ) :
    distance ((w.natAbs : ℝ) * t) = distance ((w : ℝ) * t) := by
  have habs : (w.natAbs : ℝ) = |(w : ℝ)| := by
    simp only [Nat.cast_natAbs, Int.cast_abs]
  rw [habs]
  rcases le_total 0 (w : ℝ) with h | h
  · rw [abs_of_nonneg h]
  · rw [abs_of_nonpos h, neg_mul, CriticalFamilies.distance_neg]

theorem pointClearance_integerSpeeds [Nonempty ι] (w : ι → ℤ) (t : ℝ) :
    pointClearance (t • (fun i => (w i : ℝ))) = clearance (integerSpeeds w) t := by
  apply le_antisymm
  · apply le_clearance (point_le_half _)
    intro a ha
    obtain ⟨i, rfl⟩ := (mem_integerSpeeds w a).mp ha
    rw [distance_natAbs_mul]
    simpa only [Pi.smul_apply, smul_eq_mul, mul_comm] using
      point_le_distance (t • (fun i => (w i : ℝ))) i
  · apply le_point
    intro i
    have hmem := (mem_integerSpeeds w ((w i).natAbs)).mpr ⟨i, rfl⟩
    have h := clearance_le_of_mem hmem t
    rw [distance_natAbs_mul] at h
    simpa only [Pi.smul_apply, smul_eq_mul, mul_comm] using h

theorem spaceValue_integer_line [Nonempty ι] (w : ι → ℤ) :
    spaceValue (Submodule.span ℝ {fun i => (w i : ℝ)}) = value (integerSpeeds w) := by
  apply le_antisymm
  · apply spaceValue_le
    intro x hx
    obtain ⟨t, rfl⟩ := Submodule.mem_span_singleton.mp hx
    rw [pointClearance_integerSpeeds]
    exact CriticalFamilies.le_value_any _ t
  · apply value_le
    intro t ht
    rw [← pointClearance_integerSpeeds]
    apply point_le_spaceValue
    exact Submodule.smul_mem _ t (Submodule.mem_span_singleton_self _)

theorem spaceValue_lower_of_runner_bound [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ)) (hfree : CoordinateFree (realSpan E))
    (m : ℕ) (r : ℝ)
    (hrunners : ∀ ds : List ℕ, ds ≠ [] → ds.Nodup →
      ds.length ≤ m → (∀ a ∈ ds, 0 < a) → r ≤ value ds)
    (hcard : Fintype.card ι - Module.finrank ℝ (realSpan E) + 1 ≤ m) :
    r ≤ spaceValue (realSpan E) := by
  obtain ⟨w, hw, hwzero, hwcard⟩ := exists_integer_direction_real E hfree
  have hbound := hrunners (integerSpeeds w) (integerSpeeds_nonempty w)
    (integerSpeeds_nodup w)
    (by rw [integerSpeeds_length]; exact hwcard.trans hcard)
    (integerSpeeds_positive w hwzero)
  rw [← spaceValue_integer_line] at hbound
  apply hbound.trans
  apply spaceValue_mono
  exact Submodule.span_le.mpr (Set.singleton_subset_iff.mpr hw)

def LonelyRunnerBound (m : ℕ) : Prop :=
  ∀ ds : List ℕ, ds ≠ [] → ds.Nodup →
    ds.length ≤ m → (∀ a ∈ ds, 0 < a) → (1 : ℝ) / (m + 1) ≤ value ds

theorem coalescence_value_lower [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ)) (hfree : CoordinateFree (realSpan E))
    (hLRC : LonelyRunnerBound (Fintype.card ι - Module.finrank ℝ (realSpan E) + 1)) :
    (1 : ℝ) / ((Fintype.card ι - Module.finrank ℝ (realSpan E) + 1 : ℕ) + 1) ≤
      spaceValue (realSpan E) :=
  spaceValue_lower_of_runner_bound E hfree _ _ hLRC le_rfl

end

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessCriticalBase.lean` (7.0 KB)

```lean
import Conjectures.LonelinessFiveFamily
import Mathlib.Data.Int.GCD
import Mathlib.Data.List.Perm.Subperm

/-! Periodicity, permutation invariance, and modular witnesses used to classify
five-speed lists containing a dilation of a critical four-speed list. -/

namespace Loneliness.CriticalFamilies

theorem distance_neg (x : ℝ) : distance (-x) = distance x := by
  simpa using distance_int_sub 0 x

theorem distance_add_int (x : ℝ) (n : ℤ) : distance (x + n) = distance x := by
  calc
    distance (x + n) = distance ((n : ℝ) - (-x)) := by congr 1; ring
    _ = distance (-x) := distance_int_sub n (-x)
    _ = distance x := distance_neg x

theorem clearance_add_int (ds : List ℕ) (t : ℝ) (n : ℤ) :
    clearance ds (t + n) = clearance ds t := by
  induction ds with
  | nil => rfl
  | cons d ds ih =>
    simp only [clearance, ih]
    congr 1
    have heq : (d : ℝ) * (t + n) = (d : ℝ) * t + ((d : ℤ) * n : ℤ) := by
      push_cast
      ring
    rw [heq, distance_add_int]

theorem le_value_any (ds : List ℕ) (t : ℝ) : clearance ds t ≤ value ds := by
  have ht₀ := Int.floor_le t
  have ht₁ := Int.lt_floor_add_one t
  have ht : t - (⌊t⌋ : ℝ) ∈ Set.Icc (0 : ℝ) 1 := by
    constructor <;> linarith
  have heq := clearance_add_int ds (t - (⌊t⌋ : ℝ)) ⌊t⌋
  have ht' : t - (⌊t⌋ : ℝ) + (⌊t⌋ : ℝ) = t := by ring
  rw [ht'] at heq
  rw [heq]
  exact le_value ht

theorem clearance_eq_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) (t : ℝ) : clearance ds t = clearance es t := by
  apply le_antisymm
  · exact le_clearance (clearance_le_half ds t)
      (fun d hd => clearance_le_of_mem ((hmem d).mpr hd) t)
  · exact le_clearance (clearance_le_half es t)
      (fun d hd => clearance_le_of_mem ((hmem d).mp hd) t)

theorem value_eq_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) : value ds = value es := by
  unfold value
  congr 2
  funext t
  exact clearance_eq_of_mem hmem t

theorem value_perm {ds es : List ℕ} (h : ds.Perm es) : value ds = value es :=
  value_eq_of_mem (fun _ => h.mem_iff)

theorem fifth_distance (m : ℕ) (hm : m % 5 ≠ 0) (j : ℤ) :
    (1 / 5 : ℝ) ≤ distance ((m : ℝ) * ((j : ℝ) + 1 / 5)) := by
  have hmodlt : m % 5 < 5 := Nat.mod_lt m (by decide)
  have hmodlo : 1 ≤ m % 5 := by omega
  have hdecomp : (m : ℝ) = (m % 5 : ℕ) + 5 * (m / 5 : ℕ) := by
    exact_mod_cast (Nat.mod_add_div m 5).symm
  have hmodlo' : (1 : ℝ) ≤ (m % 5 : ℕ) := by exact_mod_cast hmodlo
  have hmodhi' : ((m % 5 : ℕ) : ℝ) ≤ 4 := by exact_mod_cast (show m % 5 ≤ 4 by omega)
  have hcell : (m : ℝ) * ((j : ℝ) + 1 / 5) -
      (((m : ℤ) * j + (m / 5 : ℕ) : ℤ) : ℝ) = (m % 5 : ℕ) / 5 := by
    norm_num only [Int.cast_add, Int.cast_mul, Int.cast_natCast]
    nlinarith
  apply distance_lower_of_cell (k := (m : ℤ) * j + (m / 5 : ℕ))
  · rw [hcell]; linarith
  · rw [hcell]; linarith

theorem fifth_of_all_nonzero_residues (ds : List ℕ)
    (hres : ∀ m ∈ ds, m % 5 ≠ 0) : (1 / 5 : ℝ) ≤ value ds := by
  apply le_trans (b := clearance ds (1 / 5))
  · apply le_clearance (by norm_num)
    intro m hm
    simpa using fifth_distance m (hres m hm) 0
  · exact le_value (by norm_num)

theorem modular_witness (a d : ℕ) (hd : 2 ≤ d) (hcop : Nat.Coprime a d) :
    ∃ (t : ℝ) (j : ℤ), (d : ℝ) * t = (j : ℝ) + 1 / 5 ∧
      (1 / 5 : ℝ) ≤ distance ((a : ℝ) * t) := by
  let δ : ℤ := ((d : ℤ) - (a : ℤ) + 4) / 5
  let n : ℤ := (a : ℤ) + 5 * δ
  let j : ℤ := δ * Nat.gcdA a d
  let k : ℤ := -δ * Nat.gcdB a d
  have hd' : (2 : ℤ) ≤ d := by exact_mod_cast hd
  have hnlo : (d : ℤ) ≤ n := by dsimp [n, δ]; omega
  have hnhi : n ≤ 4 * (d : ℤ) := by dsimp [n, δ]; omega
  have hbezout : (1 : ℤ) = (a : ℤ) * Nat.gcdA a d + (d : ℤ) * Nat.gcdB a d := by
    simpa [hcop.gcd_eq_one] using Nat.gcd_eq_gcd_ab a d
  have hmul : (a : ℤ) * j = δ + (d : ℤ) * k := by
    dsimp [j, k]
    nlinarith [congrArg (fun z : ℤ => δ * z) hbezout]
  have hmul' : (a : ℝ) * (j : ℝ) = (δ : ℝ) + (d : ℝ) * (k : ℝ) := by
    exact_mod_cast hmul
  have hn' : (n : ℝ) = (a : ℝ) + 5 * (δ : ℝ) := by dsimp [n]; push_cast; rfl
  have hnlo' : (d : ℝ) ≤ n := by exact_mod_cast hnlo
  have hnhi' : (n : ℝ) ≤ 4 * (d : ℝ) := by exact_mod_cast hnhi
  have hdpos : (0 : ℝ) < d := by exact_mod_cast (show 0 < d by omega)
  let t : ℝ := (5 * (j : ℝ) + 1) / (5 * (d : ℝ))
  have hdt : (d : ℝ) * t = (j : ℝ) + 1 / 5 := by
    dsimp [t]
    field_simp
  have hat : (a : ℝ) * t - (k : ℝ) = (n : ℝ) / (5 * (d : ℝ)) := by
    dsimp [t]
    apply (eq_div_iff (by positivity : (5 * (d : ℝ)) ≠ 0)).mpr
    field_simp
    nlinarith
  refine ⟨t, j, hdt, ?_⟩
  apply distance_lower_of_cell (k := k)
  · rw [hat]
    apply (le_div_iff₀ (by positivity)).mpr
    nlinarith
  · rw [hat]
    apply (div_le_iff₀ (by positivity)).mpr
    nlinarith

theorem fifth_of_dilation (base : List ℕ)
    (hbase : ∀ m ∈ base, m % 5 ≠ 0)
    (a d : ℕ) (hd : 2 ≤ d) (hcop : Nat.Coprime a d) :
    (1 / 5 : ℝ) ≤ value ((base.map (fun m => d * m)) ++ [a]) := by
  obtain ⟨t, j, hdt, hat⟩ := modular_witness a d hd hcop
  apply le_trans (b := clearance ((base.map (fun m => d * m)) ++ [a]) t)
  · apply le_clearance (by norm_num)
    intro m hm
    rcases List.mem_append.mp hm with hm | hm
    · obtain ⟨b, hb, rfl⟩ := List.mem_map.mp hm
      have heq : ((d * b : ℕ) : ℝ) * t = (b : ℝ) * ((j : ℝ) + 1 / 5) := by
        push_cast
        rw [mul_comm (d : ℝ), mul_assoc, hdt]
      rw [heq]
      exact fifth_distance b (hbase b hb) j
    · have hma : m = a := List.mem_singleton.mp hm
      subst m
      exact hat
  · exact le_value_any _ t

theorem subset_four_completion {base ds : List ℕ}
    (hbase : base.Nodup) (hlen : base.length = 4)
    (hds : ds.length = 5) (hsub : base ⊆ ds) :
    ∃ a : ℕ, ds.Perm (base ++ [a]) := by
  obtain ⟨xs, hperm, hlist⟩ := List.subperm_iff.mp (hbase.subperm hsub)
  obtain ⟨rest, hr⟩ := hlist.exists_perm_append
  have hp := hperm.symm.trans hr
  have hrl : rest.length = 1 := by
    have hl := hp.length_eq
    simp only [List.length_append] at hl
    omega
  obtain ⟨a, rfl⟩ := List.length_eq_one_iff.mp hrl
  exact ⟨a, hp⟩

theorem dvd_gcd_fold {g : ℕ} (ds : List ℕ) (hdiv : ∀ m ∈ ds, g ∣ m) :
    g ∣ ds.foldr Nat.gcd 0 := by
  induction ds with
  | nil => simp
  | cons m ds ih =>
    apply Nat.dvd_gcd (hdiv m (by simp))
    exact ih (fun n hn => hdiv n (by simp [hn]))

theorem primitive_coprime {ds base : List ℕ} {a d : ℕ}
    (hperm : ds.Perm ((base.map (fun m => d * m)) ++ [a]))
    (hprim : ds.foldr Nat.gcd 0 = 1) : Nat.Coprime a d := by
  apply Nat.coprime_iff_gcd_eq_one.mpr
  apply Nat.dvd_one.mp
  rw [← hprim]
  apply dvd_gcd_fold
  intro m hm
  have hm' := hperm.mem_iff.mp hm
  rcases List.mem_append.mp hm' with hm' | hm'
  · obtain ⟨b, hb, rfl⟩ := List.mem_map.mp hm'
    exact dvd_mul_of_dvd_left (Nat.gcd_dvd_right a d) b
  · have hma : m = a := List.mem_singleton.mp hm'
    subst m
    exact Nat.gcd_dvd_left a d

end Loneliness.CriticalFamilies
```

### `lean/Conjectures/LonelinessCriticalSecond.lean` (4.4 KB)

```lean
import Conjectures.LonelinessFiveFamily

/-! Exact values for the second critical four-speed family with a fifth speed
divisible by five. The uniform proof uses seven intervals on a half-period. -/

namespace Loneliness

theorem second_family_upper_half (s : ℕ) (hs : 2 ≤ s) (r : ℝ)
    (hr : (5 * (s : ℝ) + 1) * r = s)
    (hlo : 2 / 11 ≤ r) (_hhi : r ≤ 1 / 5)
    {t : ℝ} (ht₀ : 0 ≤ t) (ht₁ : t ≤ 1 / 2) :
    clearance [1, 3, 4, 7, 5 * s] t ≤ r := by
  have hs' : (2 : ℝ) ≤ s := by exact_mod_cast hs
  have hsn : 0 ≤ 5 * (s : ℝ) := by positivity
  have hrn : 0 ≤ r := by linarith
  by_cases h₁ : t ≤ r
  · apply clearance_le_if_near (d := 1) (by simp) (k := 0) <;> norm_num <;> linarith
  by_cases h₂ : t ≤ (1 - r) / 4
  · have htl := mul_le_mul_of_nonneg_left (le_of_not_ge h₁) hsn
    have htu := mul_le_mul_of_nonneg_left h₂ hsn
    apply clearance_le_if_near (d := 5 * s) (by simp) (k := (s : ℤ))
    · push_cast; nlinarith
    · push_cast; nlinarith
  by_cases h₃ : t ≤ (1 + r) / 4
  · apply clearance_le_if_near (d := 4) (by simp) (k := 1) <;>
      norm_num <;> linarith
  by_cases h₄ : t ≤ (1 + r) / 3
  · apply clearance_le_if_near (d := 3) (by simp) (k := 1) <;>
      norm_num <;> linarith
  by_cases h₅ : t ≤ (3 - r) / 7
  · have htl := mul_le_mul_of_nonneg_left (le_of_not_ge h₄) hsn
    have htu := mul_le_mul_of_nonneg_left h₅ hsn
    apply clearance_le_if_near (d := 5 * s) (by simp) (k := 2 * (s : ℤ))
    · push_cast; nlinarith
    · push_cast; nlinarith
  by_cases h₆ : t ≤ (3 + r) / 7
  · apply clearance_le_if_near (d := 7) (by simp) (k := 3) <;>
      norm_num <;> linarith
  · apply clearance_le_if_near (d := 4) (by simp) (k := 2) <;>
      norm_num <;> linarith

theorem second_family_value (s : ℕ) (hs : 2 ≤ s) :
    value [1, 3, 4, 7, 5 * s] = (s : ℝ) / (5 * (s : ℝ) + 1) := by
  let r : ℝ := (s : ℝ) / (5 * (s : ℝ) + 1)
  have hs' : (2 : ℝ) ≤ s := by exact_mod_cast hs
  have hd : 0 < 5 * (s : ℝ) + 1 := by positivity
  have hr : (5 * (s : ℝ) + 1) * r = s := by dsimp [r]; field_simp
  have hlo : 2 / 11 ≤ r := by dsimp [r]; apply (le_div_iff₀ hd).mpr; linarith
  have hhi : r ≤ 1 / 5 := by dsimp [r]; apply (div_le_iff₀ hd).mpr; linarith
  have hrn : 0 ≤ r := by linarith
  have ht : r ∈ Set.Icc (0 : ℝ) 1 := ⟨hrn, by linarith⟩
  have hlower : r ≤ clearance [1, 3, 4, 7, 5 * s] r := by
    apply le_clearance (by linarith)
    intro d hdmem
    simp only [List.mem_cons, List.not_mem_nil, or_false] at hdmem
    rcases hdmem with rfl | rfl | rfl | rfl | rfl
    · apply distance_lower_of_cell (k := 0)
      · norm_num
      · norm_num; linarith
    · apply distance_lower_of_cell (k := 0) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := 0) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := 1) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := (s : ℤ) - 1) <;> push_cast <;> nlinarith
  apply le_antisymm
  · apply value_le
    intro t ht
    by_cases hth : t ≤ 1 / 2
    · exact second_family_upper_half s hs r hr hlo hhi ht.1 hth
    · rw [← clearance_reflection _ t]
      apply second_family_upper_half s hs r hr hlo hhi <;> linarith [ht.2]
  · exact hlower.trans (le_value ht)

def second_family_one_cover : List Segment := [
  ⟨-2 / 11, 2 / 11, 1, 0⟩,
  ⟨9 / 55, 13 / 55, 5, 1⟩,
  ⟨9 / 44, 13 / 44, 4, 1⟩,
  ⟨3 / 11, 13 / 33, 3, 1⟩,
  ⟨4 / 11, 24 / 55, 5, 2⟩,
  ⟨31 / 77, 5 / 11, 7, 3⟩,
  ⟨5 / 11, 6 / 11, 4, 2⟩,
  ⟨6 / 11, 46 / 77, 7, 4⟩,
  ⟨31 / 55, 7 / 11, 5, 3⟩,
  ⟨20 / 33, 8 / 11, 3, 2⟩,
  ⟨31 / 44, 35 / 44, 4, 3⟩,
  ⟨42 / 55, 46 / 55, 5, 4⟩,
  ⟨9 / 11, 13 / 11, 1, 1⟩]

theorem second_family_one_value : value [1, 3, 4, 7, 5] = (2 / 11 : ℝ) := by
  have h := certified_value (ds := [1, 3, 4, 7, 5]) (r := 2 / 11)
    (cs := second_family_one_cover) (t := 5 / 11) (ks := [0, 1, 1, 3, 2])
    (by norm_num [second_family_one_cover, Segment.Valid])
    (by norm_num [second_family_one_cover, coversFrom])
    (by norm_num [LowerCertificate]) (by norm_num) (by norm_num)
  norm_num at h
  exact h

theorem second_family_spectrum (s : ℕ) (hs : 1 ≤ s) :
    ∃ k : ℕ, 1 ≤ k ∧ value [1, 3, 4, 7, 5 * s] =
      (k : ℝ) / (5 * (k : ℝ) + 1) := by
  by_cases hs₁ : s = 1
  · subst s
    refine ⟨2, by omega, ?_⟩
    norm_num [second_family_one_value]
  · exact ⟨s, hs, second_family_value s (by omega)⟩

end Loneliness
```

### `lean/Conjectures/LonelinessCriticalFamilies.lean` (3.6 KB)

```lean
import Conjectures.LonelinessCriticalBase
import Conjectures.LonelinessCriticalSecond
import Mathlib.Data.List.Nodup

/-! Classification of both critical families of primitive five-speed lists.
Every such list either has loneliness at least one fifth, or has exactly
`s/(5*s+1)` for a positive integer `s`. No external classification result is
assumed. -/

namespace Loneliness.CriticalFamilies

def SpectrumForm (ds : List ℕ) : Prop :=
  ∃ s : ℕ, 1 ≤ s ∧ value ds = (s : ℝ) / (5 * (s : ℝ) + 1)

def ContainsCriticalQuadruple (ds : List ℕ) : Prop :=
  ∃ d : ℕ, 0 < d ∧
    (([1, 2, 3, 4].map (fun m => d * m)) ⊆ ds ∨
      ([1, 3, 4, 7].map (fun m => d * m)) ⊆ ds)

theorem append_classification (base : List ℕ)
    (hbase : ∀ m ∈ base, m % 5 ≠ 0)
    (hspec : ∀ s : ℕ, 1 ≤ s → SpectrumForm (base ++ [5 * s]))
    (a d : ℕ) (ha : 0 < a) (hd : 0 < d) (hcop : Nat.Coprime a d) :
    (1 / 5 : ℝ) ≤ value ((base.map (fun m => d * m)) ++ [a]) ∨
      SpectrumForm ((base.map (fun m => d * m)) ++ [a]) := by
  by_cases hd₁ : d = 1
  · subst d
    have hmap : base.map (fun m => 1 * m) = base := by simp
    rw [hmap]
    by_cases hres : a % 5 = 0
    · have haseq : a = 5 * (a / 5) := by omega
      have has : 1 ≤ a / 5 := by omega
      rw [haseq]
      exact Or.inr (hspec (a / 5) has)
    · apply Or.inl
      apply fifth_of_all_nonzero_residues
      intro m hm
      rcases List.mem_append.mp hm with hm | hm
      · exact hbase m hm
      · have hma : m = a := List.mem_singleton.mp hm
        simpa [hma] using hres
  · exact Or.inl (fifth_of_dilation base hbase a d (by omega) hcop)

theorem classification_of_base {base ds : List ℕ}
    (hbase : base.Nodup) (hbase_len : base.length = 4)
    (hres : ∀ m ∈ base, m % 5 ≠ 0)
    (hspec : ∀ s : ℕ, 1 ≤ s → SpectrumForm (base ++ [5 * s]))
    (hlen : ds.length = 5) (hpos : ∀ m ∈ ds, 0 < m)
    (hprim : ds.foldr Nat.gcd 0 = 1)
    (d : ℕ) (hd : 0 < d) (hsub : (base.map (fun m => d * m)) ⊆ ds) :
    (1 / 5 : ℝ) ≤ value ds ∨ SpectrumForm ds := by
  have hscaled : (base.map (fun m => d * m)).Nodup :=
    List.Nodup.map (mul_right_injective₀ (ne_of_gt hd)) hbase
  obtain ⟨a, hperm⟩ := subset_four_completion hscaled (by simpa using hbase_len) hlen hsub
  have ha : 0 < a := hpos a (hperm.mem_iff.mpr (by simp))
  have hcop : Nat.Coprime a d := primitive_coprime hperm hprim
  have hv := value_perm hperm
  simp only [SpectrumForm, hv]
  exact append_classification base hres hspec a d ha hd hcop

theorem critical_family_classification {ds : List ℕ}
    (hlen : ds.length = 5) (hpos : ∀ m ∈ ds, 0 < m)
    (hprim : ds.foldr Nat.gcd 0 = 1) (hcrit : ContainsCriticalQuadruple ds) :
    (1 / 5 : ℝ) ≤ value ds ∨ SpectrumForm ds := by
  obtain ⟨d, hd, hsub | hsub⟩ := hcrit
  · apply classification_of_base (base := [1, 2, 3, 4])
      (by decide) (by rfl) ?_ ?_ hlen hpos hprim d hd hsub
    · norm_num
    · intro s hs
      exact ⟨s, hs, five_family_value s hs⟩
  · apply classification_of_base (base := [1, 3, 4, 7])
      (by decide) (by rfl) ?_ ?_ hlen hpos hprim d hd hsub
    · norm_num
    · intro s hs
      exact second_family_spectrum s hs

theorem critical_family_below_threshold {ds : List ℕ}
    (hlen : ds.length = 5) (hpos : ∀ m ∈ ds, 0 < m)
    (hprim : ds.foldr Nat.gcd 0 = 1) (hcrit : ContainsCriticalQuadruple ds)
    (hbelow : value ds < 1 / 5) :
    ∃ s : ℕ, 1 ≤ s ∧ value ds = (s : ℝ) / (5 * (s : ℝ) + 1) := by
  rcases critical_family_classification hlen hpos hprim hcrit with hge | hspec
  · exact False.elim (not_lt_of_ge hge hbelow)
  · exact hspec

end Loneliness.CriticalFamilies
```

### `lean/Conjectures/LonelinessFiveFamily.lean` (5.7 KB)

```lean
import Conjectures.Loneliness

/-! An unconditional realization of every proposed five-speed spectrum value.
For every positive integer `s`, the speeds `1,2,3,4,5*s` have loneliness
exactly `s/(5*s+1)`. The proof bounds all real times by six explicit intervals
on the half-period and reflection. -/

namespace Loneliness

theorem distance_int_sub (n : ℤ) (x : ℝ) : distance ((n : ℝ) - x) = distance x := by
  have bound (n : ℤ) (x : ℝ) : distance ((n : ℝ) - x) ≤ distance x := by
    calc
      distance ((n : ℝ) - x) ≤ |(n : ℝ) - x - ((n - round x : ℤ) : ℝ)| :=
        distance_le_int _ _
      _ = |-(x - (round x : ℝ))| := by congr 1; push_cast; ring
      _ = distance x := by rw [abs_neg]; rfl
  apply le_antisymm (bound n x)
  have h := bound n ((n : ℝ) - x)
  have heq : (n : ℝ) - ((n : ℝ) - x) = x := by ring
  rw [heq] at h
  exact h

theorem clearance_reflection (ds : List ℕ) (t : ℝ) :
    clearance ds (1 - t) = clearance ds t := by
  induction ds with
  | nil => rfl
  | cons d ds ih =>
    simp only [clearance, ih]
    congr 1
    have heq : (d : ℝ) * (1 - t) = (d : ℝ) - d * t := by ring
    rw [heq]
    exact distance_int_sub (d : ℤ) ((d : ℝ) * t)

theorem clearance_le_if_near {ds : List ℕ} {d : ℕ} (hd : d ∈ ds)
    {t r : ℝ} {k : ℤ} (hl : (k : ℝ) - r ≤ (d : ℝ) * t)
    (hu : (d : ℝ) * t ≤ (k : ℝ) + r) : clearance ds t ≤ r := by
  apply (clearance_le_of_mem hd t).trans
  apply (distance_le_int _ k).trans
  exact abs_le.mpr ⟨by linarith, by linarith⟩

theorem five_family_upper_half (s : ℕ) (hs : 1 ≤ s) (r : ℝ)
    (hr : (5 * (s : ℝ) + 1) * r = s)
    (hlo : 1 / 6 ≤ r) (_hhi : r ≤ 1 / 5)
    {t : ℝ} (ht₀ : 0 ≤ t) (ht₁ : t ≤ 1 / 2) :
    clearance [1, 2, 3, 4, 5 * s] t ≤ r := by
  have hs' : (1 : ℝ) ≤ s := by exact_mod_cast hs
  have hsn : 0 ≤ 5 * (s : ℝ) := by positivity
  have hrn : 0 ≤ r := by linarith
  by_cases h₁ : t ≤ r
  · apply clearance_le_if_near (d := 1) (by simp) (k := 0) <;> norm_num <;> linarith
  by_cases h₂ : t ≤ (1 - r) / 4
  · have htl := mul_le_mul_of_nonneg_left (le_of_not_ge h₁) hsn
    have htu := mul_le_mul_of_nonneg_left h₂ hsn
    apply clearance_le_if_near (d := 5 * s) (by simp) (k := (s : ℤ))
    · push_cast; nlinarith
    · push_cast; nlinarith
  by_cases h₃ : t ≤ (1 + r) / 4
  · apply clearance_le_if_near (d := 4) (by simp) (k := 1) <;>
      norm_num <;> linarith
  by_cases h₄ : t ≤ (1 + r) / 3
  · apply clearance_le_if_near (d := 3) (by simp) (k := 1) <;>
      norm_num <;> linarith
  by_cases h₅ : t ≤ (1 - r) / 2
  · have htl := mul_le_mul_of_nonneg_left (le_of_not_ge h₄) hsn
    have htu := mul_le_mul_of_nonneg_left h₅ hsn
    apply clearance_le_if_near (d := 5 * s) (by simp) (k := 2 * (s : ℤ))
    · push_cast; nlinarith
    · push_cast; nlinarith
  · apply clearance_le_if_near (d := 2) (by simp) (k := 1) <;>
      norm_num <;> linarith

theorem five_family_value (s : ℕ) (hs : 1 ≤ s) :
    value [1, 2, 3, 4, 5 * s] = (s : ℝ) / (5 * (s : ℝ) + 1) := by
  let r : ℝ := (s : ℝ) / (5 * (s : ℝ) + 1)
  have hs' : (1 : ℝ) ≤ s := by exact_mod_cast hs
  have hd : 0 < 5 * (s : ℝ) + 1 := by positivity
  have hr : (5 * (s : ℝ) + 1) * r = s := by dsimp [r]; field_simp
  have hlo : 1 / 6 ≤ r := by dsimp [r]; apply (le_div_iff₀ hd).mpr; linarith
  have hhi : r ≤ 1 / 5 := by dsimp [r]; apply (div_le_iff₀ hd).mpr; linarith
  have hrn : 0 ≤ r := by linarith
  have ht : r ∈ Set.Icc (0 : ℝ) 1 := ⟨hrn, by linarith⟩
  have hlower : r ≤ clearance [1, 2, 3, 4, 5 * s] r := by
    apply le_clearance (by linarith)
    intro d hdmem
    simp only [List.mem_cons, List.not_mem_nil, or_false] at hdmem
    rcases hdmem with rfl | rfl | rfl | rfl | rfl
    · apply distance_lower_of_cell (k := 0)
      · norm_num
      · norm_num; linarith
    · apply distance_lower_of_cell (k := 0) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := 0) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := 0) <;> norm_num <;> linarith
    · apply distance_lower_of_cell (k := (s : ℤ) - 1) <;> push_cast <;> nlinarith
  apply le_antisymm
  · apply value_le
    intro t ht
    by_cases hth : t ≤ 1 / 2
    · exact five_family_upper_half s hs r hr hlo hhi ht.1 hth
    · rw [← clearance_reflection _ t]
      apply five_family_upper_half s hs r hr hlo hhi <;> linarith [ht.2]
  · exact hlower.trans (le_value ht)

theorem five_family_below_threshold (s : ℕ) (hs : 1 ≤ s) :
    value [1, 2, 3, 4, 5 * s] < 1 / 5 := by
  rw [five_family_value s hs]
  have hd : 0 < 5 * (s : ℝ) + 1 := by positivity
  apply (div_lt_iff₀ hd).mpr
  linarith

theorem five_family_distinct (s : ℕ) (_hs : 1 ≤ s) :
    ([1, 2, 3, 4, 5 * s] : List ℕ).Nodup := by
  simp [List.nodup_cons]
  omega

theorem five_family_positive (s : ℕ) (hs : 1 ≤ s) :
    ∀ d ∈ ([1, 2, 3, 4, 5 * s] : List ℕ), 0 < d := by
  intro d hd
  simp only [List.mem_cons, List.not_mem_nil, or_false] at hd
  rcases hd with rfl | rfl | rfl | rfl | rfl <;> omega

theorem five_family_primitive (s : ℕ) :
    ([1, 2, 3, 4, 5 * s] : List ℕ).foldr Nat.gcd 0 = 1 := by simp

/-- Every proposed spectrum value is attained by a primitive set of exactly
five distinct positive integer speeds. Exhaustion is a separate theorem. -/
theorem five_family_realizes (s : ℕ) (hs : 1 ≤ s) :
    ∃ ds : List ℕ, ds.length = 5 ∧ ds.Nodup ∧
      (∀ d ∈ ds, 0 < d) ∧ ds.foldr Nat.gcd 0 = 1 ∧
      value ds = (s : ℝ) / (5 * (s : ℝ) + 1) ∧ value ds < 1 / 5 := by
  exact ⟨[1, 2, 3, 4, 5 * s], rfl, five_family_distinct s hs,
    five_family_positive s hs, five_family_primitive s, five_family_value s hs,
    five_family_below_threshold s hs⟩

end Loneliness
```

### `lean/Conjectures/LonelinessFourSpeedGap.lean` (1.6 KB)

```lean
import Conjectures.LonelinessFourSpeedClassificationFinite
import Conjectures.LonelinessFourSpeedCutoff
import Conjectures.LonelinessExamples
import Conjectures.LonelinessPairBridge

/-! The all-size four-speed gap theorem. The finite classification and the
independent pigeonhole cutoff discharge both inputs to the scaling adapter. -/

namespace Loneliness.CoordinateSubspace

theorem four_speed_gap : FourSpeedGap :=
  four_speed_gap_of_cutoff Pigeonhole.four_speed_cutoff

theorem four_speed_below_gap_value (ds : List ℕ) (hlen : ds.length = 4)
    (hnodup : ds.Nodup) (hpositive : ∀ a ∈ ds, 0 < a)
    (hbelow : value ds < (2 / 9 : ℝ)) : value ds = (1 / 5 : ℝ) := by
  obtain ⟨d, hd, hfirst | hsecond⟩ := four_speed_gap ds hlen hnodup hpositive hbelow
  · rw [CriticalFamilies.value_perm hfirst,
      Normalization.value_scale _ d (by omega)]
    exact PairSum.Examples.four_consecutive.value_eq
  · rw [CriticalFamilies.value_perm hsecond,
      Normalization.value_scale _ d (by omega)]
    exact PairSum.Examples.four_other_critical.value_eq

/-- The four-speed lower bound is a consequence of the complete gap theorem
and the already verified one-, two-, and three-speed cases. -/
theorem four_speed_lonelyRunnerBound : LonelyRunnerBound 4 := by
  intro ds hne hnodup hlen hpositive
  norm_num
  by_cases hsmall : ds.length ≤ 3
  · have h := SmallRunner.lonelyRunnerBound 3 (by decide)
      ds hne hnodup hsmall hpositive
    norm_num at h
    linarith
  have hfour : ds.length = 4 := by omega
  by_cases hbelow : value ds < (2 / 9 : ℝ)
  · rw [four_speed_below_gap_value ds hfour hnodup hpositive hbelow]
  · linarith

end Loneliness.CoordinateSubspace
```

### `lean/Conjectures/LonelinessNormalization.lean` (6.3 KB)

```lean
import Conjectures.LonelinessCriticalFamilies

/-! Dilation invariance and gcd normalization of finite integer-speed lists. -/

namespace Loneliness.Normalization

def gcd (ds : List ℕ) : ℕ := ds.foldr Nat.gcd 0

def normalize (ds : List ℕ) : List ℕ := ds.map (fun a => a / gcd ds)

theorem clearance_scale (ds : List ℕ) (d : ℕ) (t : ℝ) :
    clearance (ds.map (fun a => d * a)) t = clearance ds ((d : ℝ) * t) := by
  induction ds with
  | nil => rfl
  | cons a ds ih =>
    simp only [List.map_cons, clearance, ih]
    congr 1
    congr 1
    push_cast
    ring

theorem value_scale (ds : List ℕ) (d : ℕ) (hd : 0 < d) :
    value (ds.map (fun a => d * a)) = value ds := by
  have hd' : (0 : ℝ) < d := by exact_mod_cast hd
  have hd₁ : (1 : ℝ) ≤ d := by exact_mod_cast (show 1 ≤ d by omega)
  apply le_antisymm
  · apply value_le
    intro t ht
    rw [clearance_scale]
    exact CriticalFamilies.le_value_any ds ((d : ℝ) * t)
  · apply value_le
    intro t ht
    have htu : t / (d : ℝ) ∈ Set.Icc (0 : ℝ) 1 := by
      refine ⟨div_nonneg ht.1 hd'.le, ?_⟩
      apply (div_le_one hd').mpr
      exact ht.2.trans hd₁
    have hdu : (d : ℝ) * (t / d) = t := by field_simp
    have heq := clearance_scale ds d (t / (d : ℝ))
    rw [hdu] at heq
    rw [← heq]
    exact le_value htu

theorem gcd_dvd_mem {ds : List ℕ} {a : ℕ} (ha : a ∈ ds) : gcd ds ∣ a := by
  induction ds with
  | nil => simp at ha
  | cons b ds ih =>
    rcases List.mem_cons.mp ha with rfl | ha
    · exact Nat.gcd_dvd_left _ _
    · exact (Nat.gcd_dvd_right b (gcd ds)).trans (ih ha)

theorem gcd_pos {ds : List ℕ} (hne : ds ≠ []) (hpos : ∀ a ∈ ds, 0 < a) :
    0 < gcd ds := by
  cases ds with
  | nil => exact False.elim (hne rfl)
  | cons a ds => exact Nat.gcd_pos_of_pos_left (gcd ds) (hpos a (by simp))

theorem gcd_scale (ds : List ℕ) (d : ℕ) :
    gcd (ds.map (fun a => d * a)) = d * gcd ds := by
  induction ds with
  | nil => simp [gcd]
  | cons a ds ih =>
    change Nat.gcd (d * a) (gcd (ds.map (fun a => d * a))) = d * Nat.gcd a (gcd ds)
    rw [ih, Nat.gcd_mul_left]

theorem rescale_normalize (ds : List ℕ) :
    (normalize ds).map (fun a => gcd ds * a) = ds := by
  unfold normalize
  rw [List.map_map]
  calc
    _ = ds.map id := by
      apply List.map_congr_left
      intro a ha
      exact Nat.mul_div_cancel' (gcd_dvd_mem ha)
    _ = ds := List.map_id ds

theorem value_normalize (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) : value (normalize ds) = value ds := by
  have h := value_scale (normalize ds) (gcd ds) (gcd_pos hne hpos)
  rw [rescale_normalize] at h
  exact h.symm

theorem normalize_primitive (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) : gcd (normalize ds) = 1 := by
  have hg := gcd_pos hne hpos
  have h := gcd_scale (normalize ds) (gcd ds)
  rw [rescale_normalize] at h
  apply (mul_right_injective₀ (ne_of_gt hg))
  simpa using h.symm

@[simp] theorem normalize_length (ds : List ℕ) : (normalize ds).length = ds.length := by
  simp [normalize]

theorem normalize_positive (ds : List ℕ) (hpos : ∀ a ∈ ds, 0 < a) :
    ∀ a ∈ normalize ds, 0 < a := by
  intro a ha
  obtain ⟨b, hb, rfl⟩ := List.mem_map.mp ha
  have hcancel := Nat.mul_div_cancel' (gcd_dvd_mem hb)
  have hbpos := hpos b hb
  by_contra hn
  have hz : b / gcd ds = 0 := Nat.eq_zero_of_not_pos hn
  rw [hz, Nat.mul_zero] at hcancel
  omega

theorem normalize_nodup {ds : List ℕ} (hdistinct : ds.Nodup) :
    (normalize ds).Nodup := by
  apply List.Nodup.map_on ?_ hdistinct
  intro a ha b hb hab
  calc
    a = gcd ds * (a / gcd ds) := (Nat.mul_div_cancel' (gcd_dvd_mem ha)).symm
    _ = gcd ds * (b / gcd ds) := congrArg (fun n => gcd ds * n) hab
    _ = b := Nat.mul_div_cancel' (gcd_dvd_mem hb)

theorem primitive_representative (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) (hdistinct : ds.Nodup) :
    ∃ ns : List ℕ, ns.length = ds.length ∧ ns.Nodup ∧
      (∀ a ∈ ns, 0 < a) ∧ ns.foldr Nat.gcd 0 = 1 ∧ value ns = value ds := by
  exact ⟨normalize ds, normalize_length ds, normalize_nodup hdistinct,
    normalize_positive ds hpos, normalize_primitive ds hne hpos,
    value_normalize ds hne hpos⟩

theorem normalize_dilation_subset {base ds : List ℕ} (h₁ : 1 ∈ base)
    (hpos : ∀ a ∈ ds, 0 < a) (d : ℕ)
    (hsub : base.map (fun m => d * m) ⊆ ds) :
    base.map (fun m => (d / gcd ds) * m) ⊆ normalize ds := by
  have hdmem : d ∈ ds := hsub (List.mem_map.mpr ⟨1, h₁, by simp⟩)
  have hgne : 0 < gcd ds := gcd_pos (by intro h; simp [h] at hdmem) hpos
  have hgdd := gcd_dvd_mem hdmem
  intro a ha
  obtain ⟨m, hm, rfl⟩ := List.mem_map.mp ha
  apply List.mem_map.mpr
  refine ⟨d * m, hsub (List.mem_map.mpr ⟨m, hm, rfl⟩), ?_⟩
  apply (mul_right_injective₀ (ne_of_gt hgne))
  calc
    gcd ds * (d * m / gcd ds) = d * m :=
      Nat.mul_div_cancel' (dvd_mul_of_dvd_left hgdd m)
    _ = (gcd ds * (d / gcd ds)) * m := by rw [Nat.mul_div_cancel' hgdd]
    _ = gcd ds * (d / gcd ds * m) := by ring

theorem normalize_critical {ds : List ℕ} (hpos : ∀ a ∈ ds, 0 < a)
    (hcrit : CriticalFamilies.ContainsCriticalQuadruple ds) :
    CriticalFamilies.ContainsCriticalQuadruple (normalize ds) := by
  obtain ⟨d, hd, hsub | hsub⟩ := hcrit
  · have hdmem : d ∈ ds := hsub (by simp)
    have hnd : 0 < d / gcd ds :=
      normalize_positive ds hpos _ (List.mem_map.mpr ⟨d, hdmem, rfl⟩)
    exact ⟨d / gcd ds, hnd, Or.inl (normalize_dilation_subset (by simp) hpos d hsub)⟩
  · have hdmem : d ∈ ds := hsub (by simp)
    have hnd : 0 < d / gcd ds :=
      normalize_positive ds hpos _ (List.mem_map.mpr ⟨d, hdmem, rfl⟩)
    exact ⟨d / gcd ds, hnd, Or.inr (normalize_dilation_subset (by simp) hpos d hsub)⟩

theorem critical_family_below_threshold {ds : List ℕ}
    (hlen : ds.length = 5) (hpos : ∀ a ∈ ds, 0 < a)
    (hcrit : CriticalFamilies.ContainsCriticalQuadruple ds)
    (hbelow : value ds < 1 / 5) :
    ∃ s : ℕ, 1 ≤ s ∧ value ds = (s : ℝ) / (5 * (s : ℝ) + 1) := by
  have hne : ds ≠ [] := by intro h; simp [h] at hlen
  have hv := value_normalize ds hne hpos
  have h := CriticalFamilies.critical_family_below_threshold
    (ds := normalize ds) (by simpa using hlen) (normalize_positive ds hpos)
    (normalize_primitive ds hne hpos) (normalize_critical hpos hcrit)
    (by simpa [hv] using hbelow)
  simpa only [hv] using h

end Loneliness.Normalization
```

### `lean/Conjectures/LonelinessSubspaceDensity.lean` (8.0 KB)

```lean
import Conjectures.LonelinessContinuity
import Conjectures.LonelinessCriticalBase
import Mathlib.Data.Finset.Lattice.Fold
import Mathlib.LinearAlgebra.Finsupp.LinearCombination
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Analysis.Normed.Group.Constructions
import Mathlib.Analysis.Normed.Group.Real

/-! Coefficient-rounding density for real subspaces modulo integer vectors.
The theorem proves the density-transfer part of the lattice argument. No
successive-minima product or cube-section-volume estimate is assumed here. -/

namespace Loneliness.SubspaceDensity

open scoped BigOperators

noncomputable section

variable {ι κ : Type*} [Fintype ι] [Nonempty ι] [Fintype κ]

def pointClearance (x : ι → ℝ) : ℝ :=
  Finset.univ.inf' Finset.univ_nonempty (fun i => distance (x i))

theorem point_le_distance (x : ι → ℝ) (i : ι) :
    pointClearance x ≤ distance (x i) :=
  Finset.inf'_le _ (Finset.mem_univ i)

theorem le_point {r : ℝ} {x : ι → ℝ} (h : ∀ i, r ≤ distance (x i)) :
    r ≤ pointClearance x :=
  Finset.le_inf' _ _ (fun i _ => h i)

theorem point_nonneg (x : ι → ℝ) : 0 ≤ pointClearance x :=
  le_point (fun i => distance_nonneg (x i))

theorem point_le_half (x : ι → ℝ) : pointClearance x ≤ 1 / 2 := by
  obtain ⟨i⟩ := ‹Nonempty ι›
  exact (point_le_distance x i).trans (distance_le_half (x i))

theorem point_transfer {x y : ι → ℝ} (z : ι → ℤ) {ε : ℝ}
    (h : ∀ i, |x i - (z i : ℝ) - y i| ≤ ε) :
    pointClearance x ≤ pointClearance y + ε := by
  have hlow : pointClearance x - ε ≤ pointClearance y := by
    apply le_point
    intro i
    have hp := point_le_distance x i
    have hperiod : distance (x i - (z i : ℝ)) = distance (x i) := by
      have ht := CriticalFamilies.distance_add_int (x i - (z i : ℝ)) (z i)
      simpa using ht.symm
    have hd := distance_le_add (x i - (z i : ℝ)) (y i)
    rw [hperiod] at hd
    linarith [h i]
  linarith

def spaceValue (E : Submodule ℝ (ι → ℝ)) : ℝ :=
  sSup (pointClearance '' (E : Set (ι → ℝ)))

theorem space_image_nonempty (E : Submodule ℝ (ι → ℝ)) :
    (pointClearance '' (E : Set (ι → ℝ))).Nonempty :=
  ⟨pointClearance 0, 0, E.zero_mem, rfl⟩

theorem space_image_bddAbove (E : Submodule ℝ (ι → ℝ)) :
    BddAbove (pointClearance '' (E : Set (ι → ℝ))) := by
  refine ⟨1 / 2, ?_⟩
  rintro y ⟨x, hx, rfl⟩
  exact point_le_half x

theorem point_le_spaceValue {E : Submodule ℝ (ι → ℝ)} {x : ι → ℝ} (hx : x ∈ E) :
    pointClearance x ≤ spaceValue E :=
  le_csSup (space_image_bddAbove E) ⟨x, hx, rfl⟩

theorem spaceValue_le {E : Submodule ℝ (ι → ℝ)} {r : ℝ}
    (h : ∀ x ∈ E, pointClearance x ≤ r) : spaceValue E ≤ r := by
  apply csSup_le (space_image_nonempty E)
  rintro y ⟨x, hx, rfl⟩
  exact h x hx

theorem spaceValue_mono {E F : Submodule ℝ (ι → ℝ)} (h : E ≤ F) :
    spaceValue E ≤ spaceValue F :=
  spaceValue_le (fun _ hx => point_le_spaceValue (h hx))

def integerVector (z : ι → ℤ) : ι → ℝ := fun i => (z i : ℝ)

omit [Fintype ι] [Nonempty ι] in
theorem coefficient_rounding
    (E : Submodule ℝ (ι → ℝ))
    (w : κ → ι → ℤ) (v : κ → ι → ℝ) (hv : ∀ i, v i ∈ E)
    (r : κ → ℝ) (hr : ∀ i a, |(w i a : ℝ) - v i a| ≤ r i)
    (e : ι → ℝ) (he : e ∈ E) (b : κ → ℝ) :
    ∃ y ∈ E, ∃ z : ι → ℤ, ∀ a,
      |(e + ∑ i, b i • integerVector (w i)) a - (z a : ℝ) - y a| ≤
        (1 / 2 : ℝ) * ∑ i, r i := by
  classical
  let y : ι → ℝ := e + ∑ i, (b i - (round (b i) : ℝ)) • v i
  let z : ι → ℤ := fun a => ∑ i, round (b i) * w i a
  have hy : y ∈ E := by
    apply E.add_mem he
    apply Submodule.sum_mem
    intro i hi
    exact E.smul_mem _ (hv i)
  refine ⟨y, hy, z, ?_⟩
  intro a
  have hcoord : (e + ∑ i, b i • integerVector (w i)) a - (z a : ℝ) - y a =
      ∑ i, (b i - (round (b i) : ℝ)) * ((w i a : ℝ) - v i a) := by
    calc
      _ = (∑ i, b i * (w i a : ℝ)) -
          (∑ i, (round (b i) : ℝ) * (w i a : ℝ)) -
          (∑ i, (b i - (round (b i) : ℝ)) * v i a) := by
        simp only [y, z, integerVector, Pi.add_apply, Finset.sum_apply,
          Pi.smul_apply, smul_eq_mul, Int.cast_sum, Int.cast_mul]
        ring
      _ = _ := by
        rw [← Finset.sum_sub_distrib, ← Finset.sum_sub_distrib]
        apply Finset.sum_congr rfl
        intro i hi
        ring
  rw [hcoord]
  calc
    _ ≤ ∑ i, |(b i - (round (b i) : ℝ)) * ((w i a : ℝ) - v i a)| :=
      Finset.abs_sum_le_sum_abs _ _
    _ ≤ ∑ i, (1 / 2 : ℝ) * r i := by
      apply Finset.sum_le_sum
      intro i hi
      rw [abs_mul]
      exact mul_le_mul (abs_sub_round (b i)) (hr i a) (abs_nonneg _) (by norm_num)
    _ = (1 / 2 : ℝ) * ∑ i, r i := (Finset.mul_sum _ _ _).symm

omit [Fintype ι] [Nonempty ι] in
theorem extension_density
    (E : Submodule ℝ (ι → ℝ))
    (w : κ → ι → ℤ) (v : κ → ι → ℝ) (hv : ∀ i, v i ∈ E)
    (r : κ → ℝ) (hr : ∀ i a, |(w i a : ℝ) - v i a| ≤ r i)
    {x : ι → ℝ}
    (hx : x ∈ E ⊔ Submodule.span ℝ (Set.range (fun i => integerVector (w i)))) :
    ∃ y ∈ E, ∃ z : ι → ℤ, ∀ a,
      |x a - (z a : ℝ) - y a| ≤ (1 / 2 : ℝ) * ∑ i, r i := by
  obtain ⟨e, he, u, hu, hxu⟩ := Submodule.mem_sup.mp hx
  obtain ⟨b, hb⟩ := (Submodule.mem_span_range_iff_exists_fun ℝ).mp hu
  rw [← hb] at hxu
  rw [← hxu]
  exact coefficient_rounding E w v hv r hr e he b

theorem extension_value_bound
    (E : Submodule ℝ (ι → ℝ))
    (w : κ → ι → ℤ) (v : κ → ι → ℝ) (hv : ∀ i, v i ∈ E)
    (r : κ → ℝ) (hr : ∀ i a, |(w i a : ℝ) - v i a| ≤ r i) :
    spaceValue (E ⊔ Submodule.span ℝ (Set.range (fun i => integerVector (w i)))) ≤
      spaceValue E + (1 / 2 : ℝ) * ∑ i, r i := by
  apply spaceValue_le
  intro x hx
  obtain ⟨y, hy, z, hdist⟩ := extension_density E w v hv r hr hx
  exact (point_transfer z hdist).trans
    (add_le_add (point_le_spaceValue hy) le_rfl)

theorem extension_value_lower
    (E : Submodule ℝ (ι → ℝ))
    (w : κ → ι → ℤ) (v : κ → ι → ℝ) (hv : ∀ i, v i ∈ E)
    (r : κ → ℝ) (hr : ∀ i a, |(w i a : ℝ) - v i a| ≤ r i) :
    spaceValue (E ⊔ Submodule.span ℝ (Set.range (fun i => integerVector (w i)))) -
        (1 / 2 : ℝ) * ∑ i, r i ≤ spaceValue E := by
  linarith [extension_value_bound E w v hv r hr]

theorem extension_value_bound_norm
    (E : Submodule ℝ (ι → ℝ))
    (w : κ → ι → ℤ) (v : κ → ι → ℝ) (hv : ∀ i, v i ∈ E) :
    spaceValue (E ⊔ Submodule.span ℝ (Set.range (fun i => integerVector (w i)))) ≤
      spaceValue E + (1 / 2 : ℝ) * ∑ i, ‖integerVector (w i) - v i‖ := by
  apply extension_value_bound E w v hv
  intro i a
  simpa only [Pi.sub_apply, integerVector, Real.norm_eq_abs] using
    norm_le_pi_norm (integerVector (w i) - v i) a

theorem pointClearance_speeds {n : ℕ} (v : Fin (n + 1) → ℕ) (t : ℝ) :
    pointClearance (t • (fun i => (v i : ℝ))) = clearance (List.ofFn v) t := by
  apply le_antisymm
  · apply le_clearance (point_le_half _)
    intro d hd
    obtain ⟨i, rfl⟩ := List.mem_ofFn.mp hd
    simpa only [Pi.smul_apply, smul_eq_mul, mul_comm] using
      point_le_distance (t • (fun i => (v i : ℝ))) i
  · apply le_point
    intro i
    have hmem : v i ∈ List.ofFn v := List.mem_ofFn.mpr ⟨i, rfl⟩
    simpa only [Pi.smul_apply, smul_eq_mul, mul_comm] using clearance_le_of_mem hmem t

theorem spaceValue_speed_line {n : ℕ} (v : Fin (n + 1) → ℕ) :
    spaceValue (Submodule.span ℝ {fun i => (v i : ℝ)}) = value (List.ofFn v) := by
  apply le_antisymm
  · apply spaceValue_le
    intro x hx
    obtain ⟨t, rfl⟩ := Submodule.mem_span_singleton.mp hx
    rw [pointClearance_speeds]
    exact CriticalFamilies.le_value_any _ t
  · apply value_le
    intro t ht
    rw [← pointClearance_speeds]
    apply point_le_spaceValue
    exact Submodule.smul_mem _ t (Submodule.mem_span_singleton_self _)

end

end Loneliness.SubspaceDensity
```

### `lean/Conjectures/LonelinessNormArithmetic.lean` (3.5 KB)

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.NormNum
import Mathlib.Tactic.Positivity

/-! Exact arithmetic of the five-speed norm reduction. The lattice product
estimate and the larger-subspace lower bounds are explicit hypotheses. -/

namespace Loneliness.NormArithmetic

theorem first_minimum_bound {V a b c d : ℝ}
    (hV : 0 < V) (ha : 0 ≤ a)
    (hab : a ≤ b) (hbc : b ≤ c) (hcd : c ≤ d)
    (h₂ : 1 / 10 < a + b) (h₃ : 4 / 15 < a + b + c)
    (h₄ : 3 / 5 < a + b + c + d)
    (hprod : a * b * c * d ≤ 1 / V) : a < 1500 / V := by
  have hb : (1 / 20 : ℝ) < b := by linarith
  have hc : (4 / 45 : ℝ) < c := by linarith
  have hd : (3 / 20 : ℝ) < d := by linarith
  have hbcprod : (1 / 225 : ℝ) < b * c := by
    calc
      (1 / 225 : ℝ) = (1 / 20) * (4 / 45) := by norm_num
      _ < (1 / 20) * c := mul_lt_mul_of_pos_left hc (by norm_num)
      _ < b * c := mul_lt_mul_of_pos_right hb (by linarith)
  have htail : (1 / 1500 : ℝ) < b * c * d := by
    calc
      (1 / 1500 : ℝ) = (1 / 225) * (3 / 20) := by norm_num
      _ < (1 / 225) * d := mul_lt_mul_of_pos_left hd (by norm_num)
      _ < b * c * d := mul_lt_mul_of_pos_right hbcprod (by linarith)
  rcases eq_or_lt_of_le ha with hzero | hapos
  · rw [← hzero]
    positivity
  · have hsmall := mul_lt_mul_of_pos_left htail hapos
    have hsmallV := mul_lt_mul_of_pos_right hsmall hV
    have hprodV := (le_div_iff₀ hV).mp hprod
    apply (lt_div_iff₀ hV).mpr
    nlinarith

theorem five_speed_threshold {V a b c d L W : ℝ}
    (hV : 33750 ≤ V) (ha : 0 ≤ a)
    (hab : a ≤ b) (hbc : b ≤ c) (hcd : c ≤ d)
    (hbelow : L < 1 / 5)
    (hthree : 1 / 4 ≤ L + (a + b) / 2)
    (hfour : 1 / 3 ≤ L + (a + b + c) / 2)
    (hfive : 1 / 2 ≤ L + (a + b + c + d) / 2)
    (hprod : a * b * c * d ≤ 1 / V)
    (hW : W ≤ L + a / 2) : W < 2 / 9 := by
  have hVpos : 0 < V := by linarith
  have hfirst : a < 1500 / V := first_minimum_bound hVpos ha hab hbc hcd
    (by linarith) (by linarith) (by linarith) hprod
  have hbound : (1500 : ℝ) / V ≤ 2 / 45 := by
    apply (div_le_iff₀ hVpos).mpr
    linarith
  linarith

theorem two_dimensional_covolume_bound {A a b c L : ℝ}
    (hA : 0 < A) (hab : a ≤ b) (hbc : b ≤ c)
    (hbelow : L < 2 / 9)
    (hthree : 1 / 4 ≤ L + a / 2)
    (hfour : 1 / 3 ≤ L + (a + b) / 2)
    (hfive : 1 / 2 ≤ L + (a + b + c) / 2)
    (hprod : a * b * c ≤ 1 / A) : A < 4374 / 5 := by
  have ha : (1 / 18 : ℝ) < a := by linarith
  have hb : (1 / 9 : ℝ) < b := by linarith
  have hc : (5 / 27 : ℝ) < c := by linarith
  have habprod : (1 / 162 : ℝ) < a * b := by
    calc
      (1 / 162 : ℝ) = (1 / 18) * (1 / 9) := by norm_num
      _ < (1 / 18) * b := mul_lt_mul_of_pos_left hb (by norm_num)
      _ < a * b := mul_lt_mul_of_pos_right ha (by linarith)
  have habcprod : (5 / 4374 : ℝ) < a * b * c := by
    calc
      (5 / 4374 : ℝ) = (1 / 162) * (5 / 27) := by norm_num
      _ < (1 / 162) * c := mul_lt_mul_of_pos_left hc (by norm_num)
      _ < a * b * c := mul_lt_mul_of_pos_right habprod (by linarith)
  have h := (le_div_iff₀ hA).mp hprod
  have hmul := mul_lt_mul_of_pos_right habcprod hA
  nlinarith

theorem squared_covolume_integer_bound {A : ℝ} {N : ℕ}
    (hA : 0 ≤ A) (hbound : A < 4374 / 5) (hN : (N : ℝ) = A * A) :
    N ≤ 765275 := by
  have hsq : (N : ℝ) < (4374 / 5 : ℝ) ^ 2 := by
    rw [hN]
    nlinarith
  have hN' : (N : ℝ) < 765276 := by norm_num at hsq; linarith
  exact Nat.le_of_lt_succ (by exact_mod_cast hN')

end Loneliness.NormArithmetic
```

### `lean/Conjectures/LonelinessSmallRunner.lean` (5.2 KB)

```lean
import Conjectures.HaralambisTheorem
import Conjectures.LonelinessCoalescenceValue
import Conjectures.LonelinessPackingLower

/-! Haralambis's equality for one, two, or three distinct positive speeds,
and the passage from a packing-density bound to a lonely-runner bound.
Repeated entries pad shorter lists only when applying the equality theorem. -/

namespace Loneliness

namespace Packing

theorem avoids_iff_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) (A : Set ℤ) : Avoids ds A ↔ Avoids es A := by
  constructor
  · intro h d hd
    exact h d ((hmem d).mpr hd)
  · intro h d hd
    exact h d ((hmem d).mp hd)

theorem density_eq_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) : density ds = density es := by
  unfold density
  congr 1
  ext r
  constructor
  · rintro ⟨A, hA, hr⟩
    exact ⟨A, (avoids_iff_of_mem hmem A).mp hA, hr⟩
  · rintro ⟨A, hA, hr⟩
    exact ⟨A, (avoids_iff_of_mem hmem A).mpr hA, hr⟩

end Packing

namespace SmallRunner

theorem density_eq_value_of_mem_triple (ds : List ℕ) (d : Fin 3 → ℕ)
    (hd : ∀ i, 0 < d i) (hmem : ∀ a, a ∈ ds ↔ a ∈ Haralambis.speeds d) :
    Packing.density ds = value ds := by
  rw [Packing.density_eq_of_mem hmem, CriticalFamilies.value_eq_of_mem hmem]
  exact Haralambis.density_eq_value d hd

theorem density_eq_value_of_length_le_three (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) (hlen : ds.length ≤ 3) : Packing.density ds = value ds := by
  rcases ds with _ | ⟨a, ds⟩
  · exact False.elim (hne rfl)
  have ha : 0 < a := hpos a (by simp)
  rcases ds with _ | ⟨b, ds⟩
  · apply density_eq_value_of_mem_triple [a] ![a,a,a]
    · intro i
      fin_cases i <;> simpa using ha
    · intro v
      simp [Haralambis.speeds]
  have hb : 0 < b := hpos b (by simp)
  rcases ds with _ | ⟨c, ds⟩
  · apply density_eq_value_of_mem_triple [a,b] ![a,b,b]
    · intro i
      fin_cases i
      · simpa using ha
      · simpa using hb
      · simpa using hb
    · intro v
      simp [Haralambis.speeds]
  have hc : 0 < c := hpos c (by simp)
  have htail : ds = [] := by
    simp only [List.length_cons] at hlen
    have hz : ds.length = 0 := by omega
    exact List.length_eq_zero_iff.mp hz
  subst ds
  apply density_eq_value_of_mem_triple [a,b,c] ![a,b,c]
  · intro i
    fin_cases i
    · simpa using ha
    · simpa using hb
    · simpa using hc
  · intro v
    simp [Haralambis.speeds]

theorem lonelyRunnerBound_of_density_lower (m : ℕ) (hm : m ≤ 3)
    (hlower : ∀ ds : List ℕ, (∀ a ∈ ds, 0 < a) →
      (1 : ℝ) / ((ds.length : ℝ) + 1) ≤ Packing.density ds) :
    CoordinateSubspace.LonelyRunnerBound m := by
  intro ds hne _hnodup hlen hpos
  have h := hlower ds hpos
  rw [density_eq_value_of_length_le_three ds hne hpos (hlen.trans hm)] at h
  have hlenR : (ds.length : ℝ) ≤ (m : ℝ) := by exact_mod_cast hlen
  have hden : (ds.length : ℝ) + 1 ≤ (m : ℝ) + 1 := by linarith
  exact (one_div_le_one_div_of_le (by positivity) hden).trans h

theorem lonelyRunnerBound (m : ℕ) (hm : m ≤ 3) :
    CoordinateSubspace.LonelyRunnerBound m :=
  lonelyRunnerBound_of_density_lower m hm Packing.one_div_length_add_one_le_density

theorem value_ge_one_div_length_add_one (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) (hlen : ds.length ≤ 3) :
    (1 : ℝ) / ((ds.length : ℝ) + 1) ≤ value ds := by
  rw [← density_eq_value_of_length_le_three ds hne hpos hlen]
  exact Packing.one_div_length_add_one_le_density ds hpos

theorem subspace_value_lower {ι : Type*} [Fintype ι] [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hcodim : Fintype.card ι - Module.finrank ℝ (CoordinateSubspace.realSpan E) + 1 ≤ 3) :
    (1 : ℝ) /
      ((Fintype.card ι - Module.finrank ℝ (CoordinateSubspace.realSpan E) + 1 : ℕ) + 1) ≤
      SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) :=
  CoordinateSubspace.coalescence_value_lower E hfree (lonelyRunnerBound _ hcodim)

theorem five_coordinate_dimension_three
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 3) :
    (1 / 4 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

theorem five_coordinate_dimension_four
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 4) :
    (1 / 3 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

theorem five_coordinate_dimension_five
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 5) :
    (1 / 2 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

end SmallRunner

end Loneliness
```

### `lean/Conjectures/LonelinessSubspaceExtension.lean` (2.8 KB)

```lean
import Conjectures.LonelinessRationalSubspace
import Conjectures.LonelinessSubspaceDensity
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

/-! Dimension and rationality of an integer-vector extension. Together with
coefficient rounding this gives the full subspace transfer construction,
with independent projected vectors supplied as explicit input. -/

namespace Loneliness.SubspaceDensity

noncomputable section

open scoped BigOperators
open CoordinateSubspace

variable {ι κ V : Type*} [Fintype ι] [Fintype κ]
    [AddCommGroup V] [Module ℝ V]

theorem extension_finrank (E : Submodule ℝ (ι → ℝ))
    (P : (ι → ℝ) →ₗ[ℝ] V) (hEP : E ≤ P.ker) (w : κ → ι → ℝ)
    (hlin : LinearIndependent ℝ (P ∘ w)) :
    Module.finrank ℝ (E ⊔ Submodule.span ℝ (Set.range w) : Submodule ℝ (ι → ℝ)) =
      Module.finrank ℝ E + Fintype.card κ := by
  have hw : LinearIndependent ℝ w := LinearIndependent.of_comp P hlin
  have hdis : Disjoint E (Submodule.span ℝ (Set.range w)) :=
    ((Submodule.range_ker_disjoint hlin).mono_right hEP).symm
  have h := Submodule.finrank_sup_add_finrank_inf_eq E (Submodule.span ℝ (Set.range w))
  rw [hdis.eq_bot, finrank_bot, add_zero, finrank_span_eq_card hw] at h
  exact h

omit [Fintype ι] [Fintype κ] [AddCommGroup V] [Module ℝ V] in
theorem coordinateFree_of_le {E F : Submodule ℝ (ι → ℝ)}
    (hfree : CoordinateFree E) (hEF : E ≤ F) : CoordinateFree F := by
  intro i
  obtain ⟨x, hx, hxi⟩ := hfree i
  exact ⟨x, hEF hx, hxi⟩

theorem rational_integer_extension [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ)) (hfree : CoordinateFree (realSpan E))
    (P : (ι → ℝ) →ₗ[ℝ] V) (hEP : realSpan E ≤ P.ker)
    (w : κ → ι → ℤ)
    (hlin : LinearIndependent ℝ (P ∘ (fun k => integerVector (w k))))
    (v : κ → ι → ℝ) (hv : ∀ k, v k ∈ realSpan E) :
    ∃ F : Submodule ℚ (ι → ℚ),
      realSpan F = realSpan E ⊔ Submodule.span ℝ (Set.range (fun k => integerVector (w k))) ∧
      Module.finrank ℚ F = Module.finrank ℚ E + Fintype.card κ ∧
      CoordinateFree (realSpan F) ∧
      spaceValue (realSpan F) ≤ spaceValue (realSpan E) +
        (1 / 2 : ℝ) * ∑ k, ‖integerVector (w k) - v k‖ := by
  let F := E ⊔ Submodule.span ℚ (Set.range (fun k i => (w k i : ℚ)))
  have hF : realSpan F =
      realSpan E ⊔ Submodule.span ℝ (Set.range (fun k => integerVector (w k))) := by
    rw [realSpan_sup, realSpan_span_integer]
    rfl
  refine ⟨F, hF, ?_, ?_, ?_⟩
  · rw [← finrank_realSpan F, hF, extension_finrank (realSpan E) P hEP _ hlin,
      finrank_realSpan E]
  · rw [hF]
    exact coordinateFree_of_le hfree le_sup_left
  · rw [hF]
    exact extension_value_bound_norm (realSpan E) w v hv

end

end Loneliness.SubspaceDensity
```

