# 26. Ferreira–Simon 对角 Mittag–Leffler 猜想

- **英文原名**: Ferreira–Simon's diagonal Mittag–Leffler conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/ferreira-simon-diagonal/`
- **Matched Lean Files**: None

---

## 文字说明与证明

### `README.md`

# Ferreira–Simon's diagonal Mittag–Leffler conjecture

The function $`\alpha\mapsto E_{\alpha,\alpha}(-1)`$ is strictly increasing throughout $`0<\alpha<1`$:

```math
E_{\alpha,\alpha}(-1)<E_{\beta,\beta}(-1)
\qquad(0<\alpha<\beta<1).
```

This proves the full conjecture in Remark 5(b) of Ferreira and Simon, [*Mittag-Leffler functions and convex ordering*, arXiv:2512.04940v1](https://arxiv.org/pdf/2512.04940), printed page 14. The argument minus one is part of the original statement; the proof covers the whole real parameter interval.

The classical Pollard integral expresses the diagonal value as an expectation. Its classical sine quantile has a logarithm whose absolute value strictly decreases with the parameter. Pairing reciprocal quantiles gives a bounded integrand with a definite derivative sign. The resulting pointwise comparison proves strict monotonicity, the endpoint limits zero and $`1/e`$, and the source's proposed bound on a crossing point.

- [Complete proof](PROOF.md)
- [Sources and exact-scope comparisons](SOURCES.md)
- [Independent priority audit](PRIOR-AUDIT.md)
- [Independent mathematical audit](AUDIT.md)
- [Issue 171](https://github.com/1337isnot1337/solved-conjectures/issues/171)

The analytic proof uses no numerical tests or computer algebra. The independent audit reconstructs the integral normalization, quantile Jacobian, parameter derivative and strict integral comparison. The classical quantile is credited to James's *Lamperti-type laws*.

Status: complete proposed proof, independently reviewed internally; unrefereed. No earlier resolution was found in the sources checked. Search limits and a later paper available only through an extracted version are recorded explicitly. The endpoint limits and crossing consequence are not separate resolution claims.

**Lean status:** none.

### `PROOF.md`

# Ferreira–Simon's diagonal Mittag–Leffler conjecture

Date: 21 November 2026. Status: complete proposed proof, independently checked within the research campaign. A separate source audit records the prior-resolution search and its limits. The note is unrefereed.

## Statement

For positive parameters, define

```math
E_{\alpha,\beta}(z)=\sum_{n=0}^{\infty}\frac{z^n}{\Gamma(\alpha n+\beta)},
\qquad E_\alpha=E_{\alpha,1}.
```

Ferreira and Simon, *Mittag-Leffler functions and convex ordering*, [arXiv:2512.04940v1](https://arxiv.org/pdf/2512.04940), Remark 5(b), printed page 14, conjecture that the diagonal value at minus one increases with the parameter throughout the unit interval.

**Theorem.** For every pair of real parameters satisfying $`0<\alpha<\beta<1`$, one has

```math
E_{\alpha,\alpha}(-1)<E_{\beta,\beta}(-1).
```

This is the entire parameter-monotonicity conjecture in that remark. The fixed argument minus one is part of the original statement; the proof covers every allowed real parameter and does not infer a theorem from a numerical case.

## 1. A bounded integral for the diagonal value

We use the classical Pollard representation, stated as equation (8) in the source:

```math
E_\alpha(-x^\alpha)=\int_0^\infty e^{-xr}g_\alpha(r)\,dr,
\qquad
g_\alpha(r)=
\frac{\sin(\pi\alpha)}{\pi}
\frac{r^{\alpha-1}}{r^{2\alpha}+2\cos(\pi\alpha)r^\alpha+1},
\quad x\ge0.
```

Here $`0<\alpha<1`$ and $`g_\alpha`$ is a probability density. Its normalization also follows from the change of variables in the next section.

Differentiating the defining entire series gives

```math
\alpha E_\alpha'(z)=E_{\alpha,\alpha}(z).
```

Differentiating the integral at $`x=1`$ is justified by domination: for $`1/2\le x\le3/2`$, the absolute derivative is at most $`r e^{-r/2}g_\alpha(r)`$, and the first factor is bounded. Consequently,

```math
E_{\alpha,\alpha}(-1)
=\int_0^\infty r e^{-r}g_\alpha(r)\,dr.
\tag{1}
```

The factors of alpha cancel in the chain rule. In particular, there is no extra factor of alpha in (1).

## 2. A common quantile parametrization

For $`0<u<1`$, put

```math
Q_\alpha(u)=
\left[
\frac{\sin(\pi\alpha u)}
     {\sin(\pi\alpha(1-u))}
\right]^{1/\alpha}.
\tag{2}
```

This classical quantile is given by Lancelot F. James, [*Lamperti-type laws*](https://arxiv.org/pdf/0708.0618), Proposition 2.3(ii), equation (2.13). It is a strictly increasing map of the unit interval onto the positive half-line. We verify its change-of-variables formula directly.

Write $`a=\pi\alpha`$, $`\theta=au`$, and $`y=r^\alpha`$. Then

```math
y=\frac{\sin\theta}{\sin(a-\theta)},
\qquad
\frac{dy}{d\theta}=\frac{\sin a}{\sin^2(a-\theta)}>0,
```

and the elementary sine identity

```math
y^2+2(\cos a)y+1
=\frac{\sin^2a}{\sin^2(a-\theta)}
```

yields

```math
g_\alpha(r)\,dr
=\frac{\sin a}{\pi\alpha}\,
\frac{dy}{y^2+2(\cos a)y+1}
=\frac{d\theta}{a}=du.
\tag{3}
```

The endpoint values of $`y`$ are zero and infinity. Thus (1) becomes

```math
E_{\alpha,\alpha}(-1)
=\int_0^1 Q_\alpha(u)e^{-Q_\alpha(u)}\,du.
\tag{4}
```

The identity $`Q_\alpha(1-u)=Q_\alpha(u)^{-1}`$ will make the integrand monotone after pairing complementary points.

## 3. The logarithmic quantile contracts

Fix $`1/2<u<1`$ and define

```math
s_\alpha(u)=\log Q_\alpha(u)
=\frac{\log\sin(\pi\alpha u)
       -\log\sin(\pi\alpha(1-u))}{\alpha}.
```

It is strictly positive, because

```math
\sin(\pi\alpha u)-\sin(\pi\alpha(1-u))
=2\cos(\pi\alpha/2)\sin(\pi\alpha(u-1/2))>0.
```

Consider

```math
h(z)=z\cot z-\log\sin z,\qquad 0<z<\pi.
```

Its derivative is

```math
h'(z)=-z\csc^2z<0.
```

Therefore

```math
\frac{\partial s_\alpha(u)}{\partial\alpha}
=
\frac{h(\pi\alpha u)-h(\pi\alpha(1-u))}{\alpha^2}<0.
\tag{5}
```

Both arguments of $`h`$ lie in its stated interval, and the first is larger. Thus the positive logarithmic quantile strictly decreases with alpha. By reciprocal symmetry, its absolute value decreases on the other half of the unit interval as well.

## 4. Pairing the integral

For $`s\ge0`$, set

```math
f(s)=\frac12\left[e^{s-e^s}+e^{-s-e^{-s}}\right].
```

For every $`s>0`$,

```math
2f'(s)
=e^{s-e^s}(1-e^s)
-e^{-s-e^{-s}}(1-e^{-s})<0.
\tag{6}
```

Both terms on the last line are strictly negative. Pairing $`u`$ with $`1-u`$ in (4) gives

```math
E_{\alpha,\alpha}(-1)
=2\int_{1/2}^1 f(s_\alpha(u))\,du.
\tag{7}
```

If $`0<\alpha<\beta<1`$, equation (5) gives $`s_\beta(u)<s_\alpha(u)`$ for every $`u\in(1/2,1)`$. Equation (6) reverses this inequality for $`f`$. Integrating the resulting strict pointwise inequality in (7) proves the theorem. All integrands are bounded by $`1/e`$, so no convergence issue is involved.

## 5. Endpoints and the source's zero bound

For each fixed $`u\in(1/2,1)`$, the logarithmic quantile tends to infinity as alpha decreases to zero, since the sine ratio tends to $`u/(1-u)>1`$. It tends to zero as alpha increases to one, by the identity $`\sin(\pi u)=\sin(\pi(1-u))`$. Dominated convergence in (7) therefore gives

```math
\lim_{\alpha\downarrow0}E_{\alpha,\alpha}(-1)=0,
\qquad
\lim_{\alpha\uparrow1}E_{\alpha,\alpha}(-1)=e^{-1}.
```

The source's Proposition 1 says that

```math
x^{\beta-1}E_{\beta,\beta}(-x^\beta)
-x^{\alpha-1}E_{\alpha,\alpha}(-x^\alpha)
```

is positive precisely between its two positive zeros, denoted there by $`y_{\alpha,\beta}`$ and $`z_{\alpha,\beta}`$. The theorem makes this expression positive at one, so $`z_{\alpha,\beta}>1`$. Together with the already proved Theorem B, this gives the complete bound proposed in Remark 5(b):

```math
x_{\alpha,\beta}<1<z_{\alpha,\beta}.
```

This consequence is not counted as a separate conjecture.

## Attribution and scope

The Pollard density and the sine quantile are classical. The proof includes the exact substitution and both derivative-sign arguments, so the new application can be checked without a numerical package. It proves the full real-parameter statement, not a finite sample of alpha values.

This assertion is distinct from the mean-normalized convex ordering proved in the source's Theorem C and from its Remark 7(b) stochastic-order conjecture. The latter has a separate Poisson-series proof in this research campaign. The present proof does not depend on it.

The [source audit](SOURCES.md) records searches for an earlier resolution of this exact assertion and the limits of those searches. No Lean work is performed.

### `SOURCES.md`

# Sources and scope checks

Date: 2026-11-21. This file supplements [PRIOR-AUDIT.md](PRIOR-AUDIT.md), which records the independent web and archive searches, exact catalogue blobs, and comparison statements.

## Exact target

Rui A. C. Ferreira and Thomas Simon, [*Mittag-Leffler functions and convex ordering*, arXiv:2512.04940v1](https://arxiv.org/html/2512.04940v1), Remark 5(b), printed page 14, proposes increasing dependence on $`\alpha`$ of $`E_{\alpha,\alpha}(-1)`$ throughout $`0<\alpha<1`$. The notation is

```math
E_{\alpha,\beta}(z)=\sum_{n=0}^{\infty}\frac{z^n}{\Gamma(\beta+\alpha n)}.
```

The conjecture is an assertion for the entire interval. [AUDIT.md](AUDIT.md) verifies that the candidate proof establishes the full assertion with strict inequality.

Equation (8) of the source supplies the integral representation used in the proof. Its derivative at argument one gives the required diagonal value. The independent review checked that no factor of $`\alpha`$ is missing.

## Quantile attribution

Lancelot F. James, [*Lamperti-type laws*, Annals of Applied Probability 20 (2010), 1303–1340](https://arxiv.org/pdf/0708.0618), [DOI 10.1214/09-AAP660](https://doi.org/10.1214/09-AAP660), Proposition 2.3(ii), equation (2.13), gives the quantile used here. The displayed inverse distribution function is a classical ingredient, not a new formula claimed by this work. Its parameter derivative and its application to the paired function in the proof are given explicitly in the manuscript.

James's Section 2.5 also describes logarithms of Lamperti variables and their hyperbolic characteristic functions. The relevant section and the exact quantile proposition were read directly from the primary PDF. No exact diagonal monotonicity assertion was identified there.

## Related parameter-monotonicity theorem

Ravshan Ashurov and Ilyoskhuja Sulaymonov, [*Monotonicity in the parameter of the Mittag-Leffler function and determining the fractional exponent of the subdiffusion equation*, arXiv:2501.01724v2](https://arxiv.org/pdf/2501.01724), revised 28 April 2025, was read directly. Theorem 3.6 proves decreasing dependence on the order for the function $`t^{\rho-1}E_{\rho,\rho}(-t^\rho)`$ only when $`\rho\in[\rho_0,1]`$ and

```math
0<t\leq\min\left(2^{-1/\rho_0},e^{-13/6}\right).
```

This is a small-time theorem and does not include $`t=1`$. Its different direction is consistent with the crossing behavior discussed in the Ferreira–Simon source. Theorem 3.5 concerns the corresponding single-parameter function on a different small-time interval. Neither theorem settles the diagonal value at minus one.

The [current arXiv version record](https://arxiv.org/abs/2512.04940) for the conjecture's source listed only v1 when checked. Root searches also used the exact source identifier, author names, Remark 5(b), diagonal monotonicity, and Lamperti order/peakedness formulations in both web engines. No exact earlier resolution was found.

## Stable-mixture and stable-ratio follow-ups

The focused Lamperti searches returned Nomvelo Karabo Sibisi's [*Distributions based on Stable Mixtures and Gamma-Stable Convolutions*, arXiv:2507.06665](https://arxiv.org/abs/2507.06665). Its archived source was inspected at [this pinned source file](https://github.com/AlexenderSokolov/cross-theory-formal-database/blob/3b9207c03d9dc146f393f68bcb683bbc4583979a/editable-corpus/sources/181281/source0.tex), blob `dc68cfb348f7768645d9718a92941cb02380f4c0`. It concerns mixture and convolution representations. No occurrence of the exact conjecture, Ferreira–Simon attribution, source identifier, or logarithmic peakedness assertion was found in that source.

A later concrete lead was Nomvelo Karabo Sibisi and Sibusiso Sibisi, [*Representation-free Densities of Ratios and Powers of Stable Variables*, arXiv:2609.22952](https://arxiv.org/abs/2609.22952), first posted 19 September 2026; an indexed record identifies version 3. Direct requests for the arXiv PDF and HTML, both unversioned and versioned, failed with `DisabledError`. The abstract was available through web search.

The archived version-3 statement and proof extraction was then obtained from [tamnd/arxiv](https://github.com/tamnd/arxiv/blob/e8cb5df247e0be403f5989ce429cca249ead7178/analysis/objects/2609/2609.22952.md), blob `5775a0318462d89ede8308439ea693473b74fa00`. All labeled definitions, remarks, theorem, corollary, and proposition statements in that extraction were inspected. They give moments, density representations, and Laplace/Stieltjes transforms of stable products, ratios, and occupation-time variables. They do not assert parameter monotonicity of $`E_{\alpha,\alpha}(-1)`$ or a logarithmic peakedness theorem. A text search of the entire extraction found no `Ferreira`, `Simon`, `2512`, `conject`, or `peaked` occurrence; its only monotonicity-language occurrence concerns complete monotonicity in the Laplace variable of a different expression.

This resolves the specific later-paper lead at the level of the available extracted statements. It is not a claim that the blocked original typeset body or every unlabeled paragraph has been inspected.

## Search limits

The independent searches and direct catalogue checks in [PRIOR-AUDIT.md](PRIOR-AUDIT.md) found no exact prior resolution. They include both web engines, focused searches for the exact diagonal target and stronger Lamperti order properties, and public solution archives. Broad GitHub queries were capped and noisy, and are not treated as exhaustive. One global GitHub search for `2609.22952` failed; the failure is not counted as a negative result. A more focused source search and direct retrieval of the version-3 extraction supplied the follow-up evidence above.

These observations support proceeding with the proof while keeping the priority statement bounded: no earlier resolution was found in the sources checked. They do not prove the absence of all unpublished, unindexed, or inaccessible work.

---

## 对应的 Lean 4 代码

_该猜想暂无 Lean 4 形式化代码。_
