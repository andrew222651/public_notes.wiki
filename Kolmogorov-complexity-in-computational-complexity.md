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

<details>
<summary>Proof</summary>
Choose $`y\in\{0,1\}^n`$ with $K(y)\ge n$. Then $A(y)\ge n/\rho_A(n)$. Let $x$ be the lexicographically first length-n string maximizing $A(x)$. Since $A$ is computable, $K(x)\le K(n)+O_A(1)$. Also $A(x)\ge A(y)$, while $A(x)\le \rho_A(n)K(x)$. Hence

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
</details>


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


## Resource-bounded induction and cumulative prediction error

We must be able to define how good a computable approximation to Solomonoff's prior is. 

Given the above, we cannot use the usual framework of approximation algorithms. One
option is given below.

In Solomonoff's universal theory of induction, predictive performance on infinite binary streams $x \in \{0,1\}^\infty$ is measured by the cumulative squared error against an unknown computable environment $\mu$. For the incomputable universal prior $\mathbf m$, Solomonoff - Complexity-Based Induction Systems establishes that

```math
\sum_{t=1}^\infty \mathbb{E}_{x_{\lt t}\sim\mu} \left[\Big(\mathbf{m}(x_t = 1 \mid{} x_{\lt t}) - \mu(x_t = 1 \mid{} x_{\lt t}) \Big)^2\right] \le \frac{\ln{2}}{2} K(\mu).
```

This criterion is fundamental for three reasons:
1. **Asymptotic convergence:** Because the infinite series converges to a finite bound, the instantaneous squared error must decay faster than $1/t$, guaranteeing that the conditional predictions converge almost surely to the true conditional probabilities $\mu(x_t=1\mid x_{\lt t})$.
2. **Occam bound:** The total lifetime error is bounded strictly by the description complexity $K(\mu)$ of the environment; simpler regularities are learned rapidly.
3. **Robustness:** Unlike horizon-dependent or one-step criteria, requiring finite cumulative error over the infinite horizon eliminates trivial static predictors without assuming prior knowledge of the sequence length.

Below we define the resource-bounded analog, show that trivial algorithms accumulate infinite error, and construct a uniform polynomial-time predictor that achieves a finite error bound on all time-bounded computable environments.

### The resource-bounded induction setting

Let $T: \mathbb N \to \mathbb N$ be a computable, monotone time bound per step.

As in Hutter - Universal Artificial Intelligence, define the benchmark class $\mathcal M_T$ of $T$-time computable measures by

```math
\mathcal M_T = \left\{ \mu_p : p \in \{0,1\}^*, \; \forall t \ge 1, \; \forall x_{\lt t} \in \{0,1\}^{t-1}, \; \text{Time}\big(U(p, x_{\lt t})\big) \le T(t) \right\},
```

where $p$ is a prefix-free program on $U$ of length $|p|$ computing the conditional distributions $\mu_p(x_t=1\mid x_{\lt t})$.

Let $\mathcal A$ be the class of uniform, deterministic predictors $A$ computing $A(x_t=1\mid x_{\lt t}) \in [0,1]$ sequentially such that $\text{Time}(A(x_{\lt t})) \le O(t \cdot T(t))$.

For any predictor $A \in \mathcal A$ and environment $\mu \in \mathcal M_T$, the infinite-horizon cumulative error is

```math
\mathcal E_\infty(A, \mu) = \sum_{t=1}^\infty \mathbb E_{x_{\lt t}\sim\mu}\left[\Big(A(x_t=1\mid x_{\lt t}) - \mu(x_t=1\mid x_{\lt t})\Big)^2\right].
```

An algorithm $A^* \in \mathcal A$ is viable if for every $\mu_p \in \mathcal M_T$, $\mathcal E_\infty(A^*, \mu_p) \le C(p) < \infty$, where $C(p)$ depends on $|p|$ but not on the sequence length.

### Divergence of the trivial predictor

Let $A_{\text{triv}} \in \mathcal A$ be the static uniform predictor $A_{\text{triv}}(x_t=1\mid x_{\lt t}) = 1/2$ for all $t$.

**Theorem** The trivial predictor accumulates infinite cumulative error on simple deterministic environments in $\mathcal M_T$.

Proof:

Let $\mu_0 \in \mathcal M_T$ be the deterministic environment outputting $0^\infty$, so $\mu_0(x_t=1\mid x_{\lt t}) = 0$ for all $t$. The program generating $\mu_0$ has finite length $|p_0| = O(1)$ and runs in $O(1) \le T(t)$ time per step.

At every step $t$, the instantaneous error is

```math
\mathbb E_{\mu_0}\left[\Big(A_{\text{triv}}(x_t=1\mid x_{\lt t}) - \mu_0(x_t=1\mid x_{\lt t})\Big)^2\right] = \left(\frac{1}{2} - 0\right)^2 = \frac{1}{4}.
```

Summing over all $t \ge 1$:

$$\mathcal E_\infty(A_{\text{triv}}, \mu_0) = \sum_{t=1}^\infty \frac{1}{4} = \infty.$$

Thus $A_{\text{triv}}$ fails the finite-error criterion.

QED


### Progressive mixture predictor $A^*$

We construct $A^*$ by progressively activating longer programs from $\mathcal M_T$ as time increases.

1. **Active hypothesis set:** At time step $t \ge 1$, define the active index set

  ```math
  \mathcal M_T(t) = \left\{ q \in \{0,1\}^* : |q| \le \lfloor \log t \rfloor \text{ and } \mu_q \in \mathcal M_T \right\}.
  ```

2. **Predictive distribution:** For $t=1$, set $A^*(x_1=1) = 1/2$. For $t \ge 2$, define, as in Levin - Universal Sequential Search Problems,

   $$A^*(x_t=1\mid x_{\lt t}) = \frac{\sum_{q \in \mathcal M_T(t)} 2^{-|q|} \mu_q(x_{\lt t}1)}{\sum_{q \in \mathcal M_T(t)} 2^{-|q|} \mu_q(x_{\lt t})},$$

   where any program $q$ that fails to halt within $T(t)$ steps or outputs an invalid probability is assigned default output $1/2$.

### Complexity and computability

**Theorem** The predictor $A^*$ belongs to class $\mathcal A$.

<details>
<summary>Proof</summary>
The number of candidate programs of length at most $\lfloor \log t \rfloor$ is

$$|\mathcal M_T(t)| \le \sum_{k=1}^{\lfloor \log t \rfloor} 2^k < 2^{\lfloor \log t \rfloor + 1} \le 2t.$$

Simulating each active candidate for at most $T(t)$ steps gives

$$\text{Time}\big(A^*(x_{\lt t})\big) \le |\mathcal M_T(t)| \cdot T(t) < 2t \cdot T(t) = O\big(t \cdot T(t)\big).$$

If $T(t)$ is polynomial in $t$, $A^*$ runs in uniform polynomial time per step.
</details>

### Finite error bound for $A^*$

**Theorem** For every target environment $\mu_p \in \mathcal M_T$, the cumulative error of $A^*$ is finite and bounded by a function of $|p|$:

$$\mathcal E_\infty(A^*, \mu_p) \le 2^{|p|} + \frac{\ln 2}{2} |p| < \infty.$$

Proof:

Fix an arbitrary $\mu_p \in \mathcal M_T$ with program length $|p|$. Define the activation step $t_p = 2^{|p|}$. Decompose the total cumulative error into pre-activation and post-activation sums:

```math
\mathcal E_\infty(A^*, \mu_p) = \sum_{t=1}^{t_p - 1} \mathbb E_{\mu_p}\left[(A^*_t - \mu_{p,t})^2\right] + \sum_{t=t_p}^\infty \mathbb E_{\mu_p}\left[(A^*_t - \mu_{p,t})^2\right] = \mathcal E_{\text{pre}} + \mathcal E_{\text{post}}.
```

1. **Pre-activation bound ($t < t_p$):**
   Since probabilities lie in $[0,1]$, $(A^*_t - \mu_{p,t})^2 \le 1$. Hence

   $$\mathcal E_{\text{pre}} \le \sum_{t=1}^{t_p - 1} 1 = t_p - 1 = 2^{|p|} - 1.$$

2. **Post-activation dominance ($t \ge t_p$):**
   For all $t \ge t_p$, $|p| \le \lfloor \log t \rfloor$, so program $p$ is permanently included in $\mathcal M_T(t)$.

   For any finite horizon $N \ge t_p$, let $\xi(x_{t_p:N} \mid x_{\lt t_p}) = \prod_{t=t_p}^N A^*(x_t \mid x_{\lt t})$. By non-negativity of mixture terms,

   $$\xi(x_{t_p:N} \mid x_{\lt t_p}) \ge 2^{-|p|} \mu_p(x_{t_p:N} \mid x_{\lt t_p}).$$

   Taking logarithms and expectations under $\mu_p$ yields the conditional relative entropy bound

  ```math
  \sum_{t=t_p}^N \mathbb E_{\mu_p}\left[ D_{KL}\Big(\mu_p(\cdot \mid x_{\lt t}) \,\|\, A^*(\cdot \mid x_{\lt t})\Big) \right] = \mathbb E_{\mu_p}\left[ \ln \frac{\mu_p(x_{t_p:N} \mid x_{\lt t_p})}{\xi(x_{t_p:N} \mid x_{\lt t_p})} \right] \le |p| \ln 2.
  ```

  We follow Solomonoff - Complexity-Based Induction Systems here.
  By Pinsker's inequality, $`(A^*(x_t=1\mid x_{\lt t}) - \mu_p(x_t=1\mid x_{\lt t}))^2 \le \frac{1}{2} D_{KL}(\mu_p(\cdot \mid x_{\lt t}) \,\|\, A^*(\cdot \mid x_{\lt t}))`$. Letting $N \to \infty$:

   $$\mathcal E_{\text{post}} \le \frac{\ln 2}{2} |p|.$$

3. **Total bound:**
   Summing both terms gives

   $$\mathcal E_\infty(A^*, \mu_p) \le 2^{|p|} + \frac{\ln 2}{2} |p| < \infty.$$

Since $|p|$ is finite, $`\mathcal E_\infty(A^*, \mu_p)`$ is finite for every $`\mu_p \in \mathcal M_T`$, which implies $`\lim_{t\to\infty} \mathbb E_{\mu_p}\left[(A^*(x_t=1\mid x_{\lt t}) - \mu_p(x_t=1\mid x_{\lt t}))^2\right] = 0`$.

QED



