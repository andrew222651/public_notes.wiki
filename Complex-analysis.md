## Properties of Complex Numbers

$$
{|a + ib| = \sqrt{a^{2} + b^{2}} = \sqrt{(a + ib)\overline{(a + ib)}} \geq 0,\ \ a,b\in ℝ}$$

$$|z + w| \leq |z| + |w|,\ \ \left| |z| - |w| \right| \leq |z - w|$$

$$|z - p| = \rho|z - q|,\ 0 < \rho < 1\  \Longleftrightarrow \ \left| z - q - \frac{p - q}{1 - \rho^{2}} \right| = \frac{|p - q|\rho}{1 - \rho^{2}}$$

## Elementary Complex Functions

$${e^{a + ib} = e^{a}\left( \cos b + i\sin b \right)
}{= \sum_{j \geq 0}^{}\frac{(a + ib)^{j}}{j!},\ \ a,b\in ℝ}$$

The [exponential
function](http://en.wikipedia.org/wiki/Exponential_function) maps
horizontal lines to rays from the origin, and is periodic in the
imaginary part of its argument with period $2\pi$. It carries each strip
$y_{0} \leq Im\ z < y_{0} + 2\pi$ onto the punctured plane and is
bijective on that strip.

$$\theta \in \arg(z) \Longleftrightarrow z = |z|e^{i\theta}$$

$$\log z = \ln|z| + i\arg(z),\ \ e^{z} = w\  \Longleftrightarrow z \in \log w$$

$$\log z = \ln|z| + i\arg z,\ \ \log\ z^{a} ≢ a\ \log\ z$$

$$u^{w} = e^{w\log u}$$

$$u \in z^{v} \Longleftrightarrow z \in u^{\frac{1}{v}},\ \ 0 \neq u,z,v\in ℂ$$

$$e^{a + b} = e^{a}e^{b}$$

Fixing a branch of $\arg$ can be used to fix a branch of $\log$. For
example, restrict $Arg$ to values in $\lbrack - \pi,\pi)$. The function
$Arg$ is then continuous on the plane slit along $( - \infty,0\rbrack$.

$${sin'}z = \cos z = \frac{1}{2}\left( e^{iz} + e^{- iz} \right) = \sum_{i = 0}^{\infty}{( - 1)^{i}\frac{z^{2i}}{(2i)!}}$$

$$- {cos'}z = \sin z = \frac{1}{2i}\left( e^{iz} - e^{- iz} \right) = \sum_{i = 0}^{\infty}{( - 1)^{i}\frac{z^{2i + 1}}{(2i + 1)!}}$$

$$\tan z = \frac{\sin z}{\cos z},\ \ \cot z = \frac{\cos z}{\sin z},\ \ \sec z = \frac{1}{\cos z},\ \ \csc z = \frac{1}{\sin z}$$

$$\sin(z + 2\pi) = \sin(z),\ \ \cos(z + 2\pi) = \cos(z)$$

$$\cos{(x + iy) = \cos x\cosh y - i\sin x\sinh y},\ \ x,y\in ℝ$$

$$\sin(x + iy) = \sin x\cosh y + i\cos x\sinh y,\ \ x,y\in ℝ$$

$$\cosh u = \frac{1}{2}\left( e^{u} + e^{- u} \right),\ \ \sinh u = \frac{1}{2}\left( e^{u} - e^{- u} \right)$$

The $\sin$ function maps the strip
$0 \leq x \leq \frac{\pi}{2},0 \leq y$ to the whole closed first
quadrant bijectively, and similarly for the other quadrants (the strip
$- \frac{\pi}{2} \leq x \leq 0,\ 0 \leq y$ maps to the second quadrant,
etc.).
We also see that $\sin$ maps
$\left\lbrack - \frac{\pi}{2},\frac{\pi}{2} \right\rbrack \cup i\left\lbrack - \frac{\pi}{2},\frac{\pi}{2} \right\rbrack$
to itself bijectively. Thus we can define the inverse of $\sin$ to have
image $`\left\{ x + iy: - \frac{\pi}{2} < x < \frac{\pi}{2} \right\}`$ on
the domain of the plane slit along $( - \infty, - 1\rbrack$ and
$\lbrack 1,\infty)$. If $\sin z$ lies in one of the slits, then so does
$\sin\overline{z}.$ So for example on $\lbrack 1,\infty)$ we can give
values in $`\left\{ \frac{\pi}{2} + iy:y \leq 0 \right\}`$, and along the
slit $( - \infty, - 1\rbrack$ we can give values in
$`\left\{ - \frac{\pi}{2} + iy:y \geq 0 \right\}`$.

## Analytic Functions

The statement $\lim_{z \rightarrow \infty}{f(z)} = L$ means given
$\epsilon > 0$, there is a real number $M$ such that
$$|z| \geq M \Longrightarrow \left| f(z) - L \right| < \epsilon.$$

[Domain](http://en.wikipedia.org/wiki/Domain_%28mathematical_analysis%29):
open connected set

[Cauchy-Riemann
equations](http://en.wikipedia.org/wiki/Cauchy-Riemann_equations): If
$f = u + iv$ is analytic on a domain $D$ then throughout $D$,

$$\frac{\partial u}{\partial x} = \frac{\partial v}{\partial y},\ \ \frac{\partial u}{\partial y} = - \frac{\partial v}{\partial x}.$$

Conversely, if $f = u + iv$ and $u,v$ and their first partials are
continuous on a disc centered at $z_{0}$, and $u$ and $v$ satisfy the
Cauchy-Riemann equations, then $f$ is analytic at $z_{0}$.

A function $u$ is
[harmonic](http://en.wikipedia.org/wiki/Harmonic_function) on $D$ iff it
is continuous and has continuous first and second partial derivatives on
$D$, and satisfies

$$\frac{\partial^{2}u}{\partial x^{2}} + \frac{\partial^{2}u}{\partial y^{2}} = 0.$$

The real and imaginary parts of an analytic function on a domain are
harmonic on the domain; and if $v$ is a [harmonic
conjugate](http://en.wikipedia.org/wiki/Harmonic_conjugate) of $u$ in a
disc then $f = u + iv$ is analytic on the disc. An analytic function on
a disc is determined by its real (or imaginary) part apart from an
additive constant.

Let $D$ be a domain on which there is a single valued branch of $\log$,
called $Log$, for example, the plane slit along $( - \infty,0\rbrack$ (a
[principal
branch](http://en.wikipedia.org/wiki/Complex_log#Definition_of_principal_value)).
Then $Log$ is
[differentiable](http://en.wikipedia.org/wiki/Complex_log#The_derivative_of_the_complex_logarithm)
and $Log'(z) = \frac{1}{z}$ (implicit function theorem). Then if the
function $z \mapsto z^{a}$ has the same branch and domain, it has
derivative $z \mapsto az^{a - 1}$.

[Liouville’s
Theorem](http://en.wikipedia.org/wiki/Liouville%27s_theorem_%28complex_analysis%29):
If $f$ is an entire function and there exists $M \geq 0$ such that
$|f(z)| \leq M$ for all $z$, then $f$ is constant.

Analytic inversion. Rudin 2 p214-217:
Analytic functions $f$ locally have analytic inverses $f^{-1}$ around points
$z$ where $f'(z) \neq 0$.

Analytic continuation. Rudin 2 p323: Main idea:
An analytic function admits at most one analytic continuation along a path.

Rudin p282 (Montel's theorem):
Suppose $𝓕 \subseteq H(\Omega)$ and $𝓕$ is uniformly
bounded on each compact subset of the region $\Omega$.
Then $𝓕$ is a normal family, that is, each sequence in $𝓕$
has a subsequence which converges uniformly on compact subsets of $\Omega$.
If $𝓕$ is _not_ locally bounded: e.g. take $f_n(z) = z^n$ and take
$\Omega = D(0, 2)$;
then on $\Omega$, $f_n$ does not converge uniformly or to an analytic limit.

Rudin p214:
Let $`\{f_n\}`$ be a sequence of analytic functions that locally uniformly
converges to $f$. Then $f$ is analytic and in fact $`\{f_n'\} \to f'`$.
Proof: Morera's theorem.

<https://math.stackexchange.com/questions/386545/showing-a-sequence-of-analytic-functions-converges-locally-uniformly>

the func $z \mapsto |z|^2$ has a complex derivative at 0 but not in any 'hood

Rudin 2 p212. Flajolet&Sedgewick p275
Maximum modulus theorem. Suppose $f$ is analytic on $D(a, r)$.
Then $|f(a)| \leq \max_\theta |f(a + r e^{i\theta})|$.
In other words, $|f|$ cannot have strict local maxima.
It can obviously have a local minimum where $|f| = 0$.



## [Power Series](http://en.wikipedia.org/wiki/Power_series)

As with real series, $\sum_{}^{}\left| z_{j} \right|$ converging implies
$\sum_{}^{}z_{j}$ converging ($\sum_{}^{}z_{j}$ is absolutely
convergent), and
$\left| \sum_{}^{}z_{j} \right| \leq \sum_{}^{}\left| z_{j} \right|$. A
complex series converges iff the real and the imaginary series converge.

If $\sum_{}^{}{a_{n}z^{n}}$ has radius of convergence
$`r \in ℝ_{+} \cup \left\{ \infty \right\}`$, then
```math
{\frac{1}{r} = {\lim\ \sup}_{n \rightarrow \infty}\sqrt[n]{\left| a_{n} \right|}
}{= \lim_{n \rightarrow \infty}{\left| \frac{a_{n + 1}}{a_{n}} \right|\ } = \lim_{n \rightarrow \infty}\sqrt[n]{\left| a_{n} \right|},}
```

if the limits exist.

Let $f:D\rightarrow ℂ$, $z \mapsto \sum_{}^{}{a_{n}z^{n}}$ be
defined (converge) on an open disc centered at zero. Then $f$ is
differentiable on $D$, with derivative $z \mapsto \sum na_{n}z^{n - 1}$.
If $g:D\rightarrow ℂ$ is differentiable in a neighborhood of a point, then its
Taylor series at the point has nonzero radius of convergence and is
equal to $g$ where it converges. A power series may converge at all,
some, or none of the points on the boundary of the disc of convergence.
Furthermore, even if the series converges on the boundary, it does not
necessarily converge absolutely (convergence is guaranteed to be
absolute on the interior).

If we say $f(0) = \sum_{n \geq 0}^{}{a_{n}0^{n}} = a_{0}$, then we are
saying $0^{0} = 1$.

Function continuous on natural boundary: https://mathoverflow.net/questions/10831/example-of-continuous-function-that-is-analytic-on-the-interior-but-cannot-be-an
This is a requirement for the use case of Darboux's method beyond singularity
analysis (Flajolet&Sedgewick p436). Also see Flajolet&Sedgewick VI.32.

Flajolet&Sedgewick IV.23:
If a series has integer coefficients and converges in the unit disc, either it
defines a rational function or is lacunary

Suppose $f$ is holomorphic around 0 and has no singularities on the disc
$`\{z: |z| \leq 1\}`$. Then for some $\epsilon > 0$, $f$ has no singularities
on the disc $`\{z: |z| < 1 + \epsilon\}`$.
* Proof 1: functions holomorphic at 0 are holomorphic for $|z| < R$ where $R$
  is the minimum absolute value of singularities. $R$ cannot be $1$ because
  $f$ is holomorphic for $|z| = 1$ so $R > 1$.
* Proof 2: Suppose there are singularities of $f$ arbitrarily close to the
  unit circle. let $a_n$ be a point on the circle with a singularity within a
  distance of $2^{-n}$. Since the unit circle is sequentially compact, there is a
  subsequence of $a_n$ that converges to a point $A$ on the circle. but at
  $A$ there is an open disc in which $f$ is holomorphic, contradiction




## [Contour Integration](http://en.wikipedia.org/wiki/Line_integral#Complex_line_integral)

The [Jordan Curve
Theorem](http://en.wikipedia.org/wiki/Jordan_curve_theorem) for
$ℂ$: If $\gamma:\lbrack 0,1\rbrack\rightarrow ℂ$ is a
continuous simple closed curve, then
$ℂ \smallsetminus Im(\gamma)$ consists of two disjoint open
sets, one bounded and the other unbounded.

A curve $\gamma$ is *smooth* iff $\gamma'(t) = x'(t) + iy'(t)$
exists and is $C^{0}$ on $\lbrack 0,1\rbrack$ (with derivatives at
endpoints one-sided). A curve $\gamma$ is piecewise smooth iff it is the
connected concatenation of a finite set of smooth curves.

A closed curve is positively
[oriented](http://en.wikipedia.org/wiki/Curve_orientation) if the inside
is on the left.

If $\gamma$ is a smooth curve and $u:Im\ \gamma\rightarrow ℂ$
is
[continuous](http://en.wikipedia.org/wiki/Continuous_function#Continuous_functions_between_topological_spaces),
then the integral of $u$ along $\gamma$ is

$$\int_{\gamma}^{}u = \int_{\gamma}^{}u(z)dz = \int_{0}^{1}{u\left( \gamma(t) \right)\gamma'(t)dt},$$

and the integral along a piecewise smooth curve is the sum of the
integrals along the smooth sections. The reverse is that

$$\int_{a}^{b}{g(x)dx} = \int_{\gamma}^{}{\frac{g\left( \gamma^{- 1}(z) \right)}{\gamma'\left( \gamma^{- 1}(z) \right)}dz},$$

where $\gamma:\lbrack a,b\rbrack\rightarrow ℂ$ is an invertible
contour.

We have

$$\int_{\gamma_{1} + \gamma_{2}}^{}u = \int_{\gamma_{1}}^{}u + \int_{\gamma_{2}}^{}u,\ \ \int_{\gamma}^{}{au + bv} = a\int_{\gamma}^{}u + b\int_{\gamma}^{}v,\ \ \int_{- \gamma}^{}u = - \int_{\gamma}^{}u,\ \ \left| \int_{\gamma}^{}u \right| \leq \int_{\gamma}^{} |u(z)||dz|.$$

The length of a smooth curve $\gamma$ is
$\int_{0}^{1}{\left| \gamma'(t) \right|dt}$.

We have

$$\left| \int_{\gamma}^{}u \right| \leq \left( \max_{z \in Im(\gamma)}\left| u(z) \right| \right)\int_{0}^{1}{\left| \gamma'(t) \right|dt}.$$

*Green’s Theorem*: Consider a domain $\Omega$, whose positively oriented
boundary $\Gamma$ is a finite set of disjoint piecewise smooth simple
closed curves $\gamma_{1},\ldots,\gamma_{n}$. If
$f:\Gamma\rightarrow ℂ$ is $C^{0}$ then

$$\int_{\Gamma}^{}f = \sum_{j = 1}^{n}{\int_{\gamma_{j}}^{}f}.$$

Say $f$ is defined and continuous on an open set $D$ that contains
$\Omega$ and $\Gamma.$ Let $f(x + iy) = f(x,y) = p(x,y) + iq(x,y),$
where $p$ and $q$ are real, and say
$\frac{\partial p}{\partial x},\frac{\partial p}{\partial y},\frac{\partial q}{\partial x},$
and $\frac{\partial p}{\partial y}$ are continuous on the
$ℝ^{2}$ version of $D$. Let

$$\frac{\partial f}{\partial x} = \frac{\partial p}{\partial x} + i\frac{\partial q}{\partial x},\ \ \frac{\partial f}{\partial y} = \frac{\partial p}{\partial y} + i\frac{\partial q}{\partial y},$$

then

$$\int_{\Gamma}^{}f = i\iint_{\Omega}^{}{\frac{\partial f}{\partial x} + i\frac{\partial f}{\partial y}dxdy}.$$

## Contour Integration Theorems

If $f$ is analytic on a simply connected domain $D$, then there exists
$g:D\rightarrow ℂ$ such that $g' = f$ on $D$, and for any
piecewise smooth curve $\gamma:\lbrack 0,1\rbrack \rightarrow D$,

$$\int_{\gamma}^{}{f(z)dz} = g(1) - g(0).$$

This implies that if $\gamma$ is a piecewise smooth curve with endpoints
$z_{0}$ and $z$, and if

$$F(z) = \int_{\gamma}^{}{f(s)ds},\ \ \forall z \in D,$$

then $F'(z) = f(z),\ \ \forall z \in D$.

[Cauchy’s Integral
Formula](http://en.wikipedia.org/wiki/Cauchy%27s_integral_formula):
Suppose $f$ is analytic in a domain $D$ and $z_{0} \in D$. If the disc
$`\left\{ z:\left| z - z_{0} \right| < R \right\}`$ lies in $D$ then

$$f(z) = \sum_{k \geq 0}^{}{\left( \frac{1}{2\pi i}\int_{\gamma}^{}{\frac{f(s)}{\left( s - z_{0} \right)^{k + 1}}ds} \right)\left( z - z_{0} \right)^{k}\ }$$

for all $z$ in the disc, where $\gamma$ is a positively oriented circle
around $z_{0}$ lying inside the disc. This is another formula for the
Taylor series.

[Morera’s Theorem](http://en.wikipedia.org/wiki/Morera%27s_theorem): If
$f$ is a continuous function on a domain $D$ and
$\int_{\gamma}^{}{f(z)dz} = 0$ for every triangle $\gamma$ that lies,
together with its interior, in $D$, then $f$ is analytic on $D$.

## Zeros and Isolated Singularities

The function $f$ has an isolated singularity at $z_{0}$ if $f$ is
analytic on a punctured disc $0 < \left| z - z_{0} \right| < r$ for some
$r > 0$, but $f$ is not analytic at $z_{0}$. There are three distinct
types of [isolated
singularities](http://en.wikipedia.org/wiki/Isolated_singularity):

- If $\left| f(z) \right|$ remains bounded as $z \rightarrow z_{0}$,
  $z_{0}$ is a [removable
  singularity](http://en.wikipedia.org/wiki/Removable_singularity)

- If $\lim_{z \rightarrow z_{0}}\left| f(z) \right| = \infty$, then
  $z_{0}$ is a
  [pole](http://en.wikipedia.org/wiki/Pole_(complex_analysis))

- Otherwise, $z_{0}$ is an [essential
  singularity](http://en.wikipedia.org/wiki/Essential_singularity)

An analytic function $f$ has a
[zero](http://en.wikipedia.org/wiki/Zero_%28complex_analysis%29) of
order $`m \in \{1, 2, \ldots\}`$ at $z_{0}$ iff, for $z$ in a ‘hood of
$z_{0}$, $f(z) = g(z)\left( z - z_{0} \right)^{m}$ where $g$ is analytic
$g(z_{0}) \neq 0$.

An analytic function $f$ has a pole of order $`m \in \{1, 2, \ldots\}`$ at
$z_{0}$ if $1/f$ has a zero of order $m$ at $z_{0}$.

If $f$ has a pole at $z_{0}$, but is analytic on the punctured disc
$0 < \left| z - z_{0} \right| < r$ and $0 < s < r$ then the
[residue](http://en.wikipedia.org/wiki/Residue_%28complex_analysis%29)
of $f$ at $z_{0}$ is

$$Res\left( f;z_{0} \right) = \frac{1}{2\pi i}\int_{\left| \zeta - z_{0} \right| = s}^{}{f(\zeta)d\zeta}.$$

If $z_{0}$ is a pole of order $n$, then

$$Res\left( f;z_{0} \right) = \frac{1}{(n - 1)!}\lim_{z \rightarrow z_{0}}{\frac{d^{n - 1}}{dz^{n - 1}}\left( \left( z - z_{0} \right)^{n}\ f(z) \right)}.$$

If $f(z) = g(z)/h(z)$, where $g$ and $h$ are holomorphic in a
neighbourhood of $z_{0}$ and
$h\left( z_{0} \right) = 0,h'(z_{0}) \neq 0$, then

$$Res\left( f,z_{0} \right) = \frac{g\left( z_{0} \right)}{h'\left( z_{0} \right)}.$$



Rudin 2 p225. Flajolet&Sedgewick p270.
Locating zeros: Argument principle and Rouché's theorem.
The number of zeros (counting multiplicities) of $f$ in an analytic domain
bounded by $C$ is $\frac{1}{2\pi i} \int_C \frac{f'(z)}{f(z)}dz$, which is the
same as the winding number of $f \circ C$.
Proof: straightforward computation.
For analytic functions $f$ and $g$, if $|f(z) - g(z)| < |f(z)|$ on $C$ then
they have equal numbers of zeros inside $C$.
Cor: Fundamental thm of algebra with $f(z)=p_n z^n$, $g(z) = p(z) - f(z)$.



Rudin 2 p208 (identity theorem):
Analytic functions have isolated zeros, unless they are exactly $0$.
If $0$ was a limit point of zeros of $f \not\equiv 0$, we have $f(0) = 0$ by
continuity.
But around $0$ we have $f(z) = z^k g(z)$ where $g(0) \neq 0$.
By continuity there is a neighborhood of $0$ where $g(z) \neq 0$, so $0$ cannot
be a limit point of zeros.
Cor: meromorphic functions have isolated poles, so the set of poles in a finite
domain is finite.

Rudin p304: If $A \subseteq \mathbb{C}$ has no limit point, there is an entire
function which interpolates any given values on $A$.

Singular inversion: Flajolet&Sedgewick p277.
If $f$ is analytic at $z_0$ but $f'(z_0) = 0$ (and $f''(z_0) \neq 0$),
there are two local inverses of $f$ around $z_0$ and they both have a branch
cut at $f(z_0)$.
Proof: See Flajolet&Sedgewick. number of solutions given by zero counting. Any
solution at a point can be continued in at most one way on the (simply
connected) slit disc.
Imagine there is some boundary point where it cannot be continued, then there
are two inverses around that point, meaning more than two nearby.


## Laurent Series

Let $f$ be analytic on the [annular
region](en.wikipedia.org/wiki/Annulus_(mathematics)#Complex_structure)
$0 \leq r < \left| z - z_{0} \right| < R$. Then on this region, $f$ has
a [Laurent series](http://en.wikipedia.org/wiki/Laurent_series)
expansion
$f(z) = \sum_{k = - \infty}^{\infty}{a_{k}\left( z - z_{0} \right)^{k}}$,
where

$$a_{k} = \frac{1}{2\pi i}\int_{\left| w - z_{0} \right| = s}^{}{\frac{f(w)}{\left( w - z_{0} \right)^{k + 1}}dw},\ \ r < s < R.$$

If $f$ has a pole at $z_{0}$, the (finite) sum of the terms involving
negative powers of $z - z_{0}$ is the [principal
part](http://en.wikipedia.org/wiki/Principal_part).

If $f$ is analytic on a domain $D$ except for poles at the points
$z_{1},\ldots,z_{n}$ of orders $m_{1},\ldots,m_{n}$ then

```math
f(z) = P_{1}\left( \frac{1}{z - z_{1}} \right) + \ldots + P_{n}\left( \frac{1}{z - z_{n}} \right) + g(z),\ \ \ \ \ \ z \in D \smallsetminus \left\{ z_{1},\ldots,z_{n} \right\},
```

where $g$ is analytic on $D$ and $P_{1},\ldots,P_{n}$ are polynomials of
degree $m_{1},\ldots,m_{n}$, each with no constant term.

[Residue Theorem](http://en.wikipedia.org/wiki/Residue_theorem): Suppose
that $f$ is analytic on a simply-connected domain $D$ except for a
finite set of isolated singularities at points $z_{1},\ldots,z_{N}$ of
$D$. Let $\gamma$ be a piecewise smooth positively oriented simple
closed curve in $D$ that doesn’t pass through any of the $z$’s. Then

$$\int_{\gamma}^{}{f(z)dz} = 2\pi i\sum_{z_{k}\ inside\ \gamma}^{}{Res\left( f;z_{k} \right)}.$$

## Real Integrals

If $P$ and $Q$ are polynomials that are real-valued on $ℝ$ and
$\deg(Q) \geq \deg(P) + 2$ and $0 \notin Q\left( ℝ \right)$
then

$$\int_{- \infty}^{\infty}{\frac{P(x)}{Q(x)}dx} = 2\pi i\sum_{z_{j} \in U}^{}{Res\left( \frac{P}{Q};z_{j} \right)},$$

where the sum is over all poles $z_{j}$ of $P/Q$ in
$`U = \left\{ z:Im\ z > 0 \right\}`$. To prove this we look at the
integral of $P/Q$ on the contour $\gamma_{R}$, the concatenation of
$\gamma_{1}:t \mapsto Re^{it},0 \leq t \leq \pi$ and
$\gamma_{2}:t \mapsto t, - R \leq t \leq R$. Then we see that

$$\left| \int_{\gamma_{1}}^{}{\frac{P(z)}{Q(z)}dz} \right| \rightarrow 0\ \ as\ R \rightarrow \infty.$$

If $r(x)$ is a rational function and maps reals to reals, we can use

$$\int_{- \infty}^{\infty}{r(x)\cos(x)dx} = Re\left( \int_{- \infty}^{\infty}{r(x)e^{ix}dx} \right)$$

and apply the previous method. Jordan’s Lemma can be helpful:

$$\left| \int_{\binom{|z| = R}{Im\ z \geq 0}}^{}{e^{iz}dz} \right| < \pi.$$

For integrals of trigonometric functions on $\lbrack 0,2\pi\rbrack$, we
can rewrite the integrand in terms of exponentials and use the reverse
contour integral formula with $\gamma(t) = e^{it}$.

For integrals involving $Log$ on $(0,\infty)$, we can use the contour

![2024-09-06-134500_167x99_scrot](https://github.com/user-attachments/assets/00518625-5f77-44aa-97b8-e2cae061ab79)

and pick a branch for $Log$ with a branch cut down $i( - \infty,0)$ that
agrees with $\ln$ on $(0,\infty)$. The integrals on the semicircles go
to zero, and equating real and imaginary parts of the rest with the
residue theorem gives the real integral.

## Linear Fractional Transformations

A [linear fractional
transformation](http://mathworld.wolfram.com/LinearFractionalTransformation.html)
is a function
$`f:ℂ \smallsetminus\left\{ - \frac{d}{c} \right\}\rightarrow ℂ`$
in the form

$$f(z) = \frac{az + b}{cz + d},$$

where $ad - bc \neq 0,$ so $f'(z) \neq 0$ for all $z$. The function
$f$ is injective and $f^{- 1}\left( f(z) \right) = z$ for all $z$ in the
domain of $f$ where

$$f^{- 1}(z) = \frac{- dz + b}{cz - a}.$$

Three values of a linear fractional transformation fix the
transformation. Linear fractional transformations map circles to circles
or straight lines and map straight lines to straight lines or circles.
See [Moebius
transformation](http://en.wikipedia.org/wiki/M%C3%B6bius_transformation).

## Conformal Mappings

Let $z_{0}$ be a point in a domain $D$. Let
$\gamma_{1}:\lbrack 0,1\rbrack \rightarrow D$ and
$\gamma_{2}:\lbrack 0,1\rbrack \rightarrow D$ be smooth curves such that
$\gamma_{1}\left( t_{0} \right) = \gamma_{2}\left( s_{0} \right) = z_{0}$
for some $t_{0},s_{0} \in (0,1)$. The $f:D\rightarrow ℂ$ is
[conformal](http://en.wikipedia.org/wiki/Conformal_map) at $z_{0}$ iff

$$\arg{\gamma_{1}'\left( t_{0} \right)} - \arg{\gamma_{2}'\left( t_{0} \right)} = \arg{\left( f \circ \gamma_{1} \right)'\left( t_{0} \right)} - \arg{\left( f \circ \gamma_{2} \right)'\left( t_{0} \right)}.$$

A function $f$ is conformal on $D$ iff it is analytic on $D$ and
$0 \notin f'(D)$.
