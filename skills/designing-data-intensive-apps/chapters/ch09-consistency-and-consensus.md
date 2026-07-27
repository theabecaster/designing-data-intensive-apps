# Chapter 9: Consistency and Consensus

## Core Idea
A surprisingly wide range of problems — uniqueness constraints, locks, leader election, atomic commit, total order broadcast, linearizable compare-and-set — are **all the same problem, consensus**, and all of them are trivial with a single node and hard the moment that node can fail.

## Frameworks Introduced

- **Linearizability**: the illusion of a single copy.
  - Definition: make the system **appear as if there were only one copy of the data, and all operations on it atomic**. It is a **recency guarantee** — once a write completes, every subsequent read must see it.
  - The three rules, built up: (1) a read that completes before a write begins must return the old value; (2) a read that begins after a write completes must return the new value; (3) **once any one read returns the new value, all later reads (on any client) must too** — even if the write hasn't returned yet.
  - Also known as atomic consistency, strong consistency, immediate consistency, external consistency.
  - **Linearizability ≠ serializability.** Serializability is an *isolation* property over multi-object transactions; linearizability is a *recency* property over a single register. Both together = **strict serializability / strong-1SR**. 2PL and serial execution are typically linearizable; **SSI is not** — reading from a consistent snapshot means by definition not seeing more recent writes.

- **Where linearizability is genuinely required**:
  - **Locking and leader election** — all nodes must agree who holds the lock, or it's useless. ZooKeeper/etcd provide this via consensus.
  - **Uniqueness constraints** — a username, a filename, a non-negative balance, a stock level, a seat. Each is essentially a compare-and-set on a single up-to-date value everyone agrees on. *Hard* uniqueness constraints need linearizability; foreign key and attribute constraints do not.
  - **Cross-channel timing dependencies** — the subtle one. When two components communicate over **two channels**, a race exists between them. Alice's voice is a second channel alongside database replication; a message queue is a second channel alongside file storage.

- **The CAP trade-off, stated correctly**:
  - Not "pick 2 of 3." **Network partitions are a fault, not a choice** — they happen whether you like it or not. Correct phrasing: **"Consistent or Available when Partitioned."**
  - If you require linearizability, disconnected replicas must wait or return errors (unavailable). If you don't, each replica can serve independently and stay available — but non-linearizably.
  - Kleppmann's verdict: CAP considers **only one consistency model and only one fault type**, says nothing about delays or dead nodes, has contradictory definitions of "availability," *"does not help us understand systems better, so CAP is best avoided"* — of mostly historical interest, superseded by more precise results.
  - **The real reason systems drop linearizability is performance, not fault tolerance.** Even RAM on a multi-core CPU isn't linearizable (per-core caches and store buffers), and *"it makes no sense to use the CAP theorem to justify the multi-core memory consistency model."* Attiya and Welch proved the response time of linearizable reads/writes is **at least proportional to the uncertainty of network delays** — no faster algorithm exists.

- **Causality as a partial order** — the key structural insight.
  - **Linearizability = total order**: one timeline, every pair of operations comparable, **no concurrency at all**. **Causality = partial order**: operations are ordered iff causally related, and **incomparable if concurrent** — a timeline that branches and merges, *"very much like the graph of causal dependencies"* in Git.
  - **Linearizability implies causality** — that's what makes it simple and appealing, and it preserves causality across multiple channels **for free**, with no timestamp-passing.
  - The middle ground: *"causal consistency is the strongest possible consistency model that does not slow down due to network delays, and remains available in the face of network failures."* CAP does not apply to it. **Many systems that appear to need linearizability really only need causal consistency.**

- **Lamport timestamps**: a total order consistent with causality.
  - A pair **(counter, node ID)**. Compare by counter, break ties by node ID. The crucial rule: **every node and every client tracks the maximum counter it has seen and includes it on every request; a node receiving a higher maximum immediately jumps its own counter to that value.** Every causal dependency therefore raises the timestamp.
  - **Lamport timestamps ≠ version vectors.** Version vectors can tell you whether two operations are **concurrent**; Lamport timestamps always force a total order and **cannot** tell you that. Lamport timestamps are more compact.
  - **Why they still aren't enough**: a total order **only emerges after you've collected all the operations**. A node deciding *right now* whether to grant a username can't know whether another node is concurrently claiming it with a lower timestamp — checking with every node means the system halts if one is unreachable. *"You also need to know when that order is finalized."*

- **Total order broadcast (atomic broadcast)**: the abstraction that closes the gap.
  - Two safety properties: **reliable delivery** (if delivered to one node, delivered to all) and **totally ordered delivery** (same order everywhere).
  - The defining strength over timestamps: **the order is fixed at delivery time** — no node may retroactively insert a message earlier once later messages have been delivered.
  - Uses: **state machine replication** (every message = a write; all replicas apply the same writes in the same order); serializable transactions as deterministic stored procedures; **creating a log** (delivering a message = appending to the log); and a **fencing-token lock service** (position in the log is monotonically increasing — ZooKeeper's `zxid`).

- **The equivalence result** — the chapter's punchline.
  - Build **linearizable CAS from total order broadcast**: append your tentative claim to the log, wait for it to come back to you, and check whether **your message is the first** claiming that username. All nodes see the same order, so all agree on the winner.
  - Build **total order broadcast from a linearizable register**: increment-and-get for each message, attach as sequence number, deliver in order. Unlike Lamport timestamps, these sequence numbers have **no gaps** — a node holding message 6 knows to wait for 5. *That gap-free property is the key difference.*
  - Therefore: **a linearizable compare-and-set register, total order broadcast, and consensus are all equivalent.** *"This is quite a profound and surprising insight!"*
  - Caveat on reads: the log-based procedure gives linearizable **writes** but only **sequential consistency** for reads. To make reads linearizable: sequence the read through the log; or fetch the latest log position linearizably and wait to catch up (**ZooKeeper's `sync()`**, **etcd's quorum read**); or read from a synchronously-updated replica (chain replication).

- **Two-phase commit (2PC)** — atomic commit as a system of promises.
  - Phase 1: coordinator sends **prepare** to all participants. A participant replying "yes" **must have written all transaction data to disk and checked all constraints** — *"a crash, a power failure, or running out of disk space is not an acceptable excuse for refusing to commit later."* It **surrenders the right to abort** without having committed.
  - Phase 2: coordinator makes the decision and **writes it to its own disk log — the commit point** — then sends commit/abort, **retrying forever until it succeeds**.
  - **Two points of no return**: a participant's "yes," and the coordinator's written decision. *"Single-node atomic commit lumps these two events into one: writing the commit record to the transaction log."*
  - The marriage analogy: before "I do," either party may abort. After "I do," you cannot retract — and if you faint before hearing "husband and wife," you're still married; you find out by querying the minister for your transaction ID.

- **Fault-tolerant consensus**: four properties.
  - **Uniform agreement** — no two nodes decide differently. **Integrity** — no node decides twice. **Validity** — a decided value was proposed by some node (rules out "always decide null"). **Termination** — every non-crashed node eventually decides.
  - The first three are **safety**; **termination is liveness** and is what makes it fault-tolerant. Hardcode one node as dictator and you satisfy the first three — and that is exactly 2PC's failure: **2PC does not satisfy termination.**
  - Termination requires **a majority of nodes functioning**. Safety properties hold even if a majority fails — *"a large-scale outage can stop the system from being able to process requests, but it cannot corrupt the consensus system by causing it to make invalid decisions."*

- **Epoch numbering and two rounds of voting** — how consensus escapes the "to elect a leader you need a leader" circularity.
  - Consensus protocols do use a leader, but **only guarantee it's unique within an epoch** (ballot number in Paxos, view number in VSR, **term number in Raft**). Each election increments the epoch; **higher epoch wins**.
  - **Two votes**: one to elect the leader, one on each proposal. **The quorums for those two votes must overlap** — so if a proposal vote reveals no higher epoch, at least one voter also participated in the latest election, and the leader can conclude it hasn't been deposed.
  - Difference from 2PC: **the coordinator is not elected in 2PC**, and **2PC needs a "yes" from every participant**, while consensus needs only a majority. Consensus also defines a **recovery process** for nodes after a new leader is elected.

## Key Concepts
- **Eventual consistency** — better named **convergence**; a very weak guarantee that says nothing about *when*. *"Until the time of convergence, reads could return anything or nothing."*
- **Regular register**: one where reads concurrent with a write may return either value — weaker than linearizable, which forbids flip-flopping.
- **FLP result** (Fischer, Lynch, Paterson): no algorithm can always reach consensus if a node may crash — **but only in the asynchronous model with no clocks or timeouts**. Allow timeouts, or even just random numbers, and consensus becomes solvable. *"Distributed systems can usually achieve consensus in practice."*
- **In-doubt / uncertain transaction**: a participant that voted yes and lost contact with the coordinator. It cannot abort (another participant may have committed) and cannot commit (another may have aborted). **It can only wait.**
- **Three-phase commit (3PC)**: nonblocking in theory, but assumes **bounded network delay and bounded response times**. Nonblocking atomic commit requires a **perfect failure detector**, which unbounded delays make impossible. Hence 2PC persists despite its known flaw.
- **XA transactions**: X/Open eXtended Architecture (1991) — **a C API, not a network protocol** — for 2PC across heterogeneous systems (PostgreSQL, MySQL, DB2, SQL Server, Oracle; ActiveMQ, HornetQ, MSMQ, IBM MQ). The coordinator is usually **a library inside the application process**, logging to the app server's local disk.
- **Heuristic decisions**: an XA escape hatch letting a participant unilaterally resolve an in-doubt transaction. *"'Heuristic' here is a euphemism for probably breaking atomicity."* For catastrophes only.
- **Ephemeral nodes**: ZooKeeper nodes tied to a session; locks held by a session are released automatically when heartbeats stop for longer than the session timeout.
- **Membership service**: coupling failure detection with consensus so nodes **agree** on who is alive — a node may still be wrongly declared dead, but at least everyone agrees. Without agreement, even "elect the lowest-numbered live member" fails.

## Mental Models
- Ask: *"is there a second communication channel?"* If yes, you have a linearizability-shaped race whether or not you've noticed it.
- Think of the causal-order/total-order distinction as **Git history vs a single timeline**. Concurrency means the timeline branches and merges.
- Think of a leader as **"kicking the can down the road"**: a single-leader database gives linearizability without running consensus on every write, but **still needs consensus to maintain leadership and to change it** — just less often, and somewhere else.
- Three ways out when the leader dies: **wait for it** (XA/JTA — fails termination, can block forever), **manual failover** (relational DBs — "consensus by act of God," limited by human speed), or **an automatic algorithm** (use a proven one).
- Don't implement consensus yourself: *"it's hard"* — and attempts have *"a poor success record."*

## Anti-patterns
- **Assuming strict quorums (w + r > n) give linearizability.** They don't. With n=3, w=3, a write in flight: client A reads a quorum of 2 and sees the **new** value; client B, starting **after A finished**, reads a different quorum of 2 and gets the **old** value. Quorum condition satisfied, linearizability violated. Making Dynamo quorums linearizable requires **synchronous read repair** before returning (Riak declines, for performance) **and** writers reading a quorum before writing — and even then **a linearizable CAS is impossible without consensus**. Safest assumption: **leaderless Dynamo-style replication is not linearizable.**
- **LWW with time-of-day clocks** as a route to "strong consistency": almost certainly nonlinearizable, because clock timestamps can't be guaranteed consistent with event order. **Sloppy quorums ruin any chance** of it too.
- **Reading from the leader without knowing you're still the leader**: a delusional leader that keeps serving requests will violate linearizability. With async replication, failover can even **lose committed writes**, violating durability *and* linearizability.
- **Noncausal sequence number generators** — three tempting schemes that all break causality: (a) **odd/even per node** — the two counters advance at different rates, so you can't tell which came first; (b) **physical clock timestamps** — clock skew, per Figure 8-3; (c) **preallocated blocks** — an operation in the 1,001–2,000 range may causally precede one in 1–1,000.
- **Treating a total order as sufficient for a uniqueness constraint**: it settles the winner *after the fact*, but a node can't decide *now* without knowing the order is final.
- **Ignoring what an in-doubt transaction holds**: locks. Row-level exclusive locks on everything written, plus shared locks on everything read under 2PL. A coordinator that takes 20 minutes to restart holds them 20 minutes; **a lost coordinator log holds them forever**, and rebooting the database servers **won't** release them (that would break atomicity). *"This can cause large parts of your application to become unavailable."*
- **Forgetting the coordinator is a database**: it stores transaction outcomes, so it needs the same care as any critical database — yet *"many coordinator implementations are not highly available by default."* And embedding it in the app server **makes your stateless application servers stateful**, because their logs are now required for recovery.
- **Expecting XA to do everything a single database does**: it's a lowest common denominator. It **cannot detect cross-system deadlocks** and **does not work with SSI**.
- **Distributed transactions as a fault-tolerance strategy**: 2PC needs *all* participants to respond, so *"distributed transactions have a tendency of amplifying failures, which runs counter to our goal of building fault-tolerant systems."* MySQL distributed transactions are reported **>10× slower** than single-node ones, from extra `fsync`s and round trips.
- **Consensus on a flaky link**: frequent leader elections mean *"the system can end up spending more time choosing a leader than doing any useful work."* Raft has documented edge cases where **one consistently unreliable link** makes leadership bounce forever and the system never progresses.

## Reference Tables

| Replication method | Linearizable? | Why |
|---|---|---|
| Single-leader | **Potentially** | Reads from leader or sync followers — but only if you truly know who the leader is, and not if it uses snapshot isolation |
| Consensus algorithms | **Yes** | Prevent split brain and stale replicas by design (ZooKeeper, etcd) |
| Multi-leader | No | Concurrent writes on multiple nodes; conflicts are an artifact of having no single copy |
| Leaderless (Dynamo) | Probably not | Quorum races, LWW clock skew, sloppy quorums |

| Ordering mechanism | Total order? | Consistent with causality? | Detects concurrency? | Enough for a uniqueness constraint? |
|---|---|---|---|---|
| Random UUIDs | ✅ | ❌ | ❌ | ❌ |
| Physical timestamps (LWW) | ✅ | ❌ (clock skew) | ❌ | ❌ |
| Version vectors | Partial | ✅ | ✅ | ❌ |
| Lamport timestamps | ✅ | ✅ | ❌ | ❌ — order isn't final |
| **Total order broadcast** | ✅ | ✅ | ❌ | ✅ — order fixed at delivery |

| Problem | Reducible to consensus? |
|---|---|
| Linearizable compare-and-set register | ✅ |
| Atomic transaction commit | ✅ |
| Total order broadcast | ✅ |
| Locks and leases | ✅ |
| Membership / coordination service | ✅ |
| Uniqueness constraint | ✅ |
| Linearizable read-write register (no atomic ops) | ❌ — strictly easier |
| Service discovery | ❌ — DNS reads aren't linearizable and that's fine |

| ZooKeeper/Chubby feature | What it gives you |
|---|---|
| Linearizable atomic operations | CAS-based distributed locks, implemented as **leases** with expiry |
| Total ordering of operations | **Fencing tokens** (`zxid`, `cversion`) — monotonically increasing |
| Failure detection | Long-lived sessions + heartbeats; **ephemeral nodes** auto-release on timeout |
| Change notifications | Watch for another client joining or failing, without polling |

*Only the first genuinely requires consensus — it's the combination that makes ZooKeeper useful.*

## Worked Example — one username, four attempts to make it unique

**Requirement**: two users concurrently register `alice`. Exactly one must succeed, and the node must decide **now**, not later.

**Attempt 1 — a local check-then-insert.** Each node queries "is `alice` taken?", sees no, and inserts. Two accounts. This is write skew from a phantom (Ch 7) — no object exists to lock.

**Attempt 2 — Lamport timestamps.** Assign each claim a `(counter, node ID)`, and let the lower timestamp win. This *does* produce a valid total order consistent with causality. But: *"it is not sufficient when a node has just received a request from a user to create a username, and needs to decide right now."* The node doesn't know whether another node is mid-flight with a lower timestamp. To be sure, **it would have to check with every other node — and if one is unreachable, the system grinds to a halt.** Not fault-tolerant. **The total order only emerges after you've collected all the operations.**

**Attempt 3 — quorum reads and writes.** w + r > n looks like it guarantees you see the latest state. It doesn't — the Figure 9-6 race shows two overlapping quorum reads returning different values, and *"a linearizable compare-and-set operation cannot [be implemented this way], because it requires a consensus algorithm."*

**Attempt 4 — total order broadcast.** Works:
1. **Append** a tentative message to the log claiming `alice`.
2. **Wait** for your own message to be delivered back to you.
3. **Check**: scan the delivered log for messages claiming `alice`. If **the first one is yours**, commit the claim and acknowledge the client. If it's someone else's, abort.

Why this succeeds where the others failed: *"Because log entries are delivered to all nodes in the same order, if there are several concurrent writes, all nodes will agree on which one came first."* Step 2 is exactly the "knowing when the order is finalized" that Lamport timestamps couldn't give you — and it's fault-tolerant because total order broadcast only needs a **majority**, not every node.

Note what this buys and what it doesn't: linearizable **writes**, but reads from an asynchronously-updated store are still stale (sequential consistency). If you need linearizable reads too, sequence them through the log, call `sync()` first, or read from a synchronously-updated replica.

And the closing observation: implementing that log correctly *is* implementing consensus. Which is why the practical advice is to use ZooKeeper or etcd rather than build it.

## Key Takeaways
1. Linearizability is a **recency** guarantee on a single object; serializability is an **isolation** guarantee over transactions. You often need both, or neither, but never confuse them.
2. Look for **second communication channels** — message queues alongside blob storage, humans alongside databases. That's where nonlinearizability bites.
3. Drop CAP as a design tool. The real trade-off is that linearizability costs latency **all the time**, in proportion to network delay uncertainty — not just during partitions.
4. **Causal consistency is the sweet spot**: the strongest model that stays fast and available. Reach for it before reaching for linearizability.
5. Lamport timestamps give a causal total order cheaply, but cannot tell you when the order is final — so they can't implement constraints, only adjudicate them afterward.
6. Total order broadcast is the workhorse abstraction: state machine replication, serializable transactions, fencing tokens, and linearizable CAS all fall out of it.
7. 2PC gives atomicity but not termination: a crashed coordinator leaves participants in doubt **holding locks indefinitely**. Treat the coordinator as a database that must be replicated and durable.
8. Prefer database-internal distributed transactions over heterogeneous XA; prefer neither if you can derive the same consistency another way (Ch 11–12).
9. Consensus needs a majority to make progress but never violates safety. Use ZooKeeper/etcd rather than rolling your own — and remember that even a single-leader database needs consensus for its leadership.

## Connects To
- **Ch 5**: replication lag anomalies; consistent prefix reads as a causality violation; version vectors; leader election and split brain.
- **Ch 6**: partitioned databases often order **only per partition** — no cross-partition consistent snapshots or foreign keys without extra coordination; ZooKeeper for partition assignment and rebalancing.
- **Ch 7**: serializability vs linearizability; SSI's causal-dependency tracking; snapshot isolation as causal consistency; atomicity, now distributed.
- **Ch 8**: the system models, safety vs liveness, quorums, fencing tokens, process pauses, and TrueTime — all prerequisites cashed in here.
- **Ch 11**: state machine replication, logs as the core abstraction, exactly-once message processing.
- **Ch 12**: achieving correctness **without** linearizability or distributed transactions; loosely interpreted constraints; timeliness vs integrity.
