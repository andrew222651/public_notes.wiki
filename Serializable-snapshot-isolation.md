if we can ensure that all transactions have serializable isolation level (see
<https://dba.stackexchange.com/a/340037/249985>), the db
will enforce serializability. this enforcement may rollback transactions so
applications have to retry them until they succeed.

EdgeDB, Amazon Redshift, and CockroachDB have SERIALIZABLE isolation only or by default,
and overhead to determine whether to abort is apparently small https://github.com/edgedb/edgedb/discussions/3466#discussioncomment-2164599

implementation in FoundationDB: https://www.mydistributed.systems/2021/02/how-to-prove-serializability.html

what's the performance penalty of retries?
suppose we have a stream of identical conflicting txs. at any
given time, one executing tx will commit and the rest will be rolled back.
if the number of current txs is at most about the number of CPUs and if
the interarrival time is less than the time to execute one transaction, the
queue of transactions being retried grows, otherwise it shrinks

but, if a bunch of txs arrive in a burst and their executions are all
interleaved, then the worst case is waiting until they're all 99% executed and
then one is committed and the rest are rolled back. so to execute $n$ txs on 1
CPU the time taken would be $n + (n-1) + \cdots + 1$. so if there are periodic
bursts that arrive at a rate that would be sustainable for serial execution ($n$
txs arrive every $n$ steps), it might not be sustainable for this iso level

also if there are long transactions and short transactions that all conflict,
and execution time is about 50/50 between long and short, even if the txs arrive
at a rate that a CPU could handle serially, the long ones will almost always be
rolled back they'll start to accumulate

maybe one or both of the above issues could be ameliorated with a random
increasing pause between retries?

I guess simulations are needed to understand performance. Some have been done
<abbr title="Ports and Grittner - Serializable snapshot isolation in PostgreSQL (2012)" data-bibtex="@article{ports2012serializable,
    author = &quot;Ports, Dan RK and Grittner, Kevin&quot;,
    title = &quot;Serializable snapshot isolation in PostgreSQL&quot;,
    journal = &quot;arXiv preprint arXiv:1208.4179&quot;,
    year = &quot;2012&quot;,
    url = &quot;https://arxiv.org/pdf/1208.4179.pdf&quot;
}
">[PG12, Sec. 8]</abbr>,<abbr title="Agrawal and Carey and Livny - Concurrency control performance modeling: Alternatives and implications (1987)" data-bibtex="@article{agrawal1987concurrency,
    author = &quot;Agrawal, Rakesh and Carey, Michael J and Livny, Miron&quot;,
    title = &quot;Concurrency control performance modeling: Alternatives and implications&quot;,
    journal = &quot;ACM Transactions on Database Systems (TODS)&quot;,
    volume = &quot;12&quot;,
    number = &quot;4&quot;,
    pages = &quot;609--654&quot;,
    year = &quot;1987&quot;,
    publisher = &quot;ACM New York, NY, USA&quot;
}
">[ACL87, Sec. 5]</abbr> but not
specifically for these cases.

hybrid: after a certain number of retries, get a write lock on the whole db
e.g. use reflection to get list of all tables, get lock on each

The documentation for Postgres says when using SSI, "Don't put more into a single transaction than needed for integrity purposes".
If you can take a transaction with a read and a write and break it into two transactions, this
would indeed reduce the chance of a failure.
However, suppose you have a group of statements which I'll call a "unit", and suppose
that two units always conflict.
If you have two workers to run two transactions, each with $n$ units, one will commit, the other will fail,
but when it's retried it will commit.
If you break one of these transactions into $n$ transactions with 1 unit each, it's now
likely that the small transactions will commit but the large transaction will
repeatedly fail, possibly exhausting the application's retry strategy.

Hatchet uses locks to improve performance for loads with high data contention
https://github.com/hatchet-dev/hatchet/discussions/1979
but locks can also be added on top of serializable isolation level to get 
befefits of both

if application A uses locking and application B uses SSI, it's possible to add
locking on top of SSI in application B for data that they both access

finding conflicts statically: <abbr title="Fekete and Liarokapis and O&#x27;Neil et al - Making snapshot isolation serializable (2005)" data-bibtex="@article{fekete2005making,
    author = &quot;Fekete, Alan and Liarokapis, Dimitrios and O&#x27;Neil, Elizabeth and O&#x27;Neil, Patrick and Shasha, Dennis&quot;,
    title = &quot;Making snapshot isolation serializable&quot;,
    journal = &quot;ACM Transactions on Database Systems (TODS)&quot;,
    volume = &quot;30&quot;,
    number = &quot;2&quot;,
    pages = &quot;492--528&quot;,
    year = &quot;2005&quot;,
    publisher = &quot;ACM New York, NY, USA&quot;
}
">[FLO+05]</abbr>
