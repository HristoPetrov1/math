# 25. Vishnyakova 根半径猜想

- **英文原名**: Vishnyakova's conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/vishnyakova-root-radius/`
- **Matched Lean Files**: `lean/Conjectures/VishnyakovaOriginal.lean`, `lean/Conjectures/VishnyakovaTransform.lean`

---

## 文字说明与证明

### `README.md`

# Vishnyakova's conjecture

An ordinary proof of the full outer-radius conjecture, including its weighted formulation. Internally reviewed on 21 November 2026; not externally peer reviewed. The documented priority search found no earlier full resolution and records earlier partial results and access limits.

For $`\beta>0`$, define $`L_\beta`$ by sending $`z^{\underline{k}}/(\beta)_k`$ to $`w^k`$. If a real polynomial $`P`$ has degree $`n`$ and every root of $`L_\beta(P)`$ belongs to $`[-1,0]`$, then every root $`z`$ of $`P`$ satisfies

```math
\left|z+\frac\beta2\right|\le n-1+\frac\beta2.
```

Hence the largest possible root modulus in this class is exactly $`n-1+\beta`$, attained by $`(z+\beta)_n`$. At $`\beta=1`$, this proves the original conjecture for polynomials whose samples at nonnegative integers form a totally positive sequence. The original and weighted statements are one conjecture family.

The proof extends an earlier equal-parameter tridiagonal argument to complex upper-half-plane parameters, then uses Grace–Walsh–Szegő polarization and Hurwitz's theorem to handle arbitrary independent parameters. The real-root bounds follow from positivity and reflection.

- [Complete proof](PROOF.md).
- [Source and priority audit](SOURCE_AUDIT.md).
- [Analysis review](ANALYSIS_REVIEW.md) and [root review](ROOT_REVIEW.md).
- [Exact algebra verifier](verify.py): run `python verify.py`; all 73 checks pass.
- [GitHub investigation](https://github.com/1337isnot1337/solved-conjectures/issues/182).

The original source is Anna Vishnyakova, *Polynomials interpolated totally positive sequences*, arXiv:2607.06207v1, Open Problem 6.2. The weighted source is her *Polynomially Deformed Normalized Pochhammer Sequences Having Generating Functions With Only Real Non-positive Zeros*, arXiv:2608.03723v1, Open Problem 7.2. Full source links and exact scope are in the audit.

## Lean verification

Lean verifies both the original sampled-sequence theorem and the weighted
transform-class theorem for every positive degree and positive weight.
The original class uses every finite ordered minor of the infinite Toeplitz
matrix of the actual polynomial samples. Lean derives the transform condition
from these minors, including initial zero samples.

The proof establishes the centered disks and the exact greatest root moduli.
For the original class, the disk has center `-1/2` and radius `n-1/2`.
The radius `n` is attained by a polynomial with samples `choose(k+n,n)`.
Every finite ordered Toeplitz minor of this extremizer is proved nonnegative.

The formal proof constructs the actual normalized falling-factorial transform.
It proves its inverse and degree identity, polarization through polar
derivatives, and the recurrence vector for the tridiagonal argument.

All 17 modules passed strict source checks, the complete declaration and axiom
audit, and independent stock-kernel replay. The audit covers 439 declarations,
including 387 theorem declarations and 172 private declarations.
All 66 required endpoints passed. See the
[verification receipt](../../docs/verification/lean-vishnyakova-20261121/complete-receipt.json),
[original theorem](../../lean/Conjectures/VishnyakovaOriginal.lean), and
[weighted theorem](../../lean/Conjectures/VishnyakovaTransform.lean).
The combined repository gate remains a separate pending check.

### `PROOF.md`

# Vishnyakova's conjecture

21 November 2026. Ordinary proof, independently reviewed internally. The source and bounded priority audit are in SOURCE_AUDIT.md. No external peer review or exhaustive priority guarantee is claimed. No numerical root computation is used in the proof.

## Statement and source

Anna Vishnyakova's *Polynomials interpolated totally positive sequences*, [arXiv:2607.06207v1](https://borowiecki.dev/pdf/2607.06207), Open Problem 6.2, printed page 24, conjectures the following. Among real polynomials of degree $`n`$ whose values at nonnegative integers form a totally positive sequence, the largest possible modulus of a complex zero is $`n`$.

Her later paper *Polynomially Deformed Normalized Pochhammer Sequences Having Generating Functions With Only Real Non-positive Zeros*, [arXiv:2608.03723v1](https://www.researchgate.net/publication/411305396_Polynomially_Deformed_Normalized_Pochhammer_Sequences_Having_Generating_Functions_With_Only_Real_Non-positive_Zeros), Open Problem 7.2, printed page 27, states the full weighted form below. Both assertions are treated as one conjecture family.

Fix $`\beta>0`$. Write $`(\beta)_k=\beta(\beta+1)\cdots(\beta+k-1)`$ and $`z^{\underline{k}}=z(z-1)\cdots(z-k+1)`$, with empty products equal to one. Define the linear map

```math
L_\beta\!\left(\sum_{k=0}^n q_k
 \frac{z^{\underline{k}}}{(\beta)_k}\right)(w)
 =\sum_{k=0}^nq_kw^k.
```

Let $`U_{n,\beta}`$ consist of the degree-$`n`$ real polynomials $`P`$ such that all zeros of $`L_\beta(P)`$ lie in $`[-1,0]`$. Multiplying $`P`$ by a nonzero constant does not affect any zero under discussion. The weighted conjecture says

```math
\sup_{P\in U_{n,\beta}}
 \max\{|z|:P(z)=0\}=n-1+\beta.
```

For $`\beta=1`$, the equivalence with totally positive sampled sequences is proved in Section 1 of the first paper. The weighted class is defined by the transformed polynomial, without claiming that every noninteger-weight generating function is itself a totally positive generating function.

We prove the stronger disk theorem.

An earlier [7 October 2026 public report](https://github.com/10m-u/open-problems-catalog/blob/ca8d4d44ba3db527f19f28928c240168f545ecfe/solutions/b3-continuation-2026-10-07/interpolation/REPORT.md) already proved this disk bound for $`\beta=1`$ through degree five, and for equal parameters in every degree. Its all-degree equal-parameter argument includes the generating function, three-term recurrence, and tridiagonal representation used below in weighted form. The report explicitly leaves independent parameters in every degree open. The new step here is the exclusion for complex upper-half-plane parameters and the consequent polarization argument, which handles all independent real parameters at all degrees.

**Theorem.** If $`\beta>0`$, $`n\ge 1`$, and $`P\in U_{n,\beta}`$, then every zero of $`P`$ lies in

```math
\left|z+\frac\beta2\right|\le n-1+\frac\beta2.
\tag{1}
```

Consequently the weighted conjecture holds, including its sharp constant. In particular, Vishnyakova's original radius is exactly $`n`$ for every degree $`n`$.

## 1. A symmetric multiaffine family

Normalize $`L_\beta(P)`$ to be monic and factor it as

```math
Q(w)=\prod_{i=1}^n(w+a_i),\qquad 0\le a_i\le1.
```

Then $`P`$ is a positive or negative constant times

```math
F_{n,\beta}(z;\mathbf a)
 =\sum_{k=0}^n e_{n-k}(a_1,\ldots,a_n)
             \frac{z^{\underline{k}}}{(\beta)_k}.
\tag{2}
```

For each fixed $`z`$, this is symmetric and multiaffine in the $`a_i`$. Its leading coefficient as a polynomial in $`z`$ is always $`1/(\beta)_n`$, independently of every parameter. We first allow the parameters to be complex, and later real without any interval restriction.

On the diagonal define the monic polynomial

```math
p_n(z;t)=(\beta)_nF_{n,\beta}(z;t,\ldots,t)
 =(\beta)_n\sum_{k=0}^n\binom nk t^{n-k}
                    \frac{z^{\underline{k}}}{(\beta)_k}.
\tag{3}
```

These polynomials obey

```math
p_0=1,\qquad p_1=z+\beta t,
```

```math
p_{n+1}(z;t)
 =[z-n+(2n+\beta)t]p_n(z;t)
   +t(1-t)n(n+\beta-1)p_{n-1}(z;t).
\tag{4}
```

For completeness, their exponential generating series is the formal identity

```math
\sum_{n\ge0}\frac{p_n(z;t)}{n!}u^n
 =\frac{(1+(1-t)u)^z}{(1-tu)^{z+\beta}}.
\tag{5}
```

It follows by inserting (3), putting $`n=k+j`$, summing $`(\beta+k)_j(tu)^j/j!`$, and using the generalized binomial expansion in $`k`$. If the right side is $`G`$, then

```math
[1+(1-2t)u-t(1-t)u^2]G'
 =[z+\beta t+\beta t(1-t)u]G.
```

Comparison of coefficients gives (4). Thus no orthogonality assumption or restriction that $`t`$ be real is required.

## 2. A reciprocal-segment lemma

**Lemma.** Suppose $`\mathop{\mathrm{Im}} u<0`$, choose either square root of $`1-u^2`$, and let $`-1\le \kappa\le 1`$. If

```math
w=u+i\kappa\sqrt{1-u^2}
```

has positive imaginary part, then $`|w|<1`$.

**Proof.** The endpoints

```math
r=u+i\sqrt{1-u^2},\qquad s=u-i\sqrt{1-u^2}
```

satisfy $`rs=1`$. Neither endpoint is real: otherwise both would be real and so would $`u`$. Their imaginary parts have opposite signs. Relabel them so that $`\mathop{\mathrm{Im}} r>0`$, hence $`s=1/r`$. Since

```math
2\mathop{\mathrm{Im}}u
 =\mathop{\mathrm{Im}}r\left(1-\frac1{|r|^2}\right)<0,
```

we have $`|r|<1`$. The line segment joining $`r`$ to $`1/r`$ meets the real axis at

```math
x_0=\frac{2\mathop{\mathrm{Re}}r}{1+|r|^2}.
```

Here $`|x_0|<1`$, because $`r`$ is nonreal. The part of this segment above the real axis joins the two points $`r`$ and $`x_0`$ in the open unit disk, and therefore lies in that disk by convexity. Every allowed $`w`$ lies on the segment. This proves the claim. The choice of square root only exchanges the endpoints. QED.

## 3. A diagonal zero-exclusion theorem

Let $`H=\{t:\mathop{\mathrm{Im}}t>0\}`$ and put

```math
\Omega_{n,\beta}
 =\left\{z:\mathop{\mathrm{Im}}z>0,
     \left|z+\frac\beta2\right|>n-1+\frac\beta2\right\}.
\tag{6}
```

We show

```math
p_n(z;t)\ne0\qquad(z\in\Omega_{n,\beta},\ t\in H).
\tag{7}
```

Let $`D=\mathop{\mathrm{diag}}(0,1,\ldots,n-1)`$ and let the real symmetric matrix $`K`$ have zero diagonal and off-diagonal entries

```math
K_{j-1,j}=K_{j,j-1}=\sqrt{j(j+\beta-1)},
\qquad 1\le j\le n-1.
```

Choose either square root $`s`$ of $`t(1-t)`$ and define

```math
J_n(t)=D-t(2D+\beta I)+isK.
\tag{8}
```

The determinant recurrence for this tridiagonal matrix and (4) give

```math
\det(zI-J_n(t))=p_n(z;t).
\tag{9}
```

Suppose, toward a contradiction, that $`z\in \Omega_{n,\beta}`$ is an eigenvalue for some $`t\in H`$. Choose an eigenvector $`v`$ with $`v^* v=1`$, and write

```math
d=v^*Dv\in[0,n-1],\qquad k=v^*Kv\in\mathbb R.
```

The second quantity is real because $`K`$ is Hermitian, even though both the eigenvector and $`J_n(t)`$ may be complex. Cauchy's elementary inequality gives

```math
\begin{aligned}
|k|
&\le2\sum_{j=1}^{n-1}\sqrt{j(j+\beta-1)}
                   |v_j|\,|v_{j-1}|\\
&\le\sum_{j=1}^{n-1}
  \bigl(j|v_j|^2+(j+\beta-1)|v_{j-1}|^2\bigr)\\
&=2d+\beta-(n+\beta-1)|v_{n-1}|^2
 \le2d+\beta.
\end{aligned}
\tag{10}
```

For $`n=1`$ the empty sum is zero and the same identity holds. Put

```math
c=d+\frac\beta2>0,\quad
\kappa=\frac{k}{2d+\beta}\in[-1,1],\quad u=1-2t.
```

Taking $`v^* J_n(t) v=z`$, and choosing $`\sqrt{1-u^2}=2s`$, gives

```math
z+\frac\beta2
 =c\left(u+i\kappa\sqrt{1-u^2}\right).
\tag{11}
```

Here $`\mathop{\mathrm{Im}} u<0`$. Since $`\mathop{\mathrm{Im}} z>0`$, the reciprocal-segment lemma applies to the bracket in (11), so

```math
\left|z+\frac\beta2\right|<c
 \le n-1+\frac\beta2.
```

This contradicts (6) and establishes (7).

## 4. Polarization and real specialization

Fix $`z\in \Omega_{n,\beta}`$. By (7), the diagonal polynomial
$`t\longmapsto F_{n,\beta}(z;t,\ldots,t)`$ has no zero in the open upper half-plane. The Grace–Walsh–Szegő coincidence theorem for the convex circular domain $`H`$ therefore implies

```math
F_{n,\beta}(z;a_1,\ldots,a_n)\ne0
 \quad\text{whenever every }a_i\in H.
\tag{12}
```

The hypotheses are exactly symmetry and multiaffinity in the parameters, established in Section 1. The upper half-plane is convex, so no additional degree condition is needed. A primary reference is Borcea–Brändén, [*The Lee–Yang and Pólya–Schur Programs. II*](https://arxiv.org/pdf/0809.3087), Theorem 1.1 on printed page 4; their Theorem 2.1 gives a more general form.

Now fix arbitrary **real** parameters $`a_1,\ldots,a_n`$. For every $`\epsilon>0`$, the polynomial

```math
z\longmapsto F_{n,\beta}(z;a_1+i\epsilon,\ldots,a_n+i\epsilon)
```

has no zero on $`\Omega_{n,\beta}`$, by (12). These polynomials converge locally uniformly there to $`F_{n,\beta}(z;\mathbf a)`$. The domain in (6) is connected. Hurwitz's theorem shows that the limit is either zero-free there or identically zero. Its fixed, nonzero leading coefficient $`1/(\beta)_n`$ excludes the latter possibility. Thus it has no zero on $`\Omega_{n,\beta}`$. Its coefficients are real, so conjugation gives the same conclusion in the lower half-plane.

We have proved a statement stronger than the nonreal part needed below: for **every real parameter vector** $`a`$, every nonreal zero of (2) belongs to the disk in (1).

## 5. Real zeros and sharpness

Restore $`0\le a_i\le 1`$. For real $`z>n-1`$, every falling factorial in (2) is positive, the coefficients are nonnegative, and the coefficient of the term of degree $`n`$ is one. Hence $`F_{n,\beta}(z;\mathbf a)>0`$.

We use the reflection identity

```math
F_{n,\beta}(-z-\beta;\mathbf a)
 =(-1)^nF_{n,\beta}(z;\mathbf1-\mathbf a).
\tag{13}
```

Here is a direct derivation. For any polynomial $`Q(w)=\sum_jq_jw^j`$, the finite Chu–Vandermonde identity is

```math
\sum_{k=0}^j\binom jk
       \frac{z^{\underline{k}}}{(\beta)_k}
 =\frac{(z+\beta)_j}{(\beta)_j}.
```

Expanding $`Q(-w-1)`$ contributes an overall factor $`(-1)^j`$ for its term of degree $`j`$. Applying $`L_\beta^{-1}`$ therefore gives

```math
L_\beta^{-1}[Q(-w-1)](z)
 =(L_\beta^{-1}Q)(-z-\beta).
```

For $`Q(w)=\prod_i(w+a_i)`$, its reflected polynomial is
$`(-1)^n\prod_i(w+1-a_i)`$, yielding (13). It is also formula (12) in Vishnyakova's later paper.

Since every $`1-a_i`$ is still in $`[0,1]`$, (13) excludes real zeros below $`-\beta-n+1`$. Thus all real zeros lie in $`[-\beta-n+1,n-1]`$, which is the real diameter of (1). Section 4 already bounds every nonreal zero, proving the disk theorem.

Finally choose all $`a_i=1`$. The same finite Vandermonde identity gives

```math
F_{n,\beta}(z;1,\ldots,1)
 =\frac{(z+\beta)_n}{(\beta)_n}.
```

It has the zero $`z=-(\beta+n-1)`$ and belongs to $`U_{n,\beta}`$ because its transform is $`(w+1)^n`$. On the other hand, (1) implies $`|z|\le n-1+\beta`$ for every root of every polynomial in that class. The supremum is therefore attained and equals $`n-1+\beta`$. QED.

## Scope

This proves the entire radius conjecture, at all degrees and all positive weights. The original sampled-total-positivity statement is its $`\beta=1`$ instance. They are one resolution, not separate counts. The source's different conjectures about a uniformly nearby zero, gaps between real zeros, and intervals of shifts for even powers are not claimed here.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/VishnyakovaOriginal.lean` (3.2 KB)

```lean
module

public import Conjectures.VishnyakovaTotalPositivity
public import Conjectures.VishnyakovaTotalPositivityExtremal

/-!
# Vishnyakova's original sampled-sequence radius

The class here is defined by all finite ordered minors of the infinite
Toeplitz matrix of the actual values `P(0), P(1), ...`. The necessity theorem
connects that class to the source transform. The binomial extremizer supplies
the sharp lower bound within the sampled-sequence class itself.
-/

@[expose] public section

namespace VishnyakovaRootRadius

open Polynomial

/-- Nonzero real polynomials of degree `n` whose nonnegative-integer samples
form a totally positive sequence, in the source's nonnegative-minor sense. -/
def SampledClass (n : ℕ) (P : ℝ[X]) : Prop :=
  P ≠ 0 ∧ P.natDegree = n ∧ Matrix.IsTotallyNonneg (fun i j : ℕ =>
    if i ≤ j then P.eval ((j - i : ℕ) : ℝ) else 0)

theorem SampledClass.weighted {n : ℕ} {P : ℝ[X]} (hP : SampledClass n P) :
    WeightedClass 1 (by norm_num) n P :=
  ⟨hP.2.1, VishnyakovaTotalPositivity.sampled_totallyNonneg_rootsInUnitInterval
    P hP.1 hP.2.2⟩

/-- The stronger centered-disk bound for the original sampled-sequence class. -/
theorem original_root_disk (n : ℕ) (hn : 0 < n) (P : ℝ[X])
    (hP : SampledClass n P) (z : ℂ) (hz : (P.map Complex.ofRealHom).eval z = 0) :
    ‖z + ((1 / 2 : ℝ) : ℂ)‖ ≤ (n : ℝ) - 1 / 2 := by
  have h := weighted_root_disk 1 (by norm_num) n hn P hP.weighted z hz
  norm_num at h ⊢
  linarith

theorem original_root_modulus (n : ℕ) (hn : 0 < n) (P : ℝ[X])
    (hP : SampledClass n P) (z : ℂ) (hz : (P.map Complex.ofRealHom).eval z = 0) :
    ‖z‖ ≤ (n : ℝ) := by
  simpa using weighted_root_modulus 1 (by norm_num) n hn P hP.weighted z hz

/-- Root moduli over the literal polynomial class in the original problem. -/
def sampledRootModuli (n : ℕ) : Set ℝ :=
  {r | ∃ P : ℝ[X], SampledClass n P ∧
    ∃ z : ℂ, (P.map Complex.ofRealHom).eval z = 0 ∧ r = ‖z‖}

/-- The radius `n` is attained by a polynomial whose samples are exactly
`choose (k+n) n`, with every finite Toeplitz minor proved nonnegative. -/
theorem original_extremal_polynomial (n : ℕ) (hn : 0 < n) :
    ∃ P : ℝ[X], SampledClass n P ∧
      ∃ z : ℂ, (P.map Complex.ofRealHom).eval z = 0 ∧ ‖z‖ = (n : ℝ) := by
  refine ⟨unitExtremal n, ?_, -(n : ℂ), unitExtremal_root_neg n hn, ?_⟩
  · refine ⟨?_, unitExtremal_natDegree n,
      VishnyakovaTotalPositivity.unitExtremal_sampled_totallyNonneg n⟩
    apply Polynomial.ne_zero_of_natDegree_gt
    rw [unitExtremal_natDegree]
    exact hn
  · simp

/-- The exact original radius, including attainment in the original class. -/
theorem original_radius_isGreatest (n : ℕ) (hn : 0 < n) :
    IsGreatest (sampledRootModuli n) (n : ℝ) := by
  constructor
  · obtain ⟨P, hP, z, hz, hnorm⟩ := original_extremal_polynomial n hn
    exact ⟨P, hP, z, hz, hnorm.symm⟩
  · intro r hr
    obtain ⟨P, hP, z, hz, rfl⟩ := hr
    exact original_root_modulus n hn P hP z hz

theorem original_radius_sup (n : ℕ) (hn : 0 < n) :
    sSup (sampledRootModuli n) = (n : ℝ) :=
  (original_radius_isGreatest n hn).csSup_eq

end VishnyakovaRootRadius
```

### `lean/Conjectures/VishnyakovaTransform.lean` (14.5 KB)

```lean
module

public import Conjectures.VishnyakovaDisk
public import Mathlib.Algebra.Polynomial.Sequence
public import Mathlib.RingTheory.Polynomial.Pochhammer
public import Mathlib.LinearAlgebra.Basis.Basic

/-!
# The source polynomial class and its sharp radius

The linear map `sourceTransform` is the paper's map `L_beta`: it sends the
normalized falling-factorial polynomial of index `k` to `X^k`.  It is an
actual linear equivalence, and its preservation of polynomial degree is
proved from the degree filtration of the two bases.
-/

@[expose] public section

namespace VishnyakovaRootRadius

open Polynomial Module
open scoped BigOperators

noncomputable def normalizedFalling (beta : ℝ) (n : ℕ) : ℝ[X] :=
  Polynomial.C (risingProduct beta n)⁻¹ * descPochhammer ℝ n

theorem normalizedFalling_degree (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) :
    (normalizedFalling beta n).degree = n := by
  rw [normalizedFalling, Polynomial.degree_C_mul
    (inv_ne_zero (risingProduct_pos beta hbeta n).ne'),
    Polynomial.degree_eq_natDegree (monic_descPochhammer ℝ n).ne_zero,
    descPochhammer_natDegree]

noncomputable def fallingSequence (beta : ℝ) (hbeta : 0 < beta) : Polynomial.Sequence ℝ where
  elems' := normalizedFalling beta
  degree_eq' := normalizedFalling_degree beta hbeta

noncomputable def powerSequence : Polynomial.Sequence ℝ where
  elems' := fun n => Polynomial.X ^ n
  degree_eq' := fun n => Polynomial.degree_X_pow n

theorem sequenceLeadingCoeff_isUnit (S : Polynomial.Sequence ℝ) (n : ℕ) :
    IsUnit (S n).leadingCoeff :=
  isUnit_iff_ne_zero.mpr (Polynomial.leadingCoeff_ne_zero.mpr (S.ne_zero n))

noncomputable def fallingBasis (beta : ℝ) (hbeta : 0 < beta) : Basis ℕ ℝ ℝ[X] :=
  (fallingSequence beta hbeta).basis (sequenceLeadingCoeff_isUnit _)

noncomputable def powerBasis : Basis ℕ ℝ ℝ[X] :=
  powerSequence.basis (sequenceLeadingCoeff_isUnit _)

theorem fallingBasis_apply (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) :
    fallingBasis beta hbeta n = normalizedFalling beta n := by
  simp [fallingBasis, fallingSequence]

theorem powerBasis_apply (n : ℕ) : powerBasis n = (Polynomial.X : ℝ[X]) ^ n := by
  simp [powerBasis, powerSequence]

/-- The source's linear transform `L_beta`, defined on all real polynomials. -/
noncomputable def sourceTransform (beta : ℝ) (hbeta : 0 < beta) : ℝ[X] ≃ₗ[ℝ] ℝ[X] :=
  (fallingBasis beta hbeta).repr.trans powerBasis.repr.symm

theorem sourceTransform_normalizedFalling (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) :
    sourceTransform beta hbeta (normalizedFalling beta n) = (Polynomial.X : ℝ[X]) ^ n := by
  rw [← fallingBasis_apply beta hbeta n]
  change powerBasis.repr.symm ((fallingBasis beta hbeta).repr (fallingBasis beta hbeta n)) = _
  rw [Basis.repr_self, Basis.repr_symm_single_one, powerBasis_apply]

theorem sourceTransform_inverse_X_pow (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) :
    (sourceTransform beta hbeta).symm ((Polynomial.X : ℝ[X]) ^ n) = normalizedFalling beta n := by
  apply (sourceTransform beta hbeta).injective
  rw [LinearEquiv.apply_symm_apply, sourceTransform_normalizedFalling]

theorem sourceTransform_inverse_monomial (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (a : ℝ) :
    (sourceTransform beta hbeta).symm (Polynomial.monomial n a) =
      Polynomial.C a * normalizedFalling beta n := by
  have hm : Polynomial.monomial n a = a • (Polynomial.X : ℝ[X]) ^ n := by
    rw [Polynomial.smul_eq_C_mul, Polynomial.C_mul_X_pow_eq_monomial]
  rw [hm, map_smul, sourceTransform_inverse_X_pow, Polynomial.smul_eq_C_mul]

theorem normalizedFalling_eval (beta : ℝ) (n : ℕ) (z : ℂ) :
    ((normalizedFalling beta n).map Complex.ofRealHom).eval z = sourceCoefficient beta z n := by
  simp only [normalizedFalling, Polynomial.map_mul, Polynomial.map_C,
    descPochhammer_map, Polynomial.eval_mul, Polynomial.eval_C,
    descPochhammer_eval_eq_prod_range, Complex.ofRealHom_eq_coe,
    Complex.ofReal_inv, sourceCoefficient, fallingProduct, div_eq_mul_inv]
  ring

/-- Inverting `L_beta` is exactly the coefficient pairing used throughout the
disk proof, with no change of the polynomial or its roots. -/
theorem sourceTransform_inverse_eval (beta : ℝ) (hbeta : 0 < beta) (Q : ℝ[X]) (z : ℂ) :
    (((sourceTransform beta hbeta).symm Q).map Complex.ofRealHom).eval z =
      coefficientPairing (sourceCoefficient beta z) (Q.map Complex.ofRealHom) := by
  induction Q using Polynomial.induction_on' with
  | add Q R hQ hR =>
    simp only [map_add, Polynomial.map_add, Polynomial.eval_add, coefficientPairing_add, hQ, hR]
  | monomial n a =>
    rw [sourceTransform_inverse_monomial]
    simp only [Polynomial.map_mul, Polynomial.map_C, Polynomial.eval_mul,
      Polynomial.eval_C, normalizedFalling_eval, Polynomial.map_monomial,
      coefficientPairing_monomial]

private theorem sequenceBasis_span_degreeLE (S : Polynomial.Sequence ℝ) (n : ℕ) :
    Submodule.span ℝ ((S.basis (sequenceLeadingCoeff_isUnit S)) '' Set.Iic n) =
      Polynomial.degreeLE ℝ n := by
  have hb : (S.basis (sequenceLeadingCoeff_isUnit S) : ℕ → ℝ[X]) = S :=
    funext (S.basis_eq_self (sequenceLeadingCoeff_isUnit S))
  rw [hb]
  exact S.span_degreeLE (fun i hi => sequenceLeadingCoeff_isUnit S i)

theorem sourceTransform_mem_degreeLE (beta : ℝ) (hbeta : 0 < beta) (P : ℝ[X]) (n : ℕ) :
    sourceTransform beta hbeta P ∈ Polynomial.degreeLE ℝ n ↔
      P ∈ Polynomial.degreeLE ℝ n := by
  have hpow : Submodule.span ℝ (powerBasis '' Set.Iic n) = Polynomial.degreeLE ℝ n :=
    sequenceBasis_span_degreeLE powerSequence n
  have hfall : Submodule.span ℝ (fallingBasis beta hbeta '' Set.Iic n) =
      Polynomial.degreeLE ℝ n := sequenceBasis_span_degreeLE (fallingSequence beta hbeta) n
  calc
    sourceTransform beta hbeta P ∈ Polynomial.degreeLE ℝ n ↔
        sourceTransform beta hbeta P ∈ Submodule.span ℝ (powerBasis '' Set.Iic n) := by rw [hpow]
    _ ↔ ↑(powerBasis.repr (sourceTransform beta hbeta P)).support ⊆ Set.Iic n :=
      powerBasis.mem_span_image
    _ ↔ ↑((fallingBasis beta hbeta).repr P).support ⊆ Set.Iic n := by
      change ↑(powerBasis.repr (powerBasis.repr.symm ((fallingBasis beta hbeta).repr P))).support ⊆
        Set.Iic n ↔ ↑((fallingBasis beta hbeta).repr P).support ⊆ Set.Iic n
      rw [LinearEquiv.apply_symm_apply]
    _ ↔ P ∈ Submodule.span ℝ (fallingBasis beta hbeta '' Set.Iic n) :=
      (fallingBasis beta hbeta).mem_span_image.symm
    _ ↔ P ∈ Polynomial.degreeLE ℝ n := by rw [hfall]

theorem sourceTransform_natDegree (beta : ℝ) (hbeta : 0 < beta) (P : ℝ[X]) :
    (sourceTransform beta hbeta P).natDegree = P.natDegree := by
  have hle (n : ℕ) : (sourceTransform beta hbeta P).natDegree ≤ n ↔ P.natDegree ≤ n := by
    simpa only [Polynomial.mem_degreeLE, ← Polynomial.natDegree_le_iff_degree_le] using
      sourceTransform_mem_degreeLE beta hbeta P n
  exact Nat.le_antisymm ((hle P.natDegree).mpr le_rfl)
    ((hle (sourceTransform beta hbeta P).natDegree).mp le_rfl)

theorem sourceTransform_inverse_natDegree (beta : ℝ) (hbeta : 0 < beta) (Q : ℝ[X]) :
    ((sourceTransform beta hbeta).symm Q).natDegree = Q.natDegree := by
  have h := sourceTransform_natDegree beta hbeta ((sourceTransform beta hbeta).symm Q)
  rw [LinearEquiv.apply_symm_apply] at h
  exact h.symm

/-- All complex roots of a real polynomial lie in the real interval `[-1,0]`. -/
def RootsInUnitInterval (Q : ℝ[X]) : Prop :=
  ∀ z : ℂ, (Q.map Complex.ofRealHom).eval z = 0 → z.im = 0 ∧ -1 ≤ z.re ∧ z.re ≤ 0

/-- The exact degree-`n` class `U_(n,beta)` in the source. -/
def WeightedClass (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (P : ℝ[X]) : Prop :=
  P.natDegree = n ∧ RootsInUnitInterval (sourceTransform beta hbeta P)

theorem real_polynomial_factorization (Q : ℝ[X]) (hQ0 : Q ≠ 0) (hQ : RootsInUnitInterval Q) :
    ∃ as : List ℝ, as.length = Q.natDegree ∧ (∀ a ∈ as, 0 ≤ a ∧ a ≤ 1) ∧
      Q.map Complex.ofRealHom = Polynomial.C (Q.map Complex.ofRealHom).leadingCoeff *
        parameterPolynomial as := by
  classical
  let q : ℂ[X] := Q.map Complex.ofRealHom
  have hq0 : q ≠ 0 := Polynomial.map_ne_zero hQ0
  let as : List ℝ := q.roots.toList.map (fun z => -z.re)
  have hroot (z : ℂ) (hz : z ∈ q.roots) : z.im = 0 ∧ -1 ≤ z.re ∧ z.re ≤ 0 := by
    exact hQ z ((Polynomial.mem_roots hq0).mp hz)
  have hlen : as.length = Q.natDegree := by
    dsimp [as]
    rw [List.length_map, Multiset.length_toList,
      ← (IsAlgClosed.splits q).natDegree_eq_card_roots]
    exact Polynomial.natDegree_map _
  have ha : ∀ a ∈ as, 0 ≤ a ∧ a ≤ 1 := by
    intro a ha
    obtain ⟨z, hz, rfl⟩ := List.mem_map.mp ha
    have hr := hroot z (Multiset.mem_toList.mp hz)
    constructor <;> linarith
  have hprod : (q.roots.map (fun z => Polynomial.X - Polynomial.C z)).prod =
      parameterPolynomial as := by
    have hlist : q.roots.toList.map (fun z => Polynomial.X - Polynomial.C z) =
        q.roots.toList.map (fun z => Polynomial.C ((-z.re : ℝ) : ℂ) + Polynomial.X) := by
      apply List.map_congr_left
      intro z hz
      have him := (hroot z (Multiset.mem_toList.mp hz)).1
      have hzreal : z = (z.re : ℂ) := by apply Complex.ext <;> simp [him]
      rw [hzreal]
      simp only [Complex.ofReal_re, Complex.ofReal_neg, Polynomial.C_neg]
      ring
    calc
      _ = (q.roots.toList.map (fun z => Polynomial.X - Polynomial.C z)).prod := by
        rw [← Multiset.prod_coe, ← Multiset.map_coe, Multiset.coe_toList]
      _ = (q.roots.toList.map (fun z => Polynomial.C ((-z.re : ℝ) : ℂ) + Polynomial.X)).prod :=
        congrArg List.prod hlist
      _ = parameterPolynomial as := by
        rw [parameterPolynomial_eq_map]
        simp only [as, List.map_map, Function.comp_def]
  refine ⟨as, hlen, ha, ?_⟩
  have h := (IsAlgClosed.splits q).eq_prod_roots
  rw [hprod] at h
  exact h

/-- Vishnyakova's stronger disk theorem for the source's full polynomial
class, with the original transform realized as a linear equivalence. -/
theorem weighted_root_disk (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (hn : 0 < n)
    (P : ℝ[X]) (hP : WeightedClass beta hbeta n P) (z : ℂ)
    (hz : (P.map Complex.ofRealHom).eval z = 0) :
    ‖z + ((beta / 2 : ℝ) : ℂ)‖ ≤ (n : ℝ) - 1 + beta / 2 := by
  let Q := sourceTransform beta hbeta P
  have hP0 : P ≠ 0 := Polynomial.ne_zero_of_natDegree_gt (by rw [hP.1]; exact hn)
  have hQ0 : Q ≠ 0 := by
    intro h
    apply hP0
    exact (sourceTransform beta hbeta).injective (by simpa only [map_zero] using h)
  obtain ⟨as, hlen, ha, hfactor⟩ := real_polynomial_factorization Q hQ0 hP.2
  have hlength : as.length = n := by rw [hlen, sourceTransform_natDegree, hP.1]
  have hp := sourceTransform_inverse_eval beta hbeta Q z
  have hinverse : (sourceTransform beta hbeta).symm Q = P := by
    exact (sourceTransform beta hbeta).symm_apply_apply P
  rw [hinverse, hz] at hp
  have hzero := hp.symm
  rw [hfactor, coefficientPairing_C_mul] at hzero
  have hlead : (Q.map Complex.ofRealHom).leadingCoeff ≠ 0 :=
    Polynomial.leadingCoeff_ne_zero.mpr (Polynomial.map_ne_zero hQ0)
  have hparam := (mul_eq_zero.mp hzero).resolve_left hlead
  have h := source_root_disk beta hbeta as (by rw [hlength]; exact hn) ha z hparam
  simpa only [hlength] using h

theorem weighted_root_modulus (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (hn : 0 < n)
    (P : ℝ[X]) (hP : WeightedClass beta hbeta n P) (z : ℂ)
    (hz : (P.map Complex.ofRealHom).eval z = 0) : ‖z‖ ≤ (n : ℝ) - 1 + beta := by
  have h := weighted_root_disk beta hbeta n hn P hP z hz
  have hnorm : ‖((beta / 2 : ℝ) : ℂ)‖ = beta / 2 := by
    rw [Complex.norm_real, Real.norm_eq_abs, abs_of_pos (by positivity)]
  have htri := norm_sub_le (z + ((beta / 2 : ℝ) : ℂ)) ((beta / 2 : ℝ) : ℂ)
  rw [add_sub_cancel_right, hnorm] at htri
  linarith

/-- The set of moduli of all roots of all polynomials in the source class. -/
def weightedRootModuli (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) : Set ℝ :=
  {r | ∃ P : ℝ[X], WeightedClass beta hbeta n P ∧
    ∃ z : ℂ, (P.map Complex.ofRealHom).eval z = 0 ∧ r = ‖z‖}

theorem weighted_extremal_polynomial (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (hn : 0 < n) :
    ∃ P : ℝ[X], WeightedClass beta hbeta n P ∧
      ∃ z : ℂ, (P.map Complex.ofRealHom).eval z = 0 ∧ ‖z‖ = (n : ℝ) - 1 + beta := by
  let Q : ℝ[X] := (Polynomial.X + Polynomial.C 1) ^ n
  let P : ℝ[X] := (sourceTransform beta hbeta).symm Q
  have hQdeg : Q.natDegree = n := by
    dsimp [Q]
    rw [Polynomial.natDegree_pow, Polynomial.natDegree_X_add_C, mul_one]
  have hQroots : RootsInUnitInterval Q := by
    intro z hz
    have hz0 : (z + 1) ^ n = 0 := by simpa [Q] using hz
    have hz1 : z + 1 = 0 := eq_zero_of_pow_eq_zero hz0
    have hz' : z = -1 := by linear_combination hz1
    simp [hz']
  have hPclass : WeightedClass beta hbeta n P := by
    constructor
    · exact (sourceTransform_inverse_natDegree beta hbeta Q).trans hQdeg
    · simpa only [P, LinearEquiv.apply_symm_apply] using hQroots
  let z : ℂ := -(beta : ℂ) - ((n - 1 : ℕ) : ℂ)
  have hz : (P.map Complex.ofRealHom).eval z = 0 := by
    dsimp [P]
    rw [sourceTransform_inverse_eval]
    have h := source_extremal_zero beta hbeta n hn
    rw [parameterPolynomial_replicate] at h
    simpa [Q, z, Polynomial.map_pow, Polynomial.map_add, Polynomial.map_C, add_comm] using h
  have hn1 : 1 ≤ n := hn
  have hnreal : (1 : ℝ) ≤ n := by exact_mod_cast hn1
  have hzreal : z = ((-((n : ℝ) - 1 + beta) : ℝ) : ℂ) := by
    dsimp [z]
    rw [Nat.cast_sub hn1]
    push_cast
    ring
  have hnorm : ‖z‖ = (n : ℝ) - 1 + beta := by
    rw [hzreal, Complex.norm_real, Real.norm_eq_abs, abs_neg,
      abs_of_pos (by linarith)]
  exact ⟨P, hPclass, z, hz, hnorm⟩

/-- The sharp weighted radius, including attainment, for every positive real
weight and every positive degree. -/
theorem weighted_radius_isGreatest (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (hn : 0 < n) :
    IsGreatest (weightedRootModuli beta hbeta n) ((n : ℝ) - 1 + beta) := by
  constructor
  · obtain ⟨P, hP, z, hz, hnorm⟩ := weighted_extremal_polynomial beta hbeta n hn
    exact ⟨P, hP, z, hz, hnorm.symm⟩
  · intro r hr
    obtain ⟨P, hP, z, hz, rfl⟩ := hr
    exact weighted_root_modulus beta hbeta n hn P hP z hz

theorem weighted_radius_sup (beta : ℝ) (hbeta : 0 < beta) (n : ℕ) (hn : 0 < n) :
    sSup (weightedRootModuli beta hbeta n) = (n : ℝ) - 1 + beta :=
  (weighted_radius_isGreatest beta hbeta n hn).csSup_eq

theorem unit_weight_radius_sup (n : ℕ) (hn : 0 < n) :
    sSup (weightedRootModuli 1 (by norm_num) n) = (n : ℝ) := by
  have h := weighted_radius_sup 1 (by norm_num) n hn
  simpa using h

end VishnyakovaRootRadius
```

