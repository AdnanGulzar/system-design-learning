# How Databases and Storage Work in System Design

Services can be restarted and caches can be refilled, but lost data may be gone for good. The database is also often the hardest part of a system to scale or change, so this choice deserves care.

Previous notes: [Communication](01-communication.md) · [Caching](02-caching.md)

## Contents

1. [Start with the access patterns](#1-start-with-the-access-patterns)
2. [Types of database](#2-types-of-database)
3. [Data modelling](#3-data-modelling)
4. [Indexes](#4-indexes)
5. [Storage engines](#5-storage-engines)
6. [Transactions and isolation](#6-transactions-and-isolation)
7. [Replication](#7-replication)
8. [Sharding](#8-sharding)
9. [File, block and object storage](#9-file-block-and-object-storage)
10. [Trade-offs](#10-trade-offs)
11. [Challenges](#11-challenges)
12. [Worked example: an online shop](#12-worked-example-an-online-shop)
13. [Choosing quickly](#13-choosing-quickly)
14. [Check yourself](#14-check-yourself)

## 1. Start with the access patterns

Before choosing a product, answer these questions:

- What are the most common reads and writes, and how many per second?
- How much data is there now, and how fast does it grow?
- Which changes must succeed or fail together?
- Can a read be slightly out of date?
- How much data loss and downtime is acceptable?

**Quick estimate:** 1 million orders a day is about 12 writes per second on average (1,000,000 ÷ 86,400). Even at 10 times that during peaks, one well-tuned relational database can normally cope. Many systems do not need sharding.

## 2. Types of database

| Type | Examples | Use when | Cost |
|---|---|---|---|
| Relational | PostgreSQL, MySQL | Structured data, joins, transactions | Harder to spread writes over many machines |
| Distributed SQL | CockroachDB, Google Spanner | SQL and transactions beyond one machine | Extra latency and complexity |
| Key-value | DynamoDB, Redis | Fast lookups by key | Limited queries |
| Document | MongoDB, Firestore | Flexible, JSON-like records | Related data is often duplicated |
| Wide-column | Cassandra, ScyllaDB | Very high write volume, known queries | Tables must be designed around queries |
| Graph | Neo4j, Amazon Neptune | Relationships are the main question | Specialised, harder to partition |
| Time-series | InfluxDB, TimescaleDB | Metrics and sensor data | Narrower purpose |
| Search | Elasticsearch, OpenSearch | Full-text search and filtering | Usually a second copy that lags behind |
| Vector | pgvector, Pinecone | Similarity search on embeddings | Results are often approximate |
| Analytical | BigQuery, Snowflake, ClickHouse | Totals and trends over huge datasets | Poor fit for many small updates |

**A relational database is a good default.** PostgreSQL also handles JSON, basic text search and, with extensions, vectors. Add a second database when you have a clear need for it.

"NoSQL" covers very different systems. Some support transactions and strong consistency, so check the specific product.

### OLTP vs OLAP

| | OLTP | OLAP |
|---|---|---|
| Job | Run the application | Analyse the data |
| Typical query | Get order 42 | Revenue by country for the last year |
| Touches | A few rows | Millions of rows, a few columns |
| Storage layout | Usually by row | Usually by column |

Heavy reports on the live database can slow down customers. Run them on a replica or a separate warehouse.

## 3. Data modelling

**Normalised:** each fact is stored once, and joins bring facts together.

**Denormalised:** facts are copied to where they are read.

| | Normalised | Denormalised |
|---|---|---|
| Reads | May need joins | Fewer lookups |
| Writes | Update one place | Update every copy |
| Main risk | Slow, complex reads | Copies that disagree |

Start normalised, then denormalise specific reads that you have measured as slow.

Some copies are correct by design. An order should store the price **at the time of purchase**, because the product's price may change later.

## 4. Indexes

An index is an extra, sorted structure that helps the database find rows without reading the whole table, like the index of a book.

```sql
CREATE INDEX idx_orders_user_created
ON orders (user_id, created_at DESC);

-- Can use the index: filters by user, then reads in date order
SELECT id, total
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

**Column order matters.** This index works well for `user_id`, or for `user_id` with `created_at`. It is usually little help for `created_at` alone, just as a phone book sorted by surname does not help you find a first name.

| Index | Good for |
|---|---|
| B-tree | Equality, ranges and sorting; the usual default |
| Hash | Equality only |
| Composite | Filters on several columns together |
| Covering | Queries answered from the index alone |
| Inverted | Words inside text |

**The cost:** every index uses space and must be updated on writes. Use `EXPLAIN` to see whether a query uses one.

### The N+1 problem

Loading 50 orders and then running one query per order for its customer makes 51 queries. Use a join, or fetch all the customers in one query.

## 5. Storage engines

Many databases first record each change in a **write-ahead log (WAL)**. After a crash, they replay it to recover confirmed changes.

| | B-tree | LSM tree |
|---|---|---|
| How it writes | Updates pages in place | Buffers in memory, writes sorted files, merges them later |
| Strong at | Reads and range queries | High write volume |
| Cost | More random writes | Reads may check several files; merging (compaction) uses resources |
| Examples | PostgreSQL, MySQL InnoDB | Cassandra, RocksDB |

LSM databases often use **Bloom filters** to skip files that definitely do not contain a key.

## 6. Transactions and isolation

A transaction groups changes so that they all happen or none do:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

**ACID** describes the guarantees:

| Letter | Meaning |
|---|---|
| Atomicity | All changes happen, or none do |
| Consistency | Defined rules, such as constraints, still hold afterwards |
| Isolation | Concurrent transactions do not interfere, to the level you choose |
| Durability | Committed data survives a crash |

### Isolation levels

The SQL standard defines the levels by the problems they allow:

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible |
| Read committed | Prevented | Possible | Possible |
| Repeatable read | Prevented | Prevented | Possible |
| Serializable | Prevented | Prevented | Prevented |

- **Dirty read:** seeing another transaction's uncommitted change.
- **Non-repeatable read:** reading a row twice and getting different values.
- **Phantom read:** repeating a query and getting a different set of rows.

Products differ from the standard and from each other. PostgreSQL defaults to read committed, and MySQL InnoDB to repeatable read.

### Lost updates

Two customers buy the last item. Both read `stock = 1`, and both write `stock = 0`. You have sold one item twice.

| Fix | How | Best when |
|---|---|---|
| Atomic update | Check and change in one statement | The rule is simple |
| Optimistic locking | Save only if the version has not changed, otherwise retry | Conflicts are rare |
| Pessimistic locking | `SELECT ... FOR UPDATE` makes others wait | Conflicts are common |

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 42 AND stock > 0;
-- 1 row changed: reserved. 0 rows changed: sold out.
```

## 7. Replication

Replication keeps copies of the same data on several machines. It gives you failover and more **read** capacity.

```mermaid
flowchart LR
    A[App] -->|writes| L[(Leader)]
    L -->|replicates| R1[(Replica 1)]
    L -->|replicates| R2[(Replica 2)]
    A -->|reads| R1
    A -->|reads| R2
```

| Setup | Strength | Weakness |
|---|---|---|
| Single leader | Simple, no write conflicts | One machine takes all writes |
| Multi-leader | Writes accepted in several regions | Conflicts must be resolved |
| Leaderless | Keeps working when some nodes fail | Harder to reason about consistency |

**Synchronous vs asynchronous:** synchronous replication waits for a replica before confirming, so writes are slower but safer. Asynchronous is faster, but a failover can lose the newest writes.

**Quorums:** leaderless systems often use `N` copies, wait for `W` on writes and ask `R` on reads. If `R + W > N`, the read and write sets overlap, so a read should reach at least one up-to-date copy. With N = 3, W = 2 and R = 2, one node can be down. Edge cases still exist.

**Replication lag:** a user changes their name, reloads, and sees the old one because the read went to a replica that is behind. Read a user's own recent changes from the leader for a short time.

**Replication is not a backup.** An accidental `DELETE` is copied to every replica. Keep separate backups and practise restoring them.

## 8. Sharding

Sharding splits data so that each machine holds a part of it. It adds **write** and storage capacity.

```mermaid
flowchart LR
    A[App] --> R{Router: hash of user_id}
    R --> S1[(Shard 1)]
    R --> S2[(Shard 2)]
    R --> S3[(Shard 3)]
```

| Method | Strength | Weakness |
|---|---|---|
| Range | Efficient range queries | New data can all hit one shard |
| Hash | Spreads keys evenly | Range queries reach every shard |
| Directory | Flexible placement | The lookup table is critical |
| Geographic | Data near users, helps with residency rules | Regions differ in size |

### Choosing a shard key

A good key has many distinct values, spreads traffic evenly, and appears in your most common queries.

For orders, `user_id` keeps one customer's orders together. `country` is risky because one country may dominate. `created_at` with range sharding sends all new orders to the same shard.

### Before you shard

Sharding makes joins, transactions, unique rules and operations harder. Try these first:

1. Fix slow queries and add indexes.
2. Cache frequent reads.
3. Add read replicas.
4. Move to a bigger machine.
5. Archive old data, or split databases by function.

## 9. File, block and object storage

| Type | Like | Examples | Use for |
|---|---|---|---|
| Block | A raw disk | Amazon EBS | Database and server disks |
| File | A shared folder | NFS, Amazon EFS | Files shared by several servers |
| Object | Files reached by key over HTTP | Amazon S3, Google Cloud Storage | Images, videos, backups, data lakes |

Store large files in object storage and keep only the key and details in the database. Clients can upload directly with a short-lived **pre-signed URL**, so the file does not pass through your servers.

## 10. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Relational vs NoSQL | Relational: flexible queries and transactions, but harder to scale writes | NoSQL: often scales out more easily, but usually offers fewer query options | Do I know all my queries in advance? |
| Normalised vs denormalised | Normalised: one source of truth, but more joins | Denormalised: fast reads, but copies to keep in step | Are reads far more common than writes? |
| More vs fewer indexes | More: faster reads | Fewer: faster writes and less storage | Which queries truly need help? |
| Strict vs relaxed isolation | Strict: fewer surprises, but more waiting or retries | Relaxed: more throughput, but anomalies are possible | What would a wrong result cost? |
| Sync vs async replication | Sync: less risk of data loss, but slower writes | Async: fast writes, but the newest may be lost | How much data can I lose? |
| Scale up vs scale out | Up: simple, but has a limit | Out: goes further, but adds complexity | Have I reached the limit of one machine? |
| One vs many databases | One: simple and consistent | Many: each suits its job, but data must be synchronised | Is the benefit worth running another system? |
| Consistency vs availability | Consistency: refuse some requests during a network split | Availability: answer, perhaps with old data | Is an error better than a stale answer? |

The last row is the idea behind the **CAP theorem**: when a network split happens, a distributed system must give up either consistency or availability for the affected data.

## 11. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Slow queries | Full table scans as data grows | `EXPLAIN`, indexes, cursor pagination |
| Too many connections | Many app servers exhaust the database | Connection pooling, such as PgBouncer |
| Reads overwhelm the database | Latency rises for everyone | Cache, read replicas |
| Writes exceed one machine | The leader cannot keep up | Scale up, batch writes, then shard |
| Hot partition | One shard gets most of the traffic | Better key, or split the key into several parts |
| Replication lag | Users see old data | Read from the leader after a write, monitor lag |
| Deadlocks | Transactions wait for each other | Lock in the same order, keep transactions short, retry |
| Schema changes | A migration locks a table or breaks old code | Expand and contract, described below |
| Changes across services | No single transaction covers them | Saga, transactional outbox |
| Keeping copies in step | Search or analytics drifts from the source | Change data capture (CDC) |
| Data loss | Mistakes, bugs or hardware failure | Backups, point-in-time recovery, restore tests |

### Changing a schema without downtime

To rename `name` to `full_name` using **expand and contract**:

1. **Expand:** add the new `full_name` column, allowing nulls.
2. Deploy code that writes to both columns.
3. Copy old rows across in small batches.
4. Deploy code that reads from `full_name`.
5. Deploy code that stops writing to `name`.
6. **Contract:** remove `name`.

Old and new code can run together at each step, and every step before the last is easier to reverse.

### Slow pagination

`OFFSET 100000` makes the database step past 100,000 rows before returning any. Continue from the last row seen instead:

```sql
SELECT id, total, created_at
FROM orders
WHERE user_id = 42
  AND (created_at, id) < ('2026-12-01 10:00:00', 98765)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The cost is that users cannot jump straight to page 500.

## 12. Worked example: an online shop

```mermaid
flowchart LR
    A[App] --> P[(PostgreSQL leader)]
    A --> C[(Redis)]
    A --> O[(Object storage)]
    A --> S[(Search index)]
    P -->|replication| R[(Read replica)]
    P -->|CDC| S
    P -->|CDC| W[(Warehouse)]
```

| Data | Store | Why |
|---|---|---|
| Users, orders, payments, stock | PostgreSQL | Needs transactions and constraints |
| Popular products | Redis, as a cache | Read often and easy to rebuild |
| Product images | Object storage and a CDN | Large files, cheap to store |
| Product search | Search index | Handles typos, ranking and filters |
| Sales reports | Warehouse | Large scans stay away from checkout |

PostgreSQL is the **source of truth**. The cache, search index and warehouse are copies that can be rebuilt from it.

**How it would grow:**

1. Start with PostgreSQL and object storage.
2. Add indexes, then a cache, as reads grow.
3. Add a replica for failover and reads.
4. Add search and a warehouse when PostgreSQL no longer serves those needs well.
5. Shard orders by `user_id` only if one leader cannot handle the writes.

The cost is that search results may be a few seconds behind, so checkout always checks price and stock in PostgreSQL.

## 13. Choosing quickly

| Need | Start with |
|---|---|
| Unsure, or a typical business app | PostgreSQL or MySQL |
| Simple key lookups at very large scale | Key-value store such as DynamoDB |
| Very high write volume with known queries | Cassandra or ScyllaDB |
| Full-text search | Built-in database search, then Elasticsearch or OpenSearch |
| Large reports | Analytical warehouse |
| Images, video, backups | Object storage |
| More read capacity | Cache and read replicas |
| More write capacity | Bigger machine, then sharding |

**In an interview or design review,** state the choice, the reason and the cost: "I would use PostgreSQL because orders and stock must change together. The cost is that one leader takes all the writes, so I would shard by user if we outgrow it."

## 14. Check yourself

Try answering before opening each one.

<details>
<summary>What does replication give you that sharding does not, and the other way round?</summary>

Replication copies the same data, which gives failover and read capacity. Sharding splits the data, which gives write and storage capacity. Large systems often replicate every shard.
</details>

<details>
<summary>You have an index on (user_id, created_at). Will it help a query that filters only on created_at?</summary>

Usually not much, because the index is sorted by user first, so matching dates are scattered through it. An index starting with `created_at` would suit that query.
</details>

<details>
<summary>Why is a replica not a backup?</summary>

Mistakes are replicated too. A backup lets you return to a point before the mistake.
</details>

<details>
<summary>Two people book the last seat at the same moment. How do you prevent a double booking?</summary>

Let the database decide. Use an atomic conditional update, a unique constraint on the event and seat, or a row lock. Checking first in application code and then writing is not safe by itself.
</details>

<details>
<summary>Your database is slow. Why is sharding rarely the first answer?</summary>

The cause may be a missing index, an inefficient query or too many connections, which are much cheaper to fix. Sharding permanently adds complexity to queries, transactions and operations.
</details>
