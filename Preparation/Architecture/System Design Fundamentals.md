---
type: study-note
tags: [system-design, architecture, scalability]
---
# 🏗️ System Design Fundamentals

## Interview framework
1. Clarify functional requirements.
2. Clarify non-functional needs: scale, latency, availability, consistency, security.
3. Estimate traffic/storage.
4. Define APIs and data model.
5. Draw high-level architecture.
6. Deep dive into bottlenecks/failures.
7. Explain trade-offs.

~~~mermaid
flowchart LR
 C[Client] --> CDN[CDN]
 CDN --> LB[Load balancer]
 LB --> API[Application]
 API --> Cache[(Cache)]
 API --> DB[(Database)]
 API --> MQ[Message broker]
 MQ --> W[Workers]
 API --> O[Logs / metrics / traces]
~~~

## Requirements and estimates
Functional: create order, search product, upload file. Non-functional: p95 latency, availability, retention, peak throughput.

Average RPS = daily requests / 86,400. Peak RPS = average × peak multiplier. Storage = records/day × average size × retention. State assumptions.

## Building blocks
- Load balancer distributes requests across healthy instances.
- Horizontal scaling adds instances; vertical scaling adds resources to one machine.
- Cache reduces repeated reads; plan TTL, invalidation and stampede handling.
- Read replica scales reads but may lag.
- Sharding partitions data; poor shard key causes hot spots.
- CDN caches content near users.
- Queue absorbs bursts and decouples work, but adds eventual consistency.

## Consistency and CAP
Strong consistency means reads observe writes under a defined guarantee. Eventual consistency means replicas converge if updates stop. During a network partition, CAP describes a trade-off between linearizable consistency and availability for requests. It does not mean every system permanently chooses two labels.

## Reliability
| Pattern | Purpose |
|---|---|
| Timeout | Avoid waiting forever |
| Retry + backoff/jitter | Recover transient failures |
| Circuit breaker | Stop calling failing dependency |
| Bulkhead | Isolate resources |
| Rate limit | Protect capacity |
| Idempotency key | Make retries safe |
| DLQ | Isolate poison messages |

Retries must be bounded; retrying payment without idempotency can double-charge.

## Observability
Logs = events. Metrics = numeric time series. Traces = request path across services. Use correlation IDs; never log secrets.

## Case: order checkout
~~~mermaid
sequenceDiagram
 participant C as Client
 participant O as Order
 participant I as Inventory
 participant P as Payment
 participant Q as Broker
 C->>O: Create order + idempotency key
 O->>I: Reserve stock
 I-->>O: Reserved
 O->>P: Charge payment
 P-->>O: Result
 O->>Q: OrderConfirmed
~~~

Do not assume distributed ACID across services. Use saga/process manager and compensating actions, such as releasing stock if payment fails. Reconcile uncertain payment outcomes.

## Other case studies
- URL shortener: unique code, redirect cache, database, abuse prevention, async analytics.
- Notification service: API → queue → workers → providers; bounded retries + DLQ.
- File upload: signed URL → object storage → scan/process → authorized download.
- Chat: WebSockets, durable messages, per-conversation ordering and offline delivery.

## Trade-off language
Cache reduces latency but adds invalidation complexity. Queue absorbs bursts but processing becomes asynchronous. Read replica improves throughput but can be stale. Start with modular monolith until service boundaries are justified.

## Quiz
1. What is p95 latency? 2. Why are retries dangerous? 3. Replication vs sharding? 4. When choose modular monolith?

<details><summary>Answers</summary>
1. 95% of requests finish within that time. 2. Operation may run more than once. 3. Copying vs partitioning data. 4. When independent deployment/scaling is not justified.
</details>
