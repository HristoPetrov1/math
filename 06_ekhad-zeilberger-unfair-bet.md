# 6. Ekhad–Zeilberger 最不公平赌局猜想

- **英文原名**: Ekhad–Zeilberger’s most unfair bet conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/ekhad-zeilberger-unfair-bet/`
- **Matched Lean Files**: `lean/Conjectures/EkhadZeilbergerOverlap.lean`, `lean/Conjectures/EkhadZeilbergerWords.lean`

---

## 文字说明与证明

### `README.md`

# Ekhad–Zeilberger’s most unfair bet conjecture

In Litt’s game two players count overlapping occurrences of their chosen length-$k$ words in the same sequence of fair coin tosses. Ekhad and Zeilberger asked which pair maximizes the leading asymptotic difference between the players’ win probabilities. Their predicted pair is $H^{k-1}T$ against $H^k$. We prove it for every $k\ge2$, including uniqueness up to reversal, letter relabeling and player order. The maximum coefficient of $n^{-1/2}$ is $2^{k/2}(1-2^{1-k})/(2\sqrt{\pi})$. [Sponsor’s $100 OEIS donation challenge](https://sites.math.rutgers.edu/~zeilberg/mamarim/mamarimhtml/litt.html) · [Proof](PROOF.md)

The proof also gives the maximizing pair over every finite alphabet. When the two words must jointly contain every letter, as in the sponsor’s ranking code, the ternary maximizer is $1^{k-2}23$ against $1^k$. The proof covers all feasible alphabet sizes. [Sponsor’s Maple package, procedure Mihai](https://sites.math.rutgers.edu/~zeilberg/tokhniot/Litt.txt) · [Exact enumeration check](verify.py)

## Prior work and bounty status

The extremal conjecture is the *second* $100 challenge on the sponsor’s page. The first challenge concerned the asymptotic formula for an individual contest and was paid. Janson, Nica, and Segert proved the general formula for a fixed pair. Basdevant, Hénard, Maurel-Segala, and Singh proved exact fairness for words with the same autocorrelation. Segert’s May 2024 paper treats HT against HH, the original length-two game. We use the first two results and optimize the asymptotic coefficient over all pairs. A November 21, 2026 search of the sponsor’s page, these articles and references, arXiv, exact-phrase searches, and the repository found no prior published extremal proof. Independent review and adjudication of this new claim are pending. [Janson, Nica, and Segert](https://arxiv.org/abs/2503.19035) · [Fairness theorem](https://www.imo.universite-paris-saclay.fr/~arvind.singh/papers/litt_cr.pdf) · [Segert’s length-two result](https://arxiv.org/abs/2405.16660) · [Research issue](https://github.com/1337isnot1337/solved-conjectures/issues/219)

Run the supplementary check with `python verify.py`. All comparisons in the script use integer arithmetic.

### `PROOF.md`

# Ekhad–Zeilberger’s most unfair bet conjecture

Let $k\ge2$ and let the letters of a length-$n$ text be independent and uniform on an alphabet of $q\ge2$ symbols. Players choose distinct words $A,B$ of length $k$. A player wins when the count of their word exceeds the other count. Overlapping occurrences count. Define the advantage as the coefficient of $n^{-1/2}$ in the difference of win probabilities, with the more likely winner first. This is the statistic in the sponsor’s rankings. [Challenge and sample rankings](https://sites.math.rutgers.edu/~zeilberg/mamarim/mamarimhtml/litt.html)

**Theorem.** With unrestricted word choice, the largest advantage is

```math
 \frac{q^{k/2}}{2\sqrt{\pi}}M,\qquad M=\sum_{d=1}^{k-1}q^{-d}.
```

It is attained by $a^{k-1}b$ against $a^k$, $a\ne b$, or its reversal, up to relabeling and exchange of players. For fixed $q,k$ these pairs also maximize the gap itself for all sufficiently large $n$, since there are finitely many pairs and all other leading coefficients are strictly smaller.

## The overlap formula

Let $\theta_{UV}$ be the sum of $q^{-d}$ over shifts $1\le d<k$ for which the length-$(k-d)$ suffix of $U$ equals the prefix of $V$ of that length. Write $x=\theta_{BB}$, $y=\theta_{AA}$, and order the words so $x\ge y$. Put

```math
 z=\theta_{AB},\quad w=\theta_{BA},\quad
 V=1+x+y-z-w.
```

Theorem 1.1 and (4.19) of Janson, Nica, and Segert give the advantage as $q^{k/2}/(2\sqrt{\pi})$ times $(x-y)/\sqrt V$ when $x>y$. The asymptotic variance per letter of the signed count is $2q^{-k}V$. If $x=y$ the game is fair by the equal-autocorrelation theorem, including the exceptional binary pairs excluded from the expansion. Thus it suffices to consider $x>y$. [Janson–Nica–Segert](https://arxiv.org/abs/2503.19035) · [Basdevant and coauthors](https://www.imo.universite-paris-saclay.fr/~arvind.singh/papers/litt_cr.pdf)

## Nonconstant words

First suppose $B$ is nonconstant. Then $A$ is nonconstant as well, since a constant word has the maximum possible self-overlap $M$. Shift one gives no self-overlap for either. In particular

```math
 x\le M-q^{-1}< M/q.
\tag{1}
```

If neither cross-overlap has shift one, then $z+w\le2(M-q^{-1})<1$. Consequently $V>x+y$ and $(x-y)^2/V\le x<M^2$, using $M\ge1/q$.

Now suppose a cross-overlap has shift one. For $k=2$ all nonconstant words have zero self-overlap. For $k\ge3$, if the two interiors (positions 2 through $k-1$) are identical, a shift-one overlap forces the common interior to be a run of a single letter $c$. Indeed the overlap equates each interior letter to its neighbor and fixes the adjacent end of each word. In the orientation $A\to B$ the words have forms $a c^{k-1}$ and $c^{k-1} b$. Nonconstancy forces $a,b\ne c$. Both words are unbordered and $x=y=0$. The reverse orientation exchanges the roles.

It remains to bound $V$ for words with different interiors. For one window let $f=\mathbf{1}_A-\mathbf{1}_B$. Let $P$ center in both end letters, i.e. apply $(I-\mathbb E_1)(I-\mathbb E_k)$ where $\mathbb E_i$ averages over the letter at position $i$ keeping all others fixed. This is an orthogonal projection in $L^2$. For $W=w_1\ldots w_k$ it gives

```math
 P\mathbf{1}_W=
 (\mathbf{1}_{X_1=w_1}-q^{-1})
 \mathbf{1}_{X_2\cdots X_{k-1}=w_2\cdots w_{k-1}}
 (\mathbf{1}_{X_k=w_k}-q^{-1}).
```

The squared norm for one word is $q^{-k}(1-q^{-1})^2$. The two projected words have disjoint interior supports. Hence $\|Pf\|_2^2=2q^{-k}(1-q^{-1})^2$. Each translated $Pf$ is orthogonal to every $f$ or $Pf$ on another window, because one of its centered endpoints lies outside that window. On its own window it is orthogonal to $f-Pf$. Splitting the signed total into the translated projected terms and their residual therefore bounds its variance below by $(n-k+1)\|Pf\|_2^2$. Dividing by $n$ and taking the limit gives

```math
 V\ge(1-q^{-1})^2.
\tag{2}
```

Together with (1), this gives $(x-y)/\sqrt V<M/(q-1)\le M$. All nonconstant losers are strictly suboptimal.

## The constant loser and equality

Suppose $B=a^k$. Let $L,R$ be the lengths of the initial and terminal $a$-runs of $A$. They sum to at most $k-1$. Write $G(s)=\sum_{j=1}^s q^{j-k}$, including $G(0)=0$. Then $z+w=G(L)+G(R)\le G(L+R)\le G(k-1)=M$, and $x=M$. The first inequality is strict if both runs are positive, since the successive summands of $G$ increase strictly. Thus $V\ge1+y$ and $(M-y)/\sqrt V\le M$. Equality requires $y=0$ and one run of length $k-1$. These conditions hold precisely for the words stated in the theorem.

## When the two words must use the full alphabet

The sponsor’s Maple procedure `Mihai` retains a pair only when the union of its letters is the full alphabet. This is automatic for distinct binary words. For $q\ge3$ it changes the maximizer. The following gives the full-alphabet result, including the case in which no constant loser is feasible. [Ranking code](https://sites.math.rutgers.edu/~zeilberg/tokhniot/Litt.txt)

For $3\le q\le k+1$, a constant loser requires at least $q-1$ other letters in $A$, so $L+R\le k-q+1$. The preceding proof gives the best normalized advantage against this loser as

```math
 \frac{M}{\sqrt{1+M-G(k-q+1)}}.
```

It is attained by $a^{k-q+1} b_2\cdots b_q$ against $a^k$, with all $b_i$ distinct and different from $a$. This word is unbordered, and concentrating the available run at one end attains the cross-overlap bound. If $k=q-1$, it is just a permutation of the other letters.

For any nonconstant loser with $x>y$, at least one cross-overlap misses shift one. Otherwise both words have period two, the two phases of the same alternating word, and have equal self-overlap. It follows that $z+w\le2M-1/q$ and $V\ge1-2M+1/q\ge1/q$ since $M\le1/(q-1)$ and $q\ge3$. Inequality (1) now bounds the normalized advantage strictly below $M/\sqrt q$. This is smaller than the displayed constant-loser value, because $1+M<q$.

For $k+1<q\le2k$, put $d=q-k$ and $r=k-d$. When $r=0$, all letters in the two words are different and every game is fair. When $r>0$, an optimal loser $B$ is the length-$k$ prefix of repetitions of a block of $d$ distinct symbols. The winner $A$ consists of the remaining $k$ distinct symbols in any order.

To prove this last assertion, there are exactly $r$ repeats available among the $2k$ positions, in the sense that identifying equal letters reduces $2k$ positions to $q$ classes. A self-border or cross-overlap of length $j$ costs at least $j$ identifications. For a self-border the word has period $k-j$ and uses at most $k-j$ letters. For a cross-overlap each of the $j$ matching pairs is disjoint from all the others. Hence every overlap length is at most $r$. If $B$ has border length $r$, all identifications are used up by its period-$d$ equalities, so its $d$ residue classes are distinct, and $A$ uses $k$ fresh symbols. This is the claimed form, with $y=z=w=0$ and $x\ge q^{r-k}$.

If $B$ has no such border, $x\le G(r-1)<q^{r-k}/(q-1)$. Always $z+w\le2G(r)$, with $G(r)<1/(q(q-1))$ because $r\le k-2$. Put $u=1/(q(q-1))$. The proposed pair has normalized advantage at least $q^{r-k}/\sqrt{1+u}$. All competitors without a border of length $r$ have smaller advantage than $q^{r-k}/((q-1)\sqrt{1-2u})$. For $q\ge4$, $(q-1)^2(1-2u)>1+u$, proving strict optimality. If $q>2k$ no pair uses the full alphabet. For length one, distinct letters have symmetric counts and every game is fair.

### `LEAN_CANDIDATE.md`

# Lean candidate: overlap arithmetic and literal words

This is an **unregistered candidate**, not a verification receipt.

- [Scalar arithmetic](../../lean/Conjectures/EkhadZeilbergerOverlap.lean):
  geometric shift weights, both nonconstant-loser cases with explicit variance
  hypotheses, sharp constant-loser inequality and equality, and the intermediate
  full-alphabet comparison.
- [Literal finite-word bridge](../../lean/Conjectures/EkhadZeilbergerWords.lean):
  indexed suffix-prefix overlap predicate, exact shift sums, shift-one
  characterization of constant words, an all-length tail bound, the actual
  constant-word cross-overlap estimate via a mismatching position, the
  constant-loser extremal upper bound, and literal attainment by the proposed
  pair. The nonconstant theorem still retains the variance alternative.

The remaining obligations are the same-interior/shift-one exceptional
case, the double-endpoint variance projection (or an alternative direct
overlap argument), uniqueness of the extremizing word forms, the
full-alphabet combinatorial cases, and the published asymptotic and
equal-autocorrelation theorems. Unresolved hypotheses are explicit; no
full-result or accepted README verification status change is claimed.

Run from the repository root:

```sh
python3 scripts/verify_unfair_bet_candidate.py
```

The isolated workflow checks strict source compilation, the allowed axiom
list, and the stock kernel replay. A successful hosted receipt still
requires statement review before registration in the accepted package.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/EkhadZeilbergerOverlap.lean` (10.4 KB)

```lean
import Mathlib

/-! Candidate arithmetic component of the Ekhad–Zeilberger overlap proof.
The word-overlap and asymptotic-variance hypotheses remain explicit.
No claim is made here about the stochastic expansion for the actual game. -/

namespace EkhadZeilberger

noncomputable section

/-- Total weight of shifts 1 through n, with t = 1/q. -/
def overlapMass (t : ℝ) : ℕ → ℝ
  | 0 => 0
  | n + 1 => t + t * overlapMass t n

theorem overlapMass_nonneg (t : ℝ) (ht : 0 ≤ t) (n : ℕ) :
    0 ≤ overlapMass t n := by
  induction n with
  | zero => simp [overlapMass]
  | succ n ih =>
    simpa only [overlapMass] using add_nonneg ht (mul_nonneg ht ih)

theorem overlapMass_first_le (t : ℝ) (ht : 0 ≤ t) (n : ℕ) :
    t ≤ overlapMass t (n + 1) := by
  simp only [overlapMass]
  linarith [mul_nonneg ht (overlapMass_nonneg t ht n)]

theorem overlapMass_step (t : ℝ) (n : ℕ) :
    overlapMass t (n + 1) - overlapMass t n = t ^ (n + 1) := by
  induction n with
  | zero => simp [overlapMass]
  | succ n ih =>
    change overlapMass t (n + 1 + 1) - overlapMass t (n + 1) =
      t ^ (n + 1 + 1)
    calc
      overlapMass t (n + 1 + 1) - overlapMass t (n + 1) =
          t * (overlapMass t (n + 1) - overlapMass t n) := by
            simp only [overlapMass]
            ring
      _ = t ^ (n + 1 + 1) := by
        rw [ih, pow_succ t (n + 1), mul_comm]

theorem overlapMass_bound (t : ℝ) (ht : 0 ≤ t) (n : ℕ) :
    (1 - t) * overlapMass t n ≤ t := by
  induction n with
  | zero => simpa [overlapMass] using ht
  | succ n ih =>
    calc
      (1 - t) * overlapMass t (n + 1) =
          t * (1 - t) + t * ((1 - t) * overlapMass t n) := by
            simp only [overlapMass]
            ring
      _ ≤ t * (1 - t) + t * t :=
        add_le_add_left (mul_le_mul_of_nonneg_left ih ht) _
      _ = t := by ring

theorem overlapMass_le_one (t : ℝ) (ht : 0 ≤ t) (htwo : t ≤ 1 / 2)
    (n : ℕ) : overlapMass t n ≤ 1 := by
  by_contra! h
  have hp : 0 < 1 - t := by linarith
  have hh := mul_lt_mul_of_pos_left h hp
  have hb := overlapMass_bound t ht n
  linarith

/-- Missing the shift-one overlap gives a strict improvement for every n. -/
theorem missing_first_lt (t : ℝ) (ht : 0 < t) (n : ℕ) :
    overlapMass t (n + 1) - t < overlapMass t (n + 1) * t := by
  have he := overlapMass_step t n
  have hp : 0 < t ^ (n + 1) := pow_pos ht _
  have hlt : overlapMass t n < overlapMass t (n + 1) := by linarith
  calc
    overlapMass t (n + 1) - t = t * overlapMass t n := by
      simp only [overlapMass]
      ring
    _ < t * overlapMass t (n + 1) := mul_lt_mul_of_pos_left hlt ht
    _ = overlapMass t (n + 1) * t := mul_comm _ _

private theorem square_mono {a b : ℝ} (ha : 0 ≤ a) (hab : a ≤ b) :
    a ^ 2 ≤ b ^ 2 := by
  have h := mul_nonneg (sub_nonneg.mpr hab) (show 0 ≤ b + a by linarith)
  nlinarith only [h]

private theorem square_strict {a b : ℝ} (ha : 0 ≤ a) (hab : a < b) :
    a ^ 2 < b ^ 2 := by
  have h := mul_pos (sub_pos.mpr hab) (show 0 < b + a by linarith)
  nlinarith only [h]

theorem ratio_lt_of_square {a M V : ℝ} (hM : 0 ≤ M) (hV : 0 < V)
    (h : a ^ 2 < M ^ 2 * V) : a / Real.sqrt V < M := by
  have hs : 0 < Real.sqrt V := Real.sqrt_pos.2 hV
  apply (div_lt_iff₀ hs).2
  by_contra! hn
  have hh := square_mono (mul_nonneg hM hs.le) hn
  rw [mul_pow, Real.sq_sqrt hV.le] at hh
  exact (not_lt_of_ge hh) h

theorem ratio_le_of_square {a M V : ℝ} (hM : 0 ≤ M) (hV : 0 < V)
    (h : a ^ 2 ≤ M ^ 2 * V) : a / Real.sqrt V ≤ M := by
  have hs : 0 < Real.sqrt V := Real.sqrt_pos.2 hV
  apply (div_le_iff₀ hs).2
  by_contra! hn
  have hh := square_strict (mul_nonneg hM hs.le) hn
  rw [mul_pow, Real.sq_sqrt hV.le] at hh
  exact (not_lt_of_ge h) hh

/-- Nonconstant case with neither cross-overlap at shift one. -/
theorem no_shift_one_squared {t M x y V : ℝ} (ht : 0 < t)
    (hMt : t ≤ M) (hy : 0 ≤ y) (hyx : y ≤ x)
    (hx : x < M * t) (hV : x + y < V) :
    (x - y) ^ 2 < M ^ 2 * V := by
  have hM : 0 ≤ M := ht.le.trans hMt
  have hx0 : 0 ≤ x := hy.trans hyx
  have hv : 0 < V := lt_of_le_of_lt (add_nonneg hx0 hy) hV
  have hx' : x < M ^ 2 := calc
    x < M * t := hx
    _ ≤ M * M := mul_le_mul_of_nonneg_left hMt hM
    _ = M ^ 2 := by ring
  have hprod := mul_nonneg hy (show 0 ≤ 3 * x - y by linarith)
  have h1 : (x - y) ^ 2 ≤ x * (x + y) := by nlinarith only [hprod]
  calc
    (x - y) ^ 2 ≤ x * (x + y) := h1
    _ ≤ x * V := mul_le_mul_of_nonneg_left hV.le hx0
    _ < M ^ 2 * V := mul_lt_mul_of_pos_right hx' hv

/-- With different interiors the two-endpoint projection supplies this
variance bound. The projection itself is not formalized by this theorem. -/
theorem projected_variance_squared {t M x y V : ℝ} (htwo : t ≤ 1 / 2) (hM : 0 < M) (hy : 0 ≤ y) (hyx : y ≤ x)
    (hx : x < M * t) (hV : (1 - t) ^ 2 ≤ V) :
    (x - y) ^ 2 < M ^ 2 * V := by
  have ht' : t ≤ 1 - t := by linarith
  have hbound : x - y < M * (1 - t) := calc
    x - y ≤ x := sub_le_self x hy
    _ < M * t := hx
    _ ≤ M * (1 - t) := mul_le_mul_of_nonneg_left ht' hM.le
  calc
    (x - y) ^ 2 < (M * (1 - t)) ^ 2 :=
      square_strict (sub_nonneg.mpr hyx) hbound
    _ = M ^ 2 * (1 - t) ^ 2 := by ring
    _ ≤ M ^ 2 * V := mul_le_mul_of_nonneg_left hV (sq_nonneg M)

/-- Source overlap weights: the hypotheses say that the self-overlap of
the loser lacks shift one, and either both cross-overlaps lack it or the
projection lower bound holds. n+1 is k-1, so this covers all k >= 2. -/
theorem nonconstant_advantage_lt (t : ℝ) (n : ℕ) (x y z w V : ℝ)
    (ht : 0 < t) (htwo : t ≤ 1 / 2) (hy : 0 ≤ y) (hyx : y ≤ x)
    (hx : x ≤ overlapMass t (n + 1) - t)
    (hdef : V = 1 + x + y - z - w)
    (hcase : (z ≤ overlapMass t (n + 1) - t ∧
      w ≤ overlapMass t (n + 1) - t) ∨ (1 - t) ^ 2 ≤ V) :
    (x - y) / Real.sqrt V < overlapMass t (n + 1) := by
  let M := overlapMass t (n + 1)
  have hMt : t ≤ M := overlapMass_first_le t ht.le n
  have hM : 0 < M := ht.trans_le hMt
  have hmissing : M - t < M * t := missing_first_lt t ht n
  have hx' : x < M * t := hx.trans_lt hmissing
  rcases hcase with ⟨hz, hw⟩ | hproj
  · have hMone : M ≤ 1 := overlapMass_le_one t ht.le htwo (n + 1)
    have hhalf : M * t ≤ 1 / 2 := by
      calc
        M * t ≤ 1 * t := mul_le_mul_of_nonneg_right hMone ht.le
        _ ≤ 1 / 2 := by simpa only [one_mul] using htwo
    have hz' : z < M * t := hz.trans_lt hmissing
    have hw' : w < M * t := hw.trans_lt hmissing
    have hV : x + y < V := by linarith
    have hVpos : 0 < V := lt_of_le_of_lt (add_nonneg (hy.trans hyx) hy) hV
    exact ratio_lt_of_square hM.le hVpos (no_shift_one_squared ht hMt hy hyx hx' hV)
  · have hVpos : 0 < V :=
      lt_of_lt_of_le (pow_pos (show 0 < 1 - t by linarith) 2) hproj
    exact ratio_lt_of_square hM.le hVpos
      (projected_variance_squared htwo hM hy hyx hx' hproj)

/-- Constant loser: the cross-overlap bound gives the sharp extremum and
the exact algebraic equality conditions. The identification of words from
these conditions remains a separate combinatorial obligation. -/
theorem constant_loser_squared {M y z w V : ℝ} (hM : 0 < M)
    (hy : 0 ≤ y) (hyM : y ≤ M) (hcross : z + w ≤ M)
    (hdef : V = 1 + M + y - z - w) :
    (M - y) ^ 2 ≤ M ^ 2 * V ∧
      ((M - y) ^ 2 = M ^ 2 * V ↔ y = 0 ∧ z + w = M) := by
  have hV : 1 ≤ V := by linarith
  have h1 : (M - y) ^ 2 ≤ M ^ 2 :=
    square_mono (sub_nonneg.mpr hyM) (sub_le_self M hy)
  have h2 : M ^ 2 ≤ M ^ 2 * V := by
    simpa only [mul_one] using mul_le_mul_of_nonneg_left hV (sq_nonneg M)
  constructor
  · exact h1.trans h2
  · constructor
    · intro he
      have hy0 : y = 0 := by
        by_contra hn
        have hyp : 0 < y := lt_of_le_of_ne hy (Ne.symm hn)
        have hs : (M - y) ^ 2 < M ^ 2 :=
          square_strict (sub_nonneg.mpr hyM) (sub_lt_self M hyp)
        exact (ne_of_lt (hs.trans_le h2)) he
      refine ⟨hy0, ?_⟩
      by_contra hn
      have hz : z + w < M := lt_of_le_of_ne hcross hn
      have hV' : 1 < V := by linarith
      have h2' : M ^ 2 < M ^ 2 * V := by
        simpa only [mul_one] using mul_lt_mul_of_pos_left hV' (pow_pos hM 2)
      exact (ne_of_lt (h1.trans_lt h2')) he
    · rintro ⟨hy0, hz⟩
      have hV' : V = 1 := by linarith
      rw [hy0, hV', sub_zero, mul_one]

theorem constant_loser_advantage {M y z w V : ℝ} (hM : 0 < M)
    (hy : 0 ≤ y) (hyM : y ≤ M) (hcross : z + w ≤ M)
    (hdef : V = 1 + M + y - z - w) :
    (M - y) / Real.sqrt V ≤ M ∧
      ((M - y) / Real.sqrt V = M ↔ y = 0 ∧ z + w = M) := by
  have hV : 0 < V := by linarith
  have hsq := constant_loser_squared hM hy hyM hcross hdef
  refine ⟨ratio_le_of_square hM.le hV hsq.1, ?_⟩
  constructor
  · intro he
    have hprod : M - y = M * Real.sqrt V :=
      (div_eq_iff (ne_of_gt (Real.sqrt_pos.2 hV))).mp he
    apply hsq.2.mp
    rw [hprod, mul_pow, Real.sq_sqrt hV.le]
  · rintro ⟨hy0, hz⟩
    have hV' : V = 1 := by linarith
    rw [hy0, hV', sub_zero, Real.sqrt_one, div_one]

/-- All nonconstant competitors in the full-alphabet regime with a
variance floor t have squared normalized advantage strictly below M²*t. -/
theorem full_alphabet_nonconstant_squared {t M x y V : ℝ} (ht : 0 < t)
    (hy : 0 ≤ y) (hyx : y ≤ x) (hx : x < M * t)
    (hV : t ≤ V) : (x - y) ^ 2 < M ^ 2 * t * V := by
  have hbound : x - y < M * t := (sub_le_self x hy).trans_lt hx
  calc
    (x - y) ^ 2 < (M * t) ^ 2 :=
      square_strict (sub_nonneg.mpr hyx) hbound
    _ = M ^ 2 * t * t := by ring
    _ ≤ M ^ 2 * t * V :=
      mul_le_mul_of_nonneg_left hV (mul_nonneg (sq_nonneg M) ht.le)

/-- The constant-loser candidate with cross weight G beats every such
nonconstant competitor, expressed without square-root denominators. -/
theorem full_alphabet_constant_beats_nonconstant {t M x y V G : ℝ}
    (ht : 0 < t) (hM : 0 < M) (hy : 0 ≤ y) (hyx : y ≤ x)
    (hx : x < M * t) (hV : t ≤ V) (hG : 0 ≤ G) (hGM : G ≤ M)
    (hsmall : t * (1 + M) < 1) :
    (x - y) ^ 2 * (1 + M - G) < M ^ 2 * V := by
  have hp : 0 < 1 + M - G := by linarith
  have hVpos : 0 < V := ht.trans_le hV
  have ht' : t * (1 + M - G) < 1 := calc
    t * (1 + M - G) ≤ t * (1 + M) :=
      mul_le_mul_of_nonneg_left (by linarith) ht.le
    _ < 1 := hsmall
  calc
    (x - y) ^ 2 * (1 + M - G) < M ^ 2 * t * V * (1 + M - G) :=
      mul_lt_mul_of_pos_right
        (full_alphabet_nonconstant_squared ht hy hyx hx hV) hp
    _ = (M ^ 2 * V) * (t * (1 + M - G)) := by ring
    _ < (M ^ 2 * V) * 1 := mul_lt_mul_of_pos_left ht' (mul_pos (pow_pos hM 2) hVpos)
    _ = M ^ 2 * V := mul_one _

end

end EkhadZeilberger
```

### `lean/Conjectures/EkhadZeilbergerWords.lean` (13.1 KB)

```lean
import Conjectures.EkhadZeilbergerOverlap

open scoped BigOperators

/-! Exact finite-word bridge for the unfair-bet candidate. Words have a
literal finite index set. Each shift weight is included precisely when
the suffix-prefix equality holds. The probabilistic expansion and
projection bound remain outside this module. -/

namespace EkhadZeilberger

noncomputable section

variable {α : Type*} {k : ℕ}

/-- Shift d aligns the suffix of u with the prefix of v. -/
def WordOverlap (u v : Fin k → α) (d : ℕ) : Prop :=
  ∀ (i : ℕ) (hi : i + d < k), u ⟨i + d, hi⟩ = v ⟨i, by omega⟩

def ConstantWord (u : Fin k → α) : Prop :=
  ∀ i j, u i = u j

theorem constant_of_overlap_one (u : Fin k → α)
    (h : WordOverlap u u 1) : ConstantWord u := by
  intro i j
  have hk : 0 < k := by
    have hi := i.isLt
    omega
  have hto : ∀ (m : ℕ) (hm : m < k), u ⟨m, hm⟩ = u ⟨0, hk⟩ := by
    intro m
    induction m with
    | zero =>
      intro hm
      rfl
    | succ m ih =>
      intro hm
      have hprev : m < k := by omega
      exact (h m (by omega)).trans (ih hprev)
  exact (hto i.val i.isLt).trans (hto j.val j.isLt).symm

/-- One literal overlap term, zero when the overlap is absent. -/
def overlapTerm (t : ℝ) (u v : Fin k → α) (d : ℕ) : ℝ := by
  classical
  exact if WordOverlap u v d then t ^ d else 0

theorem overlapTerm_zero (t : ℝ) (u v : Fin k → α) (d : ℕ)
    (h : ¬ WordOverlap u v d) : overlapTerm t u v d = 0 := by
  classical
  simp [overlapTerm, h]

theorem overlapTerm_of_overlap (t : ℝ) (u v : Fin k → α) (d : ℕ)
    (h : WordOverlap u v d) : overlapTerm t u v d = t ^ d := by
  classical
  simp [overlapTerm, h]

theorem overlapTerm_nonneg (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (d : ℕ) : 0 ≤ overlapTerm t u v d := by
  classical
  unfold overlapTerm
  split
  · exact pow_nonneg ht d
  · exact le_rfl

theorem overlapTerm_le (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (d : ℕ) : overlapTerm t u v d ≤ t ^ d := by
  classical
  unfold overlapTerm
  split
  · exact le_rfl
  · exact pow_nonneg ht d

/-- Includes precisely the shifts 1 through n. For words of length k,
the source overlap sum is this definition with n = k - 1. -/
def overlapWeight (t : ℝ) (u v : Fin k → α) (n : ℕ) : ℝ :=
  ∑ i ∈ Finset.range n, overlapTerm t u v (i + 1)

theorem overlapWeight_succ (t : ℝ) (u v : Fin k → α) (n : ℕ) :
    overlapWeight t u v (n + 1) =
      overlapWeight t u v n + overlapTerm t u v (n + 1) := by
  simp only [overlapWeight, Finset.sum_range_succ]

theorem overlapWeight_nonneg (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (n : ℕ) : 0 ≤ overlapWeight t u v n := by
  unfold overlapWeight
  apply Finset.sum_nonneg
  intro i _
  exact overlapTerm_nonneg t ht u v (i + 1)

theorem overlapWeight_le_mass (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (n : ℕ) : overlapWeight t u v n ≤ overlapMass t n := by
  induction n with
  | zero => simp [overlapWeight, overlapMass]
  | succ n ih =>
    rw [overlapWeight_succ]
    have hterm := overlapTerm_le t ht u v (n + 1)
    have hmass := overlapMass_step t n
    linarith

theorem overlapWeight_zero_of_missing (t : ℝ) (u v : Fin k → α) (n : ℕ)
    (hmiss : ∀ d, 0 < d → d ≤ n → ¬ WordOverlap u v d) :
    overlapWeight t u v n = 0 := by
  unfold overlapWeight
  apply Finset.sum_eq_zero
  intro i hi
  have hin := Finset.mem_range.mp hi
  exact overlapTerm_zero t u v (i + 1) (hmiss (i + 1) (by omega) (by omega))

theorem overlapWeight_of_all (t : ℝ) (u v : Fin k → α) (n : ℕ)
    (hall : ∀ d, 0 < d → d ≤ n → WordOverlap u v d) :
    overlapWeight t u v n = overlapMass t n := by
  induction n with
  | zero => simp [overlapWeight, overlapMass]
  | succ n ih =>
    have hprev : ∀ d, 0 < d → d ≤ n → WordOverlap u v d := by
      intro d hd hdn
      exact hall d hd (by omega)
    rw [overlapWeight_succ, ih hprev]
    rw [overlapTerm_of_overlap t u v (n + 1) (hall (n + 1) (by omega) (by omega))]
    linarith [overlapMass_step t n]

theorem constant_self_weight (t : ℝ) (u : Fin k → α) (n : ℕ)
    (hu : ConstantWord u) : overlapWeight t u u n = overlapMass t n := by
  apply overlapWeight_of_all
  intro d _ _ i hi
  exact hu ⟨i + d, hi⟩ ⟨i, by omega⟩

/-- If the first m shifts are absent, only the weighted tail contributes. -/
theorem overlapWeight_le_shifted_mass (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (m n : ℕ)
    (hmiss : ∀ d, 0 < d → d ≤ m → ¬ WordOverlap u v d) :
    overlapWeight t u v (m + n) ≤ t ^ m * overlapMass t n := by
  induction n with
  | zero =>
    simpa [overlapMass] using
      (le_of_eq (overlapWeight_zero_of_missing t u v m hmiss))
  | succ n ih =>
    have hmass : overlapMass t (n + 1) = overlapMass t n + t ^ (n + 1) := by
      linarith [overlapMass_step t n]
    have hshift : t ^ m * overlapMass t (n + 1) =
        t ^ m * overlapMass t n + t ^ (m + n + 1) := by
      rw [hmass, mul_add, ← pow_add]
    change overlapWeight t u v (m + n + 1) ≤ t ^ m * overlapMass t (n + 1)
    rw [overlapWeight_succ, hshift]
    exact add_le_add ih (overlapTerm_le t ht u v (m + n + 1))

theorem overlapWeight_missing_first_le (t : ℝ) (ht : 0 ≤ t)
    (u v : Fin k → α) (n : ℕ) (h : ¬ WordOverlap u v 1) :
    overlapWeight t u v (n + 1) ≤ overlapMass t (n + 1) - t := by
  have hm : ∀ d, 0 < d → d ≤ 1 → ¬ WordOverlap u v d := by
    intro d hd hd1
    have he : d = 1 := by omega
    simpa only [he] using h
  have hh := overlapWeight_le_shifted_mass t ht u v 1 n hm
  have hindex : 1 + n = n + 1 := by omega
  rw [hindex, pow_one] at hh
  have he : overlapMass t (n + 1) - t = t * overlapMass t n := by
    simp only [overlapMass]
    ring
  rw [he]
  exact hh

theorem overlapMass_add (t : ℝ) (a b : ℕ) :
    overlapMass t (a + b) = overlapMass t a + t ^ a * overlapMass t b := by
  induction a with
  | zero => simp [overlapMass]
  | succ a ih =>
    simp only [Nat.succ_add, overlapMass, ih, pow_succ]
    ring

private theorem power_le_one (t : ℝ) (ht : 0 ≤ t) (ht1 : t ≤ 1) (n : ℕ) :
    t ^ n ≤ 1 := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [pow_succ]
    calc
      t ^ n * t ≤ 1 * t := mul_le_mul_of_nonneg_right ih ht
      _ ≤ 1 := by simpa only [one_mul] using ht1

/-- For a constant loser, choose any mismatching position of the other
word. The two cross-overlap tails have total weight at most the whole
geometric sum. This proves the actual constant-run bound without
introducing run-length definitions. -/
theorem constant_cross_weight_le (t : ℝ) (ht : 0 ≤ t) (ht1 : t ≤ 1)
    (n : ℕ) (A B : Fin (n + 2) → α) (hB : ConstantWord B) (hdiff : A ≠ B) :
    overlapWeight t A B (n + 1) + overlapWeight t B A (n + 1) ≤
      overlapMass t (n + 1) := by
  classical
  have hex : ∃ i, A i ≠ B i := by
    by_contra! hn
    exact hdiff (funext hn)
  obtain ⟨i, hi⟩ := hex
  let a := i.val
  let b := n + 1 - i.val
  have hai : a < n + 2 := i.isLt
  have hab : a + b = n + 1 := by
    dsimp [a, b]
    have hi' := i.isLt
    omega
  have hba : b + a = n + 1 := by omega
  have hABmiss : ∀ d, 0 < d → d ≤ a → ¬ WordOverlap A B d := by
    intro d _ hd ho
    have he : a - d + d = a := Nat.sub_add_cancel hd
    have hidx : a - d + d < n + 2 := by omega
    have hov := ho (a - d) hidx
    have hleft : (⟨a - d + d, hidx⟩ : Fin (n + 2)) = i := by
      apply Fin.ext
      exact he
    rw [hleft] at hov
    exact hi (hov.trans (hB _ i))
  have hBAmiss : ∀ d, 0 < d → d ≤ b → ¬ WordOverlap B A d := by
    intro d _ hd ho
    have hidx : a + d < n + 2 := by omega
    have hov := ho a hidx
    exact hi (hov.symm.trans (hB _ i))
  have hAB := overlapWeight_le_shifted_mass t ht A B a b hABmiss
  have hBA := overlapWeight_le_shifted_mass t ht B A b a hBAmiss
  rw [hab] at hAB
  rw [hba] at hBA
  have hmul : t ^ b * overlapMass t a ≤ overlapMass t a := by
    simpa only [one_mul] using mul_le_mul_of_nonneg_right
      (power_le_one t ht ht1 b) (overlapMass_nonneg t ht a)
  have hmass := overlapMass_add t a b
  calc
    overlapWeight t A B (n + 1) + overlapWeight t B A (n + 1) ≤
      t ^ a * overlapMass t b + t ^ b * overlapMass t a := add_le_add hAB hBA
    _ ≤ overlapMass t (a + b) := by linarith
    _ = overlapMass t (n + 1) := by rw [hab]

/-- The normalized variance expression in the written proof. -/
def wordVariance (t : ℝ) {n : ℕ} (A B : Fin (n + 2) → α) : ℝ :=
  1 + overlapWeight t B B (n + 1) + overlapWeight t A A (n + 1) -
    overlapWeight t A B (n + 1) - overlapWeight t B A (n + 1)

/-- The exact finite-word nonconstant bound, conditional only on the
remaining variance alternative and the ordering of self-overlaps. -/
theorem nonconstant_word_advantage_lt (t : ℝ) (n : ℕ)
    (A B : Fin (n + 2) → α) (ht : 0 < t) (htwo : t ≤ 1 / 2)
    (hB : ¬ ConstantWord B)
    (horder : overlapWeight t A A (n + 1) ≤ overlapWeight t B B (n + 1))
    (hcase : (¬ WordOverlap A B 1 ∧ ¬ WordOverlap B A 1) ∨
      (1 - t) ^ 2 ≤ wordVariance t A B) :
    (overlapWeight t B B (n + 1) - overlapWeight t A A (n + 1)) /
      Real.sqrt (wordVariance t A B) < overlapMass t (n + 1) := by
  have hself : ¬ WordOverlap B B 1 := fun h => hB (constant_of_overlap_one B h)
  refine nonconstant_advantage_lt t n
    (overlapWeight t B B (n + 1)) (overlapWeight t A A (n + 1))
    (overlapWeight t A B (n + 1)) (overlapWeight t B A (n + 1))
    (wordVariance t A B) ht htwo (overlapWeight_nonneg t ht.le A A (n + 1))
    horder (overlapWeight_missing_first_le t ht.le B B n hself) rfl ?_
  rcases hcase with ⟨hAB, hBA⟩ | hv
  · exact Or.inl ⟨overlapWeight_missing_first_le t ht.le A B n hAB,
      overlapWeight_missing_first_le t ht.le B A n hBA⟩
  · exact Or.inr hv

/-- Exact upper bound for every pair with a constant loser, not merely
for freely chosen scalar overlap variables. -/
theorem constant_word_advantage_le (t : ℝ) (n : ℕ)
    (A B : Fin (n + 2) → α) (ht : 0 < t) (ht1 : t ≤ 1)
    (hB : ConstantWord B) (hdiff : A ≠ B) :
    (overlapWeight t B B (n + 1) - overlapWeight t A A (n + 1)) /
      Real.sqrt (wordVariance t A B) ≤ overlapMass t (n + 1) := by
  have hself := constant_self_weight t B (n + 1) hB
  have hM : 0 < overlapMass t (n + 1) :=
    ht.trans_le (overlapMass_first_le t ht.le n)
  rw [hself]
  exact (constant_loser_advantage hM
    (overlapWeight_nonneg t ht.le A A (n + 1))
    (overlapWeight_le_mass t ht.le A A (n + 1))
    (constant_cross_weight_le t ht.le ht1 n A B hB hdiff)
    (show wordVariance t A B = _ by
      unfold wordVariance
      rw [hself])).1

/-- The sponsor's extremal pair: a^(k-1)b against a^k. -/
def lastException (n : ℕ) (a b : α) : Fin (n + 2) → α :=
  fun i => if i.val = n + 1 then b else a

theorem lastException_self_no_overlap (n : ℕ) (a b : α) (hab : a ≠ b)
    (d : ℕ) (hd : 0 < d) (hdmax : d ≤ n + 1) :
    ¬ WordOverlap (lastException n a b) (lastException n a b) d := by
  intro h
  have he : n + 1 - d + d = n + 1 := Nat.sub_add_cancel hdmax
  have hidx : n + 1 - d + d < n + 2 := by omega
  have hn : n + 1 - d ≠ n + 1 := by omega
  have ho := h (n + 1 - d) hidx
  have hba : b = a := by simpa [lastException, he, hn] using ho
  exact hab hba.symm

theorem lastException_to_constant_no_overlap (n : ℕ) (a b : α) (hab : a ≠ b)
    (d : ℕ) (hdmax : d ≤ n + 1) :
    ¬ WordOverlap (lastException n a b) (fun _ => a) d := by
  intro h
  have he : n + 1 - d + d = n + 1 := Nat.sub_add_cancel hdmax
  have hidx : n + 1 - d + d < n + 2 := by omega
  have ho := h (n + 1 - d) hidx
  have hba : b = a := by simpa [lastException, he] using ho
  exact hab hba.symm

theorem constant_to_lastException_overlap (n : ℕ) (a b : α)
    (d : ℕ) (hd : 0 < d) :
    WordOverlap (fun _ => a) (lastException n a b) d := by
  intro i hi
  have hn : i ≠ n + 1 := by omega
  simp [lastException, hn]

/-- The literal proposed pair attains the upper bound for every length. -/
theorem lastException_attains (t : ℝ) (n : ℕ) (a b : α) (hab : a ≠ b) :
    (overlapWeight t (fun _ : Fin (n + 2) => a) (fun _ => a) (n + 1) -
      overlapWeight t (lastException n a b) (lastException n a b) (n + 1)) /
      Real.sqrt (wordVariance t (lastException n a b) (fun _ => a)) =
        overlapMass t (n + 1) := by
  let A := lastException n a b
  let B : Fin (n + 2) → α := fun _ => a
  have hBB : overlapWeight t B B (n + 1) = overlapMass t (n + 1) :=
    constant_self_weight t B (n + 1) (fun _ _ => rfl)
  have hAA : overlapWeight t A A (n + 1) = 0 :=
    overlapWeight_zero_of_missing t A A (n + 1)
      (fun d hd hm => lastException_self_no_overlap n a b hab d hd hm)
  have hAB : overlapWeight t A B (n + 1) = 0 :=
    overlapWeight_zero_of_missing t A B (n + 1)
      (fun d _ hm => lastException_to_constant_no_overlap n a b hab d hm)
  have hBA : overlapWeight t B A (n + 1) = overlapMass t (n + 1) :=
    overlapWeight_of_all t B A (n + 1)
      (fun d hd _ => constant_to_lastException_overlap n a b d hd)
  have hv : wordVariance t A B = 1 := by
    unfold wordVariance
    rw [hBB, hAA, hAB, hBA]
    ring
  change (overlapWeight t B B (n + 1) - overlapWeight t A A (n + 1)) /
    Real.sqrt (wordVariance t A B) = overlapMass t (n + 1)
  rw [hBB, hAA, hv, sub_zero, Real.sqrt_one, div_one]

end

end EkhadZeilberger
```

