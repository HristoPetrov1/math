# 44. CUT 族 B：Nim 序列阈值猜想

- **英文原名**: CUT Family B: nim-sequence threshold
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/cut-family-b/`
- **Matched Lean Files**: `lean/Conjectures/CutFamilyTheorem.lean`

---

## 文字说明与证明

### `README.md`

# CUT Family B: the Ellis–Thanatipanonda nim-sequence conjecture

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

Ellis–Thanatipanonda (2022), Conj. 2: nim-sequence matches the base game iff the least odd cut above 1 exceeds three times the least even cut.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/cut-family-b/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

Complete formalization of the threshold theorem for the recursively defined games, including arbitrary infinite cut sets. The base-game formula and all added even cuts are proved internally. The proof also gives a discrepancy by pile size `4x` when the odd-cut threshold fails. See [the checked statements](../../lean/Conjectures/CutFamilyTheorem.lean) and [verification status](../../docs/lean-status.md).

### `PROOF.md`

# The sharp odd-cut threshold in Ellis–Thanatipanonda Family B

Cinna Davis and GPT-6.2 Astra, 18 November 2026

In the partition game CUT, a move with cut size $d$ splits one pile into $d+1$ nonempty piles of the same total size. Write $G_C(n)$ for the Sprague–Grundy value of a pile of size $n$ when the allowed cut sizes form $C$. A position with several piles has value equal to the bitwise XOR of their values. The value of a pile is the least nonnegative integer absent from its option values.

**Theorem.** Let $`C=\{1\}\cup X\cup Y`$, where $X$ is a nonempty set of even integers at least $4$, and $Y$ is a nonempty set of odd integers at least $5$. Put $x=\min X$ and $y=\min Y$. Then

```math
G_C(n)=G_{\{1,x\}}(n)\text{ for every }n\ge1
\quad\Longleftrightarrow\quad y>3x.
```

If $`y<3x`$, the two sequences differ at some $n\le4x$. The sets may be infinite.

Ellis and Thanatipanonda conjectured in Section 7, Conjecture 2, that $y>3x$ suffices for equality. Their Theorems 3 and 19 give the two published inputs below. [Published paper](https://doi.org/10.1016/j.dam.2022.08.027), [open text](https://arxiv.org/abs/2203.02457)

## The base game

Put $`g(n)=G_{\{1,x\}}(n)`$. Theorem 19 gives the same sequence for $`\{1\}\cup X`$. Theorem 3 gives $g(6xq+r)=8q+b(r)$ for $q\ge0$ and $1\le r\le6x$. The six blocks of $b$ each have length $x$. In the table, a parenthesized pair repeats to fill its block.

| Residue interval | Values in order |
| --- | --- |
| $1,\ldots,x$ | $(0,1)$ |
| $x+1,\ldots,2x$ | $(2,3)$ |
| $2x+1,\ldots,3x$ | $1,4$, followed by repetitions of $(5,4)$ |
| $3x+1,\ldots,4x$ | $(3,2)$ |
| $4x+1,\ldots,5x$ | $(4,5)$ |
| $5x+1,\ldots,6x$ | $(6,7)$ |

## Why a large cut preserves the value

We show that whenever $p\ge3x+2$ piles of positive sizes $`h_1,\ldots,h_p`$ sum to $n$, their XOR under $g$ is strictly less than $g(n)$.

Write $`h_i=6xq_i+r_i`$ with $1\le r_i\le6x$, and put $`Q=\sum_i q_i`$, $`R=\sum_i r_i`$. Since all $`b(r_i)<8`$, the XOR is exactly

```math
8(q_1\mathbin\oplus\cdots\mathbin\oplus q_p)
 +(b(r_1)\mathbin\oplus\cdots\mathbin\oplus b(r_p)).
```

The XOR of the quotients is at most their sum $Q$. If $R>6x$, then $n=6xQ+R$ gives $g(n)\ge8(Q+1)$, whereas the displayed value is at most $8Q+7$.

It remains to consider $3x+2\le p\le R\le6x$. Now $g(n)=8Q+b(R)$. Each residue uses $r_i-1$ units in excess of its mandatory first unit, for a total of $R-p$.

| Range of $R$ | Consequence for the residues | Upper bound on their XOR of $b$-values | Lower bound on $b(R)$ |
| --- | --- | --- | --- |
| $R\le4x$ | $R-p\le x-2$, so every residue is at most $x$. | $1$ | $2$ |
| $4x\lt R\le5x$ | $R-p\le2x-2$, so every residue is at most $2x$ and at most one exceeds $x$. | $3$ | $4$ |
| $5x\lt R\le6x$ | $R-p\le3x-2$, so every residue is at most $3x$. If one exceeds $2x$, all others are at most $x$. | $5$ | $6$ |

For the last row, if all residues are at most $2x$, their values all lie between $0$ and $3$, which is closed under XOR. Otherwise the single larger residue has value $1$, $4$ or $5$. All other values are $0$ or $1$, so their XOR with it is at most $5$. This proves the strict inequality in every case.

Suppose $y>3x$ and induct on $n$. By induction every smaller pile has value $g$ in the enlarged game. The options from cuts in $`\{1\}\cup X`$ therefore already have least excluded value $g(n)$. Every added odd cut produces at least $3x+2$ piles and hence an option of value strictly below $g(n)$. Adding such options leaves the least excluded value equal to $g(n)$. The initial pile of size one has no moves. This proves sufficiency for all $n$.

## Why the cutoff is sharp

Suppose $`d=y<3x`$. Make a cut of size $d$ on a pile of size $4x$. Choose one part of size $x+1$ and the other $d$ parts in $`[1,x]`$ with sum $3x-1$. This is possible since $d\le3x-1\le dx$. Every sum between $d$ and $dx$ is obtained by distributing up to $x-1$ extra units per part.

The sum $3x-1$ and the count $d$ are both odd, so an even number of these $d$ parts are even. In the first block $g(h)=1$ exactly when $h$ is even. Their XOR is therefore zero. The whole move has base value $g(x+1)=2$, which equals $g(4x)$ by the last entry of the fourth block.

If the two games agree at every smaller pile, this legal move to value $2$ forces the enlarged game's least excluded value at $4x$ to differ from $2$. Otherwise a difference already occurs earlier. Finally, $y$ is odd and $3x$ is even, so the two cases exhaust Family B.

## Verification and prior work

The accompanying checker computes options directly from pile splits and the least-excluded-value rule. It compares the two sequences on both sides of the cutoff, including multi-cut sets and piles spanning multiple periods. The proof above covers arbitrary sizes.

A literature search on 18 November 2026 by author names, conjecture number, Family B and the odd-cut threshold located the original conjecture and the authors' theorem about adding even cuts. A separate formal result explicitly treats their Family A conjecture. We found no earlier resolution of Conjecture 2 in those sources. Priority remains provisional. [Ellis and Thanatipanonda](https://arxiv.org/abs/2203.02457), [Family A result and scope](https://www.trureturing.org/research/ellis-thanatipanonda-2022-cut-family-a-conjecture-1/)

---

## 对应的 Lean 4 代码

### `lean/Conjectures/CutFamilyTheorem.lean` (7.3 KB)

```lean
import Conjectures.CutFamilyCover
import Conjectures.CutFamilyGame
import Mathlib.Data.List.Basic

namespace CutFamily

/-- The explicit formula satisfies the actual mex rule for any set consisting
of 1 and even cuts whose least member is x.  This includes infinite cut sets. -/
theorem even_base_mex (x : Nat) (hx : 4 ≤ x) (heven : x%2=0)
    (cuts : Set Nat) (h1 : 1 ∈ cuts) (hxcut : x ∈ cuts)
    (hcuts : ∀ d ∈ cuts, d=1 ∨ (x ≤ d ∧ d%2=0)) :
    SatisfiesMex cuts (value x) := by
  intro n hn
  constructor
  · rintro ⟨l,hpos,hlen,hcut,hsum,hxor⟩
    rcases hcuts _ hcut with hd | ⟨hd,he⟩
    · have hlen2 : l.length=2 := by omega
      obtain ⟨a,b,rfl⟩ := List.length_eq_two.mp hlen2
      have ha := hpos a (by simp)
      have hb := hpos b (by simp)
      simp only [List.sum_cons, List.sum_nil, Nat.add_zero] at hsum
      simp only [List.map_cons, List.map_nil, xorList, Nat.xor_zero] at hxor
      exact binary_cut_excludes x hx a b ha hb (by simpa only [hsum] using hxor)
    · have hh := even_cut_excludes x hx l hpos (by omega) (by omega)
      exact hh (by simpa only [hsum] using hxor)
  · intro v hv
    let q := (n-1)/(6*x)
    let r := (n-1)%(6*x)+1
    let j := v/8
    let z := v%8
    have hD : 0 < 6*x := by omega
    have hr : 0 < r := by dsimp [r]; omega
    have hru : r ≤ 6*x := by
      have hh := Nat.mod_lt (n-1) hD
      dsimp [r]
      omega
    have hnr : n=6*x*q+r := by
      have hh := Nat.mod_add_div (n-1) (6*x)
      dsimp [q,r]
      omega
    have hz : z < 8 := by dsimp [z]; omega
    have hvj : v=8*j+z := by
      have hh := Nat.mod_add_div v 8
      dsimp [j,z]
      omega
    have hval : value x n=8*q+block x r := by rw [hnr]; exact value_period x q r hx hr hru
    have hj : j ≤ q := by
      have hb := block_lt_eight x r
      omega
    have hpar : (n+1)%2=(r+1)%2 := by rw [hnr]; simp [Nat.add_mod,Nat.mul_mod]
    have realize : ∀ j, 6*x*j+x+1+cost x (z ^^^ ((n+1)%2)) ≤ n →
        OptionValue cuts (value x) n (8*j+z) := by
      intro j hs
      obtain ⟨l,hp,hl,hs,hv⟩ := many_pile_witness x n j z hx heven hz hs
      exact ⟨l,hp,by omega,by simpa only [hl, Nat.add_sub_cancel] using hxcut,hs,hv⟩
    by_cases hjlt : j < q
    · have hc := cost_le_five x (z ^^^ ((n+1)%2)) (by omega)
        (Nat.xor_lt_two_pow (n := 3) hz (by omega))
      have hmul : 6*x*j+6*x ≤ 6*x*q := by nlinarith
      rw [hvj]
      apply realize j
      omega
    · have hjq : j=q := by omega
      have hzb : z < block x r := by omega
      rcases first_period_cover x r z hx heven hr hru hzb with
        ⟨a,b,ha,hb,hab,habxor⟩ | hcost
      · have hau : a ≤ 6*x := by omega
        have hbu : b ≤ 6*x := by omega
        refine ⟨[6*x*q+a,b],?_,by simp,?_,?_,?_⟩
        · simp only [List.mem_cons, List.not_mem_nil, or_false]
          intro t ht
          rcases ht with rfl|rfl <;> omega
        · simpa using h1
        · simp only [List.sum_cons,List.sum_nil,Nat.add_zero]
          omega
        · simp only [List.map_cons,List.map_nil,xorList,Nat.xor_zero]
          rw [value_period x q a hx ha hau, value_first_period x b hb hbu,
            xor_low q (block x a) (block x b) (block_lt_eight x a) (block_lt_eight x b),
            habxor]
          omega
      · rw [hvj,hjq]
        apply realize q
        rw [hpar]
        omega

/-- Family B, with the base formula and preservation under every additional
even cut proved internally. -/
theorem family_b_threshold (x y : Nat) (hx : 4 ≤ x) (heven : x%2=0)
    (hy : 5 ≤ y) (hodd : y%2=1) (base extra : Set Nat)
    (h1 : 1 ∈ base) (hxbase : x ∈ base)
    (hbasecuts : ∀ d ∈ base, d=1 ∨ (x ≤ d ∧ d%2=0))
    (hyextra : y ∈ extra) (hmin : ∀ d ∈ extra, y ≤ d)
    (G : Nat → Nat) (hG : SatisfiesMex (base ∪ extra) G) :
    (∀ n, 0 < n → G n=value x n) ↔ 3*x < y := by
  exact family_b_threshold_of_base_formula x y hx heven hy hodd base extra
    hyextra hmin (even_base_mex x hx heven base h1 hxbase hbasecuts) G hG

/-- Comparison with the original two-cut game, stated through its actual mex
equations rather than through the displayed six-block expression. -/
theorem family_b_game_comparison (x y : Nat) (hx : 4 ≤ x) (heven : x%2=0)
    (hy : 5 ≤ y) (hodd : y%2=1) (base extra : Set Nat)
    (h1 : 1 ∈ base) (hxbase : x ∈ base)
    (hbasecuts : ∀ d ∈ base, d=1 ∨ (x ≤ d ∧ d%2=0))
    (hyextra : y ∈ extra) (hmin : ∀ d ∈ extra, y ≤ d)
    (G H : Nat → Nat) (hG : SatisfiesMex (base ∪ extra) G)
    (hH : SatisfiesMex {d | d=1 ∨ d=x} H) :
    (∀ n, 0 < n → G n=H n) ↔ 3*x < y := by
  have hformula : ∀ n, 0 < n → H n=value x n := by
    apply grundy_unique _ _ _ hH
    apply even_base_mex x hx heven _ (by simp) (by simp)
    intro d hd
    rcases hd with rfl|rfl
    · exact Or.inl rfl
    · exact Or.inr ⟨le_rfl,heven⟩
  have heq : (∀ n, 0 < n → G n=H n) ↔ (∀ n, 0 < n → G n=value x n) := by
    constructor <;> intro h n hn
    · rw [h n hn, hformula n hn]
    · rw [h n hn, hformula n hn]
  rw [heq]
  exact family_b_threshold x y hx heven hy hodd base extra h1 hxbase hbasecuts
    hyextra hmin G hG

#print axioms even_base_mex
#print axioms family_b_threshold
#print axioms family_b_game_comparison

theorem game_base_formula (x : Nat) (hx : 4 ≤ x) (heven : x%2=0) :
    ∀ n, 0 < n → gameValue ({1,x} : Set Nat) n=value x n := by
  apply grundy_unique _ _ _ (gameValue_mex _)
  apply even_base_mex x hx heven _ (by simp) (by simp)
  intro d hd
  have hh : d=1 ∨ d=x := by simpa using hd
  rcases hh with rfl|rfl
  · exact Or.inl rfl
  · exact Or.inr ⟨le_rfl,heven⟩

/-- The complete Family B theorem for the recursively defined CUT games.
The sets of even and odd cuts can both be infinite. -/
theorem family_b (X Y : Set Nat) (x y : Nat)
    (hxmem : x ∈ X) (hyMem : y ∈ Y)
    (hX : ∀ d ∈ X, 4 ≤ d ∧ d%2=0)
    (hY : ∀ d ∈ Y, 5 ≤ d ∧ d%2=1)
    (hxMin : ∀ d ∈ X, x ≤ d) (hyMin : ∀ d ∈ Y, y ≤ d) :
    (∀ n, 0 < n → gameValue ({1} ∪ X ∪ Y) n=gameValue ({1,x} : Set Nat) n) ↔
      3*x < y := by
  obtain ⟨hx,heven⟩ := hX x hxmem
  obtain ⟨hy,hodd⟩ := hY y hyMem
  have hb : ∀ d ∈ ({1} ∪ X : Set Nat), d=1 ∨ (x ≤ d ∧ d%2=0) := by
    intro d hd
    rcases hd with hd|hd
    · exact Or.inl (by simpa using hd)
    · exact Or.inr ⟨hxMin d hd,(hX d hd).2⟩
  have htwo : ({1,x} : Set Nat) = {d | d=1 ∨ d=x} := by ext d; simp
  apply family_b_game_comparison x y hx heven hy hodd ({1} ∪ X) Y
    (by simp) (Or.inr hxmem) hb hyMem hyMin _ _ (gameValue_mex _)
  rw [← htwo]
  exact gameValue_mex _

/-- The sharpness witness forces a difference no later than pile size 4x. -/
theorem family_b_difference_by_four_x (X Y : Set Nat) (x y : Nat)
    (hxmem : x ∈ X) (hyMem : y ∈ Y)
    (hX : ∀ d ∈ X, 4 ≤ d ∧ d%2=0)
    (hY : ∀ d ∈ Y, 5 ≤ d ∧ d%2=1) (hylt : y < 3*x) :
    ∃ n, 0 < n ∧ n ≤ 4*x ∧
      gameValue ({1} ∪ X ∪ Y) n ≠ gameValue ({1,x} : Set Nat) n := by
  obtain ⟨hx,heven⟩ := hX x hxmem
  obtain ⟨hy,hodd⟩ := hY y hyMem
  obtain ⟨n,hn,hnu,hne⟩ := small_odd_cut_forces_difference x y hx heven hy hodd
    hylt ({1} ∪ X ∪ Y) (Or.inr hyMem) _ (gameValue_mex _)
  refine ⟨n,hn,hnu,?_⟩
  simpa only [game_base_formula x hx heven n hn] using hne

#print axioms family_b
#print axioms family_b_difference_by_four_x

end CutFamily
```

