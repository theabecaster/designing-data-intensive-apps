# Chapter 3: Storage and Retrieval

## Core Idea
Storage engines split along two axes — **log-structured (append-only) vs update-in-place (B-tree)** for OLTP, and **row-oriented vs column-oriented** for OLAP — and knowing which one you're on tells you what your write amplification, tail latency, and scan cost will be.

## Frameworks Introduced

- **The fundamental storage trade-off**: *"well-chosen indexes speed up read queries, but every index slows down writes."*
  - When to use: every index decision.
  - How: for writes, nothing beats appending to a file. Every index must be updated on write. So databases don't index everything by default — you choose indexes from knowledge of the application's query patterns.

- **Log-structured storage (hash index → SSTable → LSM-tree)**: the append-only school.
  - When to use: write-heavy workloads; magnetic disks; when you want high sustained write throughput and good compression.
  - How, as a build-up: (1) append key→value to a log, keep an **in-memory hash map** of key → byte offset (this is Bitcask); (2) split the log into **segments**, run **compaction** (keep only the most recent value per key) and merge in the background; (3) require each segment be **sorted by key** → **SSTable**; (4) accumulate writes in an in-memory balanced tree (**memtable**), flush to SSTable when it exceeds a few MB, plus a separate unsorted **write-ahead log** so a crash doesn't lose the memtable.
  - Why sorting changes everything: merging becomes mergesort (works even when files exceed memory); the in-memory index can be **sparse** (one key per few KB) instead of holding every key; and records between sparse index entries can be **block-compressed**.

- **B-trees**: the update-in-place school, "ubiquitous" since a decade after their 1970 introduction, still the standard in nearly all relational DBs.
  - When to use: read-heavy workloads, predictable tail latency, and anywhere you want range locks attached directly to the index for transaction isolation.
  - How: fixed-size **pages** (traditionally 4 KB) matching the disk's block structure; each page holds keys plus references to child pages; **branching factor** typically several hundred. Insert into the page whose range covers the key; if full, **split into two half-full pages** and update the parent. Depth stays O(log n) — a 4-level tree of 4 KB pages with branching factor 500 stores **256 TB**.
  - Failure mode: a split writes multiple pages; crash mid-way leaves a corrupted index (orphan pages). Hence the **write-ahead log (redo log)** — every modification appended there before being applied to the tree — plus **latches** (lightweight locks) for concurrency.

- **Column-oriented storage**: the OLAP answer.
  - When to use: fact tables with 100+ columns where a typical query touches 4–5 of them and scans millions of rows.
  - How: store all values of each column together (one file per column), **with every column file in the same row order** so the *k*th entry of each file is the *k*th row. Then: compress each column (**bitmap encoding**, optionally **run-length encoded** when sparse), sort the whole table by a chosen column, and process in **vectorized** tight loops over chunks that fit in L1 cache.
  - Why it works: the OLAP bottleneck is **disk bandwidth, not seek time** — so the win comes from reading less and from feeding the CPU efficiently, not from indexes.

## Key Concepts
- **Log**: an append-only sequence of records (not application logs). Sequential writes are much faster than random ones, especially on magnetic disks.
- **Compaction**: throw away duplicate keys in the log, keep only the most recent value per key. **Tombstone**: a special deletion record so merging discards prior values.
- **Memtable / SSTable**: in-memory sorted tree; on-disk sorted immutable segment.
- **Bloom filter**: memory-efficient approximate set membership; tells you a key is *definitely not* present, saving disk reads for nonexistent keys — the fix for LSM's worst case.
- **Size-tiered vs leveled compaction**: newer/smaller SSTables merged into older/larger ones (HBase) vs key range split into levels with older data moved down (LevelDB, RocksDB). Cassandra supports both.
- **Write amplification**: one logical write causing multiple physical disk writes over the database's lifetime. Critical on SSDs (limited erase cycles) and in write-bound workloads — more disk writes means fewer writes/sec within fixed bandwidth.
- **Heap file**: rows stored in no particular order, referenced by all indexes — avoids duplicating data across secondary indexes.
- **Clustered index**: the row itself stored inside the index (InnoDB primary key always is). **Covering index**: some columns included in the index so the query is answered from the index alone.
- **Concatenated index**: fields appended into one key, e.g. `(lastname, firstname)` — a phone book. Useless for querying firstname alone.
- **OLTP vs OLAP**: small-number-of-records-by-key vs aggregate-over-many-records; seek time vs bandwidth as bottleneck.
- **Star schema / snowflake schema**: central **fact table** (one row per event, often 100+ columns, petabytes) surrounded by **dimension tables** representing the who/what/where/when/how/why. Snowflake normalizes dimensions further; star is usually preferred because analysts find it simpler.
- **Data cube / OLAP cube**: materialized grid of aggregates by dimension — precomputed, so certain queries become instant.

## Mental Models
- Think of an index as **derived data**: removable without changing database contents, affecting only performance.
- Think of an append-only log as buying **crash simplicity** — you can never end up with half-old/half-new bytes spliced together mid-record.
- Think of the LSM read path as "check memtable, then each segment newest→oldest" — which is why a **miss** is the expensive case and why Bloom filters exist.
- Think of an in-memory database's advantage as **avoiding the encoding of in-memory structures into a disk format** — *not* as avoiding disk reads. A disk-based engine with enough RAM never reads disk either, because the OS caches blocks.

## Anti-patterns
- **Hash index for range queries**: you cannot scan `kitty00000`..`kitty99999`; you'd look up each key individually. Also the whole hash map must fit in RAM (on-disk hash maps need heavy random I/O, are expensive to grow, and have fiddly collision logic).
- **Unmonitored LSM compaction under high write throughput**: disk bandwidth is shared between memtable flushes and compaction threads. If compaction can't keep up, unmerged segments accumulate until you run out of disk, and reads slow down too. SSTable engines typically **do not throttle incoming writes** — you need explicit monitoring.
- **Assuming LSM tail latency is fine because average latency is fine**: compaction can block ongoing requests; at high percentiles B-trees are more predictable.
- **Calling Cassandra/HBase "column-oriented"**: misleading. Within a column family they store all a row's columns together with a row key and don't use column compression — the Bigtable model is *mostly row-oriented*.
- **Sorting columns independently in a column store**: destroys the positional correspondence that lets you reconstruct rows. Sort whole rows, stored by column.
- **Materialized views in OLTP**: they're denormalized copies that must be updated on write — the write cost usually isn't worth it outside read-heavy warehouses.
- **Building only a data cube**: you lose the ability to ask questions along non-dimension attributes (e.g. "what share of sales came from items over $100?" when price isn't a dimension). Keep as much raw data as possible; use cubes as a boost.

## Reference Tables

| | LSM-tree | B-tree |
|---|---|---|
| Writes | Faster; sequential SSTable writes; often lower write amplification | Every write at least twice (WAL + page), whole page even for a few bytes |
| Reads | Slower — check memtable + several segments | Faster; each key in exactly one place |
| Tail latency | Can spike during compaction | More predictable |
| Disk space | Lower overhead; periodic rewrite removes fragmentation; compresses better | Fragmentation leaves unused space in pages |
| Transactions | Multiple copies of a key across segments | Key exists once → range locks attach directly to the tree |

| Property | OLTP | OLAP |
|---|---|---|
| Read pattern | Small number of records, by key | Aggregate over huge number of records |
| Write pattern | Random-access, low-latency, from user input | Bulk import (ETL) or event stream |
| Used by | End user via web app | Internal analyst, decision support |
| Data represents | Latest state, current point in time | History of events over time |
| Size | GB–TB | TB–PB |
| Bottleneck | Disk **seek time** | Disk **bandwidth** |

## Worked Example — the world's simplest database, and why it fails

```bash
db_set () { echo "$1,$2" >> database; }
db_get () { grep "^$1," database | sed -e "s/^$1,//" | tail -n 1; }
```

`db_set` is genuinely good: appending to a file is close to the fastest possible write, and it's exactly what real engines do internally (a log). Updates don't overwrite — old versions stay, and `tail -n 1` picks the newest.

`db_get` is the disaster: **O(n)** — double the records, double the lookup time. That single asymmetry is the whole chapter. Fixing it means adding an index, and every index you add slows `db_set` back down.

Follow the fix through: add an in-memory hash map key→byte offset (now writes stay fast, point reads are one seek, but **all keys must fit in RAM and range queries are impossible**) → sort each segment so the in-memory index can be sparse and merging is mergesort (**SSTable**) → buffer writes in a memtable with a WAL so sorting doesn't cost sequential-write performance (**LSM-tree**).

Real-world details the toy skips: binary length-prefixed format instead of CSV; **tombstones** for deletes; hash-map snapshots on disk for fast restart; **checksums** to detect records torn by a mid-append crash; a single writer thread (segments are immutable, so readers are unrestricted).

## Key Takeaways
1. Every index is a read/write trade — choose them from actual query patterns, don't index by default.
2. Append-only wins on write throughput, crash simplicity, and fragmentation; update-in-place wins on read latency predictability and lock-based transactions.
3. Sorting the segments is what turns a log into a scalable index: sparse in-memory index, block compression, mergesort merging, and range queries.
4. Bloom filters are mandatory in practice for LSM engines — the nonexistent-key lookup is the pathological path.
5. Monitor LSM compaction lag explicitly; engines usually won't backpressure writes for you.
6. For analytics, optimize for bandwidth: columnar layout, bitmap + run-length compression, sort by the most-filtered column first, vectorized execution.
7. Store the same columnar data in **several sort orders** across replicas (C-Store/Vertica) — you need the replicas anyway, so make each one serve a different query shape.
8. Writes to a column store are solved by the LSM pattern: buffer in memory, merge into column files in bulk.

## Connects To
- **Ch 2**: locality — the document-model argument, reappearing as column families and interleaved tables.
- **Ch 4**: the WAL and log segments as the encoding/durability substrate.
- **Ch 7**: B-tree range locks as the basis for transaction isolation; copy-on-write B-trees (LMDB) as the basis for snapshot isolation.
- **Ch 10**: ETL, the data warehouse, and SQL-on-Hadoop as batch processing.
- **Ch 11**: the log as an abstraction generalizes into event streams.
