

## ChatGPT

Query
> What is $\lim_{n \to \infty} \sqrt{n+1} - \sqrt{n}$?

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
