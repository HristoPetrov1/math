# 23. Natalchenko–Sagdeev 非混合间隙填充猜想

- **英文原名**: Natalchenko–Sagdeev nonmixed-gap packing
- **是否有 Lean 代码**: 有 Lean 代码（完全验证 ✅）
- **Directory**: `results/nonmixed-gap-packing/`
- **Matched Lean Files**: `lean/Conjectures/NonmixedGapGeneral.lean`

---

## 文字说明与证明

### `README.md`

# Natalchenko–Sagdeev packing with two nonmixed gaps

[Collection](../../README.md) · [Catalogue](../../CONTENTS.md) · [Verification](../../docs/verification.md) · [Lean status](../../docs/lean-status.md)

## Result

Natalchenko–Sagdeev’s main packing conjecture for arbitrary gap counts. The same formula gives the circle parameter in their Section 4 question.

## Proof and sources

Read [the proof](PROOF.md) for the original problem, assumptions, argument, and cited sources. These notes are unrefereed.

## Verification

Run from the repository root:

```bash
python3 results/nonmixed-gap-packing/verify.py
```

See [the verification guide](../../docs/verification.md) for dependencies and the distinction between computational checks and formal proofs.

## Formalization

The complete three-case formula for positive coprime steps and arbitrary positive gap counts is formalized. It proves both the supremum of packing densities and the actual real circle maximum, with periodic attainment and literal tile semantics. Common-divisor normalization is proved. The full stated result passed source compilation, axiom audit, and independent kernel replay. See [the checked Lean scope](LEAN.md) and [the status report](../../docs/lean-status.md).

### `PROOF.md`

# Packing sets with two nonmixed gap lengths

Cinna Davis and GPT-6.2 Astra · November 2026 · Unrefereed proof

Let $a,b,k,m$ be positive integers with $\gcd(a,b)=1$. Consider the tile

```math
S=\{0,a,\ldots,ka,ka+b,\ldots,ka+mb\}
```

and its set of positive differences

```math
M=\{ia+jb:0\le i\le k,\ 0\le j\le m,\ i+j>0\}.
```

A set of centers $A\subseteq\mathbb Z$ packs translates of $S$ precisely when no two centers differ by an element of $M$. Write $\mu(M)$ for the supremum of their upper densities. Write $`\kappa(M)=\max_{t\in\mathbb R/\mathbb Z}\min_{w\in M}\|wt\|`$, where the norm denotes distance to the nearest integer.

**Theorem.** Put $s=k+m+1$ and write $a-b=sd+r$, with $0\le r\lt s$. Then

```math
\mu(M)=\kappa(M)=
\begin{cases}
1/s & r=0,
\\ (b+kd)/(ka+(m+1)b) & 1\le r\le m,
\\ (a-m(d+1))/((k+1)a+mb) & m\lt r\lt s.
\end{cases}
```

This proves the tightness conjecture following Theorem 2 of Natalchenko and Sagdeev and answers their question about $\kappa(M)$ in Section 4. They proved the packing lower bound in full generality, proved optimality when $k=1$ or $m=1$, and identified the two candidate interval lengths for an upper bound. We use their two intervals. The new step is an integer inequality relating their occupancy counts. [Original article](https://doi.org/10.1002/jgt.23269) · [Authors' formulation and proof](https://arxiv.org/html/2407.01101v2)

For example, $`S=\{0,5,10,13,16\}`$ has two gaps of length five followed by two of length three. Three centers at $0,1,2$ modulo $19$ give a packing. The theorem shows that every packing, periodic or otherwise, has upper density at most $3/19$.

## The two interval counts

Exchanging $(a,k)$ with $(b,m)$ preserves $M$. For $r>0$ this sends $(d,r)$ to $(-d-1,s-r)$ and interchanges the two formulas. Thus we can assume $a>b$ for the upper bound when $r>0$. Put

```math
D=ka+mb,\quad n_1=D+b,\quad n_2=D+a.
```

Suppose $0\in A$ and $A$ avoids $M$. Let $`J=|A\cap[0,n_1)|`$ and $`C=|A\cap[0,n_2)|`$.

**Counting lemma.** There exists an integer $z$ such that

```math
J\le b+kz,\qquad C\le a-mz. \tag{1}
```

Lift each site $t\in A\cap[0,n_2)$ to an integer pair $(x,y)$ with $ax-by=t$. Such lifts exist by coprimality. They differ by multiples of $T=(b,a)$. Give a lift the weight $mx+ky$. Translation by $T$ adds $D$ to its weight, so choose the unique lift of each site with weight in $[0,D)$. The lift of $0$ is $(0,0)$. Include $T$ as a final endpoint of weight $D$ and height zero. Here height means $ax-by$.

We check how two lifts can differ. For distinct lifted sites, and also for the two endpoints lifting $0$, take the difference $(u,v)$ in the direction of nondecreasing weight, so $mu+kv\ge0$. The following are the only possibilities.

| Type | Bounds on the displacement |
| --- | --- |
| Both coordinates positive | $u\ge1,\ v\ge1$ |
| $X$, with $v\le0$ | $u\ge k+1,\ v\ge1-m$ |
| $Y$, with $u\le0$ | $v\ge m+1,\ u\ge-k$ |

Indeed, if $v\le0$ then $u>0$ for a nonzero displacement of nonnegative weight. If $u\le k$, the weight condition forces $-v\le m$, so the positive height difference $ua+(-v)b$ belongs to $M$. This contradicts avoidance. Thus $u\ge k+1$. If also $v\le-m$, the height would increase by at least $(k+1)a+mb=n_2$, impossible inside $[0,n_2)$. This gives row $X$. If $u\le0$, the same weight argument shows that $v\le m$ would put $(-u)a+vb$ in $M$. Hence $v\ge m+1$. Then $u\le-k-1$ would give a height decrease of at least $(k+1)a+(m+1)b>n_2$. This proves row $Y$. The two copies of $0$ have displacement $T$ in the positive direction, which lies in the first row.

All three rows have strictly positive weight. In particular, distinct chosen lifts have distinct weights. Sort the lifts by weight, from $(0,0)$ to $T$. There are exactly $C$ steps. Write $`N_X,N_Y`$ for the numbers of steps of the indicated types and set $`z=N_Y-N_X`$. Summing the second coordinates in the table gives

```math
a=\sum v\ \ge\ C+mz.
```

For the first coordinates, a $Y$ step ordinarily contributes at least $1-k$. The one exception is $u=-k$. Such a step drops in height by at least $ka+(m+1)b=n_1$. Its starting site therefore lies in $`[n_1,n_2)`$. Each starting site occurs once, so at most $C-J$ steps have this exception. Summing gives

```math
b=\sum u\ \ge\ C+kN_X-kN_Y-(C-J)=J-kz.
```

This proves (1).

## The upper bound

Let $\delta$ be the claimed density. Each center starts an interval of length $n_1$ or $n_2$ in which the fraction of centers is at most $\delta$. To see this, translate the center to zero and apply (1).

* If $1\le r\le m$ and $z\le d$, then $J\le b+kd=\delta n_1$. If $z\ge d+1$, then $`C\le a-m(d+1)\le b+(k+1)d<\delta n_2`$. The last inequality follows from $`(b+kd)n_2-(b+(k+1)d)n_1=br`$.
* If $m\lt r\lt s$ and $z\ge d+1$, then $C\le a-m(d+1)=\delta n_2$. If $z\le d$, then $`J\le b+kd\le a-(m+1)(d+1)<\delta n_1`$. Here $`(a-m(d+1))n_1-(a-(m+1)(d+1))n_2=a(s-r)`$.

Starting at the left endpoint of any integer interval, take such a block if the first site is a center, and take a single empty site otherwise. Continue until the next block would overrun the interval. Each complete block has density at most $\delta$, and the remaining length is less than $n_2$. Dividing by the interval length and taking a limit gives $\mu(M)\le\delta$ for arbitrary packings. If $r=0$, simple counting gives the same bound $1/s$, since each disjoint tile contains $s$ sites and has bounded diameter.

## Attainment by a character

For rational $t=p/q$ in lowest terms, the residues $p x\bmod q$ permute the classes modulo $q$. If $`\min_{w\in M}\|wt\|=H/q`$, centers whose residues $p x\bmod q$ lie in $[0,H)$ have density $H/q$ and avoid every difference in $M$. Continuity in $t$ and density of rationals give $\mu(M)\ge\kappa(M)$.

For $r=0$, both $a,b$ are the same unit modulo $s$ by coprimality. Taking $t=p/s$ with $pa\equiv1\pmod s$ sends the differences to the nonzero classes $(i+j)/s$ on the circle, attaining $1/s$.

For $r>0$, exchange the two steps if necessary so that $1\le r\le m$. We now allow either order of $a,b$. Write $h=b+kd$ and $n=ka+(m+1)b$. We have $h>0$ for $d\ge0$, and for $`d<0`$ this follows from $h=a-(m+1)d-r$. Directly,

```math
n=sh+kr,\qquad ah-b(h+r)=dn.
```

Choose integers $U,V$ with $Ua+Vb=1$ and put $p=U(h+r)+Vh$. The second identity gives $ap\equiv h+r$ and $bp\equiv h\pmod n$. Thus each forbidden difference $ia+jb$, multiplied by $p$, has representative $(i+j)h+ir$ in $`[h,n-h]`$. The largest occurs at $(i,j)=(k,m)$ since $(k+m)h+kr=n-h$. The difference $b$ attains $h$, so $t=p/n$ gives $\kappa(M)\ge h/n$. The upper bound already proved gives equality throughout. The step exchange gives the last branch of the theorem as well.

The proof covers noncoprime steps after dividing by their greatest common divisor. Indeed each residue class modulo that divisor carries a copy of the reduced packing problem, and repeating a reduced packing in every class attains the same density. For the character value, multiplication by the divisor maps the circle onto itself.

## Reproducibility

The argument above is independent of computation. The [verifier](verify.py) enumerates finite anchored packings directly from forbidden differences and checks (1) and the two interval bounds. It also checks character attainment and the density of the associated periodic packing in a larger parameter range. Run `python3 results/nonmixed-gap-packing/verify.py` from the repository root. A literature search located the original 2025 statement and no earlier general resolution. Priority remains provisional.

### `LEAN.md`

# Checked Lean scope

`NonmixedGap.nonmixed_gap_density_general` proves the literal three-branch
formula in [the proof](PROOF.md) for all positive integer `a`, `b`, `k`, and `m`,
using the gap lengths divided by their greatest common divisor.
`nonmixed_gap_density` and `nonmixed_gap_density_nat` state the coprime cases.
The quotient and remainder of `a-b` are computed by integer Euclidean division,
so both orders of the gap lengths are covered.

The two conclusions are equality of the supremum of actual packing upper
densities with the displayed formula, and equality of the actual real circle
maximum with the same formula. `nonmixed_gap_general_periodic_optimum` supplies periodic
centers attaining the formula whose translates of the explicit tile are
pairwise disjoint.

The entry module is
[`NonmixedGapGeneral.lean`](../../lean/Conjectures/NonmixedGapGeneral.lean).
Its imports prove the normalized-lift counting lemma, the adaptive interval
bound, actual density limits, periodic modular-window packings, rational-time
character bounds, and the real-time circle endpoint. `packs_iff_avoids` connects
the forbidden-difference definition to disjoint translates of the literal tile.

The circle proof uses the checked `Loneliness` distance and continuity modules.
It does not replace the maximum over real time with an unproved finite search.
No counting lemma, recognizer, asymptotic statement, or published theorem is
left as a hypothesis. Common-divisor normalization is proved by exact residue-class counts and
periodic block expansion. The paper's example with gap lengths five and three
and counts two and two has both values `3/19`; centers with residues `0,1,2`
modulo `19` are checked as a literal optimal tile packing.

## Validation

All twelve source modules compiled with the pinned toolchain. An axiom audit
checked 325 declarations in the `NonmixedGap` namespace. Independent
`leanchecker` replay passed all twelve modules. Allowed transitive axioms are only
`propext`, `Classical.choice`, and `Quot.sound`.
Run `scripts/verify_lean.sh` from the repository root for the accepted-package
source build, axiom audit, and kernel replays. Local module checks and hosted
CI are recorded separately.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/NonmixedGapGeneral.lean` (6.7 KB)

```lean
import Conjectures.NonmixedGapScaling

namespace NonmixedGap

/-- Scaling the forbidden differences preserves the certified circle
clearance after scaling the period and window by the same factor. -/
theorem CharacterCertificate.scale {a b k m P p H g : ℤ} (hg : 0 < g)
    (h : CharacterCertificate a b k m P p H) :
    CharacterCertificate (g*a) (g*b) k m (g*P) p (g*H) := by
  refine ⟨mul_pos hg h.period_pos,mul_nonneg (le_of_lt hg) h.window_nonneg,?_,?_,?_⟩
  · have hh := mul_le_mul_of_nonneg_left h.window_half (le_of_lt hg)
    nlinarith only [hh]
  · let G : ℤ := Int.gcd p (g*P)
    have hG1 : G ∣ p := Int.gcd_dvd_left _ _
    have hG2 : G ∣ g*P := Int.gcd_dvd_right _ _
    have hG : G ∣ g*(Int.gcd p P : ℤ) := by
      rw [Int.gcd_eq_gcd_ab,mul_add]
      apply dvd_add
      · have hh := dvd_mul_of_dvd_left hG1 (g*Int.gcdA p P)
        convert hh using 1
        ring
      · have hh := dvd_mul_of_dvd_left hG2 (Int.gcdB p P)
        convert hh using 1
        ring
    obtain ⟨c,hc⟩ := h.kernel_divides
    rw [hc]
    simpa only [mul_assoc] using dvd_mul_of_dvd_left hG c
  · intro i j hi hik hj hjm hij
    obtain ⟨hlo,hhi⟩ := h.separated i j hi hik hj hjm hij
    have he : p*(i*(g*a)+j*(g*b)) = g*(p*(i*a+j*b)) := by ring
    rw [he,Int.mul_emod_mul_of_pos _ _ hg]
    constructor
    · exact mul_le_mul_of_nonneg_left hlo (le_of_lt hg)
    · have hh := mul_le_mul_of_nonneg_left hhi (le_of_lt hg)
      nlinarith only [hh]

theorem optimal_character_formula {a b k m : ℤ}
    (ha : 0 < a) (hb : 0 < b) (hk : 0 < k) (hm : 0 < m) (hcop : IsCoprime a b) :
    ∃ P p H : ℤ, CharacterCertificate a b k m P p H ∧
      (H:ℝ)/(P:ℝ) = formula a b k m := by
  obtain ⟨U,V,hbez⟩ := hcop
  let s := k+m+1
  let d := (a-b)/s
  let r := (a-b)%s
  have hs : 0 < s := by dsimp [s]; omega
  have heq : a-b=(k+m+1)*d+r := by
    have hh := Int.emod_add_mul_ediv (a-b) s
    dsimp [s,d,r] at hh ⊢
    nlinarith only [hh]
  have hr0 : 0 ≤ r := Int.emod_nonneg _ (ne_of_gt hs)
  have hrs : r < k+m+1 := Int.emod_lt_of_pos _ hs
  rw [formula_eq_densityValue ha hb hk hm heq hr0 hrs]
  exact optimal_character ha hb hk hm hbez heq hr0 hrs

theorem scaled_circleValue {g a b k m : ℤ}
    (hg : 0 < g) (ha : 0 < a) (hb : 0 < b) (hk : 0 < k) (hm : 0 < m)
    (hcop : IsCoprime a b) : circleValue (g*a) (g*b) k m = formula a b k m := by
  apply le_antisymm
  · apply Loneliness.value_le_of_rat
    intro q
    obtain ⟨P,p,H,hcert,hratio⟩ := rational_character (mul_pos hg ha) (mul_pos hg hb) hk hm q
    obtain ⟨hA,hdensity⟩ := hcert.packing
    have hh := scaled_upperDensity_le hg ha hb hk hm hcop hA
    rw [hdensity] at hh
    rwa [hratio]
  · obtain ⟨P,p,H,hcert,hratio⟩ := optimal_character_formula ha hb hk hm hcop
    have hh := (hcert.scale hg).le_circleValue (mul_pos hg ha) (mul_pos hg hb)
    have hgR : (g:ℝ) ≠ 0 := by exact_mod_cast ne_of_gt hg
    have he : ((g*H:ℤ):ℝ)/((g*P:ℤ):ℝ) = (H:ℝ)/(P:ℝ) := by
      push_cast
      exact mul_div_mul_left _ _ hgR
    rwa [he,hratio] at hh

/-- The noncoprime extension: the exact density and circle value are those of
the gap lengths divided by their greatest common divisor. -/
theorem nonmixed_gap_density_general (a b k m : ℤ)
    (ha : 0 < a) (hb : 0 < b) (hk : 0 < k) (hm : 0 < m) :
    packingDensity a b k m = formula (a/(Int.gcd a b : ℤ)) (b/(Int.gcd a b : ℤ)) k m ∧
    circleValue a b k m = formula (a/(Int.gcd a b : ℤ)) (b/(Int.gcd a b : ℤ)) k m := by
  have hgN := Int.gcd_pos_of_ne_zero_left b (ne_of_gt ha)
  let g : ℤ := Int.gcd a b
  have hg : 0 < g := by dsimp [g]; exact_mod_cast hgN
  obtain ⟨a',b',hcop,ha',hb'⟩ := Int.exists_gcd_one hgN
  have hea : a=g*a' := by dsimp [g]; nlinarith only [ha']
  have heb : b=g*b' := by dsimp [g]; nlinarith only [hb']
  have ha'p : 0 < a' := by rw [hea] at ha; exact pos_of_mul_pos_right ha (le_of_lt hg)
  have hb'p : 0 < b' := by rw [heb] at hb; exact pos_of_mul_pos_right hb (le_of_lt hg)
  have hca : a/(Int.gcd a b : ℤ)=a' := by
    change a/g=a'
    rw [hea,Int.mul_ediv_cancel_left _ (ne_of_gt hg)]
  have hcb : b/(Int.gcd a b : ℤ)=b' := by
    change b/g=b'
    rw [heb,Int.mul_ediv_cancel_left _ (ne_of_gt hg)]
  rw [hca,hcb]
  have hcop' := Int.isCoprime_iff_gcd_eq_one.mpr hcop
  constructor
  · rw [hea,heb]
    exact scaled_packingDensity hg ha'p hb'p hk hm hcop'
  · rw [hea,heb]
    exact scaled_circleValue hg ha'p hb'p hk hm hcop'

theorem nonmixed_gap_general_periodic_optimum (a b k m : ℤ)
    (ha : 0 < a) (hb : 0 < b) (hk : 0 < k) (hm : 0 < m) :
    ∃ (A : Set ℤ) (P : ℤ), 0 < P ∧ IsPeriodic A P ∧ Packs A (tile a b k m) ∧
      upperDensity A = packingDensity a b k m := by
  have hgN := Int.gcd_pos_of_ne_zero_left b (ne_of_gt ha)
  let g : ℤ := Int.gcd a b
  have hg : 0 < g := by dsimp [g]; exact_mod_cast hgN
  obtain ⟨a',b',hcop,ha',hb'⟩ := Int.exists_gcd_one hgN
  have hea : a=g*a' := by dsimp [g]; nlinarith only [ha']
  have heb : b=g*b' := by dsimp [g]; nlinarith only [hb']
  have ha'p : 0 < a' := by rw [hea] at ha; exact pos_of_mul_pos_right ha (le_of_lt hg)
  have hb'p : 0 < b' := by rw [heb] at hb; exact pos_of_mul_pos_right hb (le_of_lt hg)
  have hcop' := Int.isCoprime_iff_gcd_eq_one.mpr hcop
  obtain ⟨A,P,hP,hperiod,hpack,hvalue⟩ := nonmixed_gap_periodic_optimum a' b' k m ha'p hb'p hk hm hcop'
  have hA := (packs_iff_avoids ha'p hb'p (le_of_lt hk) (le_of_lt hm)).mp hpack
  refine ⟨blowUp A g,g*P,mul_pos hg hP,blowUp_periodic hg hperiod,?_,?_⟩
  · apply (packs_iff_avoids ha hb (le_of_lt hk) (le_of_lt hm)).mpr
    rw [hea,heb]
    exact avoids_blowUp hg hA
  · rw [blowUp_upperDensity hg hP hperiod,hvalue,hea,heb]
    exact (scaled_packingDensity hg ha'p hb'p hk hm hcop').symm

theorem example_five_three_two_two :
    packingDensity 5 3 2 2 = 3/19 ∧ circleValue 5 3 2 2 = 3/19 := by
  have hh := nonmixed_gap_density 5 3 2 2 (by norm_num) (by norm_num)
    (by norm_num) (by norm_num) (Int.isCoprime_iff_gcd_eq_one.mpr (by decide))
  norm_num [formula] at hh ⊢
  exact hh

theorem example_five_three_two_two_packing :
    Packs {t : ℤ | t%19 < 3} (tile 5 3 2 2) ∧
      upperDensity {t : ℤ | t%19 < 3} = 3/19 := by
  have hcert : CharacterCertificate 5 3 2 2 19 1 3 := by
    refine ⟨by norm_num,by norm_num,by norm_num,by decide,?_⟩
    intro i j hi hik hj hjm hij
    have hlo : 0 ≤ i*5+j*3 := by omega
    have hhi : i*5+j*3 < 19 := by omega
    rw [one_mul,Int.emod_eq_of_lt hlo hhi]
    constructor <;> omega
  obtain ⟨hA,hdensity⟩ := hcert.packing
  have he : modularWindow 19 1 3 = {t : ℤ | t%19 < 3} := by
    ext t
    simp only [modularWindow,Set.mem_ofPred_eq,one_mul]
  rw [he] at hA hdensity
  exact ⟨(packs_iff_avoids (by norm_num) (by norm_num) (by norm_num) (by norm_num)).mpr hA,
    hdensity⟩

end NonmixedGap
```

