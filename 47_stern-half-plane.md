# 47. Dilcher–Kidwai–Tomkins Stern 多项式猜想

- **英文原名**: Dilcher–Kidwai–Tomkins’s Stern-polynomial conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证+计算辅助 🟢）
- **Directory**: `results/stern-half-plane/`
- **Matched Lean Files**: `lean/Conjectures/SternHalfPlaneContinuant.lean`

---

## 文字说明与证明

### `README.md`

# Dilcher–Kidwai–Tomkins’s Stern-polynomial conjecture

**Proved.** Proves that all zeros of all Stern polynomials lie strictly to the left of Re z = 1. Analytic estimates and an exact compact-region certificate cover all binary run lengths.

- [Complete proof](PROOF.md)
- [Analytic exterior bound](EXTERIOR.md)
- [Exact compact-region checker](check.cpp)
- [Independent audit and earlier work](AUDIT.md)
- [Discovery issue #447](https://github.com/1337isnot1337/solved-conjectures/issues/447)

The [partial Lean formalization](FORMALIZATION.md) checks the actual recurrence, all-index run/continuant reduction and the finite parabolic criterion. The near-one estimates, certified compact region and separate exterior argument remain unformalized. The [independent statement review](LEAN_REVIEW.md) and [scoped receipt](../../docs/verification/lean-stern-half-plane-partial-20261124-162051/receipt.json) record the exact checked scope. This is not a completed Lean formalization.

### `PROOF.md`

# Dilcher–Kidwai–Tomkins Stern-polynomial half-plane conjecture

**Theorem.** Every zero of every Stern polynomial $S_n$, $n\geq1$,
has real part strictly less than 1. Here $S_0=0$, $S_1=1$,
$S_{2n}(z)=zS_n(z)$, and $S_{2n+1}(z)=S_n(z)+S_{n+1}(z)$.

This is the full conjecture in Conjecture 3.1 of
[Dilcher–Kidwai–Tomkins, *Zeros and irreducibility of Stern polynomials*, Publ. Math. Debrecen 90 (2017), 407–433](https://publi.math.unideb.hu/paper/2146/download/10_5486_PMD_2017_7620.pdf#page=7),
and Conjecture 1 of [Altizio, arXiv:2511.03847v1](https://arxiv.org/html/2511.03847v1).
The latter proves nonvanishing on $|z-2|\leq1$. The proof below treats
that disk itself and does not need Altizio's disk theorem.

We prove nonvanishing in three regions:
- $\Re z\geq1$, $|z|\geq2$, by a phased tridiagonal matrix
  ([EXTERIOR.md](EXTERIOR.md)).
- $\Re z\geq1$, $|z-1|\leq1/64$, by an analytic geometric-series estimate.
- The remaining compact region, by a finite exact certificate
  ([check.cpp](check.cpp)) with analytic bounds covering **all** binary
  run lengths. There is no restriction on the index $n$.

We may assume $\Im z\geq0$ by conjugation, and $n$ odd by the even-index
recurrence. The point $z=1$ is immediate from the positive Stern numbers.

## 1. A uniform local criterion

Let $G_a(z)=1+z+\cdots+z^{a-1}$. In $\Re z\geq1$, no $G_a$ vanishes.
The Reznick–Schinzel continuant formula, stated as Altizio's Theorem 3,
expresses $S_n$ for $n$ odd using binary run lengths $a_1,\ldots,a_k$.
The matrix has diagonal $G_{a_i}$ and adjacent-entry products $-z^{a_i}$.
After dividing each row by its diagonal entry, the adjacent-entry
products are $-\rho_{a_i,a_{i+1}}$, where
$$
v_a=G_a(z)^{-1},\quad h=z-1,\quad
\rho_{ab}=\frac{z^a}{G_a(z)G_b(z)}=(h+v_a)v_b.
$$
A symmetric tridiagonal matrix with unit diagonal and adjacent entries
$i\sqrt{\rho_{a_i,a_{i+1}}}$ has the same determinant, by the continuant
recurrence.

It therefore suffices to find one real $\alpha$ with $|\alpha|<\pi/2$
such that, for all positive integers $a,b$,
$$
|\rho_{ab}|-\Re(e^{-2i\alpha}\rho_{ab})\leq\tfrac12\cos^2\alpha.\tag{1}
$$
Indeed, multiply the symmetric matrix by $e^{-i\alpha}$. The diagonal
of its Hermitian part is $\cos\alpha$, and the absolute value of each
adjacent entry is $|\Im(e^{-i\alpha}\sqrt{\rho_{ab}})|\leq\cos\alpha/2$
by (1). The Hermitian form on any vector with coordinate moduli $c_j$
is at least
$$
\cos\alpha\left(\sum_j c_j^2-\sum_{j=1}^{k-1}c_j c_{j+1}\right)
=\frac{\cos\alpha}{2}
\left(c_1^2+c_k^2+\sum_{j=1}^{k-1}(c_j-c_{j+1})^2\right),
$$
strictly positive on nonzero vectors. This is the elementary finite
matrix form of Altizio's parabolic-element-set criterion. Equality in
(1) is allowed.

The classical Onishi inequality, reproduced in Altizio's Theorem 6,
states that $|G_a(z)|\geq|z|^{a-1}$ for $\Re z\geq1$. In particular,
throughout this region,
$$
|v_a|\leq1,\qquad |h+v_a|\leq|z|.\tag{2}
$$

## 2. An explicit neighborhood of 1

Let $R=|h|\in(0,1/64]$, $h=x'+iy$ with $x',y\geq0$, and
$z=r e^{i\theta}$ with $\theta\in[0,\pi/2)$. Write
$\Phi(v)=|v|-\Re v$. It is subadditive, positively homogeneous, and
bounded above by $2|v|$.

We first show that every $v_m$ satisfies
$$
\Phi(v_m)<13/27,
\qquad |v_m|\leq1/2\ (m\geq2),
\qquad |v_m|\leq10/27\ (m\geq3).\tag{3}
$$
If $|G_m|\geq5$, these statements hold at once. Otherwise write
$E=z^m-1$; then $|E|<5R$ and the convergent logarithm of $1+E$ gives
$$
|m\log z-2\pi i k|\leq\frac{5R}{1-5R}<\frac{11}{2}R
$$
for some integer $k\geq0$. If $k=0$, note that
$|\log z|\geq(1-R)R$: the logarithm series gives
$|\log z|\leq-\log(1-R)$, and
$R=|e^{\log z}-1|\leq e^{|\log z|}|\log z|$. Thus $m\leq5$.
For those $m$, the geometric series gives $|G_m-m|\leq16R$
by bounding $|z^j-1|$ by $j(1+R)^{j-1}R$. For $m\geq2$,
$$
\Phi(v_m)\leq
2|v_m-1/m|\leq\frac{32R}{m(m-16R)}<13/27.
$$
Also $|G_2|=|1+z|\geq2$, and for $3\leq m\leq5$,
$|G_m|\geq m-16R\geq 11/4>27/10$. For $m=1$ use $v_1=1$.

If $k\geq1$, then $m\theta\geq619/100$, since
$2\pi-(11/2)/64>619/100$. We have $\theta\leq R$ and
$\log r\geq x'/(1+R)$, so
$x'/R\leq(1+R)(11/2)/m\leq R$. Consequently
$$
y/R\geq1-R^2\geq4095/4096,
\quad \sin\theta/R\geq1-R\geq63/64,
\quad \sin\theta/\theta\geq4095/4096.
$$
Since $\Re z\geq1$, $\log r\geq-\log\cos\theta\geq\sin^2\theta/2$.
Also $\cos(m\theta)\geq1-(11R/2)^2/2\geq255/256$. Using
$r^m-1\geq m\log r$ now gives
$$
\frac{\Re E}{R}
=\frac{(r^m-1)\cos(m\theta)+\cos(m\theta)-1}{R}
\geq\frac{619}{200}\frac{4095}{4096}\frac{63}{64}\frac{255}{256}
-\frac{121}{512}.
$$
Since $G_m=E/h$ and $|\Im E|/R\leq5$, we obtain
$$
-\Im G_m
\geq \frac{4095}{4096}
\left(\frac{619}{200}\frac{4095}{4096}\frac{63}{64}\frac{255}{256}
-\frac{121}{512}\right)-\frac{5}{64}
=\frac{5978842155875}{2199023255552}>\frac{27}{10}.
$$
For a complex number $u$ with imaginary part of absolute value $Y>0$,
writing $q=-\Re u/|u|$ shows that
$$
\Phi(1/u)=\frac{(1+q)\sqrt{1-q^2}}{Y}\leq\frac{3\sqrt3}{4Y}.
$$
The maximum on $[-1,1]$ is at $q=1/2$. For $Y>27/10$ this is
less than $13/27$ using $\sqrt3<26/15$. This proves (3).

We check (1) with $\alpha=0$. If $b=1$,
$\Phi((h+v_a)v_b)\leq R+13/27<1/2$. If $a=1,b\geq2$,
$\Phi((1+h)v_b)\leq13/27+2R|v_b|\leq13/27+R<1/2$.
If both indices are at least 2 and one is at least 3, (3) yields
$|(h+v_a)v_b|<1/4$ and hence the result. The only remaining pair
is $a=b=2$. Here $|v_2-1/2|\leq R/4$, and
$$
|(v_2+h)v_2-1/4|
\leq (1/2+R)R/4+5R/8<R.
$$
Again $\Phi<1/2$. This finishes the region $|z-1|\leq1/64$.

## 3. Exact certificate for the compact region

The target upper-half compact region lies in the box
$[1,2]+i[0,2]$. We partition this box recursively into four dyadic
children. Boxes entirely in $|z-1|\leq1/64$ or $|z|\geq2$ are proved
already. For every other leaf we exhibit a single tangent parameter
$t=\tan\alpha=k/256$, $0\leq k\leq160$, proving (1) simultaneously
for all $z$ in that closed box and all positive $a,b$.

Here are the enclosure steps implemented in [check.cpp](check.cpp).
The unit of fixed-point arithmetic is $1/P$, $P=2^{39}$. A complex
disk has a rounded center and an **upper** radius. All square roots
and rational divisions use outward integer rounding. There is no
floating-point arithmetic in an accepting test.

1. Let $z_0$ be the box center, $\epsilon$ bound $|z-z_0|$ throughout
   the box, $L>1$ be a lower bound for $|z|$ from the lower-left corner,
   and $R_*$ bound $|z-1|$ from the upper-right corner. Boxes without
   $L>1$ are subdivided.
2. Use the exact value $v_1=1$. For $a\geq2$, approximate
   $p_0=z_0^{-a}$ by $q$ by iterated multiplication by the exact rational
   $1/z_0$, rounding each coordinate down. Since $|1/z_0|\leq1$,
   the error after $a$ multiplications is less than $2a/P$.
   If $U_a\geq L^{-a}$ is an upward-rounded bound from successive
   multiplication by $1/L$, then
   $$
   |z^{-a}-q|\leq e=2a/P+aU_a\epsilon/L.
   $$
   This follows by integrating the derivative $-a z^{-a-1}$ along
   the line segment from $z_0$ to $z$ inside the box.
3. Write $p=z^{-a}$ and $h_0=z_0-1$. Then $v_a=h p/(1-p)$. If
   $|1-q|>e$, the disk centered at $h_0q/(1-q)$ with radius
   $$
   \epsilon\frac{|q|+e}{|1-q|-e}
   +\frac{|h_0|e}{(|1-q|-e)|1-q|}
   $$
   encloses $v_a$. This is the triangle inequality after subtracting
   the two fractions, and rounding the center costs at most $2/P$.
   Independently, $|v_a|\leq \min(1,R_*U_a/(1-U_a))$ when $U_a<1$,
   by (2) and the reverse triangle inequality. The center-zero disk
   from this bound is available even if the first estimate fails.
4. Once this latter bound is small enough, one zero-centered disk
   covers **all** remaining indices $a$, because $U_a$ is nonincreasing.
   Thus the finite disk list encloses every $v_a$. Add the $h$ disk
   to get an enclosure for each $h+v_a$, then multiply paired disks.
   The product radius bound is $|A|e_B+|B|e_A+e_Ae_B+2/P$ for
   centers $A,B$ and radii $e_A,e_B$. Bounds from (2) may also
   tighten the moduli.
5. A pair with $|\rho_{ab}|\leq3/20$ satisfies (1) for every tested
   $t\leq160/256$, because $2(3/20)(1+t^2)<1/2$. We omit all such
   pairs using upper modulus bounds. For every other pair, if its
   product disk has center $q$ and radius $e$, prove
   $$
   (1+t^2)(|q|+2e)-(1-t^2)\Re q-2t\Im q\leq1/2.
   $$
   This suffices by the triangle inequality, since the coefficient
   vector of the linear functional on the error has norm $1+t^2$.
   The displayed inequality with $e=0$ and $q=\rho_{ab}$ is exactly
   (1) multiplied by $1+t^2$.

A box is accepted only when all pairs pass for the same $k$. Otherwise
the box is subdivided. The run certifies 1318 boxes and discards 51 analytically covered boxes.
It terminates at depth 15, well below its
failure limit of 19. To reproduce:
```sh
g++ -std=c++17 -O2 -Wall -Wextra check.cpp -o check
./check
```
The checker also passes with `-fsanitize=undefined
-fno-sanitize-recover=all`. All arithmetic bounds, comparisons, and
root enclosures are exact. Combined with Sections 1–2 and
[the exterior proof](EXTERIOR.md), this proves the theorem.

## Prior work and status

The 2017 paper of Dilcher, Kidwai and Tomkins formulates this conjecture
and proves it for several structured classes of indices. Altizio's
2025 preprint and dissertation reference establish disk nonvanishing;
his final section explains that using one parabola for all $\rho_{ab}$
fails at some half-plane points. Our exterior argument instead uses
phases at selected vertices; it does not require a common parabola on
that region. The remaining compact and near-$1$ regions do admit the
common parabola used above. Searches for the original author combination,
the exact half-plane statement, Altizio's paper and its subsequent
citations found no earlier full resolution. Priority is not guaranteed.

### `EXTERIOR.md`

# Stern polynomials: a zero-free unbounded part of the right half-plane

**Partial result.** Let the Stern polynomials be $S_0(z)=0,S_1(z)=1$,
$S_{2n}(z)=zS_n(z)$ and $S_{2n+1}(z)=S_n(z)+S_{n+1}(z)$. For every
positive $n$,
$$
S_n(z)\ne0\qquad(\Re z\geq1,\ |z|\geq2).
$$
The Dilcher–Kidwai–Tomkins conjecture asks for all $\Re z\geq1$.
[Altizio, arXiv:2511.03847v1](https://arxiv.org/html/2511.03847v1)
establishes the disk $|z-2|\leq1$ and describes a failure of its
parabolic-element-set approach at $1+2.5i$. The result here covers that
point and the entire unbounded part, but not the remaining crescent
$\Re z\geq1,\ |z|<2,\ |z-2|>1$. It is not a full solution.

## 1. A tridiagonal test

We can assume $n$ odd and $\Im z\geq0$. For an odd index, Schinzel's
continuant formula (also Altizio's Theorem 3 and Corollary 3) represents
$S_n$ by a continuant with diagonal $G_{a_i}(z)=1+z+\cdots+z^{a_i-1}$ and
off-diagonal products $-z^{a_i}$, where $a_1,\ldots,a_k$ are the positive
binary run lengths. The row-scaled matrix, using row factors
$z^{1-a_i}$, has diagonal
$$
d_i=1+w+\cdots+w^{a_i-1},\qquad w=z^{-1},
$$
and adjacent-entry products $-z^{2-a_{i+1}}$. Its determinant is also
the determinant of the symmetric tridiagonal matrix $T$ with these
diagonal entries and with both entries of edge $i,i+1$ equal to
$i\,z^{(2-a_{i+1})/2}$, where the leading $i$ here means $\sqrt{-1}$.
The equality follows directly from the determinant recurrence.

Set $s=|w|\leq1/2$, $\theta=\arg z\in[0,\pi/2)$, $x=\cos\theta\geq s$
and $c=\theta/2$. Call an edge *heavy* if its successor run length
$a_{i+1}$ is 1. Mark its two endpoints for every heavy edge, and set
$D_{ii}=e^{-i\theta/4}$ at marked vertices, $D_{ii}=1$ elsewhere.
Let $H$ denote the Hermitian part of $DTD$. Its diagonal entries are
$\Re(e^{-ic}d_i)$ at marked vertices and $\Re d_i$ elsewhere. A heavy
edge has pure imaginary entry $i\sqrt{|z|}$ in $DTD$, so is zero in
$H$. We prove that the diagonal of $H$ strictly exceeds the sum of
absolute values of the other entries in each row. Then $H$ is positive
definite, and $DTD$, $T$, and the original continuant are nonsingular.

## 2. Unmarked vertices

All edges incident to an unmarked vertex have successor length
$b\geq2$. For $b=2$ the absolute entry in $H$ is at most
$\sin(\theta/4)<1/2$. For $b=3$ it is at most
$\sqrt{s}\sin(3\theta/4)\leq1/2$. To see the last inequality, replace
$\theta$ by $\arccos s$, square, and use
$\cos(3\arccos(s)/2)=(2s-1)\sqrt{(1+s)/2}$. The resulting inequality
is $(1-2s)(1-2s\sqrt{(1+s)/2})\geq0$. For $b\geq4$ the entry is at most
$s^{(b-2)/2}\leq1/2$.

When $b=4$ this can be improved to $49/100$. It is automatic if
$s\leq49/100$. Otherwise $x\geq s>49/100$ implies $\theta<16/15$,
since the Taylor upper bound for $\cos(16/15)$ is less than $49/100$.
There is at most one marked endpoint, so the entry is bounded by
$s\sin(5\theta/4)\leq\sin(4/3)/2<49/100$; the Taylor upper
bound $u-u^3/6+u^5/120$ at $u=4/3$ verifies the final comparison.

For $a_i=1$, the vertex is first and has at most one edge, so
its diagonal 1 suffices. For $a_i=2$ the diagonal is $>1$.
For $a_i=3$ use $\Re(w+w^2)=sx+s^2(2x^2-1)\geq2s^4>0$.
For $a_i=4$, the real part of $w+w^2+w^3$ increases with $x$,
because its derivative is $s+4s^2x+s^3(12x^2-3)>0$. At $x=s$
it is $-s^4+4s^6\geq-1/108$. The diagonal is thus at least
$107/108$, and the incoming edge, if present, has length 4 and
entry at most $49/100$; the outgoing edge is at most $1/2$.
Their sum is at most $99/100<107/108$.
Finally, if $a_i\geq5$, its diagonal is at least
$107/108-s^4/(1-s)\geq107/108-1/8$. Its incoming edge is
at most $s^{3/2}\leq1/(2\sqrt2)$ and its outgoing edge at most
$1/2$. Their sum is strictly less than the diagonal lower bound.

## 3. Marked vertices

At least one adjacent edge is heavy, so at most one edge contributes
to the off-diagonal row sum. First handle a length-2 edge with both
endpoints marked. Its neighboring edges on both sides must be heavy:
its left endpoint has run length 1 and its right endpoint has run
length 2. Its Hermitian off-diagonal entry has absolute value
$\sin c$. The left diagonal entry is $\cos c>\sin c$. On the right
the diagonal is $\cos c+s\cos(3c)$, which is also greater than
$\sin c$. This is immediate if $\cos(3c)\geq0$. Otherwise use
$s\leq\cos(2c)$, and the identity
$$
\cos c-\sin c+\cos(2c)\cos(3c)
=(\cos c-\sin c)\{1+(\cos c+\sin c)\cos(3c)\}>0,
$$
since $c<\pi/4$.

Outside that length-2 case, if $a_i=1$, the diagonal $\cos c$ exceeds
the bound $1/\sqrt2$ for any nonheavy edge. If $a_i\geq2$, its
outgoing edge is heavy and the only possible contribution is from
the incoming edge, of length $a_i$. For $a_i=2$, its absolute
entry is at most $\sin(\theta/4)$, whereas the diagonal satisfies
$$
\cos c+s\cos(3c)=\cos c(1+s(2x-1))
\geq \frac{7}{8\sqrt2}>\sin(\pi/8).
$$
Here $1-s+2s^2\geq7/8$.

For higher lengths the contribution of the first three terms to the
diagonal satisfies
$$
\begin{aligned}
\Re(e^{-ic}(1+w+w^2))
&=\cos c\{1+s(2x-1)+s^2(4x^2-2x-1)\}\\
&\geq \sqrt{(1+s)/2}\,p(s),\qquad
p(s)=1-s+s^2-2s^3+4s^4.
\end{aligned}
$$
The expression in braces is increasing in $x\geq s$ and positive.
For a useful lower bound, write
$p(s)-3/4=(2s-1)(8s^3+2s-1)/4$; hence
$$
p(s)\geq 3/4-2s^3(1-2s)\geq p_0:=3/4-27/1024>1/\sqrt2.
$$
For $a_i=3$ the incoming edge has absolute value at most
$\sqrt{s}\sin\theta\leq\sqrt{s(1-s^2)}$. The diagonal bound is larger,
because after squaring and cancelling $1+s$ the comparison reduces
to $p(s)^2>2s(1-s)$.

For $a_i=4$ the incoming edge has absolute value at most $s$.
The diagonal is at least $\sqrt{(1+s)/2}p(s)-s^3$, and is
greater than $s$ by the following three comparisons:
- For $s\leq21/50$, $s+s^3<1/2<p_0/\sqrt2$.
- For $21/50\leq s\leq12/25$, $s+s^3<3/5<\sqrt{71/100}\,p_0$.
- For $12/25\leq s\leq1/2$, $p(s)\geq37/50$ by the preceding
  $2s^3(1-2s)$ estimate, so $s+s^3\leq5/8<(37/50)^{3/2}$.

For $a_i\geq5$, the incoming edge is at most $s^{3/2}$ and the
diagonal is at least $\sqrt{(1+s)/2}p(s)-s^3/(1-s)$.
For $s\leq9/20$, the sum $s^{3/2}+s^3/(1-s)$ is less than $1/2$
(using $\sqrt{s}<7/10$). For $s\geq9/20$ that sum is at most
$1/(2\sqrt2)+1/4<17/28<\sqrt{29/40}\,p_0$.
These strict comparisons finish the positive-definiteness proof.

### `FORMALIZATION.md`

# Dilcher–Kidwai–Tomkins’s Stern-polynomial conjecture

## Status and exact target

The Lean formalization is incomplete. The four-module checkpoint proves the actual Stern recurrence and polynomial evaluation, the all-odd-index run representation, the Schinzel shift identity, and a finite continued-fraction reduction to an explicit common-parabola hypothesis. It does not prove the regional analytic estimates or the full zero-location conclusion and contributes zero completed results.

The source is Karl Dilcher, Mohammad Kidwai and Hayley Tomkins, *Zeros and irreducibility of Stern polynomials*, Publ. Math. Debrecen 90 (2017), Conjecture 3.1, printed page 413, [DOI 10.5486/PMD.2017.7620](https://doi.org/10.5486/PMD.2017.7620). The conjecture concerns every index at least two: every zero has real part strictly less than one. The constant index one has no zeros and is also included by the partial nonvanishing theorem. Index zero, whose polynomial is identically zero, is excluded.

The argument is this entry's [recorded proof](PROOF.md), originally committed as `6a2a2d00c8e352f0f07166fad96dcffa831f9552`. [Altizio, arXiv:2511.03847v1](https://arxiv.org/html/2511.03847v1), Theorems 3–4, supplies the cited run-formula and parabolic-element-set context. The source and original proposers are credited; the shift identity is due to Schinzel, and the run formula is credited to Reznick and Schinzel. The existing [audit](AUDIT.md) preserves the literature and priority limits. No new mathematical discovery or exclusive priority is claimed.

## Checked statements

The import root is [`Conjectures.SternHalfPlaneContinuant`](../../lean/Conjectures/SternHalfPlaneContinuant.lean). `sternPolynomial` is an integer-coefficient polynomial defined by the exact source recurrence, and `eval_sternPolynomial` proves that its complex evaluation is `stern`. The run-index existence theorem has no bound on the input index. The shift identity and continuant formula are proved from the recurrence rather than assumed.

For a fixed complex point $`z`$ and real parameter $`t`$, write $`G_a(z)=1+z+\cdots+z^{a-1}`$ and $`\rho_{ab}=z^a/(G_a(z)G_b(z))`$. The predicate `Parabolic t rho` is

```math
(1+t^2)|\rho|-(1-t^2)\Re\rho-2t\Im\rho\le\tfrac12.
```

`stern_ne_zero_of_parabolic` proves that if $`\Re z\ge1`$ and this inequality holds for every pair of positive integers $`a,b`$ with the same $`t`$, then $`S_n(z)\ne0`$ for every positive integer $`n`$. The proof checks the invariant half-plane and every continued-fraction denominator. The geometric sums are proved nonzero before division. The all-odd-index reduction and the even recurrence cover all positive indices.

The [independent review](LEAN_REVIEW.md) checks the statement against the primary sources, all four unchanged source hashes, and the scoped verification evidence.

## Remaining obligations

1. Prove the near-one analytic estimates and the common-parabola hypothesis for all positive run lengths in that region.
2. Formalize the compact-region certificate, its exact rounding and enclosure soundness, full box coverage, and the bound covering every omitted run length. The existing C++ certificate remains part of the written proof and is not a Lean theorem.
3. Prove the separate phased-matrix exterior argument and combine all three regions, with the boundary, real point and conjugation cases, into the full half-plane result. The common-parabola premise is not asserted to hold throughout the exterior region.

No later box-geometry, reciprocal, arithmetic or certificate drafts are included in this four-module receipt.

## Verification

All four frozen sources passed strict builds with warnings treated as errors. The complete owned/private audit checked 134 declarations, including 105 theorems, 14 private declarations and eight required endpoints. Only `propext`, `Classical.choice` and `Quot.sound` were permitted. The pinned stock checker replayed exactly the four-module local import closure. [Receipt](../../docs/verification/lean-stern-half-plane-partial-20261124-162051/receipt.json), [strict source receipts](../../docs/verification/lean-stern-half-plane-partial-20261124-162051/strict-source-receipts.json), and full logs preserve the evidence.

The scoped checks do not establish a repository-wide build, hosted-CI pass or website deployment. The separate aggregate dependency-artifact blocker remains tracked in [issue #563](https://github.com/1337isnot1337/solved-conjectures/issues/563).

---

## 对应的 Lean 4 代码

### `lean/Conjectures/SternHalfPlaneContinuant.lean` (4.7 KB)

```lean
import Conjectures.SternHalfPlaneShift
import Conjectures.SternHalfPlaneParabola
import Mathlib.Algebra.Ring.GeomSum

/-!
# Dilcher–Kidwai–Tomkins Stern-polynomial half-plane conjecture

The full all-index reduction to the source's uniform local parabola.
The remaining regional estimates must supply the local hypothesis before
this reduction proves the original conjecture.
-/

namespace Conjectures.SternHalfPlane

theorem norm_gt_one_of_re_ge_one {z : ℂ} (hz : 1 ≤ z.re) (hz1 : z ≠ 1) :
    1 < ‖z‖ := by
  have hre : z.re ≤ ‖z‖ := Complex.re_le_norm z
  by_contra hn
  have heq : ‖z‖ = 1 := by linarith
  have hr : z.re = 1 := by linarith
  have hs := Complex.sq_norm z
  rw [Complex.normSq_apply, heq, hr] at hs
  have hi : z.im = 0 := by nlinarith [sq_nonneg z.im]
  apply hz1
  apply Complex.ext
  · simpa using hr
  · simpa using hi

theorem geom_ne_zero {a : ℕ} (ha : 0 < a) {z : ℂ} (hz : 1 ≤ z.re) :
    geom a z ≠ 0 := by
  by_cases hz1 : z = 1
  · subst z
    simpa [geom] using (Nat.cast_ne_zero.mpr (Nat.ne_of_gt ha) : (a : ℂ) ≠ 0)
  · intro h
    have hg := geom_sum_mul z a
    change geom a z * (z - 1) = z ^ a - 1 at hg
    rw [h, zero_mul] at hg
    have hp : z ^ a = 1 := by linear_combination -hg
    have hn := congrArg norm hp
    rw [norm_pow, norm_one] at hn
    have hgt : 1 < ‖z‖ ^ a := one_lt_pow₀ (norm_gt_one_of_re_ge_one hz hz1) (by omega)
    linarith

noncomputable def runRho (z : ℂ) (a b : ℕ) : ℂ := z ^ a / (geom a z * geom b z)

noncomputable def runLinks (z : ℂ) : List ℕ → List ℂ
  | [] => []
  | [_] => []
  | a :: b :: l => runRho z a b :: runLinks z (b :: l)

theorem runLinks_parabolic {z : ℂ} {t : ℝ} {l : List ℕ}
    (hl : ∀ a ∈ l, 0 < a)
    (hp : ∀ a b : ℕ, 0 < a → 0 < b → Parabolic t (runRho z a b)) :
    ∀ v ∈ runLinks z l, Parabolic t v := by
  induction l using List.twoStepInduction with
  | nil => simp [runLinks]
  | singleton a => simp [runLinks]
  | cons_cons a b l _ ih =>
    intro v hv
    change v ∈ runRho z a b :: runLinks z (b :: l) at hv
    rw [List.mem_cons] at hv
    rcases hv with rfl | hv
    · exact hp a b (hl a (by simp)) (hl b (by simp))
    · exact ih b (fun c hc => hl c (by simp [hc])) v hv

theorem runContinuant_ratio {z : ℂ} {t : ℝ} (hz : 1 ≤ z.re)
    (hp : ∀ a b : ℕ, 0 < a → 0 < b → Parabolic t (runRho z a b))
    {l : List ℕ} (hl : ∀ a ∈ l, 0 < a) :
    runContinuant z l ≠ 0 ∧
      ∀ a : ℕ, 0 < a →
        runContinuant z (a :: l) =
          geom a z * runContinuant z l * (1 + continuedValue (runLinks z (a :: l))) := by
  induction l with
  | nil =>
    refine ⟨by simp [runContinuant], ?_⟩
    intro a _
    simp [runContinuant, runLinks, continuedValue]
  | cons b l ih =>
    have hb : 0 < b := hl b (by simp)
    have ht : ∀ c ∈ l, 0 < c := fun c hc => hl c (by simp [hc])
    obtain ⟨hn, hi⟩ := ih ht
    have hg : geom b z ≠ 0 := geom_ne_zero hb hz
    have hd : 1 + continuedValue (runLinks z (b :: l)) ≠ 0 :=
      continuedValue_denominator_ne_zero (runLinks_parabolic hl hp)
    have hid := hi b hb
    have hbn : runContinuant z (b :: l) ≠ 0 := by
      rw [hid]
      exact mul_ne_zero (mul_ne_zero hg hn) hd
    refine ⟨hbn, ?_⟩
    intro a ha
    have hga : geom a z ≠ 0 := geom_ne_zero ha hz
    change geom a z * runContinuant z (b :: l) + z ^ a * runContinuant z l =
      geom a z * runContinuant z (b :: l) *
        (1 + runRho z a b / (1 + continuedValue (runLinks z (b :: l))))
    rw [hid]
    dsimp only [runRho]
    field_simp [hga, hg, hd]

theorem runContinuant_ne_zero {z : ℂ} {t : ℝ} (hz : 1 ≤ z.re)
    (hp : ∀ a b : ℕ, 0 < a → 0 < b → Parabolic t (runRho z a b))
    {l : List ℕ} (hl : ∀ a ∈ l, 0 < a) : runContinuant z l ≠ 0 :=
  (runContinuant_ratio hz hp hl).1

theorem stern_odd_ne_zero_of_parabolic {z : ℂ} {t : ℝ} (hz : 1 ≤ z.re)
    (hp : ∀ a b : ℕ, 0 < a → 0 < b → Parabolic t (runRho z a b))
    {n : ℕ} (hn : Odd n) : stern n z ≠ 0 := by
  obtain ⟨l, hl, hidx, _⟩ := exists_runIndex hn
  rw [← hidx, stern_runIndex hl]
  exact runContinuant_ne_zero hz hp hl

/-- The source's local criterion, with every positive Stern index included. -/
theorem stern_ne_zero_of_parabolic {z : ℂ} {t : ℝ} (hz : 1 ≤ z.re)
    (hp : ∀ a b : ℕ, 0 < a → 0 < b → Parabolic t (runRho z a b))
    {n : ℕ} (hn : 0 < n) : stern n z ≠ 0 := by
  have hz0 : z ≠ 0 := by intro h; norm_num [h] at hz
  induction n using Nat.strong_induction_on with
  | h n ih =>
    obtain ⟨m, hm | hm⟩ := n.even_or_odd'
    · subst n
      rw [stern_even]
      exact mul_ne_zero hz0 (ih m (by omega) (by omega))
    · apply stern_odd_ne_zero_of_parabolic hz hp
      exact ⟨m, by omega⟩

end Conjectures.SternHalfPlane
```

