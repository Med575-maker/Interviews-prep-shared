---
type: study-note
area: architecture
tags: [system-design, distributed-systems, scalability, reliability, interview]
---

# System Design Deep Dive

> System design interviews test how you reason about requirements, scale, data, failure and trade-offs.

## 1. A repeatable interview process

~~~mermaid
flowchart TD
  A["Clarify requirements"] --> B["Estimate scale"]
  B --> C["Define APIs and data"]
  C --> D["Draw high-level design"]
  D --> E["Find bottlenecks and failures"]
  E --> F["Deep dive and compare trade-offs"]
  F --> G["Summarize decisions"]
~~~

### Clarify requirements

Functional: what must the system do?

Non-functional:
- Latency: how quickly should requests complete?
- Throughput: how many requests/events per second?
- Availability: how often should it be usable?
- Durability: should accepted data survive failures?
- Consistency: what should readers observe after a write?
- Security: who can do what?
- Cost: what operational budget exists?

Ask about scope before drawing boxes.

## 2. Back-of-the-envelope estimation

Useful approximations:
- Seconds/day = 86,400.
- Average RPS = daily requests / 86,400.
- Peak RPS = average RPS × peak factor.
- Storage = records/day × average record size × retention days.
- Network bandwidth ≈ requests/second × average payload size.

State assumptions. Exact estimates are less important than showing your reasoning.

## 3. Latency and throughput

- Latency: time for one operation.
- Throughput: completed operations per unit time.
- p50: median latency.
- p95: 95% of requests complete at or below this latency.
- p99: tail latency; useful for spotting slow outliers.

Averages can hide a slow tail. Measure by endpoint and dependency.

## 4. Scaling

**Vertical scaling:** add CPU/RAM to one machine. Simple, but has a ceiling.

**Horizontal scaling:** add instances. Requires attention to shared state, load balancing and coordination.

~~~mermaid
flowchart LR
  C["Clients"] --> LB["Load balancer"]
  LB --> A["App instance 1"]
  LB --> B["App instance 2"]
  LB --> D["App instance 3"]
  A --> DB[("Shared data store")]
  B --> DB
  D --> DB
~~~

Keep application instances stateless where practical. Store shared state in appropriate external systems.

## 5. Caching

Cache common reads to reduce latency and database load.

Common patterns:
- Cache-aside: application checks cache, then loads from DB on miss.
- Read-through: cache layer loads missing values.
- Write-through: update cache and backing store together through cache abstraction.
- Write-behind: update cache first and persist later; riskier for critical data.

Consider:
- TTL and invalidation
- Stale data tolerance
- Cache stampede
- Hot keys
- Memory limits
- Cache failure behavior

Caching is not free: it creates a second copy of data and a consistency problem.

## 6. Load balancing

Distributes traffic across healthy instances.

Common strategies:
- Round robin
- Weighted round robin
- Least connections
- Consistent hashing

Health checks should detect instances that cannot serve traffic. Avoid sending traffic to instances that are alive but not ready.

## 7. Replication vs sharding

| Replication | Sharding |
|---|---|
| Copies data to multiple nodes | Splits data across nodes |
| Often improves read availability/scale | Distributes storage and write load |
| Replicas can lag | Requires routing and cross-shard planning |

Choose shard keys carefully. A poor key creates hot partitions and uneven load.

## 8. Consistency models

- Strong / linearizable consistency: operations appear to happen in a single real-time order under the system's guarantee.
- Eventual consistency: replicas converge if updates stop.
- Read-your-writes: a user can observe their own successful update.
- Monotonic reads: a client does not move backward to older observed data.

Choose based on business impact. A profile photo can tolerate delay more easily than a bank balance.

## 9. CAP theorem

When a network partition occurs, a distributed data system must trade off between consistency and availability for affected operations. CAP is about behavior during partitions, not a permanent label that every system simply chooses two of.

Do not confuse CAP consistency with ACID consistency.

## 10. Resilience patterns

| Pattern | What it protects against |
|---|---|
| Timeout | Waiting forever on a dependency |
| Bounded retry + backoff/jitter | Temporary failures |
| Circuit breaker | Repeated calls to an unhealthy dependency |
| Bulkhead | One workload exhausting all resources |
| Rate limiter | Excess traffic |
| Idempotency key | Duplicate request effects |
| DLQ | Messages that repeatedly fail |
| Fallback | Safe degraded behavior |

Retries can multiply traffic during an outage. Retry only appropriate failures, cap attempts and use jitter.

## 11. Messaging and delivery

At-most-once: a message may be lost but is not redelivered.

At-least-once: a message is retried until acknowledged; duplicates are possible.

Exactly-once claims need careful scope. End-to-end exactly-once side effects across independent services are difficult. Design idempotent consumers and use deduplication where needed.

## 12. Distributed transactions

A local database transaction does not make multiple services atomic.

Saga: sequence of local transactions with compensating actions.

Outbox: write business state and an event record in the same local database transaction; a publisher later sends the event.

~~~mermaid
flowchart LR
  T["Local transaction"] --> DB[("Business row + outbox row")]
  DB --> P["Outbox publisher"]
  P --> B["Broker"]
  B --> C["Idempotent consumer"]
~~~

## 13. Observability

- Logs: what happened.
- Metrics: how often/how much/how long.
- Traces: where time was spent across a request path.
- Correlation ID: links events for one workflow.

Useful metrics: request rate, error rate, latency percentiles, queue depth, consumer lag, DB pool usage and saturation.

## 14. Security and API design

- Authenticate identity; authorize each action.
- Use least privilege.
- Validate input and enforce limits.
- Use TLS and managed secrets.
- Apply rate limits and abuse protection.
- Avoid exposing internal errors or secrets.
- Design pagination and filtering.
- Version APIs deliberately and maintain compatibility.
- Use idempotency for retryable state-changing requests.

## 15. Trade-off language

A strong answer says:
- "I would start with X because..."
- "The main downside is..."
- "If traffic grows, the next bottleneck is likely..."
- "I would measure..."
- "I would not introduce Y until..."

## Interview questions

1. How do you estimate traffic?
2. What is the difference between latency and throughput?
3. Replication vs sharding?
4. What is a cache stampede?
5. Explain CAP accurately.
6. Why do retries need jitter?
7. At-least-once vs at-most-once?
8. What problem does the Outbox pattern solve?
9. How would you find a bottleneck?
10. How do you design for graceful degradation?

## Quick revision checklist

- [ ] Requirements and constraints
- [ ] Traffic and storage estimates
- [ ] APIs and data model
- [ ] High-level components
- [ ] Bottlenecks and scaling
- [ ] Consistency and failure handling
- [ ] Security and observability
- [ ] Trade-offs and future evolution

## Related

- [[System Design Case Studies]]
- [[Microservices]]
- [[../Messaging/RabbitMQ]]
- [[../Databases/ACID Transactions & Concurrency]]
