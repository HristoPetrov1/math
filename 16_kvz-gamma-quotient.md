# 16. Karp–Vishnyakova–Zhang 伽马商猜想

- **英文原名**: Karp–Vishnyakova–Zhang's gamma-quotient conjecture
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/kvz-gamma-quotient/`
- **Matched Lean Files**: `lean/Conjectures/KVZGamma.lean`

---

## 文字说明与证明

### `README.md`

# Karp–Vishnyakova–Zhang's gamma-quotient conjecture

The all-order sign-regularity assertion is proved for every positive parameter difference. The proof also gives the exact signature and the integer-parameter rank cutoff. The source's proposed fixed order-three signature is corrected within the same theorem.

## Result

Set $`\delta=c-d>0`$. For every ordered grid with positive denominator arguments, the kernel

```math
K(x,y)=\frac{\Gamma(c+x+y)}{\Gamma(d+x+y)}
```

is sign regular of every order. If $`\delta`$ is not an integer, every order-$`r`$ determinant is nonzero with sign

```math
\varepsilon_r(\delta)
=\mathop{\mathrm{sgn}}\left[
(-1)^{\binom r2}\prod_{j=0}^{r-1}\delta^{\underline j}
\right].
```

Here the underlined exponent denotes a falling factorial and its order-zero value is one. For $`\delta=m`$ a positive integer, the signs through order $`m+1`$ are $`(-1)^{\binom r2}`$, and all larger minors vanish.

In particular, the third-order sign is positive when $`0<\delta<1`$, negative when $`\delta>1`$, and zero when $`\delta=1`$. The fixed signature $`(+,-,-)`$ suggested in the source is therefore incorrect on the first interval. This correction is not counted as a separate conjecture resolution.

## Proof mechanism

The gamma-density kernel

```math
G(a,u)=\frac{u^{a-1}e^{-u}}{\Gamma(a)}
```

is strictly totally positive. The power kernel $`(u+v)^\delta`$ has the stated sign sequence, as follows from an explicit Wronskian and Rolle's theorem. The exact identity

```math
\frac{\Gamma(x+y+\delta)}{\Gamma(x+y)}
=\int_0^\infty\int_0^\infty
G(x,u)(u+v)^\delta G(y,v)\,du\,dv
```

transfers those signs to the quotient through two continuous Cauchy–Binet formulas. The proof includes absolute-integrability and strictness arguments, so it applies to every order without a limiting numerical claim.

## Lean verification

Lean proves the literal kernel `Gamma(c+x+y) / Gamma(d+x+y)` for
arbitrary real `c`, `d`, and strictly increasing real node grids, assuming
only `c>d` and `d+x_i+y_j>0`. A proved translation to two positive grids
preserves every matrix entry. The empty determinant is included.

Write `delta=c-d`. For positive noninteger `delta`, every order is strict.
The determinant sign is the sign of
`(-1)^(r.choose 2) * product(j=0..r-1, falling(delta,j))`, with the empty
falling factorial equal to one. For a positive integer `delta=m`, minors
through order `m+1` are nonzero with sign `(-1)^(r.choose 2)`; every larger
minor vanishes. The third-order sign is the sign of `delta^2*(1-delta)`.
It is positive for `0<delta<1`, zero at `delta=1`, and negative for `delta>1`.
Thus the source's fixed third-order signature is corrected within this theorem.

The proof derives the all-order Wronskian criterion by exact mean-value
reductions, proves the power and gamma-density determinant signs, and
establishes the literal double gamma integral with its integrability
hypotheses. Two determinant composition arguments prove the final signs.
No unformalized Wronskian or composition theorem is assumed.

All 15 sources passed strict checks. The exact owned/private axiom audit
covers 195 declarations, 176 theorem declarations, and 54 private declarations, including all 62 required endpoints.
Only `propext`, `Classical.choice`, and `Quot.sound` occur. The pinned stock
checker replayed the exact frozen closure. The combined repository gate
and hosted validation remain separate pending checks.

See the [verification receipt](../../docs/verification/lean-kvz-20261121/receipt.json) and [formal theorem](../../lean/Conjectures/KVZGamma.lean).

## Files and verification

- [PROOF.md](PROOF.md) contains the complete proof, including the Wronskian criterion, translated domains, and integer rank.
- [NOVELTY.md](NOVELTY.md) records the exact source, related results, public-solution checks, and access limits.
- [verify.py](verify.py) is a standard-library exact rational diagnostic. Run `python results/kvz-gamma-quotient/verify.py` from the repository root.
- [Independent analysis audit](../../research/kvz-gamma-quotient/AUDIT-ANALYSIS.md) and [root audit](../../research/kvz-gamma-quotient/AUDIT-ROOT.md) record two separate internal reviews.

The verifier passes 115 exact rational checks. It verifies half-integer signs, integer rank cutoffs, and integer gamma-moment normalizations. As a small certificate for the order-three correction, at $`\delta=1/2`$ and $`x_i=y_i\in\{1/2,3/2,5/2\}`$, the determinant is $`5\pi^{3/2}/8192>0`$. Finite checks are supplementary to the general proof.

The target appears in Section 3, item 11 of [Karp–Vishnyakova–Zhang](https://arxiv.org/html/2408.01755v2), published in Results in Mathematics 80 (2025), 112, DOI [10.1007/s00025-025-02431-4](https://doi.org/10.1007/s00025-025-02431-4). No earlier complete resolution was found in the inspected sources. Internal reviews are complete; outside peer review is not claimed.

Coordination: [issue 97](https://github.com/1337isnot1337/solved-conjectures/issues/97).

### `PROOF.md`

# Karp–Vishnyakova–Zhang's gamma-quotient conjecture

Status: complete proof with two independent internal mathematical reviews. The theorem proves all-order sign regularity and gives the parameter-dependent signature. The source's separate fixed order-three signature is corrected. No outside peer review is claimed. See NOVELTY.md for the bounded prior-resolution audit.

## 1. Statement and scope

The source is Karp, Vishnyakova, and Zhang, *Unimodality preservation by ratios of functional series and integral transforms*, [arXiv:2408.01755](https://arxiv.org/html/2408.01755v2), Section 3, item 11; [published version](https://dmkrp.wordpress.com/wp-content/uploads/2025/05/karp-anna-vishnyakova-and-yi-zhang.pdf), Results in Mathematics 80 (2025), 112, DOI [10.1007/s00025-025-02431-4](https://doi.org/10.1007/s00025-025-02431-4).

For a real kernel $`K(x,y)`$, sign regularity of all orders means that, at each order $`r`$, all determinants

```math
\det[K(x_i,y_j)]_{i,j=1}^r,
\qquad x_1<\cdots<x_r,\quad y_1<\cdots<y_r,
```

have one common weak sign. Strict sign regularity means that these determinants never vanish. A kernel is strictly totally positive when all these signs are positive.

Write

```math
F_\delta(s)=\frac{\Gamma(s+\delta)}{\Gamma(s)},
\qquad s>0,\quad\delta>0.
```

**Theorem.** If $`\delta`$ is not an integer, the kernel $`F_\delta(x+y)`$ on the positive quadrant is strictly sign regular of every order. At order $`r`$ its signature is

```math
\varepsilon_r(\delta)
=\mathop{\mathrm{sgn}}\left[
(-1)^{\binom r2}\prod_{j=0}^{r-1}\delta^{\underline j}
\right],
\qquad
\delta^{\underline0}=1,\qquad
\delta^{\underline j}=\delta(\delta-1)\cdots(\delta-j+1).
\tag{1}
```

If $`\delta=m`$ is a positive integer, all minors through order $`m+1`$ are nonzero with sign $`(-1)^{\binom r2}`$, and all larger minors vanish.

Consequently, for arbitrary real $`c>d`$,

```math
K_{c,d}(x,y)=\frac{\Gamma(c+x+y)}{\Gamma(d+x+y)}
\tag{2}
```

has the same signature on every Cartesian domain where $`d+x+y>0`$. The conclusion also applies to each finite ordered grid satisfying this positivity condition.

The proof uses the gamma convolution identity and two continuous determinant composition formulas. Both component sign calculations are proved below.

## 2. A Wronskian criterion with its proof

Let $`f_1,\ldots,f_r`$ be smooth real functions on an interval. Define their initial Wronskians by

```math
W_k(t)=\det[f_j^{(i-1)}(t)]_{i,j=1}^k,
\qquad 1\leq k\leq r.
```

**Lemma.** Suppose every $`W_k`$ is everywhere nonzero. Then

```math
\det[f_j(t_i)]_{i,j=1}^r\ne0
\qquad(t_1<\cdots<t_r),
```

and its sign is the sign of $`W_r`$.

**Proof.** We first prove by induction that every nonzero linear combination of the first $`k`$ functions has at most $`k-1`$ distinct zeros. This is immediate for $`k=1`$ because $`f_1=W_1`$ never vanishes.

Divide a proposed linear combination of $`k`$ functions by $`f_1`$ and differentiate. The resulting functions, apart from the vanished constant term, are

```math
g_j=\left(\frac{f_{j+1}}{f_1}\right)',
\qquad 1\leq j\leq k-1.
```

Their initial Wronskians satisfy

```math
W(g_1,\ldots,g_\ell)
=\frac{W(f_1,\ldots,f_{\ell+1})}{f_1^{\ell+1}}.
\tag{3}
```

To verify (3), use the identity $`W(af_1,\ldots,af_n)=a^nW(f_1,\ldots,f_n)`$, obtained from the triangular Leibniz-rule matrix, with $`a=1/f_1`$. The resulting first column is the constant function one; expansion along that column leaves the Wronskian of the derivatives of the remaining functions.

Thus all initial Wronskians of the $`g_j`$ are nonzero. If the original combination has $`k`$ distinct zeros, Rolle's theorem gives at least $`k-1`$ distinct zeros of its derivative after division by $`f_1`$. The induction hypothesis permits at most $`k-2`$, unless that derivative is identically zero. In the latter case the nonvanishing Wronskian makes all coefficients except the first zero, and the original combination is a nonzero multiple of $`f_1`$, again impossible.

A vanishing evaluation determinant would give such a combination with $`r`$ distinct zeros. Hence the determinant never vanishes. The ordered-node domain is connected, so its sign is constant. Let its nodes coalesce to an interior point $`t`$. Taylor expansion gives

```math
\det[f_j(t_i)]
=\frac{W_r(t)}{\prod_{i=0}^{r-1}i!}
\prod_{i<j}(t_j-t_i)
+o\!\left(\prod_{i<j}(t_j-t_i)\right)
```

along equally spaced coalescing nodes. The Vandermonde factor is positive, proving the asserted sign. This proves the lemma.

## 3. The power kernel

Fix $`0<v_1<\cdots<v_r`$ and put $`f_j(u)=(u+v_j)^\delta`$ for $`u>0`$. Direct differentiation and a Vandermonde determinant give

```math
\begin{aligned}
W_k(u)
&=\left(\prod_{i=0}^{k-1}\delta^{\underline i}\right)
\left(\prod_{j=1}^k(u+v_j)^\delta\right)
\det[(u+v_j)^{-(i-1)}]_{i,j=1}^k\\
&=(-1)^{\binom k2}
\left(\prod_{i=0}^{k-1}\delta^{\underline i}\right)
\left(\prod_{j=1}^k(u+v_j)^{\delta-k+1}\right)
\prod_{i<j}(v_j-v_i).
\end{aligned}
\tag{4}
```

If $`\delta`$ is not an integer, every factor in (4) is nonzero. The lemma proves

```math
\mathop{\mathrm{sgn}}
\det[(u_i+v_j)^\delta]_{i,j=1}^r
=\varepsilon_r(\delta)
\qquad(0<u_1<\cdots<u_r).
\tag{5}
```

If $`\delta=m`$ is a positive integer, this proof works through $`r=m+1`$, where all the falling factorials in (4) are positive. For larger orders, the rank is at most $`m+1`$ because each column is a polynomial in $`u`$ of degree $`m`$. This proves exactly the integer case stated for the power kernel.

## 4. The gamma-density kernel is strictly totally positive

For $`a,u>0`$, define

```math
G(a,u)=\frac{u^{a-1}e^{-u}}{\Gamma(a)}.
\tag{6}
```

For increasing positive $`a_i`$ and $`u_j`$, positive row and column factors reduce its determinant to

```math
\det[e^{a_i\log u_j}]_{i,j=1}^r.
```

For increasing $`a_i`$, the initial Wronskians of the functions $`e^{a_i t}`$ are

```math
e^{(a_1+\cdots+a_k)t}\prod_{i<j}(a_j-a_i)>0.
```

The lemma applied at the increasing nodes $`\log u_j`$ proves positivity of the transposed evaluation determinant. Therefore $`G`$ is strictly totally positive at every order. Transposing a square matrix does not change its determinant.

## 5. The gamma convolution identity

For $`x,y,\delta>0`$,

```math
F_\delta(x+y)
=\int_0^\infty\int_0^\infty
G(x,u)(u+v)^\delta G(y,v)\,du\,dv.
\tag{7}
```

Indeed, substitute $`r=u+v`$ and $`t=u/(u+v)`$. The Jacobian is $`r`$, and the right side becomes

```math
\frac{1}{\Gamma(x)\Gamma(y)}
\left(\int_0^\infty e^{-r}r^{x+y+\delta-1}\,dr\right)
\left(\int_0^1t^{x-1}(1-t)^{y-1}\,dt\right)
=\frac{\Gamma(x+y+\delta)}{\Gamma(x+y)}.
```

All integrands are nonnegative and integrable. The identity is also the positive $`\delta`$th moment of the sum of two independent gamma random variables.

## 6. Determinant composition and strictness

For completeness, the continuous Cauchy–Binet identity used here is

```math
\det\left[\int A_i(t)B_j(t)\,dt\right]_{i,j=1}^r
=\int_{t_1<\cdots<t_r}
\det[A_i(t_j)]_{i,j=1}^r
\det[B_j(t_i)]_{i,j=1}^r\,dt_1\cdots dt_r.
\tag{8}
```

It follows by expanding both determinants, applying Fubini, and partitioning the full product domain into the $`r!`$ ordered regions. The simultaneous permutation of the integration variables changes the sign of each determinant, so their product is symmetric; the $`r!`$ factor from the full-domain formula cancels upon restricting to one ordered region. We only use (8) when all expanded terms are absolutely integrable.

Apply (8) twice to (7). For increasing positive $`x_i`$ and $`y_j`$,

```math
\begin{aligned}
\det[F_\delta(x_i+y_j)]_{i,j=1}^r
={}&\int_{0<u_1<\cdots<u_r}
\int_{0<v_1<\cdots<v_r}
\det[G(x_i,u_j)]_{i,j=1}^r\\
&\qquad\times\det[(u_i+v_j)^\delta]_{i,j=1}^r
\det[G(y_i,v_j)]_{i,j=1}^r\,d\boldsymbol v\,d\boldsymbol u.
\end{aligned}
\tag{9}
```

The transpose in the second gamma factor has already been removed because it leaves the determinant unchanged.

Absolute integrability follows directly from expansion. For all positive $`u,v`$,

```math
(u+v)^\delta\leq(1+u)^\delta(1+v)^\delta.
```

Each term of the expanded integrand in (9) is therefore bounded in absolute value by a product of gamma densities times a polynomial-power weight in each variable. All such one-dimensional integrals are finite. There are only finitely many expansion terms, so the required Fubini operations are valid.

If $`\delta`$ is not an integer, the first and third determinants in (9) are strictly positive everywhere on the ordered domain. The middle determinant is everywhere nonzero with sign $`\varepsilon_r(\delta)`$ by (5). Thus the entire integrand has that strict sign. It is continuous on the ordered domain, which has positive measure. Its integral has the same strict sign.

For an integer $`\delta=m`$, the same argument proves strictness through order $`m+1`$. Beyond that order the middle determinant vanishes identically. Equation (9) then proves vanishing of every larger minor. This also agrees with the elementary identity $`F_m(s)=s(s+1)\cdots(s+m-1)`$.

This proves the theorem for the positive quadrant.

## 7. Translation and the source's parameters

Let $`\delta=c-d>0`$. Given an ordered grid satisfying $`d+x_i+y_j>0`$, its smallest argument is $`d+x_1+y_1>0`$. Choose real $`a,b`$ with

```math
a+b=d,\qquad x_1+a>0,\qquad y_1+b>0.
```

Such a choice exists: the permissible interval for $`a`$ is

```math
-x_1<a<d+y_1,
```

which is nonempty by the assumed positivity. All $`x_i+a`$ and $`y_j+b`$ are positive and remain strictly increasing. Then

```math
K_{c,d}(x_i,y_j)=F_\delta((x_i+a)+(y_j+b)).
```

The theorem already proved applies to this grid. The shifts need not be chosen uniformly for all grids because the signature depends only on $`\delta`$ and the order, not on the shifts. This proves the stated full parameter and domain claim.

## 8. The order-three signature correction is not a separate result

The source separately proposes a fixed order-three signature $`(+,-,-)`$. Formula (1) gives

```math
\varepsilon_1=+1,\qquad
\varepsilon_2=-1,\qquad
\varepsilon_3=-\mathop{\mathrm{sgn}}(\delta-1).
```

Consequently the strict order-three signature is $`(+,-,+)`$ when $`0<\delta<1`$, and $`(+,-,-)`$ when $`\delta>1`$. At $`\delta=1`$, every order-three minor is zero. The full sign-regularity conjecture is true with its parameter-dependent signature; the fixed-sign subsidiary statement is false on the first parameter interval.

The argument covers every order and every positive parameter difference. The parameter intervals and integer rank distinction describe the full theorem, not a sequence of separate conjecture claims.

## 9. Review and priority status

The full written proof was independently reviewed by the root and analysis agents. Both reviews passed without a mathematical correction. The separate [analysis audit](../../research/kvz-gamma-quotient/AUDIT-ANALYSIS.md) records the source scope, Wronskian calculation, composition normalization, integrability, strictness, and integer rank. The [root audit](../../research/kvz-gamma-quotient/AUDIT-ROOT.md) records the second review and additional source checks.

The power kernel, gamma convolution identity, and continuous Cauchy–Binet method are classical ingredients. The result scope is the exact named gamma-quotient statement with its complete signature. The [novelty audit](NOVELTY.md) records the inspected primary results, related public solution bodies, search coverage, and access limits. No earlier complete resolution was found in that inspected material; this is a bounded search conclusion.

The standard-library [exact diagnostic verifier](verify.py) checks rationally normalized half-integer gamma minors, integer-shift rank, and integer moment normalizations. It is supplementary; the proof above establishes the full theorem without finite computation.

Coordination and commit receipts: [issue 97](https://github.com/1337isnot1337/solved-conjectures/issues/97).

### `NOVELTY.md`

# Karp–Vishnyakova–Zhang's gamma-quotient conjecture: source and novelty audit

Audit date: 20 November 2026.

## Exact target and conclusion

Section 3, item 11 of Karp, Vishnyakova, and Zhang proposes that

```math
\frac{\Gamma(c+x+y)}{\Gamma(d+x+y)}
```

is sign regular of every order when $`c>d`$, in the positive-argument setting. It separately suggests the fixed third-order signature $`(+,-,-)`$. The complete proof in this directory establishes the all-order statement, gives its parameter-dependent signature, and explains the correction to that subsidiary sign claim.

No earlier complete resolution of this exact all-order gamma-quotient statement was found in the inspected sources and searches below. This is a bounded literature conclusion, not a guarantee that no earlier proof exists. The gamma convolution identity, power-kernel signs, Wronskian method, and continuous determinant composition are classical ingredients. They are not claimed as new methods.

The theorem is one full result for every positive parameter difference. The integer rank distinction and the sign changes between parameter intervals are parts of that theorem. They are not counted as separate conjectures.

## Primary source and version history

| Source | Inspected statement and relevance |
| --- | --- |
| [arXiv:2408.01755v1](https://arxiv.org/html/2408.01755v1), August 2024, Section 3, item 11 | States the gamma-quotient sign-regularity suggestion. It also proposes a separate general product-closure conjecture as a possible route. |
| [Karp's October 2024 seminar slides](https://math.bas.bg/wp-content/uploads/2024/10/JointSeminarSlides-20241015.pdf) | Discusses the positive reciprocal-parameter ratio and the sign-regularity questions. This is contemporary author evidence, not a proof of the present direction. |
| [arXiv:2408.01755v2](https://arxiv.org/html/2408.01755v2), March 2025, Section 3, item 11, printed page 9 | Retains the all-order gamma-quotient statement and the fixed third-order signature. The separate product-closure conjecture is retained as prose. |
| [Published author PDF](https://dmkrp.wordpress.com/wp-content/uploads/2025/05/karp-anna-vishnyakova-and-yi-zhang.pdf), Section 3, item 11, printed pages 13–14 | The root agent directly inspected the journal text and confirmed the same assertions, without a restriction $`c-d>1`$ on the proposed third-order signature. |
| [Journal record](https://doi.org/10.1007/s00025-025-02431-4) | Results in Mathematics 80 (2025), article 112; published 20 May 2025. |

The proof makes the positive-argument domain explicit. It does not make any assertion across poles of the gamma function. The sign-regularity conjecture is independent of the general product-closure belief. The latter is false, as documented separately in [issue 94](https://github.com/1337isnot1337/solved-conjectures/issues/94); that does not resolve this quotient's specific determinant signs.

## Nearby primary theorems checked

The analysis agent read the first three papers below and recorded the precise theorem scopes in [its independent audit](../../research/kvz-gamma-quotient/AUDIT-ANALYSIS.md). The root agent separately inspected the later items in its source audit.

| Primary source | Actual scope and distinction |
| --- | --- |
| Grover–Panwar–Reddy, *Positivity properties of some special matrices*, [arXiv:2002.08703](https://arxiv.org/pdf/2002.08703), LAA 596 (2020), 203–215, DOI [10.1016/j.laa.2020.03.008](https://doi.org/10.1016/j.laa.2020.03.008) | Theorem 2.11 proves strict total positivity for the gamma-sum kernel. Corollary 2.12 gives the inverse-beta kernel by positive row and column scalings. Neither is the shifted quotient of two gamma-sum kernels. |
| Grover–Panwar, *Bidiagonal decompositions and total positivity of some special matrices*, [full PDF](https://files.ele-math.com/articles/oam-16-41.pdf), Operators and Matrices 16 (2022), 545–558 | Treats powers of $`1+xy`$, negative powers of the Cauchy kernel, and mean matrices. These are relevant classical ingredients, not an identified theorem for the target quotient. DOI [10.7153/oam-2022-16-41](https://doi.org/10.7153/oam-2022-16-41). |
| Delgado–Peña, *High relative accuracy with some special matrices related to gamma and beta functions*, [full publisher text](https://onlinelibrary.wiley.com/doi/full/10.1002/nla.2494), NLAA 30 (2023), e2494 | Section 3, Theorem 3, repeats gamma-sum total positivity; Theorem 4 gives decompositions on unit-spaced grids. Section 4 treats inverse-beta matrices. These do not imply the target by a positive row/column scaling. |
| Koumandos–Pedersen, *Some two-parameter families of generalized Bernstein functions*, [arXiv:2507.03551v1](https://arxiv.org/html/2507.03551v1) | Concerns normalized reciprocal gamma ratios and generalized Bernstein/Thorin properties. The inspected full text has no theorem establishing all-order Hankel sign regularity of the present quotient. Its definition of generalized Bernstein order must not be replaced by a claim about one fixed higher derivative. |
| Karp–Prilepkina, *Completely monotonic gamma ratio and infinitely divisible H-function of Fox*, [arXiv:1501.05388](https://arxiv.org/abs/1501.05388) | Studies logarithmic complete monotonicity and representing measures for gamma products. Such positive-Laplace results concern different parameter directions and do not provide the alternating, parameter-dependent signs here. This scope was checked from the primary abstract and its use in the source paper. |
| Khare, entrywise-calculus survey, [arXiv:2511.08406](https://arxiv.org/abs/2511.08406) | The root agent inspected the 2026 author record and this survey. No exact gamma-quotient resolution was located. Entrywise total-positivity preservation is not the same operation as the integral composition used here. |

The opposite parameter direction $`d>c>0`$ is a positive beta-moment kernel and was already known to be strictly totally positive in the source. It is excluded from the new-result scope. Ordinary positive gamma and inverse-beta total positivity are also excluded.

## Public solution bodies and recent related work

The search did not stop at page titles or abstract claims where relevant public result bodies were available.

1. The current [Pudim application ledger](https://github.com/pudim-project/pudim-ai-demo-zetalaw/blob/main/APPLICATIONS.md) was read through the repository contents interface. The relevant entries have different targets: APP-0080 is the positive Jackson gamma kernel; APP-0024 concerns a normalized gamma-quotient Bernstein property; APP-0017/0031 concern a four-gamma Bernstein assertion; APP-0029/0034 concern scalar log-gamma critical points. None is the additive Hankel quotient considered here.
2. Salazar, [arXiv:2606.31647](https://arxiv.org/abs/2606.31647), *Order-Moment Transport and Hankel Determinants in Special-Function Inequalities*, explicitly advertises a proof for the positive Jackson gamma kernel, together with Mills-ratio, Tricomi, and Coulomb applications. Its accessible current abstract was inspected. Full PDF and HTML retrieval failed for all reviewing agents, so this paper is not represented as fully inspected. The accessible description does not claim the present gamma-quotient result.
3. The [TrureTuring Bessel-ratio record](https://www.trureturing.org/research/karp-vishnyakova-zhang-2025-bessel-ratio-log-concavity/) concerns a different conjecture from the same paper and already contains a disproof. That target is excluded. The root also checked the separate public Karp–Prilepkina Meijer-function zero-count disproof; it has a different function and assertion.
4. The current [rbajaj5 result index](https://github.com/rbajaj5/a183068-supercongruence/blob/main/RESULT_INDEX.md) was retrieved in full and searched for gamma, Hankel, sign regularity, and the source authors. The gamma-quotient hits concern factorial-ratio integrality and supercongruence towers. The exact inspected blob was `0c435bacce1a502ce902d61f9786aee27db6f507`; it has no matching target entry. This is an index-level exclusion, not a claim to have read that entire repository.
5. The public question [Does this gamma-ratio moment inequality hold?](https://math.stackexchange.com/questions/5141806/does-this-gamma-ratio-moment-inequality-hold) concerns signed moments of products $`(a-j)/(a+j+1)`$ against a specific measure. Its displayed question is different and supplies no proof of the present kernel assertion.

The source authors' records were also checked. [Karp's publication page](https://dmkrp.wordpress.com/publications/) lists work through August 2026 and retains the 2025 paper without an identified subsequent gamma-quotient resolution. The root inspected [Khare's publication record](https://math.iisc.ac.in/~khare/papers.html) and related 2026 material. Author-page absence is supporting search context, not proof of novelty.

## Search coverage and limitations

Both available search engines were used. The algebra lane alone searched more than twenty combinations, including:

- `"gamma quotient" "sign regular"` and the corresponding hyphenated and ratio forms;
- `"gamma quotient" "total positivity"`;
- `"gamma ratio" "Hankel" "sign"`;
- `"Gamma(c+x+y)" "c>d"`;
- the three source authors with gamma, proof, solution, conjecture, and correction;
- `"gamma transform" "sign regular"` and gamma-ratio Chebyshev determinant terms;
- exact-name searches restricted to GitHub and TrureTuring;
- source-paper and public-solution searches for Karp–Vishnyakova–Zhang.

The root and analysis agents ran independent searches and checked the primary scopes listed above. Retrieved hits were compared with the actual two-variable quotient and the all-order property, rather than treated as matches because they contain gamma functions or determinants.

No exact earlier complete resolution was identified. The inaccessible full Salazar manuscript remains an explicit limit. None of the inspected primary theorem statements or accessible public solution bodies supplies the result. Future specialist review could identify an older theorem or a more direct published deduction.

## Review receipts

The full proof candidate was committed as `04ab22fc69f72cefa88c229a105ef12536ff7dbc`. The analysis audit is commit `562fb3c861f07c4ec9ee43e60d792edafba2f289`; its issue receipt is `7048531921`. The root independently reviewed the complete written argument and found no mathematical gap. Final publication preserves the mathematics of that reviewed draft and adds documentation and exact diagnostics.

See [issue 97](https://github.com/1337isnot1337/solved-conjectures/issues/97) for the source questions, independent reviews, and final commit receipts.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/KVZGamma.lean` (8.6 KB)

```lean
module

public import Conjectures.KVZGammaCompositionGamma
public import Mathlib.Basic.Real.Sign
public import Mathlib.Tactic.FinCases

/-!
# All-order sign regularity of the source gamma quotient

The source parameters and arbitrary real node grids are retained. Positivity
is required only for the denominator arguments `d + x_i + y_j`. A translation
splits those arguments into positive nodes, so the integral proof covers the
whole stated domain. Noninteger parameters give strict signs at every order;
positive integer differences give the exact rank cutoff.
-/

@[expose] public section

namespace KVZGamma

open Matrix Set
open scoped BigOperators

noncomputable section

/-- The literal shifted gamma quotient from the source. -/
def sourceKernel (c d x y : ℝ) : ℝ := Real.Gamma (c + x + y) / Real.Gamma (d + x + y)

theorem sourceKernel_eq (c d x y : ℝ) : sourceKernel c d x y =
    Real.Gamma (c + x + y) / Real.Gamma (d + x + y) := by
  simp only [sourceKernel]

/-- Positive denominator sums can be split into two strictly ordered positive
tuples without changing any sum. -/
theorem positive_translation {r : ℕ} (hr : 0 < r) (d : ℝ)
    (x y : Fin r → ℝ) (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    ∃ a b : Fin r → ℝ, StrictMono a ∧ StrictMono b ∧
      (∀ i, 0 < a i) ∧ (∀ j, 0 < b j) ∧
      ∀ i j, a i + b j = d + x i + y j := by
  let z : Fin r := ⟨0, hr⟩
  let e : ℝ := (d + x z + y z) / 2
  let a : Fin r → ℝ := fun i => x i - x z + e
  let b : Fin r → ℝ := fun j => y j - y z + e
  have he : 0 < e := div_pos (hargs z z) (by norm_num)
  have hz (i : Fin r) : z ≤ i := Nat.zero_le i.val
  refine ⟨a, b, ?_, ?_, ?_, ?_, ?_⟩
  · intro i j hij
    dsimp [a]
    linarith [hx hij]
  · intro i j hij
    dsimp [b]
    linarith [hy hij]
  · intro i
    dsimp [a]
    linarith [hx.monotone (hz i)]
  · intro j
    dsimp [b]
    linarith [hy.monotone (hz j)]
  · intro i j
    dsimp [a, b, e]
    ring

theorem sourceKernel_eq_gammaQuotient {c d x y a b : ℝ}
    (hsum : a + b = d + x + y) :
    sourceKernel c d x y = gammaQuotient (c - d) a b := by
  have hnum : a + b + (c - d) = c + x + y := by rw [hsum]; ring
  unfold sourceKernel gammaQuotient
  rw [hnum, hsum]

/-- The exact source signature on every ordered grid in the full domain. -/
theorem source_det_mul_signature_pos {r : ℕ} (c d : ℝ) (hcd : d < c)
    (x y : Fin r → ℝ) (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j)
    (hfall : ∀ i : Fin r, falling (c - d) i.val ≠ 0) :
    0 < Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
      powerSignature (c - d) r := by
  by_cases hr : r = 0
  · subst r
    simp [Matrix.det_isEmpty, powerSignature]
  · obtain ⟨a, b, ha, hb, hapos, hbpos, hsum⟩ :=
      positive_translation (Nat.pos_of_ne_zero hr) d x y hx hy hargs
    have hmatrix : (Matrix.of fun i j => sourceKernel c d (x i) (y j)) =
        Matrix.of (fun i j => gammaQuotient (c - d) (a i) (b j)) := by
      ext i j
      exact sourceKernel_eq_gammaQuotient (hsum i j)
    rw [hmatrix]
    exact gammaQuotient_det_mul_signature_pos (c - d) (sub_pos.mpr hcd)
      a b ha hb hapos hbpos hfall

/-- Every order is strict when the positive parameter difference is not an
integer. The signature is independent of the chosen ordered grid. -/
theorem source_noninteger_all_orders {r : ℕ} (c d : ℝ) (hcd : d < c)
    (hnot : ∀ m : ℕ, c - d ≠ m) (x y : Fin r → ℝ)
    (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    0 < Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
      powerSignature (c - d) r :=
  source_det_mul_signature_pos c d hcd x y hx hy hargs
    (fun i => falling_ne_zero hnot i.val)

/-- For a positive integer difference, every minor through order `m+1`
has the alternating source signature. -/
theorem source_integer_strict {r m : ℕ} (c d : ℝ) (hcd : d < c)
    (hdiff : c - d = (m : ℝ)) (hr : r ≤ m + 1) (x y : Fin r → ℝ)
    (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    0 < Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
      (-1 : ℝ) ^ (r.choose 2) := by
  have hfall : ∀ i : Fin r, falling (c - d) i.val ≠ 0 := by
    intro i
    rw [hdiff]
    exact (falling_nat_pos (by omega : i.val ≤ m)).ne'
  have hp := source_det_mul_signature_pos c d hcd x y hx hy hargs hfall
  rw [hdiff] at hp
  have hsig := powerSignature_nat_mul_sign_pos hr
  have hmul : 0 <
      (Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
        (-1 : ℝ) ^ (r.choose 2)) *
      (powerSignature (m : ℝ) r * powerSignature (m : ℝ) r) := by
    convert mul_pos hp hsig using 1
    ring
  exact pos_of_mul_pos_left hmul (mul_self_nonneg _)

/-- Every larger minor vanishes for a positive integer parameter difference. -/
theorem source_integer_rank_cutoff {r m : ℕ} (c d : ℝ) (hcd : d < c)
    (hdiff : c - d = (m : ℝ)) (hr : m + 1 < r) (x y : Fin r → ℝ)
    (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) = 0 := by
  have hm : 0 < m := by
    have hm' : (0 : ℝ) < m := by rw [← hdiff]; exact sub_pos.mpr hcd
    exact_mod_cast hm'
  obtain ⟨a, b, _ha, _hb, hapos, hbpos, hsum⟩ :=
    positive_translation (by omega : 0 < r) d x y hx hy hargs
  have hmatrix : (Matrix.of fun i j => sourceKernel c d (x i) (y j)) =
      Matrix.of (fun i j => gammaQuotient (m : ℝ) (a i) (b j)) := by
    ext i j
    simpa only [Matrix.of_apply, hdiff] using
      sourceKernel_eq_gammaQuotient (c := c) (hsum i j)
  rw [hmatrix]
  exact gammaQuotient_nat_det_eq_zero hm hr a b hapos hbpos

/-- A single all-order statement records both exhaustive parameter branches. -/
theorem source_sign_regularity (c d : ℝ) (hcd : d < c) :
    (∀ r : ℕ, ∀ x y : Fin r → ℝ, StrictMono x → StrictMono y →
      (∀ i j, 0 < d + x i + y j) →
      (∀ m : ℕ, c - d ≠ m) →
      0 < Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
        powerSignature (c - d) r) ∧
    (∀ m r : ℕ, c - d = (m : ℝ) → ∀ x y : Fin r → ℝ,
      StrictMono x → StrictMono y → (∀ i j, 0 < d + x i + y j) →
      (r ≤ m + 1 →
        0 < Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) *
          (-1 : ℝ) ^ (r.choose 2)) ∧
      (m + 1 < r →
        Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j)) = 0)) := by
  constructor
  · intro r x y hx hy hargs hnot
    exact source_noninteger_all_orders c d hcd hnot x y hx hy hargs
  · intro m r hdiff x y hx hy hargs
    exact ⟨fun hr => source_integer_strict c d hcd hdiff hr x y hx hy hargs,
      fun hr => source_integer_rank_cutoff c d hcd hdiff hr x y hx hy hargs⟩

private theorem real_sign_eq_of_mul_pos {a b : ℝ} (h : 0 < a * b) :
    Real.sign a = Real.sign b := by
  rcases mul_pos_iff.mp h with hpos | hneg
  · rw [Real.sign_of_pos hpos.1, Real.sign_of_pos hpos.2]
  · rw [Real.sign_of_neg hneg.1, Real.sign_of_neg hneg.2]

/-- The sign of every source minor equals the explicit parameter signature,
including the zero branch at each positive integer difference. -/
theorem source_exact_signature {r : ℕ} (c d : ℝ) (hcd : d < c)
    (x y : Fin r → ℝ) (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    Real.sign (Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j))) =
      Real.sign (powerSignature (c - d) r) := by
  classical
  by_cases hnot : ∀ m : ℕ, c - d ≠ (m : ℝ)
  · exact real_sign_eq_of_mul_pos
      (source_noninteger_all_orders c d hcd hnot x y hx hy hargs)
  · push Not at hnot
    obtain ⟨m, hdiff⟩ := hnot
    by_cases hr : r ≤ m + 1
    · have hdet := real_sign_eq_of_mul_pos
        (source_integer_strict c d hcd hdiff hr x y hx hy hargs)
      have hsignature := real_sign_eq_of_mul_pos
        (powerSignature_nat_mul_sign_pos hr)
      rw [hdiff]
      exact hdet.trans hsignature.symm
    · have hlt : m + 1 < r := Nat.lt_of_not_ge hr
      rw [source_integer_rank_cutoff c d hcd hdiff hlt x y hx hy hargs,
        hdiff, powerSignature_nat_eq_zero hlt]

/-- At order three the parameter polynomial is exactly `δ²(1-δ)`. -/
theorem source_third_order_signature (c d : ℝ) (hcd : d < c)
    (x y : Fin 3 → ℝ) (hx : StrictMono x) (hy : StrictMono y)
    (hargs : ∀ i j, 0 < d + x i + y j) :
    Real.sign (Matrix.det (Matrix.of fun i j => sourceKernel c d (x i) (y j))) =
      Real.sign ((c - d)^2 * (1 - (c - d))) := by
  rw [source_exact_signature c d hcd x y hx hy hargs, powerSignature_three]

end

end KVZGamma
```

