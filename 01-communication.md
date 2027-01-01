# How Communication Works in System Design

A system is a set of separate programs (browsers, services, databases, queues) that only work together by sending messages over a network. This note covers how those messages travel, the styles you can choose from, and what to do when delivery fails.

For every option, ask: **what is it, when would I use it, and what does it cost me?**

## Contents

1. [What happens when you open a URL](#1-what-happens-when-you-open-a-url)
2. [Transport: TCP, UDP and QUIC](#2-transport-tcp-udp-and-quic)
3. [HTTP and its versions](#3-http-and-its-versions)
4. [Synchronous vs asynchronous](#4-synchronous-vs-asynchronous)
5. [API styles: REST, GraphQL and gRPC](#5-api-styles-rest-graphql-and-grpc)
6. [Real-time updates](#6-real-time-updates)
7. [Messaging: queues and pub/sub](#7-messaging-queues-and-pubsub)
8. [What sits between client and service](#8-what-sits-between-client-and-service)
9. [When communication fails](#9-when-communication-fails)
10. [Worked example: placing an order](#10-worked-example-placing-an-order)
11. [Trade-offs and challenges](#11-trade-offs-and-challenges)
12. [Choosing quickly](#12-choosing-quickly)
13. [Check yourself](#13-check-yourself)

## 1. What happens when you open a URL

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS resolver
    participant L as Load balancer
    participant S as App server
    participant DB as Database

    B->>D: Where is shop.example.com?
    D-->>B: 203.0.113.10
    B->>L: TCP handshake
    B->>L: TLS handshake (HTTPS)
    B->>L: GET /products/42
    L->>S: Forward to a healthy server
    S->>DB: Query product 42
    DB-->>S: Row
    S-->>L: 200 OK + JSON
    L-->>B: 200 OK + JSON
```

1. **DNS** turns the name into an IP address. The answer is cached for its TTL.
2. **TCP** opens a reliable connection, which costs one round trip.
3. **TLS** checks the server's certificate and agrees encryption keys. TLS 1.3 adds one more round trip for a new connection.
4. **HTTP** carries the request and the response.

Steps 1 to 3 happen before any useful data moves. If a round trip takes 100 ms, TCP and TLS alone cost about 200 ms. That is why systems reuse connections (**keep-alive**, **connection pooling**) and place servers near users (**CDN**).

Here the load balancer ends the TLS connection, a common setup called **TLS termination**.

## 2. Transport: TCP, UDP and QUIC

| | TCP | UDP | QUIC |
|---|---|---|---|
| Delivery | Reliable, retransmits lost data | Best effort, packets may be lost | Reliable by default |
| Order | Ordered | No guarantee | Ordered within each stream |
| Setup | Handshake, then TLS separately | None | Transport and TLS handshakes combined |
| Used for | Web, databases, email | DNS, live voice/video, games | HTTP/3 |

Use TCP when every byte matters. Use UDP when late data is worthless: in a live call, resending audio from two seconds ago does not help.

## 3. HTTP and its versions

HTTP is a request/response protocol. It is **stateless**: each request carries everything the server needs, such as an auth token. Any server can therefore handle any request, which makes it easy to add more servers.

| Version | Main idea | Limitation |
|---|---|---|
| HTTP/1.1 | Reuses connections | In practice, one request at a time per connection |
| HTTP/2 | Many parallel streams on one connection | One lost TCP packet stalls every stream |
| HTTP/3 | Runs over QUIC, so loss only stalls the affected stream | Some networks block UDP, so a fallback is needed |

### Methods

A method is **idempotent** if repeating the request leaves the server in the same state as sending it once. This decides whether a retry is safe.

| Method | Purpose | Idempotent? |
|---|---|---|
| GET | Read | Yes |
| POST | Create or trigger an action | No |
| PUT | Replace | Yes |
| PATCH | Partly update | Not guaranteed |
| DELETE | Remove | Yes |

### Status codes

| Range | Meaning | Examples |
|---|---|---|
| 2xx | Success | 200 OK, 201 Created, 202 Accepted |
| 3xx | Look elsewhere, or use your cache | 301 Moved Permanently, 304 Not Modified |
| 4xx | Problem with the request | 400 Bad Request, 401 Unauthorized, 404 Not Found, 429 Too Many Requests |
| 5xx | Problem on the server side | 500 Internal Server Error, 503 Service Unavailable |

## 4. Synchronous vs asynchronous

This is usually the most important communication decision in a design.

**Synchronous:** the caller waits for the answer, like a phone call.

**Asynchronous:** the caller hands over a message and carries on, like sending a text.

```mermaid
flowchart LR
    subgraph Synchronous
        A[Order service] -->|request| B[Payment service]
        B -->|response| A
    end
    subgraph Asynchronous
        C[Order service] -->|publish| Q[(Queue)]
        Q -->|consume later| E[Email service]
    end
```

| | Synchronous | Asynchronous |
|---|---|---|
| Result | Immediate | Later |
| If the receiver is down | The call fails | The message waits in the queue |
| Traffic spikes | Hit the receiver directly | Absorbed by the queue |
| Debugging | Easier to follow | Harder, needs tracing across services |
| Data | Easier to keep consistent | Often eventually consistent |
| Use for | Login, loading a page, checking stock | Email, video processing, analytics |

**Rule of thumb:** if the user needs the result to continue, use synchronous. Otherwise, consider asynchronous.

### Why long synchronous chains hurt

If A calls B, B calls C, and so on, latencies add up and availabilities multiply. Five services that are each 99.9% available, all required and failing independently, give:

```text
0.999^5 ≈ 0.995  →  about 99.5% available
```

That is roughly 44 hours of downtime a year instead of about 9.

## 5. API styles: REST, GraphQL and gRPC

**REST** models the system as resources with URLs:

```http
GET /users/42/orders?limit=20
```

**GraphQL** lets the client ask for exactly the fields it needs:

```graphql
query {
  user(id: 42) {
    name
    orders(first: 20) { id total }
  }
}
```

**gRPC** calls a remote function defined in a strict contract:

```protobuf
service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
}
```

| Style | Best for | Cost |
|---|---|---|
| REST | Public APIs, CRUD, easy HTTP caching | Over-fetching, or many round trips |
| GraphQL | Many client types needing different data | Harder caching and query cost control |
| gRPC | Fast internal service-to-service calls, streaming | Binary payloads; browsers need a proxy layer such as gRPC-Web |

A common combination is REST or GraphQL for outside clients and gRPC between internal services.

## 6. Real-time updates

In plain HTTP the client always asks first. These options get new data to the client sooner:

| Option | How it works | Best for | Cost |
|---|---|---|---|
| Short polling | Client asks every few seconds | Simple, infrequent updates | Many wasted requests |
| Long polling | Server holds the request until it has data | Fallback when other options are blocked | Ties up open requests |
| Server-Sent Events | Server streams over one HTTP response | Feeds, notifications, LLM output | Server-to-client only |
| WebSocket | One long-lived, two-way connection | Chat, games, collaborative editing | Stateful connections are harder to scale |
| Webhook | A server calls your server's URL on an event | Payment and GitHub events | Needs signature checks, retries and duplicate handling |

**Scaling WebSockets:** if Alice is connected to server 1 and Bob to server 2, server 1 cannot reach Bob directly. A common fix is a shared pub/sub layer, such as Redis, that passes messages between servers.

## 7. Messaging: queues and pub/sub

A **broker** sits between sender and receiver, so neither needs to know about the other or be online at the same time.

```mermaid
flowchart LR
    P1[Producer] --> Q[(Queue)]
    Q -->|job 1| W1[Worker 1]
    Q -->|job 2| W2[Worker 2]

    P2[Producer] --> T{{Topic}}
    T -->|copy| S1[Email service]
    T -->|copy| S2[Analytics service]
```

- **Queue:** each message is meant for one worker. Use it to share out work. Examples: Amazon SQS, RabbitMQ.
- **Pub/sub:** every subscriber gets its own copy. Use it to announce events. Example: Amazon SNS.
- **Event log:** messages are kept for a set period and can be replayed. Example: Apache Kafka.

### Delivery guarantees

| Guarantee | Meaning | Risk |
|---|---|---|
| At most once | Sent once, never retried | Messages can be lost |
| At least once | Retried until acknowledged | Messages can be duplicated |
| Exactly once | Each message takes effect once | Only within specific limits, and adds complexity |

**At least once plus an idempotent consumer** is the usual practical choice. For example, the consumer stores processed message IDs and skips any it has already seen.

A **dead-letter queue** holds messages that keep failing, so one bad message does not block the rest.

## 8. What sits between client and service

| Component | Job |
|---|---|
| CDN | Serves cached content from a location near the user |
| Load balancer | Spreads traffic over healthy servers |
| Reverse proxy | Fronts servers; handles TLS, caching, compression and routing |
| API gateway | One entry point for auth, rate limiting and routing |
| Service discovery | Finds the current addresses of a service |
| Service mesh | Handles mTLS, retries and traffic rules between services |

**L4 vs L7 load balancing:** L4 routes by IP and port, so it is fast but cannot see the request. L7 understands HTTP, so it can route `/api` and `/images` to different places, at the cost of more work per request.

These roles overlap, and one product can play several of them. Small systems rarely need a service mesh.

## 9. When communication fails

Networks lose, delay and duplicate messages. The hardest case is a **timeout**, because the caller cannot tell which of these happened:

- The request never arrived.
- The request is still being processed.
- The work finished, but the response was lost.

| Technique | What it does |
|---|---|
| Timeout | Stops waiting, so threads and connections are not held forever |
| Retry with exponential backoff and jitter | Waits longer each time, with randomness so clients do not all retry together |
| Idempotency key | Lets the server recognise a repeated request |
| Circuit breaker | Stops calling a failing service for a while, then tests it again |
| Rate limiting | Rejects excess traffic, usually with a 429 |
| Fallback | Returns something useful, such as cached data |

**Example:** a payment request times out and the client retries. Without protection, the customer may be charged twice. With an idempotency key, the server sees the same key and returns the original result:

```http
POST /payments
Idempotency-Key: 7f3c2a10-5b1e-4c55-9f0e-2d8a6c1b9e44
```

Retry only temporary failures, such as a 503 or a timeout, and limit the number of attempts. Retrying a 400 will fail every time.

## 10. Worked example: placing an order

```mermaid
flowchart LR
    U[Mobile app] -->|HTTPS / REST| G[API gateway]
    G --> O[Order service]
    O -->|gRPC| I[Inventory service]
    O -->|gRPC| P[Payment service]
    O -->|OrderPlaced event| K{{Event topic}}
    K --> E[Email service]
    K --> A[Analytics service]
    K --> S[Shipping service]
```

| Step | Choice | Why |
|---|---|---|
| App to gateway | REST over HTTPS | Simple and works with every client |
| Check stock and take payment | Synchronous gRPC | The user must know whether the order succeeded |
| Email, analytics, shipping | Asynchronous event | The user does not need to wait for them |

If the email service is down, orders still succeed and the email goes out later. If payment is down, the order cannot complete, so that call needs a timeout, an idempotency key and a clear error message.

**A subtle problem:** the order service could save the order and crash before publishing the event. The **transactional outbox** pattern solves this by saving the order and the event in the same database transaction. A separate process then publishes the saved event.

## 11. Trade-offs and challenges

No communication choice is free. Each one gives you something and takes something away.

### Key trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Sync vs async | Sync: immediate answer, simple flow, but services depend on each other being up | Async: absorbs spikes and failures, but results come later and are harder to trace | Does the user need the result now? |
| Strong vs eventual consistency | Strong: everyone sees the latest data, but more coordination and latency | Eventual: faster and more available, but reads may be stale | What breaks if the data is a few seconds old? |
| JSON vs binary (Protobuf) | JSON: readable and works everywhere, but larger and slower to parse | Protobuf: small and fast, but needs shared schemas and tooling | Is this a public API or a busy internal call? |
| Push vs pull | Push: low latency, but can overwhelm a slow receiver | Pull: receiver sets its own pace, but adds delay or empty requests | Who should control the speed? |
| Stateless vs stateful connections | Stateless: easy to scale and replace servers, but repeats context on each request | Stateful: fast two-way updates, but harder to balance, deploy and recover | Do I really need a live connection? |
| Many small calls vs one large call | Small: flexible and reusable, but adds round trips | Large: fewer round trips, but may send unused data | How slow is the network between them? |
| Direct calls vs a broker | Direct: fewer parts and lower latency, but tighter coupling | Broker: loose coupling, but one more critical system to run | Will more services need this data later? |

### Common challenges

| Challenge | Why it happens | How to handle it |
|---|---|---|
| Partial failure | One service fails while the others keep running | Timeouts, circuit breakers, fallbacks |
| Cascading failure | Callers wait on a slow service until they run out of threads or connections | Short timeouts, separate resource pools (bulkheads), load shedding |
| Duplicate messages | Retries and at-least-once delivery | Idempotent consumers, idempotency keys |
| Out-of-order messages | Parallel consumers, partitions and retries | Partition by a key such as order ID; use version numbers |
| Growing backlog | Producers are faster than consumers | Add consumers, apply backpressure, alert on queue lag |
| Data spread over services | One database transaction cannot easily cover them all | Saga pattern (undo steps with compensating actions), transactional outbox |
| Breaking API changes | Services are deployed at different times | Backward-compatible changes, versioning, contract tests |
| Hard debugging | One request crosses many services | Correlation IDs, distributed tracing, central logs |
| Security between services | Internal networks are not automatically safe | TLS or mTLS, service authentication, least privilege |

### Trade-offs in the order example

- **Payment is synchronous.** The user gets a clear answer, but checkout is only as available as the payment service.
- **Email is asynchronous.** Checkout stays fast, but the confirmation may arrive late.
- **Stock and payment are separate services.** Each can scale alone, but if payment fails after stock is reserved, the system must release that stock. This is a saga with a compensating action.

**In an interview or design review,** state the choice, the reason and the cost: "I would use a queue here because email can wait. The cost is possible duplicates, so the consumer must be idempotent."

## 12. Choosing quickly

| Need | Start with |
|---|---|
| Public API | REST |
| Different clients needing different fields | GraphQL |
| Fast internal calls | gRPC |
| Two-way real-time | WebSocket |
| One-way server updates | Server-Sent Events |
| Notify another company's system | Webhook |
| Slow background work | Queue |
| Many services reacting to one event | Pub/sub |

## 13. Check yourself

Try answering before opening each one.

<details>
<summary>Why does a stateless service scale more easily than a stateful one?</summary>

Any server can handle any request, so you can add or remove servers freely. With state held on one server, a client has to return to that server, or the state has to be shared.
</details>

<details>
<summary>A user uploads a video that takes 10 minutes to process. How should the API respond?</summary>

Store the upload, put a job on a queue, and return `202 Accepted` with a job ID. The client then polls a status URL or receives an update when the job finishes.
</details>

<details>
<summary>You need to stream live sports scores to a web page. WebSocket or SSE?</summary>

SSE is a good first choice, because data only flows from server to client. WebSocket is worth its extra complexity when the client also sends frequent messages.
</details>

<details>
<summary>Your queue delivers at least once. What must the consumer do?</summary>

Handle duplicates safely, for example by recording processed message IDs or using operations that have the same effect when repeated.
</details>

<details>
<summary>Why can retries make an outage worse?</summary>

They add traffic to a service that is already struggling. Backoff, jitter, retry limits and circuit breakers reduce that extra load.
</details>
