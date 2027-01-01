# Important Terms in Software and Systems

A plain-language glossary of the words you will meet most often in software and system design. Use it as a reference: you do not need to memorise it.

**How to learn a term:** say what it is, give an example, and name what it costs or what it is often confused with.

## Contents

1. [Terms people often mix up](#1-terms-people-often-mix-up)
2. [Performance and scale](#2-performance-and-scale)
3. [Reliability](#3-reliability)
4. [Computer basics](#4-computer-basics)
5. [Software and code](#5-software-and-code)
6. [Networking and APIs](#6-networking-and-apis)
7. [Data and databases](#7-data-and-databases)
8. [Caching](#8-caching)
9. [Messaging](#9-messaging)
10. [Distributed systems](#10-distributed-systems)
11. [Architecture](#11-architecture)
12. [Testing](#12-testing)
13. [Deployment and infrastructure](#13-deployment-and-infrastructure)
14. [Monitoring and operations](#14-monitoring-and-operations)
15. [Security](#15-security)
16. [Planning and design](#16-planning-and-design)
17. [Numbers worth knowing](#17-numbers-worth-knowing)
18. [Check yourself](#18-check-yourself)

## 1. Terms people often mix up

If you only read one section, read this one.

| Terms | The difference |
|---|---|
| Latency vs throughput | Time for one request vs number of requests per second |
| Bandwidth vs throughput | The most a link can carry vs what it actually carries |
| Performance vs scalability | How fast it is now vs how well it copes with growth |
| Availability vs reliability | Is it up? vs does it work correctly over time? |
| Availability vs durability | Can I reach my data now? vs will it still exist later? |
| Fault vs failure | One part goes wrong vs the whole service stops working for users |
| Concurrency vs parallelism | Handling many tasks by switching between them vs running them at the same moment |
| Process vs thread | A running program with its own memory vs a worker inside it that shares that memory |
| Authentication vs authorisation | Who are you? vs what are you allowed to do? |
| Encryption vs hashing | Can be reversed with a key vs designed not to be reversed |
| Encoding vs encryption | Changes the format, no secrecy vs hides the content |
| Replication vs sharding | Copies of the same data vs different parts of the data |
| Replication vs backup | A live copy, including mistakes vs a saved copy from an earlier time |
| Library vs framework | Your code calls it vs it calls your code |
| Continuous delivery vs deployment | Always ready to release vs released automatically |
| Deploy vs release | Put the code on servers vs let users use it |
| Monitoring vs observability | Watching for known problems vs being able to investigate unknown ones |
| SLI vs SLO vs SLA | What you measure vs your target vs your promise to customers |
| RPO vs RTO | How much data you can lose vs how long you can be down |
| Forward vs reverse proxy | Acts for clients vs acts for servers |

## 2. Performance and scale

| Term | Meaning | Example or note |
|---|---|---|
| Latency | Time to serve one request | 120 ms to load a profile |
| Throughput | Work done per unit of time | 2,000 requests per second |
| Percentile (p50, p95, p99) | The value that this share of requests stays within | p99 of 800 ms: 99% finish within 800 ms |
| Tail latency | The slowest few requests | Matters most when one page makes many calls |
| Bottleneck | The part that limits the whole system | A busy database behind idle servers |
| Scalability | Handling more load by adding resources | Adding servers as users grow |
| Vertical scaling | Using a bigger machine | More CPU and memory |
| Horizontal scaling | Using more machines | 3 servers become 10 |
| Elasticity | Growing and shrinking automatically with demand | Fewer servers at night |
| Stateless | The server keeps nothing between requests | Any server can handle any request |
| Load balancer | Spreads traffic over servers | NGINX, AWS ALB |
| Little's law | Items in progress = arrival rate × time each takes | 100 per second × 0.2 s = 20 in progress |
| Amdahl's law | Work that cannot run in parallel limits the speed-up | If 10% is serial, 10 times is the limit |

More: [Scalability and reliability](07-scalability-reliability.md)

## 3. Reliability

| Term | Meaning | Example or note |
|---|---|---|
| Availability | Share of time the system is usable | 99.9% is about 8.8 hours down a year |
| Reliability | Working correctly over time | |
| Durability | Saved data is not lost | |
| Fault tolerance | Continuing to work when a part fails | |
| Redundancy | Having spare copies of a part | Two load balancers |
| Single point of failure (SPOF) | One part whose failure stops everything | The only database server |
| Failover | Switching to a standby | A replica becomes the leader |
| Graceful degradation | Offering less instead of failing | Hide recommendations, keep checkout |
| Timeout | The longest you will wait for a reply | |
| Exponential backoff | Waiting longer after each failed retry | 1 s, 2 s, 4 s |
| Jitter | Randomness added to a delay | Stops clients retrying together |
| Circuit breaker | Stops calls to a failing service for a while | |
| Bulkhead | Separate resources, so one problem cannot use them all | |
| Rate limiting | Limiting requests per client | 100 per minute |
| Blast radius | How much is affected when something fails | |
| Disaster recovery | The plan for restoring service after a major failure | |

## 4. Computer basics

| Term | Meaning | Example or note |
|---|---|---|
| CPU core | The part that runs instructions | 8 cores can run 8 threads at the same moment, or more with hardware threading |
| RAM | Fast memory that is lost when power goes off | |
| Disk (SSD, HDD) | Slower storage that keeps data | |
| Operating system | Manages hardware and programs | Linux, Windows |
| Process | A running program with its own memory | |
| Thread | A line of work inside a process | |
| Context switch | The CPU moving from one task to another | Has a small cost |
| I/O | Reading or writing outside the CPU and memory | Disk, network |
| CPU-bound / I/O-bound | Limited by calculation / limited by waiting | Video encoding / calling an API |
| Blocking | Waiting until an operation finishes | |
| Race condition | The result depends on timing | Two threads update one counter |
| Deadlock | Tasks wait for each other for ever | |
| Mutex (lock) | Lets one task at a time use something | |
| Memory leak | Memory that is never released | Usage grows until a crash |
| Garbage collection | Automatic clearing of unused memory | Can cause short pauses |

## 5. Software and code

| Term | Meaning | Example or note |
|---|---|---|
| Algorithm | Steps for solving a problem | Binary search |
| Data structure | A way of organising data | Array, hash map, tree |
| Big O | How work grows as the input grows | O(n): double the input, about double the work |
| Abstraction | Hiding details behind a simpler idea | `save(user)` hides the SQL |
| Interface | What something offers, without how it works | |
| Encapsulation | Keeping internal details private | |
| Dependency | Something your code needs in order to work | A library or service |
| Dependency injection | Passing dependencies in, not creating them inside | Makes testing easier |
| Coupling | How much parts depend on each other | Aim for low |
| Cohesion | How well the things inside a part belong together | Aim for high |
| Refactoring | Improving code without changing what it does | |
| Technical debt | Shortcuts that make later work slower | |
| Legacy code | Older code that is still needed but hard to change | |
| Compiler / interpreter | Translates code before running / runs it more directly | Many languages mix both |
| SDK | Tools and libraries for using a platform | |
| Version control | Keeps the history of code changes | Git |
| Pull request | A proposed change for others to review | |
| Semantic versioning | Versions as major.minor.patch | 2.0.0 signals a breaking change |

## 6. Networking and APIs

| Term | Meaning | Example or note |
|---|---|---|
| Client / server | The one that asks / the one that answers | |
| Protocol | Agreed rules for communicating | HTTP, TCP |
| IP address / port | Finds a machine / finds a program on it | `203.0.113.10:443` |
| DNS | Turns names into IP addresses | |
| TCP / UDP | Reliable and ordered / fast with no guarantees | |
| TLS | Encrypts data in transit | The S in HTTPS |
| Round trip (RTT) | Time for a message to go and a reply to return | |
| API | A defined way for programs to talk | |
| Endpoint | One address in an API | `GET /users/42` |
| REST | An API style built on resources and HTTP | |
| GraphQL | The client asks for exactly the fields it needs | |
| RPC / gRPC | Calling a function on another machine / a popular framework for it | |
| WebSocket | A long-lived, two-way connection | Chat |
| Webhook | A server calls your URL when something happens | Payment completed |
| Payload | The actual data in a message | |
| Serialisation | Turning objects into bytes or text to send or store | JSON, Protobuf |
| Idempotent | Repeating it has the same effect as doing it once | Makes retries safe |
| Pagination | Returning results in parts | 20 per page |
| CDN | Servers near users that hold copies of content | |
| API gateway | One entry point for routing, auth and limits | |

More: [Communication](01-communication.md)

## 7. Data and databases

| Term | Meaning | Example or note |
|---|---|---|
| Schema | The structure of the data | Tables, columns, types |
| Primary key | Uniquely identifies a row | `users.id` |
| Foreign key | Points to a row in another table | `orders.user_id` |
| CRUD | Create, read, update, delete | |
| SQL / NoSQL | Relational databases / a broad group of others | PostgreSQL / MongoDB |
| Index | Extra structure that speeds up finding rows | Slows writes a little |
| Query plan | How the database will run a query | `EXPLAIN` |
| Transaction | Changes that all happen or none do | A money transfer |
| ACID | Atomicity, consistency, isolation, durability | |
| BASE | Basically available, soft state, eventual consistency | A looser approach than ACID |
| Isolation level | How much concurrent transactions can affect each other | Read committed |
| Normalisation | Storing each fact once | |
| Denormalisation | Copying data to make reads faster | |
| Replica | A copy of the database | Used for reads and failover |
| Replication lag | How far a replica is behind | |
| Sharding | Splitting data across machines | By `user_id` |
| Migration | A controlled change to the schema or data | |
| ORM | Maps objects in code to database tables | |
| N+1 problem | One query, then one more for each result | |
| OLTP / OLAP | Everyday operations / large-scale analysis | |
| Data warehouse / data lake | Organised data for analysis / raw data of any kind | |
| ETL | Extract, transform, load | Moves data between systems |
| Object storage | Files stored and fetched by key | Amazon S3 |

More: [Databases and storage](03-databases.md)

## 8. Caching

| Term | Meaning | Example or note |
|---|---|---|
| Cache | A faster copy of data | Redis |
| Hit / miss | Found in the cache / not found | |
| Hit ratio | Share of lookups that are hits | |
| TTL | How long an entry stays valid | 5 minutes |
| Eviction | Removing entries to make space | LRU removes the least recently used |
| Invalidation | Removing data that is out of date | |
| Cache-aside | The app checks the cache, then the database | |
| Stampede | Many requests rebuild the same entry at once | |
| Cold / warm cache | Empty / already filled | |

More: [Caching](02-caching.md)

## 9. Messaging

| Term | Meaning | Example or note |
|---|---|---|
| Synchronous / asynchronous | Wait for the answer / carry on without it | |
| Queue | Holds work until a worker is ready | |
| Producer / consumer | Sends messages / processes them | |
| Broker | The system in the middle that holds messages | Kafka, RabbitMQ |
| Pub/sub | Every subscriber gets a copy | |
| Event | A record that something happened | `OrderPlaced` |
| Stream | An ordered log of events that can be read again | |
| Partition | One ordered part of a stream | |
| Acknowledgement | "I have finished with this message" | |
| At least once | May be delivered more than once | Needs idempotent consumers |
| Dead-letter queue | Holds messages that keep failing | |
| Backpressure | Slowing the sender when the receiver is too busy | |
| Saga | Steps across services, each with an undo action | |
| Outbox | Saves data and its event together, then publishes | |

More: [Messaging and async processing](04-messaging.md)

## 10. Distributed systems

| Term | Meaning | Example or note |
|---|---|---|
| Node | One machine or process in the system | |
| Cluster | Nodes that work together | |
| Network partition | Nodes are running but cannot reach each other | |
| Strong consistency | Reads always see the latest finished write | |
| Eventual consistency | Copies match in the end if writes stop | Like counts |
| CAP theorem | During a partition, choose consistency or availability | |
| PACELC | CAP, plus: otherwise choose latency or consistency | |
| Consensus | Nodes agreeing on one value despite failures | Raft |
| Quorum | The number of nodes that must agree | 2 of 3 |
| Leader election | Choosing one node to be in charge | |
| Split brain | Two nodes both act as leader | |
| Heartbeat | A regular "I am alive" message | |
| Clock skew | Clocks on different machines disagree | |
| Lease | A lock that expires | |
| Consistent hashing | Spreads keys so that few move when nodes change | |

More: [Distributed systems](05-distributed-systems.md)

## 11. Architecture

| Term | Meaning | Example or note |
|---|---|---|
| Monolith | One application, deployed as one unit | |
| Modular monolith | One unit with clear internal boundaries | A good default |
| Microservices | Small services deployed independently | |
| Event-driven | Parts react to events | |
| Serverless | The provider runs your code on demand | AWS Lambda |
| Frontend / backend | What users see / what runs behind it | |
| Middleware | Code or software between two parts | Checks login before a handler runs |
| Domain | The business area the software serves | |
| Bounded context | An area where each word has one meaning | |
| CQRS | Separate models for reads and writes | |
| Event sourcing | Storing every change instead of only the latest state | |
| Strangler fig | Replacing an old system piece by piece | |
| Multi-tenant | One system serving many separate customers | |
| Vendor lock-in | Being hard to move away from a provider | |

More: [Architecture styles and patterns](06-architecture-patterns.md)

## 12. Testing

| Term | Meaning | Example or note |
|---|---|---|
| Unit test | Tests one small piece alone | |
| Integration test | Tests parts working together | Code with a real database |
| End-to-end test | Tests a full user journey | Sign up, buy, get a receipt |
| Contract test | Checks that two services agree on their API | |
| Regression | Something that used to work is now broken | |
| Smoke test | A quick check that the basics work | After a deployment |
| Load test | Checks behaviour under expected traffic | |
| Mock / stub / fake | Checks how it was called / returns fixed answers / a simple working version | |
| Code coverage | Share of code that tests run | High coverage does not prove good tests |
| Flaky test | Sometimes passes and sometimes fails | |
| TDD | Writing the test before the code | |

More: [Testing](12-testing.md)

## 13. Deployment and infrastructure

| Term | Meaning | Example or note |
|---|---|---|
| Environment | A separate place to run the system | Development, staging, production |
| CI | Merging often, with automatic builds and tests | |
| CD | Continuous delivery or continuous deployment | |
| Pipeline | The automatic steps from code to release | |
| Artifact | The built result you deploy | A container image |
| Virtual machine | A full computer simulated in software | |
| Container | An app packaged with what it needs, sharing the host's kernel | Docker |
| Orchestration | Running and managing many containers | Kubernetes |
| Infrastructure as code | Servers and networks defined in files | Terraform |
| Rollback | Returning to the previous version | |
| Blue-green deployment | Two environments; switch traffic between them | |
| Canary release | Trying a new version on a few users first | |
| Feature flag | Turns a feature on or off without a deployment | |
| Region / availability zone | A geographic area / a separate site within it | |
| IaaS / PaaS / SaaS | Rent machines / rent a platform / rent finished software | |

More: [Deployment and DevOps](10-deployment-devops.md)

## 14. Monitoring and operations

| Term | Meaning | Example or note |
|---|---|---|
| Logs | Records of events | "Payment failed for order 42" |
| Metrics | Numbers measured over time | Errors per minute |
| Traces | The path of one request through services | |
| Alert | A message that something needs attention | |
| SLI / SLO / SLA | Measurement / target / customer contract | |
| Error budget | How much failure the SLO allows | A 99.9% SLO allows 0.1% |
| On-call | Being responsible for responding to problems | |
| Incident | An unplanned problem that affects the service | |
| MTTR | Average time to recover | Sometimes "repair" or "resolve" |
| Runbook | Step-by-step instructions for a task or problem | |
| Root cause | The underlying reason for a problem | There is often more than one |
| Postmortem | A review after an incident | Best without blame |
| Toil | Repeated manual work that could be automated | |

More: [Observability](09-observability.md)

## 15. Security

| Term | Meaning | Example or note |
|---|---|---|
| Authentication | Proving who you are | Password, passkey |
| Authorisation | Checking what you may do | Only admins can delete |
| MFA | Two or more kinds of proof | Password and phone |
| Session / token | How a system remembers you are logged in | |
| JWT | A signed token that carries claims | Usually readable, so keep secrets out |
| OAuth 2.0 | Lets an app act for you without your password | |
| OpenID Connect | Adds login to OAuth 2.0 | "Sign in with Google" |
| Encryption in transit / at rest | Protects data while moving / while stored | |
| Salt | Random data added before hashing a password | |
| Secret | Something that must stay private | API key; never put it in Git |
| Least privilege | Giving only the access that is needed | |
| Zero trust | Checking every request, even inside the network | |
| SQL injection | Input is run as part of a database query | Prevent with parameterised queries |
| XSS | An attacker's script runs in another user's browser | |
| CSRF | A site tricks your browser into an unwanted action | |
| DDoS | Flooding a service from many machines | |
| Vulnerability / exploit | A weakness / a way of using it | |
| Personal data (PII) | Information that can identify a person | Protected by laws such as GDPR |

More: [Security](08-security.md)

## 16. Planning and design

| Term | Meaning | Example or note |
|---|---|---|
| Functional requirement | What the system must do | Users can upload a photo |
| Non-functional requirement | How well it must do it | Uploads finish within 3 seconds |
| Constraint | A limit you must accept | Budget, law, deadline |
| Trade-off | Giving up one thing to get another | Speed for freshness |
| High-level design (HLD) | The main parts and how they connect | |
| Low-level design (LLD) | The details inside one part | Classes, functions |
| Back-of-envelope estimate | A quick, rough calculation | |
| MVP | The smallest version that is useful to test | |
| ADR | A short record of a design decision and its reasons | |
| Edge case | An unusual situation | An empty basket |
| Happy path | When everything goes right | |
| Backward compatible | New versions still work with old clients | |
| Deprecated | Still works, but will be removed | |

## 17. Numbers worth knowing

These are rough sizes for estimates, not exact values. Real hardware varies.

| Operation | About |
|---|---|
| Read from memory | 100 ns |
| Read from an SSD | 100 µs (1,000 times slower than memory) |
| Round trip within a data centre | 0.5 ms |
| Round trip between continents | 150 ms |

| Unit | Bytes |
|---|---|
| KB | 1 thousand |
| MB | 1 million |
| GB | 1 billion |
| TB | 1 trillion |
| PB | 1,000 TB |

**A day has 86,400 seconds**, so round it to 100,000 for quick estimates:

```text
10 million requests a day ÷ 100,000 ≈ 100 per second on average
Peak at 5 times the average          ≈ 500 per second

1 million photos a day × 2 MB = 2 TB a day ≈ 730 TB a year
```

## 18. Check yourself

Try answering before opening each one.

<details>
<summary>A service answers in 50 ms but can only handle 10 requests per second. Describe it using two terms.</summary>

It has low latency and low throughput.
</details>

<details>
<summary>A user is logged in but sees "You cannot view this page". Which check failed?</summary>

Authorisation. Authentication worked, because the system knows who the user is.
</details>

<details>
<summary>Your storage is down for an hour, but no files are lost. Which property suffered?</summary>

Availability. Durability was kept.
</details>

<details>
<summary>Why should passwords be hashed and not encrypted?</summary>

Encrypted passwords can be recovered by anyone who gets the key. The system only needs to check a password, not read it, so it should store a salted hash made with a slow password-hashing algorithm such as Argon2id or bcrypt.
</details>

<details>
<summary>A button is pressed twice and the customer is charged twice. Which property was missing?</summary>

Idempotency. With an idempotency key, the second request would return the first result.
</details>
