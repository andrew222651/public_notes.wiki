distributed systems are not just concurrent but have potential for partial
failure and don't have access to the same clock.

proofs of correctness of distributed algorithms
* Raft: thesis ch 8
* paxos: <abbr title="Ghosh - Distributed systems: an algorithmic approach (2006)" data-bibtex="@book{ghosh2006distributed,
    author = &quot;Ghosh, Sukumar&quot;,
    title = &quot;Distributed systems: an algorithmic approach&quot;,
    year = &quot;2006&quot;,
    publisher = &quot;Chapman and Hall/CRC&quot;
}
">[G06, §13.4.1]</abbr>
* see also TLA book

TCP is reliable under temporary link failures, see
<abbr title="Lynch - Distributed algorithms (1996)" data-bibtex="@book{lynch1996distributed,
    author = &quot;Lynch, Nancy A&quot;,
    title = &quot;Distributed algorithms&quot;,
    year = &quot;1996&quot;,
    publisher = &quot;Elsevier&quot;
}
">[L96, § 22.5.3]</abbr>

paxos or the randomized consensus alg in <abbr title="Lynch - Distributed algorithms (1996)" data-bibtex="@book{lynch1996distributed,
    author = &quot;Lynch, Nancy A&quot;,
    title = &quot;Distributed algorithms&quot;,
    year = &quot;1996&quot;,
    publisher = &quot;Elsevier&quot;
}
">[L96, 21.3]</abbr>
don't explicitly track which peers have failed, they just wait for e.g.
$n - f$ responses so they're ok if $f$ agents fail. however, Paxos doesn't
really have a liveness guarantee.
on the other hand, raft does use a failure detector and has stronger liveness
https://cs.stackexchange.com/questions/102860/does-the-paxos-algorithm-use-failure-detectors
I'm surprised other algorithms that use a failure-detection oracle like
<abbr title="Ghosh - Distributed systems: an algorithmic approach (2006)" data-bibtex="@book{ghosh2006distributed,
    author = &quot;Ghosh, Sukumar&quot;,
    title = &quot;Distributed systems: an algorithmic approach&quot;,
    year = &quot;2006&quot;,
    publisher = &quot;Chapman and Hall/CRC&quot;
}
">[G06, §13.5.1.2]</abbr> aren't used in practice

probabilistic failure detectors <abbr title="Hayashibara and Defago and Yared et al - The/spl phi/accrual failure detector (2004)" data-bibtex="@inproceedings{hayashibara2004spl,
    author = &quot;Hayashibara, Naohiro and Defago, Xavier and Yared, Rami and Katayama, Takuya&quot;,
    title = &quot;The/spl phi/accrual failure detector&quot;,
    booktitle = &quot;Proceedings of the 23rd IEEE International Symposium on Reliable Distributed Systems, 2004.&quot;,
    pages = &quot;66--78&quot;,
    year = &quot;2004&quot;,
    organization = &quot;IEEE&quot;,
    url = &quot;https://dspace02.jaist.ac.jp/dspace/bitstream/10119/4784/1/IS-RR-2004-010.pdf&quot;
}
">[HDY+04]</abbr>
* used in Cassandra


# tools

testing
* https://github.com/jepsen-io/jepsen

formal specifications
* TLA+
  * Raft specified
  * Paxos specified and proof checked
  * TLA book https://lamport.azurewebsites.net/tla/science.pdf
    * precedence: $\square F \vee G = (\square F) \vee G$
    * weak fairness means roughly that a process cannot forever be able to do a state
      transition but not do any
  * TLA+ book https://lamport.azurewebsites.net/tla/book-21-07-04.pdf
  * in TLA+ you're verifying a specification against its specification
  * cheatsheet: https://mbt.informal.systems/docs/tla_basics_tutorials/tla+cheatsheet.html
  * incorporating z3: https://mbt.informal.systems/docs/tla_basics_tutorials/apalache_vs_tlc.html
  * the model checker can test safety as well as liveness properties
  * if a fairness condition is not part of the description of the algorithm, processes can stutter forever. it's
    probably more convenient to explicitly have a `hasCrashed` variable for each process, and
    [include fairness](https://www.binwang.me/2020-10-06-Understand-Liveness-and-Fairness-in-TLA.html)
* others
  * Isabelle https://lawrencecpaulson.github.io/2022/10/12/verifying-distributed-systems-isabelle.html
  * https://spinroot.com/spin/whatispin.html
  * process calculus https://pron.github.io/posts/tlaplus_part3

AI:
* You can ask OpenAI o1-preview to come up with a description of a distributed system given some assumptions and constraints, but even for simple examples it sometimes fails to give a good solution. It can also do a rough job of translating a description to TLA+. It doesn't really know how to generate proofs in TLAPS.


# applications

If you have to replicate data across a local and a remote database, it can be
helpful to store the local primary key in metadata associated with the remote data record.
This way, e.g. if rows can be deleted, we know if the remote data is associated with the current local instance of the data.

To avoid race conditions while working with distributed state, use a distributed lock, or concurrency control at the [task queue level](https://procrastinate.readthedocs.io/en/stable/howto/advanced/locks.html)

The order of operations can matter, e.g. suppose you have a row replicated across a
local and remote database and you want to delete both. If you can handle only the local row
existing but not only the remote row existing, delete the remote row first. 
If the process crashes after that, the system will not be in a broken state.

Suppose you use the stripe API to send a payment and you want it to only
happen once. In practice, keep sending it along with an idempotency key until
confirmation is received

When saving data from a remote service, it's possible that the data
has become stale between fetching it and saving it. When saving,
check to make sure that a newer version hasn't come in.

Suppose you have a task queue and you want tasks to run exactly once.
so deciding to commit is not the issue, it's figuring out what to do if the
committer crashes before reporting that the work is done. in
<abbr title="Ghosh - Distributed systems: an algorithmic approach (2006)" data-bibtex="@book{ghosh2006distributed,
    author = &quot;Ghosh, Sukumar&quot;,
    title = &quot;Distributed systems: an algorithmic approach&quot;,
    year = &quot;2006&quot;,
    publisher = &quot;Chapman and Hall/CRC&quot;
}
">[G06, ch14.6]</abbr> the idea is that if the work is a transaction,
if failure is detected, the tx can be rolled back to the latest saved checkpoint
and resumed. so maybe the worker starts a tx, stores the tx number (assumed
durable), then carries on. if it crashes we can look at the tx and see whether
it committed (if there isn't one saved the tx didn't get going).
<abbr title="Steen and Tanenbaum - Distributed systems (2017)" data-bibtex="@book{van2017distributed,
    author = &quot;Van Steen, Maarten and Tanenbaum, Andrew S&quot;,
    title = &quot;Distributed systems&quot;,
    year = &quot;2017&quot;,
    publisher = &quot;Maarten van Steen Leiden, The Netherlands&quot;
}
">[ST17, §8.3.2]</abbr> gives some terminology.
the algorithm in <abbr title="Lee and Park and Kejriwal et al - Implementing linearizability at large scale and low latency (2015)" data-bibtex="@inproceedings{lee2015implementing,
    author = &quot;Lee, Collin and Park, Seo Jin and Kejriwal, Ankita and Matsushita, Satoshi and Ousterhout, John&quot;,
    title = &quot;Implementing linearizability at large scale and low latency&quot;,
    booktitle = &quot;Proceedings of the 25th Symposium on Operating Systems Principles&quot;,
    pages = &quot;71--86&quot;,
    year = &quot;2015&quot;
}
">[LPK+15]</abbr> also uses durable storage

garbage collection -- deleting data once all remote references are gone. "Broadly speaking, techniques for distributed GC fall under the same two paradigms as single-site
techniques: tracing, also known as marking, and reference tracking, a generalized form of reference counting." See [A survey of distributed garbage collection techniques](https://inria.hal.science/hal-01248224/file/SDGC_iwmm95.pdf)
