---
type: study-note
area: architecture
tags: [system-design, case-studies, interview]
---

# System Design Case Studies

> Practice explaining requirements, architecture, data flow, failure cases and trade-offs. These are interview exercises, not fixed blueprints.

## How to present a design

For every case:
1. Clarify scope and assumptions.
2. List functional and non-functional requirements.
3. Estimate traffic and storage.
4. Define APIs and data model.
5. Draw the architecture.
6. Explain critical flows.
7. Discuss failure, consistency and security.
8. Identify bottlenecks and future improvements.

---

## Case 1: Order Management System

### Requirements

- Create and view orders.
- Reserve inventory.
- Process payment.
- Notify customer.
- Prevent duplicate checkout requests.
- Recover from partial failures.

### High-level design

~~~mermaid
flowchart TB
  C["Client"] --> G["API Gateway"]
  G --> O["Order Service"]
  O --> OD[("Order DB")]
  O --> X["Outbox"]
  X --> Q["RabbitMQ"]
  Q --> I["Inventory Service"]
  Q --> P["Payment Service"]
  Q --> N["Notification Service"]
  I --> ID[("Inventory DB")]
  P --> PD[("Payment DB")]
~~~

### Flow and decisions

1. Client submits an idempotency key.
2. Order service validates and creates a pending order.
3. Outbox event is published.
4. Inventory reserves stock.
5. Payment service attempts charge.
6. Order moves to confirmed or failed.
7. Notification is sent asynchronously.

Use a Saga to coordinate steps. If payment fails after stock reservation, release the stock. If payment outcome is unknown due to timeout, query/reconcile provider status before charging again.

### Important data

- Order: id, customerId, status, total, createdAt, version.
- OrderItem: productId, quantity, unitPrice.
- Payment: paymentId, orderId, status, providerReference.
- InventoryReservation: reservationId, orderId, status, expiresAt.

### Questions to discuss

- What if RabbitMQ delivers the same event twice?
- What if payment succeeds but the response times out?
- How do you stop two customers buying the last item?
- What is the role of the Outbox?
- Which data belongs to each service?
- What should happen when inventory reservation expires?

---

## Case 2: URL Shortener

### Requirements

- Create a short URL.
- Redirect quickly.
- Optional custom alias and expiration.
- Track basic click analytics.

~~~mermaid
flowchart LR
  C["Client"] --> API["Short URL API"]
  API --> S["Short URL Service"]
  S --> CACHE[("Redis cache")]
  S --> DB[("URL database")]
  S --> E["Click event"]
  E --> Q["Queue"]
  Q --> A["Analytics worker"]
~~~

### Data model

ShortUrl: id, code, targetUrl, ownerId, createdAt, expiresAt, status.

### Design points

- Generate collision-resistant codes; enforce uniqueness in the database.
- Cache popular code-to-URL mappings.
- Use a redirect response appropriate to product behavior and caching requirements.
- Process analytics asynchronously so redirects stay fast.
- Protect against malicious URLs, abuse and enumeration.
- Decide how expired and deleted links behave.

### Questions

- Random ID vs sequential ID?
- How do you handle collisions?
- What if one URL becomes extremely popular?
- How do you prevent abuse?
- Why should analytics be asynchronous?

---

## Case 3: Notification Platform

### Requirements

- Send email, SMS or push notifications.
- Support templates and user preferences.
- Retry transient provider failures.
- Avoid sending duplicate notifications.
- Track delivery state.

~~~mermaid
flowchart TB
  APP["Business services"] --> API["Notification API"]
  API --> Q["RabbitMQ"]
  Q --> W["Workers"]
  W --> R["Provider router"]
  R --> E["Email provider"]
  R --> S["SMS provider"]
  R --> P["Push provider"]
  W --> DB[("Notification status DB")]
  W --> DLQ["Dead-letter queue"]
~~~

### Design points

- Queue separates request acceptance from provider delivery.
- Use bounded retries with backoff.
- Route permanent failures to a DLQ or failed state.
- Use provider-specific adapters (Strategy).
- Use idempotency keys to avoid duplicate sends.
- Apply per-provider rate limits.
- Track accepted, queued, sent, delivered and failed states distinctly.

### Questions

- How do you handle provider outage?
- How do you prevent duplicate sends?
- How do you scale workers?
- How do you preserve ordering when required?
- How do you handle a poison message?

---

## Case 4: Real-Time Data Processing Platform

### Why this case matters

It is close to the type of system described in your CV: collect data, transform it, process it asynchronously, monitor failures and support recovery.

### Requirements

- Receive incoming records/events.
- Validate and transform data.
- Process high-volume workloads.
- Persist results.
- Expose processing status.
- Retry failures and support replay.
- Monitor latency, throughput and errors.

~~~mermaid
flowchart LR
  SRC["Data sources"] --> API["Ingestion API"]
  API --> Q["RabbitMQ"]
  Q --> W["Processing workers"]
  W --> V["Validation + transformation"]
  V --> DB[("MySQL")]
  W --> DLQ["DLQ / failed events"]
  API --> STATUS["Status API"]
  DB --> STATUS
  W --> OBS["Metrics + logs + traces"]
~~~

### Design points

- Validate at ingestion and again where trust boundaries require it.
- Use event IDs for deduplication.
- Define message schema and versioning strategy.
- Scale consumers based on queue depth and processing time.
- Keep processing idempotent.
- Store enough metadata to trace and replay a failed record safely.
- Separate transient failures from permanent invalid data.
- Protect database connection pools from too many workers.
- Use backpressure instead of allowing unlimited queue growth.

### Questions

- How do you process a record twice safely?
- How do you replay failed records?
- How do you avoid losing messages?
- How do you detect consumer lag?
- How do you scale without overloading MySQL?
- How do you handle schema changes?

---

## Case 5: File Processing / Batch Platform

### Requirements

- Accept file metadata and upload.
- Process large files asynchronously.
- Track each job.
- Retry recoverable failures.
- Prevent duplicate processing.
- Make results downloadable securely.

~~~mermaid
flowchart TB
  C["Client"] --> API["Job API"]
  API --> OBJ[("Object storage")]
  API --> DB[("Job DB")]
  API --> Q["Queue"]
  Q --> W["Batch workers"]
  W --> OBJ
  W --> DB
  W --> R["Result / status API"]
~~~

### Design points

- Store large files in object storage, not as database blobs by default.
- Queue job references, not huge file payloads.
- Track job state transitions.
- Use checkpoints for long jobs where appropriate.
- Make retries idempotent.
- Enforce file size/type limits, malware scanning and authorization.
- Consider Spring Batch for chunk processing, restartability and job metadata.

### Questions

- How do you resume after worker crash?
- How do you process millions of rows?
- How do you avoid loading the whole file into memory?
- How do you secure download links?
- What should be persisted as job metadata?

---

## Practice scorecard

Score each area from 0 to 2: 0 = missing, 1 = partial, 2 = clear.

| Skill | Score |
|---|---:|
| Requirements and assumptions | /2 |
| API and data model | /2 |
| Architecture diagram | /2 |
| Main flow explained | /2 |
| Failure handling | /2 |
| Consistency and idempotency | /2 |
| Security and observability | /2 |
| Trade-offs | /2 |
| **Total** | **/16** |

Aim to explain the design clearly without reading notes. Do not memorize one architecture; explain why each choice fits the requirements.

## Related

- [[System Design Fundamentals]]
- [[System Design Deep Dive]]
- [[Microservices]]
