# How Observability Works in System Design

Observability is the ability to understand what a system is doing from the information it produces. Monitoring tells you **that** something is wrong. Observability helps you find out **why**, even for a problem nobody expected.

All notes: [README](README.md)

## Contents

1. [The three signals](#1-the-three-signals)
2. [Logs](#2-logs)
3. [Metrics](#3-metrics)
4. [Traces](#4-traces)
5. [What to measure](#5-what-to-measure)
6. [SLIs, SLOs and error budgets](#6-slis-slos-and-error-budgets)
7. [Alerts](#7-alerts)
8. [Handling incidents](#8-handling-incidents)
9. [Trade-offs](#9-trade-offs)
10. [Challenges](#10-challenges)
11. [Worked example: slow checkout](#11-worked-example-slow-checkout)
12. [Choosing quickly](#12-choosing-quickly)
13. [Check yourself](#13-check-yourself)

## 1. The three signals

| Signal | Answers | Strength | Cost |
|---|---|---|---|
| Metrics | Is something wrong, and how much? | Cheap to store, quick to query | Little detail |
| Traces | Where is the time going? | Follows one request across services | Needs every service to take part |
| Logs | What exactly happened? | Rich detail | Expensive at high volume |

```mermaid
flowchart LR
    S[Services] --> C[Collector]
    C --> M[(Metrics)]
    C --> T[(Traces)]
    C --> L[(Logs)]
    M --> D[Dashboards and alerts]
    T --> D
    L --> D
```

A typical investigation goes **metric → trace → log**. This only works if they share IDs, so that you can jump from one to the next.

**OpenTelemetry** is a widely supported open standard for producing all three. Using it makes it easier to change monitoring tools later.

## 2. Logs

Write logs as **structured data**, not sentences, so that tools can search them:

```json
{
  "time": "2027-01-01T10:15:02Z",
  "level": "error",
  "service": "payments",
  "message": "charge failed",
  "trace_id": "4bf92f3577b34da6",
  "order_id": "o-1001",
  "reason": "provider_timeout",
  "duration_ms": 3000
}
```

| Level | Use for |
|---|---|
| ERROR | Something failed and may need attention |
| WARN | Unusual, but handled |
| INFO | Important business events |
| DEBUG | Details for developers, normally off in production |

**Good habits:**

- Include the trace ID in every line.
- Never log passwords, tokens, card numbers or unnecessary personal data.
- Log an error once, where it is handled, not at every layer.
- Keep logs for a set time, for example debug logs for days and audit logs for longer.

## 3. Metrics

| Type | What it does | Example |
|---|---|---|
| Counter | Only goes up | Total requests |
| Gauge | Goes up and down | Current queue length |
| Histogram | Counts values in ranges | Request duration, for percentiles |

**You cannot average percentiles.** If server A has a p99 of 100 ms and server B has a p99 of 900 ms, the overall p99 is not necessarily 500 ms. Combine the histograms, then calculate.

### Cardinality

Each different combination of labels creates a separate series:

```text
10 endpoints × 5 status groups × 20 servers          = 1,000 series
The same, with a label for 100,000 users             = 100,000,000 series
```

Keep labels to small, fixed sets such as endpoint or status. Put user and order IDs in logs and traces.

## 4. Traces

A **trace** is the full journey of one request. It is made of **spans**, one for each piece of work.

```text
Checkout request                       [==============================] 1,200 ms
  Check stock                          [==]                                80 ms
  Take payment                             [======================]       900 ms
    Call payment provider                    [===================]        850 ms
  Save order                                                       [==]    70 ms
```

It is easy to see that the payment provider takes most of the time.

For this to work, each service must pass the trace ID on, usually in the `traceparent` HTTP header. Messages in queues need it too.

**Sampling:** storing every trace can be expensive.

| Method | Decides | Strength | Weakness |
|---|---|---|---|
| Head-based | At the start of the request | Simple and cheap | May miss the rare failures |
| Tail-based | After the request ends | Can keep all errors and slow requests | Must hold traces for a while first |

## 5. What to measure

| Method | Use for | Measures |
|---|---|---|
| RED | Services | Rate, Errors, Duration |
| USE | Resources such as CPU and disks | Utilisation, Saturation, Errors |
| Four golden signals | Overall service health | Latency, traffic, errors, saturation |

Measure successful and failed requests separately. Fast errors can make average latency look good during an outage.

**Also measure the business.** "Orders per minute" can reveal problems that technical metrics miss, such as a broken button that causes no errors.

**Measure from outside as well:**

- **Synthetic monitoring:** a script goes through the main steps every few minutes, even when there are no users.
- **Real user monitoring (RUM):** measures what real browsers and phones experience.

## 6. SLIs, SLOs and error budgets

| Term | Meaning | Example |
|---|---|---|
| SLI | What you measure | Share of checkouts that succeed within 2 seconds |
| SLO | Your target | 99.9% over 30 days |
| SLA | Your promise to customers, often with a penalty | 99.5%, or a refund |

Set the SLA lower than the SLO, so that you notice a problem before breaking a promise.

The **error budget** is what the SLO allows to fail:

```text
SLO 99.9%, 1,000,000 requests in 30 days
Error budget = 0.1% = 1,000 failed requests
```

- **Budget left:** release new features and take reasonable risks.
- **Budget used up:** slow down releases and work on reliability.

This turns "fast or stable?" from an argument into a number both sides agreed on.

**100% is the wrong target.** It is extremely expensive, prevents change, and users cannot notice it when their own network is less reliable than that.

## 7. Alerts

**Alert on what users feel, not on every cause.** "Checkout is failing" deserves a call at night. "CPU is at 85%" often does not, if users are fine.

| Level | Meaning | Action |
|---|---|---|
| Page | Users are affected now | Wake someone up |
| Ticket | Needs work soon | Handle in working hours |
| Dashboard | Useful background | Look when investigating |

Every page should be urgent, need a person, and link to a runbook.

### Burn rate

**Burn rate** is how fast you are using the error budget. At a rate of 1, it lasts exactly the whole period.

```text
SLO 99.9% → allowed error rate 0.1%
Current error rate 1.44% → burn rate = 1.44 ÷ 0.1 = 14.4

In one hour:  14.4 ÷ 720 hours = 2% of a 30-day budget
At this rate: the budget is gone in about 2 days
```

Alert quickly on a high burn rate and more slowly on a low one. Checking both a long and a short window stops the alert from continuing after the problem is fixed.

## 8. Handling incidents

```mermaid
flowchart LR
    A[Detect] --> B[Assess impact]
    B --> C[Reduce harm]
    C --> D[Find the cause]
    D --> E[Fix]
    E --> F[Review and learn]
```

**Reduce harm before finding the cause.** If a release caused the problem, roll back first and investigate afterwards.

| Role | Job |
|---|---|
| Incident lead | Coordinates and makes decisions |
| Investigators | Find and fix the problem |
| Communicator | Keeps users and colleagues informed |

In a small team, one person may have several roles, but it should be clear who is leading.

**Blameless review:** ask how the system allowed the mistake, not who made it. People hide information when they fear blame. Each review should end with a few actions that have an owner and a date.

## 9. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Detail vs cost | Keep everything: easy to investigate, but expensive | Keep less: cheaper, but gaps | Which data did we use in the last incident? |
| Head vs tail sampling | Head: simple | Tail: keeps the interesting traces, but more to run | How often do we miss a rare failure? |
| Long vs short retention | Long: shows trends | Short: cheaper and more private | Is there a legal or business need? |
| More vs fewer alerts | More: catches more, but people stop listening | Fewer: trusted, but may miss something | Would someone act on this at 3 a.m.? |
| Strict vs relaxed SLO | Strict: happier users, but slower change | Relaxed: faster change, more failures | At what point do users complain? |
| Managed vs self-hosted tools | Managed: quick to start, but cost grows with data | Self-hosted: more control, but you run it | Who will maintain it? |
| Automatic vs custom tracing | Automatic: quick and broad | Custom: shows business steps, but takes effort | Can we see the steps that matter to us? |
| One tool vs several | One: easy to connect signals | Several: best of each, but harder to link | Can we go from an alert to its logs quickly? |

## 10. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Alert fatigue | People ignore alerts, including real ones | Delete or fix noisy alerts, use SLOs |
| Broken traces | A service does not pass on the ID | Shared libraries, OpenTelemetry, tests |
| Cardinality explosion | Metric storage becomes slow or costly | Limit labels, review new ones |
| High log cost | The bill grows faster than traffic | Sampling, shorter retention, metrics instead of logs |
| Personal data in logs | A privacy problem | Remove fields at the source, scan for leaks |
| Too many dashboards | Nobody knows which to open | One overview per service, delete old ones |
| Silent failure | A job stops and nothing complains | Alert when an expected signal is **missing** |
| Monitoring fails as well | You are blind during an outage | Run it separately, add an outside check |
| Unclear owners | An alert reaches nobody | Each service and alert has an owning team |

## 11. Worked example: slow checkout

At 14:05 an alert arrives: the checkout SLO is burning its budget 14 times too fast.

| Time | Step | Finding |
|---|---|---|
| 14:05 | Alert | Checkout is failing for some users |
| 14:07 | Dashboard (metrics) | p99 rose from 800 ms to 6 s; traffic is normal |
| 14:09 | Recent changes | Payment service was released at 13:58 |
| 14:10 | **Roll back** | Errors begin to fall |
| 14:16 | Dashboard | Back to normal |
| 14:30 | Trace of a slow request | 40 separate database queries in one request |
| 14:40 | Logs with that trace ID | The new code loads each discount separately |

**The cause** is an N+1 query. It was not noticed in testing because the test orders had only one discount.

**Actions after the review:**

| Action | Prevents |
|---|---|
| Load discounts in one query | This bug |
| Test with realistic orders | Similar bugs |
| Release to 5% of users first, with automatic rollback | Wide impact from any bad release |
| Alert on queries per request | Finding it late next time |

**The lesson:** the team rolled back at 14:10 without knowing the cause. That ended the problem sooner for users.

## 12. Choosing quickly

| Need | Start with |
|---|---|
| New service | RED metrics, structured logs, a health check |
| Find slow calls across services | Distributed tracing |
| Count something common | A metric, not a log |
| Investigate one user's problem | Logs and traces by ID |
| Know when to wake someone | SLO burn-rate alerts |
| Check that a scheduled job ran | An alert on a missing signal |
| Know the site works at night | Synthetic monitoring |
| Small team, few services | Managed tool with sensible defaults |

**In an interview or design review,** state the choice, the reason and the cost: "I would alert on checkout success against a 99.9% SLO because that is what users feel. The cost is that we may notice a full disk later, so that creates a ticket before it becomes urgent."

## 13. Check yourself

Try answering before opening each one.

<details>
<summary>Why should you not add user_id as a metric label?</summary>

Each user creates new series, which makes the metrics system slow and expensive. Put user IDs in logs and traces.
</details>

<details>
<summary>Your SLO is 99.9% for 2 million requests a month. How many can fail?</summary>

0.1% of 2 million is 2,000 requests.
</details>

<details>
<summary>CPU is at 90% but users see no problem. Should it wake someone?</summary>

Usually not. Create a ticket or watch the trend. Page people when users are affected, or are about to be.
</details>

<details>
<summary>A nightly backup job silently stopped two weeks ago. Which alert would have caught it?</summary>

An alert that fires when no successful backup has been recorded for, say, 26 hours. Alerts that wait for an error cannot see a job that never runs.
</details>

<details>
<summary>During an incident, should you find the cause before rolling back?</summary>

Normally no. If a recent release is a likely cause and rolling back is safe, do that first. Logs and traces remain available for the investigation.
</details>
