# 40. Zhu 广义 Jacobi–Stirling 猜想

- **英文原名**: Zhu's generalized Jacobi–Stirling conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/zhu-jacobi-stirling/`
- **Matched Lean Files**: `lean/Conjectures/ZhuJacobiStirling.lean`

---

## 文字说明与证明

### `README.md`

# Zhu's generalized Jacobi–Stirling conjecture

[Catalogue](../../CONTENTS.md) · [Disproof](PROOF.md) · [Sources](SOURCES.md) · [Independent audit](AUDIT.md)

## Result

The unweighted generalized Jacobi–Stirling row polynomials do not form a coefficientwise Hankel-totally-positive sequence. With the source parameters renamed, put

```math
J_{0,0}=1,\qquad J_{n,k}=J_{n-1,k-1}+(ak^2+bk)J_{n-1,k},
\qquad P_n(x)=\sum_{k=0}^n J_{n,k}x^k,
```

where entries outside the triangle are zero. The exact determinant identity is

```math
\det(P_{i+j}(x))_{0\le i,j\le2}
=2x^3\bigl[(a+b)(2a+b)(3a+b)-2a^2x\bigr].
```

The coefficient of the monomial a squared times x to the fourth power is minus four. This disproves the complete universal conjecture. The same formula gives a negative determinant for every positive a, nonnegative b and x greater than the product (a+b)(2a+b)(3a+b) divided by twice a squared. In particular, the strictly positive choice (a,b,x)=(1,1,13) gives −8788.

The conjecture is the unweighted assertion in §5.2 of Zhu's paper, immediately after equation (5.10). Proposition 5.7 concerns the different factorial-weighted sequence.

## Review and priority

A separate internal audit checked the source normalization, derived the polynomial identity independently, and verified the strict interior counterexample. The [source audit](SOURCES.md) records primary and adjacent papers, both search engines, and public solution archives. No earlier disproof was located within the stated search scope. The notes remain unrefereed, with the source-access and indexing limits recorded explicitly.

**Lean status:** The [Lean proof](../../lean/Conjectures/ZhuJacobiStirling.lean) formalizes the recurrence, the actual matrix determinant and polynomial identity, the coefficient −4, the full quantified conjecture and its negation, and the stated negative region over linearly ordered fields. Its standalone strict source check, all-owned axiom audit and stock-kernel replay passed. The combined repository gate for this registration is pending.

## Reproduce

From the repository root:

```bash
python3 results/zhu-jacobi-stirling/verify.py
```

The standard-library script constructs sparse integer polynomials directly from the triangle recurrence and expands the determinant over its six permutations. It verifies the entire identity over the integer polynomial ring; the short hand proof is in [PROOF.md](PROOF.md).

## Source

Bao-Xuan Zhu, *Coefficientwise Hankel-total positivity of the row-generating polynomials for the output matrices of certain production matrices*, Advances in Mathematics 444 (2024), 109695, [doi:10.1016/j.aim.2024.109695](https://doi.org/10.1016/j.aim.2024.109695), [author manuscript](https://arxiv.org/pdf/2202.03793), §5.2, printed page 24.

Research and review: [issue 163](https://github.com/1337isnot1337/solved-conjectures/issues/163).

### `PROOF.md`

# Zhu’s generalized Jacobi–Stirling conjecture

Research date: 21 November 2026. Mathematical status: complete disproof. Prior-resolution review is recorded separately; no claim of exhaustive worldwide priority is made. Coordination: [issue 163](https://github.com/1337isnot1337/solved-conjectures/issues/163).

## Source and exact statement

Bao-Xuan Zhu’s *Coefficientwise Hankel-total positivity of the row-generating polynomials for the output matrices of certain production matrices*, Advances in Mathematics 444 (2024), 109695, DOI [10.1016/j.aim.2024.109695](https://doi.org/10.1016/j.aim.2024.109695), states the conjecture in §5.2, immediately after equation (5.10). In the [author’s arXiv v2](https://arxiv.org/pdf/2202.03793), this is printed page 24. The paper attributes the conjecture to the author in 2018.

Relabel the source’s parameters $`(x,y,q)`$ as $`(a,b,x)`$. The triangle is defined by

```math
J_{0,0}=1,\qquad J_{n,k}=0\quad(k<0\text{ or }k>n),
\qquad J_{n,k}=J_{n-1,k-1}+(ak^2+bk)J_{n-1,k}.
```

Its unweighted row polynomials are

```math
P_n(x)=\sum_{k=0}^n J_{n,k}x^k.
```

The conjecture asserts that every finite minor of the Hankel matrix

```math
H=(P_{i+j}(x))_{i,j\ge0}
```

has nonnegative coefficients in the polynomial ring $`\mathbb Z[a,b,x]`$. [Deb’s current problem P1.9](https://bishaldeb.com/positivity/themes/SMSCHTP/hankel.html) states the same conjecture with precisely this recurrence and unweighted normalization.

## Theorem

For the polynomials just defined, the following polynomial identity holds:

```math
\boxed{
\det\begin{pmatrix}
P_0&P_1&P_2\\
P_1&P_2&P_3\\
P_2&P_3&P_4
\end{pmatrix}
=2x^3\bigl[(a+b)(2a+b)(3a+b)-2a^2x\bigr].
}
```

Consequently, Zhu’s conjecture is false. Its first three rows and columns already have a minor with coefficient

```math
[a^2b^0x^4]\det H[\{0,1,2\},\{0,1,2\}]=-4.
```

The same identity gives a full real counterexample region: for every $`a>0`$ and $`b\ge0`$, the Hankel matrix is not totally nonnegative whenever

```math
x>\frac{(a+b)(2a+b)(3a+b)}{2a^2}.
```

This includes strictly positive parameters $`a,b,x`$. It is an exact obstruction to the complete conjecture, without a limiting or numerical hypothesis.

## Proof

Put

```math
c=a+b,\qquad d=4a+2b,\qquad e=9a+3b.
```

These are the recurrence weights at $`k=1,2,3`$. Repeated substitution into the defining recurrence gives

```math
\begin{aligned}
P_0&=1,\\
P_1&=x,\\
P_2&=cx+x^2,\\
P_3&=c^2x+(c+d)x^2+x^3,\\
P_4&=c^3x+(c^2+cd+d^2)x^2+(c+d+e)x^3+x^4.
\end{aligned}
```

For completeness, the nonzero entries in rows two through four are respectively

```math
(c,1),\qquad(c^2,c+d,1),\qquad
(c^3,c^2+cd+d^2,c+d+e,1).
```

For example, the second entry of row four is
$`c^2+d(c+d)`$, and its third is $`(c+d)+e`$. Thus the displayed expressions use the literal triangle recurrence, not an assumed generating-function formula.

Subtract $`P_1`$ times the first row from the second row of the displayed Hankel matrix, and $`P_2`$ times the first row from the third. Expanding down the first column yields

```math
\Delta_3=(P_2-P_1^2)(P_4-P_2^2)-(P_3-P_1P_2)^2.
```

The three differences are

```math
\begin{aligned}
P_2-P_1^2&=cx,\\
P_3-P_1P_2&=c^2x+dx^2,\\
P_4-P_2^2&=c^3x+(cd+d^2)x^2+(-c+d+e)x^3.
\end{aligned}
```

Therefore

```math
\begin{aligned}
\Delta_3
&=cx\bigl[c^3x+(cd+d^2)x^2+(-c+d+e)x^3\bigr]
 -(c^2x+dx^2)^2\\
&=cd(d-c)x^3+(cd+ce-c^2-d^2)x^4.
\end{aligned}
```

Substitution of $`c,d,e`$ gives the two exact identities

```math
cd(d-c)=2(a+b)(2a+b)(3a+b),\qquad
cd+ce-c^2-d^2=-4a^2.
```

This proves the determinant formula. Its negative coefficient disproves coefficientwise Hankel total positivity. For $`a>0,b\ge0`$ and $`x`$ above the stated threshold, $`2x^3>0`$ and the bracket is negative, proving the real counterexample assertion. ∎

## Normalization audit

The same source immediately introduces the factorial-weighted triangle

```math
\widetilde J_{n,k}=k!J_{n,k},\qquad
\widetilde P_n(x)=\sum_{k=0}^n k!J_{n,k}x^k.
```

Its Proposition 5.7 proves coefficientwise Hankel total positivity for this weighted sequence. That sequence has a different recurrence: the coefficient of $`\widetilde J_{n-1,k-1}`$ is $`k`$. The present determinant uses coefficient one in that position throughout. This disproof concerns exactly the preceding unweighted conjecture.

The 2018 paper cited nearby, [arXiv:1609.01544v2](https://arxiv.org/pdf/1609.01544), proves strong log-convexity preservation for Jacobi–Stirling transformations in §4.2. Its full text contains no Hankel assertion. The date 2018 is therefore reported as Zhu’s retrospective attribution in the 2024 source, rather than as a claim that the conjecture appears verbatim in the 2018 article.

## Exact illustrations and verification scope

At $`a=b=1`$, the formula reduces to $`4x^3(12-x)`$, so every $`x>12`$ gives a strictly negative determinant. For example, $`x=13`$ gives $`-8788`$. At $`a=1,b=0`$, it reduces to $`4x^3(3-x)`$.

These evaluations illustrate the all-parameter identity; the proof does not depend on selecting a numerical witness. An independent sparse-integer-polynomial verifier reconstructs the triangle directly from its recurrence and expands the determinant by its six permutations. It checks the full polynomial identity and the negative monomial. That finite algebra check supplements the written proof.

### `SOURCES.md`

# Zhu’s generalized Jacobi–Stirling conjecture

Prior-resolution review conducted 21 November 2026. The search found no earlier proof or disproof of the exact unweighted Hankel-total-positivity statement. This records the sources and search scope; a negative search result cannot establish absolute priority.

## Exact statement and normalization

1. Bao-Xuan Zhu, *Coefficientwise Hankel-total positivity of the row-generating polynomials for the output matrices of certain production matrices*, Advances in Mathematics 444 (2024), 109695. DOI: https://doi.org/10.1016/j.aim.2024.109695 . Author manuscript: https://arxiv.org/pdf/2202.03793 (version 2, 22 April 2024). Section 5.2, printed page 24, equation (5.10), defines the recurrence with coefficient one on the entry in the previous column and quadratic weight on the same column. The next paragraph explicitly conjectures coefficientwise Hankel total positivity of its unweighted row polynomials. It retrospectively attributes the conjecture to the author in 2018. The journal pagination and the manuscript pagination differ: Deb points to journal page 26.
2. Bishal Deb, *Positivity problems in enumerative and algebraic combinatorics*, Theme 1, problem P1.9: https://bishaldeb.com/positivity/themes/SMSCHTP/hankel.html . The page currently labels the exact conjecture open and gives the recurrence, initial conditions, unweighted row sum, three indeterminates, and Zhu attribution. It also distinguishes the older log-convexity results. This is evidence about the recorded status, not a substitute for checking the original source.
3. In the 2024 paper, Proposition 5.7 proves the factorial-weighted sequence, with entries multiplied by k!. This changes the coefficient in the previous-column recurrence term from one to k. It does not imply the unweighted statement. Both the proposed disproof and the independent checker use the unweighted recurrence throughout.

## Closely related literature examined

| Source | Actual relevant result or scope | Relation to the target |
|---|---|---|
| Zhu, *Some positivities in certain triangular arrays*, Proceedings of the AMS 142 (2014), 2943–2952, DOI https://doi.org/10.1090/S0002-9939-2014-12008-9 ; author-uploaded text https://www.researchgate.net/publication/289527040_Some_positivities_in_certain_triangular_arrays | Theorem 2.1 is total positivity of the lower triangular array; Theorem 2.4 is row real-rootedness; Theorem 2.7 and Corollary 3.3(ii) give strong q-log-convexity. | None is the claimed positivity of all orders of Hankel minors of the row sequence. The full author-uploaded text was inspected. The direct AMS PDF returned an access error. |
| Zhu, *q-log-convexity from linear transformations and polynomials with only real zeros*, European Journal of Combinatorics 73 (2018), 231–246, https://arxiv.org/pdf/1609.01544 , DOI https://doi.org/10.1016/j.ejc.2018.06.003 | Section 4.2 treats Jacobi–Stirling transformations and strong q-log-convexity. | No Hankel statement was located in the full manuscript. The 2018 date for the conjecture is therefore cited through the 2024 paper's retrospective statement. |
| Andrews, Egge, Gawronski and Littlejohn, *The Jacobi–Stirling numbers*, Journal of Combinatorial Theory A 120 (2013), 288–303, https://www.ericegge.net/papers/JS.pdf , DOI https://doi.org/10.1016/j.jcta.2012.08.006 | Combinatorial interpretations, recurrence identities, real-rootedness and related properties of Jacobi–Stirling numbers. | The full manuscript has no occurrence of “Hankel” or “moment”. Its row table agrees with the recurrence used in the proof after the parameter substitution. |
| Mongelli, *Total positivity properties of Jacobi–Stirling numbers*, https://www.sciencedirect.com/science/article/pii/S0196885811000911 | Total positivity of Jacobi–Stirling triangles and Pólya frequency properties of rows and columns. | Lower triangular and Toeplitz positivity are different from Hankel positivity of the sequence of row polynomials. The bibliographic record and the account in Zhu 2014 were checked; no claim of a full-text audit of this item is made. |
| Zhu, *Stieltjes moment properties and continued fractions from combinatorial triangles*, Advances in Applied Mathematics 130 (2021), 102232, https://arxiv.org/pdf/2007.14924 | Criteria for triangles with a different recurrence whose coefficients are affine in n and k, along with an additional second previous-column term. | The full manuscript has no Jacobi–Stirling or central-factorial discussion. It supplies no resolution located for the quadratic unweighted triangle. |
| Zhu, *Coefficientwise total positivity and Stieltjes moment properties from Riordan arrays*, Journal of the London Mathematical Society (2026), https://doi.org/10.1112/jlms.70450 | Riordan-array criteria and Fuss–Narayana–Riordan applications. | The current publisher record does not report a Jacobi–Stirling resolution. Only the publisher record and available text were screened; this is not claimed as an exhaustive theorem-by-theorem audit. |
| Zhu, *Coefficientwise Hankel-total positivity from a universal cumulant lifting*, https://arxiv.org/pdf/2611.01172 (2026) | Universal cumulant criteria, functional-digraph polynomials, tree families, and other lifted sequences. | The full 80-page manuscript was screened; no Jacobi–Stirling discussion or exact resolution was located. |

The distinctions in this table matter. A lower triangular coefficient array can be totally positive and its row polynomials can be real-rooted and strongly log-convex, while the Hankel matrix of those row polynomials has a negative third-order determinant. The explicit polynomial in PROOF.md demonstrates precisely this situation.

## Search coverage

Both available public-web search engines were used, including the stronger engine for primary-source and current-status checks. Queries included the following exact phrases and combinations, with hyphen, en-dash, and unhyphenated name variants:

```text
"Jacobi-Stirling" "Hankel" counterexample conjecture
"Jacobi-Stirling" "Hankel" "counterexamples"
"Jacobi–Stirling" "counterexample"
"Jacobi-Stirling" "negative coefficient"
"Jacobi-Stirling" "counterexample" "moment"
"Jacobi-Stirling" "Hankel" "3x3"
"Jacobi-Stirling" "Hankel" "-4"
"Jacobi Stirling" "Hankel" "negative"
"generalized Jacobi" "total positivity" conjecture
"generalized Jacobi-Stirling" "false"
"generalised Jacobi" "Hankel" disproved
"Zhu" "Jacobi-Stirling" "disproved"
"Zhu" "Jacobi-Stirling" "conjecture" 2026
"Jacobi-Stirling" "conjecture" "Hankel" 2025 2026
"Legendre-Stirling" "Stieltjes" negative
"central factorial" "Stieltjes moment" "polynomials"
"central factorial" "Stieltjes" counterexample
"central factorial" "Hankel" "polynomials"
"Some positivities in certain triangular array" pdf
"Stieltjes moment properties and continued fractions from combinatorial triangles" arxiv
```

Searches also included the full 2024 paper title, the DOI, site-restricted searches of public mathematical solution archives, and GitHub issue searches for Jacobi–Stirling with Hankel. The returned nearby material concerned different row-real-rootedness problems, triangle total positivity, strong log-convexity, or the already-proved factorial-weighted sequence.

GitHub code search was used on the public solution repositories `PrincipiaMathOrg/math-solutions`, `KnowledgeSense/math`, `pudim-project/pudim-ai-demo-zetalaw`, `the-omega-institute/trureturing`, and `qqliu/CoPEER`. The broad query `Jacobi Stirling Hankel` returned unrelated files where separate terms occurred; exact quoted queries `"Jacobi-Stirling"`, `"Jacobi–Stirling"`, `"Jacobi Stirling"`, and the pair `"central factorial" "Hankel"` returned no matching files in those repositories. These search results are subject to the connector's indexing and matching limits.

The repository's existing research and relevant issues were checked to avoid counting an existing result. Issue 163 records this candidate and its independent review. Related targets ruled out earlier in this research campaign, such as the already-resolved Kadankova–Simon–Wang infinite-divisibility question and Ulgenes's inverse-gamma conjecture, are not counted as new resolutions.

## Review conclusion

The exact original statement, independent current catalog, and normalization all match the symbolic disproof. The checked literature and public solution archives did not reveal an earlier resolution. That supports recording the disproof as a new result subject to external priority corrections. The mathematical assertion itself is the all-parameter polynomial identity in PROOF.md and does not depend on the completeness of a literature search.

## Reproduction

Run `python verify.py` in this directory. It uses only Python's standard library. The expected output includes the five nonzero terms with exponent triples `(a,b,x)`:

```text
[((0, 3, 3), 2), ((1, 2, 3), 12), ((2, 0, 4), -4),
 ((2, 1, 3), 22), ((3, 0, 3), 12)]
```

The checker builds each coefficient from the recurrence, forms the rows, and computes the determinant from its six permutations. This differs from the row-operation derivation in the written proof.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/ZhuJacobiStirling.lean` (5.0 KB)

```lean
import Mathlib.Tactic.NormNum
import Mathlib.Tactic.Ring
import Mathlib.Tactic.FinCases
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Positivity
import Mathlib.Algebra.MvPolynomial.Eval
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Algebra.BigOperators.Group.Finset.Basic

/-!
# Zhu's generalized Jacobi–Stirling counterexample

Variables 0, 1 and 2 of `Poly` are the source parameters a, b and x.
The rows are constructed from the source recurrence, not from precomputed
polynomials. `zhu_conjecture_false` negates coefficientwise nonnegativity for
all finite Hankel minors; `exact_coefficient` identifies the negative entry.
-/

namespace Zhu

variable {R : Type*} [CommRing R]

def entry (a b : R) : ℕ → ℕ → R
  | 0, 0 => 1
  | 0, _ + 1 => 0
  | n + 1, 0 => (a * 0^2 + b * 0) * entry a b n 0
  | n + 1, k + 1 => entry a b n k + (a * ((k + 1 : ℕ) : R)^2 + b * ((k + 1 : ℕ) : R)) * entry a b n (k + 1)

theorem entry_eq_zero_of_lt (a b : R) {n k : ℕ} (h : n < k) : entry a b n k = 0 := by
  induction n generalizing k with
  | zero => cases k with
    | zero => omega
    | succ k => rfl
  | succ n ih =>
    cases k with
    | zero => omega
    | succ k =>
      simp only [entry]
      rw [ih (by omega), ih (by omega)]
      simp

def row (a b x : R) (n : ℕ) : R :=
  ∑ k ∈ Finset.range (n + 1), entry a b n k * x ^ k

def hankel3 (a b x : R) : R :=
  let p := row a b x
  p 0 * (p 2 * p 4 - p 3 * p 3) -
    p 1 * (p 1 * p 4 - p 3 * p 2) +
    p 2 * (p 1 * p 3 - p 2 * p 2)

def hankelMatrix (a b x : R) : Matrix (Fin 3) (Fin 3) R :=
  fun i j => row a b x (i.val + j.val)

theorem matrix_det (a b x : R) : (hankelMatrix a b x).det = hankel3 a b x := by
  rw [Matrix.det_fin_three]
  simp [hankelMatrix, hankel3]
  ring

theorem determinant_identity (a b x : R) :
    hankel3 a b x = 2*x^3*((a+b)*(2*a+b)*(3*a+b)-2*a^2*x) := by
  simp [hankel3, row, entry, Finset.sum_range_succ]
  ring

theorem negative_region {K : Type*} [Field K] [LinearOrder K] [IsStrictOrderedRing K] (a b x : K)
    (ha : 0 < a) (hb : 0 ≤ b)
    (hx : (a+b)*(2*a+b)*(3*a+b)/(2*a^2) < x) :
    hankel3 a b x < 0 := by
  have hd : 0 < 2*a^2 := by positivity
  have hprod := (div_lt_iff₀ hd).mp hx
  have hxpos : 0 < x := by
    have hn : 0 ≤ (a+b)*(2*a+b)*(3*a+b) := by positivity
    have hq : 0 ≤ (a+b)*(2*a+b)*(3*a+b)/(2*a^2) := div_nonneg hn hd.le
    exact lt_of_le_of_lt hq hx
  rw [determinant_identity]
  have hf : 0 < 2*x^3 := by positivity
  apply mul_neg_of_pos_of_neg hf
  nlinarith

abbrev Poly := MvPolynomial (Fin 3) ℤ

noncomputable def determinant : Poly := hankel3 (MvPolynomial.X 0) (MvPolynomial.X 1) (MvPolynomial.X 2)

def valuation (i : Fin 3) : ℤ := if i = 2 then 13 else 1

theorem eval_determinant : MvPolynomial.eval valuation determinant = -8788 := by
  rw [determinant, determinant_identity]
  norm_num [valuation]

noncomputable def targetDegree : Fin 3 →₀ ℕ := Finsupp.single 0 2 + Finsupp.single 2 4

theorem exact_coefficient : determinant.coeff targetDegree = -4 := by
  rw [determinant, determinant_identity]
  ring_nf
  simp only [MvPolynomial.X, MvPolynomial.monomial_pow, one_pow,
    MvPolynomial.monomial_mul_monomial, one_mul]
  rw [show (12 : Poly) = MvPolynomial.C (12 : ℤ) by norm_num,
      show (22 : Poly) = MvPolynomial.C (22 : ℤ) by norm_num,
      show (2 : Poly) = MvPolynomial.C (2 : ℤ) by norm_num,
      show (4 : Poly) = MvPolynomial.C (4 : ℤ) by norm_num]
  simp only [mul_comm (MvPolynomial.monomial _ _) (MvPolynomial.C _),
    MvPolynomial.coeff_C_mul, AddMonoidAlgebra.coeff_add,
    AddMonoidAlgebra.coeff_sub, Finsupp.add_apply, Finsupp.sub_apply,
    MvPolynomial.coeff_monomial]
  simp [targetDegree, Finsupp.ext_iff, Fin.forall_fin_succ]

/-- The source asserts coefficientwise positivity for every finite Hankel minor. -/
noncomputable def coefficientwiseHankelTotalPositive : Prop :=
  ∀ (n : ℕ) (I J : Fin n → ℕ), StrictMono I → StrictMono J →
    ∀ d, (Matrix.det (fun i j =>
      row (MvPolynomial.X 0 : Poly) (MvPolynomial.X 1) (MvPolynomial.X 2) (I i + J j))).coeff d ≥ 0

theorem zhu_conjecture_false : ¬ coefficientwiseHankelTotalPositive := by
  intro h
  have hm : StrictMono (fun i : Fin 3 => i.val) := fun _ _ h => h
  have hh := h 3 (fun i => i.val) (fun i => i.val) hm hm targetDegree
  change 0 ≤ ((hankelMatrix (MvPolynomial.X 0 : Poly) (MvPolynomial.X 1)
    (MvPolynomial.X 2)).det).coeff targetDegree at hh
  rw [matrix_det] at hh
  change 0 ≤ determinant.coeff targetDegree at hh
  rw [exact_coefficient] at hh
  norm_num at hh

theorem eval_nonneg_of_coeff_nonneg (p : Poly)
    (hp : ∀ d, 0 ≤ p.coeff d) :
    0 ≤ MvPolynomial.eval valuation p := by
  rw [MvPolynomial.eval_eq]
  apply Finset.sum_nonneg
  intro d hd
  apply mul_nonneg (hp d)
  apply Finset.prod_nonneg
  intro i hi
  apply pow_nonneg
  fin_cases i <;> norm_num [valuation]

theorem coefficientwise_counterexample :
    ¬ ∀ d, 0 ≤ determinant.coeff d := by
  intro h
  have h' := eval_nonneg_of_coeff_nonneg determinant h
  rw [eval_determinant] at h'
  norm_num at h'

end Zhu
```

