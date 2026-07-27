# Chapter 10: Batch Processing

## Core Idea
The Unix philosophy — immutable inputs, no side effects, small composable tools over a uniform interface — scales up to thousands of machines, and it's that **immutability and side-effect freedom** (not the map/reduce API) that buys you transparent fault tolerance, safe retries, and the ability to fix a bug by rerunning the job.

## Frameworks Introduced

- **Three kinds of system**: the taxonomy the rest of the book hangs on.
  - **Services (online)** — waits for a request, responds ASAP. Measured by **response time**; availability matters.
  - **Batch (offline)** — takes a large bounded input, runs for minutes to days, produces output. Measured by **throughput**. Nobody is waiting.
  - **Stream (near-real-time / nearline)** — consumes input and produces output like batch, but operates on events **shortly after they happen** rather than on a fixed input set.

- **The Unix philosophy** (1978), which Kleppmann argues carries directly into distributed systems:
  1. **Make each program do one thing well.** To do a new job, build afresh rather than complicate old programs with new features.
  2. **Expect the output of every program to become the input to another, as yet unknown, program.** Don't clutter output; avoid columnar or binary formats; don't insist on interactive input.
  3. **Design software to be tried early**, within weeks. Don't hesitate to throw away the clumsy parts.
  4. **Use tools in preference to unskilled help**, even if you must detour to build the tools and throw them away afterward.
  - *"This sounds remarkably like the Agile and DevOps movements of today. Surprisingly little has changed in four decades."*

- **The uniform interface** — why Unix composes and almost nothing else does.
  - In Unix the interface is **a file (a file descriptor): just an ordered sequence of bytes**. The same interface represents a real file, a pipe, `stdin`/`stdout`, a device driver, a TCP socket. By convention many tools treat it as ASCII text with `\n` as the record separator — arbitrary (ASCII `0x1E` was designed for this) but **standardized, which is what matters**.
  - The other great example: **URLs and HTTP**. Before them, a reference from one BBS to another was *a phone number and modem settings* — you'd hang up, dial, and hunt manually.
  - *"You can't easily pipe the contents of your email account and your online shopping history through a custom analysis tool into a spreadsheet and post the results to a social network."* Today interoperability is the exception. Lack of it leads to **Balkanization of data**.

- **Separation of logic and wiring**: programs use `stdin`/`stdout` and don't know or care where input comes from. A form of **loose coupling / late binding / inversion of control**. Limits: multiple inputs/outputs are tricky, and you can't pipe into a network connection.

- **MapReduce as a distributed Unix pipeline**: the four steps.
  1. Read input files, break into records (the **input format parser** does this).
  2. **Mapper** — called once per record, extracts key and value, emits **any number** of pairs (including none), **keeps no state between records**.
  3. **Sort by key** — implicit; you never write it.
  4. **Reducer** — called once per key with an iterator over all values for that key.
  - Mapping to the shell example: mapper = `awk '{print $7}'`, sort = `sort`, reducer = `uniq -c`.
  - Framing: *"the role of the mapper is to prepare the data by putting it into a form suitable for sorting, and the role of the reducer is to process the data that has been sorted."*

- **Mappers "send messages" to reducers** — the mental model that explains everything else.
  - When a mapper emits a key-value pair, **the key acts like a destination address**. It isn't an IP address, but all pairs with the same key are delivered to the same place: one call to the reducer.
  - Consequence: MapReduce **separates physical network communication from application logic**, which contrasts with databases where a fetch happens *"somewhere deep inside a piece of application code."* Since the framework owns the communication, it also **shields your code from partial failures** and retries transparently.

- **The join algorithms** — the chapter's most reusable content.
  - **Sort-merge join (reduce-side)**: mappers on both inputs extract the join key; partitioning and sorting make matching records adjacent in reducer input. A **secondary sort** can guarantee the user record arrives *before* the activity events, so the reducer holds one user in a variable and streams the events. **No assumptions about input, no network requests, one record in memory.**
  - **Broadcast hash join (map-side)**: the small input fits in memory, so **every** mapper loads all of it into a hash table and scans its block of the large input. "Broadcast" = small input goes to all partitions; "hash" = hash table. Pig "replicated join," Hive "MapJoin," also Impala. Variant: keep the small side in a **read-only on-disk index** — the OS page cache makes it nearly as fast without requiring it to fit in RAM.
  - **Partitioned hash join (map-side)**: if both inputs are partitioned **the same way** (same key, same hash function, same number of partitions), do a hash join per partition — each mapper loads far less. Hive: **bucketed map joins**.
  - **Map-side merge join**: if inputs are both partitioned *and sorted* the same way, the mapper does the merge itself — size no longer matters.

- **The philosophy of batch outputs** — why immutability is the whole point.
  - Rerun as often as you like; the input is unchanged, previous output is wholly replaced, no other side effects.
  - **Human fault tolerance**: deploy buggy code, get bad output, roll back the code and rerun — output is correct again. *"Databases with read-write transactions do not have this property: if you deploy buggy code that writes bad data to the database, then rolling back the code will do nothing to fix the data."*
  - Automatic task retry is **only safe because inputs are immutable and failed-task outputs are discarded**.
  - Minimizing irreversibility lets feature development move faster.
  - The same input files can feed **monitoring jobs** that compare this run's output to the last and measure discrepancies.

- **Dataflow engines (Spark, Tez, Flink)**: fixing MapReduce's materialization.
  - They handle **an entire workflow as one job** rather than independent subjobs, modeling data flow through stages explicitly. Functions are **operators**, not strictly alternating map and reduce, connected by: repartition-and-sort (for sort-merge joins), repartition-without-sorting (for partitioned hash joins, where order is irrelevant since the hash table randomizes anyway), or broadcast to all partitions.
  - Six advantages: sorting happens **only where needed**; **no redundant map tasks** (a mapper that doesn't change partitioning folds into the preceding reducer); the scheduler sees all dependencies and can **co-locate producer and consumer** to exchange via shared memory; intermediate state can stay in memory or on local disk instead of being replicated to HDFS; **operators start as soon as their input is ready**; and JVM processes are reused rather than launched per task.
  - Because operators generalize map and reduce, **Pig/Hive/Cascading workflows switch from MapReduce to Tez or Spark by configuration change, no code edits**.

- **Fault tolerance by recomputation, and why determinism matters.**
  - Spark tracks ancestry with **RDDs**; Flink **checkpoints operator state**.
  - The hazard: if lost data has already gone downstream and the recomputation **isn't deterministic**, downstream operators face contradictions and must themselves be killed and rerun.
  - Nondeterminism creeps in easily: **hash table iteration order**, random numbers, the system clock, external data sources. Fix: seed your PRNGs, remove clock/external dependencies.
  - Recomputation isn't always right — if intermediate data is much smaller than the source, or the computation is CPU-heavy, **materializing is cheaper**.

- **The Pregel / bulk synchronous parallel model** for graphs.
  - A vertex "sends a message" to another vertex, typically along edges. Each iteration calls a function per vertex with all messages sent to it — **like a reducer, except the vertex remembers its state in memory across iterations**, so it only processes new messages, and **quiet regions of the graph do no work**.
  - Like the actor model, except **vertex state and messages are fault-tolerant and durable**, and communication proceeds in **fixed rounds** — all messages from iteration *n* are delivered in *n+1*. Actors have no such timing guarantee.
  - Fault tolerance by **checkpointing all vertex state at iteration boundaries**; roll back to the last checkpoint, or selectively recover one partition if deterministic and messages are logged.

## Key Concepts
- **HDFS**: shared-nothing (vs the shared-disk NAS/SAN approach with Fibre Channel). A daemon per machine plus a central **NameNode** tracking which blocks live where. Replication either as full copies or via **erasure coding (Reed–Solomon)** — cheaper, but **loses the data-locality advantage** because data from several machines must be combined.
- **Putting the computation near the data**: the scheduler tries to run each mapper on a machine holding a replica of its input block, saving network transfer.
- **The shuffle**: partitioning mapper output by reducer, sorting, and copying to reducers. *"A confusing term — unlike shuffling a deck of cards, there is no randomness in MapReduce."*
- **Workflow schedulers**: Oozie, Azkaban, Luigi, Airflow, Pinball — needed because Hadoop chains jobs only implicitly, by directory name. **Workflows of 50–100 MapReduce jobs are common** for recommendation systems.
- **Sessionization**: grouping all activity events for one user/session to recover the sequence of actions — for A/B testing or marketing attribution.
- **Linchpin objects / hot keys**: disproportionately active records (a celebrity's followers). One overloaded reducer stalls the whole job, because **a MapReduce job is complete only when all tasks are**.
- **Materialization**: eagerly computing and writing out an intermediate result rather than computing it on demand.
- **Data lake / enterprise data hub / the sushi principle ("raw data is better")**: dump data raw and figure out the schema later, shifting interpretation from producer to consumer. *"Simply making data available quickly — even if it is in a quirky, difficult-to-use, raw format — is often more valuable than trying to decide on the ideal data model up front."*
- **DAG confusion**: dataflow engines arrange **operators** as a directed acyclic graph, but the data is relational tuples. **Graph processing** means the *data itself* is a graph. *"Another unfortunate naming confusion!"*

## Mental Models
- Think of MapReduce as **a distributed Unix process** and HDFS as **the distributed filesystem** — with the quirk that it always runs `sort` between map and reduce.
- Think of an output-directory switch (Voldemort's bulk load) as the batch equivalent of an atomic pointer swap: **serve the old files while copying the new ones, then switch atomically — and switch back if anything is wrong, because the old files are still there and immutable.**
- The distinguishing property of batch: **the input is bounded**. It has a known fixed size, so the job knows when it's read everything and eventually completes.
- History repeats: MapReduce *"bears an uncanny resemblance to the electromechanical IBM card-sorting machines"* of the 1940s–50s, and punch-card tabulators did batch processing for the 1890 US Census.

## Anti-patterns
- **Querying a remote database once per record** in a batch job. Throughput becomes bound by round-trip time, cache effectiveness depends on data distribution, parallel queries can **overwhelm the database**, and the job becomes **nondeterministic** because the remote data may change. Copy the database into the distributed filesystem instead.
- **Writing batch output directly to a production database**, record by record: slow, can overwhelm the DB and cause operational problems elsewhere, and — crucially — it **breaks the all-or-nothing guarantee**. Partially completed jobs become externally visible, and you must reason about task attempts and speculative execution. Build the database files **inside** the job and bulk-load them (Voldemort, Terrapin, ElephantDB, HBase bulk loading).
- **Ignoring hot keys in a join**: one reducer takes far more records than the rest, and every downstream job waits for it. Remedies: Pig's **skewed join** (a sampling job finds hot keys, then sends their records to a *random* one of several reducers while replicating the other input to all of them); Crunch's **sharded join** (same, but hot keys declared explicitly); Hive's **skewed join** (hot keys declared in table metadata and stored in separate files, then handled with a map-side join); or **two-stage aggregation** (first stage partially aggregates per random reducer, second combines).
- **Nondeterministic operators in a recomputation-based engine**: causes cascading recomputation of everything downstream.
- **Assuming a distributed graph algorithm is faster**: graph partitioning is usually just by arbitrary vertex ID, so cross-machine traffic is heavy and **intermediate state (messages) is often bigger than the graph itself**. *"If your graph can fit in memory on a single computer, it's quite likely that a single-machine (maybe even single-threaded) algorithm will outperform a distributed batch process"* — and GraphChi handles graphs that fit on one machine's disks.
- **Full materialization when you don't need it** (MapReduce's core limitation): a job can't start until **every** task of the preceding job finishes, so **stragglers stall the whole workflow**; mappers are often redundant, just re-reading what a reducer wrote; and replicating temporary data across HDFS nodes is overkill.

## Reference Tables

| Join algorithm | Requires | Where the work happens | Output partitioned/sorted by |
|---|---|---|---|
| **Sort-merge** | Nothing — works on any input | Reduce side | The join key |
| **Broadcast hash** | Small side fits in memory (or a local index) | Map side, no reducers | Same as the **large** input |
| **Partitioned hash** | Both sides partitioned identically | Map side, per partition | Same as the large input |
| **Map-side merge** | Both sides partitioned **and sorted** identically | Map side | Same as the large input |

| | MPP databases | MapReduce + distributed filesystem |
|---|---|---|
| Storage | Careful up-front modeling into a proprietary format | **Any byte sequence** — records, text, images, video, sensor data, genomes |
| Processing model | Parallel SQL; monolithic and tightly integrated; great for its designed queries | **A general-purpose OS that runs arbitrary programs** |
| Schema | Schema-on-write | Schema-on-read; interpretation is the consumer's problem |
| Faults | **Abort the whole query** and retry (queries last seconds to minutes) | Retry **individual tasks**; eager to write to disk |
| Memory | Keeps as much in memory as possible (hash joins) | Assumes data won't fit anyway |
| Ecosystem | One system | HBase (OLTP) and Impala (MPP-style) coexist on the same HDFS cluster |

| Approach to intermediate state | Fault tolerance | Latency |
|---|---|---|
| MapReduce — fully materialize to HDFS | Easy: restart the task, re-read the durable input | Slow: barriers between jobs, stragglers stall everything |
| Dataflow engines — memory / local disk | Recompute from lineage (RDDs) or checkpoints | Fast: pipelined, operators start when input is ready |
| Unix pipes | None | Fully streamed through a small in-memory buffer |

## Worked Example — the same job three ways, and why the pipeline scales

**Task**: the five most-requested URLs in an nginx access log.

```bash
cat /var/log/nginx/access.log |
  awk '{print $7}' |   # extract the request URL (7th whitespace field)
  sort             |   # identical URLs become adjacent
  uniq -c          |   # collapse runs, prefix each with its count
  sort -r -n       |   # sort numerically, descending
  head -n 5
```
```
4189 /favicon.ico
3631 /2013/05/24/improving-security-of-ssh-private-keys.html
2124 /2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html
1369 /
 915 /css/typography.css
```

The Ruby equivalent keeps an **in-memory hash table** of URL → count. Equally readable; **the execution flow is completely different.**

**The working set** — the memory the job needs random access to — depends only on the **number of distinct URLs**, not on the number of log lines. A million entries for one URL still costs one URL plus a counter. If that fits in ~1 GB, the hash table wins, even on a laptop.

**When it doesn't fit**, sorting wins, because sorting can spill to disk: chunks sorted in memory, written as segment files, merged. **Mergesort's sequential access performs well on disks** — the exact principle from SSTables in Ch 3, reappearing. GNU `sort` spills automatically *and* parallelizes across cores, so the pipeline scales to datasets far larger than memory, bottlenecked only by disk read rate.

**Now scale past one machine, and the same shape becomes MapReduce**: `awk` is the mapper, `sort` is the framework's implicit shuffle-and-sort, `uniq -c` is the reducer. The second `sort -r -n` can't be part of that job — ranking requires a **second round of sorting**, hence a second MapReduce job reading the first job's output directory. That's why *"workflows consisting of 50 to 100 MapReduce jobs are common."*

Note what the pipeline gives you for free and what MapReduce reproduces deliberately: **input files are immutable**, so you can rerun with different options without damaging anything; you can **pipe any stage into `less`** to inspect it; and you can **write a stage's output to a file and restart from there** rather than rerunning everything. Those three properties are exactly what makes batch jobs debuggable at scale.

## Key Takeaways
1. Immutable inputs plus no side effects is what makes retries safe, rollbacks possible, and debugging tractable — the API is secondary.
2. Choose the join by what you know about the inputs: nothing → sort-merge; one side small → broadcast hash; both co-partitioned → partitioned hash; also co-sorted → map-side merge.
3. Never make a network request per record in a batch job — copy the remote data in, so the computation stays local and deterministic.
4. Never write batch output straight into a live database — build immutable files and bulk-load with an atomic switchover.
5. Hot keys break the "same key, same place" model. Detect them (sampling or declaration) and split them across reducers, replicating the other side.
6. Prefer dataflow engines over raw MapReduce for latency, but **keep your operators deterministic** or recomputation cascades.
7. Declarative operators let the optimizer pick the join algorithm, use columnar storage, and vectorize — while arbitrary user code keeps the flexibility MPP databases lack. Modern engines want both.
8. Don't distribute a graph algorithm that fits on one machine; message overhead often exceeds the graph itself.
9. MapReduce's design (frequent disk writes, task-level recovery) reflects Google's **preemption** environment — a 1-hour task has ~5% chance of being killed for a higher-priority job, more than an order of magnitude above hardware failure rates. Without preemption, those trade-offs make less sense.

## Connects To
- **Ch 2**: joins in the data-model sense, now implemented; MapReduce querying; graph models.
- **Ch 3**: SSTables and mergesort reappearing as the sorting strategy; star schemas (activity log = fact table, users = dimension); column-oriented storage and vectorized execution; ETL and the data warehouse.
- **Ch 4**: Avro and Parquet as structured formats that eliminate low-value parsing (`{print $7}`) and support schema evolution.
- **Ch 6**: partitioning is the basis of MapReduce parallelism; hash partitioning routes keys to reducers; hot-spot mitigation by randomization is the same trick.
- **Ch 8**: the framework hides partial failures behind its abstraction, so your code never handles them.
- **Ch 11**: stream processing — the same ideas with **unbounded** input, so the job never completes; incremental index maintenance instead of full rebuilds.
