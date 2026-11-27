# 43. Hartke–Stolee–West–Yancey 匹配超额猜想

- **英文原名**: Hartke–Stolee–West–Yancey matching-excess conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/hartke-stolee-west-yancey-matching-excess/`
- **Matched Lean Files**: `lean/Conjectures/HartkeMatchingExcess.lean`

---

## 文字说明与证明

### `README.md`

# Hartke–Stolee–West–Yancey matching-excess conjecture

**Proved.** The edge surplus for graphs with exactly $p$ perfect matchings tends to infinity as $p$ grows. The proof gives a uniform lower bound of order $\sqrt{\log p}$ for both $c_p$ and the minimum over its tail. This answers Conjecture 9.15 in the [public author manuscript](https://dwest.web.illinois.edu/pubs/perfmat.pdf#page=21).

A single deleted edge in a directed path-count gadget turns powers of two into multiples of a Mersenne integer. Binary long division forces many selected return edges even when $p-1$ itself has few binary ones. The separate stronger conjectured rate and the proposed upper bound are not claimed.

- [Complete proof](PROOF.md)
- [Primary sources and review](AUDIT.md)
- [Exact supplementary checks](verify.py)
- [Discovery and review, issue #387](https://github.com/1337isnot1337/solved-conjectures/issues/387)


- [Complete Lean formalization and statement correspondence](FORMALIZATION.md)
- [Lean import root](../../lean/Conjectures/HartkeMatchingExcess.lean)
- [Independent mathematical review](LEAN_REVIEW.md)
- [Independent source-statement review](STATEMENT_REVIEW.md)
- [Exact verification receipt](../../docs/verification/lean-hartke-matching-excess-complete-20261124-162051/receipt.json)

The full conjecture and recorded quantitative bounds are Lean verified for all matching counts. The 22-module closure passed strict source builds, the complete owned/private axiom audit and exact stock-kernel replay. The written proof does not rely on finite checking. Aggregate dependency-artifact, hosted and deployment obligations are tracked separately in [#563](https://github.com/1337isnot1337/solved-conjectures/issues/563). No external refereeing or exclusive priority is claimed.

### `PROOF.md`

# Divergence of the Hartke–Stolee–West–Yancey matching excess

Let $`p`$ be a positive integer. For even $`n`$, let $`f(n,p)`$ be the largest edge count of a finite simple graph on $`n`$ vertices with exactly $`p`$ perfect matchings, when such graphs exist. Dudek and Schmitt proved that $`f(n,p)=n^2/4+c_p`$ for all sufficiently large even $`n`$. Hartke, Stolee, West and Yancey asked whether $`m_p=\min_{q\ge p}c_q`$ tends to infinity. This is Conjecture 9.15 in their [public author manuscript](https://dwest.web.illinois.edu/pubs/perfmat.pdf#page=21).

**Theorem.** For every integer $`p\ge2`$, with $`N=1+\lfloor\log_2(p-1)\rfloor`$,
```math
c_p\ \ge\ \frac{\sqrt{8N+1}-3}{4}.
```
In particular $`c_p\to\infty`$, which is equivalent to $`m_p\to\infty`$. This resolves the stated divergence conjecture. It does not settle the stronger growth questions raised after it, or the separate conjectured exact upper bound on $`c_p`$.

## 1. From a directed path sum to matching excess

For a graph $`G`$ of even order $`n`$, write $`c(G)=|E(G)|-n^2/4`$. Add a new vertex $`x`$ adjacent to every old vertex and a new vertex $`y`$ adjacent only to $`x`$. Every perfect matching of the enlarged graph uses $`xy`$; deleting this edge gives an old perfect matching. The edge count increases by $`n+1`$, exactly the increase in $`n^2/4`$. Iterating proves $`c_p\ge c(G)`$ for every witness $`G`$ with exactly $`p`$ perfect matchings. Equivalently $`c_p`$ is the maximum excess across all feasible even orders. The least threshold $`n_p`$ is the smallest even order at which this maximum is attained, but we do not need to determine it.

Start with a directed graph on $`0,1,\ldots,R`$ with a loop at each vertex, all increasing arcs $`i\to j`$ for $`i<j`$, and extra return arcs $`j\to0`$ for a selected subset $`J\subseteq\{1,\ldots,R\}`$. We will optionally delete one increasing arc. Replace each index $`i`$ by two vertices $`l_i,r_i`$. Make all $`l_i`$ a clique and all $`r_i`$ an independent set; an arc $`i\to j`$, including a loop, gives one undirected cross-edge $`l_ir_j`$. The resulting graph is simple. Every perfect matching uses only cross-edges because the two classes have equal size and the right class is independent. Thus perfect matchings correspond bijectively to cycle covers of the directed graph.

Every nontrivial directed cycle uses a return arc and contains vertex 0. A cycle cover therefore either uses all loops or consists of a single increasing directed path $`0\leadsto j`$, followed by $`j\to0`$, with loops on all unused vertices. If $`w_j`$ is the number of increasing paths from 0 to $`j`$, the number of perfect matchings is exactly
```math
1+\sum_{j\in J}w_j.
```
With loops, clique edges, and all increasing arcs but no returns, the edge count is $`(R+1)+2\binom{R+1}{2}=(R+1)^2`$, so excess is zero. Returns add $`|J|`$ edges; a deleted increasing arc subtracts one.

With no deletion, $`w_j=2^{j-1}`$. Thus if $`w(t)`$ denotes the number of ones in the binary expansion of $`t`$, the authors' binary construction (Theorem 2.3 in the author manuscript) gives
```math
c_p\ge w(p-1).
```

Now choose any integer $`u\ge2`$, take $`R\ge u`$, and delete the increasing arc $`1\to u`$. For $`j<u`$ the path count stays $`2^{j-1}`$. For $`j=u`$ the only lost path is $`0\to1\to u`$. For $`j>u`$, the lost paths must use 1 and $`u`$ consecutively, so the only freely chosen interior vertices lie in $`u+1,\ldots,j-1`$, and their number is $`2^{j-u-1}`$. Hence
```math
 (w_1,\ldots,w_u)=(1,2,\ldots,2^{u-2},\,2^{u-1}-1),\qquad
 w_{u+h}=(2^u-1)2^{h-1}\quad(h\ge1).
```
The first $`u-1`$ weights represent every integer in $`[0,2^{u-1}-1]`$ as a subset sum. Including the last early weight shifts this interval by $`2^{u-1}-1`$, so all integers in $`[0,2^u-2]`$ are represented, including both endpoints. In the case $`u=2`$ the early weights are $`(1,1)`$, and the same conclusion holds.

For $`t=p-1`$, divide $`t=(2^u-1)Q+r`$, where $`0\le r<2^u-1`$. Use the early weights to represent $`r`$ and later weights to represent $`(2^u-1)Q`$ according to the binary expansion of $`Q`$. Take $`R=u+\operatorname{bitlength}(Q)`$, with $`\operatorname{bitlength}(0)=0`$. This gives exactly $`p`$ perfect matchings and excess at least $`w(Q)-1`$. Thus for every $`u\ge2`$,
```math
 c_p\ \ge\ w\!\left(\left\lfloor\frac{p-1}{2^u-1}\right\rfloor\right)-1.
 \tag{1}
```

## 2. Mersenne division of a sparse binary integer

Let $`t\ge1`$ have binary length $`N`$ and $`k=w(t)`$ ones. Set $`u=k+1`$ and $`M=2^u-1`$.

**Residue fact.** No positive integer with fewer than $`u`$ binary ones is divisible by $`M`$. Indeed, reduce the exponents of its powers of 2 modulo $`u`$. Whenever a position has at least two summands, replace two copies of $`2^i`$ by one copy of $`2^{(i+1)\bmod u}`$. This preserves the residue modulo $`M`$, decreases the number of summands, and does not remove the last summand. At termination there are between one and $`u-1`$ summands in distinct positions from 0 through $`u-1`$. Their sum is strictly between 0 and $`M`$, proving the fact.

Read the bits of $`t`$ from left to right in binary long division by $`M`$, allowing leading zeros in the quotient output. Each maximal nonempty zero run begins just after a prefix of $`t`$ with between one and $`k<u`$ binary ones. Its current remainder $`r`$ therefore satisfies $`1\le r<M`$. Consume $`u`$ zero bits together. This multiplies the remainder by $`2^u=M+1`$, so the next $`u`$ quotient bits encode the integer $`r`$, and the remainder is still $`r`$. Consequently each complete block of $`u`$ zeros in that run supplies at least one quotient one. No alignment to a fixed partition into $`u`$-bit blocks is required: consecutive long-division output positions are grouped exactly where the zero run begins.

There are at most $`k`$ such runs, including any run at the end; there is no leading zero run because the binary expansion begins with a one. Their lengths sum to $`N-k`$. Each run of length $`L`$ loses at most $`u-1=k`$ bits when partitioned into complete blocks, and the counted quotient positions are disjoint. Therefore
```math
w\!\left(\left\lfloor t/M\right\rfloor\right)\ \ge\
\frac{N-k-k^2}{k+1}=\frac{N}{k+1}-k.
```
The statement also holds for an all-ones expansion (there are no runs, and the right-hand side is nonpositive).

Set $`C=c_p`$ and $`t=p-1`$. The original binary construction gives $`C\ge k`$, and (1) gives $`C\ge N/(k+1)-k-1`$. Rearranging,
```math
N\le (C+k+1)(k+1)\le (2C+1)(C+1).
```
Solving this quadratic inequality yields the claimed bound. Since $`N`$ is nondecreasing and unbounded in $`p`$, the same explicit lower bound with $`N=\operatorname{bitlength}(p-1)`$ also holds for the minimum $`m_p`$ of the tail.

### `FORMALIZATION.md`

# Hartke–Stolee–West–Yancey matching-excess conjecture

## Status and exact result

The full Conjecture 9.15 is formalized for actual finite simple graphs, with
the quantitative lower bound recorded in the existing proof. The import
root is [`Conjectures.HartkeMatchingExcess`](../../lean/Conjectures/HartkeMatchingExcess.lean).
This is one completed existing result; modules, auxiliary bounds and
quantitative restatements are not separate results.

For a positive integer $`p`$, let $`f(2n,p)`$ be the maximum edge count of a
simple graph on $`2n`$ vertices with exactly $`p`$ perfect matchings, whenever
such graphs exist. The formalization proves the existence and uniqueness
of an integer $`c_p`$ such that $`f(2n,p)=n^2+c_p`$ for every sufficiently
large $`n`$. It then defines and proves attainment of the actual tail
minimum $`m_p=\min_{q\ge p}c_q`$, and proves

```math
\lim_{p\to\infty}m_p=+\infty.
```

For every $`p\ge2`$, writing $`N=1+\lfloor\log_2(p-1)\rfloor`$, Lean also
proves both recorded estimates:

```math
c_p\ge\frac{\sqrt{8N+1}-3}{4},\qquad
m_p\ge\frac{\sqrt{8N+1}-3}{4}.
```

There is no fixed graph size, finite input range, subsequence restriction,
or unproved construction or stabilization premise. The stronger growth
question after Conjecture 9.15 and the separate proposed exact upper bound
are outside this result.

## Source and attribution

Stephen G. Hartke, Derrick Stolee, Douglas B. West and Matthew Yancey posed
Conjecture 9.15 on printed page 21 of the author manuscript dated 5 May 2011,
*Extremal graphs with a given number of perfect matchings*. The final article
appeared in *Journal of Graph Theory* 73(4) (2013), 449–468,
[DOI 10.1002/jgt.21687](https://doi.org/10.1002/jgt.21687).
The [public author manuscript](https://dwest.web.illinois.edu/pubs/perfmat.pdf#page=21)
was read directly for the exact target and definitions.

The argument formalized here is the existing [PROOF.md](PROOF.md),
contributed by Cinna Davis in commit
[`a84f0efd3a7899a73c78019e48b3dfdf62e6a0d7`](https://github.com/1337isnot1337/solved-conjectures/commit/a84f0efd3a7899a73c78019e48b3dfdf62e6a0d7).
Its SHA256 is `f1e48357ca480242f69e8ffdf75ab0fa9611f95d25a3e6e9d3244a7d92bb5f25`.
The written argument is preserved. The binary construction is credited to
the original authors, the two-vertex extension to Hetyei, and the original
stabilization theorem to Dudek and Schmitt. The formalization supplies the
boundedness and stabilization bridges directly, without assuming those
prior theorems. This is not a new-priority claim for the elementary upper
bound used in that bridge. The bounded literature search and unresolved
historical priority qualifications in [AUDIT.md](AUDIT.md) remain in force.

## Statement correspondence

| Source object or assertion | Lean definition or theorem | Scope |
| :--- | :--- | :--- |
| A perfect matching of a simple graph | `PerfectMatching`, `perfectMatchingCount` | Actual Mathlib subgraphs satisfying the spanning perfect-matching predicate; no proxy count |
| Edge excess at even order $`2n`$ | `graphExcess n G` | Integer edge cardinality minus $`n^2`$ |
| Maximum over all feasible even orders | `excessValues`, `matchingExcess_attained` | All simple graphs on `Fin n ⊕ Fin n`, for every `n`; labels impose no split-graph restriction |
| Exact finite-order extremum $`f(2n,p)`$ | `extremalEdges` | Finite maximum over all simple graphs with exactly `p` perfect matchings |
| Eventual constant $`c_p`$ | `extremalEdges_eventually`, `matchingExcess_unique` | Existence, all sufficiently large orders, and uniqueness proved |
| Tail minimum $`m_p`$ | `tailValues`, `tailMinimum_attained` | Minimum of every `c_q` with `q ≥ p`, attained for every positive `p` |
| Full Conjecture 9.15 | `conjecture_9_15` | `Filter.Tendsto tailMinimum Filter.atTop Filter.atTop` |
| Literal eventual-constant formulation | `conjecture_9_15_eventual` | The same conclusion for any constants specified by the exact eventual formula |
| Recorded quantitative bounds | `matchingExcess_sqrt_lower_bound`, `tailMinimum_sqrt_lower_bound` | Every `p ≥ 2`; `matchingExcess_log_lower_bound` supplies the integer-log version |

All names in the table are in namespace `HartkeMatchingExcess`. The empty
family convention in `extremalEdges` is zero, but the eventual theorem
proves existence of suitable graphs at every order where it is used.
The behavior at `p=0` has no role in the positive-count statements or limit.

## Checked proof chain

The arithmetic modules prove binary-weight subadditivity, the sparse
Mersenne residue fact and the all-input long-division estimate. The residue
proof folds high and low binary blocks. The division proof uses the bit
length of the nonzero remainder as a potential. These are proved
implementations of the recorded cyclic-carry and zero-run argument.

The split graph is a literal finite simple graph. Its right class is
independent and has the same size as the left clique, so every perfect
matching uses cross edges. A proved equivalence identifies these matchings
with permitted permutations. Removing or inserting the final path vertex
is another equivalence, yielding the exact path recurrence and
$`1+\sum_{j\in J}w_j`$ matching-count formula.

The base unordered-edge set is bijective with ordered index pairs. Return
edges are proved new, and deletion removes exactly the specified increasing
edge. The undeleted and deleted path formulas follow from the established
recurrence. The early weights represent every residue below $`2^u-1`$,
including $`u=2`$; disjoint later binary positions represent the quotient.
Thus `binary_graph_witness` and `deleted_graph_witness` produce actual
graphs for every input, with exactly the required matching count and excess.

To discharge the extremal boundedness dependency, fix a perfect matching
with mate involution. Let $`A`$ be the ordered graph edges outside that
matching, $`T`$ apply the mate map to both endpoints, and $`U`$ contain all
ordered pairs excluding a vertex and its mate. Then
$`\lvert A\rvert=2\lvert E\rvert-2n`$,
$`\lvert U\rvert=4n(n-1)`$, and
$`2\lvert A\rvert\le\lvert U\rvert+\lvert A\cap T(A)\rvert`$.
Every pair in the intersection switches an alternating four-cycle to a
different perfect matching. Each output has at most four ordered-pair
preimages. Lean proves all these cardinality statements, hence
$`\lvert E(G)\rvert\le n^2+\Phi(G)-1`$.

Consequently the nonempty set of integer excesses is bounded above and
attains its supremum. The actual Hetyei extension has inverse matching
extension/restriction maps and adds exactly $`2n+1`$ edges. Relabeling and
iteration preserve excess at every larger even order. This proves the
source's eventual finite-order formula and identifies its unique constant.

The two graph witnesses now discharge both hypotheses of the arithmetic
bound. The resulting quadratic inequality gives the square-root estimate.
The explicit uniform cutoff

```math
p\ge2^{(2B+1)(B+1)}+1\quad\Longrightarrow\quad c_p>B
```

holds for every natural $`B`$. Since it applies to every later matching
count, it proves the same cutoff for the attained tail minimum and yields
the full limit theorem.

## Verification and review

All 22 frozen modules passed fresh strict Lean 4.35.0 builds. The complete all-owned/private audit checked 505 declarations, including 435 theorems and 32 private declarations, and all 42 required endpoints. Only `propext`, `Classical.choice`, and `Quot.sound` were permitted. Stock `leanchecker -v` replayed exactly the 22-module closure successfully. No `sorry`, `admit`, unproved project axiom or native-computation axiom is used. The [receipt](../../docs/verification/lean-hartke-matching-excess-complete-20261124-162051/receipt.json) binds the sources, tools, controls, declaration inventory and exact replay set.

The [frozen manifest](../../docs/verification/lean-hartke-matching-excess-complete-20261124-162051/frozen-sources.json)
binds all 22 sources and 42 required endpoints. The
[independent mathematical review](LEAN_REVIEW.md) covers the full graph,
arithmetic and extremal chain; the [independent statement review](STATEMENT_REVIEW.md)
checks the original conjecture, actual matching predicate, maximum,
eventual formula and tail quantifiers. These are independent automated
reviews, not claims of external peer review. The [final independent evidence validation](../../docs/verification/lean-hartke-matching-excess-complete-20261124-162051/FINAL_INDEPENDENT_VALIDATION.json) rehashes the sources, objects, tools and logs, independently reparses the audit and replay set, and binds both separate reviews to the frozen proof receipt.

The portable scoped check is:

```sh
cd lean
lake env python3 ../scripts/verify_hartke_matching_excess.py
```

It strictly rebuilds the exact local closure, checks every owned declaration
including private declarations for transitive axioms, verifies all required
endpoints, and replays exactly that closure with the pinned stock checker.
The dedicated workflow preserves its logs and receipt. The original
[verify.py](verify.py) remains a supplementary finite diagnostic and is not
used to prove the general result.

The scoped proof gate, aggregate repository gate, hosted workflows and
public deployment are separate statuses. The aggregate dependency-artifact
blocker and hosting follow-up are tracked in
[#563](https://github.com/1337isnot1337/solved-conjectures/issues/563).
The preserved startup failures occurred before any Lean source build;
the successful proof gate uses an isolated writable evidence directory and
read-only shared packages. Exact-tree site checks are recorded with the publication package. The [aggregate blocker reuse record](../../docs/verification/lean-hartke-matching-excess-complete-20261124-162051/aggregate-blocker-reuse.json) preserves the prior protected failure in the unchanged dependency-artifact phase; it does not claim a fresh aggregate run or pass for this candidate.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/HartkeMatchingExcess.lean` (1.3 KB)

```lean
import Conjectures.HartkeMatchingExcessStatement

/-!
# Hartke–Stolee–West–Yancey matching-excess conjecture

Full formalization of the existing repository argument by Cinna Davis
(commit a84f0efd3a7899a73c78019e48b3dfdf62e6a0d7). The original target is
Conjecture 9.15, printed page 21 of Hartke, Stolee, West and Yancey's author
manuscript dated 5 May 2011, *Extremal graphs with a given number of perfect
matchings* (published in Journal of Graph Theory 73(4), 2013, 449–468).

`HartkeMatchingExcess.conjecture_9_15` proves that the minimum of the
actual eventual graph-excess constants over every tail tends to infinity.
`matchingExcess_sqrt_lower_bound` and `tailMinimum_sqrt_lower_bound` prove
the recorded quantitative bound for every positive matching count at least
two. `extremalEdges_eventually` and `matchingExcess_unique` identify these
constants by the exact maximum edge count over all finite simple graphs.

The binary construction is credited to Hartke, Stolee, West and Yancey,
the two-vertex extension to Hetyei, and the original stabilization theorem
to Dudek and Schmitt. The formal proof supplies the boundedness and
stabilization bridges directly, using an alternating four-cycle count.
Historical priority remains as qualified in the entry's source audit.
The stronger growth questions and proposed exact upper bound are not claimed.
-/
```

