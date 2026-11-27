# 7. Haralambis 三差猜想

- **英文原名**: Haralambis’s three-difference conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/haralambis-three-differences/`
- **Matched Lean Files**: `lean/Conjectures/HaralambisTheorem.lean`, `lean/Conjectures/HaralambisOrientation.lean`, `lean/Conjectures/HaralambisFaces.lean`, `lean/Conjectures/HaralambisDefects.lean`, `lean/Conjectures/HaralambisPeriods.lean`, `lean/Conjectures/HaralambisIntervals.lean`, `lean/Conjectures/HaralambisCounting.lean`, `lean/Conjectures/HaralambisDensity.lean`, `lean/Conjectures/LonelinessPacking.lean`, `lean/Conjectures/HaralambisPairSum.lean`, `lean/Conjectures/HaralambisExamples.lean`, `lean/Conjectures/LonelinessPackingLower.lean`, `lean/Conjectures/LonelinessSmallRunner.lean`

---

## 文字说明与证明

### `README.md`

# Haralambis’s three-difference conjecture

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

For every triple of positive integer differences, the extremal density equals the circle rotation bound. One pair sum is a period of an optimal set.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/haralambis-three-differences/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

Complete Lean formalization. `Haralambis.three_difference_theorem` proves the exact density and attainment by a periodic set whose period is a pair sum, for every positive integer triple. Common-divisor normalization and arbitrary competing sets are included. The explicit set `{n : n % 7 ∈ {0,1,4}}` attains density `3/7` for `{2,5,9}`. See [the checked proof](LEAN.md) and [the status report](../../docs/lean-status.md).

### `PROOF.md`

# Haralambis’s conjecture on three missing differences

Cinna Davis and GPT-6.2 Astra · November 2026 · Unrefereed proof

Let $`D=\{d_1,d_2,d_3\}`$ be three distinct positive integers. Write $\mu(D)$ for the supremum of the upper densities of sets of integers $A$ in which no two elements differ by a member of $D$. Write $`\|x\|`$ for distance to the nearest integer and set

```math
\kappa(D)=\max_{t\in\mathbb R/\mathbb Z}\min_i\|d_i t\|.
```

**Theorem.** For every such $D$, $\mu(D)=\kappa(D)$. An optimal periodic set exists with period equal to one of the three pair sums $`d_i+d_j`$.

This is the three-element conjecture attributed to Haralambis (1977). Liu and Robinson state it as Conjecture 3 and determine the density for several infinite families. The character lower bound $\mu\ge\kappa$ was already known. We prove the reverse inequality by comparing three short intervals in an arbitrary avoiding set. [Haralambis’s paper](https://doi.org/10.1016/0097-3165(77)90076-0) · [Liu and Robinson, Section 6](https://arxiv.org/pdf/1611.03940)

## A finite interval inequality

Assume first that $`\gcd(d_1,d_2,d_3)=1`$, and put $`L=d_1+d_2+d_3`$. Given any avoiding set in $[0,L)$, let $P_{ij}$ count its members in $`[0,d_i+d_j)`$. We prove

```math
\delta:=\min_{i\lt j}\frac{P_{ij}}{d_i+d_j}\ \le\ \kappa(D). \tag{1}
```

We use the lattice height $`h(x)=d_1x_1+d_2x_2+d_3x_3`$ and its kernel $K\subset\mathbb Z^3$. In the unit cubic lattice, take the union $B$ of closed cubes with lower corners of negative height. Its boundary is a stepped plane. Indeed, $B$ is closed and is downward closed in the coordinatewise order. Every line in direction $(1,1,1)$ starts inside $B$ and ends outside it. Translating a point of $B$ a positive distance in the strictly negative diagonal direction puts it in the interior. Thus each such line meets the boundary exactly once. The boundary height along these lines is continuous because moving the base point by a vector of sup norm at most $\eta$ moves its diagonal parameter by at most $\eta$, by coordinatewise comparison. Diagonal projection therefore identifies the boundary with a plane. Translations in $K$ act on that plane as a rank-two lattice, since diagonal projection restricts to a linear isomorphism on the real kernel of $h$. The quotient surface is a torus.

The boundary vertices are the lattice points of heights $0,\ldots,L-1$. At a vertex $x$, the cubes with lowest and highest possible lower-corner heights have lower corners $x-(1,1,1)$ and $x$, respectively. They lie on different sides exactly in that range. Similarly an edge in direction $e_i$ with lower endpoint of height $u$ belongs to the boundary exactly when $0\le u\lt L-d_i$. A square in directions $`e_i,e_j`$ with lower corner of height $u$ belongs to it exactly when $0\le u\lt d_k$, where $k$ is the remaining index. These facts follow by comparing the cubes incident on the edge or square. In the quotient, vertices of the same height coincide, and every integer height occurs by coprimality. We can therefore mark a vertex occupied precisely when its height belongs to the given avoiding set. Each edge has at most one occupied endpoint.

### Sign the edges with two empty endpoints

Call an edge a defect if both endpoints are empty. Every square has an even number of defects. Indeed, each occupied corner removes its two incident sides from the four possible defects, and occupied corners are never adjacent. Form the dual graph on the squares, with a dual edge across each defect. Its degrees are even, so its edges can be oriented along Euler circuits with equal indegree and outdegree at every square.

Orient the torus. Assign each oriented surface edge $e$ a number $f(e)$ as follows. A nondefect gets zero. A defect gets $+1$ or $-1$ according to the direction in which its oriented dual edge crosses it. Reversing $e$ negates $f(e)$. The sum of $f$ around the boundary of every square is zero, since it counts signed dual crossings at a balanced vertex.

On the stepped plane the sum of the lifted $f$ along a path depends only on its endpoints. Every closed edge path in this simply connected square tiling is a sum of oriented square boundaries as an integer chain. For $v\in K$, write $H(v)$ for the sum along a path from a fixed vertex to its translate by $v$. Path independence and translation invariance imply that this sum is the same for any starting vertex and that $H:K\to\mathbb Z$ is additive. For example, translating a path joining two starting vertices by $v$ gives the same edge sum, so those two contributions cancel on the closed path comparing the starting vertices.

**Parity fixes the periods.** On any edge from $u$ to $u'$, we have $`f(e)\equiv1+1_A(u)+1_A(u')\pmod2`$, with the indicators evaluated at the vertex heights. The indicator terms cancel on any closed quotient walk. A lift ending at displacement $v$ has length congruent to $`v_1+v_2+v_3`$ modulo two. Hence $`H(v)\equiv v_1+v_2+v_3\pmod2`$ on $K$. In particular there are three **odd** integers $w_i$ such that $H(v)=w\cdot v$ for all $v\in K$. To see the integral extension explicitly, choose $u\in\mathbb Z^3$ with $h(u)=1$. The integer homomorphism $`v\mapsto(H(v)-\sum_i v_i)/2`$ on $K$ extends to $\mathbb Z^3$ by evaluating it at $x-h(x)u$. Twice the coefficients of this extension, plus one in each coordinate, give $w$.

### Read the three interval counts on the same torus

Fix $i\lt j$, put $`p=d_i+d_j`$ and $`g=\gcd(d_i,d_j)`$. On $0,\ldots,p-1$ the permutation $u\mapsto u+d_i\pmod p$ follows a positive $e_i$ edge when $u\lt d_j$ and a negative $e_j$ edge otherwise. All these edges belong to the surface. Its $g$ cycles have length $p/g$. Each lifts to displacement $`(d_j/g)e_i-(d_i/g)e_j`$, since the cycle uses $d_j/g$ positive steps and $d_i/g$ negative steps. Thus the sum of the signed edge values over all the cycles is $`d_j w_i-d_i w_j`$.

The cycles contain exactly $p-2P_{ij}$ defect edges in total. Each occupied vertex accounts for its two incident cycle edges, and no edge is counted by two occupied vertices. Since $`|f|`$ is the defect indicator, we obtain simultaneously for all three pairs

```math
|d_jw_i-d_iw_j|\ \le\ d_i+d_j-2P_{ij}
\ \le\ (d_i+d_j)(1-2\delta). \tag{2}
```

Set $E=1-2\delta\ge0$. Inequality (2) says precisely that the three closed real intervals

```math
\left[\frac{w_i-E}{d_i},\frac{w_i+E}{d_i}\right]
```

intersect pairwise. Thus they have a common point $x$. Each $d_i x$ is within $E$ of the odd integer $w_i$, so its distance from every even integer is at least $1-E=2\delta$. The single rotation $t=x/2$ satisfies $`\|d_i t\|\ge\delta`$ for every $i$. This proves (1).

## From intervals to density and attainment

At each position in any avoiding set on the line, apply (1) to the next $L$ sites. At least one block starting there, of length $`d_i+d_j`$, has density at most $\kappa(D)$. Take that block and repeat at its right endpoint. In any interval of length $N$ the complete blocks contain at most $\kappa(D)$ times their total length in occupied sites, and the final unused piece has length less than $L$. This gives the uniform bound $`|A\cap I|\le\kappa(D)N+L`$, and hence the upper density bound. For a common divisor $g>1$, partition into classes modulo $g$ and apply the primitive result for $D/g$ in each class. Their sum gives the same asymptotic upper bound. Also $\kappa(D)=\kappa(D/g)$ since multiplication by $g$ maps the circle onto itself.

For completeness, the maximum defining $\kappa$ occurs at some $t=j/p$ with $`p=d_i+d_j`$ for a pair $i\lt j$. The maximized function is the lower envelope of three triangular waves. Its positive maximum, if strictly below $1/2$, must have active linear pieces of opposite slopes. Otherwise a small displacement in one direction increases every active wave. At such a crossing $d_i t$ and $d_j t$ have opposite signed distances of equal magnitude from integers, so $`(d_i+d_j)t`$ is integral. If the maximum is $1/2$, every wave equals $1/2$ there and the same integrality holds. The maximum is positive because sufficiently small positive $t$ makes every wave positive.

Reduce this maximizing fraction to $t=u/q$ and put $H=q\kappa(D)$. It is an integer. Take the centers $n$ with $un\bmod q$ in $`\{0,\ldots,H-1\}`$. These residues give density $H/q$, since $u$ is a unit modulo $q$. A difference between two centers has circular residue distance less than $H$ after multiplication by $u$, whereas each forbidden difference has distance at least $H$. This attains $\kappa(D)$, and $q$ divides the pair sum $p$. Thus $p$ is a period of the construction.

For example, for $`D=\{2,5,9\}`$ the finite maximum over the three pair sums is $3/7$, attained at $t=2/7$. The residues $0,1,4$ modulo $7$ attain this density. The upper bound applies to every avoiding set.

## An algebraic check on the period argument

One can also obtain the odd vector without using the topology of the stepped plane. Write $F_i(t)$ for the signed value on the positive $i$-edge at height $t$. The square equations are

```math
F_i(t)+F_j(t+d_i)=F_j(t)+F_i(t+d_j)
```

whenever the four heights are inside the window. Extend the occupancy indicator to be zero outside. We claim the edge values extend integrally to all integer heights, preserving both the square equations and the parity $`F_i(t)\equiv1+1_A(t)+1_A(t+d_i)\pmod 2`$. Outside the original window their magnitudes may grow.

To add the next height $T\ge L$, the only new unknowns are $`u_i=F_i(T-d_i)`$ on the three incoming edges. Each square with upper height $T$ prescribes the difference of two of the $u_i$. These three differences sum to zero around the cube with lower height $T-L$, because the three opposite squares are already closed. More explicitly, the alternating sum of all six square boundaries of a cube cancels every edge. Thus one can choose $u_1$ freely and solve for $`u_2,u_3`$ in integers. Choose $u_1$ of the prescribed parity. The other parities follow because the prescribed edge parities themselves sum to zero around every square. Continue upwards, then perform the reflected construction downwards with outgoing edges at each new lowest height.

Pull the extended values back to the whole cubic lattice by height. Their sum on any closed lattice walk vanishes, since steps in different coordinate directions may be interchanged across elementary squares and opposite steps cancel. Integrating therefore gives a potential. Translating by $K$ preserves all edge values, so potential differences under these translations are an integer homomorphism on $K$. Its parity is the coordinate sum by the prescribed edge parities. The same integral extension on $K$ as above yields odd $w_i$. All pair cycles used in (2) remain inside the original window, where the absolute values still count defects.

## Verification and priority

The [verifier](verify.py) constructs the dual orientations, checks every square sum and reconstructs an odd period vector and common rotation from the signed pair cycles. It uses only standard Python and can be run with `python3 results/haralambis-three-differences/verify.py`. The general proof uses no computational assumption. A literature search located the conjecture, earlier special cases and the known character bound. We found no earlier resolution for arbitrary triples. Priority remains provisional.

### `LEAN.md`

# Complete Lean proof of the three-difference theorem

The theorem `Haralambis.three_difference_theorem` in
[`HaralambisTheorem.lean`](../../lean/Conjectures/HaralambisTheorem.lean)
proves the full statement for every positive integer triple. No coprimality
or distinctness premise is needed. In particular, it covers all triples of
distinct positive differences in the note.

## Definitions and conclusion

For a list of positive integers `ds`, `Loneliness.Packing.Avoids ds A` means
that `A : Set ℤ` contains no pair whose positive difference belongs to `ds`.
`Loneliness.Packing.density ds` is the supremum of the upper densities of
all such sets. The density uses the integer windows `[-N,N+1)`; the proof
establishes counting bounds uniformly over all translated finite windows.

`Loneliness.value ds` is the supremum, over real times in `[0,1]`, of
`min (distance (d*t))` for `d ∈ ds`, where `distance x = |x-round x|`.
Periodicity identifies this with the supremum over all real times.

Writing `speeds d = [d 0,d 1,d 2]`, the theorem proves

```math
\mathop{\mathrm{density}}(\mathop{\mathrm{speeds}}d)
=\mathop{\mathrm{value}}(\mathop{\mathrm{speeds}}d).
```

It also supplies distinct indices `i,j` and an avoiding set `A` that is
periodic with period `d i+d j` and has upper density equal to this optimum.
The witnesses are actual integer sets, rather than abstract feasibility
certificates.

## Finite signed-edge construction

[`HaralambisOrientation.lean`](../../lean/Conjectures/HaralambisOrientation.lean)
proves the balanced-sign theorem for finite even-degree multigraphs. Parallel
edges and loops are allowed. A matching between edge identifiers and
half-degree endpoint slots gives equal signed incidence at every vertex.

[`HaralambisFaces.lean`](../../lean/Conjectures/HaralambisFaces.lean)
defines the finite surface edges and faces, with their incidence maps and
exact fibers. [`HaralambisDefects.lean`](../../lean/Conjectures/HaralambisDefects.lean)
uses the occupancy function of an arbitrary avoiding set. The defect degrees
are even. Balanced signs then give edge values with the exact absolute defect
and all three square identities. No orientation or extension hypothesis is
assumed by `finite_signed_edges`.

[`HaralambisPeriods.lean`](../../lean/Conjectures/HaralambisPeriods.lean)
uses finite prefix sums and their weighted identities. Bézout gives an odd
integer vector whose pair determinants satisfy the required bounds. The
headline `odd_period_certificate` requires only the signed-edge conditions
already constructed by the preceding module. No infinite path integration
or extension across cubes is needed.

## Circle bound and density bound

[`HaralambisIntervals.lean`](../../lean/Conjectures/HaralambisIntervals.lean)
turns an odd vector and its pair determinant inequalities into intersecting
real intervals. The common point has the required clearance from the integers.
[`HaralambisCounting.lean`](../../lean/Conjectures/HaralambisCounting.lean)
connects the actual occupancy sums to interval counts and the three pair ratios.

[`HaralambisDensity.lean`](../../lean/Conjectures/HaralambisDensity.lean)
iterates the local count bound into a uniform bound for every finite interval.
It then passes to the upper density. Exact residue-class counts handle a
common divisor of the differences, while the previously proved scale
invariance handles the real circle value. The final theorem discharges the
primitive local premise using the signed-edge and odd-period construction.

[`LonelinessPacking.lean`](../../lean/Conjectures/LonelinessPacking.lean)
proves the reverse inequality for every nonempty finite list of differences.
At a rational time `p/P`, an integer residue window constructs an avoiding
set with exactly the circle clearance as its density. The proof keeps the
original denominator `P` even when `p` and `P` have a common divisor.
Continuity and rational approximation give `value_le_density`.

## Pair-sum attainment

[`HaralambisPairSum.lean`](../../lean/Conjectures/HaralambisPairSum.lean)
starts at a real maximizer. The clearance constraints determine finitely many
closed intervals. If their intersection had positive length, its midpoint
would improve every clearance, contradicting maximality. Active endpoints
therefore give a maximizing time of the form

```math
t=\frac{m}{d_i+d_j},\qquad i\ne j.
```

The value `1/2` case is included. The rational packing construction then gives
an actual optimum of period `d_i+d_j`.

## Checked example and small-runner corollaries

[`HaralambisExamples.lean`](../../lean/Conjectures/HaralambisExamples.lean)
proves both the value and density `3/7` for `[2,5,9]`. It checks the literal
center set

```math
A=\{n\in\mathbb Z:n\bmod7\in\{0,1,4\}\}.
```

The theorem `example_two_five_nine_centers` proves avoidance, period seven,
and the exact density of that set.

[`LonelinessPackingLower.lean`](../../lean/Conjectures/LonelinessPackingLower.lean)
proves the general lower bound `1/(ds.length+1)` for the packing density.
The finite greedy argument removes at most `ds.length+1` candidates per
selected center, then repeats a finite block with a sufficient gap.
[`LonelinessSmallRunner.lean`](../../lean/Conjectures/LonelinessSmallRunner.lean)
pads lists of length at most three by repeated entries, applies Haralambis,
and transfers this lower bound to the actual loneliness value.

## Validation

All modules were source-compiled with Lean 4.35.0 and the pinned Mathlib
revision. Each passed a separate `leanchecker` replay. The combined
Haralambis/packing audit checked 233 theorem declarations and permitted only
`propext`, `Classical.choice`, and `Quot.sound`. The small-runner headline
declarations passed the same transitive-axiom check.

The modules are imported by the accepted root package, required by
`ProofAudit.lean`, and listed in `scripts/verify_lean.sh`. The local source,
axiom, and kernel receipts are distinct from a hosted full-package build;
current checkpoint validation is recorded in
[the status report](../../docs/lean-status.md).

---

## 对应的 Lean 4 代码

### `lean/Conjectures/HaralambisTheorem.lean` (2.2 KB)

```lean
import Conjectures.HaralambisDefects
import Conjectures.HaralambisPeriods
import Conjectures.HaralambisDensity
import Conjectures.HaralambisPairSum

/-! The complete three-difference theorem: arbitrary avoiding sets have upper
density at most the actual circle maximum, and a pair-sum-periodic set attains
it. The primitive local input and common-divisor reduction are both discharged. -/

namespace Haralambis

theorem minRatio_le_value (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (hprim : commonDivisor d = 1) (A : Set ℤ)
    (hA : Loneliness.Packing.Avoids (speeds d) A) :
    minRatio d A ≤ Loneliness.value (speeds d) := by
  obtain ⟨F, hF, h01, h12, h20⟩ := finite_signed_edges d (occupancy A)
    (occupancy_zero_or_one A) (fun i t _ => occupancy_avoids hA i t)
  apply minRatio_le_value_of_periods d A hd
  simpa only [prefixSum] using
    odd_period_certificate d hd hprim (occupancy A) F hF h01 h12 h20

theorem upperDensity_le_circle (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (A : Set ℤ) (hA : Loneliness.Packing.Avoids (speeds d) A) :
    NonmixedGap.upperDensity A ≤ Loneliness.value (speeds d) :=
  upperDensity_of_primitive_local minRatio_le_value d hd A hA

theorem density_eq_value (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    Loneliness.Packing.density (speeds d) = Loneliness.value (speeds d) := by
  apply le_antisymm
  · exact Loneliness.Packing.density_le (upperDensity_le_circle d hd)
  · exact Loneliness.Packing.value_le_density (speeds d) (by simp [speeds])

/-- Haralambis's equality and pair-sum periodic attainment. The proof works
even if some positive differences repeat; distinct triples are included. -/
theorem three_difference_theorem (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    Loneliness.Packing.density (speeds d) = Loneliness.value (speeds d) ∧
      ∃ i j : Fin 3, i ≠ j ∧ 0 < d i+d j ∧ ∃ A : Set ℤ,
        NonmixedGap.IsPeriodic A (d i+d j : ℕ) ∧
        Loneliness.Packing.Avoids (speeds d) A ∧
        NonmixedGap.upperDensity A = Loneliness.Packing.density (speeds d) := by
  refine ⟨density_eq_value d hd, ?_⟩
  obtain ⟨i,j,hij,A,hP,hA,hv⟩ := pair_sum_packing d hd
  refine ⟨i,j,hij,by have hi := hd i; omega,A,hP,hA,?_⟩
  rw [density_eq_value d hd]
  exact hv

end Haralambis
```

### `lean/Conjectures/HaralambisOrientation.lean` (6.5 KB)

```lean
import Mathlib.Combinatorics.Hall.Finite
import Mathlib.Data.Fintype.EquivFin
import Mathlib.Data.Fintype.BigOperators
import Mathlib.Algebra.BigOperators.Group.Finset.Piecewise
import Mathlib.Algebra.BigOperators.Ring.Finset
import Lean.Elab.Tactic.Omega
import Mathlib.Tactic.Ring

namespace Haralambis

open Finset

/-- Edges have independent identities, so parallel edges and loops are
retained. The two endpoint incidences both contribute to the degree. -/
def edgeDegree {E V : Type*} [Fintype E] [DecidableEq V] (lo hi : E → V) (v : V) : ℕ := by
  exact (univ.filter (fun e => lo e=v)).card+(univ.filter (fun e => hi e=v)).card

theorem degree_sum_on {E V : Type*} [Fintype E] [DecidableEq V]
    (lo hi : E → V) (S : Finset V) :
    ∑ v ∈ S, edgeDegree lo hi v =
      (univ.filter (fun e => lo e ∈ S)).card+(univ.filter (fun e => hi e ∈ S)).card := by
  simp only [edgeDegree,sum_add_distrib]
  exact congrArg₂ (·+·) (sum_card_fiberwise_eq_card_filter univ S lo)
    (sum_card_fiberwise_eq_card_filter univ S hi)

def slotNeighbors {E V : Type*} [Fintype E] [DecidableEq V]
    (lo hi : E → V) (q : V → ℕ) (s : Σ v, Fin (q v)) : Finset E := by
  exact univ.filter (fun e => lo e=s.1 ∨ hi e=s.1)

theorem half_degree_hall {E V : Type*} [Fintype E] [Fintype V]
    [DecidableEq E] [DecidableEq V]
    (lo hi : E → V) (q : V → ℕ) (hq : ∀ v, edgeDegree lo hi v=2*q v)
    (S : Finset (Σ v, Fin (q v))) :
    S.card ≤ (S.biUnion (slotNeighbors lo hi q)).card := by
  let VS : Finset V := S.image Sigma.fst
  let N : Finset E := S.biUnion (slotNeighbors lo hi q)
  have hs : S ⊆ VS.sigma (fun v => (univ : Finset (Fin (q v)))) := by
    intro s hs
    exact mem_sigma.mpr ⟨mem_image.mpr ⟨s,hs,rfl⟩,mem_univ _⟩
  have hslots : S.card ≤ ∑ v ∈ VS, q v := by
    have hh := card_le_card hs
    simpa only [card_sigma,card_univ,Fintype.card_fin] using hh
  have hLo : (univ.filter (fun e => lo e ∈ VS)).card ≤ N.card := by
    apply card_le_card
    intro e he
    obtain ⟨s,hs,hsv⟩ := mem_image.mp (mem_filter.mp he).2
    apply mem_biUnion.mpr
    refine ⟨s,hs,?_⟩
    apply mem_filter.mpr
    exact ⟨mem_univ _,Or.inl hsv.symm⟩
  have hHi : (univ.filter (fun e => hi e ∈ VS)).card ≤ N.card := by
    apply card_le_card
    intro e he
    obtain ⟨s,hs,hsv⟩ := mem_image.mp (mem_filter.mp he).2
    apply mem_biUnion.mpr
    refine ⟨s,hs,?_⟩
    apply mem_filter.mpr
    exact ⟨mem_univ _,Or.inr hsv.symm⟩
  have hsum : 2*(∑ v ∈ VS, q v) = ∑ v ∈ VS, edgeDegree lo hi v := by
    simp only [hq,mul_sum]
  rw [degree_sum_on] at hsum
  have hh : 2*S.card ≤ 2*N.card := by omega
  change S.card ≤ N.card
  omega

theorem slots_card {E V : Type*} [Fintype E] [Fintype V]
    [DecidableEq V]
    (lo hi : E → V) (q : V → ℕ) (hq : ∀ v, edgeDegree lo hi v=2*q v) :
    Fintype.card (Σ v, Fin (q v)) = Fintype.card E := by
  have hh := degree_sum_on lo hi (univ : Finset V)
  simp only [hq,mem_univ,filter_true,card_univ,←mul_sum] at hh
  have hsum : ∑ v, q v = Fintype.card E := by omega
  simpa only [Fintype.card_sigma,Fintype.card_fin] using hsum

theorem signed_incidence_identity {V : Type*} [DecidableEq V] (a b c v : V)
    (hc : c=a ∨ c=b) :
    (if c=a then (1:ℤ) else -1)*((if a=v then 1 else 0)-(if b=v then 1 else 0)) =
      2*(if c=v then 1 else 0)-(if a=v then 1 else 0)-(if b=v then 1 else 0) := by
  rcases hc with hc | hc <;> subst c <;> split_ifs <;> simp_all

/-- Every finite multigraph of even degree has a balanced orientation. The
proof matches half-degree vertex slots to incident edge IDs using finite
Hall marriage, rather than assuming an Euler tour or an embedded surface. -/
theorem exists_balanced_signs_of_half_degree {E V : Type*} [Fintype E] [Fintype V]
    [DecidableEq E] [DecidableEq V]
    (lo hi : E → V) (q : V → ℕ) (hq : ∀ v, edgeDegree lo hi v=2*q v) :
    ∃ s : E → ℤ, (∀ e, s e=1 ∨ s e= -1) ∧
      ∀ v, ∑ e, s e*((if lo e=v then 1 else 0)-(if hi e=v then 1 else 0))=0 := by
  obtain ⟨f,hfinj,hfmem⟩ :=
    (all_card_le_biUnion_card_iff_existsInjective' (slotNeighbors lo hi q)).mp
      (half_degree_hall lo hi q hq)
  have hfbij := (Fintype.bijective_iff_injective_and_card f).mpr
    ⟨hfinj,slots_card lo hi q hq⟩
  let e : (Σ v, Fin (q v)) ≃ E := Equiv.ofBijective f hfbij
  let assigned : E → V := fun x => (e.symm x).1
  have hincident : ∀ x, assigned x=lo x ∨ assigned x=hi x := by
    intro x
    have hh := hfmem (e.symm x)
    have he : f (e.symm x)=x := e.apply_symm_apply x
    simp only [slotNeighbors,mem_filter,mem_univ,true_and,he] at hh
    exact hh.elim (fun h => Or.inl h.symm) (fun h => Or.inr h.symm)
  let s : E → ℤ := fun x => if assigned x=lo x then 1 else -1
  refine ⟨s,?_,?_⟩
  · intro x
    dsimp [s]
    split_ifs <;> simp
  · intro v
    have hassigned : (∑ x : E, if assigned x=v then (1:ℤ) else 0) = q v := by
      calc
        _ = ∑ t : (Σ w, Fin (q w)), if t.1=v then (1:ℤ) else 0 := by
          symm
          apply Fintype.sum_equiv e
          intro t
          simp only [assigned,e.symm_apply_apply]
        _ = _ := by
          rw [Fintype.sum_sigma]
          calc
            _ = ∑ w : V, if w=v then (q w:ℤ) else 0 := by
              apply sum_congr rfl
              intro w hw
              by_cases hwv : w=v <;> simp [hwv]
            _ = _ := by simp
    have hlo : (∑ x : E, if lo x=v then (1:ℤ) else 0) =
        ((univ.filter (fun x => lo x=v)).card:ℤ) := by simp
    have hhi : (∑ x : E, if hi x=v then (1:ℤ) else 0) =
        ((univ.filter (fun x => hi x=v)).card:ℤ) := by simp
    have hdegree : ((univ.filter (fun x => lo x=v)).card:ℤ)+
        ((univ.filter (fun x => hi x=v)).card:ℤ) = 2*(q v:ℤ) := by
      have hh := hq v
      unfold edgeDegree at hh
      exact_mod_cast hh
    calc
      _ = ∑ x : E, (2*(if assigned x=v then (1:ℤ) else 0)-
          (if lo x=v then 1 else 0)-(if hi x=v then 1 else 0)) := by
        apply sum_congr rfl
        intro x hx
        exact signed_incidence_identity (lo x) (hi x) (assigned x) v (hincident x)
      _ = 0 := by
        rw [sum_sub_distrib,sum_sub_distrib,←mul_sum,hassigned,hlo,hhi]
        omega

theorem exists_balanced_signs {E V : Type*} [Fintype E] [Fintype V]
    [DecidableEq E] [DecidableEq V]
    (lo hi : E → V) (hdeg : ∀ v, Even (edgeDegree lo hi v)) :
    ∃ s : E → ℤ, (∀ e, s e=1 ∨ s e= -1) ∧
      ∀ v, ∑ e, s e*((if lo e=v then 1 else 0)-(if hi e=v then 1 else 0))=0 := by
  choose q hq using hdeg
  apply exists_balanced_signs_of_half_degree lo hi q
  intro v
  have hh := hq v
  omega

end Haralambis
```

### `lean/Conjectures/HaralambisFaces.lean` (7.5 KB)

```lean
import Mathlib.Data.Fintype.BigOperators
import Mathlib.Tactic.FinCases
import Lean.Elab.Tactic.Omega

namespace Haralambis

def nextAxis (i : Fin 3) : Fin 3 := i+1
def prevAxis (i : Fin 3) : Fin 3 := i+2

@[simp] theorem next_zero : nextAxis 0=1 := rfl
@[simp] theorem next_one : nextAxis 1=2 := rfl
@[simp] theorem next_two : nextAxis 2=0 := rfl
@[simp] theorem prev_zero : prevAxis 0=2 := rfl
@[simp] theorem prev_one : prevAxis 1=0 := rfl
@[simp] theorem prev_two : prevAxis 2=1 := rfl
@[simp] theorem next_prev (i : Fin 3) : nextAxis (prevAxis i)=i := by fin_cases i <;> rfl
@[simp] theorem prev_next (i : Fin 3) : prevAxis (nextAxis i)=i := by fin_cases i <;> rfl
@[simp] theorem next_next (i : Fin 3) : nextAxis (nextAxis i)=prevAxis i := by fin_cases i <;> rfl
@[simp] theorem prev_prev (i : Fin 3) : prevAxis (prevAxis i)=nextAxis i := by fin_cases i <;> rfl
theorem next_ne_prev (i : Fin 3) : nextAxis i ≠ prevAxis i := by fin_cases i <;> decide
@[simp] theorem fin_three_mk_two (h : 2 < 3) : (⟨2,h⟩ : Fin 3) = 2 := rfl

def windowLength (d : Fin 3 → ℕ) : ℕ := d 0+d 1+d 2
def edgeLength (d : Fin 3 → ℕ) (i : Fin 3) : ℕ := d (nextAxis i)+d (prevAxis i)
abbrev SurfaceEdge (d : Fin 3 → ℕ) := Σ i : Fin 3, Fin (edgeLength d i)
abbrev SurfaceFace (d : Fin 3 → ℕ) := Σ k : Fin 3, Fin (d k)

instance (d : Fin 3 → ℕ) : Fintype (SurfaceEdge d) := inferInstanceAs (Fintype (Σ i, Fin (edgeLength d i)))
instance (d : Fin 3 → ℕ) : Fintype (SurfaceFace d) := inferInstanceAs (Fintype (Σ k, Fin (d k)))
instance (d : Fin 3 → ℕ) : DecidableEq (SurfaceEdge d) := inferInstanceAs (DecidableEq (Σ i, Fin (edgeLength d i)))
instance (d : Fin 3 → ℕ) : DecidableEq (SurfaceFace d) := inferInstanceAs (DecidableEq (Σ k, Fin (d k)))

theorem edge_window (d : Fin 3 → ℕ) (i : Fin 3) (t : ℕ) :
    t < edgeLength d i ↔ t+d i < windowLength d := by
  fin_cases i <;> simp only [Fin.mk_zero,Fin.mk_one,fin_three_mk_two,edgeLength,windowLength,next_zero,next_one,next_two,
    prev_zero,prev_one,prev_two] <;> omega

def positiveFace (d : Fin 3 → ℕ) (e : SurfaceEdge d) : SurfaceFace d :=
  if h : e.2.val < d (prevAxis e.1) then ⟨prevAxis e.1,⟨e.2.val,h⟩⟩
  else ⟨nextAxis e.1,⟨e.2.val-d (prevAxis e.1),by
    have hh := e.2.isLt
    dsimp [edgeLength] at hh
    omega⟩⟩

def negativeFace (d : Fin 3 → ℕ) (e : SurfaceEdge d) : SurfaceFace d :=
  if h : e.2.val < d (nextAxis e.1) then ⟨nextAxis e.1,⟨e.2.val,h⟩⟩
  else ⟨prevAxis e.1,⟨e.2.val-d (nextAxis e.1),by
    have hh := e.2.isLt
    dsimp [edgeLength] at hh
    omega⟩⟩

def facePositiveLower (d : Fin 3 → ℕ) (v : SurfaceFace d) : SurfaceEdge d :=
  ⟨nextAxis v.1,⟨v.2.val,by
    have hh := v.2.isLt
    simp only [edgeLength,next_next,prev_next]
    omega⟩⟩

def facePositiveUpper (d : Fin 3 → ℕ) (v : SurfaceFace d) : SurfaceEdge d :=
  ⟨prevAxis v.1,⟨v.2.val+d (nextAxis v.1),by
    have hh := v.2.isLt
    simp only [edgeLength,next_prev,prev_prev]
    omega⟩⟩

def faceNegativeUpper (d : Fin 3 → ℕ) (v : SurfaceFace d) : SurfaceEdge d :=
  ⟨nextAxis v.1,⟨v.2.val+d (prevAxis v.1),by
    have hh := v.2.isLt
    simp only [edgeLength,next_next,prev_next]
    omega⟩⟩

def faceNegativeLower (d : Fin 3 → ℕ) (v : SurfaceFace d) : SurfaceEdge d :=
  ⟨prevAxis v.1,⟨v.2.val,by
    have hh := v.2.isLt
    simp only [edgeLength,next_prev,prev_prev]
    omega⟩⟩

theorem face_positive_ne (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    facePositiveLower d v ≠ facePositiveUpper d v := by
  intro hh
  have hx := congrArg Sigma.fst hh
  exact next_ne_prev v.1 hx

theorem face_negative_ne (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    faceNegativeUpper d v ≠ faceNegativeLower d v := by
  intro hh
  have hx := congrArg Sigma.fst hh
  exact next_ne_prev v.1 hx

theorem sigma_fin_eq_iff {α : Type*} {n : α → ℕ} (x y : Σ i, Fin (n i)) :
    x=y ↔ x.1=y.1 ∧ x.2.val=y.2.val := by
  constructor
  · rintro rfl
    exact ⟨rfl,rfl⟩
  · rcases x with ⟨i,x⟩
    rcases y with ⟨j,y⟩
    rintro ⟨rfl,h⟩
    exact congrArg (fun z => Sigma.mk i z) (Fin.ext h)

@[simp] theorem positiveFace_facePositiveLower (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    positiveFace d (facePositiveLower d v)=v := by
  rcases v with ⟨k,⟨t,ht⟩⟩
  unfold facePositiveLower positiveFace
  simp only [prev_next]
  rw [dite_eq_left ht]
  apply (sigma_fin_eq_iff _ _).mpr
  simp

@[simp] theorem positiveFace_facePositiveUpper (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    positiveFace d (facePositiveUpper d v)=v := by
  rcases v with ⟨k,⟨t,ht⟩⟩
  unfold facePositiveUpper positiveFace
  simp only [prev_prev]
  rw [dite_eq_right (show ¬ t+d (nextAxis k) < d (nextAxis k) by omega)]
  apply (sigma_fin_eq_iff _ _).mpr
  simp

@[simp] theorem negativeFace_faceNegativeUpper (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    negativeFace d (faceNegativeUpper d v)=v := by
  rcases v with ⟨k,⟨t,ht⟩⟩
  unfold faceNegativeUpper negativeFace
  simp only [next_next]
  rw [dite_eq_right (show ¬ t+d (prevAxis k) < d (prevAxis k) by omega)]
  apply (sigma_fin_eq_iff _ _).mpr
  simp

@[simp] theorem negativeFace_faceNegativeLower (d : Fin 3 → ℕ) (v : SurfaceFace d) :
    negativeFace d (faceNegativeLower d v)=v := by
  rcases v with ⟨k,⟨t,ht⟩⟩
  unfold faceNegativeLower negativeFace
  simp only [next_prev]
  rw [dite_eq_left ht]
  apply (sigma_fin_eq_iff _ _).mpr
  simp

theorem positiveFace_fiber (d : Fin 3 → ℕ) (v : SurfaceFace d) (e : SurfaceEdge d) :
    positiveFace d e=v ↔ e=facePositiveLower d v ∨ e=facePositiveUpper d v := by
  constructor
  · intro he
    rw [←he]
    unfold positiveFace
    split_ifs with h
    · left
      apply (sigma_fin_eq_iff _ _).mpr
      simp [facePositiveLower]
    · right
      apply (sigma_fin_eq_iff _ _).mpr
      simp only [facePositiveUpper,prev_next,next_next]
      exact ⟨True.intro,by omega⟩
  · rintro (rfl | rfl) <;> simp

theorem negativeFace_fiber (d : Fin 3 → ℕ) (v : SurfaceFace d) (e : SurfaceEdge d) :
    negativeFace d e=v ↔ e=faceNegativeUpper d v ∨ e=faceNegativeLower d v := by
  constructor
  · intro he
    rw [←he]
    unfold negativeFace
    split_ifs with h
    · right
      apply (sigma_fin_eq_iff _ _).mpr
      simp [faceNegativeLower]
    · left
      apply (sigma_fin_eq_iff _ _).mpr
      simp only [faceNegativeUpper,next_prev,prev_prev]
      exact ⟨True.intro,by omega⟩
  · rintro (rfl | rfl) <;> simp

theorem sum_positive_fiber (d : Fin 3 → ℕ) (v : SurfaceFace d) (f : SurfaceEdge d → ℤ) :
    (∑ e, if positiveFace d e=v then f e else 0) =
      f (facePositiveLower d v)+f (facePositiveUpper d v) := by
  classical
  have hset : Finset.univ.filter (fun e => positiveFace d e=v) =
      {facePositiveLower d v,facePositiveUpper d v} := by
    ext e
    simp only [Finset.mem_filter,Finset.mem_univ,true_and,Finset.mem_insert,
      Finset.mem_singleton,positiveFace_fiber]
  rw [←Finset.sum_filter,hset,Finset.sum_pair (face_positive_ne d v)]

theorem sum_negative_fiber (d : Fin 3 → ℕ) (v : SurfaceFace d) (f : SurfaceEdge d → ℤ) :
    (∑ e, if negativeFace d e=v then f e else 0) =
      f (faceNegativeUpper d v)+f (faceNegativeLower d v) := by
  classical
  have hset : Finset.univ.filter (fun e => negativeFace d e=v) =
      {faceNegativeUpper d v,faceNegativeLower d v} := by
    ext e
    simp only [Finset.mem_filter,Finset.mem_univ,true_and,Finset.mem_insert,
      Finset.mem_singleton,negativeFace_fiber]
  rw [←Finset.sum_filter,hset,Finset.sum_pair (face_negative_ne d v)]

end Haralambis
```

### `lean/Conjectures/HaralambisDefects.lean` (7.9 KB)

```lean
import Conjectures.HaralambisOrientation
import Conjectures.HaralambisFaces
import Mathlib.Algebra.Ring.Int.Parity
import Mathlib.Tactic.NormNum

namespace Haralambis

def IsDefect (d : Fin 3 → ℕ) (occ : ℕ → ℤ) (e : SurfaceEdge d) : Prop :=
  occ e.2.val=0 ∧ occ (e.2.val+d e.1)=0

instance (d : Fin 3 → ℕ) (occ : ℕ → ℤ) (e : SurfaceEdge d) : Decidable (IsDefect d occ e) :=
  inferInstanceAs (Decidable (occ e.2.val=0 ∧ occ (e.2.val+d e.1)=0))

def defectWeight (d : Fin 3 → ℕ) (occ : ℕ → ℤ) (e : SurfaceEdge d) : ℤ :=
  if IsDefect d occ e then 1 else 0

theorem defect_weight_eq (d : Fin 3 → ℕ) (occ : ℕ → ℤ)
    (hbinary : ∀ t, occ t=0 ∨ occ t=1)
    (havoid : ∀ i t, t+d i < windowLength d → occ t+occ (t+d i) ≤ 1)
    (e : SurfaceEdge d) : defectWeight d occ e=1-occ e.2.val-occ (e.2.val+d e.1) := by
  have hA := havoid e.1 e.2.val ((edge_window d _ _).mp e.2.isLt)
  rcases hbinary e.2.val with h0 | h1 <;>
    rcases hbinary (e.2.val+d e.1) with h0' | h1' <;>
    simp_all [defectWeight,IsDefect]

theorem sum_subtype_support {E : Type*} [Fintype E] (P : E → Prop) [DecidablePred P]
    (f : E → ℤ) :
    (∑ e : {e : E // P e}, f e.val) = ∑ e : E, if P e then f e else 0 := by
  rw [←Finset.sum_filter]
  exact (Finset.sum_subtype (Finset.univ.filter P) (by simp) f).symm

theorem defect_incident_sum (d : Fin 3 → ℕ) (occ : ℕ → ℤ)
    (g : SurfaceEdge d → SurfaceFace d) (v : SurfaceFace d) :
    (∑ e : {e : SurfaceEdge d // IsDefect d occ e}, if g e.val=v then (1:ℤ) else 0) =
      ∑ e : SurfaceEdge d, if g e=v then defectWeight d occ e else 0 := by
  rw [sum_subtype_support (IsDefect d occ) (fun e : SurfaceEdge d => if g e=v then (1:ℤ) else 0)]
  apply Finset.sum_congr rfl
  intro e he
  by_cases hD : IsDefect d occ e <;> by_cases hgv : g e=v <;>
    simp [hD,hgv,defectWeight]

theorem defect_degree_formula (d : Fin 3 → ℕ) (occ : ℕ → ℤ) (v : SurfaceFace d) :
    (edgeDegree
      (fun e : {e : SurfaceEdge d // IsDefect d occ e} => positiveFace d e.val)
      (fun e : {e : SurfaceEdge d // IsDefect d occ e} => negativeFace d e.val) v : ℤ) =
      defectWeight d occ (facePositiveLower d v)+defectWeight d occ (facePositiveUpper d v)+
      defectWeight d occ (faceNegativeUpper d v)+defectWeight d occ (faceNegativeLower d v) := by
  simp only [edgeDegree,Nat.cast_add,Finset.natCast_card_filter]
  rw [defect_incident_sum,defect_incident_sum,sum_positive_fiber,sum_negative_fiber]
  ring

theorem defect_degree_even (d : Fin 3 → ℕ) (occ : ℕ → ℤ)
    (hbinary : ∀ t, occ t=0 ∨ occ t=1)
    (havoid : ∀ i t, t+d i < windowLength d → occ t+occ (t+d i) ≤ 1)
    (v : SurfaceFace d) :
    Even (edgeDegree
      (fun e : {e : SurfaceEdge d // IsDefect d occ e} => positiveFace d e.val)
      (fun e : {e : SurfaceEdge d // IsDefect d occ e} => negativeFace d e.val) v) := by
  apply (Int.even_coe_nat _).mp
  refine ⟨2-occ v.2.val-occ (v.2.val+d (nextAxis v.1))-
    occ (v.2.val+d (prevAxis v.1))-
    occ (v.2.val+d (nextAxis v.1)+d (prevAxis v.1)),?_⟩
  rw [defect_degree_formula]
  simp only [defect_weight_eq d occ hbinary havoid,
    facePositiveLower,facePositiveUpper,faceNegativeUpper,faceNegativeLower]
  simp only [Nat.add_assoc,Nat.add_comm,Nat.add_left_comm]
  ring

/-- The finite, explicitly indexed surface has a closed integer edge field
whose absolute value is exactly the indicator of two empty endpoints. -/
theorem exists_surface_signs (d : Fin 3 → ℕ) (occ : ℕ → ℤ)
    (hbinary : ∀ t, occ t=0 ∨ occ t=1)
    (havoid : ∀ i t, t+d i < windowLength d → occ t+occ (t+d i) ≤ 1) :
    ∃ f : SurfaceEdge d → ℤ,
      (∀ e, |f e|=1-occ e.2.val-occ (e.2.val+d e.1)) ∧
      ∀ v, f (facePositiveLower d v)+f (facePositiveUpper d v)=
        f (faceNegativeUpper d v)+f (faceNegativeLower d v) := by
  let lo := fun e : {e : SurfaceEdge d // IsDefect d occ e} => positiveFace d e.val
  let hi := fun e : {e : SurfaceEdge d // IsDefect d occ e} => negativeFace d e.val
  obtain ⟨s,hs,hbalance⟩ := exists_balanced_signs lo hi (defect_degree_even d occ hbinary havoid)
  let f : SurfaceEdge d → ℤ := fun e => if h : IsDefect d occ e then s ⟨e,h⟩ else 0
  refine ⟨f,?_,?_⟩
  · intro e
    have habs : |f e|=defectWeight d occ e := by
      by_cases hD : IsDefect d occ e
      · simp only [f,dite_eq_left hD,defectWeight,ite_true,hD]
        rcases hs ⟨e,hD⟩ with hh | hh <;> rw [hh] <;> norm_num
      · simp only [f,dite_eq_right hD,defectWeight,ite_false,hD,abs_zero]
    exact habs.trans (defect_weight_eq d occ hbinary havoid e)
  · intro v
    let c : SurfaceEdge d → ℤ := fun e =>
      (if positiveFace d e=v then 1 else 0)-(if negativeFace d e=v then 1 else 0)
    have hb : (∑ e : SurfaceEdge d, f e*c e)=0 := by
      have hh := sum_subtype_support (IsDefect d occ) (fun e => f e*c e)
      have he : (∑ e : SurfaceEdge d, if IsDefect d occ e then f e*c e else 0)=
          ∑ e : SurfaceEdge d, f e*c e := by
        apply Finset.sum_congr rfl
        intro e he
        by_cases hD : IsDefect d occ e <;> simp [hD,f]
      rw [he] at hh
      rw [←hh]
      simpa only [f,c,lo,hi,dite_eq_left,Subtype.property] using hbalance v
    have he : (∑ e : SurfaceEdge d, f e*c e) =
        (∑ e : SurfaceEdge d, if positiveFace d e=v then f e else 0)-
        (∑ e : SurfaceEdge d, if negativeFace d e=v then f e else 0) := by
      rw [←Finset.sum_sub_distrib]
      apply Finset.sum_congr rfl
      intro e he
      dsimp [c]
      split_ifs <;> ring
    rw [he,sum_positive_fiber,sum_negative_fiber] at hb
    omega

def extendSurfaceFunction (d : Fin 3 → ℕ) (f : SurfaceEdge d → ℤ)
    (i : Fin 3) (t : ℕ) : ℤ :=
  if h : t < edgeLength d i then f ⟨i,⟨t,h⟩⟩ else 0

theorem extendSurfaceFunction_apply (d : Fin 3 → ℕ) (f : SurfaceEdge d → ℤ) (e : SurfaceEdge d) :
    extendSurfaceFunction d f e.1 e.2.val=f e := by
  obtain ⟨i,⟨t,ht⟩⟩ := e
  simp only [extendSurfaceFunction,dite_eq_left ht]

theorem parity_of_defect_absolute {x c c' : ℤ} (h : |x|=1-c-c') :
    x%2=(1+c+c')%2 := by
  rcases le_total 0 x with hx | hx
  · rw [abs_of_nonneg hx] at h
    omega
  · rw [abs_of_nonpos hx] at h
    omega

/-- The finite certificate used by the density argument. No primitive-gcd,
topological, or orientation hypothesis is assumed. -/
theorem finite_signed_edges (d : Fin 3 → ℕ) (occ : ℕ → ℤ)
    (hbinary : ∀ t, occ t=0 ∨ occ t=1)
    (havoid : ∀ i t, t+d i < d 0+d 1+d 2 → occ t+occ (t+d i) ≤ 1) :
    ∃ F : Fin 3 → ℕ → ℤ,
      (∀ i t, t+d i < d 0+d 1+d 2 → |F i t|=1-occ t-occ (t+d i)) ∧
      (∀ t, t < d 2 → F 0 t+F 1 (t+d 0)=F 1 t+F 0 (t+d 1)) ∧
      (∀ t, t < d 0 → F 1 t+F 2 (t+d 1)=F 2 t+F 1 (t+d 2)) ∧
      (∀ t, t < d 1 → F 2 t+F 0 (t+d 2)=F 0 t+F 2 (t+d 0)) := by
  obtain ⟨f,habs,hclosed⟩ := exists_surface_signs d occ hbinary havoid
  let F := extendSurfaceFunction d f
  have hsquare : ∀ k t, t < d k →
      F (nextAxis k) t+F (prevAxis k) (t+d (nextAxis k))=
      F (prevAxis k) t+F (nextAxis k) (t+d (prevAxis k)) := by
    intro k t ht
    let v : SurfaceFace d := ⟨k,⟨t,ht⟩⟩
    have hh := hclosed v
    rw [←extendSurfaceFunction_apply d f (facePositiveLower d v),
      ←extendSurfaceFunction_apply d f (facePositiveUpper d v),
      ←extendSurfaceFunction_apply d f (faceNegativeUpper d v),
      ←extendSurfaceFunction_apply d f (faceNegativeLower d v)] at hh
    change F (nextAxis k) t+F (prevAxis k) (t+d (nextAxis k))=
      F (nextAxis k) (t+d (prevAxis k))+F (prevAxis k) t at hh
    omega
  refine ⟨F,?_,?_,?_,?_⟩
  · intro i t ht
    have he : t < edgeLength d i := (edge_window d i t).mpr ht
    simpa only [F,extendSurfaceFunction,dite_eq_left he] using habs ⟨i,⟨t,he⟩⟩
  · intro t ht
    simpa only [next_two,prev_two] using hsquare 2 t ht
  · intro t ht
    simpa only [next_zero,prev_zero] using hsquare 0 t ht
  · intro t ht
    simpa only [next_one,prev_one] using hsquare 1 t ht

end Haralambis
```

### `lean/Conjectures/HaralambisPeriods.lean` (12.5 KB)

```lean
import Mathlib.Data.Int.GCD
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Algebra.BigOperators.ModEq
import Mathlib.Data.Fin.VecNotation
import Mathlib.Tactic.FinCases
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring
import Mathlib.Tactic.NormNum

/-! A finite algebraic period argument for the three-difference problem.
Weighted sums of the closed square equations give the only compatibility
relation needed by the three pair cycles. No extension to an infinite lattice
or topological path-independence theorem is assumed. -/

namespace Haralambis

def prefixSum (f : ℕ → ℤ) (n : ℕ) : ℤ := ∑ t ∈ Finset.range n, f t

def weightedSum (f : ℕ → ℤ) (n : ℕ) : ℤ :=
  ∑ t ∈ Finset.range n, ((n : ℤ)-t)*f t

theorem prefixSum_add (f : ℕ → ℤ) (a b : ℕ) :
    prefixSum f (a+b) = prefixSum f a + prefixSum (fun t => f (a+t)) b := by
  exact Finset.sum_range_add f a b

theorem weightedSum_sub (f g : ℕ → ℤ) (n : ℕ) :
    weightedSum (fun t => f t-g t) n = weightedSum f n-weightedSum g n := by
  simp only [weightedSum, mul_sub, Finset.sum_sub_distrib]

theorem weightedSum_add (f : ℕ → ℤ) (a b : ℕ) :
    weightedSum f (a+b) = weightedSum f a + (b : ℤ)*prefixSum f a +
      weightedSum (fun t => f (a+t)) b := by
  unfold weightedSum prefixSum
  rw [Finset.sum_range_add]
  simp only [Nat.cast_add]
  rw [Finset.mul_sum, ← Finset.sum_add_distrib]
  congr 1
  · apply Finset.sum_congr rfl
    intro t ht
    ring
  · apply Finset.sum_congr rfl
    intro t ht
    ring

theorem weighted_rectangle (f : ℕ → ℤ) (a b : ℕ) :
    weightedSum (fun t => f (b+t)-f t) a +
      weightedSum (fun t => f t-f (a+t)) b =
        (b : ℤ)*prefixSum f a-(a : ℤ)*prefixSum f b := by
  rw [weightedSum_sub,weightedSum_sub]
  have hab := weightedSum_add f a b
  have hba := weightedSum_add f b a
  rw [Nat.add_comm b a] at hba
  linarith

def periodMinor (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ) (i j : Fin 3) : ℤ :=
  prefixSum (F i) (d j)-prefixSum (F j) (d i)

theorem periodMinor_self (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ) (i : Fin 3) :
    periodMinor d F i i = 0 := by simp [periodMinor]

theorem periodMinor_swap (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ) (i j : Fin 3) :
    periodMinor d F i j = -periodMinor d F j i := by unfold periodMinor; ring

/-- A weighted finite Stokes identity. The three summands use only faces
inside the original window of length `d 0+d 1+d 2`. -/
theorem weighted_face_identity (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ) :
    weightedSum (fun t => F 0 t+F 1 (t+d 0)-F 1 t-F 0 (t+d 1)) (d 2) +
      weightedSum (fun t => F 1 t+F 2 (t+d 1)-F 2 t-F 1 (t+d 2)) (d 0) +
      weightedSum (fun t => F 2 t+F 0 (t+d 2)-F 0 t-F 2 (t+d 0)) (d 1) =
        (d 2 : ℤ)*periodMinor d F 0 1 - (d 1 : ℤ)*periodMinor d F 0 2 +
          (d 0 : ℤ)*periodMinor d F 1 2 := by
  have h0 := weighted_rectangle (F 0) (d 1) (d 2)
  have h1 := weighted_rectangle (F 1) (d 2) (d 0)
  have h2 := weighted_rectangle (F 2) (d 0) (d 1)
  simp only [weightedSum, mul_add, mul_sub, Finset.sum_add_distrib,
    Finset.sum_sub_distrib, Nat.add_comm] at h0 h1 h2 ⊢
  dsimp [periodMinor]
  linarith

theorem period_relation_of_closed (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ)
    (h01 : ∀ t, t < d 2 → F 0 t+F 1 (t+d 0) = F 1 t+F 0 (t+d 1))
    (h12 : ∀ t, t < d 0 → F 1 t+F 2 (t+d 1) = F 2 t+F 1 (t+d 2))
    (h20 : ∀ t, t < d 1 → F 2 t+F 0 (t+d 2) = F 0 t+F 2 (t+d 0)) :
    (d 2 : ℤ)*periodMinor d F 0 1 - (d 1 : ℤ)*periodMinor d F 0 2 +
      (d 0 : ℤ)*periodMinor d F 1 2 = 0 := by
  have hz01 : weightedSum
      (fun t => F 0 t+F 1 (t+d 0)-F 1 t-F 0 (t+d 1)) (d 2) = 0 := by
    apply Finset.sum_eq_zero
    intro t ht
    have hh := h01 t (Finset.mem_range.mp ht)
    have he : F 0 t+F 1 (t+d 0)-F 1 t-F 0 (t+d 1) = 0 := by omega
    simp only [he,mul_zero]
  have hz12 : weightedSum
      (fun t => F 1 t+F 2 (t+d 1)-F 2 t-F 1 (t+d 2)) (d 0) = 0 := by
    apply Finset.sum_eq_zero
    intro t ht
    have hh := h12 t (Finset.mem_range.mp ht)
    have he : F 1 t+F 2 (t+d 1)-F 2 t-F 1 (t+d 2) = 0 := by omega
    simp only [he,mul_zero]
  have hz20 : weightedSum
      (fun t => F 2 t+F 0 (t+d 2)-F 0 t-F 2 (t+d 0)) (d 1) = 0 := by
    apply Finset.sum_eq_zero
    intro t ht
    have hh := h20 t (Finset.mem_range.mp ht)
    have he : F 2 t+F 0 (t+d 2)-F 0 t-F 2 (t+d 0) = 0 := by omega
    simp only [he,mul_zero]
  have hh := weighted_face_identity d F
  rw [hz01,hz12,hz20] at hh
  omega

theorem prefixSum_sub (f g : ℕ → ℤ) (n : ℕ) :
    prefixSum (fun t => f t-g t) n = prefixSum f n-prefixSum g n := by
  simp only [prefixSum,Finset.sum_sub_distrib]

theorem prefixSum_one (n : ℕ) : prefixSum (fun _ => 1) n = (n : ℤ) := by
  simp [prefixSum]

theorem prefixSum_abs_mod_two (f : ℕ → ℤ) (n : ℕ) :
    prefixSum (fun t => |f t|) n % 2 = prefixSum f n % 2 := by
  calc
    _ = (∑ t ∈ Finset.range n, |f t| % 2) % 2 := Finset.sum_int_mod _ _ _
    _ = (∑ t ∈ Finset.range n, f t % 2) % 2 := by
      congr 1
      apply Finset.sum_congr rfl
      intro t ht
      by_cases h : 0 ≤ f t
      · rw [abs_of_nonneg h]
      · rw [abs_of_neg (by omega : f t < 0)]
        omega
    _ = _ := (Finset.sum_int_mod _ _ _).symm

/-- The two arcs of a pair cycle count each occupied site exactly twice. -/
theorem pair_defect_sum (occ : ℕ → ℤ) (a b : ℕ) :
    prefixSum (fun t => 1-occ t-occ (t+a)) b +
      prefixSum (fun t => 1-occ t-occ (t+b)) a =
        (a : ℤ)+b-2*prefixSum occ (a+b) := by
  have hab := prefixSum_add occ a b
  have hba := prefixSum_add occ b a
  simp only [Nat.add_comm] at hab hba ⊢
  simp only [prefixSum_sub,prefixSum_one]
  linarith

/-- The finite signed cycle has the prescribed defect bound and parity. -/
theorem pair_cycle_data (occ f g : ℕ → ℤ) (a b : ℕ)
    (hf : ∀ t, t < b → |f t| = 1-occ t-occ (t+a))
    (hg : ∀ t, t < a → |g t| = 1-occ t-occ (t+b)) :
    |prefixSum f b-prefixSum g a| ≤ (a : ℤ)+b-2*prefixSum occ (a+b) ∧
      (prefixSum f b-prefixSum g a) % 2 = ((a : ℤ)+b) % 2 := by
  have hfa : prefixSum (fun t => |f t|) b =
      prefixSum (fun t => 1-occ t-occ (t+a)) b := by
    apply Finset.sum_congr rfl
    intro t ht
    exact hf t (Finset.mem_range.mp ht)
  have hga : prefixSum (fun t => |g t|) a =
      prefixSum (fun t => 1-occ t-occ (t+b)) a := by
    apply Finset.sum_congr rfl
    intro t ht
    exact hg t (Finset.mem_range.mp ht)
  have hsum : prefixSum (fun t => |f t|) b + prefixSum (fun t => |g t|) a =
      (a : ℤ)+b-2*prefixSum occ (a+b) := by
    rw [hfa,hga,pair_defect_sum]
  constructor
  · calc
      |prefixSum f b-prefixSum g a| ≤ |prefixSum f b|+|prefixSum g a| := by
        simpa only [sub_eq_add_neg,abs_neg] using abs_add_le (prefixSum f b) (-prefixSum g a)
      _ ≤ prefixSum (fun t => |f t|) b+prefixSum (fun t => |g t|) a :=
        add_le_add (Finset.abs_sum_le_sum_abs f _) (Finset.abs_sum_le_sum_abs g _)
      _ = _ := hsum
  · have hfm := prefixSum_abs_mod_two f b
    have hgm := prefixSum_abs_mod_two g a
    omega

theorem pair_lt_total (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (i j : Fin 3) (hij : i ≠ j) : d i+d j < d 0+d 1+d 2 := by
  have h0 := hd 0
  have h1 := hd 1
  have h2 := hd 2
  have htwo (h : 2 < 3) : (⟨2,h⟩ : Fin 3) = 2 := rfl
  fin_cases i <;> fin_cases j <;> norm_num at hij <;>
    simp only [Fin.mk_zero,Fin.mk_one,htwo] <;> omega

theorem periodMinor_data (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (occ : ℕ → ℤ) (F : Fin 3 → ℕ → ℤ)
    (hF : ∀ i t, t+d i < d 0+d 1+d 2 → |F i t| = 1-occ t-occ (t+d i))
    (i j : Fin 3) (hij : i ≠ j) :
    |periodMinor d F i j| ≤ (d i : ℤ)+d j-2*prefixSum occ (d i+d j) ∧
      periodMinor d F i j % 2 = ((d i : ℤ)+d j) % 2 := by
  have hp := pair_lt_total d hd i j hij
  apply pair_cycle_data occ (F i) (F j) (d i) (d j)
  · intro t ht
    exact hF i t (by omega)
  · intro t ht
    exact hF j t (by omega)

theorem bezout_three (d : Fin 3 → ℕ)
    (hprim : Nat.gcd (Nat.gcd (d 0) (d 1)) (d 2) = 1) :
    ∃ c : Fin 3 → ℤ, ∑ i, c i*(d i : ℤ) = 1 := by
  let u := Nat.gcdA (Nat.gcd (d 0) (d 1)) (d 2)
  let v := Nat.gcdB (Nat.gcd (d 0) (d 1)) (d 2)
  have hh := Nat.gcd_eq_gcd_ab (Nat.gcd (d 0) (d 1)) (d 2)
  rw [hprim,Nat.cast_one,Nat.gcd_eq_gcd_ab] at hh
  refine ⟨![Nat.gcdA (d 0) (d 1)*u,Nat.gcdB (d 0) (d 1)*u,v],?_⟩
  simp only [Fin.sum_univ_three,Matrix.cons_val_zero,Matrix.cons_val_one,Matrix.cons_val_two,
    Matrix.tail_cons,Matrix.head_cons]
  dsimp [u,v]
  nlinarith only [hh]

theorem minor_compatibility (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ)
    (hrel : (d 2 : ℤ)*periodMinor d F 0 1 - (d 1 : ℤ)*periodMinor d F 0 2 +
      (d 0 : ℤ)*periodMinor d F 1 2 = 0) (i j k : Fin 3) :
    (d j : ℤ)*periodMinor d F i k-(d i : ℤ)*periodMinor d F j k =
      (d k : ℤ)*periodMinor d F i j := by
  fin_cases i <;> fin_cases j <;> fin_cases k <;>
    dsimp [periodMinor] at * <;> nlinarith only [hrel]

/-- The primitive height vector splits integrally. The parity correction
uses its Bezout coefficients and produces three odd integers simultaneously. -/
theorem odd_vector_of_minors (d : Fin 3 → ℕ) (F : Fin 3 → ℕ → ℤ)
    (hprim : Nat.gcd (Nat.gcd (d 0) (d 1)) (d 2) = 1)
    (hrel : (d 2 : ℤ)*periodMinor d F 0 1 - (d 1 : ℤ)*periodMinor d F 0 2 +
      (d 0 : ℤ)*periodMinor d F 1 2 = 0)
    (hpar : ∀ i j, periodMinor d F i j % 2 = ((d i : ℤ)+d j) % 2) :
    ∃ w : Fin 3 → ℤ, (∀ i, w i % 2 = 1) ∧
      ∀ i j, (d j : ℤ)*w i-(d i : ℤ)*w j = periodMinor d F i j := by
  obtain ⟨c,hc⟩ := bezout_three d hprim
  let S : ℤ := ∑ j, c j
  let w : Fin 3 → ℤ := fun i => (∑ j, c j*periodMinor d F i j)+(d i : ℤ)*S
  refine ⟨w,?_,?_⟩
  · intro i
    have hm : Int.ModEq 2 (∑ j, c j*periodMinor d F i j)
        (∑ j, c j*((d i : ℤ)+d j)) := by
      apply Int.ModEq.sum
      intro j hj
      exact (show Int.ModEq 2 (periodMinor d F i j) ((d i : ℤ)+d j) from hpar i j).mul_left (c j)
    have he : (∑ j, c j*((d i : ℤ)+d j))+(d i : ℤ)*S = 1+2*((d i : ℤ)*S) := by
      simp only [mul_add,Finset.sum_add_distrib]
      rw [← Finset.sum_mul,hc]
      dsimp [S]
      ring
    have hm' := hm.add_right ((d i : ℤ)*S)
    rw [he] at hm'
    change w i % 2 = (1+2*((d i : ℤ)*S)) % 2 at hm'
    omega
  · intro i j
    have hrewrite : (∑ k, c k*((d j : ℤ)*periodMinor d F i k-
        (d i : ℤ)*periodMinor d F j k)) =
        (d j : ℤ)*(∑ k, c k*periodMinor d F i k)-
          (d i : ℤ)*(∑ k, c k*periodMinor d F j k) := by
      simp only [mul_sub,Finset.sum_sub_distrib,Finset.mul_sum]
      congr 1
      · apply Finset.sum_congr rfl
        intro k hk
        ring
      · apply Finset.sum_congr rfl
        intro k hk
        ring
    calc
      (d j : ℤ)*w i-(d i : ℤ)*w j =
          ∑ k, c k*((d j : ℤ)*periodMinor d F i k-(d i : ℤ)*periodMinor d F j k) := by
        rw [hrewrite]
        dsimp [w]
        ring
      _ = ∑ k, c k*((d k : ℤ)*periodMinor d F i j) := by
        apply Finset.sum_congr rfl
        intro k hk
        rw [minor_compatibility d F hrel i j k]
      _ = (∑ k, c k*(d k : ℤ))*periodMinor d F i j := by
        rw [Finset.sum_mul]
        apply Finset.sum_congr rfl
        intro k hk
        ring
      _ = periodMinor d F i j := by rw [hc,one_mul]

/-- The complete finite odd-period certificate. Every hypothesis refers
only to the finite window, and its three determinant bounds hold together. -/
theorem odd_period_certificate (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (hprim : Nat.gcd (Nat.gcd (d 0) (d 1)) (d 2) = 1)
    (occ : ℕ → ℤ) (F : Fin 3 → ℕ → ℤ)
    (hF : ∀ i t, t+d i < d 0+d 1+d 2 → |F i t| = 1-occ t-occ (t+d i))
    (h01 : ∀ t, t < d 2 → F 0 t+F 1 (t+d 0) = F 1 t+F 0 (t+d 1))
    (h12 : ∀ t, t < d 0 → F 1 t+F 2 (t+d 1) = F 2 t+F 1 (t+d 2))
    (h20 : ∀ t, t < d 1 → F 2 t+F 0 (t+d 2) = F 0 t+F 2 (t+d 0)) :
    ∃ w : Fin 3 → ℤ, (∀ i, w i % 2 = 1) ∧
      ∀ i j, i ≠ j → |(d j : ℤ)*w i-(d i : ℤ)*w j| ≤
        (d i : ℤ)+d j-2*prefixSum occ (d i+d j) := by
  have hrel := period_relation_of_closed d F h01 h12 h20
  have hpar : ∀ i j, periodMinor d F i j % 2 = ((d i : ℤ)+d j) % 2 := by
    intro i j
    by_cases hij : i=j
    · subst j
      rw [periodMinor_self]
      omega
    · exact (periodMinor_data d hd occ F hF i j hij).2
  obtain ⟨w,hw,hperiod⟩ := odd_vector_of_minors d F hprim hrel hpar
  refine ⟨w,hw,?_⟩
  intro i j hij
  rw [hperiod]
  exact (periodMinor_data d hd occ F hF i j hij).1

end Haralambis
```

### `lean/Conjectures/HaralambisIntervals.lean` (3.0 KB)

```lean
import Conjectures.LonelinessCriticalBase
import Mathlib.Data.Finset.Max
import Mathlib.Algebra.Ring.Int.Parity
import Mathlib.Tactic.FinCases

/-! A simultaneous odd period vector gives one rotation with the required
clearance. This is the interval-intersection step of the three-difference
argument; its determinant inequalities are explicit hypotheses here. -/

namespace Haralambis

def speeds (d : Fin 3 → ℕ) : List ℕ := [d 0, d 1, d 2]

theorem clearance_of_odd_vector (d : Fin 3 → ℕ) (w : Fin 3 → ℤ) (δ : ℝ)
    (hd : ∀ i, 0 < d i) (hw : ∀ i, w i % 2 = 1)
    (hdet : ∀ i j, i ≠ j →
      |(d j : ℝ) * w i - (d i : ℝ) * w j| ≤
        ((d i : ℝ) + d j) * (1 - 2 * δ)) :
    ∃ t : ℝ, δ ≤ Loneliness.clearance (speeds d) t := by
  have hdR : ∀ i, 0 < (d i : ℝ) := fun i => by exact_mod_cast hd i
  have h01 := hdet 0 1 (by decide)
  have hp : 0 < (d 0 : ℝ) + d 1 := add_pos (hdR 0) (hdR 1)
  have hE : 0 ≤ 1 - 2 * δ :=
    nonneg_of_mul_nonneg_right ((abs_nonneg _).trans h01) hp
  have hδ : δ ≤ 1 / 2 := by linarith only [hE]
  have hb : ∀ i j,
      |(d j : ℝ) * w i - (d i : ℝ) * w j| ≤
        ((d i : ℝ) + d j) * (1 - 2 * δ) := by
    intro i j
    by_cases hij : i = j
    · subst j
      simp only [sub_self, abs_zero]
      exact mul_nonneg (le_of_lt (add_pos (hdR i) (hdR i))) hE
    · exact hdet i j hij
  let lo (i : Fin 3) : ℝ := ((w i : ℝ) - (1 - 2 * δ)) / d i
  let hi (i : Fin 3) : ℝ := ((w i : ℝ) + (1 - 2 * δ)) / d i
  have hpair : ∀ i j, lo i ≤ hi j := by
    intro i j
    dsimp [lo, hi]
    apply (div_le_div_iff₀ (hdR i) (hdR j)).2
    have h := (le_abs_self _).trans (hb i j)
    nlinarith only [h]
  obtain ⟨k, _, hmax⟩ := Finset.exists_max_image (Finset.univ : Finset (Fin 3))
    lo (by simp)
  let x := lo k
  have hx : ∀ i, lo i ≤ x ∧ x ≤ hi i := by
    intro i
    exact ⟨hmax i (by simp), hpair k i⟩
  have hclear : ∀ i, δ ≤ Loneliness.distance ((d i : ℝ) * (x / 2)) := by
    intro i
    have hl := (div_le_iff₀ (hdR i)).mp (hx i).1
    have hu := (le_div_iff₀ (hdR i)).mp (hx i).2
    obtain ⟨z, hz⟩ := Int.odd_iff.mpr (hw i)
    have hzR : (w i : ℝ) = 2 * (z : ℝ) + 1 := by exact_mod_cast hz
    apply Loneliness.distance_lower_of_cell (k := z)
    · linarith only [hl, hzR]
    · linarith only [hu, hzR]
  refine ⟨x / 2, Loneliness.le_clearance hδ ?_⟩
  intro v hv
  simp only [speeds, List.mem_cons, List.not_mem_nil, or_false] at hv
  rcases hv with rfl | rfl | rfl
  · exact hclear 0
  · exact hclear 1
  · exact hclear 2

theorem value_ge_of_odd_vector (d : Fin 3 → ℕ) (w : Fin 3 → ℤ) (δ : ℝ)
    (hd : ∀ i, 0 < d i) (hw : ∀ i, w i % 2 = 1)
    (hdet : ∀ i j, i ≠ j →
      |(d j : ℝ) * w i - (d i : ℝ) * w j| ≤
        ((d i : ℝ) + d j) * (1 - 2 * δ)) :
    δ ≤ Loneliness.value (speeds d) := by
  obtain ⟨t, ht⟩ := clearance_of_odd_vector d w δ hd hw hdet
  exact ht.trans (Loneliness.CriticalFamilies.le_value_any (speeds d) t)

end Haralambis
```

### `lean/Conjectures/HaralambisCounting.lean` (5.0 KB)

```lean
import Conjectures.HaralambisIntervals
import Conjectures.LonelinessPacking
import Mathlib.Algebra.BigOperators.Ring.Finset

namespace Haralambis

noncomputable def occupancy (A : Set ℤ) (t : ℕ) : ℤ := by
  classical
  exact if (t : ℤ) ∈ A then 1 else 0

theorem occupancy_zero_or_one (A : Set ℤ) (t : ℕ) :
    occupancy A t = 0 ∨ occupancy A t = 1 := by
  classical
  by_cases h : (t : ℤ) ∈ A <;> simp [occupancy, h]

theorem occupancy_sum_count (A : Set ℤ) (n : ℕ) :
    (∑ t ∈ Finset.range n, occupancy A t) = (NonmixedGap.count A 0 n : ℤ) := by
  classical
  have hc : ((Finset.range n).filter (fun t : ℕ => (t : ℤ) ∈ A)).card =
      NonmixedGap.count A 0 n := by
    unfold NonmixedGap.count
    apply Finset.card_bij (fun (t : ℕ) _ => (t : ℤ))
    · intro t ht
      obtain ⟨htn, htA⟩ := Finset.mem_filter.mp ht
      have hlt := Finset.mem_range.mp htn
      exact NonmixedGap.mem_occupied.mpr ⟨by positivity, by exact_mod_cast hlt, htA⟩
    · intro t ht u hu he
      exact_mod_cast he
    · intro t ht
      obtain ⟨ht0, htn, htA⟩ := NonmixedGap.mem_occupied.mp ht
      have hcast : (t.toNat : ℤ) = t := Int.toNat_of_nonneg ht0
      refine ⟨t.toNat, ?_, hcast⟩
      apply Finset.mem_filter.mpr
      refine ⟨Finset.mem_range.mpr ?_, ?_⟩
      · omega
      · simpa only [hcast] using htA
  simp only [occupancy, Finset.sum_boole, hc]

theorem mem_speeds (d : Fin 3 → ℕ) (i : Fin 3) : d i ∈ speeds d := by
  fin_cases i <;> simp [speeds]

theorem occupancy_avoids {d : Fin 3 → ℕ} {A : Set ℤ}
    (hA : Loneliness.Packing.Avoids (speeds d) A) (i : Fin 3) (t : ℕ) :
    occupancy A t + occupancy A (t + d i) ≤ 1 := by
  classical
  have hn := hA (d i) (mem_speeds d i) (t : ℤ)
  by_cases ht : (t : ℤ) ∈ A
  · have hnt : ((t + d i : ℕ) : ℤ) ∉ A := by
      simpa only [Nat.cast_add] using hn ht
    simp only [occupancy, ite_eq_left ht, ite_eq_right hnt, add_zero, le_refl]
  · simp only [occupancy, ite_eq_right ht, zero_add]
    split_ifs <;> omega

noncomputable def pairCount (d : Fin 3 → ℕ) (A : Set ℤ) (i j : Fin 3) : ℕ :=
  NonmixedGap.count A 0 ((d i + d j : ℕ) : ℤ)

noncomputable def pairRatio (d : Fin 3 → ℕ) (A : Set ℤ) (i j : Fin 3) : ℝ :=
  (pairCount d A i j : ℝ) / (d i + d j : ℕ)

noncomputable def minRatio (d : Fin 3 → ℕ) (A : Set ℤ) : ℝ :=
  min (pairRatio d A 0 1) (min (pairRatio d A 0 2) (pairRatio d A 1 2))

theorem pairRatio_comm (d : Fin 3 → ℕ) (A : Set ℤ) (i j : Fin 3) :
    pairRatio d A i j = pairRatio d A j i := by
  simp only [pairRatio, pairCount, Nat.add_comm]

theorem minRatio_nonneg (d : Fin 3 → ℕ) (A : Set ℤ) : 0 ≤ minRatio d A := by
  dsimp [minRatio, pairRatio]
  positivity

theorem minRatio_le_pair (d : Fin 3 → ℕ) (A : Set ℤ) (i j : Fin 3) (hij : i ≠ j) :
    minRatio d A ≤ pairRatio d A i j := by
  have h01 : minRatio d A ≤ pairRatio d A 0 1 := min_le_left _ _
  have h02 : minRatio d A ≤ pairRatio d A 0 2 :=
    (min_le_right _ _).trans (min_le_left _ _)
  have h12 : minRatio d A ≤ pairRatio d A 1 2 :=
    (min_le_right _ _).trans (min_le_right _ _)
  fin_cases i <;> fin_cases j
  all_goals first
    | exact (hij rfl).elim
    | exact h01
    | exact h02
    | exact h12
    | exact h01.trans_eq (pairRatio_comm d A 0 1)
    | exact h02.trans_eq (pairRatio_comm d A 0 2)
    | exact h12.trans_eq (pairRatio_comm d A 1 2)

theorem minRatio_le_value_of_periods (d : Fin 3 → ℕ) (A : Set ℤ)
    (hd : ∀ i, 0 < d i)
    (hperiods : ∃ w : Fin 3 → ℤ, (∀ i, w i % 2 = 1) ∧
      ∀ i j, i ≠ j → |(d j : ℤ) * w i - (d i : ℤ) * w j| ≤
        (d i : ℤ) + d j - 2 * ∑ t ∈ Finset.range (d i + d j), occupancy A t) :
    minRatio d A ≤ Loneliness.value (speeds d) := by
  obtain ⟨w, hw, hb⟩ := hperiods
  apply value_ge_of_odd_vector d w (minRatio d A) hd hw
  intro i j hij
  have hbound := hb i j hij
  rw [occupancy_sum_count] at hbound
  have hboundR : |(d j : ℝ) * w i - (d i : ℝ) * w j| ≤
      (d i : ℝ) + d j - 2 * (pairCount d A i j : ℝ) := by
    dsimp [pairCount]
    exact_mod_cast hbound
  have hpos : (0 : ℝ) < (d i + d j : ℕ) := by
    have hi := hd i
    have hj := hd j
    positivity
  have hratio := (le_div_iff₀ hpos).mp (minRatio_le_pair d A i j hij)
  push_cast at hratio
  nlinarith only [hboundR, hratio]

theorem short_interval_of_minRatio (d : Fin 3 → ℕ) (A : Set ℤ) (δ : ℝ)
    (hd : ∀ i, 0 < d i) (h : minRatio d A ≤ δ) :
    ∃ i j : Fin 3, i ≠ j ∧
      (pairCount d A i j : ℝ) ≤ δ * (d i + d j : ℕ) := by
  have hconvert : ∀ i j : Fin 3, pairRatio d A i j ≤ δ →
      (pairCount d A i j : ℝ) ≤ δ * (d i + d j : ℕ) := by
    intro i j hij
    apply (div_le_iff₀ ?_).mp hij
    have hi := hd i
    have hj := hd j
    positivity
  rcases min_le_iff.mp h with h01 | hrest
  · exact ⟨0, 1, by decide, hconvert 0 1 h01⟩
  · rcases min_le_iff.mp hrest with h02 | h12
    · exact ⟨0, 2, by decide, hconvert 0 2 h02⟩
    · exact ⟨1, 2, by decide, hconvert 1 2 h12⟩

end Haralambis
```

### `lean/Conjectures/HaralambisDensity.lean` (6.0 KB)

```lean
import Conjectures.HaralambisCounting
import Conjectures.LonelinessNormalization
import Conjectures.NonmixedGapResidues

/-! Uniform interval bounds and common-divisor reduction. The primitive local
inequality is an explicit input here, to be supplied by the finite defect and
period certificates in the final theorem module. -/

namespace Haralambis

def lengthBound (d : Fin 3 → ℕ) : ℕ := d 0 + d 1 + d 2

theorem pair_le_lengthBound (d : Fin 3 → ℕ) (i j : Fin 3) (hij : i ≠ j) :
    d i + d j ≤ lengthBound d := by
  fin_cases i <;> fin_cases j <;> simp_all [lengthBound] <;> omega

theorem uniform_count_of_local (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (δ : ℝ) (hδ : 0 ≤ δ)
    (hlocal : ∀ A : Set ℤ, Loneliness.Packing.Avoids (speeds d) A →
      ∃ i j : Fin 3, i ≠ j ∧
        (pairCount d A i j : ℝ) ≤ δ * (d i + d j : ℕ))
    (A : Set ℤ) (hA : Loneliness.Packing.Avoids (speeds d) A) :
    ∀ u v : ℤ, u ≤ v →
      (NonmixedGap.count A u v : ℝ) ≤ δ * (v-u) + (lengthBound d : ℝ) := by
  apply NonmixedGap.local_block_uniform_upper A δ hδ (lengthBound d)
  intro t _
  obtain ⟨i, j, hij, hcount⟩ := hlocal {x : ℤ | t+x ∈ A}
    (Loneliness.Packing.avoids_translate hA t)
  refine ⟨d i+d j, by have hi := hd i; omega, pair_le_lengthBound d i j hij, ?_⟩
  dsimp [pairCount] at hcount
  rw [NonmixedGap.count_translate, add_zero] at hcount
  exact hcount

theorem positive_speeds (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    ∀ a ∈ speeds d, 0 < a := by
  intro a ha
  simp only [speeds, List.mem_cons, List.not_mem_nil, or_false] at ha
  rcases ha with rfl | rfl | rfl
  · exact hd 0
  · exact hd 1
  · exact hd 2

def commonDivisor (d : Fin 3 → ℕ) : ℕ := Nat.gcd (Nat.gcd (d 0) (d 1)) (d 2)

def reduced (d : Fin 3 → ℕ) (i : Fin 3) : ℕ := d i / commonDivisor d

theorem commonDivisor_eq_gcd (d : Fin 3 → ℕ) :
    commonDivisor d = Loneliness.Normalization.gcd (speeds d) := by
  simp [commonDivisor, Loneliness.Normalization.gcd, speeds, Nat.gcd_assoc]

theorem commonDivisor_pos (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    0 < commonDivisor d := by
  rw [commonDivisor_eq_gcd]
  exact Loneliness.Normalization.gcd_pos (by simp [speeds]) (positive_speeds d hd)

theorem normalize_speeds (d : Fin 3 → ℕ) :
    Loneliness.Normalization.normalize (speeds d) = speeds (reduced d) := by
  simp [Loneliness.Normalization.normalize, Loneliness.Normalization.gcd,
    speeds, reduced, commonDivisor, Nat.gcd_assoc]

theorem reduced_positive (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    ∀ i, 0 < reduced d i := by
  intro i
  apply Loneliness.Normalization.normalize_positive (speeds d) (positive_speeds d hd)
  rw [normalize_speeds]
  exact mem_speeds (reduced d) i

theorem reduced_primitive (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    commonDivisor (reduced d) = 1 := by
  rw [commonDivisor_eq_gcd, ←normalize_speeds]
  exact Loneliness.Normalization.normalize_primitive (speeds d) (by simp [speeds])
    (positive_speeds d hd)

theorem reconstruct (d : Fin 3 → ℕ) (i : Fin 3) :
    commonDivisor d * reduced d i = d i := by
  have hdiv := Loneliness.Normalization.gcd_dvd_mem (mem_speeds d i)
  rw [←commonDivisor_eq_gcd] at hdiv
  exact Nat.mul_div_cancel' hdiv

theorem scaled_reduced_speeds (d : Fin 3 → ℕ) :
    (speeds (reduced d)).map (fun a => commonDivisor d * a) = speeds d := by
  change [commonDivisor d * reduced d 0, commonDivisor d * reduced d 1,
    commonDivisor d * reduced d 2] = [d 0, d 1, d 2]
  rw [reconstruct, reconstruct, reconstruct]

theorem value_reduced (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    Loneliness.value (speeds (reduced d)) = Loneliness.value (speeds d) := by
  rw [←normalize_speeds]
  exact Loneliness.Normalization.value_normalize (speeds d) (by simp [speeds])
    (positive_speeds d hd)

theorem avoids_residueSlice {ds : List ℕ} {A : Set ℤ} (g : ℕ)
    (hA : Loneliness.Packing.Avoids (ds.map (fun a => g*a)) A) (r : ℤ) :
    Loneliness.Packing.Avoids ds (NonmixedGap.residueSlice A g r) := by
  intro a ha t ht hn
  apply hA (g*a) (List.mem_map.mpr ⟨a, ha, rfl⟩) (r+(g:ℤ)*t) ht
  change r+(g:ℤ)*(t+(a:ℤ)) ∈ A at hn
  convert hn using 1
  push_cast
  ring

theorem scaled_upperDensity (ds : List ℕ) (g : ℕ) (hg : 0 < g) (C : ℝ)
    (hcount : ∀ B : Set ℤ, Loneliness.Packing.Avoids ds B →
      ∀ u v : ℤ, u ≤ v → (NonmixedGap.count B u v : ℝ) ≤
        Loneliness.value ds * (v-u) + C)
    (A : Set ℤ) (hA : Loneliness.Packing.Avoids (ds.map (fun a => g*a)) A) :
    NonmixedGap.upperDensity A ≤ Loneliness.value ds := by
  apply NonmixedGap.uniform_count_upper A _ ((g:ℝ)*(2*Loneliness.value ds+C))
  apply NonmixedGap.uniform_count_from_residues A (by exact_mod_cast hg) _ C
    (Loneliness.value_nonneg ds)
  intro r hr0 hrg u v huv
  exact hcount _ (avoids_residueSlice g hA r) u v huv

theorem upperDensity_of_primitive_local
    (hprimitive : ∀ d : Fin 3 → ℕ, (∀ i, 0 < d i) → commonDivisor d = 1 →
      ∀ A : Set ℤ, Loneliness.Packing.Avoids (speeds d) A →
        minRatio d A ≤ Loneliness.value (speeds d))
    (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i)
    (A : Set ℤ) (hA : Loneliness.Packing.Avoids (speeds d) A) :
    NonmixedGap.upperDensity A ≤ Loneliness.value (speeds d) := by
  let e := reduced d
  have hepos := reduced_positive d hd
  have heprim := reduced_primitive d hd
  have hlocal : ∀ B : Set ℤ, Loneliness.Packing.Avoids (speeds e) B →
      ∃ i j : Fin 3, i ≠ j ∧ (pairCount e B i j : ℝ) ≤
        Loneliness.value (speeds e) * (e i + e j : ℕ) := by
    intro B hB
    exact short_interval_of_minRatio e B _ hepos (hprimitive e hepos heprim B hB)
  have hcount := uniform_count_of_local e hepos _
    (Loneliness.value_nonneg (speeds e)) hlocal
  have hscaled : Loneliness.Packing.Avoids
      ((speeds e).map (fun a => commonDivisor d * a)) A := by
    simpa only [e, scaled_reduced_speeds] using hA
  have hu := scaled_upperDensity (speeds e) (commonDivisor d) (commonDivisor_pos d hd)
    (lengthBound e) hcount A hscaled
  rwa [value_reduced d hd] at hu

end Haralambis
```

### `lean/Conjectures/LonelinessPacking.lean` (4.4 KB)

```lean
import Conjectures.LonelinessRational
import Conjectures.NonmixedGapPeriodic

/-! The character lower bound for any nonempty finite list of integer
differences. Every rational-time clearance is attained by an actual periodic
avoiding set, with the original denominator as a period. -/

namespace Loneliness.Packing

def Avoids (ds : List ℕ) (A : Set ℤ) : Prop :=
  ∀ d ∈ ds, ∀ t ∈ A, t + (d : ℤ) ∉ A

noncomputable def density (ds : List ℕ) : ℝ :=
  sSup {x : ℝ | ∃ A : Set ℤ, Avoids ds A ∧ NonmixedGap.upperDensity A = x}

theorem avoids_empty (ds : List ℕ) : Avoids ds ∅ := by
  intro d hd t ht
  exact False.elim ht

theorem upperDensity_le_one (A : Set ℤ) : NonmixedGap.upperDensity A ≤ 1 := by
  apply NonmixedGap.uniform_count_upper A 1 0
  intro u v huv
  have h := NonmixedGap.count_le_length A huv
  simp only [one_mul, add_zero]
  exact_mod_cast h

theorem density_range_nonempty (ds : List ℕ) :
    {x : ℝ | ∃ A : Set ℤ, Avoids ds A ∧ NonmixedGap.upperDensity A = x}.Nonempty := by
  exact ⟨NonmixedGap.upperDensity ∅, ∅, avoids_empty ds, rfl⟩

theorem density_range_bddAbove (ds : List ℕ) :
    BddAbove {x : ℝ | ∃ A : Set ℤ, Avoids ds A ∧ NonmixedGap.upperDensity A = x} := by
  refine ⟨1, ?_⟩
  rintro x ⟨A, _, rfl⟩
  exact upperDensity_le_one A

theorem upperDensity_le_density {ds : List ℕ} {A : Set ℤ} (hA : Avoids ds A) :
    NonmixedGap.upperDensity A ≤ density ds :=
  le_csSup (density_range_bddAbove ds) ⟨A, hA, rfl⟩

theorem density_le {ds : List ℕ} {r : ℝ}
    (h : ∀ A : Set ℤ, Avoids ds A → NonmixedGap.upperDensity A ≤ r) :
    density ds ≤ r := by
  apply csSup_le (density_range_nonempty ds)
  rintro x ⟨A, hA, rfl⟩
  exact h A hA

theorem rational_packing_fraction (ds : List ℕ) (hne : ds ≠ []) (P p : ℤ)
    (hP : 0 < P) :
    ∃ A : Set ℤ, NonmixedGap.IsPeriodic A P ∧ Avoids ds A ∧
      NonmixedGap.upperDensity A = clearance ds ((p : ℝ) / P) := by
  have hPR : (0 : ℝ) < P := by exact_mod_cast hP
  have hdistance : ∀ d : ℕ, distance ((d : ℝ) * ((p : ℝ) / P)) =
      ((min ((p * (d : ℤ)) % P) (P - (p * (d : ℤ)) % P) : ℤ) : ℝ) / P := by
    intro d
    have he : (d : ℝ) * ((p : ℝ) / P) = ((p * (d : ℤ) : ℤ) : ℝ) / P := by
      push_cast
      ring
    rw [he, distance_int_div _ _ hP]
  obtain ⟨d, hd, heq⟩ := clearance_eq_member hne ((p : ℝ) / P)
  let H : ℤ := min ((p * (d : ℤ)) % P) (P - (p * (d : ℤ)) % P)
  have hratio : clearance ds ((p : ℝ) / P) = (H : ℝ) / P := by
    rw [heq, hdistance]
  have hr0 := Int.emod_nonneg (p * (d : ℤ)) (ne_of_gt hP)
  have hrP := Int.emod_lt_of_pos (p * (d : ℤ)) hP
  have hH : 0 ≤ H := le_min hr0 (by omega)
  have hHP : H ≤ P := by
    have hh : H ≤ (p * (d : ℤ)) % P := min_le_left _ _
    omega
  refine ⟨NonmixedGap.modularWindow P p H, NonmixedGap.window_periodic P p H, ?_, ?_⟩
  · intro e he t ht
    have hc := clearance_le_of_mem he ((p : ℝ) / P)
    rw [hratio, hdistance] at hc
    have hmin : H ≤ min ((p * (e : ℤ)) % P) (P - (p * (e : ℤ)) % P) := by
      exact_mod_cast (div_le_div_iff_of_pos_right hPR).mp hc
    have hlow := hmin.trans (min_le_left _ _)
    have hhigh : (p * (e : ℤ)) % P ≤ P - H := by
      have hh := hmin.trans (min_le_right _ _)
      omega
    exact NonmixedGap.window_avoids_step hP hlow hhigh ht
  · rw [NonmixedGap.window_upperDensity_of_gcd_dvd hP hH hHP
      (NonmixedGap.gcd_dvd_distance_numerator P p d), hratio]

theorem rational_packing (ds : List ℕ) (hne : ds ≠ []) (q : ℚ) :
    ∃ (A : Set ℤ) (P : ℤ), 0 < P ∧ NonmixedGap.IsPeriodic A P ∧
      Avoids ds A ∧ NonmixedGap.upperDensity A = clearance ds (q : ℝ) := by
  have hP : (0 : ℤ) < q.den := by exact_mod_cast q.den_pos
  obtain ⟨A, hp, ha, hv⟩ := rational_packing_fraction ds hne q.den q.num hP
  refine ⟨A, q.den, hP, hp, ha, ?_⟩
  simpa only [Rat.cast_def, Int.cast_natCast] using hv

theorem value_le_density (ds : List ℕ) (hne : ds ≠ []) : value ds ≤ density ds := by
  apply value_le_of_rat
  intro q
  obtain ⟨A, P, _, _, hA, hval⟩ := rational_packing ds hne q
  rw [←hval]
  exact upperDensity_le_density hA

theorem avoids_translate {ds : List ℕ} {A : Set ℤ} (hA : Avoids ds A) (u : ℤ) :
    Avoids ds {t : ℤ | u + t ∈ A} := by
  intro d hd t ht htd
  apply hA d hd (u + t) ht
  change u + (t + (d : ℤ)) ∈ A at htd
  simpa only [add_assoc] using htd

end Loneliness.Packing
```

### `lean/Conjectures/HaralambisPairSum.lean` (5.4 KB)

```lean
import Conjectures.HaralambisCounting

/-! A three-speed maximum occurs at a rational time whose denominator is a
pair sum. The proof uses intersecting affine intervals at a genuine maximizer,
including the value-one-half case. -/

namespace Haralambis

theorem distance_cell_bounds (x r : ℝ) (h : r ≤ Loneliness.distance x) :
    r ≤ x - (⌊x⌋ : ℝ) ∧ x - (⌊x⌋ : ℝ) ≤ 1-r := by
  have hf := Int.floor_le x
  have hc := Int.lt_floor_add_one x
  have hl := Loneliness.distance_le_int x ⌊x⌋
  rw [abs_of_nonneg (by linarith only [hf])] at hl
  have hu := Loneliness.distance_le_int x (⌊x⌋+1)
  rw [Int.cast_add, Int.cast_one, abs_of_nonpos (by linarith only [hc])] at hu
  exact ⟨h.trans hl, by linarith only [h, hu]⟩

theorem pair_sum_maximum (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    ∃ i j : Fin 3, i ≠ j ∧ ∃ m : ℤ,
      Loneliness.value (speeds d) =
        Loneliness.clearance (speeds d) ((m : ℝ) / (d i + d j : ℕ)) := by
  obtain ⟨t, _, hval⟩ := Loneliness.value_max (speeds d)
  let M := Loneliness.value (speeds d)
  let k (i : Fin 3) : ℤ := ⌊(d i : ℝ)*t⌋
  have hdR : ∀ i, 0 < (d i : ℝ) := fun i => by exact_mod_cast hd i
  have hcell : ∀ i, M ≤ (d i : ℝ)*t-k i ∧ (d i : ℝ)*t-k i ≤ 1-M := by
    intro i
    apply distance_cell_bounds
    change Loneliness.value (speeds d) ≤ _
    rw [←hval]
    exact Loneliness.clearance_le_of_mem (mem_speeds d i) t
  let lo (i : Fin 3) : ℝ := ((k i : ℝ)+M)/d i
  let hi (i : Fin 3) : ℝ := ((k i : ℝ)+1-M)/d i
  have htime : ∀ i, lo i ≤ t ∧ t ≤ hi i := by
    intro i
    constructor
    · apply (div_le_iff₀ (hdR i)).2
      linarith only [(hcell i).1]
    · apply (le_div_iff₀ (hdR i)).2
      linarith only [(hcell i).2]
  obtain ⟨i, _, hmax⟩ := Finset.exists_max_image (Finset.univ : Finset (Fin 3)) lo (by simp)
  obtain ⟨j, _, hmin⟩ := Finset.exists_min_image (Finset.univ : Finset (Fin 3)) hi (by simp)
  let x := lo i
  let y := hi j
  have hxy : x ≤ y := (htime i).1.trans (htime j).2
  have heq : x = y := by
    by_contra hne
    have hgap : 0 < y-x := sub_pos.mpr (lt_of_le_of_ne hxy hne)
    let η := (y-x)/2
    let z := (x+y)/2
    have hη : 0 < η := div_pos hgap (by norm_num)
    have hphase : ∀ a, M+η ≤ (d a : ℝ)*z-k a ∧
        (d a : ℝ)*z-k a ≤ 1-(M+η) := by
      intro a
      have hl := (div_le_iff₀ (hdR a)).mp (hmax a (by simp))
      have hu := (le_div_iff₀ (hdR a)).mp (hmin a (by simp))
      have hd1 : (1 : ℝ) ≤ d a := by exact_mod_cast hd a
      have hp : 0 ≤ ((d a : ℝ)-1)*(y-x) :=
        mul_nonneg (by linarith only [hd1]) (le_of_lt hgap)
      change (k a : ℝ)+M ≤ x*(d a : ℝ) at hl
      change y*(d a : ℝ) ≤ (k a : ℝ)+1-M at hu
      constructor <;> dsimp [z, η] <;> nlinarith only [hl, hu, hp]
    have hhalf : M+η ≤ 1/2 := by
      have h0 := hphase 0
      linarith only [h0.1, h0.2]
    have hbetter : M+η ≤ Loneliness.clearance (speeds d) z := by
      apply Loneliness.le_clearance hhalf
      intro v hv
      simp only [speeds, List.mem_cons, List.not_mem_nil, or_false] at hv
      rcases hv with rfl | rfl | rfl
      · exact Loneliness.distance_lower_of_cell (hphase 0).1 (hphase 0).2
      · exact Loneliness.distance_lower_of_cell (hphase 1).1 (hphase 1).2
      · exact Loneliness.distance_lower_of_cell (hphase 2).1 (hphase 2).2
    have hbound := hbetter.trans (Loneliness.CriticalFamilies.le_value_any (speeds d) z)
    change M+η ≤ M at hbound
    linarith only [hbound, hη]
  have hxt : x = t := le_antisymm (htime i).1 (by rw [heq]; exact (htime j).2)
  have hyt : y = t := heq.symm.trans hxt
  have hiEq : (k i : ℝ)+M = t*(d i : ℝ) :=
    (div_eq_iff (ne_of_gt (hdR i))).mp hxt
  have hjEq : (k j : ℝ)+1-M = t*(d j : ℝ) :=
    (div_eq_iff (ne_of_gt (hdR j))).mp hyt
  have hfinish : ∀ a b : Fin 3, a ≠ b →
      (k a : ℝ)+(k b : ℝ)+1 = t*((d a+d b : ℕ) : ℝ) →
      ∃ a b : Fin 3, a ≠ b ∧ ∃ m : ℤ,
        Loneliness.value (speeds d) =
          Loneliness.clearance (speeds d) ((m : ℝ)/(d a+d b : ℕ)) := by
    intro a b hab hsum
    refine ⟨a, b, hab, k a+k b+1, ?_⟩
    have hpos : (0 : ℝ) < (d a+d b : ℕ) := by
      have ha := hd a
      positivity
    have hf : ((k a+k b+1 : ℤ) : ℝ)/((d a+d b : ℕ) : ℝ) = t := by
      apply (div_eq_iff (ne_of_gt hpos)).2
      push_cast
      simpa only [Nat.cast_add] using hsum
    rw [hf]
    exact hval.symm
  by_cases hij : i=j
  · subst j
    have hM : M=1/2 := by linarith only [hiEq, hjEq]
    have h0 : (d 0 : ℝ)*t = (k 0 : ℝ)+1/2 := by
      have h0 := hcell 0
      linarith only [h0.1, h0.2, hM]
    have h1 : (d 1 : ℝ)*t = (k 1 : ℝ)+1/2 := by
      have h1 := hcell 1
      linarith only [h1.1, h1.2, hM]
    apply hfinish 0 1 (by decide)
    push_cast
    nlinarith only [h0, h1]
  · apply hfinish i j hij
    push_cast
    nlinarith only [hiEq, hjEq]

theorem pair_sum_packing (d : Fin 3 → ℕ) (hd : ∀ i, 0 < d i) :
    ∃ i j : Fin 3, i ≠ j ∧ ∃ A : Set ℤ,
      NonmixedGap.IsPeriodic A (d i+d j : ℕ) ∧
      Loneliness.Packing.Avoids (speeds d) A ∧
      NonmixedGap.upperDensity A = Loneliness.value (speeds d) := by
  obtain ⟨i,j,hij,m,hm⟩ := pair_sum_maximum d hd
  have hp : (0 : ℤ) < (d i+d j : ℕ) := by
    have hi := hd i
    positivity
  obtain ⟨A,hP,hA,hv⟩ := Loneliness.Packing.rational_packing_fraction (speeds d)
    (by simp [speeds]) (d i+d j : ℕ) m hp
  exact ⟨i,j,hij,A,hP,hA,hv.trans hm.symm⟩

end Haralambis
```

### `lean/Conjectures/HaralambisExamples.lean` (2.1 KB)

```lean
import Conjectures.HaralambisTheorem
import Mathlib.Tactic.IntervalCases

namespace Haralambis

private def exampleCover : List Loneliness.Segment := [
  ⟨-3/14,3/14,2,0⟩,
  ⟨4/35,2/7,5,1⟩,
  ⟨2/7,5/7,2,1⟩,
  ⟨5/7,31/35,5,4⟩,
  ⟨11/14,17/14,2,2⟩]

theorem example_two_five_nine_value : Loneliness.value [2,5,9] = (3/7 : ℝ) := by
  have h := Loneliness.certified_value (ds := [2,5,9]) (r := 3/7)
    (cs := exampleCover) (t := 2/7) (ks := [0,1,2])
    (by norm_num [exampleCover, Loneliness.Segment.Valid])
    (by norm_num [exampleCover, Loneliness.coversFrom])
    (by norm_num [Loneliness.LowerCertificate]) (by norm_num) (by norm_num)
  norm_num at h
  exact h

theorem example_two_five_nine_density :
    Loneliness.Packing.density [2,5,9] = (3/7 : ℝ) := by
  have hd : ∀ i : Fin 3, 0 < (![2,5,9] : Fin 3 → ℕ) i := by
    intro i
    fin_cases i <;> norm_num
  have h := density_eq_value (![2,5,9] : Fin 3 → ℕ) hd
  simpa [speeds, example_two_five_nine_value] using h

def exampleCenters : Set ℤ := {n | n % 7 = 0 ∨ n % 7 = 1 ∨ n % 7 = 4}

theorem exampleCenters_eq_window :
    exampleCenters = NonmixedGap.modularWindow 7 2 3 := by
  ext n
  change n % 7 = 0 ∨ n % 7 = 1 ∨ n % 7 = 4 ↔ (2*n) % 7 < 3
  have hm : (2*n) % 7 = (2*(n%7)) % 7 := by
    simpa using (Int.mul_emod (2 : ℤ) n 7)
  rw [hm]
  have hn0 := Int.emod_nonneg n (by decide : (7 : ℤ) ≠ 0)
  have hn7 := Int.emod_lt_of_pos n (by decide : (0 : ℤ) < 7)
  interval_cases hn : n % 7 <;> norm_num

theorem example_two_five_nine_centers :
    Loneliness.Packing.Avoids [2,5,9] exampleCenters ∧
    NonmixedGap.IsPeriodic exampleCenters 7 ∧
    NonmixedGap.upperDensity exampleCenters = (3/7 : ℝ) := by
  rw [exampleCenters_eq_window]
  refine ⟨?_, NonmixedGap.window_periodic 7 2 3, ?_⟩
  · intro d hd t ht
    simp only [List.mem_cons, List.not_mem_nil, or_false] at hd
    rcases hd with rfl | rfl | rfl
    all_goals exact NonmixedGap.window_avoids_step (by norm_num) (by norm_num) (by norm_num) ht
  · exact NonmixedGap.window_upperDensity_of_gcd_dvd
      (by norm_num) (by norm_num) (by norm_num) (by decide)

end Haralambis
```

### `lean/Conjectures/LonelinessPackingLower.lean` (7.9 KB)

```lean
import Conjectures.LonelinessPacking
import Mathlib.Data.Finset.Max
import Mathlib.Algebra.Order.BigOperators.Group.List

/-! A greedy lower bound for the density of sets avoiding finitely many
positive differences. Repeating finite blocks with a gap gives actual
periodic avoiding sets; an Archimedean argument removes the gap loss. -/

namespace Loneliness.Packing

def NatAvoids (ds : List ℕ) (A : Finset ℕ) : Prop :=
  ∀ d ∈ ds, ∀ t ∈ A, t+d ∉ A

/-- Choosing the least remaining point removes at most one point for each
forbidden difference, in addition to the chosen point itself. -/
theorem greedy_finite (ds : List ℕ) (hpos : ∀ d ∈ ds, 0 < d) (S : Finset ℕ) :
    ∃ A : Finset ℕ, A ⊆ S ∧ NatAvoids ds A ∧ S.card ≤ (ds.length+1)*A.card := by
  classical
  induction S using Finset.strongInductionOn
  rename_i S ih
  rcases S.eq_empty_or_nonempty with rfl | hS
  · refine ⟨∅,by simp,?_,by simp⟩
    intro d hd t ht
    simp at ht
  · let m := S.min' hS
    let T := insert m (ds.toFinset.image (fun d => m+d))
    let S' := S \ T
    have hm : m ∈ S := Finset.min'_mem S hS
    have hmT : m ∈ T := Finset.mem_insert_self _ _
    have hsub : S' ⊆ S := Finset.sdiff_subset
    have hmnot : m ∉ S' := by
      intro hh
      exact (Finset.mem_sdiff.mp hh).2 hmT
    have hss : S' ⊂ S := Finset.ssubset_iff_subset_ne.mpr ⟨hsub,by
      intro he
      apply hmnot
      rw [he]
      exact hm⟩
    obtain ⟨B,hB,havoid,hcard⟩ := ih S' hss
    have hmB : m ∉ B := fun hh => hmnot (hB hh)
    have hT : T.card ≤ ds.length+1 := by
      calc
        T.card ≤ (ds.toFinset.image (fun d => m+d)).card+1 := Finset.card_insert_le _ _
        _ ≤ ds.toFinset.card+1 := Nat.add_le_add_right Finset.card_image_le 1
        _ ≤ ds.length+1 := Nat.add_le_add_right ds.toFinset_card_le 1
    have hcover : S ⊆ S' ∪ T := by
      intro t ht
      by_cases h : t ∈ T
      · exact Finset.mem_union_right _ h
      · exact Finset.mem_union_left _ (Finset.mem_sdiff.mpr ⟨ht,h⟩)
    have htotal : S.card ≤ S'.card+T.card :=
      (Finset.card_le_card hcover).trans (Finset.card_union_le S' T)
    refine ⟨insert m B,?_,?_,?_⟩
    · intro t ht
      rcases Finset.mem_insert.mp ht with rfl | ht
      · exact hm
      · exact hsub (hB ht)
    · intro d hd t ht htd
      have hdpos := hpos d hd
      rcases Finset.mem_insert.mp ht with rfl | ht
      · have hne : m+d ≠ m := by omega
        have hh : m+d ∈ B := (Finset.mem_insert.mp htd).resolve_left hne
        have hmem : m+d ∈ T := Finset.mem_insert_of_mem
          (Finset.mem_image.mpr ⟨d,List.mem_toFinset.mpr hd,rfl⟩)
        exact (Finset.mem_sdiff.mp (hB hh)).2 hmem
      · rcases Finset.mem_insert.mp htd with he | htd
        · have hmin : m ≤ t := Finset.min'_le S t (hsub (hB ht))
          omega
        · exact havoid d hd t ht htd
    · rw [Finset.card_insert_of_notMem hmB]
      nlinarith only [htotal,hT,hcard]

def repeatBlock (A : Finset ℕ) (P : ℕ) : Set ℤ :=
  {t | (t % (P : ℤ)).toNat ∈ A}

theorem repeatBlock_periodic (A : Finset ℕ) (P : ℕ) :
    NonmixedGap.IsPeriodic (repeatBlock A P) P := by
  intro t
  change ((t+(P : ℤ)) % P).toNat ∈ A ↔ (t % (P : ℤ)).toNat ∈ A
  simp

theorem repeatBlock_count (A : Finset ℕ) (P : ℕ) (_hP : 0 < P)
    (hA : ∀ a ∈ A, a < P) : NonmixedGap.count (repeatBlock A P) 0 P = A.card := by
  classical
  symm
  unfold NonmixedGap.count
  apply Finset.card_bij (fun (a : ℕ) _ => (a : ℤ))
  · intro a ha
    have haP : (a : ℤ) < P := by exact_mod_cast hA a ha
    apply NonmixedGap.mem_occupied.mpr
    refine ⟨by omega,haP,?_⟩
    change ((a : ℤ) % P).toNat ∈ A
    simpa only [Int.emod_eq_of_lt (by omega : (0 : ℤ) ≤ a) haP,Int.toNat_natCast] using ha
  · intro a ha b hb he
    exact_mod_cast he
  · intro t ht
    obtain ⟨ht0,htP,htA⟩ := NonmixedGap.mem_occupied.mp ht
    change (t % (P : ℤ)).toNat ∈ A at htA
    rw [Int.emod_eq_of_lt ht0 htP] at htA
    exact ⟨t.toNat,htA,by omega⟩

theorem repeatBlock_upperDensity (A : Finset ℕ) (P : ℕ) (hP : 0 < P)
    (hA : ∀ a ∈ A, a < P) :
    NonmixedGap.upperDensity (repeatBlock A P) = (A.card : ℝ)/P := by
  rw [NonmixedGap.periodic_upperDensity (by exact_mod_cast hP) (repeatBlock_periodic A P),
    repeatBlock_count A P hP hA]
  simp

/-- A gap as long as every forbidden difference prevents conflicts between
adjacent repetitions of a finite avoiding block. -/
theorem repeatBlock_avoids (ds : List ℕ) (A : Finset ℕ) (N M : ℕ) (hN : 0 < N)
    (hA : A ⊆ Finset.range N) (havoid : NatAvoids ds A)
    (hM : ∀ d ∈ ds, d ≤ M) : Avoids ds (repeatBlock A (N+M)) := by
  intro d hd t ht htd
  have hP : (0 : ℤ) < (N+M : ℕ) := by exact_mod_cast (by omega : 0 < N+M)
  have hr0 : 0 ≤ t % (N+M : ℕ) := Int.emod_nonneg _ (ne_of_gt hP)
  have hrN : (t % (N+M : ℕ)).toNat < N := Finset.mem_range.mp (hA ht)
  have hrI : ((t % (N+M : ℕ)).toNat : ℤ) = t % (N+M : ℕ) := by omega
  have hdM := hM d hd
  have hd0 : (0 : ℤ) ≤ d := by omega
  have hdP : (d : ℤ) < (N+M : ℕ) := by omega
  have hsum0 : 0 ≤ t % (N+M : ℕ)+(d : ℤ) := by omega
  have hsumP : t % (N+M : ℕ)+(d : ℤ) < (N+M : ℕ) := by omega
  have hmod : (t+(d : ℤ)) % (N+M : ℕ) = t % (N+M : ℕ)+(d : ℤ) := by
    rw [Int.add_emod,Int.emod_eq_of_lt hd0 hdP,Int.emod_eq_of_lt hsum0 hsumP]
  have hnat : ((t+(d : ℤ)) % (N+M : ℕ)).toNat = (t % (N+M : ℕ)).toNat+d := by
    rw [hmod,←hrI,←Nat.cast_add]
    simp only [Int.toNat_natCast]
  apply havoid d hd _ ht
  change ((t+(d : ℤ)) % (N+M : ℕ)).toNat ∈ A at htd
  rwa [hnat] at htd

/-- Each block length yields a periodic witness and hence this inequality
for the supremal density. -/
theorem finite_block_density_bound (ds : List ℕ) (hpos : ∀ d ∈ ds, 0 < d)
    (N : ℕ) (hN : 0 < N) :
    (N : ℝ) ≤ ((ds.length : ℝ)+1)*((N : ℝ)+ds.sum)*density ds := by
  obtain ⟨A,hA,havoid,hcard⟩ := greedy_finite ds hpos (Finset.range N)
  simp only [Finset.card_range] at hcard
  have hP : 0 < N+ds.sum := by omega
  have hAP : ∀ a ∈ A, a < N+ds.sum := by
    intro a ha
    have hh := Finset.mem_range.mp (hA ha)
    omega
  have hperiod := repeatBlock_avoids ds A N ds.sum hN hA havoid
    (fun d hd => List.le_sum_of_mem hd)
  have hdensity := upperDensity_le_density hperiod
  rw [repeatBlock_upperDensity A (N+ds.sum) hP hAP] at hdensity
  have hPR : (0 : ℝ) < (N : ℝ)+ds.sum := by exact_mod_cast hP
  simp only [Nat.cast_add] at hdensity
  have hcount : (A.card : ℝ) ≤ density ds*((N : ℝ)+ds.sum) :=
    (div_le_iff₀ hPR).mp hdensity
  have hcardR : (N : ℝ) ≤ ((ds.length : ℝ)+1)*(A.card : ℝ) := by
    exact_mod_cast hcard
  calc
    (N : ℝ) ≤ ((ds.length : ℝ)+1)*(A.card : ℝ) := hcardR
    _ ≤ ((ds.length : ℝ)+1)*(density ds*((N : ℝ)+ds.sum)) :=
      mul_le_mul_of_nonneg_left hcount (by positivity)
    _ = _ := by ring

/-- Every finite list of positive differences has an avoiding set density
supremum at least `1/(length+1)`. Repetitions in the list are allowed. -/
theorem one_div_length_add_one_le_density (ds : List ℕ) (hpos : ∀ d ∈ ds, 0 < d) :
    (1 : ℝ)/((ds.length : ℝ)+1) ≤ density ds := by
  let k : ℝ := (ds.length : ℝ)+1
  have hk : 0 < k := by dsimp [k]; positivity
  change 1/k ≤ density ds
  by_contra h
  have hlt : density ds < 1/k := lt_of_not_ge h
  let ε : ℝ := 1-k*density ds
  have hε : 0 < ε := by
    have hh := (lt_div_iff₀ hk).mp hlt
    dsimp [ε]
    nlinarith only [hh]
  let B : ℝ := k*(ds.sum : ℝ)*density ds
  obtain ⟨N,hN⟩ := exists_nat_gt (B/ε)
  have hlarge : B < ε*((N : ℝ)+1) := by
    have hn : B/ε < (N : ℝ)+1 := by linarith only [hN]
    have hh := (div_lt_iff₀ hε).mp hn
    nlinarith only [hh]
  have hbound := finite_block_density_bound ds hpos (N+1) (by omega)
  simp only [Nat.cast_add,Nat.cast_one] at hbound
  change (N : ℝ)+1 ≤ k*((N : ℝ)+1+ds.sum)*density ds at hbound
  dsimp [B,ε] at hlarge
  nlinarith only [hlarge,hbound]

end Loneliness.Packing
```

### `lean/Conjectures/LonelinessSmallRunner.lean` (5.2 KB)

```lean
import Conjectures.HaralambisTheorem
import Conjectures.LonelinessCoalescenceValue
import Conjectures.LonelinessPackingLower

/-! Haralambis's equality for one, two, or three distinct positive speeds,
and the passage from a packing-density bound to a lonely-runner bound.
Repeated entries pad shorter lists only when applying the equality theorem. -/

namespace Loneliness

namespace Packing

theorem avoids_iff_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) (A : Set ℤ) : Avoids ds A ↔ Avoids es A := by
  constructor
  · intro h d hd
    exact h d ((hmem d).mpr hd)
  · intro h d hd
    exact h d ((hmem d).mp hd)

theorem density_eq_of_mem {ds es : List ℕ}
    (hmem : ∀ d, d ∈ ds ↔ d ∈ es) : density ds = density es := by
  unfold density
  congr 1
  ext r
  constructor
  · rintro ⟨A, hA, hr⟩
    exact ⟨A, (avoids_iff_of_mem hmem A).mp hA, hr⟩
  · rintro ⟨A, hA, hr⟩
    exact ⟨A, (avoids_iff_of_mem hmem A).mpr hA, hr⟩

end Packing

namespace SmallRunner

theorem density_eq_value_of_mem_triple (ds : List ℕ) (d : Fin 3 → ℕ)
    (hd : ∀ i, 0 < d i) (hmem : ∀ a, a ∈ ds ↔ a ∈ Haralambis.speeds d) :
    Packing.density ds = value ds := by
  rw [Packing.density_eq_of_mem hmem, CriticalFamilies.value_eq_of_mem hmem]
  exact Haralambis.density_eq_value d hd

theorem density_eq_value_of_length_le_three (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) (hlen : ds.length ≤ 3) : Packing.density ds = value ds := by
  rcases ds with _ | ⟨a, ds⟩
  · exact False.elim (hne rfl)
  have ha : 0 < a := hpos a (by simp)
  rcases ds with _ | ⟨b, ds⟩
  · apply density_eq_value_of_mem_triple [a] ![a,a,a]
    · intro i
      fin_cases i <;> simpa using ha
    · intro v
      simp [Haralambis.speeds]
  have hb : 0 < b := hpos b (by simp)
  rcases ds with _ | ⟨c, ds⟩
  · apply density_eq_value_of_mem_triple [a,b] ![a,b,b]
    · intro i
      fin_cases i
      · simpa using ha
      · simpa using hb
      · simpa using hb
    · intro v
      simp [Haralambis.speeds]
  have hc : 0 < c := hpos c (by simp)
  have htail : ds = [] := by
    simp only [List.length_cons] at hlen
    have hz : ds.length = 0 := by omega
    exact List.length_eq_zero_iff.mp hz
  subst ds
  apply density_eq_value_of_mem_triple [a,b,c] ![a,b,c]
  · intro i
    fin_cases i
    · simpa using ha
    · simpa using hb
    · simpa using hc
  · intro v
    simp [Haralambis.speeds]

theorem lonelyRunnerBound_of_density_lower (m : ℕ) (hm : m ≤ 3)
    (hlower : ∀ ds : List ℕ, (∀ a ∈ ds, 0 < a) →
      (1 : ℝ) / ((ds.length : ℝ) + 1) ≤ Packing.density ds) :
    CoordinateSubspace.LonelyRunnerBound m := by
  intro ds hne _hnodup hlen hpos
  have h := hlower ds hpos
  rw [density_eq_value_of_length_le_three ds hne hpos (hlen.trans hm)] at h
  have hlenR : (ds.length : ℝ) ≤ (m : ℝ) := by exact_mod_cast hlen
  have hden : (ds.length : ℝ) + 1 ≤ (m : ℝ) + 1 := by linarith
  exact (one_div_le_one_div_of_le (by positivity) hden).trans h

theorem lonelyRunnerBound (m : ℕ) (hm : m ≤ 3) :
    CoordinateSubspace.LonelyRunnerBound m :=
  lonelyRunnerBound_of_density_lower m hm Packing.one_div_length_add_one_le_density

theorem value_ge_one_div_length_add_one (ds : List ℕ) (hne : ds ≠ [])
    (hpos : ∀ a ∈ ds, 0 < a) (hlen : ds.length ≤ 3) :
    (1 : ℝ) / ((ds.length : ℝ) + 1) ≤ value ds := by
  rw [← density_eq_value_of_length_le_three ds hne hpos hlen]
  exact Packing.one_div_length_add_one_le_density ds hpos

theorem subspace_value_lower {ι : Type*} [Fintype ι] [Nonempty ι]
    (E : Submodule ℚ (ι → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hcodim : Fintype.card ι - Module.finrank ℝ (CoordinateSubspace.realSpan E) + 1 ≤ 3) :
    (1 : ℝ) /
      ((Fintype.card ι - Module.finrank ℝ (CoordinateSubspace.realSpan E) + 1 : ℕ) + 1) ≤
      SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) :=
  CoordinateSubspace.coalescence_value_lower E hfree (lonelyRunnerBound _ hcodim)

theorem five_coordinate_dimension_three
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 3) :
    (1 / 4 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

theorem five_coordinate_dimension_four
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 4) :
    (1 / 3 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

theorem five_coordinate_dimension_five
    (E : Submodule ℚ (Fin 5 → ℚ))
    (hfree : CoordinateSubspace.CoordinateFree (CoordinateSubspace.realSpan E))
    (hdim : Module.finrank ℝ (CoordinateSubspace.realSpan E) = 5) :
    (1 / 2 : ℝ) ≤ SubspaceDensity.spaceValue (CoordinateSubspace.realSpan E) := by
  have h := subspace_value_lower E hfree (by simp [hdim])
  norm_num [hdim] at h
  exact h

end SmallRunner

end Loneliness
```

