# How Scalability and Reliability Work in System Design

**Scalability** is handling more load by adding resources. **Reliability** is continuing to work correctly when things go wrong. They affect each other: an overloaded system is an unreliable one, and the spare capacity that protects you from failure costs money.

Previous notes: [Communication](01-communication.md) · [Caching](02-caching.md) · [Databases](03-databases.md) · [Messaging](04-messaging.md) · [Distributed systems](05-distributed-systems.md) · [Architecture](06-architecture-patterns.md)

## Contents

1. [Measure first](#1-measure-first)
2. [Scaling up, out and apart](#2-scaling-up-out-and-apart)
3. [Load balancing](#3-load-balancing)
4. [Autoscaling](#4-autoscaling)
5. [Rate limiting](#5-rate-limiting)
6. [Surviving overload](#6-surviving-overload)
7. [Availability maths](#7-availability-maths)
8. [Health checks and failover](#8-health-checks-and-failover)
9. [Disaster recovery](#9-disaster-recovery)
10. [Testing for load and failure](#10-testing-for-load-and-failure)
11. [Trade-offs](#11-trade-offs)
12. [Challenges](#12-challenges)
13. [Worked example: concert ticket sale](#13-worked-example-concert-ticket-sale)
14. [Choosing quickly](#14-choosing-quickly)
15. [Check yourself](#15-check-yourself)

## 1. Measure first

Find the bottleneck before adding anything. Extra web servers do not help when the database is the limit, and can make it worse.

| Measure | Question it answers |
|---|---|
| Throughput | How many requests per second? |
| Latency | How long does each one take? |
| Errors | How many fail? |
| Saturation | How full are the CPU, memory, connections and queues? |

**Use percentiles, not averages.** If 98 requests take 100 ms and 2 take 5 seconds, the average is about 200 ms. That hides the users who waited 5 seconds. A p99 of 5 seconds shows the problem.

**Latency climbs sharply near full capacity.** As a server gets busy, requests wait behind each other. This is why systems are often planned to run well below 100%.

### Estimating capacity

**Little's law:** requests in progress = arrival rate × average time in the system.

```text
Peak traffic:                 2,000 requests per second
Average time:                 0.15 seconds
In progress:                  2,000 × 0.15 = 300

One server handles:           50 at a time (from a load test)
Minimum:                      300 ÷ 50 = 6 servers
At 60% use, for headroom:     6 ÷ 0.6 = 10 servers
Survive losing 1 zone of 3:   10 ÷ 2 = 5 per zone → 15 servers
```

More than half of the final number is there for safety, not for normal traffic.

## 2. Scaling up, out and apart

| | Scale up (vertical) | Scale out (horizontal) |
|---|---|---|
| How | A bigger machine | More machines |
| Strength | Simple, no code changes | Goes further, survives a machine failure |
| Limit | The largest machine available | Shared state and coordination |
| Good first choice for | Databases | Stateless app servers |

The **scale cube** describes three ways to scale out:

| Axis | Method | Example |
|---|---|---|
| X | Run identical copies | 10 copies of the web app |
| Y | Split by function | Separate search and payment services |
| Z | Split by data | Customers A to M here, N to Z there |

### Make app servers stateless

If a session lives in one server's memory, the user must keep returning to that server. Move it out:

| Option | Benefit | Cost |
|---|---|---|
| Shared session store, such as Redis | Easy to end a session | One more dependency on each request |
| Signed token, such as a JWT | No lookup needed | Hard to cancel before it expires |

### The usual order of work

1. Fix slow queries and wasteful code.
2. Cache frequent reads, and use a CDN for static files.
3. Add stateless app servers behind a load balancer.
4. Move slow work to a queue.
5. Add read replicas.
6. Shard the data if writes still exceed one machine.

**Amdahl's law** sets the limit: if 5% of the work cannot run in parallel, the speed-up can never exceed 20 times, however many machines you add.

## 3. Load balancing

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> A[Server A]
    LB --> B[Server B]
    LB -.->|failed health check| C[Server C]
```

| Algorithm | How it chooses | Suits |
|---|---|---|
| Round robin | Each server in turn | Similar servers and similar requests |
| Weighted | More to stronger servers | Mixed machine sizes, gradual releases |
| Least connections | The server with the fewest open connections | Requests of very different lengths |
| IP hash | By client address | Simple stickiness; uneven behind shared networks |
| Consistent hashing | By key | Cache nodes |
| Two random choices | Picks two at random, uses the less busy one | Many load balancers working separately |

**Watch out for:**

- **The load balancer itself.** Run more than one, or use a managed service, so it is not a single point of failure.
- **A fast-failing server.** One that returns errors instantly has few open connections, so least connections may send it even more traffic. Check error rates as well.
- **Sticky sessions.** They make load uneven and lose sessions when a server dies. Prefer stateless servers.

## 4. Autoscaling

Autoscaling adds servers when load rises and removes them when it falls.

| Type | Works by | Weakness |
|---|---|---|
| Reactive | Following a metric, such as 60% CPU | Always a little late |
| Scheduled | Adding capacity at known times | Misses surprises |
| Predictive | Learning from past patterns | Wrong when behaviour changes |

**Choose the metric that matches the bottleneck.** CPU suits calculation work. For queue workers, use the age of the oldest message. For services that mostly wait for others, requests in progress is often better.

**It is not instant.** Detecting the load, starting a server and warming it up can take minutes. Spare capacity and queues cover that gap.

**Always set a minimum and a maximum.** The maximum protects your budget, and also your database: 100 servers with 20 connections each need 2,000 connections.

Scale out quickly and scale in slowly, so the system does not keep switching back and forth.

## 5. Rate limiting

A rate limiter controls how many requests each client can make. It protects against abuse, bugs and one customer using everyone's share.

| Algorithm | How it works | Strength | Weakness |
|---|---|---|---|
| Fixed window | Count per minute, then reset | Very simple | Allows up to double at the window edge |
| Sliding window log | Store the time of every request | Exact | Uses more memory |
| Sliding window counter | Blend the current and previous counts | Accurate enough and small | An estimate |
| Token bucket | Tokens refill steadily; each request uses one | Allows short bursts | Two settings to tune |
| Leaky bucket | Requests leave at a steady rate | Smooth output | Bursts must wait or are dropped |

**The edge problem:** with a limit of 100 per minute, a client can send 100 at 10:00:59 and 100 more at 10:01:00. That is 200 in about a second.

**Token bucket** is a common default:

```python
import time

class TokenBucket:
    def __init__(self, capacity, refill_per_second, clock=time.monotonic):
        self.capacity = capacity
        self.rate = refill_per_second
        self.clock = clock
        self.tokens = capacity
        self.updated = clock()

    def allow(self):
        now = self.clock()
        self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
        self.updated = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
```

With a capacity of 10 and a refill of 5 per second, a client can send 10 at once, then 5 per second.

This version works for one thread on one server. With several servers, keep the count in a shared store such as Redis and update it atomically, for example with a Lua script.

**Good manners:** return `429 Too Many Requests` with a `Retry-After` header, so well-behaved clients know when to try again.

**If the limiter's store is down**, decide in advance. Allowing requests keeps users happy but removes protection. Blocking them is safer for sensitive actions such as login attempts.

## 6. Surviving overload

Without protection, a system can collapse when overloaded: it accepts everything, everything becomes slow, clients give up, and the server finishes work nobody is waiting for.

| Technique | What it does | Example |
|---|---|---|
| Load shedding | Rejects some requests early and cheaply | Return 503 when too many are in progress |
| Prioritisation | Keeps the important work | Checkout before recommendations |
| Graceful degradation | Turns off extras | Show popular items instead of personal ones |
| Queue limits | Refuses work that would wait too long | Reject when the wait would exceed 10 seconds |
| Retry budget | Limits retries to a share of traffic | Retries at most 10% of requests |

It is better to serve 80% of users well than 100% of them badly.

### Metastable failure

Sometimes a system stays broken **after** the original cause has gone. A short slowdown causes retries, the retries keep the system overloaded, and the overload causes more retries. Recovery means cutting the load below normal, then bringing it back gradually.

For circuit breakers and bulkheads, see [resilience patterns](06-architecture-patterns.md#8-resilience-patterns).

## 7. Availability maths

| Availability | Downtime per year | Downtime per 30 days |
|---|---|---|
| 99% | 3.65 days | 7.2 hours |
| 99.9% | 8.8 hours | 43 minutes |
| 99.95% | 4.4 hours | 22 minutes |
| 99.99% | 53 minutes | 4.3 minutes |
| 99.999% | 5.3 minutes | 26 seconds |

**In sequence** (all parts are needed), multiply:

```text
0.999 × 0.999 = 0.998 → about 99.8%
```

**In parallel** (any one part is enough), multiply the chances of failure:

```text
1 - (0.001 × 0.001) = 0.999999 → 99.9999%
```

**Be careful with the second result.** It assumes the copies fail independently. In practice they can share a power supply, a bad configuration, the same bug or the same deployment. Real availability is lower.

Each extra nine costs much more than the last. At 99.99%, you have about 4 minutes a month, which is not enough time for a person to wake up and investigate. Recovery must be automatic.

## 8. Health checks and failover

| Check | Question | If it fails |
|---|---|---|
| Liveness | Is the process stuck? | Restart it |
| Readiness | Can it take traffic now? | Stop sending traffic, but do not restart |
| Startup | Has it finished starting? | Wait before running the other checks |

**A common mistake:** the liveness check tests the database. When the database has a short problem, every server fails the check and restarts at once, turning a small problem into a full outage. Liveness should test only the process itself.

| | Active-passive | Active-active |
|---|---|---|
| How | A standby waits to take over | All copies serve traffic |
| Strength | Simpler data handling | No idle copy, faster recovery |
| Weakness | Idle capacity; failover may not work if it is never tested | Conflicting writes, harder to build |

Active-active still needs spare room. If two sites each run at 70%, one cannot carry both loads when the other fails.

### Limiting the blast radius

The **blast radius** is how much breaks when one thing fails. Reduce it by:

- spreading servers over several availability zones
- dividing customers into independent cells
- releasing changes to a small group first

## 9. Disaster recovery

Two numbers drive the plan:

- **RPO (recovery point objective):** how much data can we lose? An RPO of 5 minutes means losing at most the last 5 minutes.
- **RTO (recovery time objective):** how long can we be down?

| Strategy | What is ready | Typical recovery | Cost |
|---|---|---|---|
| Backup and restore | Only backups | Hours or more | Lowest |
| Pilot light | Data copied; servers switched off | Tens of minutes or more | Low |
| Warm standby | A small working copy | Minutes | Medium |
| Active-active | Full copies serving traffic | Close to zero | Highest |

These times are only a guide. Your real recovery time is the one you **measured in a practice run**.

**Backups:** keep copies in a separate account or region, protect them from deletion, and restore one regularly. A backup that has never been restored is only a hope.

Even active-active does not replace backups, because a bad delete is copied to every region.

## 10. Testing for load and failure

| Test | Question |
|---|---|
| Load | Does it cope with the expected peak? |
| Stress | Where does it break, and how? |
| Spike | Can it handle a sudden jump? |
| Soak | Does it stay healthy for hours? Finds memory leaks |
| Chaos | Does it survive when a part is switched off? |
| Recovery drill | Can the team really restore the service? |

Tools such as k6, Locust, JMeter and Gatling create load. Use realistic data, because testing with one product ID mostly tests your cache.

**Chaos testing safely:** predict what should happen, start small in a test environment, have a stop button, and get agreement from the people affected. Only test systems you are allowed to test.

## 11. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Up vs out | Up: simple, but limited and one point of failure | Out: goes further, but needs stateless design | Have I reached the limit of one machine? |
| Spare capacity vs cost | More: absorbs spikes and failures | Less: cheaper, but fragile | What does an hour of downtime cost? |
| Reactive vs scheduled scaling | Reactive: handles surprises, but late | Scheduled: ready in time, but only for known events | Is the peak predictable? |
| Shed load vs accept all | Shed: some users refused, the rest served well | Accept: nobody refused, but everyone may suffer | Which requests matter most? |
| Strict vs loose rate limits | Strict: strong protection, but may block real users | Loose: friendlier, but riskier | What does normal heavy use look like? |
| Exact vs approximate limits | Exact: fair, but uses more memory and coordination | Approximate: fast, but slightly wrong | Does a small error matter? |
| Active-passive vs active-active | Passive: simpler, but slower to recover | Active: quick recovery, but data conflicts | Is the RTO seconds or minutes? |
| One vs many regions | One: simple and cheaper | Many: survives a region loss, but costly | Has the business asked for this? |
| Automatic vs manual failover | Automatic: fast, but can act on false alarms | Manual: careful, but slow | What damage would a wrong failover do? |
| More nines vs more features | Nines: trusted, but expensive | Features: faster progress, but more risk | Would users notice the extra nine? |

## 12. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Hidden bottleneck | Adding servers changes nothing | Measure each layer, load test |
| Sudden spike | Traffic arrives faster than servers start | Scale early, queues, CDN, waiting room |
| Retry storm | Retries keep the system overloaded | Backoff, jitter, retry budget, circuit breaker |
| Cascading failure | One failed server overloads the others | Spare capacity, load shedding, bulkheads |
| Connection exhaustion | More app servers use up the database connections | Connection pooling, a limit on autoscaling |
| Single point of failure | One part stops everything | Redundancy; also check DNS, certificates and login |
| Shared cause of failure | All copies fail together | Separate zones, gradual releases |
| Untested failover | The standby does not work when needed | Regular drills |
| Noisy neighbour | One customer slows down the rest | Limits per customer, separate pools |
| Bad release | A change breaks everything at once | Canary release, quick rollback |
| Rising cost | Scaling hides wasteful code | Track cost per request, optimise the busiest paths |

## 13. Worked example: concert ticket sale

20,000 tickets go on sale at 10:00. About 500,000 people are waiting. Tickets must never be sold twice.

**The key insight:** most people cannot get a ticket. The goal is to protect the system, sell each ticket once, and treat people fairly.

```mermaid
flowchart LR
    U[500,000 users] --> CDN[CDN: event page]
    CDN --> WR[Waiting room]
    WR -->|admits 500 per second| LB[Load balancer]
    LB --> A[App servers]
    A --> DB[(Tickets database)]
    A --> P[Payment provider]
    A -->|order paid| Q[(Queue)]
    Q --> E[Email worker]
```

1. The **CDN** serves the event page, so refreshes do not reach the servers.
2. The **waiting room** gives each person a place and admits them at a rate the system has been tested to handle.
3. **App servers** are scaled up at 09:30, because autoscaling would react too late.
4. The **database** reserves a seat for 10 minutes with one conditional update.
5. The user pays. If they do not, the reservation runs out and the seat is free again.
6. A **queue** handles confirmation emails.

```sql
UPDATE seats
SET status = 'held', held_by = 42, held_until = now() + interval '10 minutes'
WHERE id = 1017
  AND (status = 'free' OR (status = 'held' AND held_until < now()));
-- 1 row changed: the seat is yours. 0 rows changed: choose another.
```

**A case that is easy to miss:** the payment succeeds just after the hold runs out, and the seat already belongs to someone else. Confirm the seat only if this user still holds it, and refund the payment otherwise. A short extension when payment starts makes this rarer.

| Decision | Why | Cost |
|---|---|---|
| Waiting room | Keeps load at a tested level | Users wait, and it must handle huge traffic itself |
| Scale before the sale | Capacity is ready at 10:00 | Paying for servers early |
| Database decides who gets a seat | No double selling | The database limits the sales rate |
| Turn off recommendations | Saves capacity for checkout | A plainer page for an hour |
| Limits per account | Slows down bots | Shared or unusual accounts may be affected |

**If the payment provider fails:** stop admitting people, extend the current holds, and show a clear message.

## 14. Choosing quickly

| Need | Start with |
|---|---|
| More web traffic | Stateless servers behind a load balancer |
| Predictable peak | Scheduled scaling |
| Unpredictable peak | Autoscaling with spare capacity and a queue |
| Huge peak for limited stock | Waiting room |
| Limit API clients | Token bucket per client |
| Survive a server failure | At least two copies, plus health checks |
| Survive a data centre failure | Several availability zones |
| Survive a region failure | Warm standby, or active-active if the RTO is near zero |
| Overload | Load shedding and graceful degradation |

**In an interview or design review,** state the choice, the reason and the cost: "I would run in three zones with enough capacity to lose one. The cost is about 50% more servers than we need at peak, which is cheaper than an outage during a sale."

## 15. Check yourself

Try answering before opening each one.

<details>
<summary>Your service needs 10 servers at peak. How many do you run over 3 zones to survive losing one?</summary>

15. The two remaining zones must provide 10 between them, so each zone needs 5.
</details>

<details>
<summary>You double the app servers, but throughput does not change. What do you check?</summary>

The shared parts behind them: database CPU, slow queries, locks, connection limits and external services. Also check that the load test itself is not the limit.
</details>

<details>
<summary>Two servers are each 99% available. Is the pair really 99.99%?</summary>

Only if they fail independently and failover is instant and reliable. Shared bugs, configuration, networks and deployments make the real figure lower.
</details>

<details>
<summary>Why should a liveness check not test the database?</summary>

Restarting the app does not fix the database. A short database problem would restart every server at the same time and make the outage worse.
</details>

<details>
<summary>What is the difference between RPO and RTO?</summary>

RPO is how much data you can afford to lose, measured in time. RTO is how long you can afford to be down.
</details>
