# 8. Ferreira–Simon Beta-Prime 猜想

- **英文原名**: Ferreira–Simon's conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/ferreira-simon-beta-prime/`
- **Matched Lean Files**: None

---

## 文字说明与证明

### `README.md`

# Ferreira–Simon's conjecture

Complete proposed proof of Conjecture 1 in *Convolution of beta prime distribution*: for every $`a>0`$ and $`0\lt b<1/2`$,

```math
B'_{a,b}+\widetilde B'_{a,b}
\overset{d}{=}
B'_{2a,b}\left(1+\sqrt{\frac{B_{a,1/2}}{B_{b,1/2-b}}}\right),
```

with independent random variables on each side. Here $`B`$ and $`B'`$ denote beta and beta-prime laws with the displayed shape parameters.

The proof evaluates the square-root factor's Mellin transform by a fractional linear substitution and the classical quadratic transformation DLMF 15.8.15. A beta integral and Euler's transformation then identify it with the convolution's Mellin transform. All parameters in the original statement are covered.

## Files

- [PROOF.md](PROOF.md): complete analytic proof, including the convolution formula, parameter domains, convergence, normalization constants, and uniqueness of the positive law.
- [SOURCES.md](SOURCES.md): exact source scope, prior-resolution search, known exclusions, and access limits.
- [ALGEBRA_REVIEW.md](ALGEBRA_REVIEW.md): independent audit of the full written proof.
- [ROOT_REVIEW.md](ROOT_REVIEW.md): second independent derivation and final source audit.
- [verify.py](verify.py): supplementary standard-library checker for 18 exact symbolic identities in formal parameters.

Run the algebra audit with

```text
python3 verify.py
```

It checks substitutions, convergence excesses, rising-factorial duplication, and gamma-product normalization. It performs no floating-point sampling and is not an essential component of the analytic proof.

## Status

The complete written proof passed two independent mathematical reviews. It is not Lean-formalized. The exact symbolic checker passed. The source audit found no earlier resolution of this identity in the examined material; its limits are stated in `SOURCES.md`. The research reservation and checkpoints are in [issue #200](https://github.com/1337isnot1337/solved-conjectures/issues/200).

The paper's complete-monotonicity equivalence and its Mills-ratio conjecture are separate previously refuted assertions. Neither is counted here, and consequences of this distribution identity are not counted separately.

### `PROOF.md`

# Ferreira–Simon's conjecture

Complete proposed proof of Conjecture 1 in Ferreira and Simon, *Convolution of beta prime distribution*, [arXiv:2108.09244v2](https://arxiv.org/pdf/2108.09244), printed page 20. The source and prior-resolution audit is separate.

## Statement

Write $`B_{p,q}`$ for a beta random variable with density

```math
\frac{t^{p-1}(1-t)^{q-1}}{\mathrm B(p,q)},\qquad 0\lt t<1,
```

and $`B'_{p,q}`$ for a beta-prime random variable with density

```math
\frac{\Gamma(p+q)}{\Gamma(p)\Gamma(q)}
\frac{x^{p-1}}{(1+x)^{p+q}},\qquad x>0.
```

Here $`\mathrm B(p,q)=\Gamma(p)\Gamma(q)/\Gamma(p+q)`$. All random variables multiplied, divided, or added on the same side of the following identity are independent.

**Theorem.** For every $`a>0`$ and $`0\lt b<1/2`$,

```math
B'_{a,b}+\widetilde B'_{a,b}
\overset{d}{=}
B'_{2a,b}
\left(1+\sqrt{\frac{B_{a,1/2}}{B_{b,1/2-b}}}\right).
\tag{1}
```

This is the complete parameter range of the source's Conjecture 1. The argument uses ordinary beta integrals, Euler's transformation, and the quadratic transformation [DLMF 15.8.15](https://dlmf.nist.gov/15.8.E15). No numerical certificate or finite-parameter restriction is involved.

## The Mellin transform of the sum

Put $`S=B'_{a,b}+\widetilde B'_{a,b}`$. Its Mellin transform, given in the source's Proposition 5, is

```math
\mathbb E S^s
=C_{a,b}(s)H_{a,b}(s),
\tag{2}
```

where

```math
C_{a,b}(s)
=\frac{2^{2a+s}\Gamma(a+b)^2\Gamma(2b-s)\Gamma(2a+s)}
{\Gamma(2a)\Gamma(b)^2\Gamma(2a+2b)},
\tag{3}
```

and

```math
H_{a,b}(s)
={}_3F_2\!\left(
\begin{matrix}a+s/2,\ a+(s+1)/2,\ 1/2\\
a+1/2,\ a+b+1/2\end{matrix};1\right).
\tag{4}
```

For completeness, the needed version of (2) follows directly as follows. Convolving the two beta-prime densities and then using $`z=4t(1-t)`$ on the two symmetric halves of the convolution integral gives

```math
f_S(x)=\frac{\Gamma(a+b)^2}{\Gamma(2a)\Gamma(b)^2}
\frac{x^{2a-1}}{(1+x)^{a+b}}
{}_2F_1\!\left(a+b,a;a+1/2;
-\frac{x^2}{4(1+x)}\right).
```

Pfaff's transformation, [DLMF 15.8.1](https://dlmf.nist.gov/15.8.E1), converts this to

```math
f_S(x)=\frac{\Gamma(a+b)^2}{\Gamma(2a)\Gamma(b)^2}
\frac{4^{a+b}x^{2a-1}}{(x+2)^{2a+2b}}
{}_2F_1\!\left(a+b,1/2;a+1/2;
\frac{x^2}{(x+2)^2}\right).
```

Consequently, after $`x=2y/(1-y)`$,

```math
\mathbb E S^s
=\frac{2^{2a+s}\Gamma(a+b)^2}{\Gamma(2a)\Gamma(b)^2}
\int_0^1 y^{2a+s-1}(1-y)^{2b-s-1}
{}_2F_1(a+b,1/2;a+1/2;y^2)\,dy.
```

For $`-2a\lt s<0`$, all series coefficients and integration weights are nonnegative. Tonelli's theorem and the beta integral give

```math
\int_0^1y^{2a+s+2n-1}(1-y)^{2b-s-1}\,dy
=\frac{\Gamma(2a+s+2n)\Gamma(2b-s)}
{\Gamma(2a+2b+2n)}.
```

The elementary duplication identity for rising factorials cancels the factor $`(a+b)_n`$ and gives (2)–(4). The resulting series converges since its excess is $`b-s>0`$. This also verifies finiteness in the interval used below.

## A conditional beta integral

Fix throughout this section

```math
-2a\lt s<0,
\qquad 0\lt b<1/2.
```

For $`0\lt u<1`$, define

```math
J_s(u)=\int_0^1
v^{2b-s-1}(1-v^2)^{-b-1/2}(u+v)^s\,dv.
```

The integral converges at both endpoints: $`2b-s>0`$ and $`1/2-b>0`$. Substitute

```math
v=\frac{1-y}{1+y},
\qquad x=\frac{1-u}{1+u}\in(0,1).
```

The powers of $`1+y`$ cancel exactly, leaving

```math
J_s(u)=2^{-2b}(1+u)^s
\int_0^1 y^{-b-1/2}(1-y)^{2b-s-1}(1-xy)^s\,dy.
\tag{5}
```

Euler's beta-integral representation therefore yields

```math
J_s(u)=2^{-2b}(1+u)^s
\mathrm B(1/2-b,2b-s)
{}_2F_1(-s,1/2-b;b+1/2-s;x).
\tag{6}
```

The denominator parameter here is exactly one plus the first numerator parameter minus the second. Thus DLMF 15.8.15 applies without analytic continuation or branch choices:

```math
{}_2F_1(A,B;1+A-B;x)
=(1+x)^{-A}
{}_2F_1\!\left(A/2,(A+1)/2;1+A-B;
\frac{4x}{(1+x)^2}\right),
\qquad |x|<1.
\tag{7}
```

Take $`A=-s`$ and $`B=1/2-b`$. The two elementary identities

```math
(1+u)(1+x)=2,
\qquad \frac{4x}{(1+x)^2}=1-u^2
```

turn (6) into

```math
J_s(u)=2^{s-2b}\mathrm B(1/2-b,2b-s)
{}_2F_1\!\left(-s/2,(1-s)/2;b+1/2-s;1-u^2\right).
\tag{8}
```

This is the step that evaluates the square-root mixture for arbitrary $`a`$.

## The Mellin transform of the proposed factor

Let $`U=B_{a,1/2}`$ and $`V=B_{b,1/2-b}`$ be independent, and put

```math
Q=1+\sqrt{U/V}.
```

Writing $`U=u^2`$ and $`V=v^2`$ in their density integrals gives

```math
\mathbb E Q^s
=\frac{4}{\mathrm B(a,1/2)\mathrm B(b,1/2-b)}
\int_0^1u^{2a-1}(1-u^2)^{-1/2}J_s(u)\,du.
\tag{9}
```

Insert (8), and then set $`t=1-u^2`$. The remaining integral is

```math
\frac12\int_0^1t^{-1/2}(1-t)^{a-1}
{}_2F_1\!\left(-s/2,(1-s)/2;b+1/2-s;t\right)dt
=\frac{\mathrm B(1/2,a)}2\,T_{a,b}(s),
```

where

```math
T_{a,b}(s)
={}_3F_2\!\left(
\begin{matrix}-s/2,\ (1-s)/2,\ 1/2\\
b+1/2-s,\ a+1/2\end{matrix};1\right).
\tag{10}
```

Every numerator parameter in this expansion is positive, so Tonelli again justifies termwise integration. Its excess is $`a+b>0`$. Combining constants in (9) gives the exact identity

```math
\mathbb E Q^s
=K_b(s)T_{a,b}(s),
\qquad
K_b(s)=\frac{2^{s-2b+1}\sqrt\pi\,\Gamma(2b-s)}
{\Gamma(b)\Gamma(b+1/2-s)}.
\tag{11}
```

Equivalently, by gamma duplication,

```math
K_b(s)=\frac{\Gamma(b-s/2)\Gamma(b+(1-s)/2)}
{\Gamma(b)\Gamma(b+1/2-s)}.
```

## Transforming the sum's hypergeometric factor

We next connect (4) and (10) directly, rather than invoking a table of generalized hypergeometric transformations. The beta-integral representation of (4) is

```math
H_{a,b}(s)=
\frac{1}{\mathrm B(1/2,a+b)}
\int_0^1t^{-1/2}(1-t)^{a+b-1}
{}_2F_1\!\left(a+s/2,a+(s+1)/2;a+1/2;t\right)dt.
```

Euler's transformation, also DLMF 15.8.1, gives

```math
{}_2F_1\!\left(a+s/2,a+(s+1)/2;a+1/2;t\right)
=(1-t)^{-a-s}
{}_2F_1\!\left((1-s)/2,-s/2;a+1/2;t\right).
```

Thus the outer weight becomes $`t^{-1/2}(1-t)^{b-s-1}`$. Expanding and integrating this positive series proves

```math
H_{a,b}(s)=
\frac{\mathrm B(1/2,b-s)}{\mathrm B(1/2,a+b)}
T_{a,b}(s)
=\frac{\Gamma(a+b+1/2)\Gamma(b-s)}
{\Gamma(a+b)\Gamma(b+1/2-s)}T_{a,b}(s).
\tag{12}
```

All beta parameters are positive in the chosen interval, and the final series has the already-checked positive excess $`a+b`$.

Gamma duplication now verifies

```math
C_{a,b}(s)
\frac{\Gamma(a+b+1/2)\Gamma(b-s)}
{\Gamma(a+b)\Gamma(b+1/2-s)}
=\frac{\Gamma(2a+s)\Gamma(b-s)}
{\Gamma(2a)\Gamma(b)}K_b(s).
\tag{13}
```

The first factor on the right is the Mellin transform of $`B'_{2a,b}`$. Equations (2), (11), (12), and (13) therefore show that, for every $`-2a\lt s<0`$,

```math
\mathbb E S^s
=\mathbb E(B'_{2a,b})^s\,\mathbb E Q^s
=\mathbb E(B'_{2a,b}Q)^s.
\tag{14}
```

## Uniqueness and completion

The negative-power interval in (14) determines the positive law. Explicitly, the Mellin transforms of both sides are holomorphic on the connected strip

```math
-2a<\mathop{\mathrm{Re}}s\lt b.
```

For the sum, finiteness of negative moments in this strip was shown above; positive moments below $`b`$ follow from the beta-prime density and the elementary bound on a positive power of a sum. For the product, the beta-prime factor has exactly this moment strip. The factor $`Q\geq1`$ has all negative moments, and for $`0\lt s\lt b`$,

```math
Q^s\leq C_s(1+V^{-s/2}),
```

whose expectation is finite since $`s/2\lt b`$. Moments at two interior strip endpoints dominate the transform on any closed substrip; a slightly larger closed substrip also dominates the powers of the logarithm needed for differentiation. This proves the asserted holomorphy.

The identity theorem extends (14) throughout that strip, including the imaginary axis. At $`s=it`$, the two transforms are the characteristic functions of $`\log S`$ and $`\log(B'_{2a,b}Q)`$. Uniqueness of characteristic functions proves (1). Since $`a>0`$ and $`0\lt b<1/2`$ were arbitrary, the entire conjecture follows. ∎

## Scope

This proof settles the stated beta-prime distribution identity. The nearby complete-monotonicity equivalence in the source's Conjecture 2 and the Mills-ratio assertion in Conjecture 3 are different statements with prior refutations; they are not included as additional results here. Consequences for complete monotonicity in the parameter range implied by (1) are consequences of this one identity, not separate counted conjectures.

### `SOURCES.md`

# Source and prior-resolution audit

Audit date: 2026-11-21. Exact target: Conjecture 1 in Ferreira and Simon, *Convolution of beta prime distribution*, the all-parameter beta-prime self-convolution identity. No earlier proof or disproof of that exact assertion was located in the material examined below. This is a bounded search report, not a guarantee about inaccessible or unindexed work.

## Exact source and classical ingredients

Rui A. C. Ferreira and Thomas Simon, [*Convolution of beta prime distribution*](https://arxiv.org/abs/2108.09244), arXiv:2108.09244v2, revised 19 May 2022; published in Transactions of the American Mathematical Society 376(2) (2023), 855–890, [DOI 10.1090/tran/8748](https://doi.org/10.1090/tran/8748).

The [complete v2 primary PDF](https://arxiv.org/pdf/2108.09244) was read at the definitions and independence conventions, Proposition 3, Proposition 5, Theorems A/B, Conjecture 1, its equivalent double-integral formulation, and the discussion after it. The source's full statement is $`a>0`$, $`0\lt b<1/2`$, with independent beta and beta-prime factors. The already-proved parameter curves are distinguished from the general conjecture. The proof here covers the complete general statement.

The source's latest arXiv version still contains the conjecture. The publisher PDF request returned HTTP 403, so the version of record was not inspected directly. Its bibliographic details were independently confirmed by the [University of Lisbon publication record](https://researchportal.ulisboa.pt/en/publications/convolution-of-beta-prime-distribution/) and the [coauthor's publication list](https://pro.univ-lille.fr/thomas-simon/publications). The readable primary target is explicitly the v2 statement; an inaccessible journal file is not represented as read.

The analytic identities used in the proof were checked in the primary NIST reference:

- [DLMF 15.8.15](https://dlmf.nist.gov/15.8.E15): the quadratic transformation with denominator parameter $`1+A-B`$. Its argument in the proof lies strictly between zero and one, so the stated disk condition is met.
- [DLMF 15.8.1](https://dlmf.nist.gov/15.8.E1): Pfaff's and Euler's transformations. All powers in the proof have positive real bases.
- [DLMF 15.6.1](https://dlmf.nist.gov/15.6.E1): Euler's beta integral, with positive integration parameters.
- Gamma duplication and the beta-function identity are classical normalization formulas. The supplementary verifier checks their use as exact formal gamma-product identities.

Proposition 5 of the source is also rederived in `PROOF.md`, so a miscopied source prefactor would not be a hidden premise. The proof's integral transform is a new application of classical identities to the conjecture; the classical transformations themselves are not claimed as new.

## Later papers and citation leads

| Primary source | Inspected scope | Relation to the target |
|---|---|---|
| Mao–Tian, [*Complete monotonicity of Laplace transform ratios: Density criteria for self-decomposability and additive decomposition*](https://arxiv.org/pdf/2611.24348), arXiv:2611.24348v1, 18 November 2026 | Abstract, introduction, and the full beta-prime application in Section 3, especially Theorem 3.2, Corollary 3.3, and Remark 3.2 | Establishes an additive decomposition in a restricted shape range. It does not establish the full multiplicative square-root identity. Its discussion calls the doubling-quotient result partial; this is nearby current literature, not proof of absence of another result. |
| Sakuma–Ueda, [*Generalized Meixner-type free gamma distributions: convolution formulas and potential correspondence*](https://arxiv.org/pdf/2508.15585), arXiv:2508.15585v1; [published full text](https://doi.org/10.4153/S0008414X25101831) | Both accessible primary versions; the beta-prime definitions, Section 6, and the source citation | Cites Ferreira–Simon for classical beta–gamma background and studies free-probability analogues. The printed Section 6 does not assert the classical independent self-convolution identity. |
| Baricz–Prabhu–Singh–Vijesh, [*Infinitely divisible modified Bessel distributions*](https://arxiv.org/pdf/2406.17721), v2 | Abstract, relevant beta-prime/Tricomi section, and all occurrences of its Ferreira–Simon citation | Uses ratios of Tricomi functions and infinite divisibility. Its cited Ferreira–Simon passage is Section 2 on parameter quotients, not a resolution of Conjecture 1. |
| Giraldi, [*A class of positive Fox H-functions*](https://arxiv.org/pdf/2502.10483), v1 | Introduction, result structure, and full-text searches for the source and convolution target | The accessible preprint concerns positivity obtained from Mellin convolutions, and contains no Ferreira–Simon citation or square-root self-convolution result. A later journal-version citation was a secondary lead; that later full text was not inspected, so it is not counted as checked negative evidence. |
| [Thomas Simon's current publication list](https://pro.univ-lille.fr/thomas-simon/publications) | Entire list, including the later Wright, Mittag–Leffler, and beta-weighted-operator titles | No listed title announces a resolution of the beta-prime identity. A title list alone is only a discovery check. |

The published source's Conjecture 2 would have a larger complete-monotonicity consequence if true. Its known refutation outside the conjectured parameter window neither refutes nor proves the distribution identity considered here.

## Explicitly excluded neighboring resolutions

Two public proof records cite the same original paper but settle different conjectures:

1. [Pudim APP-0077](https://github.com/pudim-project/pudim-ai-demo-zetalaw/blob/main/APPLICATIONS.md) disproves the necessity direction of the Tricomi complete-monotonicity window, the paper's Conjecture 2. Its complete application index and the corresponding polynomial proof were inspected. The examples use different Tricomi parameter values and do not resolve the beta-prime identity.
2. [trureturing issue #22716](https://github.com/the-omega-institute/trureturing/issues/22716) gives an analytic refutation of Conjecture 3, the direct-argument Gaussian Mills derivative quotient. Its full body and both comments were fetched and checked. Its source audit supplies citation leads, which were separately inspected where relevant above; it contains no proof of Conjecture 1.

Neither neighboring refutation is credited to this result. Likewise the repository's existing Ferreira–Simon Wright, stochastic-order, and diagonal Mittag–Leffler entries concern different papers and functions.

## Literature searches

Both available search engines were used. The stronger engine was used for recent searches. Queries used the full source title, arXiv identifier, both authors, beta-prime and beta prime spellings, self-convolution, square-root mixture, Mellin transform, proof, counterexample, resolution, and the numbered conjecture. Structural searches were included so that an older unnamed beta–gamma identity would not be missed solely because it was not labeled with the conjecturers' names.

Representative queries:

```text
"2108.09244" "Conjecture 1" proof
"Ferreira" "Simon" "conjecture" "beta-prime" identity
"Convolution of beta prime distribution" conjecture resolution
"beta prime" convolution "square root" factorization identity
"beta-prime" "Mellin" "conjecture" proof
"Ferreira" "Simon" "square root" beta conjecture
"beta prime" conjecture site:mathdb.com
"Ferreira" "Simon" site:principia-math.com
```

The returned exact discussions were the original paper and its mirrors. Other relevant results were the November 2026 partial decomposition paper and the distinct public Conjecture 2/3 refutations described above. No matching complete resolution was located. Broad aggregator pages and inaccessible full texts are not treated as inspected papers.

## Repository history and issue audit

The local repository's `HISTORY.md`, `research/`, `README.md`, and `CONTENTS.md` were searched for the author names, source identifier, and beta-prime/convolution variants. Hits were the different Wright and Mittag–Leffler entries, not this distribution identity.

Global GitHub issue searches used the exact source identifier and author/topic combinations. Relevant matches and their available comments were fetched, including:

| Repository issue | Comments inspected | Result |
|---|---:|---|
| solved-conjectures [#87](https://github.com/1337isnot1337/solved-conjectures/issues/87) | 17 | Broad-search false positive; no beta-prime target passage. |
| solved-conjectures [#100](https://github.com/1337isnot1337/solved-conjectures/issues/100) | 9 | Wright-function result and its audit. |
| solved-conjectures [#156](https://github.com/1337isnot1337/solved-conjectures/issues/156) | 39 at retrieval | Current coordination, including other Ferreira–Simon results and our own new reservation. Our own disclosures are excluded from prior-art evidence. |
| solved-conjectures [#164](https://github.com/1337isnot1337/solved-conjectures/issues/164) | 3 | Withdrawn reciprocal q-gamma result; no beta-prime proof. |
| solved-conjectures [#167](https://github.com/1337isnot1337/solved-conjectures/issues/167) | 1 | Sokal/Domb work and a pointer to the separate stochastic-order result. |
| solved-conjectures [#169](https://github.com/1337isnot1337/solved-conjectures/issues/169) | 4 | Withdrawn Hankel-product result; no beta-prime proof. |
| trureturing [#22716](https://github.com/the-omega-institute/trureturing/issues/22716) | 2 | Conjecture 3 only, as detailed above. |
| trureturing [#25199](https://github.com/the-omega-institute/trureturing/issues/25199) | 0 | Modified-Bessel ratio result; broad-search false positive. |
| arXMCP [#513](https://github.com/chris-dare-dev/arXMCP/issues/513) | 4 | Research tooling discussion; no exact target match. |

All listed comment collections were obtained completely at the reported retrieval counts. They were searched for the precise source, names, and target phrases; pertinent matches were read in context. This does not assert that unrelated passages are mathematical inputs.

## Public proof archive checks

The complete nontruncated local trees previously fetched for PrincipiaMathOrg and trureturing were searched for Ferreira, beta-prime, the source identifier, and convolution variants. These cover PrincipiaMathOrg/math-solutions and trureturing Problems, Blueprint S0, S1, S3 Analytic, S3 Zeros, S3 Combinatorics, S3 HilbertOperators, Evidence, and X_Frontier. No matching target path was found; unrelated convolution paths were excluded by their titles. This is a path audit, not a claim to have read every proof in those archives.

Additional archives were inspected:

- [xzwwwwww/math](https://github.com/xzwwwwww/math): current complete recursive tree, 28 entries; no matching target path.
- [10m-u/open-problems-catalog](https://github.com/10m-u/open-problems-catalog): complete recursive tree, 2033 entries; the complete analysis file and all three probability/stochastic-process files were fetched and searched, as was the Ferreira source index. No beta-prime identity entry or proof was found.
- [pudim-project/pudim-ai-demo-zetalaw](https://github.com/pudim-project/pudim-ai-demo-zetalaw): full application index checked, with the exact neighboring Conjecture 2 proof read and excluded as described above.

The shared GitHub code-search endpoint was rate-limited during this research period. No failed code query is counted as negative evidence. The searches and archive reads above use successful issue/file/tree retrievals.

## Assessment

The full identity is explicitly conjectural in the readable latest primary preprint. No exact earlier settlement was found in the completed searches, relevant later papers, historical repository discussions, or examined public archives. The new proof therefore passes the source checks performed so far, subject to the stated access and indexing limits. Correctness and priority are separate assessments; `ALGEBRA_REVIEW.md` records the independent mathematical review.

---

## 对应的 Lean 4 代码

_该猜想暂无 Lean 4 形式化代码。_
