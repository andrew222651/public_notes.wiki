# Two-person zero-sum

Represented by a _game matrix_ $M$, where $M_{i,j}$ is the payoff
to Rose from Rose selecting strategy $i$ and Colin selecting strategy
$j$.

Saddle point: pure strategy equilibrium (no player can strictly improve
by unilateraly deviating)

For some player, a strategy $S$ _dominates_ a strategy $T$ iff every
possible outcome from $S$ is at least as good as the outcome from $T$ and
at least one outcome from $S$ is strictly better than the corresponding
outcome from $T$.
_Strict domination_ means all payoffs are strictly better.

Minimax equilibrium: mixed strategy equilibrium

The solution of an $m \times n$ matrix game is always the solution to some
$k \times k$ solution of the original game.

Rose's minimax equilibrium strategy can be found by requiring that each
of Colin's pure strategies have expected payoff to Rose of at least $v$,
and maximizing $v$.
(If Colin's pure strategies have expected payoff to Rose at least $v$, his
mixed strategies do too.)

_Complementary slackness_: Rose's and Colin's LPs are duals.
In duals, positive solutions correspond to binding constraints, and vice versa.

# Extensive forms

Any node can be a chance node, there's no loss of generality in setting
the top node as the chance node

_Perfect information_: No chance node and no nontrivial information sets

Domination can sometimes be observed in extensive forms with imperfect
information

_Subgame perfect strategy_: an equilibrium that is also an equilibrium of all
subgames (subtrees rooted at any decision node containing no partial info
sets)

# Two-person non-zero-sum

Saddle points and minimax equilibria are defined as in zero-sum games,
which we refer to together as _Nash equilibria_.

Finding Nash equilibria: Saddle points or equalizing strategies.
Equalizing each other's expected payoffs only works if we assume all
probabilities involved are positive?
Sort of like complementary slackness.
Work by cases where different variables are positive.

A player's _prudential strategy_ is the optimal strategy in a game where the
player assumes the opponent's payoffs are the negatives of his own

"Solution": Set $S$ of pairs $s=(r_1, t_2)$ such that $s$ is an optimal (possibly mixed) strategy profile:

1. Optimal strategy profiles are Nash equilibria. Say $(s_1, s_2)$ is the optimal strategy profile of a game $G$. Then player two will use $s_2$ because it is optimal. If $s_1$ is not optimal vs. $s_2$ then player one can use a better strategy, hence $(s_1, s_2)$ is not the "optimal solution".
2. Optimal strategy profiles are Pareto optimal among all profiles in the game
3. $S = R \times T$ where $R$ is a set of Colin strategies and $T$ is a set of Rose strategies

The set $S$ is the set of all Pareto optimal Nash equilibria if such a set is nonempty and satisfies part 3, otherwise $S = \emptyset$. If $S = \emptyset$, optimal/rational strategies/outcomes/solutions are not defined. According to these axioms, the prisoner's dilemma does not have an optimal solution; "rational" play has no model. Even if $S = \emptyset$, some strategies may be unadvisable due to e.g. strong dominance (maximum payoff of $r_1$ less than minimum payoff of $r_2$). Iff $S$ is not $\emptyset$, $S$ is "solvable in the strict sense" and all strategies in $R$ are equivalently optimal/rational, as with strategies in $T$.

Brouwer's fixed point theorem:
Let $f: S \rightarrow S$ be a continuous function, where
$S \subseteq \mathbb{R}^n$ is closed and convex.
Then $f$ has a fixed point.

Nash proved all two-person games have (possibly mixed) equilibria.

Evolutionarily stable strategies.
Games are symmetric.
A (possibly mixed) strategy $S$ is an ESS iff for all other strategies
$T$, $u_1(S, S) > u_1(T, S)$, or $u_1(S, S) = u_1(T, S)$ and
$u_1(S, T) > u_1(T, T)$.
Think of ESS's as Nash equilibria that are stable in the presence of deviations.

## Cooperative moves

Commitment: in a game with simultaneous choices, commit to a certain choice

Threat: a player chooses second, he says he will make a choice which is
harmful to both if the first player makes a certain choice

Promise: the second player says he will make a choice harmful to himself but
beneficial to the first player if the first player makes a certain choice

## Nash arbitration scheme

Negotiation set: Pareto optimal outcomes better than all players' security
levels

1. The solution should be in the negotiation set
2. If one player's utilities are transformed by an increasing affine function,
the solution should be transformed by the same function.
3. If the payoff polygon is symmetric about the line of slope $1$ through
the security level, the solution should be on this line.
4. Suppose $N$ is the solution point for a polygon $\mathscr{P}$ with status
   quo point $SQ$. Suppose $\mathscr{Q}$ is another polygon which contains
   both $SQ$ and $N$, and is totally contained in $\mathscr{P}$. Then
   $N$ should also be the solution point for $\mathscr{Q}$ with status quo
   point $SQ$.

If $SQ = (x_0, y_0)$ the (unique) solution is the point $(x, y)$ in the
payoff polygon where $x \geq x_0, y \geq y_0$ and
$(x-x_0)(y-y_0)$ is maximized.

# Many-person

Zero-sum doesn't imply SSS

assume sidepayments

Characteristic function form: set $N$ of players and function
$v: 2^N \rightarrow \mathbb{R}$ where $v(S)$ is "what coalition
$S \subseteq N$ could get by forming".

assume superadditivity

In an $n$-player game, $(x_1, x_2, \ldots, x_n)$ is an imputation iff
$x_i \geq v(\{i\})$ for all $1 \leq i \leq n$, and
$\sum_{i \in N} x_i = v(N)$.
The second condition is like Kaldor-Hicks efficiency.

Any characteristic function has a 0-1 normalization where singletons get 0
and $N$ gets 1.
(Subtract $v(\{i\})$ from each $v(S), i \in S$ and divide all by
$v(N)$.)

An imputation $(x_1, \ldots, x_n)$ dominates an imputation
$(y_1, \ldots, y_n)$ iff there is some coalition $S$ such that
$x_i > y_i$ for all $i \in S$ and $\sum_{i \in S} x_i \leq v(S)$.
I.e. all coalition members benefit and the coalition could threaten to obtain
these payoffs by forming a coalition (instead of everyone cooperating and
dividing up $`v(N)`$).

Stable set $J$ of imputations:
no imputation in $J$ is dominated by another imputation in $J$, and
every imputation not in $J$ is dominated by some imputation in $J$.

Core set of imputations:
all non-dominated solutions.
Imputations $(x_1, \ldots, x_n)$ in the core satisfy "coalition rationality":
for all $S \subseteq N$, $\sum_{i \in S} x_i \geq v(S)$.

The Shapley value is a cooperative solution for many-player games in the vein
of Nash's arbitration scheme.
In this case there are three axioms for the efficiency and "fairness"
of an imputation $(\phi_1, \ldots, \phi_n)$ and the solution is unique.

1. If $v$ is symmetric in $i$ and $j$, then $\phi_i = \phi_j$.
2. Players who add no value to any coalition get 0.
3. Shapley values are additive across games: $\phi[v + w] = \phi[v] + \phi[w]$

The Shapley value for player $i$ may be computed by taking a random
permutation of all players and finding the expected value $i$ adds to the
coalition of all players to its left.

Voting game: pair $(N, W)$ where $N$ is the set of players (voters) and
$W$ is the set of winning coalitions.
The characteristic function is an indicator function of winning coalitions.

The Shapley value of a voting game is called the Shapley-Shubik Power Index.

The Banzhaf power index is like the Shapley-Shubik index except order doesn't
matter.
Take all winning coalitions, and count the number $s_i$ in which voter $i$
swings, and divide by $\sum_{i \in N} s_i$.

