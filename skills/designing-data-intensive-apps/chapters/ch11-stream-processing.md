# Chapter 11: Stream Processing

## Core Idea
Treat the **log of immutable events as the system of record and all database state as a derived, rebuildable view** — that single inversion solves keeping heterogeneous systems in sync, makes bugs recoverable by replay, and turns "batch vs streaming" into a question of window size.

## Frameworks Introduced

- **The three questions that classify any messaging system**:
  1. **What if producers outpace consumers?** Three options only: **drop messages, buffer in a queue, or apply backpressure** (flow control — blocking the producer). Unix pipes and TCP use backpressure with a small fixed buffer. If buffering, ask: does it crash when the queue exceeds memory, or spill to disk, and what does that do to performance?
  2. **What if nodes crash or go offline — are messages lost?** Durability costs disk writes and/or replication. If you can afford loss, you get higher throughput on the same hardware.
  3. **Load balancing or fan-out?** **Load balancing** delivers each message to *one* consumer (parallelize expensive processing); **fan-out** delivers each message to *all* consumers (the streaming equivalent of several batch jobs reading the same input file). They compose: groups fan out, members within a group load-balance.

- **Log-based message brokers**: the hybrid that makes streams replayable.
  - A **log** is an append-only sequence on disk; a producer appends, a consumer reads sequentially and waits at the end for more (`tail -f`). **Partitioned** for throughput; within a partition each message gets a monotonically increasing **offset**, and messages are **totally ordered — with no ordering guarantee across partitions**.
  - **The offset is the whole trick**: the broker doesn't track per-message acknowledgments, just periodically records consumer offsets — less bookkeeping, more batching and pipelining, higher throughput. *"The message broker behaves like a leader database, and the consumer like a follower"* — the offset is exactly a log sequence number.
  - **Consuming is non-destructive**, so fan-out is free, and you can rewind: *"start a copy of a consumer with yesterday's offsets and write the output to a different location… You can repeat this any number of times, varying the processing code."*
  - Operationally: a slow consumer harms **only itself**, so you can point an experimental consumer at a production log for debugging. A dead consumer costs nothing but its stored offset — unlike traditional brokers, where an abandoned queue silently accumulates messages and steals memory from live consumers.

- **Change data capture (CDC)**: make one database the leader and everything else a follower.
  - The problem it solves: replication logs were always *"an internal implementation detail of the database, not a public API,"* so for decades there was no documented way to extract the change log.
  - Two ingredients for rebuilding a derived system: an **initial snapshot** tied to a known log offset, and **log compaction** so you don't need a snapshot at all — start a new consumer at offset 0 of a compacted topic and you get *"a full copy of the database contents without having to take another snapshot."*
  - Compaction rule: keep only the most recent write per key; a tombstone removes the key. **Disk usage depends on current database contents, not on how many writes ever happened.**

- **Event sourcing** — CDC's sibling, at a different level of abstraction.
  - **CDC**: the app mutates the DB freely; changes are extracted at a low level (replication log). The app doesn't know CDC exists.
  - **Event sourcing**: the app is *built on* immutable events written to an append-only store; updates and deletes are discouraged or prohibited. Events reflect **application-level intent**, not low-level state changes.
  - Why intent matters: *"student cancelled their course enrollment"* expresses one action neutrally; *"one entry was deleted from enrollments, and one cancellation reason was added to student feedback"* bakes in assumptions about future use. Add a feature — "the place is offered to the next person on the waiting list" — and event sourcing chains the new side effect off the existing event.
  - **Compaction differs**: CDC events carry the whole new record, so later events override earlier ones. Event-sourced events don't override, so **you need the full history** — snapshots are only a read/recovery optimization.

- **Commands vs events**: the validation boundary.
  - A user request arrives as a **command**, which may still fail (integrity violation). The app validates; **if accepted, it becomes an event — durable and immutable.**
  - *"A consumer of the event stream is not allowed to reject an event"* — by the time it's seen, it's already in the log and other consumers may have seen it. **All validation must happen synchronously before the event is generated** (a serializable transaction that atomically validates and publishes), or you split it into a **tentative event plus a later confirmation event** so validation can be asynchronous.

- **State and streams as two sides of one coin** — the chapter's central metaphor.
  - *"Mutable state and an append-only log of immutable events do not contradict each other."* **Application state is the integral of the event stream over time; the change stream is the derivative of state by time.**
  - Pat Helland: *"The truth is the log. The database is a cache of a subset of the log. That cached subset happens to be the latest value of each record and index value from the log."*
  - **CQRS (command query responsibility segregation)**: derive several read-optimized views from one write-optimized log. This dissolves the normalization debate — *"the traditional approach to database and schema design is based on the fallacy that data must be written in the same form as it will be queried."* Denormalize freely in read views; the translation process keeps them consistent.
  - Practical payoff: to add a feature, build a **new view alongside the old** and run both, rather than performing a complicated schema migration; shut the old one down when done.

- **Event time vs processing time**: the source of most streaming bugs.
  - Batch jobs must use event timestamps because a job may read a year of history in minutes — and using event timestamps makes processing **deterministic**.
  - Many streaming frameworks default to the local system clock (**processing time**), which is fine only if the lag is negligible. Causes of lag: queueing, network faults, contention, **a consumer restart**, or deliberate reprocessing after a bug fix.
  - **The Star Wars analogy**: episodes were released IV, V, VI, then I, II, III, then VII. Episode number = event timestamp; viewing date = processing time. Humans cope with the discontinuity; stream algorithms must be written for it.
  - **The failure it produces**: redeploy a rate-measuring processor, it's down a minute, then it burns through the backlog — and by processing time it reports *a sudden anomalous spike* when the true request rate never changed.

- **Three timestamps for untrusted clocks** (mobile app buffering events offline for days):
  1. when the event occurred, per the **device** clock; 2. when it was sent, per the **device** clock; 3. when it was received, per the **server** clock.
  - Subtract (2) from (3) to estimate the device/server clock offset, then apply that offset to (1). Assumes network delay is negligible relative to required accuracy, and that the device's offset didn't drift in between.

- **Window types**:
  - **Tumbling** — fixed length, every event in exactly one window. Implement by rounding the timestamp down.
  - **Hopping** — fixed length but overlapping (5-minute window, 1-minute hop) for smoothing. Implement by aggregating adjacent tumbling windows.
  - **Sliding** — all events within some interval *of each other*; no fixed boundaries. Implement with a time-sorted buffer, evicting on expiry.
  - **Session** — no fixed duration; group a user's events until they're inactive for some gap.

- **The three stream joins**:
  - **Stream-stream (window join)** — both inputs are activity events; maintain indexes of recent events by join key and check the other index on each arrival. E.g. clicks joined to searches for click-through rate. *Embedding search details in the click event is not equivalent to joining* — it tells you nothing about searches where the user clicked nothing, and you need those for accurate rates.
  - **Stream-table (enrichment)** — activity events joined against a local copy of a database, kept current via **CDC on the database's changelog**. Structurally the same as a stream-stream join, except *"the table changelog stream… uses a window that reaches back to the 'beginning of time'"* with newer records overwriting older, while the stream side may keep no window at all.
  - **Table-table (materialized view maintenance)** — both inputs are changelogs; every change on one side joins the latest state of the other. Twitter timelines: the stream job maintains exactly `SELECT … FROM tweets JOIN follows … GROUP BY follower_id`. Elegantly, *"the stream of changes to the materialized join follows the product rule (u·v)′ = u′v + uv′"* — every tweet change joins current followers, every follow change joins current tweets.

- **Four routes to exactly-once (better: "effectively-once") semantics**:
  - **Microbatching** (Spark Streaming) — treat ~1-second blocks as mini batch jobs. Implicitly imposes a tumbling window by *processing* time equal to the batch size.
  - **Checkpointing** (Flink) — periodic rolling snapshots to durable storage, triggered by **barriers** in the stream; restart from the last checkpoint and discard output since. Same idea as microbatch boundaries, without forcing a window size.
  - **Atomic commit** — make outputs, state changes, downstream messages, *and the consumer offset advance* all commit together. Unlike XA, modern implementations (Google Cloud Dataflow, VoltDB, Kafka) **keep it internal** rather than spanning heterogeneous technologies, and amortize the protocol over several messages per transaction.
  - **Idempotence** — an operation you can perform repeatedly with the same effect. Setting a key is idempotent; incrementing a counter is not. **Make non-idempotent operations idempotent by storing the triggering message's offset alongside the value**, so you can tell whether an update was already applied.

## Key Concepts
- **Event**: a small, self-contained, **immutable** object describing something that happened, usually carrying a timestamp. Produced once by a **producer**, consumed by many **consumers**, grouped into a **topic**.
- **Why not poll a database?** *"The more often you poll, the lower the percentage of requests that return new events, and thus the higher the overheads."* Triggers exist but are limited and *"somewhat of an afterthought in database design."*
- **Direct messaging without a broker**: UDP multicast (financial market feeds), brokerless libraries (ZeroMQ, nanomsg), StatsD/Brubeck over UDP, webhooks. All *"generally assume that producers and consumers are constantly online"* and require the application to handle loss.
- **Log disk budget** — the back-of-the-envelope: a 6 TB drive at 150 MB/s sequential write fills in **~11 hours** at maximum rate. Real deployments never write at full rate, so a log typically buffers **days or weeks**. And *"the throughput of a log remains more or less constant"* regardless of retention, unlike memory-first brokers that get slower once they start spilling.
- **Complex event processing (CEP)**: 1990s technique; SQL-like rules describing **patterns of events**, matched by a state machine that emits a "complex event." **The relationship between queries and data is reversed**: queries are stored long-term and the data flows past them. Same inversion powers **search on streams** (Elasticsearch's *percolator*) — index the queries as well as the documents to narrow the candidate set.
- **Stream analytics**: aggregations and statistics over windows. Uses probabilistic algorithms (Bloom filters, **HyperLogLog** for cardinality, percentile estimators) for memory savings — *"there is nothing inherently approximate about stream processing, and probabilistic algorithms are merely an optimization."*
- **Slowly changing dimension (SCD)**: the data-warehouse name for time-dependent joins — give each version of the joined record (a tax rate) its own identifier and reference that from the invoice. Makes the join deterministic, **at the cost of making log compaction impossible** since all versions must be retained.
- **Excision / shunning**: Datomic's and Fossil's features for actually rewriting history, needed when privacy law or a leak requires real deletion. *"Deletion is more a matter of 'making it harder to retrieve the data' than actually 'making it impossible.'"*

## Mental Models
- **The accountant's ledger** is the oldest event-sourced system: mistakes are never erased, they're **compensated** by a further transaction, because the original may matter for auditing. If wrong figures were already published, the next period includes a correction. *"This process is entirely normal in accounting."*
- **Immutable events capture more than state.** A customer who adds an item to the cart and removes it has, from the fulfilment view, done nothing — but the fact that they *considered* it is analytically valuable, and a mutable database destroys it.
- **Message brokers vs databases**: brokers delete on delivery (unsuitable for long-term storage) and assume short queues; databases keep data until deleted and index it. Both let a client select a subset — patterns vs queries — but only the broker **notifies you when data changes**.
- Concurrency control gets easier, not harder: design each event as **a self-contained description of a user action**, and the action becomes a **single append** — trivially atomic. If event log and application state are partitioned the same way, a single-threaded consumer needs no concurrency control at all, because *"the log removes the nondeterminism of concurrency by defining a serial order of events in a partition."*

## Anti-patterns
- **Dual writes** — the chapter's headline mistake. Two clients write X=A and X=B; the database applies A then B (final: **B**), while the search index receives B then A (final: **A**). *"The two systems are now permanently inconsistent with each other, even though no error occurred"* — and without version vectors you won't even notice. Separately, one write may fail while the other succeeds, which is the atomic commit problem. The root cause: **there is no single leader** — the DB has one, the index has another, and neither follows the other. Fix: CDC, making the database the leader.
- **Load balancing plus redelivery reorders messages.** Consumer 2 crashes on m3 while consumer 1 handles m4; m3 is redelivered to consumer 1, which processes **m4, m3, m5**. Both JMS and AMQP try to preserve order, but the combination makes reordering inevitable. Avoid by using a separate queue per consumer — i.e. **not using load balancing**.
- **Log-based brokers when you need per-message parallelism**: consumer count is capped at the **number of partitions**, and one slow message **blocks the whole partition** (head-of-line blocking). For expensive-to-process messages where order doesn't matter, JMS/AMQP is the right choice.
- **Triggers for CDC**: *"fragile and have significant performance overheads."* Parse the replication log instead — though schema changes are a challenge.
- **Windowing by processing time** — produces phantom spikes and troughs whenever processing lags. Use event time.
- **Trusting the timestamp on a user-controlled device** — clocks are wrong accidentally and deliberately. Log all three timestamps and correct for the offset.
- **Assuming a window is complete when it goes quiet**: **straggler events** may be buffered on another machine behind a network fault. Either **drop them** (track the count as a metric and alert if significant) or **publish a correction** and possibly retract the earlier output.
- **Querying a remote database per event** in a stream-table join: slow and risks overloading the database — the same lesson as batch (Ch 10). Keep a local copy updated by CDC.
- **Non-deterministic joins from cross-stream ordering**: with no ordering guarantee across streams, *"you cannot rerun the same job on the same input and necessarily get the same result."* Version the joined record (SCD).
- **Assuming microbatching or checkpointing gives you exactly-once end to end**: as soon as output leaves the framework — a database write, an external message, an **email** — the framework can no longer discard it, and a restart makes the side effect happen twice.
- **Reading your own writes from a log-derived view**: consumers are asynchronous, so a user may write and then not see it. Requires synchronous view updates in one transaction, or the total-order-broadcast approach from Ch 9.
- **Assuming immutable history is always feasible**: workloads with **a high rate of updates and deletes on a small dataset** grow prohibitively large, fragment, and make compaction/GC performance operationally critical. And privacy law may require real erasure regardless.

## Reference Tables

| | AMQP/JMS-style broker | Log-based broker |
|---|---|---|
| Delivery unit | Individual message to a consumer | Whole **partition** to a consumer node |
| Tracking | Per-message acknowledgments | **Consumer offset** checkpoints |
| After processing | Message **deleted** — destructive | Log unchanged — **replayable** |
| Ordering | Broken by load balancing + redelivery | Total order **within a partition** |
| Parallelism | Per message; unlimited consumers | Capped at partition count; head-of-line blocking |
| Best for | Expensive-to-process messages, order unimportant, task queues | High throughput, fast messages, **order important**, derived data |

| | Change data capture | Event sourcing |
|---|---|---|
| Level | Low-level record changes, extracted from the DB | **Application-level intent**, written deliberately |
| App awareness | None needed | The app is built around it |
| Later events override earlier? | **Yes** — record replaced wholesale | **No** — full history needed to reconstruct |
| Log compaction | Works naturally | Not possible the same way; use snapshots as an optimization |

| Join type | Inputs | State maintained | Window |
|---|---|---|---|
| Stream-stream | Two activity streams | Recent events indexed by join key | Bounded (e.g. 1 hour) |
| Stream-table | Activity stream + DB changelog | Local DB copy via CDC | **Infinite** on the table side, none on the stream side |
| Table-table | Two DB changelogs | Both tables | Infinite both sides |

| Fault-tolerance mechanism | Guarantees | Limit |
|---|---|---|
| Microbatching | Exactly-once within the framework | Imposes a processing-time tumbling window |
| Checkpointing + barriers | Exactly-once within the framework | No window constraint, but same external-effect limit |
| Internal atomic commit | Covers state, messages, **and offsets** | Framework-internal only, not heterogeneous |
| Idempotence + offset metadata | Exactly-once cheaply | Needs replay in the **same order**, deterministic processing, no concurrent writers — and **fencing** on failover |

## Worked Example — dual writes vs CDC, and why only one of them can be right

**The setup**: an OLTP database plus a search index. Two clients concurrently update item X.

**Dual writes** — the application writes to both systems itself:

```
Client 1: DB.set(X, A)  ──┐                    Client 2: DB.set(X, B) ──┐
                          │                                            │
                    DB sees: A, then B  →  final value B               │
              Index sees: B, then A  →  final value A  ←────────────────┘
```

Nothing errored. Nobody retried. The systems are now **permanently divergent**, and without version vectors nothing detects it. And that's just the *concurrency* failure — separately, either write can fail while the other succeeds, which is the atomic-commit problem and is expensive to solve properly.

The diagnosis is structural: *"the database may have a leader and the search index may have a leader, but neither follows the other"* — this is multi-leader replication with no conflict resolution.

**CDC** — the application writes only to the database; the index consumes its changelog:

```
App ──write──► Database ──replication log──► Kafka ──► Search index
                                                  └──► Cache
                                                  └──► Data warehouse
```

*"Change data capture makes one database the leader… and turns the others into followers."* Ordering is now determined once, by the database, and a log-based broker preserves it (avoiding the redelivery-reordering problem). Every derived system is a consumer of one totally-ordered stream, so **all of them converge on the same state**.

What this buys beyond correctness:
- **Add a new derived system at any time** — start a consumer at offset 0 of the log-compacted topic and it reconstructs full database contents, no snapshot required.
- **Fix a bug by replaying** — rewind the offset, write output to a new location, compare, then cut over. The batch chapter's "human fault tolerance" now applies to streaming.
- **Multiple views from one log** — Druid ingests straight from Kafka; Kafka Connect sinks export to many databases and indexes.

The cost, stated plainly: CDC is **asynchronous**, so *"all the issues of replication lag apply"* — a user may write and then read a stale derived view. That's the trade you're making, and the fix (synchronous view updates, or total order broadcast) costs coordination.

## Key Takeaways
1. Never dual-write to two systems. Pick one system of record and derive everything else from its change stream.
2. Choose the broker by whether you need replay: log-based for derived data and ordered high-throughput streams, JMS/AMQP for task queues with expensive independent messages.
3. Offsets, not per-message acks, are what make log brokers fast, cheap to operate, and safe to attach experimental consumers to.
4. Log compaction turns a message broker into durable storage — disk cost tracks current contents, not write history.
5. Model events as **intent**, validate synchronously before the event exists, and remember consumers can never reject an event.
6. State is the integral of the event stream. Store the log durably and every view becomes reproducible; keep several read-optimized views and stop arguing about normalization.
7. Window by **event time**, log three timestamps when clocks are untrusted, and decide explicitly whether stragglers are dropped (with a metric) or corrected.
8. All three stream joins are "maintain state from one input, query it from the other" — the only difference is window length.
9. Exactly-once means *effectively-once*: microbatch or checkpoint inside the framework, and use idempotent writes keyed on message offsets for anything outside it.

## Connects To
- **Ch 3**: log-structured storage, log compaction, tombstones, Bloom filters — the same mechanisms, reused.
- **Ch 5**: replication logs *are* event streams; state machine replication; consumer offset = log sequence number; trigger-based replication and its costs; replication lag now applies to every derived system.
- **Ch 6**: partitioning the log; ordering within a partition only.
- **Ch 7**: single-threaded log consumers as actual serial execution; event design that reduces multi-object transactions to one append; MVCC as another use of immutability.
- **Ch 8**: unreliable clocks behind event-vs-processing time; fencing on stream-processor failover.
- **Ch 9**: total order broadcast as the theoretical basis; atomic commit and exactly-once processing; the tentative-then-confirm pattern.
- **Ch 10**: batch as the bounded special case; the same partitioning, mapping, and hash-join techniques; sort-merge joins are the one thing that **cannot** carry over.
- **Ch 12**: multi-partition data processing, and the privacy/deletion questions immutability raises.
