---
name: designing-data-intensive-apps
description: "Knowledge base from \"Designing Data-Intensive Applications\" by Martin Kleppmann. Use when applying Kleppmann's frameworks for replication, partitioning, transactions and isolation levels, consistency and consensus, batch and stream processing, storage engines, or data integration — studying the book, or referencing its concepts."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# Designing Data-Intensive Applications
**Author**: Martin Kleppmann | **Pages**: 613 | **Chapters**: 12 | **Generated**: 2026-07-22

## How to Use This Skill

- **Without arguments** — load the core frameworks below
- **With a topic** — ask about `write skew`, `quorums`, `event sourcing`, or anything in the Topic Index; I read the relevant chapter first
- **With a chapter** — ask for `ch07` to load that chapter in full
- **Browse** — ask "what chapters do you have?"

When you ask about something not covered below, I read the chapter file before answering.

---

## Core Frameworks & Mental Models

**The three concerns.** Every design decision reduces to **reliability** (works correctly despite faults), **scalability** (reasonable options exist for coping with growth), **maintainability** (many people can work on it productively over time). These are the axes on which real systems fail.

**Fault ≠ failure.** A fault is one component deviating from spec; a failure is the system stopping service. You cannot drive fault probability to zero, so design so faults don't become failures — then deliberately *increase* the fault rate so that machinery stays exercised.

**Name the load parameters before answering "does it scale?"** "X is scalable" is meaningless. Ask: if load grows *this* way, what are our options? And check whether the *distribution* is the real parameter — Twitter's bottleneck was the followers-per-user distribution, not the tweet rate.

**Report percentiles, measured client-side.** p50 is the typical wait; p999 is where your most valuable customers live. Means hide everything; averaging percentiles is mathematically meaningless.

**Pick the data model by relationship shape.** One-to-many trees → document. Many-to-one/many-to-many → relational. Anything relates to everything → graph. And expect data to become *more* interconnected as features accrue.

**"Schemaless" means schema-on-read.** The schema exists; the question is whether the database or your reader enforces it. Choose schema-on-read when data is genuinely heterogeneous or externally controlled.

**Every index is a read/write trade.** Well-chosen indexes speed reads; every index slows writes. Two schools: **log-structured** (append-only, compaction, high write throughput, unpredictable tail latency) and **update-in-place** (B-trees, one copy per key, predictable latency, range locks for transactions).

**Backward vs forward compatibility.** Backward = new code reads old data (usually easy). Forward = old code reads new data (harder — it must *ignore* what it doesn't understand). Rolling upgrades mean you always need both. **Data outlives code.**

**Three replication architectures, and the question is who resolves conflicts.** Single-leader: the database does (no conflicts, but failover and lag). Multi-leader and leaderless: *you* do. Never make all followers synchronous; one sync follower is the practical durability point.

**w + r > n is a probability dial, not a guarantee.** Sloppy quorums, concurrent writes, partial write failures, and node restores all break it. Monitor staleness.

**"Concurrent" means neither operation knew about the other** — not "at the same time." Version vectors implement that test; clocks do not. Last-write-wins silently discards acknowledged writes.

**Isolation levels are a catalogue of which race conditions you still have.** Dirty read → stopped by read committed. Read skew → snapshot isolation. Lost update → sometimes. **Write skew and phantoms → only serializable.** Learn the read-decide-write shape and grep your code for it.

**Snapshot isolation's mantra**: readers never block writers, writers never block readers.

**In distributed systems, suspicion, pessimism, and paranoia pay off.** Partial failure is the defining trait: nondeterministic, and you often can't tell *what* broke. A timeout tells you only that you haven't heard back — never whether the request executed.

**Your process can pause anywhere, for minutes.** GC, VM suspension, page faults, steal time. Any invariant assuming "little time passes between these two lines" is already broken.

**Truth is defined by the majority.** A node cannot trust its own judgment. Anything that must be unique needs quorum agreement **plus a fencing token enforced by the resource** — the only defense that assumes nothing about clocks or pauses.

**Linearizability is a recency guarantee on one object; serializability is an isolation guarantee over transactions.** Drop CAP as a design tool: the real cost of linearizability is latency proportional to network-delay uncertainty, paid *all the time*. **Causal consistency is the strongest model that stays fast and available** — reach for it first.

**A wide range of problems are all consensus**: linearizable compare-and-set, atomic commit, total order broadcast, locks and leases, membership, uniqueness constraints. All trivial on one node; all hard once it can fail. Use ZooKeeper/etcd rather than rolling your own.

**Immutable inputs plus no side effects** is what makes retries safe and rollbacks possible — **human fault tolerance**. Deploy bad code, roll back, rerun, and the output is correct again. Read-write databases cannot do this.

**State is the integral of the event stream; the change stream is the derivative of state.** The truth is the log; the database is a cache of the latest value of each record.

**Never dual-write to two systems.** Designate a system of record and derive everything else from its ordered change log. Two systems ordering writes independently diverge permanently, with no error raised.

**Separate timeliness from integrity.** Violations of timeliness are "eventual consistency" — temporary, fixed by waiting. Violations of integrity are "perpetual inconsistency" — permanent, requiring repair. Most applications need integrity absolutely and timeliness only sometimes.

**Correctness is end-to-end.** TCP dedupes one connection; a transaction dedupes one database; neither stops a retried HTTP POST. Pass a client-generated operation ID all the way through.

**Coordination isn't free in either direction.** It reduces apologies for inconsistency but increases apologies for outages. You can't reach zero — find the trade-off, and remember many business constraints are legitimately checked *after* the write.

**Trust, but verify.** Mature databases have bugs; disks corrupt silently; TCP checksums are evadable. Read your data back, rerun your derivations, restore your backups.

---

## Chapter Index

| # | Title | Key Frameworks |
|---|-------|----------------|
| [ch01](chapters/ch01-reliable-scalable-maintainable.md) | Reliable, Scalable, Maintainable Applications | Three concerns, fault vs failure, load parameters, percentiles, operability/simplicity/evolvability |
| [ch02](chapters/ch02-data-models-query-languages.md) | Data Models and Query Languages | Relationship-shape rule, schema-on-read vs on-write, declarative vs imperative, property graphs, Datalog |
| [ch03](chapters/ch03-storage-and-retrieval.md) | Storage and Retrieval | LSM-trees vs B-trees, SSTables, write amplification, OLTP vs OLAP, column-oriented storage, star schema |
| [ch04](chapters/ch04-encoding-and-evolution.md) | Encoding and Evolution | Backward/forward compatibility, field tags, writer's vs reader's schema, RPC's six lies, dataflow modes |
| [ch05](chapters/ch05-replication.md) | Replication | Single/multi/leaderless, sync vs async, read-after-write, monotonic reads, quorums, happens-before, version vectors |
| [ch06](chapters/ch06-partitioning.md) | Partitioning | Key-range vs hash, local vs global secondary indexes, rebalancing strategies, request routing, hot keys |
| [ch07](chapters/ch07-transactions.md) | Transactions | ACID re-read, the anomaly ladder, MVCC, write skew, 2PL, serial execution, SSI |
| [ch08](chapters/ch08-trouble-with-distributed-systems.md) | The Trouble with Distributed Systems | Partial failure, unbounded delays, clock confidence intervals, process pauses, quorum truth, fencing, system models, safety vs liveness |
| [ch09](chapters/ch09-consistency-and-consensus.md) | Consistency and Consensus | Linearizability, CAP done properly, causal partial order, Lamport timestamps, total order broadcast, 2PC, fault-tolerant consensus |
| [ch10](chapters/ch10-batch-processing.md) | Batch Processing | Unix philosophy, uniform interface, MapReduce, the four join algorithms, dataflow engines, Pregel |
| [ch11](chapters/ch11-stream-processing.md) | Stream Processing | Log-based brokers, CDC, event sourcing, state/stream duality, event vs processing time, windows, three stream joins, exactly-once |
| [ch12](chapters/ch12-future-of-data-systems.md) | The Future of Data Systems | Derived data vs distributed transactions, unbundling, write path/read path, end-to-end argument, timeliness vs integrity, ethics |

## Topic Index

- **ACID, atomicity, durability** → ch07
- **Avro, Protocol Buffers, Thrift** → ch04
- **B-trees, LSM-trees, SSTables, compaction** → ch03, ch11
- **Batch processing, MapReduce** → ch10
- **CAP theorem, linearizability** → ch09
- **Causality, happens-before, concurrency** → ch05, ch09
- **Change data capture (CDC)** → ch11, ch12
- **Clocks, NTP, TrueTime, process pauses** → ch08
- **Column-oriented storage, data warehouse, star schema** → ch03
- **Consensus, Raft, Paxos, ZooKeeper** → ch09
- **Data models: relational, document, graph** → ch02
- **Encoding, serialization, schema evolution** → ch04
- **Event sourcing, event logs, immutability** → ch11, ch12
- **Fencing tokens, leases, split brain** → ch05, ch08
- **Idempotence, exactly-once semantics** → ch11, ch12
- **Isolation levels, snapshot isolation, MVCC** → ch07
- **Joins (batch, stream, map-side, reduce-side)** → ch10, ch11
- **Log compaction, message brokers, Kafka** → ch11
- **Materialized views, caches, derived data** → ch03, ch11, ch12
- **Network faults, timeouts, unbounded delays** → ch08
- **OLTP vs OLAP** → ch03
- **Partitioning, sharding, rebalancing, hot keys** → ch06, ch10
- **Percentiles, response time, tail latency** → ch01
- **Quorums, w + r > n, read repair** → ch05
- **Replication: leader, multi-leader, leaderless** → ch05
- **Secondary indexes** → ch03, ch06
- **Serializability, 2PL, SSI, serial execution** → ch07
- **Stream processing, windows, event time** → ch11
- **Total order broadcast** → ch09
- **Two-phase commit, XA, distributed transactions** → ch09, ch12
- **Uniqueness constraints** → ch07, ch09, ch12
- **Version vectors, Lamport timestamps, LWW** → ch05, ch08, ch09
- **Write skew, phantoms, lost updates** → ch07

## Supporting Files

- [glossary.md](glossary.md) — all key terms with definitions and chapter references
- [patterns.md](patterns.md) — 20 concrete techniques with when/how/trade-offs
- [cheatsheet.md](cheatsheet.md) — decision rules, trade-off matrices, thresholds, and tells & smells

---

## Scope & Limits

Covers the book (1st edition, 2017) only. Specific product claims — which database supports what — reflect 2017 and should be re-verified; the principles and trade-offs have not dated. For implementation in your codebase, combine with project-specific tools.
