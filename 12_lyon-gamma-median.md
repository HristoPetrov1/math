# 12. Lyon 伽马中位数猜想

- **英文原名**: Lyon's conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/lyon-gamma-median/`
- **Matched Lean Files**: None

---

## 文字说明与证明

### `README.md`

# Lyon’s conjecture

Status: complete proposed computer-assisted proof; not formalized.

Complete proposed proof of the strict decrease of

```math
A(a)=2^{1/a}m(a)-a,\qquad a>0,
```

where $`m(a)`$ is the median of the unit-scale gamma distribution of shape $`a`$. This is the monotonicity conjecture retained in Lyon’s 2023 paper and explicitly still open in arXiv:2611.14429v1, November 2026.

The proof covers the entire positive half-line. The ranges $`a\le1/10`$ and $`a\ge7`$ are proved analytically. On $`[1/10,7]`$, an exact integer certificate proves 4258 median enclosures and uses convexity to verify the derivative inequality on 4256 adjacent real intervals. The certificate is an essential component of the proof. It is not a finite sampling claim, a proof of selected parameter values, or a Lean formalization.

## Files

- [PROOF.md](PROOF.md): statement, analytic tails, real-interval criterion, and all enclosure formulas.
- [verify.py](verify.py): standard-library verifier using integer endpoints and outward rounding.
- [medians.json](medians.json): proposed rational median brackets, all checked rather than trusted by the verifier.
- [SOURCES.md](SOURCES.md): source scope, prior-art search, and limitations.
- [ROOT_REVIEW.md](ROOT_REVIEW.md): independent analytic/code review and complete certificate replay.
- [ALGEBRA_REVIEW.md](ALGEBRA_REVIEW.md): independent proof review and successful exact certificate replay.

## Reproduce

```text
python3 verify.py
```

The first complete run passed all 4258 median brackets and all 4256 interval inequalities. The minimum certified interval margin was

```math
\frac{38316221661991044002598352939471477}
{340282366920938463463374607431768211456}>0.
```

The verifier also checks the elementary constant bounds used by the analytic tails. The certificate runs in about one to two minutes on the research container. No nonstandard Python packages are needed. Approximate quantiles were used only to propose the JSON brackets; the verifier independently proves every bracket with convergent series and signed remainder bounds.

## Status

Issue [#196](https://github.com/1337isnot1337/solved-conjectures/issues/196) records the reservation and proof checkpoints. Independent mathematical review and an independent exact certificate replay passed. The completed source audit found no earlier resolution, with its search limits recorded explicitly. The root reviewer independently checked the full proof and replayed the complete exact certificate. This package makes no separately counted claim about Lyon’s newer function $`C`$, beta-median bounds, or interpolation inequalities.

### `PROOF.md`

# Lyon’s conjecture

Status: proposed complete proof, with an exact integer certificate on one compact interval. Two independent mathematical reviews and complete certificate replays passed. The completed prior-resolution audit is recorded in SOURCES.md. No Lean verification is used.

## Statement

Let $`m(a)`$ be the unique median of the unit-scale gamma distribution with shape $`a>0`$, so that

```math
P(a,m(a))=\frac12,
\qquad
P(a,x)=\frac1{\Gamma(a)}\int_0^x t^{a-1}e^{-t}\,dt.
```

Lyon’s conjecture states that

```math
A(a)=2^{1/a}m(a)-a
```

is strictly decreasing on the entire positive half-line. The [2023 paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0288601) retains this conjecture, and the introduction and Section 3 of [arXiv:2611.14429v1](https://arxiv.org/abs/2611.14429), dated 10 November 2026, explicitly say it remains open.

We prove $`A'(a)<0`$ everywhere. The ranges $`0<a\le1/10`$ and $`a\ge7`$ have analytic proofs. An exact integer certificate covers every real parameter in the intervening closed interval.

## Established ingredients

We use the following published theorems, with exactly the common unit-scale convention:

1. $`0<m'(a)<1`$ for all $`a>0`$: Berg and Pedersen, *The Chen–Rubin conjecture in a continuous setting*, Theorem 3.3; [primary preprint](https://arxiv.org/pdf/math/0411282).
2. $`m''(a)>0`$ for all $`a>0`$: Berg and Pedersen, *Convexity of the median in the gamma distribution*, Theorem 1.1; [primary preprint](https://arxiv.org/pdf/math/0609442).
3. $`m(a)>a-1/3`$: Chen and Rubin’s bound, also recorded and used in the first Berg–Pedersen paper.

Only the first derivative bound is needed on the large tail. Convexity is used exclusively to extend finitely many strict inequalities over whole real intervals.

Put $`L=\log2`$ and $`v(a)=e^{L/a}m(a)`$, so $`A=v-a`$. We use the elementary rational bounds

```math
\frac{693}{1000}<L<\frac7{10},
\qquad \pi^2<10,
\qquad \gamma>\frac{57}{100},
\qquad \log(3/2)<\frac{41}{100},
\tag{1}
```

Here $`\gamma`$ is Euler’s constant. The logarithm and $`\pi`$ bounds follow from the series certified below. For the Euler-constant bound, the elementary integral comparison gives $`\gamma>H_{100}-\log101`$, and the certificate verifies that this last expression exceeds $`57/100`$.

## The small-parameter range

Fix $`0<a\le1/10`$, and write $`m=m(a)`$. Define

```math
E(a,m)=a\int_0^1 t^{a-1}e^{-mt}\,dt,
\qquad
g(a)=\frac{\log\Gamma(1+a)}a.
```

The median equation is $`m^aE(a,m)=\Gamma(1+a)/2`$, and hence

```math
\log v=g(a)-\frac{\log E(a,m)}a.
```

The derivative of $`g`$ satisfies

```math
g'(a)=\int_0^1 t\psi'(1+at)\,dt
\le\frac{\psi'(1)}2=\frac{\pi^2}{12}<\frac56.
\tag{2}
```

Here $`\psi'(x)=\sum_{n\ge0}(x+n)^{-2}`$ is positive and decreasing.

At fixed $`a,m`$, put $`q=-E_m/E`$. Since this is a weighted mean of $`t\in(0,1)`$, we have $`0<q<1`$. Integration by parts gives

```math
E(a,m)=e^{-m}+m\int_0^1 e^{-mt}t^a\,dt,
```

so partial differentiation with respect to $`a`$ yields

```math
0\le-E_a(a,m)
=m\int_0^1 e^{-mt}t^a(-\log t)\,dt
\le\frac{m}{(a+1)^2}.
\tag{3}
```

Also $`e^{-m}\le E\le1`$. All differentiations are justified by integrable logarithmic majorants locally in $`a>0`$.

Differentiating the median equation, and then subtracting $`L/a^2`$ from $`m'/m`$, gives the exact identity

```math
\frac{v'}v=
\frac{a g'(a)+\log E/a-E_a/E+Lm q/a^2}{a-mq}.
\tag{4}
```

We first establish the small-parameter bound needed in (4), independently of Lyon’s published bounds. Put $`x_0=(2/3)e^{-L/a}`$. Since $`\psi'(1+t)<5/3`$,

```math
\log\Gamma(1+a)
=-\gamma a+\int_0^a(a-t)\psi'(1+t)\,dt
\le-\gamma a+\frac56a^2.
```

For $`j=1,3`$, the function $`e^{-L/a}a^{-j}`$ is increasing on $`(0,1/10]`$, because its logarithmic derivative is $`(L-ja)/a^2>0`$. Thus $`x_0/a\le5/768`$. From $`E(a,x_0)\ge e^{-x_0}`$ and (1),

```math
\begin{aligned}
\log(2P(a,x_0))
&\ge a\log(2/3)-x_0-\log\Gamma(1+a)\\
&\ge a\left(\gamma-\log(3/2)-\frac56a-\frac{x_0}{a}\right)\\
&>a\left(\frac4{25}-\frac1{12}-\frac5{768}\right)
=\frac{449a}{6400}>0.
\end{aligned}
```

Therefore $`P(a,x_0)>1/2`$, so $`m<x_0`$ and

```math
v<\frac23,
\qquad m<\frac23e^{-L/a}.
```

The same monotonicity calculation now gives

```math
m<\frac1{1536},\qquad
\frac ma<\frac5{768},\qquad
\frac m{a^3}<\frac{125}{192}.
\tag{5}
```

In particular $`a-mq>a-m>0`$ and $`e^m<2`$. Dropping the nonpositive term $`\log E/a`$ from (4), and applying (2), (3), and (5), gives

```math
\begin{aligned}
v'
&\le\frac{v}{1-m/a}
\left(g'(a)+\frac{m e^m}{a(a+1)^2}+\frac{Lm}{a^3}\right)\\
&<\frac{2/3}{1-5/768}
\left(\frac56+\frac{10}{768}
+\frac7{10}\frac{125}{192}\right)
=\frac{2000}{2289}<1.
\end{aligned}
```

Thus $`A'=v'-1<0`$ throughout the small range.

## The large-parameter range

For $`a\ge7`$, the established bounds $`m'<1`$ and $`m>a-1/3`$ imply

```math
A'(a)
<e^{L/a}\left(1-\frac La+\frac{L}{3a^2}\right)-1.
\tag{6}
```

For every $`t>0`$, Taylor’s formula with its integral remainder gives
$`e^{-t}>1-t+t^2/2-t^3/6`$. Taking $`t=L/a`$ shows

```math
e^{-L/a}-\left(1-\frac La+\frac{L}{3a^2}\right)
>\frac{L}{6a^3}\left(a(3L-2)-L^2\right)>0.
```

For the final sign, (1) gives

```math
a(3L-2)-L^2
\ge7(3L-2)-L^2
>7\left(3\frac{693}{1000}-2\right)-\frac{49}{100}
=\frac{63}{1000}>0.
```

Equation (6) now yields $`A'(a)<0`$ on the entire large range.

## A finite criterion covering a real interval

Let $`0<a<b<c`$. Suppose strict enclosures

```math
\ell_t<m(t)<u_t\qquad(t=a,b,c)
```

have been certified. Convexity and monotonicity imply, for every real $`x\in[a,b]`$,

```math
m'(x)\le\frac{m(c)-m(b)}{c-b}
<\frac{u_c-\ell_b}{c-b},
```

and

```math
e^{-L/x}+\frac{Lm(x)}{x^2}
\ge e^{-L/a}+\frac{Lm(a)}{b^2}
>e^{-L/a}+\frac{L\ell_a}{b^2}.
```

It is therefore sufficient to check the strict inequality

```math
\frac{u_c-\ell_b}{c-b}
<e^{-L/a}+\frac{L\ell_a}{b^2}.
\tag{7}
```

Indeed, (7) gives $`m'(x)<e^{-L/x}+Lm(x)/x^2`$, which is exactly $`A'(x)<0`$ after multiplication by $`e^{L/x}`$.

This implication is the reason finite arithmetic verifies all real parameters in a cell, rather than only its endpoints.

## Exact certificate on the remaining compact interval

The file `medians.json` contains rational brackets at 4258 rational nodes. The nodes are specified independently of the file by the following integer recurrence:

```math
N_0=100000,\qquad
N_{i+1}=\min\{7000000,N_i+\lfloor N_i/1000\rfloor\}
```

until $`N_i=7000000`$, followed by the extra node $`7007000`$. Set $`a_i=N_i/10^6`$. The 4256 consecutive cells ending at $`7`$ cover exactly $`[1/10,7]`$; the one extra node supplies the final forward secant.

Each proposed median bracket has denominator $`10^{12}`$ and width at most $`4\cdot10^{-12}`$. The verifier treats all these brackets as untrusted input. At every node it proves

```math
P(a_i,\ell_i)<\frac12<P(a_i,u_i),
```

then checks (7) for every consecutive triple. Strict increase of $`P(a_i,x)`$ in $`x`$ turns the first pair of inequalities into a valid median bracket.

Run the certificate with a standard-library Python interpreter:

```text
python3 verify.py
```

### Arithmetic and truncation rules

Every interval endpoint is an integer divided by $`2^{128}`$. Every addition, multiplication, reciprocal, and division uses integer floor and ceiling operations, so rounding is always outward. No floating-point operation participates in any mathematical assertion. The displayed elapsed time is diagnostic only.

Logarithms use power-of-two reduction followed by 64 terms of

```math
\log y=2\sum_{j=0}^{63}\frac{r^{2j+1}}{2j+1}+R,
\qquad r=\frac{y-1}{y+1},\quad 1\le y\le2,
\quad 0\le R\le\frac{2r^{129}}{129(1-r^2)}.
```

The constant $`\pi`$ is enclosed using Machin’s identity and 64 terms of each alternating arctangent series, with the first omitted term bounding the error. Positive exponentials use the constant term and 40 nonconstant Taylor terms after dividing the argument by 16, a geometric majorant for the positive tail, and four squarings. Reciprocation supplies the required negative exponential.

For $`\log\Gamma(1+a)`$, the verifier uses recurrence from $`z=a+17`$ and Stirling’s expansion through the $`B_{16}`$ term. For real positive $`z`$, its remainder is positive and bounded above by

```math
\frac{B_{18}}{18\cdot17\,z^{17}}
=\frac{43867}{244188\,z^{17}}.
```

This is the standard signed remainder bound for real positive arguments, recorded in [DLMF 5.11(ii)](https://dlmf.nist.gov/5.11#ii). It also follows directly by integrating the finite alternating expansion of the arctangent in Binet’s formula.

Finally the absolutely convergent positive expansion [DLMF 8.11.4](https://dlmf.nist.gov/8.11.E4) gives

```math
P(a,x)=\frac{x^a e^{-x}}{\Gamma(1+a)}
\sum_{n\ge0}\frac{x^n}{(a+1)_n}.
```

The verifier retains terms through $`n=80`$. If $`t_n=x^n/(a+1)_n`$, the remaining tail is at most

```math
\frac{t_{81}}{1-x/(a+82)},
```

because the successive ratios decrease. The denominator is positive for every bracket used. The sign of the rigorously enclosed $`\log(2P)`$ certifies each CDF comparison.

Thus the certificate has finitely many explicit integer inequalities, each accompanied by a mathematical enclosure rule. The analytic tails and the interval criterion together prove the entire conjecture once these inequalities pass. The certificate is an essential part of this computer-assisted proof, rather than an optional numerical illustration.

### `SOURCES.md`

# Source and prior-resolution audit

Audit date: 2026-11-21. Scope: Lyon’s monotonicity conjecture for $`A(a)=2^{1/a}m(a)-a`$, on all $`a>0`$. No earlier proof or disproof of this exact assertion has been located in the sources examined. This is a bounded search report, not a proof that no inaccessible or unindexed work exists.

## Original and current primary statements

| Source | Inspected scope | Relevance |
|---|---|---|
| Richard F. Lyon, [*On closed-form tight bounds and approximations for the median of a gamma distribution*](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0251626), PLOS ONE 16(5), e0251626 (2021) | Full publisher article; formulation of the transformed median | Introduces the transformed function and reports its apparent monotonicity; the paper distinguishes numerical support from proof. |
| Richard F. Lyon, [*Tight bounds for the median of a gamma distribution*](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0288601), PLOS ONE 18(9), e0288601 (2023) | Theorems U6/L8, discussion of interpolation, and conclusion | Proves endpoint bounds for the transformed median while expressly retaining its decreasing monotonicity as conjectural. Those endpoint bounds alone do not give its derivative sign. |
| Richard F. Lyon, [*Analytic and optimized approximations to the median of the gamma distribution*](https://arxiv.org/abs/2611.14429), v1, submitted 10 November 2026; [full PDF](https://borowiecki.dev/pdf/2611.14429) | Introduction, Section 3, Appendices A/B, and references | Explicitly states that the monotonicity conjecture for $`A`$ remains open. The later function $`C`$ has a separate unproved increasing property and is not treated as equivalent. |
| Richard F. Lyon, [*On the median of the beta distribution in relation to the median of the gamma distribution*](https://borowiecki.dev/pdf/2610.39202), arXiv:2610.39202v1, 29 October 2026 | Gamma-median comparison in Section 6 and Theorem 3, summary of results | Proves the crossing bound involving $`\log2/(2^{1/a}-1)`$. This is a comparison of function values, not a proof of the derivative inequality for $`A`$. |

The target is the entire published monotonicity assertion, with a strict derivative conclusion. It is not the already-proved pair of constant bounds, the older Chen–Rubin conjecture about $`m(a)-a`$, or a new parameter-restricted variant.

## Established inputs and nearby results

- Berg and Pedersen, [*The Chen–Rubin conjecture in a continuous setting*](https://arxiv.org/pdf/math/0411282), Methods and Applications of Analysis 13(1), 63–88 (2006), DOI 10.4310/MAA.2006.v13.n1.a4: Theorem 3.3 proves $`0<m'<1`$; the paper records the Chen–Rubin bound $`a-1/3<m(a)`$. These facts are inputs to the large-parameter proof, not the target itself.
- Berg and Pedersen, [*Convexity of the median in the gamma distribution*](https://arxiv.org/pdf/math/0609442), Arkiv för Matematik 46, 1–6 (2008), DOI 10.1007/s11512-006-0037-2: Theorem 1.1 proves $`m''>0`$, used to extend endpoint secants over real intervals.
- [DLMF 5.11.1 and 5.11(ii)](https://dlmf.nist.gov/5.11): Stirling expansion and the signed first-neglected-term bound at positive real arguments. The certificate uses eight terms after shifting the argument by sixteen.
- [DLMF 8.11.4](https://dlmf.nist.gov/8.11.E4): the positive, absolutely convergent incomplete-gamma expansion. The certificate supplies an explicit geometric bound for its remaining tail.
- Principia Math in Progress, [*The McKay Type I median: strict monotonicity and correction of a conjectured lower bound*](https://principia-math.com/api/ws/files/31f48fc760fd14252b7ec826f376e59e), 12 September 2026: full five-page proof inspected. It changes a weighting parameter between two independent gamma variables, with fixed shape. Its endpoint gamma bounds do not prove monotonicity of Lyon’s shape-dependent transform.

A search also surfaced Gaunt–Ouimet, *Bounds for the median of the generalized hyperbolic and related distributions*, arXiv:2609.20212. The available search record concerns variance-gamma and McKay medians. Attempts to retrieve the full primary PDF from arXiv and two mirrors failed, so this audit does not represent that text as inspected. The newer November primary source still explicitly states the exact Lyon target is open.

## Literature searches

Both available web search engines were used, with recent searches in the stronger engine. Queries included the original and current titles and identifiers, author plus gamma median plus monotonicity, the transformed expression, and combinations of proof, conjecture, decreasing, counterexample, and resolution. Additional searches were directed at public proof archives and GitHub.

The returned exact target discussions were the 2021, 2023, and November 2026 primary sources. Older Chen–Rubin proofs concern the unscaled difference between mean and median. Recent beta-median and McKay-median results were examined as described above. No matching full resolution was found.

Representative query strings:

```text
"Lyon" "gamma median" monotonicity proof
"Lyon" median "conjecture" decreasing
"gamma median" "monotonicity" proof conjecture 2026
"2^{1/k}" "median" "conjecture"
"Lyon" "gamma" "median" "proof" monotonicity
"Lyon" "median" "MathDB"
"Lyon" "median" "monotonicity" "github.com"
"gamma median" "conjecture" "solved"
```

## Repository history and issue audit

The local repository’s `HISTORY.md`, `research/`, `README.md`, and `CONTENTS.md` were searched for Lyon, gamma-median variants, both PLOS identifiers, and arXiv:2611.14429. No prior target entry was found.

Global GitHub issue searches used the exact author/topic combination and the original/current paper identifiers, including narrower searches inside `the-omega-institute/trureturing` and `1337isnot1337/solved-conjectures`.

- The sole older hit for Lyon in this repository was [issue #139](https://github.com/1337isnot1337/solved-conjectures/issues/139). Its body and all 192 comments were fetched in two pages. The only relevant string match was an `ens-lyon.fr` link in an unrelated invariant-factor algorithm discussion. It contains no gamma-median resolution.
- Global DOI searches found [VBA probability issue #7](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/7) and [issue #14](https://github.com/danielep71/VBA-PROBABILITY-DISTRIBUTIONS/issues/14). Both complete bodies were inspected; both had zero comments. They cite Lyon’s published bounds as possible numerical checks or starting estimates. Neither claims a monotonicity proof.
- Searches for the exact author and median monotonicity inside the trureturing issues found no exact target. Broader searches produced unrelated geometry, quantum-information, and coordination issues, not a target-specific solution.
- The new reservation [issue #196](https://github.com/1337isnot1337/solved-conjectures/issues/196) and its subsequent checkpoint are our own disclosures and are excluded from the prior-art evidence.

Complete, nontruncated local path trees were searched for Lyon, gamma-median, and equivalent filename forms:

| Public archive tree | Entries |
|---|---:|
| PrincipiaMathOrg/math-solutions | 2095 |
| trureturing Problems | 2190 |
| trureturing Blueprint S0 | 1459 |
| trureturing Blueprint S1 | 2794 |
| trureturing S3 Analytic | 1508 |
| trureturing S3 Zeros | 341 |
| trureturing S3 Combinatorics | 5872 |
| trureturing S3 HilbertOperators | 38 |
| trureturing Evidence | 14 |
| trureturing X_Frontier | 2 |

No matching target path appeared. This is a filename audit, not a claim to have read every archived proof. The complete public `APPLICATIONS.md` and `theory/versions/v022/THEORY_v022.tex` of [pudim-project/pudim-ai-demo-zetalaw](https://github.com/pudim-project/pudim-ai-demo-zetalaw) were also searched for Lyon and gamma-median phrases; none appeared.

Global GitHub code searches were rate-limited repeatedly. One successful search for the exact PLOS identifier `0288601` returned many unrelated numerical-data matches and the [open-problems catalog source index](https://github.com/10m-u/open-problems-catalog/blob/main/sources/L.md). Its linked [entries Q3197 and Q3198](https://github.com/10m-u/open-problems-catalog/blob/main/problems/mathematics/probability-stochastic-processes-part-2.md#q3197) were then read in full. Q3197 records this exact monotonicity question as open after a literature check dated 8 October 2026; Q3198 is the separate rational-interpolation problem. The catalog is a secondary discovery aid, not a mathematical input. A narrower code query adding `gamma` was blocked by HTTP 429. Neither blocked queries nor unexamined result pages are counted as negative evidence. The independent algebra reviewer performed separate current-source and archive-path searches and reported the same absence of a located prior resolution.

## Priority assessment

The exact assertion remains expressly open in a primary source submitted eleven days before this audit. The checked prior literature, repository history, matching issues, and available archive indexes revealed no earlier resolution. The proposed result therefore passes the searches completed so far, subject to the stated limitations and any later-discovered prior work. Mathematical correctness is reviewed separately from this priority assessment.

---

## 对应的 Lean 4 代码

_该猜想暂无 Lean 4 形式化代码。_
