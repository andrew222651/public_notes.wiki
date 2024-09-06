**Interior point of a set**: there is a neighborhood around the point
that is contained in the set

**Exterior point**: an interior point of the complement

**Boundary point**: neither an interior point nor an exterior point.
**Boundary**: set of all boundary points

[Limit point](http://en.wikipedia.org/wiki/Limit_point): point with
other points in the set in any neighborhood around it

[Open set](http://en.wikipedia.org/wiki/Open_set)**:** contains only
interior points

[Closed set](http://en.wikipedia.org/wiki/Closed_set): the complement is
open

<span id="region" class="anchor"></span>**Region**: open set together
with any subset of boundary

No open rectangle is the union of two nonempty disjoint open subsets.

The limit of a function at a boundary point of its [region](#region) of
definition is defined as the limit as the point is approached from
inside the region.

A [continuous](http://en.wikipedia.org/wiki/Continuous_function)
function on a closed bounded region is bounded and attains its bounds. A
continuous function of continuous functions is continuous.

A [uniformly
continuous](http://en.wikipedia.org/wiki/Uniform_continuity) function on
a region is one s.t. for every $\epsilon > 0$ there is a $\delta > 0$
such that for any point $x_{1}$ in the region,
$0 < \left| x - x_{1} \right| < \delta$ implies
$\left| f\left( x_{1} \right) - f(x) \right| < \epsilon$. A continuous
function on a closed bounded region is uniformly continuous.

[Heine-Borel](http://en.wikipedia.org/wiki/Heine-Borel_theorem) theorem:
For a subset $S$ of $\mathbb{R}^{n}$, the following two statements are
equivalent: a) $S$ is closed and bounded b) every [open
cover](http://en.wikipedia.org/wiki/Open_cover) (cover of open sets) of
$S$ has a finite subcover.

[**Differentiation**](http://en.wikipedia.org/wiki/Derivative)

A [diff’ble](http://en.wikipedia.org/wiki/Differentiability) function of
diff’ble functions is diff’ble.

Notation: If $f = f(x,y)$ then
$f_{1\ 2}(x,y) = \frac{\partial}{\partial y}\left( \frac{\partial f}{\partial x} \right)$

If a function has a [relative
maximum](http://en.wikipedia.org/wiki/Relative_Maxima) at an interior
point $P$, and if all partial derivatives exist at $P$ then they are all
zero.

$$df(x,dx) = f^{'}(x)dx$$

$$df(x,y;dx,dy) = f_{x}(x,y)dx + f_{y}(x,y)dy$$

The function $f(x,y)$ is diff’ble at $(x,y)$ iff

$$\lim_{(h,k) \rightarrow (0,0)}\frac{f(x + h,y + k) - f(x,y) - (Ah + Bk)}{\sqrt{h^{2} + k^{2}}} = 0$$

$A$ will be $f_{x}(x,y)$ and $B$ will be $f_{y}(x,y)$. Another way:
there exists $\epsilon = \epsilon(\mathbf{x},\mathbf{h})$ that goes to
zero as $\mathbf{h \rightarrow 0}$ such that
$f\left( \mathbf{x} + \mathbf{h} \right) - f\left( \mathbf{x} \right) = \left( \nabla f\left( \mathbf{x} \right) \bullet \mathbf{h} \right) + \epsilon \lVert \mathbf{h} \rVert$.

A function of several variables is
[diff’ble](http://en.wikipedia.org/wiki/Differentiable_function) at a
point if the function and all its first partial derivatives are defined
in some
[‘hood](http://en.wikipedia.org/wiki/Neighbourhood_%28mathematics%29) of
the point and if all (or all but one) partials are continuous at the
point.

$$d(u + v) = du + dv$$

$$d(uv) = u\ dv + v\ du$$

$$d\left( \frac{u}{v} \right) = \frac{v\ du - u\ dv}{v^{2}}$$

[Chain rule](http://en.wikipedia.org/wiki/Chain_rule):

If $z = f(u,v)$ and $u = h(x,y)$ and $v = g(x,y)$ then

$$dz = \frac{\partial z}{\partial u}du + \frac{\partial f}{\partial v}dv,$$

$$\frac{\partial z}{\partial x} = \frac{\partial z}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial z}{\partial v}\frac{\partial v}{\partial x},\ \ \frac{\partial z}{\partial y} = \frac{\partial z}{\partial u}\frac{\partial u}{\partial y} + \frac{\partial z}{\partial v}\frac{\partial v}{\partial y},$$

evaluated at $x,y$ or $u = h(x,y),\ v = g(x,y).$

If $z$ is a function of $x$ and $y$ defined by $F(x,y,z) = 0$, and $F$
is a diff’ble func. of three indep. vars then

$$\frac{\partial z}{\partial x} = - \frac{\frac{\partial F}{\partial x}}{\frac{\partial F}{\partial z}},\ \ \frac{\partial z}{\partial y} = - \frac{\frac{\partial F}{\partial y}}{\frac{\partial F}{\partial z}}.$$

[Lagrange
multipliers](http://en.wikipedia.org/wiki/Lagrange_multipliers)
(generalized by [KKT
conditions](http://en.wikipedia.org/wiki/Karush%E2%80%93Kuhn%E2%80%93Tucker_conditions)):
To find extremal values of $F(x,y,z)$ subject to $G(x,y,z) = k$, form
the function $u = F(x,y,z) + \lambda G(x,y,z)$ and solve
$\frac{\partial u}{\partial x} = 0,\ \frac{\partial u}{\partial y} = 0,\ \frac{\partial u}{\partial z} = 0$
along with the constraint. The extremal values will be among the
solutions. For another constraint $H(x,y,z) = 0$, add $\lambda'H(x,y,z)$
to $u$.

Sufficient conditions for [equality of mixed
partials](http://en.wikipedia.org/wiki/Mixed_partial_derivatives): a)
first partials and mixed partials exist in a ‘hood and mixed partials
are continuous at the point b) first partials exist in a ‘hood and first
partials are diff’ble at the point.

[Gradient](http://en.wikipedia.org/wiki/Gradient):
$\nabla f = \left( \frac{\partial f}{\partial x_{1}},\ldots,\frac{\partial f}{\partial x_{n}} \right)$

[Hessian](http://en.wikipedia.org/wiki/Hessian_matrix):
```math
H\left( f(x,y) \right) = \begin{bmatrix}
\frac{\partial^{2}f}{\partial x^{2}} & \frac{\partial^{2}f}{\partial x\partial y} \\
\frac{\partial^{2}f}{\partial y\partial x} & \frac{\partial^{2}f}{\partial y^{2}}
\end{bmatrix}
```

[Laplacian](http://en.wikipedia.org/wiki/Laplacian):
$\mathrm{\Delta}f = \sum_{i = 1}^{n}\frac{\partial^{2}f}{\partial x_{i}^{2}}$

[Mean value theorem](http://en.wikipedia.org/wiki/Mean_value_theorem):
if $f$ is diff’ble on the open line segment $QP$ and continuous at $Q$
and $P$ then
$$f(P) - f(Q) = (P - Q) \bullet \nabla f\left( P + \theta(P - Q) \right),$$
$0 < \theta < 1$.

[Convex set](http://en.wikipedia.org/wiki/Convex_set): the line segment
joining any two elements is in the set

[Taylor Series](http://en.wikipedia.org/wiki/Taylor_series):

$$f\left( x_{1},\ldots,x_{n} \right) = \sum_{j \geq 0}^{}{\frac{1}{j!}\left( \left( x_{1} - a_{1} \right)D_{1} + \ldots + \left( x_{n} - a_{n} \right)D_{n} \right)^{j}f}$$

evaluated at $\left( a_{1},\ldots,a_{n} \right).$ Or

$$f\left( \overrightarrow{x} \right) = \sum_{j \geq 0}^{}{\frac{1}{j!}\left( \left( \overrightarrow{x} - \overrightarrow{a} \right) \bullet \nabla \right)^{r}f}|_{\overrightarrow{a}}\ $$

[Second partial derivative
test](http://en.wikipedia.org/wiki/Second_partial_derivative_test): if
$(x_{0},y_{0})$ is a [critical
point](http://en.wikipedia.org/wiki/Critical_point_%28mathematics%29) of
$f$, let
$A = f_{xx}\left( x_{0},y_{0} \right),\ B = f_{xy}\left( x_{0},y_{0} \right),\ C = f_{yy}(x_{0},y_{0})$.

If $AC - B^{2} > 0$, and $A > 0$ 🡪local minimum

If $AC - B^{2} > 0$, and $A < 0$ 🡪local maximum

If $AC - B^{2} < 0$ 🡪 saddle point

If $AC - B^{2} = 0$ 🡪 test inconclusive

[**Integration**](http://en.wikipedia.org/wiki/Integrable_function)

“[Integrable](http://en.wikipedia.org/wiki/Darboux_integral)”: a) l.u.b.
of upper sums = g.l.b of upper sums b) there is always a partition such
that the lower sum and upper sum are within $\epsilon$ of each other c)
$\lim_{n \rightarrow \infty}{\sum_{i = 1}^{n}{f\left( x_{i} \right)\mathrm{\Delta}x_{i}}}$
exists

**Darboux’s theorem**: suppose $f$ is bounded on $\lbrack a,b\rbrack$,
and let $s$, $S$ be the lower and upper sums corresponding to a
partition $P$. Then $s$ approaches $I$ and $S$ approaches $J$ as
$|P| \rightarrow 0$.

[Integrable on a
rectangle](http://en.wikipedia.org/wiki/Triple_integral): A partition is
a division of the rectangle into a grid of rectangles. The lower and
upper sums are taken over the rectangles.

**Outer content**: Let $T$ be a point set in the rectangle $R$. Consider
any rectangular partition of $R$. Select all those cells of the
partition which contain points of $T$, and let $A$ denote the sum of the
areas of all these cells. The g.l.b. of the values of $A$ is the outer
content of $T$.

Let $f$ be any function which is bounded on a rectangle $R$, and let $T$
be the set of points in $R$ at which $f$ is discontinuous. Then $f$ is
integrable provided the outer content of $T$ is 0.

**Riemann region**: bounded region whose boundary has outer content zero

**Integral of** $\mathbf{f}$ **on a Riemann region**: on a rectangle
that contains the region, define the function to be $f$ at points in the
region and $0$ elsewhere.

**Iterated integrals**: If $f$ is integrable and an iterated integral
exists, then the integral of $f$ is the iterated integral.

**Triple integrals**: work outside in by finding holding one variable
constant and finding what the remaining double integral looks like


# Integration

[Arc](http://en.wikipedia.org/wiki/Arc_(geometry)): invertible curve

*Smooth curve*: $x'(t),\ \ y'(t),\ \ z'(t)$ are continuous and
for no $t \in (a,b)$ we have $x'(t) = y'(t) = z'(t) = 0$.

If $P:\lbrack a,b\rbrack \rightarrow \mathbb{R}^{3}$ parameterizes the
smooth arc $C$,

$$\int_{C}^{}{f(x,y,z)dx = \int_{a}^{b}{f\left( P(t) \right)x'(t)dt}}.$$

Let $ds = \sqrt{dx^{2} + dy^{2} + dz^{2}}$. Then the length of a curve
$C$ is

$${L = \int_{C}^{}{ds} = \int_{C}^{}\sqrt{dx^{2} + dy^{2} + dz^{2}}
}{= \int_{a}^{b}{\sqrt{\left( \frac{dx}{dt} \right)^{2} + \left( \frac{dy}{dt} \right)^{2} + \left( \frac{dz}{dt} \right)^{2}}dt\ }.}$$

Let $dP = (dx,dy,dz)$. Then

$${\int_{C}^{}{f\ dx} + \int_{C}^{}{g\ dy} + \int_{C}^{}{h\ dz} = \int_{C}^{}{f\ dx + g\ dy + h\ dz}
}{= \int_{C}^{}{F \bullet dP}
}{= \int_{C}^{}{F\  \bullet T\ ds}
}{= \int_{C}^{}{F \cdot \left( \frac{dx}{ds},\frac{dy}{ds},\frac{dz}{ds} \right)\ ds}
}{= \int_{C}^{}{F \cdot \left( \frac{1}{\frac{ds}{dt}}\left( \frac{dx}{dt},\frac{dy}{dt},\frac{dz}{dt} \right) \right)ds}.}$$

Note that we cannot say $\int_{C}^{}{x\ y\ dx} = y\int_{C}^{}{x\ dx}$.

[Green’s Theorem](http://en.wikipedia.org/wiki/Green%27s_theorem): Let
$C$ be a positively oriented piecewise smooth simple closed curve in
$\mathbb{R}^{2}$ and let $D$ be the region bounded by $C$. If $L$ and
$M$ are functions defined on an open region containing $D$ and have
continuous partial derivatives on $D$, then

$$\oint_{C}^{}\left( L(x,y)\ dx + M(x,y)\ dy \right) = \iint_{D}^{}{\left( \frac{\partial M}{\partial x} - \frac{\partial L}{\partial y} \right)dxdy}.
$$ 

[Jacobian](http://en.wikipedia.org/wiki/Jacobian_matrix_and_determinant):
```math
J\lbrack x,y\rbrack(u,v) = \left| \begin{matrix}
D_{u}\left( f(u,v) \right)\  & D_{u}\left( g(u,v) \right) \\
D_{v}\left( f(u,v) \right) & D_{v}\left( g(u,v) \right)
\end{matrix} \right|
```

*Change of variables*: Let $x = f(u,v)$, $y = g(u,v)$ and
$u = \phi(x,y),\ v = \psi(x,y)$. These functions must be continuous and
have continuous first partials. Then, if $J \neq 0$ on $R^{'}$,
```math
\iint_{R}^{}{F(x,y)dx\ dy} = \iint_{R^{'}}^{}{F\left( f(u,v),g(u,v) \right)|J|du\ dv},
```
where
$`R' = \left\{ (u,v) \middle| \left( f(u,v),g(u,v) \right) \in R \right\}`$.

*Cylindrical Polars*:

$$x = r\cos(\theta)$$

$$y = r\sin(\theta)$$

$$z = z$$

$$|J| = r$$

*Spherical Polars*:

$$x = \rho\cos(\theta)\sin(\phi)$$

$$y = \rho\sin(\theta)\sin(\phi)$$

$$z = \rho\cos(\phi)$$

$$J = - \rho^{2}\sin(\phi)$$

Here $\theta$ is longitude and $\phi$ is angle from positive $z$ axis.

The "*differential form*" $L(x,y)dx + M(x,y)dy$ is
[exact](http://en.wikipedia.org/wiki/Exact_differential) at $(x,y)$ iff
there exists a function $u(x,y)$ s.t. $u_{x} = L(x,y)$ and
$u_{y}(x,y) = M$.

 

Let $R$ be a simply connected and open region. If $L(x,y)$ and $M(x,y)$
have continuous first partials on $R$ such that
$L_{y}(x,y) = M_{x}(x,y)$, then $L(x,y)dx + M(x,y)dy$ is an exact
differential.

 

If $L(x,y)dx + M(x,y)dy$ is exact in a region, its line integral is
independent of path and is equal to $u(x,y)$ evaluated at the final
point minus $u(x,y)$ evaluated at the initial point.

# Sequences and series

[Cauchy criterion](http://en.wikipedia.org/wiki/Cauchy_criterion): A
*sequence* $`\left\{ a_{n} \right\}`$ is convergent iff for all
$\epsilon > 0$, there exists $N$ such that
$m,n > N \Rightarrow \left| a_{n} - a_{m} \right| < \epsilon$. A
*series* $\sum_{}^{}a_{n}$ is convergent iff for all $\epsilon > 0$,
there exists $N$ such that

$$n > m > N \Rightarrow \left| \sum_{k = m + 1}^{n}a_{k} \right| < \epsilon.$$

[Absolute
convergence](http://en.wikipedia.org/wiki/Absolute_convergence)
$\Longrightarrow$ convergence

Rearrangements of an *absolutely convergent* series converge to the same
value. Rearrangements of a *conditionally convergent* series may
converge or diverge.

If $\sum_{}^{}a_{n}$ is [conditionally
convergent](http://en.wikipedia.org/wiki/Conditional_convergence),
$\sum_{}^{}{\left\lbrack a_{n} > 0 \right\rbrack a_{n}}$ and
$\sum_{}^{}{\left\lbrack a_{n} < 0 \right\rbrack a_{n}}$ diverge.

If $\sum_{}^{}a_{n}$ and $\sum_{}^{}b_{n}$ are absolutely convergent
then $\sum_{}^{}c_{n}$ is absolutely convergent and
$\sum_{}^{}c_{n} = \left( \sum_{}^{}a_{n} \right)\left( \sum_{}^{}b_{n} \right)$,
where $c_{n} = \sum_{k = 0}^{n}{a_{k}b_{n - k}}$.

$$\sum_{k = 0}^{n}c_{k} \leq \left( \sum_{k = 0}^{n}a_{k} \right)\left( \sum_{k = 0}^{n}b_{k} \right) \leq \sum_{k = 0}^{2n}c_{k}$$

[Some](http://planetmath.org/encyclopedia/ListOfCommonLimits.html)
[important limits](http://en.wikipedia.org/wiki/List_of_limits)

$$x^{\frac{1}{n}} \rightarrow 1,\ \ x > 0$$

$$n^{\alpha} \rightarrow 0,\ \ \alpha < 0$$

$$\frac{\ln(n)}{n} \rightarrow 0$$

$$n^{\frac{1}{n}} \rightarrow 1$$

$$\left( 1 + \frac{x}{n} \right)^{n} \rightarrow e^{x},\ \ x\mathbb{\in R}$$

[Convergence tests](http://en.wikipedia.org/wiki/Convergence_tests)

[Cauchy condensation
test](http://en.wikipedia.org/wiki/Cauchy_condensation_test): If $a_{n}$
is nonincreasing, then $\sum a_{n}$ converges iff
$\sum_{}^{}{2^{n}a_{\left( 2^{n} \right)}}$ converges.

*Limit form of comparison test*: If

$$\lim_{n \rightarrow \infty}\frac{a_{n}}{b_{n}} = L > 0,$$

then $\sum_{}^{}a_{n}$ converges iff $\sum_{}^{}b_{n}$ converges. In
particular, if $a_{n}\sim b_{n}$, this is true. If $\sum_{}^{}a_{n}$
converges then $\sum O\left( a_{n} \right)$ converges.

 

[Root test](http://en.wikipedia.org/wiki/Root_test): If
$\lim_{n \rightarrow \infty}{\sqrt[n]{a_{n}}\ }=L$,

- if $L > 1$, $\sum_{}^{}a_{n}$ diverges,

- if $L < 1$, $\sum_{}^{}a_{n}$ converges.

[Integral
test](http://en.wikipedia.org/wiki/Integral_test_for_convergence): If
$f\mathbb{:R \rightarrow R}$ is continuous and nonincreasing on
$\lbrack 1,\infty)$, then
$\sum_{}^{}{f(n)}$ converges iff $\int_{1}^{\infty}{f(x)dx}$ converges.

[Ratio test](http://en.wikipedia.org/wiki/Ratio_test): If $a_{n} > 0$
for all $n$ and
$L = \lim_{n \rightarrow \infty}\frac{a_{n + 1}}{a_{n}}$, then

- if $L > 1$, $\sum_{}^{}a_{n}$ diverges

- if $L < 1$, $\sum_{}^{}a_{n}$ converges.

[Dirichlet's Test](http://en.wikipedia.org/wiki/Dirichlet%27s_test)

Suppose $\sum_{}^{}{a_{n}b_{n}}$ is a series such that

a\) $b_{n} \geq b_{n + 1} \geq 0$ for all $n$ and
$\lim_{n \rightarrow \infty}b_{n} = 0$

b\) there exists $M$ such that
$\left| a_{0} + \ldots + a_{n} \right| < M$ for all $n$,

then $\sum_{}^{}{a_{n}b_{n}}$ converges.

*Ratio Comparison Test:* If $a_{n},b_{n} > 0$ and
$\frac{a_{n + 1}}{a_{n}} \leq \frac{b_{n + 1}}{b_{n}}$ for all $n$ then

$\sum_{}^{}a_{n}$ diverges implies $\sum_{}^{}b_{n}$ diverges,

$\sum_{}^{}b_{n}$ converges implies $\sum_{}^{}a_{n}$ converges.

 

[Raabe's
Test](http://en.wikipedia.org/wiki/Raabe%27s_test#Raabe.27s_test):
Suppose that  
$$\lim_{n \rightarrow \infty}{n\left( 1 - \frac{a_{n + 1}}{a_{n}} \right)} = \lambda.$$

Then if $\lambda > 1$, then $\sum_{}^{}a_{n}$ converges,

and if $\lambda < 1$, then $\sum_{}^{}a_{n}$ diverges.

[Gauss's
Test](http://en.wikipedia.org/wiki/Raabe%27s_test#Higher_order_tests):
If $\sum_{}^{}a_{n}$ is a series of positive terms such that there
exists a bounded sequence $`\left\{ A_{n} \right\}`$ , a $q > 1$ and a $p$
such that

$$\frac{a_{n + 1}}{a_{n}} = 1 - \frac{p}{n} + \frac{A_{n}}{n^{q}},$$

then if $p > 1$ then $\sum_{}^{}a_{n}$ converges,

and if $p \leq 1$ then $\sum_{}^{}a_{n}$ diverges.

[Uniform
Convergence](http://en.wikipedia.org/wiki/Uniform_convergence)  
A sequence of functions $`\left\{ S_{n}(x) \right\}`$ converges uniformly
on an interval $I$ iff

$$\forall_{\epsilon > 0},\ \exists_{N}\ s.t.\forall_{x \in I},\ (n > N) \Longrightarrow \left| S_{n}(x) - S(x) \right| < \epsilon,$$

where $S(x) = \lim_{n \rightarrow \infty}{S_{n}(x)}.$ Alternatively, the
sequence of functions $`\left\{ S_{n}(x) \right\}`$ converges uniformly on
an interval $I$ iff

$${\forall_{\epsilon > 0},\ \exists_{N}\ s.t.\forall_{x \in I},\ 
}{(n,m > N) \Longrightarrow \left| S_{n}(x) - S_{m}(x) \right| < \epsilon.}$$

[Weierstrass M-test](http://en.wikipedia.org/wiki/Weierstrass_M-test):
Let $\sum_{}^{}{u_{n}(x)}$ be a series defined on an interval $I$. If
there exists $M_{n}$ such that for all $x \in I$,
$\left| u_{n}(x) \right| \leq M_{n}$ and $\sum_{}^{}M_{n}$ converges
then $\sum_{}^{}{u_{n}(x)}$ converges uniformly on $I$.

Let $`\left\{ f_{n} \right\}_{n}`$ be a sequence of functions on an
interval $S$ which converges uniformly to $f$.

- If $`\left\{ f_{n} \right\}_{n}`$ are continuous functions, then $f$ is
  [continuous](http://en.wikipedia.org/wiki/Uniform_convergence#To_continuity)
  on $S$ as well.

<!-- -->

- If $`\left\{ f_{n} \right\}_{n}`$ are integrable functions, then $f$ is
  [integrable](http://en.wikipedia.org/wiki/Uniform_convergence#To_integrability)
  on $S$ and the integral is equal to the limit of the integrals.

- If $`\left\{ f_{n} \right\}_{n}`$ are
  [diff’ble](http://en.wikipedia.org/wiki/Uniform_convergence#To_differentiability)
  functions and $`\left\{ f_{n}^{'} \right\}_{n}`$ converges uniformly to
  $g$, then $f' = g$.

If $\sum_{}^{}{a_{n}x^{n}}$ has [radius of
convergence](http://en.wikipedia.org/wiki/Radius_of_convergence) $R$, it
is *uniformly convergent* on $\lbrack a,b\rbrack \subset ( - R,R)$. If
it converges at $x = R > 0$, then it has uniform convergence on
$\lbrack 0,R\rbrack$. The ratio and root tests fail at $x = R$. If
$\lim_{n \rightarrow \infty}\left| \frac{a_{n + 1}}{a_{n}} \right| = L$,
or $\lim_{n \rightarrow \infty}\left| a_{n} \right|^{\frac{1}{n}} = L$,
then $R = 1/L$. ([extended real
line](http://en.wikipedia.org/wiki/Extended_real_number_line)
operations).

Let $`\left\{ a_{n} \right\} \in \mathbb{R}^{\infty}`$. Then $b$ is a
[cluster
point](http://en.wikipedia.org/wiki/Cluster_point#Cluster_point) a.k.a.
an accumulation point of $`\left\{ a_{n} \right\}`$ iff every interval
$(b - \epsilon,b + \epsilon)$ contains points $a_{n}$ for an infinite
set of $n$'s.
* If $\lim_{n \rightarrow \infty}a_{n} = l$, then $l$ is the only cluster
point.
* If $`\left\{ a_{n} \right\}`$ is bounded and $l$ is its only cluster
point, then $\lim_{n \rightarrow \infty}a_{n} = l$.

If $`\left\{ a_{n} \right\}`$ is a bounded sequence, the [limit
superior](http://en.wikipedia.org/wiki/Limit_superior_and_limit_inferior)
($\underset{n \rightarrow \infty}{lim\ sup}\ a_{n}$) is the lub of cluster
points; similarly the limit inferior
($\underset{n \rightarrow \infty}{lim\ inf}\ a_{n}$) is the glb.

If $\lim_{n \rightarrow \infty}a_{n} = L$,
$\underset{n \rightarrow \infty}{lim\ sup}\ a_{n} = L = \underset{n \rightarrow \infty}{lim\ inf}\ a_{n}$
(extended real line).

If $`\left\{ a_{n} \right\}`$ is unbounded above,
$\underset{n \rightarrow \infty}{lim\ sup}\ a_{n} = \infty.$

If $`\left\{ a_{n} \right\}`$ is unbounded below,
$\underset{n \rightarrow \infty}{lim\ inf}\ a_{n} = - \infty.$

The radius of convergence of $\sum_{}^{}{a_{n}x^{n}}$ is

$$R = \frac{1}{\underset{n \rightarrow \infty}{lim\ sup}\sqrt[n]{\left| a_{n} \right|}}.$$

 

If the limit superior or inferior are finite, they're cluster points.

$$\underset{n \rightarrow \infty}{lim\ inf}\ x_{n} = \lim_{n \rightarrow \infty}\left( \inf_{m \geq n}x_{m} \right)$$
$$\underset{n \rightarrow \infty}{lim\ sup}\ x_{n} = \lim_{n \rightarrow \infty}\left( \sup_{m \geq n}x_{m} \right)$$

