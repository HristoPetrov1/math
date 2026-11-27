# 45. Fan–Tringali 幂幺半群长度集猜想

- **英文原名**: Fan–Tringali’s power-monoid length-set conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/fan-tringali-power-monoid-lengths/`
- **Matched Lean Files**: `lean/Conjectures/FanTringaliMonoid.lean`, `lean/Conjectures/FanTringaliMonoidBasic.lean`, `lean/Conjectures/FanTringaliNaturalSystem.lean`

---

## 文字说明与证明

### `README.md`

# Fan–Tringali’s power-monoid length-set conjecture

Lean verification is complete for the full original 2018 conjecture in both ordinary and restricted finitary power monoids of every Dedekind-finite monoid with infinitely many distinct positive powers. Lean also proves the exact reduced natural-number length system. The 18-module proof passed strict source builds, the complete declaration/axiom audit, and stock kernel replay. See the [full theorem and scope](LEAN.md), [statement review](LEAN_REVIEW.md), and [verification receipt](../../docs/verification/lean-fan-tringali-complete-20261124-162051/receipt.json). The written proof’s separate survey, multiplicity, and relative-cancellativity supplements remain unformalized.

**Proved.** Every nonempty finite subset of the integers at least two is a length set in the power monoids in the original conjecture. In the reduced setting, the same construction prescribes the multiplicity of each length.

A finite grid gadget makes all atomic factorizations correspond to the maximal cliques of a graph. Encoding the grid in a sufficiently large radix preserves the factorizations and their atom status.

- [Complete proof and transfers](PROOF.md)
- [Independent audit](AUDIT.md)
- [Exact graph gadget checker](check.py)
- [Discovery issue #414](https://github.com/1337isnot1337/solved-conjectures/issues/414)

### `PROOF.md`

# Fan–Tringali’s length-set conjecture

**Original statement (Fan–Tringali, Section 5).** If $H$ is a
Dedekind-finite monoid with an element of infinite order, then every
finite nonempty set of integers at least two occurs as a length set
in both its finitary power monoid (all finite nonempty subsets) and
its restricted finitary power monoid (such subsets meeting the
unit group). Here Dedekind-finite means that $ab=1$ implies $ba=1$.
The authors reduce the statement to the equality
```math
\mathscr L(\mathcal P_{\mathrm{fin},0}(\mathbb N_0))
=\{\{0\},\{1\}\}\;\cup\;\mathcal P_{\mathrm{fin}}(\mathbb N_{\ge2}).
```
The last term denotes the family of finite nonempty subsets.

**Result.** The equality holds, and so does the original quantified
statement. The same construction also proves Tringali’s 2026
survey Conjecture 5.1, for the *reduced* finitary power monoid of
every monoid with an element of infinite order, without a
Dedekind-finiteness hypothesis.

The construction gives more: for any finite nonempty multiset of
integers at least two, one can prescribe those lengths with those
multiplicities, counting factorizations up to permutation of their atom
factors. These realizations are also relatively cancellative in
Reinhart’s sense. We prove a graph realization statement from which
both conclusions follow.

## 1. Setting and the local gadget

For a nonnegative integer lattice, the reduced finitary power monoid
consists of its finite subsets containing zero, with sumset addition
and identity $\{0\}$. An atom is a nonidentity element that is not the
sum of two nonidentity elements. We use $+$ for sumsets, and write
$B_J=\sum_{i\in J}\{0,e_i\}$ for the Boolean box on a finite set
$J$ of coordinate indices. Set $B_\varnothing=\{0\}$.

Let $Y\subseteq\mathbb N_0^2$ be the nine occupied positions in this
array, with horizontal coordinate $x=0,1,2,3$ from left to right
and vertical coordinate $y=0,1,2,3$ from top to bottom:

```text
..##
.###
##..
##..
```

Here the auxiliary quotients need not contain zero. For either
coordinate $i$, there is a unique set $D_i$ such that
$Y=D_i+\{0,e_i\}$. All occupied runs in each row and column
have length two or three. A length-two run forces its only possible
domino start; in a length-three run the two endpoints force both
possible starts. Every legal domino lies within one run, proving
existence and uniqueness. But there is **no** $D$ with
$Y=D+B_{\{1,2\}}$: the occupied point $(1,1)$ lies in no
occupied unit square. The four candidate squares are blocked by,
respectively, one of $(0,0),(1,0),(0,1),(2,2)$.

## 2. Graph realization

Let $G$ be any finite simple graph on $[d]$, $d\ge1$.
We construct $X$ so that its unordered atomic factorizations
are in bijection with the maximal cliques of $G$, with length
$|J|+1$ for the clique $J$. A maximal clique is one that cannot
be enlarged, not necessarily a largest one.

Use $d$ ordinary coordinates and two extra coordinates $h,m$,
called height and marker. The height-zero part of $X$ is
$B_{[d]}\times\{(0,0)\}$. For each nonedge $\{a,b\}$ of
$G$, make a separate marker slice at height one. Put a copy of
$Y$ in ordinary coordinates $a,b$ and the entire
$\{0,1\}$ independently in each of the other ordinary coordinates.
The marker values can be the distinct integers $1,2,\ldots$.
If there are no nonedges, use a single upper slice containing the whole
Boolean box $B_{[d]}$. View each $B_J$ henceforth also as a set
at height and marker zero.

**Box-divisor lemma.** There is a set $C_J$ containing zero with
$X=B_J+C_J$ exactly when $J$ is a clique. When it exists,
$C_J$ is unique, with height-zero part $B_{[d]\setminus J}$.

Indeed, since $0\in B_J$, any candidate $C_J$ is a subset
of $X$. The sum with $B_J$ preserves height and marker, so
the individual slices can be treated independently. On the bottom
slice a coordinate of $J$ must be identically zero in the
quotient, since adding its coordinate unit must stay within the
Boolean box. Projection onto the remaining coordinates forces
$B_{[d]\setminus J}$.

In the slice for nonedge $\{a,b\}$, set
$K=J\cap\{a,b\}$. Each coordinate of $J\setminus K$ has
width one in the slice and must be zero in the quotient. After fixing
the coordinates outside $J\cup\{a,b\}$ to any binary values, the
remaining two-dimensional quotient must add to $Y$ with
$B_K$. If $K$ is empty, that quotient is $Y$; if
$|K|=1$, it is the unique domino quotient from Section 1; if
$|K|=2$, none exists. This proves the lemma, including uniqueness
across every slice. If there were no nonedges, the upper Boolean slice
is handled exactly like the bottom one.

**Atomic factorization lemma.** In every atomic factorization of
$X$, there is exactly one factor of positive height, since
coordinate maxima add under sumsets and the maximum height of
$X$ is one. All factors contain zero, so every height-zero
factor is contained in the bottom Boolean box and has marker zero.
Their product together with the height-zero part of the high factor
equals the bottom Boolean box.

In any sum of sets containing zero that equals a Boolean box, every
axis with width one must have a width-one contribution from exactly
one summand; all other summands have width zero on that axis. Thus
each summand is supported on its own set of axes, and projection of the
sum onto those axes forces that summand to be the full Boolean box on
them. Consequently every low atom is exactly $\{0,e_i\}$ for a
distinct ordinary axis $i$; conversely each such two-point set is
an atom. If the axes of the low atoms form $J$, the high factor is
$C_J$ by the box-divisor lemma.

For any clique $J$, this high quotient is an atom if and only if
$J$ is maximal. If $J\cup\{v\}$ is still a clique, uniqueness
gives $C_J=\{0,e_v\}+C_{J\cup\{v\}}$; both factors are
nonidentity. Conversely, in any decomposition of $C_J$ into
two nonidentity factors, just one has positive height. Their height-zero
parts sum to $B_{[d]\setminus J}$, so the low factor is a nonempty
coordinate box $B_I$ on axes outside $J$. Then $B_{J\cup I}$
divides $X$, contradicting maximality. This proves the asserted
bijection, since the low factors and the high quotient for each
maximal clique are all uniquely determined.

**Relative cancellativity.** Every binary decomposition of $X$
has one low factor $B_J$ and one high factor $C_J$, where $J$
is a clique; the low factor can be the identity. The box-divisor lemma
gives $C_J$ from $B_J$, while the height-zero part of $C_J$
gives $J$. Thus either summand determines the other. This is
precisely the implication $X=A+B=A+C\Longrightarrow B=C$
called relative cancellativity by Reinhart.

## 3. Transfer to one coordinate and apply

Let $M$ be an upper bound on every coordinate of every point of
$X$, and choose an integer $b>2M$. Encode lattice points by
$\phi(x)=\sum_{i=0}^{d+1}x_i b^i$, using any fixed order of the
coordinates. Every binary decomposition of $\phi(Z)$, for a
subset $Z\subseteq X$ containing zero, lifts uniquely to a
decomposition of $Z$: both factors in one dimension contain zero
and hence are subsets of $\phi(Z)$; after lifting them as sets,
their pairwise sums have coordinates at most $2M<b$. There are
no carries, and equality of encoded points means equality of their
coordinate vectors. Conversely a lattice decomposition maps down
by additivity. All factors and intermediate partial sums in a
factorization are themselves subsets of the original element, because
all other summands contain zero. Applying the binary observation
repeatedly preserves all factorizations and their atomicity.

Given a finite nonempty list $\ell_1,\ldots,\ell_s$ with each
$\ell_i\ge2$, let $G$ be the disjoint union of complete
graphs of orders $\ell_1-1,\ldots,\ell_s-1$. Its maximal
cliques are precisely those components, including any isolated
one-vertex components. The construction yields exactly one atomic
factorization for each list occurrence, and its length is
$\ell_i$. Taking lists without repetitions gives the conjectured
length sets. The sets $\{0\}$ and $\{1\}$ are supplied by the
identity and a two-element atom, and no other possibilities occur
outside the finite nonempty subsets of integers at least two:
every nonidentity set factors into atoms by induction on its maximum,
and each nonidentity factor contributes at least one to the maximum.

Finally, Fan–Tringali’s Theorem 3.8 and Proposition 3.2(iii)
(Theorem 4.11(i) in combined form) embed the reduced
$\mathbb N_0$ system of length sets into the systems for both
finitary power monoids in their conjecture, over every Dedekind-finite
non-torsion monoid. Thus the proof resolves their full statement, not
just numerical monoids.

For the survey formulation, if $u$ has infinite order in $H$,
then $n\mapsto u^n$ embeds $\mathbb N_0$ in $H$. Any factor
of the image of a set containing zero, in the reduced power monoid
of $H$, is a subset of that image because the other factors contain
the identity. So every such factor lies in the copy of
$\mathbb N_0$, and factorizations lift faithfully there. This
also transfers the multiplicity assertion to those reduced monoids. In the copied divisors, mutual divisibility is equality by containment, and a nonidentity summand increases the maximum exponent, so the survey’s irreducibles agree here with atoms.

## Sources and priority

- Y. Fan and S. Tringali, [*Power monoids: A bridge between
  factorization theory and arithmetic combinatorics*](https://doi.org/10.1016/j.jalgebra.2018.07.010),
  J. Algebra 512 (2018), 252–294, [Section 5 and Theorem 4.11(i) in
  the authors’ copy](https://imsc.uni-graz.at/tringali/docs/Fan%26Tringali_-_PMs.pdf).
- A. Reinhart, [*On the system of length sets of power
  monoids*](https://doi.org/10.4064/aa251028-7-7), Acta Arith. 224
  (2026), 363–386, [arXiv:2508.10209v2](https://arxiv.org/html/2508.10209v2).
  This work obtained all two-element length sets, an additive closure
  result for particular systems, and certain intervals; see its
  introduction for the distinction from the full conjecture.
- P.-Y. Bienvenu and A. Geroldinger, [*On algebraic properties of power
  monoids of numerical monoids*](https://d-nb.info/1354323661/34),
  Israel J. Math. 265 (2025), 867–900, Conjecture 1.1, states the
  numerical-monoid form.
- S. Tringali, [*Power monoids and their arithmetic: a survey*,
  Conjecture 5.1](https://arxiv.org/html/2602.15754v3#Thmconjecture1),
  arXiv:2602.15754v3, May 2026, records the still-open reduced
  formulation and explains the transfer to every non-torsion monoid.

Searches through these sources, the author-maintained
[power-semigroup bibliography](https://salvo-tringali.github.io/home/biblio-on-power-semigroups.html),
and exact-title and construction-related queries through November 24,
2026 did not identify a prior full resolution. This records the search,
not a guarantee of priority.

### `LEAN.md`

# Fan–Tringali’s power-monoid length-set conjecture

## Complete formalized statement

The original conjecture in Section 5 of Yushuang Fan and Salvatore Tringali, *Power monoids: A bridge between factorization theory and arithmetic combinatorics*, Journal of Algebra 512 (2018), 252–294, is completely formalized. For every Dedekind-finite monoid containing an element with infinitely many distinct positive powers, and every finite nonempty set of integers at least two, one actual finite subset realizes exactly that set of atomic factorization lengths in both the ordinary and restricted finitary power monoids.

The endpoint is [`FanTringali.finite_spectrum_power_monoids`](../../lean/Conjectures/FanTringaliMonoid.lean):

**Lean excerpt**

```lean
variable {H : Type*} [Monoid H] [DecidableEq H]
  [IsDedekindFiniteMonoid H]

theorem finite_spectrum_power_monoids
    (hH : ∃ u : H, HasInfinitePowers u)
    (S : Finset ℕ) (hS : S.Nonempty) (hmin : ∀ n ∈ S, 2 ≤ n) :
    ∃ X : Finset H, X.Nonempty ∧ MeetsUnits X ∧
      PowerLengths X = (S : Set ℕ) ∧
      RestrictedLengths X = (S : Set ℕ)
```

`H` need not be commutative, cancellative, finite, or a group. Decidable equality is a classical representation of finite subsets, not an extra mathematical restriction. Dedekind-finiteness has its source meaning: a product equal to the identity in one order is also the identity in the reverse order.

[`HasInfinitePowers`](../../lean/Conjectures/FanTringaliMonoidBasic.lean) means that the range of `n ↦ u^(n+1)` is infinite. This matches the authors’ definition of non-torsion on printed page 4. A group-style condition that no positive power equals the identity would not suffice in a general monoid; no such substitution is made. Injectivity of the full natural-number power map is proved from the source hypothesis.

`PowerAtom`, `RestrictedAtom`, `PowerLengths`, and `RestrictedLengths` use the actual pointwise product of finite subsets and finite lists of atoms. The restricted monoid consists of the finite subsets meeting the unit group. The ordinary atom definition is proved equivalent to the nonempty finite-subset definition, and restricted/full atom and length equivalence is proved using Dedekind-finite divisor closure. Section 2.1.1 and Remark 2.3 of the primary source assign length zero only to the identity; other units have empty length sets. The literal finite-list convention matches this source convention.

## Exact reduced natural-number system

[`FanTringali.natural_length_system`](../../lean/Conjectures/FanTringaliNaturalSystem.lean) proves the complete system of atomic length sets of finite subsets of the nonnegative integers containing zero:

```math
\mathscr L(\mathcal P_{\mathrm{fin},0}(\mathbb N_0))
=\{\{0\},\{1\}\}\;\cup\;\mathcal P_{\mathrm{fin}}(\mathbb N_{\ge2}).
```

Here the last term consists of finite nonempty subsets. The proof includes the converse: every nonidentity set has an atomic factorization by induction on its maximum, and every atomic factorization length is bounded by that maximum. The identity and atom cases give exactly the two exceptional singleton length sets.

## Argument and source mapping

The construction is the existing repository [proof](PROOF.md), originally committed by Cinna Davis in [`0d5b985640ecc020f8b99b6e3b1ebc2d8a7fbbe4`](https://github.com/1337isnot1337/solved-conjectures/commit/0d5b985640ecc020f8b99b6e3b1ebc2d8a7fbbe4). The original proposers and the transfer arguments are Fan and Tringali; see their [authors’ PDF](https://imsc.uni-graz.at/tringali/docs/Fan%26Tringali_-_PMs.pdf), Proposition 3.2(iii), Theorem 3.8, Theorem 4.11(i), and Section 5. These transfers are proved in Lean; none is an unformalized hypothesis.

| Part | Modules and checked content |
| :--- | :--- |
| Reduced finite-set foundations | `FanTringaliBasic`: literal atoms/lengths and all Boolean-box divisors and factorizations. |
| Arbitrary finite graph construction | `FanTringaliGadget`, `Slices`, `Products`, `Coordinates`, `Stack`, `Graph`, `Factorizations`, `GraphLengths`: every graph quotient, uniqueness, all atom factorizations, and the exact maximal-clique length set. |
| Prescribed spectra | `FanTringaliBlocks`: disjoint cliques of arbitrary positive sizes, realizing every requested finite nonempty spectrum. |
| One-coordinate transfer | `FanTringaliRadix`, `RadixTransfer`, `Natural`: every binary divisor and every atomic factorization lifts through the no-carry encoding, in both directions. |
| Complete reduced system | `FanTringaliNaturalSystem`: atomicity, finiteness, and the converse classification. |
| Original general monoids | `FanTringaliMonoidBasic`, `MonoidNormalization`, `MonoidTransfer`, `Monoid`: noncommutative unit normalization, atom reflection/preservation, complete length-set equality, and both source power monoids. |

The finite nine-point gadget uses ordinary kernel-checked `decide`, with a proved reduction covering every possible finite quotient. It is a component of the general theorem. The graph construction always includes one full Boolean upper slice at marker zero; its proved quotient theorem shows this harmless padding adds no restriction, including when nonedges are present. The radix argument controls every possible divisor, not merely the displayed factorizations. The monoid normalization preserves the ordered product and length without assuming ambient commutativity.

## Verification and reproduction

All 18 frozen modules passed fresh Lean 4.35.0 compilation with warnings as errors, the repository all-owned/private transitive axiom audit, and stock `leanchecker` replay. The combined source checkpoint audited 432 declarations, including 350 theorems and three private declarations, and required 28 named endpoints. Only `propext`, `Classical.choice`, and `Quot.sound` are allowed. No `sorry`, `admit`, project-specific axiom, or native-computation axiom is accepted.

The [complete receipt](../../docs/verification/lean-fan-tringali-complete-20261124-162051/receipt.json) records exact source and control hashes, compiler/checker hashes, logs, declaration inventory, and the exact replayed module set. The [original combined checkpoint](../../docs/verification/lean-fan-tringali-complete-20261124-162051/checkpoint-004/receipt.json) is retained. The [statement and argument review](LEAN_REVIEW.md) separates author audits from the independent review of the monoid transfer.

From a complete pinned dependency installation, run:

```sh
cd lean
lake env python3 ../scripts/verify_fan_tringali.py
```

The [dedicated workflow](../../.github/workflows/lean-fan-tringali.yml) performs this same scoped gate. The modules and endpoints are also registered in the aggregate `scripts/verify_lean.sh` gate. Scoped success does not assert an aggregate repository pass: the local full-script attempt encounters missing dependency archive artifacts in the read-only shared Mathlib cache, tracked in [#563](https://github.com/1337isnot1337/solved-conjectures/issues/563). Hosted verification and live deployment are reported separately in [#414](https://github.com/1337isnot1337/solved-conjectures/issues/414) and the publication PR.

## Scope limits and attribution

The original 2018 conjecture and the exact reduced natural-number system are complete. The separate 2026 survey formulation using irreducibles without Dedekind-finiteness, prescribed unordered factorization multiplicities, and relative cancellativity remain unformalized supplements to the written proof. Their absence does not weaken the original quantified endpoint, and they are not counted as additional results.

The existing [source and priority record](PROOF.md#sources-and-priority) and [written-proof audit](AUDIT.md) remain in force. They credit earlier partial results and state the limits of the bounded prior-resolution search. This formalization does not establish mathematical priority or external refereeing. The campaign counts this existing entry once; the 18 supporting modules, both power monoids, and the reduced-system identity are not separate conjectures.

The earlier [two-module](https://github.com/1337isnot1337/solved-conjectures/blob/028c169ae5692b6703a23ae7f72ba9d8a92e45df/docs/verification/lean-fan-tringali-20261124-162051/receipt.json) and [nine-module](https://github.com/1337isnot1337/solved-conjectures/blob/ef2b97121a841042caf0747de3104e32465de38b/docs/verification/lean-fan-tringali-graph-20261124-162051/receipt.json) receipts remain historical partial checkpoints on the research branch. The complete receipt supersedes their scope limitations.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/FanTringaliMonoid.lean` (2.0 KB)

```lean
import Conjectures.FanTringaliNatural
import Conjectures.FanTringaliMonoidTransfer

/-!
# Fan–Tringali's length-set conjecture

The original conjecture in §5 of Yushuang Fan and Salvatore Tringali,
*Power monoids: A bridge between factorization theory and arithmetic
combinatorics*, J. Algebra 512 (2018), 252–294.

The graph construction and no-carry encoding follow the existing recorded
argument in `results/fan-tringali-power-monoid-lengths/PROOF.md`, committed by
Cinna Davis in `0d5b985640ecc020f8b99b6e3b1ebc2d8a7fbbe4`. The transfer
to arbitrary noncommutative Dedekind-finite monoids is proved in
`FanTringaliMonoidBasic`, `FanTringaliMonoidNormalization`, and
`FanTringaliMonoidTransfer`, following the original authors' Proposition
3.2(iii) and Theorem 3.8. No unformalized transfer theorem is a hypothesis.

“Non-torsion” has exactly the original positive-power-set meaning. The same
actual finite set realizes the prescribed length set in both the ordinary
and restricted finitary power monoids. No assertion about prescribed
factorization multiplicities or the separate survey supplement is made.
-/

open scoped Pointwise

namespace FanTringali

variable {H : Type*} [Monoid H] [DecidableEq H] [IsDedekindFiniteMonoid H]

/-- The original fully quantified realization, for both power monoids of every
Dedekind-finite monoid with an infinite positive-power orbit. -/
theorem finite_spectrum_power_monoids (hH : ∃ u : H, HasInfinitePowers u)
    (S : Finset ℕ) (hS : S.Nonempty) (hmin : ∀ n ∈ S, 2 ≤ n) :
    ∃ X : Finset H, X.Nonempty ∧ MeetsUnits X ∧
      PowerLengths X = (S : Set ℕ) ∧ RestrictedLengths X = (S : Set ℕ) := by
  obtain ⟨u, hu⟩ := hH
  obtain ⟨A, hA, hLengths⟩ := finite_spectrum_nat S hS hmin
  have hOne := powerImage_one_mem u hA
  have hinj := pow_injective_of_infinitePowers hu
  refine ⟨powerImage u A, ⟨1, hOne⟩, ⟨1, hOne, isUnit_one⟩, ?_, ?_⟩
  · exact (powerLengths_powerImage u hinj hA).trans hLengths
  · exact (restrictedLengths_powerImage u hinj hA).trans hLengths

end FanTringali
```

### `lean/Conjectures/FanTringaliMonoidBasic.lean` (8.0 KB)

```lean
import Conjectures.FanTringaliBasic
import Mathlib.Algebra.Group.Irreducible.Lemmas
import Mathlib.Data.Set.Finite.Basic

/-!
# Fan–Tringali's length-set conjecture

The ordinary and restricted finitary power monoids of an arbitrary monoid.
The definitions follow Fan and Tringali, *Power monoids: A bridge between
factorization theory and arithmetic combinatorics* (2018), §§2.1.1 and 3.
In particular, “infinite order” means infinitely many distinct positive
powers, not merely the absence of a positive power equal to the identity.
The latter is weaker in a monoid without cancellation.

The length predicates also retain the authors' exact convention: only the
identity has an empty-word factorization; nonidentity units have no lengths
(Lemma 2.2(iii) and Remark 2.3). They do not silently substitute the different
convention that assigns length zero to every unit.

This file proves the finite-set unit and divisor facts used in Proposition
3.2(iii). The normalization and transfer in Theorem 3.8 are proved in the
subsequent modules; no published transfer theorem is assumed.
-/

open scoped Pointwise

namespace FanTringali

section Monoid

variable {H : Type*} [Monoid H] [DecidableEq H]

/-- The source's positive-power definition of infinite order. -/
def HasInfinitePowers (u : H) : Prop :=
  Set.Infinite (Set.range fun n : ℕ => u ^ (n + 1))

/-- An atom of the ordinary finitary power monoid. -/
def PowerAtom (A : Finset H) : Prop := A.Nonempty ∧ Irreducible A

/-- The restricted power monoid consists of finite sets meeting the unit group. -/
def MeetsUnits (A : Finset H) : Prop := ∃ a ∈ A, IsUnit a

/-- The source's atom predicate when factors must meet the unit group. -/
def RestrictedAtom (A : Finset H) : Prop :=
  MeetsUnits A ∧ ¬IsUnit A ∧
    ∀ B C : Finset H, MeetsUnits B → MeetsUnits C →
      A = B * C → IsUnit B ∨ IsUnit C

/-- Literal word lengths of atomic factorizations in the ordinary power monoid. -/
def PowerLengths (A : Finset H) : Set ℕ :=
  {n | ∃ L : List (Finset H), (∀ B ∈ L, PowerAtom B) ∧ L.prod = A ∧ L.length = n}

/-- Literal word lengths of atomic factorizations in the restricted power monoid. -/
def RestrictedLengths (A : Finset H) : Set ℕ :=
  {n | ∃ L : List (Finset H), (∀ B ∈ L, RestrictedAtom B) ∧ L.prod = A ∧ L.length = n}

theorem powerAtom_iff {A : Finset H} : PowerAtom A ↔
    A.Nonempty ∧ ¬IsUnit A ∧
      ∀ B C : Finset H, B.Nonempty → C.Nonempty →
        A = B * C → IsUnit B ∨ IsUnit C := by
  constructor
  · rintro ⟨hA, h⟩
    exact ⟨hA, h.not_isUnit, fun _ _ _ _ he => h.isUnit_or_isUnit he⟩
  · rintro ⟨hA, hu, hf⟩
    refine ⟨hA, hu, ?_⟩
    intro B C he
    have hBC : (B * C).Nonempty := he ▸ hA
    exact hf B C (Finset.mul_nonempty.mp hBC).1 (Finset.mul_nonempty.mp hBC).2 he

theorem one_mem_mul {A B : Finset H} (hA : 1 ∈ A) (hB : 1 ∈ B) :
    1 ∈ A * B := by
  simpa using Finset.mul_mem_mul hA hB

theorem one_mem_list_prod {L : List (Finset H)} (hL : ∀ A ∈ L, 1 ∈ A) :
    1 ∈ L.prod := by
  induction L with
  | nil => simp
  | cons A L ih =>
    exact one_mem_mul (hL A (by simp)) (ih fun B hB => hL B (by simp [hB]))

theorem subset_mul_left_of_one {A B : Finset H} (hB : 1 ∈ B) : A ⊆ A * B := by
  intro x hx
  exact Finset.mem_mul.mpr ⟨x, hx, 1, hB, mul_one x⟩

theorem subset_mul_right_of_one {A B : Finset H} (hA : 1 ∈ A) : B ⊆ A * B := by
  intro x hx
  exact Finset.mem_mul.mpr ⟨1, hA, x, hx, one_mul x⟩

/-- Among sets containing the identity, only the identity singleton is a unit. -/
theorem finset_unit_eq_one {A : Finset H} (hA : 1 ∈ A) (hu : IsUnit A) : A = 1 := by
  obtain ⟨B, hAB, _⟩ := isUnit_iff_exists.mp hu
  have hmem : (1 : H) ∈ A * B := by rw [hAB]; simp
  obtain ⟨a, ha, b, hb, _⟩ := Finset.mem_mul.mp hmem
  have hb1 : b = 1 := by
    apply Finset.mem_one.mp
    rw [← hAB]
    simpa using Finset.mul_mem_mul hA hb
  apply Finset.Subset.antisymm
  · intro x hx
    apply Finset.mem_one.mpr
    have hxb : x * b ∈ A * B := Finset.mul_mem_mul hx hb
    rw [hAB, hb1, mul_one] at hxb
    exact Finset.mem_one.mp hxb
  · exact Finset.one_subset.mpr hA

/-- Infinitely many positive powers force injectivity even without cancellation. -/
theorem pow_injective_of_infinitePowers {u : H} (hu : HasInfinitePowers u) :
    Function.Injective (fun n : ℕ => u ^ n) := by
  have impossible (a b : ℕ) (hab : a < b) (he : u ^ a = u ^ b) : False := by
    have reduce : ∀ n : ℕ, ∃ k < b, u ^ n = u ^ k := by
      intro n
      induction n using Nat.strong_induction_on with
      | h n ih =>
        by_cases hn : n < b
        · exact ⟨n, hn, rfl⟩
        · have hm : a + (n - b) < n := by omega
          obtain ⟨k, hk, hpow⟩ := ih (a + (n - b)) hm
          refine ⟨k, hk, ?_⟩
          calc
            u ^ n = u ^ (b + (n - b)) := by congr 1; omega
            _ = u ^ b * u ^ (n - b) := pow_add _ _ _
            _ = u ^ a * u ^ (n - b) := by rw [← he]
            _ = u ^ (a + (n - b)) := (pow_add _ _ _).symm
            _ = u ^ k := hpow
    apply hu
    apply ((Finset.range b).image fun k => u ^ k).finite_toSet.subset
    rintro x ⟨n, rfl⟩
    obtain ⟨k, hk, heq⟩ := reduce (n + 1)
    exact Finset.mem_image.mpr ⟨k, Finset.mem_range.mpr hk, heq.symm⟩
  intro a b he
  by_contra hne
  rcases lt_or_gt_of_ne hne with h | h
  · exact impossible a b h he
  · exact impossible b a h he.symm

section DedekindFinite

variable [IsDedekindFiniteMonoid H]

/-- The units are precisely the singleton sets whose point is a unit. -/
theorem finset_isUnit_iff {A : Finset H} :
    IsUnit A ↔ ∃ a : H, A = {a} ∧ IsUnit a := by
  constructor
  · intro hA
    obtain ⟨B, hAB, _⟩ := isUnit_iff_exists.mp hA
    have hmem : (1 : H) ∈ A * B := by rw [hAB]; simp
    obtain ⟨a, ha, b, hb, hab⟩ := Finset.mem_mul.mp hmem
    have hbu : IsUnit b := IsUnit.of_mul_eq_one_right a hab
    refine ⟨a, ?_, IsUnit.of_mul_eq_one b hab⟩
    apply Finset.eq_singleton_iff_unique_mem.mpr
    refine ⟨ha, fun x hx => ?_⟩
    apply hbu.mul_right_cancel
    have hxb : x * b ∈ A * B := Finset.mul_mem_mul hx hb
    have hx1 : x * b = 1 := Finset.mem_one.mp (hAB ▸ hxb)
    exact hx1.trans hab.symm
  · rintro ⟨a, rfl, ha⟩
    exact ha.finset

theorem meetsUnits_mul_iff {A B : Finset H} :
    MeetsUnits (A * B) ↔ MeetsUnits A ∧ MeetsUnits B := by
  constructor
  · rintro ⟨x, hx, hu⟩
    obtain ⟨a, ha, b, hb, rfl⟩ := Finset.mem_mul.mp hx
    exact ⟨⟨a, ha, isUnit_of_mul_isUnit_left hu⟩,
      ⟨b, hb, isUnit_of_mul_isUnit_right hu⟩⟩
  · rintro ⟨⟨a, ha, hua⟩, ⟨b, hb, hub⟩⟩
    exact ⟨a * b, Finset.mul_mem_mul ha hb, hua.mul hub⟩

theorem restrictedAtom_iff {A : Finset H} (hA : MeetsUnits A) :
    RestrictedAtom A ↔ PowerAtom A := by
  constructor
  · rintro ⟨_, hu, hf⟩
    refine ⟨⟨hA.choose, hA.choose_spec.1⟩, hu, ?_⟩
    intro B C he
    have hBC := meetsUnits_mul_iff.mp (he ▸ hA)
    exact hf B C hBC.1 hBC.2 he
  · rintro ⟨_, h⟩
    exact ⟨hA, h.not_isUnit, fun _ _ _ _ he => h.isUnit_or_isUnit he⟩

theorem meetsUnits_of_mem_list {L : List (Finset H)} (hL : MeetsUnits L.prod) :
    ∀ A ∈ L, MeetsUnits A := by
  induction L with
  | nil => simp
  | cons B L ih =>
    have hBL : MeetsUnits B ∧ MeetsUnits L.prod := meetsUnits_mul_iff.mp hL
    intro A hA
    rcases List.mem_cons.mp hA with rfl | hA
    · exact hBL.1
    · exact ih hBL.2 A hA

/-- Proposition 3.2(iii), at the level of the actual length set of each element. -/
theorem restrictedLengths_eq_powerLengths {A : Finset H} (hA : MeetsUnits A) :
    RestrictedLengths A = PowerLengths A := by
  ext n
  constructor
  · rintro ⟨L, hL, hprod, hlen⟩
    refine ⟨L, ?_, hprod, hlen⟩
    intro B hB
    exact (restrictedAtom_iff (hL B hB).1).mp (hL B hB)
  · rintro ⟨L, hL, hprod, hlen⟩
    have hunit : MeetsUnits L.prod := hprod.symm ▸ hA
    refine ⟨L, ?_, hprod, hlen⟩
    intro B hB
    exact (restrictedAtom_iff (meetsUnits_of_mem_list hunit B hB)).mpr (hL B hB)

end DedekindFinite
end Monoid
end FanTringali
```

### `lean/Conjectures/FanTringaliNaturalSystem.lean` (8.3 KB)

```lean
import Conjectures.FanTringaliNatural

/-!
# Fan–Tringali's power-monoid length-set conjecture: the complete natural system

Every finite subset of `ℕ` containing zero has a nonempty finite atomic length
set. Its length set is `{0}`, `{1}`, or a finite nonempty subset of `{2,3,...}`.
Together with the construction, this identifies the complete system of lengths.
-/

open scoped Pointwise

namespace FanTringali

def degree (A : Finset ℕ) : ℕ := A.sup id

@[simp] theorem degree_zero : degree (0 : Finset ℕ) = 0 := by
  simp [degree]

theorem le_degree {A : Finset ℕ} {a : ℕ} (ha : a ∈ A) : a ≤ degree A :=
  Finset.le_sup (f := id) ha

theorem degree_mem {A : Finset ℕ} (hA : 0 ∈ A) : degree A ∈ A := by
  obtain ⟨a,ha,he⟩ := Finset.exists_mem_eq_sup A ⟨0,hA⟩ id
  change degree A = a at he
  rw [he]
  exact ha

theorem degree_eq_zero_iff {A : Finset ℕ} (hA : 0 ∈ A) : degree A=0 ↔ A=0 := by
  constructor
  · intro hDegree
    ext a
    constructor
    · intro ha
      apply Finset.mem_zero.mpr
      have hle := le_degree ha
      omega
    · intro ha
      have ha₀ := Finset.mem_zero.mp ha
      exact ha₀ ▸ hA
  · rintro rfl
    exact degree_zero

theorem degree_add {A B : Finset ℕ} (hA : 0 ∈ A) (hB : 0 ∈ B) :
    degree (A+B) = degree A + degree B := by
  apply Nat.le_antisymm
  · apply Finset.sup_le_iff.mpr
    intro z hz
    obtain ⟨a,ha,b,hb,rfl⟩ := Finset.mem_add.mp hz
    exact Nat.add_le_add (le_degree ha) (le_degree hb)
  · exact le_degree (Finset.add_mem_add (degree_mem hA) (degree_mem hB))

theorem atom_degree_pos {A : Finset ℕ} (hA : Atom A) : 0 < degree A := by
  have hne : degree A ≠ 0 := fun h => hA.2.1 ((degree_eq_zero_iff hA.1).mp h)
  omega

theorem atomic_length_le_degree (L : List (Finset ℕ)) (hAtom : ∀ A ∈ L, Atom A) :
    L.length ≤ degree L.sum := by
  induction L with
  | nil => simp
  | cons A L ih =>
    have hA := hAtom A List.mem_cons_self
    have hL : ∀ B ∈ L, Atom B := fun B hB => hAtom B (List.mem_cons_of_mem _ hB)
    have hL₀ := zero_mem_list_sum (fun B hB => (hL B hB).1)
    rw [List.length_cons, List.sum_cons, degree_add hA.1 hL₀]
    have hApos := atom_degree_pos hA
    have hIH := ih hL
    omega

theorem nat_lengths_finite (X : Finset ℕ) : (Lengths X).Finite := by
  apply (Finset.finite_toSet (Finset.range (degree X+1))).subset
  intro n hn
  obtain ⟨L,hAtom,hSum,hLen⟩ := hn
  have hBound := atomic_length_le_degree L hAtom
  rw [hSum,hLen] at hBound
  exact Finset.mem_range.mpr (by omega)

/-- Strong induction on the maximum proves atomicity; both proper nonzero
factors have strictly smaller maximum. -/
theorem nat_has_atomic_factorization (X : Finset ℕ) (hX : 0 ∈ X) :
    ∃ L : List (Finset ℕ), (∀ A ∈ L, Atom A) ∧ L.sum=X := by
  have hMain : ∀ d, ∀ Y : Finset ℕ, degree Y=d → 0 ∈ Y →
      ∃ L : List (Finset ℕ), (∀ A ∈ L, Atom A) ∧ L.sum=Y := by
    intro d
    induction d using Nat.strong_induction_on with
    | h d ih =>
      intro Y hDegree hY
      by_cases hZero : Y=0
      · exact ⟨[], by simp, by simpa only [List.sum_nil] using hZero.symm⟩
      · by_cases hAtom : Atom Y
        · refine ⟨[Y], ?_, by simp⟩
          intro A hA
          have hAY : A=Y := List.mem_singleton.mp hA
          exact hAY ▸ hAtom
        · have hFactor : ¬(∀ A B : Finset ℕ, 0 ∈ A → 0 ∈ B → A+B=Y → A=0 ∨ B=0) :=
            fun h => hAtom ⟨hY,hZero,h⟩
          simp only [not_forall, not_or] at hFactor
          obtain ⟨A,B,hA,hB,hAB,hAne,hBne⟩ := hFactor
          have hApos : 0 < degree A := by
            have hne := (degree_eq_zero_iff hA).not.mpr hAne
            omega
          have hBpos : 0 < degree B := by
            have hne := (degree_eq_zero_iff hB).not.mpr hBne
            omega
          have hDegrees : degree A + degree B = d := by rw [← degree_add hA hB,hAB,hDegree]
          obtain ⟨LA,hLA,hLASum⟩ := ih (degree A) (by omega) A rfl hA
          obtain ⟨LB,hLB,hLBSum⟩ := ih (degree B) (by omega) B rfl hB
          refine ⟨LA++LB, ?_, ?_⟩
          · intro C hC
            rcases List.mem_append.mp hC with hC | hC
            · exact hLA C hC
            · exact hLB C hC
          · rw [List.sum_append,hLASum,hLBSum,hAB]
  exact hMain (degree X) X rfl hX

theorem nat_lengths_nonempty (X : Finset ℕ) (hX : 0 ∈ X) : (Lengths X).Nonempty := by
  obtain ⟨L,hAtom,hSum⟩ := nat_has_atomic_factorization X hX
  exact ⟨L.length,L,hAtom,hSum,rfl⟩

@[simp] theorem zero_mem_lengths_iff (X : Finset ℕ) : 0 ∈ Lengths X ↔ X=0 := by
  constructor
  · rintro ⟨L,_,hSum,hLen⟩
    have hL : L=[] := List.length_eq_zero_iff.mp hLen
    simpa only [hL,List.sum_nil] using hSum.symm
  · rintro rfl
    exact ⟨[],by simp,rfl,rfl⟩

@[simp] theorem one_mem_lengths_iff (X : Finset ℕ) : 1 ∈ Lengths X ↔ Atom X := by
  constructor
  · rintro ⟨L,hAtom,hSum,hLen⟩
    obtain ⟨A,rfl⟩ := List.length_eq_one_iff.mp hLen
    have hAX : A=X := by simpa using hSum
    exact hAX ▸ hAtom A (by simp)
  · intro hAtom
    exact ⟨[X],by simpa,by simp,rfl⟩

@[simp] theorem nat_lengths_zero : Lengths (0 : Finset ℕ) = ({0} : Set ℕ) := by
  ext n
  constructor
  · rintro ⟨L,hAtom,hSum,hLen⟩
    have hBound := atomic_length_le_degree L hAtom
    rw [hSum,hLen,degree_zero] at hBound
    exact Set.mem_singleton_iff.mpr (by omega)
  · intro hn
    have hn₀ := Set.mem_singleton_iff.mp hn
    subst n
    exact (zero_mem_lengths_iff _).mpr rfl

theorem nat_lengths_atom {X : Finset ℕ} (hX : Atom X) : Lengths X = ({1} : Set ℕ) := by
  ext n
  constructor
  · rintro ⟨L,hAtom,hSum,hLen⟩
    cases L with
    | nil =>
      have hZero : X=0 := by simpa only [List.sum_nil] using hSum.symm
      exact False.elim (hX.2.1 hZero)
    | cons A L =>
      have hA := hAtom A List.mem_cons_self
      have hL : ∀ B ∈ L, Atom B := fun B hB => hAtom B (List.mem_cons_of_mem _ hB)
      have hL₀ := zero_mem_list_sum (fun B hB => (hL B hB).1)
      have hAL : A+L.sum=X := by simpa only [List.sum_cons] using hSum
      rcases hX.2.2 A L.sum hA.1 hL₀ hAL with hA₀ | hLZero
      · exact False.elim (hA.2.1 hA₀)
      · have hBound := atomic_length_le_degree L hL
        rw [hLZero,degree_zero] at hBound
        have hLen' : L.length+1=n := hLen
        exact Set.mem_singleton_iff.mpr (by omega)
  · intro hn
    have hn₁ := Set.mem_singleton_iff.mp hn
    subst n
    exact (one_mem_lengths_iff X).mpr hX

theorem degree_one_atom {X : Finset ℕ} (hX : 0 ∈ X) (hDegree : degree X=1) : Atom X := by
  refine ⟨hX, ?_, ?_⟩
  · intro hZero
    rw [hZero,degree_zero] at hDegree
    omega
  · intro A B hA hB hAB
    have hDegrees : degree A+degree B=1 := by rw [← degree_add hA hB,hAB,hDegree]
    have hCases : degree A=0 ∨ degree B=0 := by omega
    exact hCases.imp (degree_eq_zero_iff hA).mp (degree_eq_zero_iff hB).mp

/-- The exact system, with the two unit/atom exceptions displayed separately. -/
theorem natural_length_system :
    {L : Set ℕ | ∃ X : Finset ℕ, 0 ∈ X ∧ Lengths X=L} =
      {L : Set ℕ | L={0} ∨ L={1} ∨
        L.Finite ∧ L.Nonempty ∧ ∀ n ∈ L, 2 ≤ n} := by
  ext L
  constructor
  · rintro ⟨X,hX,rfl⟩
    by_cases hZero : X=0
    · exact Or.inl (by rw [hZero,nat_lengths_zero])
    · by_cases hAtom : Atom X
      · exact Or.inr (Or.inl (nat_lengths_atom hAtom))
      · right
        right
        refine ⟨nat_lengths_finite X,nat_lengths_nonempty X hX,?_⟩
        intro n hn
        have hn₀ : n≠0 := fun he => hZero ((zero_mem_lengths_iff X).mp (he ▸ hn))
        have hn₁ : n≠1 := fun he => hAtom ((one_mem_lengths_iff X).mp (he ▸ hn))
        omega
  · rintro (rfl | rfl | ⟨hFinite,hNonempty,hMin⟩)
    · exact ⟨0,Finset.zero_mem_zero,nat_lengths_zero⟩
    · have hAtom : Atom ({0,1} : Finset ℕ) := degree_one_atom (by simp) (by decide)
      exact ⟨{0,1},by simp,nat_lengths_atom hAtom⟩
    · classical
      let S := hFinite.toFinset
      have hS : S.Nonempty := by
        obtain ⟨n,hn⟩ := hNonempty
        exact ⟨n,by simpa only [S,Set.Finite.mem_toFinset] using hn⟩
      have hSmin : ∀ n ∈ S,2≤n := by
        intro n hn
        exact hMin n (by simpa only [S,Set.Finite.mem_toFinset] using hn)
      obtain ⟨X,hX,hLengths⟩ := finite_spectrum_nat S hS hSmin
      exact ⟨X,hX,hLengths.trans (by simp [S])⟩

end FanTringali
```

