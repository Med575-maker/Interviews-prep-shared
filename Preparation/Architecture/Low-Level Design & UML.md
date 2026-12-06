---
type: study-note
area: architecture
tags: [lld, uml, object-oriented-design, java, interview]
---

# Low-Level Design (LLD) & UML

> LLD turns requirements into classes, interfaces, relationships and interactions that can be implemented and tested.

## 1. HLD vs LLD

| HLD | LLD |
|---|---|
| System components and boundaries | Classes, interfaces and methods |
| Services, databases, queues | Objects, contracts and interactions |
| Deployment and data flow | Object collaboration and state |
| Scalability and availability | Encapsulation and extensibility |

## 2. A practical LLD workflow

1. Clarify use cases and constraints.
2. Identify core domain objects.
3. Define responsibilities.
4. Define relationships and interfaces.
5. Model important state transitions.
6. Apply patterns only when they solve a real problem.
7. Consider concurrency, persistence and errors.
8. Write a small testable implementation.

## 3. UML class diagram

~~~mermaid
classDiagram
  class Order {
    -OrderId id
    -OrderStatus status
    +addItem()
    +confirm()
    +cancel()
  }
  class OrderItem {
    -ProductId productId
    -int quantity
    -Money unitPrice
  }
  class Payment {
    -PaymentStatus status
    +authorize()
    +capture()
    +refund()
  }
  Order "1" *-- "many" OrderItem
  Order "1" --> "0..1" Payment
~~~

Relationships:
- Association: objects know/use each other.
- Aggregation: weak whole-part relationship.
- Composition: strong ownership/lifecycle relationship.
- Inheritance: is-a relationship.
- Dependency: temporary use of another type.

## 4. UML sequence diagram

~~~mermaid
sequenceDiagram
  participant C as OrderController
  participant U as CreateOrderUseCase
  participant R as OrderRepository
  participant E as EventPublisher
  C->>U: execute(command)
  U->>R: save(order)
  R-->>U: saved order
  U->>E: publish(OrderCreated)
  U-->>C: result
~~~

Use sequence diagrams to explain runtime interactions and responsibility boundaries.

## 5. Example: notification design

Requirements: send notifications through email or SMS, with the channel selected per request.

~~~java
public interface NotificationChannel {
    void send(String recipient, String message);
}

public class EmailChannel implements NotificationChannel {
    public void send(String recipient, String message) { }
}

public class SmsChannel implements NotificationChannel {
    public void send(String recipient, String message) { }
}

public class NotificationService {
    private final NotificationChannel channel;

    public NotificationService(NotificationChannel channel) {
        this.channel = channel;
    }

    public void notify(String recipient, String message) {
        channel.send(recipient, message);
    }
}
~~~

This is Strategy: the service uses a behavior through an interface. In a real application, a factory or Spring qualifier may select the implementation.

## 6. Design quality checklist

- [ ] Each class has a clear responsibility.
- [ ] Business invariants are protected.
- [ ] Interfaces represent meaningful contracts.
- [ ] Composition is preferred over fragile inheritance.
- [ ] Dependencies point toward stable abstractions.
- [ ] Object lifecycle and ownership are clear.
- [ ] Invalid state transitions are rejected.
- [ ] Error handling is part of the design.
- [ ] Concurrency and shared state are considered.
- [ ] Tests can isolate the important behavior.

## 7. Common LLD exercises

Practice:
- Parking lot
- Library management
- Elevator
- Splitwise-style expense sharing
- Vending machine
- Rate limiter
- In-memory cache
- Notification service
- Order and payment workflow

For each exercise, state assumptions first. There can be several valid designs.

## Interview questions

1. HLD vs LLD?
2. Association vs aggregation vs composition?
3. When should you use inheritance?
4. How do you protect invariants?
5. How do you choose class responsibilities?
6. How do design patterns help without overengineering?

## Quick revision

> HLD defines system structure. LLD defines object structure and interactions. Start from use cases, model responsibilities, protect invariants, and explain trade-offs.

## Related

- [[SOLID Principles & OOP Design]]
- [[../Java/Design Patterns]]
- [[Clean Architecture & DDD]]
