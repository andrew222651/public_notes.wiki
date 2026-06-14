Textbook: Ross - Introduction to Probability Models

## Markov chains

A Markov chain is a sequence $`\left\{X_0,X_1,\text{...}\right\}`$ of
random variables with state space $`\{0,1,2,\text{...}\}`$ such that

``` math
P\left(X_{n+1}=j\left|X_n\right.=i,X_{n-1}=i_{n-1},\text{...},X_1=i_1,X_0=i_0\right)=
P\left(X_{n+1}=j\left|X_n\right.=i\right).
```

We denote this probability by $`P_{i,j}`$. Let
$`𝑷=\left[P_{i,j}\right]`$ denote the matrix of transition
probabilities.

Let $`P_{i,j}^n=P\left(X_n=j\left|X_0\right.=i\right)`$. We have
$`\left[P_{i,j}^n\right]=𝑷^n`$. In particular (Chapman-Kolmogorov
equations),

``` math

P_{i,j}^{n+m}=\sum _{k\geq 0} P_{i,k}^nP_{k,j}^m, \,\forall n,m,i,j\geq 0.
```

Let $`a=\left(\alpha_0, \alpha _1,\alpha _2,\text{...}\right)`$, where
$`\alpha _i=P\left(X_0=i\right)`$. Let
``` math
\Pi (n)=\left(P\left(X_n=0\right),P\left(X_n=1\right),P\left(X_n=2\right),\text{...}\right),
```
then
``` math

\Pi (n)=a𝑷^n.
```

“first passage time from i to j” or hitting time = time until first
visit to j, starting from i

partitioning the states of a Markov chain does not necessarily give a
Markov chain (see "Lumpability and commutativity of Markov processes" by Tian
(2006))

### Classification of states

A state $`j`$ is *accessible* from state $`i`$ iff $`P_{i,j}^n>0`$ for
some $`n\geq 0`$. If $`i`$ and $`j`$ are two states that are accessible
to each other, they are said to *communicate*, and we write
$`i\leftrightarrow j`$. The equivalence classes under the communication
relation are called *classes*. An *irreducible* Markov chain is a Markov
chain with one class.

The period of state $`i`$ is the greatest positive integer $`d`$ such
that for all $`n`$ such that $`d\nmid n`$, $`P_{i,i}^n=0`$. A state with
period $`1`$ is called *aperiodic*.

For any states $`i,j`$ we let $`f_{i,j}`$ be the probability that,
starting in state $`i`$, the chain ever enters $`j`$ at a later time.
Let $`f_i=f_{i,i}`$. State $`i`$ is *recurrent* iff $`f_i=1`$ and
*transient* iff $`f_i<1`$. A state $`i`$ is

``` math

\begin{align*}
 \text{recurrent} &\text{ iff}\text{ }\sum _{n\geq 1}P_{i,i}^n=\infty , \text{and}\\
 \text{transient} &\text{ iff}\text{ }\sum _{n\geq 1}P_{i,i}^n<\infty
\end{align*}
```

since

``` math
E\left[\sum _{n\geq 0} I_n|X_0=i\right]=\sum _{n\geq 0} P_{i,i}^n,
```

where $`I_n=\left[X_n=i\right]`$.

If state $`i`$ is recurrent, it is *positive recurrent* iff, starting in
$`i`$, the expected time until the process returns to state $`i`$ is
finite, otherwise it is *null recurrent*. All recurrent states in a
finite-state Markov chain are positive recurrent. A state is *ergodic*
iff it is positive recurrent and aperiodic.

Class properties: period, recurrence, positive recurrence, null
recurrence, transience \[Ross Corollary 4.2\], ergodic

Proof that recurrence is a class property: Say $`i\leftrightarrow j`$
and $`i`$ is recurrent. Then there exist $`k,m`$ such that
$`P_{i,j}^k>0, P_{j,i}^m>0`$ so
``` math

\sum _{n\geq 1}P_{j,j}^n\geq \sum _{n\geq 1}P_{j,j}^{m+n+k}\geq P_{j,i}^mP_{i,j}^k\sum _{n\geq 1}P_{i,i}^n=\infty.
```

Let $`T_j`$ be the first time after time 0 that the chain is in state $`j`$. Let
$`M_j`$ be the total number of visits to state $`j`$ after time 0. We have

``` math

E\left[M_j|X_0=i\right]=\sum _{n=1}^{\infty }P_{i,j}^n,
```
``` math

P\left(M_j\geq l|X_0=i\right)=f_{i,j}\left(f_{j,j}\right){}^{l-1},\quad l\geq 1,
```
``` math

E\left[M_j|X_0=i\right]=\sum
_{l=1}^{\infty }P\left[M_j\geq l|X_0=i\right]=\frac{f_{i,j}}{1-f_{j,j}}\quad \text{when } f_{j,j}<1.
```

### Limiting probabilities

A state distribution is called *stationary* iff it is a fixed point
under transition matrix multiplication.

Irreducible ergodic Markov chains have unique stationary distributions.

The limiting probability that the chain will be in state $`j`$ at time
$`n`$ as $`n\to \infty`$ equals the long-run proportion of time that the
process will be in state $`j`$ and the inverse of the mean time between
visits to $`j`$.

equivalent for ergodic chains: conditional limit probabilities,
unconditional limit probabilities, infinite matrix multiplication,
stationary distribution (eigenvector problem), long-run proportion of
time in states, limit of reciprocal of expected number transitions until
return to a state

### Mean time spent in transient states

Let $`𝑷_T`$ be the transition matrix restricted to the transient
states, let $`s_{i,j}`$ be the expected number of time periods that the
chain is in $`j`$, given that it starts in state $`i`$, and let
$`𝑺=\left[s_{i,j}\right]`$. Then

``` math
𝑺=𝑰+𝑷_T𝑺,
```

by conditioning on the next state the chain visits.

### Branching processes

A branching process models the size of a population at discrete
generation-steps. During each generation, each individual has $`i`$
children with probability $`P_i`$ then dies. A branching process is a
Markov chain.

Let $`\mu =\sum _{j=0}^{\infty }j P_j`$ be the expected number of
offspring of an individual, and let
$`\sigma ^2=\sum _{j=0}^{\infty }(j-\mu
)^2P_j`$ be the variance. Let $`Z_{i,n}`$ be the number of offspring of
individual $`i`$ in generation $`n`$. Let $`X_n`$ be the size of the
population at time $`n`$. We have

``` math
X_n=\sum _{i=1}^{X_{n-1}} Z_{i,n}.
```

We have
``` math
\begin{align*}
E\left[X_n\right]&=E\left[E\left[X_n|X_{n-1}\right]\right] \\
 &=E\left[E\left[\sum _{i=1}^{X_{n-1}} Z_i|X_{n-1}\right]\right] \\
 &=E\left[X_{n-1}\mu \right] \\
 &=\mu E\left[X_{n-1}\right].
\end{align*}
```

Assume $`X_0=1`$. Then

``` math
\begin{align*}
\mu ^n=E\left[X_n\right] &=\sum _{j=1}^{\infty } j \left(P
\left(X_n=j\right)\right) \\
&\geq \sum _{j=1}^{\infty } 1\cdot \left(P \left(X_n=j\right)\right)\\
&=P \left(X_n\geq 1\right).
\end{align*}
```

Since $`\mu ^n\to 0`$ if $`\mu <1`$, it follows that
$`P\left(X_n\geq 1\right)\to 0`$, so $`P\left(X_n=0\right)\to 1`$.

If $`\mu =1`$ and $`P_1<1`$, then the extinction probability is also $`\pi _0=1`$. It also turns out
that if $`\mu >1`$, the extinction probability is the smallest
number $`\pi _0\in [0,1]`$ satisfying

``` math

\pi _0=\sum _{j=0}^{\infty } P\left(X_{\infty }=0\left|X_1\right.=j\right)P_j
= \sum_{j=0}^\infty \pi_0^j P_j
```

## The exponential distribution and the Poisson process

### The exponential distribution

The exponential distribution with parameter $`\lambda`$ has probability
density function given by
$`f(x)=[x\geq 0]\lambda e^{-\lambda x}`$. It has mean
$`\frac{1}{\lambda }`$, variance $`\frac{1}{\lambda ^2}`$, and MGF
$`m(t)=E\left[e^{t X}\right]=\frac{\lambda }{\lambda -t}`$ for $`t<\lambda`$.

The exponential distribution is memoryless. This means if
$`X\sim \exp(\lambda)`$,

``` math
P(X>s+t|X>t)=P(X>s) \text{ for all } s,t\geq 0.
```

The only nonnegative continuous memoryless distribution is the exponential
distribution ($`g(m/n)=g(1)^{m/n}`$).

The failure rate function ($`\frac{f}{1-F}`$) of a random variable
$`X\sim \exp (\lambda )`$ is $`r(t)=\lambda`$.

The sum $`X_1+\text{...}+X_n`$, where $`X_i\sim \exp (\lambda )`$ for
$`1\leq i\leq n`$ has a gamma distribution with parameters $`n`$ and
$`1/\lambda`$. This is an Erlang distribution.

If $`X_i\sim \exp \left(\lambda _i\right)`$ for $`1\leq i\leq 2`$ and
they are independent, then

``` math
P \left( X_1 < X_2 \right) = \frac{\lambda_1}{\lambda_1+\lambda_2}.
```

If $`X_i\sim \exp \left(\lambda _i\right)`$ for $`1\leq i\leq n`$ and
they are independent, then

``` math
P\left(\min \left(X_1,\text{...},X_n\right)>x\right)=\exp \left(-\left(\sum _{i=1}^n \lambda _i\right)x\right),\text{    }P\left(X_i=\min _jX_j\right)=\frac{\lambda
_i}{\sum _{j=1}^n\lambda _j}.
```

The sum of independent exponential random variables has a
hypoexponential distribution.

### The Poisson process

A stochastic process $`\left\{N(t),t\in ℝ_{\geq 0}\right\}`$ is
a *counting process* iff

- $`N(t)\geq 0`$,
- $`N(t)`$ is integer-valued,
- if $`s<t`$, then $`N(s)\leq N(t)`$, and
- $`N(0) = 0`$

In physics, for $`s<t`$, $`N(t)-N(s)`$ represents the number of events
that occur in the interval $`(s,t]`$.

A counting process possesses *independent increments* iff the numbers of
events that occur in disjoint time intervals are independent. A counting
process possesses *stationary increments* iff the distribution of the
number of events that occur in any interval of time depends only on the
length of the interval.

A Poisson process with rate $`\lambda`$ is a counting process
$`\left\{N(t),t\in ℝ_{\geq 0}\right\}`$ satisfying

- $`N(0)=0`$,
- the process has independent increments, and
- the number of events in any interval of length $`t`$ is Poisson
  distributed with mean $`\lambda  t`$.

A Poisson process with rate $`\lambda`$ is a counting process
$`\left\{N(t),t\in ℝ_{\geq 0}\right\}`$ satisfying

- $`N(0)=0`$,
- stationary and independent increments,
- $`P(N(h)=1)=\lambda  h+o(h)`$, as $`h\to 0`$, and
- $`P(N(h)\geq 2)=o(h)`$ as $`h\to 0`$.

Let $`T_1`$ be the time of the first event, and for $`n>1`$, let $`T_n`$
denote the elapsed time between the $`(n-1)`$th and the $`n`$th event.

$`P\left(T_1>t\right)=P(N(t)=0)=e^{-\lambda t}`$

The RVs $`T_n`$ are iid exponential with mean $`1/\lambda`$.

Let $`S_n=\sum _{i=1}^nT_i`$. Note that
$`N(t)\geq n\Leftrightarrow S_n\leq t`$.

If a Poisson process $`N(t)`$ has rate $`\lambda`$ and each event has
probability $`p`$ of being a type 1 event and probability $`1-p`$ of
being a type 2 event, let $`N_1(t)`$ and $`N_2(t)`$ be the number of
type 1 and type 2 events occurring by time $`t`$. Then $`N_1(t)`$ and
$`N_2(t)`$ are Poisson processes with rates $`\lambda p`$ and
$`\lambda (1-p)`$, respectively.

If $`N_1(t)`$ and $`N_2(t)`$ are independent Poisson processes with rates
$`\lambda_1`$ and $`\lambda_2`$, then $`N(t)=N_1(t)+N_2(t)`$ is also a
Poisson process with rate $`\lambda_1+\lambda_2`$.

