# Chapter 5: Replication

## Core Idea
There are exactly three ways to replicate changes — **single-leader, multi-leader, leaderless** — and the choice is really a choice about *where you pay*: single-leader defers the cost to failover and replication lag, multi-leader and leaderless defer it to **conflict resolution**, which the application usually ends up owning.

## Frameworks Introduced

- **The three replication architectures**: the chapter's spine. *Almost all distributed databases use one of these three.*
  - **Single-leader** — all writes to one node; it ships a replication log to followers; reads from any replica but may be stale. Popular because it's easy to understand and **there is no conflict resolution to worry about**.
  - **Multi-leader** — several nodes accept writes and act as followers to each other. Better under datacenter outages and flaky inter-datacenter links; **you now own write conflicts**.
  - **Leaderless (Dynamo-style)** — client writes to several replicas directly and reads from several in parallel, using version numbers to sort out staleness. No failover exists because there's no leader to fail.
  - Trade-off, stated plainly: multi-leader and leaderless *"can be more robust in the presence of faulty nodes, network interruptions, and latency spikes — at the cost of being harder to reason about and providing only very weak consistency guarantees."*

- **Synchronous vs asynchronous vs semi-synchronous**: the durability/availability dial.
  - How: fully synchronous is **impractical** — any one node outage halts all writes. So in practice enable sync on *one* follower and leave the rest async (**semi-synchronous**); if the sync follower stalls, promote an async one. That guarantees an up-to-date copy on **at least two nodes**.
  - Fully async: the leader never blocks, but *"a write is not guaranteed to be durable, even if it has been confirmed to the client."* Widely used anyway, especially with many or geographically distributed followers.

- **The three replication-lag consistency guarantees**: what to ask for when eventual consistency isn't enough.
  - **Read-after-write (read-your-writes)** — users always see their *own* submissions. Makes no promise about other users' updates.
  - **Monotonic reads** — a user never sees time go backward across successive reads. Stronger than eventual consistency, weaker than strong consistency.
  - **Consistent prefix reads** — writes that happened in a given order are seen in that order. Chiefly a *partitioned*-database problem, since partitions have no global write order.

- **Quorums (w + r > n)**: the leaderless staleness dial.
  - How: n replicas per value; a write needs w acks, a read needs r responses. If **w + r > n** the read and write sets must overlap in at least one node, so at least one responder has the latest value. Reads/writes are sent to **all n in parallel**; w and r only say how many you *wait for*.
  - Common config: n odd (3 or 5), w = r = (n+1)/2. Read-heavy variant: w = n, r = 1 — fast reads, but **one failed node kills all writes**.
  - Tolerance: n=3,w=2,r=2 survives one node down; n=5,w=3,r=3 survives two.
  - Setting w + r ≤ n is a legitimate choice: more stale reads, but lower latency and higher availability under network partition.

- **The happens-before relation** — the definition of "concurrent" that actually works.
  - How: *A happens before B if B knows about A, depends on A, or builds upon A.* Exactly three possibilities for any A and B: A→B, B→A, or **concurrent (neither knows about the other)**. If one happened before the other, the later overwrites; if concurrent, you have a conflict to resolve.
  - Why physical time is the wrong test: clocks in distributed systems can't reliably tell you if two things happened at the same instant, and two operations separated by seconds are still concurrent if the network prevented either from learning about the other.

- **Version numbers / version vectors**: the algorithm that implements happens-before.
  - Single replica: server keeps a version per key, increments on write; a read returns **all non-overwritten values plus the latest version**; **a client must read before writing**; a write carries the version from its prior read *and* the merged value; the server overwrites everything at that version **or below** and keeps anything higher (those are concurrent).
  - Multiple replicas: one version number **per replica per key**, each tracking what it has seen from the others — the collection is a **version vector** (Riak: "causal context"; the refined form is the **dotted version vector**). It makes it safe to read from one replica and write back to another.
  - Note: a version vector is not quite a **vector clock** — *when comparing the state of replicas, version vectors are the right structure.*

## Key Concepts
- **Replica / leader / follower**: also master–slave, active/passive, primary/secondary, read replica, hot standby.
- **Replication log / change stream**: what the leader ships; followers apply writes **in the same order**.
- **Catch-up recovery**: a crashed follower reads its own log for the last processed transaction and requests everything since. Easy.
- **Failover**: promote a follower, reconfigure clients, repoint other followers. Hard.
- **Split brain**: two nodes both believe they're leader. Dangerous — if both accept writes with no conflict resolution, data is lost or corrupted. **Fencing / STONITH** shuts one down (badly designed, it shuts down both).
- **Eventual consistency**: coined by Terry et al., popularized by Vogels. **Not a NoSQL-only property** — async followers in a relational DB behave identically. "Eventually" is deliberately vague: *there is no limit to how far a replica can fall behind.*
- **Read repair**: a client reading in parallel spots a stale replica and writes the newer value back. Only works for **frequently read** values.
- **Anti-entropy**: background process copying missing data between replicas, in no particular order, possibly with long delay. Without it, rarely-read values have **reduced durability**.
- **Sloppy quorum / hinted handoff**: accept w writes on *any* reachable nodes, not necessarily the n home nodes; hand off later when the partition heals. *"A sloppy quorum actually isn't a quorum at all… It's only an assurance of durability."*
- **Siblings**: Riak's name for concurrent values the client must merge.
- **Tombstone**: deletion marker with a version, so a removed item doesn't reappear when siblings are unioned.
- **CRDTs / mergeable persistent data structures / operational transformation**: the three research lines on automatic conflict resolution (Riak 2.0 datatypes; Git-like three-way merge; the algorithm behind Etherpad and Google Docs).

## Mental Models
- Treat **replication topology** as a fault-tolerance decision: circular and star topologies break entirely if one node fails; all-to-all survives by routing around, but lets messages **overtake each other** and arrive out of causal order.
- Treat collaborative editing as multi-leader replication with a very small unit of change. Locking the document = single-leader with transactions; no locking = all of multi-leader's problems.
- Treat an offline-capable mobile app as **multi-leader taken to the extreme**: each device is a "datacenter" and the link between them is extremely unreliable. *"As the rich history of broken calendar sync implementations demonstrates, multi-leader replication is a tricky thing to get right."*
- The reason transactions exist: *"It would be better if application developers didn't have to worry about subtle replication issues and could just trust their databases to 'do the right thing.'"*

## Anti-patterns
- **Last write wins (LWW)**: achieves convergence **at the cost of durability** — concurrent writes all acked as successful, all but one silently discarded. It can even drop writes that *weren't* concurrent (clock skew). Cassandra's only option, optional in Riak. *The only safe way to use LWW is to write each key exactly once and treat it as immutable* — hence "use a UUID as the key."
- **Statement-based replication**: breaks on `NOW()`/`RAND()`, on autoincrement and `UPDATE … WHERE`-style order dependence, and on triggers/stored procedures with nondeterministic side effects. MySQL pre-5.1 used it; it now falls back to row-based on any nondeterminism. Safe only if transactions are forced deterministic (VoltDB).
- **WAL shipping and version upgrades**: the WAL describes *which bytes changed in which disk blocks*, coupling replication to the storage engine. If the protocol forbids a version mismatch, **you lose zero-downtime upgrades** — you can no longer upgrade followers first and fail over.
- **Automatic failover with an aggressive timeout**: a load spike or network glitch triggers an unnecessary failover, which *"is likely to make the situation worse, not better"* when the system is already struggling. Many ops teams prefer manual failover even when automation exists.
- **Failover with async replication and external coupling** — the GitHub incident: a stale MySQL follower was promoted, its autoincrement counter lagged, it **reused primary keys**, and because those keys were also in Redis, private data was disclosed to the wrong users.
- **Trusting quorums as absolute**: even with w + r > n you can read stale values — sloppy quorums break the overlap; concurrent writes have no "first"; a write concurrent with a read may land on only some replicas; a write that failed overall is **not rolled back** on replicas where it succeeded; and restoring a failed node from an old replica can silently drop the new-value count below w. *"It's wise to not take them as absolute guarantees."*
- **Union-merging shopping carts** — the Amazon bug: conflict resolution preserved additions but not removals, so **deleted items reappeared in customers' carts**. Fix: tombstones, not naive union.
- **Pretending async replication is synchronous**: *"a recipe for problems down the line."*
- **Multi-leader inside a single datacenter**: benefits rarely outweigh the complexity. Generally *"dangerous territory that should be avoided if possible"* — autoincrementing keys, triggers, and integrity constraints all interact badly, since it's a retrofitted feature in most DBs.

## Reference Tables

| Replication log method | Coupling | Cross-version upgrade | Notes |
|---|---|---|---|
| Statement-based | Low | Yes | Compact; breaks on nondeterminism |
| WAL shipping | **Tight to storage engine** | Usually **no** | PostgreSQL, Oracle |
| Logical (row-based) | Decoupled | Yes | MySQL binlog; parseable externally → **change data capture** |
| Trigger-based | Application layer | Yes | Flexible (subsets, cross-DB, custom conflict logic); higher overhead, more bug-prone |

| Multi-datacenter concern | Single-leader | Multi-leader |
|---|---|---|
| Write performance | Every write crosses the internet to the leader's DC | Processed **locally**, replicated async |
| Datacenter outage | Failover promotes a follower elsewhere | Each DC keeps operating independently |
| Inter-DC network problems | Very sensitive — writes go synchronously over that link | Tolerates interruptions |
| Write conflicts | None | **Must be resolved** |

| Anomaly | Guarantee needed | Typical fix |
|---|---|---|
| "My own edit vanished" | Read-after-write | Read user-owned data from leader; or read from leader for N min after a write; or track the client's last-write timestamp and require the replica to be at least that current |
| "The comment appeared, then disappeared" | Monotonic reads | Route each user to the **same replica**, chosen by hash of user ID |
| "The answer came before the question" | Consistent prefix reads | Keep causally-related writes in the same partition, or track causal dependencies explicitly |

## Worked Example — the shopping cart, and why "read before write" is mandatory

Two clients edit one cart on a **single** replica; the server tracks a version per key and keeps concurrent values.

| # | Action | Sent with version | Server state after |
|---|---|---|---|
| 1 | C1 adds milk | — | v1: `[milk]` |
| 2 | C2 adds eggs (unaware of milk) | — | v1: `[milk]`, v2: `[eggs]` |
| 3 | C1 sends `[milk, flour]` | v1 | v2: `[eggs]`, v3: `[milk, flour]` — v1 overwritten, v2 kept (concurrent) |
| 4 | C2 merges what it last saw (`[milk]`,`[eggs]`) + ham → `[eggs, milk, ham]` | v2 | v3: `[milk, flour]`, v4: `[eggs, milk, ham]` |
| 5 | C1 merges what it last saw (`[milk, flour]`,`[eggs]`) + bacon | v3 | v4: `[eggs, milk, ham]`, v5: `[milk, flour, eggs, bacon]` |

The rule the server applies: **overwrite everything at the supplied version or below; keep anything above** (those are concurrent). The clients are *never* fully up to date — there's always another operation in flight — yet **no writes are lost**.

Two consequences worth internalizing:
1. **A client must read before writing.** A write with no version number is concurrent with everything, so it overwrites nothing and just becomes another sibling.
2. **The server never interprets the value** — it reasons purely from version numbers, so the value can be any data structure. The cost lands on the client: it must merge siblings. Union works for an add-only cart; the moment removals exist, you need tombstones or a CRDT.

Extend to multiple replicas and one number isn't enough — you need a version number *per replica* per key, i.e. a **version vector**, which is what makes "read from replica A, write back to replica B" safe.

## Key Takeaways
1. Pick the architecture by asking who resolves conflicts: single-leader says "the database," multi-leader and leaderless say "you."
2. Never make all followers synchronous; semi-synchronous (one sync follower) is the practical durability point.
3. Async replication means acked writes can be lost on failover — decide explicitly whether that's acceptable, and never pretend otherwise.
4. Prefer logical (row-based) replication logs: they decouple from the storage engine, enable rolling DB upgrades, and give you change data capture for free.
5. If replication lag rising to minutes or hours would hurt users, you need an explicit guarantee (read-after-write, monotonic reads, consistent prefix) — implementing it in application code is possible but "complex and easy to get wrong."
6. Quorum w + r > n is a probability dial, not a guarantee; monitor staleness, and remember leaderless systems make lag much harder to measure than leader-based ones.
7. LWW loses data by design. Use it only where keys are written once, or where loss is genuinely acceptable (caching).
8. "Concurrent" means *neither operation knew about the other* — not "at the same time." Version vectors implement that test; clocks do not.

## Connects To
- **Ch 6**: partitioning — the counterpart to replication; each partition has its own leader, and consistent-prefix problems come from partition independence.
- **Ch 7**: transactions, the mechanism that lets applications stop reasoning about all of this.
- **Ch 8**: unreliable clocks and networks — why LWW timestamps and failover timeouts are so treacherous; fencing in detail.
- **Ch 9**: leader election is a **consensus** problem; linearizability and quorums.
- **Ch 11**: change data capture, built on the logical replication log.
- **Ch 12**: scalable approaches to detecting and resolving conflicts.
