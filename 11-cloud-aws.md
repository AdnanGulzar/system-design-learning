# How the Cloud Works in System Design, with AWS Examples

Cloud providers rent out computers, storage, databases and networks by use. You can start in minutes and pay for what you need. In return, you accept the provider's limits, prices and some dependence on them.

This note uses AWS for examples. Azure and Google Cloud offer similar building blocks. Services, limits and prices change often, so check the official documentation before deciding.

All notes: [README](README.md)

## Contents

1. [Who manages what](#1-who-manages-what)
2. [Regions and availability zones](#2-regions-and-availability-zones)
3. [Networking](#3-networking)
4. [Compute](#4-compute)
5. [Storage and databases](#5-storage-and-databases)
6. [Messaging and integration](#6-messaging-and-integration)
7. [Access control with IAM](#7-access-control-with-iam)
8. [Cost](#8-cost)
9. [Common architectures](#9-common-architectures)
10. [AWS, Azure and Google Cloud names](#10-aws-azure-and-google-cloud-names)
11. [Trade-offs](#11-trade-offs)
12. [Challenges](#12-challenges)
13. [Worked example: a photo sharing app](#13-worked-example-a-photo-sharing-app)
14. [Choosing quickly](#14-choosing-quickly)
15. [Check yourself](#15-check-yourself)

## 1. Who manages what

| Model | You manage | The provider manages | Example |
|---|---|---|---|
| IaaS | Operating system, app, data | Hardware, virtualisation | EC2 |
| PaaS | App and data | Servers, operating system, runtime | Elastic Beanstalk |
| FaaS (functions) | Your function code | Servers and scaling | Lambda |
| SaaS | Your settings and data | The whole application | Email or CRM software |

**Shared responsibility:** the provider secures the cloud itself. You secure what you put in it: access rules, data, network settings and, on virtual machines, operating system updates. Many cloud data leaks come from customer settings, not from the provider being broken into.

Moving down the table means less work, but also less control.

## 2. Regions and availability zones

```mermaid
flowchart TB
    subgraph Region
        subgraph Zone A
            A1[App]
            D1[(Database: primary)]
        end
        subgraph Zone B
            A2[App]
            D2[(Database: standby)]
        end
    end
    D1 -->|synchronous copy| D2
```

| Term | Meaning | Protects against |
|---|---|---|
| Availability zone (AZ) | One or more separate data centres in a region | Losing a building or its power |
| Region | A geographic area with several zones | Using two: a regional outage |
| Edge location | A small site near users, used by the CDN | Long distances |

**Use at least two zones for production.** Use several regions only when you have a clear reason, such as strict recovery targets, distant users or data residency laws. It adds a lot of cost and complexity.

**Choose a region by** user location, legal rules, available services and price.

## 3. Networking

A **VPC** is your private network in the cloud, divided into **subnets**.

```mermaid
flowchart LR
    I[Internet] --> L[Load balancer: public subnets]
    L --> A[App: private subnets]
    A --> D[(Database: private subnets)]
    A --> N[NAT gateway]
    N --> I
```

| Part | Job |
|---|---|
| Public subnet | Has a route to and from the internet |
| Private subnet | Cannot be reached directly from the internet |
| NAT gateway | Lets private servers make outgoing calls |
| Security group | A firewall for a resource; replies are allowed automatically |
| Network ACL | A firewall for a subnet; replies need their own rule |
| VPC endpoint | A private path to AWS services without using the internet |

Security groups can refer to **each other**: "the database accepts connections only from the app's group". This keeps working when servers change.

| Load balancer | Layer | Use for |
|---|---|---|
| Application (ALB) | 7, understands HTTP | Web apps, routing by path or host |
| Network (NLB) | 4, TCP and UDP | Very high traffic, fixed IPs, other protocols |

## 4. Compute

| Service | What it is | Suits | Cost to accept |
|---|---|---|---|
| EC2 | Virtual machines | Full control, special hardware | You update and manage them |
| ECS | AWS's container service | Containers without Kubernetes | Specific to AWS |
| EKS | Managed Kubernetes | Many services, existing Kubernetes skills | More complex |
| Fargate | Runs containers without managing servers | Small teams; works with ECS and EKS | Often a higher price per unit of compute |
| Lambda | Runs functions for each event | Uneven traffic, small jobs | Cold starts; 15 minutes at most per normal run |

**Lambda and databases:** a traffic spike can start hundreds of functions, each opening a connection. Use a proxy such as RDS Proxy, limit how many run at once, or use a database that works over HTTP, such as DynamoDB.

## 5. Storage and databases

| Service | Type | Use for |
|---|---|---|
| S3 | Object storage | Images, backups, static sites, data lakes |
| EBS | Block storage | Disks for EC2 |
| EFS | File storage | Files shared by several servers |
| RDS | Managed relational | PostgreSQL, MySQL and others |
| Aurora | AWS's relational database, compatible with PostgreSQL and MySQL | Fast failover, many read replicas |
| DynamoDB | Key-value and document | Simple access at very large scale |
| ElastiCache | In-memory | Caching, sessions |
| OpenSearch Service | Search | Full-text search, logs |
| Redshift / Athena | Analytics | Data warehouse / SQL directly on S3 files |

**S3 classes** trade storage price for access price and speed. **Lifecycle rules** can move old files to cheaper classes automatically.

**Keep S3 private by default.** Share single files with short-lived pre-signed URLs, or serve them through CloudFront.

**RDS Multi-AZ and read replicas are different:**

| | Multi-AZ standby | Read replica |
|---|---|---|
| Purpose | Availability | More read capacity |
| Copying | Synchronous | Asynchronous |
| Serves reads | No, in the basic single-standby setup | Yes |

**DynamoDB:** list your queries **before** designing the table, because the keys decide which queries are possible. Changing your mind later is expensive.

## 6. Messaging and integration

| Service | Type | Use for |
|---|---|---|
| SQS | Queue | Background work |
| SNS | Pub/sub | Sending one message to many |
| EventBridge | Event bus with filtering rules | Connecting AWS services, SaaS and your apps |
| Kinesis Data Streams | Event stream | Ordered, replayable data |
| MSK | Managed Kafka | Teams that need Kafka itself |
| Step Functions | Workflow | Multi-step processes with retries |

A standard SQS queue can deliver duplicates and change the order. A FIFO queue keeps order within a message group and removes duplicates within a limited period, but has lower throughput. Your consumer should still be [idempotent](04-messaging.md#6-duplicates-and-idempotent-consumers).

## 7. Access control with IAM

IAM decides **who** can do **what** to **which resource**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-photos/uploads/*"
    }
  ]
}
```

This allows reading and writing files in one folder only. It does not allow deleting them or using any other bucket.

- Access is denied unless a policy allows it, and an explicit deny always wins.
- Give services **roles**, which provide temporary credentials, instead of long-lived access keys.
- Avoid `"Action": "*"` and `"Resource": "*"`.
- Protect the root user with MFA and do not use it for daily work.
- Use separate accounts for production and development, so that a mistake in one cannot reach the other.

## 8. Cost

| Buying option | How | Suits |
|---|---|---|
| On-demand | Pay for use, no commitment | New or uneven work |
| Savings Plans or reserved | Commit for one or three years for a discount | Steady, predictable use |
| Spot | Spare capacity at a big discount, can be taken back at short notice | Batch jobs that can restart |

**Costs that surprise people:**

- data sent out to the internet
- traffic between zones and regions
- NAT gateways, which charge by the hour and for the data processed
- logs kept for ever
- test systems left running
- storage of old backups and unused disks

**Good habits:** set a budget alert on the first day, tag everything with an owner and project, switch off test systems at night, and review the bill every month.

Budget alerts only **warn** you. They do not stop spending unless you add an automatic action.

## 9. Common architectures

### Classic web app

```mermaid
flowchart LR
    U[Users] --> R[Route 53]
    R --> CF[CloudFront]
    CF --> ALB[Load balancer]
    ALB --> E[ECS in two zones]
    E --> C[(ElastiCache)]
    E --> DB[(RDS Multi-AZ)]
```

Suits most business applications. Costs something even with no traffic.

### Serverless API

```mermaid
flowchart LR
    U[Users] --> G[API Gateway]
    G --> L[Lambda]
    L --> D[(DynamoDB)]
```

Suits small teams and uneven traffic. Cost is close to zero when idle, but can be high with heavy, steady traffic.

### Event processing

```mermaid
flowchart LR
    S[(S3 upload)] --> Q[SQS]
    Q --> W[Lambda or ECS workers]
    W --> D[(Database)]
    Q --> X[Dead-letter queue]
```

Suits background work such as processing files.

### Static website

S3 with CloudFront. It is cheap, fast and has no servers.

## 10. AWS, Azure and Google Cloud names

| Need | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines | Compute Engine |
| Functions | Lambda | Functions | Cloud Run functions |
| Kubernetes | EKS | AKS | GKE |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Relational database | RDS, Aurora | Azure SQL, Azure Database for PostgreSQL | Cloud SQL, AlloyDB |
| NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable |
| Queue | SQS | Service Bus | Pub/Sub, Cloud Tasks |
| CDN | CloudFront | Front Door | Cloud CDN |
| Access control | IAM | Entra ID and Azure RBAC | Cloud IAM |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |

These are similar, not identical. Learn the idea first and the product name second.

## 11. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Managed vs self-run | Managed: less work, but higher price and fewer settings | Self-run: full control, but you handle updates and failures | What does an engineer's time cost? |
| Serverless vs always-on | Serverless: no idle cost, but cold starts and limits | Always-on: steady speed, but you pay when idle | How uneven is the traffic? |
| ECS vs EKS | ECS: simpler | EKS: portable skills and many tools, but more to run | Do we really need Kubernetes? |
| RDS vs DynamoDB | RDS: flexible queries | DynamoDB: huge scale, but fixed query patterns | Do we know all our queries? |
| One vs several regions | One: simple | Several: survives a regional failure, but costly | What RTO has the business agreed to? |
| Lock-in vs portability | Provider services: quick to build | Portable tools: easier to move, but more work | How likely is a move, really? |
| On-demand vs commitment | On-demand: flexible | Commitment: cheaper, but fixed | Which part of our use never goes away? |
| One vs several accounts | One: easy to start | Several: safer separation, but more setup | Could a test mistake reach production? |

## 12. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Surprise bill | Costs rise unnoticed | Budget alerts, tags, monthly review |
| Public data by mistake | Private files are exposed | Block public access, automatic checks |
| Too many permissions | One stolen key opens everything | Least privilege, roles, regular reviews |
| Service limits | Scaling stops at a quota | Check quotas early, request increases in advance |
| Cold starts | Some requests are slow | Smaller functions, provisioned capacity, or containers |
| Too many connections | Functions exhaust the database | RDS Proxy, limits on how many run at once |
| Zone failure | Half of the capacity is gone | Several zones with spare capacity |
| Manual changes | Nobody knows how it was built | Infrastructure as code |
| Lock-in | Moving would be very expensive | Keep business logic separate from provider code |
| Provider outage | Several services fail together | Graceful degradation, tested recovery plan |

## 13. Worked example: a photo sharing app

Users upload photos, and friends view them. Traffic is small today but may grow quickly.

```mermaid
flowchart LR
    U[App] -->|step 1: request upload URL| A[API on Fargate]
    U -->|step 2: upload directly| S[(S3 originals)]
    S -->|step 3: event| Q[SQS]
    Q --> L[Lambda: resize]
    L --> T[(S3 thumbnails)]
    A --> D[(RDS PostgreSQL)]
    CF[CloudFront] --> T
    U -->|step 4: view| CF
```

| Decision | Why | Cost |
|---|---|---|
| Upload straight to S3 | Large files do not pass through the API | The app must handle two steps |
| Lambda for resizing | Short jobs, uneven traffic | Very large files may need containers instead |
| SQS between S3 and Lambda | Absorbs spikes and allows retries | Thumbnails appear a moment later |
| PostgreSQL on RDS | Users, friends and albums are relational | Scaling writes needs work later |
| CloudFront for viewing | Faster, and fewer requests to S3 | Private photos need signed URLs or cookies |
| Lifecycle rule for originals | Old photos are rarely opened at full size | Opening one may cost more or take longer |

**A trap:** if the function writes thumbnails to the **same** place that starts it, every thumbnail starts another run. This loop can create a very large bill. Use a separate bucket.

**How it would grow:** add a cache for busy albums, then read replicas, then consider DynamoDB for the largest table.

## 14. Choosing quickly

| Need | Start with |
|---|---|
| Web app in containers | ECS with Fargate behind an ALB |
| Small API with uneven traffic | API Gateway, Lambda and DynamoDB |
| Relational data | RDS PostgreSQL with Multi-AZ |
| Files and images | S3 with CloudFront |
| Background jobs | SQS with Lambda or ECS workers |
| One event to many services | SNS to several SQS queues, or EventBridge |
| Multi-step process | Step Functions |
| Cheap batch processing | Spot instances |
| Staff sign-in | IAM Identity Center |

**In an interview or design review,** state the choice, the reason and the cost: "I would use Fargate because the team is small and does not want to manage servers. The cost is a higher price for compute, which we can review when usage is steady."

Name the **building block** first ("a queue") and the product second ("such as SQS"). It shows that you understand the idea.

## 15. Check yourself

Try answering before opening each one.

<details>
<summary>What is the difference between RDS Multi-AZ and a read replica?</summary>

Multi-AZ keeps a synchronous standby for failover. A read replica is an asynchronous copy that adds read capacity and can be behind. Many systems use both.
</details>

<details>
<summary>Your app runs in two zones and needs 6 servers at peak. How many do you run?</summary>

12, with 6 in each zone, if you must handle the full peak after losing one. With three zones, 9 would be enough: 3 in each.
</details>

<details>
<summary>A server needs to read from S3. Should you put an access key on it?</summary>

No. Give it an IAM role with permission for only the files it needs. It then receives temporary credentials automatically.
</details>

<details>
<summary>You set a budget alert of $50. Can the bill go over $50?</summary>

Yes. An alert only tells you, and cost data arrives with a delay. To limit spending, you need automatic actions, quotas and limits in the design.
</details>

<details>
<summary>When would Lambda be a poor choice?</summary>

For long jobs, steady heavy traffic, large amounts of local state, or very strict latency needs. Containers usually suit those better.
</details>
