# How Architecture Styles and Patterns Work in System Design

Architecture is about deciding where to draw boundaries: what belongs together, what is kept apart, and how the parts talk. Good boundaries let you change one part without breaking the others. Every boundary also has a cost, so more is not always better.

Previous notes: [Communication](01-communication.md) · [Caching](02-caching.md) · [Databases](03-databases.md) · [Messaging](04-messaging.md) · [Distributed systems](05-distributed-systems.md)

## Contents

1. [What makes a good boundary](#1-what-makes-a-good-boundary)
2. [Monolith, modular monolith and microservices](#2-monolith-modular-monolith-and-microservices)
3. [Other architecture styles](#3-other-architecture-styles)
4. [Structure inside a service](#4-structure-inside-a-service)
5. [Finding boundaries with DDD](#5-finding-boundaries-with-ddd)
6. [Edge patterns: gateway and BFF](#6-edge-patterns-gateway-and-bff)
7. [Data patterns: database per service, CQRS and event sourcing](#7-data-patterns-database-per-service-cqrs-and-event-sourcing)
8. [Resilience patterns](#8-resilience-patterns)
9. [Migration patterns](#9-migration-patterns)
10. [Code-level principles and patterns](#10-code-level-principles-and-patterns)
11. [Trade-offs](#11-trade-offs)
12. [Challenges](#12-challenges)
13. [Worked example: a food delivery app](#13-worked-example-a-food-delivery-app)
14. [Choosing quickly](#14-choosing-quickly)
15. [Check yourself](#15-check-yourself)

## 1. What makes a good boundary

- **Cohesion:** how closely the things inside a part belong together. You want this high.
- **Coupling:** how much one part depends on another. You want this low.

**A simple test:** when a typical feature changes, how many parts must change with it? If the answer is often three or four, the boundaries are probably in the wrong place.

| Coupling | Example |
|---|---|
| Data | Two services read the same table |
| Time | Service A fails whenever service B is down |
| Deployment | Two services must always be released together |
| Knowledge | One service relies on another's internal details |

Architecture should follow real needs: team size, load, reliability and rate of change. A pattern that helps a company with 500 engineers can slow down a team of five.

## 2. Monolith, modular monolith and microservices

```mermaid
flowchart TB
    subgraph Monolith
        M[Orders + Payments + Users, mixed together] --> MD[(One database)]
    end
    subgraph Modular monolith
        O1[Orders module] --> P1[Payments module]
        O1 --> DD[(One database, separate schemas)]
        P1 --> DD
    end
    subgraph Microservices
        O2[Orders service] -->|network| P2[Payments service]
        O2 --> OD[(Orders DB)]
        P2 --> PD[(Payments DB)]
    end
```

| | Monolith | Modular monolith | Microservices |
|---|---|---|---|
| Deployed as | One unit | One unit | Many units |
| Boundaries | Often weak | Clear, inside the code | Enforced by the network |
| Calls between parts | Function calls | Function calls through module interfaces | Network calls |
| Transactions | Simple | Simple | Sagas or similar |
| Scaling | The whole app | The whole app | Each service separately |
| Operations | Simple | Simple | Needs strong automation and monitoring |
| Suits | Small apps, prototypes | Most growing products | Many teams with different needs |

**A modular monolith is a good default.** It gives you clear boundaries without network failures, and a module can become a service later.

**Reasons to split out a service:**

- Teams are blocking each other's releases.
- One part needs very different scaling or hardware.
- One part needs stronger isolation, for security or reliability.

"The code is messy" is not a good reason. Splitting messy code gives you the same mess with network calls in between.

**Conway's law** says that systems tend to copy the communication structure of the organisation that builds them. Service boundaries work best when one team can own each service.

### The distributed monolith

This is the worst of both: many services that must be changed and released together. Warning signs are shared tables, long chains of synchronous calls, and releases that need several teams to coordinate.

## 3. Other architecture styles

| Style | Idea | Strength | Cost |
|---|---|---|---|
| Event-driven | Parts react to events | Loose coupling, easy to add listeners | Harder to follow, eventual consistency |
| Serverless | The provider runs your functions on demand | No servers to manage, can scale to zero | Cold starts, time limits, vendor lock-in |
| Service-oriented (SOA) | Shared business services, often through a central bus | Reuse across a large company | The central bus can become a bottleneck |
| Cell-based | Several independent copies, each serving some customers | A failure affects only one cell | Routing and operations are harder |
| Peer-to-peer | Nodes talk directly, with no central server | No central point of failure | Trust and coordination are hard |

Styles can be combined. A modular monolith can publish events and use serverless functions for image resizing.

**Serverless cost:** it is often cheap for low or uneven traffic. Under steady, heavy traffic, always-on servers may cost less. Estimate both.

## 4. Structure inside a service

**Layered:** requests pass from presentation to business logic to data access. It is familiar, but business rules can become tied to the database.

**Hexagonal (ports and adapters):** business logic sits in the centre and defines the interfaces it needs, called **ports**. **Adapters** connect those ports to real technology.

```mermaid
flowchart LR
    H[HTTP adapter] --> C[Business logic]
    Q[Queue adapter] --> C
    C --> RP{{Repository port}}
    C --> PP{{Payment port}}
    RP -.-> DB[(PostgreSQL adapter)]
    PP -.-> PA[Payment provider adapter]
```

```python
from typing import Protocol

class PaymentPort(Protocol):
    def charge(self, order_id: str, pence: int) -> bool: ...

class CheckoutService:
    def __init__(self, payments: PaymentPort):
        self.payments = payments

    def checkout(self, order_id: str, pence: int) -> str:
        if pence <= 0:
            raise ValueError("Total must be positive")
        paid = self.payments.charge(order_id, pence)
        return "confirmed" if paid else "payment_failed"

class FakePayments:
    def charge(self, order_id: str, pence: int) -> bool:
        return True

assert CheckoutService(FakePayments()).checkout("o-1", 5999) == "confirmed"
```

The business rule can be tested without a real payment provider, and the provider can be changed in one place.

**The cost** is extra interfaces and mapping code. For a simple CRUD service with few rules, layers are enough. Clean and Onion architecture share the same main idea: dependencies point inwards, towards the business rules.

## 5. Finding boundaries with DDD

Domain-Driven Design (DDD) draws boundaries around business meaning rather than technology.

| Term | Meaning | Example |
|---|---|---|
| Ubiquitous language | Developers and business people use the same words | "Dispatch", not "status 4" |
| Bounded context | An area where each word has one clear meaning | Sales, Shipping, Support |
| Entity | Something with an identity that lasts | A customer |
| Value object | Defined only by its values | An amount of money |
| Aggregate | Objects that must stay consistent together | An order and its lines |
| Domain event | Something important that happened | `OrderDispatched` |

"Customer" means a buyer with a payment history in Sales, but a name and address in Shipping. Forcing one shared `Customer` model on both couples them together.

Bounded contexts are good candidates for modules, and later for services. An aggregate is usually the right size for one transaction.

Splitting by **business ability** (orders, payments, delivery) usually works better than by **technical layer** (UI service, logic service, data service), because most features cut through all the layers.

## 6. Edge patterns: gateway and BFF

```mermaid
flowchart LR
    W[Web app] --> WB[Web BFF]
    M[Mobile app] --> MB[Mobile BFF]
    X[Partners] --> G[API gateway]
    WB --> O[Orders]
    WB --> R[Restaurants]
    MB --> O
    MB --> R
    G --> O
```

| Pattern | Solves | Cost |
|---|---|---|
| API gateway | Clients need one entry point for routing, auth and rate limits | An extra hop that must be highly available |
| Backend for Frontend (BFF) | Web and mobile need different data | One more service per client type |
| Aggregator | One screen needs data from several services | It is as slow as its slowest required call |
| Sidecar | Every service needs the same networking features | Extra resources beside each service |

Keep business rules out of the gateway, or it can become a new monolith that every team depends on.

## 7. Data patterns: database per service, CQRS and event sourcing

### Database per service

Each service owns its data. Others use its API or events, never its tables. The owner can then change its schema safely.

**The cost:** you cannot join across services. Options are to call several APIs and combine the results, or keep a local copy that is updated by events.

### CQRS

**Command Query Responsibility Segregation** uses separate models for writing and reading.

```mermaid
flowchart LR
    U1[Place order] --> WM[Write model]
    WM --> WD[(Orders DB)]
    WD -->|events or CDC| RM[(Read model: order history)]
    U2[View history] --> RM
```

Use it when reads and writes have very different shapes or loads. The read model can be a few moments behind, so a user may not see a new order at once.

CQRS can also be light: separate read and write code that share one database, with no delay.

### Event sourcing

Instead of storing only the current state, store every change and calculate the state from them:

```python
events = [
    ("Deposited", 100),
    ("Withdrawn", 30),
    ("Deposited", 50),
]

def balance(history):
    total = 0
    for kind, amount in history:
        total += amount if kind == "Deposited" else -amount
    return total

assert balance(events) == 120
assert balance(events[:2]) == 70  # the balance at an earlier point
```

| Benefit | Cost |
|---|---|
| Full history | More complex to build and query |
| State at any past moment | Old event formats must be supported |
| New views can be built by replaying | Long histories need snapshots |
| | Deleting personal data is harder, for example for GDPR requests |

Use it only where history is central, such as accounting. If you just need to know who changed what, an **audit table** is much simpler.

CQRS and event sourcing are often used together, but you can use either without the other.

For [sagas](04-messaging.md#10-sagas) and the [transactional outbox](04-messaging.md#9-transactional-outbox), see the messaging note.

## 8. Resilience patterns

### Circuit breaker

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Too many failures
    Open --> HalfOpen: Wait time is over
    HalfOpen --> Closed: Test calls succeed
    HalfOpen --> Open: Test call fails
```

- **Closed:** calls pass through normally.
- **Open:** calls fail at once, giving the other service time to recover.
- **Half-open:** a few test calls check whether it is healthy.

### Bulkhead

Named after the walls inside a ship that stop one leak from sinking it. Give each dependency its own limited pool of connections or threads. If recommendations become slow, they use up only their own pool and checkout keeps working.

### Using them together

| Pattern | Protects against |
|---|---|
| Timeout | Waiting forever |
| Retry with backoff and jitter | Short, temporary failures |
| Circuit breaker | Repeated calls to something that is down |
| Bulkhead | One dependency using up all resources |
| Fallback | Showing an error when a simpler answer would do |
| Rate limiter | Too much traffic from callers |

**Retry at one layer only.** If three layers each make up to 3 attempts, one user action can become 3 × 3 × 3 = 27 calls to the service at the bottom.

## 9. Migration patterns

### Strangler fig

Replace an old system piece by piece instead of rewriting it in one go:

```mermaid
flowchart LR
    U[Users] --> P[Routing layer]
    P -->|/payments| N[New service]
    P -->|everything else| L[Old system]
```

1. Put a routing layer in front of the old system.
2. Build one feature in the new system.
3. Send a small share of traffic to it and compare the results.
4. Move the rest, then remove the old code.
5. Repeat.

**The cost:** two systems run side by side, sometimes for years, and their data must stay in step. Plan how the last part will be finished, because many migrations stop halfway.

### Anti-corruption layer

A translation layer between the old and new systems. It converts old names and formats, so that a field such as `CUST_STS_CD = 'A'` becomes `status = "active"` and does not spread through the new code.

## 10. Code-level principles and patterns

| Principle | In plain words |
|---|---|
| Single responsibility | A class should have one reason to change |
| Open/closed | Add behaviour without editing working code |
| Liskov substitution | A subtype must work wherever its parent does |
| Interface segregation | Prefer small, focused interfaces |
| Dependency inversion | Depend on interfaces, not on concrete details |
| KISS | Choose the simplest thing that works |
| YAGNI | Do not build it until you need it |
| DRY | Keep each piece of knowledge in one place |

Be careful with DRY across services. A shared library of business rules can force every service to upgrade together, and a little duplication may be cheaper.

Some classic design patterns that often appear in system design:

| Pattern | Use | Example |
|---|---|---|
| Adapter | Fit one interface to another | Wrap a payment provider's SDK |
| Strategy | Swap one algorithm for another | Different delivery pricing rules |
| Observer | Tell others about a change | Event listeners |
| Factory | Choose which object to create | Email or SMS sender |
| Decorator | Add behaviour around an object | Add caching or logging to a repository |
| Facade | Give a simple front to something complex | One `checkout()` call over several steps |

## 11. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Monolith vs microservices | Monolith: simple to build and run, but released as one unit | Microservices: independent teams and scaling, but complex operations | Is our problem really team or scaling independence? |
| Shared vs separate databases | Shared: easy joins and transactions, but tightly coupled | Separate: free to change, but data must be synchronised | Who needs to change this schema? |
| Small vs large services | Small: focused, but more network calls | Large: fewer calls, but less independence | Do these parts usually change together? |
| Sync vs event-driven | Sync: easy to follow, but fails together | Events: loosely coupled, but harder to trace | Must the result be known now? |
| One model vs CQRS | One: simple and up to date | CQRS: each side optimised, but more parts and some delay | Are reads and writes really that different? |
| Current state vs event sourcing | State: simple queries | Events: full history, but much more complexity | Is the history itself a requirement? |
| Gateway vs BFF | Gateway: one shared entry point | BFF: fits each client, but more to maintain | How different are the clients? |
| Serverless vs always-on | Serverless: little to manage, pay per use | Always-on: steady speed and more control | Is traffic uneven or steady? |
| Rewrite vs strangler | Rewrite: clean start, but high risk and late feedback | Strangler: gradual and reversible, but two systems for a while | Can we stop new features during a rewrite? |
| Simple code vs abstraction | Simple: quick to read | Abstract: easier to swap parts, but more layers | Will this really change? |

## 12. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Distributed monolith | Services must be released together | Redraw boundaries, merge services, separate the data |
| Wrong boundaries | Every feature touches many services | Start modular, split when boundaries are stable |
| Chatty services | One page needs dozens of calls | Aggregate, batch, or merge the services |
| Queries across services | No joins | API composition, read models |
| Data consistency | Services disagree for a while | Sagas, outbox, clear "pending" states |
| Breaking changes | An update breaks consumers | Compatible changes, contract tests |
| Hard debugging | A request crosses many services | Tracing, correlation IDs, central logs |
| Heavy local setup | Running 20 services on a laptop | Contract tests, fakes, shared test environments |
| Unclear ownership | Nobody fixes a service | One owning team per service, a service catalogue |
| Over-engineering | More time on plumbing than on features | Ask which current problem each pattern solves |
| Unfinished migration | Two systems for ever | Track progress, set an end date, delete old code |

## 13. Worked example: a food delivery app

### Stage 1: a small team launches

One team of five needs to learn quickly what customers want.

**Choice:** a modular monolith with one PostgreSQL database and modules for restaurants, orders, payments and delivery.

**Why:** it is quick to change, and an order and its payment record can be saved in one transaction.

### Stage 2: growth

Problems appear:

- Driver locations create far more writes than everything else.
- The payments team needs stricter security and slower, more careful releases.

**Choice:** split out only those two parts.

```mermaid
flowchart LR
    C[Customer app] --> G[API gateway]
    D[Driver app] --> G
    G --> M[Modular monolith: restaurants, orders, delivery]
    G --> L[Location service]
    M -->|payment port| P[Payment service]
    M -->|outbox| T{{Order events}}
    T --> N[Notification function]
    L --> LD[(Location store)]
    M --> MD[(PostgreSQL)]
    P --> PD[(Payments DB)]
```

| Decision | Why | Cost |
|---|---|---|
| Keep the monolith for most features | They change together and load is normal | They are still released as one unit |
| Separate location service | Its write load is completely different | Another service to run |
| Separate payment service | Stronger isolation and its own release pace | Order and payment now need a saga |
| Serverless notifications | Traffic is uneven and the job is small | Cold starts, which are fine here |
| Circuit breaker on payments | A payment outage must not freeze the whole app | Users see "try again later" |

### Stage 3: many teams

If several teams start blocking each other, more modules can become services. Because the boundaries already exist, each split is smaller and safer.

**The lesson:** the architecture changes when a real problem appears, not before.

## 14. Choosing quickly

| Situation | Start with |
|---|---|
| New product, small team | Modular monolith |
| Teams blocking each other's releases | Split by business ability |
| One part has very different load | Move out that part only |
| Complex business rules | Hexagonal architecture |
| Simple CRUD | Layered architecture |
| Web and mobile need different data | BFF |
| Reads and writes are very different | CQRS |
| History is a legal or business need | Audit table first, then event sourcing |
| Replacing an old system | Strangler fig with an anti-corruption layer |
| One dependency is slow or unreliable | Timeout, circuit breaker, bulkhead |
| Small jobs with uneven traffic | Serverless |

**In an interview or design review,** state the choice, the reason and the cost: "I would start with a modular monolith because one team owns everything. The cost is that it scales as one unit, so I would keep clear module boundaries and split out a part when its load or team needs it."

## 15. Check yourself

Try answering before opening each one.

<details>
<summary>What is the difference between a modular monolith and a distributed monolith?</summary>

A modular monolith is one deployable unit with clear internal boundaries. A distributed monolith is several services so tightly coupled that they must be released together. The second has the network costs of microservices without the independence.
</details>

<details>
<summary>Two services share a database table. Why is this a problem?</summary>

Neither can safely change the table alone, and each can break the other's rules by writing to it. One service should own the table, and the other should use its API or events.
</details>

<details>
<summary>Your team wants an audit trail for account changes. Do you need event sourcing?</summary>

Probably not. An audit table written in the same transaction is simpler. Event sourcing is worth considering when you must rebuild state from history.
</details>

<details>
<summary>Why are a circuit breaker and a retry used together?</summary>

Retries handle short failures. If the failure continues, retries only add load, so the circuit breaker stops the calls until the service has had time to recover.
</details>

<details>
<summary>A team of four wants to start a new product with 12 microservices. What would you suggest?</summary>

Start with a modular monolith. Four people would spend much of their time on deployments, monitoring and network failures, and the right boundaries are not known yet. Split later if a clear need appears.
</details>
