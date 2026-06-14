“Generating functions are a wonderfully powerful and versatile tool, and most
asymptotic estimates are derived from them.” -A. Odlyzko


# Coefficient sequence asymptotics

Pringsheim’s theorem: power series with nonnegative coefficients and finite
positive radius of convergence have a dominant singularity at that positive
radius.

GFs from iterative specs always have effectively computable RoC

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p266: Daffodil lemma. For a power series with nonnegative coefficients,
if we get $|f(z)| = f(|z|)$ for some nonzero $z$, then equality in the
triangle inequality implies all nonzero terms in $f(z)$ have the same
argument. So $z$ is a root of unity times $|z|$, and coefficients are
only nonzero at indices in residue classes related to $z$.


## Rational and meromorphic functions

* Susceptible functions: meromorphic in domain around zero
* Singularity type: pole
* Typical example: rational
* How to use: locate poles, compute residues

gcd of set of parts for integer partitions: determines whether there are
roots of unity other than $1$ that are common zeros of the denominator
factors.

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p258: Meromorphic function coefficient asymptotics. Take a circle
around $0$ with radius $R$, with the relevant poles inside and no pole on
the contour. Decompose into sum of
singular parts of expansions around each pole (which are analytic
everywhere else) and remainder term (which is now analytic). The
remainder term is $O(R^{-n})$ by Cauchy’s formula.

EGFs from iterative specs always have effectively computable dominant
directions

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p300, 336, 356: general analysis of regular languages, paths in graphs
and automata, transfer matrix method


## Singularity analysis

* Susceptible functions: finite set of dominant singularities with slow
  growth
* Singularity type: algebraic/logarithmic branch point
* Typical example: implicit function,
  solution to linear ODE with regular singular point
* How to use: find analytic $\Delta$-domain and get expansions at dominant
  singularities
* Shortcuts: closure properties and elementary susceptible functions
  (polylogarithms, radicals), expansions from Taylor series e.g. analytic
  implicit function relations

This generalizes meromorphic extraction although the bounds are slightly
weaker.

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p386 Figure IV.4: Asymptotic coef extraction from alg-log functions.

“$`\Delta`$-domain at $1$”:
```math
\Delta(\phi, R) = \{z | |z| < R, z \neq 1, |\arg(z-1)| > \phi\},
```
where $R>1$ and $0 < \phi < \pi/2$.

Let $A(z) = 1-z, L(z) = \log\frac{1}{1-z}$.

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p390: Alg-log transfer theorem. Let $\alpha, \beta$ be any real
numbers. Let $f$ be a function analytic in some
$\Delta = \Delta(\phi, R)$. If as $z\to 1$ in $\Delta$,
$$f = O(A^{-\alpha}L^{\beta}),$$ then
$$[z^n]f(z) = O(n^{\alpha-1} (\log n)^\beta).$$ If as $z\to 1$ in
$\Delta$, $$f = o(A^{-\alpha}L^{\beta}),$$ then
$$[z^n]f(z) = o(n^{\alpha-1} (\log n)^\beta).$$ Proof: Cauchy’s formula
with particular contour related to $\Delta$.

Note that this is not always tight! E.g. when
$\alpha \in ℤ_{\leq 0}$, the leading Gamma-factor term can
vanish, causing lower logarithmic order or eventual cancellation.

If this gives $O$ results, why is the method usually used to get very
precise results? Generally you will start with an exact specification of
a GF. Then you have to show analyticity in $\Delta$. Then the precision
of the coefficient asymptotics depends on the precision of the expansion
of the GF around $1$ in $\Delta$. If we can generally get a precise
expansion when we can get any expansion at all, the method will be
associated with precise results.

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p398: Multiple dominant singularities: adapt accordingly


### Applying singularity analysis

In order to apply singularity analysis to $f$ we need to show $f$ is
analytic in $\Delta$ and we need to obtain an expansion $f = g + O(h)$
around $1$ in $\Delta$ where $g$ is simple and $h$ is alg-log. Starting
from a closed-form or FDE, how do we do this?

* implicit functions. tricky presumably because of multivariate nature
* inverse functions. use the expansion of the inverse
* operation rules: composition, differentiation, integration, Hadamard
  product

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p408: Reverse singularity analysis. polylog functions have known
singular expansion. Some operations on GFs hold for singular expansions,
so converting from coefficients (even simple ones) allows a subset of GF
tricks.


## Saddle-point method

The saddle-point method is a classical way of bounding a sequence of
integrals, and is the complex version of “Laplace’s method” for real
integrals. We may apply it to Cauchy integrals to obtain coefficient
asymptotics.

* Susceptible functions: fast growth at singularity or $+\infty$
* Singularity type: essential singularity
* Typical example: solution to linear
  ODE with irregular singular point
* How to use: verify conditions on Cauchy integral so the central piece
  (around the saddle point) has a uniform local quadratic approximation, and
  tail pieces are small enough to be negligible when taken out or put back in
  different integrals. This is called H-admissibility.
* Shortcuts: closure properties and elementary susceptible functions, use weaker
  saddle point bound rather than saddle point method


# Convergence in distribution and multivariate series

Typically, bounded or convergent moments suggest a discrete limit, while
growing mean and variance suggest a continuous limit after normalization.

**Discrete to discrete**

- No normalization
- Method 1: Pointwise pmf convergence e.g. <abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr> Prop. VII.1 p451
- Method 2: Universal moment convergence (and uniquely determined limit)
  e.g. <abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr> Sec. VII.10
- Method 3: Pointwise PGF convergence on set with limit point near 0.
  Alternatively, on unit disc boundary via CHF.

<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr>
p624: Continuity: PGFs. Say $X_n$ has PGF $p_n(u)$ and $p_0$ is the
PGF of $X_0$. If $p_n(u) \to p_0(u)$ pointwise for $|u| < 1$, then
$X_n \Rightarrow X_0$.

**Discrete to continuous**

- Mean and variance normalization
- ~~Method 1~~: now requires uniformity
- ~~Method 2~~: Variance normalization is easy, mean normalization
  probably messy
- Method 3: Substitute $e^{it}$ into PGF, normalize, find pointwise
  limit

Basin of attraction theorems. The only nondegenerate [stable
distribution](https://en.wikipedia.org/wiki/Stable_distribution) with
finite variance is the normal distribution. The limit of normalized RVs
must have finite variance, by Fatou’s lemma. Thus we may ask if there’s
an easy condition that implies convergence to $N(0,1)$.
<abbr title="Flajolet and Sedgewick, Analytic Combinatorics (2009)">[AC]</abbr> Theorem IX.8:
If the PGFs look like those of a sum of IID RVs, then the normalized CHF
tends to $\phi_N$. (Need uniformity in that theorem because
normalization hasn’t been done yet, but because of normalization, the
property only needs to hold around a point.) This turns out to be an easy
property to show. In combinatorial families with finite support at each size,
finite-n moments exist, but a normal limit still requires quasi-power/basin
hypotheses.
[Higher dimensional quasi-power theorem.](https://arxiv.org/pdf/1609.09599.pdf)

The schemas of Singularity Analysis generally give limiting normal distributions
based on the basin of attraction theorem, because of uniformity in bounds.

