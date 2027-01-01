# How Testing Works in System Design

Tests give you the confidence to change a system. No amount of testing proves that there are no bugs, so the goal is to find the important problems early and cheaply, and to limit the harm from those that get through.

All notes: [README](README.md)

## Contents

1. [Types of test](#1-types-of-test)
2. [Choosing the right mix](#2-choosing-the-right-mix)
3. [Good unit tests](#3-good-unit-tests)
4. [Test doubles](#4-test-doubles)
5. [Integration tests](#5-integration-tests)
6. [Contract tests](#6-contract-tests)
7. [Testing async systems](#7-testing-async-systems)
8. [Performance tests](#8-performance-tests)
9. [Fault injection and chaos engineering](#9-fault-injection-and-chaos-engineering)
10. [Testing in production](#10-testing-in-production)
11. [Trade-offs](#11-trade-offs)
12. [Challenges](#12-challenges)
13. [Worked example: testing a payment service](#13-worked-example-testing-a-payment-service)
14. [Choosing quickly](#14-choosing-quickly)
15. [Check yourself](#15-check-yourself)

## 1. Types of test

| Test | Checks | Speed | Typical problem found |
|---|---|---|---|
| Static checks | Types, style, known mistakes | Seconds | Wrong type, unused code |
| Unit | One small piece | Milliseconds each | Wrong calculation |
| Integration | Code with a real database or queue | Seconds | Wrong SQL, wrong settings |
| Contract | Two services agree on an API | Seconds | A renamed field |
| End-to-end | A full user journey | Minutes | Parts that do not fit together |
| Performance | Speed and capacity | Minutes to hours | Slow query under load |
| Security | Known weaknesses | Varies | Missing permission check |
| Fault injection | Behaviour when parts fail | Minutes | Missing timeout |
| Manual and exploratory | What people notice | Hours | Confusing screens |

## 2. Choosing the right mix

```mermaid
flowchart TB
    E[Few end-to-end tests] --> C[Some integration and contract tests]
    C --> U[Many unit tests]
    U --> S[Static checks on everything]
```

This is the **test pyramid**. Lower tests are faster, cheaper and point more precisely to the problem. Higher tests are more realistic.

It is a guide, not a rule. A service that mostly moves data between an API and a database has little logic to unit test, so integration tests may be more useful there.

**Put effort where the risk is:**

```text
Risk = how likely it is to break × how bad it would be
```

A payment calculation deserves more tests than an "About us" page.

### About coverage

Coverage shows which code ran during the tests, not whether the results were checked. Low coverage shows where tests are missing, but high coverage does not prove that they are good. Chasing 100% often produces tests of little value.

## 3. Good unit tests

A clear test has three parts: **arrange, act, assert**.

```python
def delivery_fee(total_pence, is_member):
    if total_pence < 0:
        raise ValueError("Total cannot be negative")
    if is_member or total_pence >= 5000:
        return 0
    return 399

def test_orders_just_below_the_limit_pay_for_delivery():
    # Arrange
    total = 4999
    # Act
    fee = delivery_fee(total, is_member=False)
    # Assert
    assert fee == 399

def test_orders_at_the_limit_are_free():
    assert delivery_fee(5000, is_member=False) == 0

def test_members_never_pay():
    assert delivery_fee(100, is_member=True) == 0
```

- Test **behaviour**, not internal steps. A refactor that keeps the behaviour should not break the tests.
- Test the **edges**: 4999 and 5000 matter more than 2000 and 8000.
- Each test should be independent and able to run in any order.
- When you find a bug, first write a test that fails because of it, then fix it.

**Control time and randomness.** Pass in a clock instead of reading the real time, so that a test does not fail at midnight.

**Property-based testing** checks a rule against many generated inputs, for example "sorting twice gives the same result as sorting once". Hypothesis is a common Python library for it.

## 4. Test doubles

| Double | What it does | Example |
|---|---|---|
| Stub | Returns a fixed answer | A rate service that always says 1.25 |
| Fake | A simple version that works | A database held in memory |
| Mock | Checks how it was called | "Send email was called once" |
| Spy | The real thing, but it records calls | |

**Be careful with mocks.** If you mock a payment provider to return `status: "ok"` but the real one returns `status: "succeeded"`, every test passes and production fails. Check your assumptions with integration or contract tests.

Use the real thing when it is fast and reliable, and a double when it is slow, costly or hard to control.

## 5. Integration tests

Use the **same database product** as production. An in-memory substitute may treat SQL, locking or dates differently.

**Testcontainers** is a common library that starts a real database in a temporary container for the tests.

Keep tests separate from each other:

- roll back a transaction after each test, or
- give each test its own schema or unique IDs, or
- clear the tables between tests.

**Test your migrations** too: run them on an empty database, and on a copy with realistic, non-personal data.

## 6. Contract tests

The orders service calls the users service. Both teams' tests pass, but the users team renames `email` to `emailAddress` and orders breaks in production.

```mermaid
flowchart LR
    C[Orders: consumer] -->|writes expectations| P[(Contract)]
    P -->|checked in its pipeline| U[Users: provider]
```

In **consumer-driven** contract testing, the consumer records what it needs. The provider's pipeline checks that it still meets every contract, so the rename fails **before** release. Pact is a common tool.

| | Contract test | End-to-end test |
|---|---|---|
| Needs all services running | No | Yes |
| Speed | Fast | Slow |
| Finds | API mismatches | Problems in the whole journey |

Contract tests check the **shape** of the data, not whether the whole business process is right.

**Simpler option:** check an OpenAPI or Protobuf schema for breaking changes in the pipeline. This is often enough for a few services.

## 7. Testing async systems

You cannot check the result immediately, because the work happens later. A fixed wait is slow and unreliable:

```python
import threading
import time

def wait_until(condition, timeout=5.0, interval=0.01):
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        if condition():
            return
        time.sleep(interval)
    raise AssertionError("Condition not met in time")

results = []
threading.Timer(0.05, lambda: results.append("done")).start()
wait_until(lambda: results == ["done"])
```

This continues as soon as the result is ready, and still fails clearly if it never comes.

**Send the difficult cases on purpose:**

| Case | Expected result |
|---|---|
| The same message twice | The effect happens once |
| Messages in the wrong order | The older one is ignored |
| An invalid message | Goes to the dead-letter queue, others continue |
| The worker stops halfway | The work is completed after a restart |

## 8. Performance tests

| Test | Question |
|---|---|
| Load | Is it fast enough at the expected peak? |
| Stress | Where does it break, and how? |
| Spike | Can it handle a sudden jump? |
| Soak | Is it stable for hours? |

**Common mistakes:**

- testing with a nearly empty database
- asking for the same item every time, so that only the cache is tested
- looking at averages instead of p95 and p99
- a test machine that is itself the bottleneck
- waiting for each reply before sending the next request. Real users keep arriving when a system is slow, so this hides the problem

Write the target down first: "p99 below 500 ms at 1,000 requests per second, with fewer than 0.1% errors".

Get permission before load testing shared systems or anything owned by someone else.

## 9. Fault injection and chaos engineering

Load testing asks, "How much can it take?" Fault injection asks, "What happens when something breaks?"

| Layer | What to break | What it checks |
|---|---|---|
| Server | Stop a container or machine | Restart and failover |
| Network | Add delay, drop messages | Timeouts and retries |
| Dependency | Return errors, respond slowly | Circuit breakers and fallbacks |
| Resources | Fill a disk, use all memory | Alerts and limits |
| Time | Expired certificate, wrong clock | Renewal and time handling |

**Run it safely:**

1. Define normal: "p99 under 300 ms, errors under 0.1%".
2. Predict: "If one server stops, errors stay under 1%".
3. Start small, in a test environment.
4. Set a limit that stops the experiment automatically.
5. Run it, watch and record.
6. Fix what you learned, then repeat.

Do not start in production. If you already know that something will fail, fix it first, because there is nothing to learn from the experiment.

A **game day** is a planned session where the team practises a failure together. It tests people, alerts and runbooks as well as software.

## 10. Testing in production

No test environment matches production exactly. These methods reduce the risk of learning there:

| Method | How |
|---|---|
| Smoke test | Check the main functions right after a deployment |
| Canary | Give the new version to a few users and compare |
| Shadow traffic | Copy requests to the new version and ignore its answers |
| Feature flag | Turn a feature on gradually |
| Synthetic user | A script runs the main journey all day |

This is in **addition** to testing before release, not a replacement. Mark test data clearly, so that it does not reach reports, invoices or real customers.

## 11. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Unit vs end-to-end | Unit: fast and precise, but less realistic | End-to-end: realistic, but slow and fragile | What is the cheapest test that finds this bug? |
| Real vs fake dependencies | Real: trustworthy, but slower | Fake: fast, but may be wrong | How different is the fake from the real thing? |
| Contract vs shared environment | Contract: each team tests alone | Shared: realistic, but often broken or busy | How many teams depend on each other? |
| More tests vs faster pipeline | More: catches more | Fewer: quick feedback | Which tests have never found a bug? |
| Test first vs test after | First: clearer design, needs practice | After: easier to explore, but often skipped | Do we know what we are building? |
| Test environment vs production | Test: safe, but different | Production: real, but risky | Can we limit who is affected? |
| Automated vs manual | Automated: repeatable | Manual: finds confusing or ugly things | Will we check this again? |
| Testing vs fast recovery | More testing: fewer failures | Better recovery: failures matter less | How bad and how reversible is a mistake? |

## 12. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Flaky tests | People stop trusting failures | Remove fixed waits and shared data; isolate, then fix |
| Slow tests | People run them less often | Run in parallel, move checks to a lower level |
| Fragile tests | Small refactors break many | Test behaviour, use fewer mocks |
| Shared test environment | Teams block each other | Temporary environments, contract tests |
| Unrealistic data | Bugs appear only in production | Generate realistic sizes and odd cases |
| Real customer data in tests | Privacy risk | Synthetic or properly anonymised data |
| External services | Slow, costly or unavailable | Their test environment, plus stubs and contract checks |
| Timing bugs | Appear once in a thousand runs | Control the order, repeat many times, fault injection |
| Untested failure paths | Error handling itself fails | Deliberately return errors and timeouts |
| Nobody owns the tests | The suite slowly decays | Each team owns its tests and removes weak ones |

## 13. Worked example: testing a payment service

The service charges a card through an outside provider. It must never charge twice.

```mermaid
flowchart LR
    O[Order service] --> P[Payment service]
    P --> D[(PostgreSQL)]
    P --> X[Payment provider]
```

| Risk | Test | Type |
|---|---|---|
| Wrong total | Amounts, rounding and limits | Unit |
| The same request twice | Send the same idempotency key twice, expect one charge | Integration |
| Two requests at the same moment | Send 20 in parallel with one key, expect one charge | Integration |
| The provider times out | Delay the reply, then check the real status before retrying | Fault injection |
| A crash after charging, before saving | Stop the process there, then check that recovery finds the charge | Fault injection |
| The order service changes | Check its contract | Contract |
| The provider changes its API | Small daily test in its test environment | Integration |
| Too slow during a sale | 500 payments per second against a fake provider | Load |
| The whole journey is broken | Buy one item | End-to-end |

The idempotency rule in a small, testable form:

```python
import sqlite3

class Payments:
    def __init__(self, provider):
        self.provider = provider
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE payments (key TEXT PRIMARY KEY, result TEXT)")

    def charge(self, key, pence):
        row = self.db.execute("SELECT result FROM payments WHERE key = ?", (key,)).fetchone()
        if row:
            return row[0]
        result = self.provider(key, pence)
        self.db.execute("INSERT INTO payments VALUES (?, ?)", (key, result))
        return result

calls = []
def fake_provider(key, pence):
    calls.append((key, pence))
    return "charged"

payments = Payments(fake_provider)
assert payments.charge("order-1", 500) == "charged"
assert payments.charge("order-1", 500) == "charged"
assert len(calls) == 1
```

**This passes, but is not enough.** Two requests at the same moment could both find no row and both call the provider. It would also fail if the process stopped between the charge and the insert.

A real version saves a "pending" row **first**, using the unique key to stop the second request, and sends the same key to the provider. The parallel and crash tests in the table exist to prove exactly this.

**The lesson:** a simple test shows that the normal case works. The expensive bugs are usually in timing and failure, so test those on purpose.

## 14. Choosing quickly

| Need | Start with |
|---|---|
| Check a calculation or rule | Unit test |
| Check SQL or a queue | Integration test with the real product |
| Stop services breaking each other | Contract test or schema check |
| Check that the main journey works | A few end-to-end tests |
| Check after a release | Smoke test |
| Know your capacity | Load test |
| Trust your failover | Fault injection |
| Release something risky | Canary |
| Prepare the team | Game day |

**In an interview or design review,** state the choice, the reason and the cost: "I would use contract tests between services because they find API breaks before release. The cost is that both teams must maintain them, and they do not check the whole journey, so I would keep a few end-to-end tests."

When you say that a system is highly available, also say **how you would prove it**.

## 15. Check yourself

Try answering before opening each one.

<details>
<summary>Coverage is 95%, but bugs still reach production. How is that possible?</summary>

Coverage shows that code ran, not that the results were checked. Tests may have weak assertions, or miss edge cases, timing, failures and differences between services.
</details>

<details>
<summary>A test fails about once in 50 runs. What should you do?</summary>

Do not just run it again. Find the cause, which is often a fixed wait, shared data, time or ordering. If you must isolate it, give it an owner and a date. It may also be showing a real timing bug in the product.
</details>

<details>
<summary>All tests pass with a mocked provider, but production fails. What was missing?</summary>

A check that the mock matches reality, such as a contract test or a small integration test in the provider's test environment.
</details>

<details>
<summary>What is the difference between a load test and a stress test?</summary>

A load test checks the expected peak. A stress test goes beyond it, to find the breaking point and see whether the system fails and recovers in a controlled way.
</details>

<details>
<summary>How would you show that your system survives losing a zone?</summary>

Write down the expected result, then remove one zone in a test environment under realistic load. Measure errors and recovery time against the target, fix problems and repeat regularly.
</details>
