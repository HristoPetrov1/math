# 55. Horňák–Woźniak 猜想

- **英文原名**: Horňák–Woźniak conjecture
- **是否有 Lean 代码**: 有 Lean 代码（部分验证 🟡）
- **Directory**: `results/hornak-wozniak/`
- **Matched Lean Files**: `lean/Conjectures/HornakTwoArm.lean`, `lean/Conjectures/HornakGroupGraph.lean`, `lean/Conjectures/HornakPath.lean`, `lean/Conjectures/HornakMerge.lean`, `lean/Conjectures/HornakSmallBalance.lean`

---

## 文字说明与证明

### `README.md`

# Horňák–Woźniak conjecture

Both conjectures in §4 of Horňák and Woźniak's *On arbitrarily vertex decomposable trees* hold. Every tripod passing their arithmetic admissibility tests admits a partition into connected pieces of any prescribed sizes. A four-arm tree with a one-edge arm has the same property whenever both its arm sequence and the remaining tripod's sequence pass the tests. [Original conjectures](https://umv.science.upjs.sk/preprints/dokumenty/A3-2006.pdf) · [Journal article](https://doi.org/10.1016/j.disc.2007.04.008)

An [explicit construction](EXISTENCE.md) gives both kinds of decomposable trees for every prescribed shortest regular arm, answering two further questions from the authors’ 2010 problem collection.

The proof treats the first and last feasible counts of the larger part in the two-consecutive-size reduction. It also shows that three of the five admissibility tests suffice.

[Proof](PROOF.md) · [Literature check](NOVELTY.md) · [Research discussion](https://github.com/1337isnot1337/solved-conjectures/issues/67)

**Lean status:** partial. [`HornakTwoArm.lean`](../../lean/Conjectures/HornakTwoArm.lean) proves arbitrary vertex decomposability for tripods with a positive short arm of length at most two, conditional on source tests 1 and 5. [`HornakGroupGraph.lean`](../../lean/Conjectures/HornakGroupGraph.lean) proves every positive tripod partition containing a part larger than the positive short arm from those tests; [`HornakPath.lean`](../../lean/Conjectures/HornakPath.lean) unconditionally realizes partitions with a sublist summing to that arm. [`HornakMerge.lean`](../../lean/Conjectures/HornakMerge.lean) reduces the remaining all-small case to partitions with no mergeable noncentral pair; [`HornakSmallBalance.lean`](../../lean/Conjectures/HornakSmallBalance.lean) proves the unique-largest balancing step. The general all-small case, four-arm reduction, existence constructions and combined gate remain. Strict compilation, a 958-theorem full-chain axiom audit and isolated kernel replay passed.

The standard-library check compares the arithmetic tests to direct partition searches on small trees and checks the local transfer by direct bin allocation. It also checks the admissibility of instances from the explicit construction.

```bash
python3 results/hornak-wozniak/verify.py
```

An optional symbolic cross-check uses `z3-solver` to test the two local endpoint implications as linear integer formulas. The written proof establishes the implications directly.

```bash
python3 results/hornak-wozniak/verify_symbolic.py
```

### `PROOF.md`

# Horňák–Woźniak conjecture

A tree is *arbitrarily vertex decomposable* (AVD) if, for every list of positive integers summing to its order, its vertices can be partitioned into connected sets of those sizes. Write $S(a_1,\ldots,a_q)$ for the star-like tree whose arms have those orders, each counting the common central vertex. We prove both conjectures in §4 of Horňák and Woźniak's paper.

1. Every admissible sequence $(a_1,a_2,a_3)$ gives an AVD tree $S(a_1,a_2,a_3)$.
2. If both $(2,a_2,a_3,a_4)$ and $(a_2,a_3,a_4)$ are admissible, then $S(2,a_2,a_3,a_4)$ is AVD.

Admissibility is the conjunction of the five tests of Theorem 12 for every indicated modulus. The proof below uses only tests 1, 2 and 5. We use Theorems 9 and 10, which quote the reductions of Barth and coauthors, and use the numbering of the publicly available preprint throughout. [Original preprint](https://umv.science.upjs.sk/preprints/dokumenty/A3-2006.pdf) · [Published paper](https://doi.org/10.1016/j.disc.2007.04.008)

## 1. Packing pieces of two consecutive sizes

Fix positive integers $i$ and $j=i+1$. When one part of size $j$ contains the central vertex, every other part fits in a single arm. Conversely, if all the other parts can be assigned to the arms without exceeding their capacities, place them on consecutive segments starting at the leaves. The unused initial segments, together with the centre, form the central part.

Let $x_l$ denote the available capacity of arm $l$. Write

```math
q_l=\left\lfloor x_l/i\right\rfloor,\quad u_l=x_l\bmod i,
\qquad
h_l=\left\lfloor x_l/j\right\rfloor,\quad v_l=x_l\bmod j.
```

If $b_l$ pieces of size $j$ go in arm $l$, the number of size-$i$ pieces it can still accommodate is

```math
q_l-b_l-\left\lceil (b_l-u_l)/i\right\rceil .
```

The ceiling is nonnegative. To place $a$ pieces of size $i$ and $b$ pieces of size $j$ outside the centre, we need $0\le b_l\le h_l$, $\sum_l b_l=b$, and total ceiling cost at most $K=\sum_lq_l-a-b$. For $K\ge0$ let $M(K)$ be the largest $b$ obtainable with that cost budget. At cost zero each arm contributes $\min(h_l,u_l)$ possible pieces. Each unit of additional cost in that arm increases this allowance by $i$ until it reaches $h_l$, with a possibly smaller final increment. Thus $M(K)$ is obtained by taking the $K$ largest available increments, including zero increments as needed. Ties can be ordered by taking earlier increments of an arm first. Removing pieces preserves the cost bound. Consequently the assignment exists exactly when $K\ge0$ and $b\le M(K)$, and

```math
0\le M(K+1)-M(K)\le i. \tag{1}
```

For a fixed total size of the pieces outside the centre, increasing $b$ by $i$ decreases $a$ by $j$ and increases $K$ by one. By (1), if the largest possible $b$ is feasible in the given capacities, so is every smaller $b$ for which $K\ge0$.

We will also use the complementary count. If $a_l$ pieces of size $i$ go in arm $l$, its remaining capacity for pieces of size $j$ is

```math
h_l-a_l+\left\lfloor (v_l+a_l)/j\right\rfloor . \tag{2}
```

For a partition with $a\le i$, each flooring term is either zero or one. Producing a carry of one in arm $l$ requires exactly $j-v_l$ of the smaller pieces as a minimum, and is possible if $q_l\ge j-v_l$. If these minima for the required carries fit within $a$ and $\sum_l q_l\ge a$, the rest of the smaller pieces can be distributed within the remaining space for size $i$. This can only increase the sum of the flooring terms in (2).

## 2. Partitions without a smaller extra part

Let the arm capacities be their full orders minus one, and let $n=1+\sum_l x_l$. Let $r(k)\in[1,k]$ represent $n$ modulo $k$. For a modulus $k$ let $\gamma_k$ be the quotient on dividing the sum of the arm residues modulo $k$ by $k$, so this sum equals $r(k)-1+\gamma_k k$. The first admissibility test gives $\gamma_i\le1$ for every index $i$ needed in Theorems 9 and 10. We also have $\gamma_j\le1$ in the same range. At the upper endpoint $j=a_{q-2}+a_{q-1}-1$, the two shorter regular arms contribute $j-1$, the possible one-edge arm contributes one, and the longest arm contributes at most $j-1$.

Suppose a partition into sizes $i,j$ with at least one size-$j$ part exists. Reserve one of the latter for the centre. Among these partitions the smallest possible $b$ is $r(i)-1$ and the corresponding budget is $K=1-\gamma_i\ge0$. All budgets are therefore nonnegative, so (1) reduces the problem to the partition with the largest $b$. At that endpoint

```math
a=j-r(j),\qquad b=\sum_l h_l-a+\gamma_j .
```

The nonnegative budget implies that $\sum_l q_l\ge a$. If $\gamma_j=0$, (2) permits the required number of size-$j$ parts for any assignment of the size-$i$ parts. If $\gamma_j=1$, condition 5 of Theorem 12 applies, since this partition has $a\le i$. It gives an arm with $v_l\ge r(j)$ and $q_l+v_l\ge j$. By (2), put at least $j-v_l\le a$ smaller pieces there to produce one carry. This accommodates all parts of the endpoint partition, proving the claim for every partition in this class.

## 3. Three regular arms and one smaller extra part

Here $i\ge2$ and we have three regular arm capacities $x_1,x_2,x_3$, each at least $j+1$. Write $n=1+\lambda+\sum_l x_l$, where $\lambda=0$ for a tripod and $\lambda=1$ when an extra one-edge arm stays with the centre. Suppose there is a part of size $m$ with $1\le m\lt i$ in addition to the parts of sizes $i,j$. We will reserve size $j$ for the centre, including the one-edge arm if present, and place size $m$ in a regular arm. Superscript primes will indicate the capacities, quotients, and residues after subtracting $m$ from that arm.

Set $U=\sum_l u_l$ and $V=\sum_l v_l$, with sums over the three regular arms. The admissibility tests on the residues at $i$ and $j$ give

```math
U+\lambda-\max_l u_l<i,\qquad V+\lambda-\max_l v_l<j. \tag{3}
```

Indeed, tests 1 and 2 at a modulus $k$ say that the sum of the arm residues other than a largest is less than $k$. For four arms and $k\ge2$, the residue of the one-edge arm is 1. A largest residue can be taken among the three regular arms unless they are all zero, in which case the corresponding inequality in (3) holds directly. Both $i$ and $j$ lie within the admissibility test range when there is a smaller extra part in Theorems 9 and 10.

For each regular arm set $w_l=h_l+v_l$ and $d_l=q_l-h_l$. Then

```math
x_l=i h_l+w_l,\qquad w_l=i d_l+u_l .
```

In particular $d_l\ge0$, and the arm can produce a carry in (2) exactly when $w_l\ge i$, by the identity

```math
x_l-(j-v_l)i=(w_l-i)j. \tag{4}
```

Define $r=V+\lambda-i$. When $r\gt0$, the partition without $m$ with the largest count of size-$j$ parts has $a_0=j-r$ smaller parts and $\sum_l h_l+2-a_0$ bigger parts including the centre. It exists precisely when $\sum_l w_l+\lambda\ge2i$. When it exists, Section 2 and (2) show that there is an arm $p$ with

```math
v_p\ge r,\qquad w_p\ge i . \tag{5}
```

All size-$i$ and size-$j$ parts outside the centre of that partition belong to regular arms, so the existence of an optional one-edge arm does not change (5).

### The endpoint with the most size-$j$ parts

For fixed $m$, assume at least one partition in the required class exists. At the endpoint with the largest count of size-$j$ parts, put

```math
\rho=\left\lceil (V+1+\lambda-m)/j\right\rceil,qquad
a=\rho j-(V+1+\lambda-m),\qquad
b+1=\sum_l h_l+\rho-a .
```

Here $0\le a\le i$, $b+1\ge1$, and $\rho\in\{0,1,2\}$ by (3) and $1\le m\lt i$. If $m$ goes in arm $l$, its size-$j$ quotient decreases by $1$ exactly when $v_l\lt m$. Thus (2) needs at least $\rho-1+\mathbf 1_{v_l\lt m}$ carries. Write $H=\sum_l h_l$. Existence of the partition gives $H\ge a+1-\rho$.

**Case $\rho=0$.** All $v_l\lt m$. Subtracting $m$ from any arm leaves at least $H-1\ge a$ slots for the size-$i$ parts, since $x_l-m\ge (h_l-1)j$. No carry is needed.

**Case $\rho=1$.** We have $H\ge a$. If some $v_l\ge m$, put $m$ there, leaving $x'_l\ge h_l j$, so there are at least $H$ slots for the size-$i$ parts and no carry is needed. Suppose all $v_l\lt m$. We will find an arm $l$ with $v_l\ge r$ and $w_l\ge m$. Subtracting $m$ there leaves $x'_l\ge i h_l$, and the wrapped size-$j$ residue is $v'_l=v_l+j-m$. The new carry costs $m-v_l\le a=m-r$ smaller parts. This many fit in the arm because $h_l\ge m-v_l$. Thus (2) gives feasibility.

To find such an arm, if $r\gt0$ and $\sum_l w_l+\lambda\ge2i$, use (5). In the other cases, suppose no arm satisfies both bounds. Every arm with $v_l\ge r$ then has $w_l\lt m$. If an arm has $v_l\lt r$, then $r\gt0$ and $H+V+\lambda\le2i-1$, giving $w_l\le H+r-1\le i-2$. Hence $w_l\lt i$ for all arms, so $u_l=w_l$. We have
```math
U+\lambda=H+V+\lambda\ge a+V+\lambda=i+m.
```
By (3), there is an arm with $u_l\gt m$, so this arm must have $v_l\lt r$. The other two $v$ residues sum to at least $i-\lambda+1$, and each is at most $m-1$. Each is thus at least $i-\lambda+2-m$. The other two $u$ residues are at least their corresponding $v$ residues, as $u_l=w_l$ in all arms. Every pair of $u$ residues now sums to at least $i-\lambda$, contradicting (3). This proves the required existence.

**Case $\rho=2$.** Now $r\gt m$ and $a=j-r+m=a_0+m$. Since $H\ge a-1$, the partition without $m$ at $a_0$ exists. Take the arm $p$ from (5). If an arm other than $p$ has $v_l\ge m$, place $m$ there and produce the required carry in arm $p$ at cost $j-v_p\le a_0$. The arm receiving $m$ still has room for $h_l$ smaller parts, and $q_p\ge h_p+1$, so the total room for smaller parts is at least $H+1\ge a$. If $w_p\ge i+m$, we may instead place $m$ in arm $p$: it has $v_p\ge r\gt m$, still has a carry by (4), and its carry costs $j-v_p+m\le a$. Again there is room for at least $H+1$ smaller parts.

In the remaining case the other two arms have $v_l\lt m$ and $w_p\lt i+m$. If another arm $l$ has $w_l\ge m$, put $m$ there. Arm $p$ can produce its usual carry and the adjusted arm $l$ can produce a carry at cost $m-v_l$, as in the case $\rho=1$. Both are needed because $v_l\lt m$. Their total cost is at most $a$, since
```math
a-[(j-v_p)+(m-v_l)]=i-\lambda-v_k\ge0
```
for the remaining arm $k$, whose $v_k\lt m\lt i$. There is still room for at least $H+1$ smaller parts. Finally, if neither other arm has $w_l\ge m$, we have $u_l=w_l\lt m$ on both and $u_p=w_p-i\lt m$. But $H\ge a-1$ implies
```math
U+\lambda=H+V+\lambda-i\ge i+m.
```
This would force $\max_l u_l\gt m$ by (3). All possibilities have now been covered, proving feasibility at the largest count of size-$j$ parts.

### The endpoint with the fewest size-$j$ parts

Put $R=\lfloor(U+\lambda-m)/i\rfloor$. At the endpoint with the smallest count of size-$j$ parts, the count outside the centre is $b=U+\lambda-m-Ri$. The budget after placing $m$ in arm $l$ is

```math
K=1-R-\mathbf 1_{u_l\lt m} .
```

This follows by using $a+b=\sum_l q_l+R-1$ in the budget formula. By (3), $R\le1$. If $R\le0$, the budget is nonnegative for every choice of arm. The largest-count partition and (1) then give every partition for this $m$. If $R=1$, only the first endpoint still needs a proof, since every later budget is at least zero for any placement of $m$.

Suppose $R=1$. Since $U+\lambda\ge i+m$, (3) gives $\max_l u_l\gt m$. Choose an arm with $u_l\ge m$, so $K=0$ and $\sum_l u'_l=b+i-\lambda$. At this budget we can place $\sum_l\min(h'_l,u'_l)$ bigger pieces. The difference between this number and $\sum_l u'_l$ comes only from the arms with $d'_l=0$. More precisely, the number of bigger pieces possible is

```math
\sum_l u'_l-\sum_{l:d'_l=0}v'_l,
```

because $h'_l-u'_l=i d'_l-v'_l$. It suffices to make the sum of the indicated $v'_l$ at most $i-\lambda$.

Placing $m$ in an arm with $u_l\ge m$ leaves $q_l$ unchanged and increases $d_l$ by one if $v_l\lt m$, leaving it unchanged otherwise. If at least two $d_l$ were positive before the placement, at most one $d'_l$ is zero. In a zero arm $v'_l\le u'_l\le i-1\le i-\lambda$, as required.

Suppose only arm $p$ originally had positive $d_p$. The two other residues satisfy $\sum_{l\ne p}v_l\le i-\lambda$. For $r\le0$ this follows from $V\le i-\lambda$. For $r\gt0$ we have $\sum_l w_l+\lambda\ge U+i+\lambda\ge2i+m$, so (5) applies and its carry arm must be $p$. If the placement of $m$ increases the number of positive arms, the preceding argument applies. Otherwise, the residue in any arm other than $p$ receiving $m$ decreases, and the required bound on the two zero arms persists.

If all three $d_l$ were zero, choose an arm with largest $u_l$. When this becomes positive, the two unaltered residues $v'_l=v_l$ off that arm satisfy $v_l\le u_l$ and have sum at most $i-\lambda$ by (3). When all three $d'_l$ remain zero, $h'_l=q'_l\le u'_l$ in each arm, so the number of bigger pieces possible at zero cost is $\sum_l h'_l=\sum_l q'_l=a+b\ge b$. This last case also gives feasibility. We have proved the first endpoint, and hence all partitions with the extra part.

## 4. Applying the reductions

For the tripod, take $\lambda=0$ and $x_l=a_l-1$. Theorem 9 reduces AVD to the partitions from Section 2 for $1\le i\le a_1+a_2-2$ and those from Section 3 for $2\le i\le a_1-3$. In the latter range all arms have capacity at least $i+2=j+1$. Sections 2 and 3 therefore prove Conjecture 1 for every admissible triple.

For the four-arm tree, the shorter sequence $(a_2,a_3,a_4)$ is admissible, so its tree is AVD by Conjecture 1. Theorem 10 then reduces AVD of $S(2,a_2,a_3,a_4)$ to the same two kinds of partitions, now with $a_2$ in place of $a_1$ in the smaller-extra-part range and upper bound $a_2+a_3-2$ for Section 2. For Section 3 take $\lambda=1$ and capacities $a_2-1,a_3-1,a_4-1$. All regular arms have capacity at least $j+1$ in the range in question. This proves Conjecture 2. The proof applies throughout the original ranges and uses no lower bound on the middle arm.

Theorem 12 gives necessity of tests 1, 2 and 5. In the four-arm case, the necessity of decomposability of the remaining tripod follows from Theorem 10. Together with the proof above, the three tests characterize AVD for tripods, and characterize AVD for four-arm trees with a one-edge arm when also applied to the tripod obtained by removing that leaf.

### `EXISTENCE.md`

# Decomposable trees with prescribed arm orders

**Theorem.** Fix any integer $A\ge1$. Let $B$ be a positive multiple of $\operatorname{lcm}(1,\ldots,2A+1)$ and set $C=A+B+1$. The trees with arm lengths $(A,B,C)$ and $(1,A,B,C)$, measured in edges, are both arbitrarily vertex decomposable.

This gives every prescribed shortest arm order $A+1$ for the tripod and every prescribed second-smallest arm order $A+1$ for the four-arm tree. These are Questions 22.1 and 22.2 in the 2010 problem collection of Horňák, Marczyk and Woźniak, and they imply affirmative answers to Problems 1 and 2 in §4 of the original Horňák–Woźniak paper. The 2010 collection records existence for infinitely many tripod arm orders from the earlier comb construction, along with the original finite tables. Choosing the least possible $B$ above gives both trees order $\exp(2A+o(A))$ by the prime number theorem, since $\log\operatorname{lcm}(1,\ldots,m)=\sum_{p^k\le m}\log p\sim m$. [2010 problems, pp. 26–27](https://hereditarnia.ics.upjs.sk/data_files/1297834445_WorkshopProblems2010.pdf) · [Original paper, §4](https://umv.science.upjs.sk/preprints/dokumenty/A3-2006.pdf) · [Comb construction](https://webusers.imj-prg.fr/~herve.fournier/publications/shape.pdf)

## Proof

By the [admissibility theorem](PROOF.md), it suffices to check tests 1, 2 and 5 for both trees. For any modulus $k\ge2$, let $\lambda$ be 0 or 1 according as the optional one-edge arm is absent or present. Let $V$ be the sum of the three regular-arm residues modulo $k$ plus $\lambda$, and let $H$ be the sum of their quotients. Thus the order of the tree is $1+Hk+V$.

Tests 1 and 2 say that the sum of the two smallest regular-arm residues plus $\lambda$ is less than $k$. The case when all regular-arm residues vanish satisfies both tests directly. At $k=1$ both tests are automatic.

Test 5 at index $k-1$ only applies if $k\le V\lt2k$ and the two-size partition that uses at most $k-1$ parts of size $k-1$ exists. Its count of the smaller parts is $2k-1-V$, and its count of the larger parts is $H+2-(2k-1-V)$. Thus the partition exists exactly when $H+V\ge2k-2$. In this case the test requires an arm with residue $v$ and quotient $h$ modulo $k$ satisfying

```math
v\ge V+1-k,qquad h+v\ge k-1.
```

The second inequality is equivalent to $\lfloor x/(k-1)\rfloor+v\ge k$ for that arm's length $x=hk+v$.

### Moduli at most $2A+1$

Here $B$ has residue zero. Write $u=A\bmod k$. If $u=k-1$, the residue of $C$ is zero, so tests 1 and 2 hold. When $\lambda=1$, the sum $V$ is $k$, and the arm of length $A$ has residue $k-1$ and passes the test 5 inequalities. For $\lambda=0$ the test has no trigger.

If $u\le k-2$, the residue of $C$ is $u+1$. The two smaller residues sum to $u$, so tests 1 and 2 hold. For test 5, the arm of length $C$ has residue $u+1\ge 2u+2+\lambda-k=V+1-k$. Its quotient is at least $k-1$, since $B$ is a common multiple of the consecutive integers $2A,2A+1$ and hence $C\ge k(k-1)$.

### Moduli above $2A+1$

Write $B=hk+b$ with $0\le b\lt k$. The residue of $A$ is $A$.

If $b+A+1\lt k$, let $c=b+A+1$ be the residue of $C$. The sum $A+b+\lambda\le c\lt k$ gives tests 1 and 2. Here $H=2h$ and $V=2c-1+\lambda$. If test 5 applies, $H+V\ge2k-2$ implies $h+c\ge k-1$, and $c\ge2c+\lambda-k=V+1-k$. Thus the arm of length $C$ gives the test 5 inequalities.

Otherwise let $c=b+A+1-k$ be the residue of $C$, which lies in $[0,A]$. Now $A+c+\lambda\le2A+1\lt k$, giving tests 1 and 2. The quotients of $B,C$ are $h,h+1$, respectively, and $V=k-1+2c+\lambda$. If test 5 applies, then

```math
h+c\ge(k-2-\lambda)/2\ge A-1/2,
```

so $h+c\ge A$ by integrality. For the arm of length $B$, its residue $b=k-A-1+c$ gives $h+b\ge k-1$ and $b\ge2c+\lambda=V+1-k$. All required tests hold, and so both trees are AVD.

### `NOVELTY.md`

# Literature check

**Checked November 20, 2026.** The target is Conjectures 1 and 2 in §4 of the 2006 preprint *On arbitrarily vertex decomposable trees*, published in *Discrete Mathematics* 308 (2008), 1268–1281. Both concern the sufficiency of arithmetic conditions for arbitrary connected vertex partitions. The authors prove sufficiency under a quadratic lower bound on the second regular arm in Theorem 19, and separately check a smaller admissible example. The [proof in this repository](PROOF.md) removes that bound in both conjectures. [Original preprint](https://umv.science.upjs.sk/preprints/dokumenty/A3-2006.pdf) · [Journal DOI](https://doi.org/10.1016/j.disc.2007.04.008)

## Closest results checked

| Source | Scope |
| :--- | :--- |
| [Barth, Baudon and Puech (2002)](https://doi.org/10.1016/S0166-218X(00)00322-X) | Polynomial algorithm for tripods and the reduction to two consecutive sizes with a possible smaller part. Horňák and Woźniak state this reduction as Theorem 9. |
| [Barth and Fournier (2006), §4](https://webusers.imj-prg.fr/~herve.fournier/publications/trees.pdf) | Maximum degree at most four, a leaf adjacent to each degree-four vertex, and a polynomial algorithm for multipodes. Lemma 10 yields the reduction used in Theorem 10. |
| [Horňák, Tuza and Woźniak (2007), §4](https://doi.org/10.1016/j.dam.2007.02.011) | Online decomposability and short-arm results for the ordinary problem. |
| [Barth, Fournier and Ravaux (2009), Theorem 7](https://webusers.imj-prg.fr/~herve.fournier/publications/shape.pdf) | Constructions of arbitrarily long-arm decomposable combs, including the relevant tripod shapes. This addresses existence rather than sufficiency of the five tests. |
| [Horňák, Marczyk and Woźniak (2010), Questions 22.1–22.2](https://hereditarnia.ics.upjs.sk/data_files/1297834445_WorkshopProblems2010.pdf) | States existence at every prescribed shortest regular arm as open in both classes. The [explicit construction](EXISTENCE.md) answers these questions. |
| [Juszczyk and Zioło (2010), §§1–2](https://opuscula.agh.edu.pl/vol30/2/art/opuscula_math_3010.pdf) | Restates the partition reductions and characterizes the particular families $S(2,3,b,c)$ and $S(4,b,c)$ in its notation. |
| [Ravaux (2010)](https://doi.org/10.1016/j.tcs.2010.04.032) | Decomposability criteria and an algorithm for trees of large diameter. |
| [Liu, Wu and Meng (2020)](https://bibliotekanauki.pl/articles/32361721.pdf) | Characterization for a class of forbidden-subgraph graphs and references to the literature on decomposable trees. |
| [Tang, Wang and Wang (2026)](https://arxiv.org/abs/2610.39481) | Chromatic symmetric functions of caterpillars. The earlier decomposability theorem supplies context for the classification. |
| [Baudon, Bensmail and Vayssieres (2026)](https://www.sciencedirect.com/science/article/abs/pii/S0166218X26004452) | Connected partition problems that allow additional vertices to support connectivity. |

I checked citation lists for the work in [OpenAlex](https://openalex.org/W2029099922) and [Semantic Scholar](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1016/j.disc.2007.04.008/citations?fields=title,year,url), screened titles and abstracts for later spider or star-like tree classification, and followed the relevant references above. I also searched the article title, the authors' names with and without diacritics, the two numbered conjectures, and combinations of “admissible sequence,” “star-like tree,” “spider,” “tripode,” “arbitrarily partitionable,” and “arbitrarily vertex decomposable.” The 2006 maximum-degree result also resolves an earlier conjecture of these authors, so searches by names alone often return that result. The source audit found no earlier proof or disproof of the two §4 conjectures in their full stated ranges. Priority remains open to corrections from the wider literature.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/HornakTwoArm.lean` (2.8 KB)

```lean
import Conjectures.HornakOneArm

/-! Complete source-test consequence for short arms of length at most two. -/
namespace Hornak

theorem short_le_two_tripod_avd_from_tests (arms : Fin 3 → ℕ)
    (hshort : 0 < arms 2) (hshort2 : arms 2 ≤ 2)
    (hcarry : ∀ k, 0 < k → k ≤ arms 1+arms 2 → (∑ j, arms j%k)/k ≤ 1)
    (hsource5 : ∀ i, 0 < i → i ≤ arms 1+arms 2 → ∀ a b : ℕ, a ≤ i → 1 ≤ b →
      a*i+b*(i+1) = 1+∑ j, arms j →
      (∑ j, arms j%(i+1))/(i+1) = 1 →
      ∃ p : Fin 3, (∑ j, arms j%(i+1))%(i+1) < arms p%(i+1) ∧
        i+1 ≤ arms p/i+arms p%(i+1)) : AVD arms := by
  classical
  intro p sizes hpos htotal
  by_cases hlarge : ∃ k, arms 2 < sizes k
  · obtain ⟨k,hk⟩ := hlarge
    let xs := List.ofFn sizes
    have hmem : sizes k ∈ xs := List.mem_ofFn.mpr ⟨k,rfl⟩
    let rest := xs.erase (sizes k)
    have hperm : xs.Perm (sizes k::rest) := List.perm_cons_erase hmem
    have hrest : ∀ x ∈ rest, 0 < x := by
      intro x hx
      have hx' : x ∈ xs := hperm.mem_iff.mpr (by simp [hx])
      obtain ⟨j,hj⟩ := List.mem_ofFn.mp hx'
      rw [← hj]
      exact hpos j
    have hs : (sizes k)+rest.sum = 1+∑ j, arms j := by
      have hh := hperm.sum_eq
      simp only [List.sum_cons, xs, List.sum_ofFn] at hh
      rw [vertex_card] at htotal
      omega
    have hp := tripod_with_large_part_from_source arms (by omega) hcarry hsource5
      (sizes k) rest (by omega) hrest hs
    have hp' : Partitionable arms (sizes k::rest).get := by
      convert hp using 1
      funext i
      cases i using Fin.cases with
      | zero => rfl
      | succ i => rfl
    have hx := (partitionable_list_perm arms _ _ hperm).2 hp'
    exact partitionable_from_ofFn arms sizes hx
  · push Not at hlarge
    by_cases heq : ∃ k, sizes k = arms 2
    · obtain ⟨k,hk⟩ := heq
      let xs := List.ofFn sizes
      have hmem : arms 2 ∈ xs := by
        rw [← hk]
        exact List.mem_ofFn.mpr ⟨k,rfl⟩
      have hxspos : ∀ x ∈ xs, 0 < x := by
        intro x hx
        obtain ⟨j,hj⟩ := List.mem_ofFn.mp hx
        rw [← hj]
        exact hpos j
      have hxsum : xs.sum = 1+∑ j, arms j := by
        dsimp [xs]
        rw [List.sum_ofFn, ← vertex_card]
        exact htotal
      have hsub : [arms 2].Sublist xs := List.singleton_sublist.mpr hmem
      have hp := tripod_partition_of_short_arm_sublist arms xs [arms 2] hsub
        (by simp) hxspos hxsum
      exact partitionable_from_ofFn arms sizes hp
    · push Not at heq
      have hones : sizes = fun _ => 1 := by
        funext k
        have hp := hpos k
        have hh := hlarge k
        have hn := heq k
        omega
      subst sizes
      have hc : p = Fintype.card (Vertex arms) := by simpa using htotal
      exact singleton_vertices_partition arms hc

end Hornak
```

### `lean/Conjectures/HornakGroupGraph.lean` (18.3 KB)

```lean
import Conjectures.HornakGrouping

/-! Finite-index encoding of greedy groups for graph refinement. -/
namespace Hornak

/-- The fiber over an index of a dependent sum is the corresponding type. -/
noncomputable def sigmaFirstFiberEquiv {α : Type*} (β : α → Type*) (a : α) :
    {z : (Σ x, β x) // z.1 = a} ≃ β a where
  toFun z := z.property ▸ z.val.2
  invFun b := ⟨⟨a,b⟩,rfl⟩
  left_inv := by
    rintro ⟨⟨x,b⟩,h⟩
    dsimp at h
    subst x
    rfl
  right_inv := by intro b; rfl

/-- Flattening a list of finite groups and reindexing its members
preserves the sum of each group. -/
theorem indexed_group_sum (groups : List (ℕ × List ℕ))
    (j : Fin groups.length) :
    let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
    let e := Fintype.equivFin labels
    let size : Fin (Fintype.card labels) → ℕ := fun k =>
      (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
    let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
    (∑ k : {k // group k = j}, size k.val) = groupSize (groups.get j) := by
  classical
  dsimp only
  let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
  let e := Fintype.equivFin labels
  let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
  let size : Fin (Fintype.card labels) → ℕ := fun k =>
    (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
  let f : Fin (groupPieces (groups.get j)).length → {k // group k = j} := fun k =>
    ⟨e ⟨j,k⟩, by simp [group]⟩
  have hf : Function.Bijective f := by
    constructor
    · intro a b hab
      have hh := congrArg Subtype.val hab
      apply e.injective at hh
      exact Fin.ext ((Fin.heq_ext_iff rfl).mp (Sigma.mk.inj_iff.mp hh).2)
    · rintro ⟨k,hk⟩
      rcases hval : e.symm k with ⟨u,v⟩
      have hz : u = j := by simpa [group,hval] using hk
      subst u
      refine ⟨v,?_⟩
      apply Subtype.ext
      have hh := e.apply_symm_apply k
      rw [hval] at hh
      exact hh
  let ef := Equiv.ofBijective f hf
  have hsum : (∑ k : {k // group k = j}, size k.val) =
      ∑ k : Fin (groupPieces (groups.get j)).length, (groupPieces (groups.get j)).get k := by
    symm
    apply Fintype.sum_equiv ef
    intro k
    change (groupPieces (groups.get j)).get k =
      (groupPieces (groups.get (e.symm (e ⟨j,k⟩)).1)).getD (e.symm (e ⟨j,k⟩)).2.val 0
    have he : e.symm (e ⟨j,k⟩) = ⟨j,k⟩ := e.symm_apply_apply _
    have hidx := congrArg (fun z : labels => z.2.val) he
    have hfst := congrArg (fun z : labels => z.1) he
    change (e.symm (e ⟨j,k⟩)).2.val = k.val at hidx
    change (e.symm (e ⟨j,k⟩)).1 = j at hfst
    rw [hidx,hfst]
    simp [List.getD_eq_getElem?_getD]
  rw [hsum, ← List.sum_ofFn, List.ofFn_get]
  cases groups.get j with
  | mk anchor extras => simp [groupPieces,groupSize]


theorem indexed_group_weight_sum (weight : ℕ → ℕ) (groups : List (ℕ × List ℕ))
    (j : Fin groups.length) :
    let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
    let e := Fintype.equivFin labels
    let size : Fin (Fintype.card labels) → ℕ := fun k =>
      (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
    let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
    (∑ k : {k // group k = j}, weight (size k.val)) =
      ((groupPieces (groups.get j)).map weight).sum := by
  classical
  dsimp only
  let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
  let e := Fintype.equivFin labels
  let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
  let size : Fin (Fintype.card labels) → ℕ := fun k =>
    (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
  let f : Fin (groupPieces (groups.get j)).length → {k // group k = j} := fun k =>
    ⟨e ⟨j,k⟩, by simp [group]⟩
  have hf : Function.Bijective f := by
    constructor
    · intro a b hab
      have hh := congrArg Subtype.val hab
      apply e.injective at hh
      exact Fin.ext ((Fin.heq_ext_iff rfl).mp (Sigma.mk.inj_iff.mp hh).2)
    · rintro ⟨k,hk⟩
      rcases hval : e.symm k with ⟨u,v⟩
      have hz : u = j := by simpa [group,hval] using hk
      subst u
      refine ⟨v,?_⟩
      apply Subtype.ext
      have hh := e.apply_symm_apply k
      rw [hval] at hh
      exact hh
  let ef := Equiv.ofBijective f hf
  have hsum : (∑ k : {k // group k = j}, weight (size k.val)) =
      ∑ k : Fin (groupPieces (groups.get j)).length, weight ((groupPieces (groups.get j)).get k) := by
    symm
    apply Fintype.sum_equiv ef
    intro k
    change weight ((groupPieces (groups.get j)).get k) =
      weight ((groupPieces (groups.get (e.symm (e ⟨j,k⟩)).1)).getD (e.symm (e ⟨j,k⟩)).2.val 0)
    have he : e.symm (e ⟨j,k⟩) = ⟨j,k⟩ := e.symm_apply_apply _
    have hidx := congrArg (fun z : labels => z.2.val) he
    have hfst := congrArg (fun z : labels => z.1) he
    change (e.symm (e ⟨j,k⟩)).2.val = k.val at hidx
    change (e.symm (e ⟨j,k⟩)).1 = j at hfst
    rw [hidx,hfst]
    simp [List.getD_eq_getElem?_getD]
  rw [hsum, ← List.sum_ofFn]
  congr 1
  rw [List.ofFn_eq_map]
  change (List.finRange (groupPieces (groups.get j)).length).map (weight ∘ (groupPieces (groups.get j)).get) = _
  rw [← List.map_map, List.map_get_finRange]

theorem list_count_indicator (xs : List ℕ) (n : ℕ) :
    (xs.map (fun x => if x=n then 1 else 0)).sum = xs.count n := by
  induction xs with
  | nil => simp
  | cons x xs ih =>
    by_cases h : x=n <;> simp [h,ih, Nat.add_comm]

/-- Reindexing all members of a list of groups preserves their multiset
of piece sizes. -/
theorem indexed_groups_perm_flatten (groups : List (ℕ × List ℕ)) :
    let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
    let e := Fintype.equivFin labels
    let size : Fin (Fintype.card labels) → ℕ := fun k =>
      (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
    (List.ofFn size).Perm (groups.flatMap groupPieces) := by
  classical
  dsimp only
  let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
  let e := Fintype.equivFin labels
  let size : Fin (Fintype.card labels) → ℕ := fun k =>
    (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
  let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
  apply List.perm_iff_count.mpr
  intro n
  have hf : (List.ofFn size).count n = ∑ k, if size k=n then 1 else 0 := by
    rw [← list_count_indicator]
    rw [List.map_ofFn, List.sum_ofFn]
    rfl
  rw [hf, ← Fintype.sum_fiberwise group (fun k => if size k=n then 1 else 0)]
  have hgroups : (∑ j, ∑ k : {k // group k = j}, if size k.val=n then 1 else 0) =
      ∑ j : Fin groups.length, (groupPieces (groups.get j)).count n := by
    apply Finset.sum_congr rfl
    intro j _
    rw [← list_count_indicator]
    exact indexed_group_weight_sum (fun x => if x=n then 1 else 0) groups j
  rw [hgroups, List.count_flatMap]
  rw [← List.sum_ofFn]
  congr 1
  rw [List.ofFn_eq_map]
  change (List.finRange groups.length).map ((List.count n ∘ groupPieces) ∘ groups.get) = _
  rw [← List.map_map, List.map_get_finRange]

/-- A permutation of a complete list of part sizes preserves graph
realizability, including a change in which label is first. -/
theorem partitionable_list_perm {m : ℕ} (arms : Fin m → ℕ) (left right : List ℕ)
    (hp : left.Perm right) : Partitionable arms left.get ↔ Partitionable arms right.get := by
  constructor <;> intro hpart
  · apply partitionable_reorder arms left.get right.get _ hpart
    intro n
    change Nat.card {k : Fin left.length // left[k] = n} = Nat.card {k : Fin right.length // right[k] = n}
    rw [list_fiber_card, list_fiber_card]
    exact hp.count_eq n
  · apply partitionable_reorder arms right.get left.get _ hpart
    intro n
    change Nat.card {k : Fin right.length // right[k] = n} = Nat.card {k : Fin left.length // left[k] = n}
    rw [list_fiber_card, list_fiber_card]
    exact (hp.count_eq n).symm

theorem partitionable_ofFn {m n : ℕ} (arms : Fin m → ℕ) (sizes : Fin n → ℕ)
    (hpart : Partitionable arms sizes) : Partitionable arms (List.ofFn sizes).get := by
  let e : Fin n ≃ Fin (List.ofFn sizes).length := (finCongr List.length_ofFn).symm
  apply partitionable_relabel arms sizes (List.ofFn sizes).get e _ hpart
  intro k
  rw [List.get_ofFn]
  congr 1

/-- A realizable partition into grouped parts can be refined to the
original pieces when the central group's non-anchor pieces fit in the
short arm and all other coarse groups exceed that arm. -/
theorem refine_grouped_tripod (arms : Fin 3 → ℕ) (central : ℕ × List ℕ)
    (groups : List (ℕ × List ℕ))
    (hpos : ∀ g ∈ groups, ∀ x ∈ groupPieces g, 0 < x)
    (hepos : ∀ x ∈ central.2, 0 < x)
    (hshort : ∀ g ∈ groups, arms 2 < groupSize g)
    (hefit : central.2.sum ≤ arms 2)
    (hmax : ∀ g ∈ groups, groupSize g ≤ groupSize central)
    (htotal : groupSize central+(groups.map groupSize).sum = 1+∑ j, arms j)
    (hcoarse : Partitionable arms (Fin.cases (groupSize central) (fun j => groupSize (groups.get j)))) :
    Partitionable arms (central.1::(groups.flatMap groupPieces++central.2)).get := by
  classical
  let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
  let e := Fintype.equivFin labels
  let size : Fin (Fintype.card labels) → ℕ := fun k =>
    (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
  let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
  let extra : Fin central.2.length → ℕ := central.2.get
  have hp : ∀ k, 0 < size k := by
    intro k
    have hg : groups.get (e.symm k).1 ∈ groups := List.get_mem _ _
    have hv := hpos _ hg _ (List.get_mem (groupPieces (groups.get (e.symm k).1)) (e.symm k).2)
    dsimp [size]
    simpa [List.getD_eq_getElem?_getD, (e.symm k).2.isLt] using hv
  have hep : ∀ k, 0 < extra k := fun k => hepos _ (List.get_mem _ _)
  have hsumGroup : ∀ j : Fin groups.length,
      (∑ k : {k // group k = j}, size k.val) = groupSize (groups.get j) := indexed_group_sum groups
  have hsg : (∑ k, size k) = (groups.map groupSize).sum := by
    rw [← Fintype.sum_fiberwise group size]
    simp_rw [hsumGroup]
    rw [← List.sum_ofFn]
    congr 1
    rw [List.ofFn_eq_map]
    change (List.finRange groups.length).map (groupSize ∘ groups.get) = _
    rw [← List.map_map, List.map_get_finRange]
  have hesum : (∑ k, extra k) = central.2.sum := by
    rw [← List.sum_ofFn, List.ofFn_get]
  have hs : ∀ j : Fin groups.length, arms 2 < ∑ k : {k // group k = j}, size k.val := by
    intro j
    rw [hsumGroup]
    exact hshort _ (List.get_mem _ _)
  have hm : ∀ j : Fin groups.length, (∑ k : {k // group k = j}, size k.val) ≤ central.1+∑ k, extra k := by
    intro j
    rw [hsumGroup,hesum]
    exact hmax _ (List.get_mem _ _)
  have ht : central.1+(∑ k, size k)+(∑ k, extra k) = 1+∑ j, arms j := by
    rw [hsg,hesum]
    dsimp [groupSize] at htotal
    omega
  have hc : Partitionable arms (Fin.cases (central.1+∑ k, extra k)
      (fun j => ∑ k : {k // group k = j}, size k.val)) := by
    simp only [hesum, hsumGroup]
    exact hcoarse
  have hp' := refine_all_parts_with_short_arm arms central.1 size extra group hp hep hs
    (by simpa [hesum] using hefit) hm ht hc
  let joined : Fin (Fintype.card labels+central.2.length) → ℕ := fun k =>
    Sum.elim size extra (finSumFinEquiv.symm k)
  have hlist := partitionable_ofFn arms (Fin.cases central.1 joined) hp'
  have hperm : (List.ofFn (Fin.cases central.1 joined)).Perm
      (central.1::(groups.flatMap groupPieces++central.2)) := by
    rw [List.ofFn_succ]
    change (central.1::List.ofFn joined).Perm (central.1::(groups.flatMap groupPieces++central.2))
    apply List.Perm.cons
    rw [List.ofFn_add]
    have heqL : (List.ofFn fun i : Fin (Fintype.card labels) => joined (Fin.castLE (Nat.le_add_right _ _) i)) = List.ofFn size := by
      congr 1
      funext i
      have hc : Fin.castLE (Nat.le_add_right _ _) i = Fin.castAdd central.2.length i := by apply Fin.ext; rfl
      rw [hc]
      simp [joined, ← finSumFinEquiv_apply_left]
    have heqR : (List.ofFn fun i : Fin central.2.length => joined (Fin.natAdd (Fintype.card labels) i)) = central.2 := by
      calc
        (List.ofFn fun i : Fin central.2.length => joined (Fin.natAdd (Fintype.card labels) i)) = List.ofFn extra := by
          congr 1
          funext i
          simp [joined, ← finSumFinEquiv_apply_right]
        _ = central.2 := List.ofFn_get central.2
    rw [heqL,heqR]
    exact (indexed_groups_perm_flatten groups).append_right central.2
  exact (partitionable_list_perm arms _ _ hperm).1 hlist

theorem group_flat_sum (groups : List (ℕ × List ℕ)) :
    (groups.flatMap groupPieces).sum = (groups.map groupSize).sum := by
  induction groups with
  | nil => rfl
  | cons g gs ih =>
    cases g with
    | mk a xs => simp [groupPieces,groupSize,ih,Nat.add_assoc]

/-- Choose a group with largest total size. -/
theorem exists_largest_group (groups : List (ℕ × List ℕ)) (hne : groups ≠ []) :
    ∃ central ∈ groups, ∀ g ∈ groups, groupSize g ≤ groupSize central := by
  let values := groups.map groupSize
  have hv : values ≠ [] := by simpa [values] using hne
  have hm : values.max hv ∈ values := List.max_mem hv
  obtain ⟨central,hcentral,heq⟩ := List.mem_map.mp hm
  refine ⟨central,hcentral,?_⟩
  intro g hg
  have h : groupSize g ≤ values.max hv := by
    apply List.le_max_of_mem
    exact List.mem_map.mpr ⟨g,hg,rfl⟩
  rw [heq]
  exact h

/-- Source tests 1 and 5 realize every positive tripod partition that
contains at least one part larger than the shortest arm. -/
theorem tripod_with_large_part_from_source (arms : Fin 3 → ℕ) (hshortpos : 0 < arms 2)
    (hcarry : ∀ k, 0 < k → k ≤ arms 1+arms 2 → (∑ j, arms j%k)/k ≤ 1)
    (hsource5 : ∀ i, 0 < i → i ≤ arms 1+arms 2 → ∀ a b : ℕ, a ≤ i → 1 ≤ b →
      a*i+b*(i+1) = 1+∑ j, arms j →
      (∑ j, arms j%(i+1))/(i+1) = 1 →
      ∃ p : Fin 3, (∑ j, arms j%(i+1))%(i+1) < arms p%(i+1) ∧
        i+1 ≤ arms p/i+arms p%(i+1))
    (sentinel : ℕ) (parts : List ℕ) (hsentinel : arms 2 < sentinel)
    (hpos : ∀ x ∈ parts, 0 < x)
    (htotal : sentinel+parts.sum = 1+∑ j, arms j) :
    Partitionable arms (Fin.cases sentinel parts.get) := by
  classical
  obtain ⟨groups,hperm,hgroups⟩ := greedy_groups (arms 2) [] parts sentinel (by simp) hsentinel
  have hperm : (groups.flatMap groupPieces).Perm (parts++[sentinel]) := by simpa using hperm
  have hne : groups ≠ [] := by
    intro he
    subst groups
    have hh := hperm.length_eq
    simp at hh
  obtain ⟨central,hcentral,hmax⟩ := exists_largest_group groups hne
  let others := groups.erase central
  have hgroupperm : groups.Perm (central::others) := List.perm_cons_erase hcentral
  have hother (g) (hg : g ∈ others) : g ∈ groups :=
    hgroupperm.mem_iff.mpr (by simp [hg])
  have hpieces (g) (hg : g ∈ groups) (x) (hx : x ∈ groupPieces g) : 0 < x := by
    have hflat : x ∈ groups.flatMap groupPieces := List.mem_flatMap.mpr ⟨g,hg,hx⟩
    have horig := hperm.mem_iff.mp hflat
    simp only [List.mem_append, List.mem_cons, List.not_mem_nil, or_false] at horig
    rcases horig with h | h
    · exact hpos x h
    · subst x; omega
  have hotherpos : ∀ g ∈ others, ∀ x ∈ groupPieces g, 0 < x := by
    intro g hg x hx
    exact hpieces g (hother g hg) x hx
  have hcentralpos : ∀ x ∈ central.2, 0 < x := by
    intro x hx
    apply hpieces central hcentral x
    simp [groupPieces,hx]
  have hothershort : ∀ g ∈ others, arms 2 < groupSize g := by
    intro g hg
    exact (hgroups g (hother g hg)).1
  have hcenterfit : central.2.sum ≤ arms 2 := (hgroups central hcentral).2
  have hcentershort : arms 2 < groupSize central := (hgroups central hcentral).1
  have hothermax : ∀ g ∈ others, groupSize g ≤ groupSize central := by
    intro g hg
    exact hmax g (hother g hg)
  have htotalGroups : groupSize central+(others.map groupSize).sum = 1+∑ j, arms j := by
    have hs := hperm.sum_eq
    rw [group_flat_sum] at hs
    have hgs := (hgroupperm.map groupSize).sum_eq
    simp only [List.map_cons, List.sum_cons] at hgs
    simp only [List.sum_append, List.sum_cons, List.sum_nil, add_zero] at hs
    omega
  let coarseParts := others.map groupSize
  have hcoarsemax : ∀ x ∈ coarseParts, x ≤ groupSize central := by
    intro x hx
    obtain ⟨g,hg,rfl⟩ := List.mem_map.mp hx
    exact hothermax g hg
  have hcoarseshort : ∀ x ∈ coarseParts, arms 2 < x := by
    intro x hx
    obtain ⟨g,hg,rfl⟩ := List.mem_map.mp hx
    exact hothershort g hg
  have hcoarse' := large_parts_from_index_range arms hshortpos hcarry hsource5
    (groupSize central) coarseParts hcoarsemax hcentershort hcoarseshort htotalGroups
  have hcoarse : Partitionable arms (Fin.cases (groupSize central) (fun j => groupSize (others.get j))) := by
    let len : coarseParts.length+1 = others.length+1 := by simp [coarseParts]
    let ee : Fin (coarseParts.length+1) ≃ Fin (others.length+1) := finCongr len
    apply partitionable_relabel arms (Fin.cases (groupSize central) coarseParts.get)
      (Fin.cases (groupSize central) (fun j => groupSize (others.get j))) ee _ hcoarse'
    intro k
    cases k using Fin.cases with
    | zero => simp [ee]
    | succ k =>
      simp [ee, coarseParts, finCongr_apply, List.getElem_map]
  have hrefined := refine_grouped_tripod arms central others hotherpos hcentralpos hothershort
    hcenterfit hothermax htotalGroups hcoarse
  have hflatperm : (central.1::(others.flatMap groupPieces++central.2)).Perm (sentinel::parts) := by
    have hgflat := hgroupperm.flatMap (fun g _ => List.Perm.refl (groupPieces g))
    have hswap : (central.1::(others.flatMap groupPieces++central.2)).Perm
        ((central::others).flatMap groupPieces) := by
      simp only [List.flatMap_cons,groupPieces]
      exact (List.perm_append_comm (l₁ := others.flatMap groupPieces) (l₂ := central.2)).cons central.1
    have hend : (parts++[sentinel]).Perm (sentinel::parts) := by
      simp
    exact hswap.trans (hgflat.symm.trans (hperm.trans hend))
  have hp := (partitionable_list_perm arms _ _ hflatperm).1 hrefined
  have heq : (sentinel::parts).get = (Fin.cases sentinel parts.get : Fin (parts.length+1) → ℕ) := by
    funext k
    cases k using Fin.cases with
    | zero => rfl
    | succ k => rfl
  rw [heq] at hp
  exact hp

end Hornak
```

### `lean/Conjectures/HornakPath.lean` (11.5 KB)

```lean
import Conjectures.HornakGroupGraph

/-! Realizing arbitrary path partitions after reserving the short arm. -/
namespace Hornak

/-- Place lists of pieces on the two long arms and a third list on the
short arm, joining their unused initial segments into the central part. -/
theorem three_lists_realize_tripod (arms : Fin 3 → ℕ) (center : ℕ)
    (left right extra : List ℕ)
    (hleftpos : ∀ x ∈ left, 0 < x) (hrightpos : ∀ x ∈ right, 0 < x)
    (hextrapos : ∀ x ∈ extra, 0 < x)
    (hleft : left.sum ≤ arms 1) (hright : right.sum ≤ arms 0)
    (hextra : extra.sum ≤ arms 2)
    (htotal : center+left.sum+right.sum+extra.sum = 1+∑ j, arms j) :
    Partitionable arms (center::(left++right++extra)).get := by
  classical
  let ls : Fin left.length → ℕ := left.get
  let rs : Fin right.length → ℕ := right.get
  let es : Fin extra.length → ℕ := extra.get
  let sizes : Fin (left.length+right.length) → ℕ := fun k =>
    Sum.elim ls rs (finSumFinEquiv.symm k)
  let host : Fin (left.length+right.length) → Fin 3 := fun k =>
    Sum.elim (fun _ => 1) (fun _ => 0) (finSumFinEquiv.symm k)
  have hp : ∀ k, 0 < sizes k := by
    intro k
    dsimp [sizes]
    cases finSumFinEquiv.symm k with
    | inl k => exact hleftpos _ (List.get_mem _ _)
    | inr k => exact hrightpos _ (List.get_mem _ _)
  have hep : ∀ k, 0 < es k := fun k => hextrapos _ (List.get_mem _ _)
  have hno : IsEmpty {k // host k = 2} := by
    constructor
    rintro ⟨k,hk⟩
    dsimp [host] at hk
    cases hc : finSumFinEquiv.symm k <;> simp [hc] at hk
  have hf : ∀ j, (∑ k : {k // host k = j}, sizes k.val) ≤ arms j := by
    intro j
    have he := joined_assignment_load ls rs (fun _ => (1 : Fin 3)) (fun _ => (0 : Fin 3)) j
    change (∑ k : {k // host k = j}, sizes k.val) = _ at he
    rw [he]
    fin_cases j
    · change (∑ k : {k : Fin left.length // (1 : Fin 3) = 0}, ls k.val) +
        (∑ k : {k : Fin right.length // (0 : Fin 3) = 0}, rs k.val) ≤ arms 0
      have hz : IsEmpty {k : Fin left.length // (1 : Fin 3) = 0} := ⟨fun k => by have h := k.property; contradiction⟩
      have hzero : (∑ k : {k : Fin left.length // (1 : Fin 3) = 0}, ls k.val) = 0 := Fintype.sum_empty _
      have hsum : (∑ k : {k : Fin right.length // (0 : Fin 3) = 0}, rs k.val) = right.sum := by
        calc
          (∑ k : {k : Fin right.length // (0 : Fin 3) = 0}, rs k.val) = ∑ k, rs k :=
            (Equiv.subtypeUnivEquiv (fun _ : Fin right.length => rfl)).sum_comp rs
          _ = right.sum := by rw [← List.sum_ofFn, List.ofFn_get]
      omega
    · change (∑ k : {k : Fin left.length // (1 : Fin 3) = 1}, ls k.val) +
        (∑ k : {k : Fin right.length // (0 : Fin 3) = 1}, rs k.val) ≤ arms 1
      have hz : IsEmpty {k : Fin right.length // (0 : Fin 3) = 1} := ⟨fun k => by have h := k.property; contradiction⟩
      have hzero : (∑ k : {k : Fin right.length // (0 : Fin 3) = 1}, rs k.val) = 0 := Fintype.sum_empty _
      have hsum : (∑ k : {k : Fin left.length // (1 : Fin 3) = 1}, ls k.val) = left.sum := by
        calc
          (∑ k : {k : Fin left.length // (1 : Fin 3) = 1}, ls k.val) = ∑ k, ls k :=
            (Equiv.subtypeUnivEquiv (fun _ : Fin left.length => rfl)).sum_comp ls
          _ = left.sum := by rw [← List.sum_ofFn, List.ofFn_get]
      omega
    · have hz0 : IsEmpty {k : Fin left.length // (1 : Fin 3) = 2} := ⟨fun k => by have h := k.property; contradiction⟩
      have hz1 : IsEmpty {k : Fin right.length // (0 : Fin 3) = 2} := ⟨fun k => by have h := k.property; contradiction⟩
      change (∑ k : {k : Fin left.length // (1 : Fin 3) = 2}, ls k.val) +
        (∑ k : {k : Fin right.length // (0 : Fin 3) = 2}, rs k.val) ≤ arms 2
      have h0 : (∑ k : {k : Fin left.length // (1 : Fin 3) = 2}, ls k.val) = 0 := Fintype.sum_empty _
      have h1 : (∑ k : {k : Fin right.length // (0 : Fin 3) = 2}, rs k.val) = 0 := Fintype.sum_empty _
      omega
  have hsum : (∑ k, sizes k) = left.sum+right.sum := by
    rw [Fin.sum_univ_add]
    simp [sizes,ls,rs, ← finSumFinEquiv_apply_left, ← finSumFinEquiv_apply_right,
      ← List.sum_ofFn]
  have hesum : (∑ k, es k) = extra.sum := by rw [← List.sum_ofFn, List.ofFn_get]
  have ht : center+(∑ k, sizes k)+(∑ k, es k) = 1+∑ j, arms j := by rw [hsum,hesum]; omega
  have hpart := append_on_free_short_arm arms center sizes es host hp hep hf hno (by simpa [hesum] using hextra) ht
  have hlist := partitionable_ofFn arms _ hpart
  have heq : List.ofFn (Fin.cases center
      (fun k : Fin ((left.length+right.length)+extra.length) =>
        Sum.elim sizes es (finSumFinEquiv.symm k))) = center::(left++right++extra) := by
    rw [List.ofFn_succ]
    simp only [Fin.cases_zero, Fin.cases_succ]
    rw [List.ofFn_add]
    have hleft : (List.ofFn fun k : Fin (left.length+right.length) =>
        Sum.elim sizes es (finSumFinEquiv.symm (Fin.castLE (Nat.le_add_right _ _) k))) = List.ofFn sizes := by
      congr 1
      funext k
      have hc : Fin.castLE (Nat.le_add_right _ _) k = Fin.castAdd extra.length k := by apply Fin.ext; rfl
      rw [hc]
      simp [← finSumFinEquiv_apply_left]
    have hright : (List.ofFn fun k : Fin extra.length =>
        Sum.elim sizes es (finSumFinEquiv.symm (Fin.natAdd (left.length+right.length) k))) = extra := by
      calc
        _ = List.ofFn es := by congr 1; funext k; simp [← finSumFinEquiv_apply_right]
        _ = extra := List.ofFn_get extra
    rw [hleft,hright]
    have hs : List.ofFn sizes = left++right := by
      rw [List.ofFn_add]
      have hl : (List.ofFn fun k : Fin left.length => sizes (Fin.castLE (Nat.le_add_right _ _) k)) = left := by
        calc
          _ = List.ofFn ls := by
            congr 1
            funext k
            have hc : Fin.castLE (Nat.le_add_right _ _) k = Fin.castAdd right.length k := by apply Fin.ext; rfl
            rw [hc]
            simp [sizes, ← finSumFinEquiv_apply_left]
          _ = left := List.ofFn_get left
      have hr : (List.ofFn fun k : Fin right.length => sizes (Fin.natAdd left.length k)) = right := by
        calc
          _ = List.ofFn rs := by congr 1; funext k; simp [sizes, ← finSumFinEquiv_apply_right]
          _ = right := List.ofFn_get right
      rw [hl,hr]
    rw [hs]
  rw [heq] at hlist
  exact hlist

/-- A tripod partition containing a part exactly equal to the shortest
arm is always realizable: reserve that arm and partition the remaining path. -/
theorem tripod_partition_with_short_arm_part (arms : Fin 3 → ℕ)
    (parts : List ℕ) (hshort : 0 < arms 2)
    (hpos : ∀ x ∈ parts, 0 < x)
    (htotal : arms 2+parts.sum = 1+∑ j, arms j) :
    Partitionable arms ((arms 2)::parts).get := by
  have hrest : parts.sum = 1+arms 0+arms 1 := by
    rw [Fin.sum_univ_three] at htotal
    omega
  have hbound : arms 1 < parts.sum := by omega
  obtain ⟨k,hlo,hhi⟩ := list_piece_cover parts hpos (arms 1) hbound
  let left := parts.take k.val
  let pivot := parts.get k
  let right := parts.drop (k.val+1)
  have hsplit : left++pivot::right = parts := by
    dsimp [left,pivot,right]
    have hh := List.take_append_drop k.val parts
    rw [List.drop_eq_getElem_cons k.isLt] at hh
    exact hh
  have hsum : left.sum+pivot+right.sum = parts.sum := by
    have hh := congrArg List.sum hsplit
    simp only [List.sum_append,List.sum_cons] at hh
    omega
  have hleft : left.sum ≤ arms 1 := hlo
  have hright : right.sum ≤ arms 0 := by
    have hh : arms 1 < left.sum+pivot := by
      dsimp [left,pivot] at *
      simpa [listPrefix,List.getD_eq_getElem?_getD] using hhi
    omega
  have hlpos : ∀ x ∈ left, 0 < x := fun x hx => hpos x ((List.take_sublist _ _).mem hx)
  have hrpos : ∀ x ∈ right, 0 < x := fun x hx => hpos x ((List.drop_sublist _ _).mem hx)
  have hextrapos : ∀ x ∈ [arms 2], 0 < x := by simpa using hshort
  have ht : pivot+left.sum+right.sum+[arms 2].sum = 1+∑ j, arms j := by
    simp only [List.sum_cons,List.sum_nil,add_zero]
    omega
  have hp := three_lists_realize_tripod arms pivot left right [arms 2] hlpos hrpos hextrapos
    hleft hright (by simp) ht
  have hperm : (pivot::(left++right++[arms 2])).Perm ((arms 2)::parts) := by
    have h1 : (pivot::(left++right++[arms 2])).Perm (left++pivot::right++[arms 2]) := by
      simpa [List.append_assoc] using
        (List.perm_middle (a := pivot) (l₁ := left) (l₂ := right++[arms 2])).symm
    have h2 : (left++pivot::right++[arms 2]) = parts++[arms 2] := by
      simpa [List.append_assoc] using congrArg (fun l => l++[arms 2]) hsplit
    have h3 : (parts++[arms 2]).Perm ((arms 2)::parts) := by simp
    exact h1.trans (h2 ▸ h3)
  exact (partitionable_list_perm arms _ _ hperm).1 hp


theorem tripod_partition_with_short_arm_subset (arms : Fin 3 → ℕ)
    (extra parts : List ℕ) (hextra : extra.sum = arms 2)
    (hextrapos : ∀ x ∈ extra, 0 < x) (hpos : ∀ x ∈ parts, 0 < x)
    (htotal : extra.sum+parts.sum = 1+∑ j, arms j) :
    Partitionable arms (extra++parts).get := by
  have hrest : parts.sum = 1+arms 0+arms 1 := by
    rw [Fin.sum_univ_three] at htotal
    omega
  have hbound : arms 1 < parts.sum := by omega
  obtain ⟨k,hlo,hhi⟩ := list_piece_cover parts hpos (arms 1) hbound
  let left := parts.take k.val
  let pivot := parts.get k
  let right := parts.drop (k.val+1)
  have hsplit : left++pivot::right = parts := by
    dsimp [left,pivot,right]
    have hh := List.take_append_drop k.val parts
    rw [List.drop_eq_getElem_cons k.isLt] at hh
    exact hh
  have hsum : left.sum+pivot+right.sum = parts.sum := by
    have hh := congrArg List.sum hsplit
    simp only [List.sum_append,List.sum_cons] at hh
    omega
  have hleft : left.sum ≤ arms 1 := hlo
  have hright : right.sum ≤ arms 0 := by
    have hh : arms 1 < left.sum+pivot := by
      dsimp [left,pivot] at *
      simpa [listPrefix,List.getD_eq_getElem?_getD] using hhi
    omega
  have hlpos : ∀ x ∈ left, 0 < x := fun x hx => hpos x ((List.take_sublist _ _).mem hx)
  have hrpos : ∀ x ∈ right, 0 < x := fun x hx => hpos x ((List.drop_sublist _ _).mem hx)
  have ht : pivot+left.sum+right.sum+extra.sum = 1+∑ j, arms j := by omega
  have hp := three_lists_realize_tripod arms pivot left right extra hlpos hrpos hextrapos
    hleft hright (by omega) ht
  have hperm : (pivot::(left++right++extra)).Perm (extra++parts) := by
    have h1 : (pivot::(left++right++extra)).Perm (left++pivot::right++extra) := by
      simpa [List.append_assoc] using
        (List.perm_middle (a := pivot) (l₁ := left) (l₂ := right++extra)).symm
    have h2 : (left++pivot::right++extra) = parts++extra := by
      simpa [List.append_assoc] using congrArg (fun l => l++extra) hsplit
    have h3 : (parts++extra).Perm (extra++parts) := List.perm_append_comm
    exact h1.trans (h2 ▸ h3)
  exact (partitionable_list_perm arms _ _ hperm).1 hp

/-- Any positive part list with a sublist summing to the shortest arm is
realizable, regardless of admissibility. -/
theorem tripod_partition_of_short_arm_sublist (arms : Fin 3 → ℕ) (parts chosen : List ℕ)
    (hsub : chosen.Sublist parts) (hsum : chosen.sum = arms 2)
    (hpos : ∀ x ∈ parts, 0 < x)
    (htotal : parts.sum = 1+∑ j, arms j) :
    Partitionable arms parts.get := by
  obtain ⟨rest,hperm⟩ := hsub.exists_perm_append
  have hchosen : ∀ x ∈ chosen, 0 < x := fun x hx => hpos x (hsub.mem hx)
  have hrest : ∀ x ∈ rest, 0 < x := by
    intro x hx
    apply hpos x
    apply hperm.mem_iff.mpr
    simp [hx]
  have ht : chosen.sum+rest.sum = 1+∑ j, arms j := by
    have hh := hperm.sum_eq
    simp only [List.sum_append] at hh
    omega
  have hp := tripod_partition_with_short_arm_subset arms chosen rest hsum hchosen hrest ht
  exact (partitionable_list_perm arms _ _ hperm).2 hp

end Hornak
```

### `lean/Conjectures/HornakMerge.lean` (7.9 KB)

```lean
import Conjectures.HornakPath

/-! Refining coarsened noncentral parts without changing a largest center. -/
namespace Hornak

/-- Any realizable coarsening whose central part is largest can be
refined into the positive pieces of its noncentral groups. -/
theorem refine_grouped_noncentral {m : ℕ} (arms : Fin m → ℕ) (center : ℕ)
    (groups : List (ℕ × List ℕ))
    (hpos : ∀ g ∈ groups, ∀ x ∈ groupPieces g, 0 < x)
    (hmax : ∀ g ∈ groups, groupSize g ≤ center)
    (htotal : center+(groups.map groupSize).sum = 1+∑ j, arms j)
    (hcoarse : Partitionable arms (Fin.cases center (fun j => groupSize (groups.get j)))) :
    Partitionable arms (center::groups.flatMap groupPieces).get := by
  classical
  let labels := Σ u : Fin groups.length, Fin (groupPieces (groups.get u)).length
  let e := Fintype.equivFin labels
  let size : Fin (Fintype.card labels) → ℕ := fun k =>
    (groupPieces (groups.get (e.symm k).1)).getD (e.symm k).2.val 0
  let group : Fin (Fintype.card labels) → Fin groups.length := fun k => (e.symm k).1
  have hp : ∀ k, 0 < size k := by
    intro k
    have hg : groups.get (e.symm k).1 ∈ groups := List.get_mem _ _
    have hv := hpos _ hg _ (List.get_mem (groupPieces (groups.get (e.symm k).1)) (e.symm k).2)
    dsimp [size]
    simpa [List.getD_eq_getElem?_getD, (e.symm k).2.isLt] using hv
  have hsumGroup : ∀ j : Fin groups.length,
      (∑ k : {k // group k = j}, size k.val) = groupSize (groups.get j) := indexed_group_sum groups
  have hsg : (∑ k, size k) = (groups.map groupSize).sum := by
    rw [← Fintype.sum_fiberwise group size]
    simp_rw [hsumGroup]
    rw [← List.sum_ofFn]
    congr 1
    rw [List.ofFn_eq_map]
    change (List.finRange groups.length).map (groupSize ∘ groups.get) = _
    rw [← List.map_map, List.map_get_finRange]
  have hm : ∀ j : Fin groups.length, (∑ k : {k // group k = j}, size k.val) ≤ center := by
    intro j
    rw [hsumGroup]
    exact hmax _ (List.get_mem _ _)
  have ht : center+(∑ k, size k) = 1+∑ j, arms j := by rw [hsg]; exact htotal
  have hc : Partitionable arms (Fin.cases center (fun j => ∑ k : {k // group k = j}, size k.val)) := by
    simp only [hsumGroup]
    exact hcoarse
  have hp' := refine_noncentral_parts arms center size group hp hm ht hc
  have hl := partitionable_ofFn arms _ hp'
  have hperm : (List.ofFn (Fin.cases center size)).Perm (center::groups.flatMap groupPieces) := by
    rw [List.ofFn_succ]
    simp only [Fin.cases_zero, Fin.cases_succ]
    exact (indexed_groups_perm_flatten groups).cons center
  exact (partitionable_list_perm arms _ _ hperm).1 hl

theorem partitionable_from_ofFn {m n : ℕ} (arms : Fin m → ℕ) (sizes : Fin n → ℕ)
    (hpart : Partitionable arms (List.ofFn sizes).get) : Partitionable arms sizes := by
  let e : Fin (List.ofFn sizes).length ≃ Fin n := finCongr List.length_ofFn
  apply partitionable_relabel arms (List.ofFn sizes).get sizes e _ hpart
  intro k
  rw [List.get_ofFn]
  rfl

/-- Two noncentral positive parts may be merged when their sum does not
exceed the largest part; realizing the coarsening realizes the original. -/
theorem tripod_merge_two_noncentral {m : ℕ} (arms : Fin m → ℕ)
    (center a b : ℕ) (rest : List ℕ)
    (ha : 0 < a) (hb : 0 < b) (hpos : ∀ x ∈ rest, 0 < x)
    (hab : a+b ≤ center) (hmax : ∀ x ∈ rest, x ≤ center)
    (htotal : center+a+b+rest.sum = 1+∑ j, arms j)
    (hcoarse : Partitionable arms (center::(a+b)::rest).get) :
    Partitionable arms (center::a::b::rest).get := by
  let groups : List (ℕ × List ℕ) := (a,[b])::rest.map (fun x => (x,[]))
  have hp : ∀ g ∈ groups, ∀ x ∈ groupPieces g, 0 < x := by
    intro g hg x hx
    simp only [groups, List.mem_cons, List.mem_map] at hg
    rcases hg with rfl | ⟨y,hy,rfl⟩
    · simp only [groupPieces, List.mem_cons, List.not_mem_nil, or_false] at hx
      rcases hx with rfl | rfl <;> assumption
    · simp only [groupPieces, List.mem_cons, List.not_mem_nil, or_false] at hx
      subst x
      exact hpos y hy
  have hm : ∀ g ∈ groups, groupSize g ≤ center := by
    intro g hg
    simp only [groups, List.mem_cons, List.mem_map] at hg
    rcases hg with rfl | ⟨y,hy,rfl⟩
    · simpa [groupSize] using hab
    · simpa [groupSize] using hmax y hy
  have ht : center+(groups.map groupSize).sum = 1+∑ j, arms j := by
    simpa [groups,groupSize,List.map_map, Function.comp_def, Nat.add_assoc] using htotal
  let coarse : Fin (groups.length+1) → ℕ := Fin.cases center (fun j => groupSize (groups.get j))
  have hlist : List.ofFn coarse = center::(a+b)::rest := by
    rw [List.ofFn_succ]
    change center::(List.ofFn fun j : Fin groups.length => groupSize (groups.get j)) = _
    have hs : (List.ofFn fun j : Fin groups.length => groupSize (groups.get j)) = groups.map groupSize := by
      rw [List.ofFn_eq_map]
      change (List.finRange groups.length).map (groupSize ∘ groups.get) = _
      rw [← List.map_map,List.map_get_finRange]
    rw [hs]
    simp [groups,groupSize, List.map_map, Function.comp_def]
  have hc : Partitionable arms coarse := by
    apply partitionable_from_ofFn arms coarse
    rw [hlist]
    exact hcoarse
  have hf := refine_grouped_noncentral arms center groups hp hm ht hc
  have hout : center::groups.flatMap groupPieces = center::a::b::rest := by
    simp [groups,groupPieces, List.flatMap_map]
  rw [hout] at hf
  exact hf

def NoMergeablePair (center : ℕ) (parts : List ℕ) : Prop :=
  ∀ a b rest, parts.Perm (a::b::rest) → center < a+b

/-- Repeatedly merge any two noncentral parts whose sum does not exceed
the largest part. This terminates and reduces to the no-mergeable-pair case. -/
theorem tripod_reduce_to_unmergeable {m : ℕ} (arms : Fin m → ℕ) (center : ℕ)
    (hbase : ∀ parts : List ℕ,
      (∀ x ∈ parts, 0 < x ∧ x ≤ center) →
      center+parts.sum = 1+∑ j, arms j →
      NoMergeablePair center parts → Partitionable arms (center::parts).get) :
    ∀ parts : List ℕ, (∀ x ∈ parts, 0 < x ∧ x ≤ center) →
      center+parts.sum = 1+∑ j, arms j → Partitionable arms (center::parts).get := by
  have main : ∀ n : ℕ, ∀ parts : List ℕ, parts.length = n →
      (∀ x ∈ parts, 0 < x ∧ x ≤ center) →
      center+parts.sum = 1+∑ j, arms j → Partitionable arms (center::parts).get := by
    intro n
    induction n using Nat.strong_induction_on with
    | h n ih =>
      intro parts hn hbounds htotal
      by_cases hterminal : NoMergeablePair center parts
      · exact hbase parts hbounds htotal hterminal
      · unfold NoMergeablePair at hterminal
        push Not at hterminal
        obtain ⟨a,b,rest,hperm,hab⟩ := hterminal
        have ha : 0 < a ∧ a ≤ center := hbounds a (hperm.mem_iff.mpr (by simp))
        have hb : 0 < b ∧ b ≤ center := hbounds b (hperm.mem_iff.mpr (by simp))
        have hrest : ∀ x ∈ rest, 0 < x ∧ x ≤ center := by
          intro x hx
          exact hbounds x (hperm.mem_iff.mpr (by simp [hx]))
        have ht : center+a+b+rest.sum = 1+∑ j, arms j := by
          have hh := hperm.sum_eq
          simp only [List.sum_cons] at hh
          omega
        have hlt : ((a+b)::rest).length < n := by
          have hh := hperm.length_eq
          simp only [List.length_cons] at hh ⊢
          omega
        have hmerged : ∀ x ∈ (a+b)::rest, 0 < x ∧ x ≤ center := by
          intro x hx
          simp only [List.mem_cons] at hx
          rcases hx with rfl | hx
          · exact ⟨by omega,hab⟩
          · exact hrest x hx
        have htmerged : center+((a+b)::rest).sum = 1+∑ j, arms j := by
          simp only [List.sum_cons]
          omega
        have hc := ih _ hlt ((a+b)::rest) rfl hmerged htmerged
        have href := tripod_merge_two_noncentral arms center a b rest ha.1 hb.1
          (fun x hx => (hrest x hx).1) hab (fun x hx => (hrest x hx).2) ht hc
        exact (partitionable_list_perm arms _ _ (hperm.cons center)).2 href
  intro parts hbounds htotal
  exact main parts.length parts rfl hbounds htotal

end Hornak
```

### `lean/Conjectures/HornakSmallBalance.lean` (2.4 KB)

```lean
import Conjectures.HornakMerge

/-! Initial steps of the all-small branch of the tripod reduction. -/
namespace Hornak

/-- Balancing the unique largest part with a smaller part is reversible:
reserve the reduced largest part centrally and shrink the increased part. -/
theorem balance_unique_largest {m : ℕ} (arms : Fin m → ℕ)
    (largest small : ℕ) (rest : List ℕ)
    (hsmall : 0 < small) (hgap : small+2 ≤ largest)
    (hrestpos : ∀ x ∈ rest, 0 < x) (hrestmax : ∀ x ∈ rest, x ≤ largest-1)
    (htotal : largest+small+rest.sum = 1+∑ j, arms j)
    (hnew : Partitionable arms ((largest-1)::(small+1)::rest).get) :
    Partitionable arms (largest::small::rest).get := by
  classical
  let newSizes : Fin (rest.length+1) → ℕ := Fin.cases (small+1) rest.get
  let oldSizes : Fin (rest.length+1) → ℕ := Fin.cases small rest.get
  have hmax : ∀ k, newSizes k ≤ largest-1 := by
    intro k
    cases k using Fin.cases with
    | zero => change small+1 ≤ largest-1; omega
    | succ k => exact hrestmax _ (List.get_mem _ _)
  have hpnew : Partitionable arms (Fin.cases (largest-1) newSizes) := by
    convert hnew using 1
    funext k
    cases k using Fin.cases with
    | zero => rfl
    | succ k =>
      cases k using Fin.cases with
      | zero => rfl
      | succ k => rfl
  obtain ⟨host,hfit⟩ := largest_first_to_assignment arms (largest-1) newSizes hmax hpnew
  have holdle : ∀ k, oldSizes k ≤ newSizes k := by
    intro k
    cases k using Fin.cases with
    | zero => change small ≤ small+1; omega
    | succ k => exact le_rfl
  have hf : ∀ j, (∑ k : {k // host k = j}, oldSizes k.val) ≤ arms j := by
    intro j
    calc
      (∑ k : {k // host k = j}, oldSizes k.val) ≤ ∑ k : {k // host k = j}, newSizes k.val := by
        exact Finset.sum_le_sum (fun k _ => holdle k.val)
      _ ≤ arms j := hfit j
  have hpos : ∀ k, 0 < oldSizes k := by
    intro k
    cases k using Fin.cases with
    | zero => exact hsmall
    | succ k => exact hrestpos _ (List.get_mem _ _)
  have ht : largest+(∑ k, oldSizes k) = 1+∑ j, arms j := by
    rw [Fin.sum_univ_succ]
    change largest+(small+∑ k : Fin rest.length, rest.get k) = _
    rw [← List.sum_ofFn,List.ofFn_get]
    omega
  have hp := partition_from_assignment arms largest oldSizes host hpos hf ht
  convert hp using 1
  funext k
  cases k using Fin.cases with
  | zero => rfl
  | succ k =>
    cases k using Fin.cases with
    | zero => rfl
    | succ k => rfl

end Hornak
```

