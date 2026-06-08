🔮

Bayesianism together with utility axioms makes evidential decision theory: <http://jonathanweisberg.org/pdf/VarietiesvF.pdf> or [Fundamental Theorem of Asset Pricing](https://en.wikipedia.org/wiki/Fundamental_theorem_of_asset_pricing)

"To the Bayesian all things are Bayesian" -"I.J. Good"

In statistics, the fundamental problem with the assumptions of Bayesianism is that computation is not free. If this causes sufficient difficulties, other methods are appropriate. Specifically, these steps have costs:
* computational complexity of inference
* writing down high-dimensional prior may be infeasible even if it theoretically
  exists in our brains

Theoretically, the inputs to a statistical analysis are
data and a decision to be made.

Generalized linear model = non-normal errors

"Linear regression is by far the most common statistical model. It includes as
special cases the t-test and ANOVA."

time series:
* in simplest form just (univariate) regression
* [most common models](https://warwick.ac.uk/fac/sci/statistics/staff/academic-research/steel/steel_homepage/bayesiantsrev.pdf)
* general diffusion process hidden state; note that the "prior" here is the
  distribution of $x(t)$ and we are not predicting the same variable we're
  observing see Chapter 7 of https://users.aalto.fi/~ssarkka/course_s2014/sde_course_booklet.pdf#page=93

prior (and posterior for that matter) are irrelevant if n is big enough
(relative to p)

probabilistic model + Bayes rule + derivations for standard models (e.g. linear
  regression -- see Gelman's book) + approximate computational methods (see
  Gelman's book)

"I am guessing that the first 10% of all [statistical] methods available are
applicable to about 80% of analyses."

"linear regression and generalized linear models ... are the statistical
methods most commonly used to understand the relations between variables"
-Gelman

"A large part of applied statistical analysis is based on linear regression
techniques that can be thought of as Bayesian posterior inference based on a
noninformative prior distribution for the parameters of the normal linear model"
-Gelman

improper priors are not Bayesian, posterior modes aren't either although
they're used to save computation

when people say "the difference within groups is bigger than the difference
between groups" they mean these distributions have different means but their
variances are relatively high, in other words the distributions are very
similar

with python: Martin - "Bayesian Analysis with Python",
<https://towardsdatascience.com/an-introduction-to-bayesian-inference-in-pystan-c27078e58d53>

* parametric density estimation: Ch. 2,3 in Gelman's book
* clustering/density estimation: Dirichlet process mixture of Gaussians

Bayesian A/B test: https://www.countbayesie.com/blog/2015/4/25/bayesian-ab-testing
note that exact posterior probability is convolution as in Example 5.9.3
in A Probability Path

"Bayesian averages": how to estimate ratings with very few user values.
https://districtdatalabs.silvrback.com/computing-a-bayesian-estimate-of-star-rating-means
$rating = (C m + \sum reviews)/(C + N)$, where $m$ is the mean of the prior,
$C$ is the number of imaginary reviews that make up the prior, and $N$ is the
number of actual reviews. In other words, we imagine $C$ people have already
reviewed the product, with an average rating of $m$, and do an average.

Gaussian processes: Gaussian process prior on unknown function, normal noise.
no MCMC required because everything's Gaussian?
http://www.gaussianprocess.org/gpml/chapters/

classification. unlike regression, the procedure generating labels is assumed
to be random with a distribution that is a function of the inputs.
http://www.gaussianprocess.org/gpml/chapters/ Section 3.2

Bayesian approach to problem that apriori algorithm solves:
P(item 2|item 1) is unknown Bernoulli parameter, set prior then find posterior
as in basic density estimation

information on class proportions:
if you have prior information on class proportions, in general we do not
have that X (input dist) is independent from the model parameters theta and
thus p(theta|x) != p(theta) which is the usual (and tacit) assumption in
regression models (see Gelman's book sec 14.1). the easiest thing is to use
class-wise density estimation and set class probabilities to whatever you want.
to adapt a logistic regression model, the literature may have a derivation;
there's at least something on p8 of
[King - Logisitic Regression in Rare Events Data](https://gking.harvard.edu/files/gking/files/0s.pdf)

Connections between machine learning techniques and statistics: 
* SVM classification is approximate version of Gaussian process logistic
  regression -- see http://www.gaussianprocess.org/gpml/chapters/ Section 6.4.1
* naive Bayes is approximate version of class-wise density estimation +
  independence of features
* regularization is approximate version of prior information, see
  <https://stats.stackexchange.com/questions/163388/l2-regularization-is-equivalent-to-gaussian-prior>
* unsupervised learning and anomaly detection are density estimation

Noise/error in a linear regression model is assumed to be normal, with
mean 0. After learning a model, say we are given an input. What is the
probability distribution on the output? If variance of noise is given,
then the answer is given by the "predictive" distribution in
<abbr title="Williams and Rasmussen - Gaussian processes for machine learning (2006)" data-bibtex="@book{williams2006gaussian,
    author = &quot;Williams, Christopher K and Rasmussen, Carl Edward&quot;,
    title = &quot;Gaussian processes for machine learning&quot;,
    journal = &quot;the MIT Press&quot;,
    year = &quot;2006&quot;,
    url = &quot;http://www.gaussianprocess.org/gpml/chapters/&quot;
}
">[WR06]</abbr> Chapter 2. We then have to integrate out the
variance, the distribution of which is described in Chapter 5.2.
This is a common example of a hierarchical model as in Gelman's book

