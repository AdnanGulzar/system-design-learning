# System Design Learning

My notes on system design, written in plain language. For every option, the question is the same: **what is it, when would I use it, and what does it cost?**

## Notes

Read them in order, or jump to the topic you need.

| # | Topic | Covers | Worked example |
|---|---|---|---|
| 0 | [Important terms](00-important-terms.md) | A plain-language glossary of software and system terms | Reference only |
| 1 | [Communication](01-communication.md) | HTTP, REST, GraphQL, gRPC, real-time updates, handling failures | Placing an order |
| 2 | [Caching](02-caching.md) | Cache layers, strategies, eviction, invalidation | A product page |
| 3 | [Databases and storage](03-databases.md) | Database types, indexes, transactions, replication, sharding | An online shop |
| 4 | [Messaging and async processing](04-messaging.md) | Queues, streams, ordering, retries, outbox, sagas | Video upload |
| 5 | [Distributed systems](05-distributed-systems.md) | Time, consistency, CAP, Raft, locks, consistent hashing | A job scheduler |
| 6 | [Architecture styles and patterns](06-architecture-patterns.md) | Monoliths, microservices, DDD, CQRS, resilience, migration | A food delivery app |
| 7 | [Scalability and reliability](07-scalability-reliability.md) | Load balancing, autoscaling, rate limiting, disaster recovery | Concert ticket sale |
| 8 | [Security](08-security.md) | Login, permissions, encryption, secrets, common attacks | A patient portal |
| 9 | [Observability](09-observability.md) | Logs, metrics, traces, SLOs, alerts, incidents | Slow checkout |
| 10 | [Deployment and DevOps](10-deployment-devops.md) | CI/CD, containers, Kubernetes, canaries, feature flags | Releasing a new checkout |
| 11 | [Cloud and AWS](11-cloud-aws.md) | Regions, networking, compute, storage, IAM, cost | A photo sharing app |
| 12 | [Testing](12-testing.md) | Test types, contract tests, load tests, fault injection | A payment service |

## How each note is organised

Notes 1 to 12 follow the same structure:

- The main ideas, with diagrams
- **Trade-offs:** what each choice gives you and what it costs
- **Challenges:** what goes wrong and how to handle it
- A worked example
- A "choosing quickly" table
- Questions to check yourself, with hidden answers

## How to study with these

1. Read one note and redraw its main diagram from memory.
2. Answer the questions at the end before opening the answers.
3. Try the worked example yourself, then compare your choices.
4. Explain each choice in one sentence: the choice, the reason and the cost.

## Coming next

- Practice problems, such as a URL shortener, a news feed and a chat app

## About these notes

These are learning notes, written with help from AI. They may contain mistakes, so check important details against official documentation. Corrections are welcome: please open an issue.
