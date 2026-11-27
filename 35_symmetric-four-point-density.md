# 35. Liu–Zhu 填充与 Natalchenko–Sagdeev 覆盖猜想

- **英文原名**: Liu–Zhu packing and Natalchenko–Sagdeev covering
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/symmetric-four-point-density/`
- **Matched Lean Files**: `lean/Conjectures/SymmetricFourPointTranslated.lean`, `lean/Conjectures/NonmixedGapDensity.lean`, `lean/Conjectures/NonmixedGapResidues.lean`

---

## 文字说明与证明

### `README.md`

# Liu–Zhu packing and Natalchenko–Sagdeev covering

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

Sharp densities for every symmetric four-point set of integers. For odd coprime steps the proof determines the longest interval that can be covered exactly once.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/symmetric-four-point-density/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

The complete theorem for every translated symmetric four-point integer set, both periodic constructions, literal translate semantics, and the sharp local interval lengths are formalized. Common-divisor normalization is proved. The full stated result passed source compilation, axiom audit, and independent kernel replay. See [the checked Lean scope](LEAN.md) and [the status report](../../docs/lean-status.md).

### `PROOF.md`

# Exact packing and covering densities for symmetric four-point sets

Cinna Davis and GPT-6.2 Astra · November 2026 · Unrefereed proof

Let $0\lt a\lt b$ be coprime integers and $`S=\{0,a,b,a+b\}`$. Write $d_p(S)$ for the supremum of the upper densities of sets of centers whose translates of $S$ are disjoint. Write $d_c(S)$ for the infimum of the lower densities of sets of centers whose translates cover $\mathbb Z$.

**Theorem.** If $a,b$ have opposite parity then $`d_p(S)=d_c(S)=1/4`$. If they are both odd, put $P=ab+b-a$ and $Q=ab+b+a$. Then

```math
\boxed{d_p(S)=\frac{P-1}{4P},\qquad d_c(S)=\frac{Q+1}{4Q}.}
```

This proves both statements of Natalchenko and Sagdeev's Conjecture 1. Its packing part is the Liu–Zhu conjecture of 2004. Indeed, disjoint translates are equivalent to a center set avoiding the four differences $a,b,b-a,a+b$. Liu and Zhu had already constructed a packing attaining the proposed value, proved the opposite-parity case and treated the packing case $a=1$. Natalchenko and Sagdeev explicitly identified the general packing assertion as open and proposed its covering counterpart. [Liu and Zhu, Section 4](https://doi.org/10.1002/jgt.20020), [Natalchenko and Sagdeev, Conjecture 1](https://arxiv.org/pdf/2407.01101)

## A local obstruction for odd steps

We prove a stronger statement. Every interval of $P$ consecutive integers in a packing contains an uncovered site. No family of translates can cover each of $Q$ consecutive integers exactly once. In particular every such interval in a covering contains a site covered at least twice.

Let $x_t$ indicate a center at $t$, and define

```math
y_t=x_t+x_{t-a},\qquad z_t=x_t+x_{t-b},\qquad
m_t=y_t+y_{t-b}=z_t+z_{t-a}.
```

Here $m_t$ counts covers of $t$. Suppose, for a contradiction, that $m_t=1$ on $`[0,L-1]`$. In the packing argument take $L=P$ and assume $m_t\le1$ everywhere. In the other argument take $L=Q$, allowing arbitrary multiplicities outside this interval.

Two elementary implications will be used. If $y_t>0$ and $`m_t,m_{t+b}\le1`$, then $`z_t=z_{t+b}`$. In fact a tile starting at $t$ covers both sites and gives $`z_t=z_{t+b}=1`$. A tile starting at $t-a$ covers both sites and gives $`z_t=z_{t+b}=0`$, since the two sites already have their unique cover. Exchanging $a,b$ gives the second implication. If $z_t>0$ and $`m_t,m_{t+a}\le1`$, then $`y_t=y_{t+a}`$. Also, at any site with $m_t=1$, having $`y_t=z_t=1`$ means that the unique tile starts at $t$.

**Find a residue class.** The equations $`z_t+z_{t-a}=1`$ on the interval show that the $z$ values on $`[-a,L-1]`$ are bits. They agree there with a sequence $Z$ on all of $\mathbb Z$ such that $`Z_{j+a}=1-Z_j`$. To construct it, extend the values at $-a,\ldots,-1$ by this rule. Since $b$ is odd, $`Z_{j+ab}=1-Z_j`$. At least one of the $a$ successive steps of length $b$ from $j$ to $j+ab$ therefore changes the bit. A change $`Z_s\ne Z_{s+b}`$ persists when $s$ is shifted by $a$ in either direction, since both bits are complemented. Fix a residue class modulo $a$ on which the change holds.

**Two forced zeros.** Choose its representative $j_0$ in $`[-a,-1]`$ for packing and in $`[0,a-1]`$ for the $Q$-site argument. Put $i=j_0+(b-1)a$. For $j=j_0$ and $j=i$, the sites $j,j+b$ are in $`[-a,L-1]`$ and $j$ belongs to the chosen residue class. Hence $`z_j\ne z_{j+b}`$. In the packing case both sites have multiplicity at most one by hypothesis. In the $Q$-site case both belong to the exactly covered interval. The first implication gives $`y_{j_0}=y_i=0`$.

**Force two intersecting tiles.** Starting at $j_0$, take $a$ steps of length $b$. All arrival sites are in $`[0,L-1]`$, so $`y_t=1-y_{t-b}`$ at each arrival. Since $a$ is odd and $j_0+ab=i+a$, we obtain $y_{i+a}=1$. Similarly $`y_{i+b}=1-y_i=1`$. The sites $i,i+a,i+b$ all belong to $`[0,L-1]`$. For packing, $-a\le j_0\le-1$ gives $i\ge0$, $i+a\le ab-1$, and $i+b\le P-1$. For the other case, $0\le j_0\le a-1$ even gives $i+a+b\le Q-1$.

The second implication and $`y_i\ne y_{i+a}`$ force $z_i=0$. Hence $z_{i+a}=1$ by exact coverage at $i+a$, and $z_{i+b}=1$ by the choice of residue class. Both flags are now one at each of $i+a$ and $i+b$. Thus there must be centers at both sites. Their tiles both cover $i+a+b$. This contradicts disjointness in the packing case. In the other case it contradicts exact coverage at $i+a+b$ inside the interval. Translation gives the obstruction on every interval of the stated length.

## Density bounds

In a packing, summing multiplicities over full disjoint intervals of length $P$ gives average multiplicity at most $(P-1)/P$, up to a boundary error tending to zero. For a covering, each interval of length $Q$ contributes total multiplicity at least $Q+1$. The multiplicity is the sum of four fixed translates of the center indicator. On a long interval its average differs from four times the center density there by a quantity tending uniformly to zero. Taking the upper or lower density gives the two desired inequalities. This argument applies to arbitrary center sets.

## Constructions attaining the bounds

For the odd packing case, $P=(a+1)(b-1)+1$ is coprime to $b$ and $b(a+1)\equiv a\pmod P$. Multiplication by $b^{-1}$ turns $S$ modulo $P$ into $`\{0,1,a+1,a+2\}`$. Write $0,\ldots,P-2$ as a rectangle of width $a+1$ and height $b-1$, with consecutive integers across each row. Both dimensions are even. Partitioning it into $2\times2$ squares packs precisely $(P-1)/4$ translates, leaving one residue uncovered. Multiplication by $b$ and periodic repetition give the required integer packing.

For covering, $Q=(a+1)(b+1)-1$ is also coprime to $b$, and $b(a+1)\equiv-a\pmod Q$. The image of $S$ under multiplication by $b^{-1}$ is a translate of $`\{0,1,a+1,a+2\}`$. Tile the rectangle of width $a+1$ and height $b+1$ before reducing its entries $0,\ldots,Q$ modulo $Q$. Its $(Q+1)/4$ starting positions remain distinct, since they are all between $0$ and $Q-1$. Exactly one residue is covered twice and all others once. Undoing the coordinate change and repeating gives the asserted covering. These examples also show that the two local obstruction lengths are sharp.

Finally, for opposite parities let $e$ be the even step, $o$ the odd step, and $2^t$ the largest power of two dividing $e$. Modulo $2^{t+1}$ take the even residues in $[0,2^t)$ as centers. Adding $0$ or $e$ covers each even residue exactly once. Translating these covered even residues by $o$ covers each odd residue exactly once. The resulting tiling attains both counting bounds.

## Verification and scope

The proof uses no computational assumptions. The [finite verifier](verify.py) independently searches local exact covers for small odd steps and checks the sharp periodic constructions across a larger range. Run `python3 results/symmetric-four-point-density/verify.py` from the repository root.

The statement concerns symmetric four-point sets of the form above. Natalchenko and Sagdeev's other conjecture on arbitrary lengths of two nonmixed gaps is a different question. A search of the original paper, the 2025 formulation and subsequent literature found no earlier general resolution of the packing and covering statements. Priority remains provisional.

### `LEAN.md`

# Checked Lean scope

`SymmetricFourPoint.translated_symmetric_four_point_densities` proves the exact
packing and covering densities of `{q,q+a,q+b,q+a+b}` for every integer `q` and
every pair of natural numbers with `0 < a < b`. There is no coprimality premise.
The formulas use the steps divided by their greatest common divisor. Both odd and opposite-parity cases are included.
The definitions use the supremum of actual upper center densities for packings
and the infimum of actual lower center densities for coverings. They apply to
arbitrary center sets, including nonperiodic sets.

The entry module is
[`SymmetricFourPointTranslated.lean`](../../lean/Conjectures/SymmetricFourPointTranslated.lean).
Its imports contain the local obstruction, finite-window counting, periodic
rectangle constructions, real density limits, literal tile semantics, and local
sharpness proofs. Shared interval and residue-count arguments are in
[`NonmixedGapDensity.lean`](../../lean/Conjectures/NonmixedGapDensity.lean) and
[`NonmixedGapResidues.lean`](../../lean/Conjectures/NonmixedGapResidues.lean).

## Main declarations

- `densities_odd` and `densities_opposite_parity`: the exact two parity cases.
- `odd_packing_witness`, `odd_covering_witness`, and `even_odd_tiling`: explicit periodic attainment.
- `packing_uncovered` and `no_exact_cover_interval`: universal local obstructions.
- `sharp_packing_interval` and `sharp_covering_interval`: intervals of lengths `P-1` and `Q-1` can be covered exactly once, so the obstruction lengths are optimal.
- `packing_iff_disjoint_translates` and `covering_iff_translates_cover`: equivalence with the literal four-point tile definitions.

All these names are in the `SymmetricFourPoint` namespace. No finite numerical
screen or unformalized published theorem is a premise. Common-divisor reduction uses exact residue-class counts and periodic block
expansion. Translating the tile preserves the same set of centers and hence
preserves both density problems. The local obstruction lengths refer to the
coprime normalized statement, as in the proof note.

## Validation

All ten source modules compiled with the pinned toolchain. Independent
`leanchecker` replay passed each module. A namespace audit rejected every
transitive axiom except `propext`, `Classical.choice`, and `Quot.sound`.
The combined extension audit also passed. Run `scripts/verify_lean.sh` from the
repository root to rebuild and replay the accepted package. Local module checks
and hosted CI are separate receipts.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/SymmetricFourPointTranslated.lean` (4.1 KB)

```lean
import Conjectures.SymmetricFourPointScaling

/-! Literal translated-tile semantics. Translating the tile shifts every
covered site by the same amount; the set of centers is unchanged. -/

namespace SymmetricFourPoint

/-- No site belongs to tiles placed at two distinct centers. -/
def PacksTile (A : Set ℤ) (S : Finset ℤ) : Prop :=
  ∀ (t c d : ℤ), c ∈ A → d ∈ A → t-c ∈ S → t-d ∈ S → c=d

/-- Every integer belongs to a tile placed at one of the centers. -/
def CoversTile (A : Set ℤ) (S : Finset ℤ) : Prop :=
  ∀ t : ℤ, ∃ c ∈ A, t-c ∈ S

noncomputable def tilePackingDensity (S : Finset ℤ) : ℝ :=
  sSup {d : ℝ | ∃ A : Set ℤ, PacksTile A S ∧ NonmixedGap.upperDensity A = d}

noncomputable def tileCoveringDensity (S : Finset ℤ) : ℝ :=
  sInf {d : ℝ | ∃ A : Set ℤ, CoversTile A S ∧ NonmixedGap.lowerDensity A = d}

def translatedTile (q a b : ℤ) : Finset ℤ := {q,q+a,q+b,q+a+b}

theorem mem_translatedTile (q a b t : ℤ) :
    t ∈ translatedTile q a b ↔ t-q ∈ tile a b := by
  simp only [translatedTile, tile, Finset.mem_insert, Finset.mem_singleton]
  omega

theorem mem_translatedTile_sub (q a b t c : ℤ) :
    t-c ∈ translatedTile q a b ↔ (t-q)-c ∈ tile a b := by
  rw [mem_translatedTile]
  have he : t-c-q = t-q-c := by ring
  rw [he]

theorem packs_translatedTile_iff (A : Set ℤ) (q a b : ℤ) :
    PacksTile A (translatedTile q a b) ↔ PacksTile A (tile a b) := by
  constructor
  · intro h t c d hc hd htc htd
    apply h (t+q) c d hc hd
    · apply (mem_translatedTile_sub q a b (t+q) c).2
      simpa only [add_sub_cancel_right] using htc
    · apply (mem_translatedTile_sub q a b (t+q) d).2
      simpa only [add_sub_cancel_right] using htd
  · intro h t c d hc hd htc htd
    exact h (t-q) c d hc hd
      ((mem_translatedTile_sub q a b t c).1 htc)
      ((mem_translatedTile_sub q a b t d).1 htd)

theorem covers_translatedTile_iff (A : Set ℤ) (q a b : ℤ) :
    CoversTile A (translatedTile q a b) ↔ CoversTile A (tile a b) := by
  constructor
  · intro h t
    obtain ⟨c,hc,htc⟩ := h (t+q)
    refine ⟨c,hc,?_⟩
    simpa only [add_sub_cancel_right] using (mem_translatedTile_sub q a b (t+q) c).1 htc
  · intro h t
    obtain ⟨c,hc,htc⟩ := h (t-q)
    exact ⟨c,hc,(mem_translatedTile_sub q a b t c).2 htc⟩

theorem tilePackingDensity_translated (q a b : ℤ) (ha : 0 < a) (hab : a < b) :
    tilePackingDensity (translatedTile q a b) = packingDensity a b := by
  unfold tilePackingDensity packingDensity
  congr 1
  ext d
  constructor
  · rintro ⟨A,hA,hd⟩
    refine ⟨A,?_,hd⟩
    apply (packing_iff_disjoint_translates A a b ha hab).2
    exact (packs_translatedTile_iff A q a b).1 hA
  · rintro ⟨A,hA,hd⟩
    refine ⟨A,?_,hd⟩
    apply (packs_translatedTile_iff A q a b).2
    exact (packing_iff_disjoint_translates A a b ha hab).1 hA

theorem tileCoveringDensity_translated (q a b : ℤ) :
    tileCoveringDensity (translatedTile q a b) = coveringDensity a b := by
  unfold tileCoveringDensity coveringDensity
  congr 1
  ext d
  constructor
  · rintro ⟨A,hA,hd⟩
    refine ⟨A,?_,hd⟩
    apply (covering_iff_translates_cover A a b).2
    exact (covers_translatedTile_iff A q a b).1 hA
  · rintro ⟨A,hA,hd⟩
    refine ⟨A,?_,hd⟩
    apply (covers_translatedTile_iff A q a b).2
    exact (covering_iff_translates_cover A a b).1 hA

/-- Exact packing and covering densities for every translated symmetric
four-point set of integers. No coprimality hypothesis is required. -/
theorem translated_symmetric_four_point_densities (q : ℤ) (a b : ℕ)
    (ha : 0 < a) (hab : a < b) :
    tilePackingDensity {q,q+a,q+b,q+a+b} =
      packingTarget (a / Nat.gcd a b) (b / Nat.gcd a b) ∧
    tileCoveringDensity {q,q+a,q+b,q+a+b} =
      coveringTarget (a / Nat.gcd a b) (b / Nat.gcd a b) := by
  change tilePackingDensity (translatedTile q a b) = _ ∧
    tileCoveringDensity (translatedTile q a b) = _
  rw [tilePackingDensity_translated q a b (by exact_mod_cast ha) (by exact_mod_cast hab),
    tileCoveringDensity_translated]
  exact symmetric_four_point_densities_general a b ha hab

end SymmetricFourPoint
```

### `lean/Conjectures/NonmixedGapDensity.lean` (16.2 KB)

```lean
import Mathlib.Data.Int.Interval
import Mathlib.Data.Int.ModEq
import Mathlib.Data.Finset.Sort
import Mathlib.Algebra.BigOperators.Ring.Finset
import Mathlib.Algebra.Ring.Periodic
import Mathlib.Analysis.SpecificLimits.Basic
import Mathlib.Topology.Order.LiminfLimsup
import Mathlib.Analysis.Normed.Group.Continuity
import Mathlib.Analysis.Normed.Group.Real
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring
import Mathlib.Tactic.Positivity
import Mathlib.Tactic.NormNum

/-! Integer interval counts, symmetric upper/lower densities, and periodic sets.
These definitions are shared by the packing formalizations. -/

open Filter
open scoped Topology

namespace NonmixedGap

noncomputable def occupied (A : Set ℤ) (u v : ℤ) : Finset ℤ := by
  classical
  exact (Finset.Ico u v).filter (· ∈ A)

@[simp] theorem mem_occupied {A : Set ℤ} {u v t : ℤ} :
    t ∈ occupied A u v ↔ u ≤ t ∧ t < v ∧ t ∈ A := by
  classical
  simp only [occupied,Finset.mem_filter,Finset.mem_Ico,and_assoc]

noncomputable def count (A : Set ℤ) (u v : ℤ) : ℕ := (occupied A u v).card

theorem count_le_length (A : Set ℤ) {u v : ℤ} (huv : u ≤ v) :
    (count A u v : ℤ) ≤ v-u := by
  classical
  have hh : count A u v ≤ (Finset.Ico u v).card := Finset.card_filter_le _ _
  have hh' : (count A u v : ℤ) ≤ ((Finset.Ico u v).card : ℤ) := by exact_mod_cast hh
  simpa only [Int.card_Ico_of_le u v huv] using hh'

theorem count_mono (A : Set ℤ) {u v w z : ℤ} (hwu : w ≤ u) (hvz : v ≤ z) :
    count A u v ≤ count A w z := by
  apply Finset.card_le_card
  intro t ht
  obtain ⟨hu,hv,htA⟩ := mem_occupied.mp ht
  exact mem_occupied.mpr ⟨by omega,by omega,htA⟩

theorem count_add (A : Set ℤ) {u v w : ℤ} (huv : u ≤ v) (hvw : v ≤ w) :
    count A u w = count A u v+count A v w := by
  classical
  have hset : occupied A u w = occupied A u v ∪ occupied A v w := by
    ext t
    simp only [Finset.mem_union,mem_occupied]
    constructor
    · rintro ⟨htu,htw,htA⟩
      by_cases htv : t < v
      · exact Or.inl ⟨htu,htv,htA⟩
      · exact Or.inr ⟨by omega,htw,htA⟩
    · rintro (⟨htu,htv,htA⟩ | ⟨htv,htw,htA⟩)
      · exact ⟨htu,lt_of_lt_of_le htv hvw,htA⟩
      · exact ⟨le_trans huv htv,htw,htA⟩
  have hdis : Disjoint (occupied A u v) (occupied A v w) := by
    rw [Finset.disjoint_left]
    intro t ht ht'
    have hh := mem_occupied.mp ht
    have hh' := mem_occupied.mp ht'
    omega
  unfold count
  rw [hset,Finset.card_union_of_disjoint hdis]

@[simp] theorem count_self (A : Set ℤ) (u : ℤ) : count A u u = 0 := by
  simp [count,occupied]

theorem count_unit (A : Set ℤ) [DecidablePred (· ∈ A)] (u : ℤ) :
    count A u (u+1) = if u ∈ A then 1 else 0 := by
  classical
  have hI : Finset.Ico u (u+1) = {u} := by
    ext t
    simp only [Finset.mem_Ico,Finset.mem_singleton]
    omega
  by_cases hu : u ∈ A
  · have hs : occupied A u (u+1) = {u} := by
      ext t
      simp only [mem_occupied,Finset.mem_singleton]
      constructor
      · intro hh; omega
      · intro hh; subst t; exact ⟨by omega,by omega,hu⟩
    simp only [count,hs,Finset.card_singleton,hu,ite_true]
  · have hs : occupied A u (u+1) = ∅ := by
      ext t
      simp only [mem_occupied,Finset.notMem_empty,iff_false]
      intro hh
      have ht : t=u := by omega
      subst t
      exact hu hh.2.2
    simp only [count,hs,Finset.card_empty,hu,ite_false]

/-- An adaptive bounded-length block estimate controls every interval. Empty
sites use singleton blocks, so no positive-density assumption is needed. -/
theorem local_block_upper (A : Set ℤ) (δ : ℝ) (hδ : 0 ≤ δ) (B : ℕ)
    (hblocks : ∀ t ∈ A, ∃ L : ℕ, 0 < L ∧ L ≤ B ∧
      (count A t (t+(L:ℤ)) : ℝ) ≤ δ*(L:ℝ)) :
    ∀ (N : ℕ) (u : ℤ), (count A u (u+(N:ℤ)) : ℝ) ≤ δ*(N:ℝ)+(B:ℝ) := by
  classical
  intro N
  induction N using Nat.strong_induction_on with
  | h N ih =>
    intro u
    by_cases hN : N=0
    · subst N
      simp only [Nat.cast_zero,add_zero,count_self,mul_zero]
      positivity
    have hNp : 0 < N := by omega
    by_cases hu : u ∈ A
    · obtain ⟨L,hL,hLB,hlocal⟩ := hblocks u hu
      by_cases hLN : L ≤ N
      · have hshort : N-L < N := by omega
        have htail := ih (N-L) hshort (u+(L:ℤ))
        have hjoin : (u+(L:ℤ))+((N-L:ℕ):ℤ) = u+(N:ℤ) := by omega
        have hcount := count_add A (show u ≤ u+(L:ℤ) by omega)
          (show u+(L:ℤ) ≤ u+(N:ℤ) by omega)
        rw [hjoin] at htail
        have hcountR : (count A u (u+(N:ℤ)) : ℝ) =
            (count A u (u+(L:ℤ)) : ℝ)+(count A (u+(L:ℤ)) (u+(N:ℤ)) : ℝ) := by
          exact_mod_cast hcount
        have hsplit : ((N-L:ℕ):ℝ)+(L:ℝ) = N := by exact_mod_cast Nat.sub_add_cancel hLN
        have hδsplit := congrArg (fun x : ℝ => δ*x) hsplit
        nlinarith only [hlocal,htail,hcountR,hδsplit]
      · have hlen := count_le_length A (show u ≤ u+(N:ℤ) by omega)
        have hlen' : (count A u (u+(N:ℤ)) : ℤ) ≤ N := by omega
        have hlenR : (count A u (u+(N:ℤ)) : ℝ) ≤ N := by exact_mod_cast hlen'
        have hNB : (N:ℝ) ≤ B := by exact_mod_cast (show N ≤ B by omega)
        have hmul : 0 ≤ δ*(N:ℝ) := mul_nonneg hδ (Nat.cast_nonneg N)
        linarith only [hlenR,hNB,hmul]
    · have htail := ih (N-1) (by omega) (u+1)
      have hjoin : (u+1)+((N-1:ℕ):ℤ) = u+(N:ℤ) := by omega
      rw [hjoin] at htail
      have hcount := count_add A (show u ≤ u+1 by omega)
        (show u+1 ≤ u+(N:ℤ) by omega)
      rw [count_unit,ite_eq_right hu,zero_add] at hcount
      have hsplit : ((N-1:ℕ):ℝ)+1 = N := by exact_mod_cast Nat.sub_add_cancel (show 1 ≤ N by omega)
      rw [hcount]
      nlinarith only [htail,hsplit,hδ]

theorem local_block_uniform_upper (A : Set ℤ) (δ : ℝ) (hδ : 0 ≤ δ) (B : ℕ)
    (hblocks : ∀ t ∈ A, ∃ L : ℕ, 0 < L ∧ L ≤ B ∧
      (count A t (t+(L:ℤ)) : ℝ) ≤ δ*(L:ℝ)) :
    ∀ u v : ℤ, u ≤ v → (count A u v : ℝ) ≤ δ*(v-u)+(B:ℝ) := by
  intro u v huv
  have hh := local_block_upper A δ hδ B hblocks (v-u).toNat u
  have hcast : ((v-u).toNat:ℤ) = v-u := Int.toNat_of_nonneg (by omega)
  have hcastR : ((v-u).toNat:ℝ) = (v:ℝ)-(u:ℝ) := by exact_mod_cast hcast
  simpa only [hcast,hcastR,add_sub_cancel] using hh

noncomputable def densitySeq (A : Set ℤ) (N : ℕ) : ℝ :=
  (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ)/(2*(N:ℝ)+1)

noncomputable def upperDensity (A : Set ℤ) : ℝ := limsup (densitySeq A) atTop

noncomputable def lowerDensity (A : Set ℤ) : ℝ := liminf (densitySeq A) atTop

theorem densitySeq_nonneg (A : Set ℤ) (N : ℕ) : 0 ≤ densitySeq A N := by
  unfold densitySeq
  positivity

theorem densitySeq_le_one (A : Set ℤ) (N : ℕ) : densitySeq A N ≤ 1 := by
  have hh := count_le_length A (show -(N:ℤ) ≤ (N:ℤ)+1 by omega)
  have hh' : (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) ≤ 2*(N:ℝ)+1 := by
    have hh'' : (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) ≤ ((N:ℝ)+1)-(-(N:ℝ)) := by
      exact_mod_cast hh
    linarith only [hh'']
  unfold densitySeq
  apply (div_le_one (by positivity : 0 < 2*(N:ℝ)+1)).mpr
  exact hh'

theorem densitySeq_bounded_below (A : Set ℤ) :
    atTop.IsBoundedUnder (· ≥ ·) (densitySeq A) := by
  refine ⟨0,?_⟩
  change ∀ᶠ N : ℕ in atTop, 0 ≤ densitySeq A N
  exact Eventually.of_forall (densitySeq_nonneg A)

theorem densitySeq_bounded_above (A : Set ℤ) :
    atTop.IsBoundedUnder (· ≤ ·) (densitySeq A) := by
  refine ⟨1,?_⟩
  change ∀ᶠ N : ℕ in atTop, densitySeq A N ≤ 1
  exact Eventually.of_forall (densitySeq_le_one A)

theorem density_error_tendsto (C : ℝ) :
    Tendsto (fun N : ℕ => C/(2*(N:ℝ)+1)) atTop (𝓝 0) := by
  have ht : Tendsto (fun N : ℕ => 2*N+1) atTop atTop :=
    tendsto_atTop_mono (fun N => by omega : ∀ N : ℕ, N ≤ 2*N+1) tendsto_id
  simpa only [Function.comp_def,Nat.cast_add,Nat.cast_mul,Nat.cast_ofNat,Nat.cast_one] using
    (tendsto_const_div_atTop_nhds_zero_nat C).comp ht

/-- A uniform finite-interval upper bound implies the asserted upper density. -/
theorem uniform_count_upper (A : Set ℤ) (δ C : ℝ)
    (h : ∀ u v : ℤ, u ≤ v → (count A u v : ℝ) ≤ δ*(v-u)+C) :
    upperDensity A ≤ δ := by
  apply le_of_forall_pos_le_add
  intro ε hε
  apply Filter.limsup_le_of_le (densitySeq_bounded_below A).isCoboundedUnder_le
  have he := (density_error_tendsto C).eventually (gt_mem_nhds hε)
  filter_upwards [he] with N hN
  have hn : 0 < 2*(N:ℝ)+1 := by positivity
  have hh := h (-(N:ℤ)) ((N:ℤ)+1) (by omega)
  have hh' : (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) ≤ δ*(2*(N:ℝ)+1)+C := by
    push_cast at hh
    nlinarith only [hh]
  change (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ)/(2*(N:ℝ)+1) ≤ δ+ε
  rw [div_le_iff₀ hn]
  have he' := (div_lt_iff₀ hn).mp hN
  nlinarith only [hh',he']

/-- The corresponding lower bound is used for coverings. -/
theorem uniform_count_lower (A : Set ℤ) (δ C : ℝ)
    (h : ∀ u v : ℤ, u ≤ v → δ*(v-u)-C ≤ (count A u v : ℝ)) :
    δ ≤ lowerDensity A := by
  apply le_of_forall_lt_imp_le_of_dense
  intro y hy
  have hε : 0 < δ-y := by linarith
  apply Filter.le_liminf_of_le (densitySeq_bounded_above A).isCoboundedUnder_ge
  have he := (density_error_tendsto C).eventually (gt_mem_nhds hε)
  filter_upwards [he] with N hN
  have hn : 0 < 2*(N:ℝ)+1 := by positivity
  have hh := h (-(N:ℤ)) ((N:ℤ)+1) (by omega)
  have hh' : δ*(2*(N:ℝ)+1)-C ≤ (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) := by
    push_cast at hh
    nlinarith only [hh]
  change y ≤ (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ)/(2*(N:ℝ)+1)
  rw [le_div_iff₀ hn]
  have he' := (div_lt_iff₀ hn).mp hN
  nlinarith only [hh',he']

def IsPeriodic (A : Set ℤ) (P : ℤ) : Prop := ∀ t, t+P ∈ A ↔ t ∈ A

theorem periodic_mod_iff {A : Set ℤ} {P : ℤ} (h : IsPeriodic A P) (t : ℤ) :
    t%P ∈ A ↔ t ∈ A := by
  have hf : Function.Periodic (fun t => t ∈ A) P := fun t => propext (h t)
  have hh : (t-(t/P)*P ∈ A) = (t ∈ A) := by
    simpa using hf.sub_int_mul_eq (x := t) (t/P)
  have he : t-(t/P)*P = t%P := by
    have he' := Int.emod_add_mul_ediv t P
    nlinarith only [he']
  rw [he] at hh
  exact iff_of_eq hh

/-- Every full period has exactly the same number of centers, including periods
beginning at negative integers. -/
theorem count_period {A : Set ℤ} {P : ℤ} (hP : 0 < P) (hA : IsPeriodic A P) (u : ℤ) :
    count A u (u+P) = count A 0 P := by
  classical
  have himage0 := Int.image_Ico_emod u P (le_of_lt hP)
  have hinj : Set.InjOn (fun t : ℤ => t%P) (Finset.Ico u (u+P) : Set ℤ) := by
    apply Finset.card_image_iff.mp
    rw [himage0,Int.card_Ico,Int.card_Ico]
    congr 1
    ring
  have himage : (occupied A u (u+P)).image (fun t => t%P) = occupied A 0 P := by
    ext t
    constructor
    · intro ht
      obtain ⟨v,hv,rfl⟩ := Finset.mem_image.mp ht
      obtain ⟨_,_,hvA⟩ := mem_occupied.mp hv
      exact mem_occupied.mpr ⟨Int.emod_nonneg _ (by omega),Int.emod_lt_of_pos _ hP,
        (periodic_mod_iff hA v).mpr hvA⟩
    · intro ht
      obtain ⟨ht0,htP,htA⟩ := mem_occupied.mp ht
      have htI : t ∈ (Finset.Ico u (u+P)).image (fun t => t%P) := by
        rw [himage0]
        exact Finset.mem_Ico.mpr ⟨ht0,htP⟩
      obtain ⟨v,hv,hvt⟩ := Finset.mem_image.mp htI
      refine Finset.mem_image.mpr ⟨v,?_,hvt⟩
      obtain ⟨hvu,hvP⟩ := Finset.mem_Ico.mp hv
      refine mem_occupied.mpr ⟨hvu,hvP,?_⟩
      apply (periodic_mod_iff hA v).mp
      rwa [hvt]
  unfold count
  rw [←himage]
  symm
  apply Finset.card_image_of_injOn
  intro x hx y hy he
  exact hinj (Finset.mem_Ico.mpr ⟨(mem_occupied.mp hx).1,(mem_occupied.mp hx).2.1⟩)
    (Finset.mem_Ico.mpr ⟨(mem_occupied.mp hy).1,(mem_occupied.mp hy).2.1⟩) he

theorem count_periods {A : Set ℤ} {P : ℤ} (hP : 0 < P) (hA : IsPeriodic A P)
    (u : ℤ) (q : ℕ) : count A u (u+(q:ℤ)*P) = q*count A 0 P := by
  induction q with
  | zero => simp
  | succ q ih =>
    have he : u+((q+1:ℕ):ℤ)*P = (u+(q:ℤ)*P)+P := by push_cast; ring
    have huq : u ≤ u+(q:ℤ)*P := by
      have hh : 0 ≤ (q:ℤ)*P := mul_nonneg (Int.natCast_nonneg q) (le_of_lt hP)
      omega
    rw [he,count_add A huq (by omega),ih,count_period hP hA]
    ring

/-- A periodic set differs from its period average by at most one period in
every finite integer interval. -/
theorem periodic_interval_bounds {A : Set ℤ} {P : ℤ}
    (hP : 0 < P) (hA : IsPeriodic A P) (u v : ℤ) (huv : u ≤ v) :
    (count A 0 P : ℝ)/(P:ℝ)*(v-u)-(P:ℝ) ≤ (count A u v : ℝ) ∧
    (count A u v : ℝ) ≤ (count A 0 P : ℝ)/(P:ℝ)*(v-u)+(P:ℝ) := by
  let q : ℕ := ((v-u)/P).toNat
  have hq0 : 0 ≤ (v-u)/P := Int.ediv_nonneg (by omega) (le_of_lt hP)
  have hq : (q:ℤ) = (v-u)/P := Int.toNat_of_nonneg hq0
  have hrem := Int.emod_nonneg (v-u) (ne_of_gt hP)
  have hremP := Int.emod_lt_of_pos (v-u) hP
  have hdiv := Int.emod_add_mul_ediv (v-u) P
  have hlo : u+(q:ℤ)*P ≤ v := by rw [hq]; nlinarith only [hrem,hdiv]
  have hhi : v ≤ u+((q+1:ℕ):ℤ)*P := by
    push_cast
    rw [hq]
    nlinarith only [hremP,hdiv]
  have hclo := count_mono A (le_refl u) hlo
  have hchi := count_mono A (le_refl u) hhi
  rw [count_periods hP hA u q] at hclo
  rw [count_periods hP hA u (q+1)] at hchi
  have hcloR : (q:ℝ)*(count A 0 P : ℝ) ≤ (count A u v : ℝ) := by exact_mod_cast hclo
  have hchiR : ((q:ℝ)+1)*(count A 0 P : ℝ) ≥ (count A u v : ℝ) := by exact_mod_cast hchi
  have hloInt : (q:ℤ)*P ≤ v-u := by omega
  have hhiInt : v-u ≤ ((q:ℤ)+1)*P := by push_cast at hhi; omega
  have hloR : (q:ℝ)*(P:ℝ) ≤ (v:ℝ)-(u:ℝ) := by exact_mod_cast hloInt
  have hhiR : (v:ℝ)-(u:ℝ) ≤ ((q:ℝ)+1)*(P:ℝ) := by exact_mod_cast hhiInt
  have hPR : (0:ℝ) < P := by exact_mod_cast hP
  have hCP : (count A 0 P : ℝ) ≤ P := by
    have hCP' : (count A 0 P : ℤ) ≤ P := by simpa only [sub_zero] using count_le_length A (le_of_lt hP)
    exact_mod_cast hCP'
  let δ : ℝ := (count A 0 P : ℝ)/(P:ℝ)
  have hδ : 0 ≤ δ := by dsimp [δ]; positivity
  have hδP : δ*(P:ℝ) = (count A 0 P : ℝ) := by
    dsimp [δ]
    exact div_mul_cancel₀ _ (ne_of_gt hPR)
  have hδq := congrArg (fun x : ℝ => (q:ℝ)*x) hδP
  have hlow := mul_le_mul_of_nonneg_left hloR hδ
  have hhigh := mul_le_mul_of_nonneg_left hhiR hδ
  constructor <;> nlinarith only [hcloR,hchiR,hCP,hδq,hδP,hlow,hhigh]

/-- Matching interval bounds give an actual density limit. -/
theorem uniform_count_tendsto (A : Set ℤ) (δ C : ℝ)
    (h : ∀ u v : ℤ, u ≤ v →
      δ*(v-u)-C ≤ (count A u v : ℝ) ∧ (count A u v : ℝ) ≤ δ*(v-u)+C) :
    Tendsto (densitySeq A) atTop (𝓝 δ) := by
  apply (tendsto_iff_norm_sub_tendsto_zero (f := densitySeq A) (b := δ)).mpr
  apply squeeze_zero (g := fun N : ℕ => C/(2*(N:ℝ)+1)) (fun N => norm_nonneg _)
  · intro N
    have hn : 0 < 2*(N:ℝ)+1 := by positivity
    obtain ⟨hlo,hhi⟩ := h (-(N:ℤ)) ((N:ℤ)+1) (by omega)
    have hlo' : δ*(2*(N:ℝ)+1)-C ≤ (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) := by
      push_cast at hlo
      nlinarith only [hlo]
    have hhi' : (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ) ≤ δ*(2*(N:ℝ)+1)+C := by
      push_cast at hhi
      nlinarith only [hhi]
    rw [Real.norm_eq_abs,abs_le]
    unfold densitySeq
    have hlo'' : δ-C/(2*(N:ℝ)+1) ≤
        (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ)/(2*(N:ℝ)+1) := by
      simpa only [sub_div,mul_div_cancel_right₀ _ (ne_of_gt hn)] using
        (div_le_div_iff_of_pos_right hn).mpr hlo'
    have hhi'' : (count A (-(N:ℤ)) ((N:ℤ)+1) : ℝ)/(2*(N:ℝ)+1) ≤
        δ+C/(2*(N:ℝ)+1) := by
      simpa only [add_div,mul_div_cancel_right₀ _ (ne_of_gt hn)] using
        (div_le_div_iff_of_pos_right hn).mpr hhi'
    constructor <;> linarith only [hlo'',hhi'']
  · exact density_error_tendsto C

theorem periodic_density {A : Set ℤ} {P : ℤ} (hP : 0 < P) (hA : IsPeriodic A P) :
    Tendsto (densitySeq A) atTop (𝓝 ((count A 0 P : ℝ)/(P:ℝ))) := by
  exact uniform_count_tendsto A _ P (periodic_interval_bounds hP hA)

theorem periodic_upperDensity {A : Set ℤ} {P : ℤ} (hP : 0 < P) (hA : IsPeriodic A P) :
    upperDensity A = (count A 0 P : ℝ)/(P:ℝ) :=
  (periodic_density hP hA).limsup_eq

theorem periodic_lowerDensity {A : Set ℤ} {P : ℤ} (hP : 0 < P) (hA : IsPeriodic A P) :
    lowerDensity A = (count A 0 P : ℝ)/(P:ℝ) :=
  (periodic_density hP hA).liminf_eq

end NonmixedGap
```

### `lean/Conjectures/NonmixedGapResidues.lean` (7.7 KB)

```lean
import Conjectures.NonmixedGapDensity

namespace NonmixedGap

def residueSlice (A : Set ℤ) (g r : ℤ) : Set ℤ := {t | r+g*t ∈ A}

/-- Exact decomposition into the residue classes of a positive scale. -/
theorem count_residue_blocks (A : Set ℤ) {g : ℤ} (hg : 0 < g) (u v : ℤ) :
    count A (g*u) (g*v) =
      ∑ r ∈ Finset.Ico 0 g, count (residueSlice A g r) u v := by
  classical
  have hcard := Finset.card_eq_sum_card_fiberwise
    (s:=occupied A (g*u) (g*v)) (t:=Finset.Ico 0 g) (f:=fun x : ℤ => x%g)
    (by
      intro x hx
      exact Finset.mem_Ico.mpr ⟨Int.emod_nonneg _ (ne_of_gt hg),Int.emod_lt_of_pos _ hg⟩)
  change (occupied A (g*u) (g*v)).card = _
  rw [hcard]
  apply Finset.sum_congr rfl
  intro r hr
  obtain ⟨hr0,hrg⟩ := Finset.mem_Ico.mp hr
  symm
  unfold count
  apply Finset.card_bij (fun t _ => r+g*t)
  · intro t ht
    obtain ⟨htu,htv,htA⟩ := mem_occupied.mp ht
    apply Finset.mem_filter.mpr
    refine ⟨mem_occupied.mpr ⟨?_,?_,htA⟩,?_⟩
    · have hh := mul_le_mul_of_nonneg_left htu (le_of_lt hg)
      linarith only [hh,hr0]
    · have hh := mul_le_mul_of_nonneg_left (show t+1 ≤ v by omega) (le_of_lt hg)
      nlinarith only [hh,hrg]
    · simp only [Int.add_emod,Int.mul_emod,Int.emod_self,zero_mul,Int.zero_emod,add_zero,
        Int.emod_eq_of_lt hr0 hrg]
  · intro t ht t' ht' he
    have hh : g*t=g*t' := by omega
    exact mul_left_cancel₀ (ne_of_gt hg) hh
  · intro x hx
    obtain ⟨hx,hxr⟩ := Finset.mem_filter.mp hx
    obtain ⟨hxu,hxv,hxA⟩ := mem_occupied.mp hx
    have hxsplit := Int.emod_add_mul_ediv x g
    rw [hxr] at hxsplit
    refine ⟨x/g,mem_occupied.mpr ⟨?_,?_,?_⟩,by omega⟩
    · apply (Int.le_ediv_iff_mul_le hg).mpr
      nlinarith only [hxu]
    · apply (Int.ediv_lt_iff_lt_mul hg).mpr
      nlinarith only [hxv]
    · change r+g*(x/g) ∈ A
      rwa [hxsplit]

/-- Uniform estimates on every residue class give a uniform estimate on the
whole set. The error is independent of the interval's location and length. -/
theorem uniform_count_from_residues (A : Set ℤ) {g : ℤ} (hg : 0 < g)
    (δ C : ℝ) (hδ : 0 ≤ δ)
    (h : ∀ r : ℤ, 0 ≤ r → r < g → ∀ u v : ℤ, u ≤ v →
      (count (residueSlice A g r) u v : ℝ) ≤ δ*(v-u)+C) :
    ∀ u v : ℤ, u ≤ v →
      (count A u v : ℝ) ≤ δ*(v-u)+(g:ℝ)*(2*δ+C) := by
  intro u v huv
  have hum := Int.emod_nonneg u (ne_of_gt hg)
  have hvm := Int.emod_lt_of_pos v hg
  have hug := Int.emod_lt_of_pos u hg
  have hvg := Int.emod_nonneg v (ne_of_gt hg)
  have huq := Int.emod_add_mul_ediv u g
  have hvq := Int.emod_add_mul_ediv v g
  have hulo : g*(u/g) ≤ u := by omega
  have hvhi : v ≤ g*(v/g+1) := by nlinarith only [hvq,hvm]
  have hqq : u/g ≤ v/g+1 := by
    have hh := Int.ediv_le_ediv hg huv
    omega
  have hlen : g*(v/g+1-u/g) ≤ v-u+2*g := by nlinarith only [huq,hvq,hug,hvg]
  have hmono : (count A u v : ℝ) ≤ (count A (g*(u/g)) (g*(v/g+1)) : ℝ) := by
    exact_mod_cast count_mono A hulo hvhi
  have hc : ((Finset.Ico 0 g).card : ℝ) = (g:ℝ) := by
    have hh := Int.card_Ico_of_le 0 g (le_of_lt hg)
    simp only [sub_zero] at hh
    exact_mod_cast hh
  have hsum : (count A (g*(u/g)) (g*(v/g+1)) : ℝ) ≤
      (g:ℝ)*(δ*((v/g+1-u/g:ℤ):ℝ)+C) := by
    rw [count_residue_blocks A hg]
    rw [Nat.cast_sum]
    calc
      _ ≤ ∑ r ∈ Finset.Ico 0 g, (δ*((v/g+1-u/g:ℤ):ℝ)+C) := by
        apply Finset.sum_le_sum
        intro r hr
        obtain ⟨hr0,hrg⟩ := Finset.mem_Ico.mp hr
        simpa only [Int.cast_sub] using h r hr0 hrg _ _ hqq
      _ = _ := by rw [Finset.sum_const,nsmul_eq_mul,hc]
  have hlenR : (g:ℝ)*((v/g+1-u/g:ℤ):ℝ) ≤ (v:ℝ)-(u:ℝ)+2*(g:ℝ) := by
    exact_mod_cast hlen
  have hm := mul_le_mul_of_nonneg_left hlenR hδ
  nlinarith only [hmono,hsum,hm]

def blowUp (A : Set ℤ) (g : ℤ) : Set ℤ := {x | x/g ∈ A}

theorem residueSlice_blowUp (A : Set ℤ) {g r : ℤ} (hg : 0 < g)
    (hr0 : 0 ≤ r) (hrg : r < g) : residueSlice (blowUp A g) g r = A := by
  ext t
  change (r+g*t)/g ∈ A ↔ t ∈ A
  rw [Int.add_mul_ediv_left _ _ (ne_of_gt hg),Int.ediv_eq_zero_of_lt hr0 hrg,zero_add]

theorem blowUp_periodic {A : Set ℤ} {P g : ℤ} (hg : 0 < g)
    (hA : IsPeriodic A P) : IsPeriodic (blowUp A g) (g*P) := by
  intro x
  change (x+g*P)/g ∈ A ↔ x/g ∈ A
  rw [Int.add_mul_ediv_left _ _ (ne_of_gt hg)]
  exact hA (x/g)

theorem count_blowUp (A : Set ℤ) {g : ℤ} (hg : 0 < g) (u v : ℤ) :
    count (blowUp A g) (g*u) (g*v) = g.toNat*count A u v := by
  rw [count_residue_blocks _ hg]
  calc
    _ = ∑ r ∈ Finset.Ico 0 g, count A u v := by
      apply Finset.sum_congr rfl
      intro r hr
      obtain ⟨hr0,hrg⟩ := Finset.mem_Ico.mp hr
      rw [residueSlice_blowUp A hg hr0 hrg]
    _ = _ := by simp only [Finset.sum_const,nsmul_eq_mul,Int.card_Ico,sub_zero,Nat.cast_id]

theorem blowUp_upperDensity {A : Set ℤ} {P g : ℤ}
    (hg : 0 < g) (hP : 0 < P) (hA : IsPeriodic A P) :
    upperDensity (blowUp A g) = upperDensity A := by
  have hcount : (count (blowUp A g) 0 (g*P) : ℝ) = (g:ℝ)*(count A 0 P : ℝ) := by
    have hh := count_residue_blocks (blowUp A g) hg 0 P
    simp only [mul_zero] at hh
    rw [hh]
    push_cast
    have hs : ∑ r ∈ Finset.Ico 0 g, (count (residueSlice (blowUp A g) g r) 0 P : ℝ) =
        ∑ r ∈ Finset.Ico 0 g, (count A 0 P : ℝ) := by
      apply Finset.sum_congr rfl
      intro r hr
      obtain ⟨hr0,hrg⟩ := Finset.mem_Ico.mp hr
      rw [residueSlice_blowUp A hg hr0 hrg]
    rw [hs,Finset.sum_const,nsmul_eq_mul]
    congr 1
    have hh := Int.card_Ico_of_le 0 g (le_of_lt hg)
    simp only [sub_zero] at hh
    exact_mod_cast hh
  rw [periodic_upperDensity (mul_pos hg hP) (blowUp_periodic hg hA),
    periodic_upperDensity hP hA,hcount]
  push_cast
  have hgR : (g:ℝ) ≠ 0 := by exact_mod_cast ne_of_gt hg
  exact mul_div_mul_left _ _ hgR

theorem blowUp_lowerDensity {A : Set ℤ} {P g : ℤ}
    (hg : 0 < g) (hP : 0 < P) (hA : IsPeriodic A P) :
    lowerDensity (blowUp A g) = lowerDensity A := by
  rw [periodic_lowerDensity (mul_pos hg hP) (blowUp_periodic hg hA),
    periodic_lowerDensity hP hA]
  rw [←periodic_upperDensity (mul_pos hg hP) (blowUp_periodic hg hA),
    ←periodic_upperDensity hP hA]
  exact blowUp_upperDensity hg hP hA

theorem count_compl (A : Set ℤ) {u v : ℤ} (huv : u ≤ v) :
    (count A u v : ℝ)+(count Aᶜ u v : ℝ) = (v:ℝ)-(u:ℝ) := by
  classical
  have hh : count A u v+count Aᶜ u v = (Finset.Ico u v).card := by
    simpa only [count,occupied,Set.mem_compl_iff] using
      (Finset.card_filter_add_card_filter_not (s:=Finset.Ico u v) (fun x : ℤ => x ∈ A))
  have hlen := Int.card_Ico_of_le u v huv
  have hhI : (count A u v : ℤ)+(count Aᶜ u v : ℤ) = v-u := by
    have hh' : (count A u v : ℤ)+(count Aᶜ u v : ℤ) = ((Finset.Ico u v).card:ℤ) := by
      exact_mod_cast hh
    exact hh'.trans hlen
  exact_mod_cast hhI

theorem uniform_count_from_residues_lower (A : Set ℤ) {g : ℤ} (hg : 0 < g)
    (δ C : ℝ) (hδ : δ ≤ 1)
    (h : ∀ r : ℤ, 0 ≤ r → r < g → ∀ u v : ℤ, u ≤ v →
      δ*(v-u)-C ≤ (count (residueSlice A g r) u v : ℝ)) :
    ∀ u v : ℤ, u ≤ v →
      δ*(v-u)-(g:ℝ)*(2*(1-δ)+C) ≤ (count A u v : ℝ) := by
  have hcompl : ∀ r : ℤ, 0 ≤ r → r < g → ∀ u v : ℤ, u ≤ v →
      (count (residueSlice Aᶜ g r) u v : ℝ) ≤ (1-δ)*(v-u)+C := by
    intro r hr0 hrg u v huv
    have hlo := h r hr0 hrg u v huv
    have hh := count_compl (residueSlice A g r) huv
    have he : residueSlice Aᶜ g r = (residueSlice A g r)ᶜ := rfl
    rw [he]
    nlinarith only [hh,hlo]
  have hup := uniform_count_from_residues Aᶜ hg (1-δ) C (by linarith) hcompl
  intro u v huv
  have hh := count_compl A huv
  have hb := hup u v huv
  nlinarith only [hh,hb]

end NonmixedGap
```

