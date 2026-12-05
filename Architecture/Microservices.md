---
type: study-note
area: architecture
tags: [architecture, microservices, spring-cloud, distributed-systems, interview]
---

# 🌐 Microservices

> Split a system into independently deployable services around clear business boundaries.

## 1. Monolith vs microservices

| Monolith | Microservices |
|---|---|
| One deployable application | Multiple independently deployable services |
| Often simpler to develop and operate initially | More infrastructure and operational complexity |
| In-process calls are straightforward | Network calls can fail or be slow |
| Shared deployment lifecycle | Services can scale and deploy independently |

Microservices are not automatically better. Start with a modular monolith when the domain, team or scale does not justify distributed complexity.

## 2. Typical architecture

~~~mermaid
flowchart TB
  C["Client"] --> G["API Gateway"]
  G --> U["User Service"]
  G --> O["Order Service"]
  G --> P["Payment Service"]
  O --> DB1[("Order DB")]
  U --> DB2[("User DB")]
  P --> DB3[("Payment DB")]
  O -. event .-> E["Message Broker"]
  P -. consumes .-> E
~~~

Each service should own its data. Avoid a shared database that tightly couples every service.

## 3. Communication between services

**Synchronous**
- REST/HTTP
- gRPC

**Asynchronous**
- Message broker / event streaming
- Events and queues

Choose based on latency, coupling, delivery guarantees and workflow needs. Use timeouts and bounded retries.

## 4. Spring Cloud

Spring Cloud provides tools and patterns for distributed systems, such as configuration, service discovery, routing and resilience. The exact modules and compatibility depend on the Spring Boot release train.

## 5. API Gateway

A gateway is the entry point for client requests. It can route requests, apply authentication, rate limits, logging and cross-cutting policies.

Do not put all business logic in the gateway.

## 6. Service discovery

A discovery service keeps track of service instances so callers can find healthy instances without hard-coding addresses.

Some environments use dedicated registries; container platforms such as Kubernetes also provide service discovery through DNS and Services.

## 7. Load balancing and horizontal scaling

- **Load balancer:** distributes requests across available instances.
- **Horizontal scaling:** adds more instances.
- **Vertical scaling:** gives one instance more CPU or memory.

~~~mermaid
flowchart LR
  CLIENT["Client"] --> LB["Load Balancer"]
  LB --> A["Instance A"]
  LB --> B["Instance B"]
  LB --> C["Instance C"]
~~~

Stateless services are easier to scale horizontally. Externalize sessions and shared state when needed.

## 8. Failure handling

Distributed calls can time out, fail, duplicate or return late.

Useful techniques:
- **Timeouts:** stop waiting after a limit.
- **Retries:** retry transient failures with backoff and jitter.
- **Circuit breaker:** temporarily stop calls to a failing dependency.
- **Bulkhead:** isolate resource pools.
- **Fallback:** provide a safe alternative when possible.
- **Idempotency:** make repeated requests safe where required.
- **Dead-letter queue:** hold messages that cannot be processed.

Do not retry every error. Retries can amplify an outage.

## 9. Event-driven architecture

Services publish events when something meaningful happens. Other services consume those events independently.

~~~mermaid
flowchart LR
  O["Order Service"] -->|OrderCreated| B["Broker"]
  B --> P["Payment Service"]
  B --> N["Notification Service"]
  B --> A["Analytics Service"]
~~~

An event describes something that happened. A command asks a receiver to do something.

Consider duplicate delivery, ordering, schema evolution and eventual consistency. Many brokers provide at-least-once delivery, so consumers should be idempotent.

## 10. Data consistency and Saga

A distributed transaction across many services is difficult. A Saga breaks a workflow into local transactions with compensating actions when later steps fail.

Example:
1. Create order.
2. Reserve stock.
3. Charge payment.
4. If payment fails, release stock and cancel the order.

Use an outbox pattern when a service must update its database and publish an event reliably.

## 11. Security

- Authenticate service requests.
- Use OAuth2 client credentials or workload identity where appropriate.
- Apply least privilege.
- Use TLS between services where required.
- Validate tokens and permissions at service boundaries.
- Store secrets securely and rotate them.
- Avoid trusting headers from untrusted clients.

## 12. Distributed logging and tracing

- **Centralized logging:** collect logs from many services; ELK is Elasticsearch, Logstash and Kibana.
- **Metrics:** numeric measurements such as latency and error rate.
- **Distributed tracing:** follows one request across service boundaries.
- **Correlation/trace ID:** connects related logs and spans.

~~~mermaid
flowchart LR
  A["Gateway span"] --> B["Order span"]
  B --> C["Payment span"]
  B --> D["Inventory span"]
~~~

Use OpenTelemetry-compatible instrumentation and avoid logging tokens, passwords or sensitive data.

## Interview questions

1. Monolith vs microservices?
2. When should you avoid microservices?
3. How do services communicate?
4. What does an API Gateway do?
5. What is service discovery?
6. Load balancing vs horizontal scaling?
7. How do you handle a failing dependency?
8. What is a circuit breaker?
9. What is event-driven architecture?
10. What is eventual consistency?
11. What is a Saga?
12. What is distributed tracing?
13. What problem does the outbox pattern solve?

## Common mistakes

- Splitting services by technical layer instead of business capability.
- Sharing one database across all services.
- Retrying without limits or backoff.
- Assuming network calls are reliable.
- Ignoring duplicate message delivery.
- Putting business logic in the gateway.
- Adopting microservices without monitoring and deployment automation.

## Quick revision

> **Gateway:** routes and applies edge policies.  
> **Discovery:** finds service instances. **Load balancer:** spreads traffic.  
> **Horizontal scaling:** more instances.  
> **Circuit breaker:** stop calls to failing dependency temporarily.  
> **Event:** something happened. **Saga:** local transactions + compensations.  
> **Tracing:** follows one request across services.

## Practice quiz

1. Are microservices always better than a monolith? **No.**
2. What distributes requests across instances? **Load balancer.**
3. What reduces repeated calls to a failing dependency? **Circuit breaker.**
4. Why must event consumers be idempotent? **Messages may be delivered more than once.**
5. What follows a request across services? **Distributed tracing.**

## Related notes

- [[../Spring/Spring Boot]]
- [[../Spring/Spring Security]]
- [[../Spring/Spring Data JPA]]
