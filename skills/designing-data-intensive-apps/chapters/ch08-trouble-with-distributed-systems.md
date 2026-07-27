# Chapter 8: The Trouble with Distributed Systems

## Core Idea
A node can never know anything for sure — it can only guess from messages received or not received — so **partial failure, unbounded delays, untrustworthy clocks, and arbitrary process pauses must be design inputs**, not edge cases, and truth must come from a quorum rather than from any node's own judgment.

## Frameworks Introduced

- **Partial failure**: the defining characteristic of distributed systems.
  - A single computer is deliberately built to be **either fully functional or entirely broken** — an internal fault crashes it rather than returning a wrong result, because wrong results are confusing. Computers "hide the fuzzy physical reality… and present an idealized system model that operates with mathematical perfection."
  - Networked software loses that. Parts break unpredictably while others work fine, and **partial failures are nondeterministic** — the same operation may work, then fail, and *you may not even know whether it succeeded*.

- **The six things that can happen to a request** (and why they're indistinguishable):
  1. request lost; 2. request queued and delivered later; 3. remote node failed; 4. remote node temporarily stopped responding (GC pause) but will resume; 5. request processed but **response** lost; 6. response processed but delayed.
  - *"The only information you have is that you haven't received a response yet."* A timeout tells you nothing about whether the request was executed — and a request you gave up on **may still be delivered later**.

- **Cloud vs supercomputing philosophies**: two opposite fault strategies.
  - **HPC/supercomputer**: checkpoint to durable storage; on any node failure, **stop the entire cluster**, repair, restart from checkpoint. It escalates partial failure into total failure — *"more like a single-node computer than a distributed system."*
  - **Cloud/internet services**: commodity machines, higher failure rates, must be **online** at all times, geographically distributed over slow unreliable links. In a system with thousands of nodes, **assume something is always broken** — and if your error strategy is "give up," you'll spend most of your time recovering rather than working.

- **Timeouts: why there is no correct value.**
  - Too long → slow failure detection, users wait. Too short → **falsely declaring a live node dead**, so its in-flight action (sending an email) may be performed twice, and its load transfers to other nodes — which, if the node was merely overloaded rather than dead, **causes cascading failure** (in the extreme, all nodes declare each other dead).
  - The fantasy version: if the network guaranteed max delay *d* and nodes guaranteed handling time *r*, then **2d + r** would be a correct timeout. Real asynchronous networks have **unbounded delays** and real servers can't bound response time.
  - The practical answer: measure the round-trip-time distribution over time and across machines, then choose experimentally. Better: **continually measure response times and jitter and adjust automatically** — the **Phi Accrual failure detector** (Akka, Cassandra); TCP's retransmission timeout works similarly.

- **Why delays are variable: dynamic resource partitioning.** The chapter's deepest reframing.
  - Queueing sources: switch queues when several nodes send to one destination (overflow → dropped packets → resends); OS queueing when all CPU cores are busy; **VM pauses of tens of ms** while another VM has the core; TCP flow control queueing at the *sender*; TCP's own retransmission delay.
  - A telephone **circuit** statically reserves bandwidth end to end → **bounded delay**, but wastes capacity when idle. Packet switching shares dynamically → queueing, but maximizes utilization, which is why it wins for bursty traffic (a file transfer has no natural bandwidth number to reserve; guess low and it's slow, guess high and the circuit can't be established).
  - Conclusion: **"Variable delays in networks are not a law of nature, but simply the result of a cost/benefit trade-off."** Latency guarantees *are* achievable with static partitioning (dedicated hardware, exclusive bandwidth) — at the cost of utilization, i.e. money.

- **Monotonic vs time-of-day clocks**: use the right one.
  - **Time-of-day** (`CLOCK_REALTIME`, `System.currentTimeMillis()`): returns wall-clock time, NTP-synchronized, comparable across machines — but **may jump backward** on NTP reset and typically ignores leap seconds, making it **unsuitable for measuring elapsed time**.
  - **Monotonic** (`CLOCK_MONOTONIC`, `System.nanoTime()`): always moves forward; NTP may *slew* its rate (up to ±0.05%) but can never make it jump. Absolute value is meaningless — **never compare monotonic readings across machines**. Microsecond resolution or better.
  - Rule: durations → monotonic; points in time → time-of-day, with suspicion.

- **Clock readings have a confidence interval.**
  - Nanosecond resolution ≠ nanosecond accuracy. Quartz drift alone is several ms even with per-minute local NTP; over the public internet the floor is tens of ms, spiking past 100 ms under congestion. *"If we only know the time +/– 100 ms, the microsecond digits in the timestamp are essentially meaningless."*
  - **Most systems don't expose the uncertainty** — `clock_gettime()` won't tell you whether its interval is five milliseconds or five years. **Spanner's TrueTime** is the exception: it returns `[earliest, latest]`.
  - What TrueTime enables: if two confidence intervals **don't overlap**, the ordering is certain. Spanner therefore **deliberately waits out the length of the confidence interval before committing** a read-write transaction, so later readers' intervals can't overlap. To keep that wait short, Google puts a GPS receiver or atomic clock in every datacenter (≈7 ms uncertainty).

- **Process pauses**: your code can stop anywhere, for any length of time.
  - Causes: **stop-the-world GC pauses of several minutes** (even "concurrent" collectors like CMS must stop the world sometimes); VM suspend/resume (used for live migration); laptop lid closing; OS context switches and hypervisor **steal time**; synchronous disk I/O that you didn't know was there (Java's classloader lazily loading class files); **page faults and swapping**, up to thrashing; and a stray `SIGSTOP`.
  - *"A node in a distributed system must assume that its execution can be paused for a significant length of time at any point, even in the middle of a function. During the pause, the rest of the world keeps moving and may even declare the paused node dead."*
  - Single-machine tools (mutexes, semaphores, atomic counters) don't translate: there is no shared memory, only messages over an unreliable network.

- **The truth is defined by the majority**: quorums, not self-assessment.
  - Three nightmares: (1) a node with an **asymmetric fault** — receives everything, all its outgoing messages dropped — is declared dead while screaming "I'm not dead!"; (2) it notices but can do nothing about it; (3) a node emerges from a one-minute GC pause with **no idea any time passed**, and starts chatting cheerfully with the mourners.
  - *"A node cannot necessarily trust its own judgment of a situation."* If a quorum declares a node dead, **it must step down even though it feels alive.** A majority quorum is safe because there can only ever be **one** majority.

- **Fencing tokens**: how to make "only one of some thing" actually safe.
  - The lock service returns a **monotonically increasing token** with every lease. Every write to the protected resource must carry its token; the **resource rejects any token lower than one it has already processed**.
  - Walkthrough: client 1 holds the lease with token 33, pauses, lease expires. Client 2 acquires token 34 and writes. Client 1 wakes, still believing it holds the lease, and writes with token 33 → **rejected**.
  - ZooKeeper's `zxid` or node `cversion` work as tokens (guaranteed monotonic).
  - **Critical**: the resource must actively check. *"It is not sufficient to rely on clients checking their lock status themselves."* And that's a feature, not a burden: *"it is unwise for a service to assume that its clients will always be well behaved."*

- **System models**: the formalization that makes correctness provable.
  - Timing: **synchronous** (bounded delay, pauses, clock error — unrealistic), **partially synchronous** (well-behaved most of the time, occasionally unbounded — realistic), **asynchronous** (no timing assumptions, not even a clock — very restrictive).
  - Node failures: **crash-stop** (gone forever), **crash-recovery** (may return; stable storage survives, in-memory state lost), **Byzantine** (may do anything, including lie).
  - **The useful default: partially synchronous with crash-recovery faults.**

- **Safety vs liveness**: how to write requirements that are achievable.
  - **Safety** — "nothing bad happens." If violated, you can **point at the exact moment** it broke, and **the damage can't be undone**. Must hold in *all* situations of the system model, even if every node crashes.
  - **Liveness** — "something good eventually happens." May not hold right now, but there's always hope. Recognizable by the word **"eventually"** (eventual consistency is a liveness property). **Liveness is allowed caveats**: e.g. "responds only if a majority hasn't crashed and the network eventually recovers."
  - Example (fencing tokens): *uniqueness* and *monotonic sequence* are safety; *availability* is liveness.

## Key Concepts
- **Network partition / netsplit**: part of the network cut off. The book prefers "network fault" to avoid confusion with storage partitions (Ch 6).
- **Building reliable systems from unreliable components**: an old idea, and it works — error-correcting codes over noisy radio; **TCP over IP** (which drops, delays, duplicates, and reorders). But there's always a limit: *"TCP can hide packet loss, duplication, and reordering from you, but it cannot magically remove delays in the network."*
- **UDP vs TCP**: UDP skips flow control and retransmission, trading reliability for lower delay variability. Right when **delayed data is worthless** — in VoIP, you fill the gap with silence and the retry happens "at the human layer" ("Could you repeat that?").
- **Logical clocks vs physical clocks**: logical clocks are incrementing counters that capture only *relative ordering*; physical clocks (time-of-day, monotonic) measure elapsed time. For ordering events, **logical clocks are the safe alternative**.
- **Lease**: a lock with a timeout, periodically renewed; if the holder dies it stops renewing and another node takes over.
- **Byzantine fault**: a node that lies — sends arbitrary faulty or corrupted responses. The book assumes nodes are **unreliable but honest** throughout.
- **Hard real-time**: a system carefully designed and tested to meet timing guarantees in all circumstances (RTOS, documented worst-case execution times, restricted dynamic allocation, exhaustive testing). *"'Real-time' is not the same as 'high-performance'"* — real-time systems often have **lower** throughput.
- **Limping node**: degraded but not dead — e.g. a Gigabit interface dropping to 1 Kb/s from a driver bug. *"Can be even more difficult to deal with than a cleanly failed node."*

## Mental Models
- Assume **anything that can go wrong will go wrong** — one exception: non-Byzantine.
- **In distributed systems, suspicion, pessimism, and paranoia pay off.**
- A single computer is a mathematically idealized machine; the moment you add a network you're in the physical world, where a hypoglycemic driver can smash a pickup truck into the datacenter's HVAC.
- *"If you can avoid opening Pandora's box and simply keep things on a single machine, it is generally worth doing so"* — but scalability isn't the only reason to distribute; **fault tolerance and low latency cannot be achieved on one node.**
- Distinguish computer science from software engineering: theory can declare a fault impossible, but a real implementation *still* needs a branch that handles it, *"even if that handling boils down to `printf("Sucks to be you"); exit(666);`"*.

## Anti-patterns
- **Trusting a timeout to tell you what happened.** It tells you only that you haven't heard back.
- **Assuming a working link is bidirectional**: a real fault is a network interface that **drops all inbound packets while sending outbound ones successfully**.
- **Assuming redundant network gear removes faults**: it doesn't guard against **human error (misconfigured switches)**, a major cause of outages. A medium datacenter study found ~12 network faults/month, half disconnecting a machine, half a whole rack.
- **Leaving network-fault handling undefined and untested**: software in an unanticipated situation may do arbitrary things — the cluster can **deadlock permanently even after the network recovers**, or **delete all your data**.
- **Last write wins with time-of-day timestamps** — the chapter's flagship failure. Even with **<3 ms clock skew** (better than realistic), a causally *later* write can carry an *earlier* timestamp and be silently dropped. Consequences: (a) a node with a lagging clock **cannot overwrite** values from a fast-clock node until the skew elapses, silently dropping arbitrary amounts of data with **no error reported**; (b) LWW cannot distinguish quick-succession sequential writes from truly concurrent ones; (c) two nodes can generate identical millisecond timestamps, and the random tiebreaker itself violates causality.
- **Hoping better NTP fixes ordering**: it can't — NTP's accuracy is bounded by network round-trip time, and *"you would need the clock source to be significantly more accurate than the thing you are measuring."*
- **Lease-checking code that assumes no time passes between the check and the action**:
  ```java
  if (lease.expiryTimeMillis - System.currentTimeMillis() < 10000) lease = lease.renew();
  if (lease.isValid()) process(request);   // ← a 15s pause here and you're no longer leader
  ```
  Two bugs: it compares a **remotely-set expiry against a local clock**, and even with a monotonic clock **nothing tells the thread it was paused**. The HBase distributed-lock corruption bug was exactly this.
- **Unmonitored clock drift**: a broken CPU or misconfigured network fails loudly and gets fixed; a **defective quartz or misconfigured NTP client looks fine** while drifting away from reality, producing *"silent and subtle data loss."* Monitor clock offsets and **evict nodes whose clock drifts too far**.
- **Expecting Byzantine fault tolerance to save you from bugs or attackers**: deploy the same buggy software everywhere and BFT can't help — you'd need **four independent implementations** and hope the bug is in only one. Likewise, an attacker who compromises one node can probably compromise all of them. Authentication, access control, encryption and firewalls remain the real defenses.

## Reference Tables

| Question | Use |
|---|---|
| How long did this take? / has this timed out? | **Monotonic** clock |
| When was this published? / when should the email send? | Time-of-day clock, with a confidence interval in mind |
| Which write happened first? | **Neither** — use logical clocks / version vectors |
| Is this node still the leader? | Quorum + **fencing token** checked by the resource |

| System model (timing) | Assumes | Realistic? |
|---|---|---|
| Synchronous | Bounded delay, pauses, clock error | ❌ |
| **Partially synchronous** | Well-behaved most of the time, occasionally unbounded | ✅ **the default** |
| Asynchronous | No timing assumptions, no clock | Very restrictive |

| System model (nodes) | Assumes |
|---|---|
| Crash-stop | Node stops forever |
| **Crash-recovery** | Node may return; stable storage survives, memory lost — **the default** |
| Byzantine | Node may lie or behave arbitrarily |

| Property type | Violation | Requirement |
|---|---|---|
| **Safety** | Pinpointable in time; irreversible | Must hold in **all** situations of the model |
| **Liveness** ("eventually") | May be pending now, may resolve later | May be **conditioned** (majority alive, network recovers) |

## Worked Example — the distributed lock that corrupts a file, and the two-line fix

**Setup**: a storage service must be written by only one client at a time. Clients obtain a lease from a lock service first.

**The failure** (a real HBase bug):
1. Client 1 acquires the lease and begins writing.
2. Client 1 hits a **stop-the-world GC pause** — say 60 seconds. It has no idea.
3. The lease expires. The lock service grants it to Client 2, which starts writing.
4. Client 1 resumes. From its perspective, *hardly any time has passed*. It believes it still holds a valid lease and continues writing.
5. **Both clients write. The file is corrupted.**

Note that every remedy inside Client 1 fails. Checking `lease.isValid()` more often doesn't help — the pause can land **after** the check and **before** the write. Using a monotonic clock instead of wall-clock time fixes the clock-skew half of the bug but not the pause half: *"there is nothing to tell this thread that it was paused for so long."*

**The fix — fencing tokens**, which move the check to the only party that can make it correctly:

| Step | Client | Token | Storage service |
|---|---|---|---|
| 1 | Client 1 acquires lease | **33** | — |
| 2 | Client 1 pauses; lease expires | — | — |
| 3 | Client 2 acquires lease | **34** | — |
| 4 | Client 2 writes with token 34 | 34 | accepts, records high-water mark 34 |
| 5 | Client 1 wakes, writes with token 33 | 33 | **rejects: 33 < 34** |

Why this works when nothing else does: it requires **no assumption about time, pauses, or clocks anywhere**. It only requires that tokens are monotonic (a safety property the lock service can guarantee) and that the **resource itself enforces the ordering**. If the resource has no native token support, smuggle it in — e.g. put the token in the filename.

And this is exactly why *"a node cannot necessarily trust its own judgment"* generalizes: Client 1 was never wrong about anything it could observe. It was wrong about something only the majority could know.

## Key Takeaways
1. Design for partial failure from the start; test it deliberately (Chaos Monkey), because untested fault handling does arbitrary things.
2. A timeout can't distinguish a dead node, a slow node, a lost request, and a lost response. Never write code whose correctness depends on knowing which.
3. Prefer adaptive failure detection (Phi Accrual) over a constant timeout, and remember that premature death declarations under load cause cascading failure.
4. Use monotonic clocks for durations and never compare them across machines; treat every time-of-day reading as an interval, not a point.
5. Never order events across nodes by wall-clock timestamp. LWW loses data silently even with excellent synchronization. Use logical clocks / version vectors.
6. Monitor clock offsets and evict drifting nodes — broken clocks fail silently, unlike broken CPUs.
7. Assume your process can pause anywhere for minutes. Any invariant that depends on "very little time passes between these two lines" is already broken.
8. Truth comes from a quorum. Anything that must be unique (leader, lock, username) needs quorum agreement **plus** a fencing token enforced by the resource.
9. State your system model explicitly (partially synchronous + crash-recovery is usually right), require safety unconditionally, and allow liveness to be conditional.

## Connects To
- **Ch 1**: fault vs failure; building reliable systems from unreliable parts; Chaos Monkey; tail latency and queueing.
- **Ch 4**: rolling upgrades as the operational payoff of tolerating node loss; the RPC/network-call distinction, now fully justified.
- **Ch 5**: failover, split brain, and fencing/STONITH; why LWW is dangerous; quorums.
- **Ch 6**: automatic failure detection + automatic rebalancing = cascading failure.
- **Ch 7**: snapshot isolation needs a monotonically increasing transaction ID — the problem Spanner solves with TrueTime.
- **Ch 9**: the solutions — linearizability, total order broadcast, and consensus, all built on quorums under the partially-synchronous crash-recovery model.
- **Ch 11**: idempotence for actions that may be performed twice after a false death declaration.
