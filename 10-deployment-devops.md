# How Deployment and DevOps Work in System Design

Deployment is how code gets from a developer's computer to users. DevOps is a way of working where the people who build software also share responsibility for running it. The aim is to make releases small, frequent, safe and easy to undo.

All notes: [README](README.md)

## Contents

1. [From commit to production](#1-from-commit-to-production)
2. [CI and CD](#2-ci-and-cd)
3. [Containers](#3-containers)
4. [Kubernetes basics](#4-kubernetes-basics)
5. [Deployment strategies](#5-deployment-strategies)
6. [Feature flags](#6-feature-flags)
7. [Database changes](#7-database-changes)
8. [Infrastructure as code](#8-infrastructure-as-code)
9. [Environments and configuration](#9-environments-and-configuration)
10. [Measuring delivery](#10-measuring-delivery)
11. [Trade-offs](#11-trade-offs)
12. [Challenges](#12-challenges)
13. [Worked example: releasing a new checkout](#13-worked-example-releasing-a-new-checkout)
14. [Choosing quickly](#14-choosing-quickly)
15. [Check yourself](#15-check-yourself)

## 1. From commit to production

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C[Test and scan]
    C --> D[(Artifact registry)]
    D --> E[Staging]
    E --> F[Canary: 5% of users]
    F -->|healthy| G[All users]
    F -->|unhealthy| H[Roll back]
```

**Build once, deploy many times.** The same artifact moves through every environment, and only the configuration changes. If you rebuild for production, you release something that was never tested.

**Small releases are safer.** With 5 changes in a release, the cause of a problem is easy to find. With 200 changes, it is not.

## 2. CI and CD

| Term | Meaning |
|---|---|
| Continuous integration (CI) | Everyone merges often, and every change is built and tested automatically |
| Continuous delivery | Every change that passes is ready to release; a person decides when |
| Continuous deployment | Every change that passes is released automatically |

A small GitHub Actions example:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
      - run: pip install -r requirements.txt
      - run: pytest
```

Check for the current action versions before using it. For stronger protection, pin actions to a full commit hash.

**Keep the pipeline fast.** If it takes an hour, people make bigger, riskier changes. Use caching, run tests in parallel, and put quick checks first.

**Protect the pipeline.** It can usually change production, so limit who can edit it and give it short-lived credentials.

### Branching

| Approach | How | Suits |
|---|---|---|
| Trunk-based | Short branches, merged within a day or two | Frequent releases, good automated tests |
| Long-lived release branches | Several versions kept in parallel | Software that customers install themselves |

Long-lived feature branches drift from the main code and become painful to merge.

## 3. Containers

A container packages an app with what it needs, so that it runs the same way everywhere.

| | Virtual machine | Container |
|---|---|---|
| Includes | A full operating system | The app and its libraries |
| Kernel | Its own | Shared with the host |
| Start time | Often tens of seconds or more | Often a second or less |
| Isolation | Stronger | Weaker |

```dockerfile
FROM python:3.13-slim
WORKDIR /app

# Dependencies change rarely, so this layer is usually reused
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --no-create-home appuser
USER appuser

CMD ["python", "main.py"]
```

**Good habits:**

- Copy the dependency list before the code, so that the slow step can be cached.
- Do not run as root.
- Use small base images and scan them.
- Never put secrets in an image. They stay in its layers even if a later step deletes them.
- Treat containers as temporary. Store data somewhere else.

## 4. Kubernetes basics

Kubernetes runs containers across many machines. You describe the **desired state**, and it keeps working to match it.

| Object | Job |
|---|---|
| Pod | One or more containers that run together |
| Deployment | Keeps a number of identical pods running and handles updates |
| Service | A stable address for a changing group of pods |
| Ingress or Gateway | Brings in traffic from outside |
| ConfigMap / Secret | Settings / sensitive settings |
| StatefulSet | Pods that need a fixed identity and storage |
| Horizontal Pod Autoscaler | Changes the number of pods with the load |

```mermaid
flowchart LR
    U[Users] --> G[Ingress or Gateway]
    G --> S[Service]
    S --> P1[Pod]
    S --> P2[Pod]
    S --> P3[Pod]
    D[Deployment] -.->|keeps 3 running| P1
    D -.-> P2
    D -.-> P3
```

If a pod crashes, the Deployment replaces it. If a machine fails, its pods start on another one.

Kubernetes Secrets are only base64-encoded by default, which is **not** encryption. Turn on encryption at rest and restrict access.

**Do you need it?** Kubernetes is powerful, but takes real effort to learn and run. For a few services, a managed container platform is usually enough.

## 5. Deployment strategies

| Strategy | How it works | Strength | Cost |
|---|---|---|---|
| Recreate | Stop the old version, start the new one | Simple, versions never mix | Downtime |
| Rolling | Replace a few servers at a time | No extra environment | Both versions run together; slower rollback |
| Blue-green | Two full environments, then switch traffic | Very quick switch back | Double capacity for a while |
| Canary | A small share of users first, then more | Limits the harm | Needs good metrics |
| Shadow | Copy real traffic to the new version, ignore its answers | No effect on answers | Must not repeat side effects such as payments |

### Graceful shutdown

Old servers must finish their work before they stop:

1. Stop receiving new requests.
2. Finish the current ones, within a time limit.
3. Close connections and exit.

Without this, every release causes a few failed requests.

### When should a canary stop?

Compare the canary with the current version **at the same time**, not with yesterday. Roll back automatically if its errors or latency are clearly worse. Wait for enough traffic: with only 20 requests, a 1% error rate is invisible.

## 6. Feature flags

A flag separates **deploying** code from **releasing** a feature:

```python
import hashlib

def is_enabled(flag, user_id, percent):
    digest = hashlib.sha256(f"{flag}:{user_id}".encode()).hexdigest()
    return int(digest, 16) % 100 < percent

# The same user always gets the same answer
assert is_enabled("new-checkout", 42, 50) == is_enabled("new-checkout", 42, 50)

# Anyone included at 10% is still included at 50%
early = {u for u in range(1000) if is_enabled("new-checkout", u, 10)}
later = {u for u in range(1000) if is_enabled("new-checkout", u, 50)}
assert early <= later
```

A flag can be switched off in seconds, which is often quicker than a rollback.

**The cost:** each flag doubles the number of possible combinations. Ten flags give 2^10 = 1,024. Give each one an owner and an end date, and remove it when the rollout is done.

## 7. Database changes

Code can be rolled back easily, but data cannot. During a rolling release, old and new code use the database **at the same time**, so every change must work for both.

Use **expand and contract**: add the new structure, move over gradually, and remove the old one later. The [databases note](03-databases.md#changing-a-schema-without-downtime) has the full steps.

| Risky | Safer |
|---|---|
| Rename a column | Add a new one, copy, switch, then remove the old one |
| Delete a column now | Stop using it, wait for a release or two, then delete |
| Update millions of rows at once | Small batches with pauses |
| Create an index that blocks writes | Use the database's online option |
| Migrate when the app starts | Run it as a separate, single step |

## 8. Infrastructure as code

Infrastructure as code (IaC) describes servers, networks and databases in files. Terraform, OpenTofu, Pulumi and AWS CloudFormation are common tools.

| Benefit | Cost |
|---|---|
| Changes are reviewed like code | A tool and language to learn |
| Environments can be recreated | A mistake can delete a lot quickly |
| History shows who changed what | The tool's state must be protected |

- **Always read the plan** before applying it, especially anything marked for deletion.
- **Drift** is when someone changes the real system by hand, and the files no longer match it.
- **GitOps** keeps the desired state in Git, and a tool such as Argo CD or Flux applies it continuously.
- **Immutable infrastructure** means replacing servers instead of changing them, so they do not slowly become different.

## 9. Environments and configuration

| Environment | Purpose |
|---|---|
| Local | Fast work by one developer |
| Preview | A temporary copy for one change |
| Staging | Final check, as close to production as is practical |
| Production | Real users |

- Keep settings **outside** the code, in environment variables or a configuration service.
- Keep secrets in a secrets manager.
- Do not copy real customer data into test environments. Create or anonymise it.
- Staging is never identical to production, which is why canaries and quick rollbacks still matter.

Configuration changes cause outages too. Review them and release them gradually, just like code.

## 10. Measuring delivery

The DORA research programme made these measures popular:

| Measure | Question |
|---|---|
| Deployment frequency | How often do we release? |
| Lead time for changes | How long from commit to production? |
| Change failure rate | How many releases cause a problem? |
| Time to restore | How quickly do we recover from a failed release? |

Look at them together. Releasing more often is only good if failures stay low. Use them to improve the process, not to rank people.

## 11. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Delivery vs deployment | Manual approval: control, but waiting | Automatic: fast, but relies on tests | Do we trust our tests and rollback? |
| Canary vs blue-green | Canary: few users affected, but slower | Blue-green: quick switch, but everyone is affected at once | Do we have enough traffic and good metrics? |
| Kubernetes vs simpler platform | Kubernetes: flexible and portable, but complex | Simpler: less work, but fewer options | Who will look after the cluster? |
| Flags vs separate releases | Flags: instant control, but extra complexity | Releases: simpler code, slower to undo | Will we really remove the flag? |
| Trunk vs long branches | Trunk: small merges, but needs strong tests | Long branches: isolated, but painful merges | How often do we have merge conflicts? |
| Monorepo vs many repos | Monorepo: one change can cover everything | Many: clear ownership, but harder shared changes | Do our projects often change together? |
| Roll back vs roll forward | Back: fast and known | Forward: needed if data has already changed | Is the old version still compatible with the data? |
| Speed vs safety checks | Fewer: quick feedback | More: catches more, but people avoid slow pipelines | Which checks have actually found bugs? |

## 12. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Slow pipeline | People merge less often | Cache, run in parallel, test what changed |
| Flaky tests | People ignore failures | Fix or isolate them quickly |
| Environment drift | "It worked in staging" | IaC, the same artifact everywhere |
| Breaking migration | Old code fails during the release | Expand and contract |
| Failed rollback | The old version cannot read new data | Test rollbacks, keep changes compatible |
| Lost requests during release | Connections are cut | Graceful shutdown, readiness checks |
| Leaked pipeline secrets | Attackers reach production | Short-lived credentials, limited permissions |
| Forgotten flags | Old paths nobody understands | Owners, end dates, regular removal |
| Large, rare releases | Hard to find the cause of a problem | Smaller, more frequent releases |
| Services released together | One waits for another | Compatible APIs, contract tests |

## 13. Worked example: releasing a new checkout

The team has rewritten the checkout. A mistake would cost sales directly.

1. **Merge in small parts**, behind a flag that is off.
2. **Expand the database:** add new columns that the old code can ignore.
3. **Deploy** with a rolling update. Users see no change.
4. **Turn the flag on for staff**, then for 1% of users.
5. **Compare** error rate, latency and completed orders with the old checkout.
6. **Increase** to 10%, 50% and 100%, waiting between steps.
7. **Clean up** after two stable weeks: remove the flag, the old code and the old columns.

```mermaid
flowchart LR
    A[Deploy, flag off] --> B[Staff]
    B --> C[1%]
    C --> D[10%]
    D --> E[50%]
    E --> F[100%]
    C -->|worse| X[Flag off]
    D -->|worse| X
    E -->|worse| X
```

**At 10%:** there are no errors, but completed orders fall by 4%. The team switches the flag off and finds that the new button is hidden below the keyboard on small phones.

| Decision | Why | Cost |
|---|---|---|
| Flag instead of only a canary | The same user always sees the same checkout | Two versions of the code for weeks |
| Measure completed orders | Errors alone would have missed the problem | Needs enough traffic to be sure |
| Delay removing old columns | Keeps rollback possible | Extra columns for a while |

**The lesson:** a release can be technically healthy and still be bad for users. Measure the result you care about.

## 14. Choosing quickly

| Need | Start with |
|---|---|
| Small team, one app | Managed platform and a simple pipeline |
| A few containers | Managed containers such as Cloud Run or AWS Fargate |
| Many services, several teams | Managed Kubernetes |
| Low-risk release | Rolling update |
| Risky change with plenty of traffic | Canary or feature flag |
| Switch back almost at once | Blue-green or feature flag |
| Test with real traffic, no user impact | Shadow |
| Schema change | Expand and contract |
| Repeatable environments | Infrastructure as code |

**In an interview or design review,** state the choice, the reason and the cost: "I would use a canary because a checkout bug is expensive. The cost is a slower release and the need for good metrics, and the database must support both versions."

## 15. Check yourself

Try answering before opening each one.

<details>
<summary>What is the difference between deploying and releasing?</summary>

Deploying puts the code on servers. Releasing makes it available to users. Feature flags let you do them at different times.
</details>

<details>
<summary>Why is renaming a database column in one step dangerous during a rolling update?</summary>

Old servers still use the old name while new ones use the new name. One of them will fail until the release is complete.
</details>

<details>
<summary>Your canary has no errors after 30 requests. Is it safe to continue?</summary>

There is not enough evidence. A problem affecting 1% of requests would often not appear in 30. Wait for more traffic and check business results as well.
</details>

<details>
<summary>You delete a password file in the last line of a Dockerfile. Is the password gone?</summary>

No. It is still in the earlier image layer. Replace the password and use a secrets manager or build-time secrets instead.
</details>

<details>
<summary>A startup with two developers and one app wants Kubernetes. What would you say?</summary>

A managed app or container platform is probably better. It provides deployments, scaling and health checks without the work of running a cluster.
</details>
