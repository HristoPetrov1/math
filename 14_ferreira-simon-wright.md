# 14. Ferreira–Simon Wright 函数对数凹性猜想

- **英文原名**: Ferreira–Simon's Wright log-concavity conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/ferreira-simon-wright/`
- **Matched Lean Files**: `lean/Conjectures/FerreiraSimonWright.lean`

---

## 文字说明与证明

### `README.md`

# Ferreira–Simon's Wright log-concavity conjecture

**Disproved.** The parameter threshold in Ferreira and Simon's §6.4 conjecture does not imply log concavity of the Wright density. The proof gives continuous families of counterexamples, including parameters with $\beta>0$.

Source: R. A. C. Ferreira and T. Simon, *On the log-concavity of the Wright function*, Constructive Approximation **60** (2024), 309–338; [DOI](https://doi.org/10.1007/s00365-023-09666-w), [primary author preprint](https://arxiv.org/pdf/2212.07974). Tracking and review: [issue 100](https://github.com/1337isnot1337/solved-conjectures/issues/100).

## Lean verification

[`Conjectures.FerreiraSimonWright`](../../lean/Conjectures/FerreiraSimonWright.lean)
proves the original conjecture false. It defines the Wright function by the
source's infinite reciprocal-Gamma series and uses the source normalization
for the density. For every sufficiently small positive `t`, the actual density
with `alpha = 1 - t` and `beta = 0` violates log concavity at the three points
`1/4`, `1/2`, and `3/4`. The source sets `alpha_star(0) = 1`, so these parameters
satisfy the conjectured threshold.

The proof establishes the infinite-series limit
`wright (-(1-t)) 0 (-x) / t → x/(1-x)^2` for every `0 ≤ x < 1`.
Its values at the three selected points are `4/9`, `2`, and `12`; hence the
square of the middle value is strictly smaller than the product of the
endpoint values. Gamma reflection and a uniform coefficient bound justify
the limit by dominated convergence. No series truncation or numerical
counterexample is a premise.

Strict compilation with warnings treated as errors, the complete owned-module
axiom audit, and independent replay with the pinned stock Lean kernel passed.
The audit includes all 25 declarations, eight of them private, and permits
only `propext`, `Classical.choice`, and `Quot.sound`.
[Validation receipt](../../docs/verification/lean-wright-20261121/wright-receipt.json).
The combined repository gate remains pending.

The Lean result is a complete disproof of the universal source conjecture.
The additional positive-beta families, general slope formulas, and derivative
limits in the written proof below are not claimed to be formalized.

## Counterexample intervals

For every sufficiently small $t>0$, each of the following parameter choices satisfies $\alpha\lt \alpha_*(\beta)$, while its normalized density is not log concave:

| Parameters | Why the threshold holds | Limiting curvature at $x=1/2$ |
|---|---|---|
| $\alpha=1-t$, $\beta=0$ | The source sets $\alpha_*(0)=1$. | $-16$ |
| $\alpha=1-3t$, $\beta=t$ | The curvature at zero, divided by $t^2$, tends to $2>0$. The source proves this sign characterizes the threshold. | $-448$ |

The last column is the limit of $(f_t'^2-f_tf_t'')/t^2$ for the unnormalized Wright density. Multiplication by the positive density-normalization constant preserves the sign. Negative curvature in this convention means that $\log f_t$ has a positive second derivative, contradicting log concavity.

## Proof mechanism

For fixed $a>0$ and $b\geq0$, the proof establishes

```math
\frac{\phi(-(1-at),bt,-x)}{t}
\longrightarrow
\frac{b+(a-b)x}{(1-x)^2},
\qquad |x|\lt 1,
```

locally uniformly together with every fixed derivative order. Gamma reflection and log convexity give the uniform coefficient bound $an+b$ for $n\geq1$. This justifies passing to the curvature limit.

The general limiting curvature at $x=1/2$ is $-16(a^2+6ab+b^2)$. Its value at zero is $a^2-2ab-b^2$. Every fixed slope satisfying $a^2>2ab+b^2$ therefore yields counterexamples for all sufficiently small $t>0$.

The analytic proof establishes whole intervals. The computation below only checks its exact algebra; it does not supply a numerical substitute for the proof. The separate equivalence between density log concavity and reciprocal Mittag–Leffler convexity is not classified here.

## Files and review

- [PROOF.md](PROOF.md): exact source statement and full analytic disproof.
- [NOVELTY.md](NOVELTY.md): two-engine searches, current author records, later primary-paper scope checks, and explicit access limits.
- [verify.py](verify.py): exact rational-polynomial verification of the general curvature identity and displayed derivative values.
- [Independent algebra audit](../../research/ferreira-simon-wright/AUDIT-ALGEBRA.md) and [independent root audit](../../research/ferreira-simon-wright/AUDIT-ROOT.md), with discussion in [issue 100](https://github.com/1337isnot1337/solved-conjectures/issues/100).

Run `python3 results/ferreira-simon-wright/verify.py` from the repository root. The exact check passes. Separate internal reviews by the root and algebra agents found no mathematical gap; these are not outside peer review.

No earlier resolution of the exact conjecture was located in the sources inspected as of 20 November 2026. The novelty record identifies the inaccessible published full text and the abstract-only screen of a recent related manuscript.

### `PROOF.md`

# Ferreira–Simon's Wright log-concavity conjecture

Status: complete analytic disproof. Separate internal reviews by the root and algebra agents found no mathematical gap. See issue 100 and NOVELTY.md for the bounded prior-resolution audit. The proof gives intervals of counterexamples and does not infer a theorem from a finite numerical calculation.

## 1. Source and precise assertion

Ferreira and Simon define

```math
\phi(\rho,\beta,z)
=\sum_{n=0}^{\infty}\frac{z^n}{n!\Gamma(\beta+\rho n)},
\qquad \rho>-1.
```

The reciprocal gamma function is interpreted by its entire extension, including its zeros at the nonpositive integers. For $0\lt \alpha\lt 1$ and $\beta\geq0$, their random variable $M_{\alpha,\beta}$ has density

```math
p_{\alpha,\beta}(x)
=\Gamma(\alpha+\beta)\phi(-\alpha,\beta,-x),
\qquad x>0.
```

For $0\lt \beta\lt 1$, their Theorem D defines $\alpha_*(\beta)$ as the unique root in $(0,1)$ of

```math
\frac{1}{\Gamma(\beta-\alpha)^2}
-\frac{1}{\Gamma(\beta)\Gamma(\beta-2\alpha)}=0.
\tag{1}
```

Their proof in §5.1 shows that the left side is positive for $0\lt \alpha\lt \alpha_*(\beta)$ and negative for $\alpha_*(\beta)\lt \alpha\lt 1$. They set $\alpha_*(0)=1$, and also set $\alpha_*(\beta)=1$ for $\beta\geq1$.

The unnumbered conjecture in §6.4 asserts, for all admissible parameters,

```math
\alpha\leq\alpha_*(\beta)
\quad\Longleftrightarrow\quad
M_{\alpha,\beta}\text{ has a log-concave density}
\quad\Longleftrightarrow\quad
t\longmapsto\frac{1}{E_{\alpha,\alpha+\beta}(-t)}
\text{ is convex on }\mathbb R_+.
\tag{2}
```

Here $E_{\alpha,\gamma}(z)=\sum_{n\geq0}z^n/\Gamma(\gamma+\alpha n)$.

Source: R. A. C. Ferreira and T. Simon, *On the log-concavity of the Wright function*, Constructive Approximation **60** (2024), 309–338, [DOI](https://doi.org/10.1007/s00365-023-09666-w). The accessible primary [arXiv v2](https://arxiv.org/pdf/2212.07974) has Theorem D on printed page 5, its relevant proof on pages 15–16, and the conjecture on pages 23–24.

## 2. Counterexample families

**Theorem.** Both of the following statements hold.

1. For every sufficiently small $t>0$, the parameters

   ```math
   \alpha=1-t,\qquad\beta=0
   \tag{3}
   ```

   satisfy $\alpha\lt \alpha_*(0)=1$, but $p_{\alpha,0}$ is not log concave.

2. For every sufficiently small $t>0$, the parameters

   ```math
   \alpha=1-3t,\qquad\beta=t
   \tag{4}
   ```

   satisfy $\alpha\lt \alpha_*(\beta)$, but $p_{\alpha,\beta}$ is not log concave.

In both cases the log-concavity inequality fails at $x=1/2$. Thus the first implication in (2) is false, including at interior parameters with $\beta>0$.

## 3. A locally uniform limit

Fix $a>0$ and $b\geq0$. For $t>0$ sufficiently small, put

```math
f_t(x)=\phi(-(1-at),bt,-x)
=\sum_{n=0}^{\infty}
\frac{(-1)^n x^n}{n!\Gamma(-n+(an+b)t)}.
\tag{5}
```

We prove that, on every closed disk $|x|\leq r\lt 1$, $f_t/t$ and each of its fixed-order derivatives converge uniformly to those of

```math
h_{a,b}(x)=\sum_{n=0}^{\infty}(an+b)x^n
=\frac{b+(a-b)x}{(1-x)^2}.
\tag{6}
```

Write $u_n=(an+b)t$. For $n\geq1$, the classical reflection formula ([DLMF 5.5.3](https://dlmf.nist.gov/5.5.E3)) gives

```math
\frac{(-1)^n}{t\,n!\Gamma(-n+u_n)}
=\frac{\Gamma(n+1-u_n)}{n!}
  \frac{\sin(\pi u_n)}{\pi t}.
\tag{7}
```

This formula also holds when $-n+u_n$ is an integer, by continuity of $1/\Gamma$. Choose $0\lt t\lt 1/(a+b)$. Since $n\geq1$,

```math
0\lt u_n\lt n,\qquad 1\lt n+1-u_n\lt n+1.
```

Gamma is positive and log convex on the positive half-line; see the [Bohr–Mollerup characterization](https://dlmf.nist.gov/5.5#iv). Its values at the endpoints of $[1,n+1]$ are $1$ and $n!$. Hence

```math
0\lt \Gamma(n+1-u_n)\leq n!.
```

Using $|\sin v|\leq|v|$ in (7), we obtain the bound

```math
\left|\frac{(-1)^n}{t\,n!\Gamma(-n+(an+b)t)}\right|
\leq an+b,
\qquad n\geq1.
\tag{8}
```

For each fixed $n\geq1$, the right side of (7) tends to $an+b$ as $t\downarrow0$. At $n=0$, the coefficient equals

```math
\frac{1}{t\Gamma(bt)}=\frac{b}{\Gamma(1+bt)}
\quad (b>0),
```

which tends to $b$ and stays bounded near $t=0$. It is identically zero if $b=0$.

For any fixed derivative order $j$, the differentiated terms with $n\geq\max(1,j)$ are dominated on $|x|\leq r$ by

```math
(an+b)n(n-1)\cdots(n-j+1)r^{n-j}.
```

The sum of these bounds is finite for every $0\lt r\lt 1$. Dominated convergence for the power series proves the assertion, in particular convergence of the first two derivatives. No expansion uniform in $n$ is assumed; inequality (8) supplies the required uniform domination.

## 4. The curvature calculation

For a positive twice differentiable function $f$, log concavity requires

```math
\Psi_f(x):=f'(x)^2-f(x)f''(x)\geq0,
```

because $(\log f)''=-\Psi_f/f^2$. By the limit just proved,

```math
\frac{\Psi_{f_t}(x)}{t^2}
\longrightarrow
\Psi_{h_{a,b}}(x)
```

locally uniformly for $|x|\lt 1$. Direct differentiation of (6) gives

```math
\Psi_{h_{a,b}}(x)
=\frac{a^2-2ab-b^2-2(a^2-b^2)x-(a-b)^2x^2}{(1-x)^6}.
\tag{9}
```

In particular,

```math
\Psi_{h_{a,b}}(0)=a^2-2ab-b^2,
\qquad
\Psi_{h_{a,b}}(1/2)=-16(a^2+6ab+b^2)\lt 0.
\tag{10}
```

For the boundary family (3), take $a=1,b=0$. Then

```math
h_{1,0}(x)=\frac{x}{(1-x)^2},
\qquad
(h_{1,0},h_{1,0}',h_{1,0}'')(1/2)=(2,12,80),
```

so $\Psi_{f_t}(1/2)/t^2\to-16$. It follows that $\Psi_{f_t}(1/2)\lt 0$ for all sufficiently small positive $t$. The source's extension $\alpha_*(0)=1$ makes the threshold condition automatic.

For the interior family (4), take $a=3,b=1$. Then

```math
h_{3,1}(x)=\frac{1+2x}{(1-x)^2},
\qquad
(h_{3,1},h_{3,1}',h_{3,1}'')(0)=(1,4,14),
```

and

```math
(h_{3,1},h_{3,1}',h_{3,1}'')(1/2)=(8,40,256).
```

Consequently,

```math
\frac{\Psi_{f_t}(0)}{t^2}\longrightarrow2>0,
\qquad
\frac{\Psi_{f_t}(1/2)}{t^2}\longrightarrow-448\lt 0.
\tag{11}
```

The first expression is exactly

```math
\Psi_{f_t}(0)
=\frac{1}{\Gamma(\beta-\alpha)^2}
-\frac{1}{\Gamma(\beta)\Gamma(\beta-2\alpha)}.
\tag{12}
```

For sufficiently small $t>0$, we have $0\lt \beta\lt 1$, $0\lt \alpha\lt 1$, and (12) is strictly positive. By the source's unique-threshold characterization, $\alpha\lt \alpha_*(\beta)$. The second limit in (11) gives the failure of log concavity at $1/2$.

Finally, $p_{\alpha,\beta}=\Gamma(\alpha+\beta)f_t$ multiplies $\Psi_{f_t}$ by the positive number $\Gamma(\alpha+\beta)^2$. Both sign conclusions therefore hold for the normalized probability density. This proves the theorem.

## 5. Scope

More generally, every fixed $a>0,b\geq0$ satisfying $a^2>2ab+b^2$ gives the same counterexample family $\alpha=1-at,\beta=bt$ for all sufficiently small $t>0$. If $b>0$, this condition is $a/b>1+\sqrt2$; if $b=0$, it always holds. Equations (8)–(12) prove this statement without further estimates.

The proof disproves the complete conjectured equivalence by disproving its threshold-to-density implication. It makes no claim about the remaining equivalence between density log concavity and reciprocal Mittag–Leffler convexity at parameters outside the theorem. Every counterexample has $0\lt \alpha\lt 1$; the degenerate limit $(1,0)$ is used only to prove the limiting formula. No explicit numerical value of a small parameter is needed: the strict limiting signs prove an interval of admissible counterexamples.

### `NOVELTY.md`

# Source and prior-resolution audit

Checked on 20 November 2026. Target: **Ferreira–Simon's Wright log-concavity conjecture**, the complete unnumbered equivalence in §6.4 of *On the log-concavity of the Wright function*.

## Source and version

- **Primary conjecture text inspected:** [arXiv:2212.07974v2](https://arxiv.org/pdf/2212.07974), dated 28 August 2023, 25 pages. Theorem D is on printed page 5; §5.1 on pages 15–16 proves the unique-threshold sign characterization; §6.4 on pages 23–24 contains the conjecture and explicitly includes the remaining case $\beta=0$, $\alpha>4/5$.
- **Publication metadata inspected:** [Springer publisher page](https://link.springer.com/article/10.1007/s00365-023-09666-w), Constructive Approximation **60** (2024), 309–338. The publisher gives 24 August 2023 as the online/version-of-record date and October 2024 as the issue date. These dates are distinct.
- **Published full-text limit:** the publisher PDF URL redirected to its subscription preview. The exact mathematical statement was checked in the primary author preprint; the published preview confirms the same subject, parameters, and unresolved equivalence, but does not expose §6.4. No full published-text inspection is claimed.
- **Current arXiv record inspected:** [abstract/version history](https://arxiv.org/abs/2212.07974) still identifies v2, revised 28 August 2023. No later revision or withdrawal was displayed.

The statement is about ordinary log concavity in the positive real argument of $\phi(-\alpha,\beta,-x)$. It is not a claim about multiplicative strong unimodality, parameter-wise Wright log concavity, or the delay-equation problem also called Wright's conjecture.

## Current author records and later primary papers

| Source inspected | Exact scope relevant to this audit | Relation to this conjecture |
|---|---|---|
| [Thomas Simon's current publication list](https://pro.univ-lille.fr/thomas-simon/publications), items 60–66 | Lists the source and later work through 2026, including arXiv:2512.04940. | No listed title or annotation announces a resolution of the Wright-density conjecture. This is negative search evidence, not proof of priority. |
| [Rui Ferreira's current publication list](https://sites.google.com/site/ruiacferreira/publications), items 63–70 | Lists the source and publications through volume-year 2026. | No listed correction or resolution of this conjecture was found. |
| Ferreira–Simon, [*Mittag-Leffler functions and convex ordering*, arXiv:2512.04940v1](https://arxiv.org/html/2512.04940v1), full primary text | Theorems A–D give parameter monotonicity and convex-order comparisons. Proposition 4 uses the extremal Wright law; Remark 8(b) refers back to the earlier paper for entropy conditions. | The inspected statements do not establish or refute the §6.4 Wright-density equivalence. |
| Simon, [2026 conference abstract](https://www.dipmat2.unisa.it/iniziative/smod2026/docs/Abstract-Simon.pdf), one-page primary abstract | Describes convex ordering and log curvature of the Mittag–Leffler function on the positive half-line. | Consistent with the preceding and following papers; no announcement of the target resolution. |
| Garrappa–Gerhold–Popolizio–Simon, [arXiv:2410.11852v4](https://arxiv.org/html/2410.11852v4), published JMAA **551** (2025), 129588 | Theorem 23 characterizes log curvature of $E_{\alpha,\beta}$ on the positive half-line. Conjecture 25 concerns global complex-plane modulus inequalities and complete monotonicity of a reciprocal for $1\lt \alpha\lt 2$. | Different function, parameter regime, and assertion. Those results do not settle log concavity of the Wright density in this target. |
| Min Wang, [*Moments of Gamma type and three-parametric Mittag-Leffler function*, arXiv:2410.19330v1](https://arxiv.org/html/2410.19330v1), full primary text | §2.1 recalls the Ferreira–Simon density and introduces its power bias. Main statements concern existence of gamma-type moments, positivity of three-parameter Mittag–Leffler functions, and infinite divisibility. | It cites prior Wright log-concavity work and does not give the conjectured density classification. |
| Li–Morgan–Siegrist, [*Concavity structure of fractional differential equations and zeros of Mittag–Leffler functions*](https://link.springer.com/article/10.1007/s41478-026-01192-9), 13 October 2026 | Fractional-derivative boundary problems for $1\lt \alpha\lt 2$ and real zeros of $E_{\alpha,\beta}(-z)$. The full-text scope was independently checked by the algebra reviewer. | Different conjecture and function. Its inflection-point conjecture is not the present target. |

## Recent manuscript with a full-text access limit

Cuenca–Patungan–Ragas, *Complete Monotonicity of the Srivastava–Tomovski Function and Its Laplace–Wright Realization*, [arXiv:2608.08198](https://arxiv.org/abs/2608.08198), appeared in search results in its v3 form. Direct arXiv PDF/HTML requests and an alternate PDF mirror failed during this audit. The displayed author abstract was available in the indexed arXiv result and an [abstract mirror](https://academ.us/article/2608.08198/).

That abstract characterizes complete monotonicity of a four-parameter function and its Laplace realization. It explicitly treats the normalized measure as Wang's prior power-biased Wright law, based on the Ferreira–Simon density. It credits prior positivity, parameter admissibility, moments, and endpoint laws. No Wright log-concavity resolution is asserted in the accessible abstract. This is an abstract-only scope screen; the unavailable body has not been ruled out by full-text inspection.

## Search record and misleading near matches

Both available search engines were used, including recent-year filters and exact source identifiers. Query families included:

- `"On the log-concavity of the Wright function" conjecture proof`;
- `"2212.07974" conjecture resolution`;
- `"Ferreira" "Simon" "Wright" "conjecture"`;
- `"Wright" "log-concavity" counterexample`, `false`, and `disproved`;
- Wright density log concavity near $\alpha=1$, including the $\beta=0$ case;
- follow-up titles, citation records, and the authors' current publication pages.

No earlier proof or disproof of this exact statement was located. The following near matches were separated from the target:

- **Ferreira–Simon Mills-ratio and Tricomi-quotient conjectures:** public records report separate disproofs connected with *Convolution of beta prime distribution*. Neither is the §6.4 Wright-density conjecture. The current [Pudim application index](https://github.com/pudim-project/pudim-ai-demo-zetalaw/blob/main/APPLICATIONS.md) identifies its Ferreira–Simon entry as the Tricomi Psi quotient problem.
- **Garrappa–Gerhold–Popolizio–Simon Conjecture 25:** later public disproofs concern complex-plane modulus or complete-monotonicity assertions for Mittag–Leffler functions. They are not claimed as new here and do not resolve this target by their stated conclusions.
- **Coefficient-wise Wright log concavity:** this is a different notion for parameter shifts in generating series and incomplete beta functions. Sharing the words “Wright log concavity” does not make it the same assertion.
- **Wright's delay-equation conjecture:** the classical global-attractor problem has a different equation and a known resolution.

The repository issue search for `Wright Ferreira Simon` returned no existing issue before issue 100 was opened.

## What this work proves

The new claim is the structural failure of the source's threshold-to-log-concavity implication. The proof exhibits entire intervals $\alpha=1-t,\beta=0$ and $\alpha=1-3t,\beta=t$ for all sufficiently small $t>0$. It also treats all fixed slopes $a>0,b\geq0$ with $a^2>2ab+b^2$.

Its ingredients are classical: gamma reflection, gamma log convexity, dominated convergence of power series, and the second derivative criterion for log concavity. The gamma identities are recorded in [DLMF §5.5](https://dlmf.nist.gov/5.5), especially (5.5.1), (5.5.3), and the Bohr–Mollerup characterization. No novelty is claimed for those tools.

The search supports “no earlier exact resolution found in the inspected sources,” not an exhaustive priority guarantee. Independent mathematical reviews and the exact algebra check are recorded in issue 100 and the accompanying audit files. These are internal reviews, not outside peer review.

## Additional public-archive audit

On 20 November 2026, exact arXiv/DOI identifiers, names, and formula fragments were searched in PrincipiaMathOrg/math-solutions, KnowledgeSense/math, Pudim, and Trure, with global exact-source queries as well. The full Principia file manifest, KnowledgeSense catalogue, and Pudim applications record were checked. Relevant matches were read at their actual statements: they concern Mills ratios, rising-factorial or gamma-ratio generating series, incomplete beta functions, or a different fractional-diffusion question. No exact prior resolution of this Wright-density conjecture was identified. The negative search remains bounded and is not a priority guarantee. See [the full archive audit](../../research/ferreira-simon-wright/ARCHIVE-REAUDIT.md).

---

## 对应的 Lean 4 代码

### `lean/Conjectures/FerreiraSimonWright.lean` (11.7 KB)

```lean
module

public import Mathlib.Analysis.SpecialFunctions.Gamma.Beta
public import Mathlib.Analysis.SpecialFunctions.Gamma.BohrMollerup
public import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
public import Mathlib.Analysis.SpecialFunctions.Trigonometric.Sinc
public import Mathlib.Analysis.Convex.Jensen
public import Mathlib.Analysis.Normed.Group.Tannery
public import Mathlib.Analysis.SpecificLimits.Normed
public import Mathlib.Tactic.FieldSimp
public import Mathlib.Tactic.FunProp
public import Mathlib.Tactic.Linarith
public import Mathlib.Tactic.NormNum
public import Mathlib.Tactic.Positivity
public import Mathlib.Tactic.Ring

/-!
The Wright function is defined by its actual reciprocal-Gamma series.  The
boundary family below uses beta = 0 and alpha = 1 - t.  All estimates are
uniform over the infinite series; no finite truncation is a hypothesis.
-/

@[expose] public section

noncomputable section
open Filter Set
open scoped Topology Nat

namespace FerreiraSimonWright

def wright (rho beta z : ℝ) : ℝ :=
  ∑' n : ℕ, z ^ n / ((n.factorial : ℝ) * Real.Gamma (beta + rho * n))

def density (alpha beta x : ℝ) : ℝ :=
  Real.Gamma (alpha + beta) * wright (-alpha) beta (-x)

def scaledCoefficient (t : ℝ) (n : ℕ) : ℝ :=
  (-1) ^ n / ((n.factorial : ℝ) * Real.Gamma (-(n : ℝ) + n * t)) / t

lemma inv_gamma_reflection {z : ℝ} (hz : 0 < 1 - z) :
    (Real.Gamma z)⁻¹ = Real.Gamma (1 - z) * Real.sin (Real.pi * z) / Real.pi := by
  have hg := (Real.Gamma_pos_of_pos hz).ne'
  have h := congrArg (fun x : ℝ => x⁻¹) (Real.Gamma_mul_Gamma_one_sub z)
  rw [mul_inv_rev, inv_div] at h
  calc
    (Real.Gamma z)⁻¹ = Real.Gamma (1 - z) *
        ((Real.Gamma (1 - z))⁻¹ * (Real.Gamma z)⁻¹) := by
      rw [← mul_assoc, mul_inv_cancel₀ hg, one_mul]
    _ = _ := by rw [h]; ring

lemma coefficient_reflection {t : ℝ} (ht : 0 < t) (ht1 : t < 1) (n : ℕ) :
    scaledCoefficient t n =
      Real.Gamma ((n : ℝ) + 1 - n * t) / (n.factorial : ℝ) *
        (Real.sin (Real.pi * n * t) / (Real.pi * t)) := by
  have hn : (0 : ℝ) ≤ n := Nat.cast_nonneg n
  have hz : 0 < 1 - (-(n : ℝ) + n * t) := by nlinarith
  have href := inv_gamma_reflection hz
  have harg : 1 - (-(n : ℝ) + n * t) = (n : ℝ) + 1 - n * t := by ring
  have hsin : Real.sin (Real.pi * (-(n : ℝ) + n * t)) =
      (-1 : ℝ) ^ n * Real.sin (Real.pi * n * t) := by
    rw [show Real.pi * (-(n : ℝ) + n * t) = Real.pi * n * t - n * Real.pi by ring,
      Real.sin_sub_nat_mul_pi]
  have hsign : (-1 : ℝ) ^ n * (-1 : ℝ) ^ n = 1 := by
    rw [← mul_pow]; norm_num
  rw [harg, hsin] at href
  unfold scaledCoefficient
  simp only [div_eq_mul_inv, mul_inv_rev]
  rw [href]
  calc
    _ = ((-1 : ℝ) ^ n * (-1 : ℝ) ^ n) *
        (Real.Gamma ((n : ℝ) + 1 - n * t) * (n.factorial : ℝ)⁻¹ *
          (Real.sin (Real.pi * n * t) * (Real.pi * t)⁻¹)) := by ring
    _ = _ := by rw [hsign, one_mul]; simp only [mul_inv_rev]

lemma gamma_factor_bound {t : ℝ} (ht : 0 ≤ t) (ht1 : t ≤ 1) (n : ℕ) :
    0 < Real.Gamma ((n : ℝ) + 1 - n * t) ∧
      Real.Gamma ((n : ℝ) + 1 - n * t) ≤ (n.factorial : ℝ) := by
  have hn : (0 : ℝ) ≤ n := Nat.cast_nonneg n
  have harg : (1 : ℝ) ≤ (n : ℝ) + 1 - n * t ∧
      (n : ℝ) + 1 - n * t ≤ (n : ℝ) + 1 := by constructor <;> nlinarith
  refine ⟨Real.Gamma_pos_of_pos (by linarith), ?_⟩
  have h := Real.convexOn_Gamma.le_max_of_mem_Icc
    (by norm_num : (1 : ℝ) ∈ Ioi 0)
    (by change 0 < (n : ℝ) + 1; positivity) harg
  rw [Real.Gamma_one, Real.Gamma_nat_eq_factorial] at h
  have hf : (1 : ℝ) ≤ n.factorial := by exact_mod_cast Nat.factorial_pos n
  simpa [max_eq_right hf] using h

lemma coefficient_bound {t : ℝ} (ht : 0 < t) (ht1 : t < 1) (n : ℕ) :
    |scaledCoefficient t n| ≤ (n : ℝ) := by
  rw [coefficient_reflection ht ht1]
  obtain ⟨hgpos, hgle⟩ := gamma_factor_bound ht.le ht1.le n
  have hf : (0 : ℝ) < n.factorial := by exact_mod_cast Nat.factorial_pos n
  have hrpos : 0 ≤ Real.Gamma ((n : ℝ) + 1 - n * t) / n.factorial :=
    le_of_lt (div_pos hgpos hf)
  have hrle : Real.Gamma ((n : ℝ) + 1 - n * t) / n.factorial ≤ 1 :=
    (div_le_one hf).2 hgle
  have hden : 0 < Real.pi * t := mul_pos Real.pi_pos ht
  have hs : |Real.sin (Real.pi * n * t) / (Real.pi * t)| ≤ (n : ℝ) := by
    rw [abs_div, abs_of_pos hden, div_le_iff₀ hden]
    have h := Real.abs_sin_le_abs (x := Real.pi * n * t)
    rw [abs_of_nonneg (show 0 ≤ Real.pi * n * t by positivity)] at h
    nlinarith
  rw [abs_mul, abs_of_nonneg hrpos]
  calc
    _ ≤ 1 * |Real.sin (Real.pi * n * t) / (Real.pi * t)| :=
      mul_le_mul_of_nonneg_right hrle (abs_nonneg _)
    _ ≤ _ := by simpa using hs

lemma coefficient_sinc {t : ℝ} (ht : 0 < t) (ht1 : t < 1) (n : ℕ) :
    scaledCoefficient t n =
      Real.Gamma ((n : ℝ) + 1 - n * t) / (n.factorial : ℝ) *
        ((n : ℝ) * Real.sinc (Real.pi * n * t)) := by
  rw [coefficient_reflection ht ht1]
  by_cases hn : n = 0
  · simp [hn]
  have hn' : (n : ℝ) ≠ 0 := by exact_mod_cast hn
  rw [Real.sinc_of_ne_zero (mul_ne_zero (mul_ne_zero Real.pi_ne_zero hn') ht.ne')]
  congr 1
  field_simp

lemma coefficient_limit (n : ℕ) :
    Tendsto (fun t : ℝ => scaledCoefficient t n) (𝓝[>] 0) (𝓝 (n : ℝ)) := by
  have hg : ContinuousAt Real.Gamma ((n : ℝ) + 1) :=
    (Real.hasDerivAt_Gamma_of_pos (by positivity)).continuousAt
  have hc : ContinuousAt
      (fun t : ℝ => Real.Gamma ((n : ℝ) + 1 - n * t) / (n.factorial : ℝ) *
        ((n : ℝ) * Real.sinc (Real.pi * n * t))) 0 := by
    apply ContinuousAt.mul
    · apply ContinuousAt.div_const
      have hg' : ContinuousAt Real.Gamma ((n : ℝ) + 1 - n * (0 : ℝ)) := by
        simpa using hg
      exact hg'.comp (f := fun t : ℝ => (n : ℝ) + 1 - n * t) (x := 0)
        (by fun_prop)
    · fun_prop
  have hf : (n.factorial : ℝ) ≠ 0 := by positivity
  have hlim : Tendsto
      (fun t : ℝ => Real.Gamma ((n : ℝ) + 1 - n * t) / (n.factorial : ℝ) *
        ((n : ℝ) * Real.sinc (Real.pi * n * t)))
      (𝓝[>] 0) (𝓝 (n : ℝ)) := by
    simpa [Real.Gamma_nat_eq_factorial, hf] using hc.tendsto.mono_left nhdsWithin_le_nhds
  apply hlim.congr'
  filter_upwards [self_mem_nhdsWithin,
    (eventually_lt_nhds (show (0 : ℝ) < 1 by norm_num)).filter_mono nhdsWithin_le_nhds]
    with t ht ht1
  exact (coefficient_sinc ht ht1 n).symm

lemma scaled_wright_eq (t x : ℝ) :
    wright (-(1 - t)) 0 (-x) / t =
      ∑' n : ℕ, scaledCoefficient t n * x ^ n := by
  unfold wright
  rw [← tsum_div_const]
  apply tsum_congr
  intro n
  unfold scaledCoefficient
  rw [show (0 : ℝ) + -(1 - t) * n = -(n : ℝ) + n * t by ring,
    show (-x) ^ n = (-1 : ℝ) ^ n * x ^ n by rw [← mul_pow]; congr 1; ring]
  ring

theorem scaled_wright_limit {x : ℝ} (hx : 0 ≤ x) (hx1 : x < 1) :
    Tendsto (fun t : ℝ => wright (-(1 - t)) 0 (-x) / t)
      (𝓝[>] 0) (𝓝 (x / (1 - x) ^ 2)) := by
  have hnorm : ‖x‖ < 1 := by simpa [Real.norm_eq_abs, abs_of_nonneg hx] using hx1
  have hsum := (hasSum_coe_mul_geometric_of_norm_lt_one hnorm).summable
  have h := tendsto_tsum_of_dominated_convergence hsum
    (fun n : ℕ => (coefficient_limit n).mul_const (x ^ n)) ?_
  · simpa only [← scaled_wright_eq, tsum_coe_mul_geometric_of_norm_lt_one hnorm] using h
  · filter_upwards [self_mem_nhdsWithin,
      (eventually_lt_nhds (show (0 : ℝ) < 1 by norm_num)).filter_mono nhdsWithin_le_nhds]
      with t ht ht1
    intro n
    simp only [Real.norm_eq_abs, abs_mul, abs_of_nonneg (pow_nonneg hx n)]
    exact mul_le_mul_of_nonneg_right (coefficient_bound ht ht1 n) (pow_nonneg hx n)

lemma raw_midpoint_violation :
    ∀ᶠ t : ℝ in 𝓝[>] 0,
      0 < t ∧ t < 1 ∧
      0 < wright (-(1 - t)) 0 (-(1 / 4)) ∧
      0 < wright (-(1 - t)) 0 (-(1 / 2)) ∧
      0 < wright (-(1 - t)) 0 (-(3 / 4)) ∧
      wright (-(1 - t)) 0 (-(1 / 2)) ^ 2 <
        wright (-(1 - t)) 0 (-(1 / 4)) * wright (-(1 - t)) 0 (-(3 / 4)) := by
  have hq : Tendsto (fun t : ℝ => wright (-(1 - t)) 0 (-(1 / 4)) / t)
      (𝓝[>] 0) (𝓝 (4 / 9)) := by
    convert scaled_wright_limit (x := 1 / 4) (by norm_num) (by norm_num) using 1; norm_num
  have hm : Tendsto (fun t : ℝ => wright (-(1 - t)) 0 (-(1 / 2)) / t)
      (𝓝[>] 0) (𝓝 2) := by
    convert scaled_wright_limit (x := 1 / 2) (by norm_num) (by norm_num) using 1; norm_num
  have hr : Tendsto (fun t : ℝ => wright (-(1 - t)) 0 (-(3 / 4)) / t)
      (𝓝[>] 0) (𝓝 12) := by
    convert scaled_wright_limit (x := 3 / 4) (by norm_num) (by norm_num) using 1; norm_num
  have hdiff : Tendsto (fun t : ℝ =>
      (wright (-(1 - t)) 0 (-(1 / 2)) / t) ^ 2 -
        (wright (-(1 - t)) 0 (-(1 / 4)) / t) *
        (wright (-(1 - t)) 0 (-(3 / 4)) / t)) (𝓝[>] 0) (𝓝 (-4 / 3)) := by
    convert (hm.pow 2).sub (hq.mul hr) using 1; norm_num
  filter_upwards [self_mem_nhdsWithin,
    (eventually_lt_nhds (show (0 : ℝ) < 1 by norm_num)).filter_mono nhdsWithin_le_nhds,
    (tendsto_order.1 hq).1 0 (by norm_num),
    (tendsto_order.1 hm).1 0 (by norm_num),
    (tendsto_order.1 hr).1 0 (by norm_num),
    (tendsto_order.1 hdiff).2 0 (by norm_num)] with t ht ht1 hq hm hr hdiff
  have pos_raw {v : ℝ} (hv : 0 < v / t) : 0 < v := by
    simpa [div_mul_cancel₀ _ ht.ne'] using mul_pos hv ht
  refine ⟨ht, ht1, pos_raw hq, pos_raw hm, pos_raw hr, ?_⟩
  have hi : (wright (-(1 - t)) 0 (-(1 / 2)) / t) ^ 2 <
      (wright (-(1 - t)) 0 (-(1 / 4)) / t) *
        (wright (-(1 - t)) 0 (-(3 / 4)) / t) := by linarith
  rw [div_pow, div_mul_div_comm, ← pow_two] at hi
  exact (div_lt_div_iff_of_pos_right (sq_pos_of_pos ht)).1 hi

lemma not_concave_log_of_midpoint {f : ℝ → ℝ}
    (hq : 0 < f (1 / 4)) (hm : 0 < f (1 / 2)) (hr : 0 < f (3 / 4))
    (hbad : f (1 / 2) ^ 2 < f (1 / 4) * f (3 / 4)) :
    ¬ ConcaveOn ℝ (Ioi 0) (fun x => Real.log (f x)) := by
  intro h
  have hc := h.2 (show (1 / 4 : ℝ) ∈ Ioi 0 by norm_num)
    (show (3 / 4 : ℝ) ∈ Ioi 0 by norm_num)
    (show (0 : ℝ) ≤ 1 / 2 by norm_num) (show (0 : ℝ) ≤ 1 / 2 by norm_num)
    (show (1 / 2 : ℝ) + 1 / 2 = 1 by norm_num)
  norm_num [smul_eq_mul] at hc
  have hl : Real.log (f (1 / 4) * f (3 / 4)) ≤ Real.log (f (1 / 2) ^ 2) := by
    rw [Real.log_mul hq.ne' hr.ne', Real.log_pow]
    norm_num
    linarith
  have hn := (Real.log_le_log_iff (mul_pos hq hr) (sq_pos_of_pos hm)).1 hl
  exact (not_lt_of_ge hn) hbad

/-- Every sufficiently small positive t gives an admissible boundary
counterexample, for the density defined by the infinite Wright series. -/
theorem boundary_counterexamples :
    ∀ᶠ t : ℝ in 𝓝[>] 0, 0 < t ∧ t < 1 ∧
      ¬ ConcaveOn ℝ (Ioi 0) (fun x => Real.log (density (1 - t) 0 x)) := by
  filter_upwards [raw_midpoint_violation] with t ht
  obtain ⟨ht, ht1, hq, hm, hr, hbad⟩ := ht
  refine ⟨ht, ht1, not_concave_log_of_midpoint ?_ ?_ ?_ ?_⟩
  all_goals simp only [density, add_zero]
  all_goals have hg : 0 < Real.Gamma (1 - t) := Real.Gamma_pos_of_pos (by linarith)
  · exact mul_pos hg hq
  · exact mul_pos hg hm
  · exact mul_pos hg hr
  · nlinarith [mul_lt_mul_of_pos_left hbad (sq_pos_of_pos hg)]

/-- The beta=0 clause of the conjecture already fails.  At beta=0 the source
sets alpha-star equal to one, so every alpha in this theorem meets its threshold. -/
theorem exists_boundary_counterexample :
    ∃ alpha : ℝ, 0 < alpha ∧ alpha < 1 ∧
      ¬ ConcaveOn ℝ (Ioi 0) (fun x => Real.log (density alpha 0 x)) := by
  obtain ⟨t, ht, ht1, hbad⟩ := boundary_counterexamples.exists
  exact ⟨1 - t, by linarith, by linarith, hbad⟩

theorem boundary_conjecture_false :
    ¬ (∀ alpha : ℝ, 0 < alpha → alpha < 1 →
      ConcaveOn ℝ (Ioi 0) (fun x => Real.log (density alpha 0 x))) := by
  obtain ⟨alpha, hpos, hlt, hbad⟩ := exists_boundary_counterexample
  exact fun h => hbad (h alpha hpos hlt)

end FerreiraSimonWright
```

