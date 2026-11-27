# 24. Chen–Kitaev–Zhang 记录数猜想

- **英文原名**: Chen–Kitaev–Zhang's record conjectures
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/chen-kitaev-zhang-records/`
- **Matched Lean Files**: `lean/Conjectures/CKZBridge.lean`

---

## 文字说明与证明

### `README.md`

# Chen–Kitaev–Zhang's record conjectures

[Catalogue](../../CONTENTS.md) · [Proof](PROOF.md) · [Sources](SOURCES.md) · [Independent audit](AUDIT.md)

## Result

The original Conjectures 1 and 3 in Chen, Kitaev and Zhang's *Distributions of statistics on separable permutations* hold in full.

For every length at least three, each of the four record distributions on separable permutations is unimodal with a maximum at two records. For every positive length, the right-maxima and left-minima distributions on reducible separable permutations are weakly decreasing from one record, as are the left-maxima and right-minima distributions on irreducible separable permutations.

The proof establishes three new coefficient comparisons and uses the credited, previously public all-index tail argument for Conjecture 2. The written proof reconstructs that argument and its exact certificates. Conjecture 2 adds no new resolution. The two source assertions are recorded together as one named result package.

## Review and priority

The complete written proof passed a separate internal mathematical audit. The [source audit](SOURCES.md) records both search engines, primary manuscripts, author records and public solution archives. No earlier resolution of Conjectures 1 or 3 was found in those sources. The publisher's complete typeset body and every citing paper were not exhaustively retrieved; the notes remain unrefereed and priority is subject to correction.

**Lean status:** complete for the stated Conjectures 1 and 3. [`CKZBridge.lean`](../../lean/Conjectures/CKZBridge.lean) proves the four actual record distributions are unimodal with a maximum at two for every length at least three, and the four stated reducible/irreducible distributions decrease from one at every positive length. The proof imports the credited [source-pinned trureturing Conjecture 2 and permutation decomposition](../../lean/Conjectures/CKZUpstream/PROVENANCE.md) and proves the remaining low-record inequalities with direct Pell certificates. Strict standalone compilation, a 1,132-theorem axiom audit and isolated stock-kernel replay passed; the combined repository gate is pending.

## Reproduce

From the repository root:

```bash
python3 results/chen-kitaev-zhang-records/verify.py
```

Only Python's standard library is required. The script checks all polynomial identities and sixteen certificates and regenerates [ckz_certificates.json](ckz_certificates.json). It also enumerates separable permutations through length eight to check the source conventions. Those finite rows are not the basis of the all-length theorem.

## Source

Joanna N. Chen, Sergey Kitaev and Philip B. Zhang, *Distributions of statistics on separable permutations*, Discrete Applied Mathematics 355 (2024), 169–179, [doi:10.1016/j.dam.2024.05.004](https://doi.org/10.1016/j.dam.2024.05.004), [author manuscript](https://arxiv.org/html/2404.18517v1), original Conjectures 1 and 3.

Research and review: [issue 157](https://github.com/1337isnot1337/solved-conjectures/issues/157).

### `PROOF.md`

# Chen–Kitaev–Zhang's record conjectures

Date: 21 November 2026. Status: complete proposed proof of Conjectures 1 and 3, independently checked within this research campaign; external review remains open. The bounded priority audit is recorded separately.

## Statement and attribution

Chen, Kitaev and Zhang, *Distributions of statistics on separable permutations*, Discrete Applied Mathematics 355 (2024), 169–179, DOI [10.1016/j.dam.2024.05.004](https://doi.org/10.1016/j.dam.2024.05.004), conclude with three conjectures. The [author manuscript](https://arxiv.org/html/2404.18517v1) specifies the following two targets.

1. For every length at least three, each of the four record-count distributions on separable permutations is unimodal with a maximum at two records.
2. On reducible separable permutations, the right-maxima and left-minima distributions are weakly decreasing from one record. The same holds for left maxima and right minima on irreducible separable permutations, at every positive length.

These are Conjectures 1 and 3, respectively. “Irreducible” means indecomposable under direct sum; the singleton is irreducible, and the empty permutation belongs to neither positive class. Records are strict and unshifted.

The proof below supplies the missing comparisons involving one, two and three records, and combines them with the all-index declining tail used in the previously public proof of Conjecture 2. That tail method is due to the [trureturing project](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/Blueprint/D5/S1/Words/Patterns/Separable/RecordAllIndex.md). Its [ordinary-mathematics manuscript](https://github.com/the-omega-institute/trureturing-source-theories/blob/2a39da5107abbfa3a72cc883486dbc15a15994a1/docs/develop/theory/SEPARABLE_SIGNED_RECORD_WEIGHTS.md), especially Theorems 7.2, 8.2 and 8.3, gives the complete argument. Sections 3–5 reconstruct that argument, with independently regenerated exact certificates, so the present proof can be checked without trusting a claim about a formal build. No new credit is claimed for Conjecture 2 or its Newton-kernel method. No Lean work is performed here.

The current literature audit found no earlier complete statement of Conjecture 1 or 3 in the inspected material. This remains a bounded priority finding; see the separate source audit.

## 1. Generating functions from the actual permutation classes

Let $`R(t)`$ count nonempty separable permutations by length. Every nontrivial separable permutation is decomposable under exactly one of direct sum and skew sum. Complementation interchanges these two types. The unique decomposition into direct-indecomposable components consequently gives

```math
R=t+tR+R^2,
\qquad
t(1+R)=R(1-R).
```

Write $`r_n=[t^n]R`$. Thus $`r_0=0`$, $`r_1=1`$, $`r_2=2`$, and $`r_{n+1}\ge r_n>0`$ for every $`n\ge1`$, either from the displayed equation or by adjoining a final largest entry.

Let $`F(t,z)`$ count all nonempty separable permutations by length and number of right maxima. Let $`J(t,z)`$ count the direct-indecomposable ones. Only the last direct-sum component contributes right maxima, so

```math
F=(1+R)J.
```

Let $`K(t,z)`$ count skew-indecomposable separable permutations. Their skew decomposition adds record counts, while a nontrivial skew-indecomposable separable permutation is direct-decomposable. Therefore

```math
K=tz+RJ,
\qquad
F=\frac{K}{1-K}.
```

Eliminating $`F,K`$ gives the source-faithful quadratic

```math
J=tz+tz(1+R)J+R(1+R)J^2.                 \tag{1}
```

Equivalently, with $`q=R/(1+R)=(R+t)/2`$,

```math
\frac{F}{1+F}=tz+qF.                    \tag{2}
```

The series $`q`$ has nonnegative coefficients. If $`F_k=[z^k]F`$, coefficient extraction yields

```math
F_1=t(1+R),\qquad
F_2=t^2(1+R)^3,\qquad
F_3=t^3(1+R)^4(1+2R).                  \tag{3}
```

For the Conjecture 3 classes, let $`H=tz+RJ`$. Its first record coefficient is $`H_1=F_1`$, and

```math
H_k=qF_k\quad(k\ge2).                  \tag{4}
```

The reducible-right-maxima series is $`H-tz`$. Reverse-complement preserves direct decomposability and exchanges right maxima with left minima. Reversal exchanges the direct and skew types at lengths at least two and exchanges right with left maxima. Inversion preserves the direct type and exchanges left maxima with right minima. Consequently the four Conjecture 3 distributions are precisely $`H`$ or $`H-tz`$, with the singleton correction stated above. Reverse and complement give equality of all four unrestricted record distributions.

## 2. The three missing low-record comparisons

We prove

```math
[t^n](F_2-F_1)>0 \quad(n\ge3),         \tag{5}
```

```math
F_2-F_3\succeq0,
\qquad
H_1-H_2\succeq0.                       \tag{6}
```

Here $`A\succeq0`$ means that every coefficient of $`A`$ is nonnegative.

The Schröder recurrence, obtained by differentiating the quadratic for $`R`$, is

```math
nr_n=(6n-9)r_{n-1}-(n-3)r_{n-2}
\quad(n\ge3).                          \tag{7}
```

Reducing (3) modulo $`R^2=(1-t)R-t`$ gives, beyond the indicated initial terms,

```math
[t^n](F_2-F_1)
=r_{n-4}-6r_{n-3}+7r_{n-2}-r_{n-1}
\quad(n\ge5),
```

```math
[t^n](F_2-F_3)
=-2r_{n-7}+23r_{n-6}-87r_{n-5}
 +122r_{n-4}-53r_{n-3}+7r_{n-2}
\quad(n\ge8),
```

```math
[t^n](H_1-H_2)
=-r_{n-4}+5r_{n-3}-4r_{n-2}+r_{n-1}
\quad(n\ge5).
```

Apply (7) repeatedly. Each expression is

```math
\frac{A(m)r_{m+1}+B(m)r_m}{D(m)},       \tag{8}
```

with the following exact polynomials.

| Difference | $`m`$ | $`D(m)`$ | $`A(m)`$ | $`B(m)`$ |
| --- | --- | --- | --- | --- |
| $`F_2-F_1`$ | $`n-4`$ | $`(m+2)(m+3)`$ | $`m(m+47)`$ | $`-6(m-3)`$ |
| $`F_2-F_3`$ | $`n-7`$ | $`(m+2)(m+3)(m+4)(m+5)`$ | $`1282m^4+4637m^3+13106m^2+11515m+4740`$ | $`-220m^4-467m^3-1232m^2+779m+420`$ |
| $`H_1-H_2`$ | $`n-4`$ | $`(m+2)(m+3)`$ | $`16m^2+11m+21`$ | $`-3m^2-9`$ |

For every $`m\ge1`$, both $`A(m)`$ and $`A(m)+B(m)`$ are positive. In the middle row their sum is

```math
1062m^4+4170m^3+11874m^2+12294m+5160.
```

In the first and third rows the sums are $`m^2+41m+18`$ and $`13m^2+11m+12`$, respectively. Thus the numerator of (8) is

```math
A(m)(r_{m+1}-r_m)+(A(m)+B(m))r_m>0.
```

The remaining coefficients, obtained directly from the quadratic, are:

| Series | Indices | Coefficients |
| --- | --- | --- |
| $`F_2-F_1`$ | $`0,1,2,3,4`$ | $`0,-1,0,1,3`$ |
| $`F_2-F_3`$ | $`0,1,2,3,4,5,6,7`$ | $`0,0,1,2,3,5,12,43`$ |
| $`H_1-H_2`$ | $`0,1,2,3,4`$ | $`0,1,1,1,2`$ |

This proves (5) and (6). These are uniform inequalities over all lengths. The recurrence reductions in (8) are symbolic polynomial identities, not an extrapolation from these initial values.

## 3. A self-contained version of the known declining tail

This section and the next two reconstruct the prior trureturing argument cited above. The needed conclusion is

```math
J_k-J_{k+1}\succeq0\quad(k\ge3),        \tag{9}
```

where $`J_k=[z^k]J`$.

Use an independent variable $`u`$ and set

```math
a=u(3+2u),\quad b=u(1+u)^3,
\quad c=4b-a^2=u(4+3u).
```

Define polynomials $`T_r(u)`$ by the Motzkin generating function

```math
M(v)=1+avM(v)+bv^2M(v)^2
       =\sum_{r\ge0}T_r(u)v^r.
```

They have the explicit nonnegative-coefficient expression

```math
T_r(u)=\sum_{j=0}^{\lfloor r/2\rfloor}
\frac1{j+1}\binom{2j}{j}\binom r{2j}
a^{r-2j}b^j.                            \tag{10}
```

Differentiating the quadratic and eliminating $`M^2`$ gives

```math
v(1-2av-cv^2)M'(v)+(2-3av-cv^2)M(v)=2.
```

Comparing coefficients proves, for every $`r\ge0`$,

```math
(r+4)T_{r+2}=(2r+5)aT_{r+1}+(r+1)cT_r.
                                                        \tag{11}
```

Let

```math
G_r(u)=(1+u)^2(T_r+T_{r+1})
 -u(1-u)(1+u)(T_r+2T_{r+1}+T_{r+2}).      \tag{12}
```

The key coefficient sign law is

```math
G_r(R(t))\succeq0\quad\text{for every }r\ge0.             \tag{13}
```

## 4. Exact certificates for the sign law

For any polynomial $`f(u)`$ define

```math
V_f(u)=\frac{(1+u)^2f'(u)}{1-2u-u^2}.
```

Differentiating $`t(1+R)=R(1-R)`$ gives

```math
R'(t)=\frac{(1+R)^2}{1-2R-R^2}.
```

Hence $`V_f\succeq0`$ and $`f(0)\ge0`$ imply $`f(R)\succeq0`$: the derivative of $`f(R)`$ is the composition $`V_f(R)`$, and integration divides its nonnegative coefficients by positive integers.

This test has a finite exact certificate. Write $`N_f=(1+u)^2f'(u)=\sum_{j=0}^d p_ju^j`$. Set $`v_{-1}=v_{-2}=0`$ and

```math
v_j=p_j+2v_{j-1}+v_{j-2}\quad(0\le j\le d).
```

If these $`d+1`$ integers are nonnegative, all subsequent coefficients of $`V_f`$ are nonnegative by the recurrence $`v_j=2v_{j-1}+v_{j-2}`$.

Put

```math
E_1=(1+u)^2(1-u-2u^2+3u^3),
\qquad
E_2=(1+u)^2(1-2u-2u^2+4u^3).
```

Apply the certificate to the following sixteen explicitly specified polynomials. The complete coefficient lists and prefixes are in `ckz_certificates.json`; the table records the degree, the minimum of the entire checked prefix, and its final two coefficients. Formula (10) specifies each polynomial exactly.

| $`f`$ | Degree | Prefix minimum | Final two prefix coefficients |
| --- | ---: | ---: | --- |
| $`G_0`$ | 7 | 4 | 2224, 5372 |
| $`G_1`$ | 9 | 4 | 65048, 157044 |
| $`G_2`$ | 11 | 1 | 1396800, 3372180 |
| $`G_3`$ | 13 | 0 | 28929352, 69841644 |
| $`G_4`$ | 15 | 0 | 595325008, 1437241724 |
| $`G_5`$ | 17 | 0 | 12268912216, 29619774292 |
| $`G_6`$ | 19 | 0 | 253749072288, 612604451796 |
| $`G_7`$ | 21 | 0 | 5268900164232, 12720250235340 |
| $`G_8`$ | 23 | 0 | 109820457718256, 265130038449532 |
| $`G_9`$ | 25 | 0 | 2296951016145560, 5545330295285428 |
| $`G_{10}`$ | 27 | 0 | 48191416390935808, 116344371040966548 |
| $`G_{11}`$ | 29 | 0 | 1013887358943381960, 2447740612679751468 |
| $`E_1T_1`$ | 7 | 3 | 2252, 5440 |
| $`E_1T_2`$ | 9 | 1 | 70668, 170612 |
| $`E_2T_{13}`$ | 31 | 0 | 5530646749767915772, 13352162391984380168 |
| $`E_2T_{14}`$ | 33 | 0 | 122941413579146512220, 296806828040095303908 |

Their constant terms are nonnegative. Consequently (13) holds for $`0\le r\le11`$. Recurrence (11), after multiplication by $`E_1`$ or $`E_2`$ and substitution $`u=R(t)`$, propagates the last four certificates to

```math
E_1(R)T_r(R)\succeq0\quad(r\ge1),
\qquad
E_2(R)T_r(R)\succeq0\quad(r\ge13).
```

There is no sign loss in this induction: $`a(R)`$ and $`c(R)`$ have nonnegative coefficients and all scalar factors in (11) are positive.

Substitution of (11) in (12) gives the exact identity

```math
(r+4)G_r=(r+4)(E_1T_r+E_2T_{r+1})
 +3u(1-u)(1+u)(cT_r+aT_{r+1}).          \tag{14}
```

For $`r\ge12`$, the first two terms are nonnegative after composition. The remaining factor obeys

```math
R(1-R)(1+R)=t(1+R)^2\succeq0,
```

and $`T_r,a,c`$ all have nonnegative coefficients. Therefore (14) proves (13) for every remaining index. This is an unbounded induction; its sixteen certificates do not impose a cutoff on the conjectures.

## 5. Returning from the kernels to actual record counts

Let $`B(v)=(1-v)^{-1}M(v/(1-v))`$. Its coefficient at $`v^m`$ is

```math
\sum_{r=0}^m\binom mrT_r(u),
```

and it satisfies $`B=1+(1+a)vB+bv^2B^2`$. Direct substitution shows that

```math
L(v,u)=v+v^2(1+u)^2B(v)
```

is the unique zero-constant-term solution of

```math
L=v+v(1+u)L+u(1+u)L^2.
```

Comparing with the actual quadratic (1) gives $`J(t,z)=L(tz,R(t))`$, and hence

```math
J_{m+2}=t^{m+2}(1+R)^2
\sum_{r=0}^m\binom mrT_r(R).            \tag{15}
```

Apply Pascal's identity twice to the adjacent rows in (15), and use $`t(1+R)^2=R(1-R)(1+R)`$. For every $`m\ge0`$ this gives

```math
J_{m+3}-J_{m+4}
=t^{m+3}\sum_{r=0}^m\binom mrG_r(R).   \tag{16}
```

The sign law (13) proves (9), with no omitted class-identification assumption or low-length exception.

## 6. Completion of the two conjectures

Since $`F=(1+R)J`$, equation (9) proves $`F_k-F_{k+1}\succeq0`$ for every $`k\ge3`$. Section 2 proves the $`k=2`$ comparison and the rise from one to two at every length at least three. Thus

```math
[t^n]F_1\le[t^n]F_2\ge[t^n]F_3\ge[t^n]F_4\ge\cdots
\quad(n\ge3).
```

The first inequality is strict. Equidistribution under reversal and complementation proves Conjecture 1 for all four record statistics.

For $`k\ge2`$, equations (4) and the just-proved tail imply

```math
H_k-H_{k+1}=q(F_k-F_{k+1})\succeq0.
```

Section 2 supplies $`H_1-H_2\succeq0`$. The series $`H-tz`$ has the same rows at lengths at least two; its length-one row is zero and is also weakly decreasing. The exact class transports in Section 1 now prove Conjecture 3, including its singleton convention.

## Reproduction and scope of checks

Run `python3 verify.py` in the directory containing the script. Only Python's standard library is required. It regenerates all sixteen certificates, checks their complete nonnegative prefixes and their exact polynomial remainder identities, verifies the universal reduction (14), and checks the three low-record identities symbolically in the variable $`m`$. As a separate convention check, it enumerates the actual separable permutations through length eight and compares the record distributions with the displayed generating functions.

The mathematical argument covers every permitted length and record count. Enumeration through eight is a diagnostic check of the definitions; it is not the reason the all-length result holds. The exact certificate arithmetic is a finite component of the proof of the reused tail theorem. The work is unrefereed. The source audit in [SOURCES.md](SOURCES.md) records the prior-resolution search and its limits; it found no earlier resolution of Conjectures 1 and 3 in the searched sources.

### `SOURCES.md`

# Chen–Kitaev–Zhang source and priority audit

Checked on 21 November 2026. This records searched evidence and limits, not a certificate of worldwide priority.

## Original targets

- Joanna N. Chen, Sergey Kitaev and Philip B. Zhang, *Distributions of statistics on separable permutations*, Discrete Applied Mathematics 355 (2024), 169–179, DOI [10.1016/j.dam.2024.05.004](https://doi.org/10.1016/j.dam.2024.05.004).
- [arXiv:2404.18517v1 full text](https://arxiv.org/html/2404.18517v1), submitted 29 April 2024. Read definitions in Section 1, the single-statistic generating functions and class table in Theorem 5, and all three conjectures in Section 3. Conjecture 1 is the complete mode-two assertion for all four unrestricted record statistics at every length at least three. Conjecture 3 is the complete mode-one assertion for the indicated reducible/irreducible classes at every positive length.
- [Author-hosted manuscript](https://zhangbiaomath.github.io/papers/2024-dam-separable-perms.pdf). The definitions and concluding Conjectures 1–3 agree with the arXiv statement inspected. This is a nineteen-page author manuscript; it is not represented as the eleven-page publisher typesetting.
- [Strathclyde institutional record](https://strathprints.strath.ac.uk/89387/) and [publication record](https://pureportal.strath.ac.uk/en/publications/distributions-of-statistics-on-separable-permutations/) confirm journal metadata and link the submitted manuscript.
- [Publisher record](https://www.sciencedirect.com/science/article/pii/S0166218X24001860). Its exposed text identifies the same record-statistic project and concluding conjectures. The complete publisher version-of-record body was not independently retrieved.

The numbering refers to the original source's distinct conjectures, not to fixed-length cases. All counts use strict records, positive permutations avoiding both 2413 and 3142, and direct-sum indecomposability. The empty and singleton conventions are retained.

## Prior resolution that must be credited

Conjecture 2 is already publicly proved by the trureturing project. It cannot be counted as a new resolution in this campaign.

- [Public problem dossier](https://www.trureturing.org/research/chenkitaevzhang-2024-separable-record-peak-three/).
- [Exact mathematical summary at commit bba1aad31d92f0ac31774c3a7e7c04a3db945c56](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/Blueprint/D5/S1/Words/Patterns/Separable/RecordAllIndex.md).
- [Exact all-index proof source](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/D5/S1/Words/Patterns/Separable/RecordAllIndex.lean).
- [Exact Newton-kernel proof source](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/D5/S1/Words/Patterns/Separable/RecordNewtonPositivity.lean).
- [Newton-kernel mathematical summary](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/Blueprint/D5/S1/Words/Patterns/Separable/RecordNewtonPositivity.md).
- [First declining comparison](https://github.com/the-omega-institute/trureturing/blob/bba1aad31d92f0ac31774c3a7e7c04a3db945c56/Blueprint/D5/S1/Words/Patterns/Separable/RecordFirstDecline.md).
- [Complete ordinary-mathematics theory manuscript](https://github.com/the-omega-institute/trureturing-source-theories/blob/2a39da5107abbfa3a72cc883486dbc15a15994a1/docs/develop/theory/SEPARABLE_SIGNED_RECORD_WEIGHTS.md), Sections 1–8. The same content was last edited in the original repository at [commit 981ea68934acbc79c9b83e0b82046977c2bbd08c](https://github.com/the-omega-institute/trureturing/blob/981ea68934acbc79c9b83e0b82046977c2bbd08c/docs/develop/theory/SEPARABLE_SIGNED_RECORD_WEIGHTS.md) on 30 October 2026. It moved repositories on 19 November. The recovered October file and current file have the identical Git blob SHA `5d7a8103aa62a6db00d9f2d74c4881fcb2da9f74`.

The exact source files were read for their mathematics. No Lean installation, compilation, or formalization was performed. The present proof reconstructs the Motzkin recurrence, the sixteen positivity certificates, the propagation argument, and the binomial transform in ordinary mathematics and exact Python. These are reused prior work and are explicitly attributed, regardless of whether the previous project's formal-publication audit was complete.

The older [external issue 12664](https://github.com/the-omega-institute/trureturing/issues/12664) contains a stale partial-stage description. Its body alone cannot override the later explicit full theorem source. The theory manuscript initially returned 404 at its old live location; inspection of its commit history found the move and recovered the complete document. It was then read in full.

The recovered manuscript's Theorem 4.1 proves the irreducible-right-maxima comparison from two records to three. Theorem 6.2 proves the decline from three records to four in the four Conjecture 2 classes. Theorems 7.2 and 8.2 prove kernel positivity and identify every tail difference. Theorem 8.3 states the complete Conjecture 2 conclusion. None of these theorems gives the unrestricted comparison from one to two, the unrestricted comparison from two to three in the opposite direction, or the Conjecture 3 comparison from one to two. Its series called `q` is the present `R`; its series called `U` is the present `F`; its series called `R` is the present reducible series `H-tz`. Accounting for this different notation is necessary when checking whether a result is already present.

## Checks for an earlier Conjecture 1 or 3 resolution

Both web search engines were used for the exact article title; the full author list; hyphenated and Unicode forms of Chen–Kitaev–Zhang; separable record unimodality; peak one, peak two, and peak three; Conjecture 1 and Conjecture 3; and proof, proved, counterexample, and resolution variants. The search was repeated after the mathematical derivation.

The relevant additional records inspected were:

- [External Conjecture 1 issue 20489](https://github.com/the-omega-institute/trureturing/issues/20489). It is a preregistration of the complete mode-two statement. The live API returned no comments; the inspected issue body contains no proof or counterexample. It is evidence of another research attempt, not of a resolution and not of exclusive ownership.
- Searches of the external repository's issues for CKZ, separable records, Conjecture 1, and Conjecture 3. The substantive completed result located was Conjecture 2. The inspected `RecordAllIndex`, `RecordNewtonPositivity`, `RecordFirstDecline`, `RecordPeak`, and full signed-record theory files do not state the present Conjecture 1 or 3 conclusions or the three low-record recurrence reductions. Code searches in the moved source-theories repository combining separable with Conjecture 1 or Conjecture 3 returned respectively two unrelated files and no files. A search of the original separable-pattern code directory for record and peak located the same five prior C2 proof modules.
- [Philip B. Zhang's current bibliography](https://zhangbiaomath.github.io/research), which still links the original paper. The inspected bibliography did not list a follow-up settling these record conjectures.
- [MathDB's mode-two record entry](https://mathdb.com/p/362890/unimodality-conjecture-for-statistics-on-separable-permutati), which still lists the statement as open. This is a discovery aid only: its record says it has never been refreshed, so it is not decisive status evidence.
- Fu, Lin and Zeng, [*On two unimodal descent polynomials*](https://doi.org/10.1016/j.disc.2018.06.010), and the [current SymCat permutation-statistics page](https://www.symmetricfunctions.com/realRootedWords.htm). The separable descent polynomial and its real-rootedness concern a different statistic. A new proof of that already-addressed question is not being claimed here.

No earlier full Conjecture 1 or Conjecture 3 proof was located in this inspected scope. In particular, the prior Conjecture 2 theorem gives the tail from three records, while the present low-record reductions establish the additional comparisons required for the two remaining conjectures. This is a substantive deduction from credited prior work, rather than a relabeling of the identical earlier theorem.

## What remains uncertain

The complete publisher body, all citing bodies, and unpublished communications have not been exhaustively checked. A later discovery of an equivalent earlier argument must change the priority description and campaign count. An independent campaign agent has checked the generating functions, transports, sixteen exact certificates, universal identity, and symbolic low-record reductions; external mathematical review remains open. The correct current label is “complete proposed proof, internally audited, no earlier resolution located in the searched sources,” not an unconditional exclusive-priority claim.

## Campaign accounting

Conjecture 2 adds zero new resolutions. Conjectures 1 and 3 are two distinct fully quantified source statements proved together. Whether the collection counts them as two conjectures or one named research package is an editorial decision; they must not be split further by statistic or length. The repository records these two assertions together as one named result package.

## Same-day refresh of the external Conjecture 1 lead

A second direct audit on 21 November 2026 re-read the full body of [external issue 20489](https://github.com/the-omega-institute/trureturing/issues/20489). It was created on 22 October 2026 and last updated on 23 October; the live API again reports zero comments. It registers the complete original Conjecture 1 but supplies no mathematical proof, counterexample, or linked solution. The final append only corrects its administrative classification. This is the same preregistration already covered above, not new contrary priority evidence.

The current signed-record theory note at source-theories head [1f6b821a6bb9b16104a7b77e80618e25f3d426bf](https://github.com/the-omega-institute/trureturing-source-theories/blob/1f6b821a6bb9b16104a7b77e80618e25f3d426bf/docs/develop/theory/SEPARABLE_SIGNED_RECORD_WEIGHTS.md) still has blob `5d7a8103aa62a6db00d9f2d74c4881fcb2da9f74`, exactly the previously inspected October text. Its final Theorem 8.3 proves Conjecture 2. A direct listing of the current separable-pattern directory found the same record modules inspected in the first audit. Repository issue searches `CKZ in:title` and `separable record in:title` returned only issues 12664 and 20489. The separately flagged [issue 20336](https://github.com/the-omega-institute/trureturing/issues/20336) and its 30 comments concern an unrelated quantum LOCC/Gibbs problem; its uses of “separable” do not concern permutation records. None of this refresh supplies an earlier Conjecture 1 or 3 resolution. These are bounded checks, not a global absence certificate.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/CKZBridge.lean` (18.6 KB)

```lean
import Conjectures.CKZLowSeries
import Conjectures.CKZUpstream.D5.S1.Words.Patterns.Separable.RecordAllIndex

/-! Bridge the actual-permutation counts to the certified series. Several low-coefficient and cardinality arguments are adapted from the Apache-2.0 trureturing sources pinned in CKZUpstream/PROVENANCE.md. -/
set_option linter.unusedSimpArgs false

namespace CKZBridge
open D5.S1.Words.Patterns.Separable.RecordPeak
open D5.S1.Words.Patterns.Separable.ActualCardinality
open D5.S1.Words.Patterns.Separable.MinimumCutKernel
open D5.S1.Words.Patterns.Separable.CutFactorization
open D5.S1.Words.Patterns.Separable.RecordTransport
open D5.S1.Words.Patterns.Separable.RecordFirstDecline
open D5.S1.Words.Patterns.Separable.RecordAllIndex

theorem q_eq_map : q = PowerSeries.map (Int.castRingHom ℚ) CKZComposition.R := by
  ext n
  cases n with
  | zero => simp [q, CKZComposition.R_coeff, CKZ.schroder]
  | succ n =>
    have h := actual_schroder_cardinality.2.1 (n+1) (by omega)
    simp [q, PowerSeries.coeff_map, CKZComposition.R_coeff, CKZ.schroder, h]

noncomputable def F1q : PowerSeries ℚ := PowerSeries.X*(1+q)
noncomputable def F2q : PowerSeries ℚ := PowerSeries.X^2*(1+q)^3
noncomputable def F3q : PowerSeries ℚ := PowerSeries.X^3*(1+q)^4*(1+2*q)
noncomputable def H2q : PowerSeries ℚ := PowerSeries.X^2*q*(1+q)^2

theorem map_F1 : PowerSeries.map (Int.castRingHom ℚ) CKZLowSeries.F1 = F1q := by
  simp [CKZLowSeries.F1, CKZLowSeries.t, F1q, q_eq_map]

theorem map_F2 : PowerSeries.map (Int.castRingHom ℚ) CKZLowSeries.F2 = F2q := by
  simp [CKZLowSeries.F2, CKZLowSeries.t, F2q, q_eq_map]

theorem map_F3 : PowerSeries.map (Int.castRingHom ℚ) CKZLowSeries.F3 = F3q := by
  simp [CKZLowSeries.F3, CKZLowSeries.t, F3q, q_eq_map, map_ofNat]

theorem map_H2 : PowerSeries.map (Int.castRingHom ℚ) CKZLowSeries.H2 = H2q := by
  simp [CKZLowSeries.H2, CKZLowSeries.t, H2q, q_eq_map]

theorem low1_coeff (n : ℕ) (hn : n ≠ 1) : PowerSeries.coeff n F1q ≤ PowerSeries.coeff n F2q := by
  rw [← map_F1, ← map_F2, PowerSeries.coeff_map, PowerSeries.coeff_map]
  change ((PowerSeries.coeff n CKZLowSeries.F1 : ℤ) : ℚ) ≤ ((PowerSeries.coeff n CKZLowSeries.F2 : ℤ) : ℚ)
  exact_mod_cast CKZLowSeries.low1_coeff n hn

theorem low2_coeff (n : ℕ) : PowerSeries.coeff n F3q ≤ PowerSeries.coeff n F2q := by
  rw [← map_F3, ← map_F2, PowerSeries.coeff_map, PowerSeries.coeff_map]
  change ((PowerSeries.coeff n CKZLowSeries.F3 : ℤ) : ℚ) ≤ ((PowerSeries.coeff n CKZLowSeries.F2 : ℤ) : ℚ)
  exact_mod_cast CKZLowSeries.low2_coeff n

theorem low3_coeff (n : ℕ) : PowerSeries.coeff n H2q ≤ PowerSeries.coeff n F1q := by
  rw [← map_H2, ← map_F1, PowerSeries.coeff_map, PowerSeries.coeff_map]
  change ((PowerSeries.coeff n CKZLowSeries.H2 : ℤ) : ℚ) ≤ ((PowerSeries.coeff n CKZLowSeries.F1 : ℤ) : ℚ)
  exact_mod_cast CKZLowSeries.low3_coeff n

theorem J0 : PowerSeries.coeff 0 J = 0 := by
  change PowerSeries.coeff 0 (PowerSeries.mk (fun k => PowerSeries.mk (fun n =>
    if n = 0 then 0 else (signedCount false n k : ℚ)))) = 0
  simp only [PowerSeries.coeff_mk]
  apply PowerSeries.ext
  intro n
  simp only [PowerSeries.coeff_mk, map_zero]
  by_cases hn : n = 0
  · simp [hn]
  · have h := (actual_four_record_transports_and_rising.2.1 n (by omega)).1
    simp only [irreducibleCount, ite_eq_right hn] at h
    simp [hn, signedCount, h]

theorem normalizedJ : J =
      PowerSeries.C (PowerSeries.X : PowerSeries ℚ) * PowerSeries.X +
      PowerSeries.C (PowerSeries.X * (1+q)) * (PowerSeries.X * J) +
      PowerSeries.C (q * (1+q)) * J^2 := by
  calc
    J = z + z * (1 + PowerSeries.C q) * J + PowerSeries.C q * (1 + PowerSeries.C q) * J^2 :=
      actual_four_record_first_decline.2.2.1
    _ = _ := by simp only [map_mul, map_add, map_one, z]; ring

theorem J1 : PowerSeries.coeff 1 J = PowerSeries.X := by
  have h := congrArg (PowerSeries.coeff 1) normalizedJ
  simp only [map_add, PowerSeries.coeff_C_mul, PowerSeries.coeff_X,
    PowerSeries.coeff_succ_X_mul, J0, mul_zero] at h
  simp only [pow_two, PowerSeries.coeff_mul,
    Finset.Nat.sum_antidiagonal_eq_sum_range_succ_mk, Finset.sum_range_succ,
    Finset.sum_range_zero, Nat.zero_add, Nat.sub_zero, J0,
    zero_mul, add_zero, zero_add] at h
  have J0' : PowerSeries.constantCoeff J = 0 := by
    rw [← PowerSeries.coeff_zero_eq_constantCoeff_apply, J0]
  norm_num at h
  simpa [J0'] using h
theorem J2 : PowerSeries.coeff 2 J = PowerSeries.X^2 * (1+q)^2 := by
  have h := congrArg (PowerSeries.coeff 2) normalizedJ
  simp only [map_add, PowerSeries.coeff_C_mul, PowerSeries.coeff_X,
    show ¬(2 = 1) by omega, mul_zero,
    PowerSeries.coeff_succ_X_mul, J1] at h
  simp only [pow_two, PowerSeries.coeff_mul,
    Finset.Nat.sum_antidiagonal_eq_sum_range_succ_mk, Finset.sum_range_succ,
    Finset.sum_range_zero, Nat.zero_add, Nat.sub_zero, Nat.sub_self, J0, J1,
    zero_mul, mul_zero, add_zero, zero_add] at h
  norm_num at h
  rw [J1] at h
  linear_combination h
theorem J3 : PowerSeries.coeff 3 J = PowerSeries.X^3 * (1+q)^3 * (1+2*q) := by
  have h := congrArg (PowerSeries.coeff 3) normalizedJ
  simp only [map_add, PowerSeries.coeff_C_mul, PowerSeries.coeff_X,
    show ¬(3 = 1) by omega, ite_false, mul_zero,
    PowerSeries.coeff_succ_X_mul, J2] at h
  norm_num only [pow_two, PowerSeries.coeff_mul,
    Finset.Nat.sum_antidiagonal_eq_sum_range_succ_mk, Finset.sum_range_succ,
    Finset.sum_range_zero, Nat.zero_add, Nat.sub_zero, Nat.sub_self, J0, J1, J2,
    zero_mul, mul_zero, add_zero, zero_add] at h
  linear_combination h

theorem U_factor : U = PowerSeries.C (1+q) * J := by
  simpa only [map_add, map_one] using actual_four_record_first_decline.1

theorem U1 : PowerSeries.coeff 1 U = F1q := by
  rw [U_factor, PowerSeries.coeff_C_mul, J1]
  simp [F1q, mul_comm]

theorem U2 : PowerSeries.coeff 2 U = F2q := by
  rw [U_factor, PowerSeries.coeff_C_mul, J2]
  dsimp [F2q]
  ring

theorem U3 : PowerSeries.coeff 3 U = F3q := by
  rw [U_factor, PowerSeries.coeff_C_mul, J3]
  dsimp [F3q]
  ring

theorem proper2 : PowerSeries.coeff 2 R = H2q := by
  rw [actual_four_record_first_decline.2.1, PowerSeries.coeff_C_mul, J2]
  dsimp [H2q]
  ring

theorem coeff_U (n k : ℕ) (hn : n ≠ 0) :
    PowerSeries.coeff n (PowerSeries.coeff k U) = (allCount n k : ℚ) := by
  change PowerSeries.coeff n (PowerSeries.coeff k (PowerSeries.mk (fun j => PowerSeries.mk (fun d =>
    if d = 0 then 0 else (allCount d j : ℚ))))) = _
  simp [hn]

theorem coeff_proper (n k : ℕ) (hn : n ≠ 0) :
    PowerSeries.coeff n (PowerSeries.coeff k R) = (properCount false n k : ℚ) := by
  change PowerSeries.coeff n (PowerSeries.coeff k (PowerSeries.mk (fun j => PowerSeries.mk (fun d =>
    if d = 0 then 0 else (properCount false d j : ℚ))))) = _
  simp [hn]

theorem actual_low1 (n : ℕ) (hn : 2 ≤ n) : allCount n 1 ≤ allCount n 2 := by
  have h := low1_coeff n (by omega)
  rw [← U1, ← U2, coeff_U n 1 (by omega), coeff_U n 2 (by omega)] at h
  exact_mod_cast h

theorem actual_low2 (n : ℕ) (hn : 0 < n) : allCount n 3 ≤ allCount n 2 := by
  have h := low2_coeff n
  rw [← U3, ← U2, coeff_U n 3 (by omega), coeff_U n 2 (by omega)] at h
  exact_mod_cast h

theorem actual_low3 (n : ℕ) (hn : 0 < n) : properCount false n 2 ≤ allCount n 1 := by
  have h := low3_coeff n
  rw [← proper2, ← U1, coeff_proper n 2 (by omega), coeff_U n 1 (by omega)] at h
  exact_mod_cast h

theorem proper1 : PowerSeries.coeff 1 R = PowerSeries.X*q := by
  rw [actual_four_record_first_decline.2.1, PowerSeries.coeff_C_mul, J1]
  ring

theorem actual_one_counts (n : ℕ) (hn : 2 ≤ n) : allCount n 1 = properCount false n 1 := by
  have h : PowerSeries.coeff n (PowerSeries.coeff 1 U) =
      PowerSeries.coeff n (PowerSeries.coeff 1 R) := by
    rw [U1, proper1]
    simp only [F1q]
    have hx : PowerSeries.coeff n (PowerSeries.X : PowerSeries ℚ) = 0 := by
      rw [PowerSeries.coeff_X, ite_eq_right (by omega : n ≠ 1)]
    have e : (PowerSeries.X : PowerSeries ℚ) * (1+q) = PowerSeries.X + PowerSeries.X*q := by ring
    rw [e, map_add, hx, zero_add]
  rw [coeff_U n 1 (by omega), coeff_proper n 1 (by omega)] at h
  exact_mod_cast h

theorem actual_proper_first_decline (n : ℕ) (hn : 2 ≤ n) :
    properCount false n 2 ≤ properCount false n 1 := by
  rw [← actual_one_counts n hn]
  exact actual_low3 n (by omega)

def Nonneg (f : PowerSeries ℚ) : Prop := ∀ n, 0 ≤ PowerSeries.coeff n f

theorem nonneg_mul {f g : PowerSeries ℚ} (hf : Nonneg f) (hg : Nonneg g) : Nonneg (f*g) := by
  intro n
  rw [PowerSeries.coeff_mul]
  exact Finset.sum_nonneg fun ij _ => mul_nonneg (hf ij.1) (hg ij.2)

theorem q_nonneg : Nonneg q := by
  intro n
  rw [q_eq_map, PowerSeries.coeff_map, CKZComposition.R_coeff]
  change (0 : ℚ) ≤ ((CKZ.schroder n : ℕ) : ℚ)
  exact Nat.cast_nonneg _

theorem one_add_q_nonneg : Nonneg (1+q) := by
  intro n
  simp only [map_add]
  exact add_nonneg (by rw [PowerSeries.coeff_one]; split_ifs <;> norm_num) (q_nonneg n)

theorem J_difference_nonneg (k : ℕ) (hk : 3 ≤ k) :
    Nonneg (PowerSeries.coeff k J - PowerSeries.coeff (k+1) J) := by
  intro n
  simp only [map_sub]
  have coeff_J (j : ℕ) : PowerSeries.coeff n (PowerSeries.coeff j J) =
      if n = 0 then 0 else (signedCount false n j : ℚ) := by
    change PowerSeries.coeff n (PowerSeries.coeff j (PowerSeries.mk (fun k => PowerSeries.mk (fun d =>
      if d = 0 then 0 else (signedCount false d k : ℚ))))) = _
    simp
  rw [coeff_J, coeff_J]
  by_cases hn : n = 0
  · simp [hn]
  · have h := actual_rmax_decline n k hk
    simp only [irreducibleCount, ite_eq_right hn] at h
    simp only [ite_eq_right hn]
    have h' : (signedCount false n (k+1) : ℚ) ≤ signedCount false n k := by
      exact_mod_cast h
    linarith

theorem U_tail_nonneg (k : ℕ) (hk : 3 ≤ k) :
    Nonneg (PowerSeries.coeff k U - PowerSeries.coeff (k+1) U) := by
  rw [U_factor, PowerSeries.coeff_C_mul, PowerSeries.coeff_C_mul, ← mul_sub]
  exact nonneg_mul one_add_q_nonneg (J_difference_nonneg k hk)

theorem proper_tail_nonneg (k : ℕ) (hk : 3 ≤ k) :
    Nonneg (PowerSeries.coeff k R - PowerSeries.coeff (k+1) R) := by
  rw [actual_four_record_first_decline.2.1, PowerSeries.coeff_C_mul, PowerSeries.coeff_C_mul, ← mul_sub]
  exact nonneg_mul q_nonneg (J_difference_nonneg k hk)

theorem actual_all_tail (n k : ℕ) (hn : 0 < n) (hk : 3 ≤ k) :
    allCount n (k+1) ≤ allCount n k := by
  have h := U_tail_nonneg k hk n
  simp only [map_sub] at h
  rw [coeff_U n k (by omega), coeff_U n (k+1) (by omega)] at h
  exact_mod_cast (show (allCount n (k+1) : ℚ) ≤ allCount n k by linarith)

theorem actual_proper_tail (n k : ℕ) (hn : 0 < n) (hk : 3 ≤ k) :
    properCount false n (k+1) ≤ properCount false n k := by
  have h := proper_tail_nonneg k hk n
  simp only [map_sub] at h
  rw [coeff_proper n k (by omega), coeff_proper n (k+1) (by omega)] at h
  exact_mod_cast (show (properCount false n (k+1) : ℚ) ≤ properCount false n k by linarith)

theorem I0_nonneg : Nonneg I0 := by
  intro n
  simp only [I0, PowerSeries.coeff_mk]
  split_ifs <;> positivity

theorem proper_second_nonneg : Nonneg (PowerSeries.coeff 2 R - PowerSeries.coeff 3 R) := by
  rw [actual_four_record_first_decline.2.2.2.1]
  change Nonneg (PowerSeries.coeff 2 (PowerSeries.C I0 * U) - PowerSeries.coeff 3 (PowerSeries.C I0 * U))
  rw [PowerSeries.coeff_C_mul, PowerSeries.coeff_C_mul, U2, U3, ← mul_sub]
  apply nonneg_mul I0_nonneg
  intro n
  simp only [map_sub]
  have h := low2_coeff n
  linarith

theorem actual_proper_second_decline (n : ℕ) (hn : 0 < n) :
    properCount false n 3 ≤ properCount false n 2 := by
  have h := proper_second_nonneg n
  simp only [map_sub] at h
  rw [coeff_proper n 2 (by omega), coeff_proper n 3 (by omega)] at h
  exact_mod_cast (show (properCount false n 3 : ℚ) ≤ properCount false n 2 by linarith)

theorem partition (n k : ℕ) (stat : Equiv.Perm (Fin n) → ℕ) (hn : n ≠ 0) :
    allStatCount n stat k = irreducibleCount n stat k + reducibleCount n stat k := by
  classical
  simp only [irreducibleCount, reducibleCount, ite_eq_right hn]
  let sign := false
  let P (π : Avoider n) := HasProperCut sign π.val
  let F (π : Avoider n) := stat π.val = k
  let e : {π : Avoider n // F π} ≃
      {π : Indecomposable sign n // stat π.val.val = k} ⊕
      {π : ProperSigned sign n // stat π.val.val = k} :=
    (Equiv.sumCompl (fun π : {π : Avoider n // F π} => ¬P π.val)).symm.trans
      (Equiv.sumCongr
        { toFun := fun π => ⟨⟨π.val.val, π.property⟩, π.val.property⟩
          invFun := fun π => ⟨⟨π.val.val, π.property⟩, π.val.property⟩
          left_inv := fun _ => rfl
          right_inv := fun _ => rfl }
        { toFun := fun π => ⟨⟨π.val.val, not_not.mp π.property⟩, π.val.property⟩
          invFun := fun π => ⟨⟨π.val.val, π.property⟩, not_not.mpr π.val.property⟩
          left_inv := fun _ => rfl
          right_inv := fun _ => rfl })
  exact (Nat.card_congr e).trans Nat.card_sum

theorem other_equalities (n k : ℕ) (hn : 2 ≤ n) :
    reducibleCount n lmin k = properCount false n k ∧
    irreducibleCount n lmax k = properCount false n k ∧
    irreducibleCount n rmin k = properCount false n k := by
  have hsym := actual_four_record_transports_and_rising.2.2.2.2 n k
  have htrans := actual_four_record_transports_and_rising.1 n k
  simp only [show ¬(n = 1 ∧ k = 1) by omega, ite_false, add_zero] at htrans
  have pR := partition n k rmax (by omega)
  have pL := partition n k lmin (by omega)
  have pM := partition n k lmax (by omega)
  have pm := partition n k rmin (by omega)
  change allCount n k = irreducibleCount n rmax k + properCount false n k at pR
  rw [hsym.1] at pL
  rw [hsym.2.1] at pM
  rw [hsym.2.2] at pm
  omega

theorem actual_all_zero (n : ℕ) (hn : 0 < n) : allCount n 0 = 0 := by
  have h : PowerSeries.coeff 0 U = 0 := by rw [U_factor, PowerSeries.coeff_C_mul, J0, mul_zero]
  have h' := congrArg (PowerSeries.coeff n) h
  rw [coeff_U n 0 (by omega)] at h'
  simpa using h'

theorem all_right_maxima_unimodal (n : ℕ) (hn : 3 ≤ n) :
    (∀ k, k < 2 → allCount n k ≤ allCount n (k+1)) ∧
    (∀ k, 2 ≤ k → allCount n (k+1) ≤ allCount n k) := by
  constructor
  · intro k hk
    interval_cases k
    · rw [actual_all_zero n (by omega)]
      exact Nat.zero_le _
    · exact actual_low1 n (by omega)
  · intro k hk
    by_cases h : k = 2
    · subst k
      exact actual_low2 n (by omega)
    · exact actual_all_tail n k (by omega) (by omega)

theorem proper_right_maxima_decreasing (n : ℕ) (hn : 2 ≤ n) :
    ∀ k, 1 ≤ k → properCount false n (k+1) ≤ properCount false n k := by
  intro k hk
  by_cases h1 : k = 1
  · subst k
    exact actual_proper_first_decline n hn
  by_cases h2 : k = 2
  · subst k
    exact actual_proper_second_decline n (by omega)
  · exact actual_proper_tail n k (by omega) (by omega)

theorem four_records_unimodal (n : ℕ) (hn : 3 ≤ n) :
    (∀ k, k < 2 →
      allStatCount n rmax k ≤ allStatCount n rmax (k+1) ∧
      allStatCount n lmin k ≤ allStatCount n lmin (k+1) ∧
      allStatCount n lmax k ≤ allStatCount n lmax (k+1) ∧
      allStatCount n rmin k ≤ allStatCount n rmin (k+1)) ∧
    (∀ k, 2 ≤ k →
      allStatCount n rmax (k+1) ≤ allStatCount n rmax k ∧
      allStatCount n lmin (k+1) ≤ allStatCount n lmin k ∧
      allStatCount n lmax (k+1) ≤ allStatCount n lmax k ∧
      allStatCount n rmin (k+1) ≤ allStatCount n rmin k) := by
  have hr := all_right_maxima_unimodal n hn
  have hs (k : ℕ) := actual_four_record_transports_and_rising.2.2.2.2 n k
  constructor
  · intro k hk
    have h := hr.1 k hk
    change allCount n k ≤ allCount n (k+1) at h
    have e : allStatCount n rmax k = allCount n k := rfl
    have e' : allStatCount n rmax (k+1) = allCount n (k+1) := rfl
    rw [e, e', (hs k).1, (hs k).2.1, (hs k).2.2,
      (hs (k+1)).1, (hs (k+1)).2.1, (hs (k+1)).2.2]
    exact ⟨h,h,h,h⟩
  · intro k hk
    have h := hr.2 k hk
    have e : allStatCount n rmax k = allCount n k := rfl
    have e' : allStatCount n rmax (k+1) = allCount n (k+1) := rfl
    rw [e, e', (hs k).1, (hs k).2.1, (hs k).2.2,
      (hs (k+1)).1, (hs (k+1)).2.1, (hs (k+1)).2.2]
    exact ⟨h,h,h,h⟩

theorem four_class_decreasing_of_two (n : ℕ) (hn : 2 ≤ n) :
    ∀ k, 1 ≤ k →
      reducibleCount n rmax (k+1) ≤ reducibleCount n rmax k ∧
      reducibleCount n lmin (k+1) ≤ reducibleCount n lmin k ∧
      irreducibleCount n lmax (k+1) ≤ irreducibleCount n lmax k ∧
      irreducibleCount n rmin (k+1) ≤ irreducibleCount n rmin k := by
  intro k hk
  have h := proper_right_maxima_decreasing n hn k hk
  have eqs := other_equalities n k hn
  have eqs' := other_equalities n (k+1) hn
  change properCount false n (k+1) ≤ properCount false n k ∧ _
  rw [eqs.1, eqs.2.1, eqs.2.2, eqs'.1, eqs'.2.1, eqs'.2.2]
  exact ⟨h,h,h,h⟩

theorem singletonRecords (π : Equiv.Perm (Fin 1)) :
    rmax π = 1 ∧ lmin π = 1 ∧ lmax π = 1 ∧ rmin π = 1 := by
  have noComparison : ∀ i j : Fin 1, ¬i < j := by
    intro i j
    simp only [Fin.lt_def]
    omega
  have hr : ∀ i, IsRightMaximum π i := fun i j h => (noComparison i j h).elim
  have hl : ∀ i, IsLeftMinimum π i := fun i j h => (noComparison j i h).elim
  have hm : ∀ i, IsLeftMaximum π i := fun i j h => (noComparison j i h).elim
  have hn : ∀ i, IsRightMinimum π i := fun i j h => (noComparison i j h).elim
  simp [rmax, lmin, lmax, rmin, hr, hl, hm, hn]

theorem singleton_irreducible_tail (stat : Equiv.Perm (Fin 1) → ℕ)
    (hs : ∀ π, stat π = 1) (k : ℕ) (hk : 1 ≤ k) :
    irreducibleCount 1 stat (k+1) = 0 := by
  simp only [irreducibleCount, Nat.one_ne_zero, ite_false]
  have : IsEmpty {π : Indecomposable false 1 // stat π.val.val = k+1} :=
    ⟨fun π => by have h := hs π.val.val.val; rw [π.property] at h; omega⟩
  exact Nat.card_of_isEmpty

theorem singleton_reducible (stat : Equiv.Perm (Fin 1) → ℕ) (k : ℕ) :
    reducibleCount 1 stat k = 0 := by
  have : IsEmpty {π : ProperSigned false 1 // stat π.val.val = k} :=
    ⟨fun π => by obtain ⟨c, hp, hb, _⟩ := π.val.property; omega⟩
  exact Nat.card_of_isEmpty

theorem four_class_decreasing (n : ℕ) (hn : 0 < n) :
    ∀ k, 1 ≤ k →
      reducibleCount n rmax (k+1) ≤ reducibleCount n rmax k ∧
      reducibleCount n lmin (k+1) ≤ reducibleCount n lmin k ∧
      irreducibleCount n lmax (k+1) ≤ irreducibleCount n lmax k ∧
      irreducibleCount n rmin (k+1) ≤ irreducibleCount n rmin k := by
  by_cases h : n = 1
  · subst n
    intro k hk
    rw [singleton_reducible rmax (k+1), singleton_reducible lmin (k+1),
      singleton_irreducible_tail lmax (fun π => (singletonRecords π).2.2.1) k hk,
      singleton_irreducible_tail rmin (fun π => (singletonRecords π).2.2.2) k hk]
    exact ⟨Nat.zero_le _, Nat.zero_le _, Nat.zero_le _, Nat.zero_le _⟩
  · exact four_class_decreasing_of_two n (by omega)

end CKZBridge
```

