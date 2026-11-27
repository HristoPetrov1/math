# 21. Gravgaard–Lee 混合上下 Lüroth 展式猜想

- **英文原名**: Gravgaard–Lee’s mixed upper/lower Lüroth conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/gravgaard-lee-upper-lower-luroth/`
- **Matched Lean Files**: `lean/Conjectures/GravgaardLeeUpperLowerBasic.lean`, `lean/Conjectures/GravgaardLeeUpperLowerLinked.lean`, `lean/Conjectures/GravgaardLeeUpperLowerCylinders.lean`, `lean/Conjectures/GravgaardLeeUpperLowerMoves.lean`, `lean/Conjectures/GravgaardLeeUpperLowerOrbit.lean`, `lean/Conjectures/GravgaardLeeUpperLowerRepair.lean`, `lean/Conjectures/GravgaardLeeUpperLowerForcing.lean`, `lean/Conjectures/GravgaardLeeUpperLowerConvergence.lean`, `lean/Conjectures/GravgaardLeeUpperLowerTwo.lean`, `lean/Conjectures/GravgaardLeeUpperLower.lean`

---

## 文字说明与证明

### `README.md`

# Gravgaard–Lee’s mixed upper/lower Lüroth conjecture

Lean formalization is complete for every threshold `k ≥ 2`. The [final theorem](../../lean/Conjectures/GravgaardLeeUpperLower.lean) proves the exact sum interval of actual infinite expansions and the original modulo-one conjecture. All 12 modules passed strict builds, the complete axiom audit, and stock-kernel replay. See the [statement correspondence](FORMALIZATION.md), [independent Lean review](LEAN_REVIEW.md), and [complete receipt](../../docs/verification/lean-gravgaard-lee-upper-lower-complete-20261124-162051/receipt.json). Aggregate repository verification and public deployment remain separate gates.

**Proved.** Determines the exact sum interval for all matching upper and lower Lüroth digit thresholds, including genuine expansions at the required endpoints.

- [Complete proof](PROOF.md)
- [Independent constructive proof](DIRECT-REFINEMENT.md)
- [Independent audit and prior work](AUDIT.md)
- [Discovery issue #458](https://github.com/1337isnot1337/solved-conjectures/issues/458)

### `PROOF.md`

# Gravgaard–Lee’s upper/lower Lüroth sumset conjecture

**Theorem.** For every integer $k\ge2$, put
$$
 a=\frac{k-1}{k(k-1)-1}.
$$
Then $L_{\le k}+L_{\ge k}=(a,1+a]$. In particular the sumset represents every real residue modulo $1$, proving [Gravgaard–Lee, Conjecture 2.6](https://arxiv.org/html/2506.12513v2#S2.SS1) in its full all-$k$ scope.

Here $L_{\le k}$ consists of Lüroth expansions with digits from $2$ through $k$, and $L_{\ge k}$ consists of infinite Lüroth expansions with digits at least $k$. In particular the latter does not include $0$.

## 1. An oriented gap lemma

Suppose compact sets $C,D\subset\mathbb R$ have gap presentations constructed by splitting closed intervals: whenever a gap is removed from its parent interval, the two remaining closed intervals are its left and right *bridges*. Their endpoints lie in the corresponding compact set, and all gaps inside a bridge are removed later. Suppose each gap of $C$ has left/right bridge-to-gap length ratios at least $\ell_C,r_C$ respectively, and similarly for $D$. Assume their convex hulls intersect, neither set is contained in a bounded gap of the other, and
$$
 \ell_C r_D\ge1,\qquad r_C\ell_D\ge1. \tag{1}
$$
Then $C\cap D\ne\varnothing$.

This is the oriented form of the Newhouse gap argument, as in [Moreira, Proposition II.1](https://ems.press/content/serial-article-files/17542?nt=1) for strict cross-products of lateral thicknesses. We give the presentation-level proof with nonstrict inequalities, because the relevant right-side product below equals 1. Suppose the sets are disjoint. They have positive distance $\epsilon$. Some point of $D$ must lie in the hull of $C$: otherwise either the hulls are disjoint, or all of the hull of $C$ lies inside a gap of $D$. Such a point belongs to a gap $U$ of $C$. There is another point of $D$ outside $U$ by the hypothesis excluding containment in a bounded gap. After reflecting both sets if necessary, take this second point to be to the right. The right endpoint of $U$ therefore belongs to a gap $V$ of $D$, and the gaps cross:
$$
 u_{\mathrm L}<v_{\mathrm L}<u_{\mathrm R}<v_{\mathrm R}.
$$
The right bridge of $U$ and left bridge of $V$ have length product at least $|U||V|$ by (1). Thus either the former reaches strictly past $v_{\mathrm R}$, or the latter reaches strictly past $u_{\mathrm L}$, since the distances from the respective starting endpoints to be crossed are strictly smaller than $|V|$ and $|U|$. In the first case replace $U$ by the gap of $C$ containing $v_{\mathrm R}$; it is inside that right bridge, and it crosses $V$ in the reverse orientation. In the second case replace $V$ by the gap of $D$ containing $u_{\mathrm L}$, with the same conclusions. Both new gaps exist by disjointness and are later in their presentations. The other crossed orientation works using the other inequality of (1). This process cannot continue indefinitely: every crossing gap has width at least $2\epsilon$ because it contains an endpoint of a gap of the other set, whereas there are only finitely many gaps of width $\ge2\epsilon$ in either compact hull. This proves the lemma.

For a sum $C+D$ tested at a value $t$, apply this result to $C$ and $t-D$. Reflection interchanges left and right bridges, so the products in (1) become the same-side products $\ell_C\ell_D$ and $r_Cr_D$ for the summands.

## 2. Gap presentations for the two Lüroth sets

Write $A=L_{\le k}$, $B=L_{\ge k}$ and $S=\overline B$. The case $k=2$ is immediate from $A=\{1\}$ and $B=(0,1]$, so assume $k\ge3$. Put $W=1-a$, and let
$$
 f_d(t)=1/d+r_dt,\qquad r_d=\frac1{d(d-1)}.
$$
These are the inverse Lüroth branches. The positive tail convention makes the $d$-interval $(1/d,1/(d-1)]$. The first-level intervals below are hulls of branch sets, not claims that each point of an interval belongs to the digit set.

The compact set $A$ has hull $[a,1]$, with endpoints the constant $k$ and constant $2$ expansions. The set $S$ has hull $[0,a]$; its maximum is the constant $k$ expansion and its minimum is approached by letting the first digit grow. More precisely,
$$
 S=B\cup\{f_w(0): w\text{ is a finite word of allowed digits}\}, \tag{2}
$$
where the empty word is allowed and $f_w$ is the corresponding composition. To verify (2), take a convergent sequence in $B$. Successively extract a subsequence with each next digit fixed if possible. If one instead takes a subsequence with the next digit tending to infinity, its value tends to $f_w(0)$ for the fixed prefix $w$. If digits can be fixed at every step, the limit belongs to the closed hull of each fixed prefix; their diameters tend to zero, so it is the number of the resulting infinite expansion. Conversely each $f_w(0)$ is approached by appending a digit tending to infinity and then any infinite allowed tail.

In either set use the right-to-left gap presentation. At the root, split off the rightmost digit interval, then split off the next rightmost from the remaining left bridge, and so on. Apply the rule inside each digit interval after that interval is separated, rescaled by its increasing affine prefix map. This is a binary interval-splitting tree even for $S$: a remaining root-level tail interval containing all digits $d+1,d+2,\ldots$ is one left child and is split in its own right. Present the gaps in order of increasing tree depth, breaking ties arbitrarily. Every gap appears: along an infinite retained path, either the digit prefix grows indefinitely and the scale tends to zero, or the path eventually runs down a remaining tail and its diameter tends to zero. All endpoints concerned lie in the compact set. Thus this presentation gives the bridges actually used in the oriented gap lemma.

For $A$, the root-level gap separating digits $d$ and $d+1$ is
$$
 (f_{d+1}(1),f_d(a))=(1/d,1/d+a r_d),\quad 2\le d\le k-1.
$$
Its right bridge is $[f_d(a),f_d(1)]$, giving the ratio $W/a$. The left bridge is $[a,1/d]$, giving the ratio
$$
 \frac{(d-1)(1-ad)}a.
$$
The numerator is concave in $d$, so the minimum is at $2$ or $k-1$. At $k-1$ the ratio is $(W/a)(r_k/r_{k-1})=(W/a)(k-2)/k$, because $f_k(a)=a$. At $2$ the ratio is no smaller: the needed $a\le2/(k+2)$ is equivalent to $k(k-3)\ge0$. This proves
$$
 r_A=W/a,\qquad \ell_A=(W/a)(k-2)/k
 \quad\text{as valid lower bounds}. \tag{3}
$$

For $S$, the first-level gap between $d$ and $d+1$ is
$$
 (f_{d+1}(a),f_d(0)),\qquad d\ge k,
$$
of width $W r_{d+1}$. Its right bridge is $[f_d(0),f_d(a)]$, of width $a r_d$. Its left bridge is $[0,f_{d+1}(a)]$, of width $(d+a)r_{d+1}$. Ratios are unchanged under prefix affine maps, so this proves the lower bounds
$$
 r_S=a/W,\qquad \ell_S=(k+a)/W. \tag{4}
$$

In particular $r_A r_S=1$ and $\ell_A\ell_S=(k-2)(k+a)/(ka)>1$. Every gap in $A$ has width at most $a/2<a=\operatorname{diam}(S)$, and every gap of $S$ has width at most $W r_{k+1}<W=\operatorname{diam}(A)$; non-root gaps are scaled versions of root gaps. Consequently the oriented gap lemma gives
$$
 A+S=[a,1+a]. \tag{5}
$$

## 3. Removing the finite-prefix endpoints

It remains to show that the closure in (5) is not needed for any $x\in(a,1+a]$. We first record three facts.

1. Every endpoint $e=f_w(0)$ in (2) is isolated from the left *within* $S$. This is trivial for the empty word. Otherwise the gap to the left of the last digit's root interval, mapped by the earlier digits in $w$, is directly to the left of $e$. All the counted digits have a next larger allowed digit, so this gap always exists.
2. If $b\in A$ is a left accumulation point of $A$, its expansion contains infinitely many digits less than $k$. Indeed if it eventually uses only $k$, it is either $a$ or the left endpoint of a prefix interval, with an open gap just to its left in $A$. For each position with digit $d<k$, keep the preceding prefix and replace $d$ by $d+1$; let $C$ be the corresponding full copy of $A$ in that cylinder. The hull of $C$ lies strictly to the left of $b$ because the two child hulls are separated by a positive gap. As the changed position tends to infinity, these cylinders approach $b$, and
$$
 \operatorname{diam}(C)\ge r_k(b-\min C). \tag{6}
$$
Indeed if the scale of the common prefix is $P$, the whole parent hull has width $PW$ and the changed child has width $P r_{d+1}W\ge P r_k W$.
3. Every bounded gap of $S$ that contains a positive real $u$ has width at most $2u^2$. For a root gap between $d$ and $d+1$, we have $u>1/(d+1)$ and its width is $W r_{d+1}\le2u^2$. Every other gap is inside a first-digit hull $[1/d,f_d(a)]$, where $u\ge1/d$ and the whole hull has width $a r_d\le2u^2$.

Fix $x\in(a,1+a]$. Let $J_x$ be the set of limits of the second summand along representations $t=b+y$ with $b\in A$, $y\in S$, $t<x$ and $t\to x$. It is nonempty by (5) and compactness, and is a compact subset of $S$: it is the intersection over $n\ge1$ of the closures of the sets of such $y$ with $x-1/n<t<x$. In particular it has a greatest element $e$. If $e\in B$ we are done, because closedness of $A$ gives $x-e\in A$.

Otherwise $e=f_w(0)$ by (2). Write $f_w(u)=e+Qu$ with $Q>0$ (and $Q=1$ for the empty word), and put $b=x-e\in A$. By definition of $J_x$ there are $t_j<x$ with $t_j\to x$ and representations $b_j+y_j=t_j$ with $y_j\to e$. Fact 1 gives $y_j\ge e$ eventually, so $b_j<x-e=b$ while $b_j\to b$. Thus Fact 2 applies.

Choose one of the cylinders $C$ in Fact 2 sufficiently close to $b$. Let
$$
 M=\frac{b-\min C}{Q}>0,\qquad
 D_t=\frac{t-e-C}{Q}.
$$
At $t=x$, $D_x$ lies in a strictly positive interval of upper endpoint $M$, and its hull width is at least $r_kM$ by (6), and at most $M$. For all $t$ near $x$, the hull of $D_t$ lies in $(0,2M)$, is bounded away from zero, and has the same width. Choose $C$ sufficiently close for $2M<a$ and $8M^2<r_kM$. By Fact 3 it cannot fit in a gap of $S$, since any gap containing a point of this hull has width at most $8M^2$. Conversely, the hull of $S$ is wider than the whole hull of $D_t$.

Their hulls overlap. The set $D_t$ is a reflected scaled copy of $A$, so the orientation products with $S$ are exactly the same-side products in (3)–(4), both at least $1$. Hence there is $u_t\in S\cap D_t$ for every such $t$. This gives a representation of $t$ with first summand in $C$ and second summand $e+Qu_t\in S$, because prefixing $w$ preserves $S$. These second summands stay a fixed positive distance above $e$. Taking $t\uparrow x$, a subsequential limit gives an element of $J_x$ greater than $e$, a contradiction.

We have proved $A+B\supseteq(a,1+a]$. The reverse inclusion follows from $A\subseteq[a,1]$ and $B\subseteq(0,a]$. This finishes the exact sumset result. $\square$

## Source and scope

The exact conjecture is [arXiv v2, Conjecture 2.6](https://arxiv.org/html/2506.12513v2#S2.SS1), and appears as Conjecture 2 in [v1](https://arxiv.org/html/2506.12513v1). The article was published in *International Journal of Number Theory* 22 (2026), 1931–1968 ([DOI](https://doi.org/10.1142/S1793042126500958)). Their Theorem 2.5 gives the prior weaker upper digit bound $k+2$. Their §5 calculates ordinary thickness for finite Lüroth digit alphabets. The argument here makes separate use of left and right gap bridges, and handles the exclusion of finite endpoints in the infinite alphabet. The authors’ Conjectures 2.2 and 2.12 concern different sumsets. The continued-fraction analogue, their Conjecture 2.7, already appears as [Astels, Corollary 1.0.3](https://dspacemainprd01.lib.uwaterloo.ca/server/api/core/bitstreams/970d5bc3-28c1-42b3-a3ff-610a0a5e8206/content#page=11), and is not a novelty claim here.

Gravgaard’s later [2026 PhD thesis, Chapter 4, PDF page 83](https://data.math.au.dk/publications/phd/2026/math-phd-2026-mbg.pdf#page=83) reproduces Conjecture 2.6 and the preceding weaker theorem, not a resolution. Bounded searches by title, DOI, arXiv ID, exact conjecture number and mixed digit conditions found no earlier exact resolution. This is not a priority guarantee.

### `DIRECT-REFINEMENT.md`

# Gravgaard–Lee’s mixed upper/lower Lüroth conjecture: a direct interval refinement

Let $L_{\le k}$ and $L_{\ge k}$ denote the sets of actual infinite Lüroth expansions with all digits at most and at least $k$, respectively. For every $k\ge 2$, put $a=(k-1)/(k(k-1)-1)$. Then
$$
L_{\le k}+L_{\ge k}=(a,1+a].
$$
In particular the sum represents every residue modulo one, as conjectured in [Gravgaard–Lee, Conjecture 2.6](https://arxiv.org/html/2506.12513v2#S2.SS1). Their theorem has the different upper bound $k+2$. This proof uses only explicit gap lengths and an endpoint repair, not a thickness theorem.

For $k=2$ the two sets are $\{1\}$ and $(0,1]$, respectively, so assume $k\ge3$. Put $r_d=1/(d(d-1))$ and $f_d(t)=1/d+r_dt$. The constant digit $k$ has value $a$; $L_{\le k}$ has minimum $a$ and maximum 1, while $L_{\ge k}$ has infimum 0 (not attained) and maximum $a$. Indeed $f_d$ decreases with $d$ on $[0,1]$, and all $f_d$ contract. The hull therefore gives the required upper inclusion.

## 1. Linked interval states

At a stage in the construction, the first summand has a chosen prefix of scale $P>0$; its next digit is constrained to $p,\ldots ,k$, where $2\le p<k$. The second summand has a chosen prefix of scale $Q>0$; its next digit is constrained to $e,e+1,\ldots$, where $e\ge k$. Subsequent digits retain the original bounds. Write $z$ for the target minus the current prefix translations and minus the first summand's local minimum $P a$. The hull lengths of the two remaining sets and their largest first-digit gaps are
$$
W_A=P(1/(p-1)-a),\quad
W_B=Q b_e,\quad b_e=1/e+a r_e,\quad
g=P a r_p,\quad h=Q(1-a)r_{e+1}.
$$
The expressions for the gaps follow from
$f_d(a)-f_{d+1}(1)=a r_d$
on the first side and
$1/d-f_{d+1}(a)=(1-a)r_{d+1}$
on the second. The gaps decrease as the digit increases. All hulls are measured relative to their own infima. The first side attains both extremes; the second does not attain its infimum.

A state is linked if $g\le W_B$ and $h\le W_A$. We maintain $0<z\le W_A+W_B$. Initially take $P=Q=1,p=2,e=k$; then $W_A=1-a,W_B=a$, both link inequalities hold, and $z$ ranges over $(0,1]$.

A single remaining possible first-side digit $k$ is appended immediately, so the new scale is $Pr_k$ and the next digit range resets to $2,\ldots ,k$. This does not change the represented first-side minimum, because $f_k(a)=a$, or its hull length. The new largest gap is $Pr_k a/2$.

### Refine the second side when $g\le V=Qa r_e$

The right-hand branch with digit $e$ has relative lower endpoint $Q/e$ and length $V$. The left group of digits at least $e+1$ has length $Qb_{e+1}$, and the gap between them is $h$.
If $z>Q/e$, append $e$, subtract $Q/e$ from $z$, replace $Q$ by $Qr_e$, and reset the next digit range to at least $k$. The link $g\le V$ holds by assumption, and the largest new second-side gap is at most $h$, since $r_e r_{k+1}\le r_{e+1}$. If $z\le Q/e$, retain the left group instead. This is allowed since $Q/e=Qb_{e+1}+h\le Qb_{e+1}+W_A$; its first-digit gap shrinks, and $Qb_{e+1}\ge V$ preserves the other link. The target remains strictly above the new lower endpoint in both cases.

### Refine the first side when $g>V$

Split off its digit $p$ on the right, leaving digits $p+1,\ldots ,k$ on the left. The lengths of these branches are
$$
L=P(1/p-a),\quad R=P(1-a)r_p,
$$
and the gap between them is $g$. If $z>L+g$, append $p$ and subtract $L+g$ from $z$ in the relative target coordinate. Its new first-side hull length is $R>Q(1-a)r_e\ge h$, and its largest new gap $g/2$ is at most $W_B$. The target is in range because the new right-side upper endpoint of the sum equals the old one.

If $z\le L+g$, select the left group. Increase $e$, if necessary, to the least $e'\ge e$ with $Q(1-a)r_{e'+1}\le L$. The relative coordinate of the target does not change. We have $g\le Qb_{e'}$: when $e'=e$ this is the prior link; otherwise minimality gives $L<Q(1-a)r_{e'}$, and
$$
\frac{g}{L}=\frac{a}{(p-1)(1-ap)}\le 2,\qquad
g<2Q(1-a)r_{e'}\le Q/e'\le Qb_{e'}.
$$
For the middle inequality use $e'\ge 3$. For the first, the denominator is a concave quadratic in $p$, so it suffices to consider $p=2$ and $p=k-1$. The first endpoint uses $a\le 2/5$, and the second gives $(k-1)/(k-2)^2\le 2$. The new first-side largest gap is at most $g$, even if the singleton digit $k$ is appended immediately. Thus both links hold and $z\le L+g\le L+Qb_{e'}$. This completes the ordinary step.

## 2. Preventing a spurious zero tail

The ordinary rule may narrow the second side toward the excluded endpoint zero without ever appending a digit. We prove a stronger statement: **from every linked state in its positive target interval, some finite valid refinement appends a second-side digit and arrives at another linked state in its positive target interval.** All previously chosen digits stay fixed.

If the ordinary rule ever appends a second-side digit, simply take its initial finite segment. Otherwise $Q$ remains fixed. If only finitely many first-side refinements occurred, $e$ would increase indefinitely, hence $V\to0$ while $g>0$ stayed fixed; the rule would then force another first-side refinement. Thus infinitely many first-side digits are appended, because only finitely many first-side group reductions can occur between appends. Its prefix scale tends to zero. The condition $h\le W_A$ then implies $e\to\infty$ as well, so both remaining hull lengths tend to zero. Consequently the target, after subtracting the fixed second-side prefix, is exactly the first-side point determined by the chosen infinite digits. Call it $y$ in the current full first-side coordinates. Those digits are not eventually all $k$: following their last non-$k$ digit, an all-$k$ tail would make $y$ equal to the first-side minimum, giving $z=0$ at that finite step, contrary to the strict invariant. If there were no non-$k$ digits, the same contradiction holds at the starting state.

At any sufficiently deep non-$k$ digit $d$, instead take the lower sibling digit $d+1$ after the same parent prefix, and let $t$ be that sibling cylinder's right endpoint. Since there is a positive gap between consecutive first-side cylinders, $c=y-t>0$. If the parent scale is $P_0$, then $c\le P_0$, while the sibling cylinder has scale $P_0 r_{d+1}\ge P_0 r_k$. Take this depth large and put
$$
j=\lfloor Q/c\rfloor,\qquad Q''=Q r_{j+1},\qquad Q'=Q r_j.
$$
Here $j$ can be taken at least the starting state's $e$, and $Q'',Q'=O(c^2/Q)$, so the sibling cylinder has scale at least $Q''$. Follow repeatedly its rightmost branch, digit 2, keeping its right endpoint $t$ fixed and dividing its scale by 2 at each step. Choose a resulting full first-side cylinder of scale $P'$ with $Q''\le P'\le 2Q''$.

If $c\le Q/(j+1)+aQ''$, append $j+1$ on the second side, giving new scale $Q''$. Since $Q/(j+1)<c$, the target residual relative to the first-side minimum $t-P'(1-a)$ is positive and at most $P'(1-a)+aQ''$. Both links hold: $P'a/2\le aQ''$, and $Q''(1-a)r_{k+1}\le P'(1-a)$.

Otherwise append $j$, giving scale $Q'$. Since $c\le Q/j$ and $c>Q/(j+1)+aQ''$, the displacement satisfies
$$
0\le Q/j-c<(1-a)Q''\le (1-a)P'.
$$
Thus the residual is positive and at most the chosen first-side hull length, hence in the new sum interval. Also $P'a/2\le aQ''\le aQ'$, and
$$
P'\ge Q''=\frac{j-1}{j+1}Q'\ge Q'/2\ge Q' r_{k+1}.
$$
This proves the second link. In either case the new first-side cylinder and the second-side appended digit respect all constraints of the starting state. This is a finite repair and proves the stronger statement.

## 3. Completing the two genuine expansions

Starting in the initial state, repeat the finite refinement of §2. The second-side prefix scale tends to zero, because each pass appends a digit. Its remaining hull length tends to zero. The link $g\le W_B$, together with $g=Pa r_p\ge Pa r_{k-1}$ (where $p\le k-1$), forces the first-side prefix scale to zero too. Both sides therefore have infinitely many digits. Their prefix translations converge, and the target minus the two translations tends to zero because it stays within the sum of the remaining hulls (with the vanishing first-side minimum included). Each resulting suffix is positive and at most 1, so the branch identity $1/d<f_d(x)\le 1/(d-1)$ verifies the original half-open digit convention. No finite endpoint or closure substitution is used. This proves the lower inclusion.

### `FORMALIZATION.md`

# Gravgaard–Lee’s mixed upper/lower Lüroth conjecture

## Complete statement and source

Maiken Gravgaard and Ying Wai Lee posed Conjecture 2.6 in *Decomposition of real numbers into sums of Lüroth sets*, [arXiv:2506.12513v2](https://arxiv.org/html/2506.12513v2#S2.SS1). The original conjecture is fully formalized for every integer threshold `k ≥ 2`. The endpoint `GravgaardLeeUpperLower.conjecture_2_6` says that every real residue modulo one is represented by an actual infinite expansion with all digits at most `k`, plus an actual infinite expansion with all digits at least `k`.

The stronger endpoint `GravgaardLeeUpperLower.exact_sum_interval` proves

```math
L_{\le k}+L_{\ge k}=(a,1+a],\qquad a=\frac{k-1}{k(k-1)-1}.
```

The lower endpoint is strictly excluded. `conjecture_2_6_digits` exposes both actual infinite digit sequences and the integer translate. There is no remaining refinement, expansion-existence, convergence, or thickness hypothesis.

The argument is the existing [direct refinement proof](DIRECT-REFINEMENT.md), recorded by Cinna Davis in commit [`06f4ac32f33e84191048569c621ca41b8c9cd91f`](https://github.com/1337isnot1337/solved-conjectures/commit/06f4ac32f33e84191048569c621ca41b8c9cd91f). The primary source's digit convention in Section 1.2 and its exact conjecture were read directly. The existing [source and priority audit](AUDIT.md) remains unchanged; its bounded search does not guarantee priority. This formalization makes no new mathematical priority claim.

This is one completed existing conjecture entry. The threshold-two boundary belongs to the universal theorem. The previously completed large-digit and mixed-(3,4) modules are reused dependencies and are not counted again.

## Actual expansions

`GravgaardLeeMixedLuroth.smallDigitSet k` consists of values of infinite digit sequences satisfying `2 ≤ d i ≤ k`. `GravgaardLeeLargeLuroth.largeDigitSet k` uses the source's convergent Lüroth series with digits `k ≤ d i`. The checked equivalence `GravgaardLeeUpperLower.mem_largeDigitSet` identifies that series definition with the recursively analyzed value function; `value_hasSum` proves the series correspondence.

Every constructed tail is positive. No closure of the lower-bounded digit set, finite zero-tail expansion, or interval hull is substituted for actual set membership.

## Proof correspondence

| Module | Checked role |
| --- | --- |
| [Basic](../../lean/Conjectures/GravgaardLeeUpperLowerBasic.lean) | Constant-digit endpoint, actual digit-set bounds, exact upper inclusion, and uniform gap inequalities. |
| [Linked](../../lean/Conjectures/GravgaardLeeUpperLowerLinked.lean) | All linked interval transitions, least valid lower cutoff, singleton normalization, and the initial valid state. |
| [Cylinders](../../lean/Conjectures/GravgaardLeeUpperLowerCylinders.lean) | Actual upper cylinders, compactness, endpoint bounds, and containment under every transition. |
| [Moves](../../lean/Conjectures/GravgaardLeeUpperLowerMoves.lean) | Finite valid refinement appending an actual digit on one side. Lower group cuts use their least stopping cutoff. |
| [Orbit](../../lean/Conjectures/GravgaardLeeUpperLowerOrbit.lean) | The actual upper-digit orbit under an obstruction, vanishing widths, and arbitrarily late nonmaximal digits. |
| [Repair](../../lean/Conjectures/GravgaardLeeUpperLowerRepair.lean) | Actual sibling and digit-2 cylinders, floor-selected adjacent lower digits, and both linked-state repair cases. |
| [Forcing](../../lean/Conjectures/GravgaardLeeUpperLowerForcing.lean) | Every valid scene admits one actual lower-digit advance. |
| [Convergence](../../lean/Conjectures/GravgaardLeeUpperLowerConvergence.lean) | A genuine infinite lower expansion, vanishing scales, and the exact lower inclusion for every `k ≥ 3`. |
| [Two](../../lean/Conjectures/GravgaardLeeUpperLowerTwo.lean) | Every real in `(0,1]` has a positive-tail expansion; the threshold-two upper set is `{1}`. |
| [Final statement](../../lean/Conjectures/GravgaardLeeUpperLower.lean) | Exact interval equality and the set-level and digit-level original conjecture, for every `k ≥ 2`. |

The orbit proof uses the quantitative bound `W_B²(1−a) ≤ 3QP` to show that the lower width vanishes when the upper scale does. This discharges the written narrowing argument without assuming a rate for the moving cutoff. The floor choice in the repair gives a direct scale comparison in place of the written `O(c²/Q)` observation.

The final iteration records every lower digit and both lower prefix parameters exactly. Its upper cylinder remains inside the preceding actual upper cylinder. Compactness is used only for the initial bounded-digit upper set; the lower summand comes from the constructed infinite digit sequence.

For `k = 2`, the next digit is `floor(1/x) + 1`. The tail stays in `(0,1]`, including when `1/x` is an integer. A geometric remainder proves convergence to the original real number.

## Verification and review

The [complete receipt](../../docs/verification/lean-gravgaard-lee-upper-lower-complete-20261124-162051/receipt.json) records a fresh strict rebuild of the full 12-module closure, including the two reused modules. The all-owned/private audit checked 664 declarations, including 475 theorems and 173 private declarations, and all 29 required endpoints. Only `propext`, `Classical.choice`, and `Quot.sound` occur transitively. Exact stock-kernel replay of all 12 modules passed.

The source, compiler/checker, verifier controls, audit, inventory, logs, and replayed objects have recorded hashes. The receipt SHA-256 is `f06a75528115b2bbb590e515a2ad20296ec7c2cfc6cdc4584e1afb26d967c472`. This complete gate mounted shared dependencies and the compiler read-only and allowed writes only to its isolated evidence directory.

The [independent Lean review](LEAN_REVIEW.md) checks the primary statement, actual-set correspondence, zero-tail exclusion, all-threshold quantifiers, and every verification artifact. It distinguishes the reviewer's authorship of the supporting threshold-two module from the independent review of the general proof. This is internal review, not external peer review.

The [partial receipt](../../docs/verification/lean-gravgaard-lee-upper-lower-20261124-162051/receipt.json) remains a historical checkpoint. The completed scoped check does not claim an aggregate repository build or public website deployment. The protected aggregate attempt failed on dependency-cache prerequisites; its log is preserved. These separate obligations are tracked in [issue #563](https://github.com/1337isnot1337/solved-conjectures/issues/563).

## Reproduction

Use the compiler and Mathlib revisions pinned in `lean/lean-toolchain` and `lean/lake-manifest.json`. With those dependencies installed, run:

```bash
cd lean
lake env python3 ../scripts/verify_gravgaard_lee_upper_lower.py
```

The portable verifier rebuilds an isolated closure, checks registrations, audits every owned declaration, and replays exactly those project modules with the unchanged pinned checker. The dedicated workflow uses the same command. `scripts/verify_lean.sh` remains the separate aggregate gate.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/GravgaardLeeUpperLowerBasic.lean` (9.6 KB)

```lean
import Conjectures.GravgaardLeeMixedLuroth

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

Basic source-matched geometry for Conjecture 2.6 in Gravgaard–Lee,
*Decomposition of real numbers into sums of Lüroth sets*, arXiv:2506.12513v2.
The argument being formalized is the existing repository proof in
`results/gravgaard-lee-upper-lower-luroth/DIRECT-REFINEMENT.md`.

This module reuses the actual infinite Lüroth series and its positive-tail
semantics. Its statements are supporting lemmas, not the complete sumset theorem.
-/

open Filter Finset Set
open scoped Topology Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

/-- Value of the constant digit `k` string. -/
def endpoint (k : ℕ) : ℝ := ((k : ℝ) - 1) / ((k : ℝ) * ((k : ℝ) - 1) - 1)

/-- The increasing affine inverse of the source Lüroth map on digit `d`. -/
def branch (d : ℕ) (t : ℝ) : ℝ := 1 / (d : ℝ) + width d * t

theorem endpoint_den_pos {k : ℕ} (hk : 2 ≤ k) :
    0 < (k : ℝ) * ((k : ℝ) - 1) - 1 := by
  have h : (2 : ℝ) ≤ k := by exact_mod_cast hk
  nlinarith [mul_nonneg (show 0 ≤ (k : ℝ) - 2 by linarith)
    (show 0 ≤ (k : ℝ) - 1 by linarith)]

theorem endpoint_pos {k : ℕ} (hk : 2 ≤ k) : 0 < endpoint k := by
  have h : (2 : ℝ) ≤ k := by exact_mod_cast hk
  exact div_pos (by linarith) (endpoint_den_pos hk)

theorem endpoint_le_one {k : ℕ} (hk : 2 ≤ k) : endpoint k ≤ 1 := by
  have h : (2 : ℝ) ≤ k := by exact_mod_cast hk
  apply (div_le_iff₀ (endpoint_den_pos hk)).2
  nlinarith [mul_nonneg (show 0 ≤ (k : ℝ) - 2 by linarith)
    (show 0 ≤ (k : ℝ) from Nat.cast_nonneg k)]

theorem endpoint_le_two_fifths {k : ℕ} (hk : 3 ≤ k) : endpoint k ≤ 2 / 5 := by
  have h : (3 : ℝ) ≤ k := by exact_mod_cast hk
  apply (div_le_iff₀ (endpoint_den_pos (by omega))).2
  nlinarith [mul_nonneg (show 0 ≤ (k : ℝ) - 3 by linarith)
    (show 0 ≤ 2 * (k : ℝ) - 1 by linarith)]

theorem endpoint_lt_one {k : ℕ} (hk : 3 ≤ k) : endpoint k < 1 :=
  (endpoint_le_two_fifths hk).trans_lt (by norm_num)

theorem one_div_lt_endpoint {k : ℕ} (hk : 2 ≤ k) : 1 / (k : ℝ) < endpoint k := by
  have h : (2 : ℝ) ≤ k := by exact_mod_cast hk
  apply (div_lt_div_iff₀ (by linarith) (endpoint_den_pos hk)).2
  nlinarith

theorem endpoint_fixed {k : ℕ} (hk : 2 ≤ k) : branch k (endpoint k) = endpoint k := by
  have h : (2 : ℝ) ≤ k := by exact_mod_cast hk
  have hk0 : (k : ℝ) ≠ 0 := by linarith
  have hk1 : (k : ℝ) - 1 ≠ 0 := by linarith
  have hden := (endpoint_den_pos hk).ne'
  unfold branch endpoint width
  field_simp
  ring

theorem branch_mono {d : ℕ} (hd : 2 ≤ d) : Monotone (branch d) := by
  intro x y hxy
  exact add_le_add le_rfl (mul_le_mul_of_nonneg_left hxy (width_pos hd).le)

theorem width_antitone {d e : ℕ} (hd : 2 ≤ d) (hde : d ≤ e) : width e ≤ width d := by
  have hdR : (2 : ℝ) ≤ d := by exact_mod_cast hd
  have hdeR : (d : ℝ) ≤ e := by exact_mod_cast hde
  apply one_div_le_one_div_of_le
  · exact mul_pos (by linarith) (by linarith)
  · nlinarith [mul_nonneg (show 0 ≤ (e : ℝ) - d by linarith)
      (show 0 ≤ (e : ℝ) + d - 1 by linarith)]

theorem branch_antitone_digit {d e : ℕ} (hd : 2 ≤ d) (hde : d ≤ e)
    {t : ℝ} (ht : 0 ≤ t) : branch e t ≤ branch d t := by
  have hdR : (2 : ℝ) ≤ d := by exact_mod_cast hd
  have hdeR : (d : ℝ) ≤ e := by exact_mod_cast hde
  exact add_le_add (one_div_le_one_div_of_le (by linarith) hdeR)
    (mul_le_mul_of_nonneg_right (width_antitone hd hde) ht)

theorem truncation_antitone_digits (d e : ℕ → ℕ)
    (hd : ∀ i, 2 ≤ d i) (hde : ∀ i, d i ≤ e i) (n : ℕ) :
    truncation e n ≤ truncation d n := by
  induction n generalizing d e with
  | zero => simp [truncation]
  | succ n ih =>
    rw [prefix_head, prefix_head]
    change branch (e 0) (truncation (fun i => e (i + 1)) n) ≤
      branch (d 0) (truncation (fun i => d (i + 1)) n)
    apply (branch_antitone_digit (hd 0) (hde 0)
      (prefix_mem (fun i => e (i + 1)) (fun i => (hd (i + 1)).trans (hde (i + 1))) n).1).trans
    exact branch_mono (hd 0) (ih _ _ (fun i => hd (i + 1)) (fun i => hde (i + 1)))

theorem value_antitone_digits (d e : ℕ → ℕ)
    (hd : ∀ i, 2 ≤ d i) (hde : ∀ i, d i ≤ e i) : value e ≤ value d := by
  apply ciSup_le
  intro n
  exact (truncation_antitone_digits d e hd hde n).trans (prefix_le_value d hd n)

theorem value_const {k : ℕ} (hk : 2 ≤ k) : value (fun _ => k) = endpoint k := by
  have he := value_head (fun _ => k) (fun _ => hk)
  have hf := endpoint_fixed hk
  change value (fun _ => k) = branch k (value (fun _ => k)) at he
  have hw := width_le_half hk
  unfold branch at he hf
  nlinarith

theorem endpoint_antitone {d e : ℕ} (hd : 2 ≤ d) (hde : d ≤ e) :
    endpoint e ≤ endpoint d := by
  rw [← value_const hd, ← value_const (hd.trans hde)]
  exact value_antitone_digits (fun _ => d) (fun _ => e) (fun _ => hd) (fun _ => hde)

theorem endpoint_lt_top {k : ℕ} (hk : 3 ≤ k) :
    endpoint k < 1 / ((k : ℝ) - 1) := by
  rw [← digitTop (show 2 ≤ k by omega)]
  calc
    endpoint k = branch k (endpoint k) := (endpoint_fixed (by omega)).symm
    _ < 1 / (k : ℝ) + width k * 1 := by
      have hmul := mul_lt_mul_of_pos_left (endpoint_lt_one hk)
        (width_pos (d := k) (by omega))
      dsimp [branch]
      linarith
    _ = _ := by rw [mul_one]

theorem endpoint_lt_one_div {k p : ℕ} (hp : 2 ≤ p) (hpk : p < k) :
    endpoint k < 1 / (p : ℝ) := by
  have htop := endpoint_lt_top (show 3 ≤ p + 1 by omega)
  simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right] at htop
  exact (endpoint_antitone (by omega : 2 ≤ p + 1) (by omega : p + 1 ≤ k)).trans_lt htop

theorem consecutive_width_bound {e : ℕ} (he : 3 ≤ e) : width e ≤ 2 * width (e + 1) := by
  have h : (3 : ℝ) ≤ e := by exact_mod_cast he
  have he0 : (e : ℝ) ≠ 0 := by linarith
  have he1 : (e : ℝ) - 1 ≠ 0 := by linarith
  have hep : (e : ℝ) + 1 ≠ 0 := by linarith
  unfold width
  simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right]
  apply (div_le_iff₀ (mul_pos (by linarith : (0 : ℝ) < e) (by linarith : (0 : ℝ) < (e : ℝ) - 1))).2
  field_simp
  nlinarith

/-- The first-side gap is at most twice the left remaining hull.
This is uniform in both digit thresholds, including the equality case `k=3,p=2`. -/
theorem upper_gap_le_two_left {k p : ℕ} (hp : 2 ≤ p) (hpk : p < k) :
    endpoint k * width p ≤ 2 * (1 / (p : ℝ) - endpoint k) := by
  have hpR : (2 : ℝ) ≤ p := by exact_mod_cast hp
  have hp0 : (p : ℝ) ≠ 0 := by linarith
  have hp1 : (p : ℝ) - 1 ≠ 0 := by linarith
  have hbound := endpoint_antitone (by omega : 2 ≤ p + 1) (by omega : p + 1 ≤ k)
  suffices hb : endpoint (p + 1) * width p ≤ 2 * (1 / (p : ℝ) - endpoint (p + 1)) by
    calc
      _ ≤ endpoint (p + 1) * width p := mul_le_mul_of_nonneg_right hbound (width_pos hp).le
      _ ≤ _ := hb
      _ ≤ _ := by linarith
  have hden : (0 : ℝ) < ((p : ℝ) + 1) * p - 1 := by nlinarith
  have hc : (p : ℝ) * (1 + 2 * p * (p - 1)) ≤
      2 * (p - 1) * ((p + 1) * p - 1) := by
    nlinarith [mul_nonneg (show 0 ≤ (p : ℝ) - 2 by linarith)
      (show 0 ≤ 2 * (p : ℝ) - 1 by linarith)]
  have ha : endpoint (p + 1) * (1 + 2 * (p : ℝ) * (p - 1)) ≤ 2 * (p - 1) := by
    unfold endpoint
    simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right]
    rw [div_mul_eq_mul_div]
    exact (div_le_iff₀ hden).2 hc
  unfold width
  rw [mul_one_div]
  apply (div_le_iff₀ (mul_pos (by linarith : (0 : ℝ) < p)
    (by linarith : (0 : ℝ) < (p : ℝ) - 1))).2
  calc
    endpoint (p + 1) ≤ 2 * ((p : ℝ) - 1) - 2 * endpoint (p + 1) * p * (p - 1) := by
      nlinarith
    _ = (2 * (1 / (p : ℝ) - endpoint (p + 1))) * ((p : ℝ) * (p - 1)) := by
      field_simp

theorem mem_largeDigitSet {k : ℕ} (hk : 2 ≤ k) {y : ℝ} :
    y ∈ largeDigitSet k ↔ ∃ d : ℕ → ℕ, (∀ i, k ≤ d i) ∧ value d = y := by
  constructor
  · rintro ⟨d, hd, hy⟩
    exact ⟨d, hd, (value_hasSum d fun i => hk.trans (hd i)).unique hy⟩
  · rintro ⟨d, hd, rfl⟩
    exact ⟨d, hd, value_hasSum d fun i => hk.trans (hd i)⟩

theorem smallDigitSet_endpoint_bounds {k : ℕ} (hk : 2 ≤ k) {x : ℝ}
    (hx : x ∈ smallDigitSet k) : x ∈ Icc (endpoint k) 1 := by
  obtain ⟨d, hd, rfl⟩ := mem_smallDigitSet.mp hx
  constructor
  · rw [← value_const hk]
    exact value_antitone_digits d (fun _ => k) (fun i => (hd i).1) (fun i => (hd i).2)
  · exact (value_mem d fun i => (hd i).1).2

theorem largeDigitSet_endpoint_bounds {k : ℕ} (hk : 2 ≤ k) {y : ℝ}
    (hy : y ∈ largeDigitSet k) : y ∈ Ioc (0 : ℝ) (endpoint k) := by
  obtain ⟨d, hd, rfl⟩ := (mem_largeDigitSet hk).mp hy
  constructor
  · exact (value_mem d fun i => hk.trans (hd i)).1
  · rw [← value_const hk]
    exact value_antitone_digits (fun _ => k) d (fun _ => hk) hd

theorem endpoint_mem_small {k : ℕ} (hk : 2 ≤ k) : endpoint k ∈ smallDigitSet k :=
  mem_smallDigitSet.mpr ⟨fun _ => k, fun _ => ⟨hk, le_rfl⟩, value_const hk⟩

theorem endpoint_mem_large {k : ℕ} (hk : 2 ≤ k) : endpoint k ∈ largeDigitSet k :=
  (mem_largeDigitSet hk).mpr ⟨fun _ => k, fun _ => le_rfl, value_const hk⟩

/-- The exact upper inclusion retains the excluded zero tail. -/
theorem sum_subset_target {k : ℕ} (hk : 2 ≤ k) :
    smallDigitSet k + largeDigitSet k ⊆ Ioc (endpoint k) (1 + endpoint k) := by
  rintro z ⟨x, hx, y, hy, rfl⟩
  have ha := smallDigitSet_endpoint_bounds hk hx
  have hb := largeDigitSet_endpoint_bounds hk hy
  exact ⟨by linarith [ha.1, hb.1], add_le_add ha.2 hb.2⟩

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerLinked.lean` (16.1 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerBasic

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

The linked-interval geometry in section 1 of the existing
`DIRECT-REFINEMENT.md`. These steps preserve the strict positive residual;
the separate finite refinement that forces a lower-side digit is not assumed.
-/

open Set
open scoped Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

theorem lower_gap_identity {k e : ℕ} (he : 2 ≤ e) :
    1 / (e : ℝ) = branch (e + 1) (endpoint k) +
      (1 - endpoint k) * width (e + 1) := by
  have heR : (2 : ℝ) ≤ e := by exact_mod_cast he
  have he0 : (e : ℝ) ≠ 0 := by linarith
  have hep : (e : ℝ) + 1 ≠ 0 := by linarith
  unfold branch width
  simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right]
  field_simp
  ring

theorem lower_branch_ge_previous_gap {k e : ℕ} (hk : 2 ≤ k) (he : 3 ≤ e) :
    endpoint k * width e ≤ branch (e + 1) (endpoint k) := by
  have heR : (3 : ℝ) ≤ e := by exact_mod_cast he
  have hwidth : width e ≤ 1 / ((e : ℝ) + 1) := by
    apply one_div_le_one_div_of_le (by linarith)
    nlinarith [sq_nonneg ((e : ℝ) - 2)]
  have ha := endpoint_pos hk
  calc
    endpoint k * width e ≤ 1 * width e :=
      mul_le_mul_of_nonneg_right (endpoint_le_one hk) (width_pos (by omega)).le
    _ ≤ 1 / ((e : ℝ) + 1) := by simpa using hwidth
    _ ≤ branch (e + 1) (endpoint k) := by
      have hh := mul_nonneg (width_pos (d := e + 1) (by omega)).le ha.le
      simp only [branch, Nat.cast_add, Nat.cast_one]
      linarith

theorem appended_lower_gap_bound {k e : ℕ} (hk : 3 ≤ k) (he : 3 ≤ e) :
    width e * width (k + 1) ≤ width (e + 1) := by
  have hew := consecutive_width_bound he
  have hkw := width_le_half (show 2 ≤ k + 1 by omega)
  have hwe := (width_pos (d := e) (by omega)).le
  nlinarith [mul_le_mul_of_nonneg_left hkw hwe]

theorem twice_lower_gap_le_reciprocal {k e : ℕ} (hk : 2 ≤ k) (he : 3 ≤ e) :
    2 * (1 - endpoint k) * width e ≤ 1 / (e : ℝ) := by
  have heR : (3 : ℝ) ≤ e := by exact_mod_cast he
  have he0 : (e : ℝ) ≠ 0 := by linarith
  have he1 : (e : ℝ) - 1 ≠ 0 := by linarith
  have ha := endpoint_pos hk
  unfold width
  rw [mul_one_div]
  apply (div_le_iff₀ (mul_pos (by linarith : (0 : ℝ) < e)
    (by linarith : (0 : ℝ) < (e : ℝ) - 1))).2
  have hid : (1 / (e : ℝ)) * ((e : ℝ) * (e - 1)) = e - 1 := by field_simp
  rw [hid]
  linarith

/-- The digit constraints and positive prefix scales of one linked-interval state. -/
structure Frame (k : ℕ) where
  P : ℝ
  Q : ℝ
  p : ℕ
  e : ℕ
  P_pos : 0 < P
  Q_pos : 0 < Q
  p_ge_two : 2 ≤ p
  p_lt_k : p < k
  e_ge_k : k ≤ e

namespace Frame

variable {k : ℕ} (s : Frame k)

include s in
theorem k_ge_three : 3 ≤ k := by have := s.p_ge_two; have := s.p_lt_k; omega
theorem e_ge_three : 3 ≤ s.e := s.k_ge_three.trans s.e_ge_k

def upperWidth : ℝ := s.P * (1 / ((s.p : ℝ) - 1) - endpoint k)
def lowerWidth : ℝ := s.Q * branch s.e (endpoint k)
def upperGap : ℝ := s.P * endpoint k * width s.p
def lowerGap : ℝ := s.Q * (1 - endpoint k) * width (s.e + 1)
def lowerRightWidth : ℝ := s.Q * endpoint k * width s.e
def upperLeftWidth : ℝ := s.P * (1 / (s.p : ℝ) - endpoint k)
def upperRightWidth : ℝ := s.P * (1 - endpoint k) * width s.p

def Linked : Prop := s.upperGap ≤ s.lowerWidth ∧ s.lowerGap ≤ s.upperWidth
def Valid (z : ℝ) : Prop := s.Linked ∧ 0 < z ∧ z ≤ s.upperWidth + s.lowerWidth

theorem upperLeftWidth_pos : 0 < s.upperLeftWidth :=
  mul_pos s.P_pos (sub_pos.mpr (endpoint_lt_one_div s.p_ge_two s.p_lt_k))

theorem upperRightWidth_pos : 0 < s.upperRightWidth := by
  exact mul_pos (mul_pos s.P_pos (sub_pos.mpr (endpoint_lt_one s.k_ge_three)))
    (width_pos s.p_ge_two)

theorem upperGap_pos : 0 < s.upperGap :=
  mul_pos (mul_pos s.P_pos (endpoint_pos (by have := s.k_ge_three; omega)))
    (width_pos s.p_ge_two)

theorem upper_split :
    s.upperWidth = s.upperLeftWidth + s.upperGap + s.upperRightWidth := by
  dsimp [upperWidth, upperLeftWidth, upperGap, upperRightWidth]
  rw [← digitTop s.p_ge_two]
  ring

theorem lower_split : s.lowerWidth = s.Q / s.e + s.lowerRightWidth := by
  dsimp [lowerWidth, lowerRightWidth, branch]
  ring

theorem upper_gap_le_twice_left : s.upperGap ≤ 2 * s.upperLeftWidth := by
  have h := mul_le_mul_of_nonneg_left
    (upper_gap_le_two_left s.p_ge_two s.p_lt_k) s.P_pos.le
  dsimp [upperGap, upperLeftWidth]
  nlinarith

def appendUpper : Frame k where
  P := s.P * width s.p
  Q := s.Q
  p := 2
  e := s.e
  P_pos := mul_pos s.P_pos (width_pos s.p_ge_two)
  Q_pos := s.Q_pos
  p_ge_two := le_rfl
  p_lt_k := by have := s.k_ge_three; omega
  e_ge_k := s.e_ge_k

def appendLower : Frame k where
  P := s.P
  Q := s.Q * width s.e
  p := s.p
  e := k
  P_pos := s.P_pos
  Q_pos := mul_pos s.Q_pos (width_pos (by have := s.e_ge_three; omega))
  p_ge_two := s.p_ge_two
  p_lt_k := s.p_lt_k
  e_ge_k := le_rfl

def discardLower : Frame k where
  P := s.P
  Q := s.Q
  p := s.p
  e := s.e + 1
  P_pos := s.P_pos
  Q_pos := s.Q_pos
  p_ge_two := s.p_ge_two
  p_lt_k := s.p_lt_k
  e_ge_k := by have := s.e_ge_k; omega

@[simp] theorem appendUpper_upperWidth : s.appendUpper.upperWidth = s.upperRightWidth := by
  norm_num [appendUpper, upperWidth, upperRightWidth]
  ring

@[simp] theorem appendUpper_upperGap : s.appendUpper.upperGap = s.upperGap / 2 := by
  norm_num [appendUpper, upperGap, width]
  ring

@[simp] theorem appendUpper_lowerWidth : s.appendUpper.lowerWidth = s.lowerWidth := rfl
@[simp] theorem appendUpper_lowerGap : s.appendUpper.lowerGap = s.lowerGap := rfl

@[simp] theorem appendLower_upperWidth : s.appendLower.upperWidth = s.upperWidth := rfl
@[simp] theorem appendLower_upperGap : s.appendLower.upperGap = s.upperGap := rfl

@[simp] theorem appendLower_lowerWidth : s.appendLower.lowerWidth = s.lowerRightWidth := by
  dsimp [appendLower, lowerWidth, lowerRightWidth]
  rw [endpoint_fixed (by have := s.k_ge_three; omega)]
  ring

theorem appendLower_lowerGap_le : s.appendLower.lowerGap ≤ s.lowerGap := by
  have h := mul_le_mul_of_nonneg_left
    (appended_lower_gap_bound s.k_ge_three s.e_ge_three)
    (mul_pos s.Q_pos (sub_pos.mpr (endpoint_lt_one s.k_ge_three))).le
  dsimp [appendLower, lowerGap]
  nlinarith

@[simp] theorem discardLower_upperWidth : s.discardLower.upperWidth = s.upperWidth := rfl
@[simp] theorem discardLower_upperGap : s.discardLower.upperGap = s.upperGap := rfl

theorem discardLower_lowerGap_le : s.discardLower.lowerGap ≤ s.lowerGap := by
  have h := mul_le_mul_of_nonneg_left
    (width_antitone (by have := s.e_ge_three; omega : 2 ≤ s.e + 1)
      (by omega : s.e + 1 ≤ s.e + 1 + 1))
    (mul_pos s.Q_pos (sub_pos.mpr (endpoint_lt_one s.k_ge_three))).le
  exact h

theorem discardLower_width_ge : s.lowerRightWidth ≤ s.discardLower.lowerWidth := by
  have h := mul_le_mul_of_nonneg_left
    (lower_branch_ge_previous_gap (k := k) (by have := s.k_ge_three; omega) s.e_ge_three)
    s.Q_pos.le
  dsimp [lowerRightWidth, discardLower, lowerWidth]
  nlinarith

theorem lower_gap_sum : s.Q / s.e = s.discardLower.lowerWidth + s.lowerGap := by
  have h := lower_gap_identity (k := k) (show 2 ≤ s.e by have := s.e_ge_three; omega)
  dsimp [discardLower, lowerWidth, lowerGap]
  calc
    s.Q / (s.e : ℝ) = s.Q * (1 / (s.e : ℝ)) := by ring
    _ = _ := by rw [h]; ring

theorem appendLower_valid {z : ℝ} (hz : s.Valid z)
    (hchoose : s.upperGap ≤ s.lowerRightWidth) (hbranch : s.Q / s.e < z) :
    s.appendLower.Valid (z - s.Q / s.e) := by
  refine ⟨⟨?_, ?_⟩, sub_pos.mpr hbranch, ?_⟩
  · simpa using hchoose
  · exact s.appendLower_lowerGap_le.trans hz.1.2
  · simp only [appendLower_upperWidth, appendLower_lowerWidth]
    have hsum := s.lower_split
    linarith [hz.2.2]

theorem discardLower_valid {z : ℝ} (hz : s.Valid z)
    (hchoose : s.upperGap ≤ s.lowerRightWidth) (hbranch : z ≤ s.Q / s.e) :
    s.discardLower.Valid z := by
  refine ⟨⟨hchoose.trans s.discardLower_width_ge, ?_⟩, hz.2.1, ?_⟩
  · exact s.discardLower_lowerGap_le.trans hz.1.2
  · simp only [discardLower_upperWidth]
    have hsum := s.lower_gap_sum
    linarith [hz.1.2]

theorem appendUpper_valid {z : ℝ} (hz : s.Valid z)
    (hchoose : s.lowerRightWidth < s.upperGap)
    (hbranch : s.upperLeftWidth + s.upperGap < z) :
    s.appendUpper.Valid (z - (s.upperLeftWidth + s.upperGap)) := by
  have hk : 2 ≤ k := by have := s.k_ge_three; omega
  have ha := endpoint_pos hk
  have hW := sub_pos.mpr (endpoint_lt_one s.k_ge_three)
  have hscale : s.Q * width s.e < s.P * width s.p := by
    dsimp [lowerRightWidth, upperGap] at hchoose
    nlinarith
  have hlow : s.lowerGap ≤ s.Q * (1 - endpoint k) * width s.e := by
    exact mul_le_mul_of_nonneg_left
      (width_antitone (by have := s.e_ge_three; omega) (by omega : s.e ≤ s.e + 1))
      (mul_pos s.Q_pos hW).le
  have hright : s.lowerGap ≤ s.upperRightWidth := by
    dsimp [upperRightWidth]
    nlinarith [mul_lt_mul_of_pos_left hscale hW]
  refine ⟨⟨?_, ?_⟩, sub_pos.mpr hbranch, ?_⟩
  · simp only [appendUpper_upperGap, appendUpper_lowerWidth]
    linarith [hz.1.1, s.upperGap_pos]
  · simpa using hright
  · simp only [appendUpper_upperWidth, appendUpper_lowerWidth]
    linarith [hz.2.2, s.upper_split]

/-- A sufficiently large lower-digit cutoff makes its largest gap small. -/
theorem exists_small_lower_gap : ∃ e' : ℕ, s.e ≤ e' ∧
    s.Q * (1 - endpoint k) * width (e' + 1) ≤ s.upperLeftWidth := by
  obtain ⟨n, hn⟩ := exists_nat_gt (s.Q * (1 - endpoint k) / s.upperLeftWidth)
  let e' := max s.e (n + 1)
  have he : s.e ≤ e' := le_max_left _ _
  have hne : n < e' := by have := le_max_right s.e (n + 1); omega
  have he3 : 3 ≤ e' := s.e_ge_three.trans he
  have heR : (3 : ℝ) ≤ e' := by exact_mod_cast he3
  have hneR : (n : ℝ) < e' := by exact_mod_cast hne
  have hprod : s.Q * (1 - endpoint k) < (e' : ℝ) * s.upperLeftWidth :=
    (div_lt_iff₀ s.upperLeftWidth_pos).mp (hn.trans hneR)
  have hwidth : width (e' + 1) ≤ 1 / (e' : ℝ) := by
    unfold width
    simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right]
    apply one_div_le_one_div_of_le (by linarith)
    nlinarith [sq_nonneg (e' : ℝ)]
  refine ⟨e', he, ?_⟩
  calc
    s.Q * (1 - endpoint k) * width (e' + 1) ≤
        s.Q * (1 - endpoint k) * (1 / (e' : ℝ)) :=
      mul_le_mul_of_nonneg_left hwidth
        (mul_pos s.Q_pos (sub_pos.mpr (endpoint_lt_one s.k_ge_three))).le
    _ ≤ s.upperLeftWidth := by
      rw [mul_one_div]
      exact (div_le_iff₀ (by linarith : (0 : ℝ) < e')).2 (by nlinarith)

/-- The least cutoff with a small lower gap still leaves enough lower width
to bridge the old upper gap. This is the source's minimal-cutoff argument. -/
theorem exists_linked_left_cutoff : ∃ e' : ℕ, s.e ≤ e' ∧
    s.Q * (1 - endpoint k) * width (e' + 1) ≤ s.upperLeftWidth ∧
    (s.Linked → s.upperGap ≤ s.Q * branch e' (endpoint k)) := by
  let hex := s.exists_small_lower_gap
  let e' := Nat.find hex
  have he : s.e ≤ e' := (Nat.find_spec hex).1
  have hsmall := (Nat.find_spec hex).2
  refine ⟨e', he, hsmall, fun hlink => ?_⟩
  by_cases heq : e' = s.e
  · simpa [heq, lowerWidth] using hlink.1
  have hep : s.e ≤ e' - 1 := by omega
  have hepos : 0 < e' := by have := s.e_ge_three; omega
  have hprev : ¬s.Q * (1 - endpoint k) * width ((e' - 1) + 1) ≤
      s.upperLeftWidth := by
    intro h
    exact Nat.find_min hex (show e' - 1 < Nat.find hex by dsimp [e'] at *; omega) ⟨hep, h⟩
  rw [Nat.sub_add_cancel hepos] at hprev
  have hstrict := lt_of_not_ge hprev
  have he3 : 3 ≤ e' := s.e_ge_three.trans he
  have hrec := mul_le_mul_of_nonneg_left
    (twice_lower_gap_le_reciprocal (k := k) (by have := s.k_ge_three; omega) he3)
    s.Q_pos.le
  have hlast : s.Q / (e' : ℝ) ≤ s.Q * branch e' (endpoint k) := by
    have hpos := mul_nonneg
      (width_pos (d := e') (by omega)).le
      (endpoint_pos (k := k) (by have := s.k_ge_three; omega)).le
    have hh := mul_le_mul_of_nonneg_left
      (show 1 / (e' : ℝ) ≤ branch e' (endpoint k) by dsimp [branch]; linarith)
      s.Q_pos.le
    simpa [div_eq_mul_inv] using hh
  apply le_of_lt
  calc
    s.upperGap ≤ 2 * s.upperLeftWidth := s.upper_gap_le_twice_left
    _ < 2 * (s.Q * (1 - endpoint k) * width e') := by linarith
    _ ≤ s.Q / (e' : ℝ) := by convert hrec using 1 <;> ring
    _ ≤ _ := hlast

/-- Retain the left upper-digit group, normalizing a singleton digit `k`
by appending it immediately. Its relative minimum is unchanged. -/
def discardUpper (e' : ℕ) (he : s.e ≤ e') : Frame k :=
  if hp : s.p + 1 < k then
    { P := s.P, Q := s.Q, p := s.p + 1, e := e'
      P_pos := s.P_pos, Q_pos := s.Q_pos
      p_ge_two := by have := s.p_ge_two; omega
      p_lt_k := hp, e_ge_k := s.e_ge_k.trans he }
  else
    { P := s.P * width k, Q := s.Q, p := 2, e := e'
      P_pos := mul_pos s.P_pos (width_pos (by have := s.k_ge_three; omega))
      Q_pos := s.Q_pos, p_ge_two := le_rfl
      p_lt_k := by have := s.k_ge_three; omega
      e_ge_k := s.e_ge_k.trans he }

theorem discardUpper_lowerWidth (e' : ℕ) (he : s.e ≤ e') :
    (s.discardUpper e' he).lowerWidth = s.Q * branch e' (endpoint k) := by
  unfold discardUpper
  split_ifs <;> rfl

theorem discardUpper_lowerGap (e' : ℕ) (he : s.e ≤ e') :
    (s.discardUpper e' he).lowerGap =
      s.Q * (1 - endpoint k) * width (e' + 1) := by
  unfold discardUpper
  split_ifs <;> rfl

theorem discardUpper_upperWidth (e' : ℕ) (he : s.e ≤ e') :
    (s.discardUpper e' he).upperWidth = s.upperLeftWidth := by
  by_cases hp : s.p + 1 < k
  · simp [discardUpper, hp, upperWidth, upperLeftWidth]
  · have hk_eq : k = s.p + 1 := by have := s.p_lt_k; omega
    have hcast : (k : ℝ) - 1 = (s.p : ℝ) := by simp [hk_eq]
    have hd := digitTop (show 2 ≤ k by have := s.k_ge_three; omega)
    rw [hcast] at hd
    have hf := endpoint_fixed (show 2 ≤ k by have := s.k_ge_three; omega)
    dsimp [branch] at hf
    simp only [discardUpper, hp, ↓reduceDIte, upperWidth, upperLeftWidth]
    norm_num
    calc
      s.P * width k * (1 - endpoint k) =
          s.P * ((1 / (k : ℝ) + width k) -
            (1 / (k : ℝ) + width k * endpoint k)) := by ring
      _ = _ := by rw [hd, hf]; simp [one_div]

theorem discardUpper_upperGap_le (e' : ℕ) (he : s.e ≤ e') :
    (s.discardUpper e' he).upperGap ≤ s.upperGap := by
  have ha := endpoint_pos (k := k) (by have := s.k_ge_three; omega)
  by_cases hp : s.p + 1 < k
  · simp only [discardUpper, hp, ↓reduceDIte, upperGap]
    exact mul_le_mul_of_nonneg_left
      (width_antitone s.p_ge_two (by omega : s.p ≤ s.p + 1)) (mul_pos s.P_pos ha).le
  · have hw := width_antitone s.p_ge_two s.p_lt_k.le
    have hh := mul_le_mul_of_nonneg_left hw (mul_pos s.P_pos ha).le
    have hpos := mul_pos (mul_pos s.P_pos ha)
      (width_pos (d := k) (by have := s.k_ge_three; omega))
    simp only [discardUpper, hp, ↓reduceDIte, upperGap]
    have htwo : width 2 = (1 : ℝ) / 2 := by norm_num [width]
    rw [htwo]
    nlinarith

theorem exists_discardUpper_valid {z : ℝ} (hz : s.Valid z)
    (hbranch : z ≤ s.upperLeftWidth + s.upperGap) :
    ∃ e' : ℕ, ∃ he : s.e ≤ e', (s.discardUpper e' he).Valid z := by
  obtain ⟨e', he, hsmall, hlink⟩ := s.exists_linked_left_cutoff
  refine ⟨e', he, ⟨⟨?_, ?_⟩, hz.2.1, ?_⟩⟩
  · rw [s.discardUpper_lowerWidth]
    exact (s.discardUpper_upperGap_le e' he).trans (hlink hz.1)
  · rw [s.discardUpper_lowerGap, s.discardUpper_upperWidth]
    exact hsmall
  · rw [s.discardUpper_upperWidth, s.discardUpper_lowerWidth]
    linarith [hlink hz.1]

def initial (hk : 3 ≤ k) : Frame k where
  P := 1
  Q := 1
  p := 2
  e := k
  P_pos := by norm_num
  Q_pos := by norm_num
  p_ge_two := le_rfl
  p_lt_k := by omega
  e_ge_k := le_rfl

theorem initial_valid (hk : 3 ≤ k) {z : ℝ} (hz : z ∈ Ioc (0 : ℝ) 1) :
    (initial hk).Valid z := by
  have hk2 : 2 ≤ k := by omega
  have ha := endpoint_pos hk2
  have hW := sub_pos.mpr (endpoint_lt_one hk)
  have hw := width_le_half (show 2 ≤ k + 1 by omega)
  have hf := endpoint_fixed hk2
  refine ⟨⟨?_, ?_⟩, hz.1, ?_⟩
  · norm_num [initial, upperGap, lowerWidth, width, hf]
    linarith
  · norm_num [initial, lowerGap, upperWidth]
    nlinarith [mul_le_mul_of_nonneg_left hw hW.le]
  · norm_num [initial, upperWidth, lowerWidth, hf]
    exact hz.2

end Frame

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerCylinders.lean` (8.7 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerLinked

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

Actual finite-digit cylinders for the interval-refinement proof. Every cylinder
is defined using genuine infinite Lüroth series. The compactness claims here
apply only to the bounded-digit side, not to the lower-bounded-digit side.
-/

open Filter Finset Set
open scoped Topology Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

/-- The first upper digit is between `p` and `k`; every later digit is in `2..k`. -/
def upperTail (k p : ℕ) : Set ℝ :=
  {x | ∃ d, p ≤ d ∧ d ≤ k ∧ ∃ y ∈ smallDigitSet k, branch d y = x}

theorem upperTail_mono {k p q : ℕ} (hpq : p ≤ q) : upperTail k q ⊆ upperTail k p := by
  rintro x ⟨d, hqd, hdk, y, hy, rfl⟩
  exact ⟨d, hpq.trans hqd, hdk, y, hy, rfl⟩

theorem branch_subset_upperTail {k p d : ℕ} (hpd : p ≤ d) (hdk : d ≤ k) :
    branch d '' smallDigitSet k ⊆ upperTail k p := by
  rintro x ⟨y, hy, rfl⟩
  exact ⟨d, hpd, hdk, y, hy, rfl⟩

theorem upperTail_subset_small {k p : ℕ} (hp : 2 ≤ p) :
    upperTail k p ⊆ smallDigitSet k := by
  rintro x ⟨d, hpd, hdk, y, hy, rfl⟩
  exact prepend_smallDigitSet ⟨hp.trans hpd, hdk⟩ hy

theorem upperTail_of_digits {k p : ℕ} (d : ℕ → ℕ)
    (hd : ∀ i, 2 ≤ d i ∧ d i ≤ k) (hp : p ≤ d 0) : value d ∈ upperTail k p := by
  refine ⟨d 0, hp, (hd 0).2, value (fun i => d (i + 1)), ?_, ?_⟩
  · exact mem_smallDigitSet.mpr ⟨_, fun i => hd (i + 1), rfl⟩
  · exact (value_head d fun i => (hd i).1).symm

theorem upperTail_two (k : ℕ) : upperTail k 2 = smallDigitSet k := by
  apply Subset.antisymm (upperTail_subset_small le_rfl)
  intro x hx
  obtain ⟨d, hd, rfl⟩ := mem_smallDigitSet.mp hx
  exact upperTail_of_digits d hd (hd 0).1

theorem upperTail_singleton (k : ℕ) : upperTail k k = branch k '' smallDigitSet k := by
  ext x
  constructor
  · rintro ⟨d, hkd, hdk, y, hy, heq⟩
    have : d = k := by omega
    subst d
    exact ⟨y, hy, heq⟩
  · exact fun hx => branch_subset_upperTail (k := k) (p := k) (d := k) le_rfl le_rfl hx

theorem upperTail_compact {k p : ℕ} (hk : 2 ≤ k) : IsCompact (upperTail k p) := by
  have heq : upperTail k p = ⋃ d ∈ Finset.Icc p k, branch d '' smallDigitSet k := by
    ext x
    simp only [upperTail, Set.mem_ofPred_eq, mem_iUnion, Finset.mem_Icc, Set.mem_image]
    constructor
    · rintro ⟨d, hpd, hdk, y, hy, heq⟩
      exact ⟨d, ⟨hpd, hdk⟩, y, hy, heq⟩
    · rintro ⟨d, ⟨hpd, hdk⟩, y, hy, heq⟩
      exact ⟨d, hpd, hdk, y, hy, heq⟩
  rw [heq]
  exact (Finset.Icc p k).isCompact_biUnion fun d _ =>
    (smallDigitSet_compact hk).image (by unfold branch; fun_prop)

theorem endpoint_mem_upperTail {k p : ℕ} (hk : 2 ≤ k) (hpk : p ≤ k) :
    endpoint k ∈ upperTail k p :=
  ⟨k, hpk, le_rfl, endpoint k, endpoint_mem_small hk, endpoint_fixed hk⟩

theorem upperTail_bounds {k p : ℕ} (hp : 2 ≤ p) {x : ℝ}
    (hx : x ∈ upperTail k p) : x ∈ Icc (endpoint k) (1 / ((p : ℝ) - 1)) := by
  obtain ⟨d, hpd, hdk, y, hy, rfl⟩ := hx
  have hd := hp.trans hpd
  have hk := hd.trans hdk
  refine ⟨(smallDigitSet_endpoint_bounds hk (prepend_smallDigitSet ⟨hd, hdk⟩ hy)).1, ?_⟩
  calc
    branch d y ≤ branch d 1 := branch_mono hd (smallDigitSet_bounds hy).2
    _ ≤ branch p 1 := branch_antitone_digit hp hpd (by norm_num)
    _ = _ := by simpa [branch] using digitTop hp

/-- A scene records both affine prefix translations in addition to its frame. -/
structure Scene (k : ℕ) extends Frame k where
  u : ℝ
  v : ℝ

namespace Scene

variable {k : ℕ} (s : Scene k)

def upperCylinder : Set ℝ := (fun y => s.u + s.P * y) '' upperTail k s.p
def residual (x : ℝ) : ℝ := x - s.u - s.v - s.P * endpoint k
def Valid (x : ℝ) : Prop := s.toFrame.Valid (s.residual x)

theorem upperCylinder_compact : IsCompact s.upperCylinder :=
  (upperTail_compact (by have := s.toFrame.k_ge_three; omega)).image (by fun_prop)

theorem minimum_mem : s.u + s.P * endpoint k ∈ s.upperCylinder := by
  exact ⟨endpoint k, endpoint_mem_upperTail
    (by have := s.toFrame.k_ge_three; omega) s.p_lt_k.le, rfl⟩

theorem upperCylinder_bounds {y : ℝ} (hy : y ∈ s.upperCylinder) :
    y ∈ Icc (s.u + s.P * endpoint k)
      (s.u + s.P * endpoint k + s.toFrame.upperWidth) := by
  obtain ⟨a, ha, rfl⟩ := hy
  have hb := upperTail_bounds s.p_ge_two ha
  have hmin := mul_le_mul_of_nonneg_left hb.1 s.P_pos.le
  have hmax := mul_le_mul_of_nonneg_left hb.2 s.P_pos.le
  dsimp [Frame.upperWidth]
  constructor <;> nlinarith

def appendUpper : Scene k where
  toFrame := s.toFrame.appendUpper
  u := s.u + s.P / s.p
  v := s.v

def appendLower : Scene k where
  toFrame := s.toFrame.appendLower
  u := s.u
  v := s.v + s.Q / s.e

def discardLower : Scene k where
  toFrame := s.toFrame.discardLower
  u := s.u
  v := s.v

def discardUpper (e' : ℕ) (he : s.e ≤ e') : Scene k where
  toFrame := s.toFrame.discardUpper e' he
  u := if s.p + 1 < k then s.u else s.u + s.P / k
  v := s.v

theorem appendUpper_residual (x : ℝ) :
    s.appendUpper.residual x = s.residual x -
      (s.toFrame.upperLeftWidth + s.toFrame.upperGap) := by
  dsimp [appendUpper, residual, Frame.appendUpper, Frame.upperLeftWidth, Frame.upperGap]
  ring

theorem appendLower_residual (x : ℝ) :
    s.appendLower.residual x = s.residual x - s.Q / s.e := by
  dsimp [appendLower, residual, Frame.appendLower]
  ring

theorem discardLower_residual (x : ℝ) : s.discardLower.residual x = s.residual x := rfl

theorem discardUpper_residual (e' : ℕ) (he : s.e ≤ e') (x : ℝ) :
    (s.discardUpper e' he).residual x = s.residual x := by
  by_cases hp : s.p + 1 < k
  · simp [discardUpper, Frame.discardUpper, hp, residual]
  · have hf := endpoint_fixed (show 2 ≤ k by have := s.toFrame.k_ge_three; omega)
    dsimp [branch] at hf
    simp only [discardUpper, Frame.discardUpper, hp, ↓reduceDIte, ↓reduceIte, residual]
    have hm := congrArg (fun a : ℝ => s.P * a) hf
    simp only [div_eq_mul_inv, one_mul] at hm ⊢
    nlinarith

theorem appendUpper_subset : s.appendUpper.upperCylinder ⊆ s.upperCylinder := by
  rintro x ⟨y, hy, rfl⟩
  have hy' : y ∈ smallDigitSet k := by simpa [appendUpper, Frame.appendUpper, upperTail_two] using hy
  refine ⟨branch s.p y, branch_subset_upperTail le_rfl s.p_lt_k.le ⟨y, hy', rfl⟩, ?_⟩
  dsimp [appendUpper, Frame.appendUpper, branch]
  ring

theorem appendLower_upperCylinder : s.appendLower.upperCylinder = s.upperCylinder := rfl
theorem discardLower_upperCylinder : s.discardLower.upperCylinder = s.upperCylinder := rfl

theorem discardUpper_subset (e' : ℕ) (he : s.e ≤ e') :
    (s.discardUpper e' he).upperCylinder ⊆ s.upperCylinder := by
  by_cases hp : s.p + 1 < k
  · rintro x ⟨y, hy, rfl⟩
    refine ⟨y, ?_, ?_⟩
    · apply upperTail_mono (by omega : s.p ≤ s.p + 1)
      simpa [discardUpper, Frame.discardUpper, hp] using hy
    · simp [discardUpper, Frame.discardUpper, hp]
  · rintro x ⟨y, hy, rfl⟩
    have hy' : y ∈ smallDigitSet k := by
      simpa [discardUpper, Frame.discardUpper, hp, upperTail_two] using hy
    refine ⟨branch k y, branch_subset_upperTail s.p_lt_k.le le_rfl ⟨y, hy', rfl⟩, ?_⟩
    simp only [discardUpper, Frame.discardUpper, hp, ↓reduceDIte, ↓reduceIte, branch]
    ring

theorem appendUpper_valid {x : ℝ} (hx : s.Valid x)
    (hchoose : s.toFrame.lowerRightWidth < s.toFrame.upperGap)
    (hbranch : s.toFrame.upperLeftWidth + s.toFrame.upperGap < s.residual x) :
    s.appendUpper.Valid x := by
  change s.toFrame.appendUpper.Valid (s.appendUpper.residual x)
  rw [s.appendUpper_residual]
  exact s.toFrame.appendUpper_valid hx hchoose hbranch

theorem appendLower_valid {x : ℝ} (hx : s.Valid x)
    (hchoose : s.toFrame.upperGap ≤ s.toFrame.lowerRightWidth)
    (hbranch : s.Q / s.e < s.residual x) : s.appendLower.Valid x := by
  change s.toFrame.appendLower.Valid (s.appendLower.residual x)
  rw [s.appendLower_residual]
  exact s.toFrame.appendLower_valid hx hchoose hbranch

theorem discardLower_valid {x : ℝ} (hx : s.Valid x)
    (hchoose : s.toFrame.upperGap ≤ s.toFrame.lowerRightWidth)
    (hbranch : s.residual x ≤ s.Q / s.e) : s.discardLower.Valid x :=
  s.toFrame.discardLower_valid hx hchoose hbranch

theorem exists_discardUpper_valid {x : ℝ} (hx : s.Valid x)
    (hbranch : s.residual x ≤ s.toFrame.upperLeftWidth + s.toFrame.upperGap) :
    ∃ e' : ℕ, ∃ he : s.e ≤ e', (s.discardUpper e' he).Valid x := by
  obtain ⟨e', he, h⟩ := s.toFrame.exists_discardUpper_valid hx hbranch
  refine ⟨e', he, ?_⟩
  change (s.toFrame.discardUpper e' he).Valid ((s.discardUpper e' he).residual x)
  rwa [s.discardUpper_residual]

end Scene

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerMoves.lean` (10.4 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerCylinders

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

Finite refinement to the next appended digit. Group cuts are accelerated to
their first stopping cutoff, retaining the exact positive-target invariant.
This section does not yet force the appended digit to occur on the lower side.
-/

open Set

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

theorem exists_scaled_width_lt {C L : ℝ} (hC : 0 ≤ C) (hL : 0 < L) (e : ℕ) :
    ∃ d : ℕ, e ≤ d ∧ 2 ≤ d ∧ C * width d < L := by
  obtain ⟨n, hn⟩ := exists_nat_gt (C / L)
  let d := max e (n + 2)
  have hnlt : n < d := by have := le_max_right e (n + 2); omega
  have hd2 : 2 ≤ d := by have := le_max_right e (n + 2); omega
  have hdR : (2 : ℝ) ≤ d := by exact_mod_cast hd2
  have hnR : (n : ℝ) < d := by exact_mod_cast hnlt
  have hprod := (div_lt_iff₀ hL).mp (hn.trans hnR)
  have hwidth : width d ≤ 1 / (d : ℝ) := by
    apply one_div_le_one_div_of_le (by linarith)
    nlinarith [mul_nonneg (show 0 ≤ (d : ℝ) by linarith)
      (show 0 ≤ (d : ℝ) - 2 by linarith)]
  refine ⟨d, le_max_left _ _, hd2, ?_⟩
  calc
    C * width d ≤ C * (1 / (d : ℝ)) := mul_le_mul_of_nonneg_left hwidth hC
    _ < L := by rw [mul_one_div]; exact (div_lt_iff₀ (by linarith)).2 (by nlinarith)

namespace Scene

variable {k : ℕ}

/-- Discarding initial digit groups changes neither prefix translation nor scale. -/
structure Cut (s t : Scene k) : Prop where
  scaleUpper : t.P = s.P
  scaleLower : t.Q = s.Q
  offsetUpper : t.u = s.u
  offsetLower : t.v = s.v
  upperCutoff : s.p ≤ t.p
  lowerCutoff : s.e ≤ t.e
  cylinder : t.upperCylinder ⊆ s.upperCylinder

theorem Cut.refl (s : Scene k) : Cut s s :=
  ⟨rfl, rfl, rfl, rfl, le_rfl, le_rfl, Subset.rfl⟩

theorem Cut.trans {s t u : Scene k} (hst : Cut s t) (htu : Cut t u) : Cut s u :=
  ⟨htu.scaleUpper.trans hst.scaleUpper, htu.scaleLower.trans hst.scaleLower,
    htu.offsetUpper.trans hst.offsetUpper, htu.offsetLower.trans hst.offsetLower,
    hst.upperCutoff.trans htu.upperCutoff, hst.lowerCutoff.trans htu.lowerCutoff,
    htu.cylinder.trans hst.cylinder⟩

theorem Cut.residual_eq {s t : Scene k} (h : Cut s t) (x : ℝ) :
    t.residual x = s.residual x := by
  simp only [residual, h.scaleUpper, h.offsetUpper, h.offsetLower]

/-- Exactly one upper digit is appended, after finitely many group cuts. -/
def UpperMove (s t : Scene k) : Prop := ∃ d : ℕ,
  s.p ≤ d ∧ d ≤ k ∧ t.P = s.P * width d ∧ t.u = s.u + s.P / d ∧
  t.Q = s.Q ∧ t.v = s.v ∧ t.p = 2 ∧ s.e ≤ t.e ∧
  t.upperCylinder ⊆ s.upperCylinder

/-- Exactly one lower digit is appended, after finitely many group cuts. -/
def LowerMove (s t : Scene k) : Prop := ∃ d : ℕ,
  s.e ≤ d ∧ t.Q = s.Q * width d ∧ t.v = s.v + s.Q / d ∧ t.e = k ∧
  t.P = s.P ∧ t.u = s.u ∧ s.p ≤ t.p ∧
  t.upperCylinder ⊆ s.upperCylinder

theorem UpperMove.after_cut {s t u : Scene k} (hst : Cut s t) (htu : UpperMove t u) :
    UpperMove s u := by
  obtain ⟨d, hpd, hdk, hP, hu, hQ, hv, hp, he, hc⟩ := htu
  refine ⟨d, hst.upperCutoff.trans hpd, hdk, ?_, ?_, hQ.trans hst.scaleLower,
    hv.trans hst.offsetLower, hp, hst.lowerCutoff.trans he, hc.trans hst.cylinder⟩
  · simpa [hst.scaleUpper] using hP
  · simpa [hst.scaleUpper, hst.offsetUpper] using hu

theorem LowerMove.after_cut {s t u : Scene k} (hst : Cut s t) (htu : LowerMove t u) :
    LowerMove s u := by
  obtain ⟨d, hed, hQ, hv, he, hP, hu, hp, hc⟩ := htu
  refine ⟨d, hst.lowerCutoff.trans hed, ?_, ?_, he, hP.trans hst.scaleUpper,
    hu.trans hst.offsetUpper, hst.upperCutoff.trans hp, hc.trans hst.cylinder⟩
  · simpa [hst.scaleLower] using hQ
  · simpa [hst.scaleLower, hst.offsetLower] using hv

theorem appendUpper_move (s : Scene k) : UpperMove s s.appendUpper :=
  ⟨s.p, le_rfl, s.p_lt_k.le, rfl, rfl, rfl, rfl, rfl, le_rfl, s.appendUpper_subset⟩

theorem appendLower_move (s : Scene k) : LowerMove s s.appendLower :=
  ⟨s.e, le_rfl, rfl, rfl, rfl, rfl, rfl, le_rfl, Subset.rfl⟩

theorem discardUpper_cut (s : Scene k) (e' : ℕ) (he : s.e ≤ e')
    (hp : s.p + 1 < k) : Cut s (s.discardUpper e' he) := by
  refine ⟨?_, ?_, ?_, ?_, ?_, ?_, s.discardUpper_subset e' he⟩ <;>
    simp [discardUpper, Frame.discardUpper, hp, he]

theorem discardUpper_move (s : Scene k) (e' : ℕ) (he : s.e ≤ e')
    (hp : ¬s.p + 1 < k) : UpperMove s (s.discardUpper e' he) := by
  refine ⟨k, s.p_lt_k.le, le_rfl, ?_, ?_, ?_, ?_, ?_, ?_, s.discardUpper_subset e' he⟩ <;>
    simp [discardUpper, Frame.discardUpper, hp, he]

def raiseLower (s : Scene k) (e' : ℕ) (he : s.e ≤ e') : Scene k where
  toFrame := { s.toFrame with e := e', e_ge_k := s.e_ge_k.trans he }
  u := s.u
  v := s.v

theorem raiseLower_cut (s : Scene k) (e' : ℕ) (he : s.e ≤ e') :
    Cut s (s.raiseLower e' he) :=
  ⟨rfl, rfl, rfl, rfl, le_rfl, he, Subset.rfl⟩

theorem raiseLower_self (s : Scene k) : s.raiseLower s.e le_rfl = s := by
  cases s
  rfl

theorem raiseLower_valid_of_previous (s : Scene k) {x : ℝ} (hx : s.Valid x)
    (d : ℕ) (hed : s.e < d)
    (hg : s.toFrame.upperGap ≤ s.Q * endpoint k * width (d - 1))
    (hz : s.residual x ≤ s.Q / (d - 1 : ℕ)) :
    (s.raiseLower d hed.le).Valid x := by
  have he3 := s.toFrame.e_ge_three
  have hprev3 : 3 ≤ d - 1 := by omega
  have hd1 : 1 ≤ d := by omega
  have ha := endpoint_pos (k := k) (by have := s.toFrame.k_ge_three; omega)
  have hW := sub_pos.mpr (endpoint_lt_one s.toFrame.k_ge_three)
  have hgwidth := lower_branch_ge_previous_gap (k := k)
    (by have := s.toFrame.k_ge_three; omega) hprev3
  rw [Nat.sub_add_cancel hd1] at hgwidth
  have hgwidthQ := mul_le_mul_of_nonneg_left hgwidth s.Q_pos.le
  have hgap := mul_le_mul_of_nonneg_left
    (width_antitone (by omega : 2 ≤ s.e + 1) (by omega : s.e + 1 ≤ d + 1))
    (mul_pos s.Q_pos hW).le
  have hprevGap := mul_le_mul_of_nonneg_left
    (width_antitone (by omega : 2 ≤ s.e + 1) (by omega : s.e + 1 ≤ d))
    (mul_pos s.Q_pos hW).le
  have hid := lower_gap_identity (k := k) (show 2 ≤ d - 1 by omega)
  rw [Nat.sub_add_cancel hd1] at hid
  have hscaled := congrArg (fun a : ℝ => s.Q * a) hid
  change _ ∧ 0 < s.residual x ∧ s.residual x ≤
    s.toFrame.upperWidth + s.Q * branch d (endpoint k)
  refine ⟨⟨?_, ?_⟩, hx.2.1, ?_⟩
  · change s.toFrame.upperGap ≤ s.Q * branch d (endpoint k)
    nlinarith
  · change s.Q * (1 - endpoint k) * width (d + 1) ≤ s.toFrame.upperWidth
    exact hgap.trans hx.1.2
  · have hlink := hx.1.2
    dsimp [Frame.lowerGap] at hlink
    simp only [div_eq_mul_inv, one_mul] at hz hscaled
    nlinarith

/-- The lower-digit cuts stop at a valid state that can append a lower digit
or at a valid state where the upper refinement rule applies. -/
theorem exists_lower_phase (s : Scene k) {x : ℝ} (hx : s.Valid x) :
    ∃ t : Scene k, Cut s t ∧ t.Valid x ∧
      (t.toFrame.lowerRightWidth < t.toFrame.upperGap ∨
        ∃ u : Scene k, LowerMove t u ∧ u.Valid x) := by
  have ha := endpoint_pos (k := k) (by have := s.toFrame.k_ge_three; omega)
  obtain ⟨D, heD, _, hD⟩ := exists_scaled_width_lt (mul_pos s.Q_pos ha).le
    s.toFrame.upperGap_pos s.e
  have hex : ∃ d : ℕ, s.e ≤ d ∧
      (s.Q / d < s.residual x ∨ s.Q * endpoint k * width d < s.toFrame.upperGap) :=
    ⟨D, heD, Or.inr hD⟩
  let d := Nat.find hex
  have hed : s.e ≤ d := (Nat.find_spec hex).1
  have hstop := (Nat.find_spec hex).2
  let t := s.raiseLower d hed
  have ht : t.Valid x := by
    by_cases hd : d = s.e
    · simpa [t, hd, raiseLower_self] using hx
    · have hed' : s.e < d := by omega
      have hpred : s.e ≤ d - 1 := by omega
      have hmin := Nat.find_min hex (show d - 1 < Nat.find hex by
        have := s.toFrame.e_ge_three
        dsimp [d] at *
        omega)
      have hz : s.residual x ≤ s.Q / (d - 1 : ℕ) :=
        le_of_not_gt fun h => hmin ⟨hpred, Or.inl h⟩
      have hg : s.toFrame.upperGap ≤ s.Q * endpoint k * width (d - 1) :=
        le_of_not_gt fun h => hmin ⟨hpred, Or.inr h⟩
      exact s.raiseLower_valid_of_previous hx d hed' hg hz
  refine ⟨t, s.raiseLower_cut d hed, ht, ?_⟩
  by_cases hchoose : t.toFrame.upperGap ≤ t.toFrame.lowerRightWidth
  · right
    have hbranch : t.Q / t.e < t.residual x := by
      rcases hstop with h | h
      · exact h
      · have hc : s.toFrame.upperGap ≤ s.Q * endpoint k * width d := hchoose
        exact False.elim (not_lt_of_ge hc h)
    exact ⟨t.appendLower, t.appendLower_move, t.appendLower_valid ht hchoose hbranch⟩
  · exact Or.inl (lt_of_not_ge hchoose)

/-- Every linked positive state admits a finite valid refinement that appends
one digit on one of the two sides. No infinite or zero-tail conclusion is used. -/
theorem exists_move (s : Scene k) {x : ℝ} (hx : s.Valid x) :
    ∃ t : Scene k, t.Valid x ∧ (UpperMove s t ∨ LowerMove s t) := by
  suffices h : ∀ n : ℕ, ∀ s : Scene k, k - s.p ≤ n → s.Valid x →
      ∃ t : Scene k, t.Valid x ∧ (UpperMove s t ∨ LowerMove s t) from
    h (k - s.p) s le_rfl hx
  intro n
  induction n with
  | zero =>
    intro s hn _
    have := s.p_lt_k
    omega
  | succ n ih =>
    intro s hn hx
    obtain ⟨t, hst, ht, hphase⟩ := s.exists_lower_phase hx
    rcases hphase with hchoose | ⟨u, hmove, hu⟩
    · by_cases hbranch : t.toFrame.upperLeftWidth + t.toFrame.upperGap < t.residual x
      · exact ⟨t.appendUpper, t.appendUpper_valid ht hchoose hbranch,
          Or.inl (UpperMove.after_cut hst t.appendUpper_move)⟩
      · obtain ⟨e', he, hu⟩ := t.exists_discardUpper_valid ht (le_of_not_gt hbranch)
        by_cases hp : t.p + 1 < k
        · have hcut := hst.trans (t.discardUpper_cut e' he hp)
          have hpnext : (t.discardUpper e' he).p = t.p + 1 := by
            simp [discardUpper, Frame.discardUpper, hp]
          have hn' : k - (t.discardUpper e' he).p ≤ n := by
            rw [hpnext]
            have := hst.upperCutoff
            have := t.p_lt_k
            omega
          obtain ⟨v, hv, hmove⟩ := ih _ hn' hu
          refine ⟨v, hv, ?_⟩
          rcases hmove with hmove | hmove
          · exact Or.inl (UpperMove.after_cut hcut hmove)
          · exact Or.inr (LowerMove.after_cut hcut hmove)
        · exact ⟨t.discardUpper e' he, hu,
            Or.inl (UpperMove.after_cut hst (t.discardUpper_move e' he hp))⟩
    · exact ⟨u, hu, Or.inr (LowerMove.after_cut hst hmove)⟩

end Scene

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerOrbit.lean` (11.1 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerMoves

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

An orbit of genuine upper digits has a geometric prefix scale. If every
scene remains linked, its lower width also tends to zero. The resulting
actual digit expansion cannot have an eventually constant maximal tail.
-/

open Set Finset Filter Topology

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

namespace Frame

variable {k : ℕ} (s : Frame k)

theorem upperWidth_le_scale : s.upperWidth ≤ s.P := by
  have hp : (2 : ℝ) ≤ s.p := by exact_mod_cast s.p_ge_two
  have hrec : 1 / ((s.p : ℝ) - 1) ≤ 1 := by
    simpa using one_div_le_one_div_of_le (by norm_num : (0 : ℝ) < 1)
      (show 1 ≤ (s.p : ℝ) - 1 by linarith)
  have ha := endpoint_pos (k := k) (by have := s.k_ge_three; omega)
  dsimp [upperWidth]
  have hP := s.P_pos
  nlinarith [mul_le_mul_of_nonneg_left hrec s.P_pos.le]

theorem lowerWidth_pos : 0 < s.lowerWidth := by
  have he : (0 : ℝ) < s.e := by exact_mod_cast (show 0 < s.e by
    have := s.e_ge_three
    omega)
  have ha := endpoint_pos (k := k) (by have := s.k_ge_three; omega)
  have hw := width_pos (d := s.e) (by have := s.e_ge_three; omega)
  exact mul_pos s.Q_pos (by dsimp [branch]; positivity)

theorem lowerWidth_le_scale : s.lowerWidth ≤ s.Q := by
  have he : (2 : ℝ) ≤ s.e := by exact_mod_cast (show 2 ≤ s.e by
    have := s.e_ge_three
    omega)
  have htop : branch s.e (endpoint k) ≤ 1 / ((s.e : ℝ) - 1) := by
    have h := branch_mono (d := s.e) (by have := s.e_ge_three; omega)
      (endpoint_le_one (k := k) (by have := s.k_ge_three; omega))
    exact h.trans_eq (by
      simpa [branch] using digitTop (show 2 ≤ s.e by have := s.e_ge_three; omega))
  have hrec : 1 / ((s.e : ℝ) - 1) ≤ 1 := by
    simpa using one_div_le_one_div_of_le (by norm_num : (0 : ℝ) < 1)
      (show 1 ≤ (s.e : ℝ) - 1 by linarith)
  exact (mul_le_mul_of_nonneg_left (htop.trans hrec) s.Q_pos.le).trans_eq (mul_one s.Q)

theorem lowerWidth_square_bound (h : s.Linked) :
    s.lowerWidth ^ 2 * (1 - endpoint k) ≤ 3 * s.Q * s.P := by
  have he : (3 : ℝ) ≤ s.e := by exact_mod_cast s.e_ge_three
  have hW : 0 < 1 - endpoint k := sub_pos.mpr (endpoint_lt_one s.k_ge_three)
  have htop : branch s.e (endpoint k) ≤ 1 / ((s.e : ℝ) - 1) := by
    have h := branch_mono (d := s.e) (by have := s.e_ge_three; omega)
      (endpoint_le_one (k := k) (by have := s.k_ge_three; omega))
    exact h.trans_eq (by
      simpa [branch] using digitTop (show 2 ≤ s.e by have := s.e_ge_three; omega))
  have hb : 0 ≤ branch s.e (endpoint k) := (mul_pos_iff_of_pos_left s.Q_pos).mp
    s.lowerWidth_pos |>.le
  have hrec : (1 / ((s.e : ℝ) - 1)) ^ 2 ≤ 3 * width (s.e + 1) := by
    have hden : 0 < (s.e : ℝ) * ((s.e : ℝ) + 1) := by positivity
    have hsq : 0 < ((s.e : ℝ) - 1) ^ 2 := sq_pos_of_pos (by linarith)
    have hpoly : (s.e : ℝ) * ((s.e : ℝ) + 1) ≤
        3 * ((s.e : ℝ) - 1) ^ 2 := by
      nlinarith [mul_nonneg (show 0 ≤ (s.e : ℝ) - 3 by linarith)
        (show 0 ≤ 2 * (s.e : ℝ) - 1 by linarith)]
    calc
      _ = 1 / (((s.e : ℝ) - 1) ^ 2) := by rw [one_div_pow]
      _ ≤ 3 / ((s.e : ℝ) * ((s.e : ℝ) + 1)) :=
        (div_le_div_iff₀ hsq hden).2 (by nlinarith)
      _ = _ := by
        simp only [width, Nat.cast_add, Nat.cast_one, add_sub_cancel_right, mul_one_div]
        rw [mul_comm ((s.e : ℝ) + 1)]
  have hs : (branch s.e (endpoint k)) ^ 2 ≤ 3 * width (s.e + 1) := by
    nlinarith
  have hscaled := mul_le_mul_of_nonneg_left hs
    (mul_nonneg (sq_nonneg s.Q) hW.le)
  have hQ := s.Q_pos
  have hgap := mul_le_mul_of_nonneg_left h.2 (show 0 ≤ 3 * s.Q by positivity)
  have hupper := mul_le_mul_of_nonneg_left s.upperWidth_le_scale
    (show 0 ≤ 3 * s.Q by positivity)
  dsimp [lowerWidth, lowerGap] at *
  nlinarith

end Frame

namespace Scene

variable {k : ℕ}

/-- One actual lower digit has been appended; the upper cylinder may shrink. -/
def AdvanceLower (s t : Scene k) : Prop := ∃ d : ℕ,
  s.e ≤ d ∧ t.Q = s.Q * width d ∧ t.v = s.v + s.Q / d ∧ t.e = k ∧
  t.upperCylinder ⊆ s.upperCylinder

def CanAdvance (s : Scene k) (x : ℝ) : Prop :=
  ∃ t : Scene k, t.Valid x ∧ AdvanceLower s t

theorem LowerMove.advance {s t : Scene k} (h : LowerMove s t) : AdvanceLower s t := by
  obtain ⟨d, hd, hQ, hv, he, _, _, _, hc⟩ := h
  exact ⟨d, hd, hQ, hv, he, hc⟩

theorem AdvanceLower.after_upper {s t u : Scene k} (hst : UpperMove s t)
    (htu : AdvanceLower t u) : AdvanceLower s u := by
  obtain ⟨_, _, _, _, _, hQ, hv, _, he, hc⟩ := hst
  obtain ⟨d, hd, hQ', hv', he', hc'⟩ := htu
  refine ⟨d, he.trans hd, ?_, ?_, he', hc'.trans hc⟩
  · simpa [hQ] using hQ'
  · simpa [hQ, hv] using hv'

theorem exists_blocked_upper {s : Scene k} {x : ℝ} (hs : s.Valid x)
    (hb : ¬s.CanAdvance x) :
    ∃ t : Scene k, t.Valid x ∧ ¬t.CanAdvance x ∧ UpperMove s t := by
  obtain ⟨t, ht, hm⟩ := s.exists_move hs
  rcases hm with hm | hm
  · refine ⟨t, ht, ?_, hm⟩
    rintro ⟨u, hu, htu⟩
    exact hb ⟨u, hu, htu.after_upper hm⟩
  · exact False.elim (hb ⟨t, ht, hm.advance⟩)

/-- An infinite orbit of actual upper digits, with valid linked states. -/
structure UpperOrbit (s : Scene k) (x : ℝ) where
  state : ℕ → Scene k
  initial : state 0 = s
  valid : ∀ n, (state n).Valid x
  step : ∀ n, UpperMove (state n) (state (n + 1))

namespace UpperOrbit

variable {s : Scene k} {x : ℝ} (o : UpperOrbit s x)

def digit (n : ℕ) : ℕ := Classical.choose (o.step n)

theorem digit_spec (n : ℕ) :
    (o.state n).p ≤ o.digit n ∧ o.digit n ≤ k ∧
    (o.state (n + 1)).P = (o.state n).P * width (o.digit n) ∧
    (o.state (n + 1)).u = (o.state n).u + (o.state n).P / o.digit n ∧
    (o.state (n + 1)).Q = (o.state n).Q ∧
    (o.state (n + 1)).v = (o.state n).v ∧
    (o.state (n + 1)).p = 2 ∧ (o.state n).e ≤ (o.state (n + 1)).e ∧
    (o.state (n + 1)).upperCylinder ⊆ (o.state n).upperCylinder :=
  Classical.choose_spec (o.step n)

theorem digit_bounds (n : ℕ) : 2 ≤ o.digit n ∧ o.digit n ≤ k :=
  ⟨(o.state n).p_ge_two.trans (o.digit_spec n).1, (o.digit_spec n).2.1⟩

theorem scale_eq (n : ℕ) :
    (o.state n).P = s.P * ∏ j ∈ range n, width (o.digit j) := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => rw [(o.digit_spec n).2.2.1, ih, prod_range_succ]; ring

theorem offset_eq (n : ℕ) : (o.state n).u = s.u + s.P * truncation o.digit n := by
  induction n with
  | zero => simp [o.initial, truncation]
  | succ n ih =>
    rw [(o.digit_spec n).2.2.2.1, ih, o.scale_eq n, prefix_succ]
    ring

theorem lower_scale_eq (n : ℕ) : (o.state n).Q = s.Q := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => exact (o.digit_spec n).2.2.2.2.1.trans ih

theorem lower_offset_eq (n : ℕ) : (o.state n).v = s.v := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => exact (o.digit_spec n).2.2.2.2.2.1.trans ih

theorem cylinder_subset (n : ℕ) : (o.state n).upperCylinder ⊆ s.upperCylinder := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => exact (o.digit_spec n).2.2.2.2.2.2.2.2.trans ih

theorem scale_tendsto : Tendsto (fun n => (o.state n).P) atTop (𝓝 0) := by
  have hlim := (tendsto_pow_atTop_nhds_zero_of_lt_one
    (by norm_num : (0 : ℝ) ≤ 1 / 2) (by norm_num : (1 / 2 : ℝ) < 1)).const_mul s.P
  simp only [mul_zero] at hlim
  refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds hlim
    (fun n => (o.state n).P_pos.le) (fun n => ?_)
  rw [o.scale_eq]
  exact mul_le_mul_of_nonneg_left (scale_le o.digit (fun i => (o.digit_bounds i).1) n)
    s.P_pos.le

theorem offset_tendsto :
    Tendsto (fun n => (o.state n).u) atTop (𝓝 (s.u + s.P * value o.digit)) := by
  simpa only [o.offset_eq] using
    ((tendsto_prefix o.digit (fun i => (o.digit_bounds i).1)).const_mul s.P).const_add s.u

theorem lowerWidth_tendsto :
    Tendsto (fun n => (o.state n).toFrame.lowerWidth) atTop (𝓝 0) := by
  have hW : 0 < 1 - endpoint k := sub_pos.mpr (endpoint_lt_one s.toFrame.k_ge_three)
  refine tendsto_order.2 ⟨fun a ha => Eventually.of_forall (fun n =>
    ha.trans_le (o.state n).toFrame.lowerWidth_pos.le), ?_⟩
  intro b hb
  have hQ := s.Q_pos
  have hε : 0 < b ^ 2 * (1 - endpoint k) / (3 * s.Q) := by positivity
  filter_upwards [(tendsto_order.1 o.scale_tendsto).2 _ hε] with n hn
  have hbound := (o.state n).toFrame.lowerWidth_square_bound (o.valid n).1
  rw [o.lower_scale_eq] at hbound
  have hsmall := (lt_div_iff₀ (show 0 < 3 * s.Q by positivity)).1 hn
  by_contra h
  have hle : b ≤ (o.state n).toFrame.lowerWidth := le_of_not_gt h
  have hsq : b ^ 2 ≤ (o.state n).toFrame.lowerWidth ^ 2 := by nlinarith
  have := mul_le_mul_of_nonneg_right hsq hW.le
  nlinarith

theorem residual_tendsto : Tendsto (fun n => (o.state n).residual x) atTop (𝓝 0) := by
  have hlim := o.scale_tendsto.add o.lowerWidth_tendsto
  simp only [zero_add] at hlim
  refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds hlim
    (fun n => (o.valid n).2.1.le) (fun n => ?_)
  exact (o.valid n).2.2.trans (add_le_add (o.state n).toFrame.upperWidth_le_scale le_rfl)

theorem value_identity : x = s.u + s.v + s.P * value o.digit := by
  have hv : Tendsto (fun n => (o.state n).v) atTop (𝓝 s.v) := by
    simpa only [o.lower_offset_eq] using tendsto_const_nhds (x := s.v)
  have h := ((tendsto_const_nhds (x := x)).sub o.offset_tendsto).sub hv
  have h' := h.sub (o.scale_tendsto.mul_const (endpoint k))
  have heq := tendsto_nhds_unique o.residual_tendsto h'
  simp only [zero_mul, sub_zero] at heq
  linarith

theorem tail_identity (n : ℕ) :
    x - (o.state n).u - s.v =
      (o.state n).P * value (fun i => o.digit (n + i)) := by
  have hv := o.value_identity
  rw [value_truncation o.digit (fun i => (o.digit_bounds i).1) n] at hv
  rw [o.offset_eq, o.scale_eq]
  nlinarith

theorem nonmax_arbitrarily_late (N : ℕ) : ∃ n, N ≤ n ∧ o.digit n < k := by
  by_contra h
  push Not at h
  have hd : (fun i => o.digit (N + i)) = fun _ => k := by
    funext i
    exact le_antisymm (o.digit_bounds _).2 (h _ (by omega))
  have ht := o.tail_identity N
  rw [hd, value_const (show 2 ≤ k by have := s.toFrame.k_ge_three; omega)] at ht
  have hp := (o.valid N).2.1
  rw [residual, o.lower_offset_eq] at hp
  linarith

end UpperOrbit

def Blocked (k : ℕ) (x : ℝ) := {s : Scene k // s.Valid x ∧ ¬s.CanAdvance x}

def blockedNext {x : ℝ} (s : Blocked k x) : Blocked k x :=
  ⟨Classical.choose (exists_blocked_upper s.property.1 s.property.2),
    (Classical.choose_spec (exists_blocked_upper s.property.1 s.property.2)).1,
    (Classical.choose_spec (exists_blocked_upper s.property.1 s.property.2)).2.1⟩

theorem blockedNext_move {x : ℝ} (s : Blocked k x) :
    UpperMove s.val (blockedNext s).val :=
  (Classical.choose_spec (exists_blocked_upper s.property.1 s.property.2)).2.2

def blockedStates {x : ℝ} (s : Blocked k x) : ℕ → Blocked k x
  | 0 => s
  | n + 1 => blockedNext (blockedStates s n)

def blockedOrbit {x : ℝ} (s : Blocked k x) : UpperOrbit s.val x where
  state n := (blockedStates s n).val
  initial := rfl
  valid n := (blockedStates s n).property.1
  step n := blockedNext_move (blockedStates s n)

end Scene

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerRepair.lean` (9.8 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerOrbit

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

The finite endpoint repair from section 2 of `DIRECT-REFINEMENT.md`.
The sibling cylinder and every repeated digit 2 are actual upper digit
cylinders. The lower digit is chosen by the floor of the positive ratio.
-/

open Set Finset Filter Topology

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

theorem dyadic_scale_between {L T : ℝ} (hL : 0 < L) (hT : L ≤ T) :
    ∃ m : ℕ, L ≤ T * (1 / 2 : ℝ) ^ m ∧ T * (1 / 2 : ℝ) ^ m ≤ 2 * L := by
  have hlim := (tendsto_pow_atTop_nhds_zero_of_lt_one
    (by norm_num : (0 : ℝ) ≤ 1 / 2) (by norm_num : (1 / 2 : ℝ) < 1)).const_mul T
  simp only [mul_zero] at hlim
  have hex : ∃ m : ℕ, T * (1 / 2 : ℝ) ^ m ≤ 2 * L := by
    obtain ⟨m, hm⟩ := ((tendsto_order.1 hlim).2 (2 * L) (by positivity)).exists
    exact ⟨m, hm.le⟩
  refine ⟨Nat.find hex, ?_, Nat.find_spec hex⟩
  by_cases hm : Nat.find hex = 0
  · simpa only [hm, pow_zero, mul_one] using hT
  · obtain ⟨m, hmeq⟩ := Nat.exists_eq_succ_of_ne_zero hm
    have hp := Nat.find_min hex (show m < Nat.find hex by omega)
    have hp' : 2 * L < T * (1 / 2 : ℝ) ^ m := lt_of_not_ge hp
    rw [hmeq, pow_succ]
    nlinarith

theorem repeated_two_mem {k : ℕ} (hk : 2 ≤ k) {y : ℝ} (hy : y ∈ smallDigitSet k)
    (m : ℕ) : 1 + (1 / 2 : ℝ) ^ m * (y - 1) ∈ smallDigitSet k := by
  induction m with
  | zero => simpa using hy
  | succ m ih =>
    have h := prepend_smallDigitSet (d := 2) ⟨le_rfl, hk⟩ ih
    convert h using 1
    norm_num [width, pow_succ]
    ring

/-- The floor choice gives a lower digit beyond the requested cutoff and a
next-branch scale smaller than the available sibling cylinder. -/
theorem repair_digit_exists {k e d : ℕ} (hk : 3 ≤ k) (hd : 2 ≤ d) (hdk : d < k)
    {P Q c : ℝ} (hP : 0 < P) (hQ : 0 < Q) (hc : 0 < c) (hcP : c ≤ P)
    (hsmall : P < Q / ((max e (k * (k - 1) + 3) : ℕ) + 1 : ℝ)) :
    ∃ j : ℕ, e ≤ j ∧ 3 ≤ j ∧ Q / ((j : ℝ) + 1) < c ∧ c ≤ Q / j ∧
      Q * width (j + 1) ≤ P * width (d + 1) := by
  let M := max e (k * (k - 1) + 3)
  let j := ⌊Q / c⌋₊
  have hM : (M : ℝ) < Q / c := by
    have h0 : (0 : ℝ) < M + 1 := by positivity
    have hmul := (lt_div_iff₀ h0).mp hsmall
    apply (lt_div_iff₀ hc).2
    have hMP := mul_le_mul_of_nonneg_left hcP (show 0 ≤ (M : ℝ) by positivity)
    nlinarith
  have hMj : M ≤ j := Nat.le_floor hM.le
  have hej : e ≤ j := (le_max_left _ _).trans hMj
  have hkj : k * (k - 1) + 3 ≤ j := (le_max_right _ _).trans hMj
  have hj3 : 3 ≤ j := by omega
  have hj : (0 : ℝ) < j := by exact_mod_cast (show 0 < j by omega)
  have hfloor : (j : ℝ) ≤ Q / c := Nat.floor_le (div_nonneg hQ.le hc.le)
  have hceil : Q / c < (j : ℝ) + 1 := Nat.lt_floor_add_one _
  have hlo : Q / ((j : ℝ) + 1) < c :=
    (div_lt_iff₀ (by positivity)).2 (by
      have := (div_lt_iff₀ hc).mp hceil
      nlinarith)
  have hhi : c ≤ Q / j := (le_div_iff₀ hj).2 (by
    have := (le_div_iff₀ hc).mp hfloor
    nlinarith)
  refine ⟨j, hej, hj3, hlo, hhi, ?_⟩
  have hkR : (3 : ℝ) ≤ k := by exact_mod_cast hk
  have hprod : (k : ℝ) * ((k : ℝ) - 1) ≤ j := by
    have hnat : k * (k - 1) ≤ j := by omega
    have hnatR : ((k * (k - 1) : ℕ) : ℝ) ≤ j := by exact_mod_cast hnat
    simpa only [Nat.cast_mul, Nat.cast_sub (show 1 ≤ k by omega), Nat.cast_one] using hnatR
  have hrec : 1 / (j : ℝ) ≤ width k :=
    one_div_le_one_div_of_le (by nlinarith) hprod
  calc
    Q * width (j + 1) = (Q / ((j : ℝ) + 1)) / j := by
      simp only [width, Nat.cast_add, Nat.cast_one, add_sub_cancel_right, div_div, mul_one_div]
    _ ≤ c / j := (div_le_div_of_nonneg_right hlo.le hj.le)
    _ ≤ c * width k := by
      simpa only [mul_one_div] using mul_le_mul_of_nonneg_left hrec hc.le
    _ ≤ P * width k := mul_le_mul_of_nonneg_right hcP (width_pos (by omega)).le
    _ ≤ P * width (d + 1) := mul_le_mul_of_nonneg_left
      (width_antitone (by omega) (by omega)) hP.le

namespace Scene

variable {k : ℕ}

/-- Both suffix digit ranges have been reset after actual digit appends. -/
def fullScene (hk : 3 ≤ k) (P Q u v : ℝ) (hP : 0 < P) (hQ : 0 < Q) : Scene k where
  P := P
  Q := Q
  p := 2
  e := k
  P_pos := hP
  Q_pos := hQ
  p_ge_two := le_rfl
  p_lt_k := by omega
  e_ge_k := le_rfl
  u := u
  v := v

theorem fullScene_linked (hk : 3 ≤ k) {P Q u v : ℝ} (hP : 0 < P) (hQ : 0 < Q)
    (hupper : P ≤ 2 * Q) (hlower : Q * width (k + 1) ≤ P) :
    (fullScene hk P Q u v hP hQ).toFrame.Linked := by
  have ha := endpoint_pos (k := k) (by omega)
  have hW := sub_pos.mpr (endpoint_lt_one hk)
  change P * endpoint k * width 2 ≤ Q * branch k (endpoint k) ∧
    Q * (1 - endpoint k) * width (k + 1) ≤ P * (1 / ((2 : ℝ) - 1) - endpoint k)
  rw [endpoint_fixed (by omega)]
  norm_num only [show width 2 = (1 : ℝ) / 2 by norm_num [width],
    show (1 / ((2 : ℝ) - 1)) = 1 by norm_num]
  constructor
  · nlinarith [mul_le_mul_of_nonneg_right hupper ha.le]
  · nlinarith [mul_le_mul_of_nonneg_right hlower hW.le]

theorem fullScene_valid (hk : 3 ≤ k) {P Q u v x : ℝ} (hP : 0 < P) (hQ : 0 < Q)
    (hupper : P ≤ 2 * Q) (hlower : Q * width (k + 1) ≤ P)
    (hpos : 0 < x - u - v - P * endpoint k)
    (hbound : x - u - v - P * endpoint k ≤ P * (1 - endpoint k) + Q * endpoint k) :
    (fullScene hk P Q u v hP hQ).Valid x := by
  refine ⟨fullScene_linked hk hP hQ hupper hlower, hpos, ?_⟩
  change x - u - v - P * endpoint k ≤
    P * (1 / ((2 : ℝ) - 1) - endpoint k) + Q * branch k (endpoint k)
  simpa only [endpoint_fixed (show 2 ≤ k by omega),
    show (1 / ((2 : ℝ) - 1)) = 1 by norm_num] using hbound

/-- The sibling cylinder followed by any number of digit-2 branches stays
inside the actual original upper cylinder. -/
theorem sibling_cylinder_subset (s : Scene k) {d : ℕ}
    (hpd : s.p ≤ d) (hdk : d < k) (m : ℕ) :
    (fun y => (s.u + s.P / d) - (s.P * width (d + 1) * (1 / 2 : ℝ) ^ m) +
      (s.P * width (d + 1) * (1 / 2 : ℝ) ^ m) * y) '' smallDigitSet k ⊆
      s.upperCylinder := by
  rintro z ⟨y, hy, rfl⟩
  have hd : 2 ≤ d := s.p_ge_two.trans hpd
  have hmem := repeated_two_mem (k := k) (by omega) hy m
  refine ⟨branch (d + 1) (1 + (1 / 2 : ℝ) ^ m * (y - 1)),
    ⟨d + 1, by omega, by omega, _, hmem, rfl⟩, ?_⟩
  have htop := digitTop (d := d + 1) (by omega)
  simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right] at htop
  have htopP := congrArg (fun a : ℝ => s.P * a) htop
  dsimp [branch]
  simp only [Nat.cast_add, Nat.cast_one]
  simp only [mul_one_div] at htopP
  nlinarith

/-- Given the small sibling cylinder, one of the two adjacent lower digits
restores both links and the strictly positive target interval. -/
theorem repair_from_cylinder (s : Scene k) {x t P' : ℝ} (hP' : 0 < P')
    (hcyl : (fun y => t - P' + P' * y) '' smallDigitSet k ⊆ s.upperCylinder)
    {j : ℕ} (hej : s.e ≤ j) (hj : 3 ≤ j)
    (hlo : s.Q / ((j : ℝ) + 1) < x - s.v - t)
    (hhi : x - s.v - t ≤ s.Q / j)
    (hscale : s.Q * width (j + 1) ≤ P')
    (hscale' : P' ≤ 2 * (s.Q * width (j + 1))) : s.CanAdvance x := by
  let a := endpoint k
  let W := 1 - a
  let c := x - s.v - t
  let Q'' := s.Q * width (j + 1)
  let Q' := s.Q * width j
  have hk := s.toFrame.k_ge_three
  have ha : 0 < a := endpoint_pos (by omega)
  have hW : 0 < W := sub_pos.mpr (endpoint_lt_one hk)
  have hQ'' : 0 < Q'' := mul_pos s.Q_pos (width_pos (by omega))
  have hQ' : 0 < Q' := mul_pos s.Q_pos (width_pos (by omega))
  have hwidth : width (k + 1) ≤ 1 / 2 := width_le_half (by omega)
  have hQQ : Q'' ≤ Q' := mul_le_mul_of_nonneg_left
    (width_antitone (by omega) (by omega)) s.Q_pos.le
  have hQQ' : Q' ≤ 2 * Q'' := by
    have h := mul_le_mul_of_nonneg_left (consecutive_width_bound hj) s.Q_pos.le
    dsimp [Q', Q'']
    nlinarith
  have hsplit : s.Q / j = s.Q / ((j : ℝ) + 1) + Q'' := by
    have h := digitTop (d := j + 1) (by omega)
    simp only [Nat.cast_add, Nat.cast_one, add_sub_cancel_right] at h
    have h' := congrArg (fun a : ℝ => s.Q * a) h
    dsimp [Q'']
    rw [mul_add, mul_one_div] at h'
    simpa only [mul_one_div] using h'.symm
  have hcyl' (d : ℕ) (hd : 2 ≤ d) :
      (fullScene hk P' (s.Q * width d) (t - P') (s.v + s.Q / d)
        hP' (mul_pos s.Q_pos (width_pos hd))).upperCylinder ⊆ s.upperCylinder := by
    simpa only [upperCylinder, fullScene, upperTail_two] using hcyl
  by_cases hcase : c ≤ s.Q / ((j : ℝ) + 1) + a * Q''
  · let r := fullScene hk P' Q'' (t - P') (s.v + s.Q / (j + 1 : ℕ)) hP' hQ''
    refine ⟨r, ?_, j + 1, by omega, rfl, rfl, rfl, hcyl' _ (by omega)⟩
    apply fullScene_valid hk hP' hQ'' hscale'
    · have hm := mul_le_mul_of_nonneg_left hwidth hQ''.le
      dsimp [Q''] at *
      nlinarith
    · change 0 < x - (t - P') - (s.v + s.Q / (j + 1 : ℕ)) - P' * a
      simp only [Nat.cast_add, Nat.cast_one]
      have hpos := mul_pos hP' hW
      dsimp [c, W] at *
      nlinarith
    · change x - (t - P') - (s.v + s.Q / (j + 1 : ℕ)) - P' * a ≤ P' * W + Q'' * a
      simp only [Nat.cast_add, Nat.cast_one]
      dsimp [c, W] at *
      nlinarith
  · let r := fullScene hk P' Q' (t - P') (s.v + s.Q / j) hP' hQ'
    refine ⟨r, ?_, j, hej, rfl, rfl, rfl, hcyl' _ (by omega)⟩
    apply fullScene_valid hk hP' hQ'
    · nlinarith
    · have hm := mul_le_mul_of_nonneg_left hwidth hQ'.le
      nlinarith
    · have hcase' : s.Q / ((j : ℝ) + 1) + a * Q'' < c := lt_of_not_ge hcase
      have hWP : W * Q'' ≤ W * P' := mul_le_mul_of_nonneg_left hscale hW.le
      change 0 < x - (t - P') - (s.v + s.Q / j) - P' * a
      dsimp [c, W] at *
      nlinarith
    · change x - (t - P') - (s.v + s.Q / j) - P' * a ≤ P' * W + Q' * a
      have hQa := mul_pos hQ' ha
      dsimp [c, W] at *
      nlinarith

end Scene

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerForcing.lean` (2.5 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerRepair

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

Every valid linked scene admits a finite refinement with one genuine lower
digit. If ordinary refinement never supplies that digit, an actual upper
orbit and the sibling-cylinder repair contradict this obstruction.
-/

open Set Finset Filter Topology

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

namespace Scene

variable {k : ℕ}

/-- The lower side cannot remain at its excluded zero endpoint: an actual
digit can always be appended while retaining a valid linked scene. -/
theorem canAdvance (s : Scene k) {x : ℝ} (hx : s.Valid x) : s.CanAdvance x := by
  by_contra hb
  let o : UpperOrbit s x := blockedOrbit ⟨s, hx, hb⟩
  let M := max s.e (k * (k - 1) + 3)
  have hQ := s.Q_pos
  have hε : 0 < s.Q / ((M : ℝ) + 1) := by positivity
  obtain ⟨N, hN⟩ := eventually_atTop.1 ((tendsto_order.1 o.scale_tendsto).2 _ hε)
  obtain ⟨n, hn, hd⟩ := o.nonmax_arbitrarily_late N
  let r := o.state n
  let d := o.digit n
  let t := r.u + r.P / d
  let c := x - s.v - t
  have hd2 : 2 ≤ d := (o.digit_bounds n).1
  have htail := o.tail_identity (n + 1)
  have hnext := (o.digit_spec n).2.2.2.1
  have hval := value_mem (fun i => o.digit (n + 1 + i))
    (fun i => (o.digit_bounds _).1)
  have hc_eq : c = (o.state (n + 1)).P * value (fun i => o.digit (n + 1 + i)) := by
    dsimp [c, t, r, d]
    rw [hnext] at htail
    linarith
  have hc : 0 < c := by rw [hc_eq]; exact mul_pos (o.state _).P_pos hval.1
  have hcP : c ≤ r.P := by
    rw [hc_eq]
    calc
      _ ≤ (o.state (n + 1)).P := mul_le_of_le_one_right (o.state _).P_pos.le hval.2
      _ = r.P * width d := (o.digit_spec n).2.2.1
      _ ≤ r.P := by
        have hw := mul_le_mul_of_nonneg_left (width_le_half hd2) r.P_pos.le
        have hP := r.P_pos
        nlinarith
  obtain ⟨j, hej, hj, hlo, hhi, hsize⟩ := repair_digit_exists
    s.toFrame.k_ge_three hd2 hd r.P_pos s.Q_pos hc hcP (hN n hn)
  have hL : 0 < s.Q * width (j + 1) := mul_pos s.Q_pos (width_pos (by omega))
  obtain ⟨m, hm, hm'⟩ := dyadic_scale_between hL hsize
  let P' := r.P * width (d + 1) * (1 / 2 : ℝ) ^ m
  have hP' : 0 < P' := lt_of_lt_of_le hL hm
  have hcyl : (fun y => t - P' + P' * y) '' smallDigitSet k ⊆ s.upperCylinder :=
    (r.sibling_cylinder_subset (o.digit_spec n).1 hd m).trans (o.cylinder_subset n)
  exact hb (s.repair_from_cylinder hP' hcyl hej hj hlo hhi hm hm')

end Scene

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerConvergence.lean` (7.2 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerForcing

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

Iterating genuine lower-digit advances produces an actual infinite lower
expansion. Only the bounded-digit upper set is closed in the limiting step.
This proves the full interval inclusion for every threshold at least three.
-/

open Set Finset Filter Topology
open scoped Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

namespace Frame

variable {k : ℕ}

theorem upper_scale_bound (s : Frame k) (hs : s.Linked) :
    s.P ≤ s.Q / (endpoint k * width (k - 1)) := by
  have hk := s.k_ge_three
  have ha := endpoint_pos (k := k) (by omega)
  have hw := width_pos (d := k - 1) (by omega)
  apply (le_div_iff₀ (mul_pos ha hw)).2
  calc
    s.P * (endpoint k * width (k - 1)) ≤ s.upperGap := by
      have h := mul_le_mul_of_nonneg_left
        (width_antitone s.p_ge_two (show s.p ≤ k - 1 by have := s.p_lt_k; omega))
        (mul_pos s.P_pos ha).le
      simpa only [upperGap, mul_assoc] using h
    _ ≤ s.lowerWidth := hs.1
    _ ≤ s.Q := s.lowerWidth_le_scale

end Frame

namespace Scene

variable {k : ℕ}

/-- Each step appends exactly one actual lower digit and keeps the upper
cylinder inside the preceding actual upper cylinder. -/
structure LowerOrbit (s : Scene k) (x : ℝ) where
  state : ℕ → Scene k
  initial : state 0 = s
  valid : ∀ n, (state n).Valid x
  step : ∀ n, AdvanceLower (state n) (state (n + 1))

namespace LowerOrbit

variable {s : Scene k} {x : ℝ} (o : LowerOrbit s x)

def digit (n : ℕ) : ℕ := Classical.choose (o.step n)

theorem digit_spec (n : ℕ) : (o.state n).e ≤ o.digit n ∧
    (o.state (n + 1)).Q = (o.state n).Q * width (o.digit n) ∧
    (o.state (n + 1)).v = (o.state n).v + (o.state n).Q / o.digit n ∧
    (o.state (n + 1)).e = k ∧
    (o.state (n + 1)).upperCylinder ⊆ (o.state n).upperCylinder :=
  Classical.choose_spec (o.step n)

theorem digit_bound (n : ℕ) : k ≤ o.digit n :=
  (o.state n).e_ge_k.trans (o.digit_spec n).1

theorem digit_ge_two (n : ℕ) : 2 ≤ o.digit n :=
  (show 2 ≤ k by have := s.toFrame.k_ge_three; omega).trans (o.digit_bound n)

theorem scale_eq (n : ℕ) :
    (o.state n).Q = s.Q * ∏ j ∈ range n, width (o.digit j) := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => rw [(o.digit_spec n).2.1, ih, prod_range_succ]; ring

theorem offset_eq (n : ℕ) : (o.state n).v = s.v + s.Q * truncation o.digit n := by
  induction n with
  | zero => simp [o.initial, truncation]
  | succ n ih =>
    rw [(o.digit_spec n).2.2.1, ih, o.scale_eq n, prefix_succ]
    ring

theorem cylinder_subset (n : ℕ) : (o.state n).upperCylinder ⊆ s.upperCylinder := by
  induction n with
  | zero => simp [o.initial]
  | succ n ih => exact (o.digit_spec n).2.2.2.2.trans ih

theorem scale_tendsto : Tendsto (fun n => (o.state n).Q) atTop (𝓝 0) := by
  have hlim := (tendsto_pow_atTop_nhds_zero_of_lt_one
    (by norm_num : (0 : ℝ) ≤ 1 / 2) (by norm_num : (1 / 2 : ℝ) < 1)).const_mul s.Q
  simp only [mul_zero] at hlim
  refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds hlim
    (fun n => (o.state n).Q_pos.le) (fun n => ?_)
  rw [o.scale_eq]
  exact mul_le_mul_of_nonneg_left (scale_le o.digit o.digit_ge_two n) s.Q_pos.le

theorem offset_tendsto :
    Tendsto (fun n => (o.state n).v) atTop (𝓝 (s.v + s.Q * value o.digit)) := by
  simpa only [o.offset_eq] using
    ((tendsto_prefix o.digit o.digit_ge_two).const_mul s.Q).const_add s.v

theorem upper_scale_tendsto : Tendsto (fun n => (o.state n).P) atTop (𝓝 0) := by
  have ha := endpoint_pos (k := k) (show 2 ≤ k by have := s.toFrame.k_ge_three; omega)
  have hw := width_pos (d := k - 1) (by have := s.toFrame.k_ge_three; omega)
  have hlim := o.scale_tendsto.div_const (endpoint k * width (k - 1))
  simp only [zero_div] at hlim
  exact tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds hlim
    (fun n => (o.state n).P_pos.le)
    (fun n => (o.state n).toFrame.upper_scale_bound (o.valid n).1)

theorem residual_tendsto : Tendsto (fun n => (o.state n).residual x) atTop (𝓝 0) := by
  have hlim := o.upper_scale_tendsto.add o.scale_tendsto
  simp only [zero_add] at hlim
  refine tendsto_of_tendsto_of_tendsto_of_le_of_le tendsto_const_nhds hlim
    (fun n => (o.valid n).2.1.le) (fun n => ?_)
  exact (o.valid n).2.2.trans (add_le_add (o.state n).toFrame.upperWidth_le_scale
    (o.state n).toFrame.lowerWidth_le_scale)

theorem minimum_tendsto : Tendsto (fun n => (o.state n).u + (o.state n).P * endpoint k)
    atTop (𝓝 (x - (s.v + s.Q * value o.digit))) := by
  have hlim := ((tendsto_const_nhds (x := x)).sub o.offset_tendsto).sub o.residual_tendsto
  simp only [sub_zero] at hlim
  convert hlim using 1
  funext n
  dsimp [residual]
  ring

theorem upper_limit_mem : x - (s.v + s.Q * value o.digit) ∈ s.upperCylinder := by
  apply s.upperCylinder_compact.isClosed.mem_of_tendsto o.minimum_tendsto
  exact Eventually.of_forall fun n => o.cylinder_subset n (o.state n).minimum_mem

end LowerOrbit

def ValidScene (k : ℕ) (x : ℝ) := {s : Scene k // s.Valid x}

def advanceNext {x : ℝ} (s : ValidScene k x) : ValidScene k x :=
  ⟨Classical.choose (s.val.canAdvance s.property),
    (Classical.choose_spec (s.val.canAdvance s.property)).1⟩

theorem advanceNext_move {x : ℝ} (s : ValidScene k x) :
    AdvanceLower s.val (advanceNext s).val :=
  (Classical.choose_spec (s.val.canAdvance s.property)).2

def advanceStates {x : ℝ} (s : ValidScene k x) : ℕ → ValidScene k x
  | 0 => s
  | n + 1 => advanceNext (advanceStates s n)

def lowerOrbit {x : ℝ} (s : ValidScene k x) : LowerOrbit s.val x where
  state n := (advanceStates s n).val
  initial := rfl
  valid n := (advanceStates s n).property
  step n := advanceNext_move (advanceStates s n)

def initialScene (hk : 3 ≤ k) : Scene k where
  toFrame := Frame.initial hk
  u := 0
  v := 0

theorem initialScene_valid (hk : 3 ≤ k) {x : ℝ}
    (hx : x ∈ Ioc (endpoint k) (1 + endpoint k)) : (initialScene hk).Valid x := by
  change (Frame.initial hk).Valid (x - 0 - 0 - 1 * endpoint k)
  apply Frame.initial_valid hk
  constructor <;> simp only [sub_zero, one_mul] <;> linarith [hx.1, hx.2]

theorem initialScene_cylinder (hk : 3 ≤ k) :
    (initialScene hk).upperCylinder = smallDigitSet k := by
  simp [upperCylinder, initialScene, Frame.initial, upperTail_two]

end Scene

/-- The exact interval lower inclusion, uniformly for every k at least three.
The constructed lower summand is a genuine infinite Lüroth expansion. -/
theorem interval_subset_sum_ge_three {k : ℕ} (hk : 3 ≤ k) :
    Ioc (endpoint k) (1 + endpoint k) ⊆ smallDigitSet k + largeDigitSet k := by
  intro x hx
  let s := Scene.initialScene hk
  let o : Scene.LowerOrbit s x := Scene.lowerOrbit ⟨s, Scene.initialScene_valid hk hx⟩
  have hu := o.upper_limit_mem
  have hu' : x - value o.digit ∈ smallDigitSet k := by
    change x - (0 + 1 * value o.digit) ∈ (Scene.initialScene hk).upperCylinder at hu
    rw [Scene.initialScene_cylinder] at hu
    simpa only [zero_add, one_mul] using hu
  have hv : value o.digit ∈ largeDigitSet k :=
    (mem_largeDigitSet (show 2 ≤ k by omega)).2 ⟨o.digit, o.digit_bound, rfl⟩
  exact ⟨x - value o.digit, hu', value o.digit, hv, sub_add_cancel _ _⟩

end
end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLowerTwo.lean` (6.7 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerBasic

/-!
# Gravgaard–Lee's mixed upper/lower Lüroth conjecture

The threshold-two boundary in the existing `DIRECT-REFINEMENT.md` proof,
using the infinite-series and digit-map conventions in Gravgaard and Lee,
arXiv:2506.12513v2, §1.2 and Conjecture 2.6.
Every point of `(0,1]` has an actual infinite source Lüroth expansion. The
canonical digit is `floor (1/x) + 1`; using the strict lower endpoint retains
positive tails even when `1/x` is an integer. This is supporting work for the
all-threshold conjecture, not a separate counted result.
-/

open Filter Finset Set
open scoped Topology Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

private def unrestrictedDigit (x : ℝ) : ℕ := ⌊1 / x⌋₊ + 1

private theorem unrestrictedDigit_bounds {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) :
    2 ≤ unrestrictedDigit x ∧
      1 / (unrestrictedDigit x : ℝ) < x ∧
      x ≤ 1 / ((unrestrictedDigit x : ℝ) - 1) := by
  have hratio : (1 : ℝ) ≤ 1 / x :=
    (le_div_iff₀ hx.1).mpr (by simpa using hx.2)
  have hfloor : 1 ≤ ⌊1 / x⌋₊ := Nat.le_floor (by simpa using hratio)
  have hd : 2 ≤ unrestrictedDigit x := by unfold unrestrictedDigit; omega
  have hdR : (2 : ℝ) ≤ unrestrictedDigit x := by exact_mod_cast hd
  have hlo : ((unrestrictedDigit x : ℝ) - 1) ≤ 1 / x := by
    simpa [unrestrictedDigit] using Nat.floor_le (zero_le_one.trans hratio)
  have hhi : 1 / x < (unrestrictedDigit x : ℝ) := by
    simpa [unrestrictedDigit] using Nat.lt_floor_add_one (1 / x)
  refine ⟨hd, ?_, ?_⟩
  · apply (div_lt_iff₀ (by linarith : (0 : ℝ) < unrestrictedDigit x)).mpr
    simpa [mul_comm] using (div_lt_iff₀ hx.1).mp hhi
  · apply (le_div_iff₀ (by linarith : 0 < (unrestrictedDigit x : ℝ) - 1)).mpr
    simpa [mul_comm] using (le_div_iff₀ hx.1).mp hlo

private def unrestrictedTail (x : ℝ) : ℝ :=
  (x - 1 / (unrestrictedDigit x : ℝ)) / width (unrestrictedDigit x)

private theorem unrestrictedTail_mem {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) :
    unrestrictedTail x ∈ Ioc (0 : ℝ) 1 := by
  obtain ⟨hd, hlo, hhi⟩ := unrestrictedDigit_bounds hx
  have hw := width_pos hd
  refine ⟨div_pos (sub_pos.mpr hlo) hw, ?_⟩
  apply (div_le_iff₀ hw).mpr
  have htop := digitTop hd
  linarith

private theorem unrestrictedTail_eq {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) :
    x = 1 / (unrestrictedDigit x : ℝ) +
      width (unrestrictedDigit x) * unrestrictedTail x := by
  have hw := (width_pos (unrestrictedDigit_bounds hx).1).ne'
  unfold unrestrictedTail
  rw [mul_div_cancel₀ _ hw]
  ring

private def unrestrictedTails (x : ℝ) (n : ℕ) : ℝ :=
  (unrestrictedTail^[n]) x

private theorem unrestrictedTails_succ (x : ℝ) (n : ℕ) :
    unrestrictedTails x (n+1) = unrestrictedTail (unrestrictedTails x n) := by
  simp [unrestrictedTails, Function.iterate_succ_apply']

private theorem unrestrictedTails_mem {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) (n : ℕ) :
    unrestrictedTails x n ∈ Ioc (0 : ℝ) 1 := by
  induction n with
  | zero => exact hx
  | succ n ih => rw [unrestrictedTails_succ]; exact unrestrictedTail_mem ih

private def unrestrictedDigits (x : ℝ) (n : ℕ) : ℕ :=
  unrestrictedDigit (unrestrictedTails x n)

private theorem unrestrictedDigits_ge {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) (n : ℕ) :
    2 ≤ unrestrictedDigits x n :=
  (unrestrictedDigit_bounds (unrestrictedTails_mem hx n)).1

private theorem unrestrictedPrefix {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) (n : ℕ) :
    truncation (unrestrictedDigits x) n +
      (∏ j ∈ range n, width (unrestrictedDigits x j)) * unrestrictedTails x n = x := by
  induction n with
  | zero => simp [truncation, unrestrictedTails]
  | succ n ih =>
    have hstep : unrestrictedTails x n = 1 / (unrestrictedDigits x n : ℝ) +
        width (unrestrictedDigits x n) * unrestrictedTails x (n+1) := by
      simpa only [unrestrictedDigits, unrestrictedTails_succ] using
        unrestrictedTail_eq (unrestrictedTails_mem hx n)
    rw [prefix_succ, prod_range_succ]
    calc
      _ = truncation (unrestrictedDigits x) n +
          (∏ j ∈ range n, width (unrestrictedDigits x j)) *
            (1 / (unrestrictedDigits x n : ℝ) +
              width (unrestrictedDigits x n) * unrestrictedTails x (n+1)) := by ring
      _ = _ := by rw [← hstep]; exact ih

/-- Every positive real at most one is the value of an actual infinite Lüroth
series with digits at least two. The recursion never uses a zero tail. -/
theorem exists_unrestricted_value {x : ℝ} (hx : x ∈ Ioc (0 : ℝ) 1) :
    ∃ d : ℕ → ℕ, (∀ n, 2 ≤ d n) ∧ value d = x := by
  let d := unrestrictedDigits x
  have hd : ∀ n, 2 ≤ d n := unrestrictedDigits_ge hx
  have hbounds (n : ℕ) :
      x - (1 / 2 : ℝ)^n ≤ truncation d n ∧ truncation d n ≤ x := by
    have hprefix := unrestrictedPrefix hx n
    have htail := unrestrictedTails_mem hx n
    have hscale : 0 ≤ ∏ j ∈ range n, width (d j) :=
      prod_nonneg (fun j _ => (width_pos (hd j)).le)
    have herror : (∏ j ∈ range n, width (d j)) * unrestrictedTails x n ≤
        (1 / 2 : ℝ)^n :=
      (mul_le_of_le_one_right hscale htail.2).trans (scale_le d hd n)
    have hnonneg : 0 ≤ (∏ j ∈ range n, width (d j)) * unrestrictedTails x n :=
      mul_nonneg hscale htail.1.le
    change truncation d n + _ = x at hprefix
    constructor <;> linarith
  have hpow := tendsto_pow_atTop_nhds_zero_of_lt_one
    (by norm_num : (0 : ℝ) ≤ 1 / 2) (by norm_num : (1 / 2 : ℝ) < 1)
  have hlower : Tendsto (fun n : ℕ => x - (1 / 2 : ℝ)^n) atTop (𝓝 x) := by
    simpa only [sub_zero] using tendsto_const_nhds.sub hpow
  have hlim : Tendsto (truncation d) atTop (𝓝 x) :=
    tendsto_of_tendsto_of_tendsto_of_le_of_le hlower tendsto_const_nhds
      (fun n => (hbounds n).1) (fun n => (hbounds n).2)
  exact ⟨d, hd, tendsto_nhds_unique (tendsto_prefix d hd) hlim⟩

theorem largeDigitSet_two : largeDigitSet 2 = Ioc (0 : ℝ) 1 := by
  ext x
  constructor
  · intro hx
    have h := largeDigitSet_endpoint_bounds (by decide : 2 ≤ 2) hx
    norm_num [endpoint] at h
    exact h
  · intro hx
    obtain ⟨d, hd, he⟩ := exists_unrestricted_value hx
    exact (mem_largeDigitSet (by decide : 2 ≤ 2)).mpr ⟨d, hd, he⟩

theorem smallDigitSet_two : smallDigitSet 2 = ({1} : Set ℝ) := by
  ext x
  constructor
  · intro hx
    have h := smallDigitSet_endpoint_bounds (by decide : 2 ≤ 2) hx
    norm_num [endpoint] at h
    exact Set.mem_singleton_iff.mpr h
  · intro hx
    have he : x = 1 := Set.mem_singleton_iff.mp hx
    rw [he]
    have h := endpoint_mem_small (k := 2) (by decide)
    norm_num [endpoint] at h
    exact h

end

end GravgaardLeeUpperLower
```

### `lean/Conjectures/GravgaardLeeUpperLower.lean` (2.6 KB)

```lean
import Conjectures.GravgaardLeeUpperLowerConvergence
import Conjectures.GravgaardLeeUpperLowerTwo

/-! # Gravgaard–Lee's mixed upper/lower Lüroth conjecture

The original Conjecture 2.6 of Maiken Gravgaard and Ying Wai Lee,
arXiv:2506.12513v2. This formalizes the existing direct refinement proof
in `results/gravgaard-lee-upper-lower-luroth/DIRECT-REFINEMENT.md`,
recorded by Cinna Davis in commit 06f4ac32f33e84191048569c621ca41b8c9cd91f.
No new priority claim is made. The stronger exact interval theorem uses
actual infinite digit expansions, including the strict lower endpoint.
-/

open Set
open scoped Pointwise

namespace GravgaardLeeUpperLower

open GravgaardLeeLargeLuroth GravgaardLeeMixedLuroth

noncomputable section

/-- Every threshold allowed in the original conjecture, including two. -/
theorem interval_subset_sum {k : ℕ} (hk : 2 ≤ k) :
    Ioc (endpoint k) (1 + endpoint k) ⊆ smallDigitSet k + largeDigitSet k := by
  by_cases hk3 : 3 ≤ k
  · exact interval_subset_sum_ge_three hk3
  · have hk2 : k = 2 := by omega
    subst k
    intro x hx
    have hbounds : 1 < x ∧ x ≤ 2 := by
      norm_num [endpoint] at hx
      exact hx
    refine ⟨1, ?_, x - 1, ?_, by ring⟩
    · rw [smallDigitSet_two]
      exact mem_singleton 1
    · rw [largeDigitSet_two]
      exact ⟨by linarith [hbounds.1], by linarith [hbounds.2]⟩

/-- Exact sum of the two actual infinite Lüroth digit sets. -/
theorem exact_sum_interval {k : ℕ} (hk : 2 ≤ k) :
    smallDigitSet k + largeDigitSet k = Ioc (endpoint k) (1 + endpoint k) :=
  Subset.antisymm (sum_subset_target hk) (interval_subset_sum hk)

/-- Gravgaard–Lee's original Conjecture 2.6: the sum represents every real
residue modulo one, uniformly in the common threshold. -/
theorem conjecture_2_6 {k : ℕ} (hk : 2 ≤ k) (x : ℝ) :
    ∃ y ∈ smallDigitSet k + largeDigitSet k, ∃ n : ℤ, x = y + n := by
  let n : ℤ := ⌈x - endpoint k⌉ - 1
  refine ⟨x - n, interval_subset_sum hk ?_, n, by ring⟩
  have hlo := Int.ceil_lt_add_one (x - endpoint k)
  have hhi := Int.le_ceil (x - endpoint k)
  dsimp [n]
  push_cast
  exact ⟨by linarith, by linarith⟩

/-- An explicit expansion-level version of the original conjecture. -/
theorem conjecture_2_6_digits {k : ℕ} (hk : 2 ≤ k) (x : ℝ) :
    ∃ d e : ℕ → ℕ, (∀ i, 2 ≤ d i ∧ d i ≤ k) ∧ (∀ i, k ≤ e i) ∧
      ∃ n : ℤ, x = value d + value e + n := by
  obtain ⟨y, ⟨u, hu, v, hv, rfl⟩, n, hn⟩ := conjecture_2_6 hk x
  obtain ⟨d, hd, rfl⟩ := mem_smallDigitSet.mp hu
  obtain ⟨e, he, rfl⟩ := (mem_largeDigitSet hk).mp hv
  exact ⟨d, e, hd, he, n, hn⟩

end
end GravgaardLeeUpperLower
```

