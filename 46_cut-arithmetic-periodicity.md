# 46. 带前周期的 CUT 算术周期性猜想

- **英文原名**: CUT arithmetic periodicity with a preperiod
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/cut-arithmetic-periodicity/`
- **Matched Lean Files**: `lean/Conjectures/CutGeneralGraph.lean`, `lean/Conjectures/CutGeneralSearch.lean`, `lean/Conjectures/CutGeneralDecision.lean`

---

## 文字说明与证明

### `README.md`

# CUT arithmetic periodicity with a preperiod

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

Dailly et al., Open Problem 4: finite arithmetic-periodicity test; both examples have preperiod 6, period 12, saltus 8.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/cut-arithmetic-periodicity/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

The general finite decision test, exhaustive candidate enumeration, and both
concrete games are completely formalized. The decision construction proves exact
graph, lower-value, and actual-option recognizers for every finite cut set and
proposed finite-prefix arithmetic sequence.

`CutPeriod.Weight.both_games_exact` identifies the actual recursively defined
games for cuts `{1,2,8}` and `{1,2,7,8}` with the stated sequence at every pile
size, including zero. Both have least positive eventual arithmetic period 12,
saltus 8, and earliest period-12 start at pile 7, hence preperiod 6 on positive
piles. The proof uses finite quotient/residue tables, a proved collision bound,
and explicit lower-option constructions. It does not depend on the unfinished
large higher-pile automata certificates.

All seven new modules passed source checks and the ownership-based axiom audit;
all 23 modules in their exact project closure passed independent kernel replay.
See [the general Lean proof](GENERAL_LEAN.md), [the concrete proof plan](LEAN_PLAN.md),
and [the status report](../../docs/lean-status.md).

## Supporting files

- [`GENERAL_LEAN.md`](GENERAL_LEAN.md)
- [`LEAN_PLAN.md`](LEAN_PLAN.md)
- [`generate_lean_certificates.py`](generate_lean_certificates.py)
- [`generate_weight_certificates.py`](generate_weight_certificates.py)

### `PROOF.md`

# An ultimate arithmetic-periodicity test for CUT

Cinna Davis and GPT-6.2 Astra, 18 November 2026

Dailly, Duchêne, Larsson and Paris asked for a generalization of their AP-test to sequences with a preperiod. In Section 3.3 they gave two specific games, with cut sets $`C=\{1,2,8\}`$ and $`C'=\{1,2,7,8\}`$, for which their numerical pattern still required proof. We give a decision test for a proposed sequence for any **finite** cut set and use it to prove the exact sequences of both games. [Original paper, Section 3.3 and Open Problem 4](https://arxiv.org/abs/1803.02621)

**Result for the two games.** Both have the same Sprague–Grundy function $f$. For pile sizes 1 through 6 its values are $0,1,2,3,1,4$. For $n=7+12q+r$, with $`0\le r<12`$, the value is

```math
 f(n)=8q+B_r,\qquad
 B=(3,2,4,5,6,7,8,9,7,11,9,8).
```

The least additive period is 12, the saltus (increase per period) is 8, and the preperiod has length 6.

## A finite test

A cut of size $d$ partitions one pile into $d+1$ positive piles of the same total size. A split has value equal to the bitwise XOR of the values of its parts. Write $A(n,g)$ when some legal split of $n$ has value $g$ under the proposed pile function $f$. The following two statements suffice, and each is necessary:

```math
\begin{aligned}
 &\text{There is no }n\ge1\text{ with }A(n,f(n)).
 \\ &\text{There are no }n\ge1,\ 0\le g\lt f(n)\text{ with }\neg A(n,g).
\end{aligned}
```

Together they say that $f(n)$ is the least nonnegative integer absent from the option values. All parts in a legal move are strictly smaller than the original pile, so induction from size one proves $G_C=f$.

For the general algorithm the input consists of the finite cut set, a finite prefix, a positive period $P$, the $P$ initial tail values, and a nonnegative integer increase $s$. The proposed graph $F(n,g)$ is a finite union of singletons and sets of the form

```math
 (n,g)=(a+Pq,b+sq),\qquad q\ge0.
```

Read nonnegative integers in binary on parallel tracks, padding shorter inputs with leading zeros. Equality, order, addition, constants and bitwise XOR have finite automata. For addition one keeps a one-bit carry (or reads in reverse), and XOR acts on each column independently. Multiplication by a fixed integer uses finitely many additions. These operations therefore give automata for the displayed graph. Unions and intersections use product or nondeterministic automata. An existentially quantified integer uses a guessed track and projection. With arbitrary hidden witnesses one allows extra leading zero columns on the visible tracks before projection and removes them afterward, so witnesses can have any width. Complement follows from determinization.

For every $d\in C$, the relation for its options says that there exist $d+1$ positive pairs in $F$ whose first coordinates sum to $n$ and whose second coordinates have XOR $g$. Taking the finite union gives $A$. Thus both error conditions define regular languages. Reachability of an accepting state decides emptiness. This is a terminating test for each proposed prefix and tail, including candidates with positive preperiod. Exhaustively enumerating candidates also finds a representation whenever one exists.

## Replay of the two games

Run `python3 results/cut-arithmetic-periodicity/verify.py` from the repository root. The following details specify the computation independently of the implementation.

1. For the proposed graph track $u=2n-3g$ on the binary prefixes read so far, along with $n\bmod12$ and $\min(n,7)$. A digit pair $(a,b)$ updates $u$ to $2u+2a-3b$. On the graph, $u$ is invariant under $(n,g)\mapsto(n+12,g+8)$ in the tail. Let $`M=3+\max_{1\le n\le18}|2n-3f(n)|`$. Once $`|u|>M`$, its absolute value increases at every later digit, so that state can be rejected. At the end, require positive $n$ and the value of $u$ prescribed by the prefix or its tail residue.
2. The one-pile relation is this graph. From the $j$-pile and one-pile relations construct the $(j+1)$-pile relation. In a column with visible digits $(a,b)$, guess the two size bits $x,z$ and the first value bit $v$. The second value bit is $v\oplus b$. When reading most significant digits first, carry bits satisfy $`x+z+c_{\mathrm{in}}=a+2c_{\mathrm{out}}`$. Start with zero carry at the high end and accept only at zero carry at the low end. Keep every possible pair of constituent states and carry. The needed hidden tracks fit in the input width here: individual sizes are bounded by the total size, $f(h)\le h$, and a group's XOR is at most the sum of its values.
3. For each game, take the union for its allowed numbers of parts. Construct the smaller-value relation by guessing $w=f(n)$ and comparing its digits to those of $g$. This hidden track also fits since $f(n)\le n$. Compute both error languages above by products of complete automata. Only reachable states are included.

| Cut set | Numbers of parts | States in minimized option automaton | Reachable accepting states for a collision | Reachable accepting states for a missing smaller value |
| --- | --- | ---: | ---: | ---: |
| $`\{1,2,8\}`$ | $2,3,9$ | 28 | 0 | 0 |
| $`\{1,2,7,8\}`$ | $2,3,8,9$ | 28 | 0 | 0 |

Every finite binary input starts at the initial state and follows transitions within the reachable graph. The two zero counts therefore prove the mex conditions for all pile sizes. As a cross-check, grouping parts by repeated doubling gave the same two empty languages. Direct partition-value recursions agreed on all 77,184 comparisons for $0\le n\le66$, $`0\le g<128`$ and one through nine parts.

Finally, the slope $\lim f(n)/n=2/3$ forces a putative smaller additive period to be $3,6$ or $9$. Checking a single block rules out all three, since their required increments would be $2,4,6$. Those discrepancies repeat in every later block. Also $f(18)=8\ne f(6)+8=12$, so the period-12 identity cannot start at pile six.

The automata closure facts are classical. The contribution here is their application to the finite-cut test and to the two stated game sequences. A search by game rules, authors, preperiod and AP-test on 18 November 2026 located the original predictions and earlier arithmetic-periodicity tests for other take-and-break games. We found no previous proof of these two predictions. Priority remains provisional. [Published CUT paper](https://doi.org/10.1016/j.dam.2020.05.032), [Guy and Nowakowski on earlier game-specific tests](https://library.slmath.org/books/Book70/files/1005.pdf)

### `GENERAL_LEAN.md`

# Lean proof of the general finite CUT test

The general decision test in [PROOF.md](PROOF.md) is formalized for every finite
cut set and every proposed finite-prefix arithmetic sequence. The formalization
constructs the required automata from the sequence data. Their correctness is
proved inside Lean.

The main declaration is `CutGeneral.Candidate.test_correct` in
[`CutGeneralGraph.lean`](../../lean/Conjectures/CutGeneralGraph.lean).
An exhaustive candidate search is defined in
[`CutGeneralSearch.lean`](../../lean/Conjectures/CutGeneralSearch.lean).
The reusable automata and legal-split constructions are in
[`CutGeneralDecision.lean`](../../lean/Conjectures/CutGeneralDecision.lean).

## Input and exact statement

A `Candidate` contains:

- A prefix length `N`, which can be zero.
- A table `prefixValues : Fin N → Nat`.
- A positive period `P`.
- A table `tail : Fin P → Nat`.
- A nonnegative saltus `s`.

These data define a function `f : Nat → Nat` by

```math
f(0)=0,
\qquad
f(n)=\mathop{\mathrm{prefixValues}}(n-1)\quad(1\le n\le N),
```

and

```math
f(N+1+Pq+r)=sq+\mathop{\mathrm{tail}}(r)
\quad(q\ge0,\ 0\le r\lt P).
```

The cut set is supplied as a finite list `cuts : List Nat`. Repetitions have no
effect. A move splits a positive pile into at least two positive piles. A listed
cut size zero therefore contributes no move.

For a positive pile size `n`, define `A(n,g)` to mean that a list of positive
parts has total `n`, has an allowed number of parts, and has candidate-value
XOR `g`. The Lean predicate is
`CutFamily.OptionValue {d | d ∈ cuts} f n g`. It requires all of the following:

```math
\begin{aligned}
&h_i>0,
\\ &k\ge2,\qquad k-1\in\mathrm{cuts},
\\ &\sum_{i=1}^{k}h_i=n,
\\ &f(h_1)\mathbin\oplus\cdots\mathbin\oplus f(h_k)=g.
\end{aligned}
```

`SatisfiesMex cuts f` states, for every `n > 0`, that `A(n,f(n))` is false and
`A(n,g)` holds for every `g < f(n)`. These are the actual CUT mex equations.

`Candidate.test` is a computable Boolean function. Its correctness theorem is:

**Lean excerpt**

```lean
theorem Candidate.test_correct (c : Candidate) (cuts : List Nat) :
    c.test cuts = true ↔
      CutFamily.SatisfiesMex {d | d ∈ cuts} c.value
```

There are no recognizer, witness-width, published-theorem, or periodicity
hypotheses in this statement. The input tables and the positive-period proof
are its entire candidate specification.

The companion theorem `Candidate.test_identifies_grundy` states that a successful
test identifies every positive value of the game's Grundy function. It uses the
existing uniqueness theorem for the exact mex equations. Its premise on the
game function `G` is that `G` satisfies those defining equations.

## How the construction is proved

### Each arithmetic piece has a finite graph automaton

The candidate graph is a finite union of prefix singletons and arithmetic rays:

```math
(n,g)=(a+Pq,b+sq),\qquad q\ge0.
```

Every piece has `a > 0` and `P > 0`. A singleton uses the same representation
with the additional restriction `q = 0`.

Read binary digits from most significant to least significant. The machine
tracks

```math
u=sn-Pg,\qquad n\bmod P,\qquad \min(a+1,n).
```

Set

```math
M=s+P+sa+Pb.
```

The discrepancy counter has the finite range `[-M,M]`. An additional state
rejects every continuation. For size and value bits `x,y`, its update is

```math
u\longmapsto2u+sx-Py.
```

`Piece.outside_stays_outside` proves that a counter outside the range cannot
return. `Piece.classify_step` proves that every transition tracks the exact
integer values of the binary prefixes.

At the end, the machine requires `n ≥ a`, the correct residue modulo `P`, and
`u = sa-Pb`. These conditions are equivalent to the arithmetic ray relation.
For a singleton, the capped size also requires `n = a`.

The machine has

```math
(2M+1)P(a+2)+1
```

states before any minimization. `Piece.machine_correct` proves its exact
language for every binary word. `Candidate.graph_correct` combines the pieces
and proves the complete candidate graph.

### Every hidden witness receives enough binary columns

The general construction permits candidate values larger than their pile sizes.
It proves a uniform bound

```math
f(n)\le Cn\qquad(n>0),
```

where the computable constant is

```math
C=1+\sum_{\text{pieces }R}(R.b+R.saltus).
```

For positive parts with total `n`, the XOR of their candidate values is at most
their sum, which is at most `Cn`. Each constituent size is also at most `n`.

The construction pads the visible word with `D = C+1` leading zero columns.
Lean proves `C < 2^D`. These columns suffice for all hidden sizes and values in
addition/XOR composition and in the lower-value projection. The proof applies
to every visible word, including words with additional leading zeros.

`sum_recognizes_successor` proves that the constructed automaton recognizes
exactly the actual lists of positive parts. `options_correct` then takes the
finite union over the allowed cut sizes. No numerical option table is supplied
as an assumption.

### Finite emptiness tests are equivalent to the mex equations

`determinize` implements the full subset construction. Boolean products and
finite unions have proved language semantics. They construct the two error
languages:

```math
F(n,g)\land A(n,g)
```

and

```math
n>0\land g\lt f(n)\land\neg A(n,g),
```

where `F` is the exact candidate graph.

The existing `BinaryAutomata.DFA.emptyCheck_correct` supplies a terminating
emptiness test. Every reachable state has a witnessing word shorter than the
number of states. Enumerating those words therefore decides emptiness.

`graphTest_correct` combines these constructions. `Candidate.test_correct`
discharges its graph and linear-bound premises from the input prefix and tail.

## Exhaustive search for a representation

`enumerateCandidates B` is a finite, computable list. It includes all candidates
whose prefix length, positive period, saltus, and table entries are at most `B`.

`verifiedCandidates cuts B` filters that list with the proved Boolean test.
`verifiedCandidates_sound` proves that every returned candidate satisfies the
exact CUT mex equations.

For a candidate `c`, define the explicit search bound

```math
B_c=1+N+P+s+
  \sum_{i\lt N}\mathop{\mathrm{prefixValues}}(i)+
  \sum_{r\lt P}\mathop{\mathrm{tail}}(r).
```

`verifiedCandidates_complete` proves that a valid candidate `c` occurs in
`verifiedCandidates cuts B` for every `B ≥ B_c`. Thus exhaustive enumeration
finds a representation whenever one exists. The theorem does not assume that
every finite CUT game has an arithmetic-periodic representation.

## Scope and reproduction

This proves the general finite test and the completeness of candidate
enumeration. The concrete sequences for `{1,2,8}` and `{1,2,7,8}` use the separate
specialized option certificates. This construction does not evaluate the large
general Boolean test on those two inputs.

The construction proves termination. It makes no practical running-time claim.
Subset construction and the complete short-word search can have large state
spaces.

The files use the repository's pinned Lean 4.35.0 and Mathlib manifest. From the
repository root:

```sh
cd lean
lake build Conjectures.CutGeneralSearch
lake env leanchecker Conjectures.CutGeneralDecision
lake env leanchecker Conjectures.CutGeneralGraph
lake env leanchecker Conjectures.CutGeneralSearch
```

The project axiom audit must cover the `CutGeneral.` namespace. Accepted
transitive axioms are `propext`, `Classical.choice`, and `Quot.sound`. The test
and enumerator are computable definitions; their correctness proofs use no
`sorry`, custom axiom, or native-computation axiom.

## Local validation, 18 November 2026

All three source modules compiled successfully with the pinned toolchain.
Independent `leanchecker` replays of all three modules exited with status zero.
The printed transitive axiom sets for the decision, identification, search
soundness, and search completeness theorems contain only `propext`,
`Classical.choice`, and `Quot.sound`. Hosted CI validation is recorded separately
by the repository workflow.

### `LEAN_PLAN.md`

# Checked CUT arithmetic periodicity

The uniform finite test, exhaustive candidate search, and both concrete game
formulas are fully checked locally. The concrete proof uses a small
quotient/residue argument. It does not import the unfinished higher-pile
automata certificates.

## The actual games and exact parameters

`CutPeriod.Weight.both_games_exact` identifies `CutFamily.gameValue` for both
cut sets `{1,2,8}` and `{1,2,7,8}` with the stated candidate function. These
sets permit splits into 2, 3, 9 piles and into 2, 3, 8, 9 piles, respectively.
The theorem also proves, for each actual game:

- The identity `G(n+12)=G(n)+8` for every `n>=7`.
- Every positive eventual arithmetic period is at least 12.
- Every eventual period-12 identity has saltus 8.
- A period-12, saltus-8 identity holds from `start` exactly when `7<=start`.

Thus the six positive pile sizes before seven form the least preperiod for
this least period. The equality with the actual game includes pile zero.

The seven proof modules, all under `lean/Conjectures`, are:

| Module | Checked statement |
| --- | --- |
| `CutPeriodWeightShapes` | Every positive pile has one of 14 exact quotient/residue descriptions, with all atom and positive-quotient restrictions. |
| `CutPeriodWeightPiles` | Positive split lists decompose into these descriptions; one arbitrary quotient or three quotients `x,y,y` give actual split lists. |
| `CutPeriodWeightTables` | A finite collision-profile table contains the empty profile and every required successor; the target-profile exclusion is exhaustive. |
| `CutPeriodWeightCoverTables` | Explicit finite templates satisfy all positivity, arity, weight, residue, and free-quotient conditions. |
| `CutPeriodWeightCollision` | No allowed split reaches the candidate value, at any positive total. |
| `CutPeriodWeightLower` | Every value below the candidate value is reached by an actual split of arity 2, 3, or 9. |
| `CutPeriodWeightTheorem` | Both actual game values equal the candidate, with all exact period parameters. |

All seven modules passed source builds. An exact-closure audit checked every
one of 1,127 project declarations across 23 imported modules. Only `propext`,
`Classical.choice`, and `Quot.sound` occur. The unchanged pinned `leanchecker`
independently replayed that complete closure. These are local verification
receipts; they do not assert that a hosted workflow has run.

### Why the finite certificate covers all pile sizes

A positive pile is represented by a shape `s` and quotient `q`, with
`n=12*q+w(s)` and `G(n)=8*q+r(s)`, where `r(s)<8`. Eleven shapes permit every
nonnegative quotient. Two exceptional atoms require `q=0`. The last shape,
with weight 6 and residue 0, requires `q>0`.

For a split list, let `Q` be the sum of its quotients, `X` their XOR, `W` the
sum of its weights, and `R` the XOR of its residues. The proof establishes the
exact identities `n=12*Q+W` and `optionValue=8*X+R`, together with `X<=Q` and
`R<8`. These are list-level numerical theorems, including the quotient and
remainder behavior of XOR.

If an option equals the candidate value of a target shape with quotient `q`,
then `X=q` and its low residue equals the target residue. Hence `W` is no
larger than the target weight, which is at most 15, and their weights agree
modulo 12. The checked table therefore needs only arities through nine,
weights through 15, eight low residues, and one bit recording whether any
shape permits a nonzero quotient. Its only surviving target profile is the
positive-quotient shape reached using rigid atoms alone. Those atoms have
quotient XOR zero, contradicting the target's strictly positive quotient.

For a smaller value `g=8*x+r`, write the target quotient as `q` and its deficit
as `D=q-x`. Deficits zero and one use a finite template with one unrestricted
shape, to which quotient `x` is assigned. If `D>=2`, write
`D=2+(D%2)+2*y`. A checked template has three unrestricted shapes; assigning
quotients `x,y,y` adds the required size while leaving high XOR equal to `x`.
The finite weight offsets are only 0, 12, 24, and 36. There are 327 checked
template rows and 11 additional witnesses for positive pile sizes at most
six. All constructed pile lists have an allowed arity and strictly positive
entries.

The untrusted producer is `generate_weight_certificates.py`. Regenerate the
two table modules from the repository root with:

```bash
python3 results/cut-arithmetic-periodicity/generate_weight_certificates.py
```

Deterministic regeneration reproduced the checked sources byte-for-byte.
Python assertions are not proof assumptions: Lean checks the table closure,
target exclusion, and every explicit lower-option witness by kernel reduction.
After source compilation and the project axiom audit, the scoped independent
replay command from `lean/` is:

```bash
lake env python3 ../scripts/replay_lean.py --root Conjectures.CutPeriodWeightTheorem
```

## Uniform test and automata foundations

The following existing proof modules live in `lean/Conjectures`:

- `BinaryAutomata`: executable DFA/NFA definitions, bit-mask subset semantics,
  exact finite refinement and efficient active-list refinement certificates.
- `BinaryArithmetic`: high-bit-first local carry constraints iff ordinary
  addition with explicit end carries; columnwise XOR iff numerical XOR.
- `BinaryComposition`: paths iff accepted component words with actual arithmetic
  constraints, in both directions. Pruning is permitted only for states proved
  to reject every continuation. The computable rejecting-sink criterion is sound.
- `CutPeriodGraph`: arithmetic clipping/counter semantics for the candidate
  sequence, for all words and all numerical prefix values.
- `CutPeriodGraphCertificate`: all local checks for the 179-state representation
  and 27-state quotient; `correct` recognizes exactly the candidate value graph.
- `BinaryEncoding`: exact fixed-width encoding, uniqueness and common-column
  construction, and existence of an encoding for every pair of naturals.
- `CutPeriodPiles`: actual positive pile lists, the candidate bound `value n≤n`,
  and complete composition semantics for groups of any number of piles.
- `CutPeriodPileSums`: exact composition of a group of `p` positive piles and
  a group of `q` positive piles. Splitting a list at `p` proves completeness;
  size and XOR bounds prove every hidden track fits the visible input width.
- `BinaryOrder` and `BinaryProjection`: numerical comparison and hidden-track
  projection, with both soundness and completeness at the visible width.
- `CutPeriodLower` and `CutPeriodLowerCertificate`: exact lower-value semantics
  and the checked 111-state representation / 23-state quotient, for every word.
- `BinaryBoolean`: Boolean product language semantics for arbitrary DFAs.
- `BinaryFastComposition`: eight checked digit-choice rows and a generic proof
  that their pruned successors equal the original 32-guess composition rule.
- `CutPeriodParts2Certificate`: all transition-cache and subset/minimization
  checks, plus exact recognition of actual two-pile lists at every size.
- `CutPeriodParameters`: least period 12, saltus 8, earliest start seven for the
  proposed function; the quotient/residue proof now transfers them to both games.
- `CutPeriodOptionData` and the four `CollisionA/B`, `MissingA/B` certificates:
  the numerical error languages are empty for every word. The option-DFAs'
  actual-split semantics is still unproved.
- `CutPeriodCertifiedMex`: the complete mex conclusions follow once that
  explicit actual-option correspondence is supplied, with no other hypotheses.
- `BinaryDecision`: complete short-word bounds and a terminating finite
  emptiness test for every finite DFA.
- `CutMexDecision`: the two finite tests are necessary and sufficient for the
  actual CUT mex equations when exact graph/lower/option recognizers are given.
- `BinaryDeterminize` and `BinaryZeroPrefix`: computable subset construction
  and removal of arbitrary visible leading zero columns, with all-word proofs.
- `BinaryAffineGraph` and `BinaryTailGraph`: uniform finite graph recognizers
  for every finite prefix, positive period, block of tail values, and
  nonnegative saltus. No bound on those input parameters is assumed.
- `BinaryTailArithmetic`: arithmetic-tail representations are equivalent to
  the existence of a positive period and fixed saltus after a finite start.
- `BinaryFiniteNFA`, `BinaryGenericComposition`, and
  `BinaryGenericProjection`: computable composition and projection for arbitrary
  finite state types. Hidden witnesses can have any binary width; zero-prefix
  removal discharges their padding requirement.
- `BinaryRecognizers`: executable graph, Boolean, sum, and lower-value
  operations, packaged with finite state types and exact numeric semantics.
- `CutArithmeticTest`: `finiteSetTest_iff_gameValue` proves that the total
  Boolean test accepts exactly the proposed tails equal to the actual recursive
  CUT game on every positive pile. The finite cut set and all tail parameters
  are arbitrary. Every needed recognizer is constructed inside the test.
- `CutArithmeticSearch`: `searchBound_sound`, `searchBound_complete`, and
  `search_eventually_iff` prove that exhaustive candidate search returns only
  correct representations and succeeds at some finite bound whenever one exists.
  `search_eventually_iff_arithmetic` states the same conclusion directly using
  the eventual additive-period identity for the actual game value.

The uniform test and search modules passed source builds and independent
`leanchecker` replay. Their only transitive axioms are `propext`,
`Classical.choice`, and `Quot.sound`. The concrete examples use the compact
proof above. The generic construction has large, unminimized powerset and
product state spaces. The unfinished specialized automata route is retained
below as a separate experimental alternative.

The untrusted producer `generate_lean_certificates.py` reproduces the original
Python automata and preserves every representation and quotient label in an
ignored JSON intermediate. `--parts-until N` emits Lean modules through a
chosen pile group; `--lower` also emits the checked lower-value DFA. Default
emits only the checked graph. Do not promote a
stage merely because its Python data were generated.

To reproduce the unfinished alternative automata route, run
`python3 results/cut-arithmetic-periodicity/generate_lean_certificates.py --parts-until 9 --boolean --doubling-eight --kernel-only-from 8`.
This builds eight piles as four plus four, then nine as eight plus one.
That alternative would need groups two, three, four, eight, and nine.
The original groups five through seven remain generated but unregistered.
The original sequential eight-pile data is retained in the ignored JSON
intermediate as `parts8Sequential`. The producer checks that both eight-pile
constructions give exactly the same minimized numerical DFA.

From eight piles onward, the static data definitions omit executable code
emission. The `noncomputable` modifier leaves their transparent kernel bodies
unchanged, so the kernel can still reduce every certificate check. The pending
option unions use the same modifier. Earlier generated sources are preserved.
This controls artifact size; it does not discharge any certificate obligation.

## Certificate sizes and performance

The original high-bit construction has raw/minimized state counts:

| Piles | Raw | Minimized |
| --- | ---: | ---: |
| 1 | 179 | 27 |
| 2 | 402 | 126 |
| 3 | 2013 | 89 |
| 4 | 2324 | 22 |
| 5 | 593 | 16 |
| 6 | 573 | 13 |
| 7 | 600 | 16 |
| 8 | 636 | 15 |
| 9 | 668 | 16 |

Do not repeat these unsuccessful representations unchanged:

- Low-bit-first determinization reached 301,768 states already at three piles
  after rejecting-sink pruning; the unpruned trial exceeded 5 GiB. Both profile
  workers were stopped. The original high-bit direction is practical.
- One giant `by decide` over every two-pile refinement row, with the full
  composition transition function inlined repeatedly, exceeded 10 GiB and was
  stopped. This is a cost problem, not a failed mathematical condition.

- Brute-force product-encoding inverse checks and nested `Fin.cases` proof
  aggregation were costly. Product inverses now use symbolic arithmetic;
  `checked_list_rows` aggregates indexed proof lists with checked coverage.
- Large array lookup chains made later successor rows far more expensive than
  row zero. The flat-array benchmark for row 1000 was stopped after exceeding
  50 seconds; a balanced-lookup version checked the same row in a 17.54-second
  whole-file run, including data elaboration. Use balanced lookup for the large
  successor and refinement tables, rather than assuming the first-row timing
  represents later rows.

The producer emits cached successor data and proves each row equals the
semantic transition once, then checks subset refinement against the cache.
Finite checks use individual row theorems and proof-list aggregation. Run one
heavy builder at a time with `LEAN_NUM_THREADS=1`; project Lean invocations use
`-j1 -M4500`. A virtual-address-space cap prevented thread creation and is not
appropriate here; use Lean's own memory limit.
The two-pile stage passed its source build, whitelist audit and kernel replay.
Its refreshed source build took 330 seconds with maximum RSS 2,823,976 KiB.
Set `exponentiation.threshold` to the finite NFA size to permit direct numerical
reduction of its bounded bit masks. The next experimental emitted module is
`CutPeriodParts3Certificate.lean`; it uses the checked digit-choice table for
transition-cache certification. Do not promote it before its checks pass.
Its first build hit Lean's memory limit in the interpreter after 96 seconds
(maximum RSS 5,509,236 KiB). The revised producer splits large lookup definitions
into 64-row helper declarations to bound per-declaration caches. This stage is
still experimental; do not raise its status from generated data alone.
Splitting the lookup definitions alone did not fix the failure: the second
trial also hit the interpreter memory limit after 90.60 seconds, maximum RSS
6,131,908 KiB. Its data-only prefix passed in 39.24 seconds at 2,542,740 KiB.
Disabling `Elab.async` kept a temporary profile bounded at 2,843,424 KiB; it
was interrupted after 5:33.95 without a complete proof. A synchronous build
with style linters disabled was also interrupted after 12:50.66, maximum RSS
3,854,436 KiB. Neither run is an accepted three-pile proof.

The producer now emits 39 modules for three piles: shared product data,
27 transition blocks of at most 256 states, a checked aggregation, shared
subset data, eight refinement/final blocks, and the final certificate. The
first transition block passed in 13 seconds (whole command 14.31 seconds) at
1,773,052 KiB maximum RSS. `FiniteIntervalCertificate.checked_interval_rows`
provides exact interval coverage. The final aggregation chooses the unique
256-state block containing each index. A module manifest records every module
that must be kernel-rechecked before the group can be registered.
In the earlier build, all 27 transition blocks and the transition aggregation
passed source builds. The task-owned loop then stopped in
`CutPeriodParts3StateData`; the subset refinements and final certificate did
not pass a complete build.

The producer now separates the three-pile subset data into 33 independent
modules, each containing at most 32 KiB of numerical lookup declarations.
All 33 data modules passed source builds after the collection layout migration,
with observed peak process-tree RSS below 0.85 GiB. They preserve the original
lookup declarations and all certificate statements. The dispatcher imports
those modules; the ordered `CutPeriodParts3.modules` manifest now has 72 entries.
The full dependent chain and its kernel replay are still pending. None of
these experimental three-pile modules is registered as an accepted certificate.

The four-plus-four construction has 968 product states, 564 raw subset states,
and 15 minimized states. Its checked generic composition theorem removes
groups five through seven from the necessary proof path. The pending group
four, eight, and nine manifests have 72, 20, and 19 modules, respectively.
Both option-union certificates are also generated. Generation alone establishes
no formal theorem. A sequential queue can build independent data modules while
a prerequisite is rebuilt. Resume dependent certificate compilation only after
that prerequisite is available; avoid duplicate heavy builds.

`BinarySetCertificate` supplies a structural sorted-list set checker and proves
its equality implies equality of the original masks. The library `mergeSort`
stuck at its well-founded recursion proof in a tiny kernel-reduction control,
so it is not used for this checker. Large normalized-row trials hit a 3 GB
limit while elaborating shared subset data; no normalized large-row benchmark
has passed yet. The active three-pile producer still uses the original masks.

## Unfinished alternative automata connection

This section concerns only the unused large-certificate route. The concrete
game theorems are proved by the quotient/residue modules above.

Items 1–4, 6, 10 and the candidate-function part of 9 below are checked.
Item 5 is checked through two piles. The four numerical error checks in item 7
are checked. Item 8 requires the actual-option language correspondence.
Groups three, four, eight, nine and the union refinements remain open.
`CutPeriodTheorem.lean` contains the unregistered final bridge from those
certificates to both actual recursive game values and their exact parameters.
It must not be promoted before all dependencies and the bridge pass source
builds, the axiom whitelist, and independent kernel replay.

1. Fixed-width encoding: encode both numerical tracks into exactly `L` digits;
   prove decoding, length and uniqueness. `decodeHigh` is low decoding of the
   reversed word. Construct common columns for two encoded inputs and a given
   output word with equal length.
2. Candidate bound `value n <= n`: prefix and 12 tail residues suffice, followed
   by the linear quotient relation. For a pile list, XOR of its values is at
   most their sum and therefore at most the sum of pile sizes.
3. Define `Piles p n g` by an actual list of `p` positive pile sizes, sum `n`,
   and XOR of candidate values `g`. Reuse `CutFamily.xorList` and the existing
   actual-rule mex interface; do not introduce a tautological game model.
4. Prove the graph machine recognizes `Piles 1`. Prove composition recognizes
   `Piles (p+1)` from machines for `Piles p` and `Piles 1`. The reverse direction
   must pad all hidden size/value tracks to the visible word length. The bound
   in item 2 proves that no valid witness needs more bits.
5. Finish rowwise checked refinements for the needed groups 2, 3, 4, 8, 9 and
   instantiate the semantic theorem. Eight uses the checked arbitrary-group
   composition theorem with four piles on each side. Every concrete refinement
   must pass the kernel and axiom audit before being registered as accepted.
6. Lower-value machine: project a hidden candidate graph value while tracking
   its comparison to the visible value. Prove the MSB comparison-state update
   preserves numerical comparison. The same `value n <= n` bound supplies
   width completeness for the hidden graph-value track.
7. Union/product/error certificates: the Python producer records the required
   raw states and labels. Check finite transition closure and nonacceptance for
   collision and missing-smaller-value languages. Transfer them to all words.
8. Convert all-word results to all pile sizes using fixed-width encodings.
   The mex equations then identify the actual Grundy function via the existing
   `CutFamily.grundy_unique` theorem. Handle both allowed arity sets.
9. Prove preperiod, saltus and minimal period from the explicit formula,
   including exclusion of periods 3,6,9 and failure to start at pile six.
10. Completed: the general finite arithmetic-periodicity test, including
    arbitrary hidden-witness padding and terminating finite emptiness, and
    exhaustive search that finds a representation whenever one exists.

Maintain exact scope in `docs/lean-status.md`; the graph recognizer and the
composition framework alone do not prove either game's universal mex property.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/CutGeneralGraph.lean` (15.0 KB)

```lean
import Conjectures.CutGeneralDecision

/-! Uniform recognizers for arbitrary finite prefixes and arithmetic tails. -/
namespace CutGeneral
open BinaryAutomata CutFamily

/-- A singleton, or an arithmetic ray with positive size increment. -/
structure Piece where
  a : Nat
  b : Nat
  period : Nat
  saltus : Nat
  single : Bool
  a_pos : 0<a
  period_pos : 0<period

def Piece.Relation (R : Piece) (n g : Nat) : Prop :=
  ∃ q, n=R.a+R.period*q ∧ g=R.b+R.saltus*q ∧ (R.single=true → q=0)

def Piece.bound (R : Piece) : Nat :=
  R.saltus+R.period+R.saltus*R.a+R.period*R.b

abbrev Piece.Track (R : Piece) :=
  (Fin (2*R.bound+1) × Fin R.period) × Fin (R.a+2)

abbrev Piece.State (R : Piece) := Option R.Track

def Piece.counter (R : Piece) (u : Fin (2*R.bound+1)) : Int := (u.val:Int)-R.bound

def Piece.mkState (R : Piece) (u : Int) (r : Fin R.period) (c : Fin (R.a+2)) : R.State :=
  if h : -(R.bound:Int)≤u ∧ u≤R.bound then
    some ((⟨(u+R.bound).toNat,by omega⟩,r),c)
  else none

def Piece.classify (R : Piece) (n g : Nat) : R.State :=
  R.mkState ((R.saltus:Int)*n-(R.period:Int)*g)
    ⟨n%R.period,Nat.mod_lt _ R.period_pos⟩ ⟨min (R.a+1) n,by omega⟩

def Piece.rawStep (R : Piece) : R.State → Digit → R.State
  | none,_ => none
  | some ((u,r),c),d =>
    R.mkState (2*R.counter u+(R.saltus:Int)*sizeBit d-(R.period:Int)*valueBit d)
      ⟨(2*r.val+sizeBit d)%R.period,Nat.mod_lt _ R.period_pos⟩
      ⟨min (R.a+1) (2*c.val+sizeBit d),by omega⟩

def Piece.rawFinal (R : Piece) : R.State → Bool
  | none => false
  | some ((u,r),c) => decide (R.a≤c.val ∧
      r.val=R.a%R.period ∧
      R.counter u=(R.saltus:Int)*R.a-(R.period:Int)*R.b ∧
      (R.single=true → c.val=R.a))

def Piece.raw (R : Piece) : BinaryAutomata.DFA R.State :=
  ⟨R.rawStep,R.classify 0 0,R.rawFinal⟩

def Piece.trackEquiv (R : Piece) : R.Track ≃ Fin ((2*R.bound+1)*R.period*(R.a+2)) :=
  (Equiv.prodCongr finProdFinEquiv (Equiv.refl _)).trans finProdFinEquiv

def Piece.stateEquiv (R : Piece) : R.State ≃ Fin ((2*R.bound+1)*R.period*(R.a+2)+1) :=
  (Equiv.optionCongr R.trackEquiv).trans (finSuccEquiv _).symm

def Piece.machine (R : Piece) : Machine := ⟨_,relabel R.stateEquiv R.raw⟩

theorem Piece.outside_stays_outside (R : Piece) (u : Int) (x y : Nat)
    (hx : x<2) (hy : y<2)
    (h : ¬ (-(R.bound:Int)≤u ∧ u≤R.bound)) :
    ¬ (-(R.bound:Int)≤2*u+(R.saltus:Int)*x-(R.period:Int)*y ∧
      2*u+(R.saltus:Int)*x-(R.period:Int)*y≤R.bound) := by
  have hs : (R.saltus:Int)≤R.bound := by unfold Piece.bound; omega
  have hp : (R.period:Int)≤R.bound := by unfold Piece.bound; omega
  have hx0 : 0≤(R.saltus:Int)*x := by positivity
  have hx1 : (R.saltus:Int)*x≤R.saltus := by
    have h := mul_nonneg (show (0:Int)≤R.saltus by positivity) (show 0≤1-(x:Int) by omega)
    nlinarith
  have hy0 : 0≤(R.period:Int)*y := by positivity
  have hy1 : (R.period:Int)*y≤R.period := by
    have h := mul_nonneg (show (0:Int)≤R.period by positivity) (show 0≤1-(y:Int) by omega)
    nlinarith
  omega

theorem Piece.classify_step (R : Piece) (n g : Nat) (d : Digit) :
    R.rawStep (R.classify n g) d=R.classify (2*n+sizeBit d) (2*g+valueBit d) := by
  let u : Int := (R.saltus:Int)*n-(R.period:Int)*g
  have hu : (R.saltus:Int)*(↑(2*n+sizeBit d):Int)-(R.period:Int)*(↑(2*g+valueBit d):Int)=
      2*u+(R.saltus:Int)*sizeBit d-(R.period:Int)*valueBit d := by dsimp [u]; ring
  have hmod : (2*(n%R.period)+sizeBit d)%R.period=(2*n+sizeBit d)%R.period := by
    simp [Nat.add_mod,Nat.mul_mod]
  have hcap : min (R.a+1) (2*min (R.a+1) n+sizeBit d)=
      min (R.a+1) (2*n+sizeBit d) := by omega
  by_cases h : -(R.bound:Int)≤u ∧ u≤R.bound
  · have hread : ((((R.saltus:Int)*n-(R.period:Int)*g+R.bound).toNat:Int)-R.bound)=u := by
      dsimp [u] at *
      omega
    rw [Piece.classify,Piece.mkState,dite_eq_left h,Piece.rawStep]
    simp only [Piece.counter]
    rw [hread,Piece.classify,hu]
    congr 1
    · exact Fin.ext hmod
    · exact Fin.ext hcap
  · have hbad := R.outside_stays_outside u (sizeBit d) (valueBit d)
      (sizeBit_bound d) (valueBit_bound d) h
    rw [Piece.classify,Piece.mkState,dite_eq_right h,Piece.rawStep]
    rw [Piece.classify,hu,Piece.mkState,dite_eq_right hbad]

theorem Piece.relation_arithmetic (R : Piece) (n g : Nat) :
    R.Relation n g ↔ R.a≤n ∧ n%R.period=R.a%R.period ∧
      (R.saltus:Int)*n-(R.period:Int)*g=(R.saltus:Int)*R.a-(R.period:Int)*R.b ∧
      (R.single=true → n=R.a) := by
  constructor
  · rintro ⟨q,rfl,rfl,hq⟩
    refine ⟨by omega,by simp,by push_cast; ring,?_⟩
    intro hs
    rw [hq hs]
    simp
  · rintro ⟨hna,hmod,hu,hsingle⟩
    have hm : (n-R.a)%R.period=0 := by
      have hh : Nat.ModEq R.period n R.a := hmod
      have hh' := Nat.ModEq.sub_right hna (Nat.le_refl R.a) hh
      simpa [Nat.ModEq] using hh'
    have hdiv := Nat.mod_add_div (n-R.a) R.period
    have hn : n=R.a+R.period*((n-R.a)/R.period) := by omega
    refine ⟨(n-R.a)/R.period,hn,?_,?_⟩
    · have hp : (0:Int)<R.period := by exact_mod_cast R.period_pos
      have hnZ : (n:Int)=R.a+(R.period:Int)*((n-R.a)/R.period) := by exact_mod_cast hn
      have hgZ : (g:Int)=R.b+(R.saltus:Int)*((n-R.a)/R.period) := by
        rw [hnZ] at hu
        nlinarith
      exact_mod_cast hgZ
    · intro hs
      rw [hsingle hs]
      simp

theorem Piece.relation_bound (R : Piece) (n g : Nat) (h : R.Relation n g) :
    -(R.bound:Int)≤(R.saltus:Int)*n-(R.period:Int)*g ∧
      (R.saltus:Int)*n-(R.period:Int)*g≤R.bound := by
  rw [(R.relation_arithmetic n g).mp h |>.2.2.1]
  unfold Piece.bound
  push_cast
  have hs : (0:Int)≤(R.saltus:Int)*R.a := by positivity
  have hp : (0:Int)≤(R.period:Int)*R.b := by positivity
  constructor <;> nlinarith

theorem Piece.classify_final (R : Piece) (n g : Nat) :
    R.rawFinal (R.classify n g)=true ↔ R.Relation n g := by
  by_cases h : -(R.bound:Int)≤(R.saltus:Int)*n-(R.period:Int)*g ∧
      (R.saltus:Int)*n-(R.period:Int)*g≤R.bound
  · have hread : ((((R.saltus:Int)*n-(R.period:Int)*g+R.bound).toNat:Int)-R.bound)=
        (R.saltus:Int)*n-(R.period:Int)*g := by omega
    simp only [Piece.classify,Piece.mkState,dite_eq_left h,Piece.rawFinal,Piece.counter,hread,decide_eq_true_eq]
    rw [R.relation_arithmetic]
    constructor
    · rintro ⟨ha,hr,hu,hs⟩
      exact ⟨by omega,hr,hu,fun hh => by have := hs hh; omega⟩
    · rintro ⟨ha,hr,hu,hs⟩
      exact ⟨by omega,hr,hu,fun hh => by rw [hs hh]; omega⟩
  · simp only [Piece.classify,Piece.mkState,dite_eq_right h,Piece.rawFinal,Bool.false_eq_true,false_iff]
    intro hr
    exact h (R.relation_bound n g hr)

theorem foldl_decodeHigh (bit : Digit → Nat) (w : List Digit) (n : Nat) :
    w.foldl (fun a d => 2*a+bit d) n=n*2^w.length+decodeHigh bit w := by
  induction w generalizing n with
  | nil => simp [decodeHigh,decode]
  | cons d ds ih =>
    simp only [List.foldl_cons,ih,List.length_cons,pow_succ,decodeHigh_cons]
    ring

theorem Piece.raw_run (R : Piece) (n g : Nat) (w : List Digit) :
    R.raw.runFrom (R.classify n g) w=
      R.classify (w.foldl (fun a d => 2*a+sizeBit d) n)
        (w.foldl (fun a d => 2*a+valueBit d) g) := by
  induction w generalizing n g with
  | nil => rfl
  | cons d ds ih =>
    change R.raw.runFrom (R.rawStep (R.classify n g) d) ds=_
    rw [R.classify_step,ih]
    rfl

theorem Piece.machine_correct (R : Piece) (w : List Digit) :
    R.machine.accepts w=true ↔ R.Relation (decodeHigh sizeBit w) (decodeHigh valueBit w) := by
  change (relabel R.stateEquiv R.raw).accepts w=true ↔ _
  rw [relabel_accepts]
  change R.rawFinal (R.raw.runFrom (R.classify 0 0) w)=true ↔ _
  rw [R.raw_run,foldl_decodeHigh,foldl_decodeHigh]
  simp only [Nat.zero_mul,Nat.zero_add,R.classify_final]

theorem Piece.positive_size (R : Piece) (n g : Nat) (h : R.Relation n g) : 0<n := by
  have hn := ((R.relation_arithmetic n g).mp h).1
  exact lt_of_lt_of_le R.a_pos hn

theorem Piece.linear_bound (R : Piece) (n g : Nat) (h : R.Relation n g) :
    g≤(R.b+R.saltus)*n := by
  obtain ⟨q,hn,hg,_⟩ := h
  have hp : 1≤R.period := R.period_pos
  have hq : q≤n := by
    have hmul : q≤R.period*q := by simpa using Nat.mul_le_mul_right q hp
    omega
  have hnpos : 1≤n := by have := R.a_pos; omega
  have hb : R.b≤R.b*n := by simpa using Nat.mul_le_mul_left R.b hnpos
  have hs : R.saltus*q≤R.saltus*n := Nat.mul_le_mul_left R.saltus hq
  rw [hg,Nat.add_mul]
  omega

#print axioms Piece.machine_correct

/-- The input to the general test: a finite positive-size prefix, a positive
period, one value for each tail residue, and a nonnegative additive increase. -/
structure Candidate where
  prefixLength : Nat
  prefixValues : Fin prefixLength → Nat
  period : Nat
  period_pos : 0<period
  tail : Fin period → Nat
  saltus : Nat

def Candidate.value (c : Candidate) (n : Nat) : Nat :=
  if hn : n=0 then 0
  else if hs : n≤c.prefixLength then c.prefixValues ⟨n-1,by omega⟩
  else c.saltus*((n-c.prefixLength-1)/c.period)+
    c.tail ⟨(n-c.prefixLength-1)%c.period,Nat.mod_lt _ c.period_pos⟩

def Candidate.prefixPiece (c : Candidate) (i : Fin c.prefixLength) : Piece :=
  ⟨i.val+1,c.prefixValues i,1,0,true,by omega,by decide⟩

def Candidate.tailPiece (c : Candidate) (i : Fin c.period) : Piece :=
  ⟨c.prefixLength+1+i.val,c.tail i,c.period,c.saltus,false,by omega,c.period_pos⟩

def Candidate.pieces (c : Candidate) : List Piece :=
  (List.finRange c.prefixLength).map c.prefixPiece ++
    (List.finRange c.period).map c.tailPiece

theorem Candidate.prefixPiece_mem (c : Candidate) (i : Fin c.prefixLength) :
    c.prefixPiece i∈c.pieces := by
  apply List.mem_append_left
  exact List.mem_map.mpr ⟨i,by simp,rfl⟩

theorem Candidate.tailPiece_mem (c : Candidate) (i : Fin c.period) :
    c.tailPiece i∈c.pieces := by
  apply List.mem_append_right
  exact List.mem_map.mpr ⟨i,by simp,rfl⟩

theorem Candidate.prefixPiece_relation (c : Candidate) (i : Fin c.prefixLength) (n g : Nat) :
    (c.prefixPiece i).Relation n g ↔ n=i.val+1 ∧ g=c.prefixValues i := by
  constructor
  · rintro ⟨q,hn,hg,hq⟩
    have hzero : q=0 := hq rfl
    subst q
    simpa [Candidate.prefixPiece] using And.intro hn hg
  · rintro ⟨hn,hg⟩
    exact ⟨0,by simpa [Candidate.prefixPiece] using hn,
      by simpa [Candidate.prefixPiece] using hg,fun _ => rfl⟩

theorem Candidate.value_prefix (c : Candidate) (i : Fin c.prefixLength) :
    c.value (i.val+1)=c.prefixValues i := by
  have hs : i.val+1≤c.prefixLength := i.isLt
  simp only [Candidate.value,dite_eq_right (by omega : i.val+1≠0),dite_eq_left hs,Nat.add_sub_cancel]

theorem Candidate.value_tail (c : Candidate) (i : Fin c.period) (q : Nat) :
    c.value (c.prefixLength+1+i.val+c.period*q)=c.tail i+c.saltus*q := by
  have hn : c.prefixLength+1+i.val+c.period*q≠0 := by omega
  have hs : ¬c.prefixLength+1+i.val+c.period*q≤c.prefixLength := by omega
  have hsub : c.prefixLength+1+i.val+c.period*q-c.prefixLength-1=i.val+c.period*q := by omega
  have hd : (i.val+c.period*q)/c.period=q := by
    simpa only [Nat.div_eq_of_lt i.isLt,Nat.zero_add] using
      Nat.add_mul_div_left i.val q c.period_pos
  have hm : (i.val+c.period*q)%c.period=i.val := by
    simp only [Nat.add_mul_mod_self_left,Nat.mod_eq_of_lt i.isLt]
  simp only [Candidate.value,dite_eq_right hn,dite_eq_right hs,hsub,hd,hm]
  change c.saltus*q+c.tail i=c.tail i+c.saltus*q
  omega

/-- The list of arithmetic pieces is exactly the proposed function graph. -/
theorem Candidate.pieces_correct (c : Candidate) (n g : Nat) :
    (∃ R∈c.pieces, R.Relation n g) ↔ 0<n ∧ g=c.value n := by
  constructor
  · rintro ⟨R,hR,hng⟩
    have hn := R.positive_size n g hng
    refine ⟨hn,?_⟩
    rcases List.mem_append.mp hR with hR | hR
    · obtain ⟨i,_,rfl⟩ := List.mem_map.mp hR
      obtain ⟨rfl,rfl⟩ := (c.prefixPiece_relation i n g).mp hng
      exact (c.value_prefix i).symm
    · obtain ⟨i,_,rfl⟩ := List.mem_map.mp hR
      obtain ⟨q,hn,hg,_⟩ := hng
      change n=c.prefixLength+1+i.val+c.period*q at hn
      change g=c.tail i+c.saltus*q at hg
      rw [hn,c.value_tail,hg]
  · rintro ⟨hn,rfl⟩
    by_cases hs : n≤c.prefixLength
    · let i : Fin c.prefixLength := ⟨n-1,by omega⟩
      have hi : n=i.val+1 := by dsimp [i]; omega
      refine ⟨c.prefixPiece i,c.prefixPiece_mem i,?_⟩
      apply (c.prefixPiece_relation i n (c.value n)).mpr
      exact ⟨hi,by rw [hi,c.value_prefix]⟩
    · let i : Fin c.period := ⟨(n-c.prefixLength-1)%c.period,Nat.mod_lt _ c.period_pos⟩
      let q := (n-c.prefixLength-1)/c.period
      have hdiv := Nat.mod_add_div (n-c.prefixLength-1) c.period
      have hi : n=c.prefixLength+1+i.val+c.period*q := by dsimp [i,q]; omega
      refine ⟨c.tailPiece i,c.tailPiece_mem i,q,hi,?_,by simp [Candidate.tailPiece]⟩
      change c.value n=c.tail i+c.saltus*q
      rw [hi,c.value_tail]

def Candidate.graph (c : Candidate) : Machine := Machine.unions (c.pieces.map Piece.machine)

theorem Candidate.graph_correct (c : Candidate) : Graph c.value c.graph := by
  intro w
  rw [Candidate.graph,Machine.unions_accepts,←c.pieces_correct]
  constructor
  · rintro ⟨A,hA,ha⟩
    obtain ⟨R,hR,rfl⟩ := List.mem_map.mp hA
    exact ⟨R,hR,(R.machine_correct w).mp ha⟩
  · rintro ⟨R,hR,hr⟩
    exact ⟨R.machine,List.mem_map.mpr ⟨R,hR,rfl⟩,(R.machine_correct w).mpr hr⟩

theorem member_le_sum (l : List Nat) (a : Nat) (ha : a∈l) : a≤l.sum := by
  induction l with
  | nil => simp at ha
  | cons b l ih =>
    rcases List.mem_cons.mp ha with rfl | ha
    · simp
    · have h := ih ha
      simp only [List.sum_cons]
      omega

def Candidate.linearBound (c : Candidate) : Nat :=
  1+(c.pieces.map (fun R => R.b+R.saltus)).sum

theorem Candidate.linearBound_pos (c : Candidate) : 1≤c.linearBound := by
  unfold Candidate.linearBound
  omega

theorem Candidate.value_bound (c : Candidate) (n : Nat) (hn : 0<n) :
    c.value n≤c.linearBound*n := by
  obtain ⟨R,hR,hr⟩ := (c.pieces_correct n (c.value n)).mpr ⟨hn,rfl⟩
  have hw := member_le_sum (c.pieces.map (fun R => R.b+R.saltus)) (R.b+R.saltus)
    (List.mem_map.mpr ⟨R,hR,rfl⟩)
  have hle : R.b+R.saltus≤c.linearBound := by unfold Candidate.linearBound; omega
  exact (R.linear_bound n (c.value n) hr).trans (Nat.mul_le_mul_right n hle)

/-- The complete terminating general test. Its input contains no guessed
automata, semantic certificates, or unformalized mathematical hypotheses. -/
def Candidate.test (c : Candidate) (cuts : List Nat) : Bool :=
  graphTest c.graph (c.linearBound+1) cuts

theorem Candidate.test_correct (c : Candidate) (cuts : List Nat) :
    c.test cuts=true ↔ SatisfiesMex {d | d∈cuts} c.value := by
  apply graphTest_correct c.value c.graph c.linearBound (c.linearBound+1)
    c.linearBound_pos _ c.value_bound c.graph_correct cuts
  have h : c.linearBound+1<2^(c.linearBound+1) := Nat.lt_two_pow_self
  omega

theorem Candidate.test_identifies_grundy (c : Candidate) (cuts : List Nat)
    (htest : c.test cuts=true) (G : Nat → Nat) (hG : SatisfiesMex {d | d∈cuts} G) :
    ∀ n, 0<n → G n=c.value n :=
  grundy_unique _ _ _ hG ((c.test_correct cuts).mp htest)

#print axioms Candidate.test_correct
#print axioms Candidate.test_identifies_grundy

end CutGeneral
```

### `lean/Conjectures/CutGeneralSearch.lean` (4.3 KB)

```lean
import Conjectures.CutGeneralGraph

/-! A computable exhaustive search for finite-prefix arithmetic candidates. -/
namespace CutGeneral
open CutFamily

/-- All length-n tables with entries between zero and B, inclusive. -/
def tables (B : Nat) : (n : Nat) → List (Fin n → Nat)
  | 0 => [fun i => Fin.elim0 i]
  | n+1 => (List.range (B+1)).flatMap (fun a =>
      (tables B n).map (fun f => Fin.cases a f))

theorem tables_correct (B n : Nat) (f : Fin n → Nat) :
    f∈tables B n ↔ ∀ i, f i≤B := by
  induction n with
  | zero =>
    constructor
    · intro _ i
      exact Fin.elim0 i
    · intro _
      apply List.mem_singleton.mpr
      funext i
      exact Fin.elim0 i
  | succ n ih =>
    constructor
    · intro h
      obtain ⟨a,ha,hf⟩ := List.mem_flatMap.mp h
      obtain ⟨g,hg,rfl⟩ := List.mem_map.mp hf
      have hab : a≤B := by have := List.mem_range.mp ha; omega
      have hgb := (ih g).mp hg
      intro i
      cases i using Fin.cases with
      | zero => exact hab
      | succ j => exact hgb j
    · intro h
      apply List.mem_flatMap.mpr
      refine ⟨f 0,List.mem_range.mpr (Nat.lt_succ_of_le (h 0)),?_⟩
      apply List.mem_map.mpr
      refine ⟨fun i => f i.succ,(ih _).mpr (fun i => h i.succ),?_⟩
      funext i
      cases i using Fin.cases <;> rfl

/-- All candidates whose prefix length, positive period, saltus, and entries
are at most B. The list is finite for every B. -/
def enumerateCandidates (B : Nat) : List Candidate :=
  (List.range (B+1)).flatMap (fun N =>
    (List.range (B+1)).flatMap (fun P =>
      if hp : 0<P then
        (tables B N).flatMap (fun initial =>
          (tables B P).flatMap (fun tail =>
            (List.range (B+1)).map (fun s =>
              ⟨N,initial,P,hp,tail,s⟩)))
      else []))

theorem enumerateCandidates_contains (B : Nat) (c : Candidate)
    (hN : c.prefixLength≤B) (hP : c.period≤B) (hs : c.saltus≤B)
    (hinitial : ∀ i, c.prefixValues i≤B) (htail : ∀ i, c.tail i≤B) :
    c∈enumerateCandidates B := by
  apply List.mem_flatMap.mpr
  refine ⟨c.prefixLength,List.mem_range.mpr (Nat.lt_succ_of_le hN),?_⟩
  apply List.mem_flatMap.mpr
  refine ⟨c.period,List.mem_range.mpr (Nat.lt_succ_of_le hP),?_⟩
  rw [dite_eq_left c.period_pos]
  apply List.mem_flatMap.mpr
  refine ⟨c.prefixValues,(tables_correct B _ _).mpr hinitial,?_⟩
  apply List.mem_flatMap.mpr
  refine ⟨c.tail,(tables_correct B _ _).mpr htail,?_⟩
  apply List.mem_map.mpr
  exact ⟨c.saltus,List.mem_range.mpr (Nat.lt_succ_of_le hs),rfl⟩

def Candidate.searchBound (c : Candidate) : Nat :=
  1+c.prefixLength+c.period+c.saltus+
    ((List.finRange c.prefixLength).map c.prefixValues).sum+
    ((List.finRange c.period).map c.tail).sum

theorem Candidate.enumeration_complete (c : Candidate) (B : Nat) (hB : c.searchBound≤B) :
    c∈enumerateCandidates B := by
  apply enumerateCandidates_contains
  · unfold Candidate.searchBound at hB
    omega
  · unfold Candidate.searchBound at hB
    omega
  · unfold Candidate.searchBound at hB
    omega
  · intro i
    have hi := member_le_sum ((List.finRange c.prefixLength).map c.prefixValues)
      (c.prefixValues i) (List.mem_map.mpr ⟨i,by simp,rfl⟩)
    unfold Candidate.searchBound at hB
    omega
  · intro i
    have hi := member_le_sum ((List.finRange c.period).map c.tail)
      (c.tail i) (List.mem_map.mpr ⟨i,by simp,rfl⟩)
    unfold Candidate.searchBound at hB
    omega

/-- A finite search stage returns only candidates satisfying the exact mex rule. -/
def verifiedCandidates (cuts : List Nat) (B : Nat) : List Candidate :=
  (enumerateCandidates B).filter (fun c => c.test cuts)

theorem verifiedCandidates_sound (cuts : List Nat) (B : Nat) (c : Candidate)
    (h : c∈verifiedCandidates cuts B) : SatisfiesMex {d | d∈cuts} c.value :=
  (c.test_correct cuts).mp (List.mem_filter.mp h).2

/-- Every valid finite-prefix arithmetic representation appears after a finite,
explicit stage. No assumption that all CUT games have such a representation is used. -/
theorem verifiedCandidates_complete (cuts : List Nat) (c : Candidate)
    (hc : SatisfiesMex {d | d∈cuts} c.value) :
    ∀ B, c.searchBound≤B → c∈verifiedCandidates cuts B := by
  intro B hB
  apply List.mem_filter.mpr
  exact ⟨c.enumeration_complete B hB,(c.test_correct cuts).mpr hc⟩

#print axioms verifiedCandidates_sound
#print axioms verifiedCandidates_complete

end CutGeneral
```

### `lean/Conjectures/CutGeneralDecision.lean` (19.3 KB)

```lean
import Conjectures.BinaryComposition
import Conjectures.BinaryProjection
import Conjectures.CutMexDecision
import Mathlib.Logic.Equiv.Fin.Basic
import Mathlib.Data.Nat.ModEq

/-! Uniform finite automata constructions for the general CUT mex test.
The constructions below are executable. No certificate producer or unproved
recognizer correspondence is part of their definitions. -/
namespace CutGeneral
open BinaryAutomata CutFamily

def relabel {Q R : Type} (e : Q ≃ R) (A : BinaryAutomata.DFA Q) :
    BinaryAutomata.DFA R := {
  step := fun q d => e (A.step (e.symm q) d)
  start := e A.start
  final := fun q => A.final (e.symm q)
}

theorem relabel_run {Q R : Type} (e : Q ≃ R) (A : BinaryAutomata.DFA Q)
    (s : Q) (w : List Digit) :
    (relabel e A).runFrom (e s) w=e (A.runFrom s w) := by
  induction w generalizing s with
  | nil => rfl
  | cons d ds ih =>
    simpa only [DFA.runFrom,relabel,Equiv.symm_apply_apply] using ih (A.step s d)

theorem relabel_accepts {Q R : Type} (e : Q ≃ R) (A : BinaryAutomata.DFA Q)
    (w : List Digit) : (relabel e A).accepts w=A.accepts w := by
  change A.final (e.symm ((relabel e A).runFrom (e A.start) w))=A.accepts w
  rw [relabel_run,Equiv.symm_apply_apply]
  rfl

/-- A uniformly usable finite automaton, with its finite state count. -/
structure Machine where
  size : Nat
  dfa : BinaryAutomata.DFA (Fin size)

def Machine.accepts (A : Machine) (w : List Digit) : Bool := A.dfa.accepts w

def Machine.boolean (A B : Machine) (op : Bool → Bool → Bool) : Machine :=
  ⟨A.size*B.size,relabel finProdFinEquiv (A.dfa.product B.dfa op)⟩

theorem Machine.boolean_accepts (A B : Machine) (op : Bool → Bool → Bool)
    (w : List Digit) : (A.boolean B op).accepts w=op (A.accepts w) (B.accepts w) := by
  exact (relabel_accepts _ _ w).trans (DFA.product_accepts _ _ _ w)

def Machine.reject : Machine := ⟨1,⟨fun _ _ => 0,0,fun _ => false⟩⟩

theorem Machine.reject_accepts (w : List Digit) : Machine.reject.accepts w=false := rfl

def Machine.union (A B : Machine) : Machine := A.boolean B (· || ·)

theorem Machine.union_accepts (A B : Machine) (w : List Digit) :
    (A.union B).accepts w=true ↔ A.accepts w=true ∨ B.accepts w=true := by
  rw [Machine.union,Machine.boolean_accepts,Bool.or_eq_true]

def Machine.unions : List Machine → Machine
  | [] => .reject
  | A::As => A.union (Machine.unions As)

theorem Machine.unions_accepts (As : List Machine) (w : List Digit) :
    (Machine.unions As).accepts w=true ↔ ∃ A∈As, A.accepts w=true := by
  induction As with
  | nil => simp [Machine.unions,Machine.reject_accepts]
  | cons A As ih => simp [Machine.unions,Machine.union_accepts,ih]

def pairEncoding (M K : Nat) : PairEncoding M K (M*K) where
  left := fun s => (finProdFinEquiv.symm s).1
  right := fun s => (finProdFinEquiv.symm s).2
  pack := fun a b => finProdFinEquiv (a,b)
  left_pack := by intros; simp
  right_pack := by intros; simp
  pack_parts := fun s => finProdFinEquiv.apply_symm_apply s

def tripleEquiv (L R : Nat) : (Fin L × Fin R) × Fin 2 ≃ Fin (L*R*2) :=
  (Equiv.prodCongr finProdFinEquiv (Equiv.refl _)).trans finProdFinEquiv

def productEncoding (L R : Nat) : ProductEncoding L R (L*R*2) where
  left := fun s => ((tripleEquiv L R).symm s).1.1
  right := fun s => ((tripleEquiv L R).symm s).1.2
  carry := fun s => ((tripleEquiv L R).symm s).2
  pack := fun a b c => tripleEquiv L R ((a,b),c)
  left_pack := by intros; simp
  right_pack := by intros; simp
  carry_pack := by intros; simp
  pack_parts := by intro s; simp

theorem mask_bound (N : Nat) (l : List Nat) (hl : ∀ i∈l, i<N) :
    maskOfList l<2^N := by
  apply Nat.lt_pow_two_of_testBit
  intro i hi
  have hn : (maskOfList l).testBit i≠true := by
    intro ht
    exact Nat.not_lt_of_ge hi (hl i ((maskOfList_mem l i).mp ht))
  cases h : (maskOfList l).testBit i <;> simp_all

theorem mask_fin_bound {N : Nat} (l : List (Fin N)) :
    maskOfList (l.map Fin.val)<2^N := by
  apply mask_bound
  intro i hi
  obtain ⟨s,_,rfl⟩ := List.mem_map.mp hi
  exact s.isLt

theorem nextMask_bound {N : Nat} (A : BinaryAutomata.NFA N) (S : Nat) (d : Digit) :
    A.nextMask S d<2^N := by
  apply mask_bound
  intro i hi
  obtain ⟨s,_,hs⟩ := List.mem_flatMap.mp hi
  split at hs
  · obtain ⟨t,_,rfl⟩ := List.mem_map.mp hs
    exact t.isLt
  · simp at hs

/-- The complete subset construction, without minimization or external data. -/
def determinize {N : Nat} (A : BinaryAutomata.NFA N) (hs : A.startMask<2^N) : Machine :=
  ⟨2^N,{
    step := fun S d => ⟨A.nextMask S.val d,nextMask_bound A S.val d⟩
    start := ⟨A.startMask,hs⟩
    final := fun S => A.acceptMask S.val
  }⟩

theorem determinize_run {N : Nat} (A : BinaryAutomata.NFA N) (hs : A.startMask<2^N)
    (S : Fin (2^N)) (w : List Digit) :
    ((determinize A hs).dfa.runFrom S w).val=A.runFrom S.val w := by
  induction w generalizing S with
  | nil => rfl
  | cons d ds ih => exact ih _

theorem determinize_accepts {N : Nat} (A : BinaryAutomata.NFA N) (hs : A.startMask<2^N)
    (w : List Digit) : (determinize A hs).accepts w=A.accepts w := by
  exact congrArg A.acceptMask (determinize_run A hs ⟨A.startMask,hs⟩ w)

theorem run_append {Q : Type} (A : BinaryAutomata.DFA Q) (s : Q) (a b : List Digit) :
    A.runFrom s (a++b)=A.runFrom (A.runFrom s a) b := by
  induction a generalizing s with
  | nil => rfl
  | cons d ds ih => exact ih _

def Machine.pad (A : Machine) (D : Nat) : Machine :=
  ⟨A.size,{A.dfa with start := A.dfa.runFrom A.dfa.start (List.replicate D 0)}⟩

theorem restart_run {Q : Type} (A : BinaryAutomata.DFA Q) (t s : Q) (w : List Digit) :
    ({A with start := t} : BinaryAutomata.DFA Q).runFrom s w=A.runFrom s w := by
  induction w generalizing s with
  | nil => rfl
  | cons d ds ih => exact ih (A.step s d)

theorem Machine.pad_accepts (A : Machine) (D : Nat) (w : List Digit) :
    (A.pad D).accepts w=A.accepts (List.replicate D 0++w) := by
  change A.dfa.final (({A.dfa with start := A.dfa.runFrom A.dfa.start (List.replicate D 0)} :
    BinaryAutomata.DFA (Fin A.size)).runFrom (A.dfa.runFrom A.dfa.start (List.replicate D 0)) w)=_
  rw [restart_run]
  rw [←run_append]
  rfl

theorem decodeHigh_zero_prefix (bit : Digit → Nat) (hz : bit 0=0)
    (D : Nat) (w : List Digit) :
    decodeHigh bit (List.replicate D 0++w)=decodeHigh bit w := by
  induction D with
  | zero => rfl
  | succ D ih =>
    simp only [List.replicate_succ,List.cons_append,decodeHigh_cons,hz,Nat.zero_mul,Nat.zero_add,ih]

theorem zero_prefix_size (D : Nat) (w : List Digit) :
    decodeHigh sizeBit (List.replicate D 0++w)=decodeHigh sizeBit w :=
  decodeHigh_zero_prefix sizeBit rfl D w

theorem zero_prefix_value (D : Nat) (w : List Digit) :
    decodeHigh valueBit (List.replicate D 0++w)=decodeHigh valueBit w :=
  decodeHigh_zero_prefix valueBit rfl D w

theorem sum_start_bound (A B : Machine) :
    (sumMachine (productEncoding A.size B.size) A.dfa B.dfa
      (fun _ => false) (fun _ => false)).startMask<2^(A.size*B.size*2) :=
  mask_fin_bound [(productEncoding A.size B.size).pack A.dfa.start B.dfa.start 0]

def Machine.sum (A B : Machine) (D : Nat) : Machine :=
  let E := productEncoding A.size B.size
  let N := sumMachine E A.dfa B.dfa (fun _ => false) (fun _ => false)
  (determinize N (sum_start_bound A B)).pad D

theorem Machine.sum_accepts (A B : Machine) (D : Nat) (w : List Digit) :
    (A.sum B D).accepts w=true ↔
      ∃ cols : List Column, cols.map Column.out=List.replicate D 0++w ∧
        A.accepts (cols.map Column.left)=true ∧ B.accepts (cols.map Column.right)=true ∧
        leftSize cols+rightSize cols=outSize cols ∧
        leftValue cols ^^^ rightValue cols=outValue cols := by
  unfold Machine.sum
  rw [Machine.pad_accepts,determinize_accepts]
  exact sum_accepts_iff _ _ _ _ _ (by simp) (by simp) _

theorem lower_start_bound (A : Machine) :
    (projectionMachine (pairEncoding A.size 3) A.dfa).startMask<2^(A.size*3) :=
  mask_fin_bound [(pairEncoding A.size 3).pack A.dfa.start 1]

def Machine.lower (A : Machine) (D : Nat) : Machine :=
  let E := pairEncoding A.size 3
  let N := projectionMachine E A.dfa
  (determinize N (lower_start_bound A)).pad D

theorem Machine.lower_accepts (A : Machine) (D : Nat) (w : List Digit) :
    (A.lower D).accepts w=true ↔
      ∃ cols : List Column, cols.map Column.out=List.replicate D 0++w ∧
        A.accepts (cols.map Column.left)=true ∧
        leftSize cols=outSize cols ∧ outValue cols<leftValue cols := by
  unfold Machine.lower
  rw [Machine.pad_accepts,determinize_accepts]
  exact projection_accepts_iff _ _ _

def Graph (f : Nat → Nat) (A : Machine) : Prop :=
  ∀ w, A.accepts w=true ↔
    0<decodeHigh sizeBit w ∧ decodeHigh valueBit w=f (decodeHigh sizeBit w)

def Piles (f : Nat → Nat) (p n g : Nat) : Prop :=
  ∃ l : List Nat, (∀ h∈l, 0<h) ∧ l.length=p ∧ l.sum=n ∧ xorList (l.map f)=g

def RecognizesPiles (f : Nat → Nat) (A : Machine) (p : Nat) : Prop :=
  ∀ w, A.accepts w=true ↔ Piles f p (decodeHigh sizeBit w) (decodeHigh valueBit w)

theorem graph_recognizes_one (f : Nat → Nat) (A : Machine) (hA : Graph f A) :
    RecognizesPiles f A 1 := by
  intro w
  rw [hA]
  constructor
  · rintro ⟨hn,hg⟩
    refine ⟨[decodeHigh sizeBit w],?_,rfl,by simp,?_⟩
    · intro h hh
      simpa only [List.mem_singleton.mp hh] using hn
    · simpa only [List.map_singleton,xorList,Nat.xor_zero] using hg.symm
  · rintro ⟨l,hpos,hlen,hsum,hxor⟩
    cases l with
    | nil => simp at hlen
    | cons h hs =>
      have hhs : hs=[] := List.eq_nil_of_length_eq_zero (by simpa using hlen)
      subst hs
      have hn : h=decodeHigh sizeBit w := by simpa using hsum
      have hg : f h=decodeHigh valueBit w := by simpa [xorList] using hxor
      refine ⟨?_,?_⟩
      · rw [←hn]
        exact hpos h (by simp)
      · rw [←hn]
        exact hg.symm

theorem values_sum_bound (f : Nat → Nat) (C : Nat)
    (hf : ∀ n, 0<n → f n≤C*n) (l : List Nat) (hl : ∀ h∈l, 0<h) :
    (l.map f).sum≤C*l.sum := by
  induction l with
  | nil => simp
  | cons h l ih =>
    have hh := hf h (hl h (by simp))
    have ht := ih (fun h hh => hl h (by simp [hh]))
    simp only [List.map_cons,List.sum_cons,Nat.mul_add]
    omega

theorem values_xor_bound (f : Nat → Nat) (C : Nat)
    (hf : ∀ n, 0<n → f n≤C*n) (l : List Nat) (hl : ∀ h∈l, 0<h) :
    xorList (l.map f)≤C*l.sum :=
  (xorList_le_sum (l.map f)).trans (values_sum_bound f C hf l hl)

theorem padded_bound (C D : Nat) (hC : C<2^D) (w : List Digit)
    (n : Nat) (hn : n≤C*decodeHigh sizeBit w) :
    n<2^(List.replicate D (0 : Digit)++w).length := by
  have hw := decodeHigh_bound sizeBit sizeBit_bound w
  calc
    n≤C*decodeHigh sizeBit w := hn
    _≤C*2^w.length := Nat.mul_le_mul_left C (Nat.le_of_lt hw)
    _<2^D*2^w.length := Nat.mul_lt_mul_of_pos_right hC (by positivity)
    _=2^(List.replicate D (0 : Digit)++w).length := by
      simp only [List.length_append,List.length_replicate,pow_add]

/-- A fixed computable number of leading zero columns makes every hidden
pile value fit, even when the candidate exceeds the pile size. -/
theorem sum_recognizes_successor (f : Nat → Nat) (A B : Machine) (p C D : Nat)
    (hCpos : 1≤C) (hC : C<2^D) (hf : ∀ n, 0<n → f n≤C*n)
    (hA : RecognizesPiles f A p) (hB : Graph f B) :
    RecognizesPiles f (A.sum B D) (p+1) := by
  intro w
  rw [Machine.sum_accepts]
  constructor
  · rintro ⟨cols,hout,ha,hb,hsum,hxor⟩
    obtain ⟨ls,hpos,hlen,hls,hgls⟩ := (hA _).mp ha
    obtain ⟨hrpos,hgr⟩ := (hB _).mp hb
    have hoN : outSize cols=decodeHigh sizeBit w := by
      unfold outSize
      rw [hout,zero_prefix_size]
    have hoG : outValue cols=decodeHigh valueBit w := by
      unfold outValue
      rw [hout,zero_prefix_value]
    let r := rightSize cols
    refine ⟨r::ls,?_,by simp [hlen],?_,?_⟩
    · intro h hh
      rcases List.mem_cons.mp hh with rfl | hh
      · exact hrpos
      · exact hpos h hh
    · simp only [List.sum_cons]
      change ls.sum=leftSize cols at hls
      rw [hls]
      dsimp [r]
      omega
    · simp only [List.map_cons,xorList]
      change xorList (ls.map f)=leftValue cols at hgls
      rw [hgls]
      change rightValue cols=f r at hgr
      rw [←hgr,Nat.xor_comm,hxor,hoG]
  · rintro ⟨l,hpos,hlen,hsum,hxor⟩
    cases l with
    | nil => simp at hlen
    | cons r ls =>
      have hrpos := hpos r (by simp)
      have hlspos : ∀ h∈ls, 0<h := fun h hh => hpos h (by simp [hh])
      have hlenls : ls.length=p := by simpa using hlen
      have hsum' : ls.sum+r=decodeHigh sizeBit w := by simpa [Nat.add_comm] using hsum
      have hxor' : xorList (ls.map f) ^^^ f r=decodeHigh valueBit w := by
        simpa only [List.map_cons,xorList,Nat.xor_comm] using hxor
      let z : List Digit := List.replicate D 0++w
      have hzN : decodeHigh sizeBit z=decodeHigh sizeBit w := zero_prefix_size D w
      have hzG : decodeHigh valueBit z=decodeHigh valueBit w := zero_prefix_value D w
      have hmul : decodeHigh sizeBit w≤C*decodeHigh sizeBit w := by
        simpa using Nat.mul_le_mul_right (decodeHigh sizeBit w) hCpos
      have hls : C*ls.sum≤C*decodeHigh sizeBit w := Nat.mul_le_mul_left C (by omega)
      have hr : C*r≤C*decodeHigh sizeBit w := Nat.mul_le_mul_left C (by omega)
      have hnL : ls.sum<2^z.length := padded_bound C D hC w ls.sum (by omega)
      have hnR : r<2^z.length := padded_bound C D hC w r (by omega)
      have hgL : xorList (ls.map f)<2^z.length := padded_bound C D hC w _
        ((values_xor_bound f C hf ls hlspos).trans hls)
      have hgR : f r<2^z.length := padded_bound C D hC w _ ((hf r hrpos).trans hr)
      let a := encodeHigh z.length ls.sum (xorList (ls.map f))
      let b := encodeHigh z.length r (f r)
      obtain ⟨haN,haG⟩ := encodeHigh_correct z.length ls.sum (xorList (ls.map f)) hnL hgL
      obtain ⟨hbN,hbG⟩ := encodeHigh_correct z.length r (f r) hnR hgR
      change decodeHigh sizeBit a=ls.sum at haN
      change decodeHigh valueBit a=xorList (ls.map f) at haG
      change decodeHigh sizeBit b=r at hbN
      change decodeHigh valueBit b=f r at hbG
      have ha : A.accepts a=true := by
        apply (hA a).mpr
        rw [haN,haG]
        exact ⟨ls,hlspos,hlenls,rfl,rfl⟩
      have hb : B.accepts b=true := by
        apply (hB b).mpr
        rw [hbN,hbG]
        exact ⟨hrpos,rfl⟩
      obtain ⟨cols,hl,hr,ho⟩ := columns_of_words a b z (encodeHigh_length _ _ _) (encodeHigh_length _ _ _)
      refine ⟨cols,ho,by rw [hl]; exact ha,by rw [hr]; exact hb,?_,?_⟩
      · change decodeHigh sizeBit (cols.map Column.left)+decodeHigh sizeBit (cols.map Column.right)=
          decodeHigh sizeBit (cols.map Column.out)
        rw [hl,hr,ho,haN,hbN,hzN]
        exact hsum'
      · change decodeHigh valueBit (cols.map Column.left) ^^^ decodeHigh valueBit (cols.map Column.right)=
          decodeHigh valueBit (cols.map Column.out)
        rw [hl,hr,ho,haG,hbG,hzG]
        exact hxor'

theorem lower_correct (f : Nat → Nat) (A : Machine) (C D : Nat)
    (hCpos : 1≤C) (hC : C<2^D) (hf : ∀ n, 0<n → f n≤C*n) (hA : Graph f A) :
    ∀ w, (A.lower D).accepts w=true ↔
      0<decodeHigh sizeBit w ∧ decodeHigh valueBit w<f (decodeHigh sizeBit w) := by
  intro w
  rw [Machine.lower_accepts]
  constructor
  · rintro ⟨cols,hout,ha,hs,hlt⟩
    obtain ⟨hn,hg⟩ := (hA _).mp ha
    have hoN : outSize cols=decodeHigh sizeBit w := by
      unfold outSize
      rw [hout,zero_prefix_size]
    have hoG : outValue cols=decodeHigh valueBit w := by
      unfold outValue
      rw [hout,zero_prefix_value]
    change 0<leftSize cols at hn
    change leftValue cols=f (leftSize cols) at hg
    rw [hs,hoN] at hn hg
    exact ⟨hn,by rw [hoG,hg] at hlt; exact hlt⟩
  · rintro ⟨hn,hlt⟩
    let z : List Digit := List.replicate D 0++w
    have hzN : decodeHigh sizeBit z=decodeHigh sizeBit w := zero_prefix_size D w
    have hzG : decodeHigh valueBit z=decodeHigh valueBit w := zero_prefix_value D w
    have hmul : decodeHigh sizeBit w≤C*decodeHigh sizeBit w := by
      simpa using Nat.mul_le_mul_right (decodeHigh sizeBit w) hCpos
    have hnwidth : decodeHigh sizeBit w<2^z.length := padded_bound C D hC w _ hmul
    have hgwidth : f (decodeHigh sizeBit w)<2^z.length := padded_bound C D hC w _ (hf _ hn)
    let a := encodeHigh z.length (decodeHigh sizeBit w) (f (decodeHigh sizeBit w))
    obtain ⟨haN,haG⟩ := encodeHigh_correct z.length (decodeHigh sizeBit w)
      (f (decodeHigh sizeBit w)) hnwidth hgwidth
    change decodeHigh sizeBit a=decodeHigh sizeBit w at haN
    change decodeHigh valueBit a=f (decodeHigh sizeBit w) at haG
    have ha : A.accepts a=true := (hA a).mpr (by rw [haN,haG]; exact ⟨hn,rfl⟩)
    obtain ⟨cols,hl,_,ho⟩ := columns_of_words a z z (encodeHigh_length _ _ _) rfl
    refine ⟨cols,ho,by rw [hl]; exact ha,?_,?_⟩
    · change decodeHigh sizeBit (cols.map Column.left)=decodeHigh sizeBit (cols.map Column.out)
      rw [hl,ho,haN,hzN]
    · change decodeHigh valueBit (cols.map Column.out)<decodeHigh valueBit (cols.map Column.left)
      rw [hl,ho,haG,hzG]
      exact hlt

def Machine.groups (A : Machine) (D : Nat) : Nat → Machine
  | 0 => A
  | p+1 => (A.groups D p).sum A D

theorem groups_correct (f : Nat → Nat) (A : Machine) (C D : Nat)
    (hCpos : 1≤C) (hC : C<2^D) (hf : ∀ n, 0<n → f n≤C*n) (hA : Graph f A)
    (p : Nat) : RecognizesPiles f (A.groups D p) (p+1) := by
  induction p with
  | zero => exact graph_recognizes_one f A hA
  | succ p ih => exact sum_recognizes_successor f _ A (p+1) C D hCpos hC hf ih hA

def Machine.options (A : Machine) (D : Nat) (cuts : List Nat) : Machine :=
  Machine.unions ((cuts.filter (fun d => 0<d)).map (A.groups D))

theorem options_correct (f : Nat → Nat) (A : Machine) (C D : Nat)
    (hCpos : 1≤C) (hC : C<2^D) (hf : ∀ n, 0<n → f n≤C*n) (hA : Graph f A)
    (cuts : List Nat) : ∀ w, (A.options D cuts).accepts w=true ↔
      OptionValue {d | d∈cuts} f (decodeHigh sizeBit w) (decodeHigh valueBit w) := by
  intro w
  rw [Machine.options,Machine.unions_accepts]
  constructor
  · rintro ⟨B,hB,haccept⟩
    obtain ⟨d,hd,rfl⟩ := List.mem_map.mp hB
    have hd' : d∈cuts ∧ 0<d := by simpa using List.mem_filter.mp hd
    obtain ⟨l,hpos,hlen,hsum,hxor⟩ := (groups_correct f A C D hCpos hC hf hA d w).mp haccept
    refine ⟨l,hpos,by omega,?_,hsum,hxor⟩
    change l.length-1∈cuts
    simpa [hlen] using hd'.1
  · rintro ⟨l,hpos,hlen,hcut,hsum,hxor⟩
    refine ⟨A.groups D (l.length-1),?_,?_⟩
    · apply List.mem_map.mpr
      refine ⟨l.length-1,?_,rfl⟩
      apply List.mem_filter.mpr
      exact ⟨hcut,by simp; omega⟩
    · apply (groups_correct f A C D hCpos hC hf hA (l.length-1) w).mpr
      exact ⟨l,hpos,by omega,hsum,hxor⟩

/-- A terminating finite test for every linearly bounded function with a
supplied exact finite graph. The candidate construction below supplies that graph. -/
def graphTest (A : Machine) (D : Nat) (cuts : List Nat) : Bool :=
  (A.dfa.product (A.options D cuts).dfa (· && ·)).emptyCheck &&
  ((A.lower D).dfa.product (A.options D cuts).dfa (fun a b => a && !b)).emptyCheck

theorem graphTest_correct (f : Nat → Nat) (A : Machine) (C D : Nat)
    (hCpos : 1≤C) (hC : C<2^D) (hf : ∀ n, 0<n → f n≤C*n) (hA : Graph f A)
    (cuts : List Nat) :
    graphTest A D cuts=true ↔ SatisfiesMex {d | d∈cuts} f := by
  rw [graphTest,Bool.and_eq_true]
  exact (CutPeriod.Decision.satisfiesMex_iff_finite_tests {d | d∈cuts} f A.dfa
    (A.lower D).dfa (A.options D cuts).dfa hA
    (lower_correct f A C D hCpos hC hf hA)
    (options_correct f A C D hCpos hC hf hA cuts)).symm

#print axioms graphTest_correct

end CutGeneral
```

