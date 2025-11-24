**Bolzano-Weierstrass Theorem:** Every bounded sequence of real numbers has a
convergent subsequence; indeed, every bounded infinite subset of $ℝ$ has a limit point in $ℝ$.

**Cantor's Theorem:** No function $A\rightarrow2^{A}$ is surjective.

If $S_{1}\sim A\subseteq S_{2}$ and $S_{2}\sim B\subseteq S_{1}$ then $S_{1}\sim S_{2}$.

A norm on a real or complex vector space $V$ is a function $\Vert\cdot\Vert:V\rightarrow[0,\infty)$ satisfying:
* $0\le\Vert x \Vert <\infty$ for all $x\in V$
* $\Vert x \Vert =0$ iff $x=0$,
* $\Vert \alpha~x \Vert =|\alpha| \Vert x \Vert$ for any scalar $a$ and $x\in V$ and
* the triangle inequality: $\Vert x+y \Vert \le \Vert x \Vert + \Vert y \Vert$ for all $x,y\in V$.


$\Vert x \Vert_{p}=(\sum|x_{n}|^{p})^{1/p}$; $`l_{p}=l_{p}(ℕ)= \left\{ (x_{n}): \Vert x \Vert_{p}<\infty \right\}`$, $l_{\infty}=l_{\infty}(ℕ)$ is all bounded sequences. These sequence spaces are normed vector spaces.

**Cauchy-Schwarz Inequality:** $\sum|x_{i}y_{i}|\le\Vert x\Vert_{2} \Vert y \Vert_{2}$ for all $x, y\in l_{2}$.

A metric space is bounded if it's in a ball.

In a metric space, it is not in general true that
* Cauchy sequences converge, or
* bounded sequences have convergent subsequences.

A subset $U\subseteq M$ is open iff all points in $U$ have neighborhoods in $U$. "Closed" = complement is "open" = "closed under sequence limit".

If $A\subseteq M$ "interior of $A$" = $int(A)=A^{\circ}=$ "largest open set in A":
"closure of $A$" = $cl(A)=\bar{A}=$ "smallest closed set containing A" = $A$ and limit points.

A function $f:M\rightarrow N$ is continuous iff $E$ is closed implies $f^{-1}(E)$ is closed.

A function $f:M\rightarrow N$ is continuous iff $E$ is open implies $f^{-1}(E)$ is open.

A subset $M'$ of $M$ is dense iff $cl(M') = M$

A disconnection of $M$ is two nonempty open (and closed) sets $A, B$ such that $A\bigcap B=\emptyset$ and $A\cup B=M$.

A disconnection of a subset $E\subseteq M$ is two disjoint open (in $M$) sets $A, B$ such that $A\cap E\ne\emptyset$, $B\cap E\ne\emptyset,$ $E\subset A\cup B$.

Continuous functions preserve connectedness.

"M is complete" = "Cauchy sequences converge"

If $M$ is complete and $A\subseteq M$ then $A$ is complete iff $A$ is closed.

"Banach space" = "complete normed vector space"

A normed vector space is complete iff absolutely convergent series are convergent.

A metric space $(\hat{M},\hat{d})$ is a completion for $(M,d)$ iff $(\hat{M},\hat{d})$ is complete and $(M, d)$ is isometric to a dense subset of $(\hat{M},\hat{d})$. Completions always exist and are unique up to isometry.

"M is compact" = "sequences have a convergent subsequence" = "covers made of open sets have finite subcovers"

Subsets that are compact as metric spaces are compact subsets; they are always closed.

Continuous functions preserve compactness.

Continuous functions from compact metric spaces are uniformly continuous.

Compact $\implies$ complete
