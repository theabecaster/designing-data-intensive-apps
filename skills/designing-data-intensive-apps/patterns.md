# Patterns

Concrete techniques from DDIA, with when/how/trade-offs.

## Fault Injection (Chaos Monkey)
**When to use**: you have fault-tolerance machinery you can't otherwise prove works.
**How**: deliberately increase the fault rate — randomly kill processes, sever links — so the machinery is continuously exercised.
**Trade-offs**: most critical bugs are bad error handling; untested fault-tolerance code is the code that fails. Costs production risk you must bound.

## Write-Time Fan-Out (with Celebrity Exception)
**When to use**: reads vastly outnumber writes (Twitter: 300k timeline reads/s vs 4.6k posts/s).
**How**: on write, push the item into every recipient's precomputed inbox. Reads become one lookup.
**Trade-offs**: 4.6k writes/s becomes 345k/s at avg fan-out 75 — and a 30M-follower user means 30M writes from one post. Hybrid: fan out for normal users, merge celebrities at read time.

## LSM-Tree Storage (memtable → SSTable → compaction)
**When to use**: write-heavy workloads, magnetic disks, when compression and range queries both matter.
**How**: buffer writes in an in-memory sorted tree plus a WAL; flush to sorted immutable segments; merge and compact in the background; add Bloom filters for absent keys.
**Trade-offs**: higher sustained write throughput and better compression; slower reads (check several segments), unpredictable tail latency during compaction, and **no backpressure** — monitor compaction lag or the disk fills.

## Columnar Storage with Sorted Replicas
**When to use**: fact tables with 100+ columns where queries touch 4–5 and scan millions of rows.
**How**: one file per column, all in the same row order; bitmap-encode and run-length compress; sort the whole table by the most-filtered column; process vectorized in L1-cache-sized chunks.
**Trade-offs**: bandwidth-optimal for reads, hostile to updates — solve writes with the LSM pattern. Store replicas in *different* sort orders (C-Store/Vertica): you need the replicas anyway.

## Schema Evolution with Field Tags or Named Resolution
**When to use**: any rolling upgrade, i.e. always.
**How**: protobuf/Thrift — new fields get new tags and must be optional/defaulted; retired tags are never reused. Avro — writer's and reader's schemas resolved **by name**; only add or remove fields that have defaults.
**Trade-offs**: tags are free to rename but must be hand-assigned; Avro suits **generated** schemas but renames need aliases and are backward-compatible only.

## Semi-Synchronous Replication
**When to use**: you want durability guarantees without a single slow node halting all writes.
**How**: one synchronous follower, the rest async; promote an async follower if the sync one stalls.
**Trade-offs**: guarantees an up-to-date copy on at least two nodes. Fully sync is unusable; fully async means acked writes can be lost on failover.

## Logical (Row-Based) Replication Log
**When to use**: you want zero-downtime database upgrades or change data capture.
**How**: ship row-level change records instead of the storage engine's WAL.
**Trade-offs**: decoupled from storage internals, so leader and followers can run different versions — enabling upgrade-followers-then-fail-over. WAL shipping forbids this and forces downtime.

## Hot-Key Splitting
**When to use**: one key (a celebrity, a trending post) dominates a partition or reducer.
**How**: append a random 2-digit suffix, spreading writes across 100 keys. In joins: sample to find hot keys (Pig skewed join) or declare them (Crunch/Hive), send their records to random reducers, and replicate the other input to all of them.
**Trade-offs**: reads must now query and merge all 100 keys, and you must track which keys are split. Never apply it to cold keys.

## Fixed-Partition Rebalancing
**When to use**: hash-partitioned data that must survive node addition and removal.
**How**: create far more partitions than nodes (1,000 on 10); a new node steals partitions from every existing one. Keys→partitions never changes.
**Trade-offs**: simple and predictable; assign more partitions to beefier machines. But the count is fixed at setup and caps your node count — too few and rebalancing is expensive, too many and overhead dominates.

## MVCC Snapshot Isolation
**When to use**: long-running reads (backups, analytics, integrity checks) alongside fast read-write transactions.
**How**: monotonically increasing txid; rows carry `created_by`/`deleted_by`; updates are delete+create; visibility = creator committed before my transaction started, and no committed deletion before then.
**Trade-offs**: **readers never block writers, writers never block readers**. Does not prevent write skew or phantoms.

## Serializable Snapshot Isolation (SSI)
**When to use**: you need full serializability with predictable latency and mostly-short read-write transactions.
**How**: snapshot isolation plus detection of (a) stale MVCC reads that later committed, and (b) writes invalidating a recorded prior read — the index entry acts as a **tripwire, not a lock**. Abort the loser at commit.
**Trade-offs**: nothing blocks; read-only queries need no locks. Aborts spike under high contention, adding load when you're already saturated.

## Fencing Tokens
**When to use**: anything requiring "only one of X" — a leader, a lock, a lease.
**How**: the lock service returns a monotonically increasing token; every write to the protected resource carries it; **the resource rejects any token below its high-water mark**. ZooKeeper's `zxid` works.
**Trade-offs**: the only defense that assumes nothing about clocks or pauses. Requires the resource to cooperate — smuggle the token into a filename if it can't.

## Total-Order-Broadcast Uniqueness
**When to use**: usernames, seat reservations, any hard uniqueness constraint that must be decided *now*.
**How**: append a tentative claim to the log partition for that value; wait for it to be delivered back; if yours is the **first** claim, commit — else abort.
**Trade-offs**: fault-tolerant (needs only a majority) and scales by partition count. Gives linearizable *writes*; reads need `sync()`, a quorum read, or sequencing through the log.

## Immutable Inputs, Replaceable Outputs
**When to use**: every batch and stream job.
**How**: never modify input; write output to a fresh location; switch atomically; keep the previous output.
**Trade-offs**: **human fault tolerance** — deploy bad code, roll back, rerun, and the data is correct again. Databases with read-write transactions cannot do this. Costs storage and demands deterministic operators.

## Bulk-Load Instead of Direct Writes
**When to use**: a batch job's output must be served by a live database.
**How**: build immutable database files inside the job; copy them out; the server serves old files during the copy, then switches atomically — and can switch back.
**Trade-offs**: preserves the all-or-nothing guarantee. Writing per-record from the job is slow, can overwhelm the DB, and makes partial output externally visible.

## Change Data Capture as the Sync Mechanism
**When to use**: any time the same data lives in a DB, a search index, a cache, and a warehouse.
**How**: designate one system of record; parse its replication log into an ordered stream; every other system is a consumer applying changes in the same order.
**Trade-offs**: eliminates dual-write races and lets you add or rebuild a derived system by replaying from offset 0 of a compacted topic. Cost: consumers are asynchronous, so replication-lag anomalies apply.

## Idempotence via End-to-End Operation IDs
**When to use**: any retryable operation with external effects.
**How**: the **client** generates a unique request ID; pass it through every hop; enforce a uniqueness constraint on it, or store it beside the value so you can detect a replay.
**Trade-offs**: the only correct answer — TCP dedupes one connection, transactions dedupe one database, and neither covers a retried HTTP POST. Needs replay in the same order, deterministic processing, and fencing on failover.

## Two-Stage Partitioned Transaction
**When to use**: a multi-partition operation you refuse to pay atomic commit for.
**How**: log the whole request as **one message** (single-object writes are atomic everywhere); a deterministic processor derives one message per affected partition, each carrying the request ID; downstream processors deduplicate and apply.
**Trade-offs**: same correctness as 2PC without cross-partition coordination or blocking. Only integrity is guaranteed, not timeliness.

## Loose Constraints with Compensating Transactions
**When to use**: overbooking, stock levels, seat reservations — anywhere an apology is cheaper than coordination.
**How**: write optimistically, validate asynchronously, apologize and compensate on violation. Validate synchronously only before actions you can't undo.
**Trade-offs**: airlines and hotels already do this; the apology workflow exists anyway for weather and strikes. Coordination reduces inconsistency apologies but increases outage apologies — you can't reach zero.

## Continuous End-to-End Auditing
**When to use**: any system whose data matters beyond the current release.
**How**: hash the event log; rerun derivations and compare, or run a redundant derivation in parallel; read files back and compare replicas (HDFS, S3); actually restore from backups.
**Trade-offs**: mature databases still have bugs — MySQL failing a uniqueness constraint, PostgreSQL's serializable exhibiting write skew. The wider the check spans, the fewer places corruption hides. Costs I/O and engineering time; buys the confidence to move fast.
