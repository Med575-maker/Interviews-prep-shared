---
type: study-note
area: architecture
tags: [clean-architecture, hexagonal, ddd, architecture, interview]
---

# Clean Architecture, Hexagonal Architecture & DDD

## Why architecture matters

Architecture defines how responsibilities and dependencies are organized. Good architecture makes business rules easier to test and protects them from infrastructure changes.

## 1. Layered architecture

~~~mermaid
flowchart TB
  P["Presentation / Controllers"] --> A["Application / Services"]
  A --> D["Domain / Business Rules"]
  A --> I["Infrastructure / Persistence, Messaging"]
~~~

Common layers:
- Presentation: HTTP, validation and response mapping.
- Application: coordinates use cases.
- Domain: business rules and domain concepts.
- Infrastructure: database, messaging, external APIs.

A common failure is putting all business logic in controllers or service classes that directly know every infrastructure detail.

## 2. Clean Architecture

The dependency rule: source-code dependencies point inward, toward policy and business rules.

~~~mermaid
flowchart TB
  E["External systems: HTTP, DB, RabbitMQ"] --> A["Adapters"]
  A --> U["Use cases"]
  U --> D["Domain entities and rules"]
~~~

The diagram represents dependency direction, not necessarily runtime call direction. An inner use case can call an interface that an outer adapter implements.

## 3. Hexagonal Architecture (Ports & Adapters)

- **Port:** an interface describing what the application needs or exposes.
- **Adapter:** connects a technology to that interface.

~~~mermaid
flowchart LR
  REST["REST adapter"] --> IN["Input port"]
  IN --> UC["Application use case"]
  UC --> OUT["Output port"]
  OUT --> DB["JPA adapter"]
  OUT --> MQ["RabbitMQ adapter"]
~~~

Example:

~~~java
public interface LoadCustomerPort {
    Optional<Customer> findById(Long id);
}

public class GetCustomerUseCase {
    private final LoadCustomerPort customers;

    public GetCustomerUseCase(LoadCustomerPort customers) {
        this.customers = customers;
    }

    public Customer execute(Long id) {
        return customers.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));
    }
}
~~~

The JPA adapter implements LoadCustomerPort. The use case does not need to know JPA exists.

## 4. Domain-Driven Design (DDD)

DDD is useful when business rules and domain complexity are significant.

Key terms:
- **Ubiquitous Language:** shared vocabulary used by developers and domain experts.
- **Entity:** identity matters over time.
- **Value Object:** defined by its values; usually immutable.
- **Aggregate:** consistency boundary around related domain objects.
- **Aggregate Root:** entry point that protects aggregate invariants.
- **Repository:** collection-like abstraction for loading and saving aggregates.
- **Domain Event:** something meaningful that happened in the domain.
- **Bounded Context:** boundary where a model and its language have a specific meaning.

### Aggregate example

An Order aggregate protects rules such as:
- An order cannot be paid after cancellation.
- An order cannot contain an invalid quantity.
- Only valid state transitions are allowed.

~~~mermaid
classDiagram
  class Order {
    +OrderId id
    +OrderStatus status
    +addItem()
    +confirm()
    +cancel()
  }
  class OrderItem {
    +ProductId productId
    +int quantity
    +Money price
  }
  Order "1" *-- "many" OrderItem
~~~

Do not let every caller update OrderItem directly if that can break order invariants.

## 5. CQRS

Command Query Responsibility Segregation separates operations that change state from operations that read state.

~~~mermaid
flowchart LR
  C["Commands"] --> W["Write model"] --> DB1[("Write store")]
  Q["Queries"] --> R["Read model"] --> DB2[("Read store / projection")]
  DB1 -. events .-> R
~~~

Use when read and write needs differ substantially. It adds synchronization and operational complexity. CQRS does not require separate databases.

## 6. Event Sourcing

Instead of storing only the latest state, store a sequence of domain events and rebuild state by replaying them.

Example:
- AccountOpened
- MoneyDeposited
- MoneyWithdrawn

Benefits: history and audit trail. Costs: event schema evolution, replay, projections, debugging and eventual consistency. Do not choose it just because events are used.

## 7. Choosing an architecture

| Situation | Sensible starting point |
|---|---|
| CRUD app, small team | Layered / modular monolith |
| Complex business rules | Domain model + DDD concepts |
| Need to isolate infrastructure | Hexagonal / Clean Architecture |
| Independent scaling/deployment required | Consider microservices |
| Read and write workloads differ | Consider CQRS |
| Full historical state is essential | Consider Event Sourcing |

## Interview questions

1. What is the dependency rule?
2. Hexagonal vs layered architecture?
3. What is a port and an adapter?
4. Entity vs Value Object?
5. What is an aggregate root?
6. What is a bounded context?
7. CQRS vs Event Sourcing?
8. Why not use microservices for every system?

## Common mistakes

- Treating folder names as proof of Clean Architecture.
- Letting domain classes depend on Spring or JPA without a reason.
- Creating too many layers for a simple CRUD feature.
- Making aggregates enormous.
- Using DDD tactical patterns without understanding the domain.
- Assuming CQRS requires two databases.
- Assuming Event Sourcing is just event-driven messaging.

## Quick revision

> Layered organizes responsibilities. Clean Architecture protects inward dependencies. Hexagonal uses ports and adapters. DDD models complex business domains. CQRS separates reads and writes. Event Sourcing stores state changes as events.

## Related

- [[System Design Fundamentals]]
- [[Microservices]]
- [[SOLID Principles & OOP Design]]
