# Chapter 6: Partitioning

## Core Idea
Partitioning buys scale only if load lands **evenly** — so the whole chapter is about the two ways to assign keys (range vs hash), the two ways to partition secondary indexes (local vs global), and how to move partitions around without moving more data than necessary.

## Frameworks Introduced

- **Key-range vs hash partitioning**: the primary decision.
  - **Key range** — each partition owns a contiguous range, boundaries **adapted to the data** (like encyclopedia volumes: vol 1 = A–B, vol 12 = T–Z). Keys stay sorted within a partition, so **range scans are efficient** and the key doubles as a concatenated index. Used by Bigtable, HBase, RethinkDB, MongoDB before 2.4.
  - **Hash** — hash the key, assign each partition a range of *hashes*. Distributes skewed data uniformly. The hash need not be cryptographic (Cassandra/MongoDB use MD5, Voldemort uses FNV) but **must be stable across processes** — Java's `Object.hashCode()` and Ruby's `Object#hash` are not.
  - The cost of hashing: **you lose range queries**. Adjacent keys scatter. MongoDB in hash-sharding mode sends every range query to all partitions; Riak, Couchbase and Voldemort don't support primary-key range queries at all.
  - **The hybrid** (Cassandra's compound primary key): hash **only the first component** to choose the partition; use the remaining columns as a concatenated sort index inside the partition. You can't range-scan the first column, but with it fixed you get an efficient range scan over the rest.

- **Document-partitioned (local) vs term-partitioned (global) secondary indexes**: the read/write cost inversion.
  - **Local index**: each partition indexes only its own documents. **Writes touch one partition**; reads require **scatter/gather** across all partitions and combining results. Used by MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB.
  - **Global index**: the index is partitioned by the **term** (e.g. `color:red`), independently of the primary-key partitioning. **Reads hit one partition**; a single document write may touch **many index partitions**.
  - Why global indexes are asynchronous in practice: keeping them current on write would require a **distributed transaction across every affected partition**. DynamoDB's global secondary indexes update within a fraction of a second normally, but *"may experience longer propagation delays in cases of faults."*

- **Rebalancing strategies**: how to add/remove nodes.
  - **Fixed number of partitions** — create far more partitions than nodes (e.g. 1,000 partitions on 10 nodes) and assign many per node. A new node **steals a few partitions from every existing node**. Keys→partitions never changes; only partitions→nodes. Bonus: assign more partitions to more powerful machines. Used by Riak, Elasticsearch, Couchbase, Voldemort.
  - **Dynamic partitioning** — split a partition when it exceeds a size threshold (HBase default 10 GB), merge when it shrinks. Number of partitions **adapts to data volume**. Used by HBase, RethinkDB; MongoDB ≥2.4 does it for both range and hash partitioning.
  - **Proportional to nodes** — fixed number of partitions *per node* (Cassandra: 256 by default), so partition size stays stable as both data and nodes grow. A joining node randomly picks partitions to split and takes half of each. This is the approach closest to the original **consistent hashing** definition.
  - Three requirements any strategy must meet: load fairly shared after rebalancing; **database keeps serving reads and writes during it**; move no more data than necessary.

- **Request routing (service discovery)**: three shapes.
  1. **Any node** — client hits any node (round-robin LB); that node serves it or forwards. Cassandra and Riak, using a **gossip protocol** to spread cluster state — more complexity in the nodes, no external dependency.
  2. **Routing tier** — a partition-aware load balancer that handles no requests itself. Espresso (via Helix), MongoDB (`mongos`), Couchbase (`moxi`).
  3. **Partition-aware client** — connects directly, no intermediary.
  - The real problem in all three: **how does the routing decision-maker learn about ownership changes?** Everyone must agree, or requests go to the wrong node. Hence ZooKeeper as the authoritative partition→node map, with subscribers notified on change (HBase, SolrCloud, Kafka, Espresso).

## Key Concepts
- **Partition** = shard (MongoDB, Elasticsearch, SolrCloud), region (HBase), tablet (Bigtable), vnode (Cassandra, Riak), vBucket (Couchbase). **Nothing to do with network partitions/netsplits.**
- **Skew / hot spot**: unfair distribution; a partition with disproportionately high load. In the extreme, 9 of 10 nodes idle.
- **Scatter/gather**: query all partitions in parallel and combine. Prone to **tail latency amplification** (Ch 1) — one slow partition slows the whole query.
- **Pre-splitting**: configuring an initial set of partitions on an empty database, so a dynamically-partitioned DB doesn't start life with a single hot partition. For key-range partitioning it requires **already knowing the key distribution**.
- **Consistent hashing**: Karger et al.'s randomly-chosen partition boundaries for CDN-style caches. *"Consistent" here has nothing to do with replica consistency or ACID consistency.* It doesn't work well for databases, is rarely used, and DB docs referring to it are often inaccurate — **just say "hash partitioning."**
- **MPP (massively parallel processing)**: analytics-oriented relational products whose optimizer breaks a join/filter/group/aggregate query into execution stages runnable in parallel across nodes — far beyond the single-key access most NoSQL stores offer.

## Mental Models
- Think of each partition as **a small database of its own** — that independence is exactly what allows scaling to many machines, and exactly why cross-partition writes are hard.
- Partitioning and replication are **orthogonal choices**: each partition has a leader on some node and followers on others, so a node is leader for some partitions and follower for others.
- Choosing between local and global secondary indexes is choosing **which operation you want to be cheap** — there is no configuration that makes both cheap.
- When a partitioning scheme "doesn't scale," look for the hot key before blaming the architecture.

## Anti-patterns
- **Random assignment of records to nodes**: distributes evenly but you can't find anything — every read becomes a query to all nodes in parallel.
- **Timestamp as the first element of a range-partitioned key**: partitions become time ranges, so **all writes land on today's partition** while the rest sit idle. Fix: prefix with something high-cardinality (sensor name), accepting that a multi-sensor time-range query now needs one range query per sensor.
- **`hash(key) mod N`**: when N changes, *most* keys move. `hash=123456` sits on node 6 with 10 nodes, node 3 with 11, node 0 with 12. Rebalancing becomes excessively expensive. Use hash **ranges**, not modulo.
- **Assuming hashing kills all hot spots**: it can't. If all reads and writes target one key — a celebrity's user ID, or the ID of the thing everyone is commenting on — the hash of identical IDs is identical, and everything lands on one partition. *Most data systems cannot automatically compensate; it is the application's responsibility.*
- **Hand-rolling a secondary index on a key-value store**: race conditions and partial write failures easily desync the index from the data. You need multi-object transactions.
- **Too few or too many fixed partitions**: too large → rebalancing and failure recovery become expensive; too small → per-partition management overhead dominates. Hard to get right when the dataset size varies a lot over time, since the number is set once at setup and effectively caps your node count.
- **Fully automatic rebalancing combined with automatic failure detection**: an overloaded node responds slowly → peers declare it dead → cluster rebalances away from it → **more load on the already-overloaded node and the network** → cascading failure. *"It can be a good thing to have a human in the loop."* Couchbase, Riak and Voldemort suggest an assignment automatically but require an admin to commit it.

## Reference Tables

| | Key-range partitioning | Hash partitioning |
|---|---|---|
| Range queries | ✅ Efficient | ❌ Scatter to all partitions |
| Load distribution | Risk of hot spots on adjacent keys | Even, unless a single key is hot |
| Boundaries | Must adapt to the data (manual or automatic) | Evenly spaced or pseudorandom |
| Typical rebalancing | Dynamic split/merge | Fixed partition count, or dynamic |
| Users | Bigtable, HBase, RethinkDB, MongoDB <2.4 | Riak, Couchbase, Voldemort, Cassandra (first key component) |

| | Document-partitioned (local) | Term-partitioned (global) |
|---|---|---|
| Write | One partition | Many index partitions |
| Read | **Scatter/gather** across all | Single partition |
| Consistency | Naturally consistent with the data | Usually **asynchronous** (would otherwise need a distributed transaction) |
| Partition the index by | Document ID | The term itself (range scans on numeric terms) or a hash of the term (even load) |

| Rebalancing strategy | # partitions | Partition size | Used by |
|---|---|---|---|
| Fixed number | Constant | Grows with dataset | Riak, Elasticsearch, Couchbase, Voldemort |
| Dynamic split/merge | Grows with dataset | Bounded by config | HBase, RethinkDB, MongoDB ≥2.4 |
| Proportional to nodes | Grows with node count | Fairly stable | Cassandra, Ketama |

## Worked Example — the celebrity hot key, and what fixing it actually costs

A social site partitions by hash of user ID. Normally fine. Then a celebrity with millions of followers posts, and every write goes to the key for that user ID (or that post ID). Hashing does nothing — `hash(X) == hash(X)`.

**The fix**: append a two-digit random number to the hot key. Writes now spread across **100 distinct keys**, which hash to different partitions.

**What you just bought yourself:**
1. Every **read** of that entity must now read all 100 keys and combine them — read cost ×100.
2. You must **track which keys are split**. Appending a random suffix to *every* key would impose this overhead on the vast majority of keys that have low write throughput and don't need it.
3. So you need a mechanism to detect hotness and to record the split factor per key — bookkeeping that lives in your application, not the database.

Kleppmann's verdict: *"Perhaps in the future, data systems will be able to automatically detect and compensate for skewed workloads; but for now, you need to think through the trade-offs for your own application."*

Compare with the **sensor-timestamp** hot spot, which has the same shape but a cleaner fix: the hotness there is *structural* (writes always target "now"), so reordering the compound key from `(timestamp)` to `(sensor_name, timestamp)` fixes it permanently — at the cost of turning one range query into N. The celebrity case has no such structural fix, because the skew is in the data, not the key layout.

## Key Takeaways
1. Partition to spread **both data and query load**; a scheme that balances one and not the other hasn't solved the problem.
2. Use hash partitioning by default; use key-range partitioning when range scans matter, and expect to design the key to avoid a monotonically-increasing prefix.
3. The compound key (hash the first component, sort by the rest) gets you most of both — it's the right default for one-to-many data like "all posts by user X in a time window."
4. Never use `hash mod N`. Assign hash **ranges** to a fixed, larger-than-node-count set of partitions, and move whole partitions.
5. Choose the secondary-index style by read/write ratio, and accept that a global index will be asynchronous unless you're willing to pay for distributed transactions.
6. Keep a human in the loop for rebalancing, or at least decouple rebalancing from automatic failure detection.
7. Route requests via an authoritative, subscribable metadata store (ZooKeeper) or gossip — the hard part is agreement, not lookup.
8. Hot single keys are an application-level problem. Splitting them is possible but costs read amplification plus bookkeeping.

## Connects To
- **Ch 3**: SSTables keeping keys sorted within a partition; concatenated/multi-column indexes; heap files and secondary index structure.
- **Ch 5**: replication of each partition; consistent-prefix-read anomalies arise precisely because partitions have no global write order.
- **Ch 7 / Ch 9**: what happens when a write to one partition succeeds and another fails — distributed transactions and consensus. ZooKeeper as a coordination service.
- **Ch 8**: network partitions (the *other* meaning), and why automatic failure detection plus automatic rebalancing is dangerous.
- **Ch 10**: parallel query execution for data warehouse workloads.
- **Ch 12**: implementing term-partitioned secondary indexes at scale.
