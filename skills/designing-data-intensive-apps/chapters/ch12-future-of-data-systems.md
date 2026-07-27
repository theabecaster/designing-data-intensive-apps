# Chapter 12: The Future of Data Systems

## Core Idea
Stop trying to make one database do everything and stop paying for distributed transactions: **designate a system of record, derive everything else from its ordered event log, and get correctness from end-to-end operation IDs and asynchronous constraint checking** — then take responsibility for what those systems do to people.

## Frameworks Introduced

- **Derived data vs distributed transactions**: the chapter's central comparison.
  - They achieve the same goal by different means. Distributed transactions **order writes with locks** (2PL) and ensure exactly-once with **atomic commit**. Log-based systems **order writes with a log** and ensure exactly-once with **deterministic retry and idempotence**.
  - **The one real difference**: transactions usually provide **linearizability**, hence read-your-writes; derived systems are asynchronous and don't.
  - Kleppmann's position: *"I think that XA has poor fault tolerance and performance characteristics… In the absence of widespread support for a good distributed transaction protocol, I believe that log-based derived data is the most promising approach."* But also: *"I don't think that it is productive to tell everyone 'eventual consistency is inevitable — suck it up.'"*

- **The limits of total ordering**: four situations where a single ordered log stops being feasible.
  1. Throughput exceeds one leader node → partition → **order between partitions is ambiguous**.
  2. Geographically distributed datacenters → a leader per datacenter → **undefined order across datacenters**.
  3. **Microservices** with independent durable state → no defined order between events in different services.
  4. Clients with **offline-capable local state** → clients and servers see events in different orders.
  - And: *"It is still an open research problem to design consensus algorithms that can scale beyond the throughput of a single node."*

- **The unfriend/message causality problem** — why partial ordering isn't merely theoretical.
  - Two users break up. One **unfriends** the other, then **posts a rude message** to remaining friends. If friendship status and messages live in different places, the ordering dependency is lost, and the notification service may process the message-send **before** the unfriend — and notify the ex.
  - Three partial remedies: **logical timestamps** (total order without coordination, but recipients must still handle out-of-order delivery and carry extra metadata); **logging the state the user saw before deciding**, giving it an ID that later events reference; **conflict resolution algorithms**, which help maintain state but *"do not help if actions have external side effects (such as sending a notification)."*

- **Federation vs unbundling**: two ways to compose specialized tools.
  - **Federated databases (unifying reads)** — one query interface over many storage engines (PostgreSQL foreign data wrappers, polystores). Follows the **relational tradition**: high-level language, elegant semantics, complicated implementation.
  - **Unbundled databases (unifying writes)** — reliably plug storage systems together via CDC and event logs, i.e. *"unbundling a database's index-maintenance features in a way that can synchronize writes across disparate technologies."* Follows the **Unix tradition**: small tools, uniform low-level API (pipes), composed by a higher-level language (the shell).
  - Keeping writes in sync is the harder problem, and **the asynchronous log with idempotent writes beats distributed transactions across technology boundaries** — an ordered log with idempotent consumers is *"a much simpler abstraction, and thus much more feasible to implement across heterogeneous systems."*
  - Two kinds of loose coupling this buys: **at the system level**, a slow or failed consumer is buffered and contained, whereas *"the synchronous interaction of distributed transactions tends to escalate local faults into large-scale failures"*; **at the human level**, different teams own different components behind well-defined interfaces.

- **`CREATE INDEX` as the model for everything**: scan a consistent snapshot, extract and sort the indexed values, write the index, process the backlog of writes since the snapshot, then stay current. *"This process is remarkably similar to setting up a new follower replica, and also very similar to bootstrapping change data capture."* Every `CREATE INDEX` is a **reprocessing of the existing dataset into a new derived view**.
  - The missing piece: *"we don't yet have the unbundled-database equivalent of the Unix shell."* The aspiration is literally `mysql | elasticsearch`.

- **Write path vs read path**: the framing that unifies indexes, caches, and materialized views.
  - **Write path** = the precomputed portion, done eagerly on arrival regardless of whether anyone asks (≈ **eager evaluation**). **Read path** = the portion done only on request (≈ **lazy evaluation**). The derived dataset is where they meet.
  - Therefore: *"the role of caches, indexes, and materialized views is simple: they shift the boundary between the read path and the write path."*
  - The full-text search spectrum: **no index** (grep everything — zero write work, enormous read work) → **an index** (update all terms on write, Boolean logic on read) → **precompute every possible query** (infinite time and storage) → **cache the common queries** (a materialized view). All four are legitimate points on one continuum.
  - *"Shifting the boundary… was in fact the topic of the Twitter example at the beginning of this book… After 500 pages we have come full circle!"* — including the celebrity exception, where the boundary is drawn differently per user.

- **Extending the write path to the end user**: pushing state changes all the way to the device.
  - The status quo is an artifact: a browser reads once and assumes the data is static; **RSS-style feeds are "really just a basic form of polling."** Server-sent events and WebSockets make active push possible.
  - The offline problem is already solved — *"in 'Consumer offsets' we discussed how a consumer of a log-based message broker can reconnect… The same technique works for individual users, where each device is a small subscriber to a small stream of events."*
  - Elm, and React/Flux/Redux, already manage client state by subscribing to an event stream **structured like event sourcing**. Extend that pipeline server-side and you get an **end-to-end write path**, sub-second, from one user's interaction to another user's screen.
  - The obstacle is cultural, not technical: *"the assumption of stateless clients and request/response interactions is very deeply ingrained in our databases, libraries, frameworks, and protocols."*

- **Reads are events too**: send read requests through the stream processor as well.
  - Doing so makes serving a request literally **a stream-table join** between the query stream and the database — and the read event must be routed to the partition holding the data, exactly like copartitioning inputs for a join.
  - *"A one-off read request just passes the request through the join operator and then immediately forgets it; a subscribe request is a persistent join with past and future events on the other side."*
  - Benefit: recording reads captures **causal dependencies and data provenance** — you can reconstruct what the user saw before deciding (the predicted shipping date and inventory status shown before they bought). Cost: extra storage and I/O, still an open optimization problem. But *"if you already log read requests for operational purposes… it is not such a great change to make the log the source of the requests instead."*

- **The end-to-end argument** (Saltzer, Reed, Clark, 1984): *"The function in question can completely and correctly be implemented only with the knowledge and help of the application standing at the endpoints… Therefore, providing that questioned function as a feature of the communication system itself is not possible."*
  - Applies to **duplicate suppression** (TCP dedupes within one connection; a retried HTTP POST is outside that scope), **integrity checking** (Ethernet/TCP/TLS checksums can't catch bugs at the endpoints or corruption on disk), and **encryption** (WiFi passwords, then TLS, then only end-to-end).
  - Low-level mechanisms remain useful — *"HTTP requests would often get mangled if we didn't have TCP putting the packets back in the right order"* — they just aren't sufficient.

- **Timeliness vs integrity**: the chapter's most quotable distinction.
  - **Timeliness** — users observe an up-to-date state. Violations are **temporary**; waiting and retrying fixes them. Linearizability is the strong form; read-after-write a weaker useful one.
  - **Integrity** — absence of corruption: no data loss, no contradictory or false data, derived views correctly derived. Violations are **permanent**; explicit checking and repair are required.
  - **In slogan form: "violations of timeliness are 'eventual consistency,' whereas violations of integrity are 'perpetual inconsistency.'"**
  - *"In most applications, integrity is much more important than timeliness."* A credit card statement missing a 24-hour-old transaction is normal — banks settle asynchronously. A statement whose balance doesn't equal the sum of transactions, or a charge taken from you but never paid to the merchant, is catastrophic.
  - The payoff: ACID conflates the two, but **event-based dataflow decouples them** — you get no timeliness guarantee unless you explicitly wait, but **integrity is central to streaming systems** and is achieved without distributed transactions.

- **The four mechanisms that give integrity without atomic commit**:
  1. Represent the write as **a single message**, atomically appendable (event sourcing).
  2. Derive all other state updates from it with **deterministic derivation functions** (like stored procedures).
  3. Pass a **client-generated request ID** through every level for end-to-end duplicate suppression and idempotence.
  4. Keep messages **immutable** and allow reprocessing, so bugs are recoverable.

- **Loosely interpreted constraints and the apology workflow**: the business-reality argument.
  - Two people book the same seat → apologize and ask one to choose another (**a compensating transaction**). Oversold warehouse → order more stock, apologize, offer a discount — *"exactly the same as what you'd have to do if a forklift truck ran over some of the items."* Airlines and hotels **deliberately overbook**. Overdraft → charge a fee and bound the risk with daily limits.
  - The insight: **the apology workflow already has to exist** for weather cancellations, strikes, and forklifts. So *"it might be unnecessary to require a linearizable constraint."*
  - Therefore: these applications **do require integrity** (don't lose the reservation, don't let money vanish) but **not timeliness** on constraint enforcement. Write optimistically, validate after — *"you can still ensure that the validation occurs before doing things that would be expensive to recover from, but that doesn't imply you must do the validation before you even write the data."*
  - The final framing: coordination *"reduces the number of apologies you have to make due to inconsistencies, but potentially also reduces the performance and availability of your system, and thus potentially increases the number of apologies you have to make due to outages. You cannot reduce the number of apologies to zero."*

- **Trust, but verify — a culture of verification.**
  - System models take a **binary** view of faults; reality is **probabilistic**. Data corrupts silently on disk; corruption on the network sometimes **evades TCP checksums**; **rowhammer** flips bits in healthy memory via pathological access patterns.
  - Software isn't exempt: Kleppmann has personally seen **MySQL fail to maintain a uniqueness constraint** and **PostgreSQL's serializable level exhibit write skew** — in mature, battle-tested databases. Application code will be far worse, and *"many applications don't even correctly use the features that databases offer for preserving integrity."*
  - ACID consistency *"only makes sense if you assume that the transaction is free from bugs."*
  - What mature systems do: **HDFS and S3 continually read files back, compare replicas, and move data between disks** to mitigate silent corruption. *"If you want to be sure that your data is still there, you have to actually read it and check."* Same for restoring from backups.
  - The indictment: *"the culture of ACID databases has led us toward developing applications on the basis of blindly trusting technology… and neglecting any sort of auditability."* Then weaker guarantees became the norm under NoSQL — but **the audit mechanisms were never built**, so blind trust became more dangerous.

## Key Concepts
- **Systems of record vs derived data**: one designated source of truth; everything else — indexes, caches, materialized views, ML models, statistical summaries — is derived and rebuildable.
- **The "database inside-out" approach**: unbundling by composing specialized storage and processing with application code. Kleppmann's own framing: *"calling it a 'new architecture' is too grandiose. I see it more as a design pattern."* Lineage: dataflow languages (Oz, Juttle), FRP (Elm), logic programming (Bloom).
- **Spreadsheets as the aspiration**: change one cell and everything depending on it recalculates automatically. *"Most data systems still have something to learn from the features that VisiCalc already had in 1979."* The difference: today's systems must also be fault-tolerant, scalable, durable, and integrate technologies written by different teams over time.
- **"Separation of Church and state"**: the functional-programming joke about keeping stateless application logic separate from state management. (Church = Alonzo Church, whose lambda calculus has no mutable state.)
- **Databases as passive mutable variables**: *"in most programming languages you cannot subscribe to changes in a mutable variable — you can only read it periodically."* Databases inherited that passivity; subscribing to changes is only just emerging as a feature.
- **Maintaining derived data ≠ asynchronous job execution**: derived data needs **stable ordering** (many brokers break it on redelivery; dual writes are ruled out) and **fault-tolerant delivery** (*"losing just a single message causes the derived dataset to go permanently out of sync"*). Many actor systems keep state and messages in memory and lose both on crash.
- **The lambda architecture**: append immutable events forever; run a **stream processor for a fast approximate view** and a **batch processor for a corrected exact view**. Influential for popularizing derived views over immutable events — but three practical problems: **maintaining the same logic in two frameworks**; **merging two separate outputs** (easy for a tumbling-window aggregation, hard for joins, sessionization, or non-time-series output); and **incrementalizing the batch layer** to avoid reprocessing everything, which reintroduces straggler and window-boundary problems and *"runs counter to the goal of keeping the batch layer as simple as possible."*
- **Unifying batch and streaming** needs three things: **replay of historical events through the same engine**, **exactly-once semantics**, and **windowing by event time** — because *"processing time is meaningless when reprocessing historical events."* (Apache Beam over Flink or Cloud Dataflow.)
- **Merkle trees**: trees of hashes proving a record appears in a dataset. Used by **certificate transparency** for TLS certificate validity — the non-cryptocurrency application Kleppmann finds most interesting.
- **Algorithmic prison**: being systematically excluded from jobs, air travel, insurance, rental, and financial services by automated decisions — *"such a large constraint of the individual's freedom."* Where criminal justice presumes innocence, *"automated systems can systematically and arbitrarily exclude a person from participating in society without any proof of guilt, and with little chance of appeal."*
- **Privacy is a decision right**, not secrecy: *"the freedom to choose which things to reveal to whom."* Surveillance doesn't erode privacy rights so much as **transfer them to the data collector**, who then exercises them to maximize profit.

## Mental Models
- **The schema migration on railways**: 19th-century England had competing rail gauges. The fix wasn't a shutdown — it was adding a **third rail** so both gauges ran simultaneously, then removing the old one once every train had converted. *"Derived views allow gradual evolution"* — run old and new schemas as two views onto the same data, shift a small share of users, increase it, drop the old. **Every stage is reversible**, and *"by reducing the risk of irreversible damage, you can be more confident about going ahead, and thus move faster."*
- **The dataflow currency conversion**: a microservice queries an exchange-rate service on each purchase; a dataflow system **subscribes to rate updates ahead of time** and queries a local database. *"The fastest and most reliable network request is no network request at all!"* Instead of RPC, you have a stream-table join — and it's more robust to the other service failing. (Caching in the microservice converges on the same design: you'd need to poll or subscribe, which *is* the dataflow approach.)
- **On-device state as a cache**: *"the pixels on the screen are a materialized view onto model objects in the client app; the model objects are a local replica of state in a remote datacenter."*
- **The surveillance substitution test**: replace "data" with "surveillance" and see if the phrases still sound good. *"In our surveillance-driven organization we collect real-time surveillance streams and store them in our surveillance warehouse."* Hence: *Designing Surveillance-Intensive Applications.*
- **Data as pollution** (Schneier): *"Data is the pollution problem of the information age, and protecting privacy is the environmental challenge… our grandchildren will look back at us during these early decades of the information age and judge us on how we addressed the challenge of data collection and misuse. We should try to make them proud."*

## Anti-patterns
- **"In my experience, 99% of people only need X"**: *"I think that such statements say more about the experience of the speaker than about the actual usefulness of a technology… What one person considers to be an obscure and pointless feature may well be a central requirement for someone else."*
- **Letting the application write directly to both the database and the search index** — the dual-write race, again: neither system is in charge of ordering, so they *"may make contradictory decisions and become permanently inconsistent."*
- **Distributed transactions across heterogeneous storage** as the sync mechanism: *"I think this is the wrong solution."* They work inside one system (stream processors use them for exactly-once) but *"the lack of a standardized transaction protocol makes integration much harder"* across teams and technologies.
- **Unbundling when one product already does the job**: *"if there is a single technology that does everything you need, you're most likely best off simply using that product."* Each additional system has a learning curve, config issues, and operational quirks. Building for scale you don't need is *"a form of premature optimization."* The goal of unbundling is **breadth, not depth**.
- **Treating databases as deployment environments for application code**: they fit badly with dependency and package management, version control, rolling upgrades, monitoring, metrics, and network calls. Mesos/YARN/Docker/Kubernetes exist and *"by focusing on doing one thing well, they are able to do it much better."*
- **`Example 12-1` — the textbook money transfer**, which is *wrong*:
  ```sql
  BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
  UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;
  COMMIT;
  ```
  If the client times out after sending `COMMIT` but before hearing back, it doesn't know whether it committed. Retry and **$22 moves instead of $11** — TCP's duplicate suppression only covers one connection, and 2PC deliberately breaks the connection/transaction mapping. *"Even though Example 12-1 is a standard example for transaction atomicity, it is actually not correct, and real banks do not work like this."*
- **Asynchronous multi-master replication under a uniqueness constraint**: different masters can concurrently accept conflicting writes. *"If you want to be able to immediately reject any writes that would violate the constraint, synchronous coordination is unavoidable."*
- **Blind trust in ACID guarantees**: *"just because an application uses a data system that provides comparatively strong safety properties… that does not mean the application is guaranteed to be free from data loss or corruption."* If your code writes wrong data, serializability won't save you.
- **Believing biased inputs can yield fair outputs**: *"it seems ridiculous to believe that an algorithm could somehow take biased data as input and produce fair and impartial output from it"* — satirized as *"machine learning is like money laundering for bias."* Predictive analytics extrapolate the past; *"if the past is discriminatory, they codify that discrimination."* And protected traits leak through proxies — **in segregated neighborhoods, a postal code or even an IP address strongly predicts race.**
- **Treating consent as settled by a privacy policy**: users don't know what data they feed in or how it's processed, *"and most privacy policies do more to obscure than to illuminate"*; **one user's data says things about non-users** who agreed to nothing; the exchange is one-way with no negotiation; and opting out isn't free when a service is *"regarded by most people as essential for basic social participation."*
- **"Data exhaust"**: framing behavioral data as worthless byproduct being usefully recycled. *"More correct would be to view it the other way round: if targeted advertising is what pays for a service, then behavioral data about people is the service's core asset,"* and the application is *"merely a means to lure users into feeding more… into the surveillance infrastructure."*
- **Collecting data on the assumption that today's political environment persists**: data is a **toxic asset** — it's sold in bankruptcy, breached, leaked by insiders, seized by governments *"by means of secret deals, coercion, legal compulsion, or simply stealing it."* *"It is poor civic hygiene to install technologies that could someday facilitate a police state."*

## Reference Tables

| | Distributed transactions | Log-based derived data |
|---|---|---|
| Ordering of writes | Locks (2PL), mutual exclusion | **An ordered log** |
| Exactly-once | Atomic commit | **Deterministic retry + idempotence** |
| Timeliness | Linearizable — read your own writes | Asynchronous by default |
| Fault behavior | **Amplifies** faults: aborts if any participant fails | **Contains** faults: the log buffers, others continue |
| Across technologies | Needs a standard protocol (XA); poorly supported | Works — a log with idempotent consumers is a simple abstraction |

| Property | Violated how | Recovery | Example |
|---|---|---|---|
| **Timeliness** | Stale read | **Wait and retry** — temporary | Yesterday's transaction missing from your statement |
| **Integrity** | Corruption, loss, contradictory data | **Explicit check and repair** — permanent | Statement balance ≠ sum of transactions |

| Position of the write/read boundary | Write cost | Read cost |
|---|---|---|
| No index (grep) | None | Scan everything |
| Index | Update all term entries | Lookup + Boolean logic |
| Cache of common queries / materialized view | Update on relevant change | Direct return |
| Precompute all queries | **Infinite** | Trivial |

| Composition approach | Unifies | Tradition | Status |
|---|---|---|---|
| **Federated database / polystore** | Reads | Relational: elegant semantics, complex implementation | Exists (PostgreSQL FDW) |
| **Unbundled database** | Writes | Unix: small tools, uniform API, shell composition | Tooling improving; **the "shell" is missing** |

## Worked Example — a cross-partition money transfer with no atomic commit

**Goal**: debit A, credit B, exactly once, with no overdraft — across three independent partitions (request ID, payer, payee).

**Traditional approach**: an atomic commit across all three, which *"essentially forces it into a total order with respect to all other transactions on any of those partitions. Since there is now cross-partition coordination, different partitions can no longer be processed independently, so throughput is likely to suffer."*

**The dataflow approach:**

1. The **client generates a unique request ID** and appends the transfer request to a log partition chosen by that ID.
2. A stream processor reads the request log and emits **two** messages: a **debit** instruction partitioned by A, and a **credit** instruction partitioned by B — **both carrying the original request ID**.
3. Downstream processors consume the credit and debit streams, **deduplicate by request ID**, and apply the balance changes.

Why step 1 exists at all: *"if the client directly sent the credit and debit instructions, it would require an atomic commit across those two partitions."* By durably logging the request as **one message first**, you get atomicity for free — **single-object writes are atomic in almost all data systems**, so the request either appears in the log or it doesn't.

Why it survives faults: if the step-2 processor crashes, it resumes from its checkpoint, **may reprocess requests, and will emit duplicate instructions** — but because it's **deterministic**, it emits *the same* instructions, and step 3 deduplicates them by the end-to-end request ID.

The overdraft check: add a stream processor **partitioned by payer account** that maintains balances and validates. Only valid transfers reach the request log in step 1.

And the SQL version of the same idea, at single-database scale:
```sql
ALTER TABLE requests ADD UNIQUE (request_id);

BEGIN TRANSACTION;
INSERT INTO requests (request_id, from_account, to_account, amount)
  VALUES ('0286FDB8-D7E1-423F-B40B-792B3608036C', 4321, 1234, 11.00);
UPDATE accounts SET balance = balance + 11.00 WHERE account_id = 1234;
UPDATE accounts SET balance = balance - 11.00 WHERE account_id = 4321;
COMMIT;
```
A retry inserts a duplicate `request_id`, violates the uniqueness constraint, and **aborts the whole transaction** — and *"relational databases can generally maintain a uniqueness constraint correctly, even at weak isolation levels,"* unlike an application-level check-then-insert. Note also that the `requests` table is **already an event log**: the balance updates are redundant and *"could be derived from the request event in a downstream consumer."*

**What was achieved**: every request applied exactly once to both accounts, in the presence of faults, **without an atomic commit protocol** — by breaking one multi-partition transaction into two differently-partitioned stages joined by an end-to-end ID.

## Key Takeaways
1. Pick one system of record and derive everything else from its ordered log; never let two systems independently decide write order.
2. Prefer an asynchronous event log with idempotent consumers over distributed transactions whenever data crosses a technology boundary — it contains faults instead of amplifying them.
3. Separate **timeliness** from **integrity**. Most applications need integrity absolutely and timeliness only sometimes; conflating them under "consistency" makes you overpay for coordination.
4. Get exactly-once with an **end-to-end operation ID passed from client to storage** — not with TCP, not with transactions, not with the stream framework alone.
5. Many business constraints can be checked **after** the write, with a compensating transaction if violated — because the apology workflow already exists for forklifts and strikes.
6. Coordination-avoiding systems can run multi-datacenter, multi-leader, and asynchronously replicated while still guaranteeing integrity. Introduce synchronous coordination only where recovery is impossible.
7. Think of caches, indexes, and materialized views as one dial: how much work moves from the read path to the write path. Then consider extending that write path all the way to the user's device.
8. Reprocessing is your migration strategy and your bug-recovery strategy. Run old and new derived views side by side; every step stays reversible.
9. Audit continuously. Read your data back, restore your backups, rerun your derivations and compare — *"don't just blindly trust that it is all working."*
10. Predictive systems extrapolate the past and amplify its biases; automated decisions need accountability, explainability, and appeal. *"Data and models should be our tools, not our masters."*
11. Treat personal data as a **toxic asset**: purge what you no longer need, enforce access control cryptographically rather than by policy, and consider every future government, not just the current one.

## Connects To
- **Ch 1**: reliability, scalability, maintainability as the through-line; the Twitter fan-out example, revisited as a write-path/read-path boundary decision.
- **Ch 3**: indexes, materialized views, and data cubes as points on the write/read spectrum.
- **Ch 4**: schema evolution — reprocessing lifts you beyond "add an optional field."
- **Ch 5**: dual writes and multi-leader conflicts as the problem CDC solves; setting up new followers as the template for `CREATE INDEX`.
- **Ch 6**: partitioning as the scaling mechanism for uniqueness checks and multi-stage processing.
- **Ch 7**: weak isolation confusion as the motivation for rethinking correctness; single-object writes as the atomicity primitive.
- **Ch 8**: system models and their probabilistic reality; Byzantine faults; fencing.
- **Ch 9**: uniqueness constraints require consensus; total order broadcast as the uniqueness mechanism; the limits of total ordering.
- **Ch 10**: batch reprocessing, immutable inputs, and the Unix philosophy that unbundling inherits.
- **Ch 11**: event sourcing, CDC, log compaction, idempotence, and stream joins — the machinery this chapter assembles into an architecture.
