# 36. 固定超平面上的随机孤立跑者猜想

- **英文原名**: Random lonely runners on a fixed hyperplane
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/loneliness-on-a-hyperplane/`
- **Matched Lean Files**: `lean/Conjectures/LonelinessHyperplaneMain.lean`

---

## 文字说明与证明

### `README.md`

# Random lonely runners with one prescribed speed relation

Beck and Everett ask how the maximum loneliness of random runners changes when their speeds satisfy a fixed linear relation. We condition their uniform box model on that relation. [Original question, §4](https://arxiv.org/html/2609.06259v2#S4)

For example, consider positive distinct speeds $a,b,a+b$. Their maximum loneliness converges in probability to $1/3$, and the limiting probability of attaining $1/3$ exactly is $1/4$.

For any admissible primitive relation $m\cdot v=0$ and starting positions $s$, the general limit is

```math
\frac12-\frac{\|m\cdot((1/2,\ldots,1/2)-s)\|_{\mathbb R/\mathbb Z}}{\|m\|_1}.
```

For each fixed tolerance, the exceptional fraction is $O(1/N)$ for speeds up to $N$, uniformly over starting positions. The proof also gives the limiting law for random starting positions and counts exact attainment in the unshifted full-support case. This is an unrefereed answer to the statistical question under the stated sampling model. [Proof](PROOF.md) · [Exact checks](verify.py)

## Lean formalization

All statements of the note are formally verified: the deterministic bound,
uniform probability estimate, fixed and independent-shift laws, exact
quasipolynomial counts and degree bound, endpoint formula, and rate sharpness.
The original sampling model and mathematical hypotheses are preserved.

The exact 72-module closure passed fresh strict source checks, an audit of
all 1,403 owned declarations including private declarations, and 72 stock
kernel replays. All 106 required endpoints have theorem kind. See the
[checked statements and immutable evidence](LEAN.md).

### `PROOF.md`

# Maximum loneliness on a fixed relation hyperplane

Matthias Beck and Samuel Everett ask how maximum loneliness behaves statistically when the speeds satisfy a fixed integer relation. We use their uniform box model from Corollary 3.3, conditioned on that relation. This gives an explicit limiting law for every admissible hyperplane and every shift. [Beck and Everett, §4](https://arxiv.org/html/2609.06259v2#S4)

## The law

Write $\mathbb T=\mathbb R/\mathbb Z$, let $`\|x\|`$ denote distance to the nearest integer, and put $c=(1/2,\ldots,1/2)$. Choose a nonzero primitive normal $m\in\mathbb Z^k$, $k\ge2$. Assume $m^\perp$ contains a vector of pairwise distinct positive coordinates. Given $N$, choose $v$ uniformly among **ordered** vectors of pairwise distinct integers in $`[1,N]^k`$ satisfying $m\cdot v=0$. Define

```math
L(v,s)=\max_{t\in\mathbb T}\min_i\|s_i+t v_i\|,\qquad
L_m(s)=\frac12-\frac{\|m\cdot(c-s)\|}{\|m\|_1}.
```

**Theorem.** Every sampled vector satisfies $L(v,s)\le L_m(s)$ for every $s\in\mathbb T^k$. For each fixed $\varepsilon>0$,

```math
\Pr\!\left(\sup_{s\in\mathbb T^k}\big[L_m(s)-L(v,s)\big]\ge\varepsilon\right)
=O_{m,\varepsilon}(N^{-1}).
```

Thus a fixed shift has limiting distribution concentrated at $L_m(s)$. In particular the unshifted limit is $1/2$ if the coordinate sum of $m$ is even and $`1/2-1/(2\|m\|_1)`$ if it is odd. An independent Haar-uniform shift gives a uniform limiting distribution on $`[1/2-1/(2\|m\|_1),1/2]`$, since $m\cdot(c-s)$ is Haar-uniform on the circle. Dividing an input normal by its coordinate gcd before using the formula is essential.

The unconditioned random-speed problem was studied by Czerwiński. Giri and Kravitz study loneliness through distances from subtori to the center of the cube. The finiteness principle for subgroups avoiding an open set goes back to Lawrence. The argument below proves the connected-subgroup case it uses. We claim no priority for these tools. [Czerwiński](https://arxiv.org/abs/1102.4464) · [Giri and Kravitz](https://arxiv.org/abs/2304.01462) · [Lawrence](https://www.nist.gov/publications/finite-unions-closed-subgroups-n-dimensional-torus)

## Proof

Let $V=m^\perp$, $\Lambda=V\cap\mathbb Z^k$, and let $H$ be the image of $V$ in $\mathbb T^k$. Then $`H=\{x:m\cdot x=0\pmod 1\}`$. Indeed, if a lift of $x$ has integral dot product with $m$, Bézout's identity lets us subtract an integer vector with that same dot product. In particular $H=V/\Lambda$ is connected.

Use the maximum of the circular coordinate distances as the torus metric. On the circle $`\|u\|=1/2-\|u-1/2\|`$, so $L(v,s)$ is $1/2$ minus the distance from $c-s$ to the circle $`C_v=\{tv:t\in\mathbb T\}`$. That circle lies in $H$. For any $y$, the distance from $y$ to $H$ is exactly $`\|m\cdot y\|/\|m\|_1`$. The lower bound follows from the triangle inequality. For equality choose $`b\in[-1/2,1/2]`$ representing $m\cdot y$ modulo one, then subtract the vector with coordinates $`b\,\mathrm{sgn}(m_i)/\|m\|_1`$ from $y$. The resulting point lies in $H$. This proves the deterministic upper bound and computes the maximum on the containing torus.

We next show that a typical $C_v$ is dense to within $\varepsilon/2$ in $H$. The following argument also works inside the image $T_U$ of any rational linear subspace $U$. Fix a nonempty relatively open set $B\subset T_U$. Take a continuous nonnegative function supported in $B$ of Haar integral $a>0$. Approximate it uniformly within $a/4$ by a trigonometric polynomial restricted from the ambient torus. Such polynomials are dense by Stone–Weierstrass, since the coordinate characters separate points. A character with frequency $b\in\mathbb Z^k$ has mean one on $C_v$ exactly when $b\cdot v=0$, and mean one on $T_U$ exactly when $b\perp U$. In each other case its mean is zero.

If $v\in U$ avoids the finitely many hyperplanes $b^\perp\cap U$ arising from polynomial frequencies $b\not\perp U$, the polynomial has equal integrals on $C_v$ and $T_U$. The original function then has integral at least $a/2$ on $C_v$. Thus every circle missing $B$ has its velocity in a finite union of proper rational subspaces of $U$.

Cover $H$ by finitely many relative balls of radius $\varepsilon/4$. A circle meeting every ball comes within $\varepsilon/2$ of every point. Apply the preceding paragraph to each ball. In the sampling box, $V$ contributes $\Theta_m(N^{k-1})$ admissible lattice points. Indeed, $\Lambda$ has rank $k-1$ and the scaled region in $V$ has positive relative volume by admissibility. Its boundary and the excluded coordinate-equality hyperplanes have measure zero. A proper rational subspace contributes $O_m(N^{k-2})$ points, for instance by injecting its lattice points into a choice of independent integer coordinates. For the finite list the implicit constant can depend on $\varepsilon$. Outside their union, every distance to $C_v$ differs from the distance to $H$ by at most $\varepsilon/2$, simultaneously for all target points. This proves the theorem, including the supremum over shifts.

## Counts below a fixed threshold

For fixed $s$ and real $u\lt L_m(s)$, the admissible vectors with $L(v,s)\le u$ form the intersection of the sample with a finite union of proper rational subspaces of $V$. To see exact equality of sets, begin at $U=V$. If the maximum on $s+T_U$ is at most $u$, retain $U$ in full. Otherwise the points of $T_U$ where the shifted loneliness exceeds $u$ form a nonempty relatively open set. The open-set argument places every exception in a finite union of proper subspaces of $U$. Repeat inside each one. Each step reduces dimension, so the finite tree terminates. Every retained subspace satisfies the threshold everywhere. It is harmless to include or discard the zero speed vector before intersecting with the sample.

Consequently the exceptional count is a quasipolynomial in the integer $N\ge1$, of degree at most $k-2$ whenever it is nonzero. Apply inclusion–exclusion to the retained subspaces, the forbidden coordinate equalities, and the coordinate-zero faces of $`[0,N]^k`$. Each closed piece is the $N$-fold dilate of a rational polytope and its lattice-point count is an Ehrhart quasipolynomial. The denominator of the conditional probability is a quasipolynomial by the same argument. [Beck and Robins, *Computing the Continuous Discretely*, Chapter 3](https://matthbeck.github.io/ccd.html)

The order $N^{-1}$ can occur. On $`v_1+v_2=v_3`$ the unshifted limit is $1/3$. All $\lfloor N/3\rfloor$ positive multiples of $(1,2,3)$ have loneliness $1/4$. For $g(1,2,3)$, time $1/(4g)$ attains $1/4$. The upper bound follows from the gap principle for $0,t,2t,3t$ and invariance under common scaling. There are $\Theta(N^2)$ admissible triples.

## How often the endpoint is attained

Suppose $s=0$ and every $m_i$ is nonzero. Put $d=k-1$, $`A=\|m\|_1`$, and $Q=2$ if $A$ is even or $Q=A$ if $A$ is odd. Then

```math
\lim_{N\to\infty}\Pr\big(L(v,0)=L_m(0)\big)
=\frac{\varphi(Q)}{Q^d\prod_{p\mid Q}(1-p^{-d})}.
```

For even $A$ the maximizing point on $H$ is $c$, of order two. For odd $A$ the two maximizing points are $c\pm\mathrm{sgn}(m)/(2A)$. Indeed equality in the distance bound requires every nonzero coefficient to use the full coordinate displacement with a consistent sign. The two points are negatives on the torus. Each has order $A$, since $(A\pm1)/2$ is coprime to $A$. Thus in both cases it suffices that the circle contain one specified point $y$ of order $Q$.

Choose a lattice basis of $\Lambda$. It identifies $H$ with $\mathbb T^d$ and identifies $y$ with $b/Q$, where $`\gcd(b_1,\ldots,b_d,Q)=1`$. Write $v=g w$ with $w$ primitive in $\Lambda$. Its circle is the circle of $w$. Bézout's identity for the coordinates of $w$ implies that the parameter of an order-$`Q`$ point on that circle has reduced denominator $Q$. Hence $y\in C_v$ exactly when $w\bmod Q$ is a unit multiple of $b$.

For $d\ge2$ the primitive directions arising from all sampled velocities are asymptotically uniform among the primitive residue classes modulo $Q$. Here are the counting details. In the chosen lattice coordinates the sample is the dilation of a fixed bounded rational region with finitely many hyperplanes removed and with positive volume $D$. In a particular primitive residue class, Möbius inversion for the common divisor gives primitive-point density

```math
\frac{D}{Q^d}\sum_{(h,Q)=1}\frac{\mu(h)}{h^d}
=\frac{D}{Q^d}\prod_{p\nmid Q}(1-p^{-d})
```

per $N^d$. For fixed $h$ coprime to $Q$, dividing by $h$ gives one residue class in a box scaled by $N/h$. The lattice Riemann sum gives the term displayed. The scaled nonzero lattice count is $O((N/h)^d)$ for $h\le C N$ and zero thereafter, since all coordinates are bounded by $CN$ in lattice coordinates. This summable bound justifies the limit. Summing over all multiples $g w$ preserves uniformity by the same bound with $g$ in place of $h$. There are $`Q^d\prod_{p\mid Q}(1-p^{-d})`$ primitive classes by the Chinese remainder theorem, and precisely $\varphi(Q)$ unit multiples of $b$. In dimension one every sampled circle is $H$ and the displayed ratio equals one. This proves the endpoint formula.

For example, on $`v_1+v_2=v_3`$ the limiting probability of **exactly** $1/3$ is $2/(9-1)=1/4$. All but a vanishing fraction lie arbitrarily close to $1/3$.

### `LEAN.md`

# Lean formalization: complete fixed-hyperplane theorem

The original statements in [PROOF.md](PROOF.md) are formally verified in
the exact dependency closure of
[LonelinessHyperplaneMain](../../lean/Conjectures/LonelinessHyperplaneMain.lean).
The development proves the actual probability and counting statements from
their definitions. It assumes no orbit-density, finite-subspace-cover,
rational-fan, Ehrhart, or counting formula as an extra premise.

## Normal, sample and maximum

The coordinate type is finite. `PrimitiveNormal m` means that the gcd of the
absolute coordinates of the integer normal is one; nonzeroness and integer
Bézout coefficients are proved from that condition. `RealAdmissible m`
means that the real kernel contains a vector with every coordinate positive
and with pairwise distinct coordinates.

For box size `N`, the sample consists of labelled functions into `Fin N`.
Adding one to each coordinate gives precisely the ordered integer vectors
in `[1,N]^k`. The sample is filtered by the exact integer relation and
coordinate injectivity. Every admissible velocity is counted once. No
primitive-velocity restriction is imposed.

`torusVelocityValue` is the actual supremum over circle time, and the
development proves that this supremum is attained. The equivalent real-lift
maximum is attained on `[0,1]`. The containing-torus profile is

```math
L_m(s)=\frac12-
 \frac{\|m\cdot((1/2,\ldots,1/2)-s)\|_{\mathbb R/\mathbb Z}}
      {\sum_i|m_i|}.
```

The exact hyperplane maximum has an explicit attaining point. Every
orthogonal integer velocity satisfies `L(v,s) ≤ L_m(s)` at every shift.
The normal may have zero coordinates for these statements and for the main
probability theorem.

## Checked original conclusions

| Conclusion | Lean endpoint |
| --- | --- |
| Exact shifted hyperplane maximum and attainment | `shifted_hyperplane_maximum`, `shifted_hyperplane_attainment` |
| Upper bound for every orthogonal integer velocity | `orthogonal_velocity_value_le` |
| Uniform inverse-box-size probability estimate over all shifts | `exists_torus_uniform_probability_rate` |
| Eventual nonempty samples and a vanishing failure probability | `exists_uniform_probability_rate`, `uniformFailureProbability_tendsto_zero` |
| Fixed-shift limiting distribution at the exact profile | `fixedShift_torus_cdf_tendsto` |
| Uniform Haar distribution of the profile | `haar_predictedValue_isUniform` |
| Independent Haar-shift limiting distribution for the actual sampled maximum | `independentShiftLaw_cdf_tendsto_uniform` |
| Exact finite proper-rational-subspace description of every fixed subthreshold event | `RealSubspace.hyperplane_closed_sublevel_finite_union` |
| Exact denominator quasipolynomial | `positiveBoxAdmissible_quasipolynomial` |
| Exact numerator quasipolynomial of degree at most `k−2` for every positive box size | `positiveBoxBelow_progression_polynomials` |
| Exact unshifted endpoint frequency for full-support normals | `endpointFrequency_tendsto` |
| Sharp inverse-box-size example on `v₁+v₂=v₃` | `sharp_uniform_failure_probability_two_sided` |

These names are in `Loneliness.Hyperplane`, except for the displayed
`RealSubspace` subnamespace.

For each positive tolerance, the probability-rate theorem supplies constants
and a threshold beyond which the sample is nonempty and the probability of
an error at least that tolerance, with a supremum over all shifts, is at most
`K/N`. The finite probability definitions are totalized when a small box
has no sample. Eventual nonemptiness is proved and suffices for all limiting
statements.

The fixed-shift and independent-shift limits are expressed as convergence
of cumulative distribution functions. The independent-shift law is the
actual average of the Haar pushforward law for each sampled velocity; its
limit is uniform on `[1/2−1/(2A), 1/2]`, with `A=∑|mᵢ|`.
The proof establishes the link from the sampled maxima to that law.

For fixed `s` and `u<L_m(s)`, the numerator counts the literal event
`L(v,s)≤u`. Its residue-class polynomials agree with that count for every
`N≥1` and have degree at most `k−2`. The denominator has an exact
quasipolynomial of degree at most `k−1`, including `N=0`.

For the endpoint formula only, the shift is zero and every normal
coordinate is nonzero. Set `Q=2` if `A` is even and `Q=A` otherwise.
The verified limit is

```math
\lim_{N\to\infty}\Pr(L(v,0)=L_m(0))
 =
 \frac{\varphi(Q)}
 {Q^{k-1}\prod_{p\mid Q}(1-p^{-(k-1)})}.
```

The theorem includes `k=2`. The residue argument proves the canonical
point's order and primitivity, the exact hit criterion, the original-box
residue frequencies and the required summable tails. The numerical
`1/4` endpoint example is an instance of this general formula at the
normal `(1,1,−1)`. The sharpness development separately proves the profile
`1/3`, the exact value `1/4` for every positive multiple of `(1,2,3)`,
the attaining time `1/(4g)`, and matching inverse-box-size bounds.

## Exact verification evidence

[Run 44531509741 / job 135585736594](https://github.com/1337isnot1337/solved-conjectures/actions/runs/44531509741/job/135585736594)
checked source commit `ee1f018fef258cdd54f73af31cdaf6485fd151cb` with Lean 4.35.0 and Mathlib
`56a005855ea17e0b0958f73ec801ae140b0a1679`.

All 72 project modules were freshly compiled with warnings treated as errors
and no linter override. The audit checked every owned declaration, including
raw serialized private declarations: 1,403 declarations, 1,149
theorems and 44 private declarations. All 106 required endpoints
were checked to have theorem kind. Only `propext`, `Classical.choice`
and `Quot.sound` were allowed as transitive axioms.

Every one of the 72 modules then passed a fresh process of the unchanged
pinned stock checker as an exact singleton target. The receipt binds the
source bytes, all emitted proof-object facets, compiler/checker binaries,
verification helpers, commands, logs and declaration inventory. The
preservation process authenticated the actual original archive bytes and
every recorded evidence file; it ran no new Lean proof check.

- [Unchanged raw receipt](../../docs/verification/hyperplane-main-exact-44531509741/receipt.json), SHA-256 `1c0d6a6fbe2ea16bbcfa88808ec8d83f0e412217e76c03803780ff0737fa1c15`.
- [Preservation record](../../docs/verification/hyperplane-main-exact-44531509741/preservation.json).
- Original artifact `14535236819`, ZIP SHA-256 `27d65f3b5d667260dfad8d639f6d1182a3b5e54c032a2e2954d7764e060fe638`.
- [Earlier strict/theorem-audit receipt](../../docs/verification/hyperplane-main-original-44525844153/receipt.json), retained with its original scope.

The checked closure is registered in the accepted root, required endpoint
audit and replay list. The repository-wide accepted-package check is a
separate gate; this component receipt does not claim a new pass of that
larger package.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/LonelinessHyperplaneMain.lean` (1.0 KB)

```lean
import Conjectures.LonelinessHyperplaneExceptionalQuasipolynomial
import Conjectures.LonelinessHyperplaneDenominatorQuasipolynomial
import Conjectures.LonelinessHyperplaneProbability
import Conjectures.LonelinessHyperplaneEndpointDensity
import Conjectures.LonelinessHyperplaneFixedShift
import Conjectures.LonelinessHyperplaneShiftLaw
import Conjectures.LonelinessHyperplaneHaarValue
import Conjectures.LonelinessHyperplaneRateSharpness
import Conjectures.LonelinessHyperplaneSubspaceClassification

/-! Complete statement inventory for the fixed-hyperplane note: the actual
uniform probability estimate, fixed and independent-shift laws, exact
positive-box denominator and subthreshold numerator quasipolynomials,
sharpness of the inverse-box-size rate, and the endpoint frequency.

This root only joins the original statements and their proofs. Acceptance
requires the strict source, axiom, and independent-kernel gate for its entire
import closure. No result status follows from this import file alone. -/
```

