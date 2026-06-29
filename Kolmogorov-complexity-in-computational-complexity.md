Let $K(w)$ be the Kolmogorov complexity (KC) of a string $w$, where programs are prefix-encoded so $\sum_{w} 2^{-K(w)} \leq 1$,
and let
$m$ be [Solomonoff's prior](http://www.scholarpedia.org/article/Algorithmic_probability#Discrete_Universal_A_Priori_Probability).

For any algorithm, the worst-case running time is within a constant of
the $m$-expected running time ([link](http://www.scholarpedia.org/article/Algorithmic_probability#Expected_Time.2FSpace_Complexity_of_Algorithms_under_the_Universal_Distribution)).
So you could do average-case analysis for the uniform distribution
but by doing worst-case analysis (simpler) you get results for both worst-case
and $m$-average case.

I suspect resource-bounded KC can't be approximated in the worst case at all,
since I doubt you can find a shortcut for running most programs for $t$ steps.
Whatever it is, the best approximation ratio is within a constant factor of
the best $m$-expected error:
Analogously to running time, the $m$-expected approximation ratio is within
constant factors of the worst-case approximation ratio.
This means the errors are equivalent unless the error is a constant.
In this case it's possible for the $m$ error to be strictly better.
E.g. let $A_n$ be the first $2^{n-1}$ inputs of length $n$, and let $B_n$ be
the rest.
One can define an algorithm which takes value $1$ on $A_n$ and value $2$ on
$B_n$.
If the function to be approximated is the constant $1$, then the algorithm
has worst-case ratio $3$ but $m$-expected ratio $2$.

Of course, this only applies to decidable problems.
For any approximation performance guarantee $a(n)$ for Kolmogorov complexity (KC), we have
$a(n) = \Omega( \sqrt{n/ \lg(n)} )$
otherwise we have a short algorithm for high-K strings.
A performance guarantee of $\sqrt{n}$ is possible by simply returning
$\sqrt{|w|}$.

Simply computing $x \mapsto |x|+c$ has uniform-expected approximation
factor
$$\sum_{i=1}^{n+c} P(K(w)=i\,\big|\,|w|=n) \frac{n+c}{i} = 1 + o(1)$$
(use partial summation, then apply $P(K(x) \geq |x|-c) \geq 1-(1/2)^c)$,
which is the best we can get without an approximation scheme.

What if we use $m$ as input distribution?
Assuming the number of strings of length $n$ with KC $j$ is proportional
to $2^j$, we might have that returning $cn$ attains optimal error:
Heuristically, the expected error looks like
$$\left(\sum_{j=1}^{n+c} 2^j 2^{-j} j/n\right) {\Huge /}
\left(\sum_{j=1}^{n+c} 2^j 2^{-j}\right),$$
where there are $2^j$ strings with KC $j$, and each has probability
proportional to $2^j$.

Resource-bounded KC is an upper bound on KC so if returning the length of the
string is a good approximation for KC, it's even better for R-B KC.

With running times, it turned out that $m$-average times are the same as
worst-case times. What about error instead of time (probability of erring
on a decision problem)?
If an algorithm has worst-case error $1$, i.e. it's wrong at least once on
every input length, does it have $m$-expected error $1$? Asymptotically? What
about $0$ error?

Well,
Theorem 16 in "Average-Case Complexity" by Bogdanov and Trevisan has this result:
For any running time, e.g. polynomial, if an algorithm has at most
$1/n^{3}$ expected error according to $m$, then there is an algorithm with
equivalent time which has no errors.
I believe this can be strengthened to $1/n^{2 + \epsilon}$ and in fact
$1/n^{1 + \epsilon}$ and that the last bound is tight.
So worst-case error (of $0$) is equivalent to $m$-expected error $1/n^3$, etc..
There are practical heuristic algorithms where input may be considered to be
$m$-distributed which probably don't have exact algorithms, so this is not
great but it can't be too bad.
At least it allows $o(1)$ error.
I conclude that $m$-expected error deserves to be studied apart from worst-case.

However, a serious problem shows up with upper bounds.
Say an algorithm is proved to have at most $m$-expected error $f(n) \to 0$ and
there are infinitely many wrong answers.
(We'll be a little lax and use $2^{-K}$ instead of $m$,
see [bounds](http://www.scholarpedia.org/article/Algorithmic_probability#Discrete_Universal_A_Priori_Probability:~:text=%C2%A0.-,The%20Coding%20Theorem,-of%20L.A).)
Then for each input length $n$, we have
$\sum_w 2^{-K(w)} \leq f(n)$,
where the sum is on error inputs of length $n$.
In particular, if $w^\ast$ is the lexicographically least such input,
$2^{-K(w^\ast)} \leq f(n)$.
In other words, $K(w^\ast) \geq \log(1/f(n))$.
But it is shown in Sec. 2.7.1 of "An Introduction to Kolmogorov Complexity and its Applications"
by Li and Vitanyi
that no formal system can prove such
a statement for infinitely many $n$.


Let

$$E_n = \frac{\sum_{|w|=n}2^{-K(w)} \frac{K(w)}{n}}{\sum_{|w|=n} 2^{-K(w)}}.$$

Then $0 < \liminf E_n \leq \limsup E_n < 1$.
Thus $|w|$ is a $O(1)$-approximation algorithm for $K(w)$
in expectation under the universal distribution.

<details>
  <summary>Proof</summary>

Fix a universal prefix machine.
Define $\rho(w)=2^{-K(w)}$ and $S_n=\sum_{|w|=n}\rho(w)$. Then

$$E_n=\frac{\sum_{|w|=n}2^{-K(w)}K(w)/n}{S_n}$$

is the conditional $\rho$-weighted average of $K(w)/n$ over strings of length $n$.

We use the following standard domination fact for prefix complexity.

If $q(n)$ is a lower semicomputable semimeasure on the integers, meaning $\sum_n q(n)\le 1$, then there is a constant $C>0$ such that $q(n)\le C2^{-K(n)}$ for all $n$.

Here $K(n)$ denotes prefix complexity of the integer $n$, with respect to some fixed standard encoding.

The function $n\mapsto S_n$ is lower semicomputable. Indeed, $K(w)$ is upper semicomputable, so $2^{-K(w)}$ is lower semicomputable, and the sum defining $S_n$ is finite. Moreover,

$$\sum_n S_n=\sum_w 2^{-K(w)}\le 1,$$

by Kraft's inequality for prefix-free programs. Hence $S_n$ is a lower semicomputable semimeasure on the integers. By semimeasure domination, there is a constant $C>0$ such that $S_n\le C2^{-K(n)}$ for every $n$.

We also use two elementary upper bounds. There is a constant $c$ such that, for every string $w$ of length $n$, $K(w)\le K(n)+n+c$. Indeed, one may describe $w$ by first describing $n$, and then giving the $n$ raw bits of $w$. Similarly, there is a constant $c_0$ such that $K(0^n)\le K(n)+c_0$. Finally, $K(n)=O(\log n)$, so $K(n)/n\to 0$.


*Lower bound away from $0$*

Let $H_n=\{w\in\{0,1\}^n:K(w)\ge n-1\}$. There are fewer than $2^{n-1}$ binary programs of length $<n-1$, so fewer than $2^{n-1}$ strings can have complexity $<n-1$. Therefore $|H_n|\ge 2^{n-1}$.

For every $w\in H_n$, the bound $K(w)\le K(n)+n+c$ gives $2^{-K(w)}\ge 2^{-K(n)-n-c}$. Hence

$$\sum_{w\in H_n}2^{-K(w)}\ge 2^{n-1}2^{-K(n)-n-c}=2^{-K(n)-c-1}.$$

Since $S_n\le C2^{-K(n)}$, it follows that

$$\frac{\sum_{w\in H_n}2^{-K(w)}}{S_n}\ge \frac{2^{-K(n)-c-1}}{C2^{-K(n)}}=\frac{2^{-c-1}}{C}.$$

Define $\gamma=\min\{2^{-c-1}/C,1/2\}>0$. Thus, under the conditional distribution on strings of length $n$, at least a fixed positive fraction $\gamma$ of the mass lies on strings satisfying $K(w)\ge n-1$. Consequently, $E_n\ge \gamma(n-1)/n$, and therefore $\liminf_{n\to\infty}E_n\ge \gamma>0$.


**Upper bound away from $1$**

The string $0^n$ has low complexity: $K(0^n)\le K(n)+c_0$. Hence $2^{-K(0^n)}\ge 2^{-K(n)-c_0}$. Since $S_n\le C2^{-K(n)}$, we get

$$\frac{2^{-K(0^n)}}{S_n}\ge \frac{2^{-K(n)-c_0}}{C2^{-K(n)}}=\frac{2^{-c_0}}{C}.$$

Define $\delta=\min\{2^{-c_0}/C,1/2\}>0$, and let $\alpha_n=2^{-K(0^n)}/S_n$. Then $\alpha_n\ge\delta$ for every $n$.

Also, every string $w$ of length $n$ satisfies $K(w)/n\le 1+(K(n)+c)/n$, while $K(0^n)/n\le (K(n)+c_0)/n$. Define $\varepsilon_n=(K(n)+c)/n$ and $\eta_n=(K(n)+c_0)/n$. Then $\varepsilon_n\to 0$ and $\eta_n\to 0$.

Now split the conditional expectation into the contribution of $0^n$ and the contribution of all other strings. Since $0^n$ has conditional mass $\alpha_n$,

$$E_n\le \alpha_n\eta_n+(1-\alpha_n)(1+\varepsilon_n).$$

Because $\alpha_n\ge\delta$, this implies

$$E_n\le \eta_n+(1-\delta)(1+\varepsilon_n).$$

Taking the limit superior gives $\limsup_{n\to\infty}E_n\le 1-\delta<1$.

Now choose $a=\gamma/2$ and $b=1-\delta/2$. Since $\gamma,\delta\le 1/2$, we have $0<a\le b<1$. The bounds above give $a\le \liminf_{n\to\infty}E_n$ and $\limsup_{n\to\infty}E_n\le b$.

Thus there exist real numbers $a,b$ with $0<a\le b<1$ such that

$$a\le \liminf_{n\to\infty}E_n\qquad\text{and}\qquad\limsup_{n\to\infty}E_n\le b.$$

This proves the claim.

</details>


See also:
* [Incompressibility method](https://en.wikipedia.org/w/index.php?title=Incompressibility_method&oldid=1143081380#Turing-machine_time_complexity)