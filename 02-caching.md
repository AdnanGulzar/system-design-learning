# How Caching Works in System Design

A cache keeps a copy of data somewhere faster or closer than its original source. It makes reads quicker and takes load off the database. The price is that a copy can be out of date.

Previous note: [How communication works](01-communication.md)

## Contents

1. [Why cache?](#1-why-cache)
2. [Where caches live](#2-where-caches-live)
3. [Caching strategies](#3-caching-strategies)
4. [Eviction and expiry](#4-eviction-and-expiry)
5. [Invalidation](#5-invalidation)
6. [HTTP caching](#6-http-caching)
7. [Designing a cache](#7-designing-a-cache)
8. [Trade-offs](#8-trade-offs)
9. [Challenges](#9-challenges)
10. [Worked example: a product page](#10-worked-example-a-product-page)
11. [Choosing quickly](#11-choosing-quickly)
12. [Check yourself](#12-check-yourself)

## 1. Why cache?

Most systems read far more than they write, and a small share of the data often gets most of the reads. Caching that share avoids repeating the same work.

- **Hit:** the data is in the cache.
- **Miss:** it is not, so the system goes to the source.
- **Hit ratio:** hits ÷ (hits + misses).

Suppose a cache lookup takes 1 ms and a database query takes 50 ms. A miss costs both, or 51 ms:

| Hit ratio | Average read time | Reads reaching the database |
|---|---|---|
| 0% (no cache) | 50 ms | 100% |
| 90% | 0.90 × 1 + 0.10 × 51 = 6 ms | 10% |
| 95% | 0.95 × 1 + 0.05 × 51 = 3.5 ms | 5% |
| 99% | 0.99 × 1 + 0.01 × 51 = 1.5 ms | 1% |

Small drops matter: going from 95% to 90% **doubles** the load on the database.

**Cache when** data is read often, is slow to fetch or compute, and can be slightly stale. **Avoid caching when** data changes on almost every read, is rarely reused, or must always be exact, such as the balance check before a withdrawal.

## 2. Where caches live

```mermaid
flowchart LR
    U[Browser cache] --> C[CDN]
    C --> A[App server + in-process cache]
    A --> R[(Distributed cache)]
    A --> D[(Database + buffer pool)]
```

| Layer | Good for | Limitation |
|---|---|---|
| Browser | Images, CSS, JavaScript | You cannot easily clear it remotely |
| CDN | Static files, public pages, far-away users | Personalised content is harder to cache |
| In-process (app memory) | Small, very hot data | Each server has its own copy, which can differ |
| Distributed (Redis, Valkey, Memcached) | Data shared by many servers | Adds a network call and a system to run |
| Database buffer pool | Recently used pages, managed automatically | Queries still use database resources |

## 3. Caching strategies

### Cache-aside: the usual starting point

The application manages the cache itself:

```mermaid
sequenceDiagram
    participant A as App
    participant C as Cache
    participant D as Database

    A->>C: GET product:42
    C-->>A: Miss
    A->>D: Query product 42
    D-->>A: Row
    A->>C: SET product:42 with a 5 min TTL
    Note over A,C: Later reads hit the cache until the key expires
```

```python
def get_product(product_id):
    key = f"product:{product_id}"
    product = cache.get(key)
    if product is None:
        product = db.find_product(product_id)
        cache.set(key, product, ttl=300)
    return product

def update_product(product_id, data):
    db.update_product(product_id, data)
    cache.delete(f"product:{product_id}")
```

**Why delete the key instead of updating it?** Two writers updating at once could reach the cache in the wrong order and leave the older value there. Deleting lets the next read fetch the current value. It is safer, but not perfect: see [stale data](#stale-data-after-a-write).

### All strategies

| Strategy | How it works | Benefit | Cost |
|---|---|---|---|
| Cache-aside | App reads the cache, and fills it on a miss | Simple, caches only what is used | First read is slow, data can be stale |
| Read-through | Cache loads from the database on a miss | Simpler app code | Cache must support it |
| Write-through | Write to cache and database before confirming | Cache stays fresh | Slower writes, may cache unused data |
| Write-behind | Write to cache, save to the database later | Fast writes, absorbs bursts | Can lose data if the cache fails |
| Write-around | Write only to the database | Avoids caching data nobody reads | First read after a write may miss |
| Refresh-ahead | Reload hot keys before they expire | Fewer slow reads | Wastes work if the guess is wrong |

Read and write strategies can be combined, for example read-through with write-through.

## 4. Eviction and expiry

These are different things:

- **Expiry (TTL):** an entry is no longer valid after a set time.
- **Eviction:** an entry is removed because the cache is full.

| Eviction policy | Removes | Suits |
|---|---|---|
| LRU | The least recently used entry | A general default |
| LFU | The least frequently used entry | Items that stay popular |
| FIFO | The oldest entry | Simple cases |
| Random | Any entry | When access is fairly even |

**Choosing a TTL:** ask how long users can tolerate old data. A short TTL is fresher but causes more misses. A long TTL is faster but staler.

## 5. Invalidation

Invalidation means removing or replacing data that is no longer correct. It is hard because the cache does not know when the source changes.

| Method | How it works | Watch out for |
|---|---|---|
| TTL | Entry expires by itself | Stale until it expires |
| Explicit delete | App deletes the key after a write | Every write path must remember to do it |
| Event-driven | A change event, or change data capture (CDC), triggers the delete | More moving parts, short delay |
| Versioned keys | New version, new key, such as `app.8f3a.js` | Old entries use space until removed |

Use a TTL even with the other methods. If a delete is missed, the TTL limits how long the mistake lasts.

## 6. HTTP caching

Browsers and CDNs follow response headers:

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=3600` | Fresh for one hour |
| `Cache-Control: no-cache` | May be stored, but must be checked with the server before reuse |
| `Cache-Control: no-store` | Must not be stored |
| `Cache-Control: private` | Only the user's browser may store it, not a shared cache |
| `stale-while-revalidate=60` | May serve stale for 60 more seconds while refreshing in the background |
| `ETag` | A version identifier; if unchanged, the server replies `304 Not Modified` with no body |

`no-cache` does **not** mean "do not cache". That is `no-store`.

## 7. Designing a cache

**Keys:** include everything that changes the result, for example `product:42:en:GBP`. If you leave out the currency, someone may see the wrong price.

**Size:** start with the hot data, not all of it. For example, 1 million products × 2 KB = 2 GB. If 20% are popular, the cache needs about 400 MB plus overhead.

**Measure:** hit ratio, latency, memory use, eviction rate and the load on the database.

**Security:** never put one user's private data under a shared key. Keep the cache off the public internet, require authentication, and be careful about caching sensitive data.

**Failure:** decide in advance what happens when the cache is down. It should normally be an optimisation, not the only home of important data.

## 8. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Speed vs freshness | Long TTL: more hits, less load, but staler | Short TTL: fresher, but more misses | How old can this data safely be? |
| In-process vs distributed | In-process: no network call, but copies differ between servers | Distributed: one shared copy, but slower and another system to run | Must all servers see the same value? |
| Write-through vs write-behind | Write-through: safer, but slower writes | Write-behind: fast writes, but possible data loss | Can I afford to lose recent writes? |
| Delete vs update on write | Delete: simpler and safer, but the next read misses | Update: next read hits, but concurrent writes can leave old data | How costly is one miss? |
| Bigger vs smaller cache | Bigger: higher hit ratio, but more cost and smaller gains each time | Smaller: cheaper, but more evictions | Does more memory still improve the hit ratio? |
| Whole objects vs fragments | Whole: one lookup, but any change invalidates it all | Fragments: precise invalidation, but more lookups | Which parts change most often? |
| Cache vs fixing the source | Cache: quick relief, but adds complexity | Fix: an index or better query may remove the need | Have I optimised the query first? |

## 9. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Stale data | Users see old values | Delete on write, TTL, event-driven invalidation |
| Stampede | A hot key expires and many requests hit the database together | Request coalescing, a lock, refresh-ahead, stale-while-revalidate |
| Avalanche | Many keys expire together, or the cache goes down | Random jitter on TTLs, replicas, rate-limited database fallback |
| Penetration | Requests for data that does not exist always miss | Cache "not found" briefly, Bloom filter, validate input |
| Hot key | One very popular key overloads one cache node | In-process cache in front, or several copies of the key |
| Cold start | An empty cache sends all traffic to the database | Warm the top keys, increase traffic gradually |
| Adding or losing nodes | Simple `hash(key) % nodes` remaps most keys | Consistent hashing, which moves only a small share |
| Different copies | In-process caches or regions disagree | Short TTLs, broadcast invalidation messages |

### Stale data after a write

Cache-aside can still go wrong when a read and a write overlap:

```mermaid
sequenceDiagram
    participant R as Reader
    participant C as Cache
    participant D as Database
    participant W as Writer

    R->>C: GET price
    C-->>R: Miss
    R->>D: Read price
    D-->>R: 10
    W->>D: Update price to 12
    W->>C: DELETE price
    R->>C: SET price = 10 (stale)
```

The old price now stays until the TTL ends or another write deletes it. This is uncommon, because the read must start before the write and finish after it. A TTL limits the damage. If that is not enough, store a version with the value and reject older versions.

### Stampede

If a key gets 1,000 requests per second and takes 500 ms to rebuild, about 500 requests can reach the database before the cache is filled again. With **request coalescing**, one request rebuilds the value while the others wait for it or receive the old value.

**Jitter** helps when many keys would expire together:

```python
ttl = 300 + random.randint(0, 60)
```

## 10. Worked example: a product page

| Data | Where to cache | TTL | Why |
|---|---|---|---|
| Images, CSS, JavaScript | Browser and CDN, versioned file names | 1 year | A changed file gets a new name |
| Name and description | Distributed cache, delete on write | 10 minutes | Read often, rarely changes |
| Displayed price | Distributed cache, delete on write | 1 minute | Short staleness is acceptable on the page |
| Stock label ("In stock") | Distributed cache | 10 seconds | Approximate is fine for browsing |
| Price and stock at checkout | Not cached, read from the database | None | Must be correct |

The same data can need different rules in different places. Stock may be approximate while browsing, but it must be exact when the customer pays.

**If the cache fails:** requests fall back to the database, with a rate limit so it is not overwhelmed. Some pages may be slow or show less, but checkout has a better chance of staying up.

## 11. Choosing quickly

| Need | Start with |
|---|---|
| General read-heavy data | Cache-aside with a TTL and delete on write |
| Static files for global users | CDN with versioned file names |
| Reads must usually see the latest write | Write-through |
| Very high write rate, some loss acceptable | Write-behind |
| Tiny, extremely hot data | In-process cache with a short TTL |
| Hot keys that are expensive to rebuild | Refresh-ahead or request coalescing |
| Data that must always be exact | No cache; read the source |

**In an interview or design review,** state the choice, the reason and the cost: "I would use cache-aside because reads dominate. The cost is possible staleness, so I would delete on write and set a five-minute TTL."

## 12. Check yourself

Try answering before opening each one.

<details>
<summary>Your hit ratio falls from 99% to 98%. Why might the database team notice?</summary>

Misses go from 1% to 2%, so the database receives twice as many of these reads.
</details>

<details>
<summary>What is the difference between expiry and eviction?</summary>

Expiry happens because an entry's time is up. Eviction happens because the cache needs space, and it can remove entries that are still valid.
</details>

<details>
<summary>An attacker requests millions of random product IDs that do not exist. What is the problem and the fix?</summary>

This is cache penetration: every request misses and reaches the database. Validate IDs, rate limit, and use a Bloom filter. Caching "not found" helps with repeated IDs, but random ones could fill the cache, so keep that TTL short.
</details>

<details>
<summary>Why add a TTL if you already delete the key on every write?</summary>

A delete can fail, a write path can forget it, or a race can put old data back. The TTL limits how long the wrong value survives.
</details>

<details>
<summary>When is write-behind a bad choice?</summary>

When losing a confirmed write is unacceptable, such as payments or orders, because the cache could fail before the data reaches the database.
</details>
