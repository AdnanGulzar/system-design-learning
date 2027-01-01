# How Messaging and Async Processing Work in System Design

Messaging lets one part of a system hand work to another without waiting for it. This keeps requests fast and absorbs traffic spikes. In return, you have to deal with delays, duplicates and messages that arrive out of order.

Previous notes: [Communication](01-communication.md) · [Caching](02-caching.md) · [Databases](03-databases.md)

The communication note introduces [sync vs async](01-communication.md#4-synchronous-vs-asynchronous) and [delivery guarantees](01-communication.md#7-messaging-queues-and-pubsub). This one goes deeper.

## Contents

1. [Why use messaging?](#1-why-use-messaging)
2. [Queue, pub/sub or stream?](#2-queue-pubsub-or-stream)
3. [The life of a message](#3-the-life-of-a-message)
4. [Inside a stream: partitions and consumer groups](#4-inside-a-stream-partitions-and-consumer-groups)
5. [Ordering](#5-ordering)
6. [Duplicates and idempotent consumers](#6-duplicates-and-idempotent-consumers)
7. [Retries and dead-letter queues](#7-retries-and-dead-letter-queues)
8. [Backlogs and backpressure](#8-backlogs-and-backpressure)
9. [Transactional outbox](#9-transactional-outbox)
10. [Sagas](#10-sagas)
11. [Designing events](#11-designing-events)
12. [Batch and stream processing](#12-batch-and-stream-processing)
13. [Trade-offs](#13-trade-offs)
14. [Challenges](#14-challenges)
15. [Worked example: video upload](#15-worked-example-video-upload)
16. [Choosing quickly](#16-choosing-quickly)
17. [Check yourself](#17-check-yourself)

## 1. Why use messaging?

| Benefit | Example |
|---|---|
| Faster responses | Return to the user now, send the email later |
| Load levelling | A queue holds a spike while workers continue at a steady pace |
| Loose coupling | A new service can subscribe without changing the sender |
| Resilience | Work waits while a consumer is down |

**Avoid it when** the caller needs the answer now, or when a simple function call or scheduled job would do. A broker is another critical system to run, monitor and secure.

**Commands and events are different:**

- A **command** asks for something: `SendInvoice`. It normally has one handler.
- An **event** says something happened: `OrderPlaced`. It can have any number of listeners.

## 2. Queue, pub/sub or stream?

| | Queue | Pub/sub | Stream (event log) |
|---|---|---|---|
| Who gets a message | One worker | Every subscriber | Every consumer group |
| After processing | Removed | Depends on the subscription | Kept until retention ends |
| Replay | Usually no | Usually limited | Yes |
| Good for | Background jobs | Notifying several services | High volume, ordered history, several readers |
| Examples | Amazon SQS, RabbitMQ | Amazon SNS, Google Pub/Sub | Apache Kafka, Amazon Kinesis |

Products overlap, so check the features of the one you choose. A common pairing is pub/sub feeding one queue per service, such as SNS with SQS: each service gets its own copy and works at its own pace.

**Task queues** such as Celery, Sidekiq and BullMQ add job features on top of a broker or data store: retries, schedules and worker management.

## 3. The life of a message

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Queue
    participant W as Worker

    P->>Q: Send message
    Q-->>P: Stored
    Q->>W: Deliver (hidden from other workers)
    W->>W: Do the work
    W->>Q: Acknowledge
    Q->>Q: Delete message
```

The **acknowledgement** tells the queue that the work is done. If it never arrives, the message is delivered again.

In SQS, the time a message stays hidden is the **visibility timeout**. If it is 30 seconds but the work takes 45, a second worker can receive the same message while the first is still busy. Set it longer than the normal processing time, or extend it during long jobs.

**When you acknowledge decides the guarantee:**

| Acknowledge | If the worker crashes | Result |
|---|---|---|
| Before the work | The message is lost | At most once |
| After the work | The message is delivered again | At least once |

## 4. Inside a stream: partitions and consumer groups

```mermaid
flowchart LR
    P[Producer] -->|key = order ID| P0[Partition 0]
    P --> P1[Partition 1]
    P --> P2[Partition 2]
    subgraph Billing group
        B1[Consumer 1]
        B2[Consumer 2]
    end
    P0 --> B1
    P1 --> B1
    P2 --> B2
```

| Term | Meaning |
|---|---|
| Topic | A named stream, such as `orders` |
| Partition | One ordered part of a topic |
| Offset | A message's position in its partition |
| Consumer group | Consumers that share the work of reading a topic |
| Consumer lag | How far a group is behind the newest message |

- Within a standard consumer group, each partition is read by **one consumer at a time**.
- So with 3 partitions, a fourth consumer in the group sits idle.
- Different groups read independently. Billing and analytics each see every message.
- To replay, a group moves its offset back.

When consumers join or leave, partitions are reassigned. This **rebalance** can briefly pause processing and cause some messages to be read twice.

## 5. Ordering

Kafka keeps order **within a partition**, not across a whole topic. Messages with the same key go to the same partition, so choose the key by what must stay in order.

For `OrderPlaced`, `OrderPaid` and `OrderShipped`, use the order ID. Each order's events stay in sequence, while different orders are processed in parallel.

Things that can break ordering:

- Changing the number of partitions, which can send a key to a different one.
- Moving a failed message to a retry queue while later ones continue.
- Processing messages from one partition in parallel inside a consumer.

**Full ordering** needs a single partition, which limits throughput. Most systems only need order per customer or per order.

As a safety net, put a version number on events so consumers can ignore older ones.

## 6. Duplicates and idempotent consumers

A worker can finish the job and crash before acknowledging it. The message comes back, so duplicates are normal with at-least-once delivery.

An **idempotent consumer** gives the same end result if it sees a message twice. One way is to record the message ID in the same transaction as the work:

```sql
BEGIN;

INSERT INTO processed_messages (message_id)
VALUES ('msg-123')
ON CONFLICT DO NOTHING;

-- 1 row inserted: new message, so do the work below.
-- 0 rows inserted: duplicate, so skip the work.

UPDATE accounts SET points = points + 10 WHERE id = 42;

COMMIT;
```

The application checks the row count before running the update. Acknowledge the message only **after** the commit.

**Outside your database it is harder.** An email cannot be rolled back. Pass an idempotency key if the provider supports one, or accept a rare duplicate.

**What about exactly once?** Kafka transactions can provide it for work that reads from and writes to Kafka. That does not cover an external API or a separate database. At-least-once delivery with an idempotent consumer is often called **effectively once**.

## 7. Retries and dead-letter queues

```mermaid
flowchart LR
    Q[(Queue)] --> W[Worker]
    W -->|success| D[Done]
    W -->|temporary failure| R[Wait, then retry]
    R --> Q
    W -->|too many attempts| DLQ[(Dead-letter queue)]
    DLQ --> H[Alert, fix, replay]
```

| Failure | Example | Action |
|---|---|---|
| Temporary | Timeout, 503, rate limit | Retry with exponential backoff and jitter |
| Permanent | Invalid data, missing field | Send to the dead-letter queue |

A **poison message** fails every time. Without a retry limit it can waste workers or block everything behind it.

A dead-letter queue is only useful if someone looks at it. Set an alert, keep the error with the message, and have a safe way to replay it.

## 8. Backlogs and backpressure

If messages arrive faster than they are processed, the backlog grows:

```text
Arriving:    600 per second
Processing:  500 per second
Backlog:     +100 per second → 60,000 after 10 minutes

Scale processing to 800 per second:
Draining:    800 - 600 = 200 per second → cleared in 5 minutes
```

A queue absorbs a **temporary** spike. It cannot fix consumers that are always too slow; it only delays the problem.

**Backpressure** means slowing the producer when consumers cannot keep up. Options:

- Add consumers, and partitions if needed.
- Process in batches.
- Limit the queue size and reject or slow new work.
- Drop or sample low-value messages.

Before adding workers, check what they depend on. Fifty more workers will not help if the database is already the bottleneck.

**Watch the age of the oldest message**, not only the queue length. Ten thousand messages may be fine if they clear in seconds.

## 9. Transactional outbox

An order service must save an order **and** publish an event. Doing these separately is the **dual-write problem**:

- Save, then crash before publishing: the order exists, but nobody is told.
- Publish, then fail to save: others react to an order that does not exist.

The outbox stores both in one database transaction:

```mermaid
flowchart LR
    S[Order service] -->|one transaction| DB[(orders + outbox tables)]
    DB --> R[Relay: polling or CDC]
    R --> B{{Broker}}
    B --> C[Consumers]
```

```sql
BEGIN;
INSERT INTO orders (id, user_id, total) VALUES ('o-1', 42, 59.99);
INSERT INTO outbox (id, type, payload)
VALUES ('e-1', 'OrderPlaced', '{"orderId": "o-1", "total": 59.99}');
COMMIT;
```

A relay publishes the outbox rows and marks them as sent. It may crash between those two steps and publish again, so consumers must still be idempotent.

## 10. Sagas

A single database transaction cannot easily cover several services. A **saga** uses a series of local transactions. If one fails, earlier steps are undone by **compensating actions**.

```mermaid
flowchart LR
    A[Create order] --> B[Reserve stock]
    B --> C[Take payment]
    C -->|success| D[Confirm order]
    C -->|failure| E[Release stock]
    E --> F[Cancel order]
```

| | Choreography | Orchestration |
|---|---|---|
| How | Services react to each other's events | One coordinator tells each service what to do |
| Strength | No central part, loosely coupled | The whole flow is visible in one place |
| Weakness | Hard to follow as it grows | The coordinator must be built and kept running |
| Suits | Short, simple flows | Longer flows with many failure paths |

Workflow tools such as Temporal and AWS Step Functions can handle the state, timers and retries.

**The cost:** other users can see in-between states, such as an order that is still pending. A compensation is also a new action, not a true undo: a refund does not erase the original payment.

## 11. Designing events

```json
{
  "id": "e-1",
  "type": "OrderPlaced",
  "version": 1,
  "occurredAt": "2027-01-01T10:00:00Z",
  "correlationId": "req-789",
  "data": { "orderId": "o-1", "userId": 42, "total": "59.99" }
}
```

- Name events in the past tense, because they describe something that has happened.
- Include a unique ID for deduplication and a correlation ID for tracing.
- Add optional fields instead of renaming or removing existing ones.
- Use a **schema registry** to check compatibility when many teams share events.
- Keep personal data to a minimum. Streams may store it for a long time and copy it widely.
- For large files, store the file in object storage and send its location.

**Thin or full events?** A thin event carries only an ID, so consumers call back for details and get current data. A full event carries the details, which avoids the call but creates larger messages and a wider contract.

## 12. Batch and stream processing

| | Batch | Stream |
|---|---|---|
| Processes | A fixed set of data, on a schedule | Events as they arrive |
| Delay | Minutes to hours | Milliseconds to seconds |
| Strength | Simple to rerun, efficient for large volumes | Fresh results |
| Weakness | Results are old | Late events and state are harder to handle |
| Tools | Apache Spark, Airflow for scheduling | Apache Flink, Kafka Streams |
| Example | Nightly sales report | Fraud alerts |

Streams never end, so totals are calculated over **windows**:

| Window | Meaning | Example |
|---|---|---|
| Tumbling | Fixed, no overlap | Orders in each 5 minutes |
| Sliding | Overlapping | Last 5 minutes, updated every minute |
| Session | Ends after a period of inactivity | One user's visit |

Events can arrive late, for example from a phone that was offline. A **watermark** is the system's estimate of how far event time has progressed, which tells it when a window can close.

## 13. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Direct call vs messaging | Direct: immediate result, easy to follow, but tightly coupled | Messaging: absorbs failures and spikes, but results come later | Can the user continue without the result? |
| Queue vs stream | Queue: simple, and easy to add workers | Stream: replay and many readers, but more to manage | Will anyone need to read this again? |
| At most once vs at least once | At most once: simple, but can lose messages | At least once: safer, but duplicates need handling | Is a lost or a repeated message worse? |
| Strict order vs parallelism | Order: easier logic, but limited throughput | Parallel: fast, but order can change | What truly needs to be in order? |
| Small vs large batches | Small: low delay | Large: higher throughput, but more delay and more to redo on failure | How fresh must results be? |
| Few vs many partitions | Few: less overhead, but limits parallelism | Many: more parallelism, but more overhead | What peak load do I expect? |
| Thin vs full events | Thin: small and current, but needs a callback | Full: independent consumers, but a wider contract | Should consumers work if the producer is down? |
| Choreography vs orchestration | Choreography: loosely coupled, but hard to see | Orchestration: clear flow, but a central part | How many steps and failure paths are there? |
| Managed vs self-hosted | Managed: less work, but usage costs and some lock-in | Self-hosted: more control, but you run it | Does the team have time to operate a broker? |

## 14. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Duplicates | The same work runs twice | Idempotent consumers, unique message IDs |
| Lost messages | Work silently never happens | Durable storage, replication, acknowledge after the work |
| Out-of-order events | An older update overwrites a newer one | Partition key, version numbers |
| Poison messages | One bad message keeps failing | Retry limit, dead-letter queue, alerts |
| Growing backlog | Results arrive later and later | Scale consumers, batch, backpressure |
| Hot partition | One key gets most of the traffic | Better key, or split the key if order allows |
| Dual writes | Database and broker disagree | Transactional outbox or CDC |
| Breaking schema change | Consumers crash on new events | Compatible changes, schema registry |
| Unsafe replay | Old emails or payments are sent again | Idempotency, switch off side effects during replay |
| Hard debugging | Nobody knows where a message went | Correlation IDs, tracing, lag and age metrics |
| Users see delays | "I paid, but it still says pending" | Show a clear status, then notify when finished |

## 15. Worked example: video upload

A user uploads a video. Making all the versions takes about 10 minutes.

```mermaid
flowchart LR
    U[User] -->|pre-signed URL| O[(Object storage)]
    U -->|upload complete| A[API]
    A -->|job record + outbox| DB[(Database)]
    DB -->|relay| Q[(Transcode queue)]
    Q --> W[Workers]
    W -->|save versions| O
    W -->|VideoReady| T{{Topic}}
    T --> N[Notification service]
    T --> S[Search service]
    Q -->|repeated failure| DLQ[(Dead-letter queue)]
```

1. The user uploads straight to object storage.
2. The API saves a job and an outbox row together, then returns `202 Accepted` with a job ID.
3. A worker takes the job and creates each version.
4. The worker marks the job complete and publishes `VideoReady`, again through an outbox.
5. Notification and search services react independently.

| Decision | Why | Cost |
|---|---|---|
| Queue for transcoding | Each job needs one worker, and spikes can wait | The user does not get the result immediately |
| Pub/sub for `VideoReady` | Several services care, and more may be added | Harder to see who depends on the event |
| Same output path for each job and version | A repeated job replaces its own files | The path must be predictable |
| Extend the visibility timeout while working | Jobs can take longer than expected | Workers must send regular updates |
| Scale workers by the age of the oldest job | It matches how long users wait | New workers take time to start |

## 16. Choosing quickly

| Need | Start with |
|---|---|
| Background jobs in one app | Task queue such as Celery, Sidekiq or BullMQ |
| Work shared between workers | Managed queue such as SQS |
| One event, several services | Pub/sub, with a queue per service |
| Replay, or very high volume | Stream such as Kafka or Kinesis |
| Save data and publish an event safely | Transactional outbox |
| A process across several services | Saga, with orchestration if it is complex |
| A daily report | Scheduled batch job |
| Live metrics or fraud alerts | Stream processing |

**In an interview or design review,** state the choice, the reason and the cost: "I would put transcoding on a queue because it takes minutes and uploads are bursty. The cost is possible duplicates, so each job writes to a fixed path and can safely run twice."

## 17. Check yourself

Try answering before opening each one.

<details>
<summary>A topic has 6 partitions and a consumer group has 8 consumers. What happens?</summary>

In a standard group, at most 6 consumers receive messages and at least 2 sit idle. To use all 8, you need at least 8 partitions.
</details>

<details>
<summary>Why can a message be processed twice even if your code has no bugs?</summary>

The worker can finish and then crash, or lose its connection, before the acknowledgement arrives. The broker cannot tell that the work was done, so it delivers the message again.
</details>

<details>
<summary>Does the transactional outbox remove the need for idempotent consumers?</summary>

No. It makes sure the event is eventually published, but the relay may publish it more than once.
</details>

<details>
<summary>Your queue grows all day, every day. Is a bigger queue the answer?</summary>

No. Processing is slower than arrival, so the backlog will keep growing. Increase processing capacity, make each job cheaper, or reduce the incoming work.
</details>

<details>
<summary>Which partition key would you use for bank account events, and why?</summary>

The account ID. Events for one account stay in order, while different accounts are processed in parallel. A very busy account could still become a hot partition.
</details>
