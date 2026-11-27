# 38. Li 色对称函数符号猜想

- **英文原名**: Li's chromatic symmetric function signs
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/li-coefficient-sign/`
- **Matched Lean Files**: None

---

## 文字说明与证明

### `README.md`

# Chromatic symmetric functions: a non-spider counterexample to Li's coefficient-sign prediction

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

**Status:** main counterexample conclusions verified in Lean and registered. The complete 44-module source, literal-statement, owned and raw-proof-occurrence audits, and stock-kernel checks have passed with authenticated artifacts. The note remains unrefereed, and apparent novelty in the *non-spider* class remains subject to independent literature review.

A tree on 31 vertices with maximum degree 4 has all 6,842 connected partition types and satisfies

```math
[e_3e_2^{14}]X_T = 29 > 0, \qquad b_{(3,2^{14})}(T)=8.
```

Here `X_T` is the chromatic symmetric function, and `b_lambda(T)` is the number of connected partitions of type `lambda`. The tree is neither a spider nor a caterpillar. It answers **Problem 4.9** and the **first question of Problem 4.6** of [Ethan Y. H. Li, *A quantitative way to e-positivity of trees*, arXiv:2503.09484v2](https://arxiv.org/abs/2503.09484v2) in the negative, even under the non-spider restriction emphasized in the paper.

The result does **not** refute the Dahlberg--She--van Willigenburg conjecture that every tree of maximum degree at least 4 is not `e`-positive. Indeed, another coefficient of this tree is negative:

```math
[e_2^8e_3^5]X_T=-6304.
```

## The explicit tree

The vertex set is `{0, 1, ..., 30}`. Consecutive vertices along the following five paths are adjacent:

```text
(0, 1)
(0, 2, 3)
(0, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14)
(8, 15)
(0, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30)
```

Vertex 0 is the unique vertex of degree 4 and is adjacent to only **one** leaf. Vertex 8 has degree 3. These facts defeat the proposed two-leaf necessity in the first question of Li's Problem 4.6 and rule out the spider class. This tree does not refute the second question of Problem 4.6, which asks about uniqueness of the degree-4 vertex. The separate informal prediction contradicted by `b_(3,2^14)(T)=8` is that this partition count equals 1.

## Files and verification

- [`proof.pdf`](proof.pdf): the original three-page note, with the original Python verifier embedded as a PDF attachment.
- [`PROOF.md`](PROOF.md): text of the proof, with its hypotheses and coefficient calculation.
- [`LEAN.md`](LEAN.md): exact theorem statements, finite-colour scope, attribution, and verification procedure for the Lean development.
- [`verify.py`](verify.py): original verifier, extracted byte-for-byte from the PDF; uses the Python standard library.
- [`independent_check.py`](independent_check.py): independent calculation of the coefficient using bipartition parity and vertex deletion.
- [`NOVELTY.md`](NOVELTY.md): scoped prior-art search and the reasons not to claim broader novelty.

Run:

```bash
python3 results/li-coefficient-sign/verify.py
python3 results/li-coefficient-sign/independent_check.py
```

The main verifier counts all `2^30` edge subsets by exact dynamic programming, certifies representative cuts for all 6,842 integer partitions of 31, finds eight triple-plus-pairs partitions, and checks the elementary coefficients both from edge-cut expansions and from five independent exact proper-coloring evaluations.

## Lean statement coverage

The Lean development assembles the tree properties, coverage of every connected partition type, and the exact triple-plus-pairs count in `LiCounterexample.counterexample`. Its blocks are actual nonempty, pairwise disjoint vertex sets covering the tree; connectivity is expressed by walks whose vertices remain in the block. The additional equivalence `LiConnectedPartitions.cutPartitionEquiv` identifies deleted-edge subsets with all such connected vertex partitions. Its cardinality theorem gives `2^30 = 1,073,741,824` connected vertex partitions in total, while 6,842 counts their distinct block-size types.

The coefficient development starts from the finite proper-colouring polynomial and uses Mathlib's inverse elementary-symmetric algebra equivalence. It proves each coefficient below for every finite colour set of cardinality at least 31:

| Elementary monomial | Coefficient |
| --- | ---: |
| `e₂¹⁴ e₃` | `29` |
| `e₂¹¹ e₃³` | `83` |
| `e₂⁸ e₃⁵` | `−6304` |
| `e₂⁵ e₃⁷` | `−6800` |
| `e₂² e₃⁹` | `−8384` |

These are the five degree-31 monomials using only `e₂` and `e₃`; the table is not the complete elementary expansion. The negative entry also yields a theorem that the full elementary coordinates are not coefficientwise nonnegative.

The finite-colour stability theorems identify the intended stable coefficients. The development does not construct a separate infinite-variable symmetric-function ring. The threshold 31 is the degree bound used in the transfer theorems; no minimal-colour claim is made for these particular coefficients.

The original 38-module development is by [aadrianvv](https://github.com/aadrianvv), contributed in [PR #35](https://github.com/1337isnot1337/solved-conjectures/pull/35). The six additional modules and verification work are coordinated in [issue #39](https://github.com/1337isnot1337/solved-conjectures/issues/39), [#40](https://github.com/1337isnot1337/solved-conjectures/issues/40), and [#41](https://github.com/1337isnot1337/solved-conjectures/issues/41). The authenticated source, stock-kernel, and raw-occurrence evidence is recorded in [`LEAN.md`](LEAN.md).

The Lean proofs use leaf elimination, exact interpolation, graph-component certificates, and a proved matching/partition correspondence. The Python edge-cut dynamic program and the vertex-deletion derivation in [`PROOF.md`](PROOF.md) remain alternative computational arguments; their implementations are not certified by these Lean theorems.

## Precise novelty claim

**Do not claim that Li's Problems 4.6 and 4.9 had no counterexamples at all.** Older spider examples already falsify the unrestricted coefficient-sign assertion; older arbitrarily vertex-decomposable examples also contradict the one-degree-four-vertex expectation. The contribution here is an explicit **non-spider, non-caterpillar** 31-vertex counterexample with exact coefficient `+29` and eight connected triple-plus-pairs partitions.

No prior explicit non-spider example answering Li's sign question was located in the literature search described in [`NOVELTY.md`](NOVELTY.md), as of 17 November 2026. This negative search is *not* proof of first discovery or independent peer review. For Li's exact wording, cite [Section 4, Problems 4.6 and 4.9](https://arxiv.org/pdf/2503.09484v2).

### `PROOF.md`

# Proof: a non-spider counterexample to Li's coefficient-sign prediction

**Unrefereed research note, 17 November 2026.** See [`proof.pdf`](proof.pdf) for the original three-page typeset manuscript and its embedded verifier. Notation follows Ethan Y. H. Li, [*A quantitative way to e-positivity of trees*](https://arxiv.org/abs/2503.09484v2), Section 4.

## Statement

There exists a tree `T` of order 31, maximum degree 4, and all 6,842 connected partition types, such that

```math
[e_3e_2^{14}]X_T=+29,\qquad b_{(3,2^{14})}(T)=8.
```

The tree is neither a spider nor a caterpillar and its unique degree-4 vertex has only one leaf neighbor. Therefore the sign assertion in Li's Problem 4.9 and the first question in Problem 4.6 fail in the non-spider class. The informal prediction preceding Problem 4.6 is `b_(3,2^14)(T)=1`; the actual count 8 also contradicts it. This is a claim about uniqueness of a connected partition of the specified type. The tree does not contradict the separate second question in Problem 4.6 about uniqueness of the degree-4 vertex.

## Construction

Use vertices `0,...,30`. Consecutive vertices on each of the paths below are adjacent:

- `(0,1)`;
- `(0,2,3)`;
- `(0,4,5,6,7,8,9,10,11,12,13,14)`;
- `(8,15)`;
- `(0,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30)`.

These paths give exactly 30 edges and form a connected acyclic graph. The only vertices of degree greater than two are 0 (degree 4) and 8 (degree 3), so this tree is not a spider. Its leaf neighbors of vertex 0 are exactly `{1}`. After removing all leaves, vertex 0 still has three neighbors, so the tree is not a caterpillar either.

## All connected partition types

For a tree, a connected vertex partition is uniquely specified by the set of edges cut between blocks. Root at 0. For each processed rooted subtree, record `(a, lambda)`, where `a` is the size of the component containing its root and `lambda` records the sizes of all finished components.

A leaf contributes `(1,())`. For parent state `(a,lambda)` and child state `(b,mu)`, there are two possibilities:

- Keep the edge: `(a+b, lambda \uplus mu)`.
- Cut the edge: `(a, lambda \uplus mu \uplus (b))`.

Multiply state multiplicities when merging. This is a bijective decomposition of edge subsets, so the recurrence computes exact connected-partition counts by induction. At the root, add `a` to the multiset of finished component sizes.

The provided standard-library Python verifier checks that the total of multiplicities is `2^30=1,073,741,824`, that the support contains every one of the `p(31)=6,842` integer partitions of 31, and that for each type a saved edge-mask witness independently reconstructs the required component sizes. Thus `T` has every connected partition type.

For `lambda=(3,2^14)`, the triple can be exactly one of

```math
\{0,1,16\},\quad\{j,j+1,j+2\}\quad(j=16,18,20,22,24,26,28).
```

In each case its deletion leaves a forest with a perfect matching. A forest has at most one perfect matching, because each leaf must match its unique neighbor; repeated forced-leaf removal determines the matching. The verifier checks all triples and obtains `b_(3,2^14)=8`.

## Exact elementary coefficient

Take the three-variable specialization, modulo `t^2`,

```math
(x_1,x_2,x_3)=(1+t/2,-1+t/2,-t),\qquad x_i=0\ (i>3).
```

Then `e_1=0`, `e_2=-1` modulo `t^2`, `e_3=t` modulo `t^2`, and `e_j=0` for `j>3`. By homogeneity (degree 31), the coefficient of `t` in `X_T` equals `[e_3e_2^{14}]X_T`: the other elementary products are either zero or involve `t^2`, and the sign `(-1)^14` is positive.

The bipartition by parity of distance from 0 has 16 odd-distance vertices (`A`) and 15 even-distance vertices (`B`). The two proper colorings with only colors 1 and 2 contribute `-t` modulo `t^2`.

If exactly one vertex `v` has color 3, remove that vertex and color each component of `T-v` using colors 1 and 2. Its contributions cancel whenever any component has odd order. If all components have even order, the contribution is `+2^{deg(v)} t` for `v in A` and `-2^{deg(v)} t` for `v in B`.

The qualifying vertices, grouped by bipartition and degree, are:

| Class | Vertices | Coefficient contribution |
| --- | --- | ---: |
| `A`, degree 1 | `1, 14, 30` | `+6` |
| `A`, degree 2 | `10, 12, 16, 18, 20, 22, 24, 26, 28` | `+36` |
| `B`, degree 1 | `3, 15` | `-4` |
| `B`, degree 2 | `5, 7` | `-8` |

Therefore

```math
[e_3e_2^{14}]X_T=-1+6+36-4-8=29>0.
```

The separate [`independent_check.py`](independent_check.py) computes these qualifying vertices from the explicit tree by connected-component parity after each vertex deletion. The original [`verify.py`](verify.py) also computes all five coefficients in the subalgebra generated by `e_2,e_3`, using the power-sum edge-cut expansion, and checks five exact three-color evaluations. In particular, it verifies `[e_2^8 e_3^5]X_T=-6304`.

## Relation to the Lean development

The accompanying 44-module Lean development proves the main conclusions through actual finite proper-colouring polynomials and genuine connected vertex partitions. The complete source, owned-name and raw-proof-occurrence audits, and stock-kernel checks have passed with authenticated artifacts; [`LEAN.md`](LEAN.md) records the exact scope and verification procedure.

For every finite colour type with at least 31 elements, the coefficient theorems give

```math
([e_2^{14}e_3],\ [e_2^{11}e_3^3],\ [e_2^8e_3^5],\ [e_2^5e_3^7],\ [e_2^2e_3^9])X_T
=(29,83,-6304,-6800,-8384).
```

The formal proof obtains the first coefficient through dual-number specialization and leaf elimination. It obtains all five coefficients from five exact proper-colouring evaluations and a checked inverse matrix. Full elementary-coordinate restriction and colour-renaming theorems transport these values to every finite colour set of size at least 31. This is a finite-polynomial formalization with coefficient stability; no separate infinite-variable symmetric-function ring is defined.

For connected partitions, the Lean development verifies witnesses for all 6,842 integer partitions of 31 and proves that the computed components are actual graph components. It then constructs nonempty, disjoint, covering vertex blocks with walks inside each block. A separate proved bijection gives exactly eight connected partitions of type `(3,2^14)`, including the stated classification of the possible triples. The further equivalence `LiConnectedPartitions.cutPartitionEquiv` relates actual deleted-edge subsets to all connected vertex partitions of this tree. Its inverse retains precisely the tree edges internal to each block, and `LiConnectedPartitions.connected_partitions_card` gives the total `2^30 = 1,073,741,824`.

The edge-cut dynamic program and the vertex-deletion contribution argument above are alternative explanations. The development does not certify the Python implementations, the general dynamic-program recurrence, or the qualifying-vertex contribution table. It does prove the edge-cut/partition bijection and the total partition count for this particular tree. The 16/15 bipartition sizes, all-type coverage, exact triple count, and coefficient conclusions also have Lean proofs in the accepted development.

## Scope

The result falsifies Li's coefficient-sign prediction and first two-leaf condition, not Dahlberg--She--van Willigenburg's general non-e-positivity conjecture. The latter is **consistent** with `T` since an elementary coefficient is negative.

The unrestricted forms of Li's expectations already have earlier spider counterexamples. Hor\v{n}\'ak--Wo\'zniak's earlier arbitrarily vertex-decomposable spider with arm orders `(2,3,13,16)` has order 31, a single degree-4 vertex adjacent to only one leaf, and (using Zheng's coefficient formula) coefficient `+7`. Our result concerns the **non-spider** class singled out by Li. See [`NOVELTY.md`](NOVELTY.md). No priority or peer-review claim is made.

### `LEAN.md`

# Lean formalization: Li's coefficient-sign counterexample

**Accepted proof scope:** the explicit counterexample in the 44-module
closure below, with 71 required theorem endpoints. All strict source
checks, 25 literal contracts, the complete owned and reachable raw-proof-
occurrence audits, and 44 exact stock-kernel replays passed. The original
artifacts were authenticated and independently reviewed before this
registration. This record concerns the stated Li result; the repository-
wide formalization campaign remains incomplete.

The original 38-module formalization is by
[aadrianvv](https://github.com/aadrianvv), contributed in
[PR #35](https://github.com/1337isnot1337/solved-conjectures/pull/35), at original
head `fb700255fed86b6ac29b4980ff4704fa46adab63`. Compatibility repairs,
verification, and the six additional modules are coordinated in
[issue #39](https://github.com/1337isnot1337/solved-conjectures/issues/39),
[#40](https://github.com/1337isnot1337/solved-conjectures/issues/40), and
[#41](https://github.com/1337isnot1337/solved-conjectures/issues/41).

## Mathematical scope

The tree `Li.T` has vertex type `Fin 31` and the literal edges listed in
[`README.md`](README.md). The development proves that it is a tree, has maximum
degree 4, has exactly one degree-4 vertex, has every connected partition type,
and is neither a spider nor a caterpillar. Its degree-4 vertex has exactly one
leaf neighbour. The coefficient and partition-count conclusions are

```math
[e_2^{14}e_3]X_T=29,
\qquad b_{(3,2^{14})}(T)=8,
\qquad [e_2^8e_3^5]X_T=-6304.
```

Thus the numerical coefficient contradicts Li's strict-negativity prediction
in Problem 4.9, and the leaf count contradicts the first question in Problem
4.6. The count 8 also contradicts the informal prediction
`b_(3,2^14)(T)=1`. This last prediction concerns the number of connected
partitions of that type. The tree retains a unique degree-4 vertex, so it does
not refute the separate second question in Problem 4.6.

### Actual finite proper-colouring polynomials

For a finite colour type `σ`, the formal polynomial is

```math
X_{T,\sigma}=\sum_{\substack{\kappa:V(T)\to\sigma\\
u\sim v\Rightarrow\kappa(u)\ne\kappa(v)}}
\prod_{v\in V(T)}x_{\kappa(v)}.
```

This is `LiFull.fullChromPolyOn (σ := σ) Li.T`, an element of
`MvPolynomial σ ℚ`. Its symmetry is proved. Its elementary coordinates are
the result of applying the inverse of `MvPolynomial.esymmAlgEquiv` to that
symmetric polynomial. They are not defined by the numerical answers.

If `n = Fintype.card σ`, the coordinate polynomial has variables indexed by
`Fin n`. Coordinate `i` represents the elementary symmetric polynomial
`e_(i+1)`. Consequently
`Finsupp.single 1 a + Finsupp.single 2 b` denotes the coefficient of
`e₂^a e₃^b`.

The full coefficient theorems quantify over every finite colour type of
cardinality at least 31. They include both adding colours and changing their
labels. The restriction and renaming proofs identify the intended stable
coefficients of the chromatic symmetric function. The development does not
construct a separate infinite-variable symmetric-function ring.

The threshold 31 is the degree bound used for these full-coordinate transfer
theorems. It is not a claim that 31 colours are necessary for the particular
`e₂,e₃` coefficients.

### Genuine connected vertex partitions

`LiCounterexample.ConnectedPartitionOfType p` means that there is a finite
family of nonempty, pairwise disjoint vertex blocks covering all 31 vertices,
every block is connected by walks entirely within that block, and the
multiset of block cardinalities is `p`.

The certificate checker initially returns sizes of components of a spanning
subgraph obtained by selecting tree edges. `LiFinal.sizes_eq_components`
identifies those computed sizes with actual `SimpleGraph.ConnectedComponent`
sizes. `LiCounterexample.connectedPartitionType_blocks` then constructs the
vertex blocks. In particular, the all-types theorem is about connected
vertex partitions, rather than only a successful list or mask computation.

The triple-plus-pairs count uses the same walk-inside-block connectivity
predicate. A proved bijection connects those partitions to connected triples
whose complements have perfect matchings. Matching uniqueness and the exact
classification of eight such triples establish the cardinality 8.

A further equivalence identifies every subset of deleted tree edges with its
actual connected vertex partition. The inverse retains exactly the tree
edges whose endpoints share a block. The forest edge-recovery lemma proves
the inverse law: an ambient tree edge between vertices connected in a
spanning subgraph must itself be present in that subgraph. This gives exactly
`2^30` connected vertex partitions in total, with no restriction on block
sizes. The number 6,842 counts the canonical block-size types instead.

## Main declarations

| Conclusion | Declaration |
| --- | --- |
| Combined tree, degree, leaf, partition-type, positive-coefficient and triple-count facts | `LiCounterexample.counterexample` |
| Every integer partition of 31 is realized by actual connected vertex blocks | `LiCounterexample.all_partition_types` |
| Exactly 6,842 canonical partition types are realized | `LiCounterexample.card_connected_partition_types` |
| Exactly 6,842 integer partitions of 31 | `LiFinal.card_partitions_31` |
| Exactly eight connected partitions of type `(3,2^14)` | `Li.LiFinal325.b_triple_pairs` |
| Exact classification of the admissible triples | `Li.LiFinal325.goodTripleData_iff` |
| No degree-4 vertex has two leaf neighbours | `LiCounterexample.no_degree_four_two_leaf_neighbors` |
| The actual full coefficient is positive | `LiCounterexample.coefficient_eq`, `LiCounterexample.coefficient_positive` |
| Full coefficient `e₂¹⁴e₃ = 29`, all finite colour types with cardinality at least 31 | `Li.full_li_coefficient_of_card` |
| All five full `e₂,e₃` coefficients, all such colour types | `Li.full_e2e3_coefficients_of_card` |
| Full coefficient `e₂⁸e₃⁵ = −6304`, all such colour types | `Li.full_negative_coefficient_of_card` |
| Failure of coefficientwise nonnegativity in the full elementary coordinates | `Li.not_elementary_positive_of_card` |
| Bijection between deleted-edge subsets and all connected vertex partitions | `LiConnectedPartitions.cutPartitionEquiv` |
| Exactly `2^30 = 1,073,741,824` connected vertex partitions in total | `LiConnectedPartitions.connected_partitions_card` |
| Exactly `2^30` subsets of the tree's edge set | `LiCounterexample.edge_cut_choices_card` |

The five possible degree-31 monomials involving only `e₂` and `e₃` have the
following coefficients. The table does not describe the entire elementary
expansion of `X_T`.

| Exponent of `e₂` | Exponent of `e₃` | Full coefficient |
| ---: | ---: | ---: |
| 14 | 1 | 29 |
| 11 | 3 | 83 |
| 8 | 5 | −6304 |
| 5 | 7 | −6800 |
| 2 | 9 | −8384 |

For example, the negative-coefficient theorem literally has the form

**Lean excerpt**

```lean
theorem Li.full_negative_coefficient_of_card
    {σ : Type*} [Fintype σ] [DecidableEq σ]
    (hσ : 31 ≤ Fintype.card σ) :
    ((MvPolynomial.esymmAlgEquiv σ ℚ (n := Fintype.card σ) rfl).symm
      ⟨LiFull.fullChromPolyOn (σ := σ) Li.T,
        LiFull.fullChromPolyOn_isSymmetric Li.T⟩).coeff
      (Finsupp.single (⟨1, by omega⟩ : Fin (Fintype.card σ)) 8 +
        Finsupp.single (⟨2, by omega⟩ : Fin (Fintype.card σ)) 5) = -6304
```

The formal non-positivity conclusion is the negation of nonnegative
coefficients for this entire elementary-coordinate polynomial. It does not
merely say that a specialized numerical evaluation is negative.

## Proof structure and limits

The original `+29` calculation uses dual numbers, weighted homogeneity, and a
30-step leaf-elimination proof. A separate chain evaluates the actual
three-colour polynomial at five rational colour assignments, proves the
interpolation matrix identity, and obtains all five coefficients. The
full-coordinate restriction and renaming theorems carry these coefficients
to arbitrary finite colour sets of cardinality at least 31.

For partition-type coverage, fourteen data modules supply one cut witness
for each of the 6,842 integer partitions of 31. The checker, its connection
to graph components, enumeration completeness, and enumeration cardinality
are part of the proof. The count of eight is the cardinality of genuine
partitions proved through a bijection, not just the length of a candidate
list.

The bipartition cardinalities 16 and 15 are proved in `LiBasic`. The listed
rank parity is a proper two-colouring. The development does not separately
export an equality identifying `rankOf` with graph distance.

The Python dynamic program and the vertex-deletion proof in
[`PROOF.md`](PROOF.md) are alternative arguments. The development does not prove
the Python implementations correct, the general edge-cut dynamic-program
recurrence, or the listed vertex-deletion contributions. It does prove the
cut/partition bijection and the total connected-partition count for this
particular tree. The all-types, exact-eight, and coefficient conclusions also
have their own formal proofs in the accepted development.

Historical priority, the older spider examples, and the literature search
are documented in [`NOVELTY.md`](NOVELTY.md). They are not Lean claims.

## Module map

All paths below are relative to `lean/Conjectures/`.

| Modules | Content |
| --- | --- |
| `LiBasic.lean` | Explicit tree, structural facts, and bipartition |
| `LiChromatic.lean` | Three-colour proper-colouring polynomial, symmetry, homogeneity, and evaluation |
| `LiEliminate.lean`, `LiBridge.lean` | Leaf elimination and its link to actual polynomial evaluation |
| `LiDualFull.lean`, `LiDualTrunc.lean`, `LiTrunc.lean` | Dual-number algebra and truncation |
| `LiWeighted.lean`, `LiWeighted2.lean` | Weighted homogeneity in elementary coordinates |
| `LiMonomial.lean`, `LiEmapFinal.lean` | Monomial coefficient extraction and elementary-symmetric evaluations |
| `LiCompute.lean`, `LiSpecFinal.lean`, `LiMain.lean` | Exact `+29` computation and three-variable coefficient theorem |
| `LiFullCoeff.lean`, `LiFullCoeffTrunc.lean` | Full coefficients, restriction, and independence of finite colour labels and cardinality above the bound |
| `LiTriples2.lean`, `LiTriplesBridge.lean`, `LiTriplesFinal.lean` | Connected triples, matchings, genuine partitions, and the exact count eight |
| `LiPartitionsFinalCore.lean`, `LiPartitionsGraph.lean` | Cut checker and correspondence with graph components |
| `LiPartitionsFinalEnum.lean` | Complete enumeration of integer partitions of 31 |
| `LiPartitionsFinalData00.lean` through `LiPartitionsFinalData13.lean` | The 6,842 cut witnesses |
| `LiPartitionsFinal.lean`, `LiPartitionsCount.lean` | Complete type coverage and exact enumeration cardinality |
| `LiCoefficientExtraction.lean` | Exhaustive degree-31 `e₂,e₃` monomial classification and five-term evaluation identity |
| `LiEvaluationData.lean` | Five exact proper-colouring evaluations using leaf elimination |
| `LiCoefficientInterpolation.lean` | Exact matrix identity and recovery of the five coefficients |
| `LiNegativeCoefficient.lean` | All five full coefficients and failure of coefficientwise nonnegativity |
| `LiCounterexample.lean` | Transport to connected vertex blocks and the assembled counterexample |
| `LiConnectedPartitions.lean` | Deleted-edge/connected-partition equivalence and total connected-partition count |

The first 38 modules come from aadrianvv's PR. The coefficient-extraction and
negative-coefficient extensions are coordinated in issue #39; the evaluation
and interpolation extensions in issue #40; and the connected-block assembly
and the total connected-partition bijection in issue #41. The integration retains the individual source
commits and the original PR head as a merge parent, preserving aadrianvv's
author attribution.

## Reproduce the complete check

The development uses Lean 4.35.0 and Mathlib revision
`56a005855ea17e0b0958f73ec801ae140b0a1679`, pinned in
[`lean/lake-manifest.json`](../../lean/lake-manifest.json). With that Lean
toolchain installed, run from the repository root:

```sh
cd lean
lake exe cache get
cd ..
python3 scripts/verify_li_exact.py --plan
python3 scripts/verify_li_exact.py --artifact-dir .candidate-artifacts/li-exact
```

`--plan` reports the inventory; it does not run verification. The full command
checks the sealed inventory of 44 project modules and 71 required theorem
endpoints, compiles fresh project objects
with warnings treated as errors, checks literal mathematical contracts,
audits all declarations owned by the closure including private declarations,
and runs the stock kernel checker on every project module as an exact target.
The permitted axiom closure is limited to `propext`, `Classical.choice`, and
`Quot.sound`. Acceptance requires every stage to pass for unchanged source,
object, compiler, configuration, and verifier hashes.

The axiom audit above checks the body selected by the imported environment
for each owned declaration name, including private names. The stock checker
can skip duplicate theorem bodies with matching names and types. A separate
occurrence scan and, when needed, raw-body checks must therefore cover any
differing serialized proof bodies before acceptance. This supplementary
evidence must bind the same unchanged object files.

The hosted equivalent is
[`.github/workflows/lean-li-exact.yml`](../../.github/workflows/lean-li-exact.yml).
The source inventory is
[`docs/li-exact-sources.json`](../../docs/li-exact-sources.json). A successful
run writes a machine-readable `receipt.json` and detailed logs into the
artifact directory. Importing a previously built object or running
`#print axioms` only on a few public endpoints is not the complete check.

The supplementary workflow is
[`.github/workflows/lean-li-hosted44-raw.yml`](../../.github/workflows/lean-li-hosted44-raw.yml).
It downloads the exact original baseline archive, authenticates every member,
rechecks the 25 contracts, and audits every reachable serialized occurrence
against the same compiled objects. It preserves that original archive in a
second artifact. To reproduce the supplement locally, download baseline
artifact `14568527194` as `li-exact-original.zip`, then run:

```sh
python3 scripts/authenticate_li_hosted44.py --archive li-exact-original.zip --output-dir .candidate-artifacts/li-hosted44-original
python3 scripts/verify_li_hosted44_raw.py --artifact-dir .candidate-artifacts/li-hosted44-original/original --stage .candidate-artifacts/li-hosted44-raw
```

The output directories must be fresh. The authenticator checks the frozen
archive and git snapshots without invoking Lean. The supplementary runner
checks the literal statements and raw occurrence graph; it retains the
original baseline source-build and stock-replay evidence.

## Acceptance record

The records below bind the accepted source bytes to the original hosted
source-build gate and the later raw-occurrence supplement. The source
snapshot precedes registration; the registration adds imports and
required names without changing any of the 44 proof sources.

The repository preserves the [original source-gate evidence](../../docs/verification/li-exact-44599210697/README.md)
and the [raw-occurrence evidence](../../docs/verification/li-hosted44-raw-44606051622/README.md).
Receipts and small logs remain byte for byte. The complete raw inventory
and audit log are stored as gzip plus base64 with hashes for the original,
compressed and encoded bytes, and commands to verify their recovery.

| Field | Status |
| --- | --- |
| Previous 43-module candidate inspected | `918a0f17095dd660bf5cd89f77e76b864c0570c6` |
| Expanded 44-module source candidate | `20e0e95eb421cf8ea728d34aa29a6d0eb1137789` |
| Added connected-partition source SHA-256 | `15da52c038057d94211228d82b11f94bbf6080a42c8a865ef994ce72ea2c33f4` |
| Accepted source snapshot | `20e0e95eb421cf8ea728d34aa29a6d0eb1137789`; all 44 source hashes unchanged at registration |
| Successful baseline workflow and artifact | [Run 44599210697 / job 135825706963](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44599210697/job/135825706963), artifact `14568527194` |
| Original baseline receipt SHA-256 | `da585dbd99530825af7bac8c4730c1a6666bfa151ce98ad4c6f52b9d537aa09d` |
| Strict source checks for all 44 modules | Passed; exact source/object/import receipts authenticated |
| Required theorem inventory, all 71 endpoints | Passed; every required declaration is a theorem |
| All 25 literal contracts | Passed against the exact 44 imported objects |
| All-owned name axiom audit | Passed: 1,247 declarations, 932 theorems, 95 private names; only the three permitted axioms |
| Serialized proof-occurrence coverage | Passed: 1,247 owned occurrences; closed graph of 17,647 nodes and 316,338 edges; no reachable differing body; trust-zero negative control rejected |
| Successful raw supplement and artifact | [Run 44606051622 / job 135849912826](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44606051622/job/135849912826), artifact `14569498196` |
| Raw supplement receipt SHA-256 | `8cb7e81896bc67b3c68ed976f256e6894b6c52318063ab0894360fed1d0a8b46` |
| Stock kernel replay of all 44 modules | Passed; fresh process and exact singleton target per module |
| Accepted registries | This registration adds the exact 44 imports, 44 prebuild/replay entries, and 71 required theorem names |
| PR #35 ancestry | Original aadrianvv head `fb700255fed86b6ac29b4980ff4704fa46adab63` retained as a merge parent |

The separate `LiStructure` graph-distance and branching source added after
the checked snapshot is outside this 44-module scope. Its dedicated
two-module verification closure includes `LiBasic`. It retains candidate
status and does not change this acceptance inventory.

The original [run 44599210697, job 135825706963](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44599210697/job/135825706963)
produced artifact `14568527194`, ZIP SHA-256
`281b57fd87cf7d6123cdcabff4a5803f3d426116dbb4a9aa01370318b2a138ed`.
The unchanged receipt SHA-256 is
`da585dbd99530825af7bac8c4730c1a6666bfa151ce98ad4c6f52b9d537aa09d`.
All 272 original members, source/object/direct-import bindings, process
logs and profiles, original git controls, and compiler/checker pins have
been authenticated. The artifact authentication SHA-256 is
`cc956d198ed081f35fb7ea35ff22aaf9bbec7b3ce2138519c43db53d778fef29`;
the independent root review SHA-256 is
`9de0d30a11a09d0c54bfdd76358f6ef2e3abdcc07254c314af520bbfbd04361b`.

The [raw-occurrence supplement, run 44606051622 / job 135849912826](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44606051622/job/135849912826)
passed at `26ef845d1ec4adb15e0c87c9264905baeb69491f` against the exact original
44 compiled objects. It rechecked all 25 literal contracts and traversed
17,647 dependency nodes and 316,338 edges from all 1,247 owned declarations.
The scan indexed 22 differing theorem bodies across the imported environment;
none was reachable from those roots, so no extra variant alias checks were
needed. The trust-zero checked-kernel negative control was rejected. The
only transitive axioms were `propext`, `Classical.choice`, and `Quot.sound`.

The raw artifact is `14569498196`, ZIP SHA-256
`7ea288555021d503775aa3886fc59edc65ae9a096ca26bb9add7e9950b1e1489`,
with receipt SHA-256
`8cb7e81896bc67b3c68ed976f256e6894b6c52318063ab0894360fed1d0a8b46`.
The preserved baseline backup is artifact `14569584489`, ZIP SHA-256
`dfbb03a7571256df786f9c28f45b306cb924f89403ba403d81063072e6f1eb2f`;
its inner archive equals the original baseline ZIP byte for byte.
The raw-artifact authentication SHA-256 is
`6abda54c54c591fef864220fd7624374ad25af865a94989204969305eecb0610`;
the independent review SHA-256 is
`8f14f2f5844973ea3d432b741185e01a8385841fc0d8f8b90e7181e88f5d6aee`.
The supplement retains the original source-build and stock-replay evidence;
it does not claim to have repeated those stages.

### `NOVELTY.md`

# Novelty and prior-art audit (17 November 2026)

This file records **what the sources establish**, not a claim of exhaustive publication priority. No prior explicit **non-spider** positive-coefficient example was located in the searches below. Independent expert review could identify earlier implicit examples.

## Li's precise questions (2026)

Ethan Y. H. Li, [*A quantitative way to e-positivity of trees*](https://arxiv.org/abs/2503.09484), version 2 dated 10 February 2026, Section 4 (printed p. 16):

- **Problem 4.6, first question:** For a CPET tree with maximum degree 4, must *some* degree-4 vertex be adjacent to at least two leaves? The present tree has a **unique** degree-4 vertex with **one** leaf neighbor, so the answer is no.
- **Problem 4.6, second question:** Must there be exactly one degree-4 vertex? Our tree **does not** refute this half: it has exactly one. Moreover, older work already mentions a counterexample; see below.
- **Problem 4.9:** For an odd-order CPET tree with maximum degree 4, must `[e_3 e_2^{(n-3)/2}]X_T` be negative? Our 31-vertex non-spider has coefficient `+29`, so no.
- **Informal prediction immediately before Problem 4.6:** for a **non-spider** CPET tree, the connected partition count `b_(3,2^((n-3)/2))` should be one, and the target coefficient negative. Our counts are `8` and `+29`.

Li's Figure 4.1 reports the four non-spider examples for `n <= 21`, each with a negative target coefficient. Our example has `n=31`, beyond that enumeration.

## Older counterexamples to unrestricted claims

**The unrestricted Problem 4.9 / leaf-neighbor expectations were not novel even before this note.**

Mirko Hornak and Mariusz Wozniak, [*On arbitrarily vertex decomposable trees*](https://umv.science.upjs.sk/preprints/dokumenty/A3-2006.pdf) (2006 preprint / *Discrete Mathematics* 308 (2008), 1268--1281), Table 2, list the arbitrarily vertex-decomposable four-legged spider with arm **orders** `(2,3,13,16)`, hence arm **lengths** `(1,2,12,15)`. It has 31 vertices and its degree-4 vertex has exactly one leaf neighbor. By [Kai Zheng, *On the e-positivity of trees and spiders*](https://doi.org/10.1016/j.jcta.2022.105608), *J. Combin. Theory Ser. A* 189 (2022), Theorem 5.3, its target elementary coefficient is `+7` (also checked by the verifier's edge-cut algorithm after moving pendant edge `(8,15)` to `(14,15)`). This is a **spider**, not a non-spider counterexample.

Hornak and Wozniak also recorded that A. Marczyk had constructed arbitrarily vertex-decomposable trees that were neither spiders nor caterpillars and included **two** degree-4 vertices (2006 preprint, printed p. 19, paragraph following Corollary 23). This already contradicts the *second* question of Li's Problem 4.6. The older note does not calculate the sign for our exact non-spider problem.

## Relevant recent work

Davion Q. B. Tang, David G. L. Wang, and Monica M. Y. Wang, [*e-Positive caterpillars have maximum degree at most three*](https://arxiv.org/abs/2610.39481) (29 October 2026), prove the broad non-e-positivity conjecture for **caterpillars** and exhibit two infinite families of **non-spider CPET caterpillars**. Their Section 2, Theorem 2.2, notes that a CPET caterpillar of degree four has two leaf neighbors at its unique degree-4 vertex. Our tree is **not a caterpillar**, and the paper does not report our non-spider positive-coefficient example.

The present tree has `[e_2^8e_3^5]X_T=-6304`. Hence it does not contradict the original [Dahlberg--She--van Willigenburg conjecture](https://doi.org/10.37236/8930) that every tree with maximum degree at least 4 is non-e-positive.

## Search scope and limitations

Checked Li's latest publicly accessible version (arXiv v2), its numbered questions and figure, older arbitrarily vertex-decomposable tree classifications, Zheng's spider coefficient formula, and Tang--Wang--Wang's October 2026 caterpillar paper. Web searches additionally combined exact phrases and variants of `Problem 4.9`, `Problem 4.6`, `CPET`, `e3 e2`, `chromatic symmetric function`, `non-spider`, `non-caterpillar`, `31 vertex`, `arbitrarily vertex decomposable`, and `positive coefficient`.

**Conclusion:** An explicit non-spider, non-caterpillar, 31-vertex CPET tree with target coefficient `+29` and eight triple-plus-pairs connected partitions appears to be an unreported counterexample in the literature examined. This is narrower than claiming to be the first counterexample to Problems 4.6 or 4.9 without restriction. Absence from these search results is not proof of global novelty, and the proof remains unrefereed.

---

## 对应的 Lean 4 代码

_该猜想暂无 Lean 4 形式化代码。_
