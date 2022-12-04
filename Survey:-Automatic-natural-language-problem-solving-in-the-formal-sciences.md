## ChatGPT

Some tests on algorithmic problem solving: <https://hn.algolia.com/?dateRange=all&page=0&prefix=false&query=advent%20of%20code%20chatgpt&sort=byPopularity&type=story>

For math it's not always helpful but sometimes it knows the right answer to questions and sometimes it can even provide proofs.

### Example 1

Query
> What is $\lim_{n \to \infty} \sqrt{n+1} - \sqrt{n}$?

My proof
> We have $\sqrt{n+1} - \sqrt{n} = \int_m^{m+1} \frac{d}{dx} \sqrt{x} dx \leq \int_m^{m+1} \frac{1}{2}m^{-1/2} dx = \frac{1}{2}m^{-1/2} \to 0$.

Response
> We can factor $\sqrt{n+1} - \sqrt{n}$ as [
\sqrt{n+1} - \sqrt{n} = \frac{(\sqrt{n+1} - \sqrt{n})(\sqrt{n+1} + \sqrt{n})}{\sqrt{n+1} + \sqrt{n}} = \frac{1}{\sqrt{n+1} + \sqrt{n}}.
]Now we take the limit as $n \to \infty$. The numerator of $\frac{1}{\sqrt{n+1} + \sqrt{n}}$ is fixed, so as $n$ grows large, $\frac{1}{\sqrt{n+1} + \sqrt{n}}$ must approach 0. Thus, [
\lim_{n \to \infty} \sqrt{n+1} - \sqrt{n} = \boxed{0}.
]

Response (edited)
> We can factor $\sqrt{n+1} - \sqrt{n}$ as $\sqrt{n+1} - \sqrt{n} = \frac{(\sqrt{n+1} - \sqrt{n})(\sqrt{n+1} + \sqrt{n})}{\sqrt{n+1} + \sqrt{n}} = \frac{1}{\sqrt{n+1} + \sqrt{n}}$.
Now we take the limit as $n \to \infty$. The numerator of $\frac{1}{\sqrt{n+1} + \sqrt{n}}$ is fixed, so as $n$ grows large, $\frac{1}{\sqrt{n+1} + \sqrt{n}}$ must approach 0. Thus,
$\lim_{n \to \infty} \sqrt{n+1} - \sqrt{n} = \boxed{0}$.

I.e. do a reverse rationalize-the-denominator and you're done.


## Other

* [NaturalProver](https://arxiv.org/abs/2205.12910)
* [AlphaCode](https://deepmind.com/blog/article/Competitive-programming-with-AlphaCode)
  * Trained on 3GB corpus of algorithm design problems and solutions.
  * The output text is executable code which has certain advantages.
* <https://pile.eleuther.ai/#:~:text=leaderboard>
* [my experiment with GPT-2](https://github.com/amacfie/mathtext/tree/master/text_gen) (poor results)
