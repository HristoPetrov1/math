# 1. Steinke–Zakynthinou 不可知阈值问题

- **英文原名**: Steinke–Zakynthinou agnostic threshold problem
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/steinke-zakynthinou-thresholds/`
- **Matched Lean Files**: `lean/Conjectures/SteinkeZakynthinou.lean`, `lean/Conjectures/SteinkeZakynthinou/SourceClass.lean`, `lean/Conjectures/SteinkeZakynthinou/OutputKernel.lean`, `lean/Conjectures/SteinkeZakynthinou/ConditionalKernel.lean`, `lean/Conjectures/SteinkeZakynthinou/JointKL.lean`, `lean/Conjectures/SteinkeZakynthinou/Rounding.lean`, `lean/Conjectures/SteinkeZakynthinou/Adjacency.lean`, `lean/Conjectures/SteinkeZakynthinou/Averaging.lean`

---

## 文字说明与证明

### `README.md`

# Steinke–Zakynthinou's agnostic threshold problem

Complete proposed proof of the separately rewarded proper-threshold
problem in Section 3 of Steinke and Zakynthinou's COLT 2020 open-problem
paper. The proof passed two independent internal mathematical reviews;
the fresh primary-source audit found no earlier exact resolution. It is
externally unrefereed. Lean proves the full proper threshold prize statement.
No prize has been submitted, accepted, or paid.

## Result

The Lean theorem gives one proper randomized learner for each positive sample size. Its original CMI is at most **300 nats** for every iid labeled distribution. On every sample its expected empirical excess is at most $`512/\sqrt n`$. The source comparator class includes the always-zero threshold at infinity. The returned finite real threshold has a Borel Markov law. [Lean scope review](LEAN_REVIEW.md) · [Source theorem](../../lean/Conjectures/SteinkeZakynthinou.lean)

The [private-tag proof](PROOF.md) analyzes a different construction. It obtains less than 21 nats and empirical excess at most $`2056/\sqrt n`$.

A [finite-coin version](EFFICIENCY.md) gives a worst-case polynomial-time proper learner with CMI below 23 nats and expected samplewise empirical excess at most $`2057/\sqrt n`$. It uses $`O(n\log(n+1))`$ fair bits and feature comparisons. The [implementation](efficient.py) accepts exact rational inputs. The efficiency provision adds 20% if the sponsors accept it.

A [deterministic polynomial-time learner](DETERMINISTIC.md) achieves the same prize target using the order of the input rows. Its empirical excess is at most $`2048\lceil\sqrt n\rceil/n`$ on every ordered sample, and its original CMI is below 7000 nats. The [priority lemma](PRIORITY.md) bounds the information cost of selecting one row. The [implementation](deterministic.py) computes exact rational weights. The prize terms specify a further 20% for determinism, for a potential US$28 if the authors apply both increases to the base.

The proof combines a randomly shifted tree on a folded rank cycle,
an adjacent-sample information comparison, private tags with endpoint
rounding, and an adaptive rank code that converts the result to a proper
threshold without changing its training predictions.

This is one paid mathematical target. The proper and improper variants
are not counted separately. The general VC-dimension conjecture remains
open in this work.

## Evidence

- [Complete proof](PROOF.md).
- [Exact statement, current offer, and prior-art audit](PRIOR_AUDIT.md).
- [Independent shifted-tree and atom review](TREE_REVIEW.md).
- [Independent properization review](PROPERIZATION_REVIEW.md).
- [Coordinator's separate full-proof review](ROOT_REVIEW.md).
- [Consolidated proof composition check](COMPOSITION_REVIEW.md).
- [Exact finite diagnostic](verify.py) and [its recorded result](verification.json).
- [Original reviewed draft bytes and hashes](reviewed-sources.json).
- [Research coordination](https://github.com/1337isnot1337/solved-conjectures/issues/223).

## Reproduce the supplementary check

```sh
python3 results/steinke-zakynthinou-thresholds/verify.py --max-n 6
python3 results/steinke-zakynthinou-thresholds/verify_efficiency.py
python3 results/steinke-zakynthinou-thresholds/verify_deterministic.py
```

The standard-library script checks all small replacement pairs and label
assignments through sample size six, including cycle folds, paired leaf
costs, and exact inactive-node cancellation. The all-size information
and accuracy claims use the written proof, not an extrapolation from
these checks. The second checker replays 8,190 finite-coin runs against a separate implementation that counts each candidate’s empirical losses directly.

The third checker independently enumerates every shifted-tree leaf on 125 sample multisets, compares the decoder on 1,364 ordered samples, and measures the priority inequalities over every rank permutation for 203 weight vectors.

## Prize and verification status

The [primary offer](https://proceedings.mlr.press/v125/steinke20b/steinke20b.pdf)
states US$20 for the proper real-threshold problem and US$15 for an
improper learner, with optional bonuses. No expiry or withdrawal was
found in the checked sources. Current sponsor acceptance is not known;
no bonus, award, or payment is claimed.

[The Lean theorem](../../lean/Conjectures/SteinkeZakynthinou.lean) proves the source statement for the actual measurable proper learner, with original CMI at most 300 nats or 600 bits and expected empirical excess at most $`512/\sqrt n`$ on every labeled sample. One constant, 1024, satisfies both source inequalities. The Lean learner uses the rational child rule and label-first rounding. The stronger information constant and the efficiency and determinism extensions have their own written proofs.

```sh
cd lean
lake build Conjectures.SteinkeZakynthinou
lake env python3 ../scripts/replay_lean.py --root Conjectures.SteinkeZakynthinou
```

### `PROOF.md`

# Proper agnostic threshold learning with constant conditional mutual information

21 November 2026. Complete proposed proof, independently checked within
this research effort. The [companion Lean theorem](../../lean/Conjectures/SteinkeZakynthinou.lean)
proves the proper threshold prize statement with its own constants. The [source audit](PRIOR_AUDIT.md) found no earlier
resolution of the exact separately rewarded threshold problem.

## Theorem

For each positive integer $`n`$, there is one distribution-independent,
measurable randomized learner $`A_n`$ that outputs a finite real parameter
$`t`$, representing the proper classifier $`h_t(x)=1[x\ge t]`$, such that
for every probability distribution $`D`$ on $`\mathbb R\times\{0,1\}`$,

```math
I(A_n(\widetilde Z_S);S\mid\widetilde Z)<21
```

in nats, and for every individual labeled sample $`z`$ of size $`n`$,

```math
\mathbb E_{A_n}\widehat L_z(A_n(z))
\le\inf_{t\in\mathbb R}\widehat L_z(h_t)+\frac{2056}{\sqrt n}.
```

Here $`\widetilde Z`$ is an iid paired supersample from $`D`$ and
$`S`$ is its independent fair selector. The constant 4096 in both places
satisfy the single-constant convention of the sponsor's Conjecture 6,
whether information is measured in nats or bits. No restriction on
feature atoms or label noise is imposed.

The theorem resolves the real-threshold case offered separately in
[Steinke and Zakynthinou's COLT 2020 open-problem paper](https://proceedings.mlr.press/v125/steinke20b/steinke20b.pdf),
Section 3. It does not resolve their general VC-dimension conjecture.
The US$20 proper and US$15 improper offers concern alternative versions
of this same problem; they are not counted as separate solutions.

## Algorithm and proof structure

1. Give each input observation an independent uniform tag and sort by the
   lexicographic feature-tag order.
2. List the canonical threshold cuts, append the all-zero endpoint, and
   traverse this list forward and backward to form a folded cycle.
3. Apply a uniform random cyclic shift to a balanced binary tree on the
   cycle positions. At depth $`j`$, choose a child using the soft minimum
   of the two child empirical minima, with noise scale
   $`128\sqrt n\,2^{-j/4}`$.
4. At the selected tagged cut, use the closed real endpoint when its tag
   is at most one half and the open endpoint otherwise. Keep the all-zero
   endpoint if it was selected.
5. Replace an open endpoint by the next larger observed feature, or by
   $`w+1`$ if none exists. Replace the all-zero endpoint by one plus the
   sample maximum. These last changes preserve every training prediction
   and always return a finite closed threshold.

If two augmented features coincide, return the fixed threshold at zero.
This is a null event for every fixed input sample and every iid input
distribution, so it changes none of the stated expectations or information
quantities and makes the procedure everywhere defined.

Part I proves constant original information and the required empirical
accuracy through step 4. Part II proves that step 5 preserves empirical loss and bounds the final
information by twice the preceding information plus a universal additive constant. The final constant
calculation appears after Part II. The proof never gives the learner a
ghost sample or the underlying distribution.

## Part I. The shifted tree and private-tag rounding

### 1. The intermediate improper theorem

Let

```math
\mathcal T=\{x\mapsto1[x\ge t]:t\in\mathbb R\}
\cup\{x\mapsto0\}.
```

For each $`n\ge1`$, the algorithm described below outputs either a closed threshold, an open threshold $`x\mapsto1[x>w]`$, or the constant-zero function. All are measurable binary functions. The open thresholds make the construction improper for the displayed class.

The claim is that absolute finite constants $`C_I,C_L`$ satisfy

```math
\mathop{\mathrm{CMI}}_D(A_n)\le C_I
\quad\text{for every distribution }D\text{ on }\mathbb R\times\{0,1\},
\tag{1}
```

and, for every individual labeled sample $`z`$ of size $`n`$,

```math
\mathbb E_{A_n}\widehat L_z(A_n(z))
\le\inf_{h\in\mathcal T}\widehat L_z(h)+\frac{C_L}{\sqrt n}.
\tag{2}
```

The CMI in (1) is $`I(A_n(\widetilde Z_S);S\mid\widetilde Z)`$, where the $`n\times2`$ pool is iid from $`D`$ and its selector bits are independent and fair. All information is in nats.

We first construct an auxiliary learner for distinct features in a measurable total order. Only comparisons and ranks are used. This interface includes the lexicographic order on $`\mathbb R\times(0,1)`$; no embedding of that entire order into the real line is assumed.

### 2. The distinct-feature auxiliary learner

Consider $`n`$ observations with distinct ordered features

```math
x_0\lt x_1\lt \cdots\lt x_{n-1}.
```

Let $`t_i=x_i`$ for $`i\lt n`$ and let $`t_n=\infty`$ denote the constant-zero rule. These are the $`n+1`$ canonical prediction traces. Write $`L_z(t)`$ for total, rather than normalized, empirical binary loss. Adjacent canonical losses differ by one in absolute value.

Set $`N=n+1`$ and $`M=2N`$. Make the cyclic leaf list

```math
t_0^+,t_1^+,\ldots,t_n^+,
t_n^-,t_{n-1}^-,\ldots,t_0^-.
\tag{3}
```

The signs distinguish two copies of the same hypothesis. Every step of this cycle changes total loss by at most one, including the two turning points and the closing step.

Fix a balanced binary tree on the ordinary positions $`0,\ldots,M-1`$: split each interval of size at least two into consecutive parts whose sizes differ by at most one. Its leaves are the individual positions. At depth $`j`$, every node has at most $`\lceil M/2^j\rceil`$ positions; its height is at most $`\lceil\log_2 M\rceil`$.

Independently choose a uniform cyclic shift $`\theta\in\{0,\ldots,M-1\}`$. Position $`h`$ of the tree represents leaf $`h+\theta\pmod M`$ of (3). At a visited internal node of depth $`j`$, let $`m_0,m_1`$ be the minimum total losses over the two child leaf sets. Put

```math
\sigma_j=128\sqrt n\,2^{-j/4}.
```

Choose child $`c\in\{0,1\}`$ with probability

```math
\Pr(c)=\frac{e^{-m_c/\sigma_j}}
{e^{-m_0/\sigma_j}+e^{-m_1/\sigma_j}},
\tag{4}
```

using fresh randomness at each choice. At the terminal leaf, output its canonical threshold.

For the information proof, augment that output. If its oriented leaf identifier is $`a`$ and its position in (3) is $`\mathop{\mathrm{pos}}_z(a)`$, also output

```math
V=\theta-\mathop{\mathrm{pos}}_z(a)\pmod M.
\tag{5}
```

Call the augmented output $`O=(a,V)`$. The actual threshold is a deterministic function of $`O`$. All constructions are measurable finite operations. They are permutation invariant because they use the sorted labeled observations, not their input indices.

#### Accuracy of the auxiliary learner

If the two child minima differ by $`\Delta\ge0`$, the conditional expected increase in the minimum upon choosing a child is

```math
\frac{\Delta}{1+e^{\Delta/\sigma_j}}\le\sigma_j.
```

The increases telescope along each path. With

```math
\eta=1-2^{-1/4}>0,
```

this gives, for every fixed distinct-feature sample,

```math
\mathbb E L_z(A_n^{\mathrm{aux}}(z))
\le\min_t L_z(t)+\frac{128\sqrt n}{\eta}.
\tag{6}
```

The folded copies and random shift change neither the global minimum nor this calculation.

### 3. Exact alignment for adjacent samples

Let $`z^0=C\cup\{u\}`$ and $`z^1=C\cup\{v\}`$ have size $`n`$, with $`n-1`$ shared observations and all $`n+1`$ feature values in their union distinct. The augmented leaf identifiers common to the two samples are the oriented copies of shared observations and of infinity.

For a common augmented output $`(a,V)`$, the abstract terminal tree position is $`-V\pmod M`$ under both laws. Thus the abstract tree path is the same. The shifts used under the two samples are respectively $`V+\mathop{\mathrm{pos}}_{z^b}(a)`$. Their node intervals are aligned relative to the common oriented output, rather than to a fixed data-dependent origin.

#### A uniform bound on corresponding leaf costs

Form the sorted union sample $`C\cup\{u,v\}`$, append infinity, and fold its list as in (3). This union cycle has $`M+2`$ positions. The cycle for $`z^0`$ is obtained by deleting the two oriented copies of $`v`$; the cycle for $`z^1`$ deletes the two copies of $`u`$.

Index either sample cycle forward from the common anchor $`a`$. At an equal relative cyclic offset $`r\in\{0,\ldots,M-1\}`$, its position in the union cycle is $`r+k_b`$, where $`k_b\in\{0,1,2\}`$ counts deleted union positions passed along that arc. The two union positions differ by at most two. The union loss is 1-Lipschitz around its folded cycle, so these two union losses differ by at most two.

The total loss on either sample is the union loss minus the absent observation's binary loss. The latter two subtracted values are in $`\{0,1\}`$. Thus the corresponding own-sample losses differ by at most three; we use the loose bound four below. Taking minima over any pair of corresponding abstract child intervals preserves that bound. Therefore, if

```math
\lambda_b=(m_{b0}-m_{b1})/\sigma_j
```

is the logistic parameter at a pair of aligned nodes, then

```math
|\lambda_0-\lambda_1|\le8/\sigma_j.
\tag{7}
```

#### Exact locality

At a pair of aligned parent nodes, call the comparison active if at least one oriented copy of $`u`$ lies in the $`z^0`$ parent interval or at least one copy of $`v`$ lies in the $`z^1`$ parent interval.

If the comparison is inactive, both parent intervals consist entirely of common leaf identifiers. They have the same size, contain the same anchor in the same relative position, and occur in the same common cyclic order. Walking left and right from the anchor therefore identifies their leaf sequences exactly; the child sequences agree as well.

Moreover, the binary loss of observation $`u`$ is constant on this common interval. In the folded order it can change only when passing one of the two copies of $`u`$, both of which are outside the interval. The same holds for $`v`$. The total-loss difference between samples is consequently one constant across the whole parent interval. Both child minima shift by that same constant, so

```math
\lambda_0=\lambda_1
\quad\text{at every inactive comparison.}
\tag{8}
```

Along a common abstract output path, the active depths form an initial segment: each source node is nested inside its source parent, so once both unmatched observations are outside, they stay outside.

This locality statement is the reason for folding the order. A circular list that simply jumps from infinity back to the first threshold would introduce an additional loss discontinuity unrelated to the changed observation.

### 4. Exact density ratios without a path-KL assumption

Let $`q_b(a,V)`$ be the mass of a common augmented output under sample $`z^b`$. The change of variables from $`(\theta,\text{terminal leaf})`$ to $`(a,V)`$ is a bijection, and therefore

```math
q_b(a,V)=\frac1M\prod_{j\text{ on its abstract path}}p_{b,j},
\tag{9}
```

where $`p_{b,j}`$ is the probability in (4) of the specified child. Every factor is positive. The two paths in (9) are identical abstract paths, even though their shifts depend on the final output.

The logarithm of a logistic child probability is 1-Lipschitz in its logistic parameter. If $`I_j(a,V)`$ is the indicator of an active comparison and

```math
\Lambda(a,V)=\log\frac{q_0(a,V)}{q_1(a,V)},
```

then (7)–(9) imply

```math
|\Lambda|\le8\sum_j I_j/\sigma_j.
\tag{10}
```

No conditional path-KL cancellation is asserted. All subsequent bounds use the actual joint masses in (9).

Because the active depths are an initial segment, the geometric sum in (10) gives

```math
\Lambda^2
\le\frac{64}{128^2\eta^2 n}\sum_{j\ge0}2^{j/2}I_j.
\tag{11}
```

There is also a global finite likelihood-ratio bound. The deepest internal depth $`j`$ satisfies $`2^j\lt M\le4n`$. Thus

```math
|\Lambda|\le D_0:=\frac{8\sqrt2}{128\eta}<1,
\qquad q_0\le e q_1,\quad q_1\le e q_0.
\tag{12}
```

For the strict inequality, $`\eta>1/8`$ follows from $`(8/7)^4<2`$, and then $`D_0\lt \sqrt2/2<1`$. The constants are deliberately loose. The factor 128 in the noise scale was proposed by the coordinator to make the transport constant at most $`e`$.

### 5. Averaging the active-node charge

Now let the shared observations and the two fresh observations be independent from an arbitrary distribution on the ordered feature-label space for which features are distinct almost surely.

Conditional on the unordered sample $`z^0`$, its distinguished observation $`u`$ is uniform among its $`n`$ observations. The auxiliary learner is permutation invariant. For any fixed augmented output and its depth-$`j`$ node, at most the number of node leaves are represented observation identifiers. Infinity leaves can only lower this count. Consequently the expected probability, under the law for $`z^0`$, that its own distinguished observation occurs in its node is at most

```math
\frac{\lceil M/2^j\rceil}{n}\le8\,2^{-j}.
\tag{13}
```

Only existing internal nodes are considered. The last inequality uses $`2^j\lt M\le4n`$. Restricting the sum to common augmented outputs only decreases this own-sample charge.

The corresponding event for $`v`$ belongs to the other sample's node. On common outputs, transport it to its own law by (12):

```math
\sum_{\mathrm{common}}q_0\,1[v\text{ occurs in node }1]
\le e\sum_{\mathrm{common}}q_1\,1[v\text{ occurs in node }1].
```

Then apply (13) under $`z^1`$. Repeating with the roles reversed yields

```math
\mathbb E\sum_{\mathrm{common}}(q_0+q_1)I_j
\le16(1+e)2^{-j}.
\tag{14}
```

This uses iid exchangeability only for the own-sample distinguished index. It does not assume that a ghost observation is uniform inside a node chosen under the other sample's law.

The augmented outputs outside the common support are precisely the oriented copies of $`u`$ under $`z^0`$ and of $`v`$ under $`z^1`$, with any relative shift. By the same permutation invariance, each expected missing-support mass is at most $`1/n`$.

### 6. Adjacent Jensen–Shannon divergence and original CMI

For two positive masses $`p,q`$, their contribution to equal-mixture Jensen–Shannon divergence is bounded by

```math
\frac12\left[p\log\frac{2p}{p+q}
+q\log\frac{2q}{p+q}\right]
\le\frac{(p-q)^2}{2(p+q)}
\le\frac{p+q}{8}\left(\log\frac pq\right)^2.
\tag{15}
```

The first inequality uses $`\log x\le x-1`$; the second uses $`|\tanh(t/2)|\le|t|/2`$. A mass present on only one side contributes half that mass times $`\log2`$.

Combining (11), (14), and (15), then summing the geometric series, proves

```math
\mathbb E\mathop{\mathrm{JS}}(q_0,q_1)
\le\frac{C_I}{n},
```

where one valid absolute constant is

```math
C_I=\log2+
\frac{1+e}{128\eta^2(1-2^{-1/2})}.
\tag{16}
```

For completeness, tensorize the independent selector bits in the CMI experiment:

```math
I(O;S\mid T)
\le\sum_{i=1}^n I(O;S_i\mid T,S_{-i}).
```

After averaging over the iid pool and the other selector bits, every summand is the expected Jensen–Shannon divergence between the two output laws on $`n-1`$ shared iid observations and two fresh iid alternatives. Unused pool entries do not affect either learner law. Equation (16) therefore gives

```math
\mathop{\mathrm{CMI}}_D(O)\le C_I.
\tag{17}
```

The actual auxiliary threshold has no greater CMI. This is an averaged iid statement, which is the quantifier required by the target; no fixed-pool constant-CMI claim is used.

### 7. Private tags remove the distinct-feature restriction

On an arbitrary real-feature sample $`z=((X_i,Y_i))_{i=1}^n`$, independently assign tags $`U_i\sim\mathop{\mathrm{Uniform}}(0,1)`$. Use the distinct lexicographically ordered features $`(X_i,U_i)`$ in the auxiliary learner. Its output is a virtual cut $`(w,u)`$ or infinity.

Round without consulting the dataset:

```math
(w,u)\longmapsto
\begin{cases}
x\mapsto1[x\ge w],&u\le1/2,\\
x\mapsto1[x>w],&u>1/2.
\end{cases}
\tag{18}
```

Infinity maps to the constant-zero function. This is the coordinator's improper rounding rule. It requires no successor feature, group multiplicity, or data-dependent postprocessing beyond the virtual output itself.

#### Information after rounding

In the CMI experiment, assign independent tags to the entire pool before selecting. The selected tags have exactly the distribution of the algorithm's private tags. The full tag array $`U`$ is independent of the original selector conditional on the original pool $`T`$. By data processing and (17),

```math
I(A_n;S\mid T)
\le I(A_n,U;S\mid T)
=I(A_n;S\mid T,U)
\le I(O;S\mid T,U)
\le C_I.
\tag{19}
```

The last quantity is the auxiliary CMI for the iid tagged distribution. The comparison-based proof applies directly to its lexicographic order. It never invokes a global order embedding into $`\mathbb R`$.

### 8. Accuracy after rounding, on every original dataset

Fix the original labeled dataset. For each equal-feature group $`g`$ of size $`m_g`$, let $`a_i=2Y_i-1`$ and $`A_g=\sum_{i\in g}a_i`$. Define its signed tag bridge

```math
E_g(u)=\sum_{i\in g}a_i\bigl(1[U_i\lt u]-u\bigr),
\quad 0\le u\le1.
```

Let $`L_g^-`$ be the empirical loss immediately before crossing this group; the loss immediately after crossing is $`L_g^+=L_g^-+A_g`$. At a virtual cut inside the group,

```math
L^{\mathrm{virtual}}(w,u)=L_g^-+uA_g+E_g(u).
\tag{20}
```

Write $`M`$ for the minimum total loss over the original threshold class on this fixed sample. Both endpoint losses are at least $`M`$: the closed threshold is in the original class, while the open threshold has the same empirical trace as the next observed feature threshold, or infinity. Thus both $`L_g^- -M`$ and $`L_g^+-M`$ are nonnegative.

If $`u\le1/2`$, the coefficient of $`L_g^- -M`$ in their convex combination is at least one half; if $`u>1/2`$, the coefficient of $`L_g^+-M`$ is at least one half. The rounding rule therefore satisfies

```math
L^{\mathrm{round}}-M
\le2\bigl(L_g^-+uA_g-M\bigr)
\le2\bigl(L^{\mathrm{virtual}}-M^{\mathrm{virtual}}\bigr)
+2\sup_{g,u}|E_g(u)|,
\tag{21}
```

where $`M^{\mathrm{virtual}}\le M`$ is the minimum virtual loss. The infinity case satisfies the same bound directly.

#### A uniform signed-bridge estimate

For a group of size $`m`$ with arbitrary fixed signs, an independent tag copy and Jensen's inequality give the usual squared symmetrization bound

```math
\mathbb E\sup_u|E_g(u)|^2
\le4\,\mathbb E\sup_u
\left|\sum_{i\in g}\varepsilon_i a_i1[U_i\lt u]\right|^2,
```

where the $`\varepsilon_i`$ are independent fair signs. To see the factor four explicitly, first replace each mean $`u`$ by an independent indicator with a copied tag, insert independent signs into the symmetric paired differences, and use $`|x-y|^2\le2|x|^2+2|y|^2`$.

Conditional on the tags, sorting them makes the last displayed process the partial sums of $`m`$ independent fair signs. Doob's squared maximal inequality bounds its expected squared maximum by $`4m`$. Hence

```math
\mathbb E\sup_u|E_g(u)|^2\le16m_g,
\qquad
\mathbb E\sup_{g,u}|E_g(u)|\le4\sqrt n.
\tag{22}
```

The second bound follows by bounding the squared maximum over groups by the sum of their squared maxima and using $`\sum_gm_g=n`$. There is no union-bound logarithm and no assumption about the labels within an atom.

Combining (6), (21), and (22) proves, for every original dataset,

```math
\mathbb E L_z(A_n(z))
\le M+\left(\frac{256}\eta+8\right)\sqrt n.
\tag{23}
```

Dividing by $`n`$ gives (2), with $`C_L=256/\eta+8`$.


## Part II. Properization with a bounded information cost

### 1. An adaptive rank code in a paired supersample

Let $`T`$ be any labeled paired pool of size $`n\times2`$, independent of a vector $`S`$ of $`n`$ fair selector bits. The pool need not be iid for this lemma. Let $`Q`$ be any randomized output based on the selected sample and private coins. Suppose it specifies one of:

- a closed threshold at a finite real $`w`$;
- an open threshold at a finite real $`w`$;
- the constant-zero function, denoted by infinity.

Write

```math
I=I(Q;S\mid T).
```

Define a positive integer $`K=K(Q,T,S)`$ on every possible triple, including those used under an independent-selector reference law:

- For a closed finite threshold, set $`K=1`$.
- For an open finite threshold at $`w`$, list the distinct full-pool feature values strictly greater than $`w`$ in increasing order. Let $`K`$ be the first group represented in the selected sample; if none is represented, use the index one past the end of the list as a sentinel.
- For the constant-zero output, list all distinct full-pool feature values in decreasing order, and let $`K`$ be the first group represented in the selected sample. This group always exists because $`n\ge1`$.

Thus $`K`$ is deterministic given $`Q,T,S`$ and is at most $`2n+1`$.

Under the reference law, keep the actual marginal of $`(Q,T)`$ but independently resample the fair selector. For any fixed $`Q,T`$,

```math
\Pr_{\mathrm{ref}}(K>k\mid Q,T)\le2^{-k}
\quad(k\ge0).
\tag{P1}
```

For the nonconstant cases of $`K`$, the event on the left says that none of the first $`k`$ distinct feature groups contributes a selected observation. If those groups contain both endpoints of any pair, this is impossible. Otherwise their pool entries belong to distinct pairs, and there are at least $`k`$ such entries. Every corresponding pair must independently select its other endpoint, giving probability at most $`2^{-k}`$. When the list is shorter than $`k`$, the event is empty. The closed-output case has $`K=1`$ and obeys the same bound.

Set

```math
\lambda=\frac{\log2}{2},
\qquad Z=\sum_{k=1}^{\infty}e^{-\lambda k}=1+\sqrt2.
```

Equation (P1) stochastically bounds $`K`$ by a geometric random variable with success probability one half. Therefore

```math
\mathbb E_{\mathrm{ref}}e^{\lambda K}
\le\frac{e^\lambda}{2-e^\lambda}=1+\sqrt2=Z.
\tag{P2}
```

The relative entropy between the actual and reference joint laws is exactly $`I`$. Its variational inequality, applied to $`\lambda K`$, gives

```math
\lambda\mathbb E K\le I+\log Z.
\tag{P3}
```

No unproved independence of the actual adaptive query and selector is used: their dependence is charged through $`I`$ in (P3).

For every conditional law of $`K`$ given $`Q,T`$, compare it with the fixed probability mass function $`e^{-\lambda k}/Z`$ on positive integers. Nonnegativity of relative entropy gives

```math
H(K\mid Q,T)\le\lambda\mathbb E K+\log Z
\le I+2\log Z.
\tag{P4}
```

Since $`K`$ is determined by $`Q,T,S`$, the information chain rule proves

```math
I(Q,K;S\mid T)
=I+H(K\mid Q,T)
\le2I+2\log(1+\sqrt2).
\tag{P5}
```

All variables used in the entropy comparison are bounded for a fixed $`n`$, apart from the harmless infinite reference support. The argument also holds trivially if $`I=\infty`$.

### 2. A proper finite-parameter threshold with identical empirical predictions

Given the actual selected sample and the output $`Q`$, perform the following finite, measurable postprocessing:

- Retain a closed threshold at $`w`$.
- Replace an open threshold at $`w`$ by the closed threshold at the smallest selected feature strictly greater than $`w`$. If there is no such feature, use the finite threshold $`w+1`$.
- Replace the constant-zero output by the closed threshold at one plus the largest selected feature.

Every resulting parameter is a finite real number. The output has exactly the same predictions as $`Q`$ on all selected observations, including repeated features. Hence every samplewise expected empirical-loss guarantee for $`Q`$ is preserved without changing its constant.

Given the full pool $`T`$, this proper output is a deterministic function of $`Q,K`$: the rank code identifies the successor or maximum, and the other cases use the displayed arithmetic. Conditional data processing and (P5) therefore give

```math
\mathop{\mathrm{CMI}}_D(A_n^{\mathrm{proper}})
\le2\mathop{\mathrm{CMI}}_D(Q)
+2\log(1+\sqrt2).
\tag{P6}
```

The actual algorithm consults only its selected input sample, not the full pool. The full pool appears solely in the conditional-information analysis.


## Final constants and conclusion

Part I establishes the improper information bound

```math
C_I=\log2+\frac{1+e}{128\eta^2(1-2^{-1/2})},
\qquad \eta=1-2^{-1/4},
```

and total empirical excess at most $`(256/\eta+8)\sqrt n`$. Part II
gives a finite proper threshold with the same empirical predictions and
information at most $`2C_I+2\log(1+\sqrt2)`$.

The elementary inequalities $`\eta>1/8`$, $`e<3`$, and
$`1-2^{-1/2}>1/4`$ give $`C_I<9`$ and $`256/\eta+8<2056`$.
Also $`2\log(1+\sqrt2)<3`$, so the proper information constant is
less than 21 nats. The empirical minimum over finite real thresholds
equals the minimum after adjoining the all-zero endpoint on every finite
sample: any parameter above the sample maximum realizes that endpoint.
This proves the displayed theorem.

Changing the information unit to bits divides the information constant
by $`\log2>1/2`$. The common constant 4096 therefore remains valid for
both information units and for every positive sample size.

## Review and verification record

The [tree and atom review](TREE_REVIEW.md), the
[properization review](PROPERIZATION_REVIEW.md), and the independent
[coordinator review](ROOT_REVIEW.md) check the written all-size argument.
The [source archive](reviewed-sources.json) preserves the exact pre-edit
drafts and their SHA256 hashes cited by those reviews. This consolidated
proof changes headings and equation labels and combines their conclusions;
it does not replace a hypothesis or omit an unresolved mathematical step.

The [finite checker](verify.py) and its [receipt](verification.json)
independently audit folded indexing and inactive-node cancellation. They
are supplementary checks, not an inference from small sample sizes to
the theorem. The [result page](README.md) gives the checked Lean bounds and
replay commands.

### `DETERMINISTIC.md`

# A deterministic polynomial-time learner for real thresholds

For every $`n\ge1`$, there is an explicit deterministic learner that returns a finite closed real threshold. Its original CMI is at most 7000 nats for every iid labeled distribution. On every ordered sample its empirical error exceeds the best threshold error by at most $`2048\lceil\sqrt n\rceil/n`$. The common constant 16384 suffices in nats or bits. The algorithm takes polynomial time on rational inputs and polynomially many real-feature comparisons on the real line. It uses the ordered sample specified by the authors. [Original definition and prize, pp. 3–4](https://proceedings.mlr.press/v125/steinke20b/steinke20b.pdf)

## A symmetric law on empirically accurate thresholds

Use the [shifted tree](PROOF.md) with the [exact rational branch rule](EFFICIENCY.md). Keep the shift exactly uniform. For the distinct-feature analysis, give every observation an independent uniform tag $`u`$ and order by the lexicographic key $`(x,1-y,u)`$. The augmented observations are iid, and their keys are almost surely distinct. At equal features the positive labels come first. Tags distinguishing equal feature-label pairs do not change a single leaf loss or the feature at any position. Thus after projecting to the real coordinate (or infinity), the distribution can be computed without drawing tags.

For clarity, the distinct-feature information proof uses only the ordering, replacement of one labeled observation, and exchangeability of the observations. These hypotheses hold for the augmented keys even though they contain the label. Part I, Sections 2–6 of the shifted-tree proof, with the rational branch estimate, bounds the CMI of the auxiliary output by 9 nats. The original paired pool $`T`$ together with the independent tags for all its entries determines the augmented pool and conversely recovers its data and tags from the labeled keys. Forgetting the tags in the output and then in the conditioning preserves the upper bound, since the tags are independent of $`S`$ given $`T`$.

For a virtual cut at feature $`w`$, output whichever of the closed threshold at $`w`$ and the open threshold at $`w`$ has smaller training loss, breaking ties in favor of the closed one. Keep infinity as the constant-zero classifier. As the virtual cut passes the copies of $`w`$, loss first increases by one per positive and then decreases by one per negative. Each interior loss is at least the smaller endpoint loss. Both endpoint traces occur in the full virtual list. Consequently its global minimum equals the optimal real-threshold loss and the rounding can only decrease loss.

The flag specifying the chosen endpoint adds at most $`\log2`$ nats. The properization in Part II of the shifted-tree proof retains each closed endpoint, replaces an open endpoint by the next larger observed feature (or $`w+1`$ if last), and replaces infinity by one plus the observed maximum. It preserves the training predictions. Write $`P_z`$ for this symmetric law on proper parameters. Its CMI is at most $`2(9+\log2)+2\log(1+\sqrt2)<23`$. The auxiliary telescope, with the expected increase at depth $`j`$ at most $`128\sqrt n\,2^{-j/4}`$, bounds expected total excess by $`128\sqrt n/(1-2^{-1/4})<1024\sqrt n`$.

Condition $`P_z`$ on having total excess at most $`2048\lceil\sqrt n\rceil`$, giving $`P'_z`$. Markov's inequality gives this event probability at least one half for every $`z`$. Let $`Q_T=\mathbb E_S P_{T_S}`$. For any selected sample write $`P=P_z`$ and $`P'=P'_z`$. Since $`P'\le2P`$ and $`P\ll Q_T`$,
```math
 D(P'\Vert Q_T)\le \log2+2\int \log^+(dP/dQ_T)\,dP
 \le \log2+2D(P\Vert Q_T)+2/e.
```
Here $`u\log(1/u)\le1/e`$ bounds the negative part after changing measure to $`Q_T`$. Given a pool, its output mixture minimizes the average relative entropy over comparison laws, by the KL chain rule. Averaging gives $`I(V;S\mid T)<48`$ for $`V`$ drawn from $`P'_{T_S}`$.

## Assigning mass to input rows, including ties

Every $`V`$ is an observed feature or one plus the maximum. Replace the latter by the maximum and call the resulting observed feature $`W`$. Given $`V`$ and one bit specifying the latter case, $`W`$ is determined. Thus $`I(W;S\mid T)<49`$. Conditional on the sample and $`W`$, choose $`J`$ uniformly among selected rows at $`W`$. The resulting row law $`p_z`$ permutes with the input.

Fix $`T,W`$, let $`m\ge1`$ be the number of occurrences of $`W`$ in the entire pool, and let $`\hat m`$ be its selected count. As a comparison law on indices, give each row its pool multiplicity of $`W`$ divided by $`m`$. Each selected occurrence belongs to a row of positive multiplicity. Hence the relative entropy of the uniform selected-occurrence law against the comparison law is at most $`\log(m/\hat m)`$. Under the true law $`\hat m\ge1`$.

Keep the true law of $`T,W`$, but replace the selector by an independent uniform vector. The KL cost from the true joint law to this comparison law is $`I(W;S\mid T)`$. Under the comparison law, if $`d`$ rows contain two copies of $`W`$ and $`r`$ contain one, then $`m=2d+r`$ and $`\hat m`$ has law $`d+\operatorname{Bin}(r,1/2)`$. As $`t\le((1+t)/2)^2`$ for $`0\le t\le1`$,
```math
 \mathbb E[(1+\hat m)^{-1}\mid T,W]
 =\int_0^1t^d((1+t)/2)^r\,dt\le2/(m+1).
```
Consequently the comparison expectation of $`m/\max(1,\hat m)`$ is at most 4. The entropy inequality $`\mathbb E_P f\le D(P\Vert Q)+\log\mathbb E_Qe^f`$, applied to its logarithm, yields $`\mathbb E_{\rm true}\log(m/\hat m)\le I(W;S\mid T)+\log4`$. First comparing the conditional row laws and then using the information chain rule gives
```math
 I(J;S\mid T)\le I(W;S\mid T)+I(J;S\mid T,W)
 \le 2I(W;S\mid T)+\log4<100.
```

## The deterministic answer

Calculate $`p_z`$ and choose the row $`i\in\{1,\dots,n\}`$ maximizing $`p_z(i)/i`$, breaking ties by smaller $`i`$. Return its feature $`x_i`$. If $`x_i`$ is the sample maximum, choose the better of $`x_i`$ and $`x_i+1`$ by training loss, preferring $`x_i`$ on ties. Every positive-mass row has an associated accurate parameter, so this decoder achieves the specified samplewise loss on every ordering, including adversarial orderings.

For the CMI calculation introduce independent random priorities as in the [index-selection lemma](PRIORITY.md), and denote the chosen physical row by $`F`$. The lemma with $`B<100`$ gives $`H(F\mid T,R)<6000`$ nats. Given $`T,R,F`$, the final parameter has at most four possible values, the two feature values of the row and either of these plus one. Decoding costs at most $`\log4`$ nats. By row exchangeability the priority-averaged conditional entropy of the decoded answer equals the actual answer's conditional entropy given the pool. The learner is deterministic, so the latter is precisely its CMI. This gives the stated loose bound of 7000 nats.

## Exact computation

Sort by feature and then decreasing label. List the $`n+1`$ virtual losses and the proper parameter assigned to each cut by the endpoint rule above. Enumerate all $`M=2(n+1)`$ cyclic shifts of the folded tree. Each leaf in each shift has probability $`1/M`$ times the product of its rational child probabilities. Sum by output, discard outputs above the empirical cutoff, and apportion the surviving mass for each feature equally to its occurrences, allocating mass for the final sentinel to the maximum. The common normalization can be omitted when maximizing a score.

Each tree has $`M`$ leaves and depth $`O(\log(n+1))`$. Each branch numerator and denominator has $`O(\log(n+1))`$ bits, so each leaf mass has $`O(\log^2(n+1))`$ bits. Even multiplying together the denominators of all $`M^2`$ contributions gives polynomial bit length. Exact summation, division by row multiplicities and score comparisons therefore take polynomial bit time. The algorithm accesses real features by comparison and by adding one to the maximum. With rational features these operations are polynomial in the input encoding as well.

### `EFFICIENCY.md`

# A polynomial-time proper learner with a bounded number of fair coins

The proper agnostic threshold guarantee can be attained with $`O(n\log(n+1))`$ independent fair bits in the worst case. The learner uses $`O(n\log(n+1))`$ comparisons of real features, integer arithmetic on $`O(\log(n+1))`$-bit numbers, and at most one addition of one to a feature for its answer. With binary-encoded rational features this is polynomial bit time in the input length. This addresses the authors’ efficiency provision for the same threshold prize. The authors decide bonus eligibility. [Original offer, Section 3](https://proceedings.mlr.press/v125/steinke20b/steinke20b.pdf) · [Reference implementation for rational features](efficient.py)

### A rational branch rule

Keep the construction and notation of the [all-size proof](PROOF.md). At depth $`j`$ set $`b_j=128\sqrt n\,2^{-j/4}`$ and $`s_j=\lceil b_j\rceil`$. Compute this last positive integer by comparing fourth powers against $`128^4n^2/2^j`$. If the two child minima differ by $`\Delta\ge0`$, take the worse child with probability

```math
 \frac{s_j}{2(s_j+\Delta)}.
```

At a tie choose either with probability one half. First analyze an ideal learner using this rational rule exactly and keeping the continuous tags and uniform cyclic shift of the all-size proof.

The expected increase in empirical loss at a node is at most $`s_j/2`$. Every internal depth satisfies $`2^j<2(n+1)\le4n`$. Thus $`b_j>1`$ and $`s_j/2\le b_j`$. The original telescoping loss bound (6) and tag-rounding estimate (23) follow with the same constants.

For either specified child, the logarithm of its choice probability is 1-Lipschitz in the signed normalized gap $`(m_0-m_1)/s_j`$. On the worse side the log derivative has absolute value $`1/(1+x)`$ for $`x=\Delta/s_j\ge0`$. On the better side it has absolute value $`1/((1+2x)(1+x))`$. The formulas agree at zero. On aligned active nodes the two signed gaps therefore change the log probability by at most $`8/s_j\le8/b_j`$. On inactive nodes the probabilities coincide. These are precisely the branch-rule inputs in (7)–(12) of the all-size proof. The shift, missing-support calculation, tags and properization are unchanged in this ideal learner. It therefore has original iid-pool CMI below 21 nats and expected samplewise empirical excess at most $`2056/\sqrt n`$.

### Finite coins

Let $`b=8+6\lceil\log_2(n+1)\rceil`$ and $`K=2^b`$. Use fresh uniform integers from $`0`$ through $`K-1`$ for all draws. Assign one such tag per observation, returning the fixed threshold zero on a tie of both feature and tag. For tag rounding, use the closed threshold if its tag is below $`K/2`$. Given a draw $`J`$, take the shift $`\lfloor 2(n+1)J/K\rfloor`$; at a branch with prescribed left probability $`p`$, take the left child if $`J/K\lt p`$. This last comparison is exact by integer cross multiplication.

Couple each draw with an independent ideal uniform $`U`$ by $`J=\lfloor KU\rfloor`$. On any fixed sample the ideal and finite outputs can differ only if two tags share a bucket, the shift straddles a rounding boundary, or a visited branch straddles its probability boundary. The tag half decision agrees almost surely. At each branch on the shared path the next uniform is independent of the past. Hence, with $`M=2(n+1)`$,

```math
 \Pr(\text{disagreement})
 \le\delta_n=\frac{\binom n2+M+\lceil\log_2M\rceil}{K}
 \le \frac1{64(n+1)^4}.
```

This bound is uniform over all fixed labeled samples. In the paired-pool experiment let $`O,O'`$ denote the ideal and finite proper parameters, $`T`$ the full pool, $`S`$ the selector and $`E=1[O\ne O']`$. By the information chain rule,

```math
 I(O';S\mid T)
 \le I(O;S\mid T)+\log 2+\Pr(E=1)n\log 2 .
```

Indeed one may reveal $`O,E`$ in addition to $`O'`$. The event bit costs at most $`\log2`$. On agreement $`O'`$ is determined by $`O`$; on disagreement the selector has at most $`n`$ bits. The finite learner thus has CMI below 23 nats. Its expected normalized empirical loss differs from the ideal learner’s by at most $`\delta_n`$, giving excess at most $`2057/\sqrt n`$ on every fixed sample. The single constant 4096 still satisfies the two sponsor inequalities, in nats or bits.

### Implementation costs

Sorting the tagged sample determines every loss in a single subsequent pass. The two child minima can be computed by scanning their intervals. Following one path takes $`O(n)`$ scanned entries because each split at least halves the interval up to rounding. Forming and shifting the folded list, then finding the successor feature if needed, also takes $`O(n)`$ entries. All scales, branch probabilities, tags and ranks have $`O(\log(n+1))`$ bits. There are $`n+1+\lceil\log_2(2(n+1))\rceil`$ draws at most, each with exactly $`b`$ bits. No rejection loop or transcendental-function oracle is required.

### `PRIORITY.md`

# Selecting a row by deterministic priority

Let $`T`$ be a pool with two observations per row and $`S`$ its independent uniform selector. On the selected sample $`z=T_S`$, let $`p_z`$ be any probability vector on its $`n`$ rows, and let the random index $`J`$ have this conditional law. Write $`B=I(J;S\mid T)`$. Let $`R`$, independent of everything, assign the ranks $`1,\ldots,n`$ uniformly without replacement. Put $`U_i=R_i/n`$. Choose $`F`$ minimizing $`U_i/p_z(i)`$ over positive weights, breaking ties by smaller rank. Then, in nats,
```math
 H(F\mid T,R)\le \log 2+2\log5+4\log3+8e^2(B+1/e).
```
The priorities are used in this lemma for the analysis. The final learner uses the actual positions in its input.

## Two estimates for sampling ranks

Fix a probability vector $`p`$. If row $`j`$ must avoid an initial segment of $`f_j`$ ranks out of $`m`$ available, the probability that all rows avoid their segments is at most $`\exp(-\sum_j f_j/m)`$. Reveal the rows in decreasing order of segment size. Conditional on all preceding successes, the previously used ranks are outside the next segment. The conditional chance of success is therefore at most $`1-f_j/m`$. The same reasoning applies inside any fixed ordered subset of remaining ranks.

Let $`t_*=\min_{p_i>0}U_i/p_i`$. On $`t_*>t`$, row $`j`$ must avoid its first $`\lfloor ntp_j\rfloor`$ ranks. If $`tp_j>1`$ for any row the event is impossible. Otherwise the sum of these lengths is at least $`nt-n`$. Hence $`\Pr(t_*>t)\le\min(1,e^{1-t})`$ for $`t\ge0`$, and $`\mathbb E t_*\le2`$.

We also need a coordinatewise bound
```math
 \Pr(F=i)\le 2e^2p_i.
```
It holds immediately if $`p_i=0`$ or $`p_i>1/2`$. Otherwise condition on $`R_i=a`$ and set $`t=a/(np_i)`$. If $`tp_j>1`$ for some $`j\ne i`$, row $`i`$ cannot win. Each other row must avoid ranks strictly below $`ntp_j`$. In the remaining ordered rank set this excludes at least $`ntp_j-2`$ positions, allowing both an integer tie and the removed rank $`a`$. The sum of forbidden lengths divided by $`n-1`$ is at least $`t(1-p_i)-2`$. The conditional chance of winning is at most $`e^{2-t/2}`$. Summing over $`a`$ and bounding the decreasing exponential sum by its integral from zero to infinity gives $`2e^2p_i`$. The argument involving $`n-1`$ occurs only for $`n\ge2`$.

## Coding the selected index

Fix $`T`$, and put $`q_i=\mathbb E[p_{T_S}(i)\mid T]`$. A zero coordinate of $`q`$ can be dropped for every selector. Order the remaining rows by $`U_i/q_i`$, breaking ties by smaller rank. Let $`K`$ be the one-based position of $`F`$ in this list. Given $`T,R`$ this position identifies $`F`$. Comparing the law of $`K`$ to the discrete law proportional to $`k^{-2}`$, whose normalizer is at most 2, gives
```math
 H(F\mid T,R)\le\log2+2\mathbb E\log K.
```

Let $`N(t)=\#\{i:q_i>0,\ U_i\le tq_i\}`$. Since a single rank is uniform, $`\mathbb E_R N(t)\le t`$. The random variable
```math
 L=1+\sum_{j=0}^{\infty}4^{-j}N(2^{j+1})
```
satisfies $`\mathbb E_R L\le5`$. Also $`N(t)\le L\max(1,t)^2`$ for every $`t`$: for $`t\ge1`$ use the term with $`2^j\le t<2^{j+1}`$, and for $`t<1`$ use the first term. At our choice $`F`$, $`K\le N(t_*p_F/q_F)`$. Taking log, bounding $`\log^+t_*`$ by $`\log(1+t_*)`$, and using the coordinatewise bound gives, for fixed $`p=p_{T_S}`$ and $`q`$,
```math
 \mathbb E_R\log K
 \le \log5+2\log3+4e^2\sum_i p_i\log^+(p_i/q_i).
```
The sum is at most $`D(p\Vert q)+1/e`$, since $`u\log(1/u)\le1/e`$ on $`[0,1]`$ and the $`q_i`$ sum to one. The expectation of $`D(p_{T_S}\Vert q)`$ over $`T,S`$ is $`B`$. Substitution proves the bound.

## Using the actual input order

Suppose the pool rows are exchangeable and the vector computed from a sample permutes with its rows. Assigning the auxiliary priority $`R_i`$ to row $`i`$ is exactly running the fixed-priority rule on the sample after moving row $`i`$ to position $`R_i`$, then translating the selected index back. For any fixed permutation, the reordered pool has the same distribution, and its correspondingly reordered selector is still independent uniform. Therefore the conditional entropy of any row-equivariant decoded output given $`T,R`$, averaged over $`T,R`$, equals the conditional entropy of the actual fixed-order decoded output given its pool. This equality uses exchangeability only in the information calculation. A pointwise loss bound on the support applies on every ordered input.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/SteinkeZakynthinou.lean` (8.0 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.Averaging
public import Conjectures.SteinkeZakynthinou.DecodedChannel
public import Conjectures.SteinkeZakynthinou.ConditionalKernel
public import Conjectures.SteinkeZakynthinou.SourceClass

/-!
The proper agnostic real-threshold case of Steinke and Zakynthinou,
COLT 2020, Conjecture 6 and §3.
-/

@[expose] public section

open MeasureTheory SteinkeZakynthinou.Learner
open scoped BigOperators

namespace SteinkeZakynthinou

private theorem integrable_selectorMean {n : ℕ} {X : Type*} [MeasurableSpace X]
    {μ : Measure X} (f : Selector n → X → ℝ) (hf : ∀ s, Integrable (f s) μ) :
    Integrable (fun x => selectorMean (fun s => f s x)) μ := by
  unfold selectorMean
  exact (integrable_finsetSum _ (fun s _ => hf s)).div_const _

private theorem integral_selectorMean {n : ℕ} {X : Type*} [MeasurableSpace X]
    {μ : Measure X} (f : Selector n → X → ℝ) (hf : ∀ s, Integrable (f s) μ) :
    (∫ x, selectorMean (fun s => f s x) ∂μ) = selectorMean (fun s => ∫ x, f s x ∂μ) := by
  unfold selectorMean
  rw [integral_div, integral_finsetSum _ (fun s _ => hf s)]

private theorem integrable_chargeAfterSelect {n : ℕ} (hn : 0 < n) (D : Measure Observation)
    [IsProbabilityMeasure D] (i : Fin n) (s : Selector n) :
    Integrable (fun T => ownCharge (select T s) i) (poolMeasure n D) :=
  (measurePreserving_select D s).integrable_comp_of_integrable (integrable_ownCharge hn D i)

theorem integrable_poolCharge {n : ℕ} (hn : 0 < n) (D : Measure Observation)
    [IsProbabilityMeasure D] : Integrable poolCharge (poolMeasure n D) := by
  unfold poolCharge
  apply integrable_finsetSum
  intro i _
  exact integrable_selectorMean _ (fun s =>
    (integrable_chargeAfterSelect hn D i (Function.update s i false)).add
      (integrable_chargeAfterSelect hn D i (Function.update s i true)))

theorem integral_poolCharge_le {n : ℕ} (hn : 0 < n) (D : Measure Observation)
    [IsProbabilityMeasure D] :
    (∫ T, poolCharge T ∂poolMeasure n D) ≤ 146 := by
  let Q := fun (i : Fin n) (b : Bool) (s : Selector n) (T : Pool n) =>
    ownCharge (select T (Function.update s i b)) i
  have hQ (i : Fin n) (b : Bool) (s : Selector n) :
      Integrable (Q i b s) (poolMeasure n D) :=
    integrable_chargeAfterSelect hn D i (Function.update s i b)
  have hi (i : Fin n) :
      (∫ T, selectorMean (fun s => Q i false s T + Q i true s T) ∂poolMeasure n D) =
      2 * ∫ z, ownCharge z i ∂sampleMeasure n D := by
    rw [integral_selectorMean (fun s T => Q i false s T + Q i true s T)
      (fun s => (hQ i false s).add (hQ i true s))]
    have he (s : Selector n) : (∫ T, Q i false s T + Q i true s T ∂poolMeasure n D) =
        2 * ∫ z, ownCharge z i ∂sampleMeasure n D := by
      rw [integral_add (f := fun T => Q i false s T) (g := fun T => Q i true s T)
        (hQ i false s) (hQ i true s)]
      dsimp [Q]
      rw [integral_select D _ (measurable_ownCharge i), integral_select D _ (measurable_ownCharge i), two_mul]
    simp only [he, selectorMean_const]
  change (∫ T, ∑ i, selectorMean (fun s => Q i false s T + Q i true s T) ∂poolMeasure n D) ≤ _
  rw [integral_finsetSum (f := fun i T => selectorMean (fun s => Q i false s T + Q i true s T))
    Finset.univ (fun i _ => integrable_selectorMean (fun s T => Q i false s T + Q i true s T)
      (fun s => (hQ i false s).add (hQ i true s)))]
  change (∑ i, ∫ T, selectorMean (fun s => Q i false s T + Q i true s T) ∂poolMeasure n D) ≤ _
  rw [Finset.sum_congr rfl (fun i _ => hi i), ← Finset.mul_sum,
    ← integral_finsetSum _ (fun i _ => integrable_ownCharge hn D i)]
  have hh := integral_mono
    (integrable_finsetSum Finset.univ (fun i _ => integrable_ownCharge hn D i))
    (integrable_const (73 : ℝ)) (sum_ownCharge_le hn)
  rw [integral_const] at hh
  simp only [Measure.real, measure_univ, ENNReal.toReal_one, one_smul] at hh
  linarith

theorem shiftedTreeLearner_cmi_le {n : ℕ} (hn : 0 < n) (D : Measure Observation)
    [IsProbabilityMeasure D] : (shiftedTreeLearner hn).cmi D ≤ 300 := by
  let a := shiftedTreeLearner hn
  have h (T : Pool n) : a.poolInformation T ≤ 2 * poolCharge T + (Real.log 4 + Real.log 3) := by
    have h₀ := learner_poolInformation_le_aux hn T
    have h₁ := auxInfo_le_poolCharge hn T
    change a.poolInformation T ≤ _ at h₀
    linarith
  have hh := integral_mono (a.integrable_poolInformation D)
    (((integrable_poolCharge hn D).const_mul 2).add (integrable_const (Real.log 4 + Real.log 3))) h
  change a.cmi D ≤ _
  apply hh.trans
  change (∫ T, 2 * poolCharge T + (Real.log 4 + Real.log 3) ∂poolMeasure n D) ≤ _
  rw [integral_add (f := fun T => 2 * poolCharge T) (g := fun _ => Real.log 4 + Real.log 3)
    ((integrable_poolCharge hn D).const_mul 2) (integrable_const _), integral_const_mul, integral_const]
  simp only [Measure.real, measure_univ, ENNReal.toReal_one, one_smul]
  linarith [integral_poolCharge_le hn D, Real.log_le_self (by norm_num : (0 : ℝ) ≤ 4),
    Real.log_le_self (by norm_num : (0 : ℝ) ≤ 3)]

theorem shiftedTreeLearner_cmi_bits_le {n : ℕ} (hn : 0 < n) (D : Measure Observation)
    [IsProbabilityMeasure D] : (shiftedTreeLearner hn).cmi D / Real.log 2 ≤ 600 := by
  have h : 0 < Real.log 2 := by linarith [log_two_ge_half]
  apply (div_le_iff₀ h).mpr
  linarith [shiftedTreeLearner_cmi_le hn D, log_two_ge_half]

theorem shiftedTreeLearner_expectedLoss_le_inf {n : ℕ} (hn : 0 < n) (z : Sample n) :
    (shiftedTreeLearner hn).expectedLoss z ≤
      sInf (Set.range (empiricalLoss z)) + 512 / Real.sqrt n := by
  apply sub_le_iff_le_add.mp
  apply le_csInf (Set.range_nonempty _)
  rintro _ ⟨t, rfl⟩
  linarith [shiftedTreeLearner_expectedLoss_le hn z t]

/-- A measurable proper learner satisfies the source samplewise accuracy
and original iid-pool CMI bounds with one universal constant. -/
theorem properThresholdTheorem : ProperThresholdProblem := by
  refine ⟨1024, by norm_num, fun n hn => ⟨shiftedTreeLearner hn, ?_, ?_⟩⟩
  · intro D hD
    let _ : IsProbabilityMeasure D := hD
    exact ⟨(shiftedTreeLearner hn).integrable_poolInformation D,
      (shiftedTreeLearner_cmi_le hn D).trans (by norm_num)⟩
  · intro z t
    apply (shiftedTreeLearner_expectedLoss_le hn z t).trans
    exact add_le_add_right (div_le_div_of_nonneg_right (by norm_num) (Real.sqrt_nonneg _)) _

/-- The source bounds with the infimum over finite real thresholds and
information measured in bits. -/
theorem properThresholdTheorem_bits :
    ∃ C : ℝ, 0 ≤ C ∧ ∀ n : ℕ, 0 < n → ∃ a : Learner n,
      (∀ D : Measure Observation, IsProbabilityMeasure D →
        Integrable a.poolInformation (poolMeasure n D) ∧ a.cmi D / Real.log 2 ≤ C) ∧
      ∀ z : Sample n, a.expectedLoss z ≤ sInf (Set.range (empiricalLoss z)) + C / Real.sqrt n := by
  refine ⟨1024, by norm_num, fun n hn => ⟨shiftedTreeLearner hn, ?_, ?_⟩⟩
  · intro D hD
    let _ : IsProbabilityMeasure D := hD
    exact ⟨(shiftedTreeLearner hn).integrable_poolInformation D,
      (shiftedTreeLearner_cmi_bits_le hn D).trans (by norm_num)⟩
  · intro z
    apply (shiftedTreeLearner_expectedLoss_le_inf hn z).trans
    exact add_le_add_right (div_le_div_of_nonneg_right (by norm_num) (Real.sqrt_nonneg _)) _

/-- The original agnostic threshold bounds, with Mathlib KL of the selector and the
returned real cutoff, and with the constant-zero threshold in the comparator class. -/
theorem properThresholdTheorem_source {n : ℕ} (hn : 0 < n) :
    let a := shiftedTreeLearner hn
    (∀ (D : Measure Observation) [IsProbabilityMeasure D],
      (∫⁻ T, a.poolKL T ∂poolMeasure n D) ≤ 300) ∧
    ∀ z : Sample n, (∫ t, empiricalLoss z t ∂a.outputKernel z) ≤
      (⨅ t : Option ℝ, sourceEmpiricalLoss z t) + 512 / Real.sqrt n := by
  intro a
  constructor
  · intro D _
    rw [a.lintegral_poolKL_eq_cmi]
    exact (ENNReal.ofReal_le_ofReal (shiftedTreeLearner_cmi_le hn D)).trans_eq (by norm_num)
  · intro z
    rw [a.integral_empiricalLoss_outputKernel]
    exact a.expectedLoss_le_sourceInfimum z _ (shiftedTreeLearner_expectedLoss_le hn z)

end SteinkeZakynthinou
```

### `lean/Conjectures/SteinkeZakynthinou/SourceClass.lean` (6.4 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.Statement
public import Mathlib.MeasureTheory.Constructions.Polish.Basic

/-! The threshold class of Steinke and Zakynthinou's framework paper, §4.4.
The extra always-zero classifier is a comparator. Finite real outputs already recover
all finite-sample losses of this class. -/

@[expose] public section

open MeasureTheory
open scoped BigOperators

namespace SteinkeZakynthinou

/-- The finite cutoff `t` predicts `true` at and above `t`. -/
noncomputable def realThresholdPrediction (t x : ℝ) : Bool := decide (t ≤ x)

/-- The literal source class `ℝ ∪ {∞}`. The value `none` represents `∞`. -/
noncomputable def sourceThresholdPrediction (t : Option ℝ) (x : ℝ) : Bool :=
  t.elim false (fun a => realThresholdPrediction a x)

@[simp] theorem sourceThresholdPrediction_none (x : ℝ) :
    sourceThresholdPrediction none x = false := rfl

@[simp] theorem sourceThresholdPrediction_some (t x : ℝ) :
    sourceThresholdPrediction (some t) x = realThresholdPrediction t x := rfl

/-- Empirical loss against any comparator in the source class. -/
noncomputable def sourceEmpiricalLoss {n : ℕ} (z : Sample n) (t : Option ℝ) : ℝ :=
  (∑ i, if sourceThresholdPrediction t (z i).1 = (z i).2 then (0 : ℝ) else 1) / n

@[simp] theorem sourceEmpiricalLoss_some {n : ℕ} (z : Sample n) (t : ℝ) :
    sourceEmpiricalLoss z (some t) = empiricalLoss z t := rfl

/-- A finite cutoff strictly above all observed features behaves like `∞` on the sample. -/
theorem exists_finite_threshold_same_sample_predictions {n : ℕ} (z : Sample n) (t : Option ℝ) :
    ∃ u : ℝ, ∀ i, sourceThresholdPrediction t (z i).1 = realThresholdPrediction u (z i).1 := by
  cases t with
  | some t => exact ⟨t, fun _ => rfl⟩
  | none =>
    obtain ⟨M, hM⟩ := (Set.finite_range (fun i => (z i).1)).bddAbove
    refine ⟨M + 1, fun i => ?_⟩
    have hle : (z i).1 ≤ M := hM ⟨i, rfl⟩
    have hlt : (z i).1 < M + 1 := hle.trans_lt (lt_add_of_pos_right M zero_lt_one)
    simp [realThresholdPrediction, hlt.not_ge]

/-- Every source comparator has exactly the loss of some finite real cutoff on the sample. -/
theorem exists_finite_threshold_same_source_loss {n : ℕ} (z : Sample n) (t : Option ℝ) :
    ∃ u : ℝ, sourceEmpiricalLoss z t = empiricalLoss z u := by
  obtain ⟨u, hu⟩ := exists_finite_threshold_same_sample_predictions z t
  refine ⟨u, ?_⟩
  rw [← sourceEmpiricalLoss_some]
  unfold sourceEmpiricalLoss
  congr 1
  exact Finset.sum_congr rfl fun i _ => by rw [hu i, sourceThresholdPrediction_some]

theorem sourceEmpiricalLoss_range_eq {n : ℕ} (z : Sample n) :
    Set.range (sourceEmpiricalLoss z) = Set.range (empiricalLoss z) := by
  ext a
  constructor
  · rintro ⟨t, rfl⟩
    obtain ⟨u, hu⟩ := exists_finite_threshold_same_source_loss z t
    exact ⟨u, hu.symm⟩
  · rintro ⟨u, rfl⟩
    exact ⟨some u, sourceEmpiricalLoss_some z u⟩

/-- Including the always-zero function does not change the empirical infimum. -/
theorem sourceEmpiricalLoss_iInf_eq {n : ℕ} (z : Sample n) :
    (⨅ t : Option ℝ, sourceEmpiricalLoss z t) = ⨅ u : ℝ, empiricalLoss z u :=
  congrArg sInf (sourceEmpiricalLoss_range_eq z)

/-- Finite-threshold comparisons imply the exact bound against the source-class infimum. -/
theorem Learner.expectedLoss_le_sourceInfimum {n : ℕ} (a : Learner n) (z : Sample n) (δ : ℝ)
    (h : ∀ u : ℝ, a.expectedLoss z ≤ empiricalLoss z u + δ) :
    a.expectedLoss z ≤ (⨅ t : Option ℝ, sourceEmpiricalLoss z t) + δ := by
  rw [sourceEmpiricalLoss_iInf_eq]
  apply sub_le_iff_le_add.mp
  apply le_ciInf
  exact fun u => sub_le_iff_le_add.mpr (h u)

/-- Finite-threshold predictions restricted to the rational inputs. -/
noncomputable def thresholdRationalEvaluations (t : ℝ) (r : ℚ) : Bool :=
  realThresholdPrediction t r

/-- Rational density makes the real cutoff identifiable from its rational predictions. -/
theorem thresholdRationalEvaluations_injective : Function.Injective thresholdRationalEvaluations := by
  have hne {a b : ℝ} (hab : a < b) : thresholdRationalEvaluations a ≠ thresholdRationalEvaluations b := by
    obtain ⟨r, har, hrb⟩ := exists_rat_btwn hab
    intro h
    have hr := congrFun h r
    simp [thresholdRationalEvaluations, realThresholdPrediction, har.le, hrb.not_ge] at hr
  intro a b h
  exact le_antisymm (le_of_not_gt fun hba => hne hba h.symm) (le_of_not_gt fun hab => hne hab h)

/-- Two finite real parameters represent the same function only when they are equal. -/
theorem realThresholdPrediction_injective : Function.Injective realThresholdPrediction := by
  intro a b h
  exact thresholdRationalEvaluations_injective (funext fun r => congrFun h (r : ℝ))

/-- The finite cutoffs and the always-zero classifier are all distinct as functions. -/
theorem sourceThresholdPrediction_injective : Function.Injective sourceThresholdPrediction := by
  intro a b h
  cases a with
  | none =>
    cases b with
    | none => rfl
    | some b => simpa [realThresholdPrediction] using congrFun h b
  | some a =>
    cases b with
    | none => simpa [realThresholdPrediction] using congrFun h a
    | some b => exact congrArg some (realThresholdPrediction_injective h)

/-- Each rational evaluation is Borel in the cutoff, so their countable tuple is Borel. -/
theorem measurable_thresholdRationalEvaluations : Measurable thresholdRationalEvaluations := by
  apply Measurable.of_eval
  intro r
  apply measurable_to_bool
  change MeasurableSet {t : ℝ | decide (t ≤ (r : ℝ)) = true}
  simp only [decide_eq_true_eq]
  change MeasurableSet (Set.Iic (r : ℝ))
  exact measurableSet_Iic

/-- On the finite real parameters used by the learner, rational predictions give a Borel
embedding and admit a measurable inverse on the realized code space. -/
theorem thresholdRationalEvaluations_measurableEmbedding :
    MeasurableEmbedding thresholdRationalEvaluations :=
  measurable_thresholdRationalEvaluations.measurableEmbedding thresholdRationalEvaluations_injective

theorem measurable_thresholdRationalRecovery :
    Measurable (Set.rangeSplitting thresholdRationalEvaluations) :=
  thresholdRationalEvaluations_measurableEmbedding.measurable_rangeSplitting

@[simp] theorem thresholdRationalRecovery_apply (t : ℝ) :
    Set.rangeSplitting thresholdRationalEvaluations (Set.rangeFactorization thresholdRationalEvaluations t) = t :=
  thresholdRationalEvaluations_injective (Set.apply_rangeSplitting _ _)

end SteinkeZakynthinou
```

### `lean/Conjectures/SteinkeZakynthinou/OutputKernel.lean` (5.0 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.Pool
public import Mathlib.Probability.Kernel.Basic
public import Mathlib.Probability.ProbabilityMassFunction.Integrals

@[expose] public section

open MeasureTheory ProbabilityTheory
open scoped BigOperators ENNReal

namespace SteinkeZakynthinou

/-- The empirical loss is jointly Borel in the sample and the threshold. -/
theorem measurable_empiricalLoss {n : ℕ} :
    Measurable (fun p : Sample n × ℝ => empiricalLoss p.1 p.2) := by
  unfold empiricalLoss totalLoss
  apply Measurable.div_const
  apply Finset.measurable_sum
  intro i _
  have hi : Measurable (fun p : Sample n × ℝ => p.1 i) :=
    (measurable_pi_apply i).comp measurable_fst
  have hle : MeasurableSet {p : Sample n × ℝ | p.2 ≤ (p.1 i).1} :=
    measurableSet_le measurable_snd (measurable_fst.comp hi)
  have hpred : Measurable (fun p : Sample n × ℝ => decide (p.2 ≤ (p.1 i).1)) := by
    have h : Measurable (fun p : Sample n × ℝ => if p.2 ≤ (p.1 i).1 then true else false) :=
      Measurable.ite hle measurable_const measurable_const
    convert h using 1
    funext p
    by_cases hp : p.2 ≤ (p.1 i).1 <;> simp [hp]
  exact Measurable.ite (measurableSet_eq_fun hpred (measurable_snd.comp hi))
    measurable_const measurable_const

namespace Learner

variable {n : ℕ} (a : Learner n)

/-- The finite probability law of the learner's outcome index. -/
noncomputable def outcomePMF (z : Sample n) : PMF (Fin a.outcomes) :=
  PMF.ofFintype (fun i => ENNReal.ofReal (a.weight z i)) (by
    rw [← ENNReal.ofReal_sum_of_nonneg (fun i _ => a.weight_nonneg z i), a.weight_sum z,
      ENNReal.ofReal_one])

/-- The law of the returned real threshold, combining indices that return the same value. -/
noncomputable def outputPMF (z : Sample n) : PMF ℝ :=
  (a.outcomePMF z).map (a.threshold z)

theorem outputPMF_apply (z : Sample n) (t : ℝ) :
    a.outputPMF z t = ENNReal.ofReal (a.mass z t) := by
  classical
  have h (i : Fin a.outcomes) : 0 ≤ if a.threshold z i = t then a.weight z i else 0 := by
    split_ifs
    · exact a.weight_nonneg z i
    · exact le_rfl
  rw [outputPMF, PMF.map_apply, tsum_fintype, mass, ENNReal.ofReal_sum_of_nonneg (fun i _ => h i)]
  apply Finset.sum_congr rfl
  intro i _
  by_cases ht : a.threshold z i = t
  · rw [ite_eq_left ht.symm, ite_eq_left ht]
    rfl
  · rw [ite_eq_right (Ne.symm ht), ite_eq_right ht, ENNReal.ofReal_zero]

theorem outputPMF_support_finite (z : Sample n) : (a.outputPMF z).support.Finite := by
  rw [outputPMF, PMF.support_map]
  exact (Set.toFinite _).image _

open scoped Classical in
theorem outputPMF_toMeasure_apply (z : Sample n) (B : Set ℝ) (hB : MeasurableSet B) :
    (a.outputPMF z).toMeasure B = ∑ i,
      if a.threshold z i ∈ B then ENNReal.ofReal (a.weight z i) else 0 := by
  classical
  rw [outputPMF, PMF.toMeasure_map_apply _ _ _ (measurable_of_countable _) hB, outcomePMF,
    PMF.toMeasure_ofFintype_apply _ _ ((measurable_of_countable (a.threshold z)) hB), tsum_fintype]
  rfl

theorem measurable_outputPMF_toMeasure :
    Measurable (fun z => (a.outputPMF z).toMeasure) := by
  classical
  apply Measure.measurable_of_measurable_coe
  intro B hB
  simp_rw [a.outputPMF_toMeasure_apply _ B hB]
  exact Finset.measurable_sum _ fun i _ => Measurable.ite (a.measurable_threshold i hB)
    (ENNReal.measurable_ofReal.comp (a.measurable_weight i)) measurable_const

/-- The finite randomized learner as a Borel Markov kernel. -/
noncomputable def outputKernel : Kernel (Sample n) ℝ where
  toFun z := (a.outputPMF z).toMeasure
  measurable' := a.measurable_outputPMF_toMeasure

instance : IsMarkovKernel a.outputKernel where
  isProbabilityMeasure z := inferInstanceAs (IsProbabilityMeasure (a.outputPMF z).toMeasure)

theorem outputKernel_apply (z : Sample n) :
    a.outputKernel z = (a.outputPMF z).toMeasure := rfl

theorem outputKernel_apply_singleton (z : Sample n) (t : ℝ) :
    a.outputKernel z {t} = ENNReal.ofReal (a.mass z t) := by
  rw [outputKernel_apply, PMF.toMeasure_apply_singleton _ _ (measurableSet_singleton _),
    outputPMF_apply]

theorem integrable_empiricalLoss_outputKernel (z : Sample n) :
    Integrable (empiricalLoss z) (a.outputKernel z) := by
  have ht : Measurable (a.threshold z) := measurable_of_countable _
  have hl : Measurable (empiricalLoss z) := measurable_empiricalLoss.comp measurable_prodMk_left
  rw [outputKernel_apply, outputPMF, ← PMF.toMeasure_map _ _ ht]
  exact (integrable_map_measure hl.aestronglyMeasurable ht.aemeasurable).2 .of_finite

theorem integral_empiricalLoss_outputKernel (z : Sample n) :
    (∫ t, empiricalLoss z t ∂a.outputKernel z) = a.expectedLoss z := by
  have ht : Measurable (a.threshold z) := measurable_of_countable _
  have hl : Measurable (empiricalLoss z) := measurable_empiricalLoss.comp measurable_prodMk_left
  rw [outputKernel_apply, outputPMF, ← PMF.toMeasure_map _ _ ht, integral_map ht.aemeasurable
    hl.aestronglyMeasurable, PMF.integral_eq_sum, expectedLoss]
  simp only [outcomePMF, PMF.ofFintype_apply, ENNReal.toReal_ofReal (a.weight_nonneg z _),
    smul_eq_mul]

end Learner
end SteinkeZakynthinou
```

### `lean/Conjectures/SteinkeZakynthinou/ConditionalKernel.lean` (4.5 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.JointKL
public import Mathlib.Probability.Kernel.Composition.MeasureCompProd

/-! The actual fair selector and real output form a conditional Markov law given the pool. -/

@[expose] public section

namespace SteinkeZakynthinou.Learner

open MeasureTheory ProbabilityTheory AgnosticVC
open scoped ENNReal

variable {n : ℕ} (a : Learner n)

/-- Given the pool and selector, run the learner on the selected training sample. -/
noncomputable def selectedOutputKernel : Kernel (SteinkeZakynthinou.Pool n × Selector n) ℝ :=
  a.outputKernel.comap (fun p => select p.1 p.2)
    (measurable_from_prod_countable_left measurable_select)

instance : IsMarkovKernel a.selectedOutputKernel := by
  unfold selectedOutputKernel
  infer_instance

theorem selectedOutputKernel_apply (T : SteinkeZakynthinou.Pool n) (s : Selector n) :
    a.selectedOutputKernel (T, s) = a.outputKernel (select T s) := rfl

/-- Given the pool, first draw a fair selector and then draw the real learner output. -/
noncomputable def poolJointKernel : Kernel (SteinkeZakynthinou.Pool n) (Selector n × ℝ) :=
  Kernel.const _ (fairSelectorLaw n).toMeasure ⊗ₖ a.selectedOutputKernel

instance : IsMarkovKernel a.poolJointKernel := by
  unfold poolJointKernel
  infer_instance

/-- The conditional kernel agrees with the finite law used in the KL computation. -/
theorem poolJointKernel_apply (T : SteinkeZakynthinou.Pool n) :
    a.poolJointKernel T = (a.poolJoint T).toMeasure := by
  ext B hB
  rw [poolJointKernel, Kernel.compProd_apply hB, Kernel.const_apply, lintegral_fintype]
  simp_rw [selectedOutputKernel_apply, outputKernel_apply,
    PMF.toMeasure_apply_singleton _ _ (measurableSet_singleton _)]
  rw [poolJoint, originalPoolJoint, PMF.toMeasure_bind_apply _ _ _ hB, tsum_fintype]
  simp_rw [PMF.toMeasure_map_apply _ _ _ measurable_prodMk_left hB]
  exact Finset.sum_congr rfl fun _ _ => mul_comm _ _

theorem measurable_poolJoint_toMeasure :
    Measurable (fun T => (a.poolJoint T).toMeasure) := by
  simpa only [← a.poolJointKernel_apply] using a.poolJointKernel.measurable

/-- Each selector rectangle has probability `2⁻ⁿ` times the selected sample's output law. -/
theorem poolJointKernel_apply_selector_rectangle (T : SteinkeZakynthinou.Pool n)
    (s : Selector n) (B : Set ℝ) (hB : MeasurableSet B) :
    a.poolJointKernel T ({s} ×ˢ B) = ((2 : ℝ≥0∞) ^ n)⁻¹ * a.outputKernel (select T s) B := by
  rw [poolJointKernel, Kernel.compProd_apply_prod (measurableSet_singleton s) hB,
    Kernel.const_apply, lintegral_singleton, selectedOutputKernel_apply,
    PMF.toMeasure_apply_singleton _ _ (measurableSet_singleton _), fairSelectorLaw_apply_pow,
    mul_comm]

/-- The complete experiment draws an iid pool and then the selector and threshold. -/
noncomputable def poolSelectorOutputLaw (D : Measure Observation) :
    Measure (SteinkeZakynthinou.Pool n × (Selector n × ℝ)) :=
  poolMeasure n D ⊗ₘ a.poolJointKernel

instance (D : Measure Observation) [IsProbabilityMeasure D] :
    IsProbabilityMeasure (a.poolSelectorOutputLaw D) := by
  unfold poolSelectorOutputLaw
  infer_instance

theorem poolSelectorOutputLaw_fst (D : Measure Observation) [IsProbabilityMeasure D] :
    (a.poolSelectorOutputLaw D).fst = poolMeasure n D :=
  Measure.fst_compProd _ _

/-- Drawing the selector independently of the pool and then drawing the output
gives the same joint law after reassociating the paired coordinates. -/
theorem poolSelectorOutputLaw_assoc (D : Measure Observation) [IsProbabilityMeasure D] :
    (a.poolSelectorOutputLaw D).map MeasurableEquiv.prodAssoc.symm =
      ((poolMeasure n D).prod (fairSelectorLaw n).toMeasure) ⊗ₘ a.selectedOutputKernel := by
  rw [poolSelectorOutputLaw, poolJointKernel, Measure.compProd_assoc, Measure.compProd_const]

/-- The selector and pool marginal is the product of the two independent draws. -/
theorem poolSelectorOutputLaw_map_pool_selector (D : Measure Observation) [IsProbabilityMeasure D] :
    (a.poolSelectorOutputLaw D).map (fun p => (p.1, p.2.1)) =
      (poolMeasure n D).prod (fairSelectorLaw n).toMeasure := by
  have hmap : Measurable (MeasurableEquiv.prodAssoc.symm :
      SteinkeZakynthinou.Pool n × (Selector n × ℝ) → (SteinkeZakynthinou.Pool n × Selector n) × ℝ) :=
    MeasurableEquiv.measurable _
  calc
    _ = ((a.poolSelectorOutputLaw D).map MeasurableEquiv.prodAssoc.symm).fst := by
      rw [Measure.fst, Measure.map_map measurable_fst hmap]
      rfl
    _ = _ := by rw [poolSelectorOutputLaw_assoc, Measure.fst_compProd]

end SteinkeZakynthinou.Learner
```

### `lean/Conjectures/SteinkeZakynthinou/JointKL.lean` (5.2 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.OutputKernel
public import Conjectures.AgnosticVC.OriginalKL

/-! The finite threshold likelihood formula is the KL divergence for the selector
and returned real parameter, with the product of their actual marginals. -/

@[expose] public section

namespace SteinkeZakynthinou.Learner

open MeasureTheory AgnosticVC
open scoped BigOperators ENNReal

variable {n : ℕ} (a : Learner n)

/-- At a given pool, draw the fair selector and run the learner on its chosen sample. -/
noncomputable def poolJoint (T : SteinkeZakynthinou.Pool n) : PMF (Selector n × ℝ) :=
  originalPoolJoint a.outputPMF (fun p => T p.1 p.2)

/-- KL conditional on this pool, measured against the product of the two actual marginals. -/
noncomputable def poolKL (T : SteinkeZakynthinou.Pool n) : ℝ≥0∞ :=
  let μ := (a.poolJoint T).toMeasure
  InformationTheory.klDiv μ ((μ.map Prod.fst).prod (μ.map Prod.snd))

/-- Reindexing by distinct real outputs combines probabilities of coincident outcomes. -/
private theorem sum_mass_mul (z : Sample n) (V : Finset ℝ)
    (hv : ∀ i, a.threshold z i ∈ V) (f : ℝ → ℝ) :
    ∑ t ∈ V, a.mass z t * f t = ∑ i, a.weight z i * f (a.threshold z i) := by
  classical
  unfold mass
  simp_rw [Finset.sum_mul]
  rw [Finset.sum_comm]
  refine Finset.sum_congr rfl fun i _ => ?_
  simp only [ite_mul, zero_mul]
  exact Finset.sum_eq_single_of_mem (a.threshold z i) (hv i)
    (fun t _ h => by simp [Ne.symm h]) |>.trans (by simp)

theorem poolKL_eq_poolInformation (T : SteinkeZakynthinou.Pool n) :
    a.poolKL T ≠ ⊤ ∧ (a.poolKL T).toReal = a.poolInformation T := by
  classical
  let z : AgnosticVC.Pool n ℝ := fun p => T p.1 p.2
  let V : Finset ℝ := Finset.univ.image
    (fun si : Selector n × Fin a.outcomes => a.threshold (select T si.1) si.2)
  have hV (s : Selector n) (i : Fin a.outcomes) : a.threshold (select T s) i ∈ V :=
    Finset.mem_image.mpr ⟨(s,i), Finset.mem_univ _, rfl⟩
  let J := originalPoolJoint a.outputPMF z
  let Q := originalPoolMarginalProduct a.outputPMF z
  have hm (s : Selector n) (t : ℝ) :
      (a.outputPMF (select T s) t).toReal = a.mass (select T s) t := by
    rw [outputPMF_apply, ENNReal.toReal_ofReal (a.mass_nonneg _ _)]
  have h0 (sh : Selector n × ℝ) (ht : sh.2 ∉ V) : J sh = 0 := by
    rcases sh with ⟨s,t⟩
    have hz : a.mass (select T s) t = 0 := by
      apply Finset.sum_eq_zero
      intro i _
      have hne : a.threshold (select T s) i ≠ t := fun he => ht (he ▸ hV s i)
      simp [hne]
    change originalPoolJoint a.outputPMF z (s,t) = 0
    rw [originalPoolJoint_apply]
    change _ * a.outputPMF (select T s) t = 0
    simp [a.outputPMF_apply, hz]
  have hs : J.support.Finite := (((Finset.univ : Finset (Selector n)) ×ˢ V)).finite_toSet.subset (by
    intro sh hsh
    simp only [Finset.mem_coe, Finset.mem_product, Finset.mem_univ, true_and]
    by_contra h
    exact (PMF.mem_support_iff _ _).mp hsh (h0 sh h))
  have hkl := originalPoolInformation_eq_klDiv_of_finite_support a.outputPMF z hs
  have he : a.poolKL T = InformationTheory.klDiv J.toMeasure Q.toMeasure := by
    rw [originalPoolMarginalProduct_toMeasure_eq_prod]
    rfl
  rw [he]
  refine ⟨hkl.1, hkl.2.trans ?_⟩
  let w : ℝ := (Fintype.card (Selector n) : ℝ)⁻¹
  have hw : w ≠ 0 := by dsimp [w]; positivity
  have hJ (s : Selector n) (t : ℝ) : (J (s,t)).toReal = w * a.mass (select T s) t := by
    simp only [J, originalPoolJoint_apply, ENNReal.toReal_mul, fairSelectorLaw_apply,
      ENNReal.toReal_inv, ENNReal.toReal_natCast]
    exact congrArg (fun x => w*x) (hm s t)
  have hQ (s : Selector n) (t : ℝ) :
      (Q (s,t)).toReal = w * selectorMean (fun v => a.mass (select T v) t) := by
    simp only [Q, originalPoolMarginalProduct_apply, ENNReal.toReal_mul, fairSelectorLaw_apply,
      ENNReal.toReal_inv, ENNReal.toReal_natCast, originalPoolOutput_apply_real]
    congr 1
    exact congrArg selectorMean (funext fun v => hm v t)
  change (∑' sh : Selector n × ℝ, (J sh).toReal * Real.log ((J sh).toReal / (Q sh).toReal)) = _
  rw [tsum_eq_sum (s := ((Finset.univ : Finset (Selector n)) ×ˢ V)) (fun sh hs => by
    have ht : sh.2 ∉ V := by simpa using hs
    simp [h0 sh ht]), Finset.sum_product]
  simp_rw [hJ, hQ, mul_div_mul_left _ _ hw, mul_assoc, ← Finset.mul_sum]
  unfold poolInformation selectorMean
  rw [div_eq_inv_mul]
  apply congrArg (fun x => w*x)
  exact Finset.sum_congr rfl fun s _ => a.sum_mass_mul _ _ (hV s) _

/-- Integrating the true conditional KL over an iid pool gives exactly the learner's
finite information formula. Finiteness is proved before converting from extended reals. -/
theorem lintegral_poolKL_eq_cmi (D : Measure Observation) [IsProbabilityMeasure D] :
    (∫⁻ T, a.poolKL T ∂poolMeasure n D) = ENNReal.ofReal (a.cmi D) := by
  have he (T : SteinkeZakynthinou.Pool n) : ENNReal.ofReal (a.poolInformation T) = a.poolKL T := by
    rw [← (a.poolKL_eq_poolInformation T).2, ENNReal.ofReal_toReal (a.poolKL_eq_poolInformation T).1]
  change _ = ENNReal.ofReal (∫ T, a.poolInformation T ∂poolMeasure n D)
  rw [ofReal_integral_eq_lintegral_ofReal (a.integrable_poolInformation D) (ae_of_all _ fun T =>
    (a.poolKL_eq_poolInformation T).2 ▸ ENNReal.toReal_nonneg)]
  exact lintegral_congr fun T => (he T).symm

end SteinkeZakynthinou.Learner
```

### `lean/Conjectures/SteinkeZakynthinou/Rounding.lean` (7.5 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.Statement
public import Mathlib.Order.Prod.Lex.Basic
public import Mathlib.Data.Finset.Lattice.Fold
public import Mathlib.MeasureTheory.Order.Lattice
public import Mathlib.Tactic.Linarith

/-! Label-first tie handling and proper finite real thresholds. -/

@[expose] public section

open MeasureTheory
open scoped BigOperators

namespace SteinkeZakynthinou

abbrev Key := ℝ ×ₗ (Bool ×ₗ ℕ)

/-- Ties in the feature are ordered with positive labels first. Tags
distinguish observations having both the same feature and the same label. -/
def key (z : Observation) (tag : ℕ) : Key :=
  toLex (z.1, toLex (!z.2, tag))

noncomputable def virtualPredict {n : ℕ} (z : Sample n) (tag : Fin n → ℕ)
    (q : Option (Fin n)) (i : Fin n) : Bool :=
  match q with
  | none => false
  | some k => decide (key (z k) (tag k) ≤ key (z i) (tag i))

noncomputable def virtualLoss {n : ℕ} (z : Sample n) (tag : Fin n → ℕ)
    (q : Option (Fin n)) : ℝ :=
  ∑ i, if virtualPredict z tag q i = (z i).2 then 0 else 1

noncomputable def sampleMaximum {n : ℕ} (hn : 0 < n) (z : Sample n) : ℝ :=
  Finset.univ.sup' ⟨⟨0, hn⟩, Finset.mem_univ _⟩ (fun i => (z i).1)

theorem feature_le_sampleMaximum {n : ℕ} (hn : 0 < n) (z : Sample n) (i : Fin n) :
    (z i).1 ≤ sampleMaximum hn z :=
  Finset.le_sup' (f := fun i => (z i).1) (Finset.mem_univ i)

/-- The successor feature, with the all-zero threshold as a fallback. -/
noncomputable def upperEndpoint {n : ℕ} (hn : 0 < n) (z : Sample n) (w : ℝ) : ℝ :=
  Finset.univ.inf' ⟨⟨0, hn⟩, Finset.mem_univ _⟩ fun i =>
    if w < (z i).1 then (z i).1 else sampleMaximum hn z + 1

theorem upperEndpoint_le_iff {n : ℕ} (hn : 0 < n) (z : Sample n) (w : ℝ) (i : Fin n) :
    upperEndpoint hn z w ≤ (z i).1 ↔ w < (z i).1 := by
  classical
  unfold upperEndpoint
  erw [Finset.inf'_le_iff]
  constructor
  · rintro ⟨j, _, hj⟩
    split at hj
    · rename_i h
      exact h.trans_le hj
    · linarith [feature_le_sampleMaximum hn z i]
  · intro hi
    exact ⟨i, Finset.mem_univ _, by simp [hi]⟩

noncomputable def properEndpoint {n : ℕ} (hn : 0 < n) (z : Sample n)
    (q : Option (Fin n)) : ℝ :=
  match q with
  | none => sampleMaximum hn z + 1
  | some i => if (z i).2 then (z i).1 else upperEndpoint hn z (z i).1

private theorem round_one {n : ℕ} (hn : 0 < n) (z : Sample n) (tag : Fin n → ℕ)
    (q : Option (Fin n)) (i : Fin n) :
    (if (decide (properEndpoint hn z q ≤ (z i).1) : Bool) = (z i).2 then 0 else 1 : ℝ) ≤
      if virtualPredict z tag q i = (z i).2 then 0 else 1 := by
  cases q with
  | none =>
    have h : ¬ sampleMaximum hn z + 1 ≤ (z i).1 := by
      linarith [feature_le_sampleMaximum hn z i]
    simp [properEndpoint, virtualPredict, h]
  | some k =>
    rcases lt_trichotomy (z k).1 (z i).1 with h | h | h
    · have hv : key (z k) (tag k) ≤ key (z i) (tag i) :=
        Prod.Lex.toLex_le_toLex.mpr (Or.inl h)
      have hl : (z k).1 ≤ (z i).1 := le_of_lt h
      cases hk : (z k).2 <;>
        simp [properEndpoint, virtualPredict, hv, hk, upperEndpoint_le_iff, h, hl]
    · cases hk : (z k).2 <;> cases hi : (z i).2
      · simp [properEndpoint, virtualPredict, hk, h, upperEndpoint_le_iff]
        split <;> norm_num
      · have hv : ¬ key (z k) (tag k) ≤ key (z i) (tag i) := by
          simp [key, Prod.Lex.toLex_le_toLex, h, hk, hi]
        simp [properEndpoint, virtualPredict, hk, h, hv, upperEndpoint_le_iff]
      · have hv : key (z k) (tag k) ≤ key (z i) (tag i) := by
          simp [key, Prod.Lex.toLex_le_toLex, h, hk, hi]
        simp [properEndpoint, virtualPredict, hk, h, hv]
      · simp [properEndpoint, virtualPredict, hk, h]
        split <;> norm_num
    · have hl : ¬ (z k).1 ≤ (z i).1 := not_le.mpr h
      have hlt : ¬ (z k).1 < (z i).1 := not_lt.mpr (le_of_lt h)
      have he : (z k).1 ≠ (z i).1 := Ne.symm (ne_of_lt h)
      have hv : ¬ key (z k) (tag k) ≤ key (z i) (tag i) := by
        simp [key, Prod.Lex.toLex_le_toLex, he, hlt]
      cases hk : (z k).2 <;>
        simp [properEndpoint, virtualPredict, hv, hk, upperEndpoint_le_iff, hl, hlt]

/-- Each rounded cut has no more errors than its virtual cut, even with
arbitrary ties and conflicting labels at the same feature value. -/
theorem totalLoss_properEndpoint_le {n : ℕ} (hn : 0 < n) (z : Sample n)
    (tag : Fin n → ℕ) (q : Option (Fin n)) :
    totalLoss z (properEndpoint hn z q) ≤ virtualLoss z tag q :=
  Finset.sum_le_sum fun i _ => round_one hn z tag q i

/-- Every finite real threshold has its exact prediction trace at a virtual cut. -/
theorem exists_virtualLoss_eq {n : ℕ} (z : Sample n) (tag : Fin n → ℕ) (t : ℝ) :
    ∃ q, virtualLoss z tag q = totalLoss z t := by
  classical
  let s : Finset (Fin n) := Finset.univ.filter fun i => t ≤ (z i).1
  by_cases hs : s.Nonempty
  · let f := fun i => key (z i) (tag i)
    obtain ⟨k, hk, hmin⟩ := (s.exists_min_image f hs)
    have htk : t ≤ (z k).1 := (Finset.mem_filter.mp hk).2
    refine ⟨some k, Finset.sum_congr rfl fun i _ => ?_⟩
    have he : f k ≤ f i ↔ t ≤ (z i).1 := by
      constructor
      · intro h
        exact htk.trans ((Prod.Lex.toLex_le_toLex'.mp h).1)
      · intro h
        exact hmin i (Finset.mem_filter.mpr ⟨Finset.mem_univ _, h⟩)
    simp [virtualPredict, he, f] at *
  · refine ⟨none, Finset.sum_congr rfl fun i _ => ?_⟩
    have hi : ¬ t ≤ (z i).1 := fun h => hs ⟨i, Finset.mem_filter.mpr ⟨Finset.mem_univ _, h⟩⟩
    simp [virtualPredict, hi]

private theorem measurable_sample_apply {n : ℕ} (i : Fin n) :
    Measurable (fun z : Sample n => z i) := measurable_pi_apply i

theorem measurable_sampleMaximum {n : ℕ} (hn : 0 < n) :
    Measurable (sampleMaximum hn) := by
  unfold sampleMaximum
  let f := fun (i : Fin n) (z : Sample n) => (z i).1
  have h : (Finset.univ : Finset (Fin n)).Nonempty := ⟨⟨0, hn⟩, Finset.mem_univ _⟩
  convert (Finset.measurable_sup' h (f := f) fun i _ =>
    measurable_fst.comp (measurable_sample_apply i)) using 1
  funext z
  exact (Finset.sup'_apply h f z).symm

theorem measurable_upperEndpoint {n : ℕ} (hn : 0 < n) {w : Sample n → ℝ}
    (hw : Measurable w) : Measurable (fun z => upperEndpoint hn z (w z)) := by
  unfold upperEndpoint
  let f := fun (i : Fin n) (z : Sample n) =>
    if w z < (z i).1 then (z i).1 else sampleMaximum hn z + 1
  have h : (Finset.univ : Finset (Fin n)).Nonempty := ⟨⟨0, hn⟩, Finset.mem_univ _⟩
  have hf (i : Fin n) : Measurable (f i) := by
    have hi : Measurable (fun z : Sample n => (z i).1) :=
      measurable_fst.comp (measurable_sample_apply i)
    exact Measurable.ite (measurableSet_lt hw hi) hi ((measurable_sampleMaximum hn).add_const 1)
  have he : (fun z => Finset.univ.inf' h (fun i => f i z)) = Finset.univ.inf' h f := by
    funext z
    exact (Finset.inf'_apply h f z).symm
  change Measurable (fun z => Finset.univ.inf' h (fun i => f i z))
  rw [he]
  exact Finset.measurable_sup' (α := ℝᵒᵈ) h (f := f) fun i _ => hf i

theorem measurable_properEndpoint {n : ℕ} (hn : 0 < n) (q : Option (Fin n)) :
    Measurable (fun z => properEndpoint hn z q) := by
  cases q with
  | none => exact (measurable_sampleMaximum hn).add_const 1
  | some i =>
    have h : Measurable (fun z : Sample n => (z i).1) := measurable_fst.comp (measurable_sample_apply i)
    apply Measurable.ite _ h (measurable_upperEndpoint hn h)
    have hb : Measurable (fun z : Sample n => (z i).2) :=
      measurable_snd.comp (measurable_sample_apply i)
    exact measurableSet_eq_fun hb measurable_const

end SteinkeZakynthinou
```

### `lean/Conjectures/SteinkeZakynthinou/Adjacency.lean` (5.6 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.Inclusion

/-! The two choices at a row embed in their common augmented sample. -/

@[expose] public section

open scoped BigOperators

namespace SteinkeZakynthinou

abbrev Slot (n : ℕ) := Fin n × Bool

def slotTag {n : ℕ} (x : Slot n) : ℕ := 2 * x.1.val + x.2.toNat

theorem slotTag_injective {n : ℕ} : Function.Injective (slotTag (n := n)) := by
  rintro ⟨i,b⟩ ⟨j,c⟩ h
  cases b <;> cases c <;> simp only [slotTag, Bool.toNat_false, Bool.toNat_true, add_zero] at h
  · congr 1
    exact Fin.ext (by omega)
  · omega
  · omega
  · congr 1
    exact Fin.ext (by omega)

def selectedSlot {n : ℕ} (s : Selector n) (i : Fin n) : Slot n := (i, s i)

def selectedTag {n : ℕ} (s : Selector n) (i : Fin n) : ℕ := slotTag (selectedSlot s i)

theorem selectedTag_injective {n : ℕ} (s : Selector n) : Function.Injective (selectedTag s) :=
  fun _ _ h => congrArg Prod.fst (slotTag_injective h)

theorem selectedTag_lt_iff {n : ℕ} (s : Selector n) (i j : Fin n) :
    selectedTag s i < selectedTag s j ↔ i.val < j.val := by
  rcases lt_trichotomy i.val j.val with hij | hij | hij
  · cases h₁ : s i <;> cases h₂ : s j <;>
      simp only [selectedTag, selectedSlot, slotTag, h₁, h₂, Bool.toNat_false, Bool.toNat_true] <;>
      omega
  · have h : i = j := Fin.ext hij
    simp [h]
  · cases h₁ : s i <;> cases h₂ : s j <;>
      simp only [selectedTag, selectedSlot, slotTag, h₁, h₂, Bool.toNat_false, Bool.toNat_true] <;>
      omega

theorem sortedRows_selectedTag_eq {n : ℕ} (z : Sample n) (s : Selector n) :
    sortedRows z (selectedTag s) (selectedTag_injective s) = sortedRows z Fin.val Fin.val_injective := by
  apply Equiv.ext
  intro r
  have h := (sortedRows_eq_iff z Fin.val Fin.val_injective r _).mp rfl
  apply (sortedRows_eq_iff z (selectedTag s) (selectedTag_injective s) r _).mpr
  simpa only [key, Prod.Lex.toLex_lt_toLex, selectedTag_lt_iff] using h

theorem shiftedCost_selectedTag_eq {n : ℕ} (z : Sample n) (s : Selector n)
    (θ : Fin (cycleSize n)) :
    shiftedCost z (selectedTag s) (selectedTag_injective s) θ =
      shiftedCost z Fin.val Fin.val_injective θ := by
  funext j
  rw [shiftedCost, shiftedCost, virtualLoss_cutAt_eq_rankLoss, virtualLoss_cutAt_eq_rankLoss,
    sortedRows_selectedTag_eq]

def slotObservation {n : ℕ} (T : Pool n) (x : Slot n) : Observation := T x.1 x.2

def unionSlot {n : ℕ} (s : Selector n) (i : Fin n) : Fin (n + 1) → Slot n :=
  Fin.lastCases (i, true) (selectedSlot (Function.update s i false))

theorem unionSlot_castSucc {n : ℕ} (s : Selector n) (i j : Fin n) :
    unionSlot s i (Fin.castSucc j) = selectedSlot (Function.update s i false) j := by
  simp [unionSlot]

theorem unionSlot_last {n : ℕ} (s : Selector n) (i : Fin n) :
    unionSlot s i (Fin.last n) = (i, true) := by
  simp [unionSlot]

theorem unionSlot_injective {n : ℕ} (s : Selector n) (i : Fin n) :
    Function.Injective (unionSlot s i) := by
  intro a b h
  refine Fin.lastCases ?_ (fun j => ?_) a h
  · refine Fin.lastCases ?_ (fun k => ?_) b
    · intro _
      rfl
    · rw [unionSlot_castSucc, unionSlot_last, selectedSlot, Prod.mk.injEq]
      rintro ⟨rfl, hc⟩
      simp [Function.update] at hc
  · refine Fin.lastCases ?_ (fun k => ?_) b
    · rw [unionSlot_castSucc, unionSlot_last, selectedSlot, Prod.mk.injEq]
      rintro ⟨rfl, hc⟩
      simp [Function.update] at hc
    · rw [unionSlot_castSucc, unionSlot_castSucc, selectedSlot, selectedSlot, Prod.mk.injEq]
      intro h
      rw [h.1]

def replacementRow {n : ℕ} (i : Fin n) (b : Bool) (j : Fin n) : Fin (n + 1) :=
  if b ∧ j = i then Fin.last n else Fin.castSucc j

theorem replacementRow_injective {n : ℕ} (i : Fin n) (b : Bool) :
    Function.Injective (replacementRow i b) := by
  intro a c h
  cases b <;> by_cases ha : a = i <;> by_cases hc : c = i <;>
    simp_all [replacementRow, Fin.castSucc_ne_last, Ne.symm (Fin.castSucc_ne_last _)]

theorem unionSlot_replacementRow {n : ℕ} (s : Selector n) (i : Fin n) (b : Bool) (j : Fin n) :
    unionSlot s i (replacementRow i b j) = selectedSlot (Function.update s i b) j := by
  cases b <;> by_cases h : j = i <;>
    simp [replacementRow, unionSlot_castSucc, unionSlot_last, selectedSlot, Function.update, h]

def omittedRow {n : ℕ} (i : Fin n) (b : Bool) : Fin (n + 1) :=
  if b then Fin.castSucc i else Fin.last n

theorem omittedRow_not_mem {n : ℕ} (i : Fin n) (b : Bool) :
    omittedRow i b ∉ Set.range (replacementRow i b) := by
  rintro ⟨j,hj⟩
  cases b <;> by_cases h : j = i <;>
    simp_all [omittedRow, replacementRow, Fin.castSucc_ne_last, Ne.symm (Fin.castSucc_ne_last _)]

def unionSample {n : ℕ} (T : Pool n) (s : Selector n) (i : Fin n) : Sample (n + 1) :=
  slotObservation T ∘ unionSlot s i

def unionTag {n : ℕ} (s : Selector n) (i : Fin n) : Fin (n + 1) → ℕ :=
  slotTag ∘ unionSlot s i

theorem unionTag_injective {n : ℕ} (s : Selector n) (i : Fin n) :
    Function.Injective (unionTag s i) := slotTag_injective.comp (unionSlot_injective s i)

def branchInclusion {n : ℕ} (T : Pool n) (s : Selector n) (i : Fin n) (b : Bool) :
    IncludedSample (select T (Function.update s i b)) (unionSample T s i)
      (selectedTag (Function.update s i b)) (unionTag s i) where
  rows := ⟨replacementRow i b, replacementRow_injective i b⟩
  obs_eq j := congrArg (slotObservation T) (unionSlot_replacementRow s i b j)
  tag_eq j := congrArg slotTag (unionSlot_replacementRow s i b j)

theorem mem_range_other_of_ne {n : ℕ} (i j : Fin n) (h : j ≠ i) (b : Bool) :
    replacementRow i b j ∈ Set.range (replacementRow i (!b)) := by
  use j
  simp [replacementRow, h]

end SteinkeZakynthinou
```

### `lean/Conjectures/SteinkeZakynthinou/Averaging.lean` (8.2 KB)

```lean
module

public import Conjectures.SteinkeZakynthinou.AdjacentInformation

/-! Summing each selected row's charge in the original iid pool. -/

@[expose] public section

open MeasureTheory SteinkeZakynthinou.Learner
open scoped BigOperators

namespace SteinkeZakynthinou

private theorem sum_depths_eq_sum_fin {n : ℕ} (z : Sample n) (d : Draw n) (i : Fin n)
    (f : ℕ → ℝ) :
    (∑ j ∈ ownDepths z d i, f j) =
      ∑ j : Fin ((sampleTree n).spans d.2).length,
        if windowHasRow z d.1 i ((sampleTree n).spans d.2)[j.val] then f j.val else 0 := by
  classical
  let J := Fin ((sampleTree n).spans d.2).length
  let u : Finset J := Finset.univ.filter (fun j =>
    windowHasRow z d.1 i ((sampleTree n).spans d.2)[j.val])
  have he : u.map Fin.valEmbedding = ownDepths z d i := by
    ext j
    simp only [u, Finset.mem_map, Finset.mem_filter, Finset.mem_univ, true_and, Fin.valEmbedding_apply,
      ownDepths, Tree.mem_activeDepths]
    constructor
    · rintro ⟨k,hk,rfl⟩
      exact ⟨k.isLt,hk⟩
    · rintro ⟨hj,h⟩
      exact ⟨⟨j,hj⟩,h,rfl⟩
  rw [← he, Finset.sum_map]
  exact Finset.sum_filter _ _

private theorem measurableSet_cutAt_eq_some {n : ℕ} (r : Fin (n + 1)) (i : Fin n) :
    MeasurableSet {z : Sample n | cutAt z Fin.val Fin.val_injective r = some i} := by
  unfold cutAt
  cases h : finSuccEquivLast r with
  | none => simp
  | some k =>
    simpa only [Option.map_some, Option.some.injEq, Set.preimage, Set.mem_singleton_iff] using
      (measurable_sortedRows Fin.val Fin.val_injective k) (measurableSet_singleton i)

private theorem measurableSet_windowHasRow {n : ℕ} (θ : Fin (cycleSize n)) (i : Fin n) (t : Tree) :
    MeasurableSet {z : Sample n | windowHasRow z θ i t} := by
  have he : {z : Sample n | windowHasRow z θ i t} = ⋃ q : t.Path,
      {z : Sample n | cutAt z Fin.val Fin.val_injective (shiftedRank n θ (t.position q)) = some i} := by
    ext z
    simp [windowHasRow]
  rw [he]
  exact MeasurableSet.iUnion (fun _ => measurableSet_cutAt_eq_some _ _)

theorem measurable_drawCharge {n : ℕ} (d : Draw n) (i : Fin n) :
    Measurable (fun z : Sample n => drawCharge z d i) := by
  classical
  unfold drawCharge
  have he (z : Sample n) : (localDrawCode z d).1.1 =
      cutAt z Fin.val Fin.val_injective (foldRank n (drawPosition d)) := by
    simp [localDrawCode, localCutEquiv, foldEquiv, cutEquiv_apply]
  simp only [he, sum_depths_eq_sum_fin]
  apply (measurable_drawWeight d).mul
  refine (Measurable.ite (measurableSet_cutAt_eq_some _ _) measurable_const measurable_const).add
    (measurable_const.mul ?_)
  exact Finset.measurable_sum _ fun j _ =>
    Measurable.ite (measurableSet_windowHasRow _ _ _) measurable_const measurable_const

theorem measurable_ownCharge {n : ℕ} (i : Fin n) : Measurable (fun z : Sample n => ownCharge z i) :=
  Finset.measurable_sum _ fun d _ => measurable_drawCharge d i

private theorem sum_window_indicator_le {n : ℕ} (z : Sample n) (θ : Fin (cycleSize n)) (t : Tree) :
    (∑ i : Fin n, if windowHasRow z θ i t then (1 : ℕ) else 0) ≤ Fintype.card t.Path := by
  classical
  let f := fun q : t.Path => cutAt z Fin.val Fin.val_injective (shiftedRank n θ (t.position q))
  have h₀ : (Finset.univ.filter (fun i => windowHasRow z θ i t)).card ≤
      (Finset.univ.image f).card := by
    apply Finset.card_le_card_of_injOn Option.some
    · intro i hi
      obtain ⟨q,hq⟩ := (Finset.mem_filter.mp hi).2
      exact Finset.mem_image.mpr ⟨q,Finset.mem_univ _,hq⟩
    · intro _ _ _ _ he
      exact Option.some.inj he
  rw [Finset.sum_boole]
  exact h₀.trans ((Finset.card_image_le).trans_eq Finset.card_univ)

private theorem sum_draw_depthCharge_le {n : ℕ} (hn : 0 < n) (z : Sample n) (d : Draw n) :
    (∑ i : Fin n, ∑ j ∈ ownDepths z d i, ((4 / 3 : ℝ)^j)^2) ≤ 72 * n := by
  classical
  let len := ((sampleTree n).spans d.2).length
  have hnR : (0 : ℝ) ≤ n := by positivity
  have hDepth (j : Fin len) :
      (∑ i : Fin n, if windowHasRow z d.1 i ((sampleTree n).spans d.2)[j.val]
        then ((4 / 3 : ℝ)^j.val)^2 else 0) ≤ 8 * n * (((4 / 3 : ℝ)^j.val)^2 * (1 / 2 : ℝ)^j.val) := by
    let t := ((sampleTree n).spans d.2)[j.val]
    let E := ((4 / 3 : ℝ)^j.val)^2
    have hc := sum_window_indicator_le z d.1 t
    have h1 : (∑ i : Fin n, if windowHasRow z d.1 i t then E else 0) =
        (∑ i : Fin n, ((if windowHasRow z d.1 i t then 1 else 0 : ℕ) : ℝ)) * E := by
      rw [Finset.sum_mul]
      exact Finset.sum_congr rfl fun i _ => by split <;> simp_all
    change (∑ i : Fin n, if windowHasRow z d.1 i t then E else 0) ≤ _
    rw [h1, ← Nat.cast_sum]
    obtain ⟨l,k,ht,hk,hdepth,_,_,_⟩ := sampleTree_span_bounds d.2 j.val j.isLt
    have hcard : Fintype.card t.Path = k + 1 := by
      change t = Tree.balanced l k at ht
      rw [ht]
      exact (Fintype.card_congr (Tree.balancedPositionEquiv l k)).trans (Fintype.card_fin _)
    have hk' : (2 : ℕ)^j.val * (k + 1) ≤ 8*n := by
      have hh := internal_power_two_le hn d.2 j.val j.isLt
      rw [Nat.mul_add, Nat.mul_one]
      omega
    have hreal : (k + 1 : ℝ) ≤ 8 * n * (1 / 2 : ℝ)^j.val := by
      rw [one_div_pow, mul_one_div]
      apply (le_div_iff₀ (by positivity)).mpr
      exact_mod_cast (by simpa [mul_comm] using hk')
    rw [hcard] at hc
    have hcast : ((∑ i : Fin n, if windowHasRow z d.1 i t then (1 : ℕ) else 0 : ℕ) : ℝ) ≤ k + 1 := by
      exact_mod_cast hc
    calc
      _ ≤ (k + 1 : ℝ) * E := mul_le_mul_of_nonneg_right hcast (by positivity)
      _ ≤ (8 * n * (1 / 2 : ℝ)^j.val) * E := mul_le_mul_of_nonneg_right hreal (by positivity)
      _ = _ := by dsimp [E]; ring
  simp only [sum_depths_eq_sum_fin]
  rw [Finset.sum_comm]
  have h := Finset.sum_le_sum (fun j (_ : j ∈ Finset.univ) => hDepth j)
  apply h.trans
  rw [← Finset.mul_sum]
  have hdecay := sum_depth_decay_le len
  rw [← Fin.sum_univ_eq_sum_range] at hdecay
  have hfin := mul_le_mul_of_nonneg_left hdecay (by positivity : 0 ≤ 8 * (n : ℝ))
  convert hfin using 1
  ring

private theorem sum_anchor_indicator_le {n : ℕ} (q : Option (Fin n)) :
    (∑ i : Fin n, if q = some i then Real.log 2 / 2 else 0) ≤ 1 := by
  cases q with
  | none => simp
  | some j =>
    simp only [Option.some.injEq, Finset.sum_ite_eq, Finset.mem_univ, ite_true]
    linarith [Real.log_le_self (by norm_num : 0 ≤ (2 : ℝ))]

theorem sum_ownCharge_le {n : ℕ} (hn : 0 < n) (z : Sample n) :
    (∑ i : Fin n, ownCharge z i) ≤ 73 := by
  classical
  unfold ownCharge
  rw [Finset.sum_comm]
  calc
    _ ≤ ∑ d : Draw n, drawWeight z d * 73 := by
      apply Finset.sum_le_sum
      intro d _
      simp only [drawCharge, ← Finset.mul_sum, Finset.sum_add_distrib]
      apply mul_le_mul_of_nonneg_left _ (drawWeight_nonneg _ _)
      have hd := sum_draw_depthCharge_le hn z d
      have hnR : 0 < (n : ℝ) := by exact_mod_cast hn
      have hbound : 1 / (n : ℝ) * (∑ i : Fin n, ∑ j ∈ ownDepths z d i, ((4 / 3 : ℝ)^j)^2) ≤ 72 := by
        calc
          _ ≤ 1 / (n : ℝ) * (72 * n) := mul_le_mul_of_nonneg_left hd (by positivity)
          _ = _ := by field_simp
      linarith [sum_anchor_indicator_le (localDrawCode z d).1.1]
    _ = _ := by rw [← Finset.sum_mul, sum_drawWeight, one_mul]

theorem integrable_ownCharge {n : ℕ} (hn : 0 < n) (D : Measure Observation) [IsProbabilityMeasure D]
    (i : Fin n) : Integrable (fun z : Sample n => ownCharge z i) (sampleMeasure n D) := by
  apply Integrable.of_bound (measurable_ownCharge i).aestronglyMeasurable 73
  apply Filter.Eventually.of_forall
  intro z
  have hn₀ : ∀ j : Fin n, 0 ≤ ownCharge z j :=
    fun j => Finset.sum_nonneg (fun d _ => drawCharge_nonneg z d j)
  rw [Real.norm_eq_abs, abs_of_nonneg (hn₀ i)]
  exact (Finset.single_le_sum (fun j _ => hn₀ j) (Finset.mem_univ i)).trans (sum_ownCharge_le hn z)

noncomputable def poolCharge {n : ℕ} (T : Pool n) : ℝ :=
  ∑ i : Fin n, selectorMean (fun s => ownCharge (select T (Function.update s i false)) i +
    ownCharge (select T (Function.update s i true)) i)

theorem auxInfo_le_poolCharge {n : ℕ} (hn : 0 < n) (T : Pool n) :
    channelInfo (auxMass T) ≤ poolCharge T :=
  (channelInfo_le_js _ (auxMass_nonneg T)).trans
    (Finset.sum_le_sum fun i _ => selectorMean_mono (fun s => sum_adjacent_js_le hn T s i))

end SteinkeZakynthinou
```

