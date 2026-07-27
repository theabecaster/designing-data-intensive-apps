# Cheatsheet — Kleppmann's decision rules

## Decision rules

| When | Do | Because |
|---|---|---|
| Asked "does it scale?" | Name the load parameters first — and check the **distribution**, not the average | Twitter's real parameter was followers/user, not tweets/sec |
| Reporting latency | p50/p95/p99/p999, measured **client-side** | Means hide it; queueing delay dominates the tail; head-of-line blocking is invisible server-side |
| Reads ≫ writes | Move work to write time | …then handle the extreme tail of the fan-out distribution separately |
| Choosing a data model | Pick by **relationship shape** | Trees→document, many-to-many→relational, everything-relates→graph |
| "We don't need joins" | Assume it expires | Data gets more interconnected as features are added, never less |
| Write-heavy, range queries needed | LSM-tree | Sequential writes, better compression; monitor compaction lag |
| Predictable tail latency, range locks needed | B-tree | One copy of each key; locks attach to the tree |
| Key is a timestamp | Prefix it with something high-cardinality | Otherwise all writes land on today's partition |
| Sharding | Hash **ranges**, never `hash mod N` | mod N moves most keys whenever N changes |
| Adding a field to a schema | Optional or defaulted, new tag, never reuse a retired tag | Old code must ignore it; new code must read old records |
| Replication config | One sync follower, rest async | All-sync halts on any node outage; all-async loses acked writes |
| Conflict resolution | Anything but LWW | LWW silently drops acked concurrent writes — and non-concurrent ones, via clock skew |
| Ordering events across nodes | Logical clocks / version vectors | Wall clocks can't order events more precisely than network delay |
| Measuring elapsed time | Monotonic clock; never compare across machines | Time-of-day jumps backward on NTP reset |
| "Only one of X" (leader, lock, username) | Quorum **plus** a fencing token checked by the resource | A node can't trust its own judgment; pauses last minutes |
| Enforcing uniqueness | Total order broadcast, or a DB uniqueness constraint | Requires consensus; a total order alone isn't enough — you must know it's final |
| Read-modify-write | DB atomic op > explicit lock > CAS > detection | ORMs make unsafe RMW cycles easy to write and hard to test |
| Batch output to a live DB | Build immutable files, bulk-load, switch atomically | Per-record writes break the all-or-nothing guarantee |
| Same data in DB + index + cache | CDC from one system of record | Dual writes diverge permanently with no error raised |
| Stream windowing | Event time, always | Processing time invents spikes whenever consumers lag |
| Retryable operation | Client-generated request ID passed end to end | TCP dedupes one connection; transactions dedupe one DB; neither covers a retried POST |
| Constraint that can be apologized for | Write optimistically, check async | The apology workflow already exists for forklifts and strikes |
| Cross-technology write sync | Ordered log + idempotent consumers | XA amplifies failures; a log contains them |

## Trade-off matrices

**Isolation levels — what's still broken**

| | Dirty read | Read skew | Lost update | Write skew | Phantom |
|---|---|---|---|---|---|
| Read committed | ✅ | ❌ | ❌ | ❌ | ❌ |
| Snapshot isolation | ✅ | ✅ | ⚠️ varies | ❌ | ❌ |
| Serializable | ✅ | ✅ | ✅ | ✅ | ✅ |

**Serializability implementations**

| | Blocks? | Ceiling | Use when |
|---|---|---|---|
| Serial execution | n/a | 1 CPU core | Small fast txns, RAM-resident, partitionable |
| 2PL | Readers ↔ writers | Contention, deadlocks | Low contention; it's what your DB has |
| SSI | Nothing | Abort rate | Spare capacity, short read-write txns |

**Replication → linearizability**

| Single-leader | Consensus | Multi-leader | Leaderless |
|---|---|---|---|
| Maybe (if you know the leader) | Yes | No | Assume no |

## Thresholds & defaults

- **Quorum**: n odd (3 or 5), w = r = (n+1)/2. n=3,w=2,r=2 tolerates 1 failure
- **Consensus**: needs a **strict majority**; 3 nodes → 1 failure, 5 → 2
- **B-tree**: 4 KB pages, branching factor ~500, 4 levels ≈ 256 TB
- **HBase partition split**: 10 GB. **Cassandra**: 256 partitions/node
- **Kafka-style log**: 6 TB @ 150 MB/s fills in ~11 h — realistically days-to-weeks of replay
- **Google clock drift assumption**: 200 ppm → 17 s/day unsynced. **TrueTime**: ~7 ms uncertainty
- **Google preemption**: a 1-hour task has ~5% kill risk — >10× the hardware failure rate
- **Amazon**: +100 ms response time → −1% sales; they spec p999, deliberately not p9999
- **VoltDB cross-partition**: ~1,000 writes/s, and adding machines doesn't help
- **MySQL distributed transactions**: >10× slower than single-node

## Tells & smells

- Vendor won't name the workloads their product is bad at → read between the lines
- "Repeatable read" in the docs → **find out what it actually means**; Oracle, PostgreSQL, MySQL and DB2 all differ
- Code shaped `SELECT` → decide → `INSERT/UPDATE` → **write skew**, only serializable saves you
- Two systems written to by the same application → dual-write race already exists
- A second communication channel (message queue beside blob storage; a human voice) → linearizability violation you haven't noticed yet
- "Strong consistency via quorums" → not linearizable; sloppy quorums and LWW break it further
- Timeout tuned short + automatic failover + high load → cascading failure
- Averaged percentiles on a dashboard → mathematically meaningless; add histograms
- Metrics look fine but one reducer/partition is 10× slower → hot key
- Nondeterminism (hash iteration order, `rand`, clock, external fetch) in a recomputation-based engine → cascading recomputation
- Everything correct at low concurrency, wrong under load → you're relying on an isolation level you didn't check
- Nobody has restored a backup recently → you don't have backups
