# 22. 矩形剖分渐近性猜想

- **英文原名**: Rectangle partition asymptotics
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/rectangle-partition-asymptotics/`
- **Matched Lean Files**: `lean/Conjectures/RectangleAsymptotic.lean`

---

## 文字说明与证明

### `README.md`

# Rectangle partition asymptotics when both sides grow

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

Gajdzica–Zakarczemny, Remark 5.9: uniform asymptotic for `log p(h,w)` as `h → ∞`, `w ≥ h`.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/rectangle-partition-asymptotics/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

Complete formalization. Lean proves the uniform asymptotic for every `w ≥ h` as `h → ∞`, counting integer-sided blocks at arbitrary real positions and identifying rotations and arrangements of the same multiset. The real-to-grid bridge, cumulative partition estimate, packing reservations, and exact leading constant are proved internally. See [the complete checked scope](LEAN.md), [the source and verification receipt](lean-verification-receipt.json), and [the status report](../../docs/lean-status.md).

### `PROOF.md`

# Rectangle partitions when both sides grow

Let $p(h,w)$ be the number of multisets of integer-sided rectangular blocks that tile an $h\times w$ rectangle with sides parallel to the axes. A block may be rotated, and different arrangements of the same multiset count once. All logarithms are natural.

**Theorem.** For integers $h\le w$, put $N=hw$ and $U=\min(h,N^{1/4})$. As $h\to\infty$, uniformly for all $w\ge h$,

```math
\log p(h,w)=(\pi\sqrt{2/3}+o(1))\sqrt{N\log U}.
```

This proves both growing-side assertions of Gajdzica and Zakarczemny’s Remark 5.9. Indeed $\frac12\log h\le\log U\le\frac14\log N$, giving their lower and upper constants $\pi/\sqrt3$ and $\pi/\sqrt6$, respectively. If $\log w\sim\log h$, then $\log U\sim\frac12\log h$ and the lower bound is sharp. The theorem also identifies the leading logarithmic term at every intermediate aspect ratio. The two expressions for $U$ agree at $w=h^3$. [Original conjecture, Remark 5.9](https://arxiv.org/pdf/2608.08762#page=16)

## Upper bound

Every feasible multiset has total area $N$ and its blocks have smaller side at most $h$. First, dropping the restriction on the smaller side gives the multiset count $R(N)$ of Lemma 5.1 of the original paper. That lemma gives

```math
\log p(h,w)\le \log R(N)\le(\pi/\sqrt6+o(1))\sqrt{N\log N}.
```

Second, overcount the block types by ordered pairs $(a,b)$ with $1\le a\le h$ and $b\ge1$. For $t>0$ the logarithm of their multiset generating function evaluated at $e^{-t}$ is at most

```math
\sum_{a=1}^{h}\sum_{k\ge1}\frac1{k(e^{tak}-1)}
\le \frac{\pi^2 H_h}{6t}, \qquad H_h=\sum_{a=1}^h\frac1a.
```

Thus $\log p(h,w)\le tN+\pi^2H_h/(6t)$. Minimizing gives $\pi\sqrt{2NH_h/3}$, the explicit upper bound in the authors’ fixed-height paper. Taking the smaller of the two bounds and using $H_h=\log h+O(1)$ proves the required upper bound uniformly. [Lemma 5.1](https://arxiv.org/pdf/2608.08762) · [Theorem 1.1](https://arxiv.org/pdf/2608.22955)

## A packing lower bound

Write $P(T)$ for the ordinary integer partition function and set $\mu(T)=\lceil2\sqrt{T}\log T\rceil$. For all sufficiently large $T$ at least $P(T)/2$ partitions of $T$ have largest part at most $\mu(T)$ (Gajdzica–Zakarczemny, Lemma 5.4). From these partitions delete all parts below $a$. Each resulting partition $\lambda$ has total at most $T$, with every part $b$ satisfying $a\le b\le\mu(T)$. It has at most $(T+1)^{a-1}$ preimages, by recording the deleted multiplicities. Consequently there are at least $P(T)/(2(T+1)^{a-1})$ choices. The threshold on $T$ is absolute. [Lemma 5.4](https://arxiv.org/pdf/2608.08762)

For each integer $a$ in a range $I$ starting at $a\ge2$, reserve $Q_a$ strips of height $a$ and integer width $B_a$, disjoint across all reservations. Let $\delta\in(0,1)$ and set $`T_a=\lfloor(1-\delta)Q_aB_a\rfloor`$. Suppose $`\mu(T_a)\le\delta B_a`$. Pick a partition $\lambda_a$ as above and turn each part $b$ into a block $a\times b$. Pack the blocks successively into the reserved strips, starting a new strip whenever the next block does not fit. Every abandoned strip contains width greater than $`B_a-\mu(T_a)`$, whereas the total width is at most $`T_a\le Q_a(B_a-\mu(T_a))`$. Thus the blocks fit, as in the authors’ Lemma 5.5. Use integer coordinates throughout and fill all unused cells of the board with unit squares.

This map into tile multisets is injective. Remove the unit squares and sort the remaining blocks by their smaller side. Since $b\ge a\ge2$, the class with smaller side $a$ recovers exactly $\lambda_a$, including square blocks. Taking a logarithm gives

```math
\log p(h,w)\ge\sum_{a\in I}\log P(T_a)
-\sum_{a\in I}\big((a-1)\log(T_a+1)+\log 2\big). \tag{1}
```

## Two strip reservations

Put $\ell=\log h$, $a_0=\lceil\ell^2\rceil$, $\delta=\ell^{-1/2}$, and $s=w/h$. Only sufficiently large $h$ is needed below. Define the upper endpoint $M$, the range $`I=[a_0,M]\cap\mathbb Z`$, and $L=\sum_{a\in I}1/a$ as follows.

**If $1\le s\le\ell^8$**, take $M=\lfloor\sqrt h/\ell^2\rfloor$. Then $\log U=\frac12\ell+O(\log\ell)$ and $L=\log U+O(\log\ell)$. Set

```math
Q_a=\left\lfloor\frac{h}{La^2}\right\rfloor,\qquad B_a=w .
```

The strips can be stacked because $`\sum_a aQ_a\le h`$. The argument of the floor is uniformly $\gg\ell^3$ even at $a=M$. Consequently

```math
T_a=(1+o(1))\,\frac{N}{La^2} \tag{2}
```

uniformly. Since $T_a\le N/(La^2)$ and $\log N=O(\ell)$ here,

```math
\frac{\mu(T_a)}{w}\ll\frac{1}{w}+\frac{\sqrt{h/w}\,\log N}{a\sqrt L}
=O(\ell^{-3/2})=o(\delta).
```

**If $s>\ell^8$**, take $M=\lfloor U/\ell^2\rfloor$. Again $L=\log U+O(\log\ell)$, by the harmonic-sum estimate. Reserve side-by-side columns of integer widths $B_a$ across the board, placing $Q_a$ strips inside each column, with

```math
Q_a=\left\lfloor\frac{h}{a}\right\rfloor,\qquad
B_a=\left\lfloor\frac{w}{La}\right\rfloor .
```

Indeed $aQ_a\le h$ and $`\sum_a B_a\le w`$. Both arguments of the floors grow uniformly: $h/a\ge\ell^2$ and $w/(La)\ge s\ell^2/L$. Hence (2) also holds here. In particular,

```math
\frac{\mu(T_a)}{B_a}
\ll \frac{1}{B_a}+\sqrt{\frac{L}{s}}\,\log N .
```

The first term is $O(\ell^{-9})$. For the second, $(2\ell+\log s)/\sqrt s$ decreases for $s\ge\ell^8$ once $h$ is large. Its value at $\ell^8$ is $O(\ell^{-3})$. Since $L=O(\ell)$ and $\log N=2\ell+\log s$, the second term is $O(\ell^{-5/2})=o(\delta)$. This bound also covers widths growing faster than any power of $h$.

## Summation

In both constructions, $L\sim\log U$, with $\log U\ge\ell/2$. Also $`M\le\min(h,N^{1/4})/\ell^2`$ in both cases. In particular $`M^2\le\sqrt N/\ell^4`$. For sufficiently large $h$, (2) gives $`T_a\ge N/(2LM^2)\ge\sqrt N\,\ell^4/(2L)`$ for every $a$. This lower bound tends to infinity uniformly. Moreover $`T_a/a^2\ge N/(2LM^4)\ge\ell^8/(2L)`$, so $a\le\mu(T_a)$ throughout the construction. The Hardy–Ramanujan formula $\log P(T)\sim\pi\sqrt{2T/3}$ and (2) give

```math
\sum_{a\in I}\log P(T_a)
=(\pi\sqrt{2/3}+o(1))\sqrt{N/L}\sum_{a\in I}\frac1a
=(\pi\sqrt{2/3}+o(1))\sqrt{N\log U}.
```

The subtracted quantity in (1) is $`O(M^2\log(N+1))=O(\sqrt N/\ell^3)`$. For $N\le h^4$ use $`M^2\le\sqrt N/\ell^4`$ and $\log N\le4\ell$. For $N>h^4$ use $`M^2\le h^2/\ell^4`$ and the decrease of $\log x/\sqrt x$ on $x\ge h^4$. Thus the loss is negligible uniformly, completing the proof.

## Scope and prior work

The square theorem, the unrestricted multiset upper bound, the partition truncation estimate, and the shelf-packing observation are due to Gajdzica and Zakarczemny. Their later paper also uses separate columns for different smaller sides to prove the fixed-height formula. The contribution here is the uniform choice of the active smaller-side range and the two reservations. They attain the better of the two known upper bounds for every sequence of rectangles whose shorter side tends to infinity. The result is an asymptotic for the logarithm. [Square case and conjecture](https://arxiv.org/abs/2608.08762) · [Fixed-height theorem](https://arxiv.org/abs/2608.22955)

A November 18, 2026 search by author, statement, aspect ratio, and citing paper found no prior proof of the growing-side conjecture. The fixed-height theorem, Shaikh’s bounded-bar theorem and a subsequent two-row result concern other regimes. The proof above is unrefereed and historical priority remains unconfirmed. [Restricted bars](https://arxiv.org/abs/2609.13305) · [Two-row result](https://doi.org/10.66977/xsci.2611.002b)

The [finite verifier](verify.py) enumerates small instances of the two strip constructions, checks disjointness cell by cell, and recovers each input family from its unordered tile multiset. The limiting estimates follow from the proof above.

### `ANALYTIC_LEAN_PLAN.md`

# Rectangle analytic formalization plan

This historical plan is now implemented. The full theorem, including the
real-position interpretation and uniform quantifiers, passed its source, axiom,
and independent kernel checks. See [the complete checked scope](LEAN.md).
The discussion below records the construction and its intermediate estimates.

## Cumulative partitions

Let C = sum_{m>=1} 1/m^2 = pi^2/6 and
L_B(t) = sum_{a=1}^B -log(1-exp(-at)).

The checked source `RectangleEuler` gives L_B(t) <= C/t. For each fixed K,
`RectangleEulerLimit` proves

t L_B(t) >= (1-exp(-Bt)) sum_{m=1}^K 1/m^2 - t sum_{m=1}^K 1/m.

Consequently t L_B(t) -> C whenever t -> 0+, Bt -> infinity. The latter
limit does not require an explicit Hardy-Ramanujan estimate or a moving K.
`RectangleBasel` identifies C with pi^2/6 using the pinned Mathlib theorem.

For cumulative partitions with total size <=T and largest part <=B, use
finite multiplicity vectors f : Fin B -> Fin(T+1). Their weighted sum is

Zcap(B,T,t) = exp(L_B(t) - L_B((T+1)t)).

All partitions of size <=T occur in this finite space. For u in (0,t) and
0<L<T, split it into small, middle, and large total sizes:

Zcap(t) <= P_B(T) exp(-tL) + exp(uL) Zcap(t+u) + exp(-uT) Zcap(t-u).

Fix delta in (0,1/4), set t=sqrt(C/((1-delta)T)), u=delta*t/2,
L=(1-2delta)T. If B/sqrt(T)->infinity, both tail terms divided by Zcap(t)
tend to zero exponentially. This gives

liminf log(P_B(T))/sqrt(T) >= sqrt(C)*(2-3delta)/sqrt(1-delta).

Let delta decrease to zero. The direct weighted upper bound gives the other
inequality. Thus log(P_B(T))/sqrt(T)->2sqrt(C). Deleting parts below a costs
at most (a-1)log(T+1), by the checked multiplicity bound.

## Rectangle upper estimates

Use logFactor(u)=-log(1-exp(-u)). Elementary bounds give

logFactor(u) <= 1/u for u>0,
L_B(u) <= 4exp(-u) for u>=1.

For 0<t<=1, split the ordered-height sum at floor(1/t)+1. The harmonic bound
and the exponential tail imply

sum_{a=1}^h L_B(at) <= [C*(log(1/t)+2)+4]/t.

The separate bounded-height estimate is C*H_h/t. Symmetry of the ordered
rectangle types and the diagonal estimate sum_a logFactor(a^2 t)<=C/t give

unorderedLogProduct(N,t) <= [C*log(1/t)+3C+4]/(2t).

Combine the checked finite-product bound log p(h,w)<=N t+logProduct with
these estimates. Optimize the height bound with t=sqrt(C H_h/N). Optimize
the unordered bound with t=sqrt(C log(N)/(4N)). They yield the required
upper constant in the regimes U=h and U=N^(1/4), respectively.

## Simpler lower parameters

The logarithmic parameter choices in the written proof can be replaced by
fixed small powers, avoiding a moving error parameter. Fix epsilon in
(0,1/10), let N=hw, U=min(h,N^(1/4)), and set

a0=ceil(h^epsilon), M=floor(U^(1-2epsilon)),
I={a0,...,M}, L=sum_{a in I}1/a.

Then L >= (1-4epsilon-o(1))*log U, because log h <=2log U.
Use cutoff C_a=floor(epsilon B_a) and total budget T_a=Q_a(B_a-C_a).

If w<=h^(1+epsilon), stack full-width strips:

Q_a=floor(h/(L a^2)), B_a=w.

Here U<=h^(.5+epsilon/4), so h/(L M^2)->infinity and all relative floor
errors vanish. Also C_a/sqrt(T_a)->infinity uniformly, since a>=h^epsilon.

If w>h^(1+epsilon), put full-height columns side by side:

Q_a=floor(h/a), B_a=floor(w/(L a)).

Since M<=h^(1-2epsilon), Q_a and B_a have uniformly negligible floor
errors. Now C_a/sqrt(T_a) is bounded below by a positive constant times
sqrt(w/h)/sqrt(L), which tends to infinity uniformly in this regime.

In both regimes the checked geometry applies exactly. The partition estimate
is uniform over a in I by applying its general filter version to the index
(h,w,a). The sums of square roots satisfy

sum_a sqrt(T_a) >= (1-epsilon)*sqrt(1-epsilon)*sqrt(NL)

for all sufficiently large h. The deletion loss is at most
M^2 log(N+1), and M^2<=N^(.5-epsilon); divided by sqrt(N log U), it tends
to zero uniformly. Taking epsilon to zero proves the sharp lower constant.

The formal theorem should state the joint limit uniformly for w>=h as h
tends to infinity. One suitable filter is comap Prod.fst atTop intersected
with the principal filter of pairs satisfying h<=w. A general-filter theorem
for functions h,w with h->atTop and eventually h<=w is equivalent and often
more convenient for the intermediate estimates.

## Semantic gate

The checked finite model counts exact integer-cell tilings and ignores their
arrangements. Before claiming the broad real-position interpretation, prove
either integrality of coordinates for axis-parallel integer-side tilings, or
the grid-to-real lower embedding and the area/type upper bound for a real
tilings definition. The asymptotic squeeze needs only the latter two bounds.

### `LEAN.md`

# Complete growing-rectangle formalization

Lean proves the full logarithmic asymptotic, uniformly over every width at
least the height. The theorem uses the real-position tiling definition from
the note. It has no unproved partition estimate or geometric premise.

## Statement and counted objects

For natural numbers `h` and `w`, put

```math
N=hw,\qquad U=\min(h,N^{1/4}),\qquad S=\sqrt{N\log U}.
```

`RectangleAsymptotics.uniform_log_asymptotic` proves that, for every real
`ε > 0`, there is a natural `H ≥ 2` such that every `h ≥ H` and `w ≥ h`
satisfy

```math
\left|\frac{\log p(h,w)}{S}-\pi\sqrt{2/3}\right|<\varepsilon.
```

`rectangle_log_asymptotic` gives the same limit on the joint rectangle
filter. `rectangle_log_asymptotic_along` applies it to every sequence or
filtered family for which the shorter side tends to infinity and `h ≤ w`
eventually holds. These declarations are in
[`RectangleAsymptotic.lean`](../../lean/Conjectures/RectangleAsymptotic.lean).

The count `RectanglePartitions.realRectangleCount` uses finite tilings by
axis-parallel blocks with positive integer side lengths. Block positions
are arbitrary real numbers. Blocks lie inside the outer rectangle, their
interiors are disjoint, and their closed rectangles cover the board.
Canonical side-length pairs identify rotations. Each multiset of block
types counts once, regardless of its arrangement.

The real-to-grid bridge is proved. Horizontal and vertical slices force
the block positions to be integral. `realTiles_iff_gridTiles` identifies
the real and integer-cell tiling predicates, and `realRectangleCount_eq`
identifies their counts. `RealTiling.cover_closed` explicitly verifies
coverage of the board boundary when both dimensions are positive.

## Finite counting and upper bound

The grid model describes each placed block by its exact multiset of cells.
A tiling covers every board cell once. Shelf packing constructs actual
tilings from bounded partitions and fills unused cells with unit squares.
Deleting the unit squares and grouping the remaining blocks by smaller
side recovers each chosen partition. The resulting map to block multisets
is injective.

Finite multiplicity vectors give the exponential-product counting bounds.
The development proves the ordered/unordered product identity, controls
the diagonal terms, and optimizes the height and area estimates. Their
minimum gives the required uniform upper bound in both regimes of `U`.
These arguments do not import the paper's multiset asymptotic as a premise.

## Cumulative partitions and lower bound

Write `C = π²/6` and

```math
L_B(t)=\sum_{a=1}^{B}-\log(1-e^{-at}).
```

The Euler-product development proves `L_B(t) ≤ C/t` and
`t L_B(t) → C` when `t → 0+` and `Bt → ∞`. Mathlib's checked Basel-sum
theorem supplies the value of `C`.

`RectanglePartitionAsymptotics.tendsto_log_boundedParts_sqrt` proves the
sharp cumulative partition limit

```math
\frac{\log |\mathop{\mathrm{boundedParts}}(1,B,T)|}{\sqrt T}
\longrightarrow 2\sqrt C
```

when `T → ∞` and `B/√T → ∞`. Here `boundedParts` counts partitions with
total at most `T`. A finite weighted sum and two exponential tail bounds
prove this limit internally. `uniform_log_boundedParts_lower` converts
it into a bound uniform over sufficiently large `T` and `B/√T`.

The rectangle lower bound reserves full-width strips for smaller aspect
ratios and full-height columns for larger ones. Every floor, width budget,
height budget, and packing cutoff is checked. The active range has the
required harmonic mass, and deletion of small parts loses a negligible
amount after division by `S`. The lower bound is uniform over all `w ≥ h`,
including widths growing faster than every power of `h`.

The formal proof uses fixed small powers for the reservation parameters;
this avoids assuming the Hardy–Ramanujan formula. The final squeeze uses
the checked identity `2√C = π√(2/3)`.

## Verification

The frozen development contains 46 source modules. Every module passed
source elaboration and independent replay by the pinned stock
`leanchecker`. The final namespace audit checked 587 theorem declarations
and allowed only `propext`, `Classical.choice`, and `Quot.sound`.
The theorem count includes helper declarations.

Eleven inherited modules are byte-identical to accepted commit
`a7b1ca1a96abc67e1dbc6c547629409c25ad2964`, whose complete
[hosted Lean workflow](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44439617882)
passed. The remaining 35 modules passed their local source, axiom, and
kernel gates. The final audit used a 6 GB Lean allocation limit; a prior
3 GB import attempt stopped with `memory_exception` and was not counted
as a pass.

The source hashes and component receipts are recorded in
[`lean-verification-receipt.json`](lean-verification-receipt.json).
The accepted root imports, required endpoint audit, and replay list include
the full development. Repository-wide and hosted integration receipts are
reported separately in [the status report](../../docs/lean-status.md).

Rebuild and replay the accepted package from the repository root:

```bash
./scripts/verify_lean.sh
```

The [analytic plan](ANALYTIC_LEAN_PLAN.md) records the construction used
during development. Its proposed steps are now implemented.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/RectangleAsymptotic.lean` (3.2 KB)

```lean
import Conjectures.RectangleUniformUpper
import Conjectures.RectangleUniformLower
import Conjectures.RectangleUniformReservations
import Conjectures.RectangleLimitConstant
import Conjectures.RectangleContinuous

/-! The growing-rectangle logarithmic asymptotic, uniform over every width
at least the height. The count permits arbitrary real tile positions and
identifies rotations and arrangements of the same block multiset. -/

namespace RectangleAsymptotics

open Filter
open scoped Topology

theorem uniform_lower {ε : ℝ} (hε : 0 < ε) :
    ∀ᶠ h : ℕ in atTop,∀ w : ℕ,h ≤ w →
      (2*Real.sqrt RectangleEuler.basel-ε)*scale h w ≤
        Real.log (RectanglePartitions.rectangleCount h w : ℝ) :=
  uniform_lower_of_reservations uniform_reservation_estimates hε

theorem grid_log_asymptotic :
    Tendsto (fun p : ℕ × ℕ =>
      Real.log (RectanglePartitions.rectangleCount p.1 p.2 : ℝ)/scale p.1 p.2)
      RectangleUniform.regime (𝓝 (Real.pi*Real.sqrt (2/3 : ℝ))) := by
  rw [←RectangleEuler.twice_sqrt_basel]
  apply RectangleUniform.ratio_tendsto
    (fun p : ℕ × ℕ => Real.log (RectanglePartitions.rectangleCount p.1 p.2 : ℝ))
    (fun p => scale p.1 p.2) (2*Real.sqrt RectangleEuler.basel)
  · filter_upwards [RectangleUniform.fst_tendsto.eventually (eventually_ge_atTop 2),
      RectangleUniform.ordered_eventually] with p hp hw
    exact scale_pos hp hw
  · intro ε hε
    exact (RectangleUniform.eventually_regime_iff _).2 (uniform_lower hε)
  · intro ε hε
    exact (RectangleUniform.eventually_regime_iff _).2 (uniform_upper hε)

/-- The theorem for finite tilings with arbitrary real positions. -/
theorem rectangle_log_asymptotic :
    Tendsto (fun p : ℕ × ℕ =>
      Real.log (RectanglePartitions.realRectangleCount p.1 p.2 : ℝ)/scale p.1 p.2)
      RectangleUniform.regime (𝓝 (Real.pi*Real.sqrt (2/3 : ℝ))) := by
  simpa only [RectanglePartitions.realRectangleCount_eq] using grid_log_asymptotic

/-- One height threshold works for all larger heights and every width w >= h. -/
theorem uniform_log_asymptotic {ε : ℝ} (hε : 0 < ε) :
    ∃ H : ℕ,2 ≤ H ∧ ∀ h : ℕ,H ≤ h → ∀ w : ℕ,h ≤ w →
      |Real.log (RectanglePartitions.realRectangleCount h w : ℝ)/scale h w -
        Real.pi*Real.sqrt (2/3 : ℝ)| < ε := by
  have he := (Metric.tendsto_nhds.mp rectangle_log_asymptotic) ε hε
  simp only [Real.dist_eq] at he
  have hh := (RectangleUniform.eventually_regime_iff _).1 he
  obtain ⟨H,hH⟩ := eventually_atTop.mp hh
  refine ⟨max H 2,le_max_right _ _,?_⟩
  intro h hh w hw
  exact hH h ((le_max_left _ _).trans hh) w hw

/-- Every sequence or filtered family of growing shorter sides has the same limit. -/
theorem rectangle_log_asymptotic_along {ι : Type*} {l : Filter ι}
    (h w : ι → ℕ) (hh : Tendsto h l atTop) (hw : ∀ᶠ x in l,h x ≤ w x) :
    Tendsto (fun x => Real.log (RectanglePartitions.realRectangleCount (h x) (w x) : ℝ)/
      scale (h x) (w x)) l (𝓝 (Real.pi*Real.sqrt (2/3 : ℝ))) := by
  apply Metric.tendsto_nhds.mpr
  intro ε hε
  obtain ⟨H,_hH,hbound⟩ := uniform_log_asymptotic hε
  filter_upwards [hh.eventually (eventually_ge_atTop H),hw] with x hx horder
  simpa only [Real.dist_eq] using hbound (h x) hx (w x) horder

end RectangleAsymptotics
```

