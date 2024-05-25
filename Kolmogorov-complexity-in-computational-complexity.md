Let $K$ be Kolmogorov complexity (KC) and let
$m$ be [Solomonoff's prior](http://www.scholarpedia.org/article/Algorithmic_probability#Discrete_Universal_A_Priori_Probability),
both functions defined on finite strings.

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

See also:
* [Incompressibility method](https://en.wikipedia.org/w/index.php?title=Incompressibility_method&oldid=1143081380#Turing-machine_time_complexity)