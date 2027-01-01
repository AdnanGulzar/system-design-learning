# How Distributed Systems Work in System Design

A distributed system is a group of machines that work together over a network and appear as one system. Using several machines gives you more capacity and lets you survive failures. The hard part is getting them to agree when messages are lost, clocks differ and machines stop without warning.

Previous notes: [Communication](01-communication.md) · [Caching](02-caching.md) · [Databases](03-databases.md) · [Messaging](04-messaging.md)

## Contents

1. [Why distribution is hard](#1-why-distribution-is-hard)
2. [Detecting failure](#2-detecting-failure)
3. [Time and ordering](#3-time-and-ordering)
4. [Consistency models](#4-consistency-models)
5. [CAP and PACELC](#5-cap-and-pacelc)
6. [Consensus and Raft](#6-consensus-and-raft)
7. [Locks, leases and fencing tokens](#7-locks-leases-and-fencing-tokens)
8. [Distributed transactions](#8-distributed-transactions)
9. [Consistent hashing](#9-consistent-hashing)
10. [Resolving conflicts](#10-resolving-conflicts)
11. [Unique IDs](#11-unique-ids)
12. [Trade-offs](#12-trade-offs)
13. [Challenges](#13-challenges)
14. [Worked example: a job scheduler](#14-worked-example-a-job-scheduler)
15. [Choosing quickly](#15-choosing-quickly)
16. [Check yourself](#16-check-yourself)

## 1. Why distribution is hard

On one machine, a function call either returns or fails. Over a network there is a third result: **you do not know**. The request may have been lost, may still be running, or may have finished with its reply lost.

Common false assumptions, based on the "fallacies of distributed computing":

- The network is reliable, fast and secure.
- Bandwidth is unlimited and free.
- The network layout never changes.

| Failure | What happens |
|---|---|
| Crash | A machine stops |
| Partial failure | Some parts fail while others keep working |
| Network partition | Groups of machines are up but cannot reach each other |
| Slow node | A machine works, but so slowly that it looks dead |
| Byzantine failure | A machine sends wrong or malicious information |

Most company systems assume machines may crash but do not lie. Byzantine failures matter more in systems such as public blockchains.

**If one machine is enough, use one machine.** Distribute only when you need the capacity, availability or location.

## 2. Detecting failure

Nodes usually send regular **heartbeats**. If several are missed, the node is suspected to have failed.

You cannot be certain, because a slow node and a dead node look the same from outside.

| Timeout | Benefit | Risk |
|---|---|---|
| Short | Fast failover | Healthy but slow nodes are replaced by mistake |
| Long | Fewer false alarms | Longer outage after a real failure |

Large clusters often use **gossip**: each node shares what it knows with a few others, and the news spreads without a central monitor.

## 3. Time and ordering

Each machine has its own clock. NTP keeps clocks close, but not identical, and a clock can even jump backwards.

```text
Server A (clock 2 seconds fast):  writes "blue"   at 10:00:05
Server B (correct clock):         writes "green"  at 10:00:04

Real order: blue, then green.
Sorting by timestamp picks "blue" as the latest, which is wrong.
```

| Tool | What it tells you | Limitation |
|---|---|---|
| Wall clock | Approximate real time | Cannot safely order close events on different machines |
| Monotonic clock | Time elapsed on one machine | Cannot be compared between machines |
| Lamport clock | An order that respects cause and effect | Cannot tell whether two events were concurrent |
| Vector clock | Whether one event came before another or both were concurrent | Grows with the number of participants |
| Hybrid logical clock | Causal order, close to real time | More complex |

Use a monotonic clock to measure timeouts. Use version numbers or one sequencer, rather than wall clocks, when order really matters.

**Lamport clock in short:** add 1 to your counter for each event and send it with each message. On receiving a message, set your counter to the larger of the two values, plus 1.

## 4. Consistency models

A consistency model says what a read may return when data has several copies.

| Model | Promise | Example use |
|---|---|---|
| Linearizable (strong) | Acts like one copy; once a write finishes, every later read sees it | Locks, unique usernames |
| Causal | Related events are seen in order | A reply never appears before its question |
| Read-your-writes | You always see your own changes | Editing your profile |
| Monotonic reads | You never see data go back in time | Refreshing a feed |
| Eventual | Copies match in the end if writes stop | Like counts |

Stronger models are easier to program against, but need more coordination. One product can use several: strong for payments, eventual for view counts.

**Two terms that are easy to mix up:**

- **Linearizable** is about the real-time order of operations on single items.
- **Serializable** is about transactions: the result matches running them one after another in some order.

## 5. CAP and PACELC

Two data centres lose their connection, and a write arrives at one of them:

```mermaid
flowchart LR
    U1[User] -->|write| A[(Data centre A)]
    A x-. connection lost .-x B[(Data centre B)]
    U2[User] -->|read| B
```

- **Choose consistency (CP):** at least one side refuses some requests so that nobody gets a wrong answer.
- **Choose availability (AP):** both sides answer, but some answers may be old, and conflicts must be fixed later.

"Pick two of three" is misleading. Partitions will happen, so the real choice is what to do **during** one.

**PACELC** adds the everyday case: if there is a **P**artition, choose **A** or **C**; **E**lse, choose **L**atency or **C**onsistency. Even on a healthy network, waiting for distant copies to agree takes time.

Make this choice per operation rather than for the whole company. A shopping cart can favour availability while payment favours consistency.

## 6. Consensus and Raft

**Consensus** lets several machines agree on one value, such as who the leader is, even if some of them fail.

It relies on a **majority**. Any two majorities share at least one node, so two conflicting decisions cannot both be approved.

| Nodes | Majority | Failures survived |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Four nodes survive no more failures than three, which is why clusters usually have an odd number.

### Raft, simplified

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: No heartbeat from a leader
    Candidate --> Leader: Wins a majority of votes
    Candidate --> Candidate: Split vote, try again
    Candidate --> Follower: Another leader exists
    Leader --> Follower: Sees a higher term
```

1. **Election:** if a follower hears nothing from a leader, it starts a new numbered **term** and asks for votes. Random timeouts make tied votes less likely.
2. **Replication:** writes go to the leader, which copies them to the followers.
3. **Commit:** an entry is committed once a majority has stored it.
4. **Safety:** nodes only vote for a candidate whose log is at least as up to date as their own, so committed entries are not lost.

The side of a partition without a majority cannot commit writes. This prevents **split brain**, where two leaders both make changes.

**The cost:** each write needs a majority to respond. Use consensus for small, critical data such as leadership and configuration, not for bulk data.

**Do not write your own.** Use etcd, ZooKeeper or Consul, or a database that has consensus built in.

## 7. Locks, leases and fencing tokens

A **distributed lock** lets one machine at a time do something. If the holder crashes, the lock must not stay locked forever, so it is normally a **lease**: a lock that expires unless renewed.

Leases have a trap. The holder can pause, lose the lease, and continue without knowing it:

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as Lock service
    participant B as Worker B
    participant S as Storage

    A->>L: Get lock
    L-->>A: OK, token 33
    Note over A: Long pause, lease expires
    B->>L: Get lock
    L-->>B: OK, token 34
    B->>S: Write with token 34
    S-->>B: Accepted
    A->>S: Write with token 33
    S-->>A: Rejected, 34 already seen
```

The **fencing token** fixes this. It goes up with each new lock, and the storage rejects any token lower than the highest it has seen.

**Ask why you need the lock:**

- **To avoid wasted work:** a simple Redis lock is usually fine. An occasional double run is only inefficient.
- **To keep data correct:** use a consensus-based store **and** fencing tokens, or let the database enforce the rule.

Often you need no lock at all. A unique constraint, a conditional update or an idempotent operation is simpler.

## 8. Distributed transactions

**Two-phase commit (2PC)** makes several databases commit together:

1. **Prepare:** a coordinator asks every participant, "Can you commit?"
2. **Commit:** if all say yes, it tells them to commit. Otherwise, it tells them to abort.

| | 2PC | Saga |
|---|---|---|
| Result | All commit or none do | Steps are compensated on failure |
| In-between states | Usually hidden by locks | Visible to others |
| If the coordinator fails | Participants may be stuck holding locks | The flow resumes from its saved state |
| Suits | A few databases you control | Steps across independent services |

Consensus needs a **majority** to agree. 2PC needs **everyone**, so one unavailable participant stops the transaction.

See [sagas](04-messaging.md#10-sagas) in the messaging note. Keeping data that changes together in one database avoids the problem entirely.

## 9. Consistent hashing

You need to spread keys over several cache or database nodes. The simple way is `hash(key) % number_of_nodes`, but changing the number of nodes moves most keys.

**Consistent hashing** places nodes and keys on a ring. Each key belongs to the next node clockwise, so a new node takes over only part of the ring.

```python
import bisect
import hashlib

def h(text):
    return int(hashlib.sha256(text.encode()).hexdigest(), 16)

class Ring:
    def __init__(self, nodes, vnodes=200):
        self.points = sorted((h(f"{n}#{i}"), n) for n in nodes for i in range(vnodes))
        self.hashes = [p for p, _ in self.points]

    def node_for(self, key):
        i = bisect.bisect(self.hashes, h(key)) % len(self.points)
        return self.points[i][1]
```

Results from running this with 100,000 keys, going from 3 nodes to 4:

| Method | Keys that moved |
|---|---|
| `hash % N` | 75% |
| Ring with 200 virtual nodes each | 23% |

The ideal is 25%, because the new node should take a quarter of the keys.

**Virtual nodes** put each machine on the ring many times, which evens out the load. In the same test with 3 nodes, one point per node gave shares of 13%, 42% and 45%. With 200 points, the shares were 31%, 34% and 36%.

Consistent hashing spreads **keys**, not traffic. One very popular key still lands on one node.

## 10. Resolving conflicts

If two copies accept writes separately, they can disagree:

| Method | How it works | Cost |
|---|---|---|
| Last write wins | Keep the newest timestamp | Silently loses data, and depends on clocks |
| Keep both versions | The app or user merges them | More work for developers or users |
| CRDT | Data types that always merge to the same result | Limited operations, extra metadata |
| Single leader | One node orders all writes, so conflicts are avoided | Writes depend on that leader |

**CRDT example:** each server counts its own likes. The total is the sum, and copies merge by taking the highest count seen for each server. The order of merging does not matter.

Background repair also helps. **Read repair** fixes old copies found during a read, and **anti-entropy** compares copies regularly, often with Merkle trees to find differences quickly.

## 11. Unique IDs

| Method | Strength | Weakness |
|---|---|---|
| Database sequence | Small and ordered | Needs the database; harder across shards |
| UUID v4 | No coordination | Random, so it can slow down B-tree indexes |
| UUID v7 | No coordination, roughly ordered by time | 128 bits; shows the creation time |
| Snowflake-style | 64 bits, roughly ordered by time | Needs unique machine IDs and is sensitive to clock changes |

UUID v7 is a good default for new systems. An ID that is hard to guess is still not access control, so always check permissions.

## 12. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| One machine vs many | One: simple, but limited and can fail | Many: scales and survives failures, but is complex | Have I outgrown one machine? |
| Consistency vs availability | Consistency: refuse some requests in a partition | Availability: answer, perhaps wrongly | Is an error better than a stale answer? |
| Consistency vs latency | Strong: wait for other copies | Weak: answer from the nearest copy | Would users notice old data? |
| 3 vs 5 consensus nodes | 3: cheaper, needs fewer responses, survives 1 failure | 5: survives 2, but costs more | Must I survive a failure during maintenance? |
| Short vs long timeout | Short: quick failover, more false alarms | Long: stable, slower recovery | What does a false failover cost? |
| 2PC vs saga | 2PC: atomic, but can block | Saga: does not hold locks across services, but shows in-between states | Can I undo each step? |
| Leader vs leaderless | Leader: simple order, but needs failover | Leaderless: no failover, but conflicts to handle | Can my data be merged? |
| Lock vs idempotency | Lock: one at a time, but another dependency | Idempotency: safe to repeat, but needs careful design | Can I make repeats harmless instead? |
| One vs many regions | One: simple and consistent | Many: close to users and survives a region loss, but costly | Who is affected if this region fails? |

## 13. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Unknown results | A timeout hides whether the work was done | Idempotent operations, status checks |
| Split brain | Two nodes both act as leader | Majority quorum, fencing tokens |
| Clock skew | Events are ordered wrongly | Logical clocks, version numbers |
| Paused process | An old leader wakes up and keeps writing | Fencing tokens |
| Slow node | It passes health checks but delays everyone | Latency-based checks, timeouts, hedged requests |
| Tail latency | One slow reply delays a request that fans out widely | Fewer parallel calls, partial results |
| Cascading failure | One failure overloads the rest | Load shedding, circuit breakers, spare capacity |
| Uneven load | Some nodes work much harder | Virtual nodes, better keys, copies of hot data |
| Conflicting writes | Copies disagree after a partition | Single leader, CRDTs or merge rules |
| Hard testing | Bugs appear only with rare timing | Fault injection, chaos tests, tracing |

**Why tail latency matters:** if each server is slow for 1% of requests and a page calls 100 servers, the chance that at least one is slow is `1 - 0.99^100`, or about 63%, assuming they are independent.

## 14. Worked example: a job scheduler

A company needs a scheduler that sends monthly invoices. It must keep working if a machine dies, but no customer should be charged twice.

```mermaid
flowchart LR
    S1[Scheduler 1: leader] --> Q[(Job queue)]
    S2[Scheduler 2: standby]
    S3[Scheduler 3: standby]
    S1 <-->|lease| E[(etcd cluster)]
    S2 -.->|waiting| E
    S3 -.->|waiting| E
    Q --> W[Workers]
    W --> DB[(Database)]
    W -->|idempotency key| P[Payment provider]
```

1. Three schedulers compete for a lease in etcd. The winner is the leader.
2. The leader adds a job for each invoice and keeps renewing the lease.
3. If it crashes, the lease expires and a standby takes over.
4. Workers create the invoice and charge the customer.

**What if the old leader was only paused?** Two schedulers may briefly add the same job. Leader election reduces duplicates, but does not fully prevent them, so the important rule is in the database:

```sql
ALTER TABLE invoices
ADD CONSTRAINT one_invoice_per_month UNIQUE (customer_id, billing_month);
```

The payment call uses an idempotency key made from the invoice ID, so a retry does not charge the customer again. This relies on the provider supporting such keys.

| Decision | Why | Cost |
|---|---|---|
| Leader election with a lease | Automatic failover | A short gap until the lease expires |
| etcd for coordination | Proven consensus | Another cluster to run |
| Unique constraint | Correct even with two leaders | Duplicates must be handled as a normal result |

**A simpler option:** if you already have one reliable database, schedulers can claim jobs there with row locks. You may not need etcd.

## 15. Choosing quickly

| Need | Start with |
|---|---|
| One active leader | Lease in etcd, ZooKeeper or Consul |
| Prevent duplicate records | Unique constraint |
| A lock that protects correctness | Consensus store with fencing tokens |
| A lock that only saves work | Redis lock with an expiry |
| Spread keys over changing nodes | Consistent hashing with virtual nodes |
| Order events for one item | Version numbers or a single leader |
| Offline or collaborative editing | CRDTs |
| Changes across services | Saga |
| IDs without coordination | UUID v7 |

**In an interview or design review,** state the choice, the reason and the cost: "I would elect a leader through etcd because only one scheduler should run. The cost is a short gap during failover, and I would still add a unique constraint in case an old leader wakes up."

## 16. Check yourself

Try answering before opening each one.

<details>
<summary>Why is a 4-node consensus cluster rarely better than a 3-node one?</summary>

Both survive only one failure, because a majority of 4 is 3. The fourth node adds cost and another reply to wait for.
</details>

<details>
<summary>A lock has a 30-second expiry. Why is that not enough to protect your data?</summary>

The holder can pause for longer than 30 seconds, for example during garbage collection, and then continue as if it still had the lock. Fencing tokens let the storage reject its late writes.
</details>

<details>
<summary>During a network partition, should a bank withdrawal and a like button behave the same way?</summary>

Usually not. A withdrawal normally favours consistency, or at least strict limits, because mistakes cost money. A like button can favour availability and fix the count later.
</details>

<details>
<summary>Why not use timestamps to decide which write is newest?</summary>

Clocks on different machines differ, so a later write can have an earlier timestamp and be lost. Version numbers or a single leader are safer.
</details>

<details>
<summary>You add a fifth node to a 4-node cache. Roughly how many keys move with each hashing method?</summary>

With consistent hashing, about one fifth (20%). With `hash % N`, about 80%, because a key stays only if both calculations give the same node.
</details>
