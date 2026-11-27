# 3. Németh–Seberry–Shu 猜想

- **英文原名**: Németh–Seberry–Shu conjecture ★
- **是否有 Lean 代码**: 有 Lean 代码（部分验证 🟡）
- **Directory**: `results/nemeth-seberry-shu/`
- **Matched Lean Files**: `lean/Conjectures/NemethSeberryShuCongruence.lean`, `lean/Conjectures/NemethSeberryShuCounting.lean`, `lean/Conjectures/NemethSeberryShuFourierSampling.lean`, `lean/Conjectures/NemethSeberryShuFourierTarget.lean`, `lean/Conjectures/NemethSeberryShuFourierSpectral.lean`

---

## 文字说明与证明

### `README.md`

# Németh–Seberry–Shu conjecture

The 1979 conjecture predicted only $O(p)$ distinct permanent values among all binary circulants of prime order $p$. The proof gives $V(p)/p\to\infty$; a quantitative refinement gives $V(p)\ge cp^2$ for some absolute $c>0$ and all sufficiently large primes. The proof counts across dense row sums. It does not settle the separate Resta–Sburlati conjecture for a fixed sparse row sum.

- [Proof of the disproof](PROOF.md)
- [Partial Lean formalization and remaining obligations](LEAN_STATUS.md)
- [Quadratic lower bound](../../docs/nss/quadratic-refinement.md) and [longer manuscript](../../docs/nss/manuscript.md)
- [Literature check](../../docs/nemeth-seberry-shu-status-search.md)
- [Finite sanity-check script](../../docs/nss/sanity_check.py)
- [Research issue #54](https://github.com/1337isnot1337/solved-conjectures/issues/54)

**Verification:** Partial Lean formalization of the arbitrary-prime congruence and the final counting reduction; strict compilation, every-owned-declaration axiom audit, and stock-kernel replay passed. The analytic permanent asymptotic and separated-family construction remain unformalized; the complete disproof is not Lean verified. See [the exact scope](LEAN_STATUS.md). **★ Outside confirmation:** [Yair Lavi's Conjecture 27 page](https://yair-lavi.com/mincs-list/conjecture-27/index.html) now lists this conjecture as disproved, credits Cinna Davis and GPT-6.2 Astra, and records an independent audit finding no gap in the disproof and its quadratic lower bound (20 November 2026). This is an external mathematical check, not journal peer review. The finite checks are not part of the asymptotic proof.

Run from the repository root:

```bash
python3 docs/nss/sanity_check.py --output /tmp/nss-sanity-results.json
```

### `PROOF.md`

# Németh–Seberry–Shu conjecture

The arbitrary-prime congruence and final counting reduction in §3 have a [verified partial Lean formalization](LEAN_STATUS.md). The construction in §§1–2 remains unformalized.

Let $V(p)$ be the number of distinct permanent values of all binary circulant matrices of prime order $p$. Németh, Seberry and Shu conjectured that $V(p)=O(p)$ ([original paper, p. 181](https://documents.uow.edu.au/~jennie/WEBPDF/071_1979.pdf)). We prove that $V(p)/p\to\infty$ along the primes. This proof uses the uniform permanent asymptotic as stated by Divoux and Wang, not an extracted convergence rate. The [quadratic refinement](../../docs/nss/quadratic-refinement.md) strengthens the bound to $V(p)=\Omega(p^2)$.

## 1. Binary circulants with a prescribed Fourier mode

Fix an integer $k$ between $p/3$ and $2p/3$, put $\rho=k/p$, and choose a real amplitude $a\in[1/24,1/12]$. Write $\zeta=\exp(2\pi i/p)$. Independently include each $s\in\mathbb Z/p\mathbb Z$ with probability $\rho+2a\cos(2\pi s/p)$, which is in $[1/6,5/6]$. The expected unnormalized Fourier coefficients are $k$ at zero, $pa$ at $1,-1$, and zero elsewhere by character orthogonality.

Hoeffding's inequality on the real and imaginary parts, followed by a union bound over $p$ frequencies, gives a realization in which all coefficients differ from their means by at most $2\sqrt{p\log p}$. Indeed, at a single frequency the failure probability for complex error exceeding $t$ is at most $4\exp(-t^2/p)$. Add or delete elements until the support $S$ has size $k$. The zeroth coefficient bounded the number of such edits, and each edit changes every coefficient by at most one.

Let $C$ be the circulant with entry $C_{ij}=\mathbf 1_{\{j-i\in S\}}$ and let $D=C/k$. The Fourier eigenvalues $\lambda_\ell$ of $D$ consequently satisfy
```math
\lambda_0=1,\qquad
\lambda_{\pm1}=a/\rho+O\!\left(\sqrt{\log p/p}\right),\qquad
\max_{\ell\notin\{0,1,-1\}}|\lambda_\ell|=O\!\left(\sqrt{\log p/p}\right).
```
All errors are uniform in $k$ and $a$.

## 2. Separation within a row sum

Put $J=\mathbf 1\mathbf 1^T/p$ and $B=D-J$. The matrix $D$ is doubly stochastic and its entries are nonnegative. We have $\|B\|_{\max}\le2/p$. Fourier diagonalization gives $\|B\|_{\mathrm{op}}=\max_{\ell\ne0}|\lambda_\ell|\le1/2$ for all sufficiently large $p$. The uniform permanent asymptotic of McCullagh, in the form stated by [Divoux and Wang, Proposition 3.1 and Remark 2.1](https://arxiv.org/html/2610.23755v1#S3), gives
```math
\frac{p^p}{p!}\operatorname{per}(D)=(1+o(1))\det(I-B^TB)^{-1/2}.
```
The uniform relative error becomes an additive $o(1)$ after taking logarithms. Since $B$ is real and unitarily diagonalized by Fourier modes, the eigenvalues of $B^TB$ are zero and the $|\lambda_\ell|^2$ for $\ell\ne0$. By Parseval,
```math
\sum_{\ell\ne0}|\lambda_\ell|^2=\frac pk-1=\rho^{-1}-1.
```
Write $h(x)=-\log(1-x)-x$. Since $h(x)=O(x^2)$ uniformly for $0\le x\le1/4$, the sum of these remainders over the bulk modes is $o(1)$: it is bounded by a constant times their maximum squared modulus times their total squared modulus. The two exceptional eigenvalues are conjugate. Consequently
```math
\log\!\left(\frac{p^p}{p! k^p}\operatorname{per}(C)\right)
=F(\rho,a)+o(1),\qquad
F(\rho,a)=\tfrac12(\rho^{-1}-1)+h((a/\rho)^2),
```
uniformly in $k$ and $a$.

Fix any positive integer $M$ and choose $M$ distinct increasing amplitudes in $[1/24,1/12]$. The function $F(\rho,a)$ is strictly increasing in $a$, since $h'(x)=x/(1-x)>0$ for $x>0$. For these finitely many amplitudes the adjacent gaps have a positive minimum over $\rho\in[1/3,2/3]$ by continuity. For sufficiently large $p$, the uniform error is smaller than half that minimum. Thus each $k$ gives at least $M$ distinct permanents.

## 3. Separation across row sums

The permanent counts permutations $\sigma$ such that $\sigma(i)-i\in S$ for all $i$. Conjugation by translations partitions these permutations into orbits of size one or $p$. Fixed permutations commute with translation by one, so exactly the $k$ translations by elements of $S$ are fixed. Thus $\operatorname{per}(C)\equiv k\pmod p$, the binary case of [Brualdi–Newman, Theorem 3.2](https://nvlpubs.nist.gov/nistpubs/jres/69B/jresv69Bn3p159_A1b.pdf). Distinct row sums in the dense interval give disjoint sets of permanents. It follows that
```math
V(p)\ge M\bigl(\lfloor2p/3\rfloor-\lceil p/3\rceil+1\bigr)
```
for every sufficiently large prime $p$ depending on $M$. Since $M$ was arbitrary, $V(p)/p\to\infty$. This contradicts the conjecture. $\square$

### `LEAN_STATUS.md`

# Németh–Seberry–Shu conjecture

**Status: incomplete formalization.** Lean verifies the biased Fourier support construction, the Fourier eigenvectors and Parseval identity, the congruence, and the final counting reduction. The permanent asymptotic and within-row separation remain open in Lean. This entry therefore contributes **zero completed results** to the current formalization campaign.

## Checked statements

- [NemethSeberryShuCongruence.lean](../../lean/Conjectures/NemethSeberryShuCongruence.lean) defines the binary circulant with entries `1` precisely when `j - i ∈ S`, identifies its permanent with the number of supported permutations, constructs the translation-conjugation action, and identifies its fixed points with the support `S`. The prime-group orbit theorem then proves `permanent_modEq_card`: for every prime `p` and every subset `S` of `ZMod p`, the permanent is congruent to `S.card` modulo `p`.
- `card_eq_of_permanent_eq` proves that equal permanents have equal row sums when both row sums are less than `p`. `row_family_count` injects any family of distinct permanent values at different row sums into the actual finite set of all binary-circulant permanent values.
- [NemethSeberryShuCounting.lean](../../lean/Conjectures/NemethSeberryShuCounting.lean) proves the exact dense-row count and the reduction from uniform dense-row separation to eventual domination of every linear bound. In particular, `dense_family_count` gives the written proof's lower bound `M * (floor(2p/3) - ceil(p/3) + 1)`. `eventually_superlinear_of_dense_families` and `no_eventual_linear_bound_of_dense_families` have an explicit finite-family premise.

These statements quantify over all prime orders. The permanent is Mathlib's `Matrix.permanent`; the value set ranges over every binary support. The supported permutations use `i - σ(i) ∈ S`, matching Mathlib's permutation convention in the permanent sum. The fixed points are consequently translations by `-s`; this sign convention leaves the count `S.card` unchanged.

## Biased Fourier support construction

[Lean verifies the exact-cardinality support construction in §1](../../lean/Conjectures/NemethSeberryShuFourierSampling.lean).
It checks the inclusion probabilities, the exact Fourier means at every frequency,
the independent Bernoulli product, and the two-sided Hoeffding and union bounds.
For each allowed prime, row sum and amplitude, the same support has the prescribed
cardinality and simultaneous unnormalized Fourier error at most
$4\sqrt{p\log p}$. The three prescribed means are computed in
[`inclusionProbability_fourier`](../../lean/Conjectures/NemethSeberryShuFourierTarget.lean).
The [scoped receipt](../../docs/verification/lean-nss-fourier-spectral-20261124/receipt.json)
records the strict source check, full declaration audit and stock kernel replay.

The [spectral module](../../lean/Conjectures/NemethSeberryShuFourierSpectral.lean)
checks the orthogonality of the Fourier characters and proves that the sum
of squared unnormalized Fourier magnitudes is exactly $p\,|S|$.
It identifies the Fourier vectors as eigenvectors of the complexification
of `binaryCirculant S` with the support Fourier coefficients as eigenvalues.

## Remaining obligation

The missing theorem is the following statement, already named by the checked interface:

**Lean excerpt**

```lean
∀ M : ℕ, ∃ N : ℕ, ∀ q : Nat.Primes, N ≤ q.val →
  NemethSeberryShu.HasDensePermanentFamilies q M
```

Here `HasDensePermanentFamilies q M` means that for **every** integer row sum `k` in `[ceil(q/3), floor(2q/3)]`, there are `M` binary supports of cardinality exactly `k` with pairwise distinct permanents. The threshold must be uniform over all these row sums.

The remaining proof in §2 uses the uniform permanent asymptotic of McCullagh in the form stated by Divoux–Wang, Proposition 3.1 and Remark 2.1, and a compactness argument giving a uniform positive separation between the selected amplitudes. The stronger quadratic refinement remains open in Lean.

## Source and credit

The exact argument formalized is §3 of the existing [written disproof](PROOF.md). The congruence is the binary case of Brualdi and Newman's [Theorem 3.2](https://nvlpubs.nist.gov/nistpubs/jres/69B/jresv69Bn3p159_A1b.pdf). The original conjecture is due to Németh, Seberry and Shu; see their [1979 paper, p. 181](https://documents.uow.edu.au/~jennie/WEBPDF/071_1979.pdf). The repository's existing entry credits the disproof to Cinna Davis and GPT-6.2 Astra and records its external audit. This partial formalization makes no additional claim about priority. The unresolved formal dependency is the uniform asymptotic cited in [Divoux–Wang](https://arxiv.org/html/2610.23755v1#S3).

## Verification

[Machine-readable receipt](../../docs/verification/lean-nemeth-seberry-shu-20261124/receipt.json). An independent review checked both modules against §3, including Mathlib’s permanent convention, the fixed-point sign, and the uniform dense-row quantifiers; no gap was found within this partial scope.

Target closure verification completed on **24 November 2026 at 16:30:34 UTC**, using Lean `v4.35.0` and the repository's pinned manifest. Both modules also passed with `-DautoImplicit=false -DwarningAsError=true`.

The unchanged repository all-owned declaration audit checked **49 declarations, including 37 theorem declarations**, across the two local modules and required all six endpoints listed below. It found only the standard axioms `propext`, `Classical.choice`, and `Quot.sound`. The unchanged stock kernel replay checked the entire two-module local import closure. No `sorry`, `admit`, project-specific axioms, or native-evaluation axioms are used.

Required endpoints:

```text
NemethSeberryShu.permanent_modEq_card
NemethSeberryShu.card_eq_of_permanent_eq
NemethSeberryShu.row_family_count
NemethSeberryShu.dense_family_count
NemethSeberryShu.eventually_superlinear_of_dense_families
NemethSeberryShu.no_eventual_linear_bound_of_dense_families
```

Verified source SHA-256 values:

```text
NemethSeberryShuCongruence.lean
5f8d00d7d0dc9731c523b272c8e45abb9204d47566cd9ff82eb447988d5d2daa
NemethSeberryShuCounting.lean
9a86041e1e05cab7433e7827911675d1c3166607ebcb171f30194c917e061a12
```

The target checks do not assert that the full repository gate has run. Integration and repository-wide verification are recorded separately by the campaign maintainer.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/NemethSeberryShuCongruence.lean` (7.5 KB)

```lean
import Mathlib.GroupTheory.PGroup
import Mathlib.LinearAlgebra.Matrix.Permanent
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.Abel

/-!
# Németh–Seberry–Shu conjecture

This file verifies the exact combinatorial input in §3 of
`results/nemeth-seberry-shu/PROOF.md`: the binary case of the
Brualdi–Newman permanent congruence.  It is a supporting theorem, not a
formalization of the asymptotic disproof.  The Fourier-profile and uniform
permanent-asymptotic inputs remain separate obligations.

The binary circulant has the source convention `C i j = 1` iff `j - i ∈ S`.
The permanent is Mathlib's actual `Matrix.permanent`, rather than a new
unconnected counting definition.
-/

namespace NemethSeberryShu

open scoped BigOperators

variable {p : ℕ}

/-- The binary circulant with row support `S`, using the source's orientation. -/
def binaryCirculant (S : Finset (ZMod p)) : Matrix (ZMod p) (ZMod p) ℕ :=
  fun i j ↦ if j - i ∈ S then 1 else 0

/-- Permutations contributing a one to the binary-circulant permanent. -/
def SupportedPerm (S : Finset (ZMod p)) :=
  {σ : Equiv.Perm (ZMod p) // ∀ i, i - σ i ∈ S}

noncomputable instance [NeZero p] (S : Finset (ZMod p)) : Fintype (SupportedPerm S) := by
  classical
  unfold SupportedPerm
  infer_instance

/-- Simultaneous translation of the rows and columns of a permutation. -/
def translateConjugate (c : ZMod p) (σ : Equiv.Perm (ZMod p)) : Equiv.Perm (ZMod p) :=
  (Equiv.addLeft (-c)).trans (σ.trans (Equiv.addLeft c))

@[simp] theorem translateConjugate_apply (c : ZMod p) (σ : Equiv.Perm (ZMod p))
    (i : ZMod p) : translateConjugate c σ i = c + σ (i - c) := by
  simp [translateConjugate, sub_eq_add_neg, add_comm]

theorem translateConjugate_supported (S : Finset (ZMod p)) (c : ZMod p)
    (σ : SupportedPerm S) : ∀ i, i - translateConjugate c σ.val i ∈ S := by
  intro i
  rw [translateConjugate_apply]
  have he : i - (c + σ.val (i - c)) = (i - c) - σ.val (i - c) := by abel
  rw [he]
  exact σ.property (i - c)

noncomputable instance supportedPermAction (S : Finset (ZMod p)) :
    MulAction (Multiplicative (ZMod p)) (SupportedPerm S) where
  smul c σ := ⟨translateConjugate c.toAdd σ.val, translateConjugate_supported S c.toAdd σ⟩
  one_smul σ := by
    apply Subtype.ext
    ext i
    change translateConjugate 0 σ.val i = σ.val i
    simp
  mul_smul c d σ := by
    apply Subtype.ext
    ext i
    change translateConjugate (c.toAdd + d.toAdd) σ.val i =
      translateConjugate c.toAdd (translateConjugate d.toAdd σ.val) i
    simp [sub_sub, add_assoc]

@[simp] theorem supported_smul_apply (S : Finset (ZMod p))
    (c : Multiplicative (ZMod p)) (σ : SupportedPerm S) (i : ZMod p) :
    (c • σ).val i = c.toAdd + σ.val (i - c.toAdd) := by
  change translateConjugate c.toAdd σ.val i = _
  exact translateConjugate_apply _ _ _

/-- A fixed admissible permutation is a translation. -/
theorem fixed_perm_apply (S : Finset (ZMod p))
    (σ : MulAction.fixedPoints (Multiplicative (ZMod p)) (SupportedPerm S))
    (i : ZMod p) : σ.val.val i = i + σ.val.val 0 := by
  have h := MulAction.mem_fixedPoints.mp σ.property (Multiplicative.ofAdd i)
  have hi := congrArg (fun τ : SupportedPerm S ↦ τ.val i) h
  simpa using hi.symm

/-- The support element labeling a fixed permutation. -/
def fixedPermToSupport (S : Finset (ZMod p))
    (σ : MulAction.fixedPoints (Multiplicative (ZMod p)) (SupportedPerm S)) : S :=
  ⟨-σ.val.val 0, by simpa using σ.val.property 0⟩

/-- A support element gives the constant-displacement permutation. -/
def supportToFixedPerm (S : Finset (ZMod p)) (s : S) :
    MulAction.fixedPoints (Multiplicative (ZMod p)) (SupportedPerm S) := by
  refine ⟨⟨Equiv.addRight (-s.val), ?_⟩, ?_⟩
  · intro i
    simp
  · apply MulAction.mem_fixedPoints.mpr
    intro c
    apply Subtype.ext
    ext i
    change translateConjugate c.toAdd (Equiv.addRight (-s.val)) i = i + -s.val
    simp [sub_eq_add_neg, add_comm, add_left_comm]

/-- Fixed points of simultaneous translation are exactly the `|S|` translations. -/
def fixedPermEquivSupport (S : Finset (ZMod p)) :
    MulAction.fixedPoints (Multiplicative (ZMod p)) (SupportedPerm S) ≃ S where
  toFun := fixedPermToSupport S
  invFun := supportToFixedPerm S
  left_inv σ := by
    apply Subtype.ext
    apply Subtype.ext
    ext i
    simp [supportToFixedPerm, fixedPermToSupport, fixed_perm_apply S σ i]
  right_inv s := by
    apply Subtype.ext
    simp [fixedPermToSupport, supportToFixedPerm]

variable [NeZero p]

/-- The actual permanent counts precisely the admissible permutations. -/
theorem permanent_eq_card_supported (S : Finset (ZMod p)) :
    (binaryCirculant S).permanent = Nat.card (SupportedPerm S) := by
  classical
  simp only [Matrix.permanent, binaryCirculant, Finset.prod_boole, Finset.mem_univ,
    forall_const]
  simp [SupportedPerm, Nat.card_eq_fintype_card, Fintype.card_subtype]

/-- Brualdi–Newman, Theorem 3.2, for a binary circulant of prime order. -/
theorem permanent_modEq_card (hp : p.Prime) (S : Finset (ZMod p)) :
    (binaryCirculant S).permanent ≡ S.card [MOD p] := by
  let : Fact p.Prime := ⟨hp⟩
  have hG : IsPGroup p (Multiplicative (ZMod p)) := by
    apply IsPGroup.of_card (n := 1)
    simp
  have h := hG.card_modEq_card_fixedPoints (SupportedPerm S)
  rw [Nat.card_congr (fixedPermEquivSupport S)] at h
  simpa [permanent_eq_card_supported, Nat.card_eq_fintype_card] using h

/-- Distinct proper row sums cannot produce the same permanent. -/
theorem card_eq_of_permanent_eq (hp : p.Prime) (S T : Finset (ZMod p))
    (hS : S.card < p) (hT : T.card < p)
    (h : (binaryCirculant S).permanent = (binaryCirculant T).permanent) :
    S.card = T.card := by
  have hs := permanent_modEq_card hp S
  rw [h] at hs
  exact (hs.symm.trans (permanent_modEq_card hp T)).eq_of_lt_of_lt hS hT

/-- The finite set of all binary-circulant permanent values at this order. -/
noncomputable def permanentValues (p : ℕ) [NeZero p] : Finset ℕ :=
  Finset.univ.image fun S : Finset (ZMod p) ↦ (binaryCirculant S).permanent

theorem permanent_mem_values (S : Finset (ZMod p)) :
    (binaryCirculant S).permanent ∈ permanentValues p := by
  classical
  exact Finset.mem_image.mpr ⟨S, Finset.mem_univ S, rfl⟩

/-- The exact cross-row-sum counting step of the written NSS disproof.

The hypotheses concern genuine circulant supports, with `M` distinct values
for every row sum in `K`.  The row sums have to be strictly less than `p`:
the empty and full supports have the same residue modulo `p`.
-/
theorem row_family_count (hp : p.Prime) (K : Finset ℕ) (M : ℕ)
    (hK : ∀ k ∈ K, k < p)
    (S : K → Fin M → Finset (ZMod p))
    (hcard : ∀ k j, (S k j).card = k.val)
    (hsep : ∀ k, Function.Injective fun j ↦ (binaryCirculant (S k j)).permanent) :
    M * K.card ≤ (permanentValues p).card := by
  classical
  let f : K × Fin M → permanentValues p := fun t ↦
    ⟨(binaryCirculant (S t.1 t.2)).permanent, permanent_mem_values _⟩
  have hf : Function.Injective f := by
    rintro ⟨k, i⟩ ⟨l, j⟩ hij
    have he : (binaryCirculant (S k i)).permanent =
        (binaryCirculant (S l j)).permanent := congrArg Subtype.val hij
    have hk : k = l := by
      apply Subtype.ext
      have hs := card_eq_of_permanent_eq hp (S k i) (S l j)
        (by rw [hcard]; exact hK k.val k.property)
        (by rw [hcard]; exact hK l.val l.property) he
      simpa only [hcard] using hs
    subst l
    have hi := hsep k he
    subst j
    rfl
  have hc := Fintype.card_le_of_injective f hf
  simpa [mul_comm] using hc

end NemethSeberryShu
```

### `lean/Conjectures/NemethSeberryShuCounting.lean` (3.9 KB)

```lean
import Conjectures.NemethSeberryShuCongruence
import Mathlib.Data.Nat.Prime.Infinite
import Mathlib.Order.Interval.Finset.Nat
import Mathlib.Tactic.Linarith

/-!
# Németh–Seberry–Shu conjecture

The counting reduction in §3 of the existing written disproof.  This file
does not assume the conjecture's negation.  It isolates the genuinely missing
analytic input as the existence of arbitrarily many distinct permanent
values at every dense row sum, uniformly for all sufficiently large primes.
The reduction from that input is fully checked; the input is not yet checked.
-/

namespace NemethSeberryShu

/-- Integer row sums in the source's closed density interval `[p/3, 2p/3]`. -/
def denseRowSums (p : ℕ) : Finset ℕ :=
  Finset.Icc ((p + 2) / 3) (2 * p / 3)

theorem denseRowSums_card (p : ℕ) :
    (denseRowSums p).card = 2 * p / 3 + 1 - (p + 2) / 3 := by
  simp [denseRowSums]

theorem denseRowSums_lt {p k : ℕ} (hp : 2 ≤ p) (hk : k ∈ denseRowSums p) : k < p := by
  simp only [denseRowSums, Finset.mem_Icc] at hk
  omega

/-- A convenient uniform linear lower bound; the exact count is above. -/
theorem four_mul_denseRowSums_card {p : ℕ} (hp : 2 ≤ p) :
    p ≤ 4 * (denseRowSums p).card := by
  rw [denseRowSums_card]
  omega

instance primeOrder_neZero (q : Nat.Primes) : NeZero q.val :=
  ⟨q.property.ne_zero⟩

/-- The quantity `V(p)` from the source, on the type of prime orders. -/
noncomputable def primePermanentCount (q : Nat.Primes) : ℕ :=
  (permanentValues q.val).card

/-- The exact finite-family output needed from the unformalized analytic argument. -/
def HasDensePermanentFamilies (q : Nat.Primes) (M : ℕ) : Prop :=
  ∃ S : denseRowSums q.val → Fin M → Finset (ZMod q.val),
    (∀ k j, (S k j).card = k.val) ∧
    ∀ k, Function.Injective fun j ↦ (binaryCirculant (S k j)).permanent

theorem dense_family_count (q : Nat.Primes) (M : ℕ)
    (h : HasDensePermanentFamilies q M) :
    M * (2 * q.val / 3 + 1 - (q.val + 2) / 3) ≤ primePermanentCount q := by
  obtain ⟨S, hcard, hsep⟩ := h
  rw [← denseRowSums_card]
  exact row_family_count q.property (denseRowSums q.val) M
    (fun _ hk ↦ denseRowSums_lt q.property.two_le hk) S hcard hsep

/-- Uniform dense-row separation implies eventual domination of every linear bound.

The premise is still an open formalization obligation: §1 constructs Fourier
profiles and §2 uses the uniform permanent approximation to establish it.
-/
theorem eventually_superlinear_of_dense_families
    (hfamilies : ∀ M : ℕ, ∃ N : ℕ, ∀ q : Nat.Primes, N ≤ q.val →
      HasDensePermanentFamilies q M) :
    ∀ B : ℕ, ∃ N : ℕ, ∀ q : Nat.Primes, N ≤ q.val →
      B * q.val < primePermanentCount q := by
  intro B
  obtain ⟨N, hN⟩ := hfamilies (4 * (B + 1))
  refine ⟨N, fun q hq ↦ ?_⟩
  have hc := dense_family_count q (4 * (B + 1)) (hN q hq)
  rw [← denseRowSums_card] at hc
  have hd := four_mul_denseRowSums_card q.property.two_le
  have hm := Nat.mul_le_mul_left (B + 1) hd
  have hp := q.property.pos
  nlinarith

/-- In particular the dense-family premise rules out the conjectured `O(p)` bound.

Natural constants suffice to express a linear upper bound for the
natural-valued counting function.  There is no bound asserted without the
explicit family premise.
-/
theorem no_eventual_linear_bound_of_dense_families
    (hfamilies : ∀ M : ℕ, ∃ N : ℕ, ∀ q : Nat.Primes, N ≤ q.val →
      HasDensePermanentFamilies q M) :
    ¬ ∃ B N : ℕ, ∀ q : Nat.Primes, N ≤ q.val →
      primePermanentCount q ≤ B * q.val := by
  rintro ⟨B, N, hbound⟩
  obtain ⟨K, hK⟩ := eventually_superlinear_of_dense_families hfamilies B
  obtain ⟨p, hpge, hp⟩ := Nat.exists_infinite_primes (max N K)
  let q : Nat.Primes := ⟨p, hp⟩
  have hN : N ≤ q.val := (le_max_left N K).trans hpge
  have hK' : K ≤ q.val := (le_max_right N K).trans hpge
  exact (not_lt_of_ge (hbound q hN)) (hK q hK')

end NemethSeberryShu
```

### `lean/Conjectures/NemethSeberryShuFourierSampling.lean` (7.0 KB)

```lean
import Conjectures.NemethSeberryShuConcentration
import Conjectures.NemethSeberryShuFourierRepair
import Conjectures.NemethSeberryShuFourierTarget
import Mathlib.Analysis.SpecialFunctions.Log.Basic

/-! The exact, all-frequency support sampling and cardinality repair from
the Németh–Seberry–Shu proof. -/

open Finset

namespace NemethSeberryShu

noncomputable section

variable {p : ℕ} [NeZero p]

/-- Fourier coefficient of the indicator of a support. -/
def supportFourier (S : Finset (ZMod p)) (l : ZMod p) : ℂ :=
  ∑ i ∈ S, ZMod.stdAddChar (l * i)

/-- Fourier mean of the independent inclusion model. -/
def inclusionFourier (ρ a : ℝ) (l : ZMod p) : ℂ :=
  ∑ i : ZMod p, (inclusionProbability ρ a i : ℂ) * ZMod.stdAddChar (l * i)

private def realMode (l : ZMod p × Bool) (i : ZMod p) : ℝ :=
  if l.2 then (ZMod.stdAddChar (l.1 * i)).im else (ZMod.stdAddChar (l.1 * i)).re

private theorem realMode_bound (l : ZMod p × Bool) (i : ZMod p) : |realMode l i| ≤ 1 := by
  have hnorm : ‖ZMod.stdAddChar (l.1 * i)‖ = 1 := by simp [ZMod.stdAddChar_apply]
  cases l with
  | mk l b =>
    cases b
    · exact (Complex.abs_re_le_norm _).trans_eq hnorm
    · exact (Complex.abs_im_le_norm _).trans_eq hnorm

private theorem fourier_tail_small (hp : 2 ≤ p) :
    2 * (Fintype.card (ZMod p × Bool) : ℝ) *
      Real.exp (-(2 * (Real.sqrt (2 * (p : ℝ) * Real.log p)) ^ 2) /
        (Fintype.card (ZMod p) : ℝ)) < 1 := by
  have hp2 : (2 : ℝ) ≤ p := by exact_mod_cast hp
  have hp0 : (0 : ℝ) < p := by linarith
  have hlog : 0 ≤ Real.log p := Real.log_nonneg (by linarith)
  rw [Fintype.card_prod]
  simp only [ZMod.card, Fintype.card_bool]
  push_cast
  rw [Real.sq_sqrt (by positivity : 0 ≤ 2 * (p : ℝ) * Real.log p)]
  rw [show -(2 * (2 * (p : ℝ) * Real.log p)) / p = -(4 * Real.log p) by
    field_simp [hp0.ne']
    ring]
  rw [Real.exp_neg, show (4 : ℝ) = ((4 : ℕ) : ℝ) by norm_num,
    Real.exp_nat_mul, Real.exp_log hp0]
  have hpow : (2 : ℝ) ^ 3 ≤ (p : ℝ) ^ 3 := pow_le_pow_left₀ (by norm_num) hp2 3
  have hp4 : 4 * (p : ℝ) < (p : ℝ) ^ 4 := by
    calc
      _ < (2 : ℝ) ^ 3 * p := by norm_num; linarith
      _ ≤ (p : ℝ) ^ 3 * p := mul_le_mul_of_nonneg_right hpow hp0.le
      _ = _ := by ring
  rw [← div_eq_mul_inv]
  apply (div_lt_iff₀ (by positivity)).2
  nlinarith

/-- Every admissible bias has a single binary support whose Fourier
coefficients are uniformly within the source sampling error. -/
theorem approximate_all_fourier_modes (hp : 2 ≤ p) {ρ a : ℝ}
    (hρ₀ : 1 / 3 ≤ ρ) (hρ₁ : ρ ≤ 2 / 3) (ha₀ : 1 / 24 ≤ a) (ha₁ : a ≤ 1 / 12) :
    ∃ S : Finset (ZMod p), ∀ l,
      ‖supportFourier S l - inclusionFourier ρ a l‖ ≤ 2 * Real.sqrt ((p : ℝ) * Real.log p) := by
  let q (i : ZMod p) := (inclusionProbability ρ a i).toNNReal
  have hq (i : ZMod p) : (q i : ℝ) = inclusionProbability ρ a i :=
    Real.coe_toNNReal _ (by linarith [(inclusionProbability_bounds hρ₀ hρ₁ ha₀ ha₁ i).1])
  have hq1 (i : ZMod p) : q i ≤ 1 := by
    apply NNReal.coe_le_coe.1
    rw [hq, NNReal.coe_one]
    exact (inclusionProbability_bounds hρ₀ hρ₁ ha₀ ha₁ i).2.trans (by norm_num)
  let t := Real.sqrt (2 * (p : ℝ) * Real.log p)
  have ht : 0 ≤ t := Real.sqrt_nonneg _
  obtain ⟨S, hS⟩ := select_real_modes q hq1 realMode realMode_bound ht (fourier_tail_small hp)
  refine ⟨S, fun l => ?_⟩
  let z := supportFourier S l - inclusionFourier ρ a l
  have hre : |z.re| < t := by
    have he := hS (l, false)
    simp only [hq, realMode, Bool.false_eq_true, ite_false] at he
    simpa [z, supportFourier, inclusionFourier, Complex.sub_re, Complex.re_sum, Complex.mul_re]
      using he
  have him : |z.im| < t := by
    have he := hS (l, true)
    simp only [hq, realMode, ite_true] at he
    simpa [z, supportFourier, inclusionFourier, Complex.sub_im, Complex.im_sum, Complex.mul_im]
      using he
  have hsquare {x : ℝ} (hx : |x| < t) : x ^ 2 ≤ t ^ 2 := by
    obtain ⟨hlo, hhi⟩ := abs_lt.1 hx
    nlinarith [mul_nonneg (sub_nonneg.2 hhi.le) (show 0 ≤ t + x by linarith)]
  have hpc : (1 : ℝ) ≤ p := by exact_mod_cast (show 1 ≤ p by omega)
  have hprod : 0 ≤ (p : ℝ) * Real.log p := by
    exact mul_nonneg (by positivity) (Real.log_nonneg hpc)
  have htsq : t ^ 2 = 2 * (p : ℝ) * Real.log p := Real.sq_sqrt (by
    have hlog := Real.log_nonneg hpc
    positivity)
  have hs : ‖z‖ ^ 2 ≤ (2 * Real.sqrt ((p : ℝ) * Real.log p)) ^ 2 := by
    rw [Complex.sq_norm, Complex.normSq_apply, mul_pow, Real.sq_sqrt hprod]
    nlinarith [hsquare hre, hsquare him]
  exact le_of_sq_le_sq hs (by positivity)

private theorem supportFourier_zero (S : Finset (ZMod p)) :
    supportFourier S 0 = (S.card : ℂ) := by
  simp [supportFourier, AddChar.map_zero_eq_one]

private theorem inclusionFourier_zero [Fact p.Prime] (k : ℕ) (a : ℝ) :
    inclusionFourier ((k : ℝ) / p) a (0 : ZMod p) = (k : ℂ) := by
  have hp0 : (p : ℂ) ≠ 0 := by
    exact_mod_cast (Fact.out : p.Prime).ne_zero
  unfold inclusionFourier
  rw [inclusionProbability_fourier]
  simp [Complex.ofReal_div, hp0]

private theorem card_error_real (x y : ℕ) :
    (((x - y) + (y - x) : ℕ) : ℝ) = |(x : ℝ) - y| := by
  rcases le_total x y with h | h
  · have hr : (x : ℝ) ≤ y := by exact_mod_cast h
    rw [Nat.sub_eq_zero_of_le h, zero_add, Nat.cast_sub h, abs_of_nonpos (sub_nonpos.2 hr)]
    ring
  · have hr : (y : ℝ) ≤ x := by exact_mod_cast h
    rw [Nat.sub_eq_zero_of_le h, Nat.add_zero, Nat.cast_sub h, abs_of_nonneg (sub_nonneg.2 hr)]

/-- A binary support with precisely row sum `k`, Fourier peak amplitude
`p*a`, and the uniform error of the written sampling argument. -/
theorem exact_row_fourier_sampling [Fact p.Prime] (k : ℕ) (hk : k ≤ p) {a : ℝ}
    (hρ₀ : 1 / 3 ≤ (k : ℝ) / p) (hρ₁ : (k : ℝ) / p ≤ 2 / 3)
    (ha₀ : 1 / 24 ≤ a) (ha₁ : a ≤ 1 / 12) :
    ∃ S : Finset (ZMod p), S.card = k ∧ ∀ l,
      ‖supportFourier S l - inclusionFourier ((k : ℝ) / p) a l‖ ≤
        4 * Real.sqrt ((p : ℝ) * Real.log p) := by
  obtain ⟨U, hU⟩ := approximate_all_fourier_modes (Fact.out : p.Prime).two_le hρ₀ hρ₁ ha₀ ha₁
  let E := 2 * Real.sqrt ((p : ℝ) * Real.log p)
  have hs0 : ‖(U.card : ℂ) - (k : ℂ)‖ ≤ E := by
    simpa only [supportFourier_zero, inclusionFourier_zero] using hU 0
  have hsize : (((U.card - k) + (k - U.card) : ℕ) : ℝ) ≤ E := by
    rw [card_error_real]
    simpa only [← Complex.ofReal_natCast, ← Complex.ofReal_sub, Complex.norm_real,
      Real.norm_eq_abs] using hs0
  let modes (l i : ZMod p) := ZMod.stdAddChar (l * i)
  have hmode (l i : ZMod p) : ‖modes l i‖ ≤ 1 := by
    simp [modes, ZMod.stdAddChar_apply]
  have hkp : k ≤ Fintype.card (ZMod p) := by simpa [ZMod.card] using hk
  obtain ⟨S, hS, hError⟩ := repair_with_uniform_error U hkp modes
    (inclusionFourier ((k : ℝ) / p) a) E hmode hsize hU
  refine ⟨S, hS, fun l => ?_⟩
  have hnorm := hError l
  change ‖supportFourier S l - inclusionFourier ((k : ℝ) / p) a l‖ ≤ 2 * E at hnorm
  refine hnorm.trans_eq ?_
  dsimp [E]
  ring

end

end NemethSeberryShu
```

### `lean/Conjectures/NemethSeberryShuFourierTarget.lean` (3.1 KB)

```lean
import Mathlib.Analysis.SpecialFunctions.Complex.CircleAddChar
import Mathlib.Analysis.RCLike.Basic
import Mathlib.Tactic

/-! The deterministic Fourier target for Németh–Seberry–Shu. The
probabilities of the biased support are admissible and their Fourier
means have exactly the three prescribed modes. -/

open Finset
open scoped ComplexConjugate

namespace NemethSeberryShu

noncomputable section

variable {p : ℕ} [NeZero p]

/-- The inclusion probability for a coordinate of the circulant support. -/
def inclusionProbability (ρ a : ℝ) (i : ZMod p) : ℝ :=
  ρ + 2 * a * (ZMod.stdAddChar i).re

theorem inclusionProbability_bounds {ρ a : ℝ} (hρ₀ : 1 / 3 ≤ ρ) (hρ₁ : ρ ≤ 2 / 3)
    (ha₀ : 1 / 24 ≤ a) (ha₁ : a ≤ 1 / 12) (i : ZMod p) :
    1 / 6 ≤ inclusionProbability ρ a i ∧ inclusionProbability ρ a i ≤ 5 / 6 := by
  have hnorm : ‖ZMod.stdAddChar i‖ = 1 := by simp [ZMod.stdAddChar_apply]
  have h := Complex.abs_re_le_norm (ZMod.stdAddChar i)
  rw [hnorm] at h
  have hRe := abs_le.1 h
  have h0 : 0 ≤ 2 * a := by linarith
  have hl := mul_le_mul_of_nonneg_left hRe.1 h0
  have hu := mul_le_mul_of_nonneg_left hRe.2 h0
  unfold inclusionProbability
  exact ⟨by linarith, by linarith⟩

theorem standardCharacter_neg (i : ZMod p) :
    ZMod.stdAddChar (-i) = conj (ZMod.stdAddChar i) := by
  simp only [ZMod.stdAddChar_apply, AddChar.map_neg_eq_inv]
  exact Circle.coe_inv_eq_conj _

theorem standardCharacter_sum (t : ZMod p) :
    ∑ i : ZMod p, ZMod.stdAddChar (t * i) = if t = 0 then (p : ℂ) else 0 := by
  split_ifs with h
  · simp only [h, zero_mul, AddChar.map_zero_eq_one, sum_const, card_univ, ZMod.card,
      nsmul_eq_mul, mul_one]
  · exact AddChar.sum_eq_zero_of_ne_one (ZMod.isPrimitive_stdAddChar p h)

private theorem character_expand (ρ a : ℝ) (i l : ZMod p) :
    (inclusionProbability ρ a i : ℂ) * ZMod.stdAddChar (l * i) =
      (ρ : ℂ) * ZMod.stdAddChar (l * i) +
      (a : ℂ) * ZMod.stdAddChar ((l + 1) * i) +
      (a : ℂ) * ZMod.stdAddChar ((l - 1) * i) := by
  have hc : ZMod.stdAddChar i + ZMod.stdAddChar (-i) =
      (2 : ℂ) * (ZMod.stdAddChar i).re := by
    rw [standardCharacter_neg]
    exact RCLike.add_conj _
  have hprob : (inclusionProbability ρ a i : ℂ) =
      (ρ : ℂ) + (a : ℂ) * (ZMod.stdAddChar i + ZMod.stdAddChar (-i)) := by
    rw [hc]
    unfold inclusionProbability
    push_cast
    ring
  rw [hprob, add_mul l 1 i, sub_mul l 1 i, one_mul,
    sub_eq_add_neg (l * i) i,
    AddChar.map_add_eq_mul ZMod.stdAddChar (l * i) i,
    AddChar.map_add_eq_mul ZMod.stdAddChar (l * i) (-i)]
  ring

/-- The exact complex Fourier mean of the biased support. Including frequency
collisions makes the identity valid at every positive order. -/
theorem inclusionProbability_fourier (ρ a : ℝ) (l : ZMod p) :
    (∑ i : ZMod p, (inclusionProbability ρ a i : ℂ) * ZMod.stdAddChar (l * i)) =
      (ρ : ℂ) * (if l = 0 then (p : ℂ) else 0) +
      (a : ℂ) * (if l + 1 = 0 then (p : ℂ) else 0) +
      (a : ℂ) * (if l - 1 = 0 then (p : ℂ) else 0) := by
  simp only [character_expand, sum_add_distrib, ← mul_sum, standardCharacter_sum]

end

end NemethSeberryShu
```

### `lean/Conjectures/NemethSeberryShuFourierSpectral.lean` (2.9 KB)

```lean
import Conjectures.NemethSeberryShuFourierSampling
import Conjectures.NemethSeberryShuCongruence

/-! Exact Fourier eigenvectors and Parseval identity for the actual binary
circulant matrix. -/

open Finset
open scoped ComplexConjugate Matrix

namespace NemethSeberryShu

noncomputable section

variable {p : ℕ} [NeZero p]

/-- Orthogonality of the columns of the finite Fourier matrix. -/
theorem character_orthogonality (i j : ZMod p) :
    (∑ l : ZMod p, ZMod.stdAddChar (l * i) * conj (ZMod.stdAddChar (l * j))) =
      if i = j then (p : ℂ) else 0 := by
  simp_rw [← standardCharacter_neg, ← AddChar.map_add_eq_mul, ← sub_eq_add_neg, ← mul_sub]
  simp_rw [mul_comm _ (i - j)]
  rw [standardCharacter_sum]
  simp [sub_eq_zero]

/-- Parseval for the unnormalized Fourier coefficients of a binary support. -/
theorem supportFourier_parseval (S : Finset (ZMod p)) :
    (∑ l : ZMod p, ‖supportFourier S l‖ ^ 2) = (p : ℝ) * S.card := by
  have hc (l : ZMod p) :
      (‖supportFourier S l‖ ^ 2 : ℂ) =
        ∑ i ∈ S, ∑ j ∈ S, ZMod.stdAddChar (l * i) * conj (ZMod.stdAddChar (l * j)) := by
    have h : supportFourier S l * conj (supportFourier S l) =
        (‖supportFourier S l‖ ^ 2 : ℂ) := by
      exact RCLike.mul_conj _
    rw [← h, supportFourier, map_sum, Finset.sum_mul_sum]
  apply Complex.ofReal_injective
  push_cast
  simp_rw [hc]
  rw [sum_comm]
  calc
    _ = ∑ i ∈ S, ∑ j ∈ S, ∑ l : ZMod p,
        ZMod.stdAddChar (l * i) * conj (ZMod.stdAddChar (l * j)) := by
      apply sum_congr rfl
      intro i _
      rw [sum_comm]
    _ = (p : ℂ) * S.card := by
      simp_rw [character_orthogonality]
      simp [nsmul_eq_mul, mul_comm]

/-- The actual binary circulant over the complex numbers has the standard
Fourier eigenvectors, with the source's support Fourier coefficients. -/
theorem binaryCirculant_mulVec_character (S : Finset (ZMod p)) (l : ZMod p) :
    ((binaryCirculant S).map (Nat.cast : ℕ → ℂ)).mulVec
      (fun i => ZMod.stdAddChar (l * i)) =
        supportFourier S l • (fun i => ZMod.stdAddChar (l * i)) := by
  funext i
  simp only [Matrix.mulVec_apply, dotProduct, Matrix.row, Matrix.map_apply, binaryCirculant,
    Nat.cast_ite, Nat.cast_one, Nat.cast_zero, Pi.smul_apply, smul_eq_mul]
  let f (j : ZMod p) :=
    (if j - i ∈ S then (1 : ℂ) else 0) * ZMod.stdAddChar (l * j)
  have hshift : (∑ j : ZMod p, f j) = ∑ j : ZMod p, f (j + i) :=
    (Equiv.sum_comp (Equiv.addRight i) f).symm
  change (∑ j : ZMod p, f j) = _
  rw [hshift]
  have hterm (j : ZMod p) : f (j + i) =
      if j ∈ S then ZMod.stdAddChar (l * j) * ZMod.stdAddChar (l * i) else 0 := by
    dsimp [f]
    rw [add_sub_cancel_right, mul_add, AddChar.map_add_eq_mul]
    split_ifs <;> simp
  simp_rw [hterm]
  have hfilter : (univ.filter fun j : ZMod p => j ∈ S) = S := by
    ext j
    simp
  rw [← sum_filter, hfilter, ← sum_mul]
  rfl

end

end NemethSeberryShu
```

