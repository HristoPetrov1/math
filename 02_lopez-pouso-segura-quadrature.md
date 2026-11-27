# 2. López Pouso–Segura 求积节点猜想

- **英文原名**: López Pouso–Segura's node conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证 🟡）
- **Directory**: `results/lopez-pouso-segura-quadrature/`
- **Matched Lean Files**: `lean/Conjectures/LopezPousoSegura.lean`

---

## 文字说明与证明

### `README.md`

# López Pouso–Segura's node conjecture

The strict upper inequalities in published Conjectures 3 and 7 are false. One exact two-point Gauss–Legendre rule disproves both. For Conjecture 3, a controlled asymptotic expansion also proves failure at the smallest positive node for every sufficiently large even degree.

With $`\kappa=n+1/2`$, primary node $`x_i`$ and the source's secondary node $`z_i`$, the conjectured bound is
```math
\frac{x_i}{z_i}-1<\frac{\pi^2}{12\kappa^2}.
```
For $`n=2`$ the relevant ratio equals $`2/\sqrt3-1>1/7>\pi^2/75`$. For $`n=2m\to\infty`$, the stronger obstruction is
```math
\frac{x_{m+1}}{z_{m+1}}
=1+\frac{\pi^2}{12\kappa^2}
+\frac{\pi^4}{120\kappa^4}+O(\kappa^{-6}).
```
The positive fourth-order term rules out an eventual version of the exact upper bound. The leading asymptotic constant is unchanged.

Source: Óscar López Pouso and Javier Segura, *Uniform relations between the Gauss–Legendre nodes and weights*, Journal of Inequalities and Applications (2025), article 40, [published full text](https://link.springer.com/article/10.1186/s13660-025-03283-w), Sections 4.1 and 4.3.

- [Complete disproof](PROOF.md)
- [Independent mathematical audit](AUDIT.md)
- [Source and prior-resolution audit](SOURCES.md)
- [Research discussion, issue 184](https://github.com/1337isnot1337/solved-conjectures/issues/184)

The Legendre equation, weight formula, gamma-ratio asymptotics and prior general node/weight expansions are credited as existing mathematics. The contribution is their explicit contradiction to the published strict upper bounds. The two related assertions count as one package. The separate [Bessel-limit package](../lopez-pouso-segura-bessel/) concerns different limits and is compatible with this disproof.

Status: complete proposed disproof, independently reviewed internally; unrefereed. No earlier explicit refutation was found in the documented search. A related inaccessible full text remains an explicit priority-audit limit.

**Lean status:** partial.

The exact two-node disproof is checked in [`Conjectures.LopezPousoSegura`](../../lean/Conjectures/LopezPousoSegura.lean), including the roots, weights, cubic quadrature and both inequalities. Strict compilation and isolated kernel replay passed; the eventual-even-degree strengthening and combined repository gate remain pending.

### `PROOF.md`

# López Pouso–Segura's node and partial-moment conjectures

Complete proposed disproof, 21 November 2026. An independent mathematical review passed. The separate source audit records the prior searches and their explicit access limits. This work is unrefereed. The separate Bessel-limit assertions, Conjectures 2, 5, and 8, are not contradicted.

## 1. Exact source and scope

Óscar López Pouso and Javier Segura, *Uniform relations between the Gauss–Legendre nodes and weights*, Journal of Inequalities and Applications (2025), article 40, [published full text](https://link.springer.com/article/10.1186/s13660-025-03283-w), [arXiv:2305.19128](https://arxiv.org/abs/2305.19128).

Let $`x_1<\cdots<x_n`$ and $`w_1,\ldots,w_n`$ be the ordinary Gauss–Legendre nodes and weights on $`[-1,1]`$, and let $`\kappa=n+1/2`$. The source defines
```math
\bar z_0=-1,\qquad
\bar z_i=-1+\sum_{j=1}^i w_j,\qquad
z_i=\frac{\bar z_{i-1}+\bar z_i}{2},
\qquad
\alpha_i=-2\sum_{j=1}^i x_jw_j.
```
Published Conjecture 3 asserts, for the defined nonzero ratios,
```math
0<\frac{x_i}{z_i}-1<\frac{\pi^2}{12\kappa^2}.
\tag{1}
```
Published Conjecture 7 asserts, for the interior intermediate nodes,
```math
0<\frac{\alpha_i}{1-\bar z_i^2}-1
<\frac{\pi^2}{12\kappa^2}.
\tag{2}
```
The source also discusses asymptotic evidence and an optimal asymptotic constant. An asymptotic expansion with a remainder of unspecified sign does not imply either strict upper inequality. We disprove the displayed inequalities. In addition, we prove that (1) fails at the smallest positive node for every sufficiently large even degree. Thus the failure of (1) persists if its exact upper inequality is required only eventually in the degree.

## 2. Exact common counterexample

Take $`n=2`$. Then
```math
x_1=-\frac1{\sqrt3},\quad x_2=\frac1{\sqrt3},
\quad w_1=w_2=1,\quad \kappa=\frac52,
```
and consequently
```math
\bar z_1=0,\qquad z_2=\frac12,\qquad
\alpha_1=\frac2{\sqrt3}.
```
Both left-hand expressions in the proposed upper inequalities are therefore
```math
\frac{x_2}{z_2}-1
=\frac{\alpha_1}{1-\bar z_1^2}-1
=\frac2{\sqrt3}-1.
```
The elementary inequalities $`\sqrt3<7/4`$ and $`\pi<22/7`$ give the entirely exact certificate
```math
\frac2{\sqrt3}-1
>\frac17
=\frac{525}{3675}
>\frac{484}{3675}
>\frac{\pi^2}{75}
=\frac{\pi^2}{12\kappa^2}.
\tag{3}
```

For a self-contained check of the second elementary bound, polynomial division and integration give
```math
0<\int_0^1\frac{t^4(1-t)^4}{1+t^2}\,dt=\frac{22}{7}-\pi.
```

All quantities in (3) have nonzero denominators and the chosen index is within the source's intended interior range. This is not a counterexample arising from a central $`0/0`$ ratio or an endpoint convention.

Equations (1) and (2), with their stated strict upper bounds, are false.

## 3. Failure at arbitrarily large degrees

Here we establish the stronger asymptotic statement
```math
\frac{x_{m+1}}{z_{m+1}}
=1+\frac{\pi^2}{12\kappa^2}
+\frac{\pi^4}{120\kappa^4}
+O(\kappa^{-6}),
\qquad n=2m,\quad \kappa=2m+\frac12.
\tag{4}
```
The positive fourth-order term proves failure of (1) for all sufficiently large even $`n`$.

### 3.1 The central node and its exact weight

By symmetry, the total weight of the negative nodes is 1. Thus
```math
\bar z_m=0,\qquad z_{m+1}=\frac{w_{m+1}}2.
\tag{5}
```
Write $`x=x_{m+1}>0`$ and $`w=w_{m+1}`$. For the usual normalization $`P_n(1)=1`$, the exact Gauss–Legendre weight formula is
```math
w=\frac{2}{(1-x^2)P_n'(x)^2}.
\tag{6}
```
Set $`t=\arcsin x`$ and
```math
Y(t)=\sqrt{\cos t}\,P_n(\sin t).
```
The Legendre differential equation gives
```math
Y''(t)+\left(\kappa^2+\frac{1}{4\cos^2t}\right)Y(t)=0.
\tag{7}
```
At a zero $`t`$, one has
```math
Y'(t)=\cos^{3/2}t\,P_n'(x),
\qquad
\frac{2x}{w}=\tan t\,Y'(t)^2.
\tag{8}
```

### 3.2 A regular perturbation at the centre

Put $`\varepsilon=\kappa^{-2}`$ and $`u=\kappa t`$. For even $`n`$ define
```math
f_\varepsilon(u)
=\frac{\sqrt{\cos(u/\kappa)}\,P_n(\sin(u/\kappa))}
       {P_n(0)}.
```
Then
```math
f_\varepsilon''(u)+
\left(1+\frac{\varepsilon}{4}
       +\frac{\varepsilon^2u^2}{4}
       +O(\varepsilon^3)\right)f_\varepsilon(u)=0,
\qquad
f_\varepsilon(0)=1,\quad f_\varepsilon'(0)=0.
\tag{9}
```
The error is uniform with all required derivatives on any fixed bounded $`u`$ interval. More explicitly, the coefficient before expansion is
$`1+(\varepsilon/4)\sec^2(\sqrt\varepsilon u)`$; it is analytic in $`\varepsilon`$ near zero on such an interval. Standard analytic dependence for the initial-value problem, or the corresponding Volterra integral equation, therefore justifies the expansion and its uniform remainder below.

Write
```math
f_\varepsilon(u)=\cos u+\varepsilon f_1(u)
+\varepsilon^2f_2(u)+O(\varepsilon^3).
```
Coefficient comparison in (9) gives
```math
f_1(u)=-\frac{u\sin u}{8},
\qquad
f_2(u)=\int_0^u\sin(u-v)
\left(\frac{v\sin v}{32}-\frac{v^2\cos v}{4}\right)\,dv.
\tag{10}
```
Equivalently, the second coefficient has the explicit form
```math
f_2(u)=\frac9{128}(u\sin u-u^2\cos u)-\frac{u^3\sin u}{24}.
```
Let $`a=\pi/2`$. Elementary integration yields
```math
f_1(a)=-\frac a8,\qquad f_1'(a)=-\frac18,
\qquad f_1''(a)=\frac a8,
```
```math
f_2(a)=\frac{9a}{128}-\frac{a^3}{24},
\qquad
f_2'(a)=\frac9{128}-\frac{7a^2}{128}.
\tag{11}
```
Since $`\cos u`$ has a simple first positive zero at $`a`$, the implicit-function theorem gives a simple zero $`u_\varepsilon`$ near $`a`$. Uniform convergence before that zero shows that it is the first positive zero. Substituting (10)–(11) gives
```math
u_\varepsilon
=a-\frac a8\varepsilon+
\left(\frac{11a}{128}-\frac{a^3}{24}\right)\varepsilon^2
+O(\varepsilon^3),
\tag{12}
```
and
```math
f_\varepsilon'(u_\varepsilon)^2
=1+\frac{\varepsilon}{4}
+\frac{a^2-1}{8}\varepsilon^2+O(\varepsilon^3).
\tag{13}
```

### 3.3 The central normalization

The exact central value is
```math
P_{2m}(0)=(-1)^m\frac{\binom{2m}{m}}{4^m}
=(-1)^m\frac{\Gamma(m+1/2)}
                 {\sqrt\pi\,\Gamma(m+1)}.
```
The classical gamma-ratio expansion ([DLMF 5.11.8 and 5.11.13](https://dlmf.nist.gov/5.11)), with
$`m+1/2=\kappa/2+1/4`$ and $`m+1=\kappa/2+3/4`$, gives
```math
P_{2m}(0)^2
=\frac{2}{\pi\kappa}
\left(1-\frac{\varepsilon}{8}
+\frac{11\varepsilon^2}{128}+O(\varepsilon^3)\right).
\tag{14}
```
For clarity, the logarithm of the parenthesized factor is
$`-\varepsilon/8+5\varepsilon^2/64+O(\varepsilon^3)`$, so its exponential gives exactly the coefficient $`11/128`$ in (14). These expansions have ordinary remainder estimates along the positive real axis.

### 3.4 The resulting ratio

Equations (5), (8), and the definition of $`f_\varepsilon`$ imply
```math
\frac{x_{m+1}}{z_{m+1}}
=\frac{2x}{w}
=\tan(u_\varepsilon/\kappa)\,
 \kappa^2P_{2m}(0)^2 f_\varepsilon'(u_\varepsilon)^2.
\tag{15}
```
Multiplying (13) and (14), the relevant factor is
```math
1+\frac{\varepsilon}{8}
+\left(\frac{a^2}{8}-\frac9{128}\right)\varepsilon^2
+O(\varepsilon^3).
```
Also,
```math
\kappa\tan(u_\varepsilon/\kappa)
=a+\left(-\frac a8+\frac{a^3}{3}\right)\varepsilon
+\left(\frac{11a}{128}-\frac{a^3}{24}
       -\frac{a^3}{8}+\frac{2a^5}{15}\right)\varepsilon^2
+O(\varepsilon^3).
```
Using $`2a/\pi=1`$, the constant and quadratic-in-$`a`$ fourth-order correction terms cancel. Equation (15) becomes
```math
\frac{x_{m+1}}{z_{m+1}}
=1+\frac{a^2}{3}\varepsilon
+\frac{2a^4}{15}\varepsilon^2
+O(\varepsilon^3),
```
which is exactly (4).

In particular,
```math
\kappa^4\left(
\frac{x_{m+1}}{z_{m+1}}-1-\frac{\pi^2}{12\kappa^2}
\right)\longrightarrow\frac{\pi^4}{120}>0.
```
The exact upper bound in Conjecture 3 therefore fails for every sufficiently large even degree, at a specifically identified node.

## 4. What this does and does not settle

The exact inequalities in the published Conjectures 3 and 7 are disproved by (3). For Conjecture 3, (4) also rules out an eventual version of its exact upper inequality. We do not use a finite computation as evidence for an unrestricted theorem: the negative answer is the exact certificate (3), and the infinite family is justified by the differential equation and its controlled asymptotic expansion.

The leading asymptotic constant $`\pi^2/12`$ remains compatible with (4). Neither an $`O(\kappa^{-2})`$ estimate nor an expansion with an $`O(\kappa^{-4})`$ remainder is disproved. The source's Bessel-limit Conjectures 2, 5, and 8 concern different limits and can all be true while the strict finite-degree upper bounds fail.

The counterexample is one joint obstruction to the two related assertions, not two unrelated named results. The source audit records the checked prior literature and the limits of the negative search.


## 5. Existing asymptotic ingredients

The node and weight asymptotics themselves are classical inputs. In particular, Gil, Segura and Temme, *Fast and accurate computation of classical Gaussian quadratures*, [arXiv:2509.16716v2](https://arxiv.org/pdf/2509.16716), equation (2.9), printedp5, display the fourth- and sixth-order expansions, crediting the corresponding Riemann–Hilbert calculations of Opsomer and Huybrechs. At the smallest positive even-degree node, their auxiliary cotangent is $`O(\kappa^{-1})`$, so the two displayed normalization brackets agree through order $`\kappa^{-4}`$. Their quotient and the elementary tangent expansion therefore also imply (4).

The source article's first terms and the later general node/weight expansions are credited as prior mathematics. The proposed contribution here is the explicit contradiction to the two published strict upper inequalities, with an elementary exact witness and an all-large-even-degree obstruction. No earlier explicit refutation was found in the sources inspected; the separate literature audit states the search coverage and access limits. The differential-equation derivation above makes the particular sign and remainder needed for that contradiction independently checkable.

### `SOURCES.md`

# López Pouso–Segura's upper-bound conjectures: priority audit

Audit date: 2026-11-21. Scope: the strict upper bounds in published Conjectures 3 and 7, not the separate Bessel-sequence Conjectures 2, 5 and 8.

## Finding

The searches and direct readings below found no earlier explicit refutation of the two bounds and no earlier stated positive fourth-order correction for the central primary/secondary-node ratio. This is a bounded prior-art finding, not a guarantee of novelty. The full text of one closely related later article remains inaccessible, and global GitHub code searches were rate-limited after the archive-specific searches succeeded.

The underlying high-order asymptotic expansions of Legendre nodes and weights are prior results. In particular, the central-ratio correction can be deduced from the published expansions discussed below. The result should credit those ingredients and claim only the contradiction to the conjectured inequalities and the precise counterexample family.

## Source and exact scope

Óscar López Pouso and Javier Segura, *Uniform relations between the Gauss–Legendre nodes and weights*, Journal of Inequalities and Applications 2025, article 40, published 20 March 2025, DOI [10.1186/s13660-025-03283-w](https://doi.org/10.1186/s13660-025-03283-w).

- [Published full text](https://link.springer.com/article/10.1186/s13660-025-03283-w), Sections 4.1 and 4.3, Conjectures 3 and 7, and Remark 2.
- [arXiv source record](https://arxiv.org/abs/2305.19128), first submitted 30 May 2023, latest displayed version v3 dated 22 January 2025.
- [v3 PDF](https://arxiv.org/pdf/2305.19128), printed pages 12 and 15 for the two conjectures.

The final journal text and v3 PDF were read directly. Both impose strict upper bounds with constant pi squared divided by twelve and the shifted degree parameter. Neither statement restricts the assertion to sufficiently large degree. Remark 2 excludes ratios with both numerator and denominator zero; the even-degree witnesses do not involve that exception. The journal's numerical-validation statement is evidence of the authors' conjecture, not a proof of the inequalities.

Earlier numbering differs because the first preprint had fewer uniform relations. Direct retrieval of v1 was attempted but failed. Searches therefore included source identifier, authors, title, primary/secondary nodes, partial moments, and formulas, rather than relying only on the final conjecture numbers. No specific v1 number is asserted in this audit.

## Previously known asymptotic ingredients

Amparo Gil, Javier Segura and Nico M. Temme, *Fast and accurate computation of classical Gaussian quadratures*, [arXiv:2509.16716v2](https://arxiv.org/abs/2509.16716), 11 December 2025; SIAM Journal on Scientific Computing 48(3) (2026), B289–B316, DOI [10.1137/25M1755448](https://doi.org/10.1137/25M1755448).

The [full preprint](https://arxiv.org/pdf/2509.16716) was inspected, including equation (2.9), printed page 5, the surrounding discussion and the citation to the conjecture paper. The expansions give

```math
x_k=c_k\left(1-\frac{1}{8\kappa^2}
 +\frac{33+28r_k^2}{384\kappa^4}+O(\kappa^{-6})\right),
```

```math
w_k=\frac{\pi}{\kappa}s_k\left(1-\frac{1}{8\kappa^2}
 +\frac{33+84r_k^2+56r_k^4}{384\kappa^4}
 +O(\kappa^{-6})\right),\qquad r_k=c_k/s_k.
```

At the central positive node for even degree, $`c_k=\sin(\pi/(2\kappa))`$ and $`s_k=\cos(\pi/(2\kappa))`$. The ratio of the parenthesized expressions is $`1+O(\kappa^{-6})`$. Consequently the new manuscript's positive fourth-order term also follows from these prior expansions and the elementary Taylor series of tangent. This deduction is the present audit's observation; the inspected paper does not state the contradiction to Conjecture 3 or Conjecture 7.

Gil, Segura and Temme explicitly credit matching expansions to P. Opsomer and D. Huybrechs, *High-order asymptotic expansions of Gaussian quadrature rules with classical and generalized weight functions*, Journal of Computational and Applied Mathematics 434 (2023), 115317, DOI [10.1016/j.cam.2023.115317](https://doi.org/10.1016/j.cam.2023.115317). The conjecture paper also cites that work. These expansions must not be represented as newly discovered here. This audit inspected their presentation and attribution in the later paper, not the complete Opsomer–Huybrechs paper.

## Related work and access limits

### Difference-scheme analysis

López Pouso and Segura, *Analysis of difference schemes for the Fokker–Planck angular diffusion operator*, [arXiv:2308.08950](https://arxiv.org/abs/2308.08950); Computers & Mathematics with Applications 181 (2025), 84–110, DOI [10.1016/j.camwa.2025.01.005](https://doi.org/10.1016/j.camwa.2025.01.005).

The [arXiv full text](https://arxiv.org/pdf/2308.08950) was read at Section 4, printed pages 6–7. It explicitly distinguishes established node/weight facts from proposed further properties, says a complete proof of those further properties is unavailable, and formulates second-order estimates for the mesh quantities. The inspected passage supplies no counterexample to the strict constants. Only the preprint text, not every change in the final journal version, was checked.

### Morel's scheme

López Pouso, Barry D. Ganapol and Segura, *On Morel's Fokker–Planck Angular Differencing Scheme*, DOI [10.1080/23324309.2025.2492685](https://doi.org/10.1080/23324309.2025.2492685), first published online 30 April 2025.

The publisher abstract and [University of Arizona record](https://experts.arizona.edu/en/publications/on-morels-fokker-planck-angular-differencing-scheme/) were read. They concern a convergence framework for difference schemes. The publisher full-text route returned HTTP 403, and the public-copy search did not provide a readable full text. This article is therefore **not fully excluded as possible prior art**. Its abstract contains no notice of a conjecture correction or refutation, which alone cannot settle its contents.

### Author bibliography

[Javier Segura's institutional publication list](https://personales.unican.es/segurajj/publi.html) was inspected through its displayed 2026 entries. The directly relevant later papers are listed above. No listed title announces a correction to the source inequalities. This is only a bibliographic check.

## Repository audit

The current `HISTORY.md`, the existing `results/lopez-pouso-segura-bessel/` search matches, and all comments returned for [issue 177](https://github.com/1337isnot1337/solved-conjectures/issues/177) were checked. The existing package explicitly addresses the complete sign, monotonicity and limit assertions of Conjectures 2, 5 and 8 and excludes finite-degree Gauss–Legendre conjectures. It does not duplicate the proposed disproof here. Unrelated campaign count corrections in that issue do not change this distinction.

Successful code searches for `Pouso` and source identifier `2305.19128` returned no matches in each of:

- [PrincipiaMathOrg/math-solutions](https://github.com/PrincipiaMathOrg/math-solutions);
- [pudim-project/pudim-ai-demo-zetalaw](https://github.com/pudim-project/pudim-ai-demo-zetalaw);
- [the-omega-institute/trureturing](https://github.com/the-omega-institute/trureturing);
- [qqliu/CoPEER](https://github.com/qqliu/CoPEER);
- [KnowledgeSense/math](https://github.com/KnowledgeSense/math).

An additional quoted Gauss–Legendre/conjecture query returned no matches in the same five archives. A broader secondary-nodes query returned unrelated graph, code-analysis and special-function material; its returned filenames and excerpts were inspected and none identified these inequalities. Empty searches are limited by the service's default-branch indexing and query matching.

Global GitHub code searches for the source identifier and author surname were attempted but returned HTTP 429 with a retry delay. Those failures are not counted as negative results. Public-web searches restricted to `github.com` found no earlier refutation; they are weaker than full GitHub coverage.

## Web-query record

More than thirty focused query variants were run across both available search engines, with the stronger engine used for the source and priority checks. Query families included:

- exact title with `correction`, `solved`, `false`, or `counterexample`;
- `"López Pouso" "Segura" conjecture counterexample` and unaccented variants;
- `"Pouso" "Segura" "disproof"`;
- `"2305.19128" counterexample`, `correction`, `solved`, and GitHub-restricted variants;
- both final Conjectures 3 and 7, and older-number variants involving Conjectures 2 and 5;
- `"Gauss-Legendre" "secondary nodes" "counterexample"`;
- `"Legendre" "partial moments" "conjecture"`;
- `"Gauss-Legendre" "partial moments" "bound" "false"`;
- `"Gauss-Legendre" "pi^2/12" "counterexample"`;
- `"Gauss-Legendre" "2/sqrt(3)" conjecture`;
- `"Gauss-Legendre" "secondary" "120" conjecture`;
- `"Legendre" "pi^4" "120" "weights"`;
- the later Morel paper's exact title with `pdf`.

The relevant returns were the original paper and mirrors, its authors' bibliographic records, the related papers above and general quadrature material. No returned source stated a previous exact counterexample or the proposed asymptotic refutation. A currently indexed secondary summary that repeats the conjectured inequalities was not used as status evidence.

## Classification

The mathematical audit and historical audit are separate. The exact witness refutes each universal bound. The all-sufficiently-large-even-degree argument additionally refutes any interpretation of Conjecture 3 as an eventual strict bound. Neither argument refutes the leading asymptotic constant itself or the weaker second-order estimates used in convergence studies. Conjectures 3 and 7 should be packaged together, not split into artificially separate campaign counts. The claimed new contribution remains subject to the explicit full-text and indexing limitations above.


## Additional root search of public issue histories

Global GitHub issue searches were performed separately from code search, because proofs can appear only in issues. The quoted author query returned the present repository's issues 177, 184 and 156 and unrelated Portuguese uses of the ordinary word “pouso”; no other mathematical target matched. The exact DOI suffix query returned only this repository's issues 177 and 184. The source identifier query returned no issues. The broader quoted Gauss–Legendre/conjecture query returned 26 issues; full returned issue bodies were screened, including quantum-Gaussian research and quadrature-software discussions. None outside this repository mentioned the target authors, source identifier, primary/secondary-node bound or partial-moment conjecture.

Global code search is subject to a separate rate limit. Its failed requests are not negative evidence. Several follow-up attempts encountered renewed HTTP 429 responses. No successful global code-search result is claimed. The successful repository-specific searches and global issue searches are recorded separately.

A separate Bessel-specific global issue query returned only the present work and unrelated Karp–Vishnyakova–Zhang and Karp conjectures (TT issues 25199 and 23075). Their Segura references concern modified-Bessel ratios and Ferrers inequalities; the matching passages were read and do not discuss these Gauss–Legendre bounds.


## Additional independent corpus audit

A second reviewer recorded [an additional corpus and issue priority audit](../../research/2026-11-21-lopez-pouso-segura-independent-priority/AUDIT.md), including complete available directory inventories, five full nearby Bessel manuscripts, and eight further global issue queries. No earlier exact resolution was found in that scope. The note preserves the unavailable GitHub code search, unexported corpus entries, and inaccessible Morel full text as explicit limits.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/LopezPousoSegura.lean` (5.0 KB)

```lean
import Mathlib.Analysis.Real.Pi.Bounds
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Pow.Real
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.NormNum
import Mathlib.Tactic.Positivity
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

namespace LopezPousoSegura

noncomputable def root : ℝ := 1 / Real.sqrt 3

theorem root_pos : 0 < root := by
  unfold root
  positivity

theorem root_square : root^2 = 1/3 := by
  have hs : (Real.sqrt 3)^2 = 3 := Real.sq_sqrt (by norm_num)
  have hn : Real.sqrt 3 ≠ 0 := by positivity
  unfold root
  field_simp
  nlinarith

theorem root_bound : (7 : ℝ)/4 > Real.sqrt 3 := by
  have hs : (Real.sqrt 3)^2 = 3 := Real.sq_sqrt (by norm_num)
  have hp := Real.sqrt_nonneg 3
  nlinarith

theorem pi_bound : Real.pi^2 / 75 < (1 : ℝ)/7 := by
  have hp := Real.pi_pos
  have hu := Real.pi_lt_d2
  nlinarith

theorem witness_inequality : Real.pi^2 / 75 < 2*root-1 := by
  have hs : (0 : ℝ) < Real.sqrt 3 := by positivity
  have hb := root_bound
  have hp := pi_bound
  have hfrac : (1 : ℝ)/7 < 2/Real.sqrt 3 - 1 := by
    apply (lt_sub_iff_add_lt).2
    apply (lt_div_iff₀ hs).2
    linarith
  unfold root
  simp only [div_eq_mul_inv, one_mul] at hfrac ⊢
  linarith

noncomputable def P2 (x : ℝ) : ℝ := (3*x^2-1)/2

noncomputable def gaussWeight (x : ℝ) : ℝ := 2 / ((1-x^2)*(3*x)^2)

noncomputable def lowerNode : ℝ := -root
noncomputable def upperNode : ℝ := root
noncomputable def lowerWeight : ℝ := gaussWeight lowerNode
noncomputable def upperWeight : ℝ := gaussWeight upperNode
noncomputable def zbarOne : ℝ := -1 + lowerWeight
noncomputable def zbarTwo : ℝ := zbarOne + upperWeight
noncomputable def zTwo : ℝ := (zbarOne+zbarTwo)/2
noncomputable def alphaOne : ℝ := -2*lowerNode*lowerWeight

theorem nodes_are_roots : P2 lowerNode = 0 ∧ P2 upperNode = 0 ∧ lowerNode < upperNode := by
  have hs := root_square
  have hp := root_pos
  simp only [P2, lowerNode, upperNode]
  constructor <;> [nlinarith; constructor <;> nlinarith]

theorem weights_are_one : lowerWeight = 1 ∧ upperWeight = 1 := by
  have hden : (1-root^2)*(3*root)^2 = 2 := by
    ring_nf
    rw [show root^4 = (root^2)^2 by ring, root_square]
    norm_num
  have hdenneg : (1-(-root)^2)*(3*(-root))^2 = 2 := by
    simpa only [neg_sq, mul_neg] using hden
  simp only [lowerWeight, upperWeight, gaussWeight, lowerNode, upperNode, hden, hdenneg]
  norm_num

theorem derived_values : zbarOne = 0 ∧ zTwo = 1/2 ∧ alphaOne = 2*root := by
  obtain ⟨hl, hu⟩ := weights_are_one
  simp [zbarOne, zbarTwo, zTwo, alphaOne, lowerNode, hl, hu]

theorem both_upper_bounds_fail :
    Real.pi^2 / (12*(5/2 : ℝ)^2) < upperNode / zTwo - 1 ∧
    Real.pi^2 / (12*(5/2 : ℝ)^2) < alphaOne / (1-zbarOne^2) - 1 := by
  obtain ⟨hbar, hz, ha⟩ := derived_values
  have hw := witness_inequality
  simp only [upperNode, hz, hbar, ha]
  norm_num at hw ⊢
  constructor <;> linarith

theorem all_roots (x : ℝ) : P2 x = 0 ↔ x = lowerNode ∨ x = upperNode := by
  have hs := root_square
  simp only [P2, lowerNode, upperNode]
  constructor
  · intro h
    have hf : (x-root)*(x+root) = 0 := by nlinarith
    rcases mul_eq_zero.mp hf with h1 | h2
    · right; linarith
    · left; linarith
  · rintro (rfl | rfl) <;> nlinarith

theorem quadrature_cubic_moments (a b c d : ℝ) :
    (a+b*lowerNode+c*lowerNode^2+d*lowerNode^3) * lowerWeight +
      (a+b*upperNode+c*upperNode^2+d*upperNode^3) * upperWeight =
      2*a+2*c/3 := by
  obtain ⟨hl, hu⟩ := weights_are_one
  have hs := root_square
  simp only [lowerNode, upperNode, hl, hu]
  ring_nf
  rw [root_square]
  ring

theorem quadrature_exact (a b c d : ℝ) :
    (∫ x in (-1:ℝ)..1, (a+b*x+c*x^2+d*x^3)) =
      (a+b*lowerNode+c*lowerNode^2+d*lowerNode^3) * lowerWeight +
      (a+b*upperNode+c*upperNode^2+d*upperNode^3) * upperWeight := by
  rw [quadrature_cubic_moments]
  have h1 : IntervalIntegrable (fun x : ℝ => a+b*x) MeasureTheory.volume (-1) 1 := by
    apply Continuous.intervalIntegrable
    fun_prop
  have h2 : IntervalIntegrable (fun x : ℝ => c*x^2) MeasureTheory.volume (-1) 1 := by
    apply Continuous.intervalIntegrable
    fun_prop
  have h3 : IntervalIntegrable (fun x : ℝ => a+b*x+c*x^2) MeasureTheory.volume (-1) 1 := h1.add h2
  have h4 : IntervalIntegrable (fun x : ℝ => d*x^3) MeasureTheory.volume (-1) 1 := by
    apply Continuous.intervalIntegrable
    fun_prop
  have h5 : IntervalIntegrable (fun x : ℝ => a) MeasureTheory.volume (-1) 1 := by
    apply Continuous.intervalIntegrable
    fun_prop
  have h6 : IntervalIntegrable (fun x : ℝ => b*x) MeasureTheory.volume (-1) 1 := by
    apply Continuous.intervalIntegrable
    fun_prop
  rw [intervalIntegral.integral_add h3 h4, intervalIntegral.integral_add h1 h2,
    intervalIntegral.integral_add h5 h6]
  have hb : (∫ x in (-1:ℝ)..1, b*x) = b * (∫ x in (-1:ℝ)..1, x) :=
    intervalIntegral.integral_const_mul b (fun x : ℝ => x)
  rw [hb, integral_id]
  norm_num [intervalIntegral.integral_const_mul, integral_pow]
  ring

end LopezPousoSegura
```

