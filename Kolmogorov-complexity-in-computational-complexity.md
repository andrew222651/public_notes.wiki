All logarithms are base 2. Fix an optimal prefix-free universal machine $U$. Let $K(x)$ be prefix Kolmogorov complexity and write $a(x)=2^{-K(x)}$. Then $\sum_x a(x)\le 1$.

Let $\mathbf m(x)$ be the Solomonoff-Levin universal a priori semimeasure. By the coding theorem, $\mathbf m(x)=\Theta(2^{-K(x)})$. Thus one may replace $2^{-K(x)}$ by $\mathbf m(x)$ in the estimates below at the cost of changing constants.

For length-n statements, define $Z_n=\sum_{|x|=n}2^{-K(x)}$ and

$$\mu_n(x)=\frac{2^{-K(x)}}{Z_n},\qquad |x|=n.$$

All hidden constants may depend on the fixed universal machine and on fixed algorithms under discussion, but not on $n$ or $x$.

## Basic length-n facts

For every $n$, $\min_{|x|=n} K(x)=K(n)+O(1)$. The lower bound holds because $n$ is computable from $x$. The upper bound is witnessed by $0^n$.

Also, $Z_n=\Theta(2^{-K(n)})$. The lower bound again follows from $0^n$. For the upper bound, $n\mapsto Z_n$ is a lower semicomputable semimeasure on the natural numbers, so it is dominated by the universal semimeasure on integers.

There is constant $\mu_n$-mass on very simple strings. For example, $\mu_n(0^n)=\Omega(1)$. There is also constant mass on nearly incompressible strings: for some constant $c>0$,

```math
\mu_n\{x:K(x)\ge n+K(n)-c\}=\Omega(1).
```

Consequently, $K(x)$ is usually linear in $n$ under $\mu_n$, but its normalized average is bounded away from 1. More precisely, there are constants $0<c<C<1$ such that

```math
c\le \mathbb E_{x\sim\mu_n}\!\left[\frac{K(x)}{n}\right]\le C
```

for all sufficiently large $n$.

## Universal average case equals worst case for computable scores

Let $s(x)\ge 0$ be a total computable score, such as running time, space usage, or approximation error for a computable target function. Let $S(n)=\max_{|x|=n}s(x)$. Then

$$\mathbb E_{x\sim\mu_n}[s(x)]=\Theta(S(n)).$$

The upper bound is immediate. For the lower bound, let $x_n$ be the lexicographically first length-n string attaining $S(n)$. Since $s$ is computable, $x_n$ is computable from $n$, so $K(x_n)\le K(n)+O_s(1)$. Hence $\mu_n(x_n)=\Omega_s(1)$, and therefore $\mathbb E_{\mu_n}[s(x)]=\Omega_s(S(n))$.

Equivalently, in unnormalized form,

$$\sum_{|x|=n}2^{-K(x)}s(x)=\Theta(2^{-K(n)}S(n)).$$

This is the length-conditioned form of the Li-Vitányi principle that average time and space under the universal distribution have the same order as worst-case time and space.

The computability hypothesis is essential. The theorem applies to approximation ratios for computable target functions, and to resource-bounded Kolmogorov complexity $K^t$ when $t$ is computable. It does not directly apply to the score $`x\mapsto \max\{A(x)/K(x),K(x)/A(x)\}`$, because $K(x)$ is not computable.

## Worst-case multiplicative approximation of $K(x)$

Let $A(x)>0$ be a total computable approximator. Define its worst-case multiplicative ratio on $n$-bit strings by

```math
\rho_A(n)=\max_{|x|=n}\max\left\{\frac{A(x)}{K(x)},\frac{K(x)}{A(x)}\right\}.
```

Then

```math
\rho_A(n)=\Omega_A\!\left(\sqrt{\frac{n}{K(n)}}\right).
```

Since $K(n)\le \log n+2\log\log n+O(1)$, every total computable approximator satisfies

```math
\rho_A(n)=\Omega_A\!\left(\sqrt{\frac{n}{\log n}}\right).
```

Proof. Choose $`y\in\{0,1\}^n`$ with $K(y)\ge n$. Then $A(y)\ge n/\rho_A(n)$. Let $x$ be the lexicographically first length-n string maximizing $A(x)$. Since $A$ is computable, $K(x)\le K(n)+O_A(1)$. Also $A(x)\ge A(y)$, while $A(x)\le \rho_A(n)K(x)$. Hence

$$\frac{n}{\rho_A(n)}\le A(x)\le \rho_A(n)(K(n)+O_A(1)),$$

so $\rho_A(n)^2\ge n/(K(n)+O_A(1))$.

A trivial upper bound is achieved by $A(x)=\lceil\sqrt{|x|}\rceil$. Since $1\le K(x)\le |x|+K(|x|)+O(1)=|x|+O(\log |x|)$, this gives $\rho_A(n)=O(\sqrt n)$. Therefore

```math
\Omega\!\left(\sqrt{\frac{n}{\log n}}\right)\le \inf_A \rho_A(n)\le O(\sqrt n).
```

The sharper bound $\Omega_A(\sqrt{n/K(n)})$ can be much stronger on simple lengths. For every unbounded computable function $h$, there are infinitely many $n$ with $K(n)\le h(n)+O_h(1)$. Hence every computable approximator has

```math
\rho_A(n)=\Omega_{A,h}\!\left(\sqrt{\frac{n}{h(n)}}\right)
```

for infinitely many $n$.

## Uniform-average approximation of $K(x)$

Let $X_n$ be uniform on $`\{0,1\}^n`$. Approximating $K(x)$ by $|x|$ gives

```math
\mathbb E_{X_n}\left[\max\left\{\frac{K(X_n)}{n},\frac{n}{K(X_n)}\right\}\right]=1+O\!\left(\frac{K(n)}{n}\right)=1+O\!\left(\frac{\log n}{n}\right).
```

The upper tail is harmless because $K(x)\le n+K(n)+O(1)$. The lower tail is controlled by the counting bound $\Pr[K(X_n)<n-d]\le 2^{-d+O(1)}$.

Thus returning the length is almost optimal under the uniform distribution, even though it is poor in the worst case.

## Universal-average approximation of $K(x)$

Under $\mu_n$, returning the length has expected multiplicative ratio

```math
\mathbb E_{x\sim\mu_n}\left[\max\left\{\frac{n}{K(x)},\frac{K(x)}{n}\right\}\right]=\Theta\!\left(\frac{n}{K(n)}\right).
```

The lower bound comes from the constant $\mu_n$-mass of strings such as $0^n$, whose complexity is $K(n)+O(1)$. The upper bound follows from $K(x)\ge K(n)-O(1)$ for every $|x|=n$, and $K(x)\le n+K(n)+O(1)$.

More generally, for any length-only estimator $g(n)>0$,

```math
\mathbb E_{x\sim\mu_n}\left[\max\left\{\frac{g(n)}{K(x)},\frac{K(x)}{g(n)}\right\}\right]=\Theta\!\left(\max\left\{\frac{g(n)}{K(n)},\frac{n}{g(n)}\right\}\right).
```

If $K(n)$ were known, the optimal length-only choice would be $g(n)\asymp\sqrt{nK(n)}$, with expected ratio $\Theta(\sqrt{n/K(n)})$.

Thus $g(n)=n$ is excellent under the uniform distribution but poor under the length-conditioned universal distribution.

## Resource-bounded Kolmogorov complexity

Let $t$ be a computable time bound, large enough to permit direct printing of an $n$-bit string. Define

```math
K^t(x)=\min\{|p|:U(p)=x\text{ within }t(|x|)\text{ steps}\}.
```

Then $K(x)\le K^t(x)$. Also, $K^t(x)\le n+O(\log n)$ for every $|x|=n$, by a direct-print program.

For computable $t$, $K^t(x)$ is computable by exhaustive simulation: simulate all programs up to the direct-print upper bound for $t(n)$ steps and take the shortest one that outputs $x$. Therefore, without an efficiency restriction on the approximating algorithm, $K^t$ can be computed exactly. Meaningful approximation questions for $K^t$ must restrict the approximator's running time, circuit size, or another resource.

For a fixed efficient approximator $A$, the score

```math
e_A^t(x)=\max\left\{\frac{A(x)}{K^t(x)},\frac{K^t(x)}{A(x)}\right\}-1
```

is computable. Hence the universal average/worst-case equivalence applies:

```math
\mathbb E_{\mu_n}[e_A^t(x)]=\Theta_A\!\left(\max_{|x|=n}e_A^t(x)\right).
```

Returning $n$ remains a $1+O(\log n/n)$ uniform-average approximation to $K^t(x)$, assuming $t$ allows direct printing. Under $\mu_n$, it need not be a constant-factor expected-ratio approximation: the string $0^n$ has constant $\mu_n$-mass and usually $K^t(0^n)=O(\log n)$, giving expected ratio at least $\Omega(n/\log n)$. Sharper bounds depend on how quickly short descriptions of $n$ can be decoded within the time bound $t$.

## Heuristic decision algorithms under the universal distribution

Let $`L\subseteq\{0,1\}^\ast`$ be decidable, and let $A(x;n)$ be a deterministic heuristic algorithm. Define the length-n error set by

```math
\textrm{Err}_n(A,L)=\{x\in\{0,1\}^n:A(x;n)\ne L(x)\}.
```

The normalized universal error probability is $\varepsilon_A(n)=\mu_n(\textrm{Err}_n(A,L))$.

If $`\textrm{Err}_n(A,L) \ne \varnothing`$, then $\varepsilon_A(n) \ge c_{A,L,U} > 0$. Indeed, let $x_n$ be the lexicographically first error at length $n$. Since $L$ is decidable and $A$ is fixed, $x_n$ is computable from $n$. Hence $K(x_n)\le K(n)+O_{A,L}(1)$, so

$$\mu_n(x_n)=\frac{2^{-K(x_n)}}{Z_n}=\Omega_{A,L,U}(1).$$

Therefore $\varepsilon_A(n)=o(1)$ implies that $A$ is wrong on only finitely many inputs. If $A$ is polynomial time, those finitely many exceptions can be hardcoded, yielding a polynomial-time exact decider for $L$.

This is the deterministic core of the Levin/Li/Vitányi phenomenon used in average-case complexity: under the length-conditioned universal distribution, sufficiently small average error collapses to worst-case correctness, provided the language is decidable.

For the unnormalized error mass

$$\widetilde\varepsilon_A(n)=\sum_{x\in\textrm{Err}_n(A,L)}2^{-K(x)},$$

any error at length $n$ implies $\widetilde\varepsilon_A(n)\ge c_{A,L,U}2^{-K(n)}$. Since $K(n)\le \log n+2\log\log n+O(1)$, a uniform sufficient condition for finite error is

```math
\widetilde\varepsilon_A(n)=o\!\left(\frac{1}{n(\log n)^2}\right).
```

In particular, any bound of the form $\widetilde\varepsilon_A(n)\le 1/n^{1+\delta}$, for fixed $\delta>0$, rules out errors on infinitely many lengths.

The normalized statement is stronger and cleaner: for decidable $L$, any $o(1)$ normalized universal error already collapses to worst-case correctness outside finitely many inputs.

## Proof-theoretic obstruction

Suppose a formal system proves an unnormalized error bound $\widetilde\varepsilon_A(n)\le f(n)$ and also proves that errors occur for infinitely many $n$. For such an $n$, let $x_n$ be the lexicographically first erroneous string. Then $2^{-K(x_n)}\le f(n)$, so $K(x_n)\ge \log(1/f(n))$.

For normalized error, $\varepsilon_A(n)\le f(n)$ implies

$$K(x_n)\ge K(n)+\log\frac1{f(n)}-O(1).$$

Thus sufficiently small proved error bounds, together with infinitely many proved errors, amount to proving unbounded Kolmogorov-complexity lower bounds for a definable sequence of strings. Chaitin-style incompleteness gives a metamathematical obstruction: a fixed sufficiently strong sound formal system cannot prove arbitrarily large individual Kolmogorov-complexity lower bounds for specific strings.

For normalized universal error and decidable languages, the mathematical obstruction is stronger: $o(1)$ error and infinitely many error lengths are incompatible.