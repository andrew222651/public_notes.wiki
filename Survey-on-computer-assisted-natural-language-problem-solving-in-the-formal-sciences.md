Why "computer assisted"? Because although computers might
not solve your problem, they might generate something that
gives you a useful idea, see [Problem solving strategy in math and beyond](Problem-solving-strategy-in-math-and-beyond).

## [ChatGPT](https://chat.openai.com/chat)

Some tests on algorithm design problems: <https://hn.algolia.com/?dateRange=all&page=0&prefix=false&query=advent%20of%20code%20chatgpt&sort=byPopularity&type=story>

For math it's not always helpful but sometimes it knows the right answer to questions and sometimes it can even provide proofs.

### Example 1

Query
> What is $\lim_{n \to \infty} \sqrt{n+1} - \sqrt{n}$?

My proof
> We have $\sqrt{n+1} - \sqrt{n} = \int_n^{n+1} \frac{d}{dx} \sqrt{x} dx \leq \int_n^{n+1} \frac{1}{2}n^{-1/2} dx = \frac{1}{2}n^{-1/2} \to 0$. Alternatively, if $N=1/n$, then $\sqrt{n+1} - \sqrt{n} = \sqrt{n}(\sqrt{1 + N} - 1)$ and the proposition follows
from a Taylor expansion of $\sqrt{1 + N}$. Mathematica can give us
this via `Series[Sqrt[n+1]-Sqrt[n],{n,Infinity,1}]`.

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
Unlike my proof it doesn't make use of an asymptotic
simplification.

### Example 2

Query
> If $a, b, c, d \geq 0$ and $a + b + c + d = 1$ then prove that $ab + bc + cd \leq 1/4$.

Proof: <https://math.stackexchange.com/questions/1958773/prove-that-abbccd-le-frac14-if-abcd-1>

Response (edited)
> We have that
$(a+b+c)^2 \geq 3(a^2+b^2+c^2) = 3(1-d^2) = 3 - 3d^2$.
Then $(ab+bc+cd) = \frac{1}{2}((a+b+c)^2 - a^2 - b^2 - c^2 - d^2) \leq \frac{1}{2}(3 - 3d^2 - 1 + d^2) = \frac{1}{4}$.
Equality occurs when $d=0$ and $a=b=c=1/3$.

An interesting but invalid proof. Other responses were similar.
Mathematica can do it via
```mathematica
Reduce[a>=0&&b>=0&&c>=0&&d>=0&&a+b+c+d==1&&a b+b c+c d>1/4] (* ->> False *)
```

Response ([Qwen2](https://huggingface.co/spaces/Qwen/Qwen2-72B-Instruct)): correct proof


### Example 3

> If $a, b, c, d \geq 0$ and $a + b + c + d = 1$ then prove that $ab + bc + cd + da \leq 1/4$.

Response (GPT4): [the proof from <https://math.stackexchange.com/questions/1958773/prove-that-abbccd-le-frac14-if-abcd-1>,
somewhat abridged]

Note that this proposition is stronger than above but the proof is
slightly neater.

### Prompt engineering

If we take Example 2 above, after ChatGPT fails once, we can follow [Problem solving strategy in math and beyond](Problem-solving-strategy-in-math-and-beyond) and say
> That's an incorrect proof. Try using a heuristic first like generalizing the problem, applying a useful theorem, or using induction.

and in some brief testing this gives better results than just saying "Try again".

Jeremy Howard's general purpose [prompt](https://news.ycombinator.com/item?id=40476183) includes
> Since you are autoregressive, each token you produce is another opportunity to use computation, therefore you always spend a few sentences explaining background context assumptions and step-by-step thinking BEFORE you try to answer a question.

Perhaps it is useful for ChatGPT to inspire itself the same way humans can be inspired by facts and perspectives gained from trying heuristics. We could explicitly walk through the problem solving process, e.g.

> What are some problem solving heuristics we could use to attack the following problem? ...

> Try out one of the above heuristics and see what you can find out. Solve the problem if possible

> Try out one of the above heuristics and see what you can find out. Solve the problem if possible

> ...

### GPT-o1

<https://mathstodon.xyz/@tao/113132502735585408>

## Other

* [Llemma](https://huggingface.co/EleutherAI/llemma_34b), [WizardMath](https://huggingface.co/WizardLM/WizardMath-70B-V1.0)
* [NaturalProver](https://arxiv.org/abs/2205.12910)
* [AlphaCode](https://deepmind.com/blog/article/Competitive-programming-with-AlphaCode)
  * Trained on 3GB corpus of algorithm design problems and solutions.
  * The output text is executable code which has certain advantages.
* <https://pile.eleuther.ai/#:~:text=leaderboard>
* [my experiment with GPT-2](https://github.com/amacfie/mathtext/tree/master/text_gen) (poor results)
* Machine language proofs: See [Lean](https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29#Artificial_intelligence)