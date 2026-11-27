# 13. Dospolova–Germanskov–Zaporozhets 猜想

- **英文原名**: Dospolova–Germanskov–Zaporozhets's conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证 🟡）
- **Directory**: `results/dospolova-germanskov-zaporozhets/`
- **Matched Lean Files**: `lean/Conjectures/DospolovaGermanskovZaporozhets.lean`

---

## 文字说明与证明

### `README.md`

# Dospolova–Germanskov–Zaporozhets's conjecture

This package gives a proposed complete disproof of Conjecture 3.6 in Maria Dospolova, Mikhail Germanskov, and Dmitry Zaporozhets, [*On Steiner entire function*, arXiv:2507.11626v1](https://arxiv.org/html/2507.11626v1#S3.SS4).

The conjecture says that positivity, the normalization $`a_0=1`$, and

```math
a_k^2\geq\frac{k+1}{k}a_{k-1}a_{k+1}\qquad(k\geq1)
```

characterize the intrinsic-volume sequences of infinite-dimensional Gaussian-bounded compact convex sets in a separable real Hilbert space.

For every real $`c>0`$, the sequence $`a_k=c^k/k!`$ satisfies all those inequalities with equality. Nevertheless it cannot be the intrinsic-volume sequence of any such set. The proof uses Vitale's normalized intrinsic-volume ratios and a strict comparison between the expected global Gaussian range and deterministic local oscillation. It permits bounded but discontinuous Gaussian processes.

The full universal conjecture is refuted by an entire family of positive infinite sequences. This is one resolution, not one result for each choice of $`c`$.

## Contents and status

- [PROOF.md](PROOF.md): the complete argument, including the countable separability step and all normalization constants.
- [NOVELTY.md](NOVELTY.md): the source and priority audit, including the recent papers and the important alternative deduction from Long's earlier theorems.
- [ANALYSIS_REVIEW.md](ANALYSIS_REVIEW.md): an independent mathematical and primary-source review.
- [ALGEBRA_REVIEW.md](ALGEBRA_REVIEW.md): a second independent mathematical and primary-source review.
- [ROOT_REVIEW.md](ROOT_REVIEW.md): final independent proof review, actual source-image inspection, and comparison with earlier results.
- [SOURCE_GLYPH_GATE.md](SOURCE_GLYPH_GATE.md): the resolved OCR ambiguity in an earlier theorem and its correction history.

Three independent mathematical reviews passed. No computation or Lean verification is part of the proof. Actual source-image inspection confirms that Vitale's Theorem 1 states a nonstrict inequality; its lower bar was lost in OCR. The bounded novelty audit and the distinction between the new strictness deduction and Long's earlier ingredients are documented in NOVELTY.md. No earlier explicit resolution or equivalent strict obstruction was found within the recorded search limits. The result remains unrefereed.

Coordination: [issue #199](https://github.com/1337isnot1337/solved-conjectures/issues/199).

A [partial Lean formalization](../../lean/Conjectures/DospolovaGermanskovZaporozhets.lean) checks the factorial equalities and the strict expected-range inequality against deterministic local-range limits for Gaussian processes under explicit assumptions. Intrinsic volumes, determinism of local limits, and Vitale’s limit remain open in Lean. Strict compilation and isolated kernel replay passed; the full repository gate is pending.

### `PROOF.md`

# Dospolova–Germanskov–Zaporozhets's conjecture

Status: proposed complete disproof of Conjecture 3.6 of arXiv:2507.11626v1. Three independent mathematical reviews passed. The documented prior-resolution search found no earlier explicit resolution or equivalent strict obstruction within its stated limits. The argument is structural and gives the entire family $`a_k=c^k/k!`$, for every real $`c>0`$.

## The precise target

Maria Dospolova, Mikhail Germanskov, and Dmitry Zaporozhets, *On Steiner entire function*, [arXiv:2507.11626v1](https://arxiv.org/html/2507.11626v1#S3.SS4), Conjecture 3.6, assert that a positive sequence $`a_0=1,a_1,a_2,\ldots`$ is the intrinsic-volume sequence of some infinite-dimensional Gaussian-bounded set if and only if

```math
a_k^2\geq\frac{k+1}{k}a_{k-1}a_{k+1}
\qquad(k\geq1).
```

The paper explicitly uses "Gaussian bounded" (GB) only for nonempty convex compact subsets of a separable real Hilbert space with finite first intrinsic volume. Its infinite-dimensional intrinsic volumes are the suprema over finite-dimensional convex compact subsets. We preserve those conventions.

We prove a necessary condition which excludes the positive sequences

```math
a_k=\frac{c^k}{k!},\qquad k\geq0,\quad c>0.
```

These sequences satisfy every displayed ultra-log-concavity inequality with equality. Nevertheless no such sequence is the intrinsic-volume sequence of a nontrivial GB compact, in any dimension.

## The Gaussian normalization

We use the normalization of the published paper by Richard A. Vitale, *Intrinsic volumes and Gaussian processes*, Advances in Applied Probability 33 (2001), 354–364, DOI [10.1017/S0001867800010831](https://doi.org/10.1017/S0001867800010831). The [author's lecture packet](https://case.edu/artsci/math/mwmeckes/perspectivesInHighDimensions/vitale.pdf) includes the entire published article on PDF pages 32–42 (printed pages 354–364).

Let $`X_t`$ be the isonormal process indexed by a GB compact $`K`$:

```math
\mathbb E X_t=0,
\qquad \mathbb E(X_sX_t)=\langle s,t\rangle.
```

Use the separable version, with each supremum taken over a fixed countable dense subset, as specified in Vitale's Section 2. Translation allows us to assume $`0\in K`$; it preserves intrinsic volumes, increments, ranges, and oscillations. Define the measurable random variables

```math
S=\sup_{t\in K}X_t,\qquad I=\inf_{t\in K}X_t,
\qquad R=S-I.
```

Sudakov's intrinsic-width identity, stated on printed page 356, gives

```math
V_1(K)=\sqrt{2\pi}\,\mathbb E S.
```

The centered Gaussian law is invariant under $`X\mapsto-X`$, so $`\mathbb E(-I)=\mathbb E S`$. In particular,

```math
\frac{\mathbb E R}{2}
=\mathbb E S
=\frac{V_1(K)}{\sqrt{2\pi}}<\infty.
\tag{1}
```

Vitale defines $`\mathop{\mathrm{osc}}_K(t)`$ to be half the limiting local range: for each fixed $`t\in K`$, almost surely,

```math
2\mathop{\mathrm{osc}}_K(t)
=\lim_{\varepsilon\downarrow0}
\left(\sup_{s\in K\cap B(t,\varepsilon)}X_s
-\inf_{s\in K\cap B(t,\varepsilon)}X_s\right).
```

By the Itô–Nisio theorem this limit is a nonrandom nonnegative constant. Put

```math
\mathop{\mathrm{osc}}(K)=\sup_{t\in K}\mathop{\mathrm{osc}}_K(t).
```

For positive intrinsic volumes, Vitale's normalized quasi-widths and his Theorem 3 on printed page 357 give

```math
m_j(K)=\frac{jV_j(K)}{\sqrt{2\pi}\,V_{j-1}(K)},
\qquad
\lim_{j\to\infty}m_j(K)=\mathop{\mathrm{osc}}(K).
\tag{2}
```

For finite-dimensional sets the eventual $`0/0`$ terms are defined as zero; this convention is not needed for the proposed positive sequence. The factors $`\sqrt{2\pi}`$ in (1) and (2), and the factor two in the local range, are essential. We use the published Vitale normalization rather than identifying differently normalized quantities by name.

## A strict necessary condition

**Lemma.** For every GB compact $`K`$ containing two distinct points,

```math
\mathop{\mathrm{osc}}(K)
<\frac{V_1(K)}{\sqrt{2\pi}}.
\tag{3}
```

**Proof.** For each fixed $`t\in K`$, every local range in the definition of $`2\mathop{\mathrm{osc}}_K(t)`$ is at most the global range $`R`$. Thus

```math
R\geq2\mathop{\mathrm{osc}}_K(t)
```

almost surely. Choose a countable sequence of deterministic points $`t_r\in K`$ whose local oscillation constants approach $`\mathop{\mathrm{osc}}(K)`$. Intersecting the corresponding probability-one events gives

```math
R\geq2\mathop{\mathrm{osc}}(K)
\quad\text{almost surely}.
\tag{4}
```

This step does not require an uncountable intersection of full-probability events. The countable separable sets used to realize these local suprema can be combined with the set used for the global supremum. Vitale's separable convention makes these choices immaterial almost surely. Finiteness of $`R`$ and (4) also imply that $`\mathop{\mathrm{osc}}(K)<\infty`$.

Choose distinct $`u,v\in K`$, and include them in the countable indexing set. Write $`d=\|u-v\|>0`$. Then

```math
R\geq|X_u-X_v|,
\qquad X_u-X_v\sim N(0,d^2).
```

A nondegenerate normal random variable has positive probability of exceeding any fixed finite bound in absolute value. Consequently

```math
\mathbb P\{R>2\mathop{\mathrm{osc}}(K)\}>0.
```

Together with (4) and the finite expectation in (1), this proves

```math
\mathbb E R>2\mathop{\mathrm{osc}}(K).
```

Equation (1) now gives (3). This argument permits $`\mathop{\mathrm{osc}}(K)>0`$ and does not assume Gaussian continuity. ∎

Combining (2) and (3) yields the necessary intrinsic-volume condition

```math
\lim_{j\to\infty}\frac{jV_j(K)}{V_{j-1}(K)}\lt V_1(K)
\qquad\text{for every nontrivial GB compact }K.
\tag{5}
```

## Refutation

Fix any $`c>0`$ and put $`a_k=c^k/k!`$. Directly,

```math
\frac{k+1}{k}a_{k-1}a_{k+1}
=\frac{k+1}{k}\frac{c^{2k}}{(k-1)!(k+1)!}
=\frac{c^{2k}}{(k!)^2}
=a_k^2.
```

Hence the sequence satisfies all hypotheses in the conjectured sufficiency direction. Suppose it were the intrinsic-volume sequence of a GB compact $`K`$. Since $`V_1(K)=c>0`$, the set contains two distinct points. But for every $`j\geq1`$,

```math
\frac{jV_j(K)}{V_{j-1}(K)}=c=V_1(K),
```

contradicting (5). Such a $`K`$ does not exist. Therefore Conjecture 3.6 is false.

The counterexample is an entire one-parameter family of infinite positive sequences. No finite-dimensional positive case, numerical search, or assertion about an unspecified limit object is substituted for the source's existence statement.

## What the argument does not claim

We do not claim that all GB compact sets are Gaussian continuous, that their tail Gaussian widths tend to zero, or that their Steiner entire functions have zero exponential type. Those assertions would be false in this generality. We only prove the strict inequality between total expected Gaussian width and maximal deterministic local oscillation.

We also do not prove strictness of every individual ultra-log-concavity inequality. The limiting necessary condition (5) is sufficient for this complete disproof.

### `NOVELTY.md`

# Source and prior-resolution audit

Audit date: 2026-11-21 UTC. This document distinguishes the source statement, earlier ingredients used in the proof, nearby results, and the search for an earlier resolution. It does not establish publication priority beyond the material inspected.

## Exact target and scope

The primary source is Maria Dospolova, Mikhail Germanskov, and Dmitry Zaporozhets, [*On Steiner entire function*, arXiv:2507.11626v1](https://arxiv.org/html/2507.11626v1), submitted 15 July 2025. The [arXiv record](https://arxiv.org/abs/2507.11626) displayed only version 1 during this audit and no journal reference.

[Conjecture 3.6](https://arxiv.org/html/2507.11626v1#S3.SS4) concerns positive sequences beginning with 1. Its inequalities are non-strict. Its sufficiency direction asserts existence of an infinite-dimensional GB-set with exactly the prescribed entire intrinsic-volume sequence. The introduction explicitly reserves GB-set for a nonempty convex compact set in a separable real Hilbert space, with finite first intrinsic volume. The proposed sequence is therefore within the conjecture's stated hypotheses; no strict-inequality assumption is inserted or removed.

The family $`a_k=c^k/k!`$, $`c>0`$, meets every inequality with equality. Our obstruction applies to every member and to all GB compact convex sets, including those with discontinuous isonormal processes. It is a complete disproof of the stated sufficiency assertion. It does not settle a modified conjecture restricted to strict inequalities or to a closure of intrinsic-volume sequences.

## Published ingredients and normalization

Richard A. Vitale, [*Intrinsic volumes and Gaussian processes*](https://doi.org/10.1017/S0001867800010831), Advances in Applied Probability 33 (2001), 354–364, provides the published ingredients. The available [lecture packet](https://case.edu/artsci/math/mwmeckes/perspectivesInHighDimensions/vitale.pdf) contains 31 pages of slides followed by the complete 11-page published paper. We used the original article, printed pages 356–357, which are PDF pages 34–35 when counted from 1. Some earlier slides omit normalization factors and are not the basis for our formulas.

The published article defines local oscillation as half the limiting local range. Sudakov's identity is $`V_1=\sqrt{2\pi}\,\mathbb E\sup X`$. The normalized quasi-width is $`m_j=jV_j/(\sqrt{2\pi}V_{j-1})`$. Vitale's Theorem 3 identifies its limit with maximal local oscillation. The independent reviews initially checked these constants in the extracted primary text. A payload audit established that the initial web page-image requests had returned placeholders; the earlier visual-inspection claim was withdrawn. Subsequently, the original PDF was obtained locally and its rendered printed page 356 was independently viewed. **Theorem 1 visibly uses the nonstrict bound** $`V_j(K)\leq V_1(K)^j/j!`$. The lower bar is unambiguous, so this theorem does not itself exclude the proposed factorial family. See [SOURCE_GLYPH_GATE.md](SOURCE_GLYPH_GATE.md) for the full correction history.

Our additional argument is the strict inequality between maximal deterministic local oscillation and half the expected global range. It uses the global range's domination of all local ranges, a countable sequence of deterministic points approaching the maximal local oscillation, and a nondegenerate Gaussian increment with unbounded support. Vitale's quoted theorem is not presented as a new result.

## Long's earlier results: a material comparison

Yusen Long's [*Hyperbolic embedding of infinite-dimensional convex bodies*, arXiv:2305.13428v3](https://arxiv.org/html/2305.13428v3), dated 26 September 2024, predates the conjecture. This is the closest additional primary source found. Its subject is the second intrinsic volume, mixed-volume equality, and completion of a hyperbolic embedding. It contains enough ingredients for another short deduction excluding the same sequence.

Specifically, Theorem 1.2 states

```math
V_2(K)=\pi\bigl(\mathbb E h_K(X)^2-\mathbb E\|Dh_K(X)\|^2\bigr).
```

After translating the Steiner point to zero, Lemma 4.8 removes the first Wiener chaos of $`h_K(X)`$. Proposition 4.9 then gives

```math
\mathbb E\|Dh_K(X)\|^2\geq2\mathop{\mathrm{Var}}(h_K(X)).
```

Combining these displayed results gives

```math
V_2(K)\leq\pi\bigl((\mathbb E h_K(X))^2-\mathop{\mathrm{Var}}(h_K(X))\bigr).
```

For a nontrivial centered set, there is a nonzero $`t\in K`$, and $`h_K(X)\geq X_t`$. Thus the support random variable has unbounded upper support and positive variance. Sudakov's identity consequently yields the strict necessary condition

```math
2V_2(K)\lt V_1(K)^2.
```

This deduction would also exclude $`c^k/k!`$. Long's Corollary 4.13 and Remark 4.6 independently explain why a positive constant random support function is a completion object rather than the support function of a GB convex body. We disclose this comparison because it substantially limits the amount of new mathematics needed to resolve the 2025 statement.

The inspected source does not state the strict intrinsic-volume inequality above, the sequence-realizability conjecture, or its refutation. Its displayed (4.12) is the non-strict inequality $`V_2\leq V_1^2/2`$ with a diameter-dependent upper estimate. Theorem 1.3 characterizes equality in the mixed second-volume Alexandrov–Fenchel inequality, a different statement. Thus this is a deduction from earlier ingredients, not a claim to have reproved an already stated DGZ resolution. If an earlier explicit strict inequality or equivalent realizability obstruction is located, this package must be reclassified accordingly.

The final adversarial check specifically looked for a stated formula $`d(O,[K])=\mathop{\mathrm{arcosh}}(V_1(K)/\sqrt{2V_2(K)})`$ together with exclusion of $`O`$ from the embedded GB bodies. Such a pair would already express an equivalent strict obstruction. The introduction and Remark 4.6 do explicitly exclude $`O`$. The inspected v3 text does not display the distance-to-$`O`$ formula: equation (3.7) gives the distance between two actual GB bodies, and Sections 3.D and 4.D discuss the completion point. The distance-to-$`O`$ formula can instead be deduced by passing to the normalized-ball limit in equation (1.2). This is another short deduction from Long's machinery, which we disclose rather than describing it as an explicit earlier statement.

The [journal record](https://link.springer.com/article/10.1007/s10711-024-00957-5) gives acceptance on 23 September 2024 and publication on 15 January 2025 in *Geometriae Dedicata* 219, article 17. Its full text is subscription-only in the available page; only the primary arXiv v3 of 26 September 2024 was inspected in full. The author's research-page request timed out. Those access limits leave the published version uninspected.

## Current and nearby papers checked

The same three authors' [*Regularity of Gaussian processes, metric entropy and the Wills functional*, arXiv:2611.21460v1](https://arxiv.org/html/2611.21460v1), dated 16 November 2026, is a particularly relevant current source. We inspected its abstract, main results, relation to prior work, Gaussian-process conventions, intrinsic-volume inequalities, and relevant proof sections, and searched its complete HTML for conjecture, strictness, and sufficiency language. It concerns entropy, regularity, and growth exponents. Proposition 2.6 still states the non-strict intrinsic-volume inequalities. Its discussion of a refuted conjecture refers to Gao–Vitale, not Conjecture 3.6 of the 2025 paper. No resolution of the sequence-realizability statement was located there.

Jaouad Mourtada's [*Quantitative characterization of Gaussian small ball probabilities*, arXiv:2611.17071v1](https://arxiv.org/html/2611.17071v1), dated 12 November 2026, was also checked. We read the main geometric scope and Section 3.3 on recovering an ultra-log-concave sequence from its generating function, as well as the nearby extreme-case discussion. The results provide estimates for Gaussian small-ball probabilities and intrinsic volumes. The general ultra-log-concave lemma in Section 3.3 does not assert that every such sequence is geometrically realizable. No DGZ reference or strict realizability obstruction was found in the inspected material.

The [Math-Net author record](https://www.mathnet.ru/eng/person34864) and its [June 2026](https://www.mathnet.ru/eng/present50872) and [March 2026](https://www.mathnet.ru/eng/present49295) talks entitled *On Steiner entire function* were inspected. The talk pages contain bibliographic metadata but no proof or status update. The Steklov staff page failed to load, and the arXiv author-list endpoint was unavailable. These gaps are not treated as negative evidence.

## Repository and public-solution checks

The target was not present in the local repository's Markdown when searched for the authors, title, and arXiv identifier. The current remote HISTORY was also fetched and searched. Searches of accessible GitHub issues for the exact arXiv identifier and author names found no earlier target thread; after the reservation, the matching target thread is our [issue #199](https://github.com/1337isnot1337/solved-conjectures/issues/199). Broader Steiner-title searches were manually distinguished from unrelated Steiner-tree and Hadwiger material.

The public [10m-u/open-problems-catalog](https://github.com/10m-u/open-problems-catalog/tree/ca8d4d44ba3db527f19f28928c240168f545ecfe) was inspected at commit `ca8d4d44ba3db527f19f28928c240168f545ecfe`, whose complete, nontruncated tree contains 2,033 entries. Our lane checked the source indexes D, G, and Z and both geometry problem-file parts; the coordinating lane then fetched and searched all 26 source-letter indexes. No DGZ author, title, or identifier match appeared in those inspected files, and our geometry-file search found no matching ultra-log-concave-sequence entry. An issue search in that repository for Dospolova returned no matches. This bounded catalog check is separate from the broad web searches of public solution sites.

[MathDB entry 369313](https://mathdb.com/p/369313/conjecture-on-ultra-log-concave-intrinsic-volume-sequences) lists the same assertion and zero solutions. Its progress summary says it has never been refreshed. It was used as a discovery aid, not as evidence that the conjecture remains unresolved.

Two additional public proof archives were checked after they led to exclusions of other candidate problems. The complete 28-entry tree and README of [xzwwwwww/math](https://github.com/xzwwwwww/math/tree/93f15f5e04e25384d5eb3661bbfe53bac850f25f), pinned at `93f15f5e04e25384d5eb3661bbfe53bac850f25f`, contain no DGZ name, title, or identifier match. The [mxym/math](https://github.com/mxym/math) README was also searched for those terms without a match. These are bounded file checks, not claims to have inspected every proof in those repositories.

## Search coverage and conclusion

Both available search engines were used. Queries included the complete author combination; the exact title and arXiv identifier; Conjecture 3.6; counterexample, disproof, refutation, and solution terms; intrinsic-volume sequence realizability; strict Gaussian-bounded intrinsic-volume inequalities; factorial and Poisson equality cases; and Blaschke-diagram/Hilbert-space formulations. Domain-restricted queries covered public GitHub, Zenodo, and independent mathematical solution archives, including Trure Turing and Principia. Searches were repeated with recent-date filters and without them to capture both new resolutions and older equivalent statements.

No earlier explicit proof, disproof, or equivalent strict realizability obstruction was found in that search. Final root review passed, with Long's earlier ingredients prominently disclosed and the Vitale source-symbol ambiguity resolved through actual local image inspection. This conclusion is limited by search indexing and the inaccessible pages noted above. It is not a certification of global novelty or a claim that the required Gaussian-process theorems are new.

### `SOURCE_GLYPH_GATE.md`

# Vitale inequality: source-glyph hold resolved

Date: 2026-11-21 UTC. This was a source-verification hold, not a mathematical objection to the proposed proof. The hold is now resolved by inspection of the actual rendered original scan: **the printed symbol is nonstrict**.

## Actual rendering

After the earlier failed connector attempts, the analysis agent obtained the original PDF in the local runtime and rendered printed page 356. The combinatorics agent independently opened the resulting PNG through the local image viewer and saw the lower horizontal bar in Theorem 1. The displayed theorem states

```math
V_j(K)\leq V_1(K)^j/j!,\qquad j=2,3,\ldots.
```

Thus Theorem 1 does not supply the strict obstruction used in this package. The earlier extraction had lost the lower bar. This resolves this specific prior-theorem question; it does not turn a bounded priority search into proof of universal novelty.

The source URL is the linked packet below. The locally rendered artifact is `agent-analysis/vitale-theorem1.png`; the downloaded source is `agent-analysis/vitale-priority-source.pdf`. The paper itself is not republished in this repository.

The downloaded PDF has 1,810,199 bytes and SHA-256 `5213006d5754b7c1c4ee71f5de137b97d5316784b215bff9995da1e186f516cc`. The rendered PNG has 267,015 bytes and SHA-256 `baf89593c2f290edb486b94faa765d6ce944e2d2ad75b2dfeac232e7f6fd0550`. The page number is 356 in print and 34 in the combined PDF's one-based numbering.

## Audit history

Richard A. Vitale, *Intrinsic volumes and Gaussian processes*, Advances in Applied Probability 33 (2001), 354–364, Theorem 1 on printed page 356, is potentially decisive prior art. The accessible [lecture packet with the published article appended](https://case.edu/artsci/math/mwmeckes/perspectivesInHighDimensions/vitale.pdf) has the relevant page at zero-based PDF page 33.

The scan's extracted text renders the theorem's bound as

```math
V_j(K)\lt V_1(K)^j/j!,\qquad j=2,3,\ldots.
```

If that is the actual strict symbol in the published theorem, it explicitly rules out the proposed factorial family and this package must be excluded from the user's new-resolution count. If the printed symbol is nonstrict, the theorem supplies only the known necessary inequality.

The current web screenshot tool returns text containing an `ImageDisplayed` marker, with no usable image content. A payload audit by all three research agents found that no actual image had been visually verified. Any earlier review statement claiming inspection of rendered page images is withdrawn. The normalization and theorem-limit checks were based on extracted primary text.

There is circumstantial evidence for a nonstrict symbol, but it cannot replace inspection: printed page 355 explicitly includes all nonempty compact convex sets, hence singletons; a literally strict theorem would fail for a singleton unless a nontriviality exception is supplied. The same author's slide in the packet at zero-based page 19 explicitly uses the nonstrict bound. The scan also loses the nonstrict bar in several unrelated inequalities. None of this establishes the exact printed glyph in Theorem 1.

The Cambridge article landing page and direct content URL yielded only the access/abstract page, and the JSTOR stable page did not yield the theorem. Authorized public-network download attempts through Pyroam failed at the connector level. No access control was bypassed.

The initial instruction was to retain this package as research until an actual rendering resolved the ambiguity. That rendering has now been inspected. The earlier placeholder-based image-inspection claim remains withdrawn; the subsequent actual local-image inspection is the evidence that resolves the glyph.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/DospolovaGermanskovZaporozhets.lean` (15.5 KB)

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.MeasureTheory.Integral.Bochner.Basic
import Mathlib.Probability.Distributions.Gaussian.Real
import Mathlib.Probability.Distributions.Gaussian.IsGaussianProcess.Basic
import Mathlib.Data.Nat.Factorial.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.Positivity

namespace DospolovaGermanskovZaporozhets

noncomputable def factorialSequence (c : ℝ) (n : ℕ) : ℝ := c^n / (n.factorial : ℝ)

theorem factorialSequence_zero (c : ℝ) : factorialSequence c 0 = 1 := by
  simp [factorialSequence]

theorem factorialSequence_positive (c : ℝ) (hc : 0 < c) (n : ℕ) :
    0 < factorialSequence c n := by
  unfold factorialSequence
  positivity

theorem ultra_log_concavity_eq (c : ℝ) (n : ℕ) (hn : 1 ≤ n) :
    (factorialSequence c n)^2 = ((n+1 : ℕ) : ℝ) / n *
      factorialSequence c (n-1) * factorialSequence c (n+1) := by
  obtain ⟨k, rfl⟩ : ∃ k, n = k+1 := ⟨n-1, by omega⟩
  unfold factorialSequence
  have hk : (Nat.factorial k : ℝ) ≠ 0 := by positivity
  have hk1 : ((k+1 : ℕ) : ℝ) ≠ 0 := by positivity
  have hk2 : ((k+2 : ℕ) : ℝ) ≠ 0 := by positivity
  simp only [Nat.add_sub_cancel, Nat.factorial_succ, Nat.cast_mul, Nat.cast_add, Nat.cast_one]
  rw [show k+1+1 = k+2 by omega, pow_succ, show k+2 = (k+1)+1 by omega, pow_succ]
  field_simp
  ring

theorem scaled_ratio (c : ℝ) (hc : 0 < c) (n : ℕ) (hn : 1 ≤ n) :
    (n : ℝ) * factorialSequence c n / factorialSequence c (n-1) = c := by
  obtain ⟨k, rfl⟩ : ∃ k, n = k+1 := ⟨n-1, by omega⟩
  unfold factorialSequence
  have hf : (Nat.factorial k : ℝ) ≠ 0 := by positivity
  have hpow : c^k ≠ 0 := by positivity
  have hk : ((k+1 : ℕ) : ℝ) ≠ 0 := by positivity
  simp only [Nat.add_sub_cancel, Nat.factorial_succ, Nat.cast_mul, Nat.cast_add, Nat.cast_one, pow_succ]
  field_simp

open MeasureTheory Filter
open scoped Topology

theorem mean_strict_of_tail {Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (range : Ω → ℝ) (a : ℝ)
    (hint : Integrable range μ) (hbound : ∀ᵐ x ∂μ, a ≤ range x)
    (htail : 0 < μ {x | a < range x}) : a < ∫ x, range x ∂μ := by
  have hint' : Integrable (fun x => range x - a) μ := hint.sub (integrable_const a)
  have hnonneg : 0 ≤ᵐ[μ] (fun x => range x - a) := by
    filter_upwards [hbound] with x hx
    change 0 ≤ range x - a
    linarith
  have hsupport : 0 < μ (Function.support (fun x => range x - a)) := by
    apply lt_of_lt_of_le htail
    apply measure_mono
    intro x hx
    simp only [Set.mem_ofPred_eq] at hx
    change range x - a ≠ 0
    linarith
  have hpos := (integral_pos_iff_support_of_nonneg_ae hnonneg hint').2 hsupport
  rw [integral_sub hint (integrable_const a), integral_const] at hpos
  simpa using hpos

theorem ae_bound_of_countable_limit {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω)
    (range : Ω → ℝ) (b : ℕ → ℝ) (a : ℝ)
    (hlim : Tendsto b atTop (𝓝 a)) (hbound : ∀ n, ∀ᵐ x ∂μ, b n ≤ range x) :
    ∀ᵐ x ∂μ, a ≤ range x := by
  have hall : ∀ᵐ x ∂μ, ∀ n, b n ≤ range x := ae_all_iff.mpr hbound
  filter_upwards [hall] with x hx
  exact le_of_tendsto' hlim hx

theorem gaussian_tail_positive {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω)
    (X : Ω → ℝ) (hX : AEMeasurable X μ) (m : ℝ) (v : NNReal) (hv : v ≠ 0)
    (hlaw : μ.map X = ProbabilityTheory.gaussianReal m v) (a : ℝ) :
    0 < μ {x | a < X x} := by
  have hgauss : 0 < ProbabilityTheory.gaussianReal m v (Set.Ioi a) := by
    apply pos_iff_ne_zero.mpr
    intro hz
    have hac := ProbabilityTheory.gaussianReal_absolutelyContinuous' m hv
    have hz' := hac hz
    rw [Real.volume_Ioi] at hz'
    exact ENNReal.top_ne_zero hz'
  rw [← hlaw, Measure.map_apply_of_aemeasurable hX measurableSet_Ioi] at hgauss
  exact hgauss

theorem gaussian_forces_strict_mean {Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (range X : Ω → ℝ) (a m : ℝ) (v : NNReal)
    (hv : v ≠ 0) (hX : AEMeasurable X μ)
    (hlaw : μ.map X = ProbabilityTheory.gaussianReal m v)
    (hdom : ∀ᵐ x ∂μ, X x ≤ range x) (hint : Integrable range μ)
    (hbound : ∀ᵐ x ∂μ, a ≤ range x) : a < ∫ x, range x ∂μ := by
  apply mean_strict_of_tail μ range a hint hbound
  apply lt_of_lt_of_le (gaussian_tail_positive μ X hX m v hv hlaw a)
  apply measure_mono_ae
  filter_upwards [hdom] with x hx htail
  change a < X x at htail
  exact lt_of_lt_of_le htail hx

theorem no_saturated_gaussian_range {Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (range X : Ω → ℝ) (a m : ℝ) (v : NNReal)
    (hv : v ≠ 0) (hX : AEMeasurable X μ)
    (hlaw : μ.map X = ProbabilityTheory.gaussianReal m v)
    (hdom : ∀ᵐ x ∂μ, X x ≤ range x) (hint : Integrable range μ)
    (hbound : ∀ᵐ x ∂μ, a ≤ range x) : (∫ x, range x ∂μ) ≠ a := by
  exact ne_of_gt (gaussian_forces_strict_mean μ range X a m v hv hX hlaw hdom hint hbound)

noncomputable def sampleRange {T Ω : Type*} (K : Set T) (X : T → Ω → ℝ) (ω : Ω) : ℝ :=
  sSup ((fun t => X t ω) '' K) - sInf ((fun t => X t ω) '' K)

theorem increment_le_sampleRange {T Ω : Type*} (K : Set T) (X : T → Ω → ℝ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (ω : Ω)
    (hupper : BddAbove ((fun u => X u ω) '' K))
    (hlower : BddBelow ((fun u => X u ω) '' K)) :
    X s ω - X t ω ≤ sampleRange K X ω := by
  unfold sampleRange
  have h1 : X s ω ≤ sSup ((fun u => X u ω) '' K) := le_csSup hupper ⟨s, hs, rfl⟩
  have h2 : sInf ((fun u => X u ω) '' K) ≤ X t ω := csInf_le hlower ⟨t, ht, rfl⟩
  linarith

theorem process_range_strict {T Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (a m : ℝ) (v : NNReal)
    (hv : v ≠ 0) (hX : AEMeasurable (fun ω => X s ω - X t ω) μ)
    (hlaw : μ.map (fun ω => X s ω - X t ω) = ProbabilityTheory.gaussianReal m v)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hbound : ∀ᵐ ω ∂μ, a ≤ sampleRange K X ω) :
    a < ∫ ω, sampleRange K X ω ∂μ := by
  apply gaussian_forces_strict_mean μ (sampleRange K X) (fun ω => X s ω - X t ω)
    a m v hv hX hlaw ?_ hint hbound
  filter_upwards [hbounded] with ω hω
  exact increment_le_sampleRange K X s t hs ht ω hω.1 hω.2

theorem gaussian_process_range_strict {T Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (hX : ProbabilityTheory.IsGaussianProcess X μ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (a : ℝ)
    (hvariance : 0 < ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hbound : ∀ᵐ ω ∂μ, a ≤ sampleRange K X ω) :
    a < ∫ ω, sampleRange K X ω ∂μ := by
  have hgauss := hX.hasGaussianLaw_fun_sub (s := s) (t := t)
  have hv : (ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ).toNNReal ≠ 0 :=
    ne_of_gt (Real.toNNReal_pos.mpr hvariance)
  exact process_range_strict μ K X s t hs ht a
    (∫ ω, (X s ω - X t ω) ∂μ)
    (ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ).toNNReal
    hv hgauss.aemeasurable hgauss.map_eq_gaussianReal hbounded hint hbound

theorem gaussian_process_strict_from_local_bounds {T Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (hX : ProbabilityTheory.IsGaussianProcess X μ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (a : ℝ) (b : ℕ → ℝ)
    (hvariance : 0 < ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ) (hlim : Tendsto b atTop (𝓝 a))
    (hlocal : ∀ n, ∀ᵐ ω ∂μ, b n ≤ sampleRange K X ω) :
    a < ∫ ω, sampleRange K X ω ∂μ :=
  gaussian_process_range_strict μ K X hX s t hs ht a hvariance hbounded hint
    (ae_bound_of_countable_limit μ (sampleRange K X) b a hlim hlocal)

theorem gaussian_process_strict_from_local_sup {T Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (hX : ProbabilityTheory.IsGaussianProcess X μ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (S : Set ℝ)
    (hS : S.Nonempty) (hSbound : BddAbove S)
    (hvariance : 0 < ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hlocal : ∀ b ∈ S, ∀ᵐ ω ∂μ, b ≤ sampleRange K X ω) :
    sSup S < ∫ ω, sampleRange K X ω ∂μ := by
  obtain ⟨b, _, hlim, hb⟩ := exists_seq_tendsto_sSup hS hSbound
  apply gaussian_process_strict_from_local_bounds μ K X hX s t hs ht (sSup S) b
    hvariance hbounded hint hlim
  intro n
  exact hlocal (b n) (hb n)

theorem sampleRange_mono {T Ω : Type*} (A B : Set T) (X : T → Ω → ℝ)
    (hA : A.Nonempty) (hAB : A ⊆ B) (ω : Ω)
    (hupper : BddAbove ((fun u => X u ω) '' B))
    (hlower : BddBelow ((fun u => X u ω) '' B)) :
    sampleRange A X ω ≤ sampleRange B X ω := by
  have himage : ((fun u => X u ω) '' A) ⊆ ((fun u => X u ω) '' B) := Set.image_mono hAB
  have hne : (((fun u => X u ω) '' A) : Set ℝ).Nonempty := hA.image _
  have hs := csSup_le_csSup hupper hne himage
  have hi := csInf_le_csInf hlower hne himage
  unfold sampleRange
  linarith

theorem local_limit_bounded {T Ω : Type*} [MeasurableSpace Ω]
    (μ : Measure Ω) (K : Set T) (X : T → Ω → ℝ) (A : ℕ → Set T) (b : ℝ)
    (hne : ∀ n, (A n).Nonempty) (hsub : ∀ n, A n ⊆ K)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hlim : ∀ᵐ ω ∂μ, Tendsto (fun n => sampleRange (A n) X ω) atTop (𝓝 b)) :
    ∀ᵐ ω ∂μ, b ≤ sampleRange K X ω := by
  filter_upwards [hbounded, hlim] with ω hw hl
  apply le_of_tendsto' hl
  intro n
  exact sampleRange_mono (A n) K X (hne n) (hsub n) ω hw.1 hw.2

theorem local_oscillation_strict {T Ω : Type*} [PseudoMetricSpace T] [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (hX : ProbabilityTheory.IsGaussianProcess X μ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (osc : T → ℝ)
    (hoscBound : BddAbove (osc '' K))
    (hvariance : 0 < ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hlocal : ∀ u ∈ K, ∀ᵐ ω ∂μ,
      Tendsto (fun n : ℕ => sampleRange (K ∩ Metric.ball u (1/((n:ℝ)+1))) X ω) atTop (𝓝 (osc u))) :
    sSup (osc '' K) < ∫ ω, sampleRange K X ω ∂μ := by
  have hne : K.Nonempty := ⟨s, hs⟩
  apply gaussian_process_strict_from_local_sup μ K X hX s t hs ht (osc '' K)
    (hne.image osc) hoscBound hvariance hbounded hint
  intro b hb
  obtain ⟨u, hu, rfl⟩ := hb
  apply local_limit_bounded μ K X (fun n => K ∩ Metric.ball u (1/((n:ℝ)+1))) (osc u)
  · intro n
    exact ⟨u, hu, Metric.mem_ball_self (by positivity)⟩
  · intro n
    exact Set.inter_subset_left
  · exact hbounded
  · exact hlocal u hu

theorem local_oscillation_bounded {T Ω : Type*} [PseudoMetricSpace T] [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (osc : T → ℝ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hlocal : ∀ u ∈ K, ∀ᵐ ω ∂μ,
      Tendsto (fun n : ℕ => sampleRange (K ∩ Metric.ball u (1/((n:ℝ)+1))) X ω) atTop (𝓝 (osc u))) :
    BddAbove (osc '' K) := by
  refine ⟨∫ ω, sampleRange K X ω ∂μ, ?_⟩
  rintro y ⟨u, hu, rfl⟩
  have ha : ∀ᵐ ω ∂μ, osc u ≤ sampleRange K X ω := by
    apply local_limit_bounded μ K X (fun n => K ∩ Metric.ball u (1/((n:ℝ)+1))) (osc u)
    · intro n
      exact ⟨u, hu, Metric.mem_ball_self (by positivity)⟩
    · intro n
      exact Set.inter_subset_left
    · exact hbounded
    · exact hlocal u hu
  have h := integral_mono_ae (integrable_const (osc u)) hint ha
  simpa using h

theorem local_oscillation_strict_unconditional_bound {T Ω : Type*} [PseudoMetricSpace T] [MeasurableSpace Ω]
    (μ : Measure Ω) [IsProbabilityMeasure μ] (K : Set T) (X : T → Ω → ℝ)
    (hX : ProbabilityTheory.IsGaussianProcess X μ)
    (s t : T) (hs : s ∈ K) (ht : t ∈ K) (osc : T → ℝ)
    (hvariance : 0 < ProbabilityTheory.variance (fun ω => X s ω - X t ω) μ)
    (hbounded : ∀ᵐ ω ∂μ, BddAbove ((fun u => X u ω) '' K) ∧ BddBelow ((fun u => X u ω) '' K))
    (hint : Integrable (sampleRange K X) μ)
    (hlocal : ∀ u ∈ K, ∀ᵐ ω ∂μ,
      Tendsto (fun n : ℕ => sampleRange (K ∩ Metric.ball u (1/((n:ℝ)+1))) X ω) atTop (𝓝 (osc u))) :
    sSup (osc '' K) < ∫ ω, sampleRange K X ω ∂μ :=
  local_oscillation_strict μ K X hX s t hs ht osc
    (local_oscillation_bounded μ K X osc hbounded hint hlocal) hvariance hbounded hint hlocal

theorem sampleRange_nonnegative {T Ω : Type*} (K : Set T) (X : T → Ω → ℝ)
    (hK : K.Nonempty) (ω : Ω)
    (hupper : BddAbove ((fun u => X u ω) '' K))
    (hlower : BddBelow ((fun u => X u ω) '' K)) : 0 ≤ sampleRange K X ω := by
  obtain ⟨t, ht⟩ := hK
  unfold sampleRange
  have h1 := le_csSup hupper (show X t ω ∈ (fun u => X u ω) '' K from ⟨t, ht, rfl⟩)
  have h2 := csInf_le hlower (show X t ω ∈ (fun u => X u ω) '' K from ⟨t, ht, rfl⟩)
  linarith

noncomputable def localRange {T Ω : Type*} [PseudoMetricSpace T]
    (K : Set T) (X : T → Ω → ℝ) (t : T) (ω : Ω) (n : ℕ) : ℝ :=
  sampleRange (K ∩ Metric.ball t (1/((n:ℝ)+1))) X ω

theorem localRange_tendsto {T Ω : Type*} [PseudoMetricSpace T] (K : Set T)
    (X : T → Ω → ℝ) (t : T) (ht : t ∈ K) (ω : Ω)
    (hupper : BddAbove ((fun u => X u ω) '' K))
    (hlower : BddBelow ((fun u => X u ω) '' K)) :
    Tendsto (localRange K X t ω) atTop (𝓝 (⨅ n, localRange K X t ω n)) := by
  have hsub : ∀ n : ℕ, K ∩ Metric.ball t (1/((n:ℝ)+1)) ⊆ K := fun _ => Set.inter_subset_left
  have hne : ∀ n : ℕ, (K ∩ Metric.ball t (1/((n:ℝ)+1))).Nonempty := by
    intro n
    exact ⟨t, ht, Metric.mem_ball_self (by positivity)⟩
  have hanti : Antitone (localRange K X t ω) := by
    intro n m hnm
    unfold localRange
    have hr : (1 : ℝ)/((m:ℝ)+1) ≤ 1/((n:ℝ)+1) := by
      apply one_div_le_one_div_of_le (by positivity)
      exact_mod_cast Nat.add_le_add_right hnm 1
    have hsubset : K ∩ Metric.ball t (1/((m:ℝ)+1)) ⊆
        K ∩ Metric.ball t (1/((n:ℝ)+1)) :=
      Set.inter_subset_inter_right K (Metric.ball_subset_ball hr)
    apply sampleRange_mono _ _ X (hne m) hsubset ω
    · exact (BddAbove.mono (Set.image_mono (hsub n))) hupper
    · exact (BddBelow.mono (Set.image_mono (hsub n))) hlower
  have hbelow : BddBelow (Set.range (localRange K X t ω)) := by
    refine ⟨0, ?_⟩
    rintro y ⟨n, rfl⟩
    apply sampleRange_nonnegative _ X (hne n) ω
    · exact (BddAbove.mono (Set.image_mono (hsub n))) hupper
    · exact (BddBelow.mono (Set.image_mono (hsub n))) hlower
  exact tendsto_atTop_ciInf hanti hbelow

end DospolovaGermanskovZaporozhets
```

