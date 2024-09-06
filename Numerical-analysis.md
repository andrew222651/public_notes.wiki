# Mathematical Background

[Taylor’s
theorem](http://en.wikipedia.org/wiki/Taylor%27s_theorem#Explicit_formulae_for_the_remainder):
Let $f\mathbb{:R \rightarrow R}$ be $k + 1$ times differentiable on the
open interval and continuous on the closed interval between $x$ and $a$.
Then there exists $\xi$ in between $a$ and $x$ such that

$$f(x) = \sum_{j = 0}^{k}{\frac{f^{(k)}(a)}{k!}(x - a)^{k}} + \frac{f^{(k + 1)}(\xi)}{(k + 1)!}(x - a)^{k + 1}.$$

The remainder term is $o\left( |x - a|^{k} \right)$ as
$x \rightarrow a$.

[Cesaro’s
lemma](http://planetmath.org/?op=getobj&from=objects&name=CesaroMean):
if a sequence converges to a limit, its sequence of partial means
converges to the same limit.

## [Order of Convergence](http://en.wikipedia.org/wiki/Rate_of_convergence)

Say $u_{n} \rightarrow l$. If
$\lim_{n \rightarrow \infty}{\left| u_{n + 1} - l \right|/\left| u_{n} - l \right|} \in (0,1)$,
the *order of convergence* is 1, and the limit is the *rate of
convergence*. If $p > 1$ and
$\lim_{n \rightarrow \infty}{\left| u_{n + 1} - l \right|/\left| u_{n} - l \right|^{p}} > 0$
then the order of convergence is $p$.

The order of convergence is at least $p \neq 1$ if there exists $N$ and
$c > 0$ such that for all $n > N$,
```math
\left| u_{n + 1} - l \right| \leq c\left| u_{n} - l \right|^{p}.
```
If $p = 1$, this is true if $0 < c < 1$.

Order of convergence 1: linear convergence,  
Order of convergence 2: quadratic convergence, etc.

If there exists a positive sequence $\epsilon_{n} \rightarrow 0$ and
$\left| u_{n + 1} - l \right| \leq \epsilon_{n}\left| u_{n} - l \right|$
then the convergence is *superlinear*.

# Computer Arithmetic

The (normalized) [floating
point](http://en.wikipedia.org/wiki/Floating_point) representation of a
number is

$$( - 1)^{s}\left( 0.a_{1}\ldots a_{t} \right)_{b}b^{e},$$

where the *principal significant digit* $a_{1} \geq 1$. (The number $0$
is not representable.) The *mantissa* is
$\left( 0.a_{1}\ldots a_{t} \right)_{b}$. A certain set of numbers can
be represented in this form if $b$ and $t$ are fixed and (integer)
bounds for $e$ are fixed. Let
$`\mathbb{F}(b,t,L,U) = \left\{ 0 \right\} \cup \left\{ \pm \xi b^{e - t} \middle| L \leq e \leq U,b^{t - 1} \leq \xi \leq b^{t} - 1 \right\}`$.
Looking at positive elements,

$${\min{\mathbb{F}(b,t,L,U) = b^{l - 1}},
}{\max{\mathbb{F}(b,t,L,U)} = \left( 1 - b^{- t} \right)b^{U}.}$$

Define $fl:\mathbb{R}_{+}\mathbb{\rightarrow F}(b,t,L,U)$
```math
fl\left( b^{e}\left( 0.a_{1}a_{2}\ldots \right)_{b} \right) = \left\{ \begin{array}{r}
b^{e}\left( 0.a_{1}\ldots a_{t} \right)_{b},\ \ if\ 0 \leq a_{t + 1} < b/2 \\
b^{e}\left( 0.a_{1}\ldots a_{t} \right)_{b} + b^{e}(0.0\ldots 01)_{b},\ \ if\frac{b}{2} \leq a_{t + 1} \leq b - 1
\end{array} \right.
```

If $`b^{l - 1} \leq b^{e}\left( 0.a_{1}a_{2}\ldots \right)_{b} \leq \left( 1 - b^{- t} \right)b^{U}`$
and infinitely many $a_{n}$ are not $b - 1$. Thus $fl$ maps numbers to
their closest approximation in $\mathbb{F}$, rounding up. Note that $fl$
preserves nonstrict order. We have

$$fl(x) = x(1 + \delta),\ \ with\ |\delta| \leq u = \frac{1}{2}b^{1 - t}.$$

Here $u$ is called the machine precision or rounding error. We also have

$$\frac{\left| x - fl(x) \right|}{|x|} \leq |u|,\ \ \left| x - fl(x) \right| \leq \frac{1}{2}b^{e - t},$$

where $e$, the *exponent* of the representation, comes from the
representation of $x$ as in the definition of $fl$, above.

Let
$\mathbb{\odot :R \times R \rightarrow F,\ }(x,y) \mapsto fl\left( fl(x) \cdot fl(y) \right)$
where $`\cdot \in \left\{ + , - ,*, \div \right\}`$. Then for
$x,y\mathbb{\in R,}$

$$x \odot y = (x \cdot y)(1 + \delta),\ |\delta| \leq u,$$

$$\frac{\left| x \oplus y - (x + y) \right|}{|x + y|} \leq \frac{u(1 + u)\left( |x| + |y| \right)}{|x + y|} + u.$$

# [Root Finding](http://en.wikipedia.org/wiki/Root-finding_algorithm)

## [Fixed Point Method](http://en.wikipedia.org/wiki/Fixed_point_iteration)

If $f \in C^{0}(I)$ and $f(I) \subseteq I$ and
$u_{0} \in I,\ u_{n + 1} = f\left( u_{n} \right)$ then
$u_{n} \rightarrow l = f(l)$.

The function $g$ is
[k-Lipshitz](http://en.wikipedia.org/wiki/Lipschitz_continuity) on the
interval $I$ iff for all $x_{1},x_{2} \in I$,

$$\left| g\left( x_{1} \right) - g\left( x_{2} \right) \right| \leq k\left| x_{1} - x_{2} \right|.$$

A $k$-Lipshitz function with $k \in \lbrack 0,1)$ is called a
[contraction](http://en.wikipedia.org/wiki/Contraction_mapping). Being
$k$-Lipshitz implies being uniform continuous.

Let $I$ be a closed interval in $\mathbb{R}$, $g:I \rightarrow I$ be a
contraction, $x_{0} \in I$, and $x_{n + 1} = g\left( x_{n} \right).$
Then $g$ has a unique fixed point $l$ in $I$ and $x_{n} \rightarrow l$.

Let $g \in C^{2}(I)$ be such that $g(I) \subseteq I$. Let
$x_{0} \in I,\ x_{n + 1} = g\left( x_{n} \right)$ and
$x_{n} \rightarrow l = g(l)$. Then if
$0 \leq \left| g'(l) \right| < 1$ the order of convergence is at
least 1, and at least 2 if $g'(l) = 0$. Key step in proof of second
part: $e_{n + 1} = g\left( x_{n} \right) - g(l)$ and
$g\left( x_{n} \right) = \sum_{i = 0}^{1}{\frac{g^{i}(l)}{i!}\left( x_{n} - l \right)^{i}} + \frac{\left( x_{n} - l \right)^{2}}{2}g''\left( \xi_{n} \right)$,
$\xi_{n}$ between $l$ and $x_{n}$.

## [Newton Method](http://en.wikipedia.org/wiki/Newton_method#Analysis)

Let $f \in C^{1}\left( \lbrack a,b\rbrack \right)$ and
$\exists l \in (a,b)$ where $f(l) = 0,\ f'(l) \neq 0$. Then if $x_{0}$
is "close enough" to $l$ and

$$x_{n + 1} = x_{n} - \frac{f\left( x_{n} \right)}{f'\left( x_{n} \right)},$$

Then $x_{n} \rightarrow l$. And if $f$ is $C^{2}$, the rate of
convergence is at least $2$ (and exactly $2$ if $f''(l) \neq 0.$ Key
step in proof: Note

$$e_{n + 1} = \frac{e_{n}f'\left( x_{n} \right) - f\left( x_{n} \right)}{f'\left( x_{n} \right)},$$

and substitute into Taylor-Lagrange expansion around $x_{n}$ at $l$ to
get
$e_{n + 1} = \frac{f''\left( \xi_{n} \right)}{2f'\left( x_{n} \right)}e_{n}^{2}$.

If $f \in C^{2}\left( \mathbb{R} \right)$ is strictly increasing, convex
and has a zero $l$, then the zero is unique and the Newton method will
converge to it from any starting point.
Proof idea: The sequence $`(x_n)_n`$ is decreasing and bounded by $l$.
Say $`e_{n} \rightarrow e^{*},\ x_{n} \rightarrow x^{*}`$ then

$$e_{n + 1} = e_{n} - \frac{f\left( x_{n} \right)}{f'\left( x_{n} \right)}$$

implies $f\left( x^{*} \right) = 0$.

# [Polynomial Interpolation](http://en.wikipedia.org/wiki/Polynomial_interpolation)

The Lagrange polynomial at
$\left( x_{i},y_{i} \right),\ \ i = 1,\ldots,n$ is the unique polynomial
$`P \in \mathbb{R}_{n - 1}\lbrack x\rbrack`$ such that
$P\left( x_{i} \right) = y_{i}$, $i = 1,\ldots,n$. Uniqueness follows
from the identity principle (if
$\mathfrak{p,q \in}\mathbb{R}_{n - 1}\lbrack x\rbrack$ are equal at $n$
points, then $\mathfrak{p - q} = 0$).

Let $f:\lbrack a,b\rbrack\mathbb{\rightarrow R}$ be a continuous
function and $x_{1} < x_{2} < \ldots < x_{n} \in \lbrack a,b\rbrack$.
Let $w_{n}(x) = \left( x - x_{1} \right)\ldots\left( x - x_{n} \right)$
and let $P$ be the Lagrange polynomial (aka interpolation polynomial) of
$f$ at $x_{1},\ldots,x_{n}$. Say $f$ is $n$ times differentiable on
$(a,b)$, and let
$`\left\| f^{(n)} \right\|_{\infty} = \sup_{t \in (a,b)}\left| f^{(n)}(t) \right|`$.
Then for all $x \in \lbrack a,b\rbrack$,

```math
\left| f(x) - P(x) \right| \leq \left| w_{n}(x) \right|\frac{\left\| f^{(n)} \right\|_{\infty}}{n!}.
```

And, if $`M \geq \left\| f^{(n)} \right\|_{\infty}`$ then
```math
\left\| f - P \right\|_{\infty} \leq \frac{M}{n!}(b - a)^{n}.
```

To find the Lagrange polynomial
$P(x) = a_{n}x^{n} + a_{(n - 1)}x^{n - 1} + \ldots + a_{2}x^{2} + a_{1}x + a_{0}$
for $\left( x_{i},y_{i} \right),\ i = 1,\ldots,n$, we have this equation
to solve:

$$\begin{bmatrix}
x_{0}^{n} & x_{0}^{n - 1} & x_{0}^{n - 2} & \cdots & x_{0} & 1 \\
x_{1}^{n} & x_{1}^{n - 1} & x_{1}^{n - 2} & \cdots & x_{1} & 1 \\
 \vdots & \vdots & \vdots & & \vdots & \vdots \\
x_{n}^{n} & x_{n}^{n - 1} & x_{n}^{n - 2} & \cdots & x_{n} & 1
\end{bmatrix}\begin{bmatrix}
a_{n} \\
a_{n - 1} \\
 \vdots \\
a_{0}
\end{bmatrix} = \begin{bmatrix}
y_{0} \\
y_{1} \\
 \vdots \\
y_{n}
\end{bmatrix}.$$

The matrix on the left is
[Vandermonde](http://en.wikipedia.org/wiki/Vandermonde_matrix) with
determinant $\ \prod_{i,j = 0,i < j}^{n}{(x_{i} - x_{j}})$. Solving
system using [Guassian
elimination](http://en.wikipedia.org/wiki/Gaussian_elimination) takes
$O\left( n^{3} \right)$ time. One can show

$$P(x) = \sum_{i = 1}^{n}{y_{i}\prod_{\begin{array}{r}
1 \leq j \leq n \\
j \neq i
\end{array}}^{}\left( \frac{x - x_{j}}{x_{i} - x_{j}} \right)},$$

since
```math
\prod_{\begin{array}{r}
1 \leq j \leq n \\
j \neq i
\end{array}}^{}\left( \frac{x - x_{j}}{x_{i} - x_{j}} \right) = 1
```
if
$x = x_{i}$ and $0$ if $x = x_{j},j \neq i$ (these form a basis of
$\mathbb{R}_{n - 1}\lbrack x\rbrack$).

Here’s another method to find $P$: A basis for
$`\mathbb{R}_{n - 1}\lbrack x\rbrack`$ is
$`w_{i}(x) = \prod_{j = 1}^{i}\left( x - x_{j} \right),\ 0 \leq i \leq n - 1`$.
We have $P(x) = \sum_{j = 0}^{n - 1}{\alpha_{j}w_{j}(x)}$, where

$$A\begin{bmatrix}
\alpha_{0} \\
 \vdots \\
\alpha_{n - 1}
\end{bmatrix} = \begin{bmatrix}
y_{1} \\
 \vdots \\
y_{n}
\end{bmatrix},$$

Where
$\lbrack A\rbrack_{i,j} = \lbrack i \geq j\rbrack\prod_{k = 1}^{j - 1}\left( x_{i} - x_{k} \right).$
Solving time: $O\left( n^{2} \right)$.

Yet another method ([Neville’s
Algorithm](http://en.wikipedia.org/wiki/Neville%27s_algorithm)): Let
$P_{\lbrack i,j\rbrack}(x)$ be the Lagrange polynomial for
$\left( x_{i},y_{i} \right),\left( x_{i + 1},y_{i + 1} \right),\ldots,\left( x_{j},y_{j} \right)$.
Then

$$P_{\lbrack i,j\rbrack}(x) = \frac{\left( x - x_{j} \right)P_{\lbrack i,j - 1\rbrack}(x) - \left( x - x_{i} \right)P_{\lbrack i + 1,j\rbrack}(x)\ }{x_{i} - x_{j}}.$$

Running time: $O\left( n^{2} \right)$ again.

Yet another method ([divided
differences](http://en.wikipedia.org/wiki/Divided_differences)): Let
$P(x) = \sum_{j = 0}^{n - 1}{\alpha_{j}w_{j}(x)}$.

Lemma: For $1 \leq j \leq n$, the polynomial
$\sum_{k = 0}^{j - 1}{\alpha_{k}w_{k}(x)}$ is the Lagrange polynomial
for $\left( x_{1},y_{1} \right),\ldots,\left( x_{j},y_{j} \right)$.

Theorem: For $1 \leq i \leq j \leq n$, let $d_{i,j}$ be the coefficient
of $x^{i - 1}$ in the Lagrange polynomial for
$(x_{j - i + 1},y_{j - i + 1}),...,\left( x_{j},y_{j} \right)$. We have
$d_{1,j} = y_{j}$ for $1 \leq j \leq n$; and we have
$d_{i,j} = \frac{d_{i - 1,j} - d_{i - 1,j - 1}}{x_{j} - x_{j - i + 1}}$
for $2 \leq i \leq j \leq n$. Proof: Extract leading coefficient from

$$P_{\lbrack j - i + 1,j\rbrack}(x) = \frac{\left( x - x_{j + 1} \right)P_{\lbrack j - i + 1,j - 1\rbrack}(x) - \left( x - x_{j - i - 1} \right)P_{\lbrack j - i + 2,j\rbrack}(x)\ }{x_{j - i + 1} - x_{j}}.$$

Corollary: $P(x) = \sum_{j = 1}^{n}{d_{j,j}w_{j - 1}(x)}$. Running time:
$O\left( n^{2} \right)$ yet again.

# [Numerical Integration](http://en.wikipedia.org/wiki/Numerical_integration)

A
[Newton-Cotes](http://en.wikipedia.org/wiki/Newton%E2%80%93Cotes_formulas)
approximation of degree $n$ is the approximation of $I = \int_{a}^{b}f$
by $I_{n} = \int_{a}^{b}{P_{n}(x)dx}$ where $P_{n}$ is the interpolation
polynomial of $f$ at $x_{1} = a,\ldots,x_{n + 1} = b$. We have
$I_{n} = \sum_{k = 1}^{n + 1}{c_{k}f\left( x_{k} \right)}$, where
$c_{k} = \int_{a}^{b}{L_{k}(x)dx\ }$ where
$L_{k}(x) = \prod_{1 \leq j \neq k \leq n + 1}^{}\frac{x - x_{j}}{x_{k} - x_{j}}$.
If $f$ is $C^{n + 1}$ then
$`R_{n}(f) = \left| I - I_{n} \right| \leq (b - a)^{n + 2}\frac{\left\| f^{(n + 1)} \right\|_{\infty}}{(n + 1)!}`$.

## Special Cases

[Midpoint rule](http://en.wikipedia.org/wiki/Midpoint_rule):
$n = 0,\ x_{1} = \frac{a + b}{2}$,
$`R_{0}(f) \leq (b - a)^{2}\left\| f' \right\|_{\infty}`$. If $f$ is
$C^{2}$,
$`R_{0}(f) \leq \frac{(b - a)^{3}}{24}\left\| f^{(2)} \right\|_{\infty}`$.
Proof: Integrate T-L expansion at $t$ around $(a + b)/2$.

Rectangle rule: $n = 0$, $x_{1} = a$,
$`R_{0}(f) \leq (b - a)^{2}\left\| f' \right\|_{\infty}`$.

[Trapezoidal rule](http://en.wikipedia.org/wiki/Trapezoidal_rule):
$n = 1,\ x_{1} = a,x_{2} = b$,
$`R_{1}(f) \leq \frac{(b - a)^{3}}{12}\left\| f'' \right\|_{\infty}`$.

[Simpson’s rule](http://en.wikipedia.org/wiki/Simpson%27s_rule):
$n = 2,\ x_{1} = a,x_{2} = \frac{b + a}{2},x_{3} = b$,
$`R_{2} \leq \frac{(b - a)^{4}}{6}\left\| f^{(3)} \right\|_{\infty}`$.

## Composite Method

Break the interval of integration up into $m$ segments of length $h$ and
use one of the rules above on each interval. We say the order of
approximation of $I = \int_{a}^{b}f$ by $I_{h}$ is
$p \in \mathbb{R}^{*}$ if there exists $C > 0$ such that
$\left| I - I_{h} \right| \leq Ch^{p}$ <span class="mark">for all</span>
$h$.

Composite midpoint rule: If $f$ is $C^{1}$ then
$`\left| I - I_{h} \right| \leq (b - a)h\left\| f' \right\|_{\infty}`$.
If $f$ is $C^{2}$ then
$`\left| I - I_{h} \right| \leq \frac{b - a}{24}h^{2}\left\| f'' \right\|_{\infty}`$.

We have
$I_{h} = \sum_{j = 0}^{m - 1}{hf\left( x_{j} + \frac{h}{2} \right)}$,
thus
$`\left| I - I_{h} \right| = \left| \sum_{j = 0}^{m - 1}\left( \int_{x_{j}}^{x_{j + 1}}{f(x)dx} - hf\left( x_{j} + \frac{h}{2} \right) \right) \right|`$.
The above bounds come immediately from the bound for the midpoint rule.

Composite trapezoidal rule: If $f$ is $C^{2}$ then
$`\left| I - I_{h} \right| \leq \frac{b - a}{12}h^{2}\left\| f'' \right\|_{\infty}`$.

Composite Simpson’s rule: If $f$ is $C^{3}$,
$`\left| I - I_{h} \right| \leq \frac{b - a}{6}h^{3}\left\| f^{(3)} \right\|_{\infty}`$.
If $f$ is $C^{4}$ then
$`\left| I - I_{h} \right| \leq \frac{b - a}{2880}h^{4}\left\| f^{(4)} \right\|_{\infty}`$.


# [Numerical ODE Solving](http://en.wikipedia.org/wiki/Numerical_ordinary_differential_equations)

Consider the [IVP](http://en.wikipedia.org/wiki/Initial_value_problem)
$x'(t) = f\left( t,x(t) \right),\ x\left( t_{0} \right) = x_{0}$.

[Existence and uniqueness of
solutions](http://en.wikipedia.org/wiki/Initial_value_problem#Existence_and_uniqueness_of_solutions):
If $f$ is continuous on a rectangle
```math
R = \left\{ (t,x):\left| t - t_{0} \right| \leq \alpha,\ \left| x - x_{0} \right| \leq \beta \right\},
```

then there is a solution
$`x:\left\{ t:\left| t - t_{0} \right| \leq \min\left( \alpha,\frac{\beta}{M} \right) \right\}\mathbb{\rightarrow R}`$,
where $M = \max_{R}f$. If $\frac{\partial f}{\partial x}$ exists and is
continuous on $R$ then the solution is unique.

Forward [Euler
method](http://en.wikipedia.org/wiki/Forward_Euler_method): $x$ is
approximated by the polygonal path joining
$\left( t_{0},x_{0} \right),\ldots,\left( t_{N},x_{N} \right)$ where
$t_{n} = t_{0} + hn$ and $x_{0} = x\left( t_{0} \right)$ and
$x_{n + 1} = x_{n} + hf\left( t_{n},x_{n} \right)$.

Backward Euler method: Same as above, except that $x_{n + 1}$ is
obtained by solving
$x_{n + 1} = x_{n} + hf\left( t_{n + 1},x_{n + 1} \right)$.

[Crank-Nicolson method](http://en.wikipedia.org/wiki/Crank-Nicolson):
Same as above, except that $x_{n + 1}$ is obtained by solving
$x_{n + 1} = x_{n} + h\frac{f\left( t_{n + 1},x_{n + 1} \right) + f\left( t_{n},x_{n} \right)}{2}$.

[RK4](http://en.wikipedia.org/wiki/Runge-Kutta_method): Same as above,
except that
$x_{n + 1} = x_{n} + \frac{h}{6}\left( F_{1} + 2F_{2} + 2F_{3} + F_{4} \right)$,
where

$${F_{1} = f\left( t_{n},x_{n} \right)
}{F_{2} = f\left( t_{n} + \frac{h}{2},x_{n} + \frac{hF_{1}}{2} \right)
}{F_{3} = f\left( t_{n} + \frac{h}{2},x_{n} + \frac{hF_{2}}{2} \right)
}{F_{4} = f\left( t_{n + 1},x_{n} + hF_{3} \right).}$$

[Properties of algorithms for numerical ODE
solving](http://en.wikipedia.org/wiki/Numerical_ordinary_differential_equations#Analysis):

- [Stability](http://en.wikipedia.org/wiki/Numerical_stability): small
  perturbations of data don’t imply large changes in the output

- Consistency: the equations for the numerical scheme
  approximate/converge to the ODE itself

- Convergence:
  $\left| x_{n} - x\left( t_{n} \right) \right| \rightarrow 0$ as
  $h \rightarrow 0$, i.e. the numerical method “converges” to the
  solution

[Multistep
methods](http://en.wikipedia.org/wiki/Linear_multistep_method): A
general multistep method uses the equation

$$a_{k}x_{n} + a_{k - 1}x_{n - 1} + ... + a_{0}x_{n - k} = h\left( b_{k}f_{n} + \ldots + b_{0}f_{n - k} \right),$$

which is explicit if $b_{k} = 0$ and implicit if $b_{k} \neq 0$.

Let $`p(z) = a_{k}z^{k} + a_{k - 1}z^{k - 1} + \ldots + a_{0}`$, and
let $q(z) = b_{k}z^{k} + b_{k - 1}z^{k - 1} + \ldots + b_{0}$. Then the
multistep scheme is stable if the roots of $p$ have modulus equal to $1$
and each root of modulus $1$ has multiplicity $1.$ The multistep scheme
is consistent if $p(1) = 0,\ p'(1) = q(1)$. Multistep methods are
convergent iff they are consistent and stable.

Systems of ODEs: Let $X\mathbb{:R \rightarrow}\mathbb{R}^{n}$ be a
vector function satisfying
$X'(t) = F\left( X(t),t \right),\ X(0) = X_{0}$. The methods above
have analogs: Forward Euler is
$X_{n + 1} = X_{n} + hF\left( X_{n},t_{n} \right)$. Backward Euler is
$X_{n + 1} = X_{n} + hF\left( X_{n + 1},t_{n + 1} \right)$, which
requires solving a system of equations (in real numbers).
