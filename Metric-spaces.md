**Bolzano-Weierstrass Theorem:** Every bounded sequence of real numbers has a
convergent subsequence; indeed, every bounded infinite subset of $ℝ$ has a limit point in $ℝ$.

**Cantor's Theorem:** No function $A\rightarrow2^{A}$ is surjective.

If $S_{1}\sim A\subseteq S_{2}$ and $S_{2}\sim B\subseteq S_{1}$ then $S_{1}\sim S_{2}$.

A norm on a real or complex vector space $V$ is a function $\Vert\cdot\Vert:V\rightarrow[0,\infty)$ satisfying:

* $0\le\Vert x \Vert <\infty$ for all $x\in V$,
* $\Vert x \Vert =0$ iff $x=0$,
* $\Vert \alpha x \Vert =|\alpha| \Vert x \Vert$ for any scalar $\alpha$ and $x\in V$, and
* the triangle inequality: $\Vert x+y \Vert \le \Vert x \Vert + \Vert y \Vert$ for all $x,y\in V$.


For $1\le p<\infty$, $\Vert x \Vert_{p}=(\sum_{n=1}^{\infty}|x_{n}|^{p})^{1/p}$ and $`\ell_{p}=\ell_{p}(ℕ)=\left\{ (x_{n}): \Vert x \Vert_{p}<\infty \right\}`$. Also, $\ell_{\infty}=\ell_{\infty}(ℕ)$ is the space of bounded sequences with norm $\Vert x \Vert_{\infty}=\sup_n |x_n|$. These sequence spaces are normed vector spaces.

**Cauchy-Schwarz Inequality:** $\sum|x_{i}y_{i}|\le\Vert x\Vert_{2} \Vert y \Vert_{2}$ for all $x, y\in \ell_{2}$.

A subset $A$ of a metric space $M$ is bounded iff $A\subseteq B(x,r)$ for some $x\in M$ and finite $r>0$.

In a metric space, it is not in general true that
* Cauchy sequences converge, or
* bounded sequences have convergent subsequences.

A subset $U\subseteq M$ is open iff every point in $U$ has a neighborhood contained in $U$. A set is closed iff its complement is open, equivalently iff it contains the limits of all convergent sequences from the set.

If $A\subseteq M$, the interior of $A$ is $int(A)=A^{\circ}$, the largest open set contained in $A$.

The closure of $A$ is $cl(A)=\bar{A}$, the smallest closed set containing $A$, equivalently $A$ together with all its limit points.

A function $f:M\rightarrow N$ is continuous iff, for every closed $E\subseteq N$, $f^{-1}(E)$ is closed in $M$.

A function $f:M\rightarrow N$ is continuous iff, for every open $E\subseteq N$, $f^{-1}(E)$ is open in $M$.

A subset $M'$ of $M$ is dense iff $cl(M') = M$.

A disconnection of $M$ is two nonempty open (and therefore closed) sets $A, B$ such that $A\cap B=\emptyset$ and $A\cup B=M$.

A disconnection of a subset $E\subseteq M$ is a pair of disjoint open sets $A,B\subseteq M$ such that $A\cap E\ne\emptyset$, $B\cap E\ne\emptyset$, and $E\subseteq A\cup B$.

Continuous functions preserve connectedness of images.

"$M$ is complete" = "every Cauchy sequence in $M$ converges in $M$".

If $M$ is complete and $A\subseteq M$, then $A$ is complete in the subspace metric iff $A$ is closed.

"Banach space" = "complete normed vector space"

A normed vector space is complete iff every absolutely convergent series is convergent.

A metric space $(\hat{M},\hat{d})$ is a completion for $(M,d)$ iff $(\hat{M},\hat{d})$ is complete and $(M, d)$ is isometric to a dense subset of $(\hat{M},\hat{d})$. Completions always exist and are unique up to isometry.

"$`M`$ is compact" = "every sequence has a convergent subsequence with limit in $M$" = "every open cover has a finite subcover".

In a metric space, compact subsets are closed and bounded.

Continuous functions preserve compactness of images.

Continuous functions from compact metric spaces are uniformly continuous.

Compact metric spaces are complete.
