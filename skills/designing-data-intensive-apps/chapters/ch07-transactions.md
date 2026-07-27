# Chapter 7: Transactions

## Core Idea
Isolation levels are a **catalogue of which race conditions you are still exposed to** — and since only serializable prevents all of them, you must either pay for serializability or know exactly which anomalies your application must handle itself.

## Frameworks Introduced

- **ACID, honestly re-read**: what each letter actually means.
  - **Atomicity** — *not* about concurrency (that's I). It's about what happens when a fault occurs partway through a series of writes: the transaction aborts and all its writes are discarded. *"Perhaps **abortability** would have been a better term."* Its value: an aborted transaction changed nothing, so **it can safely be retried**.
  - **Consistency** — an application-specific notion of invariants ("credits and debits balance"). **A property of the application, not the database.** The DB can check *some* invariants (foreign keys, uniqueness), but if you write data violating your invariants it can't stop you. Joe Hellerstein: the C was *"tossed in to make the acronym work."*
  - **Isolation** — concurrent transactions don't step on each other. Formalized as **serializability**: the result is as if they ran one at a time.
  - **Durability** — committed data survives crashes. On one node: nonvolatile storage + WAL. Replicated: copied to some number of nodes. *Perfect durability does not exist.*
  - Verdict: *"ACID has unfortunately become mostly a marketing term."* (And **BASE**'s only sensible definition is "not ACID.")

- **The anomaly ladder**: the chapter's real deliverable — what each isolation level does and doesn't stop.
  - **Dirty read** — reading another transaction's uncommitted writes. Stopped by read committed.
  - **Dirty write** — overwriting another transaction's uncommitted write. Stopped by read committed (and almost everything else).
  - **Read skew / nonrepeatable read** — seeing different parts of the DB at different points in time. Stopped by snapshot isolation.
  - **Lost update** — two read-modify-write cycles, one clobbers the other. Stopped by *some* snapshot isolation implementations, or by atomic ops / explicit locks.
  - **Write skew** — read, decide, write; the premise is no longer true at commit time. **Only serializable prevents it.**
  - **Phantom** — a write in one transaction changes the result of another's search query. Snapshot isolation handles phantoms in read-only queries; phantoms causing write skew need index-range locks or SSI.

- **Snapshot isolation via MVCC**: the implementation to actually understand.
  - Principle: **readers never block writers, and writers never block readers.** Write locks still prevent dirty writes; reads take no locks at all.
  - How: each transaction gets a monotonically increasing **txid**. Every row carries `created_by` and `deleted_by`. Deletes only *mark*; an **update is internally a delete plus a create**; a GC process reclaims rows once no transaction can see them.
  - **Visibility rules** — an object is visible iff (a) the transaction that created it had **already committed when the reader's transaction started**, and (b) it isn't marked for deletion, or the deleting transaction had not committed by then. Writes from in-progress transactions, aborted transactions, and *any later txid* are ignored.
  - Variant: read committed uses **a separate snapshot per query**; snapshot isolation uses **one snapshot for the whole transaction**.

- **The write-skew pattern**: how to recognize it in your own code.
  1. A `SELECT` checks whether some requirement holds (≥2 doctors on call / no overlapping booking / username free / balance positive).
  2. Application code branches on the result.
  3. It writes — **and that write changes the precondition of step 2**. Re-running the step-1 query afterward would give a different answer.
  - Generalization: write skew occurs when two transactions **read the same objects and then update *some* of them** — possibly different ones. When they update *the same* object, you get dirty write or lost update instead.

- **Three routes to serializability**:
  - **Actual serial execution** — one transaction at a time on one thread. Became viable ~2007 because (a) RAM got cheap enough to hold the active dataset and (b) designers realized OLTP transactions are short, while long analytic queries are read-only and can run on a snapshot outside the loop. Requires **stored procedures** (the whole transaction submitted up front) because an interactive round-trip-per-statement transaction would leave the single thread idle waiting on the network. VoltDB/H-Store, Redis, Datomic.
  - **Two-phase locking (2PL)** — the only viable option for ~30 years. Shared lock to read, exclusive to write, **held until commit or abort** (phase 1 acquire, phase 2 release). Writers block readers *and* readers block writers. Plus **predicate locks** (locking everything matching a search condition, including rows that don't exist yet) — approximated in practice by **index-range / next-key locks**.
  - **Serializable snapshot isolation (SSI)** — optimistic. Snapshot isolation plus detection of serialization conflicts at commit time. PostgreSQL ≥9.1's serializable level; FoundationDB uses a similar algorithm distributed across machines.

- **Pessimistic vs optimistic concurrency control**: the framing that explains the performance differences.
  - **Pessimistic** (2PL): if anything *might* go wrong, wait. Serial execution is pessimism taken to the extreme — effectively an exclusive lock on the whole database, compensated for by making transactions extremely fast.
  - **Optimistic** (SSI): proceed anyway; check at commit; abort and retry if isolation was violated.
  - When each wins: optimistic performs **badly under high contention** (many aborts, and retries add load when you're already near capacity), better when there's spare capacity and low contention. Contention can be reduced with **commutative** atomic operations.

- **SSI's two detection mechanisms** (both are about acting on **an outdated premise**):
  1. **Stale MVCC read** — the transaction ignored an uncommitted write per the visibility rules; at commit time, check whether any of those ignored writes have since committed. Why wait until commit rather than aborting immediately? Because a read-only transaction never needs aborting, the DB doesn't yet know whether a write is coming, and the other transaction may still abort — **avoiding unnecessary aborts preserves long-running consistent-snapshot reads.**
  2. **Write affecting a prior read** — record in the index which transactions read which key ranges; a subsequent write looks there and **acts as a tripwire, not a lock**: it notifies rather than blocks. The reader aborts only if it later tries to commit after the conflicting write committed.

## Key Concepts
- **Read uncommitted**: weaker than read committed — prevents dirty writes but not dirty reads.
- **Cursor stability**: implementing an atomic operation by taking an exclusive lock on the object at read time.
- **Compare-and-set**: update only if the value hasn't changed since you read it. ⚠️ **May be unsafe** if the DB lets the `WHERE` clause read from an old snapshot — check your database.
- **Materializing conflicts**: creating rows purely to serve as lock targets (e.g. a room×timeslot table), turning a phantom into a concrete lock conflict. *"Hard and error-prone… ugly to let a concurrency control mechanism leak into the application data model. A last resort."*
- **Deadlock**: mutual lock-wait; the DB detects it and aborts one transaction. Far more frequent under 2PL than under lock-based read committed, and each abort wastes the whole transaction's work.
- **Anti-caching**: if a serially-executed transaction needs data not in memory, abort it, fetch asynchronously while processing others, then restart.
- **"Skew" is overloaded**: hot-spot skew (Ch 6, unbalanced load) vs read skew / write skew here (timing anomaly).
- **"Consistency" is overloaded four ways**: replica consistency (Ch 5), consistent hashing (Ch 6), CAP's consistency = linearizability (Ch 9), and ACID's application invariants.

## Mental Models
- Think of a transaction as **an abstraction layer that lets the application pretend certain concurrency problems and hardware/software faults don't exist** — a large class of errors collapses into "abort, retry."
- Think of write skew as **acting on a premise that expires before you commit**. That framing tells you what SSI has to detect and why it can't be done with single-object locks.
- Both "transactions are the antithesis of scalability" and "transactions are essential for serious applications" are, in Kleppmann's words, *"pure hyperbole."*
- Nobody really knows what **repeatable read** means: Oracle calls snapshot isolation "serializable," PostgreSQL and MySQL call it "repeatable read," DB2 uses "repeatable read" for actual serializability. The SQL standard predates snapshot isolation and its definition is *"ambiguous, imprecise, and not as implementation-independent as a standard should be."*

## Anti-patterns
- **"Use an ACID database if you're handling financial data"** — misses the point. Concurrency bugs from weak isolation have caused real money loss, financial-auditor investigations, and customer data corruption — **in relational databases usually considered ACID**, because they default to weak isolation.
- **ORM frameworks that don't retry aborted transactions** (Rails ActiveRecord, Django): the exception bubbles up, user input is thrown away, user sees an error. *"This is a shame, because the whole point of aborts is to enable safe retries."*
- **Blind retry**: (a) if the transaction actually succeeded and only the ack was lost, you perform it **twice** without app-level dedup; (b) if the error is **overload**, retrying makes it worse — limit retries, use exponential backoff, treat overload errors differently; (c) retrying a **permanent** error (constraint violation) is pointless; (d) **side effects outside the database** (emails) happen even on abort; (e) if the client dies mid-retry the data is lost.
- **Read-modify-write cycles via an ORM** instead of the database's atomic operations: *"a source of subtle bugs that are difficult to find by testing."* Prefer `UPDATE counters SET value = value + 1 WHERE key='foo'`.
- **Read locks for read committed**: one long-running write transaction forces many read-only transactions to wait — a slowdown in one part of the app propagates to a completely unrelated part. Almost all DBs instead keep old+new values and hand readers the old one.
- **Assuming lost-update detection exists**: PostgreSQL repeatable read, Oracle serializable and SQL Server snapshot isolation detect lost updates automatically; **MySQL/InnoDB repeatable read does not**. (By some definitions that means MySQL doesn't provide snapshot isolation at all.)
- **Expecting `SELECT … FOR UPDATE` to fix write skew from phantoms**: if the step-1 query returns **no rows**, there is nothing to attach a lock to.
- **LWW in a replicated database** as protection against lost updates: prone to losing them, and it's the default in many systems.
- **2PL in a workload with contention**: unstable latency, terrible high percentiles. One slow transaction, or one that acquires many locks, can grind the system to a halt. Traditional DBs don't bound transaction duration, so wait times are unbounded.
- **Cross-partition transactions in a serial-execution system**: VoltDB reports ~**1,000 cross-partition writes/sec** — orders of magnitude below single-partition throughput, **and adding machines doesn't help.**

## Reference Tables

| Anomaly | Read committed | Snapshot isolation | Serializable |
|---|---|---|---|
| Dirty read | ✅ | ✅ | ✅ |
| Dirty write | ✅ | ✅ | ✅ |
| Read skew | ❌ | ✅ | ✅ |
| Lost update | ❌ | ⚠️ implementation-dependent | ✅ |
| Write skew | ❌ | ❌ | ✅ |
| Phantom (causing write skew) | ❌ | ❌ | ✅ |

| Serializability technique | Style | Blocking? | Scale limit | Best when |
|---|---|---|---|---|
| Serial execution | Extreme pessimism | n/a (one at a time) | One CPU core; partitionable if no cross-partition txns | Small fast txns, dataset fits in RAM, low write throughput |
| 2PL | Pessimistic | Readers block writers **and vice versa** | Contention → unbounded waits, deadlocks | Low contention; when you need it in MySQL/SQL Server |
| SSI | Optimistic | **Nothing blocks** — locks act as tripwires | Abort rate under high contention | Spare capacity, short read-write txns, read-heavy workloads |

| Lost-update remedy | How | Caveat |
|---|---|---|
| Atomic write operation | `SET value = value + 1` | Not everything is expressible (arbitrary text edits) |
| Explicit lock | `SELECT … FOR UPDATE` | Easy to forget one and reintroduce the race |
| Automatic detection | DB aborts the offender | Not in MySQL/InnoDB repeatable read |
| Compare-and-set | `WHERE id=… AND content='old'` | Unsafe if `WHERE` reads an old snapshot |
| Conflict resolution / CRDTs | Merge siblings; commutative ops | Required in multi-leader/leaderless, where locks and CAS don't apply |

## Worked Example — the on-call doctors, and why every remedy fails except serializability

Invariant: **at least one doctor on call per shift.** Alice and Bob are both on call for shift 1234, both feel ill, both click "go off call" at the same moment. Under snapshot isolation:

```sql
-- Alice's transaction                     -- Bob's transaction (concurrent)
BEGIN;                                     BEGIN;
SELECT COUNT(*) FROM doctors               SELECT COUNT(*) FROM doctors
  WHERE on_call = true                       WHERE on_call = true
  AND shift_id = 1234;   -- returns 2        AND shift_id = 1234;   -- returns 2
-- 2 >= 2, safe to proceed                 -- 2 >= 2, safe to proceed
UPDATE doctors SET on_call = false         UPDATE doctors SET on_call = false
  WHERE name='Alice' AND shift_id=1234;      WHERE name='Bob' AND shift_id=1234;
COMMIT;                                    COMMIT;
```
Result: **zero doctors on call.** Both snapshots were internally consistent; both decisions were correct *at the time they were made*.

Now walk the remedies:
- **Atomic single-object operation?** No — two different objects (Alice's row, Bob's row) are written.
- **Automatic lost-update detection?** No — this isn't a lost update. Write skew is **not** detected by PostgreSQL repeatable read, MySQL/InnoDB repeatable read, Oracle serializable, or SQL Server snapshot isolation.
- **A database constraint?** You'd need a constraint spanning **multiple rows**. Most databases have no built-in support; you'd need triggers or materialized views.
- **Explicit locking?** This one *does* work here, because the rows being written were returned by the step-1 query:
  ```sql
  BEGIN;
  SELECT * FROM doctors WHERE on_call = true AND shift_id = 1234 FOR UPDATE;
  UPDATE doctors SET on_call = false WHERE name = 'Alice' AND shift_id = 1234;
  COMMIT;
  ```
- **But the same fix fails on the sibling cases.** Meeting-room booking, claiming a username, and double-spending all check for the **absence** of matching rows. `SELECT FOR UPDATE` has nothing to lock — that's the **phantom**. There you need index-range locks (2PL), materialized conflicts (last resort), a unique constraint (works only for the username case), or true serializable isolation.

How **SSI** catches it without blocking anyone: both transactions read the index entry for `shift_id = 1234`, and the DB records that. When transaction 42 writes, it finds 43's read recorded there and trips the wire; 42 commits successfully (43 hadn't committed yet). When 43 tries to commit, it sees that a conflicting write from 42 **has** committed — its premise is stale — so **43 aborts and retries**, and on retry it correctly sees only one doctor on call.

## Key Takeaways
1. Don't ask "is it ACID?" — ask **which anomalies this isolation level permits**, and check your specific database's behavior, because names lie.
2. Write skew and phantoms are the anomalies people don't know they have. Learn the read-decide-write pattern and grep your codebase for it.
3. Snapshot isolation via MVCC is the right default for read-heavy work: consistent snapshots for backups, analytics, and integrity checks, with no reader/writer blocking.
4. Prefer the database's atomic operations over application read-modify-write; prefer automatic lost-update detection over remembering to lock.
5. Serializability now has an option that isn't slow: SSI gives full serializability with predictable latency, at the cost of aborts under contention.
6. Serial execution is genuinely viable — if transactions are small, the working set fits in RAM, and you can partition without cross-partition transactions.
7. Aborts are a feature; build retry logic that distinguishes transient from permanent errors, backs off under overload, and handles external side effects separately.
8. `C` is your job. The database gives you A, I and D; the invariants are yours to define and yours to preserve.

## Connects To
- **Ch 3**: the WAL behind atomicity and durability; B-tree range locks; copy-on-write B-trees (LMDB, CouchDB, Datomic) as an alternative MVCC implementation.
- **Ch 5**: why transactions exist — so applications stop reasoning about replication lag; LWW and siblings as the multi-leader/leaderless analogue of lost updates.
- **Ch 6**: cross-partition coordination as the ceiling on serial execution; secondary indexes as separate objects needing transactional updates.
- **Ch 8**: distributed-systems faults; two-phase **commit** (not to be confused with two-phase locking).
- **Ch 9**: linearizability, distributed transactions, and consensus.
- **Ch 12**: alternatives to transactions — deriving state instead of coordinating it; the end-to-end argument and transaction identifiers not bound to a TCP connection.
