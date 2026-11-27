# 4. Kauers–Koutschan 递推猜想

- **英文原名**: Kauers–Koutschan recurrence conjecture
- **是否有 Lean 代码**: 无 Lean 代码（⬜）
- **Directory**: `results/kauers-koutschan-recurrence/`
- **Matched Lean Files**: `lean/Conjectures/KauersKoutschanCertificate.lean`

---

## 文字说明与证明

### `README.md`

# Kauers–Koutschan recurrence conjecture

Let $a_n$ count the permutations of $1,\ldots,n$ for which no entries two positions apart give a rise of exactly two. Kauers and Koutschan conjectured a specific order-eight recurrence for $a_n$. We prove it for every $n\ge0$. The same argument verifies the order-thirteen recurrence that Spahn and Zeilberger also accept for their $100 OEIS donation challenge. Independent review and sponsor adjudication are pending. [Original conjecture, §6](https://arxiv.org/abs/2202.07966) · [Prize, Challenge 1](https://sites.math.rutgers.edu/~zeilberg/mamarim/mamarimPDF/perms.pdf) · [Published operators](https://oeis.org/A189281)

The proof cuts the position and value sets into their two parity chains. Inclusion–exclusion on matched adjacencies in the chains produces a matrix with a unitarily invariant distribution. Its two-variable Schur moments are divided differences of derangement numbers. These moments give a short recurrence for the sums occurring in the exact permutation count. [Proof](PROOF.md) · [Exact symbolic checker](verify.py) · [Original operator, coefficients in ascending degree](operator.txt)

The checker substitutes the counting formula directly into both published operators over a rational polynomial ring. It handles the four initial indices separately. As independent enumeration checks, exhaustive enumeration agrees through length eight, and the divided-difference formula agrees with all 301 entries of Matsuo’s published table. [Enumeration table](https://oeis.org/A189281/b189281.txt)

Run from this directory with Python 3.10 or later and SymPy 1.14.

```sh
python -m pip install sympy==1.14.0
python verify.py
```

## Prior work

Kauers and Koutschan guessed the recurrence from enumeration data. Matsuo computed through length 300. Spahn and Zeilberger gave inclusion–exclusion methods and posed the prize. Padhi subsequently proved the existence of a recurrence for the whole directed and undirected family. For this specific operator, §6 of Padhi’s paper proves part of the required reduction and records the remaining obstruction. The accompanying repository also lists Challenge 1 as partial. A search of the authors’ pages, the OEIS entry and references, arXiv, GitHub, and exact-operator searches on November 21, 2026 found no earlier full proof. [Original authors](https://www.algebra.uni-linz.ac.at/people/mkauers/publications/kauers22.pdf) · [Sponsor’s updates](https://sites.math.rutgers.edu/~zeilberg/mamarim/mamarimhtml/perms.html) · [Padhi, §§5–6](https://arxiv.org/abs/2608.11290) · [Padhi’s code and status](https://github.com/jaideepsaipadhi/zeilberger-challenges) · [Research issue](https://github.com/1337isnot1337/solved-conjectures/issues/218)

### `PROOF.md`

# Kauers–Koutschan recurrence conjecture

Write $a_n$ for the number of permutations $\pi$ of $[n]$ satisfying $\pi(i+2)-\pi(i)\ne2$ for every $1\le i\le n-2$, including $a_0=1$. We prove that $\sum_{i=0}^8 P_i(n)a_{n+i}=0$ for every $n\ge0$, with exactly the polynomials listed in A189281. Row $i$ of the accompanying coefficient table gives $P_i$ in ascending degree, starting at row zero. We also verify the published order-thirteen operator. [Conjecture 10](https://arxiv.org/abs/2202.07966) · [OEIS operators](https://oeis.org/A189281) · [Coefficient table](operator.txt)

## 1. Inclusion–exclusion on two chains

Put $p=\lceil n/2\rceil$ and $q=\lfloor n/2\rfloor$. The odd and even positions, in their natural orders, form two chains of lengths $p,q$. The values form two chains with the same lengths. An offending pair is an oriented adjacency of a value chain that maps to an oriented adjacency of a position chain under $\pi^{-1}$.

Use inclusion–exclusion on these value-chain adjacencies. A selected subset groups each value chain into an ordered list of blocks of consecutive values of the same parity. A block of length $\ell$ has sign $(-1)^{\ell-1}$. Assign each block to one of the position chains. Within that chain its entries must be consecutive, in the specified order. If $k_i$ blocks go to position chain $i$, there are $k_i!$ orders for them, provided they fill that chain. Blocks are distinguishable by their original value intervals. This counts every permutation satisfying the selected adjacencies exactly once.

Let $u_i$ mark the length of position chain $i$, and $v_j$ the length of value chain $j$. Let $x_1,x_2$ be independent unit exponential random variables, so $\mathbb E x_i^k=k!$. Summing a nonempty signed block gives $z/(1+z)$. Summing the ordered list of such blocks in each value chain gives the generating function

```math
 F(u,v)=\mathbb E\prod_{j=1}^{2}
 \left(1-\sum_{i=1}^{2}x_i\frac{u_i v_j}{1+u_i v_j}\right)^{-1}.
```

Then $a_n$ is the coefficient of $u_1^p u_2^q v_1^p v_2^q$ in $F$. All series and expectations here are coefficientwise, so each uses only finitely many moments.

## 2. A Schur moment

Realize $x_i=|g_i|^2$ for independent complex Gaussian coordinates with density $\pi^{-1}e^{-|z|^2}$. Write $D=\mathrm{diag}(u_1,u_2)$ and $T=gg^*-I$. The matrix determinant lemma gives

```math
 \det(I-vDT)=
 \prod_i(1+u_i v)\left(1-\sum_i x_i\frac{u_i v}{1+u_i v}\right).
```

For a two-part partition $\lambda=(r,j)$ with $r\ge j\ge0$, write $s_\lambda$ for its Schur character. The two-variable Cauchy identity gives

```math
 F(u,v)=\prod_{i,j}(1+u_i v_j)
 \sum_{\lambda} s_\lambda(v_1,v_2)\,\mathbb E\,s_\lambda(DT).
\tag{1}
```

Indeed, for eigenvalues $z_1,z_2$ of $DT$, the Cauchy kernel is $\prod_{i,j}(1-z_i v_j)^{-1}$. This identity also follows directly by summing the two-variable alternant formula for $s_{(r,j)}$. It extends to all matrices by polynomial identity in each homogeneous degree.

The random matrix $T$ is invariant in law under unitary conjugation. For $\rho_\lambda=\det^j\otimes\mathrm{Sym}^{r-j}$ on $\mathbb C^2$, the expectation $\mathbb E\rho_\lambda(T)$ commutes with every $\rho_\lambda(U)$, $U\in U(2)$. This representation is irreducible. On homogeneous polynomials, the diagonal torus separates the monomials and the two off-diagonal infinitesimal operators connect adjacent monomials, proving irreducibility of the symmetric power. The determinant twist preserves it. Schur’s lemma and the trace therefore give

```math
 \mathbb E\,s_\lambda(DT)=s_\lambda(u_1,u_2)\,
 \frac{\mathbb E\,s_\lambda(T)}{r-j+1}.
\tag{2}
```

Let $t=|g_1|^2+|g_2|^2$. It has density $te^{-t}$ on the positive half-line. The eigenvalues of $T$ are $t-1,-1$. Put $k=r+1$, so the dimension in (2) is $k-j$. The alternant formula has denominator $(t-1)-(-1)=t$, which cancels the factor $t$ in the density. Define $D_\ell=\int_0^\infty e^{-t}(t-1)^\ell\,dt$. Integration by parts gives $D_0=1$ and $D_{\ell+1}=(\ell+1)D_\ell+(-1)^{\ell+1}$, the derangement numbers. The scalar in (2) is exactly

```math
 C(k,j)=\frac{(-1)^jD_k-(-1)^kD_j}{k-j}.
\tag{3}
```

## 3. Extracting the count

For each subset $S$ of the four cells of a $2$-by-$2$ square, write $d=|S|$ and let $r_i,c_i$ be its row and column sums. Selecting these numerator factors in (1) leaves total degree $n-d$ on each side. Put

```math
 m=n-d+1,\qquad J=\min(p-r_1,q-r_2,p-c_1,q-c_2).
```

The weights of $s_{(k-1,j)}(u_1,u_2)$ are the monomials of total degree $k+j-1$ with each exponent at least $j$, each with coefficient one. The same applies to $v$. Thus

```math
 a_n=\sum_{S\subseteq[2]\times[2]}\ \sum_{j=0}^{J} C(m-j,j).
\tag{4}
```

A negative upper limit gives zero. For every nonempty inner sum $2J\le m-1$, so its denominators are nonzero. This proves the formula including $n=0$.

## 4. A two-step recurrence for the full sum

For $m\ge0$ define

```math
 T_m=\sum_{0\le j<m-j}C(m-j,j)
 =\sum_{\substack{0\le k\le m\\2k\ne m}}
       \frac{(-1)^{m-k}D_k}{2k-m},\qquad
 U_m=\sum_{k=0}^{m}(-1)^{m-k}D_k .
```

The second expression for $T_m$ pairs $k$ with $m-k$. In $T_{m+2}$ separate the endpoints $0,m+2$. Together they contribute $D_{m+1}$ by the derangement recurrence. At each interior index $k+1$, substitute $D_{k+1}=(k+1)D_k+(-1)^{k+1}$. The constant terms sum to zero by $k\leftrightarrow m-k$. Writing $k+1=(2k-m)/2+(m+2)/2$ in the remaining terms yields

```math
 T_{m+2}=D_{m+1}-\frac{m+2}{2}T_m-\frac12 U_m
       +\frac12\,\mathbf{1}_{2\mid m}(-1)^{m/2}D_{m/2}.
\tag{5}
```

Also $U_{m+1}=D_{m+1}-U_m$. The half-index terms $E_j=(-1)^jD_j$ satisfy $E_{j+1}=-(j+1)E_j+1$.

## 5. Exact substitution into the conjectured operators

Here are the finite polynomial identities completing the proof. The included checker expands them over $\mathbb Q$, using the coefficients in A189281. We describe the arithmetic explicitly so that the identity can be replayed in another algebra system. [Checker](verify.py) · [Original operator](operator.txt) · [Published factorization of the order-thirteen operator](https://oeis.org/A189281)

For $t=4,\ldots,18$ write $A_t=a_{2h+t}$, where $h\ge0$ is arbitrary. Treat $T_{2h},T_{2h+1},D_{2h},U_{2h},E_h,1$ as six independent indeterminates over $\mathbb Q[h]$, with $B$ representing $1$ in the inhomogeneous recurrences. Generate the required positive shifts by (5) and the three first-order recurrences above. For each numerator subset take $s=t+1-d$ and let $J_0$ be the cutoff in (4) calculated at $n=t$. The contribution to $A_t$ is

```math
 T_{2h+s}-
 \sum_{i=J_0+1}^{\lfloor(s-1)/2\rfloor}
 \frac{(-1)^s(E_{h+s-i}-E_{h+i})}{s-2i}.
\tag{6}
```

Indeed the full sum includes exactly those omitted pairs with $j=h+i$. Formula (3) gives the displayed summand. All denominator factors are nonzero rational constants. Each computed $A_t$ is thus a linear form in the six indeterminates with polynomial coefficients in $h$.

Applying the original order-eight operator gives the following six coefficients in the indicated order.

| Base index | $T_{2h}$ | $T_{2h+1}$ | $D_{2h}$ | $U_{2h}$ | $E_h$ | $B$ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| $2h+4$ | 0 | 0 | 0 | 0 | 0 | 0 |
| $2h+5$ | 0 | 0 | 0 | 0 | 0 | 0 |

The checker verifies the same two polynomial identities for the equivalent order-thirteen operator using van Hoeij’s factorization. For $n=0,1,2,3$ direct substitution of (4) gives residual zero for both operators. Every $n\ge0$ occurs in these four initial indices or one of the two polynomial identities, proving the conjecture.

### `LEAN_COEFFICIENT_CERTIFICATE.md`

# Lean coefficient certificate

`lean/Conjectures/KauersKoutschanCertificate.lean` reproduces the exact rational polynomial operations in `verify.py` for both operators, with all six initial components independent, both parity classes and the four initial indices. It checks coefficient vectors (not sampled values of the polynomial variable).

- Lean 4.35.0, strict warning-as-error source check: exit 0.
- Source SHA-256: `b98df1fadf7b14633466a46282834597bc27a137c38ff040dec71a4c5c1a2745`.
- All six theorem declarations use only `propext`, `Classical.choice`, `Quot.sound`. The decisions are kernel reductions (`decide +kernel`).

Scope: the finite algebraic certificate, not yet the evaluation-homomorphism bridge, the all-index derivation of the moment recurrence, or the equality with the original permutation count. The full conjecture is not claimed Lean-verified. Project build and independent compiled-module replay remain pending.

---

## 对应的 Lean 4 代码

### `lean/Conjectures/KauersKoutschanCertificate.lean` (6.0 KB)

```lean
import Init

/-! Exact polynomial coefficient computation for Kauers--Koutschan,
    PROOF.md sections 4--5. The permutation-counting argument and the
    derivation of the Schur moment recurrence remain outside this file.
    Coefficients are in ascending order; six state components are
    handled as independent formal basis vectors.
-/
namespace KauersKoutschanCertificate
noncomputable section
set_option maxRecDepth 100000
set_option maxHeartbeats 0

abbrev Poly := List Rat

def add : Poly → Poly → Poly
  | [], q => q
  | p, [] => p
  | a::p, b::q => (a+b)::add p q

def scale (c : Rat) (p : Poly) : Poly := p.map (c * ·)
def sub (p q : Poly) : Poly := add p (scale (-1) q)
def mul : Poly → Poly → Poly
  | [], _ => []
  | a::p, q => add (scale a q) (0 :: mul p q)

def constant (r : Rat) : Poly := [r]
def nPoly (t : Nat) : Poly := [(t : Rat), 2]
def zeroPoly (p : Poly) : Bool := p.all (fun r => r == 0)
def signed (k : Nat) : Rat := if k % 2 = 0 then 1 else -1

def operatorCoeffs : List Poly := [
  [0, 262711, 1387742, -824875, -1855253, -111530, 680983, 364242, 84992, 10332, 640, 16],
  [0, -1050844, -9705192, -7414683, 3536494, 6459004, 3326393, 903534, 144684, 13756, 720, 16],
  [3492344, -2212342, -8507169, -11544227, -12034116, -8216995, -3442049, -890050, -142300, -13660, -720, -16],
  [19817984, 45323852, 825228, -57004661, -57059306, -28077270, -8398637, -1631510, -207980, -16828, -784, -16],
  [9586160, 6680237, -13772613, -27689586, -22162455, -9855085, -2629562, -427656, -41332, -2176, -48],
  [22192864, 44710768, -2924668, -52385912, -45161616, -18784740, -4549208, -674256, -60400, -3008, -64],
  [557152, -2032472, -2937392, -1594200, -517688, -122032, -19856, -1792, -64],
  [3786960, 7105324, -1191064, -8059160, -5938996, -2073752, -402736, -44528, -2624, -64],
  [-598208, -943004, 414196, 1213772, 728648, 203584, 29616, 2176, 64]]

def operatorAt (n : Poly) (cs : Poly) : Poly :=
  cs.foldr (fun c p => add (constant c) (mul n p)) []

def bit (mask i : Nat) : Nat := mask / 2^i % 2

def cells (t mask : Nat) : Nat × Int :=
  let a := bit mask 0
  let b := bit mask 1
  let c := bit mask 2
  let d := bit mask 3
  let p := Int.ofNat ((t+1)/2)
  let q := Int.ofNat (t/2)
  (t+1-a-b-c-d, min (min (p-(Int.ofNat a)-(Int.ofNat b)) (q-(Int.ofNat c)-(Int.ofNat d))) (min (p-(Int.ofNat a)-(Int.ofNat c)) (q-(Int.ofNat b)-(Int.ofNat d))))

def basis (i j : Nat) : Poly := if i=j then [1] else []

structure State where
  D : List Poly
  U : List Poly
  E : List Poly
  T : List Poly

def advance (i : Nat) (st : State) (k : Nat) : State :=
  let d := add (mul (nPoly (k+1)) (st.D[k]!)) (scale (signed (k+1)) (basis i 5))
  let u := sub d (st.U[k]!)
  let e := add (scale (-1) (mul [((k+1 : Nat) : Rat), 1] (st.E[k]!))) (basis i 5)
  let center := if k%2=0 then st.E[k/2]! else []
  let t := add d (scale (1/2) (add (sub (scale (-1) (mul (nPoly (k+2)) (st.T[k]!))) (st.U[k]!)) center))
  ⟨st.D ++ [d], st.U ++ [u], st.E ++ [e], st.T ++ [t]⟩

def state (i : Nat) : State :=
  (List.range 19).foldl (advance i)
    ⟨[basis i 2], [basis i 3], [basis i 4], [basis i 0,basis i 1]⟩

def count (st : State) (t : Nat) : Poly :=
  (List.range 16).foldl (fun acc mask =>
    let (s,j) := cells t mask
    let low := j.toNat+1
    let part := (List.range ((s+1)/2-low)).foldl (fun p r =>
      let k := low+r
      sub p (scale (signed s / ((s-2*k : Nat) : Rat)) (sub (st.E[s-k]!) (st.E[k]!))))
      (st.T[s]!)
    add acc part) []

def originalResidual (n : Poly) (values : List Poly) : Poly :=
  (operatorCoeffs.zip values).foldl
    (fun p (cs,v) => add p (mul (operatorAt n cs) v)) []

def zeilbergerResidual (n : Poly) (a : List Poly) : Poly :=
  let b := (List.range 11).map (fun (i : Nat) =>
    let k := add n (constant (i : Rat))
    add (add a[i+3]! a[i+2]!)
      (scale (1/2) (add (mul (add k [4]) a[i+1]!) (mul (sub k [1]) a[i]!))))
  let c := (List.range 7).map (fun (i : Nat) =>
    let k := add n (constant (i : Rat))
    add b[i+4]! (scale (1/2) (add (sub (mul (add k [4]) b[i+2]!) b[i+1]!) (mul (sub [1] k) b[i]!))))
  sub (sub (sub (add (sub (sub (scale 4 c[6]!) (scale 4 (mul (add n [11]) c[5]!)))
      (mul (add (scale 8 n) [75]) c[4]!)) (mul (sub [3] n) c[3]!))
      (scale 2 c[2]!)) (mul (add (scale 7 n) [22]) c[1]!)) (scale 4 (mul n c[0]!))

def originalCheck (t i : Nat) : Bool :=
  let st := state i
  zeroPoly (originalResidual (nPoly t) ((List.range 9).map (fun j => count st (t+j))))

def zeilbergerCheck (t i : Nat) : Bool :=
  let st := state i
  zeroPoly (zeilbergerResidual (nPoly t) ((List.range 14).map (fun j => count st (t+j))))

def directD (n : Nat) : List Rat :=
  (List.range (n+1)).foldl (fun ds k => ds ++ [((k+1 : Nat) : Rat)*ds[k]! + signed (k+1)]) [1]

def directCount (n : Nat) : Rat :=
  let ds := directD n
  (List.range 16).foldl (fun acc mask =>
    let (m, cutoff) := cells n mask
    if cutoff < 0 then acc else
    acc + ((List.range (cutoff.toNat+1)).foldl (fun v j =>
      let k := m-j
      v + (signed j*ds[k]! - signed k*ds[j]!) / ((k-j : Nat) : Rat)) 0)) 0

def initialOriginal (n : Nat) : Bool :=
  zeroPoly (originalResidual (constant (n : Rat)) ((List.range 9).map (fun j => constant (directCount (n+j)))))

def initialZeilberger (n : Nat) : Bool :=
  zeroPoly (zeilbergerResidual (constant (n : Rat)) ((List.range 14).map (fun j => constant (directCount (n+j)))))

theorem original_even : (List.range 6).all (originalCheck 4) = true := by decide +kernel
theorem original_odd : (List.range 6).all (originalCheck 5) = true := by decide +kernel
theorem zeilberger_even : (List.range 6).all (zeilbergerCheck 4) = true := by decide +kernel
theorem zeilberger_odd : (List.range 6).all (zeilbergerCheck 5) = true := by decide +kernel
theorem original_initial : (List.range 4).all initialOriginal = true := by decide +kernel
theorem zeilberger_initial : (List.range 4).all initialZeilberger = true := by decide +kernel

#print axioms original_even
#print axioms original_odd
#print axioms zeilberger_even
#print axioms zeilberger_odd
#print axioms original_initial
#print axioms zeilberger_initial
end
end KauersKoutschanCertificate
```

