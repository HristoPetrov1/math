# 27. Kovalev Hardy 对偶猜想

- **英文原名**: Kovalev's conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/kovalev-hardy-duality/`
- **Matched Lean Files**: `lean/Conjectures/KovalevRationalCertificate.lean`

---

## 文字说明与证明

### `README.md`

# Kovalev's conjecture

This package gives a proposed complete disproof of Conjecture 6.1 in Leonid V. Kovalev's *Hardy-type norms of matrices*, [arXiv:2607.17373v1](https://arxiv.org/abs/2607.17373), printed page 9. It constructs positive diagonal counterexamples to the conjecture's lower inequality in every matrix order at least 500001. The argument is uniform in the order; no list of finite-dimensional checks is used.

The conjecture proposes two inequalities between a spherical fourth-moment norm and the dual of the spherical first-moment norm. A supporting functional, with the source's normalized trace pairing, gives matrices whose dual norm is exactly one. For an input with one large singular value and many equal small singular values, conditional Jensen and the variance of a chi-square average reduce the disputed bound to two fixed one-dimensional Gaussian integrals. Classical modified-Bessel formulas and elementary rational estimates then give a strictly positive separation from the conjectured constant.

The lower inequality is false, which refutes the full conjunction. This package does not settle the remaining upper inequality or determine the smallest possible counterexample dimension. The threshold 500001 is chosen to keep the uniform proof simple.

## Evidence

- [Complete analytic proof](PROOF.md), including the explicit matrix family and all constant estimates.
- [Primary sources and reading record](SOURCES.md).
- [Independent source and prior-resolution audit](PRIOR_AUDIT.md).
- [Independent mathematical review](ALGEBRA_REVIEW.md).
- [Root mathematical and arithmetic review](ROOT_REVIEW.md).
- [Supplementary exact arithmetic](verify.py) and [recorded output](check-output.json).
- [Independently written constant checker](review_constants.py).
- [GitHub discussion](https://github.com/1337isnot1337/solved-conjectures/issues/209).

## Reproduction

```bash
python3 verify.py
python3 review_constants.py
```

Both checkers use only Python's standard library and exact rational arithmetic. They verify the finite comparisons in the written analytic proof. The proof's positive separation above the rational upper bound for the conjectured threshold is

```math
\frac{8370960719747393508158728849}
{20430400000000000000000000000000}>0.
```

The first independent mathematical review and the separate source/priority audit passed. The argument remains unrefereed; internal review is not journal peer review. No Lean formalization is claimed. The current audit found no earlier resolution within its documented coverage.

### `PROOF.md`

# Kovalev's conjecture

## Statement and proposed disproof

Conjecture 6.1 of Leonid V. Kovalev, *Hardy-type norms of matrices*, [arXiv:2607.17373v1](https://arxiv.org/abs/2607.17373), printed page 9, proposes

```math
c_n\|A\|_{H^4}\leq\|A\|_{H^1_*}\leq\|A\|_{H^4}
\qquad(n>2),                                             \tag{1}
```

for every real matrix of order $`n`$. The definitions are

```math
\|A\|_{H^p}=\left(\mathbb E|AU|^p\right)^{1/p},
\qquad
\|A\|_{H^1_*}
=\sup_{\|B\|_{H^1}\leq1}\frac1n\mathop{\mathrm{tr}}(A^TB),
```

where $`U`$ is uniformly distributed on the Euclidean unit sphere. The conjectured constant, determined by a rank-two projection in the source, is

```math
c_n=\frac{2^{5/4}}{\sqrt\pi}
\frac{\Gamma((n+1)/2)}{\Gamma(n/2)}
\frac{(n+2)^{1/4}}{n^{3/4}}.                              \tag{2}
```

We give positive diagonal counterexamples to the first inequality in (1) in every order at least 500001. This refutes the full conjecture. The second inequality in (1) is not decided here. The dimension threshold is a convenient uniform estimate, not a claim about the first possible counterexample.

All comparisons in the proof are analytic or rational. The supplementary standard-library script `verify.py` repeats the finite rational arithmetic; it does not numerically integrate, search for matrices, or test a finite list of dimensions.

## 1. A Gaussian description of a dual unit vector

Let $`Z=(Z_0,\ldots,Z_{n-1})`$ be a standard real Gaussian vector, and set

```math
m_n=\mathbb E|Z|
=\sqrt2\frac{\Gamma((n+1)/2)}{\Gamma(n/2)},
\qquad N(B)=\mathbb E|BZ|.
```

Gaussian radius and direction are independent, so

```math
N(B)=m_n\|B\|_{H^1}.                                     \tag{3}
```

For any positive diagonal matrix $`B=\mathop{\mathrm{diag}}(b_0,\ldots,b_{n-1})`$, define

```math
g_i=\mathbb E\frac{b_iZ_i^2}{|BZ|},
\qquad D=\mathop{\mathrm{diag}}(g_0,\ldots,g_{n-1}).
```

For every real matrix $`C`$, pointwise Cauchy–Schwarz gives

```math
\mathbb E|CZ|
\geq\mathbb E\frac{(BZ)^T(CZ)}{|BZ|}
=\sum_i g_iC_{ii}
=\mathop{\mathrm{tr}}(D^TC),
\qquad
\mathop{\mathrm{tr}}(D^TB)=N(B).
```

In the middle equality, sign symmetry makes every off-diagonal expectation zero. All expectations are finite, because the absolute value of the inner product is bounded by $`|CZ|`$. Equality holds when $`C=B`$. This proves the needed supporting-functional identity for arbitrary matrices, without restricting the dual supremum to diagonal matrices.

Using (3), with equality attained at $`B/\|B\|_{H^1}`$, yields

```math
\|D\|_{H^1_*}=\frac{m_n}{n}.
```

Consequently

```math
A=\frac{n}{m_n}D
\quad\text{satisfies}\quad
\|A\|_{H^1_*}=1.                                         \tag{4}
```

For a diagonal vector $`g`$, the fourth spherical moment identity is

```math
\|D\|_{H^4}^4
=\frac{V(g)}{n(n+2)},
\qquad
V(g)=\left(\sum_i g_i^2\right)^2+2\sum_i g_i^4.            \tag{5}
```

For completeness, independent Gaussian moments give
$`\mathbb E|DZ|^4=(\sum_i g_i^2)^2+2\sum_i g_i^4`$;
dividing by $`\mathbb E|Z|^4=n(n+2)`$ proves (5).
Formula (2) implies

```math
c_n^4=\frac{8(n+2)m_n^4}{\pi^2n^3}.
```

Combining this with (4) and (5) gives the exact identity

```math
\left(c_n\|A\|_{H^4}\right)^4=\frac{8V(g)}{\pi^2}.        \tag{6}
```

Thus it suffices to construct $`B`$ for which $`V(g)>\pi^2/8`$.

## 2. One large coordinate and many small coordinates

Fix

```math
c=\frac1{40}.
```

For every positive integer $`k`$, take $`n=k+1`$ and

```math
B_k=\mathop{\mathrm{diag}}
\left(1,\sqrt{c/k},\ldots,\sqrt{c/k}\right).
```

Let

```math
X_k=\frac1k\sum_{i=1}^kZ_i^2,
\qquad
R_k=\sqrt{Z_0^2+cX_k},
\qquad
u_k=\mathbb E\frac{Z_0^2}{R_k},
\qquad v_k=\mathbb E\frac{X_k}{R_k}.
```

By permutation symmetry of the last $`k`$ coordinates, the gradient vector is

```math
g=\left(u_k,\sqrt{c/k}\,v_k,\ldots,\sqrt{c/k}\,v_k\right).
```

Therefore

```math
V(g)=(u_k^2+cv_k^2)^2+2u_k^4+\frac{2c^2}{k}v_k^4.         \tag{7}
```

Introduce two fixed one-dimensional expectations, with $`G`$ standard normal:

```math
a=\mathbb E\frac{G^2}{\sqrt{G^2+c}},
\qquad
b=\mathbb E\frac1{\sqrt{G^2+c}}.                          \tag{8}
```

Since $`\mathbb EX_k=1`$, convexity of
$`x\mapsto G^2/\sqrt{G^2+cx}`$ and conditional Jensen give

```math
u_k\geq a.                                               \tag{9}
```

For every nonnegative $`u`$ and positive $`x`$,

```math
\frac{x}{\sqrt{u+cx}}
\geq\frac{\min(x,1)}{\sqrt{u+c}}.                         \tag{10}
```

If $`x\leq1`$, this follows by decreasing the denominator; if $`x\geq1`$, squaring reduces it to
$`(x-1)((x+1)u+cx)\geq0`$.
Independence of $`X_k`$ and $`Z_0`$ gives

```math
v_k\geq b\,\mathbb E\min(X_k,1).
```

Moreover, centering and Cauchy–Schwarz yield

```math
\mathbb E(1-X_k)_+
=\frac12\mathbb E|X_k-1|
\leq\frac12\sqrt{\mathbb E(X_k-1)^2}
=\frac1{\sqrt{2k}}.
```

Hence, for every $`k\geq500000`$,

```math
v_k\geq\frac{999}{1000}b.                                \tag{11}
```

No limit in the matrix size has been used. Estimates (9) and (11) hold for each integer in this entire range.

## 3. Rational lower bounds for the two expectations

We prove

```math
a>\frac{7767}{10000},
\qquad b>\frac{2083}{1000}.                               \tag{12}
```

Put

```math
z=\frac c4=\frac1{160},
\qquad w=\frac{z^2}{4}=\frac1{102400},
\qquad L=\log320-\gamma,
```

where $`\gamma`$ is Euler's constant. The elementary constant estimates proved in §5 are

```math
\frac{519}{100}<L<\frac{649}{125},
\qquad
\sqrt{2\pi}<\frac{250663}{100000},
\qquad
\pi<\frac{355}{113}.                                    \tag{13}
```

In the integrals in (8), substitute $`G=\sqrt c\sinh t`$ on the positive half-axis. The standard integral

```math
K_\nu(z)=\int_0^\infty e^{-z\cosh t}\cosh(\nu t)\,dt
\qquad(z>0)
```

from [DLMF 10.32.9](https://dlmf.nist.gov/10.32.E9), after also replacing $`2t`$ by the integration variable, gives

```math
b=\frac{e^zK_0(z)}{\sqrt{2\pi}},
\qquad
a=\frac{ce^z}{2\sqrt{2\pi}}\bigl(K_1(z)-K_0(z)\bigr).     \tag{14}
```

The positive-axis expansions [DLMF 10.25.2](https://dlmf.nist.gov/10.25.E2) and [10.31.2](https://dlmf.nist.gov/10.31.E2) are

```math
I_0(z)=\sum_{j=0}^\infty\frac{w^j}{(j!)^2},
\qquad
K_0(z)=L I_0(z)+S(z),
\qquad
S(z)=\sum_{j=1}^\infty H_j\frac{w^j}{(j!)^2},             \tag{15}
```

where $`H_j=\sum_{i=1}^j1/i`$. All terms relevant here are positive. Since $`L>0`$, (15) gives $`K_0(z)>L`$. Using $`e^z>1+z`$ and (13) in (14) yields

```math
b>
\frac{(161/160)(519/100)}{250663/100000}
>\frac{2083}{1000}.                                      \tag{16}
```

To bound the difference in (14), use $`H_j\leq j`$ and $`1/(j!)^2\leq1`$. Termwise differentiation of the convergent series gives

```math
1\leq I_0(z)\leq\frac1{1-w},
\qquad
I_0'(z)\leq\frac{2w}{z(1-w)^2},
```

```math
0<S(z)\leq\frac{w}{(1-w)^2},
\qquad
S'(z)\leq\frac{2w(1+w)}{z(1-w)^3}.                        \tag{17}
```

Before evaluating at $`z=1/160`$, regard the coefficient in (15) as the function $`L(z)=\log(2/z)-\gamma`$. Thus $`L'(z)=-1/z`$. Using $`K_0'=-K_1`$ ([DLMF 10.29.3](https://dlmf.nist.gov/10.29.E3)), differentiating (15) gives

```math
K_1(z)-K_0(z)
=\frac{I_0(z)}z-L\bigl(I_0(z)+I_0'(z)\bigr)-S(z)-S'(z).
```

Consequently this difference is greater than the positive rational number

```math
T=\frac1z
-\frac{649}{125}\left(\frac1{1-w}+\frac{2w}{z(1-w)^2}\right)
-\frac{w}{(1-w)^2}-\frac{2w(1+w)}{z(1-w)^3}.              \tag{18}
```

Substitution of the rational values of $`z,w`$ gives

```math
\frac{(1/40)(161/160)T}{2(250663/100000)}
>\frac{7767}{10000}.                                    \tag{19}
```

Equations (14), (18), and (19) prove the other part of (12). Both rational comparisons (16) and (19) are explicitly reproduced in `verify.py`.

## 4. Completion of the counterfamily

Set

```math
a_0=\frac{7767}{10000},\qquad
b_0=\frac{2083}{1000},\qquad d=\frac{999}{1000}.
```

For every $`k\geq500000`$, equations (7), (9), (11), and (12) imply

```math
V(g)>(a_0^2+c d^2b_0^2)^2+2a_0^4
=\frac{1974576784456084845603270321}
{1600000000000000000000000000}.                           \tag{20}
```

The difference between the last rational number and $`(355/113)^2/8`$ is exactly

```math
\frac{8370960719747393508158728849}
{20430400000000000000000000000000}>0.                     \tag{21}
```

It follows from (13) that $`V(g)>\pi^2/8`$. The positive diagonal matrix

```math
A_k=\frac{k+1}{m_{k+1}}
\mathop{\mathrm{diag}}
\left(u_k,\sqrt{\frac1{40k}}v_k,\ldots,
\sqrt{\frac1{40k}}v_k\right)
```

therefore satisfies

```math
\|A_k\|_{H^1_*}=1<c_{k+1}\|A_k\|_{H^4}
\qquad\text{for every integer }k\geq500000,
```

by (4) and (6). These are full-rank real matrices. This proves the claimed disproof of (1).

## 5. Elementary certificates for the constants

Here are explicit finite bounds proving (13), so no decimal approximation of a special function is a premise.

For $`0<q<1`$, define

```math
P_M(q)=2\sum_{j=0}^{M-1}\frac{q^{2j+1}}{2j+1},
\qquad
E_M(q)=\frac{2q^{2M+1}}{(2M+1)(1-q^2)}.
```

The positive logarithmic series gives

```math
P_M(q)<\log\frac{1+q}{1-q}<P_M(q)+E_M(q).                 \tag{22}
```

Take ten terms at $`q=1/3,1/9,1/31`$. The identities

```math
\log320=8\log2+\log(5/4),
\qquad
\log30=5\log2-\log(16/15)
```

then produce rational enclosures. Direct substitution in (22) shows

```math
\frac{721}{125}<\log320<\frac{5769}{1000}.                \tag{23}
```

To enclose Euler's constant without a tabulated value, write

```math
H_N-\log N-\gamma
=\sum_{j=N}^\infty
\int_0^1\frac{1-t}{(j+t)(j+1)}\,dt.
```

Each summand is between $`1/[2(j+1)^2]`$ and $`1/[2j(j+1)]`$. A telescoping upper sum and an integral lower estimate give

```math
\frac1{2(N+1)}<H_N-\log N-\gamma<\frac1{2N}.              \tag{24}
```

At $`N=30`$, use the rational enclosure of $`\log30`$ from (22) and the exact finite sum $`H_{30}`$. The resulting rational inequalities are

```math
\frac{577}{1000}<\gamma<\frac{289}{500}.                 \tag{25}
```

Subtracting (25) from (23) proves the two stated bounds for $`L`$.

Finally, Machin's identity

```math
\pi=16\arctan(1/5)-4\arctan(1/239)
```

follows from the tangent addition formula, with the resulting angle lying in the first quadrant. Enclose each arctangent by ten alternating series terms and its first omitted term. The resulting rational upper bound is less than $`355/113`$. Squaring positive numbers then gives

```math
2\pi<\frac{710}{113}
<\left(\frac{250663}{100000}\right)^2,
```

which proves the remaining part of (13). The exact checker reproduces (23), (25), this comparison, (16), (19), and the final positive fraction (21).

### `LEAN_RATIONAL_CERTIFICATE.md`

# Kovalev exact rational certificate

Scope: the finite rational comparisons in sections 3–5 of the written proof, not the Gaussian, Bessel, or Hardy-norm arguments.

- Source: `lean/Conjectures/KovalevRationalCertificate.lean`
- SHA-256: `00794299efcd7355f8c1ed71bb2f2cb98184a231bb81c475fe0cf9000dfc957a`
- Lean: 4.35.0, commit eb6cafb7290e8bd5f2937522d8d804f58f02bafc, Release
- Command from `lean/`: `lean -DwarningAsError=true Conjectures/KovalevRationalCertificate.lean`
- Result: exit 0, no warnings or errors.
- All 13 endpoint theorem declarations were audited using `#print axioms`: 12 depend only on `propext`, `Classical.choice`, and `Quot.sound`; `dimension_threshold` has no axioms.
- Rational decisions use kernel reduction (`decide +kernel`); no `native_decide`, `sorry`, `admit` or new axioms.

The source was checked in an isolated Lean installation with the Init import closure. Full project build and independent stock-kernel replay of a built module were not run. No full verification status change is justified.

### `SOURCES.md`

# Sources and reading record

Checked on 21 November 2026.

## Original conjecture

Leonid V. Kovalev, *Hardy-type norms of matrices*, [arXiv:2607.17373v1](https://arxiv.org/abs/2607.17373), 19 July 2026. Conjecture 6.1 is on printed page 9. Equations (1.1)–(1.2) define the normalized spherical norms; Section 6 defines the trace pairing and its dual norm. Equations (6.3) and (6.5) are the exact conjecture and constant used in this proof.

The full [primary PDF](https://arxiv.org/pdf/2607.17373) was downloaded through public HTTP access and read locally. Its SHA-256 is

```text
5c6423b5bfa42808a1729f4d6aa40123b821e56b6b6cb18a6e5f22e0ac8f592c
```

The current arXiv abstract page was also retrieved directly. Its submission history lists only version 1, dated 19 July 2026, with no journal reference. The general browser text fetcher returned an access error for that abstract, so the successful direct primary retrieval, rather than the failed request, supports this version check. The primary PDF and HTML are reading artifacts and are not included in the repository package.

The statement quantifies over every real square matrix of every order greater than two. Its lower constant is fixed by a rank-two projection. A counterexample to either bound refutes the stated conjunction; the proof here refutes the lower bound in an explicit infinite family. It makes no claim about the separate upper bound.

## Closest primary antecedents

Leonid V. Kovalev and Xuerui Yang, *Near-isometric duality of Hardy norms with applications to harmonic mappings*, Journal of Mathematical Analysis and Applications 487 (2020), 124040, [DOI 10.1016/j.jmaa.2020.124040](https://doi.org/10.1016/j.jmaa.2020.124040), [arXiv:2001.09465](https://arxiv.org/abs/2001.09465).

The [university-hosted primary PDF](https://math.illinois.edu/system/files/2020-09/X.%20Yang-2.pdf) was read, including Theorem 1.2 and Section 5, printed pages 11–13. Its general-dimensional dual-unit-ball construction is an antecedent of the supporting-functional calculation in our proof. That basic construction is not claimed as new. The source computes three-dimensional projection examples and leaves the suggested general norm comparison unproved. It does not give the present counterfamily.

Ole Fredrik Brevig, Joaquim Ortega-Cerdà, and Kristian Seip, *A converse to the Schwarz lemma for planar harmonic maps*, Journal of Mathematical Analysis and Applications 497 (2021), 124908, [DOI 10.1016/j.jmaa.2020.124908](https://doi.org/10.1016/j.jmaa.2020.124908), [arXiv:2011.10967v2](https://arxiv.org/abs/2011.10967).

The [primary PDF](https://arxiv.org/pdf/2011.10967) was read, including Theorem 3 and its two-variable scope. It proves the sharp planar constant cited by the 2026 source. It does not prove or refute the proposed comparison in all higher orders.

Saif Eldeen Babiker and Shawgy Hussein, *A Focus on Near-Isometric Duality of Hardy Norms with Applications Corresponding to Harmonic Mappings*, Journal of Research in Applied Mathematics 10(12) (2024), 121–133, [DOI 10.35629/0743-1012121133](https://doi.org/10.35629/0743-1012121133).

The independent prior reviewer read the actual rendered [primary PDF](https://www.questjournals.org/jram/papers/v10-i12/1012121133.pdf), Section 5 on printed pages 130–133. The root reviewer separately inspected printed page 132. The review repeats the Kovalev–Yang dual-unit-ball characterization and the three-dimensional projection examples; it expressly leaves the general near-duality unproved. Its next corollary concerns two-by-two matrices. It supplies no earlier higher-dimensional comparison or counterexample. The PDF SHA-256 is `c3479753cfeb625d0b3ba35be0cd547f0ceb5513656b2ec68d80ef9e2567a5a9`.

## Classical formulas used in the proof

These official NIST formulas were opened and checked directly:

- [DLMF 10.32.9](https://dlmf.nist.gov/10.32.E9): the positive-axis hyperbolic integral for the modified Bessel function of the second kind.
- [DLMF 10.25.2](https://dlmf.nist.gov/10.25.E2): the convergent modified-Bessel power series, specialized to order zero.
- [DLMF 10.31.2](https://dlmf.nist.gov/10.31.E2): the order-zero second-kind expansion with harmonic numbers and Euler's constant.
- [DLMF 10.29.3](https://dlmf.nist.gov/10.29.E3): the derivative of the order-zero second-kind function is the negative order-one function.

All arguments here are positive real numbers, so the quoted formulas require no analytic continuation or branch choice. The Gaussian substitutions and their factors are derived in the proof. The bounds for Euler's constant, logarithms, the exponential, and pi are supplied directly by elementary series and integral comparisons. No tabulated numerical value of an expectation or special function is a premise.

## Current status audit

The independent [priority audit](PRIOR_AUDIT.md) records its exact scope, the older primary results, two-engine literature searches, global and repository issue searches, and direct archive checks. It passed without a located prior resolution. In addition, the analysis worker made the following checks:

- Global GitHub code search for the exact paper title returned two automated RSS files. The exact arXiv identifier returned those feeds and unrelated numerical or feed-data files, with no proof record among the seven results. Search indexing can lag and is not exhaustive evidence about newly posted work.
- The current repository's HISTORY file contained no matching Hardy-norm or Kovalev entry; issue searches found only this campaign's coordination and target reservation, plus an unrelated automated feed outside the repository.
- Fresh direct reads of `mxym/math` README.en, CONTENTS, SOLVED_PROBLEMS, RESEARCH, and RESEARCH_HISTORY found no matching title, identifier, or author/norm combination. Its nontruncated notes, preprints, and manuscripts trees were separately checked. The saved complete `xzwwwwww/math` tree has 28 entries and no matching target.
- The fetched Principia and nine Trure subtree inventories were screened for author, identifier, Hardy-duality, and matrix-norm paths. Those inventories are path screens, not a claim that every archived document was read.

A broader GitHub code query was noisy, and a later repository-specific code query received a shared rate-limit response. That failed query supplies no evidence. Subsequent full-content Principia, Trure, mxym, AFTD, and ArtificialZeng checks supersede the initial archive path screens; their coverage, findings, and limits are linked in [PRIOR_AUDIT.md](PRIOR_AUDIT.md). No complete citation-graph enumeration or guarantee against unpublished or unindexed prior work is claimed.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/KovalevRationalCertificate.lean` (3.5 KB)

```lean
import Init

/-!
Exact rational certificates for results/kovalev-hardy-duality/PROOF.md,
Sections 3--5.  The analytic estimates connecting these comparisons to
Gaussian moments and Hardy norms are not asserted here.
-/

namespace KovalevRationalCertificate
noncomputable section
set_option maxRecDepth 100000
set_option maxHeartbeats 0

def logLower (q : Rat) : Rat :=
  2 * ((List.range 10).foldl
    (fun s j => s + q ^ (2*j+1) / ((2*j+1 : Nat) : Rat)) 0)

def logUpper (q : Rat) : Rat :=
  logLower q + 2*q^21 / (21*(1-q*q))

def atanLower (q : Rat) : Rat :=
  (List.range 10).foldl
    (fun s j => s + (if j % 2 = 0 then 1 else -1) *
      q ^ (2*j+1) / ((2*j+1 : Nat) : Rat)) 0

def atanUpper (q : Rat) : Rat := atanLower q + q^21/21

def piLower : Rat := 16*atanLower (1/5) - 4*atanUpper (1/239)
def piUpper : Rat := 16*atanUpper (1/5) - 4*atanLower (1/239)
def log320Lower : Rat := 8*logLower (1/3) + logLower (1/9)
def log320Upper : Rat := 8*logUpper (1/3) + logUpper (1/9)
def log30Lower : Rat := 5*logLower (1/3) - logUpper (1/31)
def log30Upper : Rat := 5*logUpper (1/3) - logLower (1/31)
def h30 : Rat := (List.range 30).foldl (fun s j => s + 1 / ((j+1 : Nat) : Rat)) 0
def gammaLower : Rat := h30 - log30Upper - 1/60
def gammaUpper : Rat := h30 - log30Lower - 1/62

theorem pi_comparison : 3 < piLower ∧ piLower < piUpper ∧ piUpper < 355/113 := by decide +kernel
theorem log320_comparison : 721/125 < log320Lower ∧ log320Lower < log320Upper ∧ log320Upper < 5769/1000 := by decide +kernel
theorem gamma_comparison : 577/1000 < gammaLower ∧ gammaLower < gammaUpper ∧ gammaUpper < 289/500 := by decide +kernel

def lowerL : Rat := 519/100
def upperL : Rat := 649/125

theorem L_lower_comparison : lowerL < log320Lower - gammaUpper := by decide +kernel
theorem L_upper_comparison : log320Upper - gammaLower < upperL := by decide +kernel

def rootBound : Rat := 250663/100000
theorem root_comparison : 2*(355/113 : Rat) < rootBound^2 := by decide +kernel

def c : Rat := 1/40
def z : Rat := 1/160
def w : Rat := z*z/4
def i0Upper : Rat := 1/(1-w)
def i0PrimeUpper : Rat := 2*w/(z*(1-w)^2)
def sUpper : Rat := w/(1-w)^2
def sPrimeUpper : Rat := 2*w*(1+w)/(z*(1-w)^3)
def kDifferenceLower : Rat :=
  1/z - upperL*(i0Upper+i0PrimeUpper) - sUpper - sPrimeUpper

theorem k_difference_positive : 0 < kDifferenceLower := by decide +kernel

def aLower : Rat := c*(1+z)*kDifferenceLower/(2*rootBound)
def bLower : Rat := (1+z)*lowerL/rootBound
def a0 : Rat := 7767/10000
def b0 : Rat := 2083/1000

theorem a_comparison : 0 < a0 ∧ a0 < aLower := by decide +kernel
theorem b_comparison : 0 < b0 ∧ b0 < bLower := by decide +kernel
theorem dimension_threshold : (2*500000 : Nat) = 1000^2 := by decide

def factor : Rat := 1-1/1000
def vLower : Rat := (a0*a0+c*(factor*b0)^2)^2+2*a0^4
def gap : Rat := vLower - (355/113 : Rat)^2/8

theorem quartic_exact : vLower = 1974576784456084845603270321/1600000000000000000000000000 := by decide +kernel
theorem gap_exact : gap = 8370960719747393508158728849/20430400000000000000000000000000 := by decide +kernel
theorem gap_positive : 0 < gap := by decide +kernel

#print axioms pi_comparison
#print axioms log320_comparison
#print axioms gamma_comparison
#print axioms L_lower_comparison
#print axioms L_upper_comparison
#print axioms root_comparison
#print axioms k_difference_positive
#print axioms a_comparison
#print axioms b_comparison
#print axioms dimension_threshold
#print axioms quartic_exact
#print axioms gap_exact
#print axioms gap_positive
end
end KovalevRationalCertificate
```

