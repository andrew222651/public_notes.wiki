In Bayesian inference, we can factor approximate computation (e.g.
[linearization](https://press.princeton.edu/books/hardcover/9780691161082/bayesian-estimation-of-dsge-models)) into the actual
posterior probabilities.

Suppose we have a [pmf](https://en.wikipedia.org/wiki/Probability_mass_function)
$f(x) = P(X=x)$ which is hard to compute.
If we approximate $f$ by $\tilde{f}$ then

```math
\begin{align*}
P\left(X = a \,|\, \text{we only compute } \tilde{f}\right)
&= \sum_x x P \left(f(a)=x \,|\, a, \tilde{f}(a) \right)\\
&= E\left(f(a) \,|\, a, \tilde{f}(a) \right)
\end{align*}
```

What is $P\left(f(a)=x \,|\, a, \tilde{f}(a)\right)$?
Well, if $f$ is hard to compute then we probably can't gather much data, so
there are various options to produce a subjective belief:
* average-case analysis of $\tilde{f}$ with an uninformed prior
* in probabilistic numerics for example we may estimate a definite integral by taking a prior on integrands, sampling the integrand, then forming a posterior on integrands and hence on the integral
* we can have an estimate of the probability of a Turing machine halting by forming a prior on how many steps it takes before halting, running it for $n$ steps, then using the posterior. this can be extended to other problems via [reductions](https://en.wikipedia.org/w/index.php?title=RE_(complexity)&oldid=1171980812#RE-complete)
* the linearization in macroeconomic models is a single-iteration Newton method; error bounds are related to Taylor's theorem, see also
  [Propagation of uncertainty through a linear system of equations](https://stats.stackexchange.com/questions/57532/propagation-of-uncertainty-through-a-linear-system-of-equations)
* reference classes of "similar" cases
* uniform distribution across worst-case bounds; interval arithmetic may be useful
* past empirical experience
* etc.

Note that if the mean of the pmf $P(f(a)=\cdot \,|\, a, \tilde{f}(a))$
is $f(a)$ then $P(X = a \,|\, \text{we only compute } \tilde{f}) =  P(X=a)$.
So accounting for uncertainty due to approximation is equivalent to
"de-biasing" it.

_Example:_
Suppose $f$ has a single atom and our approximation $\tilde{f}$ is
modeled as $f$ shifted by some unknown amount:
$\tilde{f}(x) = f(x + Y - 5)$, where
$Y \sim {\rm B{\small IN}}(10, 1/2)$.
If $\tilde{f}(0) = 1$, then

```math
\begin{align*}
P(X=0 \,|\, \text{we only compute } \tilde{f})
&= P(f(0) = 1 \,|\, \tilde{f}(0) = 1) \\
&\approxeq P(\tilde{f}(0) = 1 \,|\, f(0) = 1) \\
&=\binom{10}{5} 2^{-10} \doteq 0.246.
\end{align*}
```

(The approximate equality holds if, say, we assume the location of the atom is
a priori uniformly distributed on a large integer interval.)

Note that this is not completely new. E.g. when [inferring how likely it is
that software is bug-free based on a finite set of
tests](https://www.nist.gov/publications/software-testing-statistical-methods-preliminary-success-estimates-approaches-based-0),
we are putting probability distributions on mathematically determined
statements, assuming the software is deterministic.

Inference is approximated for computational reasons in many places such as
linearization as mentioned already, clustering by compression using a zip
algorithm (instead of computing Kolmogorov complexity), PASS-GLM, MCMC
sampling, numerical methods, approximation algorithms, probabilistic
data structures, et cetera.

Is this ultimately rigorous in a decision theoretic sense? I don't think so, because the optimal computation would require proving something like an average-case hardness of approximation lower bound which is generally
difficult.
[See also this.](http://amacfie.github.io/2017/10/10/probability-riemann-hypothesis/)
So it's a heuristic, no more no less.

