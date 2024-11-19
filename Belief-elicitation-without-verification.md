dimensions:
* whether the mechanism can verify at least some questions, possibly at a cost
* whether there must be multiple questions, and whether agents must all answer
  the same questions
* how many agents there can be
* whether game has non-truthful equilibria as well as truthful equilibrium
* whether reputation is a factor
* whether agents have full information or just a signal

"Robust Bayesian Truth Serum" (RBTS) has good but not perfect theoretical
properties

positive empirical result for RBTS when agents generally have outside
incentives: "Paying for the Truth: The Efficacy of a Peer Prediction Mechanism
in the Field". however, incentives in the study were small and evenly
distributed.

recent lit review: <abbr title="Kong - Dominantly Truthful Peer Prediction Mechanisms with a Finite Number of Tasks (2024)" data-bibtex="@article{kong_minimal_finite,
    author = &quot;Kong, Yuqing&quot;,
    title = &quot;Dominantly Truthful Peer Prediction Mechanisms with a Finite Number of Tasks&quot;,
    year = &quot;2024&quot;,
    issue_date = &quot;April 2024&quot;,
    publisher = &quot;Association for Computing Machinery&quot;,
    address = &quot;New York, NY, USA&quot;,
    volume = &quot;71&quot;,
    number = &quot;2&quot;,
    issn = &quot;0004-5411&quot;,
    url = &quot;https://doi.org/10.1145/3638239&quot;,
    doi = &quot;10.1145/3638239&quot;,
    journal = &quot;J. ACM&quot;,
    month = &quot;April&quot;,
    articleno = &quot;9&quot;,
    numpages = &quot;49&quot;,
    keywords = &quot;Peer prediction, information elicitation, mutual information, information theory&quot;
}
">[K24, Sec 2]</abbr>

Twitter's [Community Notes](https://vitalik.eth.limo/general/2023/08/16/communitynotes.html) system assumes that users will be politically biased in their reports at least some of the time. But if a note receives bipartisan support, it is promoted.

whom should we trust? if someone told the truth in the past are they trustworthy
in the future? large literature on reputation in econ

In the absence of a mechanism with a truthful outcome, presumably the equilibrium is to shade beliefs away from the outcome for which there is an outside incentive.

Suppose the signals are 50-50 binary and highly correlated (e.g. there is a single coin flip and the agents all see the result), and the mechanism gives a constant reward for consistency (agreeing with a random other agent), which is typical in this special case.
All agents reporting truthfully and all agents reporting untruthfully are both equilibria. If one agent always reports truthfully, the remaining agents still have the two equilibria but now honesty is Pareto optimal.
If a set of agents have an outside
incentive to persuade the mechanism of the false outcome, whether honesty is Pareto optimal depends on the parameters.
If the proportion of incentivized agents is 100% - $\epsilon$, they will lie.
Suppose the proportion is 50% + $\epsilon$, and the rest are truth-tellers.
If each incentivized agent gets a utility increase of $c$ if they all lie, the consistency reward must be greater than $2c$ for the incentivized agents to choose truth.


applications:
* product reviews
  * some ground truth may be available:
    amazon could have a per-product prediction market on what percentage of
    people will return it. uber eats could have markets for whether people will
    order again from the same restaurant. usual legal hurdles, maybe top
    predictors could get gift card? alternatively just show return/reorder rate.
    since these are percentages of all orders rather than all reviews, it would
    cost more to change them with fake orders. (assuming fake orders have a
    cost.)
    some markets do this: https://news.ycombinator.com/item?id=34536344
  * reputation is not useful if agents are anonymous
* prediction market outcome determination
  * <abbr title="Freeman and Lahaie and Pennock - Crowdsourced outcome determination in prediction markets (2017)" data-bibtex="@inproceedings{freeman2017crowdsourced,
    author = &quot;Freeman, Rupert and Lahaie, S{\&#x27;e}bastien and Pennock, David&quot;,
    title = &quot;Crowdsourced outcome determination in prediction markets&quot;,
    booktitle = &quot;Proceedings of the AAAI Conference on Artificial Intelligence&quot;,
    volume = &quot;31&quot;,
    number = &quot;1&quot;,
    year = &quot;2017&quot;
}
">[FLP17]</abbr> does analysis of crowdsourcing but there are
    untruthful equilibria and behavior in prediction market is just assumed to
    be truthful. and, a trading fee is required which reduces market efficiency.
  * often ground truth is easily available, the question is just whether the
    market reports it truthfully. reputation may be the best option.
* blockchain oracle
  * the crypto world has high standards for mechanisms and this is a difficulty
* is the procedure recommended by the dentist really necessary?
  * some literature on reputation <abbr title="Hubbard - How do consumers motivate experts? Reputational incentives in an auto repair market (2002)" data-bibtex="@article{hubbard2002consumers,
    author = &quot;Hubbard, Thomas N&quot;,
    title = &quot;How do consumers motivate experts? Reputational incentives in an auto repair market&quot;,
    journal = &quot;The Journal of Law and Economics&quot;,
    volume = &quot;45&quot;,
    number = &quot;2&quot;,
    pages = &quot;437--468&quot;,
    year = &quot;2002&quot;,
    publisher = &quot;The University of Chicago Press&quot;
}
">[H02]</abbr>, but reputation needs
    ground truth
  * contract: with probability $p$, i'll spend the time to find the answer
    myself and i'll publish my findings.
    * in the worst case scenario this would require becoming a dentist
  * ask dentist to "prove" the claim, e.g. by referencing a dentistry textbook
  * dentists could publish their patients' overall rate of procedures and/or
    dental health outcomes in some verifiable way. we'd also need info on other
    factors like patient age.
