# How Security Works in System Design

Security means protecting data and systems from people who should not have access, while keeping them usable for people who should. It works best as part of the design, because it is much harder to add later.

All notes: [README](README.md)

## Contents

1. [Think like an attacker](#1-think-like-an-attacker)
2. [Authentication](#2-authentication)
3. [Sessions and tokens](#3-sessions-and-tokens)
4. [OAuth 2.0 and OpenID Connect](#4-oauth-20-and-openid-connect)
5. [Authorisation](#5-authorisation)
6. [Encryption and hashing](#6-encryption-and-hashing)
7. [Secrets](#7-secrets)
8. [Common attacks](#8-common-attacks)
9. [Network and service security](#9-network-and-service-security)
10. [Supply chain](#10-supply-chain)
11. [Privacy and audit](#11-privacy-and-audit)
12. [Trade-offs](#12-trade-offs)
13. [Challenges](#13-challenges)
14. [Worked example: a patient portal](#14-worked-example-a-patient-portal)
15. [Choosing quickly](#15-choosing-quickly)
16. [Check yourself](#16-check-yourself)

## 1. Think like an attacker

**Threat modelling** is a structured way to ask what could go wrong:

1. What are we building? Draw the data flow.
2. What can go wrong?
3. What will we do about it?
4. Did it work?

**STRIDE** helps with question 2:

| Threat | Meaning | Main defence |
|---|---|---|
| Spoofing | Pretending to be someone else | Authentication |
| Tampering | Changing data | Signatures, access control |
| Repudiation | Denying an action | Audit logs |
| Information disclosure | Leaking data | Encryption, access control |
| Denial of service | Making the system unusable | Rate limits, spare capacity |
| Elevation of privilege | Gaining more access than allowed | Authorisation, least privilege |

Look hardest at **trust boundaries**, the places where data moves from a less trusted area to a more trusted one, such as from a browser to your API.

**Three principles that apply everywhere:**

- **Least privilege:** give only the access that is needed.
- **Defence in depth:** use several layers, so one mistake is not enough to get in.
- **Secure by default:** deny access unless a rule allows it.

## 2. Authentication

Authentication answers: **who are you?**

| Method | Strength | Weakness |
|---|---|---|
| Password | Familiar | Reused, guessed and stolen |
| Password + SMS code | Better than a password alone | Codes can be stolen or phished |
| Password + authenticator app | Stronger than SMS | Codes can still be phished |
| Passkey or security key | Resists phishing, nothing to remember | Account recovery needs planning |
| Single sign-on (SSO) | One place to manage staff access | That one place becomes critical |

**Use a proven identity provider or library** instead of building login yourself. Password resets, account recovery and bot protection are easy to get wrong.

If you must store passwords, store a salted hash made by a slow password-hashing algorithm such as Argon2id, scrypt or bcrypt:

```python
import hashlib
import hmac
import os

def hash_password(password):
    salt = os.urandom(16)
    digest = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return salt, digest

def check_password(password, salt, expected):
    digest = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1)
    return hmac.compare_digest(digest, expected)

salt, stored = hash_password("correct horse")
assert check_password("correct horse", salt, stored)
assert not check_password("wrong", salt, stored)
```

This shows the idea. In a real system, use a maintained library and current recommended settings.

## 3. Sessions and tokens

After login, the system must remember the user.

| | Server-side session | JWT |
|---|---|---|
| How | The browser holds a random ID; the server stores the details | The client holds signed details |
| Check | Look up the session | Verify the signature |
| Log out at once | Easy: delete the session | Hard: valid until it expires |
| Suits | Most web apps | Several services checking access on their own |

A JWT is normally **signed, not encrypted**. Anyone holding it can read it, so never put secrets inside.

A common setup is a **short-lived access token**, lasting minutes, with a longer **refresh token** that the server can cancel.

**In browsers,** keep session IDs in cookies with these settings:

| Setting | Effect |
|---|---|
| `HttpOnly` | JavaScript cannot read the cookie |
| `Secure` | Sent only over HTTPS |
| `SameSite` | Limits sending from other sites, which helps against CSRF |

## 4. OAuth 2.0 and OpenID Connect

- **OAuth 2.0** lets an app access something for a user without seeing their password. It is about **permission**.
- **OpenID Connect (OIDC)** adds **login** on top of OAuth 2.0.

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant I as Identity provider
    participant R as API

    U->>A: Click "Sign in"
    A->>I: Redirect with a code challenge
    U->>I: Log in and approve
    I-->>A: Redirect back with a one-time code
    A->>I: Exchange code + code verifier
    I-->>A: ID token + access token
    A->>R: Call the API with the access token
```

This is the **authorisation code flow with PKCE**, the usual choice for web and mobile apps. PKCE stops a stolen code from being used, because the thief does not have the verifier.

The **ID token** tells the app who logged in. The **access token** is for calling APIs. Do not use one in place of the other.

## 5. Authorisation

Authorisation answers: **what may you do?**

| Model | Decides by | Example | Cost |
|---|---|---|---|
| RBAC (roles) | The user's role | Editors can publish | Too many roles over time |
| ABAC (attributes) | Facts about the user, item and situation | Doctors see patients in their own clinic | Rules are harder to understand and test |
| ReBAC (relationships) | Links between users and items | You can view a file because its folder was shared with you | Needs a relationship store |

Start with roles, and add finer rules when you need them.

### The most common mistake

A user is logged in and changes the ID in the URL:

```http
GET /invoices/1001   → their own invoice
GET /invoices/1002   → someone else's invoice
```

If the server checks only that they are logged in, it leaks data. Check ownership **in the query itself**:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE invoices (id INTEGER, owner_id INTEGER, total INTEGER)")
db.executemany("INSERT INTO invoices VALUES (?, ?, ?)", [(1001, 1, 50), (1002, 2, 80)])

def get_invoice(invoice_id, user_id):
    return db.execute(
        "SELECT id, total FROM invoices WHERE id = ? AND owner_id = ?",
        (invoice_id, user_id),
    ).fetchone()

assert get_invoice(1001, user_id=1) == (1001, 50)
assert get_invoice(1002, user_id=1) is None
```

Hiding a button is not authorisation. The server must check every request.

## 6. Encryption and hashing

| Tool | Reversible? | Use for |
|---|---|---|
| Symmetric encryption (AES) | Yes, with the same key | Files, database storage |
| Asymmetric encryption (RSA, elliptic curve) | Yes, with the matching private key | Agreeing keys, signatures |
| Hash (SHA-256) | No | Checking that data has not changed |
| Password hash (Argon2id) | No, and slow on purpose | Passwords |
| HMAC | No | Proving a message came from someone with the shared key |

- **In transit:** use TLS everywhere, including between internal services.
- **At rest:** encrypt disks, databases and backups. This protects against stolen storage, but not against an attacker who uses your app's own access.
- **End to end:** only the sender and receiver can read it. The server cannot search or scan the content.

**Envelope encryption:** a data key encrypts the data, and a master key in a key management service (KMS) encrypts the data key. You can change the master key without encrypting all the data again.

**Never invent your own encryption.** Use well-known libraries.

## 7. Secrets

Secrets include API keys, passwords, private keys and tokens.

- Never put them in code, Git, container images or logs.
- Store them in a secrets manager, such as AWS Secrets Manager or HashiCorp Vault.
- Prefer **short-lived credentials** given to a service automatically over long-lived keys.
- Use different secrets for each environment.

**If a secret reaches Git, replace it straight away.** Deleting the file is not enough, because it stays in the history and may already have been copied.

## 8. Common attacks

| Attack | What happens | Main defence |
|---|---|---|
| Broken access control | Users reach data that is not theirs | Check permission on every request |
| SQL injection | Input runs as part of a query | Parameterised queries |
| XSS | An attacker's script runs in another user's browser | Escape output, content security policy |
| CSRF | Another site makes the browser send a request | `SameSite` cookies, CSRF tokens |
| SSRF | Your server is tricked into calling internal addresses | Allow only known destinations, block internal ranges |
| Credential stuffing | Stolen passwords are tried on your site | MFA, rate limits, known-breach checks |
| DDoS | Too much traffic from many machines | CDN, DDoS protection, rate limits |
| Phishing | Staff or users are tricked | Passkeys, training, clear reporting |

### SQL injection in one example

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT)")
db.execute("INSERT INTO users VALUES ('amina')")

text = "nobody' OR '1'='1"

# Unsafe: the input becomes part of the SQL and matches every row
unsafe = db.execute(f"SELECT name FROM users WHERE name = '{text}'").fetchall()
assert unsafe == [("amina",)]

# Safe: the input is only ever treated as a value
safe = db.execute("SELECT name FROM users WHERE name = ?", (text,)).fetchall()
assert safe == []
```

**Validate input** for type, length and allowed values, but do not rely on that alone. The defences in the table are still needed.

## 9. Network and service security

```mermaid
flowchart LR
    U[Users] --> E[CDN + WAF + DDoS protection]
    E --> L[Load balancer: public subnet]
    L --> A[App servers: private subnet]
    A -->|mTLS| B[Internal service]
    A --> D[(Database: private subnet)]
```

- Only the edge should be reachable from the internet.
- The database accepts connections only from the services that need it.
- A **WAF** (web application firewall) blocks common attack patterns, but does not fix unsafe code.
- **Zero trust** means that being inside the network proves nothing. Every request is checked.
- With **mTLS**, both sides prove who they are, not just the server.

**Webhooks:** anyone can call a public URL, so check the signature before trusting the content:

```python
import hashlib
import hmac

def is_valid(body, signature, secret):
    expected = hmac.new(secret, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)

secret = b"example-only"
body = b'{"event": "paid"}'
good = hmac.new(secret, body, hashlib.sha256).hexdigest()
assert is_valid(body, good, secret)
assert not is_valid(b'{"event": "refunded"}', good, secret)
```

Also check a timestamp or event ID, so that an old valid message cannot be sent again.

## 10. Supply chain

Most of the code in an application was written by someone else. A weakness or a malicious change there becomes yours.

| Practice | Why |
|---|---|
| Lock dependency versions | You get the same code every time |
| Scan for known weaknesses | Find and update risky packages |
| Keep a software bill of materials (SBOM) | Know quickly whether a new problem affects you |
| Sign build results | Prove that they came from your pipeline |
| Protect the CI/CD system | It can usually reach production |
| Remove unused packages | Less to attack and update |

## 11. Privacy and audit

- **Collect less.** Data you do not have cannot leak.
- **Set a retention period** and delete data when it ends, including in backups and logs over time.
- **Know where personal data is**, so you can answer access and deletion requests. Laws such as GDPR may require it.
- **Keep personal data out of logs**, URLs and test environments.
- **Audit logs** record who did what and when. Store them where the people being audited cannot change them.

Legal rules vary by country and industry, so involve a specialist for real decisions.

## 12. Trade-offs

| Decision | Option A | Option B | Ask yourself |
|---|---|---|---|
| Security vs convenience | More checks: safer, but more effort for users | Fewer checks: easier, but riskier | How harmful is this action if misused? |
| Sessions vs JWTs | Sessions: easy to cancel, but need a lookup | JWTs: no lookup, but hard to cancel | How quickly must access end? |
| Short vs long token life | Short: a stolen token is useful for less time | Long: fewer refreshes | What could a thief do in that time? |
| Build vs buy login | Build: full control, but a lot of risk | Buy: proven, but cost and dependence | Is login what makes our product special? |
| RBAC vs finer rules | RBAC: easy to understand | ABAC or ReBAC: precise, but complex | Do roles really fail to describe our needs? |
| End-to-end vs server-side encryption | End to end: the server cannot read it | Server-side: search and recovery work | Must the provider be unable to read it? |
| Detailed errors vs vague errors | Detailed: helpful to users | Vague: reveals less to attackers | Could this message help someone guess accounts? |
| More logs vs fewer | More: easier to investigate | Fewer: less private data stored | Do we need this field? |
| Fail closed vs fail open | Closed: blocks when a check is down | Open: keeps working, unprotected | Which is worse here: an outage or a breach? |

## 13. Challenges

| Challenge | What happens | How to handle it |
|---|---|---|
| Permissions grow over time | People keep access they no longer need | Regular reviews, automatic expiry |
| Missed checks | One endpoint forgets authorisation | Central checks, deny by default, tests |
| Leaked secrets | Keys appear in Git or logs | Secret scanning, rotation, short-lived credentials |
| Cancelling tokens | A dismissed employee still has access | Short lifetimes, server-side refresh tokens |
| Old dependencies | Known weaknesses stay open | Automatic update proposals, a patching target |
| Too many alerts | Real attacks are missed | Prioritise, tune, assign owners |
| Internal misuse | Trusted people can do harm | Least privilege, audit logs, two-person approval |
| Separate tenants | One customer sees another's data | Tenant check in every query, database row rules, tests |
| Key rotation | Changing a key breaks things | Accept old and new keys for a short time, practise |
| Security left until last | Expensive redesign | Threat model during design |

## 14. Worked example: a patient portal

Patients see their own test results. Doctors see results for patients in their care.

```mermaid
flowchart LR
    P[Patient or doctor] --> W[WAF + load balancer]
    W --> A[Portal API]
    A <--> I[Identity provider]
    A --> Z[Permission check]
    Z --> D[(Encrypted records)]
    A --> L[(Audit log: append only)]
```

| Threat | Design choice | Cost |
|---|---|---|
| A stolen password | Passkeys, or MFA | Recovery needs a careful identity check |
| A patient changes the ID in the URL | Ownership check in every query | Every new endpoint needs a test |
| A doctor looks up a neighbour | Care relationship required, every view logged | More complex rules |
| Emergency treatment | "Break glass" access with a reason, reviewed afterwards | Someone must do the reviews |
| A stolen backup | Encryption with keys kept separately | Lost keys mean lost data |
| An unattended computer | Short session timeout | Doctors log in more often |
| Personal data in logs | Log record IDs, never results | Harder debugging |

**The lesson:** emergency access is a deliberate trade-off. Blocking a doctor could harm a patient, so the system allows access but makes it visible.

## 15. Choosing quickly

| Need | Start with |
|---|---|
| User login | Managed identity provider with OIDC |
| Staff access | SSO with MFA |
| A normal web app | Server-side session in a secure cookie |
| Permissions | RBAC plus ownership checks |
| Sharing individual documents | ReBAC |
| Service-to-service calls | Short-lived credentials or mTLS |
| Storing passwords | Argon2id through a maintained library |
| Storing API keys for your app | Secrets manager |
| Public website protection | CDN, WAF and rate limits |

**In an interview or design review,** state the choice, the reason and the cost: "I would use short-lived access tokens because they limit the damage of theft. The cost is a refresh flow, and a user may keep access for a few minutes after being removed."

## 16. Check yourself

Try answering before opening each one.

<details>
<summary>A user changes an ID in the URL and sees someone else's order. What failed?</summary>

Authorisation. The server knew who the user was but did not check that the order belonged to them.
</details>

<details>
<summary>Is it safe to store a user's home address in a JWT?</summary>

Not normally. A JWT is usually signed but not encrypted, so anyone who gets it can read it. Keep only what services need, such as a user ID.
</details>

<details>
<summary>You delete a leaked API key from the latest commit. Are you safe?</summary>

No. It is still in the Git history and may have been copied. Cancel the key and create a new one, then check whether it was used.
</details>

<details>
<summary>The database disk is encrypted. Does that stop SQL injection?</summary>

No. The app is allowed to read the data, so an attack through the app receives it decrypted. Encryption at rest protects against stolen disks and backups.
</details>

<details>
<summary>Why use a slow algorithm for passwords but a fast one for file checks?</summary>

Passwords are often guessable, so slowness makes each guess expensive for an attacker. A file check protects against changes rather than guessing, so speed is useful.
</details>
