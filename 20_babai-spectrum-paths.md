# 20. Johnson–Kaya–Matzke 路径 Babai 谱猜想

- **英文原名**: Johnson–Kaya–Matzke conjecture on Babai spectra of paths
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/babai-spectrum-paths/`
- **Matched Lean Files**: `lean/Conjectures/BabaiPathSpectrum.lean`

---

## 文字说明与证明

### `README.md`

# Johnson–Kaya–Matzke conjecture on Babai spectra of paths

[Catalogue](../../CONTENTS.md) · [Proof](PROOF.md) · [Brute-force checks](verify.py) · [Issue #146](https://github.com/1337isnot1337/solved-conjectures/issues/146)

**Status:** Elementary written proof, checked by brute force for $`n\le 14`$. It settles Conjecture 2.1 of Johnson, Kaya and Matzke for every $`n`$. The note is unrefereed.

**Lean status:** complete for every `n ≥ 2` and `1 ≤ k < n`. [`BabaiPathSpectrum.spectrum_eq_interval`](../../lean/Conjectures/BabaiPathSpectrum.lean) proves both inclusions using the actual finite graph chromatic number. The construction of every allowed value is formalized without assuming the published realization theorem. Strict source compilation, an all-owned declaration/axiom audit, and independent stock-kernel replay passed. [Local validation receipt](../../docs/verification/lean-named-20261121/babai-receipt.json). The combined repository gate and hosted validation are separate checks.

Primary source: P. Johnson, C. Kaya and R. W. Matzke, *Babai numbers and Babai spectra of paths and cycles*, [arXiv:2409.04869](https://arxiv.org/abs/2409.04869), Conjecture 2.1.

## Result

For a finite connected graph $`H`$ and a set $`D\subseteq\{1,\dots,\mathop{\mathrm{diam}}H\}`$, let $`\chi(H,D)`$ be the chromatic number of the graph on $`V(H)`$ in which two vertices are adjacent when their distance in $`H`$ lies in $`D`$. The Babai $`k`$-spectrum $`\mathop{\mathrm{Spec}}(H,k)`$ is the set of the values $`\chi(H,D)`$ with $`|D|=k`$. For the path $`P_n`$ with vertices $`1,\dots,n`$, every $`n\ge 2`$ and every $`1\le k\le n-1`$,

```math
\mathop{\mathrm{Spec}}(P_n,k)=\Big\{\Big\lceil \frac{n}{n-k}\Big\rceil,\ \Big\lceil \frac{n}{n-k}\Big\rceil+1,\ \dots,\ k+1\Big\}.
```

For $`k\le n/2`$ the lower end is 2 and this is Theorem 2.2 of Johnson, Kaya and Matzke. For $`\lfloor n/2\rfloor\lt k\le n-1`$ it is exactly their Conjecture 2.1. They proved the inclusion "$`\supseteq`$" and left "$`\subseteq`$" open.

The missing inclusion follows from a bound on independent sets. If $`S`$ is independent in the distance graph, the differences $`x-\min S`$ with $`x\in S\setminus\{\min S\}`$ are $`|S|-1`$ distinct elements of $`\{1,\dots,n-1\}`$ outside $`D`$, so $`|S|\le n-k`$. Hence at least $`\lceil n/(n-k)\rceil`$ colours are needed. Greedy colouring gives the upper bound $`k+1`$, and every value in between is attained by the construction of Johnson, Kaya and Matzke. The closed form $`\lceil n/(n-k)\rceil`$ covers both ranges of $`k`$ at once.

A literature search on 21 November 2026 found no later paper or arXiv version containing this argument.

## Verification

Run from the repository root with Python 3.10 or later and no other dependencies:

```sh
python3 results/babai-spectrum-paths/verify.py
```

The script computes $`\chi(P_n,D)`$ for every distance set with $`2\le n\le 14`$, 16,369 sets in all. It checks that the values for each $`(n,k)`$ form the interval of the theorem. It also checks the independence bound by exhaustive search for $`n\le 10`$, and the integer $`m`$ of Johnson–Kaya–Matzke's Theorem 2.3 against the closed form. It takes a few seconds and prints one line per $`n`$. An optional argument raises the bound on $`n`$.

The theorem for general $`n`$ is proved in Lean. The Python script supplies an independent check in the stated finite range.

## Files

- [`PROOF.md`](PROOF.md): statement, lemmas, proof and sources.
- [`BabaiPathSpectrum.lean`](../../lean/Conjectures/BabaiPathSpectrum.lean): the complete formalization.
- [Validation receipt](../../docs/verification/lean-named-20261121/babai-receipt.json): exact checked source/object hashes, commands, and local scope.
- [`verify.py`](verify.py): standard-library brute-force check.

### `PROOF.md`

# The Babai k-spectrum of a path (Johnson–Kaya–Matzke, Conjecture 2.1)

**Status:** complete written proof and [Lean formalization](../../lean/Conjectures/BabaiPathSpectrum.lean) for every admissible `n,k`. Strict compilation, an all-owned declaration/axiom audit, and stock-kernel replay passed; [local receipt](../../docs/verification/lean-named-20261121/babai-receipt.json). The additional brute-force check covers $`n\le 14`$.

## Statement

For a finite connected graph $`H`$ and a set $`D\subseteq\{1,\dots,\mathop{\mathrm{diam}}H\}`$, let $`\chi(H,D)`$ be the chromatic number of the graph on $`V(H)`$ in which two vertices are adjacent when their distance in $`H`$ lies in $`D`$. The Babai $`k`$-spectrum is

```math
\mathop{\mathrm{Spec}}(H,k)=\{\chi(H,D): D\subseteq\{1,\dots,\mathop{\mathrm{diam}}H\},\ |D|=k\}.
```

Take the path $`P_n`$ with vertices $`1,\dots,n`$, so that the distance is $`|u-v|`$ and the diameter is $`n-1`$. [JKM, Definitions 1.1 and 1.2]

**Theorem.** For all integers $`n\ge 2`$ and $`1\le k\le n-1`$,

```math
\mathop{\mathrm{Spec}}(P_n,k)=\Big\{\Big\lceil \frac{n}{n-k}\Big\rceil,\ \Big\lceil \frac{n}{n-k}\Big\rceil+1,\ \dots,\ k+1\Big\}.
```

For $`k\le n/2`$ the lower end is 2, and the statement is [JKM, Theorem 2.2]. For $`\lfloor n/2\rfloor\lt k\le n-1`$ the lower end equals $`m+1`$, where $`m`$ is the integer of [JKM, Theorem 2.3] (Lemma 4 below), so the statement is exactly **Conjecture 2.1 of Johnson, Kaya and Matzke**. They proved the inclusion "$`\supseteq`$" and left "$`\subseteq`$" open.

## Proof

Write $`G_D`$ for the graph on $`\{1,\dots,n\}`$ with $`u\sim v`$ when $`|u-v|\in D`$, and let $`|D|=k`$.

**Lemma 1 (independent sets).** Every independent set $`S`$ of $`G_D`$ has $`|S|\le n-k`$.

*Proof.* Let $`a=\min S`$. The numbers $`x-a`$ for $`x\in S\setminus\{a\}`$ are $`|S|-1`$ distinct elements of $`\{1,\dots,n-1\}`$, and none of them lies in $`D`$. So $`|S|-1\le (n-1)-k`$. ∎

**Lemma 2 (lower bound).** $`\chi(P_n,D)\ge\lceil n/(n-k)\rceil`$.

*Proof.* The colour classes are independent, so by Lemma 1 a proper colouring with $`c`$ colours covers at most $`c(n-k)`$ vertices. ∎

**Lemma 3 (upper bound).** $`\chi(P_n,D)\le k+1`$. [JKM, Theorem 2.1]

*Proof.* Colour $`1,2,\dots,n`$ in this order. A vertex $`v`$ has at most $`k`$ neighbours among the earlier vertices, namely the $`v-d`$ with $`d\in D`$, so one of $`k+1`$ colours is free. ∎

**Lemma 4 (the integer $`m`$ of the conjecture).** Let $`\lfloor n/2\rfloor\lt k\le n-1`$ and let $`m`$ be an integer with $`n-\lceil n/m\rceil\lt k\le n-\lceil n/(m+1)\rceil`$. Then $`\lceil n/(n-k)\rceil=m+1`$.

*Proof.* The right inequality gives $`n-k\ge n/(m+1)`$, so $`n/(n-k)\le m+1`$. The left one gives $`n-k\lt\lceil n/m\rceil`$, so $`n-k\le\lceil n/m\rceil-1\lt n/m`$ and $`n/(n-k)\gt m`$. ∎

**Lemma 5 (every value occurs).** Let $`\lceil n/(n-k)\rceil\le s\le k+1`$. Then there is a set $`D`$ with $`|D|=k`$ and $`\chi(P_n,D)=s`$.

*Proof.* This is the construction used in [JKM, proofs of Theorems 2.2 and 2.3]. The number of multiples of $`s`$ in $`\{1,\dots,n-1\}`$ is $`\lfloor (n-1)/s\rfloor`$. Since $`s\ge n/(n-k)`$, we have $`(n-1)/s\le (n-1)(n-k)/n\lt n-k`$, so there are at most $`n-k-1`$ such multiples and at least $`k`$ integers in $`\{1,\dots,n-1\}`$ that are not divisible by $`s`$. Because $`s-1\le k`$, we can choose $`D`$ of size $`k`$ consisting of $`1,\dots,s-1`$ and $`k-s+1`$ further integers not divisible by $`s`$. Then $`v\mapsto v \bmod s`$ is a proper colouring of $`G_D`$, as no element of $`D`$ is divisible by $`s`$. The vertices $`1,\dots,s`$ are pairwise adjacent, as their differences lie in $`\{1,\dots,s-1\}\subseteq D`$, and $`s\le k+1\le n`$. So $`\chi(P_n,D)=s`$. ∎

**Proof of the Theorem.** Lemmas 2 and 3 give "$`\subseteq`$" and Lemma 5 gives "$`\supseteq`$". ∎

**Remark (the bounds of Lemmas 1 and 2 are attained by one explicit set).** For $`D=\{n-k,\dots,n-1\}`$ the set $`\{1,\dots,n-k\}`$ is independent, and the colouring $`v\mapsto\lceil v/(n-k)\rceil`$ is proper with $`\lceil n/(n-k)\rceil`$ colours.

## What is new

- The inclusion "$`\subseteq`$" for $`k\gt n/2`$, that is Lemmas 1 and 2. With [JKM, Theorem 2.3] this settles Conjecture 2.1.
- The closed form $`\lceil n/(n-k)\rceil`$ for the lower end, which covers both ranges of $`k`$ at once.

The argument is short. We found no later paper or later arXiv version that contains it (searched 21 November 2026).

## Verification

`python3 verify.py 14` computes $`\chi(P_n,D)`$ for every $`D`$ with $`2\le n\le 14`$ (16,369 distance sets) and checks that the set of values for each $`(n,k)`$ is the interval of the Theorem. It also checks Lemma 1 by exhaustive search for $`n\le 10`$ and Lemma 4 against the definition of $`m`$ in the paper. Standard library only; it takes a few seconds.

## Sources

- **[JKM]** P. Johnson, C. Kaya and R. W. Matzke, *Babai numbers and Babai spectra of paths and cycles*, [arXiv:2409.04869](https://arxiv.org/abs/2409.04869) (August 2024). Definitions 1.1 and 1.2, Theorems 2.1 to 2.3, Conjecture 2.1.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/BabaiPathSpectrum.lean` (12.1 KB)

```lean
import Mathlib.Combinatorics.SimpleGraph.Coloring.Vertex
import Mathlib.Algebra.BigOperators.Group.Finset.Basic
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Data.Finset.Max
import Mathlib.Data.Nat.Dist
import Mathlib.Data.Nat.ModEq
import Mathlib.Data.Rat.Floor
import Mathlib.Order.Interval.Finset.Nat
import Mathlib.Tactic.ByContra

/-!
# The Babai spectra of finite paths

The distance graph on `Fin n` has an edge precisely when the absolute
difference of two distinct vertices belongs to the prescribed distance set.
Its chromatic number is mathlib's `SimpleGraph.chromaticNumber`.

This file formalizes the proof in `results/babai-spectrum-paths/PROOF.md`,
contributed by aadrianvv. The independent-set bound supplies the missing
inclusion in Johnson--Kaya--Matzke's Conjecture 2.1. The converse is proved
here from the explicit modular coloring and clique construction, without
assuming the source's realization theorem.
-/

namespace BabaiPathSpectrum

open Finset

/-- The graph defined by the permitted distances on an `n`-vertex path. -/
def distanceGraph (n : ℕ) (D : Finset ℕ) : SimpleGraph (Fin n) where
  Adj u v := u ≠ v ∧ Nat.dist u.val v.val ∈ D
  symm.symm := by
    intro u v h
    exact ⟨h.1.symm, by simpa [Nat.dist_comm] using h.2⟩
  loopless.irrefl := by simp

/-- Exactly the positive distances smaller than the number of vertices. -/
def ValidDistances (n : ℕ) (D : Finset ℕ) : Prop := D ⊆ Ico 1 n

/-- Babai's `k`-spectrum, using the actual finite graph chromatic number. -/
def spectrum (n k : ℕ) : Set ℕ :=
  {s | ∃ D : Finset ℕ, ValidDistances n D ∧ D.card = k ∧
    (distanceGraph n D).chromaticNumber = (s : ℕ∞)}

/-- Shifting an independent set by its least vertex gives distinct
distances outside `D`, including zero. -/
theorem independent_card_bound (n : ℕ) (D : Finset ℕ)
    (hD : ValidDistances n D) (S : Finset (Fin n))
    (hS : ∀ u ∈ S, ∀ v ∈ S, ¬(distanceGraph n D).Adj u v) :
    S.card + D.card ≤ n := by
  classical
  by_cases hne : S.Nonempty
  · let a := S.min' hne
    have ha : a ∈ S := min'_mem S hne
    have hamin (x : Fin n) (hx : x ∈ S) : a.val ≤ x.val :=
      min'_le S x hx
    let T := S.image (fun x => x.val - a.val)
    have hTcard : T.card = S.card := by
      apply card_image_of_injOn
      intro x hx y hy hxy
      change x.val - a.val = y.val - a.val at hxy
      apply Fin.ext
      have hax := hamin x hx
      have hay := hamin y hy
      omega
    have hTrange : T ⊆ range n := by
      intro z hz
      obtain ⟨x, hx, rfl⟩ := mem_image.mp hz
      exact mem_range.mpr (lt_of_le_of_lt (Nat.sub_le _ _) x.isLt)
    have hDrange : D ⊆ range n := by
      intro d hd
      exact mem_range.mpr (mem_Ico.mp (hD hd)).2
    have hdisj : Disjoint T D := by
      apply disjoint_left.mpr
      intro d hd hdD
      obtain ⟨x, hx, rfl⟩ := mem_image.mp hd
      have hp := (mem_Ico.mp (hD hdD)).1
      have hax := hamin x hx
      apply hS a ha x hx
      refine ⟨?_, ?_⟩
      · intro he
        subst x
        omega
      · simpa [Nat.dist_eq_sub_of_le hax] using hdD
    have hcard := card_le_card (union_subset hTrange hDrange)
    rw [card_union_of_disjoint hdisj, hTcard, card_range] at hcard
    exact hcard
  · have hS0 : S = ∅ := not_nonempty_iff_eq_empty.mp hne
    rw [hS0]
    simp only [card_empty, zero_add]
    calc
      D.card ≤ (range n).card := card_le_card (by
        intro d hd
        exact mem_range.mpr (mem_Ico.mp (hD hd)).2)
      _ = n := card_range n

/-- Every proper `c`-coloring uses enough colors to cover the vertices. -/
theorem coloring_card_bound (n : ℕ) (D : Finset ℕ)
    (hD : ValidDistances n D) (c : ℕ)
    (C : (distanceGraph n D).Coloring (Fin c)) :
    n ≤ c * (n - D.card) := by
  classical
  have hfiber : ∀ i : Fin c,
      ((univ : Finset (Fin n)).filter (fun v => C v = i)).card ≤ n - D.card := by
    intro i
    have hb := independent_card_bound n D hD
      ((univ : Finset (Fin n)).filter (fun v => C v = i)) (by
        intro u hu v hv hadj
        exact C.valid hadj ((mem_filter.mp hu).2.trans (mem_filter.mp hv).2.symm))
    omega
  have hcard := card_eq_sum_card_fiberwise
    (s := (univ : Finset (Fin n))) (t := (univ : Finset (Fin c))) (f := C)
    (by intro x hx; exact mem_univ _)
  have hsum := sum_le_sum (fun i (_ : i ∈ (univ : Finset (Fin c))) => hfiber i)
  simpa [← hcard] using hsum

/-- Greedy coloring in the natural order. At each step there are at most
`D.card` already colored neighbors. -/
theorem ordered_coloring_exists (D : Finset ℕ) (n : ℕ) :
    ∃ f : ℕ → Fin (D.card + 1), ∀ u v : ℕ,
      u < v → v < n → v-u ∈ D → f u ≠ f v := by
  classical
  induction n with
  | zero =>
      exact ⟨fun _ => 0, by intros; omega⟩
  | succ n ih =>
      obtain ⟨f, hf⟩ := ih
      let N := (range n).filter (fun u => n-u ∈ D)
      let F := N.image f
      have hNinj : Set.InjOn (fun u => n-u) N := by
        intro u hu v hv huv
        change n-u = n-v at huv
        have hu' := mem_range.mp (mem_filter.mp hu).1
        have hv' := mem_range.mp (mem_filter.mp hv).1
        omega
      have hNsub : N.image (fun u => n-u) ⊆ D := by
        intro d hd
        obtain ⟨u, hu, rfl⟩ := mem_image.mp hd
        exact (mem_filter.mp hu).2
      have hNcard : N.card ≤ D.card := by
        rw [← card_image_of_injOn hNinj]
        exact card_le_card hNsub
      have hFcard : F.card ≤ D.card := (card_image_le).trans hNcard
      obtain ⟨c, hc⟩ : ∃ c : Fin (D.card + 1), c ∉ F := by
        by_contra! h
        have hu : (univ : Finset (Fin (D.card + 1))) ⊆ F := by
          intro c hc
          exact h c
        have hh := card_le_card hu
        simp only [card_univ, Fintype.card_fin] at hh
        omega
      refine ⟨fun v => if v = n then c else f v, ?_⟩
      intro u v huv hv hd
      have hun : u ≠ n := by omega
      by_cases hvn : v = n
      · subst v
        simp only [ite_eq_right hun]
        intro huc
        apply hc
        exact mem_image.mpr ⟨u, mem_filter.mpr ⟨mem_range.mpr huv, hd⟩, huc⟩
      · simp only [ite_eq_right hun, ite_eq_right hvn]
        exact hf u v huv (by omega) hd

theorem colorable_card_add_one (n : ℕ) (D : Finset ℕ) :
    (distanceGraph n D).Colorable (D.card + 1) := by
  obtain ⟨f, hf⟩ := ordered_coloring_exists D n
  refine ⟨SimpleGraph.Coloring.mk (fun v => f v.val) ?_⟩
  intro u v huv
  by_cases h : u.val < v.val
  · exact hf u.val v.val h v.isLt (by
      simpa [Nat.dist_eq_sub_of_le h.le] using huv.2)
  · have h' : v.val < u.val := by
      have hne : u.val ≠ v.val := fun he => huv.1 (Fin.ext he)
      omega
    exact (hf v.val u.val h' u.isLt (by
      simpa [Nat.dist_eq_sub_of_le_right h'.le] using huv.2)).symm

/-- Candidate distances for the realization of the value `s`. -/
def nonmultiples (n s : ℕ) : Finset ℕ := (Ico 1 n).filter (fun d => ¬s ∣ d)

theorem nonmultiples_card_lower (n k s : ℕ) (hkn : k < n) (hs : 0 < s)
    (hns : n ≤ s * (n-k)) :
    k ≤ (nonmultiples n s).card := by
  classical
  let M := (Ico 1 n).filter (fun d => s ∣ d)
  have hmap : M.image (fun d => d/s) ⊆ Ico 1 (n-k) := by
    intro q hq
    obtain ⟨d, hd, rfl⟩ := mem_image.mp hq
    obtain ⟨hdI, hsd⟩ := mem_filter.mp hd
    obtain ⟨hdpos, hdn⟩ := mem_Ico.mp hdI
    have hcancel := Nat.div_mul_cancel hsd
    apply mem_Ico.mpr
    change 1 ≤ d/s ∧ d/s < n-k
    constructor
    · apply Nat.pos_of_ne_zero
      intro hq0
      rw [hq0, zero_mul] at hcancel
      omega
    · apply (Nat.div_lt_iff_lt_mul hs).mpr
      exact hdn.trans_le (by simpa [Nat.mul_comm] using hns)
  have hinj : Set.InjOn (fun d => d/s) M := by
    intro a ha b hb he
    change a/s = b/s at he
    have ha' := Nat.div_mul_cancel (mem_filter.mp ha).2
    have hb' := Nat.div_mul_cancel (mem_filter.mp hb).2
    rw [he] at ha'
    omega
  have hMcard : M.card ≤ n-k-1 := by
    rw [← card_image_of_injOn hinj]
    simpa using card_le_card hmap
  have hpartition := card_filter_add_card_filter_not
    (s := Ico 1 n) (p := fun d => s ∣ d)
  change M.card + (nonmultiples n s).card = (Ico 1 n).card at hpartition
  simp only [Nat.card_Ico] at hpartition
  omega

theorem initial_distances_subset (n s : ℕ) (hsn : s ≤ n) :
    Ico 1 s ⊆ nonmultiples n s := by
  intro d hd
  obtain ⟨hdpos, hds⟩ := mem_Ico.mp hd
  apply mem_filter.mpr
  refine ⟨mem_Ico.mpr ⟨hdpos, hds.trans_le hsn⟩, ?_⟩
  intro hsd
  have := Nat.le_of_dvd (by omega : 0 < d) hsd
  omega

/-- Choose exactly `k` nonmultiples, retaining the first `s-1` distances. -/
theorem realizing_distances (n k s : ℕ) (hkn : k < n) (hs : 0 < s)
    (hsk : s ≤ k+1) (hns : n ≤ s*(n-k)) :
    ∃ D : Finset ℕ, Ico 1 s ⊆ D ∧ D ⊆ nonmultiples n s ∧ D.card = k := by
  classical
  have hsn : s ≤ n := by omega
  have hL := initial_distances_subset n s hsn
  have hsmall : (Ico 1 s).card ≤ k := by simp only [Nat.card_Ico]; omega
  have hlarge := nonmultiples_card_lower n k s hkn hs hns
  exact exists_subsuperset_card_eq hL hsmall hlarge

/-- Reduction modulo `s` colors a graph all of whose distances are
nonmultiples of `s`. -/
theorem modular_colorable (n s : ℕ) (D : Finset ℕ) (hs : 0 < s)
    (hD : D ⊆ nonmultiples n s) : (distanceGraph n D).Colorable s := by
  refine ⟨SimpleGraph.Coloring.mk (fun v => ⟨v.val % s, Nat.mod_lt _ hs⟩) ?_⟩
  intro u v huv he
  have he' : u.val % s = v.val % s := congrArg Fin.val he
  have hm : u.val ≡ v.val [MOD s] := he'
  have hnodvd := (mem_filter.mp (hD huv.2)).2
  apply hnodvd
  by_cases h : u.val ≤ v.val
  · rw [Nat.dist_eq_sub_of_le h]
    exact hm.dvd'
  · rw [Nat.dist_eq_sub_of_le_right (by omega)]
    exact hm.symm.dvd'

/-- The first `s` vertices form a clique when distances `1,...,s-1`
are all present. -/
theorem clique_lower (n s : ℕ) (D : Finset ℕ) (hsn : s ≤ n)
    (hD : Ico 1 s ⊆ D) : (s : ℕ∞) ≤ (distanceGraph n D).chromaticNumber := by
  apply SimpleGraph.le_chromaticNumber_of_pairwise_adj
    (ι := Fin s) (by simp) (fun i => (⟨i.val, i.isLt.trans_le hsn⟩ : Fin n))
  intro i j hij
  change (⟨i.val, i.isLt.trans_le hsn⟩ : Fin n) ≠
    ⟨j.val, j.isLt.trans_le hsn⟩ ∧ Nat.dist i.val j.val ∈ D
  refine ⟨?_, hD ?_⟩
  · intro he
    apply hij
    exact Fin.ext (congrArg (fun v : Fin n => v.val) he)
  · apply mem_Ico.mpr
    have hne : i.val ≠ j.val := fun he => hij (Fin.ext he)
    by_cases h : i.val ≤ j.val
    · rw [Nat.dist_eq_sub_of_le h]
      exact ⟨by omega, lt_of_le_of_lt (Nat.sub_le _ _) j.isLt⟩
    · rw [Nat.dist_eq_sub_of_le_right (by omega)]
      exact ⟨by omega, lt_of_le_of_lt (Nat.sub_le _ _) i.isLt⟩

theorem realize_chromatic_number (n k s : ℕ) (hkn : k < n) (hs : 0 < s)
    (hsk : s ≤ k+1) (hns : n ≤ s*(n-k)) : s ∈ spectrum n k := by
  obtain ⟨D, hLD, hD, hcard⟩ := realizing_distances n k s hkn hs hsk hns
  refine ⟨D, ?_, hcard, ?_⟩
  · intro d hd
    exact (mem_filter.mp (hD hd)).1
  · exact le_antisymm (modular_colorable n s D hs hD).chromaticNumber_le
      (clique_lower n s D (by omega) hLD)

/-- An integer-only form of the full spectrum theorem. -/
theorem mem_spectrum_iff (n k s : ℕ) (hn : 0 < n) (hkn : k < n) :
    s ∈ spectrum n k ↔ n ≤ s*(n-k) ∧ s ≤ k+1 := by
  constructor
  · rintro ⟨D, hD, hcard, hchi⟩
    constructor
    · have hc : (distanceGraph n D).Colorable s :=
        SimpleGraph.chromaticNumber_le_iff_colorable.mp (by rw [hchi])
      obtain ⟨C⟩ := hc
      simpa [hcard] using coloring_card_bound n D hD s C
    · have hu := (colorable_card_add_one n D).chromaticNumber_le
      rw [hchi, hcard] at hu
      exact_mod_cast hu
  · rintro ⟨hns, hsk⟩
    have hs : 0 < s := by
      by_contra h
      have hz : s = 0 := by omega
      simp [hz] at hns
      omega
    exact realize_chromatic_number n k s hkn hs hsk hns

/-- The full Johnson--Kaya--Matzke path-spectrum formula, for all
admissible path sizes and cardinalities of the distance set. -/
theorem spectrum_eq_interval (n k : ℕ) (hn : 2 ≤ n) (_hk : 1 ≤ k) (hkn : k < n) :
    spectrum n k = Set.Icc ⌈(n : ℚ) / (n-k : ℕ)⌉₊ (k+1) := by
  ext s
  rw [mem_spectrum_iff n k s (by omega) hkn, Set.mem_Icc,
    Nat.ceil_le, div_le_iff₀ (by exact_mod_cast (show 0 < n-k by omega))]
  norm_cast

end BabaiPathSpectrum
```

